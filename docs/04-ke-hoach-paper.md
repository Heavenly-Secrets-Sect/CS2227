# Kế hoạch đưa đồ án thành paper khoa học

## 1. Dàn ý paper (dùng luôn cho báo cáo A3)

| Mục | Nội dung | Viết vào lúc nào | CĐR |
|---|---|---|---|
| Abstract | Bối cảnh, RQ, dữ liệu, kết quả chính kèm CI 95%, kết luận | Buổi 15 | G3.2 |
| 1. Introduction | Vấn đề lâm sàng → hạn chế của các nghiên cứu trước → RQ → đóng góp (2–3 gạch đầu dòng) | Buổi 9 (từ slide A2) | G3.1 |
| 2. Related Work | 3 nhóm: các họ mô hình; foundation model hoặc fusion; đánh giá tin cậy | Buổi 6–9 | G3.1 |
| 3. Methods | Dataset và data card; **split theo bệnh nhân**; tiền xử lý; mô hình; chế độ train; metric; kiểm định thống kê | Buổi 3 (protocol), buổi 9 | G2.1–G2.4 |
| 4. Experiments & Results | Bảng chính (internal và external); low-label hoặc ablation; calibration; subgroup | Buổi 10–13 | G2.3 |
| 5. Discussion | Diễn giải; phân tích lỗi; saliency kèm sanity check | Buổi 13–14 | G3.2 |
| 6. Limitations | Ngân sách GPU, khác biệt dữ liệu, nhãn nhiễu, nguy cơ rò rỉ do pretrain | Buổi 14 | G3.2 |
| Appendix | Checklist CLAIM 2024 (ánh xạ mục và mẫu điền: [`../notes/buoi-01/20-claim-2024.md`](../notes/buoi-01/20-claim-2024.md)); siêu tham số; khai báo dùng AI tạo sinh | Buổi 15 | |

## 2. Quy tắc thực nghiệm (khóa từ buổi 3)

1. Viết `PREREG.md` **trước khi** train: RQ, giả thuyết, split, metric chính, cách kiểm định. Thay đổi nào sau đó ghi vào `DEVIATIONS.md`, kèm ngày và lý do.
2. Split theo **patient ID** (`GroupKFold` hoặc `GroupShuffleSplit`). Lưu file split (CSV các ID) vào repo để tái lập.
3. Test ngoài (external test) chỉ chạy **một lần**, sau khi khóa cấu hình trên validation.
4. Mỗi cấu hình chạy ≥ 3 seed. Báo cáo mean ± std và bootstrap CI 95%.
5. So sánh theo cặp, trên **tập test** (không phải trên số seed):
   - DeLong cho AUC. Nếu mỗi bệnh nhân có 2 mắt thì tính ở mức bệnh nhân, hoặc dùng paired bootstrap theo bệnh nhân;
   - paired bootstrap theo bệnh nhân cho kappa, ECE, Dice;
   - Wilcoxon signed-rank theo seed chỉ dùng khi có ≥ 6 cặp (với 3 seed, p nhỏ nhất là 0,25);
   - hiệu chỉnh Holm khi so nhiều cặp.
   - Ghi rõ biến thể ECE (top-label hay classwise, số bin, equal-width hay equal-mass).
   - Code mẫu đã chạy thử: [`10-thong-ke-danh-gia.md`](10-thong-ke-danh-gia.md).
6. Kiểm tra overlap giữa dữ liệu pretrain của foundation model và test set (ví dụ FLAIR đã thấy APTOS, IDRiD, BRSET; RETFound đã thấy EyePACS). Bảng overlap ở [`08-dataset.md`](08-dataset.md).
7. Mỗi số liệu trong paper phải truy được về một log hoặc file kết quả trong repo. **Không** chép số từ paper khác vào bảng của nhóm mà không ghi nguồn.
8. Không commit dữ liệu y tế, kể cả đã ẩn danh. Chỉ commit script tải dữ liệu, file split và kết quả tổng hợp.

