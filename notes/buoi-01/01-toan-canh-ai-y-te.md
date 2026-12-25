# 1. Toàn cảnh AI trong y tế

## 1.1. Nội dung chính

**AI y tế đang ở đâu.** Phần lớn thành công đến từ ảnh y khoa: chẩn đoán hình ảnh, nhãn khoa, da liễu, giải phẫu bệnh. Lý do là ảnh có định dạng chuẩn (DICOM), lượng dữ liệu lưu trữ lớn trong PACS, và bài toán gần với thị giác máy tính (computer vision). Bài tổng quan của Topol (2019) và Rajpurkar et al. (2022) mô tả bức tranh này. Rajpurkar & Lungren (2023, NEJM) cập nhật riêng cho diễn giải ảnh.

**Một số mốc nên nhớ.**

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 2016 | Gulshan et al., *JAMA*: CNN phát hiện võng mạc đái tháo đường (DR) trên ảnh đáy mắt | Ví dụ đầu tiên cho thấy deep learning đạt mức chuyên gia trên một bài toán y khoa lớn. Đây cũng là bài toán của buổi 4 |
| 2017 | Esteva et al., *Nature*: phân loại ung thư da | Mở rộng sang ảnh da (dermoscopy) |
| 2017 | Litjens et al., *Medical Image Analysis*: khảo sát hơn 300 bài deep learning cho ảnh y khoa | Bài khảo sát nền tảng, chia theo bài toán và theo cơ quan |
| 2018 | Abràmoff et al., *npj Digital Medicine*: thử nghiệm pivotal của IDx-DR tại 10 phòng khám tuyến cơ sở | Hệ thống AI **tự chủ** (autonomous) đầu tiên được FDA cho phép (De Novo, 2018): đưa ra kết luận mà không cần bác sĩ đọc lại |
| 2020 | McKinney et al., *Nature*: AI sàng lọc ung thư vú, đánh giá ở Anh và Mỹ | Đánh giá ở hai quốc gia, nhưng vẫn là nghiên cứu hồi cứu |
| 2023 | Moor et al., *Nature*: "generalist medical AI" | Định hướng foundation model đa nhiệm (buổi 11) |
| 2023 | Zhou et al., *Nature*: RETFound | Foundation model võng mạc, nền của hướng đề tài D1 |
| 2026 | Gommers et al., *The Lancet*: kết quả cuối của thử nghiệm ngẫu nhiên MASAI (Thụy Điển, khoảng 106 nghìn phụ nữ) | Bằng chứng **RCT**: đọc phim có AI hỗ trợ không kém đọc đôi chuẩn về tỷ lệ ung thư giữa kỳ (interval cancer), độ nhạy cao hơn. Kết quả trung gian (Lång 2023) cho thấy giảm khối lượng đọc phim |

**Thiết bị AI được cấp phép.**

