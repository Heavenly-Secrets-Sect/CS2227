# 10. VinBrain và DrAid

**VinBrain** là công ty AI y tế do **Vingroup** thành lập năm 2019. Sản phẩm chính là nền tảng **DrAid™**, một "trợ lý" cho bác sĩ chẩn đoán hình ảnh (X-quang ngực, CT gan, sàng lọc lao). Tháng 12/2024, **NVIDIA mua lại VinBrain**.

Cần phân biệt VinBrain với **VinBigData** (tác giả của bộ dữ liệu VinDr và sản phẩm VinDr-Mammo, xem [`09-vindr-du-lieu-viet-nam.md`](09-vindr-du-lieu-viet-nam.md)). Cả hai cùng thuộc hệ sinh thái Vingroup nhưng là hai đơn vị khác nhau, với sản phẩm khác nhau.

Ngày tra: **25/12/2026**.

- Hồ sơ FDA: tra bằng openFDA API và đọc trực tiếp bản tóm tắt 510(k) (PDF trên accessdata.fda.gov). Đây là nguồn có độ tin cậy cao nhất trong note.
- Thông tin doanh nghiệp (số bệnh viện, thương vụ NVIDIA, đối tác): từ báo chí và thông cáo của công ty. Note đánh dấu **(công ty công bố)** ở những chỗ chưa có nguồn độc lập.

---

## 10.1. Tóm tắt về công ty

| Mục | Thông tin | Nguồn |
|---|---|---|
| Thành lập | 2019, thuộc Vingroup | Thông cáo của VinBrain năm 2024 ("sau 5 năm thành lập") |
| Người đứng đầu | Steven Quoc Hung Truong (Trương Quốc Hùng), CEO. Tên này xuất hiện trong thư FDA của hồ sơ K241543 | FDA K241543 |
| Sản phẩm | Nền tảng **DrAid™**: X-quang ngực, CT gan, sàng lọc lao, và các module khác | vinbrain.net; Microsoft Việt Nam (2023) |
| Quy mô triển khai | 84 bệnh viện trong nước (04/2021) → hơn 100 bệnh viện (đầu 2023, theo blog NVIDIA) → **hơn 182 bệnh viện** ở Việt Nam, Mỹ, Ấn Độ, Úc, Myanmar, New Zealand (2024) | **(công ty công bố)**; báo chí |
| Đối tác | Microsoft (hợp tác AI y tế, 2023); Global Fund (sàng lọc lao bằng AI); Nutex Health (bệnh viện ở Mỹ) | Thông cáo, báo chí |
| Sở hữu | Cuối tháng 6/2024, Vingroup sở hữu **49,74%** cổ phần (theo báo cáo tài chính của Vingroup, VietnamNews dẫn lại) | VietnamNews |
| Thương vụ NVIDIA | NVIDIA mua VinBrain, CEO Jensen Huang công bố ngày **06/12/2024**. Giá trị **không công bố**. Cùng thời điểm, NVIDIA ký thỏa thuận với Bộ Kế hoạch và Đầu tư về trung tâm R&D và trung tâm dữ liệu AI tại Việt Nam | VnExpress, VietnamNews, Medtech Insight |
| Tình trạng hiện nay | Website VinBrain ghi công ty đã được mua lại và **không còn là pháp nhân độc lập**. Note này chưa xác nhận sản phẩm DrAid còn được phân phối như trước hay không | VnExpress dẫn website VinBrain |

---

## 10.2. Hai sản phẩm DrAid được FDA cấp phép

Tra openFDA với tên đơn vị nộp là "VinBrain" (25/12/2026) ra đúng **2 hồ sơ 510(k)**:

