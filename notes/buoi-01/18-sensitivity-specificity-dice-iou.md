# 18. Sensitivity, specificity và Dice/IoU

Đây là bốn metric gặp nhiều nhất trong môn học:

- **Sensitivity và specificity** cho bài toán **phân loại** (phát hiện có bệnh hay không).
- **Dice và IoU** cho bài toán **phân đoạn** (vẽ đúng vùng tổn thương đến đâu).

Định nghĩa và bảng công thức đã có ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md): buổi 3, mục 3.2 (ma trận nhầm lẫn, PPV theo prevalence) và buổi 5, mục 5.1 (Dice, IoU, HD95, NSD). Code tính metric và bootstrap CI (đã chạy) có ở [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md). Note này bổ sung **trực giác, ví dụ có số liệu, các đánh đổi và các bẫy khi tính toán và báo cáo**.

Mọi con số trong các ví dụ đã được tính lại bằng Python ngày **25/12/2026**.

---

## 18.1. Ma trận nhầm lẫn: điểm xuất phát của mọi metric

|  | **Thật sự có bệnh** | **Thật sự không bệnh** |
|---|---|---|
| **Mô hình nói có bệnh** | TP (dương thật) | FP (dương giả): báo động nhầm |
| **Mô hình nói không bệnh** | FN (âm giả): **bỏ sót** | TN (âm thật) |

- **Sensitivity** (độ nhạy, recall, TPR) = TP / (TP + FN). Trong số **người có bệnh**, mô hình bắt được bao nhiêu?
- **Specificity** (độ đặc hiệu, TNR) = TN / (TN + FP). Trong số **người không bệnh**, mô hình xác nhận đúng bao nhiêu?

Hai metric này được tính **theo cột** (theo tình trạng thật), nên **không phụ thuộc tỷ lệ bệnh** trong tập dữ liệu. Ngược lại, PPV và NPV được tính **theo hàng** (theo dự đoán), nên **phụ thuộc tỷ lệ bệnh**.

### Ví dụ: sàng lọc DR cho 1.000 người

Giả sử tỷ lệ referable DR là 10% (100 người), mô hình có sensitivity 90% và specificity 80%:

|  | Có referable DR (100) | Không (900) | Tổng |
|---|---|---|---|
| Mô hình: chuyển tuyến | TP = 90 | FP = 180 | 270 |
| Mô hình: không chuyển | FN = 10 | TN = 720 | 730 |

| Metric | Giá trị | Đọc như thế nào |
|---|---|---|
| Sensitivity | 90/100 = **90%** | Bỏ sót 10 người có bệnh |
| Specificity | 720/900 = **80%** | 180 người khỏe bị chuyển tuyến không cần thiết |
| PPV | 90/270 = **33,3%** | Trong số người bị chuyển tuyến, chỉ 1/3 thật sự có bệnh |
| NPV | 720/730 = **98,6%** | Người được kết luận "không bệnh" gần như chắc chắn không bệnh |
| Accuracy | 810/1.000 = 81% | Ít thông tin khi lớp mất cân bằng |
| Balanced accuracy | (90% + 80%)/2 = 85% | |
| F1 | 48,6% | Trung bình điều hòa của PPV và sensitivity |
| Youden J | 0,90 + 0,80 − 1 = 0,70 | |
| LR+ | 0,90 / 0,20 = **4,5** | Kết quả dương làm tăng odds có bệnh lên 4,5 lần |
| LR− | 0,10 / 0,80 = **0,125** | Kết quả âm làm giảm odds có bệnh xuống còn 1/8 |

---

## 18.2. Sensitivity và specificity: trực giác và đánh đổi

### Đánh đổi qua ngưỡng

Mô hình trả về **xác suất**; chọn **ngưỡng** sẽ quyết định sensitivity và specificity:

- **Hạ ngưỡng:** gọi "có bệnh" nhiều hơn, nên sensitivity tăng và specificity giảm.
- **Nâng ngưỡng:** ngược lại.
- **Đường ROC** vẽ sensitivity (trục y) theo 1 − specificity (trục x) tại mọi ngưỡng. **AUROC** tóm tắt cả đường thành một số, nhưng **không cho biết mô hình sẽ hoạt động thế nào tại ngưỡng thực sự dùng**.

### Chọn ngưỡng theo mục đích lâm sàng

