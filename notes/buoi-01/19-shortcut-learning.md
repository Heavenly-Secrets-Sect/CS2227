# 19. Shortcut learning (học lối tắt)

Note 4, mục 4.3 đã giới thiệu shortcut learning ở mức tổng quan. Note này đi sâu vào bốn câu hỏi:

- vì sao shortcut xảy ra;
- các loại shortcut trong ảnh y khoa, kèm nghiên cứu cụ thể;
- **cách phát hiện** và **cách giảm**;
- thiết kế thí nghiệm kiểm tra shortcut cho đồ án D1.

Ngày tra: **25/12/2026**. DOI kiểm qua Crossref, arXiv kiểm qua arXiv API. Code **chưa chạy**.

---

## 19.1. Định nghĩa

**Shortcut** là một quy tắc quyết định giúp mô hình đạt kết quả tốt trên dữ liệu chuẩn (train và test cùng phân phối), nhưng **không chuyển được** sang điều kiện khác, vì nó không dựa trên điều ta thật sự muốn mô hình học (Geirhos et al. 2020).

Trong y khoa: mô hình đúng **vì lý do sai**. Nó nhận ra **dấu vết đi kèm bệnh** (máy chụp, dụng cụ, chữ trên phim, bệnh viện), chứ không phải **bản thân bệnh**.

```
         Bệnh thật (Y) ───────────────► Dấu hiệu bệnh trên ảnh   ← điều ta muốn mô hình học
             │
             │ tương quan trong dữ liệu (không phải nhân quả)
             ▼
  Yếu tố gây nhiễu (C): bệnh viện, máy, tư thế, dụng cụ, chữ trên phim
             │
             └──────────────────────► Dấu vết trên ảnh          ← shortcut
```

Khi tương quan giữa C và Y **thay đổi** (sang bệnh viện khác, máy khác, quy trình khác), shortcut không còn đúng và mô hình thất bại. Castro et al. (2020) giải thích hiện tượng này bằng góc nhìn nhân quả.

### Vì sao mô hình chọn shortcut

1. **Thiên hướng chọn lời giải đơn giản** (simplicity bias): mạng nơ-ron ưu tiên đặc trưng dễ học. Một ký hiệu chữ hay một viền ảnh dễ học hơn nhiều so với một tổn thương mờ.
2. **Loss không phân biệt được "đúng vì lý do đúng" với "đúng vì lý do sai"**: cả hai đều làm loss giảm.
3. **Dữ liệu y khoa có nhiều yếu tố gây nhiễu**: ca nặng chụp tại giường (phim AP), ca dương tính đến từ một bệnh viện, ảnh bệnh và ảnh bình thường đến từ hai nguồn khác nhau.
4. **Test cùng phân phối không phát hiện được**: shortcut vẫn đúng trên test nội bộ, nên AUROC nội bộ cao.

---

## 19.2. Các loại shortcut trong ảnh y khoa

| Loại | Ví dụ | Nghiên cứu |
|---|---|---|
| **Bệnh viện, nguồn dữ liệu** | Mô hình nhận ra ảnh đến từ bệnh viện nào; tỷ lệ bệnh khác nhau giữa các bệnh viện | **Zech et al. 2018** (viêm phổi trên CXR) |
| **Nguồn dữ liệu khác nhau cho từng lớp** | Ảnh COVID-19 và ảnh bình thường lấy từ các bộ dữ liệu khác nhau, nên mô hình học khác biệt giữa các bộ thay vì bệnh | **DeGrave et al. 2021**; Roberts et al. 2021 (`docs/05`, mục A) |
| **Chữ, ký hiệu trên ảnh** | Ký hiệu L/R, chữ "portable", logo, nhãn ghi tay | DeGrave 2021 |
| **Dụng cụ y tế** | Ống dẫn lưu màng phổi cho tràn khí màng phổi (tức ca **đã được điều trị**); catheter, ống nội khí quản cho bệnh nặng | **Oakden-Rayner et al. 2020** |
| **Dấu vết của quy trình khám** | Vết bút đánh dấu da trước phẫu thuật | **Winkler et al. 2019** |
| **Đặc điểm riêng của một nguồn ảnh** | Miếng dán màu chỉ có ở ảnh lành tính của một nguồn trong ISIC; mô hình học "có miếng dán thì lành tính" | **Nauta et al. 2021** |
| **Thiết bị, tham số chụp** | Hãng máy, loại máy (máy chụp tại giường), độ phân giải, xử lý ảnh | **Badgeley et al. 2019** |
| **Đặc điểm bệnh nhân và quy trình** | Tuổi, giới, mức ưu tiên của ca chụp | Badgeley 2019; **Jabbour et al. 2020** |
| **Thông tin nhân khẩu học ẩn trong ảnh** | Chủng tộc, giới được mã hóa trong biểu diễn của mô hình | Gichoya 2022; Glocker 2023 (note 4) |
| **Tư thế chụp** | Phim AP (bệnh nhân nặng) so với phim PA | Note 16 |
| **Hành vi của bác sĩ** (dữ liệu bảng) | Số lần xét nghiệm, thời điểm xét nghiệm | Agniel 2018 (note 15) |
| **Yếu tố gây nhiễu trong âm thanh** | Triệu chứng, cách tuyển người tham gia | Coppock 2024 (note 15) |

