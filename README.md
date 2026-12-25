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
| [`docs/05-tai-lieu-tham-khao.md`](docs/05-tai-lieu-tham-khao.md) | Tài liệu nền tảng theo chủ đề, đã kiểm DOI hoặc arXiv; mục J bổ sung cho buổi 1 |
| [`docs/06-kien-thuc-buoi-01-06.md`](docs/06-kien-thuc-buoi-01-06.md) | Kiến thức buổi 1–6: DICOM/HU, radiomics, đánh giá, CNN, U-Net, ViT; code mẫu, câu hỏi tự ôn |
| [`docs/07-kien-thuc-buoi-10-12.md`](docs/07-kien-thuc-buoi-10-12.md) | Kiến thức buổi 10–12: mô hình lai, domain shift, SSL và foundation model, calibration, fairness, CLAIM 2024 |
| [`docs/08-dataset.md`](docs/08-dataset.md) | Danh mục dataset đã kiểm link, license, patient ID; **overlap với dữ liệu pretrain của FM** |
| [`docs/09-mo-hinh-va-cong-cu.md`](docs/09-mo-hinh-va-cong-cu.md) | Trọng số FM (Hugging Face ID, license), code trích đặc trưng, LoRA, giới hạn GPU Kaggle/Colab |
| [`docs/10-thong-ke-danh-gia.md`](docs/10-thong-ke-danh-gia.md) | Cookbook thống kê đã chạy thử: split theo bệnh nhân, bootstrap, DeLong, ECE, fairness, low-label |
| [`docs/11-cap-nhat-novelty-venue.md`](docs/11-cap-nhat-novelty-venue.md) | Tra lại novelty (FOCUS, NeurIPS 2026), kiểm trích dẫn trong docs/03, hạn nộp venue |
| [`notes/`](notes/README.md) | Ghi chú theo từng buổi học, mỗi note có liên kết tới `docs/` và tài liệu bổ sung đã kiểm DOI. Hiện có: [buổi 1](notes/buoi-01/README.md) |

## Hướng đề xuất

**D1 (foundation model võng mạc so với ImageNet, đánh giá external validation và ít nhãn), với D4 (calibration và fairness theo nhóm con) làm trục đánh giá.**

Lý do: hướng này bám sát buổi 4, 11 và 12 của môn, chạy được trên GPU Colab hoặc Kaggle, và cho ra đủ các phần mà một paper cần. Chi tiết ở [`docs/03-huong-de-tai.md`](docs/03-huong-de-tai.md).

**Cập nhật 23/12/2026:** paper FOCUS (NeurIPS 2026) đã benchmark chung RETFound, VisionFM, FLAIR, DINOv2/v3 trong cùng dataset. D1 cần **định vị lại** thành phần mở rộng theo trục *train nguồn → test đích × ngân sách nhãn × recalibration*, kèm subgroup camera/tuổi/giới. Xem [`docs/11-cap-nhat-novelty-venue.md`](docs/11-cap-nhat-novelty-venue.md), mục A2.

## Việc cần làm ngay (sau buổi 1)

- [ ] Lập nhóm 5–6 người; tạo `CONTRIBUTIONS.md` để ghi nhật ký đóng góp.
- [ ] Đăng ký credential PhysioNet (khóa CITI) để tải BRSET. Thủ tục mất vài ngày đến vài tuần.
- [ ] Bỏ phiếu chọn hướng đề tài trước buổi 2.
- [ ] Chọn paper thuyết trình giữa kỳ (A2): nên là paper gốc của hướng đã chọn.
- [ ] Cả nhóm đọc FOCUS (arXiv 2609.33158), kể cả phụ lục C, E, G, L, trước khi khóa RQ.

## Quy ước

- **Không commit dữ liệu y tế**, trọng số mô hình lớn hay file PDF. Xem `.gitignore`.
- Mọi số liệu trong báo cáo phải truy được về log hoặc file kết quả trong repo.
- Dùng AI tạo sinh thì phải khai báo phạm vi sử dụng (theo đề cương).
