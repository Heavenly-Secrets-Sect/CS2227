# 6. 5W1H: Machine Learning trong y tế

Note này trả lời sáu câu hỏi **What, Why, Who, When, Where, How** để có khung tổng quát về ML trong y tế, trước khi đi vào kỹ thuật. Mỗi câu trả lời có link tới note chi tiết hoặc file trong `docs/`.

Đọc kèm: Rajkomar, Dean & Kohane (2019, *NEJM*), "Machine Learning in Medicine". Đây là bài tổng quan ngắn và dễ đọc nhất cho cả sáu câu hỏi.

---

## What: ML trong y tế là gì?

**Định nghĩa làm việc.** Dùng thuật toán **học từ dữ liệu** (ảnh, tín hiệu, bệnh án, văn bản) để đưa ra dự đoán hoặc khuyến nghị hỗ trợ quyết định lâm sàng, thay vì lập trình sẵn quy tắc.

| So sánh | Hệ chuyên gia (thập niên 1970–1980) | Machine learning |
|---|---|---|
| Tri thức đến từ | Chuyên gia viết thành quy tắc "nếu… thì…" | Dữ liệu có nhãn hoặc không nhãn |
| Ví dụ | MYCIN: tư vấn kháng sinh, dùng "hệ số chắc chắn" (Shortliffe & Buchanan 1975) | CNN phát hiện DR trên ảnh đáy mắt (Gulshan 2016) |
| Điểm mạnh | Giải thích được từng bước | Học được mẫu phức tạp từ dữ liệu lớn |
| Điểm yếu | Khó mở rộng, khó bảo trì quy tắc | Cần nhiều dữ liệu và nhãn; dễ học shortcut; khó giải thích |

**Các nhóm bài toán.**

| Nhóm | Câu hỏi lâm sàng | Ví dụ |
|---|---|---|
| Chẩn đoán (diagnosis) | Bệnh nhân **hiện tại** có bệnh không? | Phân loại DR, phát hiện nốt phổi |
| Tiên lượng (prognosis) | Điều gì sẽ xảy ra **trong tương lai**? | Nguy cơ tử vong, tái nhập viện, sepsis |
| Định lượng (quantification) | Tổn thương to bao nhiêu, thay đổi thế nào? | Phân đoạn thể tích u não |
| Phân nhóm (phenotyping) | Bệnh này có những nhóm con nào? | Phân cụm đái tháo đường (Ahlqvist 2018) |
| Phân luồng (triage) và quy trình | Ca nào cần đọc trước? | Ưu tiên CT nghi xuất huyết não |

Môn CS2227 tập trung vào **ảnh y khoa** và **học có giám sát**, có phần học tự giám sát và đa phương thức. Chi tiết ở [`03-bai-toan-phan-loai-phan-doan.md`](03-bai-toan-phan-loai-phan-doan.md) và [`07-hoc-co-giam-sat-va-khong-giam-sat.md`](07-hoc-co-giam-sat-va-khong-giam-sat.md).

---

## Why: vì sao cần ML trong y tế?

**Động lực.**

1. **Dữ liệu tăng nhanh hơn năng lực đọc của con người.** Số ca chụp tăng, mỗi ca CT/MRI có hàng trăm lát cắt, trong khi số bác sĩ chẩn đoán hình ảnh tăng chậm hơn (Topol 2019).
2. **Sàng lọc diện rộng.** Các chương trình như sàng lọc DR hay ung thư vú cần đọc rất nhiều ca, phần lớn là bình thường. Thử nghiệm MASAI cho thấy AI hỗ trợ giảm khối lượng đọc phim mà không làm giảm chất lượng sàng lọc (Lång 2023; Gommers 2026).
3. **Tiếp cận ở nơi thiếu chuyên gia.** IDx-DR được thiết kế để dùng ở phòng khám tuyến cơ sở, không cần bác sĩ nhãn khoa đọc lại (Abràmoff 2018).
4. **Thấy được điều mắt người không thấy.** Mô hình dự đoán được tuổi, giới, yếu tố nguy cơ tim mạch, thậm chí chủng tộc từ ảnh (Gichoya 2022). Đây vừa là cơ hội, vừa là rủi ro về bias.
5. **Chuẩn hóa và định lượng.** Đo thể tích, đếm tế bào ổn định hơn so với ước lượng bằng mắt, vốn có biến thiên giữa người đọc.