### Ba nghiên cứu nên đọc kỹ

**(1) Zech et al. (2018, *PLOS Medicine*): mô hình nhận ra bệnh viện.**

- Train CNN phát hiện viêm phổi trên CXR từ nhiều hệ thống bệnh viện.
- Mô hình phân biệt được ảnh đến từ hệ thống nào với độ chính xác rất cao.
- Vì tỷ lệ viêm phổi khác nhau giữa các hệ thống, "nhận ra bệnh viện" trở thành một cách dự đoán bệnh. Hiệu năng giảm khi kiểm định ở hệ thống không có trong train.
- **Bài học:** gộp dữ liệu nhiều bệnh viện mà tỷ lệ bệnh khác nhau có thể **tạo ra** shortcut. Phải kiểm tra theo từng bệnh viện.

**(2) Badgeley et al. (2019, *npj Digital Medicine*): gãy cổ xương đùi.**

- Mô hình dự đoán gãy xương từ X-quang khung chậu đạt hiệu năng tốt.
- Nhưng chỉ cần các biến về **bệnh nhân và quy trình** (tuổi, giới, loại máy, mức ưu tiên của ca chụp…) cũng dự đoán được gãy xương khá tốt, và mô hình ảnh đã học các yếu tố này.
- Khi đánh giá trên tập test được **ghép cặp** (matched) theo các biến gây nhiễu, hiệu năng của mô hình ảnh **giảm mạnh**.
- **Bài học:** luôn so sánh với một **baseline chỉ dùng metadata**, và đánh giá trên tập đã cân bằng yếu tố gây nhiễu.

**(3) DeGrave et al. (2021, *Nature Machine Intelligence*): COVID-19 trên CXR.**

- Nhiều mô hình COVID-19 đầu đại dịch train trên dữ liệu ghép từ nhiều nguồn: ảnh dương tính từ một nguồn, ảnh âm tính từ nguồn khác.
- Dùng saliency và **tạo ảnh phản thực** (counterfactual: thay đổi ảnh để xem mô hình phản ứng thế nào), nhóm tác giả cho thấy mô hình dựa vào vùng **ngoài phổi**, chữ trên phim và đặc điểm của nguồn ảnh.
- Hiệu năng giảm mạnh khi test trên nguồn ngoài.
- **Bài học:** dữ liệu "ghép" từ nhiều nguồn mà mỗi lớp đến từ một nguồn là công thức tạo ra shortcut.

---

## 19.3. Phát hiện shortcut

Không có một phép kiểm tra duy nhất. Nên kết hợp nhiều cách:

