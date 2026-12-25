# 4. Thách thức khi triển khai AI y tế

## 4.1. Nội dung chính

Danh sách thách thức dạng gạch đầu dòng có ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.1. Note này gắn **mỗi thách thức với một nghiên cứu cụ thể**, để dùng làm ví dụ khi thuyết trình A2 hoặc viết phần *Introduction* và *Limitations*.

### (a) Dịch chuyển miền (domain shift / dataset shift)

- **Zech et al. (2018):** mô hình phát hiện viêm phổi trên CXR khái quát hóa kém khi chuyển sang bệnh viện khác. Mô hình còn nhận ra được ảnh đến từ bệnh viện nào, và tỷ lệ bệnh khác nhau giữa các bệnh viện trở thành tín hiệu giả.
- **Wong et al. (2021):** mô hình dự đoán nhiễm khuẩn huyết (sepsis) độc quyền của Epic, được triển khai rộng ở Mỹ, khi kiểm định ngoài tại Michigan đạt AUROC khoảng 0,63, thấp hơn nhiều so với số nhà phát triển công bố, và bỏ sót phần lớn ca sepsis. Ví dụ này không phải ảnh nhưng là bằng chứng rõ nhất về khoảng cách giữa số nội bộ và hiệu năng thực tế.
- **Finlayson et al. (2021, NEJM):** liệt kê các nguồn dataset shift mà bác sĩ cần nhận ra: thay đổi máy, thay đổi quy trình, thay đổi quần thể bệnh nhân, thay đổi hành vi do chính AI gây ra.

→ Liên quan buổi 10 (domain adaptation) và hướng D1 (train nguồn → test đích).

### (b) Học lối tắt (shortcut learning)

- **Geirhos et al. (2020):** định nghĩa chung: mô hình học quy tắc dễ, đúng trên dữ liệu train nhưng không đúng với mục tiêu thật.
- **DeGrave et al. (2021):** nhiều mô hình phát hiện COVID-19 trên CXR dựa vào ký hiệu chữ, vị trí bệnh nhân và đặc điểm của nguồn dữ liệu thay vì tổn thương phổi.
- **Winkler et al. (2019):** vết bút đánh dấu da trước phẫu thuật làm CNN phát hiện melanoma tăng tỷ lệ dương tính giả.

→ Kiểm tra bằng saliency/Grad-CAM có sanity check (buổi 12) và test ngoài.

### (c) Phân tầng ẩn (hidden stratification)

- **Oakden-Rayner et al. (2020):** một lớp bệnh gồm nhiều nhóm con (ví dụ tràn khí màng phổi đã đặt ống dẫn lưu và chưa đặt). Metric gộp cao nhưng mô hình sai ở nhóm con quan trọng nhất về lâm sàng. Ở dữ liệu tràn khí màng phổi, mô hình dễ dựa vào ống dẫn lưu, tức là nhận ra ca **đã được điều trị**.

→ Báo cáo metric theo nhóm con (hướng D4).

### (d) Thiên lệch và công bằng (bias, fairness)

- **Obermeyer et al. (2019):** thuật toán quản lý sức khỏe dân số dùng **chi phí y tế** làm biến thay thế cho **nhu cầu y tế**, dẫn đến đánh giá thấp nhu cầu của bệnh nhân da đen. Bài học: định nghĩa nhãn có thể chứa sẵn thiên lệch.
- **Seyyed-Kalantari et al. (2021):** mô hình CXR chẩn đoán thiếu (underdiagnosis) nhiều hơn ở các nhóm bệnh nhân yếu thế.
- **Larrazabal et al. (2020):** dữ liệu train mất cân bằng giới tính làm giảm hiệu năng trên giới bị thiếu đại diện.
- **Gichoya et al. (2022):** mô hình dự đoán được chủng tộc tự khai báo từ ảnh y khoa, kể cả khi ảnh bị làm mờ hoặc cắt nhỏ; con người không làm được việc này. Thông tin nhạy cảm có thể nằm ẩn trong biểu diễn.
- **Chen et al. (2023):** tổng quan về công bằng thuật toán trong y khoa: định nghĩa, nguồn gốc bias, cách giảm.

→ Buổi 12 và trục đánh giá D4.

### (e) Bằng chứng lâm sàng còn yếu

