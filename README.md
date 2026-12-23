# CS2227: Máy học trong xử lý dữ liệu y khoa

*Machine Learning in Processing Clinical Data*. Lớp **CS2227.26.2.CH.02**, Trường ĐH Công nghệ Thông tin, ĐHQG-HCM. Buổi đầu tiên: 24/12/2026.

Repo dùng để học môn này và triển khai đồ án cuối kỳ thành **paper khoa học**.

## Tài liệu

| File | Nội dung |
|---|---|
| [`docs/01-de-cuong.md`](docs/01-de-cuong.md) | Tóm tắt đề cương: CĐR, cách đánh giá, kế hoạch 15 buổi, quy định |
| [`docs/02-lo-trinh-hoc-tap.md`](docs/02-lo-trinh-hoc-tap.md) | Lộ trình học theo 4 giai đoạn, gắn từng buổi với một mốc của paper |
| [`docs/03-huong-de-tai.md`](docs/03-huong-de-tai.md) | 5 hướng đề tài (D1–D5), kèm paper 2023–2026, dataset và khoảng trống |
| [`docs/04-ke-hoach-paper.md`](docs/04-ke-hoach-paper.md) | Dàn ý paper, quy tắc thực nghiệm, phân công, venue, mốc thời gian |
| [`docs/05-tai-lieu-tham-khao.md`](docs/05-tai-lieu-tham-khao.md) | Tài liệu nền tảng theo chủ đề, đã kiểm DOI hoặc arXiv |

## Hướng đề xuất

**D1 (foundation model võng mạc so với ImageNet, đánh giá external validation và ít nhãn), với D4 (calibration và fairness theo nhóm con) làm trục đánh giá.**

Lý do: hướng này bám sát buổi 4, 11 và 12 của môn, chạy được trên GPU Colab hoặc Kaggle, và cho ra đủ các phần mà một paper cần. Chi tiết ở [`docs/03-huong-de-tai.md`](docs/03-huong-de-tai.md).

## Việc cần làm ngay (tuần 1)

- [ ] Lập nhóm 5–6 người; tạo `CONTRIBUTIONS.md` để ghi nhật ký đóng góp.
- [ ] Đăng ký credential PhysioNet (khóa CITI) để tải BRSET. Thủ tục mất vài ngày đến vài tuần.
- [ ] Bỏ phiếu chọn hướng đề tài trước buổi 2.
- [ ] Chọn paper thuyết trình giữa kỳ (A2): nên là paper gốc của hướng đã chọn.

## Quy ước

- **Không commit dữ liệu y tế**, trọng số mô hình lớn hay file PDF. Xem `.gitignore`.
- Mọi số liệu trong báo cáo phải truy được về log hoặc file kết quả trong repo.
- Dùng AI tạo sinh thì phải khai báo phạm vi sử dụng (theo đề cương).