| Mục đích | Ưu tiên | Lý do | Ví dụ |
|---|---|---|---|
| **Sàng lọc, loại trừ bệnh** | **Sensitivity cao** | Bỏ sót nguy hiểm hơn báo động nhầm; người dương tính sẽ được khám lại | Sàng lọc DR, sàng lọc ung thư vú |
| **Xác định bệnh** trước can thiệp xâm lấn hoặc tốn kém | **Specificity cao** | Dương giả dẫn tới sinh thiết hoặc phẫu thuật không cần thiết | Chẩn đoán trước phẫu thuật |
| Phân luồng (CADt) | Sensitivity cao, chấp nhận nhiều cảnh báo | Bác sĩ vẫn đọc mọi ca; chỉ thay đổi thứ tự | DrAid, VinDr-Mammo (note 9, 10) |

Hai câu nhớ thường dùng trong y khoa (Altman & Bland 1994):

- **SnNout:** test có **Sn**ensitivity cao mà cho kết quả **N**egative thì giúp loại trừ (**out**) bệnh.
- **SpPin:** test có **Sp**ecificity cao mà cho kết quả **P**ositive thì giúp xác định (**in**) bệnh.

### Báo cáo đúng

- Báo cáo **sensitivity tại specificity cố định** (hoặc ngược lại), với **ngưỡng chọn trên validation** (note 17, mục 17.3).
- **Không chọn ngưỡng trên test**, vì như vậy sẽ thổi phồng cả hai metric.
- Kèm **khoảng tin cậy**. Với tỷ lệ, có thể dùng **khoảng Wilson**: 90/100 cho 95% CI khoảng [82,6%; 94,5%], còn 9/10 cho [59,6%; 98,2%]. Cùng là "90%" nhưng **10 ca dương** cho CI rất rộng. Với dữ liệu nhiều ảnh mỗi bệnh nhân, dùng **bootstrap theo bệnh nhân** (`docs/10`).

**Ví dụ trong các nghiên cứu ở note 1 và note 8:**

- **IDx-DR** (Abràmoff 2018): đặt trước ngưỡng thành công cho thử nghiệm là sensitivity > 85% và specificity > 82,5%. Kết quả đạt **87,2%** và **90,7%**. Đây là cách làm đúng: **định trước tiêu chí**, rồi mới đánh giá.
- **VinDr-Mammo** (K233108, note 9): trên tập Việt Nam, sensitivity 0,906 và specificity 0,911.
- **MASAI** (note 1): sensitivity sàng lọc tăng từ 74% lên 81% khi có AI hỗ trợ.

### Bẫy

| Bẫy | Giải thích |
|---|---|
| **Sensitivity và specificity không hoàn toàn bất biến** | Chúng không phụ thuộc tỷ lệ bệnh, nhưng **phụ thuộc phổ bệnh** (spectrum): một tập toàn ca nặng cho sensitivity cao hơn tập có nhiều ca nhẹ (Ransohoff & Feinstein 1978). Tập kiểm định được làm giàu bằng ca rõ ràng cho kết quả lạc quan |
| **Đơn vị tính** | Theo ảnh, theo mắt hay theo bệnh nhân cho ra con số khác nhau. Phải ghi rõ (note 3) |
| **Nhiều lớp** | Với phân độ DR 0–4 phải tính sensitivity **cho từng lớp** (one-vs-rest), hoặc dùng QWK cho bài toán thứ bậc |
| **Accuracy cao nhưng sensitivity bằng 0** | Tỷ lệ bệnh 2% thì mô hình luôn nói "không bệnh" vẫn đạt accuracy 98% (`docs/06`, buổi 1) |

---

## 18.3. Tỷ lệ bệnh làm thay đổi PPV và NPV

PPV = Sens·π / (Sens·π + (1 − Spec)·(1 − π)), với π là tỷ lệ bệnh (prevalence).

| Prevalence π | Sens 90%, Spec 90% | | Sens 90%, Spec 80% | |
|---|---|---|---|---|
| | PPV | NPV | PPV | NPV |
| 50% (tập test cân bằng) | 90,0% | 90,0% | 81,8% | 88,9% |
| 20% | 69,2% | 97,3% | 52,9% | 97,0% |
| 10% | 50,0% | 98,8% | 33,3% | 98,6% |
| 1% | 8,3% | 99,9% | 4,3% | 99,9% |
| 0,5% (gần sàng lọc ung thư vú) | 4,3% | 99,9% | 2,2% | 99,9% |

