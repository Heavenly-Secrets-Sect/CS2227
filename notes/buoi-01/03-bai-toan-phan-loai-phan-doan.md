# 3. Các bài toán: phân loại, phân đoạn, phát hiện, tiên lượng

## 3.1. Nội dung chính

Bảng định nghĩa bốn bài toán có ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.1. Note này nối mỗi bài toán với **metric**, **đơn vị dự đoán** và **buổi học** tương ứng.

| Bài toán | Đầu ra | Metric thường dùng | Kiến trúc trong môn | Buổi |
|---|---|---|---|---|
| Phân loại ảnh (image-level) | Xác suất mỗi lớp | AUROC, AUPRC, sensitivity/specificity tại ngưỡng, ECE | CNN, ViT, foundation model | 3, 4, 6, 11 |
| Phân đoạn ngữ nghĩa | Nhãn mỗi pixel/voxel | Dice (DSC), Hausdorff 95% (HD95), NSD | U-Net, nnU-Net, Swin UNETR | 5, 10 |
| Phát hiện | Hộp bao và điểm tin cậy | FROC, mAP | Không phải trọng tâm của môn | |
| Tiên lượng / hồi quy | Số liên tục hoặc thời gian đến sự kiện | MAE, C-index | Fusion ảnh và tabular | 11 |

**Đơn vị dự đoán khác đơn vị dữ liệu.** Mô hình nhận một ảnh, nhưng quyết định lâm sàng thường ở mức **bệnh nhân** hoặc **lần khám**. Ví dụ với DR: mỗi lần khám có ảnh của hai mắt, và chuyển tuyến dựa trên mắt nặng hơn. Cần ghi rõ trong protocol:

- đơn vị chia tập (luôn là bệnh nhân);
- đơn vị tính metric (ảnh, mắt hay bệnh nhân);
- cách gộp dự đoán từ ảnh lên bệnh nhân (lấy max, lấy trung bình).

**Chọn metric theo câu hỏi lâm sàng.** Metrics Reloaded (Maier-Hein et al. 2024) đề xuất chọn metric dựa trên đặc điểm bài toán, ví dụ: lớp có mất cân bằng không, cấu trúc nhỏ hay lớn, biên có quan trọng không. Hai ví dụ:

- **Sàng lọc** cần độ nhạy cao, nên báo cáo specificity tại sensitivity cố định (ví dụ 90%) thay vì chỉ AUROC.
- **Phân đoạn tổn thương nhỏ:** Dice rất nhạy với vài voxel sai; nên báo cáo kèm metric biên (NSD, HD95). Reinke et al. (2024) liệt kê các bẫy khi diễn giải metric.

**Phân đoạn với nhiều người gán nhãn.** Bất đồng giữa các bác sĩ (inter-rater) đặt ra giới hạn trên thực tế cho Dice. Mô hình đạt Dice ngang mức đồng thuận giữa hai bác sĩ đã là tốt, cao hơn mức đó thì nên nghi ngờ.

## 3.2. Liên kết trong repo

- Sensitivity, specificity, PPV/NPV theo tỷ lệ bệnh, Dice/IoU kèm ví dụ số và các bẫy: [`18-sensitivity-specificity-dice-iou.md`](18-sensitivity-specificity-dice-iou.md).
- Bẫy accuracy khi mất cân bằng: [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.2 và buổi 3.
- U-Net, Dice loss: cùng file, buổi 5.
- Bootstrap CI, DeLong, ECE (code đã chạy): [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md).
- Metric chính của hướng D1/D4: [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md).

## 3.3. Tài liệu bổ sung

| Tài liệu | Vì sao đọc | Link |
|---|---|---|
| Maier-Hein L. et al., "Metrics reloaded: recommendations for image analysis validation," *Nature Methods* 21 (2024) | Khung chọn metric theo loại bài toán | <https://doi.org/10.1038/s41592-023-02151-z> |
| Reinke A. et al., "Understanding metric-related pitfalls in image analysis validation," *Nature Methods* 21 (2024) | Danh sách bẫy khi dùng Dice, AUROC, ... | <https://doi.org/10.1038/s41592-023-02150-0> |
| Varoquaux G. & Cheplygina V., *npj Digital Medicine* 5 (2022) | Lỗi phương pháp luận phổ biến, đặc biệt ở khâu đánh giá | <https://doi.org/10.1038/s41746-022-00592-y> |
| Litjens G. et al., *Medical Image Analysis* 42 (2017), mục 3 | Phân nhóm các bài toán ảnh y khoa | <https://doi.org/10.1016/j.media.2017.07.005> |
| Metrics Reloaded, công cụ trực tuyến | Trả lời câu hỏi để được gợi ý metric | <https://metrics-reloaded.dkfz.de/> |

## 3.4. Câu hỏi mở

1. Mô hình DR đạt AUROC 0,95 ở mức ảnh. Nếu tính ở mức bệnh nhân (lấy mắt nặng hơn), AUROC có thể tăng hay giảm? Vì sao?
2. Với bài toán phân đoạn u não, khi nào Dice cao mà mô hình vẫn vô dụng lâm sàng?
3. Hướng đề tài của nhóm dùng metric chính nào? Metric đó có khớp câu hỏi lâm sàng không?
