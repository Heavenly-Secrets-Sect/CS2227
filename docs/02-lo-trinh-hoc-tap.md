# Lộ trình học tập CS2227: từ lớp học đến paper

## Nguyên tắc thiết kế

1. **Một mạch xuyên suốt.** Nhóm nên chọn sớm một hướng đề tài (xem [`03-huong-de-tai.md`](03-huong-de-tai.md)). Từ đó:
   - bài báo thuyết trình giữa kỳ (A2) chính là **paper gốc hoặc baseline** của đồ án;
   - đồ án cuối kỳ (A3) được viết sẵn theo **định dạng paper** để nộp hội nghị hoặc tạp chí sau khi môn kết thúc.
2. **Mỗi buổi lý thuyết sinh ra một mảnh của paper.** Lý thuyết buổi 3 dùng cho mục *Evaluation protocol*, buổi 10 cho *Statistical comparison*, buổi 12 cho *Calibration, Explainability* và checklist CLAIM.
3. **Tuân thủ nguyên tắc tin cậy ngay từ đầu.** Các việc sau làm trước khi train mô hình đầu tiên, không để đến lúc viết bài mới làm:
   - chia dữ liệu theo bệnh nhân;
   - giữ riêng một bộ test ngoài (external test);
   - cố định seed;
   - ghi lại cấu hình thí nghiệm.

## Ngày học dự kiến

Bảng dưới giả định học **hàng tuần vào thứ Năm**, bắt đầu từ 24/12/2026, và **chưa trừ** lịch nghỉ Tết (Tết Đinh Mùi rơi vào khoảng 06/02/2027). Lịch thực tế theo thông báo của giảng viên.

| Buổi | Ngày dự kiến | Buổi | Ngày dự kiến | Buổi | Ngày dự kiến |
|---|---|---|---|---|---|
| 1 | 24/12/2026 | 6 | 28/01/2027 | 11 | 04/03/2027 |
| 2 | 31/12/2026 | 7 | 04/02/2027 | 12 | 11/03/2027 |
| 3 | 07/01/2027 | 8 | 11/02/2027 | 13 | 18/03/2027 |
| 4 | 14/01/2027 | 9 | 18/02/2027 | 14 | 25/03/2027 |
| 5 | 21/01/2027 | 10 | 25/02/2027 | 15 | 01/04/2027 |

## Giai đoạn 1: Nền tảng (buổi 1–6)

| Buổi | Trên lớp | Tự học (đọc) | Thực hành (notebook) | Mốc đồ án / paper |
|---|---|---|---|---|
| 1 | Tổng quan AI y tế | Rajpurkar 2022; Kelly 2019; Varoquaux & Cheplygina 2022 | Cài môi trường Colab/Kaggle; đọc thử 1 file DICOM và 1 file NIfTI | Lập nhóm 5–6 người; mỗi người đọc lướt 5 hướng trong `03-huong-de-tai.md` |
| 2 | Xử lý ảnh y khoa | Phần tiền xử lý trong sách Zhou/Greenspan/Shen; tài liệu MONAI transforms | Cửa sổ HU cho CT; chuẩn hóa cường độ MRI; pipeline augmentation bằng MONAI | **Chọn hướng đề tài** (bỏ phiếu); tải dataset và viết *data card* (số bệnh nhân, số ảnh, nhãn, nguồn) |
| 3 | Radiomics, ML truyền thống, đánh giá | Roberts 2021; Zech 2018; Metrics Reloaded | Đặc trưng GLCM/LBP kết hợp SVM/RF; split theo bệnh nhân bằng `GroupKFold`; bootstrap khoảng tin cậy 95% | **Khóa protocol**: split theo bệnh nhân, chọn bộ external test, chọn metric chính và metric phụ. Ghi vào `PREREG.md` |
| 4 | CNN và transfer learning | ResNet, DenseNet, EfficientNet; Gulshan 2016 | Fine-tune ResNet/EfficientNet trên fundus (AMD/DR) | **Baseline 1** (ML truyền thống) và **baseline 2** (CNN ImageNet) chạy xong trên split chính thức |
| 5 | Phân đoạn: U-Net, nnU-Net | U-Net; nnU-Net; nnU-Net Revisited | U-Net 2D, Dice loss; chạy thử nnU-Net trên một tập con BraTS | Với hướng phân đoạn: baseline nnU-Net. Với hướng khác: đọc paper A2 |
| 6 | ViT và Swin | ViT; Swin; tài liệu `timm` | Fine-tune ViT/Swin; so sánh với CNN trên cùng split | **Baseline 3** (Transformer). Viết nháp mục *Related Work* (1–1,5 trang) |

