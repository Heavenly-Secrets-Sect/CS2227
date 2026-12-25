# 17. Training phase và inference phase

Mọi mô hình ML đều có hai giai đoạn:

- **Huấn luyện (training):** học tham số từ dữ liệu có nhãn.
- **Suy luận (inference):** dùng tham số đã học để dự đoán trên dữ liệu mới.

Nhiều lỗi nghiêm trọng trong AI y khoa xảy ra ở **ranh giới giữa hai giai đoạn**: thông tin của dữ liệu test lọt vào lúc train (rò rỉ), hoặc lúc suy luận xử lý dữ liệu khác với lúc train.

Note này gom các kiến thức đang nằm rải rác:

- chia tập và rò rỉ: `docs/06` buổi 3, `docs/10`;
- tinh chỉnh: `docs/06` buổi 4;
- sliding window: `docs/06` buổi 5;
- tiết kiệm GPU: `docs/09`;
- calibration: `docs/07` buổi 12.

Ngày tra: **25/12/2026**. Code **chưa chạy**, trừ chỗ ghi rõ.

---

## 17.1. Bức tranh tổng thể

```
                         ┌──────────────── TRAINING PHASE ────────────────┐
Dữ liệu ──► Chia theo bệnh nhân ──► Train [FIT] ──► fit tiền xử lý (mean/std, impute, PCA…)
                │                        └─► vòng lặp huấn luyện (forward, loss, backward, update)
                │
                ├──► Validation [SELECT] ──► chọn siêu tham số, early stopping, chọn checkpoint,
                │                   chọn ngưỡng, fit calibration (temperature scaling)
                │                         ↓
                │                 KHÓA cấu hình (ghi vào PREREG.md / config)
                │                         ↓
                ├──► Test nội bộ [FINAL CHECK] ──► đánh giá MỘT lần ─┐
                └──► Test ngoài  [FINAL CHECK] ──► đánh giá MỘT lần ─┴─► báo cáo trong paper
                         └────────────────────────────────────────────────┘
                         ┌──────────────── INFERENCE PHASE ───────────────┐
Ca mới ──► kiểm tra đầu vào ──► tiền xử lý GIỐNG HỆT lúc train ──► model.eval()
       ──► dự đoán ──► hậu xử lý (sigmoid, ngưỡng, calibration, gộp theo bệnh nhân)
       ──► kết quả cho bác sĩ ──► ghi log, theo dõi drift
                         └────────────────────────────────────────────────┘
```

Đánh giá trên **test** về bản chất là chạy inference trên dữ liệu đã giữ riêng. Khác biệt duy nhất là test có nhãn để tính metric.

---

## 17.2. So sánh hai giai đoạn

| | **Training** | **Inference** |
|---|---|---|
| Mục tiêu | Học tham số θ để cực tiểu loss | Dùng θ cố định để dự đoán |
| Dữ liệu | Train (học), validation (chọn) | Test, hoặc ca mới khi triển khai |
| Nhãn | Bắt buộc | Không có (khi triển khai); có (khi đánh giá test) |
| Chế độ mô hình | `model.train()` | `model.eval()` |
| Dropout | Bật (ngẫu nhiên tắt nơ-ron) | **Tắt** |
| BatchNorm | Dùng thống kê **của batch hiện tại**, cập nhật running mean/var | Dùng **running mean/var đã lưu** |
| Gradient | Tính (`loss.backward()`) | **Không tính** (`torch.inference_mode()`), tiết kiệm bộ nhớ |
| Augmentation | Có (ngẫu nhiên) | **Không**; trừ test-time augmentation (TTA) có chủ đích và cố định |
| Tiền xử lý | Fit trên train (mean/std, điền thiếu…) | **Áp dụng** tham số đã fit trên train, không fit lại |
| Batch size | Lớn nhất vừa GPU | Tùy độ trễ cho phép; có thể là 1 |
| Bộ nhớ GPU | Tham số + gradient + trạng thái optimizer + activation | Chủ yếu tham số và activation của một lần forward |
| Tần suất | Một lần (hoặc định kỳ khi train lại) | Mỗi ca mới |
| Đo lường | Loss train/val, metric val | Metric test; **độ trễ**, thông lượng; khi triển khai thì theo dõi drift |
| Rủi ro chính | Overfit, rò rỉ, không tái lập được | Tiền xử lý lệch, dữ liệu ngoài phân phối (OOD), lỗi im lặng |

---

## 17.3. Fit model – Select model – Final check: ba vai trò của dữ liệu

Ba tập dữ liệu ứng với **ba việc khác nhau**, không được dùng lẫn:

| Tập | Việc | Câu hỏi trả lời | Ví von |
|---|---|---|---|
| **Train** | **Fit model**: học tham số | "Với cấu hình này, trọng số tốt nhất là gì?" | Học bài |
| **Validation** | **Select model**: chọn giữa các phương án | "Trong các cấu hình đã thử, cái nào tốt nhất?" | Thi thử, được xem điểm và sửa cách học |
| **Test** (nội bộ và ngoài) | **Final check**: kiểm tra cuối cùng, ước lượng hiệu năng thật | "Mô hình đã chọn hoạt động tốt đến đâu trên dữ liệu chưa từng thấy?" | Thi thật: chỉ làm **một lần**, không được sửa bài sau khi biết điểm |