| # | Phương pháp | Cách làm | Phát hiện được gì |
|---|---|---|---|
| 1 | **Đánh giá theo nhóm con của yếu tố nghi ngờ** | Tính AUROC riêng theo bệnh viện, camera, tư thế, có hoặc không dụng cụ | Hiệu năng sụp ở nhóm không có dấu vết (ví dụ tràn khí màng phổi **chưa** đặt ống) |
| 2 | **Baseline chỉ dùng metadata** | Train mô hình đơn giản (logistic regression) **chỉ** trên metadata: camera, máy, tư thế, tuổi, giới | Nếu metadata đã dự đoán tốt nhãn thì nguy cơ shortcut cao (Badgeley 2019) |
| 3 | **Dò metadata từ đặc trưng** (probe) | Trích đặc trưng của mô hình, train bộ phân loại tuyến tính dự đoán bệnh viện, camera hoặc giới | Dự đoán được dễ dàng nghĩa là thông tin đó có trong biểu diễn. Điều này **chưa** chứng minh mô hình dùng nó, nhưng là dấu hiệu cảnh báo |
| 4 | **Che hoặc cắt vùng ảnh** (masking, ablation) | Che vùng ngoài phổi, che chữ, chỉ giữ trường nhìn fundus, che dụng cụ | Nếu dự đoán vẫn tốt khi **chỉ còn vùng không chứa bệnh**, mô hình dùng shortcut |
| 5 | **Can thiệp phản thực** (counterfactual) | Thêm hoặc xóa dấu vết (chèn chữ, vẽ ống dẫn lưu, đổi viền ảnh) rồi xem dự đoán thay đổi thế nào | Quan hệ nhân quả giữa dấu vết và dự đoán (DeGrave 2021) |
| 6 | **Saliency có sanity check** | Grad-CAM; kiểm tra bằng mô hình có trọng số xáo trộn (Adebayo 2018) | Gợi ý vùng mô hình chú ý. **Chỉ là gợi ý**, không phải bằng chứng (Ghassemi 2021) |
| 7 | **Test ngoài, test theo thời gian** | Bệnh viện, máy, giai đoạn khác | Shortcut thường không chuyển được sang điều kiện mới |
| 8 | **Tập test cân bằng yếu tố gây nhiễu** | Ghép cặp ca bệnh và ca chứng theo bệnh viện, máy, tư thế | Hiệu năng còn lại khi đã loại ảnh hưởng của yếu tố gây nhiễu |
| 9 | **Shortcut testing** (Brown et al. 2023) | Thay đổi có kiểm soát mức độ mô hình mã hóa thuộc tính nhạy cảm, rồi đo sự thay đổi của fairness | Shortcut theo thuộc tính nhân khẩu học có gây ra bất công hay không |
| 10 | **Ước lượng khả năng khái quát hóa khi chưa có dữ liệu ngoài** (Ong Ly et al. 2024) | Theo phương pháp trong bài | Khi chưa có test ngoài |

**Cách đọc kết quả:**

- Phương pháp 3 (probe) cho kết quả dương tính rất thường xuyên, vì ảnh y khoa chứa nhiều thông tin về máy và bệnh nhân. **Cần kết hợp với 1, 4 hoặc 8** để biết thông tin đó có thực sự được dùng và có gây hại không.
- **Không có shortcut nào được phát hiện không có nghĩa là không có shortcut.** Chỉ có thể kiểm tra những yếu tố đã nghĩ tới.

---

## 19.4. Giảm shortcut

