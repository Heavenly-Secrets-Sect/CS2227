# 2. Dữ liệu y khoa và phương thức chụp ảnh

## 2.1. Nội dung chính

Bảng loại dữ liệu và bảng modality cơ bản đã có ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.1. Note này bổ sung các điểm **ảnh hưởng trực tiếp đến thiết kế mô hình**.

**Mỗi loại dữ liệu đặt ra câu hỏi gì cho ML.**

| Loại | Câu hỏi thiết kế | Ví dụ hệ quả |
|---|---|---|
| Ảnh 2D (CXR, fundus, da) | Độ phân giải đầu vào bao nhiêu? Có nhiều ảnh mỗi bệnh nhân không (mắt trái/phải, nhiều lần khám)? | Fundus thường có 2 mắt mỗi người, nên phải chia theo bệnh nhân chứ không theo ảnh |
| Ảnh 3D (CT, MRI) | Xử lý 2D theo slice, 2.5D hay 3D? Spacing có đồng nhất không? | 3D tốn bộ nhớ GPU; nnU-Net tự chọn cấu hình dựa trên spacing (buổi 5) |
| MRI đa chuỗi | Các chuỗi (T1, T2, FLAIR, T1Gd) đã đồng đăng ký (co-registered) chưa? Thiếu chuỗi thì sao? | BraTS cung cấp 4 chuỗi đã đăng ký và chuẩn hóa không gian |
| WSI (giải phẫu bệnh) | Nhãn ở mức slide hay mức vùng? | Thường dùng học đa thể hiện (multiple instance learning) trên các tile |
| Tabular (EHR) | Dữ liệu thiếu có ngẫu nhiên không? Biến nào chỉ có **sau** thời điểm dự đoán? | Dùng biến sinh ra sau thời điểm dự đoán là rò rỉ theo thời gian (temporal leakage) |
| Văn bản (báo cáo) | Nhãn trích tự động từ báo cáo có chính xác không? | Nhãn của MIMIC-CXR và CheXpert được trích tự động bằng công cụ NLP, nên có nhiễu |

**Modality: nguồn gốc của khác biệt giữa các cơ sở.** Với mỗi modality, tham số chụp là nguồn chính gây domain shift (xem note 4):

- **CT:** liều tia, độ dày lát cắt, kernel tái tạo (mềm hay sắc), có hay không thuốc cản quang.
- **MRI:** cường độ từ trường (1,5T hay 3T), hãng máy, tham số chuỗi xung (TR, TE). Cùng một chuỗi "T1" ở hai bệnh viện có thể trông khác nhau.
- **Fundus:** hãng camera, góc chụp (45° hay rộng hơn), có giãn đồng tử không, chất lượng ảnh. Beede et al. (2020) cho thấy nhiều ảnh chụp ở phòng khám thực tế không đủ chất lượng để mô hình chấm.
- **Siêu âm:** phụ thuộc người chụp, nên khó chuẩn hóa nhất.

**Định dạng file.**

| Định dạng | Dùng ở | Ghi chú |
|---|---|---|
| DICOM | Máy chụp, PACS | Chuẩn đầy đủ trên trang DICOM của NEMA. Header có thông tin cá nhân (PHI) |
| NIfTI | Nghiên cứu thần kinh, challenge | Một file cho cả volume; header gọn, có ma trận affine |
| PNG/JPEG | Dataset 2D công khai (fundus, CXR đã chuyển đổi) | Mất thông tin HU và metadata; JPEG nén có mất mát |
| Định dạng WSI (SVS, NDPI, ...) | Máy quét tiêu bản | Đa phân giải (pyramid); đọc bằng OpenSlide |