Lý do phải tách ba tập: khi một tập đã được dùng để **ra quyết định** (chọn siêu tham số, chọn ngưỡng, chọn mô hình), kết quả trên tập đó **lạc quan hơn thực tế**, vì ta đã chọn đúng phương án "may mắn" trên chính tập đó. Chỉ một tập **chưa từng ảnh hưởng tới bất kỳ quyết định nào** mới cho ước lượng không thiên lệch (Cawley & Talbot 2010; Varma & Simon 2006).

### (a) Fit model: trên train

- Học **trọng số** bằng vòng lặp huấn luyện (mục 17.4).
- Học **mọi tham số của tiền xử lý**: mean/std, giá trị điền thiếu, PCA, chọn đặc trưng, trọng số lớp (bảng ở mục 17.4(a)).
- Augmentation chỉ áp dụng ở bước này.

### (b) Select model: trên validation

"Select" gồm **mọi quyết định có so sánh giữa các phương án**, không chỉ chọn kiến trúc:

| Loại quyết định | Ví dụ |
|---|---|
| Kiến trúc, mô hình pretrained | ResNet-50, ConvNeXt-T hay RETFound |
| Siêu tham số | Learning rate, weight decay, số epoch, độ phân giải, augmentation |
| Chế độ thích nghi | Linear probe, LoRA hay tinh chỉnh toàn bộ |
| Checkpoint | Epoch nào (early stopping) |
| Tiền xử lý | Có cắt viền fundus không; cửa sổ HU nào; có CLAHE không |
| Đặc trưng (dữ liệu bảng, radiomics) | Tập đặc trưng nào |
| **Ngưỡng quyết định** | Ngưỡng cho sensitivity 90% |
| **Calibration** | Nhiệt độ T của temperature scaling |
| Ensemble, TTA | Có dùng không, dùng những thành phần nào |

**Quy tắc khi chọn:**

1. **Định trước metric và quy tắc chọn** (ví dụ "AUROC referable DR trên validation, trung bình 3 seed"). Ghi vào `PREREG.md` trước khi chạy.
2. So sánh các phương án **trên cùng một cách chia** và **với ngân sách tuning tương đương** (note 12).
3. Chạy **nhiều seed**, vì chênh lệch nhỏ giữa hai cấu hình có thể chỉ là nhiễu.
4. Nếu hai phương án gần như ngang nhau, ưu tiên **phương án đơn giản hơn**. Đây là tinh thần của quy tắc "một sai số chuẩn" (one-standard-error rule, James et al., ISLR): chọn mô hình đơn giản nhất có hiệu năng nằm trong khoảng một sai số chuẩn so với mô hình tốt nhất.
5. **Giới hạn số lần thử.** Thử hàng trăm cấu hình trên một validation nhỏ sẽ **overfit validation**. Khi đó điểm validation lạc quan, và mô hình "tốt nhất" có thể không thật sự tốt nhất.

**Sau khi chọn, có train lại trên train + validation không?**

- **Có thể**, để tận dụng thêm dữ liệu. Nhưng khi đó không còn validation để early stopping hay chọn ngưỡng. Phải cố định số epoch từ lần chọn trước; ngưỡng và calibration cũng có thể bị lệch.
- Với đồ án, **cách đơn giản và an toàn hơn** là giữ mô hình train trên train, và dùng ngưỡng, calibration đã chọn trên validation. Cách nào cũng được, miễn là **ghi rõ** trong paper.

### (c) Final check: trên test

**Final check gồm những gì:**

- Metric chính với **khoảng tin cậy 95%** (bootstrap theo bệnh nhân, [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md)).
- Sensitivity và specificity **tại ngưỡng đã chọn trên validation**, không chọn lại trên test.
- Calibration (ECE, reliability diagram), phân tích nhóm con (D4).
- So sánh mô hình bằng kiểm định theo cặp trên cùng tập test (DeLong cho AUC).
- **Test ngoài**: final check quan trọng nhất về khả năng khái quát hóa.
- Báo cáo **mọi mô hình đã đưa vào so sánh**, không chỉ mô hình tốt nhất.

**Quy tắc vàng:** test chỉ chạy **một lần** sau khi đã khóa mọi lựa chọn.

**Nếu kết quả test xấu thì sao?**

- **Báo cáo trung thực**: đây là kết quả có giá trị, đặc biệt với test ngoài. Domain shift chính là điều paper muốn đo.
- **Không quay lại tune** dựa trên kết quả test, rồi báo cáo lại trên chính tập test đó.
- Nếu buộc phải sửa (ví dụ phát hiện lỗi code tiền xử lý), phải **ghi rõ** trong paper. Tốt nhất là có thêm một tập test mới chưa từng dùng. Tập test cũ lúc đó đã trở thành tập "select".

### (d) Các cách chia dữ liệu cho ba vai trò