**Bài học:**

- Tập kiểm định được làm giàu (25–42% dương tính như các hồ sơ FDA ở note 9, 10) cho **PPV rất khác** so với khi triển khai thật.
- Ở tỷ lệ bệnh thấp, ngay cả mô hình tốt cũng tạo ra **nhiều cảnh báo nhầm hơn ca đúng**.
- Vì vậy báo cáo **sensitivity và specificity** (chuyển được giữa các quần thể), cùng với PPV và NPV **ở tỷ lệ bệnh của quần thể mục tiêu**.

**Likelihood ratio** dùng được khi muốn cập nhật xác suất theo tỷ lệ bệnh của từng nơi: odds sau = odds trước × LR (Deeks & Altman 2004).

---

## 18.4. Dice và IoU

### Định nghĩa trên tập hợp

A là vùng dự đoán, B là vùng thật (ground truth):

- **Dice** = 2|A ∩ B| / (|A| + |B|) = 2TP / (2TP + FP + FN)
- **IoU** (Jaccard) = |A ∩ B| / |A ∪ B| = TP / (TP + FP + FN)

Cả hai đều nằm trong [0, 1], bằng 1 khi trùng khớp hoàn toàn và bằng 0 khi không chồng lấn.

### Quan hệ giữa hai metric

- **Dice = 2·IoU / (1 + IoU)** và **IoU = Dice / (2 − Dice)**. Hai metric biến đổi được qua lại, nên trên **một ca**, xếp hạng mô hình theo Dice hay theo IoU là như nhau.
- **IoU ≤ Dice** và IoU phạt sai lệch nặng hơn. Không so sánh Dice của paper này với IoU của paper khác.
- Sau khi **lấy trung bình nhiều ca**, mean Dice và mean IoU **có thể xếp hạng mô hình khác nhau**, vì quan hệ giữa chúng không tuyến tính.

### Dice chính là F1 ở mức voxel

Dice = 2·PPV·Sens / (PPV + Sens), trong đó sensitivity và PPV được tính **theo voxel**. Vì vậy Dice nối thẳng với sensitivity ở mục 18.2.

**Ví dụ:** vùng thật có 100 voxel; mô hình dự đoán 90 voxel, trong đó 80 voxel trùng.

| | Giá trị |
|---|---|
| TP / FP / FN | 80 / 10 / 20 |
| Sensitivity theo voxel | 80/100 = 0,80 |
| PPV theo voxel | 80/90 = 0,889 |
| **Dice** | 160/190 = **0,842** (bằng F1 của 0,80 và 0,889) |
| **IoU** | 80/110 = **0,727** |
| Kiểm tra | 2 × 0,727 / 1,727 = 0,842 |

### Vì sao không dùng accuracy hay specificity theo voxel cho phân đoạn

Một volume BraTS có 240 × 240 × 155 ≈ **8,9 triệu voxel**. Giả sử khối u có 50.000 voxel và mô hình vẽ thừa 5.000 voxel. Specificity theo voxel vẫn đạt **0,99944**, vì TN (nền) rất lớn. Dice và IoU **không dùng TN**, nên phản ánh đúng chất lượng vùng tổn thương.

---

## 18.5. Bẫy khi tính và báo cáo Dice/IoU

### (a) Vật thể nhỏ rất nhạy với sai số

Cùng **bỏ sót 10 voxel**:

| Kích thước vùng thật | Dice | IoU |
|---|---|---|
| 20 voxel (tổn thương nhỏ) | **0,667** | 0,500 |
| 1.000 voxel (khối lớn) | **0,995** | 0,990 |

Tổn thương nhỏ (vi phình mạch, nốt phổi nhỏ, di căn não nhỏ) thường có Dice thấp dù mô hình "gần đúng". Nên báo cáo thêm **metric biên** (HD95, NSD) và **metric theo tổn thương** (phát hiện được bao nhiêu tổn thương), theo khuyến nghị của Metrics Reloaded (Maier-Hein et al. 2024; Reinke et al. 2024).

### (b) Trung bình theo ca hay gộp toàn bộ

Hai ca: ca A có khối lớn và được phân đoạn tốt; ca B có khối nhỏ và bị bỏ sót gần hết.