**Nhưng cần thận trọng.** "Có thể làm" khác "nên làm" và khác "đã cải thiện kết cục":

- CAD mammography thế hệ trước được dùng rộng rãi ở Mỹ, nhưng Fenton et al. (2007) và Lehman et al. (2015) **không thấy cải thiện độ chính xác** khi đọc có CAD. Đây là bài học lịch sử rằng được cấp phép và được dùng rộng không có nghĩa là có ích.
- Obermeyer & Emanuel (2016) cảnh báo ML có thể học cả các mẫu hành vi của hệ thống y tế, không chỉ sinh lý bệnh.

---

## Who: ai liên quan?

| Vai trò | Quan tâm chính | Liên quan đến đồ án |
|---|---|---|
| **Bệnh nhân** | An toàn, quyền riêng tư, công bằng | Ẩn danh dữ liệu; phân tích theo nhóm con (D4) |
| **Bác sĩ, kỹ thuật viên** | Mô hình có đáng tin không, có vừa quy trình không, ai chịu trách nhiệm | Calibration, giải thích, chọn ngưỡng vận hành |
| **Nhà khoa học dữ liệu, kỹ sư ML** | Dữ liệu, mô hình, đánh giá | Chính là vai trò của nhóm trong môn này |
| **Bệnh viện, nhà quản lý** | Chi phí, hiệu quả, tích hợp PACS/HIS | Phần *Discussion* về khả năng triển khai |
| **Cơ quan quản lý** (FDA, EU, Bộ Y tế) | Cấp phép, giám sát sau lưu hành | Xem [`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md), mục khung pháp lý |
| **Tổ chức quốc tế** | Đạo đức và quản trị | WHO (2021) đưa ra 6 nguyên tắc đạo đức cho AI y tế; FDA cùng Health Canada và MHRA công bố 10 nguyên tắc *Good Machine Learning Practice* (GMLP) |
| **Nhà tài trợ dữ liệu, tổ chức challenge** | Dữ liệu công khai, benchmark | PhysioNet, TCIA, Grand Challenge ([`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md)) |

**Bài học cho nhóm:** đồ án tốt cần trả lời được câu "ai sẽ dùng mô hình này, ở bước nào trong quy trình?". Câu trả lời quyết định metric và ngưỡng vận hành.

---

## When: lịch sử phát triển

Bảng dưới chỉ gồm các mốc liên quan đến y tế. Lịch sử AI nói chung (Turing, Dartmouth, các mùa đông AI, Transformer, LLM) ở [`11-lich-su-phat-trien-ai.md`](11-lich-su-phat-trien-ai.md).

| Giai đoạn | Mốc | Ý nghĩa |
|---|---|---|
| 1970s | MYCIN, hệ chuyên gia dựa trên quy tắc (Shortliffe & Buchanan 1975) | AI y tế đầu tiên được biết đến rộng rãi; không dùng trong lâm sàng thường quy |
| 1990s–2000s | CAD cho mammography được FDA phê duyệt (cuối thập niên 1990) và dùng rộng ở Mỹ | Đặc trưng thủ công kết hợp bộ phân loại; bằng chứng lợi ích yếu (Fenton 2007) |
| 2000s–2010s | Radiomics, SVM, Random Forest trên đặc trưng thủ công | Nội dung buổi 3 |
| 2012 | AlexNet thắng ImageNet (Krizhevsky et al., NeurIPS 2012) | Mở đầu giai đoạn deep learning |
| 2015 | U-Net (Ronneberger et al., MICCAI) | Kiến trúc phân đoạn chuẩn cho ảnh y khoa (buổi 5) |
| 2016–2017 | Gulshan 2016 (DR), Esteva 2017 (ung thư da) | Deep learning đạt mức chuyên gia trên bài toán cụ thể |
| 2018 | IDx-DR được FDA cho phép (De Novo) | AI chẩn đoán tự chủ đầu tiên |
| 2020–2021 | ViT (2021), nnU-Net (2021); làn sóng mô hình COVID-19 và các phản biện (Roberts 2021, DeGrave 2021) | Transformer vào thị giác máy tính; cộng đồng nhận ra vấn đề phương pháp luận |
| 2023–2024 | Foundation model: RETFound, MedSAM, BiomedCLIP; LLM y khoa | Học tự giám sát trên dữ liệu lớn, tinh chỉnh với ít nhãn (buổi 11) |
| 2025–2026 | Kết quả RCT lớn (MASAI, *The Lancet* 2026); FDA liệt kê hơn 1.600 thiết bị AI; EU AI Act bắt đầu áp dụng theo giai đoạn | Chuyển từ "chứng minh độ chính xác" sang "chứng minh lợi ích lâm sàng" và tuân thủ quy định |