| Mức | Cách làm | Ghi chú |
|---|---|---|
| **Dữ liệu** | Thu thập từ nhiều nguồn; **mỗi lớp phải có ảnh từ mọi nguồn** | Cách hiệu quả nhất. Tránh ghép "ca bệnh từ nguồn A, ca thường từ nguồn B" |
| | Cân bằng hoặc ghép cặp yếu tố gây nhiễu giữa các lớp | Lấy mẫu sao cho tỷ lệ bệnh tương đương giữa các bệnh viện, camera |
| | Xóa dấu vết: cắt vùng quan tâm (phổi, trường nhìn fundus), xóa chữ, inpaint miếng dán | Nauta 2021: xóa miếng dán màu làm giảm phụ thuộc shortcut. Cẩn thận: cắt quá tay có thể mất thông tin bệnh |
| | Chuẩn hóa ảnh giữa các máy (kích thước, màu, cách cắt) | Giảm khác biệt dễ học giữa các nguồn |
| **Huấn luyện** | **Augmentation** làm dấu vết không ổn định: thay đổi màu, độ sáng, nhiễu, nén JPEG | Không loại được dấu vết có cấu trúc như chữ hay dụng cụ |
| | **Group DRO** (Sagawa et al. 2020): tối ưu cho **nhóm tệ nhất** thay vì trung bình | Cần biết nhóm (ví dụ bệnh viện × nhãn) |
| | Đặt lại trọng số mẫu để cân bằng các nhóm | Đơn giản, thường là baseline tốt |
| | **Huấn luyện đối kháng** (adversarial): thêm nhánh dự đoán bệnh viện hoặc máy, và đảo gradient để biểu diễn không chứa thông tin đó (kiểu DANN, buổi 10) | Có thể làm giảm hiệu năng chung |
| | Học bất biến (IRM, Arjovsky et al. 2019) | Lý thuyết hấp dẫn; thực tế không luôn tốt hơn baseline |
| | Pretrain trên dữ liệu đa dạng (foundation model) | Có thể giúp, nhưng **không tự động** loại shortcut; foundation model cũng có thể mã hóa thông tin máy chụp |
| **Đánh giá** | Báo cáo theo nhóm con; test ngoài; tập test cân bằng yếu tố gây nhiễu | Bắt buộc, kể cả khi đã áp dụng biện pháp giảm |

**Lưu ý:** MEDFAIR (Zong et al. 2023, note 4) cho thấy nhiều phương pháp giảm bias phức tạp **không tốt hơn rõ rệt** so với huấn luyện thông thường được tune tốt. Với đồ án, ưu tiên theo thứ tự: **thiết kế dữ liệu tốt**, rồi **đánh giá kỹ**, cuối cùng mới đến phương pháp huấn luyện đặc biệt.

---

## 19.5. Áp dụng cho hướng D1 (fundus)

**Shortcut có thể có trong dữ liệu fundus:**

| Yếu tố | Vì sao có thể tương quan với nhãn DR | Kiểm tra |
|---|---|---|
| **Camera, hãng máy** | Mỗi chương trình sàng lọc dùng camera khác nhau và có tỷ lệ bệnh khác nhau | AUROC theo camera; probe dự đoán camera từ đặc trưng; train trên camera A, test trên camera B (BRSET có thông tin máy) |
| **Kích thước ảnh, viền tròn, cách cắt** | Khác nhau giữa camera và giữa dataset | Chuẩn hóa cắt trường nhìn (note 16); thử đổi viền rồi xem dự đoán |
| **Chất lượng ảnh** | Mắt bệnh nặng (đục thủy tinh thể, xuất huyết dịch kính) thường cho ảnh mờ hơn | AUROC theo mức chất lượng (EyeQ, note 16) |
| **Mắt trái hay phải, vùng chụp** | Ít có khả năng, nhưng nên kiểm tra | AUROC theo mắt |
| **Tuổi, giới** | Tương quan với thời gian mắc đái tháo đường | Baseline chỉ dùng tuổi và giới (BRSET, mBRSET có metadata) |
| **Dataset gốc** khi gộp nhiều bộ | Mỗi bộ có phân bố nhãn khác nhau | Không gộp các bộ có phân bố nhãn khác hẳn nhau mà không kiểm tra; đánh giá theo bộ |

**Thí nghiệm kiểm tra shortcut gợi ý cho paper D1** (chọn 2–3 thí nghiệm, đưa vào phần phân tích hoặc phụ lục):

1. **Probe camera:** dự đoán camera từ đặc trưng của từng mô hình (CNN ImageNet, RETFound, DINOv2), dùng CV theo bệnh nhân. So sánh xem mô hình nào mã hóa thông tin camera mạnh hơn.
2. **Hiệu năng theo camera** trên test ngoài, kèm CI. Đây chính là trục subgroup của D4.
3. **Che trường nhìn:** chỉ giữ viền đen và nền, xóa võng mạc. Nếu mô hình vẫn dự đoán tốt hơn ngẫu nhiên thì có shortcut từ viền hoặc kích thước ảnh.
4. **Baseline metadata:** logistic regression chỉ dùng tuổi, giới, camera. Báo cáo cạnh mô hình ảnh.

---

## 19.6. Checklist shortcut cho mọi đồ án

