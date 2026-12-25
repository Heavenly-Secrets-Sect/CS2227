# Buổi 1 (24/12/2026): Tổng quan AI trong y tế

Theo đề cương ([`docs/01-de-cuong.md`](../../docs/01-de-cuong.md), mục 5), buổi 1 gồm bốn nội dung: tổng quan AI trong y tế, các loại dữ liệu và phương thức chụp ảnh, bài toán phân loại và phân đoạn, và thách thức khi triển khai. Đánh giá: A1 (trắc nghiệm ngắn, chuyên cần). CĐR liên quan: G1.1, G1.2.

## Các note

| # | Note | Nội dung |
|---|---|---|
| 0 | [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md) | **Ghi chép trên lớp**: cách tính điểm, lộ trình theo tuần, chia nhóm, việc của nhóm trưởng; so sánh với đề cương |
| 1 | [`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md) | Lịch sử ngắn, các mốc (Gulshan 2016, IDx-DR 2018, MASAI 2026), thiết bị AI được FDA cấp phép, khung pháp lý SaMD |
| 2 | [`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md) | Các loại dữ liệu, modality, định dạng file, nguồn dữ liệu công khai, chuẩn bị dữ liệu cho ML |
| 3 | [`03-bai-toan-phan-loai-phan-doan.md`](03-bai-toan-phan-loai-phan-doan.md) | Phân loại, phân đoạn, phát hiện, tiên lượng; đơn vị dự đoán; chọn metric |
| 4 | [`04-thach-thuc-trien-khai.md`](04-thach-thuc-trien-khai.md) | Domain shift, shortcut, hidden stratification, bias, bằng chứng lâm sàng, quy trình làm việc |
| 5 | [`05-tai-lieu-bo-sung.md`](05-tai-lieu-bo-sung.md) | Bảng tổng hợp tài liệu bổ sung, thứ tự đọc gợi ý, trạng thái kiểm chứng |

## Mục tiêu sau buổi 1

- [ ] Kể được ít nhất 5 loại dữ liệu y khoa và đặc điểm gây khó cho ML của từng loại.
- [ ] Phân biệt CT (cường độ tuyệt đối, HU) với MRI (cường độ tương đối).
- [ ] Phân biệt phân loại, phân đoạn, phát hiện; biết mỗi loại dùng metric nào.
- [ ] Giải thích được domain shift, shortcut learning, hidden stratification bằng một ví dụ có trích dẫn.
- [ ] Hiểu vì sao AUROC nội bộ cao chưa đủ để dùng lâm sàng.

## Ghi chép trên lớp

Xem [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md). Tóm tắt:

- Điểm: quá trình 20% (điểm danh, trả lời QA, đặt câu hỏi cho nhóm thuyết trình), thuyết trình bài báo 30% (tuần 7–9), đồ án 50% (tuần 13–15). Vắng quá 3 buổi bị trừ 50%.
- Nhóm tối thiểu 5 người, chia ngay buổi 1; thứ tự thuyết trình bốc ngẫu nhiên. Đồ án làm theo dạng một paper.
- Nhóm trưởng: điểm danh nhóm, gửi tên paper, nộp báo cáo và nhật ký đóng góp, đề xuất cộng điểm quá trình.
- Trên lớp có hai điểm khác đề cương: thành phần điểm quá trình, và nội dung tuần 1–3 có nhắc unsupervised learning. Chi tiết ở mục 0.2.

## Việc cần làm sau buổi 1

Trích từ [`README.md`](../../README.md) và [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md):

- [ ] Lập nhóm 5–6 người, chọn nhóm trưởng, tạo `CONTRIBUTIONS.md` (mẫu ở [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md), mục 0.4).
- [ ] Chọn paper thuyết trình trước khi bốc thăm thứ tự.
- [ ] Đăng ký credential PhysioNet (khóa CITI).
- [ ] Đọc lướt 5 hướng đề tài trong [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md); bỏ phiếu trước buổi 2.
- [ ] Đọc bắt buộc: Rajpurkar 2022, Kelly 2019, Varoquaux & Cheplygina 2022.
- [ ] Cài môi trường Colab/Kaggle; đọc thử 1 file DICOM và 1 file NIfTI (code ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 2.3).

## Ôn tập

Trắc nghiệm A1 buổi 1 có sẵn ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.4. Câu hỏi mở thêm nằm cuối mỗi note.
