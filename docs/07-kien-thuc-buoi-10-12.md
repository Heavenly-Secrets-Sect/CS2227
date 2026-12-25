# Kiến thức cốt lõi buổi 10–12

Ghi chú tự học cho giai đoạn 3 (phương pháp nâng cao) trong [`02-lo-trinh-hoc-tap.md`](02-lo-trinh-hoc-tap.md). Mỗi buổi gồm năm phần:

1. khái niệm và công thức chính;
2. bẫy thường gặp;
3. mã ngắn minh họa;
4. câu trắc nghiệm tự ôn (đáp án ở cuối mỗi buổi);
5. liên hệ với hướng **D1** (fundus foundation model, kèm calibration và fairness), xem [`03-huong-de-tai.md`](03-huong-de-tai.md).

**Cách kiểm chứng.** Mọi con số về dataset và checklist đã được đối chiếu với paper gốc (bản PMC hoặc arXiv abs) ngày **23/12/2026**. Danh sách link nằm ở mục [Nguồn và kiểm chứng](#nguồn-và-kiểm-chứng). Chi tiết nào lấy từ trí nhớ mà chưa mở nguồn thì có ghi "(chưa xác nhận)".

**Về mã.** Các đoạn mã ghi **"đã chạy"** đã được chạy trên CPU trong venv tạm (Python 3.15, torch 2.16.0, timm 1.0.32, peft 0.22.0, scikit-learn 1.10.0), với `pretrained=False` và dữ liệu giả. Đoạn ghi **"chưa chạy"** thì chưa chạy được: MONAI 1.6.2 lỗi khi import với torch 2.16 (`torch.jit.interface`), còn venv dự phòng thì lỗi mạng khi cài.

---

## Buổi 10. Mô hình lai, ensemble, domain shift

### 10.1. Mô hình lai CNN-Transformer (hybrid)

**Ý tưởng chung.**

- CNN có thiên kiến quy nạp (inductive bias) cục bộ và bất biến tịnh tiến, nên học tốt khi ít dữ liệu.
- Transformer có self-attention toàn cục, nắm được quan hệ xa, nhưng cần nhiều dữ liệu hơn.
- Mô hình lai dùng conv ở tầng sớm (độ phân giải cao, đặc trưng cục bộ) và attention ở tầng sâu (độ phân giải thấp, ngữ cảnh toàn cục).

| Mô hình | Loại bài toán | Cách lai | Ghi chú |
|---|---|---|---|
| MobileViT (Mehta & Rastegari, ICLR 2022) | Phân loại, nhẹ | Xen khối MobileNetV2 với khối MobileViT. Khối này dùng conv cho đặc trưng cục bộ, rồi "unfold" thành patch và chạy Transformer cho ngữ cảnh toàn cục | `mobilevit_s` trong timm khoảng 4,9M tham số (đã đếm) |
| CoAtNet (Dai et al., NeurIPS 2021) | Phân loại | Xếp tầng theo kiểu C-C-T-T: hai stage conv (MBConv) rồi hai stage Transformer có relative attention (theo paper, arXiv 2106.04803) | `coatnet_0_rw_224` trong timm khoảng 26,7M tham số (đã đếm) |
| TransUNet (Chen et al., arXiv 2021) | Phân đoạn 2D | Encoder là CNN (ResNet) rồi ViT trên feature map; decoder kiểu U-Net có skip connection. Cấu hình chính là R50-ViT-B/16, tức backbone ResNet-50 (theo repo chính thức Beckschen/TransUNet) | Bản journal *MedIA* 2024 có tên khác, xem `05` |
| UNETR (Hatamizadeh et al., WACV 2022) | Phân đoạn 3D | Encoder ViT thuần; decoder CNN nhận đặc trưng từ nhiều tầng của ViT | Tiền thân của Swin UNETR |
| Swin UNETR (Hatamizadeh et al., BrainLes 2021) | Phân đoạn 3D | Encoder Swin Transformer trích đặc trưng ở **5 độ phân giải**, nối với decoder CNN qua skip connection | Tham gia BraTS 2021 |

**Khi nào hybrid đáng thử?**

- Dữ liệu y khoa vừa và nhỏ (vài nghìn ảnh), nơi ViT thuần thường kém CNN nếu không có pretrain tốt.
- Ảnh độ phân giải cao: attention toàn cục trên patch nhỏ quá đắt, conv giúp giảm độ phân giải trước.
- Phân đoạn: cần cả chi tiết biên (conv) lẫn ngữ cảnh cơ quan (attention).

### 10.2. Kiểm định thống kê khi so sánh mô hình (nhắc lại)

Đề cương buổi 10 có mục này. Phần đã có trong `02` và `05` (Demšar 2006), ở đây chỉ tóm tắt.

| Tình huống | Kiểm định | Ghi chú |
|---|---|---|
| Hai mô hình, cùng test set, so AUROC | DeLong (theo cặp) | Dùng khi hai AUROC tính trên cùng bệnh nhân |
| Hai mô hình, so accuracy hoặc sensitivity | McNemar | Dựa trên các ca hai mô hình bất đồng |
| Metric bất kỳ (ECE, kappa, Dice) | Bootstrap theo cặp, lấy mẫu lại **theo bệnh nhân** | Báo cáo CI 95% của hiệu số |
| Dice theo từng ca | Wilcoxon signed-rank | Phân phối Dice thường lệch |
| Nhiều mô hình trên nhiều dataset | Friedman + post-hoc (Nemenyi) | Theo Demšar 2006 |
| So nhiều cặp | Hiệu chỉnh Holm hoặc Bonferroni | Ghi rõ trong *Methods* |

### 10.3. Ensemble

**Các kiểu chính.**

- **Soft voting:** trung bình xác suất $\bar p(y\mid x)=\frac{1}{M}\sum_{m=1}^{M}p_m(y\mid x)$. Thường tốt hơn hard voting (đa số phiếu).
- **Seed ensemble / deep ensemble:** cùng kiến trúc, khác seed khởi tạo. Đây cũng là cách ước lượng độ bất định (buổi 12).
- **Ensemble khác kiến trúc:** ví dụ CNN + ViT + hybrid. Mô hình càng khác nhau thì lỗi càng ít tương quan, ensemble càng lợi.
- **Ensemble theo fold:** dùng $K$ mô hình từ $K$-fold cross-validation (cách nnU-Net làm).
- **Test-time augmentation (TTA):** trung bình dự đoán trên nhiều phiên bản augment của cùng một ảnh. Lưu ý: viết tắt TTA cũng dùng cho *test-time adaptation* (mục 10.5). Phải ghi rõ khi viết.

**Vì sao ensemble giúp?** Nếu lỗi của các thành viên không tương quan hoàn toàn, trung bình làm giảm phương sai. Ensemble thường cải thiện cả calibration.

### 10.4. Domain shift

Ký hiệu: $P_S$ là phân phối nguồn (train), $P_T$ là phân phối đích (deploy hoặc external test).

| Loại shift | Định nghĩa | Ví dụ y tế |
|---|---|---|
| Covariate shift | $P(x)$ đổi, $P(y\mid x)$ giữ nguyên | Đổi máy chụp fundus, ảnh tối hơn hoặc độ phân giải khác |
| Label shift (prior shift) | $P(y)$ đổi, $P(x\mid y)$ giữ nguyên | Tỷ lệ DR nặng ở bệnh viện tuyến cuối cao hơn chương trình sàng lọc |
| Concept shift | $P(y\mid x)$ đổi | Tiêu chuẩn chẩn đoán hoặc cách chấm điểm thay đổi giữa hai nơi |

**Acquisition shift** là trường hợp covariate shift đặc thù trong y tế, sinh ra từ quá trình thu nhận ảnh:

- hãng máy và model máy (fundus Topcon, Canon, máy cầm tay);
- protocol chụp: trường nhìn 45° hoặc rộng, có giãn đồng tử hay không;
- tham số MRI/CT: từ trường, độ dày lát cắt, kernel tái tạo;
- giải phẫu bệnh: quy trình nhuộm, máy scan slide.

**Shortcut learning.** Mô hình có thể học dấu hiệu của **nơi chụp** thay vì bệnh. Zech et al. 2018 (xem `05`) cho thấy mô hình X-quang phổi khái quát kém sang bệnh viện khác. Nếu tỷ lệ bệnh khác nhau giữa các site, nhận diện được site đã đủ để "đoán" bệnh.

Shortcut learning (phát hiện bằng nhóm con, probe metadata, che vùng ảnh; giảm bằng Group DRO, huấn luyện đối kháng): [`../notes/buoi-01/19-shortcut-learning.md`](../notes/buoi-01/19-shortcut-learning.md).

### 10.5. Domain adaptation và domain generalization

| Khái niệm | Dữ liệu đích lúc train | Ví dụ phương pháp |
|---|---|---|
| Domain adaptation (DA) không giám sát | Có ảnh đích, **không** có nhãn | DANN, căn chỉnh thống kê đặc trưng |
| Domain generalization (DG) | Không có gì từ đích | Augmentation mạnh, train trên nhiều site, chuẩn hóa ảnh |
| Test-time adaptation | Chỉ có batch test lúc suy luận | Tent: cập nhật lớp chuẩn hóa |

**DANN** (Ganin et al., *JMLR* 2016):

- gồm bộ trích đặc trưng $G_f$, bộ phân loại nhãn $G_y$ và bộ phân loại miền $G_d$;
- mục tiêu: $\min_{G_f,G_y}\max_{G_d}\; \mathcal L_y(G_y(G_f(x_s)),y_s)-\lambda\,\mathcal L_d(G_d(G_f(x)),d)$;
- cài đặt bằng **gradient reversal layer**: lan truyền xuôi giữ nguyên, lan truyền ngược nhân gradient với $-\lambda$;
- kết quả: đặc trưng vừa phân loại được bệnh, vừa không phân biệt được miền.

**Tent** (Wang et al., ICLR 2021):

- lúc test, tối thiểu hóa entropy của dự đoán $H(\hat p)=-\sum_c \hat p_c\log\hat p_c$;
- chỉ cập nhật thống kê chuẩn hóa và tham số affine theo kênh (channel-wise affine) của BatchNorm, theo từng batch.

**Augmentation hướng tới DG:**

- **Stain augmentation / normalization** (giải phẫu bệnh): làm nhiễu các kênh màu trong không gian HED, hoặc chuẩn hóa màu nhuộm về một ảnh tham chiếu (ví dụ phương pháp Macenko).
- **Intensity augmentation** (MRI/CT): đổi thang cường độ, gamma, nhiễu, trường bias. MONAI có `RandScaleIntensityd`, `RandAdjustContrastd`, `RandGaussianNoised`, `RandBiasFieldd`.
- **Fundus:** color jitter (độ sáng, tương phản, bão hòa), blur, CLAHE; mô phỏng ảnh chụp thiếu sáng.

### 10.6. Bẫy thường gặp (buổi 10)

- **So hybrid với baseline yếu.** Hybrid có pretrain ImageNet-21k mà CNN chỉ có ImageNet-1k thì so sánh không công bằng. Phải cùng ngân sách tuning và cùng tiền xử lý.
- **Chạy external test nhiều lần** để chọn mô hình. External test chỉ chạy **một lần** sau khi khóa cấu hình. Ensemble cũng phải chọn trên validation.
- **Ensemble nhưng không báo cáo chi phí.** Ensemble 5 mô hình tốn gấp 5 lần lúc suy luận. CLAIM 2024 mục 27 yêu cầu mô tả từng thành viên và cách gộp.
- **Bootstrap theo ảnh thay vì theo bệnh nhân.** Một bệnh nhân có hai mắt hoặc nhiều lần khám. Lấy mẫu theo ảnh làm CI quá hẹp.
- **Dùng nhãn của site đích để tune DA** rồi báo cáo như "không giám sát". Đây là rò rỉ.
- **Nhầm DA với DG.** DANN cần ảnh của site đích. Nếu bài toán là deploy sang site chưa biết thì đó là DG.
- **Tent với batch nhỏ hoặc một lớp áp đảo.** Tối thiểu entropy có thể làm mô hình sụp về một lớp.
- **Gộp hai shift làm một.** Khi label shift đi kèm covariate shift, AUROC có thể ổn nhưng PPV và calibration đổi mạnh. Cần báo cáo tỷ lệ bệnh (prevalence) ở mỗi site.

### 10.7. Mã minh họa (buổi 10)

**(a) Hybrid trong timm, ensemble và DANN.** Đã chạy.

```python
import torch, timm
import torch.nn as nn

# Hybrid: MobileViT và CoAtNet (pretrained=False để chạy offline)
m1 = timm.create_model("mobilevit_s", pretrained=False, num_classes=5)       # ~4,9M tham số
m2 = timm.create_model("coatnet_0_rw_224", pretrained=False, num_classes=5)  # ~26,7M tham số
print(m1(torch.randn(2, 3, 256, 256)).shape, m2(torch.randn(2, 3, 224, 224)).shape)

# Ensemble: soft voting
models = [timm.create_model("resnet18", pretrained=False, num_classes=5).eval() for _ in range(3)]
x = torch.randn(4, 3, 224, 224)
with torch.no_grad():
    p_ens = torch.stack([m(x).softmax(-1) for m in models]).mean(0)   # (B, C)

# DANN: gradient reversal layer
class GradReverse(torch.autograd.Function):
    @staticmethod
    def forward(ctx, x, lambd):
        ctx.lambd = lambd
        return x.view_as(x)
    @staticmethod
    def backward(ctx, g):
        return -ctx.lambd * g, None

feat = nn.Sequential(nn.Flatten(), nn.Linear(3 * 32 * 32, 64), nn.ReLU())
cls_head, dom_head = nn.Linear(64, 5), nn.Linear(64, 2)
xs, ys, xt = torch.randn(8, 3, 32, 32), torch.randint(0, 5, (8,)), torch.randn(8, 3, 32, 32)
fs, ft = feat(xs), feat(xt)
loss_cls = nn.functional.cross_entropy(cls_head(fs), ys)                 # chỉ ảnh nguồn có nhãn
f_all = GradReverse.apply(torch.cat([fs, ft]), 1.0)
d = torch.cat([torch.zeros(8), torch.ones(8)]).long()                    # 0 = nguồn, 1 = đích
loss_dom = nn.functional.cross_entropy(dom_head(f_all), d)
(loss_cls + loss_dom).backward()
```

**(b) Swin UNETR và augmentation cường độ trong MONAI.** Chưa chạy (lỗi tương thích MONAI 1.6.2 với torch 2.16). Chữ ký lớp đã đối chiếu với mã nguồn MONAI 1.6.2: tham số `img_size` không còn. Với MONAI 1.4 trở về trước thì phải truyền thêm `img_size=(96, 96, 96)`.

```python
import torch
from monai.networks.nets import SwinUNETR
from monai.losses import DiceCELoss
from monai.transforms import (Compose, RandScaleIntensityd, RandAdjustContrastd,
                              RandGaussianNoised, RandBiasFieldd)

model = SwinUNETR(in_channels=4, out_channels=3, feature_size=48)   # 4 chuỗi MRI, 3 vùng u
loss_fn = DiceCELoss(sigmoid=True)
x = torch.randn(1, 4, 96, 96, 96)
y = torch.randint(0, 2, (1, 3, 96, 96, 96)).float()
loss = loss_fn(model(x), y)

aug = Compose([
    RandScaleIntensityd(keys="image", factors=0.1, prob=0.5),
    RandAdjustContrastd(keys="image", gamma=(0.7, 1.5), prob=0.3),
    RandGaussianNoised(keys="image", std=0.05, prob=0.2),
    RandBiasFieldd(keys="image", prob=0.2),
])
```

### 10.8. Trắc nghiệm tự ôn (buổi 10)

1. Trong Swin UNETR, encoder Swin trích đặc trưng ở bao nhiêu độ phân giải?
   A. 3 B. 4 C. 5 D. 7
2. Train ở bệnh viện sàng lọc (DR nặng 2%), test ở bệnh viện tuyến cuối (DR nặng 20%), ảnh chụp cùng loại máy. Đây chủ yếu là:
   A. covariate shift B. label shift C. concept shift D. không có shift
3. Gradient reversal layer trong DANN làm gì?
   A. Đảo dấu đầu vào khi lan truyền xuôi
   B. Giữ nguyên lan truyền xuôi, nhân gradient với $-\lambda$ khi lan truyền ngược
   C. Đóng băng bộ trích đặc trưng
   D. Chuẩn hóa đặc trưng của site đích
4. Tent cập nhật những gì lúc test?
   A. Toàn bộ trọng số B. Chỉ head phân loại C. Thống kê và tham số affine của lớp chuẩn hóa D. Không cập nhật gì, chỉ augment
5. Cách so sánh AUROC của hai mô hình trên **cùng** bộ test nào phù hợp nhất?
   A. t-test độc lập B. DeLong theo cặp C. Chi-square D. So hai CI xem có chồng nhau không
6. Phát biểu nào **sai**?
   A. Ensemble thường cải thiện calibration.
   B. DG không dùng dữ liệu của site đích lúc train.
   C. Có thể chọn mô hình tốt nhất dựa trên external test, miễn là báo cáo trung thực.
   D. Bootstrap nên lấy mẫu theo bệnh nhân.

**Đáp án:** 1-C; 2-B; 3-B; 4-C; 5-B; 6-C (chọn mô hình trên external test là rò rỉ).

### 10.9. Liên hệ D1

- **Mô hình so sánh:** thêm một hybrid nhẹ (MobileViT hoặc CoAtNet-0) bên cạnh ResNet/EfficientNet, ViT ImageNet và RETFound. Câu hỏi: inductive bias có bù được việc thiếu pretrain chuyên ngành không?
- **Shift chính của D1:** EyePACS sang Messidor-2, IDRiD, BRSET là **acquisition shift** (máy, quốc gia, protocol) cộng **label shift** (tỷ lệ các mức DR khác nhau). Trong bảng data card, ghi tỷ lệ từng mức DR ở mỗi site.
- **DG rẻ:** color jitter và blur cho fundus. Có thể thêm một ablation có hoặc không có augmentation mạnh.
- **Thống kê:** DeLong cho AUROC; bootstrap theo bệnh nhân cho quadratic kappa và ECE; hiệu chỉnh Holm khi so nhiều mô hình với RETFound.
- **Ensemble:** chỉ dùng như một nhánh phụ (ví dụ ensemble 3 seed của RETFound + LoRA) để đo độ bất định ở buổi 12.

---

## Buổi 11. Học tự giám sát, giám sát yếu, foundation model, vision-language, fusion

### 11.1. Học tự giám sát (self-supervised learning, SSL)

**Ý tưởng.** Tạo nhiệm vụ "giả" từ chính dữ liệu không nhãn để học biểu diễn. Sau đó dùng biểu diễn cho bài toán có ít nhãn.

**(a) Contrastive learning.**

- **SimCLR** (Chen et al., ICML 2020): hai augment của cùng một ảnh là cặp dương; các ảnh khác trong batch là cặp âm. Loss NT-Xent cho cặp $(i,j)$:

$$\ell_{i,j}=-\log\frac{\exp(\mathrm{sim}(z_i,z_j)/\tau)}{\sum_{k=1}^{2N}\mathbb 1_{[k\neq i]}\exp(\mathrm{sim}(z_i,z_k)/\tau)}$$

  với $\mathrm{sim}$ là cosine và $\tau$ là nhiệt độ. Các phát hiện chính của paper: tổ hợp augmentation rất quan trọng; projection head phi tuyến giúp ích; batch lớn và train lâu có lợi.
- **MoCo** (He et al., CVPR 2020): giữ một hàng đợi (queue) embedding làm cặp âm, nên không cần batch lớn. Encoder key cập nhật theo trung bình trượt (momentum): $\theta_k\leftarrow m\,\theta_k+(1-m)\,\theta_q$.

**(b) Masked image modeling.**

- **MAE** (He et al., CVPR 2022): che ngẫu nhiên một tỷ lệ lớn patch, **ví dụ 75%**. Encoder chỉ xử lý các patch nhìn thấy, không có mask token. Decoder nhẹ tái tạo pixel. Loss là MSE trên các patch bị che.

**(c) Self-distillation.**

- **DINO** (Caron et al., ICCV 2021; doi 10.1109/ICCV48922.2021.00951 theo Crossref): "self-distillation with no labels". Student học khớp phân phối đầu ra của teacher. Teacher là trung bình trượt của student. Paper nhấn mạnh vai trò của momentum encoder và multi-crop. Loss: $-\sum P_t(x)\log P_s(x')$ trên các crop khác nhau; teacher có centering và sharpening để tránh sụp.
- **DINOv2** (Oquab et al., 2023): train ViT tới **1B tham số** trên **LVD-142M**, gồm 142 triệu ảnh được chọn lọc tự động từ khoảng 1,2 tỷ ảnh web. Số 142M lấy theo blog Meta và tên dataset; trang abs không ghi con số.

| Họ SSL | Ưu điểm | Nhược điểm trên ảnh y khoa |
|---|---|---|
| Contrastive | Biểu diễn tốt cho linear probe | Augmentation kiểu ảnh tự nhiên (crop, đổi màu) có thể xóa dấu hiệu bệnh nhỏ (vi phình mạch) |
| MAE | Không cần cặp âm; hợp với ViT | Linear probe thường kém, cần fine-tune |
| DINO/DINOv2 | Đặc trưng mạnh khi đóng băng | Pretrain tốn kém; thường dùng lại trọng số có sẵn |

### 11.2. Học giám sát yếu (weakly supervised) và MIL

**Bài toán.** Chỉ có nhãn ở mức ảnh, bệnh nhân hoặc slide; không có nhãn vùng. Ví dụ: whole-slide image (WSI) chỉ có nhãn "ung thư / không ung thư".

**Multiple instance learning (MIL).**

- Một **túi** (bag) $X=\{x_1,\dots,x_K\}$ gồm nhiều **instance** (tile của WSI, lát cắt CT, nhiều ảnh của một mắt).
- Giả định chuẩn: túi dương khi có ít nhất một instance dương.
- Gộp (pooling) phải bất biến hoán vị: max, mean, hoặc attention.
- **Attention MIL** (Ilse et al., ICML 2018): $a_k=\dfrac{\exp\{w^\top\tanh(Vh_k^\top)\}}{\sum_j\exp\{w^\top\tanh(Vh_j^\top)\}}$, $z=\sum_k a_k h_k$. Trọng số $a_k$ cho biết instance nào đóng góp nhiều; paper thử trên hai bộ histopathology.

**Bẫy riêng của MIL:** chia train/test theo **túi và bệnh nhân**, không theo tile. Attention không đồng nghĩa với giải thích nhân quả.

### 11.3. Foundation model y khoa

**RETFound** (Zhou et al., *Nature* 622, 2023):

| Mục | Nội dung (đối chiếu bản PMC) |
|---|---|
| Dữ liệu pretrain | **904.170 ảnh CFP** (ảnh màu đáy mắt) và **736.442 ảnh OCT**, tổng khoảng **1,6 triệu** ảnh không nhãn |
| Nguồn | MEH-MIDAS (Moorfields): 815.468 CFP và 627.133 OCT, từ 37.401 bệnh nhân đái tháo đường. Công khai: 88.702 CFP từ **Kaggle EyePACS** và 109.309 OCT |
| Phương pháp SSL | MAE; encoder ViT-Large (24 block, embedding 1.024); decoder 8 block, embedding 512 |
| Tỷ lệ che | 0,75 cho CFP, 0,85 cho OCT |
| Khởi tạo | Từ trọng số MAE đã pretrain trên ImageNet-1k, rồi pretrain tiếp trên ảnh võng mạc |
| Thích ứng | Bỏ decoder, thêm MLP head, fine-tune 50 epoch (batch 16, label smoothing, cosine LR) |
| Tác vụ | Chẩn đoán bệnh mắt (DR, glaucoma...); tiên lượng (mắt còn lại chuyển AMD thể ướt trong 1 năm); dự đoán bệnh toàn thân từ ảnh mắt ("oculomics": đột quỵ, nhồi máu cơ tim, suy tim, Parkinson trong 3 năm) |

Ghi chú: RETFound có hai mô hình riêng, một cho CFP và một cho OCT (bản PMC: "two separate RETFound models").

**MedSAM** (Ma et al., *Nature Communications* 15, 2024):

- fine-tune từ Segment Anything (SAM) cho ảnh y khoa;
- dữ liệu: **1.570.263 cặp ảnh-mask**, **10 phương thức chụp**, **hơn 30 loại ung thư**;
- prompt bằng hộp bao (bounding box); backbone ViT-B (checkpoint `medsam_vit_b`, khởi tạo từ `sam_vit_b_01ec64.pth`, theo repo bowang-lab/MedSAM).

**BiomedCLIP** (Zhang et al., *NEJM AI* 2025): pretrain trên **PMC-15M**, gồm **15 triệu cặp ảnh-văn bản** từ **4,4 triệu bài báo** khoa học (theo abstract arXiv 2303.00915).

### 11.4. Học tương phản ảnh-văn bản và zero-shot

**CLIP** (Radford et al., ICML 2021):

- train trên **400 triệu cặp (ảnh, văn bản)** từ internet;
- hai encoder, loss InfoNCE đối xứng trên ma trận tương đồng $B\times B$:

$$\mathcal L=\tfrac12\big[\mathrm{CE}(S,\,I)+\mathrm{CE}(S^\top,\,I)\big],\qquad S_{ij}=\frac{\langle \hat u_i,\hat v_j\rangle}{\tau}$$

  trong đó $\hat u_i,\hat v_j$ là embedding ảnh và văn bản đã chuẩn hóa L2, $I$ là nhãn "đường chéo".

**Zero-shot classification:**

1. viết prompt cho mỗi lớp, ví dụ "fundus photograph with severe diabetic retinopathy";
2. mã hóa prompt thành $v_c$;
3. dự đoán $\hat y=\arg\max_c \cos(u,v_c)$.

Kết quả rất nhạy với cách viết prompt. Nên dùng nhiều prompt cho mỗi lớp rồi lấy trung bình (prompt ensemble).

**ConVIRT** (Zhang et al., MLHC 2022):

- tận dụng văn bản mô tả tự nhiên đi kèm ảnh y khoa (ví dụ ảnh X-quang và báo cáo);
- loss tương phản hai chiều giữa hai phương thức; đây là tiền thân y khoa của CLIP;
- trên 4 tác vụ phân loại, chỉ cần **10% dữ liệu có nhãn** so với mô hình khởi tạo ImageNet để đạt kết quả tốt hơn hoặc tương đương.

**GLoRIA** (Huang et al., ICCV 2021): thêm căn chỉnh **cục bộ** giữa từng từ trong báo cáo và vùng ảnh (qua attention), bên cạnh căn chỉnh toàn cục. Điểm mạnh: tốt khi ít nhãn và cho bản đồ attention theo từ.

### 11.5. Fusion đa phương thức

| Kiểu | Cách làm | Ưu | Nhược |
|---|---|---|---|
| Early fusion | Ghép đặc trưng thô (hoặc đặc trưng trích sẵn) rồi đưa vào **một** mô hình | Đơn giản | Khó khi hai phương thức khác chiều hoặc khác thang; nhạy với thiếu dữ liệu |
| Intermediate (joint) fusion | Mỗi phương thức có encoder riêng; ghép embedding rồi train end-to-end | Học được tương tác giữa phương thức | Cần nhiều dữ liệu; một phương thức có thể lấn át |
| Late fusion | Train từng mô hình riêng; gộp **xác suất** (trung bình, stacking) | Bền khi thiếu một phương thức; dễ diễn giải | Không học tương tác sâu |

Huang et al. 2020 (*npj Digital Medicine*, xem `05`) chia ba kiểu early, joint và late fusion; "joint fusion" là kiểu loss được lan truyền ngược vào cả mô hình trích đặc trưng (doi 10.1038/s41746-020-00341-z).

### 11.6. Linear probe, fine-tune và LoRA

| Chế độ | Tham số train | Khi nào dùng | Rủi ro |
|---|---|---|---|
| Linear probe | Chỉ head tuyến tính, backbone đóng băng | Đo chất lượng biểu diễn; rất ít nhãn; GPU yếu | Đánh giá thấp mô hình MAE (vốn cần fine-tune) |
| Full fine-tune | Toàn bộ | Đủ nhãn và GPU | Quá khớp khi ít nhãn; có thể "quên" biểu diễn tổng quát; tốn bộ nhớ |
| LoRA (Hu et al., 2021) | Ma trận hạng thấp chèn vào lớp attention + head | Cân bằng giữa hai chế độ trên; vừa GPU 16 GB | Phải chọn hạng $r$, $\alpha$, các module đích |

**Công thức LoRA.** Với trọng số đóng băng $W_0\in\mathbb R^{d\times k}$:

$$W=W_0+\frac{\alpha}{r}BA,\qquad B\in\mathbb R^{d\times r},\;A\in\mathbb R^{r\times k},\;r\ll\min(d,k)$$

$B$ khởi tạo bằng 0 nên lúc đầu mô hình giống hệt $W_0$. Paper gốc báo cáo LoRA giảm số tham số cần train **10.000 lần** so với fine-tune GPT-3 175B bằng Adam.

**Số tham số thực tế với ViT-L/16 (cỡ của RETFound), 5 lớp đầu ra** (đã đếm bằng mã dưới):

| Chế độ | Tham số train |
|---|---|
| Linear probe | 5.125 |
| LoRA $r=8$ trên `qkv` + head | 791.557 (0,26% của 304,1M) |
| Full fine-tune | 303.306.757 |

### 11.7. Bẫy thường gặp (buổi 11)

- **Rò rỉ do pretrain.** FM có thể đã thấy bộ test lúc pretrain. Ví dụ: FLAIR đã thấy APTOS và IDRiD (xem `03`); RETFound pretrain có **EyePACS** (88.702 CFP). Không dùng EyePACS làm external test cho RETFound.
- **So linear probe của MAE với fine-tune của CNN.** Khác chế độ thì so sánh không công bằng. Báo cáo cả hai chế độ cho mọi mô hình.
- **Tiền xử lý không khớp pretrain.** RETFound và DINOv2 có kích thước đầu vào và mean/std chuẩn hóa riêng. Dùng sai làm giảm hiệu năng một cách âm thầm.
- **Zero-shot "ăn may" do prompt.** Phải cố định bộ prompt **trước** khi nhìn kết quả test và ghi lại trong `PREREG.md`.
- **Low-label lấy mẫu sai.** Tập 1% nhãn phải lấy theo bệnh nhân, giữ tỷ lệ lớp, và lặp nhiều seed. Báo cáo trung bình kèm độ lệch.
- **Fusion bị rò rỉ qua metadata.** Ví dụ biến "khoa khám" hoặc "loại máy" gần như mã hóa nhãn. Cần kiểm tra mô hình chỉ dùng metadata trước.
- **MIL chia theo tile.** Tile của cùng bệnh nhân nằm cả trong train và test.

### 11.8. Mã minh họa (buổi 11)

**(a) Linear probe và LoRA trên ViT bằng timm + peft.** Đã chạy (`pretrained=False`; với RETFound thật thì nạp checkpoint vào ViT-L trước).

```python
import timm
from peft import LoraConfig, get_peft_model

def n_trainable(m): return sum(p.numel() for p in m.parameters() if p.requires_grad)

# Linear probe
vit = timm.create_model("vit_large_patch16_224", pretrained=False, num_classes=5)
for p in vit.parameters(): p.requires_grad = False
for p in vit.get_classifier().parameters(): p.requires_grad = True
print(n_trainable(vit))                       # 5125

# LoRA trên lớp qkv của mọi block; head vẫn train đầy đủ
vit = timm.create_model("vit_large_patch16_224", pretrained=False, num_classes=5)
cfg = LoraConfig(r=8, lora_alpha=16, lora_dropout=0.1,
                 target_modules=["qkv"], modules_to_save=["head"])
lora = get_peft_model(vit, cfg)
lora.print_trainable_parameters()             # trainable params: 791,557 || trainable%: 0.2603
```

**(b) Loss CLIP/ConVIRT, attention MIL và intermediate fusion.** Đã chạy.

```python
import torch, torch.nn as nn, torch.nn.functional as F

def clip_loss(img_emb, txt_emb, tau=0.07):
    img, txt = F.normalize(img_emb, dim=-1), F.normalize(txt_emb, dim=-1)
    logits = img @ txt.t() / tau                     # (B, B)
    target = torch.arange(img.size(0))
    return (F.cross_entropy(logits, target) + F.cross_entropy(logits.t(), target)) / 2

class AttnMIL(nn.Module):                            # Ilse et al. 2018
    def __init__(self, d=512, h=128, n_cls=2):
        super().__init__()
        self.att = nn.Sequential(nn.Linear(d, h), nn.Tanh(), nn.Linear(h, 1))
        self.cls = nn.Linear(d, n_cls)
    def forward(self, bag):                          # bag: (K, d)
        a = torch.softmax(self.att(bag), dim=0)      # (K, 1), tổng bằng 1
        return self.cls((a * bag).sum(0)), a.squeeze(-1)

class Fusion(nn.Module):                             # embedding ảnh + MLP cho tabular
    def __init__(self, d_img=1024, d_tab=6, n_cls=5):
        super().__init__()
        self.tab = nn.Sequential(nn.Linear(d_tab, 32), nn.ReLU())
        self.head = nn.Linear(d_img + 32, n_cls)
    def forward(self, z_img, x_tab):
        return self.head(torch.cat([z_img, self.tab(x_tab)], dim=-1))
```

### 11.9. Trắc nghiệm tự ôn (buổi 11)

1. RETFound được pretrain trên khoảng bao nhiêu ảnh võng mạc không nhãn?
   A. 160 nghìn B. 1,6 triệu C. 16 triệu D. 142 triệu
2. Trong MAE, encoder nhận gì?
   A. Toàn bộ patch, kèm mask token B. Chỉ các patch nhìn thấy C. Chỉ các patch bị che D. Ảnh đã làm mờ
3. Điểm khác chính giữa MoCo và SimCLR là:
   A. MoCo dùng hàng đợi cặp âm và encoder momentum nên không cần batch lớn
   B. MoCo không dùng cặp âm
   C. MoCo tái tạo pixel
   D. MoCo cần văn bản đi kèm
4. Có ảnh fundus, tuổi và HbA1c. Muốn mô hình vẫn chạy khi bệnh nhân thiếu HbA1c và không cần train lại. Kiểu fusion nào thuận nhất?
   A. Early B. Intermediate C. Late D. Không cần fusion
5. Với LoRA, $W=W_0+\frac{\alpha}{r}BA$. Vì sao $B$ khởi tạo bằng 0?
   A. Để giảm bộ nhớ B. Để lúc bắt đầu mô hình trùng với mô hình pretrain C. Để $A$ không cần train D. Để tránh overfitting tuyệt đối
6. MedSAM được train trên khoảng bao nhiêu cặp ảnh-mask?
   A. 15 triệu B. 1,57 triệu C. 400 triệu D. 904 nghìn

**Đáp án:** 1-B; 2-B; 3-A; 4-C; 5-B; 6-B.

### 11.10. Liên hệ D1

- **Thí nghiệm chính** là bảng: {ResNet-50 ImageNet, ViT-L ImageNet, DINOv2, RETFound} × {linear probe, LoRA, full FT} × {1%, 10%, 100% nhãn} × {in-domain, external}.
- **Ma trận rò rỉ pretrain:** lập bảng "FM nào đã thấy dataset nào lúc pretrain". Hiện biết: RETFound có EyePACS; FLAIR có APTOS và IDRiD. Thiết kế D1 train trên EyePACS và test ngoài trên Messidor-2/IDRiD/BRSET thì RETFound không bị rò rỉ test, nhưng FLAIR có (với IDRiD).
- **Chuẩn hóa đầu vào** đúng theo từng FM: ghi kích thước ảnh và mean/std vào file cấu hình.
- **Nhánh D5 (zero-shot/few-shot):** dùng BiomedCLIP hoặc FLAIR với prompt cố định cho các mức DR, so với linear probe k-shot.
- **Fusion (nếu có BRSET):** late fusion ảnh + tuổi/giới/thời gian mắc đái tháo đường. Bộ phân loại chỉ dùng metadata là baseline bắt buộc.

---

## Buổi 12. AI đáng tin cậy và CLAIM 2024

### 12.1. Giải thích mô hình: saliency

**Grad-CAM** (Selvaraju et al., ICCV 2017). Với feature map $A^k$ của tầng conv cuối và điểm số lớp $y^c$ (trước softmax):

$$\alpha_k^c=\frac{1}{Z}\sum_{i,j}\frac{\partial y^c}{\partial A^k_{ij}},\qquad L^c_{\text{Grad-CAM}}=\mathrm{ReLU}\Big(\sum_k\alpha_k^cA^k\Big)$$

Bản đồ có độ phân giải thấp (ví dụ $7\times7$ với ResNet ở 224 px), sau đó phóng to lên kích thước ảnh. Với ViT phải chọn tầng và reshape token thành lưới.

**Integrated Gradients** (Sundararajan et al., ICML 2017, PMLR 70: <https://proceedings.mlr.press/v70/sundararajan17a.html>). Với baseline $x'$ (ví dụ ảnh đen):

$$\mathrm{IG}_i(x)=(x_i-x_i')\int_0^1\frac{\partial F\big(x'+\alpha(x-x')\big)}{\partial x_i}\,d\alpha$$

- thỏa hai tiên đề: **Sensitivity** và **Implementation Invariance**;
- tính chất completeness: $\sum_i\mathrm{IG}_i(x)=F(x)-F(x')$;
- kết quả phụ thuộc mạnh vào chọn baseline. Với fundus, ảnh đen gần giống vùng nền ngoài võng mạc.

**Sanity checks** (Adebayo et al., NeurIPS 2018):

- **Model parameter randomization:** khởi tạo lại ngẫu nhiên trọng số (từ tầng trên xuống). Nếu bản đồ gần như không đổi thì phương pháp không phản ánh mô hình.
- **Data randomization:** train lại trên nhãn xáo trộn. Bản đồ vẫn giống thì nó chỉ phản ánh cấu trúc ảnh (như edge detector).
- Một số phương pháp (ví dụ Guided Backprop) không qua được kiểm tra này.

Saporta et al. 2022 (*Nature Machine Intelligence* 4, doi 10.1038/s42256-022-00536-x) benchmark 7 phương pháp saliency trên X-quang phổi: Grad-CAM định vị tốt nhất, nhưng cả 7 đều kém xa chuẩn của chuyên gia (human benchmark).

### 12.2. t-SNE, UMAP và cạm bẫy diễn giải

- Dùng để chiếu embedding (ví dụ embedding RETFound) xuống 2D, tô màu theo nhãn, site hoặc nhóm con.
- **Cạm bẫy:**
  - kích thước cụm và khoảng cách giữa các cụm **không** có ý nghĩa định lượng;
  - kết quả đổi theo perplexity (t-SNE), `n_neighbors` và `min_dist` (UMAP), và seed;
  - "tách cụm đẹp" không chứng minh mô hình phân loại tốt; nên đo bằng linear probe hoặc kNN;
  - nhiều điểm gần nhau trong 2D có thể xa nhau trong không gian gốc.
- **Cách dùng hữu ích:** tô màu theo **site** hoặc **loại máy**. Nếu embedding tách cụm theo site rõ hơn theo bệnh thì có nguy cơ shortcut và acquisition shift.

### 12.3. Calibration

Mô hình calibrated khi $P(Y=\hat y\mid \hat p=p)=p$: trong các ca mô hình báo 80%, đúng khoảng 80%.

**Công thức.** Chia độ tin cậy (confidence) vào $M$ bin $B_1,\dots,B_M$; $n$ là số mẫu:

$$\mathrm{acc}(B_m)=\frac{1}{|B_m|}\sum_{i\in B_m}\mathbb 1[\hat y_i=y_i],\qquad \mathrm{conf}(B_m)=\frac{1}{|B_m|}\sum_{i\in B_m}\hat p_i$$

$$\mathrm{ECE}=\sum_{m=1}^{M}\frac{|B_m|}{n}\big|\mathrm{acc}(B_m)-\mathrm{conf}(B_m)\big|,\qquad \mathrm{MCE}=\max_m\big|\mathrm{acc}(B_m)-\mathrm{conf}(B_m)\big|$$

$$\text{Brier (nhị phân)}=\frac1n\sum_{i=1}^{n}(p_i-y_i)^2,\qquad \text{Brier (đa lớp)}=\frac1n\sum_i\sum_c(p_{ic}-y_{ic})^2$$

- **Reliability diagram:** trục hoành là confidence trung bình của bin, trục tung là accuracy của bin. Đường chéo là calibration hoàn hảo; dưới đường chéo là quá tự tin.
- **Brier** là quy tắc chấm điểm đúng (proper scoring rule), gộp cả calibration và khả năng phân biệt. ECE thì không.

**Temperature scaling** (Guo et al., ICML 2017):

$$\hat p_i=\mathrm{softmax}(z_i/T),\qquad T^*=\arg\min_{T>0}\;\mathrm{NLL}_{\text{val}}(T)$$

- chỉ một tham số, học trên **validation** (không phải test);
- không đổi argmax, nên **không đổi accuracy**; với bài toán nhị phân (một logit) cũng **không đổi AUROC**. Với đa lớp, AUROC one-vs-rest có thể đổi nhẹ vì $p_c$ không đơn điệu theo $T$ giữa các mẫu;
- $T>1$ làm mềm xác suất (sửa quá tự tin), $T<1$ làm sắc hơn.

Kết quả chạy thử trên dữ liệu giả quá tự tin (mã 12.9): $T\approx3{,}26$; ECE từ 0,155 xuống 0,021; Brier từ 0,197 xuống 0,167; AUROC giữ nguyên 0,8331.

### 12.4. Độ bất định (uncertainty)

| Loại | Nguồn gốc | Giảm được bằng thêm dữ liệu? | Ví dụ fundus |
|---|---|---|---|
| Aleatoric | Nhiễu vốn có của dữ liệu và nhãn | Không | Ảnh mờ, bác sĩ chấm lệch mức DR 1 và 2 |
| Epistemic | Mô hình chưa biết | Có | Ảnh từ máy chụp chưa thấy, bệnh hiếm |

**Phân rã bằng entropy** (với $T$ lần lấy mẫu dự đoán $p^{(t)}$):

$$\underbrace{H\Big[\tfrac1T\sum_t p^{(t)}\Big]}_{\text{tổng}}=\underbrace{\tfrac1T\sum_t H\big[p^{(t)}\big]}_{\text{aleatoric}}+\underbrace{\mathrm{MI}}_{\text{epistemic}}$$

- **MC dropout** (Gal & Ghahramani, ICML 2016): bật dropout lúc suy luận, chạy $T$ lần, lấy trung bình và phương sai.
- **Deep ensembles** (Lakshminarayanan et al., NIPS 2017): train $M$ mạng độc lập; sự bất đồng giữa chúng là thước đo bất định. Paper cho thấy bất định tăng trên dữ liệu ngoài phân phối. Thường tốt hơn MC dropout nhưng tốn gấp $M$ lần.

**Conformal prediction** (tóm tắt theo Angelopoulos & Bates):

1. chọn điểm không phù hợp (nonconformity), ví dụ $s_i=1-\hat p_{y_i}(x_i)$, tính trên tập calibration gồm $n$ mẫu;
2. lấy $\hat q$ là phân vị mức $\lceil (n+1)(1-\alpha)\rceil/n$ của $\{s_i\}$;
3. tập dự đoán $C(x)=\{y:\,1-\hat p_y(x)\le\hat q\}$.

Bảo đảm: $P(Y\in C(X))\ge 1-\alpha$, **nếu** dữ liệu calibration và test hoán đổi được (exchangeable). Khi đổi site thì giả định này dễ bị vỡ. Chạy thử: mục tiêu 90%, coverage đạt 0,904, kích thước tập trung bình 1,40.

### 12.5. Công bằng (fairness)

Ký hiệu $A$ là thuộc tính nhạy cảm (giới, tuổi, chủng tộc, loại máy...), $\hat Y$ là dự đoán nhị phân.

| Tiêu chí | Định nghĩa | Đo chênh lệch |
|---|---|---|
| Demographic parity | $P(\hat Y=1\mid A=a)$ như nhau với mọi $a$ | $\lvert P(\hat Y=1\mid A=0)-P(\hat Y=1\mid A=1)\rvert$ |
| Equalized odds (Hardt et al., 2016) | TPR **và** FPR như nhau giữa các nhóm | $\max(\Delta\mathrm{TPR},\Delta\mathrm{FPR})$ |
| Equal opportunity (Hardt et al., 2016) | Chỉ TPR như nhau | $\Delta\mathrm{TPR}$ |
| Subgroup AUROC gap | AUROC tính riêng từng nhóm | $\max_a\mathrm{AUROC}_a-\min_a\mathrm{AUROC}_a$ |
| ECE gap | ECE tính riêng từng nhóm | Chênh lệch ECE |

- Demographic parity thường **không** hợp với y tế, vì tỷ lệ bệnh thật có thể khác nhau giữa các nhóm.
- **Underdiagnosis** (Seyyed-Kalantari et al., *Nature Medicine* 2021, xem `05`): mô hình X-quang phổi báo "không có bệnh" sai nhiều hơn ở các nhóm vốn ít được phục vụ (under-served), như nữ, bệnh nhân da đen, bảo hiểm Medicaid, bệnh nhân trẻ 0–20 tuổi. Đo bằng FPR của nhãn "No Finding" theo nhóm (*Nat Med* 27, 2021; bản PMC <https://pmc.ncbi.nlm.nih.gov/articles/PMC8674135/>).
- Yang et al. 2024 (*Nature Medicine*, xem `03`): mô hình công bằng nhất trong phân phối train không nhất thiết công bằng nhất khi đổi site (doi 10.1038/s41591-024-03113-4; bản PMC <https://pmc.ncbi.nlm.nih.gov/articles/PMC11485237/>).

### 12.6. Federated learning (FL)

**FedAvg** (McMahan et al., AISTATS 2017): học từ dữ liệu phân tán bằng "trung bình mô hình lặp".

1. server gửi trọng số $w^t$ cho $K$ site;
2. mỗi site $k$ train cục bộ vài epoch trên $n_k$ mẫu, được $w_k^{t+1}$;
3. server gộp: $w^{t+1}=\sum_{k=1}^{K}\frac{n_k}{n}\,w_k^{t+1}$ với $n=\sum_k n_k$.

- **Khó khăn:** dữ liệu non-IID giữa các bệnh viện (khác máy, khác tỷ lệ bệnh); site lớn lấn át; giao tiếp tốn kém.
- **Riêng tư:** FL chỉ không gửi dữ liệu thô. Gradient và trọng số vẫn có thể lộ thông tin. Cần thêm differential privacy hoặc secure aggregation (Kaissis et al. 2020, xem `05`).

### 12.7. CLAIM 2024

Tejani A.S. et al., "Checklist for Artificial Intelligence in Medical Imaging (CLAIM): 2024 Update," *Radiology: Artificial Intelligence* 6(4):e240300, đăng 29/05/2024.

**Điểm chính:**

- **44 mục** (item 1–44), giữ cấu trúc của CLAIM 2020;
- cập nhật qua hai vòng khảo sát Delphi; 72 thành viên hoàn thành cả hai vòng;
- mỗi mục trả lời **Yes / No / Not Applicable (NA)**. Với Yes, ghi số trang và số dòng; với No hoặc NA, giải thích lý do;
- **thuật ngữ:** dùng "reference standard" thay "ground truth" và "gold standard"; dùng "internal testing" và "external testing" thay "validation";
- bỏ mục 11 cũ (định nghĩa phần tử dữ liệu đầu vào và đầu ra, liên kết data dictionary); thêm mục 13 về **tham số thu nhận ảnh**;
- không mở rộng sang nghiên cứu imaging biomarker (radiomics, pathomics).

**Cấu trúc:**

| Phần | Mục | Nội dung chính |
|---|---|---|
| Title / Abstract | 1–2 | Nêu phương pháp AI; tóm tắt thiết kế, dữ liệu, kết quả, khả năng truy cập |
| Introduction | 3–4 | Bối cảnh lâm sàng, vai trò dự kiến của AI; mục tiêu và giả thuyết định trước |
| Methods: Study Design | 5–6 | Hồi cứu hay tiến cứu; mục tiêu, cách dùng dự kiến, loại dự đoán |
| Methods: Data | 7–13 | Nguồn dữ liệu, tiêu chí chọn, tiền xử lý, chọn tập con, khử định danh, xử lý thiếu dữ liệu, **tham số thu nhận ảnh** |
| Methods: Reference Standard | 14–18 | Cách tạo reference standard, lý do chọn, người gán nhãn và trình độ, công cụ gán nhãn, độ biến thiên giữa người gán |
| Methods: Data Partitions | 19–20 | Cách chia train/tuning/test; **mức chia (lý tưởng là theo bệnh nhân)** |
| Methods: Testing Data | 21 | Lý giải kích thước tập test |
| Methods: Model | 22–24 | Kiến trúc; thư viện và phiên bản; khởi tạo tham số, transfer learning |
| Methods: Training | 25–27 | Chi tiết train (augmentation, hyperparameter, dừng sớm); cách chọn mô hình cuối; **ensemble** |
| Methods: Evaluation | 28–34 | Metric; **độ bất định và kiểm định thống kê**; robustness; **phương pháp giải thích và cách kiểm chứng**; internal testing; **external testing hoặc lý do không có**; đăng ký thử nghiệm |
| Results: Data | 35–36 | Lưu đồ bệnh nhân/ca đưa vào và loại ra; đặc điểm nhân khẩu và lâm sàng từng tập |
| Results: Model Performance | 37–39 | Hiệu năng so với reference standard, **kể cả nhóm con**; độ chính xác chẩn đoán kèm CI; phân tích lỗi (confusion matrix, ví dụ lỗi) |
| Discussion | 40–41 | Hạn chế (bias, bất định, khả năng khái quát); ý nghĩa thực tiễn và rào cản |
| Other Information | 42–44 | Protocol đầy đủ; nơi truy cập code, mô hình, dữ liệu; nguồn tài trợ |

Ánh xạ từng mục trong 44 mục vào đồ án D1, các mục phải thiết kế từ đầu, so sánh với STARD-AI/TRIPOD+AI/CLEAR, mẫu điền checklist: [`../notes/buoi-01/20-claim-2024.md`](../notes/buoi-01/20-claim-2024.md).

### 12.8. Bẫy thường gặp (buổi 12)

- **Grad-CAM đẹp nên tin mô hình.** Phải qua sanity check và nên so với vùng tổn thương thật (nếu có mask, như IDRiD).
- **Tune temperature trên test.** $T$ phải học trên validation in-domain. Báo cáo ECE trên cả internal và external test.
- **ECE phụ thuộc số bin.** Ghi rõ số bin (ví dụ 15, chia đều) và cách định nghĩa confidence (top-label hay theo lớp). Báo cáo thêm Brier.
- **ECE thấp nhưng AUROC thấp.** Mô hình luôn đoán tỷ lệ nền có ECE gần 0 mà vô dụng. Calibration không thay được khả năng phân biệt.
- **Nhóm con quá nhỏ.** AUROC của nhóm 30 ca có CI rất rộng. Luôn kèm CI bootstrap và số ca mỗi nhóm.
- **Coi conformal là bảo đảm sau khi đổi site.** Bảo đảm cần exchangeability; khi shift phải kiểm tra lại coverage trên site đích.
- **Kết luận từ t-SNE.** Chỉ dùng như gợi ý định tính, kèm thước đo định lượng.
- **Điền CLAIM vào phút chót.** Nhiều mục (mức chia dữ liệu, kích thước test, phân tích nhóm con) phải được thiết kế từ đầu.

### 12.9. Mã minh họa (buổi 12)

**(a) ECE, MCE, Brier, reliability diagram, temperature scaling.** Đã chạy.

```python
import numpy as np, torch, torch.nn as nn
from sklearn.metrics import roc_auc_score, brier_score_loss
from sklearn.calibration import calibration_curve

def ece_mce(prob_pos, y, n_bins=15):                 # nhị phân, top-label confidence
    conf = np.maximum(prob_pos, 1 - prob_pos)
    acc = ((prob_pos >= 0.5).astype(int) == y).astype(float)
    bins = np.linspace(0, 1, n_bins + 1)
    ece, mce = 0.0, 0.0
    for lo, hi in zip(bins[:-1], bins[1:]):
        m = (conf > lo) & (conf <= hi)
        if m.any():
            gap = abs(acc[m].mean() - conf[m].mean())
            ece += m.mean() * gap
            mce = max(mce, gap)
    return ece, mce

# logit_val, y_val: numpy, lấy từ tập VALIDATION
def fit_temperature(logit_val, y_val):
    z = torch.tensor(logit_val, dtype=torch.float32)
    t = torch.tensor(y_val, dtype=torch.float32)
    logT = torch.zeros(1, requires_grad=True)        # T = exp(logT) > 0
    opt = torch.optim.LBFGS([logT], lr=0.1, max_iter=100)
    def closure():
        opt.zero_grad()
        loss = nn.functional.binary_cross_entropy_with_logits(z / logT.exp(), t)
        loss.backward()
        return loss
    opt.step(closure)
    return logT.exp().item()

# T = fit_temperature(logit_val, y_val)
# p_test = 1 / (1 + np.exp(-logit_test / T))
# ece, mce = ece_mce(p_test, y_test); brier = brier_score_loss(y_test, p_test)
# frac_pos, mean_pred = calibration_curve(y_test, p_test, n_bins=10, strategy="uniform")  # vẽ reliability diagram
```

**(b) Fairness theo nhóm con và split conformal.** Đã chạy.

```python
import numpy as np
from sklearn.metrics import roc_auc_score

def group_rates(y, p, g, thr=0.5):
    yhat = (p >= thr).astype(int)
    out = {}
    for a in np.unique(g):
        m = g == a
        out[a] = dict(n=int(m.sum()),
                      tpr=yhat[m & (y == 1)].mean(), fpr=yhat[m & (y == 0)].mean(),
                      pos_rate=yhat[m].mean(), auroc=roc_auc_score(y[m], p[m]))
    return out   # DP gap = Δpos_rate; EOpp gap = ΔTPR; EOdds gap = max(ΔTPR, ΔFPR)

def split_conformal(P_cal, y_cal, P_test, alpha=0.1):   # P: (n, C) xác suất
    n = len(y_cal)
    s = 1 - P_cal[np.arange(n), y_cal]
    q = np.quantile(s, np.ceil((n + 1) * (1 - alpha)) / n, method="higher")
    return (1 - P_test) <= q                              # mặt nạ tập dự đoán (n_test, C)
```

**(c) Grad-CAM thủ công, MC dropout, FedAvg.** Đã chạy.

```python
import torch, torch.nn as nn, timm

# Grad-CAM bằng hook trên tầng conv cuối của ResNet
model = timm.create_model("resnet18", pretrained=False, num_classes=2).eval()
acts, grads = {}, {}
model.layer4.register_forward_hook(lambda m, i, o: acts.update(a=o))
model.layer4.register_full_backward_hook(lambda m, gi, go: grads.update(g=go[0]))
x = torch.randn(1, 3, 224, 224)
model(x)[0, 1].backward()                                  # điểm số lớp 1 (trước softmax)
w = grads["g"].mean(dim=(2, 3), keepdim=True)              # alpha_k
cam = torch.relu((w * acts["a"]).sum(1))                   # (1, 7, 7)
cam = nn.functional.interpolate(cam[None], size=(224, 224), mode="bilinear")[0]

# MC dropout: bật lại riêng các lớp Dropout lúc suy luận
net = nn.Sequential(nn.Linear(10, 64), nn.ReLU(), nn.Dropout(0.3), nn.Linear(64, 2)).eval()
for mod in net.modules():
    if isinstance(mod, nn.Dropout): mod.train()
xin = torch.randn(5, 10)                                   # cùng một batch cho mọi lần lấy mẫu
with torch.no_grad():
    S = torch.stack([net(xin).softmax(-1) for _ in range(30)])  # (T, B, C)
pm = S.mean(0)
H_total = -(pm * pm.clamp_min(1e-12).log()).sum(-1)
H_alea = -(S * S.clamp_min(1e-12).log()).sum(-1).mean(0)
epistemic = H_total - H_alea                               # mutual information

# FedAvg: trung bình có trọng số theo số mẫu
def fedavg(states, n_samples):
    tot = sum(n_samples)
    return {k: sum(s[k].float() * (ni / tot) for s, ni in zip(states, n_samples)) for k in states[0]}
```

Thư viện có sẵn để dùng thật: Grad-CAM và IG có trong Captum (`captum.attr.LayerGradCam`, `captum.attr.IntegratedGradients`, chưa chạy). MONAI có `monai.visualize.GradCAM` (chưa chạy).

### 12.10. Trắc nghiệm tự ôn (buổi 12)

1. Temperature scaling thay đổi chỉ số nào?
   A. Accuracy B. AUROC C. ECE D. Cả ba
2. Theo Adebayo et al., nếu khởi tạo lại ngẫu nhiên trọng số mà saliency map gần như không đổi, ta kết luận gì?
   A. Mô hình rất bền B. Phương pháp saliency không phản ánh mô hình C. Mô hình đã overfit D. Cần tăng độ phân giải ảnh
3. Equal opportunity yêu cầu điều gì giữa các nhóm?
   A. Tỷ lệ dự đoán dương như nhau B. TPR như nhau C. TPR và FPR như nhau D. AUROC như nhau
4. Ảnh fundus rất mờ do chụp lỗi gây ra bất định chủ yếu loại nào?
   A. Epistemic B. Aleatoric C. Không có bất định D. Label shift
5. CLAIM 2024 có bao nhiêu mục, và khuyến nghị dùng thuật ngữ nào thay "ground truth"?
   A. 42, "gold standard" B. 44, "reference standard" C. 44, "ground truth" vẫn giữ D. 50, "annotation"
6. Trong FedAvg, server gộp mô hình bằng cách nào?
   A. Chọn mô hình của site tốt nhất
   B. Trung bình trọng số, có trọng số theo số mẫu của từng site
   C. Gộp dữ liệu thô về server
   D. Trung bình gradient không trọng số, mỗi bước một lần

**Đáp án:** 1-C; 2-B; 3-B; 4-B; 5-B; 6-B.

### 12.11. Liên hệ D1

- **RQ3 của D1** dùng trực tiếp buổi này: ECE (15 bin), Brier, reliability diagram cho từng mô hình, trên internal test và mỗi external test, trước và sau temperature scaling (học $T$ trên validation EyePACS).
- **Nhóm con:** giới, nhóm tuổi, loại máy (BRSET có metadata; nếu không có BRSET thì dùng ODIR-5K). Báo cáo AUROC gap, ΔTPR (equal opportunity) và ECE gap, kèm CI bootstrap và số ca mỗi nhóm.
- **Underdiagnosis trong DR:** quan trọng nhất là ca DR cần chuyển tuyến (referable DR) bị đoán "bình thường". Đo FNR của lớp referable theo nhóm.
- **Bất định:** ensemble 3 seed của RETFound + LoRA, hoặc MC dropout. Kiểm tra bất định có tăng ở site ngoài không, và có giúp loại các ca sai không (đường cong accuracy theo tỷ lệ ca bị từ chối).
- **Conformal (tùy chọn):** calibrate trên EyePACS và đo coverage trên Messidor-2/IDRiD. Đây là cách minh họa trực quan cho việc giả định exchangeability bị vỡ.
- **Saliency:** Grad-CAM (CNN) và attention/Grad-CAM (ViT) trên ảnh IDRiD có mask tổn thương; chạy sanity check randomization trước khi đưa hình vào paper.
- **t-SNE/UMAP:** tô embedding RETFound và DINOv2 theo site, để xem FM nào ít mã hóa site hơn.
- **CLAIM 2024:** điền ngay trong tuần buổi 12; các mục cần thiết kế sẵn là 13 (thu nhận ảnh), 19–21 (chia dữ liệu, kích thước test), 27 (ensemble), 29 (thống kê), 31 (kiểm chứng giải thích), 33 (external testing), 36–37 (đặc điểm và hiệu năng nhóm con).
- **FL:** không làm trong D1. Có thể nêu trong *Discussion* như hướng tiếp theo, vì dữ liệu fundus phân tán giữa nhiều bệnh viện.

---

## Nguồn và kiểm chứng

Tất cả link dưới đây đã được mở (WebFetch) hoặc tra (WebSearch) ngày **23/12/2026**. Trang nature.com chuyển hướng sang trang đăng nhập và pubs.rsna.org trả về 403, nên dùng bản PMC thay thế.

| Con số / chi tiết | Nguồn đã mở |
|---|---|
| RETFound: 904.170 CFP, 736.442 OCT (~1,6 triệu); MEH-MIDAS 815.468 CFP, 627.133 OCT, 37.401 bệnh nhân; EyePACS 88.702 CFP; 109.309 OCT công khai; MAE, ViT-L 24 block/1.024; decoder 8 block/512; mask 0,75 (CFP) và 0,85 (OCT); khởi tạo từ SSL-ImageNet; fine-tune 50 epoch, batch 16 | <https://pmc.ncbi.nlm.nih.gov/articles/PMC10550819/> (bản PMC của Zhou et al., *Nature* 2023) |
| MedSAM: 1.570.263 cặp ảnh-mask, 10 phương thức, >30 loại ung thư | <https://arxiv.org/abs/2304.12306> |
| BiomedCLIP / PMC-15M: 15 triệu cặp ảnh-văn bản, 4,4 triệu bài báo | <https://arxiv.org/abs/2303.00915> |
| CLAIM 2024: 44 mục, cấu trúc các phần và số mục, Yes/No/NA, "reference standard", "external testing", bỏ mục 11 cũ, thêm mục 13, 72 thành viên Delphi, *Radiol AI* 6(4) e240300, đăng 29/05/2024 | <https://pmc.ncbi.nlm.nih.gov/articles/PMC11304031/> (bản PMC của Tejani et al. 2024, doi 10.1148/ryai.240300). Tìm kiếm phụ: <https://www.equator-network.org/reporting-guidelines/checklist-for-artificial-intelligence-in-medical-imaging-claim-a-guide-for-authors-and-reviewers/> |
| CLIP: 400 triệu cặp (ảnh, văn bản); zero-shot | <https://arxiv.org/abs/2103.00020> |
| MAE: che 75%, encoder chỉ nhận patch nhìn thấy | <https://arxiv.org/abs/2111.06377> |
| DINOv2: ViT 1B tham số; dữ liệu chọn lọc tự động | <https://arxiv.org/abs/2304.07193>. Số 142M (LVD-142M, từ 1,2 tỷ ảnh) theo kết quả WebSearch dẫn bản HTML arXiv <https://arxiv.org/html/2304.07193v1> và blog Meta <https://ai.meta.com/blog/dino-v2-computer-vision-self-supervised-learning/> |
| DINO: self-distillation không nhãn, momentum encoder, multi-crop; ICCV 2021 | <https://arxiv.org/abs/2104.14294>; Crossref doi 10.1109/ICCV48922.2021.00951 |
| SimCLR: ICML 2020; augmentation, projection head, batch lớn | <https://arxiv.org/abs/2002.05709> |
| MoCo: CVPR 2020; queue và encoder trung bình trượt | <https://arxiv.org/abs/1911.05722> |
| ConVIRT: tương phản hai chiều; 10% dữ liệu nhãn trên 4 tác vụ | <https://proceedings.mlr.press/v182/zhang22a.html> |
| Attention MIL: ICML 2018; hai bộ histopathology | <https://arxiv.org/abs/1802.04712> |
| LoRA: ma trận hạng thấp; giảm 10.000 lần tham số train | <https://arxiv.org/abs/2106.09685> |
| DANN: *JMLR* 17 (2016); gradient reversal layer | <https://arxiv.org/abs/1505.07818> |
| Tent: ICLR 2021; tối thiểu entropy, cập nhật affine theo kênh | <https://arxiv.org/abs/2006.10726> |
| Swin UNETR: encoder Swin 5 độ phân giải, decoder CNN, BraTS 2021 | <https://arxiv.org/abs/2201.01266> |
| Integrated Gradients: hai tiên đề Sensitivity và Implementation Invariance; ICML 2017 | <https://arxiv.org/abs/1703.01365>; <https://proceedings.mlr.press/v70/sundararajan17a.html> |
| Equalized odds / equal opportunity: Hardt, Price, Srebro, NeurIPS 2016 (NIPS 29, tr. 3315–3323) | <https://arxiv.org/abs/1610.02413>; <https://papers.nips.cc/paper/6374-equality-of-opportunity-in-supervised-learning> |
| MC dropout: ICML 2016 | <https://arxiv.org/abs/1506.02142> |
| Deep ensembles: NIPS 2017 | <https://arxiv.org/abs/1612.01474> |
| Conformal prediction: bảo đảm không cần giả định phân phối | <https://arxiv.org/abs/2107.07511> (trang abs không ghi công thức phân vị; công thức trong ghi chú là dạng chuẩn của split conformal) |
| FedAvg: AISTATS 2017; iterative model averaging | <https://arxiv.org/abs/1602.05629> |

**Chưa xác nhận trong lần tra này** (lấy từ trí nhớ hoặc từ file `05`, cần kiểm trước khi đưa vào paper):

- chi tiết kiến trúc của MobileViT (CoAtNet C-C-T-T, TransUNet R50-ViT-B/16, MedSAM ViT-B, hai mô hình RETFound CFP/OCT, venue DINO/IG/Hardt, kết quả Saporta/Seyyed-Kalantari/Yang và thuật ngữ "joint fusion" đã xác nhận lại ngày 23/12/2026, xem các mục tương ứng);
- số tham số của `mobilevit_s` (4,9M), `coatnet_0_rw_224` (26,7M) và ViT-L/16 là số **đếm được** trong timm 1.0.32, không phải số công bố trong paper.

**Mã:** các snippet đã chạy trong một venv tạm (đã xóa sau khi tra); chép các khối code ở trên ra file để chạy lại. Đoạn MONAI (10.7b) và các gợi ý Captum chưa chạy.
