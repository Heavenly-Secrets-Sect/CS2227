# 8. FDA và AI trong y tế

Note này mở rộng phần "Thiết bị AI được cấp phép" và "Khung pháp lý" trong [`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md). FDA (*U.S. Food and Drug Administration*) là cơ quan quản lý được trích nhiều nhất trong các paper AI y tế. Hiểu cách FDA phân loại và cấp phép giúp đọc phản biện paper (buổi 7–9) và viết phần *Discussion* của đồ án.

Ngày tra: **25/12/2026**. Quy định thay đổi nhanh; trước khi trích vào paper hãy mở lại trang FDA gốc.

---

## 8.1. Khi nào phần mềm AI là "thiết bị y tế"?

- Theo luật Mỹ (FD&C Act, mục 201(h)), phần mềm có mục đích **chẩn đoán, điều trị, giảm nhẹ, phòng ngừa bệnh** là thiết bị y tế. Phần mềm tự nó là thiết bị, không gắn vào phần cứng, được gọi là **SaMD** (*Software as a Medical Device*).
- **21st Century Cures Act (2016)** loại một số phần mềm khỏi định nghĩa thiết bị, trong đó có một phần **phần mềm hỗ trợ quyết định lâm sàng** (*Clinical Decision Support*, CDS). Để không bị coi là thiết bị, phần mềm CDS phải thỏa **cả 4 tiêu chí**. Tiêu chí 1 là phần mềm **không** thu nhận, xử lý hay phân tích **ảnh y khoa** hoặc tín hiệu sinh học.
- **Hệ quả cho môn học:** mọi mô hình phân tích ảnh y khoa (fundus, CT, MRI, CXR) đều không qua được tiêu chí 1. Nếu đưa ra thị trường Mỹ, chúng là **thiết bị y tế** và phải được FDA cấp phép.
- Hướng dẫn CDS của FDA được ban hành năm 2022 và **sửa lại tháng 1/2026**. Bản 2026 nới thêm một số trường hợp (ví dụ phần mềm chỉ đưa ra một khuyến nghị duy nhất), nhưng vẫn chỉ áp dụng cho công cụ dành cho nhân viên y tế và không có quy định riêng cho AI.

## 8.2. Phân hạng rủi ro và con đường cấp phép

| Hạng | Rủi ro | Con đường thường gặp | Ví dụ AI |
|---|---|---|---|
| I | Thấp | Phần lớn được miễn nộp hồ sơ trước khi bán | Ít gặp với AI phân tích ảnh |
| II | Trung bình | **510(k)** hoặc **De Novo** | Phần lớn thiết bị AI chẩn đoán hình ảnh |
| III | Cao | **PMA** (*Premarket Approval*), cần bằng chứng lâm sàng mạnh | Rất ít thiết bị AI |

| Con đường | Cần chứng minh | Đặc điểm |
|---|---|---|
| **510(k)** (*Premarket Notification*) | Thiết bị **tương đương đáng kể** (*substantially equivalent*) với một thiết bị đã được phép bán trước đó (**predicate**) | Nhanh, rẻ; **không bắt buộc** thử nghiệm tiến cứu trên người. Là con đường của đa số thiết bị AI |
| **De Novo** | Thiết bị mới, rủi ro thấp hoặc trung bình, chưa có predicate | Tạo ra **phân loại mới**. Các thiết bị sau có thể dùng nó làm predicate để đi đường 510(k) |
| **PMA** | An toàn và hiệu quả, thường bằng thử nghiệm lâm sàng | Chặt nhất |
| **Breakthrough Devices Program** | Không phải con đường riêng mà là chương trình **ưu tiên** cho thiết bị có thể cải thiện đáng kể việc điều trị bệnh nghiêm trọng | Được trao đổi nhiều hơn với FDA trong quá trình xét duyệt |
| **Q-Submission** (Pre-Sub) | | Hỏi ý kiến FDA trước khi nộp hồ sơ, ví dụ về thiết kế nghiên cứu hoặc PCCP |

**Hai De Novo mốc cho AI ảnh y khoa (năm 2018).**

| Thiết bị | Số De Novo | Ngày | Phân loại mới tạo ra | Ý nghĩa |
|---|---|---|---|---|
| **Viz.ai ContaCT** | DEN170073 | 13/02/2018 | *Radiological computer-aided triage and notification software* (21 CFR 892.2080) | Phân luồng (triage): phát hiện nghi tắc mạch máu lớn trên CT não và báo cho bác sĩ chuyên khoa. Mở đường cho nhóm phần mềm **CADt**: các thiết bị sau chỉ cần đi đường 510(k) |
| **IDx-DR** (nay là LumineticsCore) | DEN180001 | 11/04/2018 | *Retinal diagnostic software device* (21 CFR 886.1100), hạng II | Thiết bị chẩn đoán **tự chủ** đầu tiên: phát hiện DR nặng hơn mức nhẹ mà không cần bác sĩ đọc lại. Bằng chứng: thử nghiệm pivotal tiến cứu (Abràmoff 2018). Liên quan trực tiếp hướng D1 |

Một sản phẩm từ Việt Nam cũng đi theo nhánh này: **VinDr-Mammo** (510(k) K233108, 23/05/2024) dùng chính quy định 21 CFR 892.2080 do De Novo của Viz.ai tạo ra. Xem [`09-vindr-du-lieu-viet-nam.md`](09-vindr-du-lieu-viet-nam.md), mục 9.4. Sản phẩm DrAid tràn khí màng phổi của VinBrain (K221241, 2022) cũng dùng quy định này; xem [`10-vinbrain-draid.md`](10-vinbrain-draid.md).

Tên tiếng Anh của các nhóm chức năng thường gặp: **CADe** (*detection*, đánh dấu vùng nghi ngờ), **CADx** (*diagnosis*, đưa ra đánh giá chẩn đoán), **CADt** (*triage*, ưu tiên ca đọc). Mỗi nhóm có yêu cầu bằng chứng khác nhau.

## 8.3. Danh sách thiết bị AI-enabled của FDA

- FDA công khai danh sách *Artificial Intelligence-Enabled Medical Devices*, có file tải về để phân tích (tên thiết bị, hãng, ngày quyết định, chuyên khoa, con đường cấp phép).
- **Số liệu (tra 25/12/2026):** trang FDA ghi **hơn 1.600 thiết bị** (cập nhật đến khoảng tháng 9/2026). Một phân tích thứ cấp từ file tải về đếm được 1.709 thiết bị, chưa đối chiếu được với FDA. Theo Radiology Business, tính đến 30/3/2026 có 1.163/1.524 thiết bị (khoảng **76%**) thuộc chẩn đoán hình ảnh.
- **Generative AI / LLM:** theo các báo cáo tra được, đến tháng 9/2026 FDA chưa cấp phép thiết bị nào dựa trên generative AI hay LLM. Thông tin này đến từ nguồn thứ cấp, cần kiểm lại trên danh sách FDA. Ủy ban tư vấn Sức khỏe số (*Digital Health Advisory Committee*) đã họp về generative AI tháng 11/2024 và về thiết bị sức khỏe tâm thần dùng generative AI tháng 11/2025.
- FDA ghi rõ danh sách **không đầy đủ**. Khi trích số liệu, ghi "theo danh sách FDA, tra ngày …".

**Bài tập nhỏ (tùy chọn):** tải file của FDA, lọc các thiết bị nhãn khoa (Ophthalmic), xem bao nhiêu thiết bị dùng ảnh fundus và đi đường nào. Đây có thể là một đoạn trong *Introduction* của paper D1.

## 8.4. Các văn bản FDA về AI nên biết

| Năm | Văn bản | Trạng thái | Nội dung chính |
|---|---|---|---|
| 2019 | *Proposed Regulatory Framework for Modifications to AI/ML-Based SaMD* (discussion paper) | Thảo luận | Lần đầu đề xuất cách quản lý mô hình **thay đổi sau khi cấp phép** |
| 2021 | *AI/ML-Based SaMD Action Plan* | Kế hoạch | 5 hướng hành động, trong đó có PCCP và GMLP |
| 2021 | *Good Machine Learning Practice* (GMLP), 10 nguyên tắc, cùng Health Canada và MHRA (Anh) | Nguyên tắc | Ví dụ: dữ liệu đại diện cho quần thể dự định dùng; tập train và test độc lập; đánh giá trong điều kiện lâm sàng liên quan; theo dõi sau triển khai |
| 2022 | Luật FDORA, mục 3308 | Luật | Cho FDA thẩm quyền chấp thuận **PCCP** |
| 2023 | *PCCP for ML-Enabled Medical Devices: Guiding Principles* (cùng Health Canada, MHRA) | Nguyên tắc | 5 nguyên tắc cho kế hoạch thay đổi |
| 2024 (06) | *Transparency for ML-Enabled Medical Devices: Guiding Principles* | Nguyên tắc | Thông tin cần công bố cho người dùng: mục đích, dữ liệu, hiệu năng, hạn chế |
| 2024 (12) | *Marketing Submission Recommendations for a PCCP for AI-Enabled Device Software Functions* | **Hướng dẫn chính thức** (final) | Cho phép mô tả **trước** những thay đổi sẽ làm với mô hình (train lại, thêm dữ liệu), kèm quy trình kiểm định, để không phải nộp hồ sơ mới mỗi lần thay đổi. Áp dụng cho mọi thiết bị AI, không chỉ ML |
| 2025 (01) | *AI-Enabled Device Software Functions: Lifecycle Management and Marketing Submission Recommendations* | **Dự thảo** (draft); chưa xác nhận được bản chính thức | Hồ sơ cần có gì: mô tả dữ liệu, kiểm định theo nhóm con, quản lý bias, giám sát sau lưu hành, thông tin minh bạch |
| 2026 (01) | *Clinical Decision Support Software* (bản sửa) | Hướng dẫn chính thức | Xem mục 8.1 |

**Liên hệ với đồ án.** Nhiều yêu cầu của FDA trùng với nguyên tắc của môn học:

| Yêu cầu FDA (GMLP, dự thảo 2025) | Trong đồ án |
|---|---|
| Dữ liệu đại diện cho quần thể sử dụng | Data card; phân tích nhóm con (D4) |
| Tập train và test độc lập | Chia theo bệnh nhân; test ngoài ([`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md)) |
| Hiệu năng theo nhóm con, quản lý bias | Metric theo camera, tuổi, giới, kèm CI |
| Minh bạch về hạn chế | Mục *Limitations*; checklist CLAIM 2024 |
| Giám sát drift sau triển khai | Bàn trong *Discussion* |

