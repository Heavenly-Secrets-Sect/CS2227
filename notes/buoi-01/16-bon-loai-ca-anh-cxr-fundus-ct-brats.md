# 16. Bốn loại ca ảnh điển hình: X-quang ngực, ảnh fundus, CT volume, ca BraTS

Note này trả lời câu hỏi thực tế: **khi mở một ca, ta thấy gì**? Mỗi loại được trình bày như một "thẻ ca bệnh":

- ca được thu nhận thế nào, trên ảnh thấy được gì;
- file và mảng dữ liệu trông ra sao;
- cần tiền xử lý gì, nhãn đến từ đâu;
- dataset công khai, bẫy thường gặp;
- code mở ca.

Kiến thức nền đã có ở chỗ khác, note này chỉ link tới:

| Chủ đề | Ở đâu |
|---|---|
| DICOM, NIfTI, HU, windowing, resample | [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 2 (code đã chạy) |
| Fundus, ICDR, Gulshan 2016, augmentation an toàn | `docs/06`, buổi 4 |
| BraTS: nhãn 2021 và 2023, vùng ET/TC/WT, 3D U-Net (code đã chạy) | `docs/06`, buổi 5 |
| Dataset fundus (license, patient ID, rò rỉ pretrain) | [`docs/08-dataset.md`](../../docs/08-dataset.md) |
| Thuật ngữ (PA/AP, vi phình mạch, ICDR, chuỗi MRI) | [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md) |

Ngày tra: **25/12/2026**. Số liệu kích thước là giá trị **điển hình**, thay đổi theo máy và dataset; luôn kiểm tra lại trên dữ liệu thật. Code trong note **chưa chạy**, trừ chỗ ghi rõ.

---

## 16.0. So sánh nhanh

| | **X-quang ngực (CXR)** | **Ảnh fundus (CFP)** | **CT volume** | **Ca BraTS** |
|---|---|---|---|---|
| Chiều | 2D, 1 kênh | 2D, 3 kênh (RGB) | **3D**, 1 kênh | **3D, 4 kênh** (4 chuỗi MRI) |
| Kích thước điển hình | Khoảng 2.000–3.000 × 2.000–3.000 pixel | Khoảng 1.000–5.000 pixel mỗi cạnh, tùy camera | 512 × 512 × (vài chục đến hơn 1.000 lát) | 240 × 240 × 155 voxel, 1 mm³ |
| Kiểu dữ liệu gốc | Số nguyên 10–16 bit trong DICOM; 8 bit nếu đã chuyển sang PNG/JPEG | 8 bit mỗi kênh (JPEG/PNG) | Số nguyên 16 bit (sau rescale ra HU) | Số thực hoặc số nguyên trong NIfTI |
| Cường độ có ý nghĩa vật lý? | Tương đối (phụ thuộc liều, máy, xử lý ảnh) | Không (màu phụ thuộc camera, ánh sáng) | **Có (HU)** | **Không** (cường độ MRI tương đối) |
| Định dạng | DICOM; PNG/JPEG trong dataset công khai | JPEG/PNG; đôi khi DICOM | **Chuỗi DICOM** (mỗi lát một file) hoặc NIfTI | **NIfTI** (`.nii.gz`), đã tiền xử lý sẵn |
| Metadata quan trọng | Tư thế chụp (PA/AP), Photometric Interpretation, pixel spacing, hãng máy | Mắt trái hay phải, camera, vùng chụp | Spacing, độ dày lát, kernel tái tạo, pha thuốc cản quang | Mã ca; tên chuỗi trong tên file |
| Nhãn thường gặp | Đa nhãn mức ảnh (14 bệnh); hộp bao | Độ DR 0–4, DME; mask tổn thương | Mask cơ quan, tổn thương; nốt phổi | Mask 3 vùng u (ET, TC, WT) |
| Bài toán chính | Phân loại đa nhãn, phát hiện | Phân loại (thứ bậc), phân đoạn | Phân đoạn 3D, phát hiện | **Phân đoạn 3D** |
| Mô hình nền | DenseNet-121, ResNet, ConvNeXt, ViT; CheXzero | ResNet, EfficientNet, ConvNeXt; RETFound | 3D U-Net, nnU-Net, Swin UNETR | nnU-Net, 3D U-Net, Swin UNETR |
| Metric | AUROC theo từng nhãn | Quadratic weighted kappa (5 mức), AUROC (referable) | Dice, HD95, NSD; FROC (nốt) | Dice, HD95 cho từng vùng |
| Đơn vị chia tập | Bệnh nhân (nhiều phim mỗi người) | Bệnh nhân (2 mắt, nhiều lần khám) | Bệnh nhân (nhiều series, nhiều lần chụp) | Bệnh nhân (mỗi ca thường là một bệnh nhân; kiểm tra các lần chụp lặp lại) |
| Buổi | 3, 4, 12 | **4 (hướng D1)** | 2, 5 | **5** |

---

## 16.1. Ca X-quang ngực (chest X-ray, CXR)

### Thu nhận và những gì thấy trên ảnh

- **Ảnh chiếu (projection radiography):** tia X đi xuyên qua lồng ngực, và ảnh là **tổng suy giảm dọc theo đường đi** của tia. Mọi cấu trúc chồng lên nhau trên một mặt phẳng, khác với CT là ảnh cắt lớp.
- **Tư thế chụp:**
  - **PA** (sau–trước): bệnh nhân đứng, tiêu chuẩn.
  - **AP** (trước–sau): chụp tại giường cho bệnh nhân nặng, nên **bóng tim trông to hơn** do hiệu ứng phóng đại.
  - **Lateral** (nghiêng).
- **Đọc phim theo hệ thống:** chất lượng phim (tư thế, hít vào đủ sâu, xoay) → đường thở, khí quản → phổi hai bên → màng phổi (tràn khí, tràn dịch) → tim và trung thất → cơ hoành → xương → **dụng cụ** (ống nội khí quản, catheter, ống dẫn lưu, máy tạo nhịp).

### File và mảng dữ liệu

```
DICOM:  (0008,0060) Modality = 'CR' hoặc 'DX'
        (0018,5101) View Position = 'PA' | 'AP' | 'LL'
        (0028,0004) Photometric Interpretation = 'MONOCHROME1' | 'MONOCHROME2'
        (0028,0101) Bits Stored = 12 (ví dụ)
        (0028,0030) Pixel Spacing ≈ [0.14, 0.14] mm (ví dụ)
        Pixel Data: mảng (H, W) khoảng 2.500 × 2.000, kiểu uint16
Dataset công khai: thường đã chuyển sang PNG/JPEG 8 bit, đôi khi đã giảm độ phân giải
```

- **MONOCHROME1 và MONOCHROME2:** với MONOCHROME1, giá trị nhỏ nhất hiển thị là **trắng**; với MONOCHROME2, giá trị nhỏ nhất là **đen** (DICOM PS3.3, mục C.7.6.3). Nếu không đảo ngược ảnh MONOCHROME1, phổi sẽ trắng còn xương đen, và mô hình học trên hai kiểu ảnh lẫn lộn.
- **VOI LUT / Window:** ảnh X-quang thường có sẵn cửa sổ hiển thị trong header. Nên áp dụng giống cách hiển thị cho bác sĩ.

### Tiền xử lý thường dùng

```
Đọc DICOM → áp Modality/VOI LUT → đảo nếu MONOCHROME1 → chuẩn hóa về [0, 1]
→ resize (224–512 cạnh ngắn, giữ tỷ lệ, pad) → lặp thành 3 kênh nếu dùng trọng số ImageNet
→ chuẩn hóa mean/std theo trọng số pretrained
```

Augmentation: xoay nhỏ, scale, thay đổi nhẹ độ sáng và tương phản. **Không lật trái–phải** nếu bài toán liên quan vị trí (tim nằm bên trái, chữ đánh dấu bên L/R).

### Nhãn

| Nguồn nhãn | Ví dụ | Chất lượng |
|---|---|---|
| Trích tự động từ báo cáo bằng luật hoặc NLP | ChestX-ray14 (NLP), CheXpert và MIMIC-CXR-JPG (CheXpert labeler), PadChest (một phần do bác sĩ gán, phần còn lại bằng mô hình) | Nhiễu. CheXpert có nhãn **"không chắc chắn"** (uncertain); khi train phải chọn cách xử lý, ví dụ coi là dương (U-Ones) hoặc âm (U-Zeros) |
| Bác sĩ gán trực tiếp trên ảnh | VinDr-CXR (hộp bao, 3 bác sĩ cho train, 5 cho test) | Tốt hơn, có vị trí (note 9) |

### Dataset

| Dataset | Quy mô | Nhãn | Truy cập |
|---|---|---|---|
| ChestX-ray14 (Wang et al., CVPR 2017) | 112.120 ảnh, 30.805 bệnh nhân | 14 bệnh, trích bằng NLP | Mở |
| CheXpert (Irvin et al., AAAI 2019) | 224.316 ảnh, 65.240 bệnh nhân | 14 quan sát, có nhãn không chắc chắn | Đăng ký Stanford AIMI |
| MIMIC-CXR (Johnson et al. 2019) | 377.110 ảnh, kèm **báo cáo** | Từ báo cáo; bản JPG có 14 nhãn | PhysioNet credentialed |
| PadChest (Bustos et al., *MedIA* 2020) | Hơn 160 nghìn ảnh, khoảng 67 nghìn bệnh nhân, Tây Ban Nha | Đa nhãn từ báo cáo tiếng Tây Ban Nha | Đăng ký BIMCV |
| VinDr-CXR (Nguyen et al. 2022) | 18.000 ảnh, Việt Nam | 22 nhãn hộp bao, 6 nhãn toàn cục | PhysioNet credentialed |

Chi tiết license và quy mô: [`docs/08-dataset.md`](../../docs/08-dataset.md), mục 3; note 9.

### Bẫy và shortcut

- **AP hay PA:** phim AP thường của bệnh nhân nặng, nên tư thế chụp tương quan với bệnh. Mô hình có thể học tư thế thay vì bệnh. Nên báo cáo kết quả riêng theo tư thế.
- **Dụng cụ:** ống dẫn lưu màng phổi là shortcut cho tràn khí màng phổi (Oakden-Rayner 2020, note 4); ống nội khí quản và catheter tương quan với bệnh nặng.
- **Chữ và ký hiệu trên phim**, ký hiệu L/R, logo bệnh viện (Zech 2018; DeGrave 2021).
- **Nhiều phim mỗi bệnh nhân**, đặc biệt ở ICU: phải chia theo bệnh nhân.
- **Báo cáo đi kèm** (MIMIC-CXR) không được dùng làm đầu vào cho mô hình chẩn đoán từ ảnh.

### Code mở ca (chưa chạy)

```python
import numpy as np, pydicom
from pydicom.pixels import apply_modality_lut, apply_voi_lut

ds = pydicom.dcmread("cxr.dcm")
img = apply_voi_lut(apply_modality_lut(ds.pixel_array, ds), ds).astype(np.float32)
if ds.PhotometricInterpretation == "MONOCHROME1":        # trắng = giá trị nhỏ -> đảo lại
    img = img.max() - img
img = (img - img.min()) / (img.max() - img.min() + 1e-8)  # [0, 1]
print(ds.get("ViewPosition"), ds.get("Manufacturer"), img.shape, ds.get("PixelSpacing"))
```

---

## 16.2. Ca ảnh fundus (color fundus photograph, CFP)

### Thu nhận và những gì thấy trên ảnh

- **Camera đáy mắt** chụp qua đồng tử, có thể giãn đồng tử hoặc không. Góc chụp phổ biến là **45°**; có camera góc rộng và thiết bị cầm tay hoặc gắn smartphone.
- **Vùng chụp:** lấy **hoàng điểm làm trung tâm** (macula-centered) hoặc lấy **đĩa thị làm trung tâm** (disc-centered). Một số chương trình sàng lọc chụp hai vùng mỗi mắt.
- **Trên ảnh thấy:** đĩa thị (vùng sáng tròn, nơi mạch máu tỏa ra), mạch máu (động mạch nhỏ và sáng hơn tĩnh mạch), hoàng điểm và hố trung tâm (vùng tối ở giữa). Tổn thương DR: vi phình mạch, xuất huyết, xuất tiết cứng, xuất tiết bông, tân mạch (note 14, mục C).
- **Trường nhìn tròn** trên nền đen; vùng ngoài vòng tròn không có thông tin.

### File và mảng dữ liệu

```
File: JPEG/PNG (thường); đôi khi DICOM (thiết bị ophthalmic)
Mảng: (H, W, 3), uint8, ví dụ 2.048 × 3.072 × 3; khác nhau nhiều giữa camera và dataset
Metadata (trong file nhãn hoặc tên file): mã bệnh nhân, mắt (OD/OS, left/right), camera, ngày chụp
Ví dụ tên file EyePACS: "10_left.jpeg" → bệnh nhân 10, mắt trái
```

### Chất lượng ảnh

Một tỷ lệ đáng kể ảnh sàng lọc **không chấm được** (mờ, tối, lệch, có lông mi, đục thủy tinh thể). Beede 2020 (note 4) cho thấy đây là vấn đề lớn khi triển khai. EyeQ (Fu et al., MICCAI 2019) cung cấp nhãn chất lượng (Good / Usable / Reject) cho một phần ảnh EyePACS, dùng để train bộ lọc chất lượng.

### Tiền xử lý thường dùng

```
Đọc ảnh → tìm và cắt trường nhìn tròn (bỏ viền đen) → pad thành hình vuông → resize (224–512, hoặc 1.024 cho tổn thương nhỏ)
→ (tùy chọn) chuẩn hóa màu: trừ nền đã làm mờ Gaussian, hoặc CLAHE trên kênh xanh lá (green channel tương phản mạch máu tốt nhất)
→ chuẩn hóa mean/std theo trọng số pretrained
```

Trừ nền làm mờ Gaussian được phổ biến từ cuộc thi Kaggle DR 2015 và vẫn hay dùng. Lưu ý: **mỗi foundation model có cách tiền xử lý riêng** (FLAIR chỉ chia 255, không chuẩn hóa mean/std; VisionFM dùng mean/std riêng; xem `docs/09`). Dùng sai thì đặc trưng bị lệch.

Augmentation an toàn và các augmentation cần tránh (crop quá nhỏ cắt mất tổn thương, đổi màu mạnh): `docs/06`, buổi 4.

### Nhãn

- **ICDR 0–4** và **DME** (Wilkinson 2003; note 14); referable DR (định nghĩa khác nhau giữa các paper).
- Nhãn tổn thương ở mức pixel: IDRiD, FGADR, DDR (`docs/08`).
- **Bất đồng giữa người chấm** đáng kể ở các mức 1–2; Gulshan 2016 dùng 3–7 người chấm mỗi ảnh.

### Dataset

Danh mục đầy đủ (EyePACS, APTOS, Messidor-2, IDRiD, BRSET, mBRSET, ODIR, DDR, AIROGS…), kèm patient ID, license, và **ma trận rò rỉ với dữ liệu pretrain của foundation model**: [`docs/08-dataset.md`](../../docs/08-dataset.md). Đây là phần quan trọng nhất cho hướng D1.

### Bẫy

- **Hai mắt mỗi người**, nhiều lần khám: phải chia theo bệnh nhân. Dataset không có patient ID (APTOS, IDRiD) không chia đúng được, và cần ghi vào *Limitations*.
- **Camera là shortcut và nguồn domain shift**: kích thước, màu, viền tròn khác nhau giữa camera. Phân tích theo camera là một trục của D4.
- **Lật ngang** biến mắt trái thành mắt phải; ảnh hưởng nếu mô hình dùng vị trí giải phẫu.
- **Ảnh không chấm được** lẫn trong dataset; cần quyết định loại bỏ, giữ lại hay dự đoán thành lớp riêng.
- **Rò rỉ pretrain:** RETFound đã thấy toàn bộ EyePACS; FLAIR đã thấy APTOS, IDRiD, BRSET… (note 13; `docs/08`).

### Code mở ca (chưa chạy)

```python
import numpy as np
from PIL import Image

img = np.asarray(Image.open("10_left.jpeg").convert("RGB"))     # (H, W, 3) uint8
mask = img.mean(axis=2) > 10                                      # vùng trường nhìn (bỏ nền đen)
ys, xs = np.where(mask)
crop = img[ys.min():ys.max() + 1, xs.min():xs.max() + 1]          # cắt sát trường nhìn tròn
h, w = crop.shape[:2]; s = max(h, w)
square = np.zeros((s, s, 3), np.uint8)
square[(s - h) // 2:(s - h) // 2 + h, (s - w) // 2:(s - w) // 2 + w] = crop   # pad thành hình vuông
patient_id, eye = "10", "left"                                    # lấy từ tên file hoặc file nhãn
```

---

## 16.3. Ca CT volume

### Thu nhận và những gì thấy trên ảnh

- Máy CT quay nguồn tia X quanh bệnh nhân (thường chụp **xoắn ốc**), sau đó **tái tạo** thành các lát cắt ngang (axial).
- **Tham số tái tạo ảnh hưởng tới ảnh:** độ dày lát (lát mỏng 0,5–1,25 mm, lát dày 3–5 mm); **kernel** mềm (cho mô mềm) hoặc sắc (cho phổi, xương).
- **Thuốc cản quang và pha chụp:** không thuốc; pha động mạch; pha tĩnh mạch cửa; pha muộn. Cùng một gan trông khác nhau ở mỗi pha.
- **Đơn vị Hounsfield** có ý nghĩa vật lý; xem ảnh qua **cửa sổ** (phổi, trung thất, xương, não). Chi tiết: `docs/06`, buổi 2.

### Cấu trúc dữ liệu: study, series, instance

```
Study  (một lần chụp của bệnh nhân, StudyInstanceUID)
├── Series 1: ảnh định vị (scout/localizer)       ← KHÔNG phải volume, phải loại bỏ
├── Series 2: không thuốc, lát 5 mm, kernel mềm
├── Series 3: pha tĩnh mạch, lát 1 mm, kernel mềm  ← thường là series cần dùng
└── Series 4: pha tĩnh mạch, lát 1 mm, kernel phổi
       └── Instance: mỗi lát là một file .dcm (có thể vài trăm file)
```

**Sắp xếp lát theo `ImagePositionPatient`** (vị trí theo trục z), không theo tên file. Hướng không gian của DICOM là **LPS**; nhiều thư viện nghiên cứu dùng **RAS** (`docs/06`, buổi 2).

### Mảng dữ liệu và bộ nhớ

```
Mảng: (Z, Y, X) = (300, 512, 512) với SimpleITK; (X, Y, Z) với nibabel   ← để ý thứ tự trục
Spacing ví dụ: (0,7; 0,7; 1,0) mm → voxel không đẳng hướng
Bộ nhớ: 300 × 512 × 512 × 2 byte (int16) ≈ 157 MB; float32 gấp đôi ≈ 315 MB cho một volume
```

Một volume không vừa GPU khi train 3D. Vì vậy thường dùng **cắt patch** (ví dụ 128³ hoặc 96³), **sliding-window inference**, hoặc giảm độ phân giải.

### Tiền xử lý thường dùng

```
Chọn đúng series → đọc và sắp xếp lát → HU = slope × giá trị + intercept
→ resample về spacing chung (ảnh: nội suy tuyến tính hoặc B-spline; mask: nearest neighbor)
→ thống nhất hướng (RAS hoặc LPS) → cắt theo cửa sổ HU hoặc chuẩn hóa kiểu nnU-Net (dựa trên tập train)
→ cắt vùng quan tâm (ví dụ hộp bao quanh cơ thể) → patch 3D
```

**Chọn cách tiếp cận theo chiều:**

| Cách | Mô tả | Khi nào |
|---|---|---|
| 2D | Mỗi lát là một ảnh | Ít bộ nhớ, dùng được trọng số ImageNet; mất ngữ cảnh 3D |
| 2.5D | Ghép vài lát liền kề làm các kênh | Thỏa hiệp giữa 2D và 3D |
| 3D | Patch 3D, 3D U-Net hoặc nnU-Net | Ngữ cảnh đầy đủ; tốn bộ nhớ. nnU-Net tự chọn cấu hình dựa trên spacing |

### Nhãn

Mask cơ quan (TotalSegmentator: hơn 100 cấu trúc), mask tổn thương (u gan, u thận), vị trí và kích thước nốt phổi (LIDC-IDRI: 4 bác sĩ đánh dấu).

### Dataset

| Dataset | Nội dung | Ghi chú |
|---|---|---|
| **LIDC-IDRI** (Armato et al., *Med. Phys.* 2011) | 1.018 CT ngực, nốt phổi do 4 bác sĩ chẩn đoán hình ảnh đánh dấu | Trên TCIA. Các bác sĩ đánh dấu độc lập rồi xem lại |
| **LUNA16** (Setio et al., *MedIA* 2017) | 888 CT chọn từ LIDC-IDRI (lát ≤ 2,5 mm) | Benchmark phát hiện nốt phổi; metric FROC |
| **Medical Segmentation Decathlon** (Antonelli et al. 2022) | 10 tác vụ, gồm CT gan, phổi, tụy, lách, đại tràng, mạch gan | Đã có trong `docs/05`, mục I |
| **TotalSegmentator** (Wasserthal et al., *Radiol. AI* 2023) | 104 cấu trúc giải phẫu trong bản đầu tiên; có mô hình và dữ liệu công khai | Hữu ích để tạo mask cơ quan tự động |

### Bẫy

- **Lấy nhầm series:** ảnh định vị, ảnh tái tạo nhiều mặt phẳng (MPR), ảnh dày và mỏng trộn lẫn.
- **Lát bị thiếu hoặc khoảng cách lát không đều**: kiểm tra hiệu giữa các `ImagePositionPatient` liên tiếp.
- **Độ dày lát và kernel khác nhau giữa các bệnh viện** là domain shift. Đặc trưng radiomics rất nhạy với các tham số này (note 13).
- **Rò rỉ khi train 2D:** các lát của cùng một volume nằm ở cả train và test (`docs/06`, buổi 5).
- **Resample mask bằng nội suy tuyến tính** sinh ra nhãn lạ.
- **Quên rescale** sang HU (pydicom không tự làm khi gọi `pixel_array`).

### Code mở ca (chưa chạy; phần đọc DICOM một lát và resample NIfTI đã chạy ở `docs/06`, buổi 2)

```python
import SimpleITK as sitk

reader = sitk.ImageSeriesReader()
series_ids = reader.GetGDCMSeriesIDs("ct_study_dir")            # liệt kê các series trong thư mục
files = reader.GetGDCMSeriesFileNames("ct_study_dir", series_ids[0])  # tên file đã sắp theo vị trí
reader.SetFileNames(files)
vol = reader.Execute()                                          # SimpleITK áp rescale slope/intercept
arr = sitk.GetArrayFromImage(vol)                               # (Z, Y, X), đơn vị HU
print(len(series_ids), arr.shape, vol.GetSpacing(), vol.GetDirection())
```

---

## 16.4. Ca BraTS

Bảng thông tin BraTS 2021, quy ước nhãn 2021 và 2023, cách huấn luyện theo vùng và code 3D U-Net (đã chạy) có ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 5. Phần dưới tập trung vào **một ca cụ thể trông thế nào và cách kiểm tra**.

### Một ca gồm những gì

```
BraTS 2021 (cách đặt tên thường gặp):
BraTS2021_00000/
├── BraTS2021_00000_t1.nii.gz      T1 (không thuốc)
├── BraTS2021_00000_t1ce.nii.gz    T1 có gadolinium (T1Gd)
├── BraTS2021_00000_t2.nii.gz      T2
├── BraTS2021_00000_flair.nii.gz   T2-FLAIR
└── BraTS2021_00000_seg.nii.gz     Nhãn: 0, 1 (NCR), 2 (ED), 4 (ET)

BraTS 2023 đổi cách đặt tên (ví dụ hậu tố t1n, t1c, t2w, t2f) và nhãn ET thành 3.
Kiểm tra tên file và np.unique(seg) mỗi khi đổi phiên bản.
```

Mỗi file có kích thước **240 × 240 × 155**, spacing 1 mm, đã **đồng đăng ký** vào cùng template (SRI24) và đã **loại hộp sọ** (skull-stripping). Bốn chuỗi vì thế thẳng hàng voxel với nhau: voxel (x, y, z) ở mọi file là cùng một vị trí trong não.

### Mỗi chuỗi cho thấy gì

| Chuỗi | Thấy rõ | Liên quan nhãn |
|---|---|---|
| **T1** | Giải phẫu | Tham chiếu |
| **T1Gd** | Vùng **ngấm thuốc**: hàng rào máu não bị phá vỡ | **ET** (u ngấm thuốc); vùng hoại tử ở giữa không ngấm thuốc (**NCR**) |
| **T2** | Dịch và phù sáng | Hỗ trợ xác định lõi u |
| **FLAIR** | Phù quanh u sáng, dịch não tủy bị triệt tín hiệu | **ED** (phù), xác định **WT** |

Vì vậy mô hình cần **cả 4 chuỗi**: mỗi vùng nhãn được nhìn rõ nhất trên một chuỗi khác nhau. Đây là ví dụ đơn giản của học **đa kênh** (đa phương thức trong cùng một modality).

### Tiền xử lý (phần còn lại phải tự làm)

Dữ liệu đã được đăng ký, resample và loại hộp sọ, nên **không cần và không nên làm lại**. Thường chỉ cần:

1. **Chuẩn hóa cường độ cho từng chuỗi, từng ca:** z-score **chỉ trên vùng não** (voxel khác 0), vì MRI không có thang tuyệt đối (`docs/06`, buổi 2). Trong MONAI: `NormalizeIntensityd(nonzero=True, channel_wise=True)`.
2. **Cắt sát vùng não** (crop foreground) để giảm kích thước.
3. **Ghép 4 chuỗi thành tensor (4, H, W, D)**; đổi nhãn thành 3 kênh vùng TC, WT, ET (`ConvertToMultiChannelBasedOnBratsClasses`).
4. **Cắt patch 3D** (ví dụ 128³) khi train; sliding window khi suy luận.

### Kiểm tra nhanh trước khi train

- [ ] 5 file có **cùng kích thước, spacing và affine**.
- [ ] `np.unique(seg)` đúng quy ước của phiên bản (2021: {0, 1, 2, 4}; 2023: {0, 1, 2, 3}).
- [ ] Hiển thị lát giữa của FLAIR chồng mask: vùng phù phải nằm đúng chỗ sáng trên FLAIR.
- [ ] Thống kê thể tích u mỗi ca: có ca rất nhỏ (Dice nhạy với vài voxel) và có ca **không có ET**. Với ca không có ET, cần quyết định trước cách tính Dice khi cả dự đoán và nhãn đều rỗng.
- [ ] Chia train/val **theo ca**, không theo lát (nếu train 2D). Kiểm tra xem có bệnh nhân nào có nhiều lần chụp không.

### Bẫy riêng của BraTS

- Nhầm quy ước nhãn giữa các phiên bản (`docs/06`, buổi 5).
- Áp lại skull-stripping hoặc resample lên dữ liệu đã xử lý.
- Chuẩn hóa có tính cả nền 0, làm lệch mean và std.
- Báo cáo Dice trung bình mà không báo cáo HD95 và phân phối theo ca.
- Nhãn validation và test của challenge bị ẩn: muốn báo cáo trên đó phải nộp lên nền tảng của challenge. Nếu tự chia lại tập train thì phải ghi rõ.
- **Không có thông tin nhân khẩu học** trong phần phân đoạn: khó phân tích nhóm con.

### Code mở ca (chưa chạy)

```python
import numpy as np, nibabel as nib

case = "BraTS2021_00000/BraTS2021_00000"
mods = ["t1", "t1ce", "t2", "flair"]
imgs = [nib.load(f"{case}_{m}.nii.gz") for m in mods]
seg = nib.load(f"{case}_seg.nii.gz")

assert all(im.shape == seg.shape for im in imgs)                          # cùng kích thước
assert all(np.allclose(im.affine, seg.affine) for im in imgs)             # cùng không gian
x = np.stack([im.get_fdata(dtype=np.float32) for im in imgs])             # (4, 240, 240, 155)
y = seg.get_fdata().astype(np.uint8)
print(x.shape, seg.header.get_zooms(), np.unique(y))                      # (1,1,1) mm; {0,1,2,4}

brain = x[3] > 0                                                          # vùng não khác 0
x = np.stack([(c - c[brain].mean()) / (c[brain].std() + 1e-8) * brain for c in x])   # z-score trên vùng não
vol_ml = {k: int((np.isin(y, v)).sum()) / 1000 for k, v in {"ET": [4], "TC": [1, 4], "WT": [1, 2, 4]}.items()}
print(vol_ml)                                                              # thể tích từng vùng (mL, vì 1 voxel = 1 mm³)
```

---

Cách phát hiện và giảm shortcut cho từng loại ca: [`19-shortcut-learning.md`](19-shortcut-learning.md).

## 16.5. Checklist khi mở một ca ảnh mới (mọi loại)

- [ ] **Định dạng và thư viện đọc đúng chưa?** DICOM (một file hay chuỗi), NIfTI, JPEG/PNG.
- [ ] **Kích thước, số kênh, kiểu dữ liệu, khoảng giá trị** (`shape`, `dtype`, min, max).
- [ ] **Spacing và hướng** (ảnh 3D), thứ tự trục của thư viện.
- [ ] **Cường độ có ý nghĩa gì?** HU, giá trị tương đối, hay RGB 8 bit? Có cần đảo (MONOCHROME1) không?
- [ ] **Metadata có thể thành shortcut:** tư thế chụp, hãng máy, camera, chữ trên ảnh.
- [ ] **Nhãn:** nguồn, quy ước mã, mức (ảnh, pixel, bệnh nhân), số người chấm.
- [ ] **Mã bệnh nhân** để chia tập; số ảnh mỗi bệnh nhân.
- [ ] **Hiển thị vài ca** cùng nhãn, bằng mắt, trước khi viết code train.
- [ ] **Thông tin cá nhân:** header, chữ in trên ảnh, khuôn mặt trong ảnh đầu 3D.
- [ ] Ghi tất cả vào **data card** (`docs/02`, buổi 2).

---

## 16.6. Tài liệu bổ sung

| Loại | Tài liệu | Link |
|---|---|---|
| CXR | Wang X. et al., "ChestX-ray8: Hospital-scale Chest X-ray Database and Benchmarks…," CVPR 2017, arXiv 1705.02315 | <https://arxiv.org/abs/1705.02315> |
| CXR | Irvin J. et al., "CheXpert: A Large Chest Radiograph Dataset with Uncertainty Labels and Expert Comparison," AAAI 2019, arXiv 1901.07031 | <https://arxiv.org/abs/1901.07031> |
| CXR | Bustos A. et al., "PadChest: A large chest x-ray image dataset with multi-label annotated reports," *Med. Image Anal.* 66:101797 (2020) | <https://doi.org/10.1016/j.media.2020.101797> |
| CXR | PadChest (BIMCV) | <https://bimcv.cipf.es/bimcv-projects/padchest/> |
| CXR | DICOM PS3.3, mục C.7.6.3 (Image Pixel Module, Photometric Interpretation) | <https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.7.6.3.html> |
| CXR | Johnson et al. 2019 (MIMIC-CXR); Nguyen et al. 2022 (VinDr-CXR) | Note 2, note 9 |
| Fundus | Fu H. et al., "Evaluation of Retinal Image Quality Assessment Networks in Different Color-spaces" (EyeQ), MICCAI 2019, arXiv 1907.05345 | <https://arxiv.org/abs/1907.05345> |
| Fundus | EyeQ (GitHub, nhãn chất lượng) | <https://github.com/HzFu/EyeQ> |
| Fundus | Wilkinson 2003 (ICDR); Gulshan 2016; dataset trong `docs/08` | Note 14; `docs/05` |
| CT | Armato S.G. et al., "The Lung Image Database Consortium (LIDC) and Image Database Resource Initiative (IDRI)," *Med. Phys.* 38:915–931 (2011) | <https://doi.org/10.1118/1.3528204> |
| CT | LIDC-IDRI trên TCIA | <https://www.cancerimagingarchive.net/collection/lidc-idri/> |
| CT | Setio A.A.A. et al., "Validation, comparison, and combination of algorithms for automatic detection of pulmonary nodules in computed tomography images: The LUNA16 challenge," *Med. Image Anal.* 42:1–13 (2017) | <https://doi.org/10.1016/j.media.2017.06.015> |
| CT | LUNA16 | <https://luna16.grand-challenge.org/> |
| CT | Wasserthal J. et al., "TotalSegmentator: Robust Segmentation of 104 Anatomic Structures in CT Images," *Radiol. AI* 5:e230024 (2023) | <https://doi.org/10.1148/ryai.230024> |
| CT | TotalSegmentator (GitHub) | <https://github.com/wasserth/TotalSegmentator> |
| BraTS | Menze 2015; Bakas 2018; Baid 2021 (BraTS 2021) | `docs/05`, mục I |
| BraTS | Trang BraTS trên Synapse | <https://www.synapse.org/brats> |

## 16.7. Câu hỏi mở

1. Một dataset CXR trộn ảnh MONOCHROME1 và MONOCHROME2 nhưng code không xử lý. Mô hình có thể học shortcut gì? Làm sao phát hiện?
2. Ảnh fundus từ hai camera có kích thước 1.444 × 1.444 và 3.888 × 2.592. Resize cả hai về 512 × 512 thì tổn thương nhỏ (vi phình mạch) bị ảnh hưởng thế nào? Có cách nào tốt hơn không?
3. Thư mục một ca CT có 4 series. Bạn chọn series nào để phân đoạn gan, và kiểm tra những tag DICOM nào để chắc chắn?
4. Một ca BraTS không có vùng ET trong nhãn, và mô hình cũng không dự đoán voxel ET nào. Dice của ET bằng bao nhiêu theo các quy ước khác nhau? Điều đó ảnh hưởng thế nào tới Dice trung bình?
5. Với mỗi loại ca trong note, hãy nêu một shortcut có thể có, và một thí nghiệm để kiểm tra mô hình có dùng shortcut đó không.