| Cách | Mô tả | Khi nào dùng | Lưu ý |
|---|---|---|---|
| **Holdout ba phần** | Ví dụ 70% / 15% / 15% theo bệnh nhân | Dataset vừa và lớn (hàng nghìn bệnh nhân trở lên) | Đơn giản. Nếu dataset nhỏ, ước lượng trên test có phương sai lớn |
| **K-fold CV cho select, cộng test riêng** | Chia train+val thành K fold để chọn cấu hình, test giữ riêng | Dataset vừa; muốn chọn ổn định hơn | Dùng `StratifiedGroupKFold` theo bệnh nhân (code đã chạy ở `docs/10`, mục 1) |
| **Nested CV** (CV lồng nhau) | Vòng ngoài K fold ước lượng hiệu năng; vòng trong chọn cấu hình trên phần train của mỗi fold ngoài | **Dataset nhỏ** (vài trăm bệnh nhân), như radiomics | Tốn tính toán. Varma & Simon (2006) cho thấy chọn và ước lượng trên cùng một vòng CV gây thiên lệch lạc quan |
| **Chia theo thời gian** (temporal) | Train trên giai đoạn cũ, test trên giai đoạn mới | Mô phỏng triển khai thật | Cần ngày thật; MIMIC dịch ngày nên phải dùng `anchor_year_group` (note 15) |
| **Test ngoài** (external) | Dữ liệu từ bệnh viện, quốc gia hoặc máy khác | **Luôn nên có** | Là final check thứ hai, mạnh hơn test nội bộ |

**Trong mọi cách chia:** đơn vị chia là **bệnh nhân**; giữ tỷ lệ lớp (stratify) nếu có lớp hiếm; với foundation model, kiểm tra test không nằm trong dữ liệu pretrain (`docs/08`, mục 2).

### (e) Áp dụng cho hướng D1

Theo cấu hình (A) trong [`docs/08-dataset.md`](../../docs/08-dataset.md), mục 4:

| Vai trò | Dữ liệu | Ghi chú |
|---|---|---|
| **Fit** | EyePACS train, phần bệnh nhân dành cho train; các tập con 1/5/10/100% cho thí nghiệm ít nhãn | Chia theo bệnh nhân (mã trong tên file) |
| **Select** | EyePACS train, phần bệnh nhân dành cho validation | Chọn lr, epoch, checkpoint, ngưỡng referable DR, nhiệt độ calibration cho **từng** mô hình |
| **Final check, nội bộ** | Một phần bệnh nhân EyePACS giữ riêng hoàn toàn | RETFound đã thấy EyePACS lúc pretrain, nên phải ghi chú khi so sánh |
| **Final check, ngoài** | Messidor-2, mBRSET, BRSET | Chạy một lần. Với FLAIR, BRSET không sạch (đã thấy lúc pretrain) |

### (f) Code chia ba tập theo bệnh nhân (chưa chạy)

```python
from sklearn.model_selection import GroupShuffleSplit

# df: mỗi dòng một ảnh, có cột patient_id và label
gss = GroupShuffleSplit(n_splits=1, test_size=0.15, random_state=42)
trval_idx, test_idx = next(gss.split(df, groups=df.patient_id))          # tách test trước: FINAL CHECK
trval = df.iloc[trval_idx]
gss2 = GroupShuffleSplit(n_splits=1, test_size=0.15 / 0.85, random_state=42)
tr_idx, va_idx = next(gss2.split(trval, groups=trval.patient_id))        # rồi tách validation: SELECT
train, val, test = trval.iloc[tr_idx], trval.iloc[va_idx], df.iloc[test_idx]

assert not set(train.patient_id) & set(test.patient_id)                   # không bệnh nhân nào nằm ở hai tập
assert not set(val.patient_id) & set(test.patient_id)
for name, d in [("train", train), ("val", val), ("test", test)]:
    d[["patient_id"]].drop_duplicates().to_csv(f"split_{name}.csv", index=False)   # lưu lại để tái lập
```

`GroupShuffleSplit` không giữ tỷ lệ lớp. Nếu có lớp hiếm (DR độ 3–4), dùng `StratifiedGroupKFold` như trong `docs/10`, mục 1.

### (g) Dấu hiệu ba vai trò bị trộn lẫn

- Điểm **validation và test gần như bằng nhau và đều rất cao**, trong khi test ngoài thấp hẳn: có thể validation và test cùng bị rò rỉ, hoặc test đã bị dùng để chọn.
- Kết quả **thay đổi mạnh** khi đổi seed chia tập: tập quá nhỏ, nên cân nhắc nested CV.
- Paper chỉ báo cáo "best epoch" hoặc "best threshold" mà không nói chọn trên tập nào.
- Số cấu hình đã thử rất lớn nhưng không được nhắc tới trong paper.

## 17.4. Training phase

### (a) Những gì được "fit" và fit trên tập nào

**Quy tắc:** mọi thứ **học từ dữ liệu** đều phải học trên **train**, hoặc trên **validation** nếu đó là bước chọn mô hình. Không bao giờ học trên test.

