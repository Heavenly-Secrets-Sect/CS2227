# Kiến thức cốt lõi buổi 1–6

Ghi chú ôn tập cho Giai đoạn 1 (Nền tảng) trong [`02-lo-trinh-hoc-tap.md`](02-lo-trinh-hoc-tap.md). Mỗi buổi gồm: khái niệm chính, bẫy thường gặp, mã minh họa, câu hỏi tự ôn và nguồn đọc thêm. Tài liệu chi tiết nằm ở [`05-tai-lieu-tham-khao.md`](05-tai-lieu-tham-khao.md).

**Quy ước.**

- Số liệu cụ thể có nguồn ở mục [Nguồn và kiểm chứng](#nguồn-và-kiểm-chứng), tra ngày **23/12/2026**.
- Mã ghi **"đã chạy"** nghĩa là đã chạy trên máy local ngày 23/12/2026 với: Python 3.12, pydicom 3.0.2, SimpleITK 2.6.0, nibabel 5.5.0, scikit-learn 1.10.0, scikit-image 0.26.0, PyTorch 2.9.1, MONAI 1.6.2, timm 1.0.32. Dữ liệu dùng để chạy là dữ liệu giả hoặc file mẫu có sẵn trong pydicom, nên kết quả số **không có ý nghĩa lâm sàng**.
- MONAI 1.6.2 không import được với PyTorch 2.16 (lỗi `torch.jit.interface`). Nếu gặp lỗi này trên Colab hoặc Kaggle, hãy hạ PyTorch xuống (đã thử 2.9.1) hoặc nâng MONAI.

---

## Buổi 1. Tổng quan AI trong y tế

### 1.1. Khái niệm chính

**Các loại dữ liệu y khoa.**

| Loại | Ví dụ | Đặc điểm cần nhớ |
|---|---|---|
| Ảnh 2D | X-quang ngực (CXR), ảnh đáy mắt (fundus), ảnh da (dermoscopy) | Ảnh lớn, thường chỉ có nhãn ở mức ảnh |
| Ảnh 3D | CT, MRI, PET | Có khoảng cách voxel (spacing) và hướng (orientation); voxel thường không đẳng hướng |
| Ảnh rất lớn | Tiêu bản giải phẫu bệnh số hóa (whole-slide image, WSI) | Hàng tỷ pixel, phải cắt thành tile |
| Chuỗi thời gian | ECG, EEG | Tín hiệu 1D, nhiều kênh |
| Dữ liệu bảng (tabular) | Xét nghiệm, tuổi, giới, bệnh sử trong bệnh án điện tử (EHR) | Thiếu dữ liệu, mã hóa không đồng nhất. Định dạng và chuẩn (FHIR, OMOP, MEDS): [`../notes/buoi-01/15-dinh-dang-du-lieu-lam-sang.md`](../notes/buoi-01/15-dinh-dang-du-lieu-lam-sang.md) |
| Văn bản | Báo cáo chẩn đoán hình ảnh, ghi chú lâm sàng | Dùng cho học ảnh–văn bản (buổi 11) |

Phân loại theo mức độ cấu trúc: bảng và mã (có cấu trúc); HL7, FHIR, header DICOM, báo cáo theo mẫu (bán cấu trúc); ghi chú tự do, điểm ảnh, dạng sóng (phi cấu trúc). Ví dụ cụ thể: [`../notes/buoi-01/15-dinh-dang-du-lieu-lam-sang.md`](../notes/buoi-01/15-dinh-dang-du-lieu-lam-sang.md), mục 15.1.3. Sáu kiểu dữ liệu (bảng, ảnh, tín hiệu sinh học, văn bản, omics, âm thanh và video), mỗi kiểu kèm ví dụ, dataset và bẫy: cùng file, mục 15.1.1.

**Phương thức chụp ảnh (modality).**

| Modality | Nguyên lý | Đại lượng trong ảnh |
|---|---|---|
| X-quang, CT | Tia X bị suy giảm khi đi qua mô | CT: đơn vị Hounsfield (HU), có ý nghĩa vật lý tuyệt đối |
| MRI | Cộng hưởng từ của proton | Cường độ **tương đối**, không có đơn vị chuẩn. Có nhiều chuỗi xung (sequence): T1, T2, FLAIR, T1 có thuốc tương phản (T1Gd) |
| Siêu âm | Phản xạ sóng âm | Phụ thuộc người chụp và máy |
| Fundus, OCT | Ảnh quang học võng mạc | Ảnh màu RGB (fundus) hoặc cắt lớp (OCT) |

**Các bài toán chính.**

| Bài toán | Đầu ra | Ví dụ |
|---|---|---|
| Phân loại (classification) | Một nhãn hoặc xác suất cho mỗi ảnh hay mỗi bệnh nhân | Có hay không có bệnh võng mạc đái tháo đường (DR) cần chuyển tuyến |
| Phân đoạn (segmentation) | Nhãn cho từng pixel hoặc voxel | Phân đoạn u não trên MRI |
| Phát hiện (detection) | Hộp bao quanh và nhãn | Nốt phổi trên CT |
| Hồi quy và tiên lượng (regression, prognosis) | Số liên tục, thời gian sống | Dự đoán thời gian sống thêm |

**Thách thức khi triển khai.**

- **Dịch chuyển miền (domain shift):** khác máy chụp, khác bệnh viện, khác quần thể bệnh nhân. Mô hình giảm hiệu năng khi gặp dữ liệu ngoài.
- **Lối tắt (shortcut learning):** mô hình học dấu hiệu không liên quan đến bệnh, ví dụ ký hiệu chữ trên phim hoặc loại máy. Zech et al. (2018) cho thấy mô hình viêm phổi trên CXR khái quát hóa kém sang bệnh viện khác.
- **Nhãn nhiễu và tốn kém:** nhãn do bác sĩ gán, giữa các bác sĩ có bất đồng (inter-rater variability).
- **Mất cân bằng lớp:** bệnh hiếm, tỷ lệ dương tính thấp.
- **Quyền riêng tư:** phải ẩn danh (de-identification) header DICOM; dữ liệu khó chia sẻ, dẫn đến hướng federated learning (buổi 12).
- **Đánh giá chưa đủ:** chỉ test nội bộ, không có test ngoài, không có thử nghiệm lâm sàng tiến cứu (prospective).
- **Quy định và trách nhiệm:** phần mềm là thiết bị y tế (SaMD); cần giải thích được và theo dõi sau triển khai.

Phân tích đầy đủ theo 12 nhóm thách thức, kèm nghiên cứu ví dụ và biện pháp cho đồ án: [`../notes/buoi-01/04-thach-thuc-trien-khai.md`](../notes/buoi-01/04-thach-thuc-trien-khai.md).

### 1.2. Bẫy thường gặp

- Nhầm **độ chính xác (accuracy) cao** là mô hình tốt. Khi tỷ lệ bệnh là 1%, mô hình luôn đoán "không bệnh" vẫn đạt 99% accuracy.
- Nhầm **AUROC nội bộ cao** là sẵn sàng dùng lâm sàng. Cần test ngoài và xem hiệu năng tại ngưỡng vận hành.
- Coi mọi ảnh là độc lập. Thực tế nhiều ảnh thuộc cùng một bệnh nhân, nên phải chia theo bệnh nhân (buổi 3).
- Quên rằng MRI không có thang cường độ tuyệt đối như CT.

### 1.3. Mã minh họa

Mã đọc DICOM và NIfTI nằm ở buổi 2.

### 1.4. Trắc nghiệm ngắn (A1)

1. Phương thức nào có cường độ ảnh mang ý nghĩa vật lý tuyệt đối, so sánh được giữa các máy đã hiệu chuẩn?
   A. MRI T1  B. CT  C. Siêu âm  D. Fundus
2. Một bộ dữ liệu có 2% ca dương tính. Mô hình luôn đoán "âm tính" có accuracy bằng bao nhiêu?
   A. 2%  B. 50%  C. 98%  D. Không xác định
3. "Shortcut learning" nghĩa là:
   A. Mô hình hội tụ nhanh  B. Mô hình dựa vào đặc điểm không liên quan đến bệnh nhưng tương quan với nhãn  C. Dùng mô hình nhỏ  D. Dùng ít epoch
4. Bài toán gán nhãn cho từng voxel của khối u là:
   A. Phân loại  B. Phát hiện  C. Phân đoạn  D. Hồi quy
5. Cách tốt nhất để ước lượng hiệu năng khi triển khai ở một bệnh viện mới là:
   A. Cross-validation trên dữ liệu gốc  B. Đánh giá trên bộ test ngoài độc lập (external validation)  C. Tăng augmentation  D. Báo cáo loss trên tập train

**Đáp án.**

1. **B.** HU được định nghĩa theo hệ số suy giảm của nước và không khí.
2. **C.** 98%, nhưng sensitivity bằng 0. Đây là lý do không dùng accuracy làm metric chính khi dữ liệu mất cân bằng.
3. **B.** Ví dụ: mô hình nhận ra bệnh viện qua ký hiệu trên phim, và tỷ lệ bệnh khác nhau giữa các bệnh viện.
4. **C.**
5. **B.** Cross-validation chỉ ước lượng hiệu năng trên cùng phân phối dữ liệu.

### 1.5. Nguồn đọc thêm

- Rajpurkar et al. 2022; Kelly et al. 2019; Varoquaux & Cheplygina 2022 (link ở [`05-tai-lieu-tham-khao.md`](05-tai-lieu-tham-khao.md), mục A).
- Zech et al. 2018, *PLOS Medicine*, ví dụ kinh điển về domain shift và shortcut.

---

## Buổi 2. Cơ sở xử lý ảnh y khoa

### 2.1. Khái niệm chính

**DICOM và NIfTI.**

| | DICOM (`.dcm`) | NIfTI (`.nii`, `.nii.gz`) |
|---|---|---|
| Dùng ở | Máy chụp, hệ thống PACS của bệnh viện | Nghiên cứu, nhất là thần kinh học và các bộ dữ liệu challenge (BraTS, MSD) |
| Cấu trúc | Thường **mỗi lát cắt (slice) một file**, header rất giàu thông tin (bệnh nhân, máy, tham số chụp) | **Một file cho cả volume 3D/4D**, header gọn |
| Hình học | `PixelSpacing`, `SliceThickness`, `ImagePositionPatient`, `ImageOrientationPatient` | Ma trận affine 4×4 ánh xạ chỉ số voxel sang tọa độ thế giới (mm) |
| Thư viện | `pydicom`, `SimpleITK` (đọc cả series) | `nibabel`, `SimpleITK` |
| Riêng tư | Header chứa thông tin cá nhân (PHI), phải ẩn danh | Chuyển sang NIfTI thường bỏ phần lớn header |

**Đơn vị Hounsfield (HU).**

- Định nghĩa vật lý: HU = 1000 × (μ − μ_nước) / (μ_nước − μ_không khí). Nước = 0 HU, không khí = −1000 HU.
- Trong file DICOM, giá trị lưu trữ (stored value, SV) **chưa phải HU**. DICOM PS3.3, mục C.11.1 (Modality LUT Module) quy định:

  **Output units = m·SV + b**, với m = Rescale Slope (0028,1053), b = Rescale Intercept (0028,1052). Đơn vị đầu ra ghi ở Rescale Type (0028,1054).

  Với CT, ta có **HU = RescaleSlope · PV + RescaleIntercept**. Ví dụ file mẫu `CT_small.dcm` của pydicom có slope = 1, intercept = −1024.

Giá trị HU tham khảo (Wikipedia, "Hounsfield scale"; giá trị thay đổi theo nghiên cứu và điều kiện chụp):

| Mô / chất | HU |
|---|---|
| Không khí | −1000 |
| Phổi | −700 đến −600 |
| Mỡ | −120 đến −90 |
| Nước | 0 |
| Dịch não tủy (CSF) | +15 |
| Máu chưa đông | +13 đến +50 |
| Máu đông | +50 đến +75 |
| Cơ | +35 đến +55 |
| Chất xám / chất trắng | +37 đến +45 / +20 đến +30 |
| Gan | 60 ± 6 |
| Xương xốp | +300 đến +400 |
| Xương vỏ | +500 đến +1900 |

**Cửa sổ hiển thị (windowing).**

- Màn hình thông thường hiển thị 8 bit (256 mức xám), trong khi CT trải từ −1000 đến hơn +1000 HU. Cửa sổ chọn một khoảng HU để ánh xạ vào các mức xám đó.
- Với mức cửa sổ (window level, WL, còn gọi là window center) và độ rộng (window width, WW):
  - cận dưới = WL − WW/2, cận trên = WL + WW/2;
  - HU dưới cận dưới thành đen, trên cận trên thành trắng, ở giữa ánh xạ tuyến tính.
- Trong DICOM: Window Center (0028,1050), Window Width (0028,1051), VOI LUT Function (0028,1056). Công thức LINEAR chính xác ở PS3.3 mục C.11.2.1.2.1 dùng `c − 0.5` và `w − 1`, nên lệch nửa đơn vị so với công thức đơn giản ở trên. Khi làm ML, công thức đơn giản là đủ.

Giá trị cửa sổ thường dùng. **Không có chuẩn duy nhất**: các nguồn và bệnh viện chọn hơi khác nhau.

| Cửa sổ | WW / WL hay gặp | Khoảng HU | Biến thể ở nguồn khác |
|---|---|---|---|
| Phổi (lung) | W 1500 / L −600 | −1350 đến +150 | W 1600 / L −600; W 1500 / L −500 |
| Trung thất / mô mềm (mediastinum) | W 350 / L 50 | −125 đến +225 | W 400 / L 40 (bụng) |
| Não (brain) | W 80 / L 40 | 0 đến 80 | W 70 / L 30–35 |
| Xương (bone) | W 1800 / L 400 | −500 đến +1300 | W 2000 / L 500; W 3000 / L 1000 |
| Gan (liver) | W 160 / L 60 | −20 đến +140 | (một nguồn) |

**Chuẩn hóa cường độ (intensity normalization).**

| Dữ liệu | Cách làm phổ biến | Lý do |
|---|---|---|
| CT | Cắt (clip) theo cửa sổ HU rồi đưa về [0, 1]; hoặc cách của nnU-Net: gom cường độ foreground của **toàn bộ tập train**, lấy percentile 0.5 và 99.5 để clip, rồi trừ mean, chia std | HU có ý nghĩa tuyệt đối, nên dùng chung tham số cho mọi ca |
| MRI | z-score **theo từng ca, từng kênh**, chỉ tính trên vùng não hoặc foreground (`nonzero=True`); có thể hiệu chỉnh trường lệch N4 (bias field correction) trước | Cường độ tương đối, khác nhau giữa các máy |
| Ảnh RGB (fundus, da) | Chia 255, chuẩn hóa theo mean/std của ImageNet nếu dùng trọng số pretrained | Khớp với phân phối lúc pretrain |

**Tiền xử lý hình học.**

- **Resample** về spacing chung, ví dụ 1×1×1 mm. Ảnh dùng nội suy tuyến tính hoặc B-spline. Mask phải dùng **nearest neighbor** để không sinh nhãn lạ.
- **Định hướng (orientation):** thống nhất hệ trục, ví dụ RAS. Lưu ý: DICOM và ITK dùng LPS, nibabel báo mã trục theo RAS.
- Thứ tự trục: `nibabel.get_fdata()` trả về (x, y, z); `SimpleITK.GetArrayFromImage()` trả về (z, y, x).

**Lọc nhiễu (denoising).** Lọc Gaussian và lọc trung vị (median) đơn giản nhưng làm mờ biên. Lọc song phương (bilateral) và anisotropic diffusion giữ biên tốt hơn. Với deep learning, thường chỉ lọc nhẹ hoặc không lọc.

**Data augmentation.**

| Nhóm | Ví dụ | Lưu ý y khoa |
|---|---|---|
| Hình học | Lật, xoay, scale, biến dạng đàn hồi (elastic) | Lật trái–phải có thể **sai về giải phẫu** (tim nằm bên trái, mắt trái/phải). Mask phải biến đổi cùng ảnh |
| Cường độ | Gamma, độ sáng/tương phản, nhiễu Gaussian, mô phỏng trường lệch | Không đổi HU quá mức làm mất ý nghĩa vật lý |
| Chất lượng | Blur, giảm độ phân giải, mô phỏng nhiễu máy | Giúp chống domain shift |

Augmentation **chỉ áp dụng cho tập train**, không áp dụng cho validation và test.

Thẻ ca bệnh X-quang ngực (MONOCHROME1/2, tư thế PA/AP), fundus và CT volume (study, series, chọn series, bộ nhớ): [`../notes/buoi-01/16-bon-loai-ca-anh-cxr-fundus-ct-brats.md`](../notes/buoi-01/16-bon-loai-ca-anh-cxr-fundus-ct-brats.md).

### 2.2. Bẫy thường gặp

- Quên áp Rescale Slope/Intercept, nên dùng giá trị thô như HU. pydicom **không tự động** chuyển sang HU khi gọi `pixel_array`.
- Sắp xếp slice theo **tên file** thay vì theo `ImagePositionPatient` hoặc `InstanceNumber`.
- Resample mask bằng nội suy tuyến tính, sinh ra nhãn 0.5 hoặc nhãn lạ.
- Nhầm thứ tự trục giữa nibabel (x, y, z) và SimpleITK (z, y, x).
- Tính mean/std chuẩn hóa trên **toàn bộ dữ liệu, gồm cả test**. Đây là rò rỉ dữ liệu: thống kê chuẩn hóa toàn cục phải tính trên tập train.
- Chuẩn hóa MRI có tính cả nền đen (background), làm lệch mean/std.

### 2.3. Mã minh họa

**(a) Đọc DICOM, chuyển sang HU, áp cửa sổ (pydicom).** *Đã chạy* trên file mẫu `CT_small.dcm` của pydicom. Kết quả: slope 1, intercept −1024, HU từ −896 đến 1167.

```python
import numpy as np
import pydicom
from pydicom.data import get_testdata_file
from pydicom.pixels import apply_modality_lut

ds = pydicom.dcmread(get_testdata_file("CT_small.dcm"))
print(ds.Modality, ds.PixelSpacing, ds.SliceThickness)
print("slope/intercept:", ds.RescaleSlope, ds.RescaleIntercept)

raw = ds.pixel_array                      # stored values (SV)
hu = apply_modality_lut(raw, ds)          # HU = slope*SV + intercept
assert np.allclose(hu, raw * float(ds.RescaleSlope) + float(ds.RescaleIntercept))

def window(img_hu, wl, ww):
    lo, hi = wl - ww / 2, wl + ww / 2
    return (np.clip(img_hu, lo, hi) - lo) / (hi - lo)   # về [0, 1]

lung = window(hu, wl=-600, ww=1500)
medi = window(hu, wl=50, ww=350)
```

Ghi chú: `pydicom.pixels.apply_voi_lut(arr, ds)` áp cửa sổ lưu sẵn trong header (Window Center/Width hoặc VOI LUT). Cần áp `apply_modality_lut` trước.

**(b) Đọc NIfTI, kiểm tra spacing và orientation, resample (nibabel, SimpleITK).** *Đã chạy* trên volume giả lưu ở `/tmp`. Kết quả: spacing (0.8, 0.8, 2.5) mm, mã trục ('R', 'A', 'S'); sau resample: kích thước (51, 51, 80), spacing 1 mm.

```python
import numpy as np
import nibabel as nib
import SimpleITK as sitk

img = nib.load("case.nii.gz")
print(img.shape, img.header.get_zooms(), nib.aff2axcodes(img.affine))
data = img.get_fdata()                          # mảng (x, y, z)

s = sitk.ReadImage("case.nii.gz")
print(s.GetSize(), s.GetSpacing(), s.GetOrigin(), s.GetDirection())
arr = sitk.GetArrayFromImage(s)                 # chú ý: thứ tự (z, y, x)

# Resample về voxel đẳng hướng 1 mm (ảnh: linear; mask: sitk.sitkNearestNeighbor)
new_spacing = (1.0, 1.0, 1.0)
new_size = [int(round(sz * sp / ns))
            for sz, sp, ns in zip(s.GetSize(), s.GetSpacing(), new_spacing)]
res = sitk.Resample(s, new_size, sitk.Transform(), sitk.sitkLinear,
                    s.GetOrigin(), new_spacing, s.GetDirection(), 0.0, s.GetPixelID())
```

Đọc cả series DICOM bằng SimpleITK (*chưa chạy*, vì không có series mẫu):

```python
reader = sitk.ImageSeriesReader()
reader.SetFileNames(reader.GetGDCMSeriesFileNames("dicom_dir/"))  # sắp xếp slice theo vị trí
vol = reader.Execute()                                            # đã áp slope/intercept
```

**(c) Pipeline chuẩn hóa và augmentation bằng MONAI.** *Đã chạy* với mảng giả có kênh ở trục đầu (C, H, W, D).

```python
import numpy as np
from monai.transforms import (Compose, ScaleIntensityRanged, RandFlipd,
                              RandAffined, RandGaussianNoised, NormalizeIntensityd)

ct_train_tf = Compose([
    ScaleIntensityRanged(keys="image", a_min=-1000, a_max=400,
                         b_min=0.0, b_max=1.0, clip=True),          # cửa sổ HU -> [0, 1]
    RandFlipd(keys=["image", "label"], prob=0.5, spatial_axis=0),
    RandAffined(keys=["image", "label"], prob=0.5, rotate_range=(0, 0, np.pi / 12),
                scale_range=(0.1, 0.1, 0.1), mode=("bilinear", "nearest")),  # mask: nearest
    RandGaussianNoised(keys="image", prob=0.2, std=0.01),
])

# MRI: z-score theo từng kênh, chỉ trên voxel khác 0 (vùng não)
mri_norm = NormalizeIntensityd(keys="image", nonzero=True, channel_wise=True)
```

Với file thật, thêm `LoadImaged(keys=["image", "label"])`, `EnsureChannelFirstd`, `Orientationd(axcodes="RAS")` và `Spacingd(pixdim=(1, 1, 1), mode=("bilinear", "nearest"))` ở đầu pipeline.

### 2.4. Trắc nghiệm ngắn (A1)

1. Một pixel CT có stored value 1064, Rescale Slope = 1, Rescale Intercept = −1024. Giá trị HU là:
   A. 1064  B. 40  C. −40  D. 2088
2. Với cửa sổ não W 80 / L 40, pixel 100 HU hiển thị thế nào?
   A. Đen  B. Xám giữa  C. Trắng  D. Không xác định
3. Cửa sổ nào phù hợp nhất để xem nhu mô phổi?
   A. W 80 / L 40  B. W 350 / L 50  C. W 1500 / L −600  D. W 1800 / L 400
4. Khi resample mask phân đoạn, nên dùng nội suy nào?
   A. Linear  B. B-spline bậc 3  C. Nearest neighbor  D. Lanczos
5. Vì sao thường z-score MRI theo từng ca thay vì dùng một thang cố định như CT?
   A. MRI có độ phân giải thấp hơn  B. Cường độ MRI là tương đối, phụ thuộc máy và tham số chụp  C. MRI luôn là ảnh 2D  D. Để tăng tốc
6. Hàm `SimpleITK.GetArrayFromImage` trả về mảng theo thứ tự trục:
   A. (x, y, z)  B. (z, y, x)  C. (y, x, z)  D. Tùy file

**Đáp án.**

1. **B.** 1 × 1064 − 1024 = 40 HU.
2. **C.** Cận trên là 40 + 80/2 = 80 HU. Giá trị 100 HU vượt cận trên nên hiển thị trắng.
3. **C.** Phổi khoảng −700 đến −600 HU, cần cửa sổ rộng với mức âm.
4. **C.** Nội suy khác tạo ra giá trị không phải nhãn hợp lệ.
5. **B.**
6. **B.** NumPy dùng thứ tự ngược với chỉ số ITK.

### 2.5. Nguồn đọc thêm

- DICOM PS3.3, C.11.1 Modality LUT Module: <https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.html>
- DICOM PS3.3, C.11.2 VOI LUT Module (công thức cửa sổ): <https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.2.html>
- pydicom, `apply_modality_lut`: <https://pydicom.github.io/pydicom/stable/reference/generated/pydicom.pixels.apply_modality_lut.html>
- MONAI transforms: <https://docs.monai.io/en/stable/transforms.html> (không truy cập được ngày 23/12/2026; mã nguồn ở <https://github.com/Project-MONAI/MONAI>).
- nibabel, coordinate systems and affines: <https://nipy.org/nibabel/coordinate_systems.html> (chưa mở khi viết).

---

## Buổi 3. Đặc trưng thủ công, radiomics, ML truyền thống và đánh giá

### 3.1. Khái niệm chính: đặc trưng

**Radiomics** là trích xuất số lượng lớn đặc trưng định lượng từ vùng quan tâm (region of interest, ROI) trên ảnh, rồi dùng cho mô hình ML. Có ba nhóm: hình dạng (shape), thống kê bậc 1 (first-order: mean, độ lệch, độ nhọn, entropy của histogram) và kết cấu (texture: GLCM, GLRLM, GLSZM…). Sáng kiến IBSI (Zwanenburg et al., *Radiology* 2020) chuẩn hóa định nghĩa đặc trưng để kết quả tái lập được. Thư viện phổ biến là PyRadiomics.

**GLCM (gray-level co-occurrence matrix, ma trận đồng xuất hiện mức xám).**

- P(i, j | d, θ) là tần suất một pixel mức xám i có pixel láng giềng mức xám j ở khoảng cách d, hướng θ (0°, 45°, 90°, 135°). Ma trận được chuẩn hóa để tổng bằng 1.
- Công thức (theo docs `skimage.feature.graycoprops`):

| Đặc trưng | Công thức | Ý nghĩa |
|---|---|---|
| Contrast | Σ P(i,j)·(i − j)² | Cao khi láng giềng khác mức xám nhiều |
| Dissimilarity | Σ P(i,j)·\|i − j\| | Giống contrast nhưng tuyến tính |
| Homogeneity (IDM) | Σ P(i,j) / (1 + (i − j)²) | Cao khi kết cấu đồng nhất |
| ASM | Σ P(i,j)² | Cao khi ít cặp mức xám chiếm ưu thế |
| Energy | √ASM | |
| Correlation | Σ P(i,j)·(i − μᵢ)(j − μⱼ) / (σᵢσⱼ) | Phụ thuộc tuyến tính giữa các láng giềng |

- Cần **lượng tử hóa mức xám** (ví dụ 32 hoặc 64 mức, hoặc bin width cố định theo HU) trước khi tính. Kết quả phụ thuộc mạnh vào lựa chọn này.

**LBP (local binary pattern).** So sánh mỗi pixel với P láng giềng trên vòng tròn bán kính R. Láng giềng ≥ tâm cho bit 1, ngược lại bit 0, thu được mã nhị phân. Đặc trưng là histogram mã trên ROI. Biến thể `uniform` (mã có tối đa 2 lần chuyển 0/1) cho P + 2 giá trị và bất biến với xoay. LBP bất biến với thay đổi độ sáng đơn điệu.

**HOG (histogram of oriented gradients).** Chia ảnh thành cell, tính histogram hướng gradient trong mỗi cell (mặc định skimage: 9 hướng, cell 8×8, block 3×3, chuẩn hóa L2-Hys). Mô tả hình dạng và biên.

**Mô hình ML truyền thống.**

| Mô hình | Ý tưởng | Lưu ý |
|---|---|---|
| SVM | Siêu phẳng lề cực đại; kernel RBF cho biên phi tuyến | **Cần chuẩn hóa đặc trưng** (StandardScaler). Tham số C và γ. `class_weight="balanced"` cho dữ liệu lệch |
| Random Forest | Tập hợp cây quyết định trên bootstrap mẫu và tập con đặc trưng (bagging) | Không cần chuẩn hóa. Có feature importance, nhưng importance dạng impurity bị thiên lệch |
| Logistic regression (L1/L2) | Tuyến tính, dễ giải thích | Baseline nên có. L1 (LASSO) để chọn đặc trưng radiomics |

Radiomics thường có số đặc trưng lớn hơn số bệnh nhân (p ≫ n). Vì vậy cần chọn đặc trưng **bên trong** vòng cross-validation.

### 3.2. Khái niệm chính: đánh giá

**Chia dữ liệu theo bệnh nhân (patient-level split).** Một bệnh nhân có nhiều ảnh, nhiều lát cắt, hai mắt hoặc nhiều lần khám. Tất cả các ảnh này phải nằm **cùng một phía** (train hoặc test). Trong scikit-learn:

- `GroupKFold(n_splits)`: mỗi group (bệnh nhân) chỉ xuất hiện trong một fold test.
- `StratifiedGroupKFold`: giống trên, đồng thời cố giữ tỷ lệ lớp ở mỗi fold.
- `GroupShuffleSplit`: chia train/test một lần theo group.

**Rò rỉ dữ liệu (data leakage).** Thông tin từ test lọt vào quá trình huấn luyện. Các dạng hay gặp:

| Dạng rò rỉ | Ví dụ | Cách tránh |
|---|---|---|
| Trùng bệnh nhân | Chia theo ảnh hoặc lát cắt; hai mắt cùng người ở hai phía | Chia theo `patient_id` |
| Tiền xử lý trên toàn bộ dữ liệu | Fit scaler, PCA, chọn đặc trưng, SMOTE trên toàn bộ trước khi chia | Đặt mọi bước vào `Pipeline`, fit trong từng fold |
| Chọn mô hình trên test | Tinh chỉnh siêu tham số theo kết quả test | Tách validation, hoặc dùng nested CV; chỉ chạy test một lần |
| Thời gian | Dùng dữ liệu tương lai để dự đoán quá khứ | Chia theo thời gian |
| Ảnh trùng lặp | Cùng ảnh xuất hiện nhiều lần trong bộ dữ liệu công khai | Khử trùng lặp (dedup) bằng hash hoặc độ tương đồng |

**Ma trận nhầm lẫn và metric phân loại.** TP, FP, TN, FN.

| Metric | Công thức | Ghi chú |
|---|---|---|
| Sensitivity (recall, TPR) | TP / (TP + FN) | Tỷ lệ bỏ sót thấp khi sensitivity cao; quan trọng cho sàng lọc |
| Specificity (TNR) | TN / (TN + FP) | |
| PPV (precision) | TP / (TP + FP) | **Phụ thuộc tỷ lệ bệnh (prevalence)** |
| NPV | TN / (TN + FN) | Phụ thuộc prevalence |
| F1 | 2·PPV·Sens / (PPV + Sens) | |
| Balanced accuracy | (Sens + Spec) / 2 | |
| AUROC | Diện tích dưới đường ROC (TPR theo FPR) | Bằng xác suất một ca dương ngẫu nhiên có điểm cao hơn một ca âm ngẫu nhiên. Không phụ thuộc ngưỡng và prevalence |
| AUPRC (average precision) | Diện tích dưới đường precision–recall | Đường cơ sở bằng prevalence; nhạy hơn AUROC khi lớp dương hiếm |

Ví dụ số, bảng PPV/NPV theo nhiều mức prevalence, likelihood ratio, Wilson CI: [`../notes/buoi-01/18-sensitivity-specificity-dice-iou.md`](../notes/buoi-01/18-sensitivity-specificity-dice-iou.md).

PPV theo prevalence (π): PPV = Sens·π / (Sens·π + (1 − Spec)·(1 − π)). Ví dụ: Sens = Spec = 90%, π = 1% thì PPV = 0,009 / (0,009 + 0,099) ≈ **8,3%**.

**Mất cân bằng lớp (class imbalance).**

- Dùng metric phù hợp: AUROC, AUPRC, sensitivity tại specificity cố định, balanced accuracy.
- Trọng số lớp (`class_weight`), lấy mẫu lại (oversampling, undersampling, SMOTE) **chỉ trong tập train của từng fold**.
- Chọn ngưỡng (threshold) trên validation theo mục tiêu lâm sàng, ví dụ sensitivity ≥ 90%.

**Khoảng tin cậy (confidence interval, CI).**

- Bootstrap: lấy mẫu lại có hoàn lại tập test B lần (ví dụ 1000–2000), tính metric mỗi lần, lấy percentile 2,5 và 97,5 cho CI 95%.
- Khi một bệnh nhân có nhiều ảnh, **bootstrap theo bệnh nhân** (cluster bootstrap), không theo ảnh.
- Với AUROC có thể dùng phương pháp DeLong. Với tỷ lệ như sensitivity có thể dùng khoảng Wilson.
- Metrics Reloaded (Maier-Hein et al., 2024) đưa ra khung chọn metric theo loại bài toán và đặc điểm dữ liệu.

### 3.3. Bẫy thường gặp

- Chia ngẫu nhiên theo ảnh hoặc lát cắt. Kết quả bị **thổi phồng** vì mô hình nhận ra bệnh nhân.
- Fit `StandardScaler`, chọn đặc trưng hoặc SMOTE trước khi chia fold.
- Báo cáo accuracy trên dữ liệu lệch; báo cáo PPV mà không nêu prevalence.
- Báo cáo chỉ một con số, không có CI. Bootstrap theo ảnh làm CI hẹp giả tạo.
- Chọn ngưỡng trên tập test.
- Dùng `predict_proba` của `SVC(probability=True)`: trong scikit-learn 1.9 tham số này đã bị đánh dấu deprecated (cảnh báo xuất hiện khi chạy với 1.10). Để tính AUROC, chỉ cần `decision_function`. Nếu cần xác suất đã hiệu chỉnh, dùng `CalibratedClassifierCV`.

### 3.4. Mã minh họa

**GLCM/LBP/HOG + SVM/RF + `StratifiedGroupKFold` + bootstrap CI theo bệnh nhân.** *Đã chạy* trên dữ liệu giả (40 bệnh nhân × 3 ảnh). Kết quả in ra AUROC và CI 95%; con số không có ý nghĩa vì dữ liệu giả.

```python
import numpy as np
from skimage.feature import graycomatrix, graycoprops, local_binary_pattern, hog
from sklearn.model_selection import StratifiedGroupKFold
from sklearn.pipeline import make_pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import roc_auc_score

def features(img_u8):
    glcm = graycomatrix(img_u8, distances=[1], angles=[0, np.pi/4, np.pi/2, 3*np.pi/4],
                        levels=256, symmetric=True, normed=True)
    f_glcm = [graycoprops(glcm, p).mean()
              for p in ("contrast", "homogeneity", "energy", "correlation")]
    lbp = local_binary_pattern(img_u8, P=8, R=1, method="uniform")   # giá trị 0..P+1
    f_lbp, _ = np.histogram(lbp, bins=np.arange(0, 8 + 3), density=True)
    f_hog = hog(img_u8, orientations=9, pixels_per_cell=(16, 16), cells_per_block=(2, 2))
    return np.concatenate([f_glcm, f_lbp, f_hog])

# X: (n_ảnh, n_đặc_trưng), y: nhãn, groups: patient_id của từng ảnh
cv = StratifiedGroupKFold(n_splits=5, shuffle=True, random_state=42)
models = {
    "SVM": make_pipeline(StandardScaler(), SVC(kernel="rbf", class_weight="balanced")),
    "RF": RandomForestClassifier(n_estimators=200, class_weight="balanced", random_state=0),
}
rng = np.random.default_rng(0)
for name, model in models.items():
    oof = np.zeros(len(y))
    for tr, te in cv.split(X, y, groups):
        assert set(groups[tr]).isdisjoint(groups[te])   # không bệnh nhân nào ở cả hai phía
        model.fit(X[tr], y[tr])                          # scaler fit TRONG fold -> không rò rỉ
        oof[te] = (model.decision_function(X[te]) if name == "SVM"
                   else model.predict_proba(X[te])[:, 1])
    # Bootstrap CI 95% theo BỆNH NHÂN
    pids, aucs = np.unique(groups), []
    for _ in range(1000):
        s = rng.choice(pids, size=len(pids), replace=True)
        idx = np.concatenate([np.where(groups == p)[0] for p in s])
        if len(np.unique(y[idx])) == 2:
            aucs.append(roc_auc_score(y[idx], oof[idx]))
    lo, hi = np.percentile(aucs, [2.5, 97.5])
    print(f"{name}: AUROC={roc_auc_score(y, oof):.3f} (95% CI {lo:.3f}-{hi:.3f})")
```

Lưu ý: ở đây CI tính trên dự đoán out-of-fold, chỉ để minh họa. Trong đồ án, CI chính thức nên tính trên bộ test giữ riêng.

### 3.5. Trắc nghiệm ngắn (A1)

1. Bộ dữ liệu có 500 bệnh nhân, mỗi người 20 lát CT. Cách chia nào **tránh** rò rỉ?
   A. `KFold` trên 10.000 lát  B. `StratifiedKFold` trên lát  C. `GroupKFold` với group = patient_id  D. Chia ngẫu nhiên 80/20 theo lát
2. Bước nào **gây rò rỉ**?
   A. Fit `StandardScaler` trong từng fold  B. Chọn 20 đặc trưng tốt nhất bằng t-test trên toàn bộ dữ liệu rồi mới cross-validation  C. Dùng `Pipeline`  D. Cố định seed
3. Sens = 90%, Spec = 90%, prevalence = 1%. PPV xấp xỉ:
   A. 90%  B. 50%  C. 8%  D. 1%
4. Khi lớp dương rất hiếm, metric nào **nhạy** nhất với hiệu năng trên lớp dương?
   A. Accuracy  B. AUPRC  C. Specificity  D. Tỷ lệ âm tính đúng
5. GLCM homogeneity cao nghĩa là:
   A. Láng giềng có mức xám khác xa nhau  B. Láng giềng có mức xám gần nhau, kết cấu đồng nhất  C. Ảnh nhiều nhiễu  D. Ảnh có nhiều biên
6. Mỗi bệnh nhân có 4 ảnh trong tập test. Bootstrap CI nên lấy mẫu lại theo:
   A. Ảnh  B. Bệnh nhân  C. Pixel  D. Fold

**Đáp án.**

1. **C.** Các cách còn lại đưa lát của cùng một người vào cả train và test.
2. **B.** Việc chọn đặc trưng đã "nhìn thấy" nhãn của tập test.
3. **C.** 0,009 / (0,009 + 0,099) ≈ 8,3%. PPV giảm mạnh khi bệnh hiếm.
4. **B.** Accuracy và specificity bị lớp âm chi phối.
5. **B.** Mẫu số 1 + (i − j)² nhỏ khi i gần j.
6. **B.** Các ảnh cùng bệnh nhân tương quan với nhau. Bootstrap theo ảnh làm CI hẹp giả tạo.

### 3.6. Nguồn đọc thêm

- scikit-image, `graycomatrix`, `graycoprops`, `local_binary_pattern`, `hog`: <https://scikit-image.org/docs/stable/api/skimage.feature.html>
- scikit-learn, `GroupKFold`, `StratifiedGroupKFold`: <https://scikit-learn.org/stable/modules/cross_validation.html#group-k-fold> (chưa mở khi viết; API đã kiểm tra bằng cách chạy mã).
- Zwanenburg A. et al., "The Image Biomarker Standardization Initiative: Standardized Quantitative Radiomics for High-Throughput Image-based Phenotyping," *Radiology* 295 (2020): <https://doi.org/10.1148/radiol.2020191145>
- Maier-Hein L. et al., "Metrics reloaded," *Nature Methods* 21 (2024): <https://doi.org/10.1038/s41592-023-02151-z>
- Roberts et al. 2021; Varoquaux & Cheplygina 2022 (danh mục các lỗi phương pháp luận). Link ở [`05-tai-lieu-tham-khao.md`](05-tai-lieu-tham-khao.md).

---

## Buổi 4. CNN, transfer learning và phân loại ảnh đáy mắt

### 4.1. Khái niệm chính

**Khối cơ bản của CNN.**

- **Tích chập (convolution):** kernel k×k trượt trên ảnh, chia sẻ trọng số, nên số tham số ít và có tính bất biến với dịch chuyển. Kích thước đầu ra: ⌊(N + 2p − k) / s⌋ + 1 (N: kích thước vào, p: padding, s: stride).
- **Trường tiếp nhận (receptive field):** tăng dần theo độ sâu và pooling.
- **Pooling, BatchNorm, ReLU, dropout.** Global average pooling (GAP) thay các lớp fully connected lớn ở cuối mạng.

**Tiến hóa kiến trúc.** Số tham số và top-1 ImageNet dưới đây là của **trọng số torchvision** (ImageNet-1K, single crop), không phải số trong paper gốc.

| Mô hình | Năm (arXiv/hội nghị) | Ý tưởng chính | Tham số | Top-1 (torchvision) |
|---|---|---|---|---|
| AlexNet | 2012 | CNN sâu trên GPU, ReLU, dropout | 61,1M | 56,522% |
| VGG-16 | 2014 | Chồng nhiều conv 3×3 | 138,4M | 71,592% |
| Inception-v3 | 2015 | Nhánh song song nhiều kích thước kernel | 27,2M | 77,294% |
| ResNet-18 / ResNet-50 | 2015 (CVPR 2016) | Kết nối tắt (residual): y = F(x) + x, giúp train mạng rất sâu | 11,7M / 25,6M | 69,758% / 76,13% (V1), 80,858% (V2) |
| DenseNet-121 | 2016 (CVPR 2017) | Mỗi lớp nhận feature map của mọi lớp trước | 8,0M | 74,434% |
| MobileNetV2 | 2018 | Depthwise separable conv, inverted residual, linear bottleneck | 3,5M | 71,878% |
| MobileNetV3-Large | 2019 | Tìm kiếm kiến trúc (NAS), squeeze-excitation, h-swish | 5,5M | 74,042% |
| EfficientNet-B0 / B7 | 2019 | Compound scaling: tăng đồng thời độ sâu, độ rộng, độ phân giải | 5,3M / 66,3M | 77,692% / 84,122% |

Ghi chú: ResNet-50 V1 và V2 có cùng kiến trúc. V2 chỉ khác công thức huấn luyện (recipe), cho thấy recipe ảnh hưởng lớn đến kết quả.

**Depthwise separable convolution (MobileNet).** Thay conv chuẩn D_K×D_K×M×N bằng depthwise D_K×D_K×M rồi pointwise 1×1×M×N. Chi phí tính toán giảm theo tỷ lệ 1/N + 1/D_K². Với kernel 3×3, mức giảm xấp xỉ 8–9 lần.

**Compound scaling (EfficientNet).** Độ sâu d = α^φ, độ rộng w = β^φ, độ phân giải r = γ^φ, với ràng buộc α·β²·γ² ≈ 2, nên FLOPs tăng khoảng 2^φ. Các hệ số α, β, γ tìm bằng grid search trên mô hình B0.

**Transfer learning.**

| Chiến lược | Khi nào dùng |
|---|---|
| Trích đặc trưng (linear probe): đóng băng backbone, chỉ train head | Rất ít dữ liệu; baseline nhanh |
| Fine-tune toàn bộ | Dữ liệu vừa đến nhiều; miền khác xa ImageNet |
| Fine-tune từng giai đoạn: train head trước, sau đó mở dần các lớp, LR nhỏ cho backbone (discriminative LR) | Tránh phá hỏng đặc trưng pretrained ở các epoch đầu |

Thực hành tốt: chuẩn hóa ảnh theo mean/std của trọng số pretrained; dùng đúng độ phân giải pretrain hoặc lớn hơn; dùng AdamW và cosine schedule kèm warmup; dừng sớm (early stopping) theo metric trên validation.

**Phân loại ảnh đáy mắt.**

- **Bệnh võng mạc đái tháo đường (diabetic retinopathy, DR):** thang quốc tế ICDR có 5 mức: không DR, không tăng sinh (NPDR) nhẹ, vừa, nặng, và tăng sinh (PDR). Bài toán thường gặp:
  - phân loại 5 mức (đánh giá bằng quadratic weighted kappa);
  - phân loại nhị phân **DR cần chuyển tuyến (referable DR)**. Gulshan et al. (2016) định nghĩa là "DR mức vừa trở lên hoặc phù hoàng điểm cần chuyển tuyến".
- **Thoái hóa hoàng điểm tuổi già (age-related macular degeneration, AMD):** dấu hiệu chính là drusen và thay đổi sắc tố. Thể muộn gồm teo địa dư (geographic atrophy) và thể tân mạch (neovascular, thể "ướt"). OCT thường cho thông tin tốt hơn fundus để phát hiện thể ướt.
- **Ví dụ kinh điển: Gulshan et al., JAMA 2016.**
  - Kiến trúc Inception-v3, train trên 128.175 ảnh.
  - EyePACS-1 (9.963 ảnh, 4.997 bệnh nhân): AUC 0,991.
  - Messidor-2 (1.748 ảnh, 874 bệnh nhân): AUC 0,990.
  - Tại điểm vận hành specificity cao: EyePACS-1 đạt sensitivity 90,3%, specificity 98,1%; Messidor-2 đạt sensitivity 87,0%, specificity 98,5%.
- **Tiền xử lý fundus:** cắt viền đen, resize giữ tỷ lệ, chuẩn hóa màu hoặc CLAHE (tùy chọn). Augmentation an toàn gồm xoay và thay đổi nhẹ độ sáng/tương phản. Lật ngang biến mắt trái thành mắt phải; với phân loại bệnh thường chấp nhận được, nhưng phải cân nhắc nếu nhãn phụ thuộc vị trí.
- **Mức đánh giá:** hai mắt của cùng bệnh nhân tương quan với nhau. Chia theo bệnh nhân. Có thể gộp dự đoán theo mắt hoặc theo bệnh nhân (lấy max hoặc mean) nếu nhãn lâm sàng ở mức bệnh nhân.

### 4.2. Bẫy thường gặp

- Quên chuẩn hóa ảnh theo mean/std của trọng số pretrained, hoặc dùng sai độ phân giải.
- Dùng LR lớn khi fine-tune toàn bộ, làm mất đặc trưng pretrained (catastrophic forgetting).
- So sánh mô hình với recipe khác nhau (số epoch, augmentation, độ phân giải), nên baseline không công bằng.
- Chọn checkpoint tốt nhất theo test.
- Ảnh hai mắt của một người nằm ở cả train và test.
- Báo cáo top-1 ImageNet như một đảm bảo hiệu năng trên ảnh y khoa. Đây chỉ là chỉ báo thô.
- Dùng nguyên transform train mặc định của `timm` (`create_transform(..., is_training=True)`): khi chạy thử, nó gồm `RandomResizedCrop` với scale (0,08; 1,0) và `ColorJitter` 0,6–1,4. Với fundus, crop 8% ảnh có thể cắt mất tổn thương, đổi màu mạnh có thể làm sai dấu hiệu. Nên tự định nghĩa augmentation nhẹ hơn.

### 4.3. Mã minh họa

**Fine-tune hai giai đoạn với `timm`.** *Đã chạy* với `pretrained=False` (chạy offline) và tensor ngẫu nhiên. Khi làm thật, đặt `pretrained=True` để tải trọng số ImageNet (cần Internet). Kết quả kiểm tra: head có 2.562 tham số train được; `resolve_data_config` trả về input (3, 224, 224) và mean/std của ImageNet.

```python
import torch, timm
from timm.data import resolve_data_config, create_transform

model = timm.create_model("efficientnet_b0", pretrained=True, num_classes=2)

# Giai đoạn 1: đóng băng backbone, chỉ train classifier head
for p in model.parameters():
    p.requires_grad = False
for p in model.get_classifier().parameters():
    p.requires_grad = True

# Giai đoạn 2: mở toàn bộ; LR nhỏ cho backbone, LR lớn hơn cho head
for p in model.parameters():
    p.requires_grad = True
head_ids = {id(p) for p in model.get_classifier().parameters()}
opt = torch.optim.AdamW([
    {"params": [p for p in model.parameters() if id(p) not in head_ids], "lr": 1e-5},
    {"params": model.get_classifier().parameters(), "lr": 1e-3}], weight_decay=1e-4)

cfg = resolve_data_config({}, model=model)    # input_size, mean, std đúng với trọng số
tf_eval = create_transform(**cfg)             # transform cho val/test
tf_train = create_transform(**cfg, is_training=True)

# Loss có trọng số lớp cho dữ liệu lệch
criterion = torch.nn.CrossEntropyLoss(weight=torch.tensor([1.0, 3.0]))
```

Danh sách tên mô hình: `timm.list_models("efficientnet*", pretrained=True)`.

### 4.4. Trắc nghiệm ngắn (A1)

1. Đóng góp chính của ResNet là:
   A. Kernel 11×11  B. Kết nối tắt (residual connection) giúp train mạng rất sâu  C. Depthwise conv  D. Attention
2. Theo bảng trọng số torchvision, mô hình nào có **ít tham số nhất**?
   A. ResNet-50  B. VGG-16  C. MobileNetV2  D. EfficientNet-B7
3. EfficientNet mở rộng mô hình bằng cách:
   A. Chỉ tăng độ sâu  B. Chỉ tăng độ phân giải  C. Tăng đồng thời độ sâu, độ rộng, độ phân giải theo một hệ số chung φ  D. Thêm attention
4. Có 800 ảnh fundus có nhãn. Chiến lược khởi đầu hợp lý là:
   A. Train từ đầu ViT-Huge  B. Dùng trọng số ImageNet, train head trước rồi fine-tune với LR nhỏ  C. Không chuẩn hóa ảnh  D. Chọn epoch theo test
5. Trong Gulshan et al. (2016), "referable DR" là:
   A. Mọi mức DR  B. DR mức vừa trở lên hoặc phù hoàng điểm cần chuyển tuyến  C. Chỉ PDR  D. Chỉ AMD
6. Lý do ResNet-50 V2 của torchvision có top-1 cao hơn V1 khoảng 4,7 điểm phần trăm:
   A. Kiến trúc sâu hơn  B. Công thức huấn luyện tốt hơn, cùng kiến trúc  C. Dữ liệu test khác  D. Nhiều tham số hơn

**Đáp án.**

1. **B.**
2. **C.** 3,5M tham số.
3. **C.**
4. **B.** Train từ đầu một mô hình lớn trên 800 ảnh dễ overfit.
5. **B.**
6. **B.** Cả hai đều 25,6M tham số; 80,858% so với 76,13%.

### 4.5. Nguồn đọc thêm

- torchvision, bảng trọng số pretrained: <https://docs.pytorch.org/vision/stable/models.html>
- timm docs: <https://huggingface.co/docs/timm> (chưa mở khi viết; API đã kiểm tra bằng cách chạy mã).
- Krizhevsky A. et al., "ImageNet classification with deep convolutional neural networks," *Communications of the ACM* 60 (2017), bản tạp chí của bài NeurIPS 2012: <https://doi.org/10.1145/3065386>
- Simonyan K. & Zisserman A., "Very Deep Convolutional Networks for Large-Scale Image Recognition" (VGG): <https://arxiv.org/abs/1409.1556>
- Howard A.G. et al., "MobileNets": <https://arxiv.org/abs/1704.04861>; Sandler M. et al., "MobileNetV2": <https://arxiv.org/abs/1801.04381>
- ResNet, DenseNet, EfficientNet, Gulshan 2016: xem [`05-tai-lieu-tham-khao.md`](05-tai-lieu-tham-khao.md), mục B và C.

---

## Buổi 5. Phân đoạn ảnh: FCN, U-Net, nnU-Net, 3D U-Net

### 5.1. Khái niệm chính

**Kiến trúc.**

| Mô hình | Ý tưởng chính |
|---|---|
| FCN (Long et al., 2014/CVPR 2015) | Thay các lớp fully connected bằng conv, nên nhận ảnh kích thước bất kỳ và cho bản đồ dự đoán dày đặc. Upsampling bằng transposed conv, kết hợp feature nông và sâu (FCN-32s, 16s, 8s) |
| U-Net (Ronneberger et al., 2015) | Encoder–decoder đối xứng. **Skip connection nối (concatenate)** feature map encoder sang decoder cùng mức, giữ chi tiết không gian. Hiệu quả với ít dữ liệu, kết hợp augmentation biến dạng đàn hồi |
| 3D U-Net (Çiçek et al., 2016) | Conv 3D cho volume; học được từ chú thích thưa (chỉ một số lát có nhãn) |
| V-Net (Milletari et al., 2016) | U-Net 3D có residual; đề xuất loss dựa trên Dice |
| nnU-Net (Isensee et al., 2021) | **Không phải kiến trúc mới** mà là quy trình tự cấu hình: đọc "dataset fingerprint" (spacing, kích thước, cường độ) để tự chọn tiền xử lý, patch size, batch size, độ sâu mạng, chuẩn hóa. Train 5-fold CV; chọn cấu hình hoặc ensemble tốt nhất |

Các cấu hình của nnU-Net v2: `2d`, `3d_fullres`, `3d_lowres` và `3d_cascade_fullres` (cascade bị bỏ qua khi ảnh nhỏ). Loss mặc định là Dice + CE, kèm deep supervision. nnU-Net Revisited (MICCAI 2024) cho thấy nhiều kiến trúc "mới" không vượt baseline U-Net được cấu hình tốt khi đánh giá nghiêm ngặt.

**Metric phân đoạn.** A là dự đoán, B là ground truth.

| Metric | Công thức | Ghi chú |
|---|---|---|
| Dice (DSC, F1) | 2\|A∩B\| / (\|A\| + \|B\|) = 2TP / (2TP + FP + FN) | Từ 0 đến 1 |
| IoU (Jaccard) | \|A∩B\| / \|A∪B\| = TP / (TP + FP + FN) | Dice = 2·IoU / (1 + IoU); IoU ≤ Dice |
| Hausdorff 95% (HD95) | Percentile 95 của khoảng cách giữa hai biên | Đo sai số biên (mm); nhạy với vùng dự đoán lạc |
| NSD (normalized surface distance) | Tỷ lệ biên nằm trong dung sai τ mm | Hữu ích khi cần biên chính xác; xem Metrics Reloaded để chọn metric |

Dice nhạy với vật thể nhỏ: lệch vài voxel làm Dice của tổn thương nhỏ giảm mạnh. Ví dụ số, trung bình theo ca so với gộp toàn bộ, quy ước khi vùng rỗng: [`../notes/buoi-01/18-sensitivity-specificity-dice-iou.md`](../notes/buoi-01/18-sensitivity-specificity-dice-iou.md), mục 18.5. Khi ground truth rỗng, Dice không xác định, phải quy ước cách xử lý.

**Loss.**

- **Cross-entropy theo pixel:** L_CE = −(1/N) Σᵢ Σ_c g_{i,c} log p_{i,c}. Ổn định, nhưng bị lớp nền (background) chiếm ưu thế khi vùng quan tâm nhỏ. Có thể thêm trọng số lớp.
- **Soft Dice loss:** L_Dice = 1 − (2 Σᵢ pᵢgᵢ + ε) / (Σᵢ pᵢ + Σᵢ gᵢ + ε), với p là xác suất dự đoán (không phải nhãn đã ngưỡng hóa) và g là ground truth. Biến thể của V-Net dùng Σp² + Σg² ở mẫu số (tham số `squared_pred=True` trong MONAI). Dice loss ít bị ảnh hưởng bởi mất cân bằng lớp, nhưng gradient kém ổn định khi vùng rất nhỏ.
- **Kết hợp Dice + CE** (`DiceCELoss` trong MONAI; mặc định của nnU-Net) thường ổn định và cho kết quả tốt.
- Biến thể khác: Focal loss, Tversky loss (đặt trọng số khác nhau cho FP và FN).

**Phân đoạn u não trên BraTS.**

| Mục | BraTS 2021 (Baid et al., 2021) |
|---|---|
| Dữ liệu | MRI đa tham số (mpMRI) trước mổ của 2.040 bệnh nhân u thần kinh đệm (glioma) |
| Chia | Train 1.251, validation 219, test 570 ca |
| Chuỗi MRI | T1, T1Gd (T1 có gadolinium), T2, T2-FLAIR |
| Tiền xử lý | Chuyển DICOM sang NIfTI, đăng ký (co-register) vào template SRI24, resample về 1 mm³ đẳng hướng, loại bỏ hộp sọ (skull-stripping) |
| Kích thước volume | 240 × 240 × 155 voxel (xác nhận gián tiếp, xem mục Nguồn) |
| Nhãn | 1 = hoại tử lõi u (NCR), 2 = phù quanh u (ED), 4 = u ngấm thuốc (ET), 0 = còn lại |
| Vùng đánh giá | ET = {4}; lõi u TC = {1, 4}; toàn bộ u WT = {1, 2, 4} |
| Metric | Dice và Hausdorff 95% cho từng vùng ET, TC, WT |
| Task phụ | Phân loại methyl hóa promoter MGMT (radiogenomics) |

Một ca BraTS cụ thể (tên file, ý nghĩa từng chuỗi MRI, checklist kiểm tra trước khi train, code mở ca): [`../notes/buoi-01/16-bon-loai-ca-anh-cxr-fundus-ct-brats.md`](../notes/buoi-01/16-bon-loai-ca-anh-cxr-fundus-ct-brats.md), mục 16.4.

**Thay đổi từ BraTS 2023.** ET được đánh nhãn **3** thay vì 4, nên các vùng là ET = {3}, TC = {1, 3}, WT = {1, 2, 3}. Tên nhãn 2 cũng khác nhau giữa các cohort 2023: ED với glioma người lớn, SNFH (surrounding non-enhancing FLAIR hyperintensity) với di căn và u màng não. Trước khi train, **luôn kiểm tra `np.unique(seg)`**.

Vì ba vùng **lồng nhau** (ET ⊂ TC ⊂ WT), cách làm phổ biến là dự đoán 3 kênh nhị phân với sigmoid (region-based training) thay vì softmax 4 lớp. nnU-Net hỗ trợ cách này (region-based training): trong `dataset.json`, mỗi vùng được khai báo là danh sách nhãn, kèm `regions_class_order`. Ví dụ BraTS trong tài liệu nnU-Net **ánh xạ lại nhãn** thành 1 = phù, 2 = hoại tử/không ngấm thuốc, 3 = ET, nên `whole_tumor: [1, 2, 3]`, `tumor_core: [2, 3]`, `enhancing_tumor: 3`. Thứ tự này khác cả quy ước 2021 lẫn 2023.

### 5.2. Bẫy thường gặp

- Dùng nhầm quy ước nhãn 2021 (ET = 4) cho dữ liệu 2023 (ET = 3), hoặc ngược lại. Vùng ET và TC sẽ sai hoàn toàn.
- Dùng softmax cho các vùng chồng nhau mà vẫn tính metric theo vùng.
- Tính Dice trên batch thay vì trên từng ca, rồi so với số liệu của paper tính theo ca.
- Resample nhãn bằng nội suy tuyến tính.
- Với nnU-Net, nhãn phải là số nguyên **liên tiếp** (0, 1, 2, 3…). Nhãn BraTS 2021 (0, 1, 2, 4) phải được ánh xạ lại trước khi chuyển sang định dạng nnU-Net.
- Chỉ báo cáo Dice trung bình, bỏ qua HD95 và phân phối theo ca (boxplot).
- Đặt các lát của cùng một volume vào cả train và test khi train U-Net 2D.

### 5.3. Mã minh họa

**(a) 3D U-Net (MONAI) + `DiceCELoss` + `DiceMetric` + sliding-window inference.** *Đã chạy* trên tensor ngẫu nhiên kích thước 64³, chạy được trên CPU.

```python
import torch
from monai.networks.nets import UNet
from monai.losses import DiceCELoss
from monai.metrics import DiceMetric
from monai.transforms import ConvertToMultiChannelBasedOnBratsClasses
from monai.inferers import sliding_window_inference

# 4 kênh vào (T1, T1Gd, T2, FLAIR), 3 kênh ra (TC, WT, ET)
net = UNet(spatial_dims=3, in_channels=4, out_channels=3,
           channels=(16, 32, 64, 128), strides=(2, 2, 2), num_res_units=2)

seg = torch.randint(0, 4, (2, 1, 64, 64, 64))                  # nhãn giả 0..3
conv = ConvertToMultiChannelBasedOnBratsClasses(et_label=3)     # BraTS 2023; dùng 4 cho 2021
target = torch.stack([conv(s) for s in seg]).float()            # (B, 3, D, H, W): TC, WT, ET

loss_fn = DiceCELoss(sigmoid=True)       # vùng lồng nhau -> sigmoid, không softmax
x = torch.randn(2, 4, 64, 64, 64)
loss = loss_fn(net(x), target)
loss.backward()

net.eval()
with torch.no_grad():
    logits = sliding_window_inference(x, roi_size=(48, 48, 48), sw_batch_size=2,
                                      predictor=net, overlap=0.5)
dice = DiceMetric(include_background=True, reduction="mean_batch")
dice(y_pred=(torch.sigmoid(logits) > 0.5).float(), y=target)
print("Dice TC/WT/ET:", dice.aggregate().tolist())
```

Ghi chú: với phân đoạn nhiều lớp loại trừ nhau, dùng `DiceCELoss(to_onehot_y=True, softmax=True)` và nhãn dạng (B, 1, …).

**(b) Dice tự viết bằng NumPy** (*đã chạy*, kiểm tra Dice = 2·IoU/(1+IoU)):

```python
import numpy as np
def dice_iou(pred, gt):
    tp = np.logical_and(pred, gt).sum(); fp = np.logical_and(pred, ~gt).sum()
    fn = np.logical_and(~pred, gt).sum()
    return 2 * tp / (2 * tp + fp + fn), tp / (tp + fp + fn)
```

**(c) nnU-Net v2** (*chưa chạy*, cần dữ liệu và GPU; lệnh lấy từ tài liệu chính thức):

```bash
# Cấu trúc: nnUNet_raw/Dataset001_BrainTumour/{imagesTr, labelsTr, imagesTs, dataset.json}
# Ảnh: {CASE}_{XXXX}.nii.gz với XXXX là mã kênh 4 chữ số (0000, 0001, ...); nhãn: {CASE}.nii.gz
nnUNetv2_plan_and_preprocess -d 1 --verify_dataset_integrity
nnUNetv2_train 1 3d_fullres 0          # lặp lại cho fold 0..4
nnUNetv2_find_best_configuration 1 -c 2d 3d_fullres
nnUNetv2_predict -i INPUT_DIR -o OUTPUT_DIR -d 1 -c 3d_fullres
```

### 5.4. Trắc nghiệm ngắn (A1)

1. Điểm khác biệt chính của U-Net so với FCN là:
   A. Không có decoder  B. Skip connection nối feature encoder–decoder cùng mức trong kiến trúc đối xứng  C. Dùng attention  D. Chỉ làm việc với ảnh 3D
2. Dự đoán có TP = 40, FP = 10, FN = 10. Dice và IoU lần lượt là:
   A. 0,80 và 0,67  B. 0,67 và 0,80  C. 0,80 và 0,80  D. 0,40 và 0,50
3. nnU-Net đóng góp chủ yếu ở:
   A. Một khối attention mới  B. Quy trình tự cấu hình tiền xử lý, kiến trúc, huấn luyện dựa trên đặc điểm dữ liệu  C. Một loss mới  D. Một bộ dữ liệu mới
4. Trong BraTS 2021, tumor core (TC) gồm các nhãn:
   A. {4}  B. {1, 4}  C. {1, 2, 4}  D. {2}
5. Vì sao Dice loss phù hợp khi vùng u chỉ chiếm 1% thể tích?
   A. Nó tính trên vùng chồng lấp, nên ít bị lớp nền chiếm ưu thế  B. Nó luôn có gradient ổn định hơn CE  C. Nó không cần ground truth  D. Nó tối ưu HD95
6. Dữ liệu BraTS 2023 có `np.unique(seg) = [0, 1, 2, 3]`. Vùng ET là:
   A. Nhãn 4  B. Nhãn 3  C. Nhãn 1  D. Nhãn 2 và 3

**Đáp án.**

1. **B.**
2. **A.** Dice = 80/100 = 0,80; IoU = 40/60 ≈ 0,67. Kiểm tra: 2·0,667/1,667 = 0,80.
3. **B.**
4. **B.** NCR và ET; WT thêm ED.
5. **A.** Lưu ý: gradient của Dice loss có thể kém ổn định, nên thường kết hợp với CE.
6. **B.** Quy ước từ BraTS 2023.

### 5.5. Nguồn đọc thêm

- nnU-Net, định dạng dữ liệu: <https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/dataset_format.md>
- nnU-Net, hướng dẫn sử dụng: <https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/how_to_use_nnunet.md>
- nnU-Net, chuẩn hóa cường độ: <https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/explanation_normalization.md>
- MONAI losses (mã nguồn `DiceLoss`, `DiceCELoss`): <https://github.com/Project-MONAI/MONAI/blob/dev/monai/losses/dice.py>
- Long J. et al., "Fully Convolutional Networks for Semantic Segmentation": <https://arxiv.org/abs/1411.4038>
- Milletari F. et al., "V-Net": <https://arxiv.org/abs/1606.04797>
- U-Net, 3D U-Net, nnU-Net, nnU-Net Revisited, BraTS (Menze 2015, Bakas 2018, Baid 2021), MSD: xem [`05-tai-lieu-tham-khao.md`](05-tai-lieu-tham-khao.md), mục D và I.

---

## Buổi 6. Vision Transformer (ViT) và Swin Transformer

### 6.1. Khái niệm chính

**Self-attention (scaled dot-product).** Với chuỗi token X ∈ ℝ^{N×D}:

- Q = XW_Q, K = XW_K, V = XW_V.
- **Attention(Q, K, V) = softmax(QKᵀ / √d_k) · V.** Mỗi hàng của ma trận attention A = softmax(·) có tổng bằng 1. Chia √d_k để tích vô hướng không quá lớn, tránh softmax bão hòa.
- **Multi-head (MHSA):** chạy h đầu song song, mỗi đầu có d_k = D/h, nối (concat) kết quả rồi nhân W_O.
- Độ phức tạp O(N²·D) theo số token N, nên tốn bộ nhớ khi ảnh lớn hoặc ảnh 3D.

**ViT (Dosovitskiy et al., ICLR 2021).**

- **Patch embedding:** chia ảnh H×W thành các patch P×P, số token N = HW/P². Ví dụ ảnh 224×224, P = 16 cho N = 14 × 14 = 196. Mỗi patch được chiếu tuyến tính sang D chiều (D = 768 với ViT-B). Khi cài đặt, phép chiếu này là `Conv2d(kernel_size=P, stride=P)`.
- Thêm token **[CLS]** học được ở đầu chuỗi (tổng cộng 197 token) và **position embedding** học được: z₀ = [x_cls; x¹E; …; x^N E] + E_pos.
- **Encoder block (pre-norm):** z' = z + MSA(LN(z)); z'' = z' + MLP(LN(z')), với MLP hai lớp dùng GELU.
- Đầu phân loại lấy đầu ra tại [CLS] (hoặc trung bình các token).
- **Inductive bias yếu:** không có tính cục bộ và bất biến dịch chuyển như CNN. ViT cần pretrain trên dữ liệu rất lớn mới vượt CNN, nên trên ảnh y khoa gần như luôn dùng trọng số pretrained.
- Số tham số (đếm bằng `timm`, khớp torchvision): ViT-B/16 ≈ 86,6M; ViT-L/16 ≈ 304,3M. Top-1 của ViT-B/16 (trọng số torchvision IMAGENET1K_V1) là 81,072%.

**Swin Transformer (Liu et al., ICCV 2021).**

- **Patch nhỏ (4×4)** và **attention trong cửa sổ cục bộ (window, M×M, M = 7)**. Chi phí tăng **tuyến tính** theo kích thước ảnh thay vì bậc hai. Theo paper: Ω(MSA) = 4hwC² + 2(hw)²C, còn Ω(W-MSA) = 4hwC² + 2M²hwC (h, w: số patch theo chiều cao và rộng; C: số kênh).
- **Shifted window (SW-MSA):** block xen kẽ dịch cửa sổ đi ⌊M/2⌋ patch để thông tin trao đổi giữa các cửa sổ.
- **Patch merging:** gộp 2×2 patch láng giềng sau mỗi stage, tạo **feature map phân cấp** ở các mức 1/4, 1/8, 1/16, 1/32 giống CNN. Nhờ đó Swin dùng tốt cho phân đoạn và phát hiện, và là encoder của Swin UNETR (buổi 10). Ảnh 224×224 cho feature cuối 7×7×768 với Swin-T.
- Dùng **relative position bias** thay cho absolute position embedding.
- Số liệu: Swin-T 28,3M tham số, top-1 81,474%; Swin-B 87,8M, top-1 83,582% (trọng số torchvision). Abstract của paper báo cáo 87,3% top-1 trên ImageNet-1K cho cấu hình tốt nhất.

**So sánh nhanh.**

| | CNN (ResNet, EfficientNet) | ViT | Swin |
|---|---|---|---|
| Inductive bias | Cục bộ, bất biến dịch chuyển | Yếu | Trung bình (cửa sổ cục bộ) |
| Receptive field | Tăng dần theo độ sâu | Toàn cục ngay từ lớp đầu | Cục bộ, mở rộng qua shift và merging |
| Feature map | Phân cấp | Một độ phân giải (1/16) | Phân cấp |
| Chi phí theo độ phân giải | Tuyến tính | Bậc hai | Tuyến tính |
| Cần dữ liệu | Ít hơn | Nhiều (hoặc pretrain mạnh) | Trung bình |

**Fine-tune trên dữ liệu y khoa.**

- Luôn bắt đầu từ trọng số pretrained: ImageNet-1K/21K, hoặc trọng số tự giám sát trong miền như RETFound cho ảnh võng mạc (buổi 11).
- LR nhỏ (khoảng 1e-5 đến 1e-4 với AdamW), warmup, cosine decay. Có thể dùng layer-wise LR decay (LR giảm dần về phía các lớp đầu).
- Đổi độ phân giải đầu vào: cần nội suy position embedding. `timm` hỗ trợ qua tham số `img_size` khi `create_model`.
- Augmentation mạnh hơn CNN (RandAugment, Mixup/CutMix) thường giúp ViT. Kiểm tra augmentation có hợp lý về mặt y khoa không.
- So sánh với CNN **trên cùng split, cùng ngân sách tuning** (baseline 3 trong lộ trình).
- Attention map không phải là giải thích đáng tin cậy nếu chưa qua sanity check (buổi 12).

### 6.2. Bẫy thường gặp

- Train ViT từ đầu trên vài nghìn ảnh rồi kết luận "Transformer kém hơn CNN".
- Dùng LR của CNN (ví dụ 1e-3) cho ViT, làm mô hình phân kỳ hoặc quên đặc trưng pretrained.
- Quên rằng chi phí ViT tăng bậc hai: tăng ảnh từ 224 lên 448 làm số token tăng 4 lần (196 lên 784), chi phí attention tăng khoảng 16 lần.
- Nhầm Swin với ViT về đầu ra: `swin.forward_features` trong `timm` trả về tensor dạng NHWC (1, 7, 7, 768), không phải (1, N, D).
- So sánh ViT và CNN với độ phân giải hoặc recipe khác nhau.

### 6.3. Mã minh họa

**Self-attention tự viết, patch embedding của ViT, đầu ra của Swin (`timm`).** *Đã chạy* (`pretrained=False`, tensor ngẫu nhiên). Kết quả in ra: patch tokens (1, 196, 768); features (1, 197, 768); Swin features (1, 7, 7, 768).

```python
import torch, timm

def attention(X, Wq, Wk, Wv):
    Q, K, V = X @ Wq, X @ Wk, X @ Wv
    A = torch.softmax(Q @ K.transpose(-2, -1) / K.shape[-1] ** 0.5, dim=-1)
    return A @ V, A

X = torch.randn(1, 197, 64)                        # 196 patch + 1 [CLS]
W = [torch.randn(64, 64) * 0.1 for _ in range(3)]
out, A = attention(X, *W)
print(out.shape, A.shape, float(A.sum(-1).mean()))  # mỗi hàng của A cộng lại bằng 1

vit = timm.create_model("vit_base_patch16_224", pretrained=False, num_classes=2)
img = torch.randn(1, 3, 224, 224)
print(vit.patch_embed(img).shape)        # (1, 196, 768): Conv2d k=16, s=16
print(vit.forward_features(img).shape)   # (1, 197, 768): thêm [CLS]
print(vit(img).shape)                    # (1, 2)

swin = timm.create_model("swin_tiny_patch4_window7_224", pretrained=False, num_classes=2)
print(swin.forward_features(img).shape)  # (1, 7, 7, 768): NHWC, 224/32 = 7

n_params = sum(p.numel() for p in vit.parameters())   # khoảng 86M (head 2 lớp)
```

Khi fine-tune thật, đặt `pretrained=True` và dùng lại mẫu hai giai đoạn ở buổi 4.

### 6.4. Trắc nghiệm ngắn (A1)

1. Ảnh 224×224, patch 16×16. ViT có bao nhiêu patch token (chưa tính [CLS])?
   A. 14  B. 196  C. 256  D. 3136
2. Trong công thức attention, vì sao chia cho √d_k?
   A. Để chuẩn hóa ảnh  B. Để tích vô hướng không quá lớn, tránh softmax bão hòa và gradient nhỏ  C. Để giảm số tham số  D. Để thêm thông tin vị trí
3. Vì sao Swin có chi phí tuyến tính theo kích thước ảnh?
   A. Không dùng attention  B. Attention chỉ tính trong cửa sổ cục bộ kích thước cố định M×M  C. Dùng patch 32×32  D. Bỏ MLP
4. Ưu điểm của Swin so với ViT cho bài toán phân đoạn là:
   A. Ít tham số hơn mọi CNN  B. Có feature map phân cấp nhiều độ phân giải, phù hợp kiến trúc kiểu U-Net  C. Không cần pretrain  D. Không có position bias
5. Có 3.000 ảnh X-quang. Cách hợp lý để so sánh ViT với ResNet-50 là:
   A. Train ViT từ đầu, ResNet dùng pretrained  B. Cả hai dùng pretrained, cùng split, cùng độ phân giải, cùng ngân sách tuning  C. So trên hai split khác nhau  D. Chọn epoch theo test
6. Tăng ảnh vào ViT/16 từ 224 lên 448. Chi phí phần attention tăng khoảng:
   A. 2 lần  B. 4 lần  C. 16 lần  D. Không đổi

**Đáp án.**

1. **B.** (224/16)² = 196.
2. **B.**
3. **B.** Số cửa sổ tỷ lệ với hw, mỗi cửa sổ có chi phí cố định.
4. **B.** Đây là lý do Swin UNETR dùng Swin làm encoder.
5. **B.**
6. **C.** Số token tăng 4 lần (196 lên 784), chi phí O(N²) tăng 16 lần.

### 6.5. Nguồn đọc thêm

- Dosovitskiy A. et al., "An Image is Worth 16x16 Words": <https://arxiv.org/abs/2010.11929>
- Liu Z. et al., "Swin Transformer": <https://arxiv.org/abs/2103.14030>
- Vaswani A. et al., "Attention Is All You Need," NeurIPS 2017: <https://arxiv.org/abs/1706.03762> (chưa mở khi viết).
- torchvision, bảng trọng số ViT và Swin: <https://docs.pytorch.org/vision/stable/models.html>
- Prince, *Understanding Deep Learning*, chương Transformers: <https://udlbook.github.io/udlbook/>

---

## Nguồn và kiểm chứng

Ngày tra: **23/12/2026**.

### A. Link đã mở và nội dung đã đối chiếu

| Nguồn | Đã đối chiếu |
|---|---|
| DICOM PS3.3 C.11.1: <https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.html> | Rescale Intercept (0028,1052), Rescale Slope (0028,1053), Rescale Type (0028,1054); "Output units = m*SV + b" |
| DICOM PS3.3 C.11.2: <https://dicom.nema.org/medical/dicom/current/output/chtml/part03/sect_C.11.2.html> | Window Center (0028,1050), Window Width (0028,1051), VOI LUT Function (0028,1056); công thức LINEAR |
| Wikipedia, Hounsfield scale: <https://en.wikipedia.org/wiki/Hounsfield_scale> | Công thức HU; bảng HU của các mô |
| Kết quả WebSearch trích Radiopaedia "Windowing (CT)" | Lung W1500/L−600, mediastinum W350/L50, brain W80/L40, bone W1800/L400. **Trang Radiopaedia trả về 403 khi mở trực tiếp**, nên chỉ xác nhận gián tiếp |
| <https://kevalnagda.github.io/ct-windowing> | Các biến thể: lung W1600/L−600 hoặc W1500/L−500; brain W70/L30–35; bone W2000/L500 hoặc W3000/L1000; soft tissue W350/L50; abdomen W400/L40; liver W160/L60 |
| pydicom `apply_modality_lut`: <https://pydicom.github.io/pydicom/stable/reference/generated/pydicom.pixels.apply_modality_lut.html> | Chức năng và kiểu trả về |
| scikit-image `skimage.feature`: <https://scikit-image.org/docs/stable/api/skimage.feature.html> | Công thức `graycoprops`; chữ ký `graycomatrix`, `local_binary_pattern`, mặc định của `hog` |
| torchvision models: <https://docs.pytorch.org/vision/stable/models.html> | Số tham số và Acc@1 của AlexNet, VGG-16, ResNet-18/50, DenseNet-121, Inception-v3, MobileNetV2/V3-L, EfficientNet-B0/B7, ViT-B/16, Swin-T/B |
| Gulshan et al. 2016, JAMA: <https://jamanetwork.com/journals/jama/fullarticle/2588763> | 128.175 ảnh train; EyePACS-1 9.963 ảnh / 4.997 bệnh nhân, AUC 0,991; Messidor-2 1.748 ảnh / 874 bệnh nhân, AUC 0,990; sensitivity/specificity tại điểm specificity cao; Inception-v3; định nghĩa referable DR |
| Baid et al. 2021 (BraTS 2021): <https://arxiv.org/abs/2107.02314> và bản PDF | 2.040 bệnh nhân; train/val/test 1.251/219/570; T1, T1Gd, T2, T2-FLAIR; SRI24, 1 mm³, skull-stripping; nhãn 1 NCR, 2 ED, 4 ET; metric Dice và HD95 |
| Kết quả WebSearch về BraTS 2023 (BraTS-METS 2023 paper <https://arxiv.org/pdf/2306.00838>; tài liệu cộng đồng) | Từ 2023, ET = nhãn 3; SNFH là tên nhãn 2 ở cohort METS/MEN. Kích thước 240×240×155 được trích từ một paper trong kết quả tìm kiếm |
| nnU-Net docs: [dataset_format](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/dataset_format.md), [how_to_use](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/how_to_use_nnunet.md), [normalization](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/explanation_normalization.md), [region_based_training](https://github.com/MIC-DKFZ/nnUNet/blob/master/documentation/region_based_training.md) | Cấu trúc thư mục, quy tắc tên file, nhãn liên tiếp, các lệnh và cấu hình, 5-fold, chuẩn hóa CT, khai báo regions cho BraTS |
| MONAI `dice.py`: <https://github.com/Project-MONAI/MONAI/blob/dev/monai/losses/dice.py> | Vai trò `smooth_nr`, `smooth_dr`; `DiceCELoss` là tổng có trọng số `lambda_dice`, `lambda_ce` |
| arXiv abstract ViT: <https://arxiv.org/abs/2010.11929>; Swin: <https://arxiv.org/abs/2103.14030> | Swin: 87,3% top-1 ImageNet-1K; độ phức tạp tuyến tính theo kích thước ảnh |
| arXiv API (export.arxiv.org) | Tên bài và ngày đăng: FCN 1411.4038, VGG 1409.1556, MobileNets 1704.04861, MobileNetV2 1801.04381, V-Net 1606.04797 |
| Crossref API | IBSI (Zwanenburg, *Radiology* 295, 2020); AlexNet (Krizhevsky, *CACM* 60, 2017); nnU-Net (Isensee, *Nature Methods* 18) |

### B. Kiểm chứng bằng cách chạy mã local

- Chữ ký API được kiểm tra bằng `inspect.signature`: `DiceLoss`, `DiceCELoss`, `ScaleIntensityRanged`, `NormalizeIntensityd`, `UNet` (MONAI 1.6.2); `apply_modality_lut`, `apply_voi_lut` (pydicom 3.0.2). `ConvertToMultiChannelBasedOnBratsClasses` có tham số `et_label` (3 hoặc 4); mã nguồn tạo TC = {1, ET}, WT = {1, 2, ET}, ET.
- Số tham số đếm bằng `timm` 1.0.32: ViT-B/16 86,57M; ViT-L/16 304,33M; Swin-T 28,29M; Swin-B 87,77M; ResNet-50 25,56M; EfficientNet-B0 5,29M; MobileNetV3-Large 5,48M.
- Tất cả snippet ghi "đã chạy" đều chạy trong venv tạm ở `/tmp`, không cài gì vào repo.

### C. Chưa xác nhận hoặc chỉ xác nhận gián tiếp

- **Cửa sổ HU:** không mở trực tiếp được Radiopaedia (403). Các giá trị khác nhau giữa các nguồn, như đã ghi trong bảng.
- **BraTS 2023:** chưa mở được trang challenge chính thức (Synapse) cho cohort glioma người lớn. Quy ước ET = 3 dựa trên paper BraTS-METS 2023 và tài liệu cộng đồng. Kích thước 240×240×155 không có trong văn bản paper BraTS 2021 đã đọc; chỉ xác nhận qua kết quả tìm kiếm. Hãy kiểm tra bằng `nib.load(...).shape` khi tải dữ liệu.
- **Công thức độ phức tạp của Swin** (Ω(MSA), Ω(W-MSA)) và chi tiết kiến trúc ViT (pre-norm, GELU, [CLS]) lấy theo paper gốc, chưa đối chiếu lại toàn văn trong ngày tra. Hình dạng tensor đã kiểm tra bằng mã.
- **Năm của Inception-v3, MobileNetV3** và các chi tiết lịch sử khác chưa tra lại.
- **Thang ICDR 5 mức và mô tả AMD:** kiến thức chuẩn trong nhãn khoa, chưa đối chiếu với tài liệu gốc trong ngày tra.
- Docs MONAI (`docs.monai.io`) không truy cập được (lỗi DNS); dùng mã nguồn GitHub và `inspect` thay thế. Các trang scikit-learn, timm, nibabel và bài Vaswani 2017 được liệt kê nhưng chưa mở.