- [ ] Liệt kê các yếu tố **có thể tương quan với nhãn nhưng không phải bệnh**: bệnh viện, máy, tư thế, dụng cụ, chữ, chất lượng ảnh, nhân khẩu học.
- [ ] Kiểm tra **mỗi lớp có đến từ mọi nguồn** không, hay mỗi lớp từ một nguồn.
- [ ] So sánh tỷ lệ bệnh giữa các nguồn.
- [ ] Có **baseline chỉ dùng metadata**.
- [ ] Đánh giá **theo nhóm con** của từng yếu tố nghi ngờ, kèm CI.
- [ ] Ít nhất một **thí nghiệm che vùng** hoặc **can thiệp phản thực**.
- [ ] Saliency chỉ dùng như gợi ý, có sanity check.
- [ ] Có **test ngoài**.
- [ ] Ghi các shortcut đã kiểm tra, và các shortcut **chưa** kiểm tra được, vào *Limitations*.

---

## 19.7. Code minh họa (chưa chạy)

**(a) Probe: đặc trưng có chứa thông tin camera không?**

```python
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import StratifiedGroupKFold, cross_val_score

# feats: (N, D) đặc trưng đã cache từ mô hình (docs/09, mục 3.2)
# camera: (N,) nhãn camera; patient: (N,) mã bệnh nhân
cv = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=0)
acc = cross_val_score(LogisticRegression(max_iter=2000), feats, camera,
                      groups=patient, cv=cv, scoring="balanced_accuracy")
chance = 1 / len(np.unique(camera))
print(f"probe camera: {acc.mean():.3f} ± {acc.std():.3f} (ngẫu nhiên ≈ {chance:.2f})")
```

**(b) Baseline chỉ dùng metadata.**

```python
from sklearn.metrics import roc_auc_score
# X_meta: one-hot camera + tuổi + giới; chỉ fit trên train, đánh giá trên test (note 17)
meta_model = LogisticRegression(max_iter=2000).fit(X_meta_train, y_train)
print("AUROC chỉ dùng metadata:", roc_auc_score(y_test, meta_model.predict_proba(X_meta_test)[:, 1]))
```

**(c) Che võng mạc, chỉ giữ nền và viền.**

```python
def keep_background_only(img, fov_mask):
    """img: (H, W, 3); fov_mask: True ở vùng võng mạc. Xóa võng mạc, giữ phần còn lại."""
    out = img.copy()
    out[fov_mask] = out[fov_mask].mean(axis=0)     # thay võng mạc bằng màu trung bình
    return out
# Nếu AUROC trên ảnh đã xóa võng mạc vẫn > 0,5 rõ rệt → mô hình dùng tín hiệu ngoài võng mạc
```

---

## 19.8. Liên kết trong repo

- Tổng quan 12 nhóm thách thức, phân tầng ẩn, fairness: [`04-thach-thuc-trien-khai.md`](04-thach-thuc-trien-khai.md).
- Shortcut theo loại ca (AP/PA, dụng cụ, camera, độ dày lát): [`16-bon-loai-ca-anh-cxr-fundus-ct-brats.md`](16-bon-loai-ca-anh-cxr-fundus-ct-brats.md).
- Header DICOM có `View Position`, `Manufacturer`: [`15-dinh-dang-du-lieu-lam-sang.md`](15-dinh-dang-du-lieu-lam-sang.md), mục 15.1.3.
- Đánh giá theo nhóm con, bootstrap CI (code đã chạy): [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md), mục 3 và 7.
- Domain adaptation, DANN (code đã chạy): [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md), buổi 10; saliency và sanity check: buổi 12.
- Cache đặc trưng cho probe: [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md), mục 3.2.

## 19.9. Tài liệu bổ sung