| Thành phần | Fit trên | Ví dụ |
|---|---|---|
| Trọng số mô hình | Train | |
| Thống kê chuẩn hóa | Train | Mean/std cường độ toàn cục (CT kiểu nnU-Net), `StandardScaler` cho dữ liệu bảng |
| Điền giá trị thiếu, chọn đặc trưng, PCA | Train (bên trong từng fold) | `Pipeline` của scikit-learn (`docs/06`, buổi 3) |
| Trọng số lớp, oversampling | Train | |
| Siêu tham số (lr, epoch, độ phân giải…) | Validation | |
| Checkpoint tốt nhất / early stopping | Validation | |
| **Ngưỡng quyết định** (ví dụ ngưỡng cho sensitivity 90%) | Validation | |
| **Calibration** (temperature scaling, Guo et al. 2017) | Validation | `docs/07`, buổi 12 |
| Bộ trích nhãn từ báo cáo, mô hình sinh dữ liệu tổng hợp | Train | Note 12 |

Ngoại lệ hợp lệ: chuẩn hóa **theo từng ca** (z-score từng ca MRI, như BraTS) không học gì từ ca khác, nên áp dụng được ở mọi tập.

### (b) Vòng lặp huấn luyện

Mỗi **epoch** duyệt toàn bộ tập train theo **mini-batch**. Mỗi bước gồm bốn việc:

1. **Forward:** tính dự đoán.
2. **Loss:** so dự đoán với nhãn (cross-entropy, Dice; note 7).
3. **Backward:** tính gradient bằng backpropagation (note 11).
4. **Update:** optimizer cập nhật trọng số (SGD, Adam, **AdamW**).

Hết mỗi epoch, đánh giá trên validation, lưu checkpoint nếu tốt hơn, và dừng sớm nếu không cải thiện sau một số epoch (*patience*).

```python
# Vòng lặp huấn luyện tối thiểu (chưa chạy): AMP + AdamW + cosine + early stopping
import torch
from torch.amp import autocast, GradScaler

opt = torch.optim.AdamW(model.parameters(), lr=1e-4, weight_decay=0.05)
sched = torch.optim.lr_scheduler.CosineAnnealingLR(opt, T_max=epochs)
scaler = GradScaler("cuda")
best, bad = -1.0, 0

for epoch in range(epochs):
    model.train()                                    # bật dropout, BatchNorm dùng thống kê batch
    for x, y in train_loader:                        # train_loader có augmentation
        x, y = x.cuda(), y.cuda()
        opt.zero_grad(set_to_none=True)
        with autocast("cuda", dtype=torch.float16):
            loss = loss_fn(model(x), y)
        scaler.scale(loss).backward()
        scaler.step(opt); scaler.update()
    sched.step()

    val_auc = evaluate(model, val_loader)            # evaluate() gọi model.eval() bên trong
    if val_auc > best:
        best, bad = val_auc, 0
        torch.save(model.state_dict(), "best.pt")    # chọn checkpoint theo VALIDATION
    else:
        bad += 1
        if bad >= patience:                          # early stopping
            break
```

### (c) Siêu tham số thường gặp

| Siêu tham số | Vai trò | Gợi ý khởi đầu (cần tune) |
|---|---|---|
| Learning rate | Bước cập nhật | 1e-4 đến 5e-4 cho head; nhỏ hơn cho backbone pretrained |
| Warmup | Tăng lr dần trong vài epoch đầu | Giúp ổn định khi batch lớn hoặc khi tinh chỉnh Transformer (Goyal et al. 2017) |
| Lịch lr | Giảm dần lr | Cosine (Loshchilov & Hutter, SGDR) |
| Batch size | Số mẫu mỗi bước | Lớn nhất vừa GPU. Với batch rất nhỏ, BatchNorm không ổn định; dùng GroupNorm/LayerNorm hoặc tích lũy gradient |
| Số epoch, patience | Thời gian huấn luyện | Theo đường cong loss validation |
| Weight decay, dropout, drop path | Điều chuẩn | Note 7, note 12 |
| Độ phân giải đầu vào | Chi tiết ảnh | 224–512 cho 2D; patch 96³–128³ cho 3D |

### (d) Bộ nhớ GPU khi huấn luyện

Bộ nhớ ≈ **tham số** + **gradient** (bằng kích thước tham số) + **trạng thái optimizer** (Adam/AdamW lưu thêm khoảng 2 lần số tham số) + **activation** (tỷ lệ với batch × độ phân giải × độ sâu).

Ví dụ thô: ViT-L (khoảng 300 triệu tham số) ở fp32 tốn khoảng 1,2 GB cho tham số, cộng 1,2 GB gradient và 2,4 GB trạng thái Adam, tức khoảng 4,8 GB **trước khi tính activation**. Khi inference chỉ cần khoảng 1,2 GB tham số, hoặc 0,6 GB ở fp16.

**Cách giảm bộ nhớ** (chi tiết và lệnh cụ thể ở [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md), mục 4.3):

- mixed precision (AMP);
- **tích lũy gradient** (gradient accumulation): cộng gradient qua vài batch nhỏ rồi mới cập nhật;
- gradient checkpointing: tính lại activation thay vì lưu;
- giảm độ phân giải hoặc kích thước patch;
- đóng băng backbone (linear probe) hoặc dùng LoRA.