| | TP | FP | FN | Dice |
|---|---|---|---|---|
| Ca A | 950 | 50 | 50 | 0,950 |
| Ca B | 2 | 0 | 8 | 0,333 |
| **Trung bình theo ca** (mean per-case) | | | | **0,642** |
| **Gộp toàn bộ** (global, cộng TP/FP/FN của mọi ca) | 952 | 50 | 58 | **0,946** |

Gộp toàn bộ để khối lớn **che mất** ca thất bại. Cách chuẩn trong phân đoạn y khoa (BraTS, nnU-Net) là **tính Dice cho từng ca rồi lấy trung bình**, kèm **phân phối** (boxplot) và trung vị. Phải ghi rõ đã dùng cách nào; khác cách tính thì không so sánh được với paper khác. Tính Dice trên **batch** cũng là một dạng gộp, nên không nên dùng để báo cáo (`docs/06`, buổi 5).

### (c) Vùng thật rỗng

Khi vùng thật **rỗng** (ví dụ ca BraTS không có ET):

| Dự đoán | Dice theo công thức | Quy ước thường dùng |
|---|---|---|
| Cũng rỗng | 0/0, không xác định | Thường gán **1** (mô hình đúng là không có gì) |
| Có vài voxel | 0 | 0: mô hình báo nhầm |

Cách gán ảnh hưởng **rất mạnh** tới Dice trung bình nếu có nhiều ca rỗng. Phải **định trước** quy ước và ghi trong paper. Một số công cụ có tham số riêng cho trường hợp này (ví dụ `ignore_empty` trong `DiceMetric` của MONAI); kiểm tra tài liệu của thư viện đang dùng.

### (d) Nhiều lớp và nhiều vùng

- Báo cáo **theo từng lớp hoặc từng vùng** (BraTS: ET, TC, WT riêng), không chỉ trung bình.
- Ghi rõ có tính lớp nền (background) không; thường **không tính**, vì nền luôn có Dice gần 1 và làm đẹp con số trung bình.
- Với các vùng lồng nhau (ET ⊂ TC ⊂ WT), tính trên từng vùng nhị phân (`docs/06`, buổi 5).

### (e) Dice loss khác Dice metric

- **Soft Dice loss** dùng **xác suất** (chưa đặt ngưỡng) để có gradient; mẫu số có thể dùng tổng bình phương như V-Net (Milletari et al. 2016).
- **Dice metric** dùng **mask nhị phân** sau khi đặt ngưỡng hoặc argmax.
- Loss thấp không đảm bảo metric cao; luôn tính metric trên mask nhị phân.

### (f) Đánh giá ở đúng không gian

Tính Dice ở **không gian gốc của ảnh** (spacing gốc) hoặc ghi rõ nếu tính ở không gian đã resample. HD95 có đơn vị mm nên phụ thuộc spacing. Resample mask phải dùng nearest neighbor (`docs/06`, buổi 2).

### (g) IoU trong bài toán phát hiện

Trong **phát hiện vật thể** (hộp bao, như VinDr-CXR), IoU được dùng để **quyết định một dự đoán có được tính là TP không**: dự đoán khớp với hộp thật khi IoU vượt một ngưỡng (ví dụ 0,5). Sau đó mới tính precision, recall và mAP, hoặc FROC (sensitivity theo số dương giả mỗi ảnh, như LUNA16; note 16). Ngưỡng IoU phải ghi rõ, vì đổi ngưỡng thì kết quả thay đổi.

---

## 18.6. Chọn metric nào

| Bài toán | Metric chính | Metric kèm theo | Không nên dùng một mình |
|---|---|---|---|
| Sàng lọc nhị phân (referable DR) | AUROC; **sensitivity tại specificity cố định** | Specificity, PPV và NPV ở tỷ lệ bệnh mục tiêu, calibration | Accuracy |
| Lớp dương rất hiếm | AUPRC, sensitivity | PPV, số dương giả trên 1.000 ca | AUROC một mình |
| Phân độ thứ bậc (DR 0–4) | QWK | Sensitivity từng lớp, ma trận nhầm lẫn | Accuracy |
| Phân đoạn vùng lớn | Dice theo ca | HD95, NSD, phân phối Dice | Dice gộp toàn bộ |
| Phân đoạn tổn thương nhỏ hoặc nhiều tổn thương | Dice theo ca **và** sensitivity theo tổn thương | HD95, NSD, số tổn thương bỏ sót và vẽ thừa | Dice một mình |
| Phát hiện (hộp bao) | mAP tại ngưỡng IoU đã ghi rõ, hoặc FROC | Sensitivity tại số dương giả cho trước | |