| | **DrAid™ for Radiology v1** | **DrAid™ for Liver Segmentation** |
|---|---|---|
| Số 510(k) | **K221241** | **K241543** |
| Nhận hồ sơ → quyết định | 29/04/2022 → **01/09/2022** | 31/05/2024 → **06/12/2024** |
| Loại hồ sơ | Traditional 510(k), *Substantially Equivalent* | Traditional 510(k), *Substantially Equivalent* |
| Quy định / mã sản phẩm | 21 CFR **892.2080** / QFM (phân luồng ca, CADt) | 21 CFR **892.2050** / QIH (phần mềm xử lý ảnh y khoa) |
| Chức năng | **Phân luồng** X-quang ngực thẳng người lớn nghi **tràn khí màng phổi** và báo cho bác sĩ. Không dùng để chẩn đoán độc lập và không dùng để loại trừ tràn khí màng phổi | **Phân đoạn gan** trên CT có thuốc cản quang và đo thể tích gan; bác sĩ có thể chỉnh sửa vùng phân đoạn |
| Thiết bị tiền lệ (predicate) | HealthPNX của Zebra Medical Vision (K190362) | IQQA-Liver Multimodality Software của EDDA Technology (K131498) |
| Dữ liệu kiểm định | 850 ca X-quang ngực: 354 dương tính, 496 âm tính | 450 CT có cản quang của **150 bệnh nhân** ở các cơ sở y tế Mỹ; nhãn chuẩn do 3 bác sĩ chẩn đoán hình ảnh có chứng chỉ Mỹ gán |
| Kết quả | AUC 96,10% [94,73; 97,30]; sensitivity 94,61% [92,16; 96,76]; specificity 97,58% [96,36; 98,65] | Dice trung bình 0,9649 [0,9631; 0,9667]; HD95 1,71 [1,56; 1,85]; sai số thể tích 2,73% [2,43; 3,02] |
| Kiểm tra theo máy chụp | Không nêu trong phần tóm tắt | Siemens (450 ca, Mỹ), GE (30, Mỹ), Philips (30, Mỹ), Toshiba (30, **Việt Nam**); Dice 0,965–0,979 |
| Nhóm con | Không nêu trong phần tóm tắt | Có nhắc phân tích theo loại bất thường, tuổi, giới, pha chụp, dân tộc; chi tiết "trong nhãn sản phẩm", không có trong bản tóm tắt |

Ghi chú về con số: một số bài viết thứ cấp nói K221241 kiểm định trên 565 ảnh. **Bản tóm tắt 510(k) gốc ghi 850 ca** (354 + 496). Note này dùng số trong bản gốc.

### Đọc hai hồ sơ theo kiến thức của buổi 1