---

## Where: ML được dùng ở đâu?

**Theo chuyên khoa.** Chẩn đoán hình ảnh chiếm khoảng 3/4 số thiết bị AI trong danh sách FDA (tra 25/12/2026). Tiếp theo là tim mạch, thần kinh, nhãn khoa, giải phẫu bệnh. Lý do: ảnh số hóa sẵn, định dạng chuẩn, có dữ liệu lịch sử lớn.

**Theo vị trí trong quy trình chăm sóc.**

| Vị trí | Ví dụ |
|---|---|
| Sàng lọc cộng đồng, tuyến cơ sở | Sàng lọc DR bằng camera fundus (IDx-DR; Beede 2020 tại Thái Lan) |
| Khoa chẩn đoán hình ảnh | Phân luồng ca khẩn, đọc phim thứ hai, đo đạc tự động |
| Hồi sức, nội trú | Cảnh báo sớm sepsis, suy giảm lâm sàng (Wong 2021 cho thấy rủi ro khi chưa kiểm định ngoài) |
| Phòng xét nghiệm, giải phẫu bệnh | Phân tích tiêu bản số hóa (WSI) |
| Nghiên cứu | Phát hiện nhóm con bệnh, tìm dấu ấn sinh học (biomarker) |

**Theo bối cảnh nguồn lực.** Mô hình phát triển ở bệnh viện lớn, nhiều nguồn lực, có thể kém hiệu quả ở nơi khác vì khác máy chụp, khác quần thể bệnh nhân, khác hạ tầng mạng. Beede 2020 là ví dụ. Với bối cảnh Việt Nam, đây là lý do hướng D1 nhấn mạnh **external validation** và **ít nhãn**.

---

## How: làm thế nào để phát triển ML y tế đúng cách?

Quy trình tóm tắt theo Chen, Liu & Peng (2019) và Rajkomar et al. (2019), gắn với các buổi học:

