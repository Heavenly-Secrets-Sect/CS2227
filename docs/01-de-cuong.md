# Tóm tắt đề cương CS2227

Nguồn: *Đề cương chi tiết môn học CS2227 (bản ThS, Final)*, Khoa Khoa học Máy tính, Trường ĐH Công nghệ Thông tin, ĐHQG-HCM. File PDF gốc không đưa vào repo.

## 1. Thông tin chung

| Mục | Nội dung |
|---|---|
| Tên tiếng Việt | Máy học trong xử lý dữ liệu y khoa |
| Tên tiếng Anh | Machine Learning in Processing Clinical Data |
| Mã môn / lớp | CS2227 / CS2227.26.2.CH.02 |
| Số tín chỉ | 4 (60 tiết lý thuyết) |
| Giảng viên phụ trách | TS. Lê Thị Kim Ngọc, Khoa Khoa học Máy tính |
| Buổi đầu tiên | 24/12/2026 |

## 2. Mô tả

Môn học tập trung vào **xử lý ảnh y tế** và **học có giám sát** (supervised learning), đi từ tiền xử lý, trích xuất đặc trưng, phân loại và phân đoạn ảnh, qua học máy truyền thống, đến học sâu hiện đại: CNN, Vision Transformer (ViT), mô hình lai (hybrid), học tự giám sát (self-supervised learning) và mô hình nền tảng (foundation model). Môn học cũng có phần học đa phương thức (multimodal), tức kết hợp ảnh với dữ liệu lâm sàng.

Môn học nhấn mạnh các nguyên tắc **AI y tế đáng tin cậy**:

- chia dữ liệu theo bệnh nhân (patient-level split);
- phòng tránh rò rỉ dữ liệu (data leakage);
- đánh giá khả năng khái quát hóa trên bộ dữ liệu độc lập (external validation);
- giải thích mô hình (explainability).

## 3. Mục tiêu và chuẩn đầu ra (CĐR)

| Mã | Nội dung tóm tắt | Mức |
|---|---|---|
| G1.1 | Đặc điểm ảnh y khoa và dữ liệu lâm sàng; chọn bước tiền xử lý | I, T |
| G1.2 | Nguyên lý học có giám sát, phân loại, phân đoạn; các họ ML, CNN, Transformer, Hybrid và foundation model | I, T |
| G2.1 | Tiền xử lý, trích xuất đặc trưng, xây dựng mô hình phân loại và phân đoạn | T, U |
| G2.2 | Transfer learning với CNN, Transformer, Hybrid và U-Net; tinh chỉnh (fine-tune) foundation model ở mức cơ bản | T, U |
| G2.3 | Chia dữ liệu, chọn chỉ số đánh giá, tránh rò rỉ, đánh giá trên dữ liệu ngoài, kiểm định thống kê khi so sánh | U |
| G2.4 | Mô hình đa phương thức: ảnh kết hợp dữ liệu bảng (tabular) hoặc văn bản | T |
| G3.1 | Tóm tắt và phản biện bài báo AI y tế, bao gồm thiết kế thực nghiệm và khả năng tái lập (reproducibility) | T, U |
| G3.2 | Giải thích kết quả, phân tích sai số, độ bất định (uncertainty), hạn chế; tuân thủ hướng dẫn báo cáo | U |

I = Introduce (giới thiệu), T = Teach (dạy), U = Utilize (vận dụng).

## 4. Đánh giá

| Thành phần | Hình thức | CĐR | Tỷ lệ |
|---|---|---|---|
| A1. Quá trình | Trắc nghiệm ngắn (10%) và chuyên cần (10%) | G1.1, G1.2, G2.1–G2.4 | 20% |
| A2. Giữa kỳ | Thuyết trình bài báo | G3.1, G1.2, G2.3 | 30% |
| A3. Cuối kỳ | Thuyết trình đồ án; nộp slide, kết quả, **báo cáo dạng bài báo** và nhật ký đóng góp | G2.1–G2.4, G3.1, G3.2 | 50% |