1. **Phân luồng, không phải chẩn đoán.** K221241 cùng nhóm CADt với VinDr-Mammo và Viz.ai ContaCT (21 CFR 892.2080). Bác sĩ vẫn đọc mọi ca; phần mềm chỉ đẩy ca nghi ngờ lên đầu danh sách. Đây là mức rủi ro thấp hơn nhiều so với thiết bị tự chủ như IDx-DR ([`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md)).
2. **Chuỗi predicate.** DrAid tràn khí màng phổi dựa trên HealthPNX (2019), sản phẩm này lại thuộc phân loại do Viz.ai tạo ra năm 2018. Phần mềm phân đoạn gan dựa trên một predicate từ năm 2013 mà, theo bản tóm tắt, chỉ hỗ trợ **phân đoạn thủ công**. Đây có thể là một ví dụ của hiện tượng Muehlematter et al. (2023) mô tả, khi thiết bị AI được cấp phép dựa trên thiết bị không dùng AI. Note này chưa kiểm tra IQQA-Liver có thành phần AI hay không.
3. **Tỷ lệ dương tính trong tập kiểm định không giống thực tế.** Tập K221241 có 354/850 ≈ **42% dương tính**. Tỷ lệ tràn khí màng phổi trong dòng ca thực tế thấp hơn nhiều, nên AUC, sensitivity và specificity có thể giữ nguyên, nhưng **PPV ngoài thực tế sẽ thấp hơn** những gì tập kiểm định gợi ý. Đây là điểm cần hỏi khi đọc mọi bài báo dùng tập test được làm giàu (enriched).
4. **Đơn vị thống kê.** K241543 có 450 lần chụp CT nhưng chỉ có 150 bệnh nhân, tức khoảng 3 lần chụp mỗi người (bản tóm tắt nhắc "pha chụp", có thể là nhiều pha của cùng một lần khám). Nếu tính khoảng tin cậy trên 450 lần chụp như các quan sát độc lập, CI sẽ **hẹp hơn thực tế**. Đây là cùng nguyên tắc với chia theo bệnh nhân ở buổi 3: bootstrap nên lấy mẫu theo bệnh nhân ([`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md)).
5. **Kiểm định ngoài theo máy chụp có nhưng nhỏ.** Ba hãng máy ngoài Siemens chỉ có 30 ca mỗi hãng. Dice còn cao hơn cả bộ chính, nhưng với 30 ca thì khó kết luận về khả năng khái quát hóa.
6. **Dữ liệu Mỹ cho thị trường Mỹ.** K241543 kiểm định chủ yếu trên bệnh nhân Mỹ, chỉ có 30 ca Toshiba từ Việt Nam. Điều này phù hợp với nguyên tắc GMLP: dữ liệu kiểm định phải đại diện cho quần thể dự định sử dụng.

---

## 10.3. So sánh ba sản phẩm AI y tế Việt Nam đã được FDA cấp phép

Tra openFDA với "VinBrain" và "VinBigData" ngày 25/12/2026. Có thể còn sản phẩm của đơn vị Việt Nam khác chưa được tra.

| | DrAid for Radiology v1 | DrAid for Liver Segmentation | VinDr-Mammo |
|---|---|---|---|
| Đơn vị | VinBrain | VinBrain | VinBigData |
| 510(k) | K221241 (09/2022) | K241543 (12/2024) | K233108 (05/2024) |
| Modality | X-quang ngực | CT bụng có cản quang | Chụp X-quang tuyến vú 2D (FFDM) |
| Loại chức năng | Phân luồng (CADt) | Phân đoạn, đo thể tích | Phân luồng (CADt) |
| Quy định | 892.2080 | 892.2050 | 892.2080 |
| Predicate | Zebra HealthPNX (K190362) | EDDA IQQA-Liver (K131498) | CogNet QmTRIAGE (K220080) |
| Bài toán trong môn học | Phân loại (buổi 3, 4) | **Phân đoạn** (buổi 5) | Phân loại, nhóm con theo mật độ vú (buổi 12) |

Phân tích chi tiết hồ sơ VinDr-Mammo nằm ở [`09-vindr-du-lieu-viet-nam.md`](09-vindr-du-lieu-viet-nam.md), mục 9.4.

---

## 10.4. Bài học cho nhóm

- **Từ nghiên cứu đến sản phẩm.** Cả VinBrain và VinBigData đều đi con đường: dữ liệu trong nước → mô hình → triển khai tại bệnh viện Việt Nam → kiểm định thêm trên dữ liệu Mỹ → 510(k). Phần *Discussion* của paper có thể dùng các ví dụ này để nói về khoảng cách giữa kết quả nghiên cứu và yêu cầu cấp phép.
- **Bản tóm tắt 510(k) là tài liệu đọc tốt.** Bản tóm tắt ngắn (5–15 trang), có đủ intended use, predicate, tập kiểm định, metric kèm CI, và đôi khi có nhóm con. Đọc 2–3 bản để học cách FDA yêu cầu trình bày bằng chứng.
- **Cách đặt câu hỏi phản biện**, áp dụng được cho mọi hồ sơ hay paper:
  - tỷ lệ dương tính của tập kiểm định có giống thực tế không;
  - đơn vị thống kê là bệnh nhân hay lần chụp;
  - kiểm định ngoài có đủ lớn không;
  - nhóm con có được báo cáo trong tài liệu công khai không.