| Bước | Việc cần làm | Buổi | Ở đâu trong repo |
|---|---|---|---|
| 1. Xác định bài toán | Câu hỏi lâm sàng, người dùng, điểm ra quyết định, metric chính | 1 | Note này; [`03-bai-toan-phan-loai-phan-doan.md`](03-bai-toan-phan-loai-phan-doan.md) |
| 2. Thu thập và chuẩn bị dữ liệu | Đạo đức, ẩn danh, gán nhãn, data card | 1, 2 | [`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md); [`docs/08-dataset.md`](../../docs/08-dataset.md) |
| 3. Thiết kế đánh giá **trước** khi train | Split theo bệnh nhân, giữ test ngoài, chọn metric và CI | 3 | [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md) |
| 4. Xây baseline | ML truyền thống, CNN ImageNet | 3, 4 | [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md) |
| 5. Mô hình mạnh hơn | Transformer, hybrid, foundation model | 6, 10, 11 | [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md); [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md) |
| 6. Đánh giá tin cậy | Test ngoài, calibration, nhóm con, saliency có sanity check | 10, 12 | [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md) |
| 7. Báo cáo | CLAIM 2024, TRIPOD+AI | 12–15 | [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md) |
| 8. Triển khai và theo dõi | Nghiên cứu tiến cứu, RCT, giám sát drift | Ngoài phạm vi môn | [`04-thach-thuc-trien-khai.md`](04-thach-thuc-trien-khai.md) |

Chi tiết bước 3–6 (training) và bước 8 (inference, triển khai): [`17-training-va-inference.md`](17-training-va-inference.md).

**Khi đọc paper** (cho phần thuyết trình buổi 7–9), Liu et al. (2019, *JAMA*) đưa ra bộ câu hỏi theo kiểu *Users' Guides to the Medical Literature*: dữ liệu đến từ đâu, nhãn chuẩn là gì, có test ngoài không, kết quả có áp dụng được cho bệnh nhân của mình không.

---

## Tóm tắt 5W1H trong một bảng

| | Câu trả lời ngắn |
|---|---|
| **What** | Thuật toán học từ dữ liệu y khoa để chẩn đoán, tiên lượng, định lượng, phân nhóm, phân luồng |
| **Why** | Dữ liệu tăng nhanh, thiếu chuyên gia, sàng lọc diện rộng, định lượng ổn định; nhưng phải chứng minh lợi ích thật |
| **Who** | Bệnh nhân, bác sĩ, kỹ sư ML, bệnh viện, cơ quan quản lý, tổ chức quốc tế |
| **When** | Hệ chuyên gia (1970s) → CAD (1990s) → deep learning (2012+) → foundation model (2023+) → RCT và quy định (2025+) |
| **Where** | Nhiều nhất ở chẩn đoán hình ảnh; từ tuyến cơ sở đến hồi sức; hiệu năng phụ thuộc bối cảnh |
| **How** | Bài toán rõ → dữ liệu và nhãn tốt → đánh giá thiết kế trước → baseline → mô hình mạnh → đánh giá tin cậy → báo cáo theo chuẩn |

## Tài liệu bổ sung

| Tài liệu | W | Link |
|---|---|---|
| Rajkomar A., Dean J., Kohane I., "Machine Learning in Medicine," *NEJM* 380:1347–1358 (2019) | Tất cả | <https://doi.org/10.1056/NEJMra1814259> |
| Beam A.L. & Kohane I.S., "Big Data and Machine Learning in Health Care," *JAMA* 319:1317 (2018) | What, Why | <https://doi.org/10.1001/jama.2017.18391> |
| Obermeyer Z. & Emanuel E.J., "Predicting the Future — Big Data, Machine Learning, and Clinical Medicine," *NEJM* 375:1216–1219 (2016) | Why | <https://doi.org/10.1056/NEJMp1606181> |
| Deo R.C., "Machine Learning in Medicine," *Circulation* 132:1920–1930 (2015) | What, How | <https://doi.org/10.1161/CIRCULATIONAHA.115.001593> |
| Shortliffe E.H. & Buchanan B.G., "A model of inexact reasoning in medicine," *Mathematical Biosciences* 23:351–379 (1975) | When (MYCIN) | <https://doi.org/10.1016/0025-5564(75)90047-4> |
| Fenton J.J. et al., "Influence of Computer-Aided Detection on Performance of Screening Mammography," *NEJM* 356:1399–1409 (2007) | When, Why (bài học CAD) | <https://doi.org/10.1056/NEJMoa066099> |
| Lehman C.D. et al., "Diagnostic Accuracy of Digital Screening Mammography With and Without Computer-Aided Detection," *JAMA Intern. Med.* 175:1828 (2015) | When, Why | <https://doi.org/10.1001/jamainternmed.2015.5231> |
| Krizhevsky A., Sutskever I., Hinton G.E., "ImageNet Classification with Deep Convolutional Neural Networks," NeurIPS 2012 | When | <https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html> |
| Chen P.-H.C., Liu Y., Peng L., "How to develop machine learning models for healthcare," *Nature Materials* 18:410–414 (2019) | How | <https://doi.org/10.1038/s41563-019-0345-0> |
| Liu Y. et al., "How to Read Articles That Use Machine Learning: Users' Guides to the Medical Literature," *JAMA* 322:1806 (2019) | How (đọc paper) | <https://doi.org/10.1001/jama.2019.16489> |
| WHO, *Ethics and governance of artificial intelligence for health* (2021) | Who | <https://www.who.int/publications/i/item/9789240029200> |
| FDA, Health Canada, MHRA, *Good Machine Learning Practice for Medical Device Development: Guiding Principles* (2021) | Who, How | <https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles> |

Các tài liệu khác được nhắc trong note (Topol 2019, Gulshan 2016, Abràmoff 2018, MASAI, Beede 2020, Wong 2021, Gichoya 2022, …) có link ở [`05-tai-lieu-bo-sung.md`](05-tai-lieu-bo-sung.md) và [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md).

## Câu hỏi mở

1. Với hướng đề tài của nhóm, hãy viết 5W1H trong 6 dòng. Câu "Who sẽ dùng mô hình" có làm thay đổi metric chính không?
2. Bài học từ CAD mammography (Fenton 2007) áp dụng thế nào cho các thiết bị AI hiện nay?
3. Vì sao chẩn đoán hình ảnh chiếm phần lớn thiết bị AI được cấp phép, còn tiên lượng từ EHR thì ít hơn?