## 5. Kế hoạch 15 buổi

| Buổi | Nội dung chính | Đánh giá |
|---|---|---|
| 1 | Tổng quan AI trong y tế; các loại dữ liệu và phương thức chụp ảnh; bài toán phân loại và phân đoạn; thách thức triển khai | A1 |
| 2 | Cơ sở xử lý ảnh y khoa: DICOM, NIfTI, đơn vị Hounsfield (HU), cửa sổ hiển thị, chuẩn hóa cường độ, lọc nhiễu, data augmentation | A1 |
| 3 | Đặc trưng thủ công và radiomics (GLCM, LBP, HOG); SVM, Random Forest; đánh giá: chia theo bệnh nhân, rò rỉ, mất cân bằng, chỉ số, khoảng tin cậy | A1 |
| 4 | CNN và transfer learning (AlexNet đến EfficientNet, MobileNet); phân loại AMD (thoái hóa điểm vàng) trên ảnh đáy mắt (fundus) | A1 |
| 5 | Phân đoạn với FCN, U-Net, nnU-Net, 3D U-Net; loss cross-entropy và Dice; phân đoạn u não trên BraTS | A1 |
| 6 | ViT và Swin Transformer; tinh chỉnh trên dữ liệu y khoa | A1 |
| 7 | Thuyết trình bài báo I | A2 |
| 8 | Thuyết trình bài báo II; chọn hướng đồ án | A2 |
| 9 | Thuyết trình bài báo III; tổng kết xu hướng | A2, A3 |
| 10 | Mô hình lai CNN-Transformer (MobileViT, CoAtNet, TransUNet, Swin UNETR); kiểm định thống kê, ensemble, domain shift, domain adaptation | A1 |
| 11 | Học tự giám sát và học giám sát yếu; RETFound, MedSAM; học tương phản ảnh-văn bản (ConVIRT, GLoRIA, CLIP, zero-shot); fusion early, intermediate, late | A1 |
| 12 | AI đáng tin cậy: saliency, CAM, t-SNE/UMAP, calibration, độ bất định, công bằng (fairness), federated learning; hướng dẫn báo cáo CLAIM | A1 |
| 13–15 | Báo cáo đồ án đợt I, II, III; nộp báo cáo dạng bài báo | A3 |

## 6. Tài liệu chính thức của môn

- **Giáo trình:**
  - Zhang et al., *Dive into Deep Learning*, Cambridge University Press, 2023.
  - Colliot (Ed.), *Machine Learning for Brain Disorders*, Springer Nature, 2023 (open access).
  - Zhou, Greenspan, Shen (Eds.), *Deep Learning for Medical Image Analysis*, 2nd ed., Academic Press, 2023.
- **Tài liệu khác:**
  - Prince, *Understanding Deep Learning*, MIT Press, 2023, <https://udlbook.github.io/udlbook/>.
  - Stanford BIODS 220, <https://biods220.stanford.edu>.
  - Stanford CS231n, <https://cs231n.stanford.edu>.
- **Phần mềm:**
  - Python 3 và Jupyter;
  - OpenCV, PyTorch, scikit-image, scikit-learn, timm;
  - pydicom, SimpleITK, nibabel, MONAI;
  - môi trường chạy: Google Colab hoặc Kaggle (GPU).

## 7. Quy định cần nhớ

- Nhóm thuyết trình bài báo và đồ án gồm **5–6 học viên**. Nhóm cần có bảng phân công và nhật ký đóng góp. Mỗi thành viên tự trình bày phần việc của mình.
- Vắng quá 3 buổi (tính từ buổi 4 trở đi) bị **trừ 50%** tổng điểm.
- Được dùng AI tạo sinh để hỗ trợ lập trình và viết, nhưng **phải ghi rõ phạm vi sử dụng và trích dẫn**. Xem mục khai báo trong [`04-ke-hoach-paper.md`](04-ke-hoach-paper.md).
- Đạo văn hoặc gian lận số liệu bị xử lý theo quy chế của Trường.