- **Liu et al. (2019):** tổng quan hệ thống so sánh deep learning với bác sĩ: số nghiên cứu có so sánh trên cùng mẫu và có kiểm định ngoài rất ít.
- **Nagendran et al. (2020, BMJ):** rất ít RCT; phần lớn nghiên cứu là hồi cứu, nguy cơ sai lệch cao, nhưng kết luận thường khẳng định AI ngang hoặc hơn bác sĩ.
- **Han et al. (2024):** tổng quan các RCT đánh giá AI trong thực hành lâm sàng: số lượng tăng nhưng còn nhiều hạn chế về thiết kế và báo cáo.
- Hướng dẫn báo cáo theo giai đoạn: **DECIDE-AI** (đánh giá lâm sàng sớm), **SPIRIT-AI** (đề cương thử nghiệm), **CONSORT-AI** (báo cáo thử nghiệm), cùng **CLAIM 2024** và **TRIPOD+AI** đã có trong [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục H.

### (f) Tích hợp vào quy trình làm việc

- **Beede et al. (2020):** triển khai hệ thống phát hiện DR của Google ở phòng khám tại Thái Lan. Mô hình tốt trên dữ liệu nghiên cứu, nhưng trong thực tế gặp vấn đề: ánh sáng phòng chụp, ảnh bị từ chối vì chất lượng thấp, đường truyền mạng chậm, và quy trình chuyển tuyến làm bệnh nhân phải đi lại. Đây là ví dụ tốt nhất cho câu "mô hình tốt chưa phải sản phẩm tốt", và liên quan trực tiếp hướng D1.
- **Kelly et al. (2019):** khung tổng quát về các rào cản: đánh giá, quy định, khả năng giải thích, tích hợp.

### (g) Mô hình thay đổi theo thời gian

- Dữ liệu và thực hành lâm sàng thay đổi, nên hiệu năng giảm dần nếu không theo dõi. Pianykh et al. (2020) bàn về học liên tục (continuous learning) trong chẩn đoán hình ảnh và các nguyên tắc triển khai.

## 4.2. Từ thách thức đến thiết kế đồ án

| Thách thức | Biện pháp trong đồ án | Ở đâu trong repo |
|---|---|---|
| Domain shift | Giữ riêng bộ test ngoài; chạy một lần sau khi khóa cấu hình | [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md), buổi 3 và 10 |
| Rò rỉ dữ liệu | Split theo bệnh nhân; thống kê chuẩn hóa chỉ tính trên train | [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md) |
| Shortcut | Grad-CAM có sanity check; ablation che vùng ảnh | [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md) |
| Hidden stratification, bias | Metric theo nhóm con (camera, tuổi, giới) kèm CI | [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md), D4 |
| Báo cáo thiếu | Điền CLAIM 2024 ngay từ khi thiết kế | [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md) |
| Overlap với dữ liệu pretrain của foundation model | Kiểm tra trước khi chọn bộ test | [`docs/08-dataset.md`](../../docs/08-dataset.md) |

## 4.3. Tài liệu bổ sung

| Tài liệu | Vì sao đọc | Link |
|---|---|---|
| Kelly C.J. et al., *BMC Medicine* 17 (2019) (bắt buộc) | Khung rào cản triển khai | <https://doi.org/10.1186/s12916-019-1426-2> |
| Zech J.R. et al., *PLOS Medicine* 15 (2018) | Ví dụ kinh điển về domain shift | <https://doi.org/10.1371/journal.pmed.1002683> |
| Wong A. et al., "External Validation of a Widely Implemented Proprietary Sepsis Prediction Model in Hospitalized Patients," *JAMA Intern. Med.* 181:1065 (2021) | Kiểm định ngoài một mô hình đã triển khai rộng | <https://doi.org/10.1001/jamainternmed.2021.2626> |
| Finlayson S.G. et al., "The Clinician and Dataset Shift in Artificial Intelligence," *NEJM* 385:283–286 (2021) | Phân loại nguồn dataset shift, ngắn gọn | <https://doi.org/10.1056/NEJMc2104626> |
| Geirhos R. et al., "Shortcut learning in deep neural networks," *Nat. Mach. Intell.* 2:665–673 (2020) | Định nghĩa shortcut | <https://doi.org/10.1038/s42256-020-00257-z> |
| DeGrave A.J. et al., "AI for radiographic COVID-19 detection selects shortcuts over signal," *Nat. Mach. Intell.* 3:610–619 (2021) | Shortcut trên CXR | <https://doi.org/10.1038/s42256-021-00338-7> |
| Winkler J.K. et al., *JAMA Dermatology* 155:1135 (2019) | Shortcut trên ảnh da (vết bút đánh dấu) | <https://doi.org/10.1001/jamadermatol.2019.1735> |
| Oakden-Rayner L. et al., "Hidden stratification causes clinically meaningful failures in machine learning for medical imaging," ACM CHIL 2020, tr. 151–159 | Phân tầng ẩn | <https://doi.org/10.1145/3368555.3384468> |
| Obermeyer Z. et al., "Dissecting racial bias in an algorithm used to manage the health of populations," *Science* 366:447–453 (2019) | Bias nằm trong định nghĩa nhãn | <https://doi.org/10.1126/science.aax2342> |
| Seyyed-Kalantari L. et al., *Nature Medicine* 27 (2021) | Underdiagnosis trên CXR | <https://doi.org/10.1038/s41591-021-01595-0> |
| Larrazabal A.J. et al., *PNAS* 117:12592–12594 (2020) | Mất cân bằng giới trong dữ liệu train | <https://doi.org/10.1073/pnas.1919012117> |
| Gichoya J.W. et al., "AI recognition of patient race in medical imaging: a modelling study," *Lancet Digital Health* 4:e406–e414 (2022) | Thông tin nhạy cảm ẩn trong ảnh | <https://doi.org/10.1016/S2589-7500(22)00063-2> |
| Chen R.J. et al., "Algorithmic fairness in artificial intelligence for medicine and healthcare," *Nat. Biomed. Eng.* 7:719–742 (2023) | Tổng quan fairness | <https://doi.org/10.1038/s41551-023-01056-8> |
| Liu X. et al., *Lancet Digital Health* 1:e271–e297 (2019) | Tổng quan hệ thống AI so với bác sĩ | <https://doi.org/10.1016/S2589-7500(19)30123-2> |
| Nagendran M. et al., *BMJ* 368:m689 (2020) | Chất lượng thiết kế và báo cáo nghiên cứu deep learning | <https://doi.org/10.1136/bmj.m689> |
| Han R. et al., "Randomised controlled trials evaluating artificial intelligence in clinical practice: a scoping review," *Lancet Digital Health* 6:e367–e373 (2024) | Tình hình RCT về AI | <https://doi.org/10.1016/S2589-7500(24)00047-5> |
| Beede E. et al., CHI 2020, tr. 1–12 | Triển khai thực tế hệ thống DR tại Thái Lan | <https://doi.org/10.1145/3313831.3376718> |
| Vasey B. et al., DECIDE-AI, *Nature Medicine* 28:924–933 (2022) | Hướng dẫn đánh giá lâm sàng giai đoạn sớm | <https://doi.org/10.1038/s41591-022-01772-9> |
| Cruz Rivera S. et al., SPIRIT-AI, *Nature Medicine* 26:1351–1363 (2020) | Hướng dẫn viết đề cương thử nghiệm có AI | <https://doi.org/10.1038/s41591-020-1037-7> |
| Liu X. et al., CONSORT-AI, *Nature Medicine* 26:1364–1374 (2020) | Hướng dẫn báo cáo thử nghiệm có AI | <https://doi.org/10.1038/s41591-020-1034-x> |
| Pianykh O.S. et al., "Continuous Learning AI in Radiology: Implementation Principles and Early Applications," *Radiology* 297:6–14 (2020) | Hiệu năng suy giảm theo thời gian và cách cập nhật | <https://doi.org/10.1148/radiol.2020200038> |

## 4.4. Câu hỏi mở

1. Trong Zech 2018, vì sao việc mô hình nhận ra bệnh viện lại làm tăng AUROC nội bộ? Thiết kế nào sẽ phát hiện được vấn đề này?
2. Chọn một dataset fundus trong [`docs/08-dataset.md`](../../docs/08-dataset.md). Liệt kê các shortcut có thể có (camera, chất lượng ảnh, ký hiệu trên ảnh) và cách kiểm tra từng cái.
3. Beede 2020 cho thấy những vấn đề nào mà AUROC không đo được? Paper của nhóm có thể thảo luận vấn đề nào trong mục *Limitations*?