- **Số liệu do công ty công bố** (số bệnh viện, AUC trong thông cáo) không thay thế được bằng chứng độc lập. Khi trích, ghi rõ nguồn.

---

## 10.5. Tài liệu bổ sung

**Hồ sơ FDA (nguồn gốc).**

| Nguồn | Link |
|---|---|
| FDA 510(k) K221241 (DrAid for Radiology v1) | <https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K221241> |
| Bản tóm tắt K221241 (PDF) | <https://www.accessdata.fda.gov/cdrh_docs/pdf22/K221241.pdf> |
| FDA 510(k) K241543 (DrAid for Liver Segmentation) | <https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfpmn/pmn.cfm?ID=K241543> |
| Bản tóm tắt K241543 (PDF) | <https://www.accessdata.fda.gov/cdrh_docs/pdf24/K241543.pdf> |
| openFDA, tra hồ sơ 510(k) theo đơn vị nộp | <https://api.fda.gov/device/510k.json?search=applicant:vinbrain> |

**Báo chí và thông cáo** (nguồn thứ cấp, cần đối chiếu).

| Nguồn | Nội dung | Link |
|---|---|---|
| VnExpress International (12/2024) | NVIDIA mua VinBrain | <https://e.vnexpress.net/news/tech/nvidia-buys-vingroup-s-ai-subsidiary-4824650.html> |
| VietnamNews (12/2024) | Thương vụ; tỷ lệ sở hữu của Vingroup; 182 bệnh viện | <https://vietnamnews.vn/economy/1688629/nvidia-acquires-vingroup-s-ai-healthcare-solution-company.html> |
| Medtech Insight (12/2024) | Thương vụ, giá trị không công bố | <https://insights.citeline.com/medtech-insight/digital-technologies/ai/nvidia-acquires-vingroups-vinbrain-ai-firm-DN6HDYDLNNEATBJLDSGZDIVMME> |
| Blog NVIDIA (02/2023) | DrAid triển khai tại hơn 100 bệnh viện (trang trả về lỗi 403 khi kiểm, không đọc được trực tiếp) | <https://blogs.nvidia.com/blog/2023/02/07/vietnam-vinbrain-deploys-healthcare-ai> |
| Microsoft Việt Nam (12/2023) | DrAid như một "copilot" cho bác sĩ | <https://news.microsoft.com/vi-vn/2023/12/22/draid-an-ai-powered-copilot-for-medical-professionals/> |
| VinBrain | Website công ty; thông cáo về FDA và số bệnh viện | <https://vinbrain.net> |

**Bài báo liên quan** (đã có ở note 8): Muehlematter et al. (2023), mạng predicate của 510(k); Lee et al. (2025), thu hồi thiết bị AI.

## 10.6. Câu hỏi mở

1. Tập kiểm định của K221241 có 42% ca dương tính. Giả sử tỷ lệ tràn khí màng phổi trong dòng ca thực tế là 2%, với sensitivity 94,6% và specificity 97,6%, hãy tính PPV. Kết quả nói gì về số cảnh báo sai mà bác sĩ sẽ nhận?
2. K241543 báo CI của Dice trên 450 lần chụp từ 150 bệnh nhân. Hãy thiết kế lại cách tính CI cho đúng đơn vị bệnh nhân.
3. Predicate của DrAid for Liver Segmentation là phần mềm phân đoạn thủ công. "Tương đương đáng kể" ở đây được lập luận dựa trên điểm gì? Điểm đó có đủ không?
4. Sau khi NVIDIA mua lại, điều gì xảy ra với trách nhiệm pháp lý và việc giám sát sau lưu hành của các thiết bị đã được cấp phép? Gợi ý: tìm quy định của FDA về chuyển nhượng 510(k).