## Giai đoạn 2: Thuyết trình bài báo (buổi 7–9)

Bài thuyết trình A2 nên chọn **paper gốc của hướng đề tài**, ví dụ RETFound cho hướng D1 hoặc nnU-Net Revisited cho hướng D2. Lợi ích:

- phần phản biện thiết kế thực nghiệm (G3.1) chính là nguồn **gap** của paper nhóm;
- slide có thể tái sử dụng cho phần *Introduction* và *Related Work*.

Khung phản biện một bài báo khi thuyết trình:

1. Bài toán, dữ liệu, cách chia dữ liệu: có chia theo bệnh nhân không? Có test ngoài không?
2. Baseline có công bằng không: cùng ngân sách tuning, cùng tiền xử lý?
3. Metric và khoảng tin cậy; có kiểm định thống kê không?
4. Khả năng tái lập: code, trọng số, seed.
5. Hạn chế mà tác giả bỏ qua → **đây là chỗ nhóm có thể đóng góp**.

| Mốc | Việc cần xong |
|---|---|
| Hết buổi 8 | Câu hỏi nghiên cứu (RQ) cuối cùng gồm 2–3 RQ, có giả thuyết rõ ràng. Mỗi thành viên nhận một phần việc |
| Hết buổi 9 | Toàn bộ baseline có kết quả trên validation; bảng kết quả nháp; viết xong *Methods: Dataset & Protocol* |

## Giai đoạn 3: Phương pháp nâng cao (buổi 10–12)

| Buổi | Trên lớp | Áp dụng vào đồ án |
|---|---|---|
| 10 | Mô hình lai, so sánh mô hình, domain shift | Thêm mô hình hybrid hoặc ensemble. Kiểm định thống kê theo cặp: DeLong cho AUC; Wilcoxon hoặc bootstrap cho Dice. **Chạy external test một lần duy nhất** sau khi khóa cấu hình |
| 11 | Học tự giám sát, foundation model, CLIP, fusion | Thí nghiệm chính của đa số hướng: RETFound/MedSAM/BiomedCLIP, linear probe so với fine-tune, low-label (1%, 10%, 100%), fusion ảnh và dữ liệu lâm sàng |
| 12 | AI tin cậy, CLAIM | Calibration (ECE, reliability diagram); phân tích nhóm con (subgroup); Grad-CAM kèm sanity check; điền **checklist CLAIM 2024** |

## Giai đoạn 4: Hoàn thiện paper (buổi 13–15)

| Buổi | Báo cáo | Việc viết |
|---|---|---|
| 13 | Đợt I: protocol, baseline, kết quả chính | Bản nháp đầy đủ *Methods* và *Results* |
| 14 | Đợt II: ablation, phân tích, hạn chế | *Discussion*, *Limitations*, hình minh họa |
| 15 | Đợt III: bảo vệ | Nộp slide, code, **báo cáo dạng paper** và nhật ký đóng góp |

Kế hoạch sau môn học (nộp bài, venue, checklist) nằm ở [`04-ke-hoach-paper.md`](04-ke-hoach-paper.md).

## Kỹ năng tự học nên có (song song)

| Kỹ năng | Tài nguyên | Ghi chú |
|---|---|---|
| PyTorch và `timm` | D2L (Zhang et al.), tài liệu `timm` | Fine-tune, learning-rate schedule, mixed precision |
| MONAI | Tutorials chính thức của MONAI | Transforms 3D, `SwinUNETR`, `DiceCELoss`, sliding-window inference |
| nnU-Net | Repo `MIC-DKFZ/nnUNet` | Cấu hình 2D/3D có thể chạy vừa GPU Kaggle |
| Thống kê đánh giá | Demšar 2006; Metrics Reloaded | Bootstrap CI, DeLong, Wilcoxon, hiệu chỉnh khi so sánh nhiều cặp |
| Viết paper | CLAIM 2024, TRIPOD+AI | Điền checklist ngay từ khi thiết kế thí nghiệm |