### (e) Tái lập (reproducibility)

- **Cố định seed** (Python, NumPy, PyTorch, DataLoader worker); bật chế độ deterministic nếu cần. Ngay cả vậy, kết quả trên GPU có thể chênh nhẹ (tài liệu PyTorch, "Reproducibility").
- **Chạy ít nhất 3 seed** và báo cáo mean ± std ([`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md)).
- **Lưu lại:** file chia tập (danh sách patient_id của từng tập), file cấu hình, phiên bản thư viện, commit git, log huấn luyện. Mọi số liệu trong báo cáo phải truy được về log (quy ước trong `README.md` của repo).
- Danh sách kiểm tra tái lập: Pineau et al. (2021, NeurIPS reproducibility program).

### (f) Bẫy của training phase

| Bẫy | Hệ quả | Cách tránh |
|---|---|---|
| Tiền xử lý fit trên toàn bộ dữ liệu | Rò rỉ, kết quả lạc quan | Fit trong train hoặc trong từng fold |
| Chọn checkpoint hoặc ngưỡng theo test | Test không còn độc lập | Chọn trên validation |
| Tune lặp đi lặp lại trên cùng một validation | **Overfit validation** | Giới hạn số lần thử; dùng cross-validation; giữ test riêng |
| Chạy test ngoài nhiều lần rồi chọn kết quả đẹp | Mất ý nghĩa kiểm định ngoài | Chạy **một lần** sau khi khóa cấu hình (`docs/02`, buổi 10) |
| Ảnh của một bệnh nhân ở cả train và val | Validation lạc quan, chọn sai mô hình | Chia theo bệnh nhân |
| So sánh mô hình với công thức huấn luyện khác nhau | So sánh không công bằng | Cùng ngân sách tuning (note 12, mục ConvNeXt) |

Kapoor & Narayanan (*Patterns* 2023) tổng hợp 8 kiểu rò rỉ dữ liệu đã làm hỏng hàng trăm paper ML trong nhiều ngành khoa học.

---

## 17.5. Inference phase

### (a) Chế độ mô hình

```python
model.eval()                       # tắt dropout; BatchNorm dùng running mean/var
with torch.inference_mode():       # không lưu đồ thị gradient: nhanh hơn, ít bộ nhớ
    logits = model(x)
```

**Quên `model.eval()`** là lỗi rất phổ biến: dropout vẫn bật nên dự đoán thay đổi mỗi lần chạy, và BatchNorm dùng thống kê của batch test. Kết quả lúc đó phụ thuộc vào việc ca nào nằm cùng batch.

### (b) Tiền xử lý phải giống hệt lúc train

| Cần giống | Ví dụ lệch thường gặp |
|---|---|
| Thư viện và hàm đọc ảnh | Train dùng PNG đã chuyển đổi sẵn, inference đọc DICOM gốc (khác bit depth, khác cửa sổ, quên đảo MONOCHROME1; note 16) |
| Độ phân giải và cách resize | Resize khác thuật toán nội suy; train có pad còn inference thì không |
| Chuẩn hóa | Dùng mean/std của ImageNet trong khi mô hình train với mean/std riêng (FLAIR, VisionFM; `docs/09`) |
| Cửa sổ HU, hướng không gian, spacing | Không resample ca mới về spacing của tập train |
| Thứ tự kênh, thứ tự chuỗi MRI | Đảo thứ tự T1Gd và FLAIR |
| Thứ tự lớp | Lớp 0 khi train là "bình thường", lúc triển khai lại hiểu là "bệnh" |

**Cách làm tốt:** lưu **cùng một gói** gồm trọng số, file cấu hình tiền xử lý, ngưỡng, nhiệt độ calibration, tên lớp và phiên bản. Dùng **cùng một hàm** `preprocess()` cho cả validation, test và triển khai.

### (c) Hậu xử lý

| Bước | Phân loại | Phân đoạn |
|---|---|---|
| Chuyển logit thành xác suất | Sigmoid (nhị phân, đa nhãn), softmax (đa lớp) | Sigmoid theo vùng (BraTS) hoặc softmax theo voxel |
| Calibration | Chia logit cho nhiệt độ T đã fit trên validation | Ít gặp hơn |
| Ngưỡng | **Ngưỡng chọn trên validation** theo điểm vận hành (ví dụ sensitivity 90% cho sàng lọc); không mặc định 0,5 | Ngưỡng 0,5 hoặc argmax; có thể loại thành phần liên thông nhỏ |
| Gộp | Ảnh → mắt → bệnh nhân (max hoặc mean; note 3) | Ghép các patch: **sliding window có chồng lấn**, thường có trọng số Gaussian (cách làm của nnU-Net) |
| Trả về không gian gốc | | Resample mask về spacing và hướng **của ảnh gốc** (dùng nearest neighbor) |

### (d) Test-time augmentation (TTA)

- Dự đoán trên vài phiên bản biến đổi của cùng ảnh (lật, xoay nhẹ) rồi lấy trung bình. Thường tăng nhẹ hiệu năng, đổi lại thời gian suy luận tăng theo số phiên bản.
- **Phải cố định trước** (không chọn kiểu TTA theo kết quả test), và chỉ dùng phép biến đổi **hợp lệ về giải phẫu**: lật trái–phải có thể sai với X-quang ngực.

### (e) Độ bất định khi suy luận (giới thiệu, chi tiết ở buổi 12)

- **MC dropout** (Gal & Ghahramani 2016): giữ dropout bật lúc inference, chạy nhiều lần, đo độ phân tán của dự đoán.
- **Deep ensemble** (Lakshminarayanan et al. 2017): trung bình nhiều mô hình train với seed khác nhau. Thường tốt cả về độ chính xác lẫn calibration; tốn tài nguyên hơn.
- Dùng độ bất định để **chuyển ca khó cho bác sĩ** thay vì tự động kết luận.

### (f) Hiệu năng suy luận

| Chỉ số | Ý nghĩa | Ví dụ |
|---|---|---|
| Độ trễ (latency) | Thời gian cho một ca | DrAid K221241 báo cáo khoảng 3,83 phút từ lúc ảnh lên PACS đến khi có thông báo, gồm cả truyền ảnh lên cloud (note 10) |
| Thông lượng (throughput) | Số ca mỗi giờ | Quan trọng với sàng lọc diện rộng |
| Tài nguyên | GPU, CPU, bộ nhớ | Phòng khám tuyến cơ sở có thể không có GPU |

**Cách tăng tốc:** chạy fp16 hoặc bf16; gộp batch; xuất sang **ONNX** rồi chạy bằng runtime tối ưu; lượng tử hóa (quantization) sang int8; chưng cất (distillation) sang mô hình nhỏ. **Sau mỗi bước tối ưu, phải kiểm tra lại** kết quả trên tập validation, vì lượng tử hóa có thể làm thay đổi xác suất và lệch ngưỡng đã chọn.

### (g) Inference khi triển khai thật

```
PACS ──(DICOM)──► kiểm tra đầu vào ──► tiền xử lý ──► mô hình ──► hậu xử lý
                    │ đúng modality?                                 │
                    │ đúng tư thế, đủ chất lượng?                    ▼
                    └─► từ chối hoặc chuyển bác sĩ        Kết quả về PACS hoặc worklist
                                                         (đánh dấu ưu tiên, báo cáo, cảnh báo)
                                                                     │
                                         Ghi log ◄───────────────────┘
                                         Theo dõi phân phối đầu vào và đầu ra (drift)
```

- **Kiểm tra đầu vào (input QC):** mô hình chỉ nên chạy trên dữ liệu giống phân phối train: đúng modality, đúng tư thế, ảnh fundus đủ chất lượng. Ca ngoài phân phối (OOD) cần được **từ chối rõ ràng**, không được trả về kết quả "tự tin" một cách im lặng. Rabanser et al. (2019) so sánh các cách phát hiện dataset shift.
- **Theo dõi sau triển khai:** phân phối đầu vào (máy chụp mới, quy trình mới), phân phối điểm số đầu ra, và hiệu năng khi có nhãn về sau (note 4: Finlayson 2021, Pianykh 2020).
- **Mô hình khóa (locked) hay thay đổi:** thiết bị được cấp phép thường là mô hình khóa. Muốn train lại định kỳ thì cần kế hoạch thay đổi được duyệt trước (**PCCP**, note 8).
- **Con người trong vòng lặp:** CADt chỉ sắp xếp ưu tiên, bác sĩ vẫn đọc mọi ca (note 8, 10). Cần lưu ý **automation bias**: bác sĩ tin máy quá mức.
- **Công cụ:** MONAI Deploy (đóng gói ứng dụng AI y tế để chạy trong môi trường lâm sàng).
- Sculley et al. (NeurIPS 2015, "Hidden Technical Debt in Machine Learning Systems"): phần mô hình chỉ là một phần nhỏ của một hệ thống ML thực tế. Phần lớn công sức nằm ở dữ liệu, cấu hình, giám sát và hạ tầng.

### (h) Bẫy của inference phase

| Bẫy | Ví dụ |
|---|---|
| Quên `model.eval()` | Dự đoán không ổn định, phụ thuộc batch |
| Tiền xử lý lệch (training–serving skew) | Mục 17.5(b) |
| Dùng ngưỡng 0,5 mặc định | Sensitivity thấp hơn nhiều so với yêu cầu sàng lọc |
| Không gộp theo đơn vị lâm sàng | Báo cáo theo ảnh trong khi quyết định theo bệnh nhân |
| Chạy trên ca OOD mà không cảnh báo | Ảnh fundus mờ vẫn nhận kết quả "không có DR" với xác suất cao |
| Tối ưu tốc độ mà không kiểm tra lại | Lượng tử hóa làm lệch xác suất |

---

## 17.6. Áp dụng vào đồ án

| Bước | Giai đoạn | Làm gì | Buổi | Ghi ở đâu |
|---|---|---|---|---|
| Chia tập theo bệnh nhân, chọn test ngoài | Trước training | Lưu danh sách patient_id | 3 | `PREREG.md` |
| Fit tiền xử lý, train baseline | Training | Seed cố định, log | 3, 4, 6 | Log, config |
| Chọn siêu tham số, checkpoint, ngưỡng, calibration | Training (validation) | Chỉ dùng validation | 4–12 | Config |
| **Khóa cấu hình** | Ranh giới | Không đổi gì nữa sau bước này | 10 | `PREREG.md` |
| Đánh giá test nội bộ và **test ngoài một lần** | Inference | Cùng hàm `preprocess()`, `model.eval()`, ngưỡng đã khóa | 10 | Bảng kết quả |
| Phân tích nhóm con, calibration, độ bất định | Inference | Trên dự đoán đã lưu, không chạy lại mô hình | 12 | Paper |
| Báo cáo độ trễ, tài nguyên (tùy chọn) | Inference | Đo trên phần cứng mục tiêu | 13–15 | *Discussion* |

**Lưu dự đoán ra file** (mã ca, patient_id, xác suất, nhãn, nhóm con) ngay sau khi chạy test. Mọi phân tích sau đó (bootstrap CI, DeLong, ECE, fairness trong [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md)) đọc từ file này, nên không cần chạy lại mô hình trên test.

### Checklist trước khi chạy test

- [ ] Cấu hình, checkpoint, ngưỡng, nhiệt độ calibration đã được chọn **chỉ dựa trên validation** và đã ghi lại.
- [ ] Hàm tiền xử lý dùng cho test **giống hệt** validation; thống kê chuẩn hóa lấy từ train.
- [ ] `model.eval()` và `torch.inference_mode()`.
- [ ] TTA (nếu có) đã cố định trước.
- [ ] Cách gộp dự đoán theo mắt hoặc bệnh nhân đã định nghĩa trước.
- [ ] Lưu dự đoán ra file kèm phiên bản code và checkpoint.
- [ ] Test ngoài: chỉ chạy **một lần**.

### Code suy luận tối thiểu (chưa chạy)

```python
import json, torch, numpy as np

bundle = json.load(open("inference_config.json"))   # ngưỡng, nhiệt độ T, mean/std, kích thước, tên lớp, phiên bản
model.load_state_dict(torch.load("best.pt", map_location="cpu"))
model.eval()

@torch.inference_mode()
def predict(img):
    x = preprocess(img, bundle)                       # CÙNG hàm với validation/test
    logit = model(x.unsqueeze(0))
    prob = torch.sigmoid(logit / bundle["temperature"]).item()   # calibration bằng temperature scaling
    return prob, prob >= bundle["threshold"]          # ngưỡng chọn trên validation

# Gộp theo bệnh nhân: lấy max xác suất của các ảnh thuộc cùng patient_id (định nghĩa trước khi xem test)
```

---

## 17.7. Liên kết trong repo

- Chia tập, rò rỉ, Pipeline: [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 3; [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md).
- Transfer learning và tinh chỉnh: `docs/06`, buổi 4; tinh chỉnh ConvNeXt, BERT, CLIP: [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md).
- Sliding-window inference cho 3D (code đã chạy): `docs/06`, buổi 5.
- Mixed precision, gradient checkpointing, cache feature, giới hạn GPU Kaggle/Colab: [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md), mục 4.
- Calibration, độ bất định, ensemble: [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md), buổi 10 và 12.
- Quy tắc thực nghiệm, số seed, test ngoài một lần: [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md); [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md).
- Triển khai, drift, PCCP: note 4, note 8.

## 17.8. Tài liệu bổ sung

| Tài liệu | Liên quan | Link |
|---|---|---|
| Prince S.J.D., *Understanding Deep Learning* (2023), chương 6 (huấn luyện), 7 (gradient, khởi tạo), 8 (đo hiệu năng), 9 (điều chuẩn) | Training | <https://udlbook.github.io/udlbook/> |
| Goodfellow I. et al., *Deep Learning* (2016), chương 7 (điều chuẩn), 8 (tối ưu) | Training | <https://www.deeplearningbook.org/> |
| Loshchilov I. & Hutter F., "SGDR: Stochastic Gradient Descent with Warm Restarts," arXiv 1608.03983 | Lịch learning rate cosine | <https://arxiv.org/abs/1608.03983> |
| Loshchilov I. & Hutter F., "Decoupled Weight Decay Regularization" (AdamW), arXiv 1711.05101 | Optimizer | <https://arxiv.org/abs/1711.05101> |
| Goyal P. et al., "Accurate, Large Minibatch SGD: Training ImageNet in 1 Hour," arXiv 1706.02677 | Warmup, quy tắc tăng lr theo batch | <https://arxiv.org/abs/1706.02677> |
| Ioffe S. & Szegedy C., "Batch Normalization," arXiv 1502.03167 | Khác biệt BatchNorm khi train và inference | <https://arxiv.org/abs/1502.03167> |
| Srivastava N. et al., "Dropout: A Simple Way to Prevent Neural Networks from Overfitting," *JMLR* 15 (2014) | Khác biệt dropout khi train và inference | <https://jmlr.org/papers/v15/srivastava14a.html> |
| Guo C. et al., "On Calibration of Modern Neural Networks," ICML 2017, arXiv 1706.04599 | Temperature scaling fit trên validation | <https://arxiv.org/abs/1706.04599> |
| Gal Y. & Ghahramani Z., "Dropout as a Bayesian Approximation," arXiv 1506.02142 | MC dropout | <https://arxiv.org/abs/1506.02142> |
| Lakshminarayanan B. et al., "Simple and Scalable Predictive Uncertainty Estimation using Deep Ensembles," arXiv 1612.01474 | Deep ensemble | <https://arxiv.org/abs/1612.01474> |
| Varma S. & Simon R., "Bias in error estimation when using cross-validation for model selection," *BMC Bioinformatics* 7:91 (2006) | Nested CV; thiên lệch khi chọn và ước lượng trên cùng tập | <https://doi.org/10.1186/1471-2105-7-91> |
| Cawley G.C. & Talbot N.L.C., "On Over-fitting in Model Selection and Subsequent Selection Bias in Performance Evaluation," *JMLR* 11 (2010) | Overfit khi chọn mô hình | <https://jmlr.org/papers/v11/cawley10a.html> |
| Raschka S., "Model Evaluation, Model Selection, and Algorithm Selection in Machine Learning," arXiv 1811.12808 (2018) | Tổng quan holdout, CV, nested CV, kiểm định | <https://arxiv.org/abs/1811.12808> |
| James G. et al., *An Introduction to Statistical Learning*, chương 5 (resampling) và 6 (chọn mô hình, quy tắc một sai số chuẩn) | Select model | <https://www.statlearning.com/> |
| scikit-learn: Cross-validation | `GroupKFold`, `StratifiedGroupKFold`, `GroupShuffleSplit` | <https://scikit-learn.org/stable/modules/cross_validation.html> |
| Kapoor S. & Narayanan A., "Leakage and the reproducibility crisis in machine-learning-based science," *Patterns* 4:100804 (2023) | Các kiểu rò rỉ | <https://doi.org/10.1016/j.patter.2023.100804> |
| Pineau J. et al., "Improving Reproducibility in Machine Learning Research," arXiv 2003.12206 (JMLR 2021) | Checklist tái lập | <https://arxiv.org/abs/2003.12206> |
| Rabanser S. et al., "Failing Loudly: An Empirical Study of Methods for Detecting Dataset Shift," NeurIPS 2019, arXiv 1810.11953 | Phát hiện shift khi triển khai | <https://arxiv.org/abs/1810.11953> |
| Sculley D. et al., "Hidden Technical Debt in Machine Learning Systems," NeurIPS 2015 | Hệ thống ML khi triển khai | <https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html> |
| PyTorch: `Module.eval()` | Chế độ inference | <https://docs.pytorch.org/docs/stable/generated/torch.nn.Module.html#torch.nn.Module.eval> |
| PyTorch: `torch.inference_mode` | Tắt gradient khi inference | <https://docs.pytorch.org/docs/stable/generated/torch.autograd.grad_mode.inference_mode.html> |
| PyTorch: Reproducibility | Seed, chế độ deterministic | <https://docs.pytorch.org/docs/stable/notes/randomness.html> |
| PyTorch: Automatic Mixed Precision | AMP | <https://pytorch.org/docs/stable/amp.html> |
| ONNX | Xuất mô hình cho inference | <https://onnx.ai/> |
| MONAI Deploy (GitHub; trang monai.io không mở được khi kiểm) | Triển khai lâm sàng | <https://github.com/Project-MONAI/monai-deploy> |

## 17.9. Câu hỏi mở

1. Một nhóm thử 200 cấu hình, chọn cấu hình tốt nhất theo validation, rồi báo cáo điểm validation đó trong paper như hiệu năng của mô hình. Vì sao con số này lạc quan? Cần báo cáo con số nào thay thế?
2. Dataset radiomics có 150 bệnh nhân. Bạn chọn holdout 70/15/15 hay nested CV? Vì sao?

3. Một mô hình đạt AUROC 0,92 trên validation nhưng chỉ 0,80 khi chạy lại với batch size 1 trên cùng tập. Nêu hai nguyên nhân có thể liên quan đến chế độ mô hình hoặc tiền xử lý.
4. Vì sao ngưỡng quyết định và nhiệt độ calibration phải fit trên validation chứ không phải trên test? Nếu fit trên test thì kết quả báo cáo bị lệch theo hướng nào?
5. Mô hình phân đoạn 3D train trên patch 128³. Khi suy luận trên cả volume, bạn xử lý thế nào để tránh vết nối giữa các patch?
6. Nhóm muốn chạy mô hình trên laptop không có GPU tại phòng khám. Liệt kê các bước tối ưu inference và cách kiểm tra mô hình sau tối ưu vẫn đạt chất lượng.
7. Một ảnh fundus rất mờ được đưa vào mô hình phân loại DR. Mô hình trả về "không có DR, xác suất 0,97". Lỗi nằm ở giai đoạn nào, và nên thiết kế hệ thống thế nào để tránh?