## 3. Phân công gợi ý cho nhóm 5–6 người

| Vai trò | Việc chính |
|---|---|
| Data lead | Tải dữ liệu, xin credential PhysioNet, data card, split theo bệnh nhân, kiểm tra rò rỉ |
| Baseline lead | Baseline ML truyền thống và CNN/ViT ImageNet |
| FM lead | RETFound/VisionFM/FLAIR/DINOv2: linear probe và LoRA |
| Eval lead | Bootstrap CI, DeLong, calibration, subgroup, saliency |
| Writing lead | Dàn ý, Related Work, checklist CLAIM, hình và bảng |
| (Người thứ 6) | Nhánh mở rộng: D5 few-shot hoặc fusion metadata |

Mỗi người ghi **nhật ký đóng góp** (theo đề cương) vào `CONTRIBUTIONS.md`, gồm ngày, việc làm, commit liên quan.

## 4. Venue có thể nộp

Tra và kiểm lại trên trang chính thức ngày 23/12/2026 (chi tiết ở [`11-cap-nhat-novelty-venue.md`](11-cap-nhat-novelty-venue.md), mục C). Các hạn ghi "ước lượng" lấy theo năm trước, phải xác nhận lại.

| Venue | Thời gian | Hạn nộp | Phù hợp |
|---|---|---|---|
| MICCAI 2027 workshops (OMIA cho mắt, FAIMI cho fairness, UNSURE cho uncertainty) | MICCAI 2027 ở Auckland, khoảng 26 hoặc 27/09–01/10/2027 (hai trang MICCAI ghi khác nhau, [nguồn](https://miccai.org/index.php/news/2026/02/18/announcing-miccai-2027-and-miccai-2028-locations)) | Chưa công bố. Ước lượng đầu tháng 7/2027 (năm 2026: FAIMI 06/07, UNSURE 01–08/07). DART không có trong danh sách workshop MICCAI 2026 | ⭐ Mục tiêu chính sau môn học. MICCAI main (ước lượng cuối 02/2027) quá sớm |
| ISBI 2027, Lausanne, 25–28/05/2027 | | Paper 4 trang 02/11/2026 **đã qua**. Workshop paper 26/01/2027; 1-page abstract **01/02/2027** (đã xác nhận) | Abstract giới thiệu kết quả sớm |
| MIDL 2027 | | Full paper 11/12/2026 **đã qua**. Hạn short paper chưa công bố (<https://midl.io>) | Short paper |
| MIUA 2027 | | Full paper **24/03/2027**, short paper **10/05/2027** (đã xác nhận) | Short paper sau môn học; full paper chỉ khi kết quả chính xong trước buổi 13 |
| Hội nghị khu vực: RIVF, KSE, SoICT, MAPR | | Ước lượng theo kỳ 2026, xem `11-cap-nhat-novelty-venue.md` mục C3. ACIIDS 2027 (14/11/2026) đã qua | Phương án an toàn |
| Journal nộp quanh năm: Computers in Biology and Medicine, IEEE Access, Scientific Reports, PLOS ONE | | Nộp quanh năm | Bản mở rộng |

## 5. Mốc thời gian sau môn học (dự kiến)

| Thời điểm | Việc |
|---|---|
| 01/04/2027 (buổi 15) | Bản báo cáo dạng paper nộp cho môn học |
| 04–05/2027 | Bổ sung thí nghiệm theo góp ý; tra lại novelty; đưa preprint lên arXiv nếu cả nhóm đồng ý |
| 06–07/2027 | Nộp MICCAI workshop phù hợp, hoặc hội nghị khu vực |
| Sau đó | Mở rộng thành bản journal |

## 6. Khai báo dùng AI tạo sinh (theo đề cương)

Paper và báo cáo cần có mục ghi rõ: công cụ nào, dùng cho việc gì (code, sửa văn phong, tra tài liệu), và phần nào do nhóm tự làm. Mọi trích dẫn do AI gợi ý đều **phải kiểm tra** với DOI hoặc arXiv trước khi đưa vào.