Công cụ chọn metric có hệ thống: Metrics Reloaded (note 3). Hướng dẫn báo cáo nghiên cứu độ chính xác chẩn đoán: **STARD 2015** (Bossuyt et al.), dùng cùng CLAIM 2024.

---

## 18.7. Code (chưa chạy; code đã chạy ở `docs/06` buổi 5 và `docs/10` mục 2)

```python
import numpy as np
from math import sqrt

def binary_metrics(y_true, y_pred):
    """y_true, y_pred: mảng 0/1. Trả về sens, spec, PPV, NPV."""
    tp = np.sum((y_pred == 1) & (y_true == 1)); fn = np.sum((y_pred == 0) & (y_true == 1))
    tn = np.sum((y_pred == 0) & (y_true == 0)); fp = np.sum((y_pred == 1) & (y_true == 0))
    return dict(sens=tp / (tp + fn), spec=tn / (tn + fp),
                ppv=tp / (tp + fp) if tp + fp else np.nan, npv=tn / (tn + fn) if tn + fn else np.nan,
                tp=tp, fp=fp, tn=tn, fn=fn)

def wilson_ci(k, n, z=1.96):
    """Khoảng Wilson 95% cho tỷ lệ k/n, ví dụ sensitivity = TP/(TP+FN)."""
    p = k / n; c = (p + z * z / (2 * n)) / (1 + z * z / n)
    h = z * sqrt(p * (1 - p) / n + z * z / (4 * n * n)) / (1 + z * z / n)
    return c - h, c + h

def dice_iou(pred, gt, empty_value=1.0):
    """pred, gt: mask bool của MỘT ca. empty_value: quy ước khi cả hai đều rỗng (ghi trong paper)."""
    tp = np.logical_and(pred, gt).sum(); fp = np.logical_and(pred, ~gt).sum(); fn = np.logical_and(~pred, gt).sum()
    if tp + fp + fn == 0:
        return empty_value, empty_value
    return 2 * tp / (2 * tp + fp + fn), tp / (tp + fp + fn)

# Báo cáo phân đoạn: tính theo TỪNG CA rồi lấy trung bình, trung vị, và vẽ boxplot
# per_case = [dice_iou(p, g)[0] for p, g in zip(preds, gts)]
# print(np.mean(per_case), np.median(per_case))
```

---

## 18.8. Liên kết trong repo

- Công thức đầy đủ (PPV, NPV, F1, AUROC, AUPRC), mất cân bằng lớp, CI: `docs/06`, buổi 3, mục 3.2.
- Dice, IoU, HD95, NSD, Dice loss, code NumPy đã chạy: `docs/06`, buổi 5.
- Sensitivity tại specificity cố định, ngưỡng chọn trên validation, QWK, bootstrap, DeLong (code đã chạy): [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md), mục 2–4.
- Chọn metric theo bài toán: [`03-bai-toan-phan-loai-phan-doan.md`](03-bai-toan-phan-loai-phan-doan.md).
- Chọn ngưỡng trên validation, final check trên test: [`17-training-va-inference.md`](17-training-va-inference.md), mục 17.3.
- Thuật ngữ (sensitivity, PPV, prevalence, referable): [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md), mục A.

## 18.9. Tài liệu bổ sung