| Tài liệu | Nội dung | Link |
|---|---|---|
| Geirhos R. et al., "Shortcut learning in deep neural networks," *Nat. Mach. Intell.* 2:665–673 (2020) | Định nghĩa và khung tổng quát | <https://doi.org/10.1038/s42256-020-00257-z> |
| Zech J.R. et al., *PLOS Medicine* 15 (2018) | Mô hình nhận ra bệnh viện | <https://doi.org/10.1371/journal.pmed.1002683> |
| Badgeley M.A. et al., "Deep learning predicts hip fracture using confounding patient and healthcare variables," *npj Digit. Med.* 2:31 (2019) | Yếu tố gây nhiễu từ bệnh nhân và quy trình; tập test ghép cặp | <https://doi.org/10.1038/s41746-019-0105-1> |
| DeGrave A.J. et al., "AI for radiographic COVID-19 detection selects shortcuts over signal," *Nat. Mach. Intell.* 3:610–619 (2021) | Can thiệp phản thực, dữ liệu ghép nhiều nguồn | <https://doi.org/10.1038/s42256-021-00338-7> |
| Oakden-Rayner L. et al., ACM CHIL 2020 | Phân tầng ẩn, ống dẫn lưu | <https://doi.org/10.1145/3368555.3384468> |
| Winkler J.K. et al., *JAMA Dermatology* 155:1135 (2019) | Vết bút đánh dấu da | <https://doi.org/10.1001/jamadermatol.2019.1735> |
| Nauta M. et al., "Uncovering and Correcting Shortcut Learning in Machine Learning Models for Skin Cancer Diagnosis," *Diagnostics* 12:40 (2021) | Miếng dán màu trong ISIC; phát hiện và sửa | <https://doi.org/10.3390/diagnostics12010040> |
| Jabbour S. et al., "Deep Learning Applied to Chest X-Rays: Exploiting and Preventing Shortcuts," MLHC 2020, PMLR 126 | Shortcut từ đặc điểm bệnh nhân trên CXR và cách giảm | <https://proceedings.mlr.press/v126/jabbour20a.html> |
| Castro D.C. et al., "Causality matters in medical imaging," *Nat. Commun.* 11:3673 (2020) | Góc nhìn nhân quả | <https://doi.org/10.1038/s41467-020-17478-w> |
| Banerjee I. et al., "'Shortcuts' Causing Bias in Radiology Artificial Intelligence: Causes, Evaluation, and Mitigation," *J. Am. Coll. Radiol.* 20:842–851 (2023) | Tổng quan shortcut trong chẩn đoán hình ảnh | <https://doi.org/10.1016/j.jacr.2023.06.025> |
| Brown A. et al., "Detecting shortcut learning for fair medical AI using shortcut testing," *Nat. Commun.* 14:4314 (2023) | Shortcut testing, nối với fairness | <https://doi.org/10.1038/s41467-023-39902-7> |
| Ong Ly C. et al., *npj Digit. Med.* 7:124 (2024) | Ước lượng khái quát hóa khi chưa có dữ liệu ngoài | <https://doi.org/10.1038/s41746-024-01118-4> |
| Sagawa S. et al., "Distributionally Robust Neural Networks for Group Shifts," ICLR 2020, arXiv 1911.08731 | Group DRO | <https://arxiv.org/abs/1911.08731> |
| Arjovsky M. et al., "Invariant Risk Minimization," arXiv 1907.02893 | Học bất biến | <https://arxiv.org/abs/1907.02893> |
| Gichoya 2022; Glocker 2023; Coppock 2024; Agniel 2018; Adebayo 2018; Ghassemi 2021 | Các nghiên cứu liên quan | Note 4, 15; `docs/05` |

## 19.10. Câu hỏi mở

1. Một dataset CXR có ảnh COVID-19 từ bệnh viện A và ảnh bình thường từ bệnh viện B. Mô hình đạt AUROC 0,99. Đề xuất ba thí nghiệm để kiểm tra shortcut.
2. Probe dự đoán được camera từ đặc trưng RETFound với balanced accuracy 0,95. Có thể kết luận RETFound dùng shortcut camera khi phân loại DR không? Cần thêm thí nghiệm nào?
3. Vì sao cắt chỉ giữ vùng phổi trên CXR có thể vừa giảm shortcut vừa làm mất thông tin bệnh? Cho ví dụ bệnh có dấu hiệu nằm ngoài phổi.
4. Group DRO cần biết nhóm. Nếu không có metadata về bệnh viện hay camera thì có thể làm gì?
5. Trong paper D1, bạn sẽ viết gì ở *Limitations* về những shortcut chưa kiểm tra được?