Chi tiết DICOM, NIfTI, HU thuộc buổi 2: [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 2.

**Chuẩn bị dữ liệu cho ML** (theo Willemink et al. 2020). Chuỗi bước: phê duyệt đạo đức → ẩn danh (de-identification) → truy vấn và trích dữ liệu → gán nhãn (ai gán, bao nhiêu người, quy trình phân xử khi bất đồng) → kiểm tra chất lượng → chia tập. Bước gán nhãn thường tốn kém nhất và quyết định "nhãn chuẩn" (ground truth) thực chất là gì.

**Nguồn dữ liệu công khai.** Danh mục đầy đủ có kiểm license ở [`docs/08-dataset.md`](../../docs/08-dataset.md). Các kho chung nên biết:

- **TCIA** (The Cancer Imaging Archive): ảnh ung thư, chủ yếu CT/MRI/PET dạng DICOM.
- **PhysioNet**: MIMIC-CXR, BRSET; cần credential và khóa CITI.
- **Stanford AIMI shared datasets**: CheXpert và các bộ khác.
- **Grand Challenge**: danh sách challenge kèm dữ liệu và leaderboard.
- **VinDr** (VinBigData): X-quang ngực, tuyến vú, cột sống, ngực trẻ em từ bệnh viện Việt Nam; nhãn do bác sĩ gán. Chi tiết ở [`09-vindr-du-lieu-viet-nam.md`](09-vindr-du-lieu-viet-nam.md).
- **MedMNIST v2**: phiên bản thu nhỏ của nhiều bộ dữ liệu, phù hợp để thử nhanh trên CPU.

## 2.2. Liên kết trong repo

- Một ca cụ thể trông thế nào (X-quang ngực, fundus, CT volume, BraTS), kèm code mở ca: [`16-bon-loai-ca-anh-cxr-fundus-ct-brats.md`](16-bon-loai-ca-anh-cxr-fundus-ct-brats.md).
- Phân loại dữ liệu theo mức độ cấu trúc (có cấu trúc, bán cấu trúc, phi cấu trúc), kèm ví dụ: [`15-dinh-dang-du-lieu-lam-sang.md`](15-dinh-dang-du-lieu-lam-sang.md), mục 15.1.3. Sáu kiểu dữ liệu (bảng, ảnh, tín hiệu sinh học, văn bản lâm sàng, omics, âm thanh và video): cùng file, mục 15.1.1.
- Định dạng dữ liệu lâm sàng không phải ảnh (EHR, FHIR, OMOP, ECG/EEG, dữ liệu gen): [`15-dinh-dang-du-lieu-lam-sang.md`](15-dinh-dang-du-lieu-lam-sang.md).
- Thuật ngữ lâm sàng (modality, tư thế chụp, tổn thương, thang phân độ): [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md).
- Bảng loại dữ liệu và modality: [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.1.
- DICOM, NIfTI, HU, windowing, chuẩn hóa: cùng file, mục 2.
- Dataset, license, patient ID, overlap với dữ liệu pretrain của foundation model: [`docs/08-dataset.md`](../../docs/08-dataset.md).
- Split theo bệnh nhân (code đã chạy): [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md).

## 2.3. Tài liệu bổ sung

| Tài liệu | Vì sao đọc | Link |
|---|---|---|
| Willemink M.J. et al., "Preparing Medical Imaging Data for Machine Learning," *Radiology* 295:4–15 (2020) | Quy trình từ PACS đến dataset: ẩn danh, gán nhãn, chất lượng nhãn | <https://doi.org/10.1148/radiol.2020192224> |
| Lundervold A.S. & Lundervold A., "An overview of deep learning in medical imaging focusing on MRI," *Z. Med. Phys.* 29:102–127 (2019) | Giải thích vật lý MRI ở mức đủ dùng cho ML | <https://doi.org/10.1016/j.zemedi.2018.11.002> |
| Johnson A.E.W. et al., "MIMIC-CXR, a de-identified publicly available database of chest radiographs with free-text reports," *Scientific Data* 6:317 (2019) | Ví dụ dataset ảnh kèm báo cáo; cách ẩn danh và trích nhãn | <https://doi.org/10.1038/s41597-019-0322-0> |
| Clark K. et al., "The Cancer Imaging Archive (TCIA): Maintaining and Operating a Public Information Repository," *J. Digit. Imaging* 26:1045–1057 (2013) | Cách một kho dữ liệu ảnh công khai vận hành | <https://doi.org/10.1007/s10278-013-9622-7> |
| Yang J. et al., "MedMNIST v2," *Scientific Data* 10 (2023) | Bộ dữ liệu nhỏ để thử pipeline | <https://doi.org/10.1038/s41597-022-01721-8>, <https://medmnist.com/> |
| DICOM Standard, bản hiện hành (NEMA) | Tra cứu tag, Modality LUT, VOI LUT | <https://www.dicomstandard.org/current> |
| NIfTI, trang chính thức (NIMH) | Đặc tả định dạng NIfTI-1 | <https://nifti.nimh.nih.gov/> |
| NIBIB, "Computed Tomography (CT)" | Giải thích nguyên lý CT cho người không học vật lý | <https://www.nibib.nih.gov/science-education/science-topics/computed-tomography-ct> |
| TCIA | Kho ảnh ung thư | <https://www.cancerimagingarchive.net/> |
| PhysioNet: MIMIC-CXR | Trang dữ liệu và điều kiện truy cập | <https://physionet.org/content/mimic-cxr/> |
| Stanford AIMI shared datasets | CheXpert và các bộ khác | <https://aimi.stanford.edu/shared-datasets> |
| Grand Challenge | Danh sách challenge | <https://grand-challenge.org/challenges/> |

## 2.4. Câu hỏi mở

1. Một dataset fundus có 10.000 ảnh từ 5.000 bệnh nhân. Nếu chia ngẫu nhiên theo ảnh, rủi ro là gì và kết quả bị sai lệch theo hướng nào?
2. Vì sao chuyển CT từ DICOM sang PNG 8-bit có thể làm hỏng bài toán phân biệt mô mềm?
3. Với hướng đề tài của nhóm, nhãn được ai gán và theo quy trình nào? Thông tin này có trong paper gốc của dataset không?