## 8.5. Phản biện: được FDA cấp phép có nghĩa là đã chứng minh hiệu quả?

Các nghiên cứu độc lập cho thấy **không hẳn**:

| Nghiên cứu | Phát hiện chính |
|---|---|
| Wu et al. (2021, *Nature Medicine*) | Trong 130 thiết bị AI được duyệt, gần như tất cả chỉ có đánh giá hồi cứu; nhiều thiết bị không báo cáo đánh giá ở nhiều cơ sở |
| Muehlematter et al. (2023, *Lancet Digital Health*) | Phân tích **mạng predicate** của 510(k): nhiều thiết bị AI được cấp phép dựa trên predicate **không dùng AI**, hoặc qua chuỗi predicate dài. "Tương đương đáng kể" vì thế có thể không phản ánh đúng rủi ro của AI |
| Chouffani El Fassi et al. (2024, *Nature Medicine*) | Trong 521 thiết bị, **226 (43%) không có dữ liệu kiểm định lâm sàng được công bố**; chỉ 22 có RCT |
| Lee et al. (2025, *JAMA Health Forum*) | Trong 950 thiết bị AI, 60 thiết bị liên quan đến 182 lần thu hồi (recall); **43,4%** số lần thu hồi xảy ra trong năm đầu sau khi cấp phép. Nguyên nhân phổ biến nhất là lỗi chẩn đoán hoặc đo lường. Thiết bị không có kiểm định lâm sàng bị thu hồi nhiều hơn |
| Fenton et al. (2007, *NEJM*) | Bài học lịch sử: CAD mammography được FDA phê duyệt và dùng rộng, nhưng không cải thiện độ chính xác (xem [`06-5w-ml-trong-y-te.md`](06-5w-ml-trong-y-te.md)) |