- FDA duy trì danh sách *AI-Enabled Medical Devices*. Tra ngày 25/12/2026, trang FDA ghi **hơn 1.600 thiết bị**; khoảng **3/4 thuộc chẩn đoán hình ảnh (radiology)**. Con số thay đổi liên tục, nên khi trích vào paper cần ghi ngày tra.
- Wu et al. (2021, *Nature Medicine*) phân tích 130 thiết bị AI được FDA duyệt: gần như tất cả chỉ có đánh giá **hồi cứu** (retrospective), và nhiều thiết bị không báo cáo đánh giá ở nhiều cơ sở. Muehlematter et al. (2021) so sánh cấp phép ở Mỹ và châu Âu giai đoạn 2015–2020.
- Bài học: "được cấp phép" khác với "đã chứng minh cải thiện kết cục cho bệnh nhân".
- Chi tiết về FDA (con đường cấp phép, các văn bản về AI, phản biện bằng chứng): [`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md).

**Khung pháp lý.**

- **SaMD** (*Software as a Medical Device*): phần mềm tự nó là thiết bị y tế, không gắn vào phần cứng. Định nghĩa gốc của IMDRF (2013).
- **Mỹ:** FDA cấp phép qua 510(k), De Novo hoặc PMA. Phần lớn thiết bị AI đi đường 510(k).
- **EU:** thiết bị y tế theo MDR/IVDR. Đạo luật AI (*AI Act*, Quy định (EU) 2024/1689) xếp AI trong thiết bị y tế vào nhóm **rủi ro cao** và cộng thêm nghĩa vụ lên trên MDR/IVDR. Hạn áp dụng gốc cho nhóm này là 02/08/2027. Gói *Digital Omnibus* đề xuất lùi sang 02/08/2028; khi viết note này chưa xác nhận được bản sửa đã đăng Công báo EU hay chưa, cần kiểm lại trước khi trích.
- **Việt Nam:** phần mềm có mục đích y tế được quản lý như trang thiết bị y tế theo Nghị định 98/2021/NĐ-CP. Note này chưa kiểm chi tiết các văn bản sửa đổi.

**Mô hình ngôn ngữ lớn (LLM).** Thirunavukarasu et al. (2023, *Nature Medicine*) tổng quan LLM trong y khoa. Môn học tập trung vào ảnh, nhưng phần ảnh–văn bản ở buổi 11 sẽ dùng lại ý này.

## 1.2. Liên kết trong repo

- Định nghĩa thách thức triển khai (tóm tắt): [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.1.
- Bài đọc bắt buộc buổi 1: [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục A và B.
- RETFound và foundation model: [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md); trọng số: [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md).
- Hướng D1 bắt nguồn từ chuỗi Gulshan 2016 → RETFound 2023: [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md).

## 1.3. Tài liệu bổ sung

| Tài liệu | Vì sao đọc | Link |
|---|---|---|
| Topol E.J., "High-performance medicine: the convergence of human and artificial intelligence," *Nature Medicine* 25:44–56 (2019) | Bài tổng quan được trích nhiều nhất; đọc phần ảnh y khoa và phần hạn chế | <https://doi.org/10.1038/s41591-018-0300-7> |
| Esteva A. et al., "A guide to deep learning in healthcare," *Nature Medicine* 25:24–29 (2019) | Ngắn, giới thiệu CV, NLP, RL trong y tế | <https://doi.org/10.1038/s41591-018-0316-z> |
| Litjens G. et al., "A survey on deep learning in medical image analysis," *Medical Image Analysis* 42:60–88 (2017) | Khảo sát theo bài toán và cơ quan; tra cứu khi cần bài gốc | <https://doi.org/10.1016/j.media.2017.07.005> |
| Rajpurkar P. & Lungren M.P., "The Current and Future State of AI Interpretation of Medical Images," *NEJM* 388:1981–1990 (2023) | Cập nhật sau giai đoạn CNN: foundation model, báo cáo tự động | <https://doi.org/10.1056/NEJMra2301725> |
| Abràmoff M.D. et al., "Pivotal trial of an autonomous AI-based diagnostic system for detection of diabetic retinopathy in primary care offices," *npj Digital Medicine* 1:39 (2018) | Ví dụ thiết kế thử nghiệm tiến cứu để cấp phép; liên quan trực tiếp D1 | <https://doi.org/10.1038/s41746-018-0040-6> |
| McKinney S.M. et al., "International evaluation of an AI system for breast cancer screening," *Nature* 577:89–94 (2020) | Đánh giá đa quốc gia; đọc kèm các phản biện về khả năng tái lập | <https://doi.org/10.1038/s41586-019-1799-6> |
| Lång K. et al., MASAI (kết quả an toàn trung gian), *The Lancet Oncology* 24:936–944 (2023) | RCT đầu tiên quy mô lớn cho AI sàng lọc vú | <https://doi.org/10.1016/S1470-2045(23)00298-X> |
| Gommers J. et al., MASAI (kết quả cuối: interval cancer, độ nhạy, độ đặc hiệu), *The Lancet* 407:505–514 (2026) | Bằng chứng RCT về kết cục, không chỉ AUROC | <https://doi.org/10.1016/S0140-6736(25)02464-X> |
| Wu E. et al., "How medical AI devices are evaluated: limitations and recommendations from an analysis of FDA approvals," *Nature Medicine* 27:582–584 (2021) | Cho thấy chuẩn bằng chứng khi cấp phép còn thấp | <https://doi.org/10.1038/s41591-021-01312-x> |
| Muehlematter U.J. et al., "Approval of artificial intelligence and machine learning-based medical devices in the USA and Europe (2015–20)," *Lancet Digital Health* 3:e195–e203 (2021) | So sánh Mỹ và EU | <https://doi.org/10.1016/S2589-7500(20)30292-2> |
| Moor M. et al., "Foundation models for generalist medical artificial intelligence," *Nature* 616:259–265 (2023) | Bối cảnh cho buổi 11 | <https://doi.org/10.1038/s41586-023-05881-4> |
| Thirunavukarasu A.J. et al., "Large language models in medicine," *Nature Medicine* 29:1930–1940 (2023) | Tổng quan LLM y khoa | <https://doi.org/10.1038/s41591-023-02448-8> |
| FDA, *Artificial Intelligence-Enabled Medical Devices* (danh sách, cập nhật định kỳ) | Số liệu thiết bị được cấp phép; tải được file để phân tích | <https://www.fda.gov/medical-devices/artificial-intelligence-enabled-medical-devices/list-artificial-intelligence-enabled-medical-devices> |
| IMDRF, *Software as a Medical Device (SaMD): Key Definitions* (N10, 2013) | Định nghĩa SaMD gốc. Trang IMDRF không mở được khi kiểm ngày 25/12/2026 (lỗi kết nối), cần thử lại | <https://www.imdrf.org/documents/software-medical-device-samd-key-definitions> |
| Quy định (EU) 2024/1689 (AI Act), bản trên EUR-Lex | Văn bản gốc; xem Điều 6 và Phụ lục I | <https://eur-lex.europa.eu/eli/reg/2024/1689/oj> |

## 1.4. Câu hỏi mở

1. IDx-DR được cấp phép như hệ thống tự chủ. Thiết kế thử nghiệm của Abràmoff 2018 khác gì một bài đánh giá hồi cứu trên dataset công khai?
2. MASAI đo interval cancer thay vì AUROC. Vì sao kết cục này có giá trị lâm sàng hơn?
3. Nếu nhóm làm hướng D1, phần nào của paper có thể so sánh trực tiếp với Gulshan 2016 và phần nào thì không (khác dataset, khác định nghĩa nhãn)?
