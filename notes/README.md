# Ghi chú theo buổi học

Mỗi buổi học có một thư mục `buoi-XX/`. Thư mục gồm một file `README.md` (mục lục, mục tiêu, việc cần làm) và các note theo chủ đề. Mỗi note có ba phần cố định:

1. **Nội dung chính**: kiến thức của buổi, viết lại cho dễ ôn.
2. **Liên kết trong repo**: trỏ đến phần liên quan trong `docs/`, để không chép lại nội dung đã có.
3. **Tài liệu bổ sung**: bài báo hoặc trang chính thức đã kiểm DOI/URL, kèm lý do nên đọc.

Ghi chép trên lớp (slide, ý giảng viên nhấn mạnh) nằm ở file `00-ghi-chep-tren-lop.md` của mỗi buổi, kèm bảng so sánh với đề cương.

## Quy ước đánh số

- **Thư mục theo số buổi trong đề cương**, không theo tuần lịch: `buoi-01/` là buổi thứ 1 (24/12/2026), `buoi-02/` là buổi thứ 2, …, tối đa `buoi-15/`. Luôn có 2 chữ số để thư mục sắp xếp đúng thứ tự.
- **Giảng viên nói "tuần", repo ghi "buổi".** Môn học một buổi mỗi tuần, nên "tuần N" trên lớp được ghi thành "buổi N". Nếu lớp nghỉ một tuần (ví dụ Tết, khoảng 06/02/2027), số buổi **không đổi**, chỉ ngày học bị lùi. Khi đó cập nhật cột "Ngày học" trong bảng dưới, không đổi tên thư mục.
- **Note trong mỗi buổi đánh số `NN-`** theo thứ tự tạo: `00` luôn là ghi chép trên lớp, `05` của buổi 1 là bảng tổng hợp tài liệu. Mục trong note đánh theo số note (note 8 có mục 8.1, 8.2, …).
- **"Buổi X" trong nội dung** luôn là số buổi theo [`../docs/01-de-cuong.md`](../docs/01-de-cuong.md), mục 5. Ví dụ "buổi 5" là buổi U-Net, dù có nghỉ Tết hay không.
- **Hai loại ngày:** ngày học (trong tiêu đề README của mỗi buổi) và ngày tra nguồn (ghi trong từng note). Hai ngày có thể khác nhau.

| Buổi | Ngày học | Chủ đề | Thư mục |
|---|---|---|---|
| 1 | 24/12/2026 | 21 note (00–20): ghi chép trên lớp; tổng quan AI y tế; dữ liệu và modality; phân loại và phân đoạn; 12 nhóm thách thức (dữ liệu và nhãn, khái quát hóa, shortcut, fairness, quyền riêng tư, quy định, giám sát…); tài liệu tổng hợp; 5W1H; supervised và unsupervised; FDA; VinDr; VinBrain; lịch sử AI; BERT, CLIP, DALL-E, ConvNeXt; ba thế hệ AI y tế (RETFound, Med-PaLM); thuật ngữ y khoa; định dạng dữ liệu lâm sàng; bốn loại ca ảnh (CXR, fundus, CT, BraTS); training và inference (fit, select, final check); sensitivity, specificity, Dice/IoU; shortcut learning; CLAIM 2024 | [`buoi-01/`](buoi-01/README.md) |
| 2 | 31/12/2026 (dự kiến) | Cơ sở xử lý ảnh y khoa: DICOM, NIfTI, HU, windowing, chuẩn hóa, augmentation | _chưa tạo_ |

Kế hoạch đầy đủ 15 buổi: [`../docs/01-de-cuong.md`](../docs/01-de-cuong.md), mục 5.