**Câu hỏi dùng khi thuyết trình phản biện:** nếu paper nói "hệ thống đã được FDA cấp phép", hãy hỏi tiếp: đi đường nào (510(k), De Novo hay PMA)? Bằng chứng là hồi cứu hay tiến cứu? Kiểm định ở bao nhiêu cơ sở? Có phân tích nhóm con không?

## 8.6. So sánh nhanh với EU và Việt Nam

| | Mỹ (FDA) | EU | Việt Nam |
|---|---|---|---|
| Văn bản chính | FD&C Act; hướng dẫn của FDA | MDR/IVDR và AI Act (2024/1689) | Nghị định 98/2021/NĐ-CP về quản lý trang thiết bị y tế |
| Phân hạng | I, II, III | I, IIa, IIb, III (MDR); AI trong thiết bị y tế thuộc nhóm "rủi ro cao" theo AI Act | A, B, C, D |
| Ghi chú | Có danh sách AI công khai | Hạn áp dụng AI Act cho thiết bị y tế: xem [`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md) | Note này chưa kiểm chi tiết các quy định riêng cho phần mềm AI |

## 8.7. Liên kết trong repo

- Tổng quan và khung pháp lý: [`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md).
- 5W1H, mục *Who* (cơ quan quản lý, GMLP): [`06-5w-ml-trong-y-te.md`](06-5w-ml-trong-y-te.md).
- Thách thức triển khai, bằng chứng lâm sàng: [`04-thach-thuc-trien-khai.md`](04-thach-thuc-trien-khai.md).
- Hướng dẫn báo cáo CLAIM 2024, TRIPOD+AI: [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục H.

## 8.8. Tài liệu bổ sung

**Bài báo (DOI đã kiểm qua Crossref).**

| Tài liệu | Link |
|---|---|
| Wu E. et al., "How medical AI devices are evaluated: limitations and recommendations from an analysis of FDA approvals," *Nature Medicine* 27:582–584 (2021) | <https://doi.org/10.1038/s41591-021-01312-x> |
| Muehlematter U.J. et al., "Approval of artificial intelligence and machine learning-based medical devices in the USA and Europe (2015–20)," *Lancet Digital Health* 3:e195–e203 (2021) | <https://doi.org/10.1016/S2589-7500(20)30292-2> |
| Muehlematter U.J. et al., "FDA-cleared artificial intelligence and machine learning-based medical devices and their 510(k) predicate networks," *Lancet Digital Health* 5(9):e618–e626 (2023) | <https://doi.org/10.1016/S2589-7500(23)00126-7> |
| Chouffani El Fassi S. et al., "Not all AI health tools with regulatory authorization are clinically validated," *Nature Medicine* 30(10):2718–2720 (2024) | <https://doi.org/10.1038/s41591-024-03203-3> |
| Lee B. et al., "Early Recalls and Clinical Validation Gaps in Artificial Intelligence–Enabled Medical Devices," *JAMA Health Forum* 6(8):e253172 (2025) | <https://doi.org/10.1001/jamahealthforum.2025.3172> |
| Abràmoff M.D. et al., pivotal trial IDx-DR, *npj Digital Medicine* 1:39 (2018) | <https://doi.org/10.1038/s41746-018-0040-6> |

**Trang và văn bản của FDA (đã mở được ngày 25/12/2026).**

| Nguồn | Link |
|---|---|
| Danh sách AI-Enabled Medical Devices | <https://www.fda.gov/medical-devices/artificial-intelligence-enabled-medical-devices/list-artificial-intelligence-enabled-medical-devices> |
| Trang tổng quan AI-Enabled Medical Devices | <https://www.fda.gov/medical-devices/digital-health-center-excellence/artificial-intelligence-enabled-medical-devices> |
| Digital Health Center of Excellence | <https://www.fda.gov/medical-devices/digital-health-center-excellence> |
| Hướng dẫn chính thức về PCCP cho thiết bị AI (12/2024) | <https://www.fda.gov/regulatory-information/search-fda-guidance-documents/marketing-submission-recommendations-predetermined-change-control-plan-artificial> |
| Dự thảo về quản lý vòng đời thiết bị AI (01/2025) | <https://www.fda.gov/regulatory-information/search-fda-guidance-documents/artificial-intelligence-enabled-device-software-functions-lifecycle-management-and-marketing> |
| Hướng dẫn Clinical Decision Support Software (bản sửa 01/2026) | <https://www.fda.gov/regulatory-information/search-fda-guidance-documents/clinical-decision-support-software> |
| Good Machine Learning Practice: 10 nguyên tắc (2021) | <https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles> |
| Nguyên tắc PCCP cho thiết bị ML (2023) | <https://www.fda.gov/medical-devices/software-medical-device-samd/predetermined-change-control-plans-machine-learning-enabled-medical-devices-guiding-principles> |
| Nguyên tắc minh bạch cho thiết bị ML (2024) | <https://www.fda.gov/medical-devices/software-medical-device-samd/transparency-machine-learning-enabled-medical-devices-guiding-principles> |
| 510(k): giới thiệu | <https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-notification-510k> |
| De Novo: giới thiệu | <https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/de-novo-classification-request> |
| PMA: giới thiệu | <https://www.fda.gov/medical-devices/premarket-submissions-selecting-and-preparing-correct-submission/premarket-approval-pma> |
| Breakthrough Devices Program | <https://www.fda.gov/medical-devices/how-study-and-market-your-device/breakthrough-devices-program> |
| Cơ sở dữ liệu 510(k) / De Novo (tra theo số hồ sơ) | <https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm>, <https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/denovo.cfm> |
| Quyết định De Novo IDx-DR (DEN180001) | <https://www.accessdata.fda.gov/cdrh_docs/pdf18/DEN180001.pdf> |
| Tóm tắt quyết định De Novo Viz.ai ContaCT (DEN170073) | <https://www.accessdata.fda.gov/cdrh_docs/reviews/DEN170073.pdf> |

**Nguồn thứ cấp đã dùng cho số liệu** (nên đối chiếu với nguồn gốc): Radiology Business về tỷ lệ thiết bị radiology; các tóm tắt của Covington, DLA Piper, Cooley về bản CDS 2026; Ropes & Gray, King & Spalding về PCCP final.

## 8.9. Câu hỏi mở

1. Vì sao một mô hình phân tích ảnh fundus không thể được coi là "CDS không phải thiết bị", trong khi một công cụ gợi ý dựa trên xét nghiệm có thể?
2. Viz.ai ContaCT đi đường De Novo, còn các sản phẩm triage sau đó đi đường 510(k). Điều này có lợi và có rủi ro gì (gợi ý: Muehlematter 2023)?
3. Nếu mô hình D1 được train lại mỗi quý với dữ liệu mới, PCCP cần mô tả những gì: loại thay đổi, quy trình kiểm định, ngưỡng chấp nhận?
4. Chọn một thiết bị fundus trong danh sách FDA. Tìm bản tóm tắt 510(k) hoặc De Novo và kiểm tra: dữ liệu kiểm định có bao nhiêu cơ sở, có phân tích nhóm con không?