| Tài liệu | Nội dung | Link |
|---|---|---|
| Altman D.G. & Bland J.M., "Diagnostic tests 1: sensitivity and specificity," *BMJ* 308:1552 (1994) | Định nghĩa kinh điển, ngắn | <https://doi.org/10.1136/bmj.308.6943.1552> |
| Altman D.G. & Bland J.M., "Diagnostic tests 2: predictive values," *BMJ* 309:102 (1994) | PPV, NPV và tỷ lệ bệnh | <https://doi.org/10.1136/bmj.309.6947.102> |
| Deeks J.J. & Altman D.G., "Diagnostic tests 4: likelihood ratios," *BMJ* 329:168–169 (2004) | Likelihood ratio | <https://doi.org/10.1136/bmj.329.7458.168> |
| Ransohoff D.F. & Feinstein A.R., "Problems of Spectrum and Bias in Evaluating the Efficacy of Diagnostic Tests," *NEJM* 299:926–930 (1978) | Sensitivity và specificity thay đổi theo phổ bệnh | <https://doi.org/10.1056/NEJM197810262991705> |
| Bossuyt P.M. et al., "STARD 2015: an updated list of essential items for reporting diagnostic accuracy studies," *BMJ* 351:h5527 (2015) | Hướng dẫn báo cáo nghiên cứu độ chính xác chẩn đoán | <https://doi.org/10.1136/bmj.h5527> |
| Dice L.R., "Measures of the Amount of Ecologic Association Between Species," *Ecology* 26:297–302 (1945) | Bài gốc của hệ số Dice | <https://doi.org/10.2307/1932409> |
| Jaccard P., "The Distribution of the Flora in the Alpine Zone," *New Phytologist* 11:37–50 (1912) | Bài gốc của hệ số Jaccard (IoU) | <https://doi.org/10.1111/j.1469-8137.1912.tb05611.x> |
| Taha A.A. & Hanbury A., "Metrics for evaluating 3D medical image segmentation: analysis, selection, and tool," *BMC Med. Imaging* 15:29 (2015) | So sánh 20 metric phân đoạn | <https://doi.org/10.1186/s12880-015-0068-x> |
| Milletari F. et al., "V-Net: Fully Convolutional Neural Networks for Volumetric Medical Image Segmentation," arXiv 1606.04797 (2016) | Dice loss | <https://arxiv.org/abs/1606.04797> |
| Maier-Hein L. et al., "Metrics reloaded," *Nat. Methods* 21 (2024); Reinke A. et al., "Understanding metric-related pitfalls," *Nat. Methods* 21:182–194 (2024) | Chọn metric và các bẫy | Note 3; `docs/05`, mục A và J |
| Abràmoff M.D. et al. (2018), IDx-DR | Ví dụ đặt trước tiêu chí sensitivity/specificity | Note 1, note 8 |

## 18.10. Câu hỏi tự ôn

1. Mô hình sàng lọc có sensitivity 95% và specificity 85%. Tính PPV khi tỷ lệ bệnh là 30% và khi là 2%. Mô hình có "tốt hơn" ở quần thể đầu không?
2. Vì sao sensitivity và specificity được coi là "không phụ thuộc tỷ lệ bệnh", nhưng vẫn có thể khác nhau giữa hai bệnh viện có cùng tỷ lệ bệnh?
3. Một paper báo cáo sensitivity 92% trên test với ngưỡng "chọn sao cho Youden J lớn nhất trên test". Vấn đề là gì?
4. Dice = 0,80 thì IoU bằng bao nhiêu? Nếu paper A báo Dice 0,85 và paper B báo IoU 0,75, mô hình nào tốt hơn?
5. Dataset có 100 ca, trong đó 30 ca không có ET. Mô hình đúng hoàn toàn với 30 ca này (không dự đoán ET). Dice ET trung bình thay đổi thế nào giữa quy ước "rỗng–rỗng = 1" và "bỏ các ca rỗng"?
6. Vì sao specificity theo voxel gần như luôn > 0,99 trong phân đoạn u não, và vì sao điều đó không nói lên chất lượng mô hình?

**Đáp án gợi ý.**

1. PPV ≈ 73,1% (π = 30%) và ≈ 11,5% (π = 2%). Sensitivity và specificity là như nhau ở cả hai quần thể. PPV khác nhau chỉ vì tỷ lệ bệnh khác nhau, không phải vì mô hình tốt hơn.
2. Do khác **phổ bệnh** (tỷ lệ ca nhẹ và ca nặng), khác máy chụp và khác quy trình gán nhãn.
3. Ngưỡng chọn trên test làm thổi phồng kết quả. Ngưỡng phải chọn trên validation.
4. IoU = 0,8/1,2 ≈ 0,667. IoU 0,75 tương ứng Dice ≈ 0,857, nên B nhỉnh hơn A một chút. Nhưng hai paper khác dataset và khác cách tính trung bình thì không so sánh trực tiếp được.
5. Với quy ước "rỗng–rỗng = 1", 30 ca đóng góp Dice bằng 1, nên trung bình **tăng** so với khi bỏ các ca đó. Phải ghi rõ đã dùng quy ước nào.
6. Vì TN (nền) chiếm gần hết voxel. Dice và IoU bỏ qua TN nên phản ánh đúng vùng tổn thương.
