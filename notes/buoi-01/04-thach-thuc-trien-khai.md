# 4. Thách thức của AI trong y tế

Danh sách thách thức dạng gạch đầu dòng có ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.1. Note này sắp các thách thức thành **12 nhóm**, gắn **mỗi nhóm với nghiên cứu cụ thể** và **biện pháp trong đồ án**, để dùng khi thuyết trình A2 hoặc viết phần *Introduction*, *Discussion* và *Limitations*.

Ngày tra: **25/12/2026**. DOI kiểm qua Crossref, arXiv kiểm qua arXiv API.

---

## 4.0. Bản đồ thách thức

| # | Nhóm | Vấn đề cốt lõi | Ví dụ kinh điển | Biện pháp chính | Buổi / note |
|---|---|---|---|---|---|
| 1 | **Dữ liệu và nhãn** | Ít dữ liệu, nhãn tốn kém, nhiễu, bất đồng giữa bác sĩ, mất cân bằng | Gulshan 2016 cần 54 bác sĩ; nhãn CheXpert trích tự động | Nhãn đồng thuận, nhiều người chấm, SSL/foundation model, data card | 2, 3, 11; note 2, 13 |
| 2 | **Khái quát hóa** (generalization) | Hiệu năng giảm khi đổi bệnh viện, máy chụp, quần thể, thời gian | Zech 2018; Wong 2021 (sepsis) | Test ngoài, đa trung tâm, domain adaptation | 10; note 17 |
| 3 | **Học lối tắt** (shortcut) và phân tầng ẩn | Mô hình học tín hiệu giả tương quan với nhãn | DeGrave 2021; Oakden-Rayner 2020 | Phân tích nhóm con, che vùng ảnh, kiểm tra metadata | 12; note 16 |
| 4 | **Thiên lệch và công bằng** | Hiệu năng không đều giữa các nhóm bệnh nhân | Obermeyer 2019; Seyyed-Kalantari 2021 | Metric theo nhóm con kèm CI, chọn tiêu chí fairness | 12; D4 |
| 5 | **Quyền riêng tư** | Dữ liệu nhạy cảm, khó chia sẻ, có thể bị nhận diện lại | Gymrek 2013; Schwarz 2019 (MRI → khuôn mặt) | Ẩn danh, DUA, federated learning | 12; note 15 |
| 6 | **Quy định và trách nhiệm** | Phần mềm là thiết bị y tế; ai chịu trách nhiệm khi sai | FDA, EU AI Act, luật Việt Nam | Thiết kế theo GMLP, ghi rõ mục đích sử dụng | Note 8 |
| 7 | **Giải thích và niềm tin** | Mô hình hộp đen; saliency có thể gây hiểu nhầm | Adebayo 2018; Ghassemi 2021 | Sanity check, đánh giá saliency, ưu tiên kiểm định | 12 |
| 8 | **Bằng chứng, đánh giá, tái lập** | Nghiên cứu hồi cứu, ít RCT, khó tái lập, rò rỉ | Nagendran 2020; Kapoor 2023 | Chia theo bệnh nhân, CLAIM, STARD, nhiều seed | 3, 12; note 17, 18 |
| 9 | **Quy trình làm việc và tương tác người–máy** | Mô hình tốt chưa chắc dùng được; automation bias | Beede 2020; Dratsch 2023 | Thiết kế theo quy trình thật, đánh giá cùng bác sĩ | Note 10, 18 |
| 10 | **Giám sát sau triển khai** | Hiệu năng trôi theo thời gian; lỗi im lặng | Pianykh 2020; Lee 2025 (thu hồi thiết bị) | Kiểm tra đầu vào, theo dõi drift, PCCP | Note 8, 17 |
| 11 | **An toàn và bảo mật** | Tấn công đối kháng, nhiễu nhỏ làm đổi kết quả | Finlayson 2019 | Kiểm tra độ bền, an ninh hệ thống | 12 |
| 12 | **Thách thức riêng của LLM** | Ảo giác, rò rỉ benchmark, khó đánh giá | Hager 2024 | Đánh giá trên ca thật, có người kiểm | Note 13 |

---

## 4.1. Dữ liệu và nhãn

**Vấn đề.**

| Vấn đề | Giải thích | Ví dụ |
|---|---|---|
| **Ít dữ liệu** | Dataset y khoa thường chỉ vài trăm đến vài nghìn bệnh nhân; bệnh hiếm còn ít hơn | Radiomics thường có số đặc trưng lớn hơn số bệnh nhân (p ≫ n) |
| **Nhãn tốn kém** | Cần bác sĩ chuyên khoa; phân đoạn 3D mất nhiều giờ mỗi ca | Gulshan 2016: 54 bác sĩ, mỗi ảnh 3–7 người chấm |
| **Nhãn nhiễu** | Nhãn trích tự động từ báo cáo; mã ICD chọn cho thanh toán | ChestX-ray14, CheXpert (note 12, 16); mã ICD (note 15). Karimi et al. (2020) tổng quan các cách học với nhãn nhiễu |
| **Bất đồng giữa người chấm** | Ranh giới giữa các mức bệnh không rõ; vẽ biên khác nhau | Joskowicz et al. (2019): sai khác đáng kể giữa các bác sĩ khi vẽ đường viền cấu trúc trên CT |
| **Hướng dẫn gán nhãn** | Cùng một ảnh, hướng dẫn khác nhau cho nhãn khác nhau | Rädsch et al. (2023): hướng dẫn gán nhãn có ảnh ví dụ làm tăng rõ chất lượng nhãn |
| **Lỗi nhãn ở tập test** | Ngay cả benchmark nổi tiếng cũng có nhãn sai | Northcutt et al. (2021): lỗi nhãn trong tập test của nhiều benchmark đủ để thay đổi thứ hạng mô hình |
| **Mất cân bằng lớp** | Ca bệnh hiếm hơn nhiều ca bình thường | DR độ 3–4; ung thư trong sàng lọc (note 18) |
| **Chất lượng dữ liệu** | Ảnh không chấm được, thiếu metadata, trùng lặp | Fundus chất lượng kém (note 16); ảnh trùng lặp giữa các dataset công khai (`docs/06`, buổi 3) |

**Biện pháp trong đồ án:**

- Ghi **data card**: nguồn, số bệnh nhân, quy trình gán nhãn, số người chấm, cách phân xử (`docs/02`, buổi 2).
- Ưu tiên test có **nhãn đồng thuận** (VinDr-CXR test, Messidor-2 với nhãn Krause).
- Thí nghiệm **ít nhãn** (1/5/10/100%) với foundation model (hướng D1; `docs/10`, mục 8).
- Báo cáo metric phù hợp với mất cân bằng (note 18).

---

## 4.2. Khái quát hóa và dịch chuyển miền (generalization, dataset shift)

**Các kiểu dịch chuyển** (theo Castro et al. 2020, *Causality matters in medical imaging*):

| Kiểu | Ví dụ |
|---|---|
| **Quần thể** (population) | Bệnh viện tuyến trung ương có nhiều ca nặng hơn phòng khám sàng lọc |
| **Tỷ lệ bệnh** (prevalence) | Tập test làm giàu ca bệnh so với thực tế (note 18) |
| **Thu nhận** (acquisition) | Khác hãng máy, camera fundus, kernel CT, tham số MRI |
| **Gán nhãn** (annotation) | Bệnh viện khác dùng định nghĩa referable DR khác |
| **Biểu hiện bệnh** (manifestation) | Cùng một bệnh nhưng biểu hiện khác nhau giữa các quần thể |
| **Thời gian** | Quy trình, máy móc, quần thể thay đổi qua năm (mục 4.10) |

**Ví dụ:**

- **Zech et al. (2018):** mô hình phát hiện viêm phổi trên CXR khái quát hóa kém khi chuyển sang bệnh viện khác. Mô hình còn nhận ra được ảnh đến từ bệnh viện nào, và tỷ lệ bệnh khác nhau giữa các bệnh viện trở thành tín hiệu giả.
- **Wong et al. (2021):** mô hình dự đoán nhiễm khuẩn huyết (sepsis) độc quyền của Epic, được triển khai rộng ở Mỹ, khi kiểm định ngoài tại Michigan chỉ đạt AUROC khoảng 0,63, thấp hơn nhiều so với số nhà phát triển công bố, và bỏ sót phần lớn ca sepsis. Ví dụ này không phải ảnh, nhưng là bằng chứng rõ nhất về khoảng cách giữa số nội bộ và hiệu năng thực tế.
- **Finlayson et al. (2021, *NEJM*):** liệt kê các nguồn dataset shift mà bác sĩ cần nhận ra: thay đổi máy, thay đổi quy trình, thay đổi quần thể bệnh nhân, thay đổi hành vi do chính AI gây ra.
- **Benchmark:** CAMELYON17 (Bandi et al. 2019) có tiêu bản giải phẫu bệnh từ 5 bệnh viện, được dùng trong WILDS (Koh et al. 2021) để đo dịch chuyển giữa các bệnh viện.

**Biện pháp:** test ngoài chạy một lần (note 17); dữ liệu train đa trung tâm; augmentation mô phỏng khác biệt máy chụp; domain adaptation và domain generalization (buổi 10); foundation model (buổi 11; hướng D1).

---

## 4.3. Học lối tắt (shortcut learning) và phân tầng ẩn

**Shortcut learning:**

- **Geirhos et al. (2020):** định nghĩa chung: mô hình học quy tắc dễ, đúng trên dữ liệu train nhưng không đúng với mục tiêu thật.
- **DeGrave et al. (2021):** nhiều mô hình phát hiện COVID-19 trên CXR dựa vào ký hiệu chữ, vị trí bệnh nhân và đặc điểm của nguồn dữ liệu thay vì tổn thương phổi.
- **Winkler et al. (2019):** vết bút đánh dấu da trước phẫu thuật làm CNN phát hiện melanoma tăng tỷ lệ dương tính giả.
- **Coppock et al. (2024):** bộ phân loại COVID-19 từ âm thanh không tốt hơn bảng hỏi triệu chứng khi đã kiểm soát yếu tố gây nhiễu (note 15).
- **Ong Ly et al. (2024):** đề xuất cách ước lượng mức độ khái quát hóa và phát hiện shortcut **khi chưa có dữ liệu ngoài**.

Phân tích sâu (loại shortcut, 10 cách phát hiện, cách giảm, thí nghiệm cho D1, code): [`19-shortcut-learning.md`](19-shortcut-learning.md).

**Phân tầng ẩn (hidden stratification):**

- **Oakden-Rayner et al. (2020):** một lớp bệnh gồm nhiều nhóm con (ví dụ tràn khí màng phổi đã đặt ống dẫn lưu và chưa đặt). Metric gộp cao, nhưng mô hình sai ở nhóm con quan trọng nhất về lâm sàng. Ở dữ liệu tràn khí màng phổi, mô hình dễ dựa vào ống dẫn lưu, tức là nhận ra ca **đã được điều trị**.

**Shortcut thường gặp theo loại dữ liệu** (chi tiết ở note 16):

| Dữ liệu | Shortcut có thể có |
|---|---|
| X-quang ngực | Tư thế AP/PA, ống dẫn lưu, catheter, ký hiệu L/R, logo bệnh viện |
| Fundus | Hãng camera, kích thước và màu của viền tròn, chất lượng ảnh |
| CT/MRI | Hãng máy, độ dày lát, có hoặc không thuốc cản quang |
| Da liễu | Thước đo, vết bút, loại da |
| Dữ liệu bảng | Số lần làm xét nghiệm (hành vi của bác sĩ; Agniel 2018, note 15) |

**Cách phát hiện:**

1. Đánh giá **theo nhóm con** và theo metadata kỹ thuật (máy, camera, tư thế).
2. Thử **dự đoán metadata** (bệnh viện, máy) từ đặc trưng của mô hình. Dự đoán được dễ dàng là dấu hiệu nguy cơ shortcut.
3. **Che hoặc cắt vùng ảnh** (ablation) để xem dự đoán có đổi không.
4. Saliency **có sanity check** (buổi 12).
5. **Test ngoài**: shortcut thường không chuyển được sang bệnh viện khác.

---

## 4.4. Thiên lệch và công bằng (bias, fairness)

**Nguồn gốc của bias:**

| Nguồn | Ví dụ |
|---|---|
| **Dữ liệu không đại diện** | Larrazabal et al. (2020): dữ liệu train mất cân bằng giới tính làm giảm hiệu năng trên giới bị thiếu đại diện |
| **Nhãn chứa thiên lệch** | Obermeyer et al. (2019): thuật toán quản lý sức khỏe dân số dùng **chi phí y tế** làm biến thay thế cho **nhu cầu y tế**, dẫn đến đánh giá thấp nhu cầu của bệnh nhân da đen |
| **Chẩn đoán thiếu ở nhóm yếu thế** | Seyyed-Kalantari et al. (2021): mô hình CXR chẩn đoán thiếu (underdiagnosis) nhiều hơn ở các nhóm bệnh nhân yếu thế |
| **Thông tin nhạy cảm ẩn trong ảnh** | Gichoya et al. (2022): mô hình dự đoán được chủng tộc tự khai báo từ ảnh y khoa, kể cả khi ảnh bị làm mờ hoặc cắt nhỏ, điều mà con người không làm được. Glocker et al. (2023): mô hình phát hiện bệnh trên CXR mã hóa sẵn đặc điểm như chủng tộc và giới trong biểu diễn |
| **Khác biệt khi triển khai** | Nhóm có ít ảnh chất lượng tốt (camera rẻ, phòng khám xa) có hiệu năng thấp hơn |

**Các tiêu chí fairness thường dùng** (chọn tiêu chí theo mục đích lâm sàng):

| Tiêu chí | Yêu cầu | Ý nghĩa trong y tế |
|---|---|---|
| **Equal opportunity** (Hardt et al. 2016) | **Sensitivity (TPR) bằng nhau** giữa các nhóm | Mọi nhóm có cùng cơ hội được phát hiện bệnh. Phù hợp với sàng lọc |
| **Equalized odds** | TPR **và** FPR bằng nhau | Chặt hơn |
| **Calibration theo nhóm** | Xác suất dự đoán có cùng nghĩa ở mọi nhóm | Quan trọng khi bác sĩ dùng xác suất để ra quyết định |
| Demographic parity | Tỷ lệ dự đoán dương bằng nhau | **Thường không phù hợp** trong y tế, vì tỷ lệ bệnh thật có thể khác nhau giữa các nhóm |

**Không thể đạt mọi tiêu chí cùng lúc:** khi tỷ lệ bệnh khác nhau giữa các nhóm, calibration theo nhóm và cân bằng tỷ lệ lỗi **không thể đồng thời** thỏa mãn, trừ những trường hợp đặc biệt (Kleinberg et al. 2016; Chouldechova 2017). Vì vậy phải **chọn và nói rõ** tiêu chí.

**Biện pháp và benchmark:** Chen et al. (2023) tổng quan về fairness trong y khoa. MEDFAIR (Zong et al. 2023) so sánh nhiều phương pháp giảm bias trên ảnh y khoa và thấy nhiều phương pháp không tốt hơn rõ rệt so với huấn luyện thông thường được tune tốt. Với đồ án: **báo cáo metric theo nhóm con kèm CI** là bước tối thiểu. Code đã chạy ở [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md), mục 7. Đây là trục đánh giá **D4**.

---

## 4.5. Quyền riêng tư (privacy)

**Vấn đề:** dữ liệu y tế là **dữ liệu nhạy cảm**. Khó chia sẻ giữa bệnh viện, và có thể bị **nhận diện lại** dù đã "ẩn danh".

| Rủi ro | Ví dụ |
|---|---|
| Header DICOM, báo cáo, ghi chú chứa thông tin cá nhân (PHI) | Note 15, 16 |
| Chữ "in cháy" trên ảnh | Tên bệnh nhân in trực tiếp trên điểm ảnh siêu âm hoặc X-quang |
| **Tái tạo khuôn mặt từ MRI hoặc CT đầu** | Schwarz et al. (2019, *NEJM*): dựng lại khuôn mặt từ MRI đầu rồi dùng phần mềm nhận diện khuôn mặt, nhận ra đúng 70/84 người tham gia. Vì vậy dữ liệu não công khai thường được xóa mặt (defacing) hoặc loại hộp sọ (BraTS) |
| **Dữ liệu gen** | Gymrek et al. (2013): suy ra danh tính người tham gia từ dữ liệu gen kết hợp cơ sở dữ liệu phả hệ (note 15) |
| Mô hình ghi nhớ dữ liệu train | Mô hình khuếch tán tái tạo được ảnh train (Carlini et al. 2023; note 12) |
| Gửi dữ liệu ra dịch vụ bên ngoài | DUA của PhysioNet cấm gửi dữ liệu vào API LLM bên ngoài (note 15) |

**Khung pháp lý về dữ liệu** (khác với quy định thiết bị y tế ở mục 4.6):

| Nơi | Văn bản | Ghi chú |
|---|---|---|
| Mỹ | **HIPAA**; phương pháp Safe Harbor xóa 18 loại định danh | Trang HHS trả về lỗi 403 khi kiểm tự động |
| EU | **GDPR**, Quy định (EU) 2016/679 | Dữ liệu sức khỏe thuộc nhóm dữ liệu đặc biệt |
| Việt Nam | **Luật Bảo vệ dữ liệu cá nhân số 91/2025/QH15**, thông qua 26/06/2025, **hiệu lực từ 01/01/2026**. Nghị định 356/2025/NĐ-CP (31/12/2025) quy định chi tiết | Dữ liệu sức khỏe thuộc nhóm **dữ liệu cá nhân nhạy cảm**. Theo nguồn thứ cấp; cần đối chiếu văn bản gốc. Chưa xác nhận tình trạng hiệu lực của Nghị định 13/2023/NĐ-CP sau khi có luật mới |

**Biện pháp kỹ thuật:**

- Ẩn danh: header, ảnh, văn bản; xóa mặt cho ảnh đầu.
- **Federated learning** (học liên kết): mô hình đi đến dữ liệu thay vì dữ liệu đi đến mô hình; mỗi bệnh viện train tại chỗ và chỉ chia sẻ trọng số hoặc gradient (Rieke et al. 2020; Kaissis et al. 2020, `docs/05`). Không phải giải pháp hoàn hảo: gradient vẫn có thể rò rỉ thông tin, và dữ liệu giữa các bệnh viện không đồng nhất.
- Differential privacy (thêm nhiễu có kiểm soát khi train), đổi lại hiệu năng có thể giảm.
- Dữ liệu tổng hợp: phải kiểm tra memorization (note 12).

---

## 4.6. Quy định và trách nhiệm (regulation, accountability)

- Phần mềm phân tích ảnh y khoa là **thiết bị y tế**; phải được cấp phép theo mục đích sử dụng (FDA: 510(k), De Novo, PMA; EU: MDR và AI Act; Việt Nam: Nghị định 98/2021/NĐ-CP). Chi tiết ở [`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md).
- **Được cấp phép không đồng nghĩa với đã chứng minh hiệu quả lâm sàng** (Wu 2021; Chouffani El Fassi 2024; Lee 2025; note 8).
- **Trách nhiệm khi sai:** thuộc về bác sĩ, bệnh viện hay nhà sản xuất? Câu trả lời phụ thuộc mức tự chủ của thiết bị (CADt, CADx hay chẩn đoán tự chủ như IDx-DR) và luật từng nước.
- **Đạo đức:** Char et al. (2018, *NEJM*) nêu các vấn đề như thiên lệch, mục tiêu thương mại khác mục tiêu chăm sóc, và quan hệ bác sĩ–bệnh nhân. WHO (2021) đưa ra 6 nguyên tắc đạo đức (note 6).

---

## 4.7. Giải thích và niềm tin (explainability, trust)

- Bác sĩ cần hiểu **vì sao** mô hình kết luận, nhất là khi kết quả trái với nhận định của họ.
- **Saliency map có thể gây hiểu nhầm:** Adebayo et al. (2018) cho thấy một số phương pháp cho bản đồ gần như giống nhau dù trọng số mô hình đã bị xáo trộn ngẫu nhiên. Saporta et al. (2022) so sánh saliency với vùng do bác sĩ vẽ trên CXR và thấy saliency kém hơn bác sĩ khá nhiều (`docs/05`, mục G).
- **Ghassemi et al. (2021):** cho rằng các phương pháp giải thích hiện nay **không đủ tin cậy** để làm cơ sở tin tưởng cho từng ca. Nên dựa vào **kiểm định nghiêm ngặt** (test ngoài, RCT) hơn là dựa vào lời giải thích.
- **Với đồ án:** dùng Grad-CAM để **tìm shortcut** (mục 4.3) hơn là để "chứng minh" mô hình đúng; luôn kèm sanity check (buổi 12).

---

## 4.8. Bằng chứng, đánh giá và tái lập

- **Liu et al. (2019):** tổng quan hệ thống so sánh deep learning với bác sĩ; số nghiên cứu có so sánh trên cùng mẫu và có kiểm định ngoài rất ít.
- **Nagendran et al. (2020, *BMJ*):** rất ít RCT; phần lớn nghiên cứu là hồi cứu, nguy cơ sai lệch cao, nhưng kết luận thường khẳng định AI ngang hoặc hơn bác sĩ.
- **Han et al. (2024):** số RCT đánh giá AI trong thực hành lâm sàng tăng, nhưng còn nhiều hạn chế về thiết kế và báo cáo.
- **Rò rỉ dữ liệu và khủng hoảng tái lập:** Kapoor & Narayanan (2023) tổng hợp 8 kiểu rò rỉ đã ảnh hưởng tới hàng trăm paper ML ở nhiều ngành (note 17).
- **Metric và cách báo cáo:** chọn sai metric, chọn ngưỡng trên test, trung bình Dice sai cách (note 18).
- **CLAIM 2024 áp dụng cho đồ án** (ánh xạ 44 mục, mục cần thiết kế từ đầu): [`20-claim-2024.md`](20-claim-2024.md).
- **Hướng dẫn báo cáo theo giai đoạn:** DECIDE-AI (đánh giá lâm sàng sớm), SPIRIT-AI (đề cương thử nghiệm), CONSORT-AI (báo cáo thử nghiệm); cùng CLAIM 2024, TRIPOD+AI, STARD 2015 trong [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục H và J.

---

## 4.9. Quy trình làm việc và tương tác người–máy

- **Beede et al. (2020):** triển khai hệ thống phát hiện DR của Google ở phòng khám tại Thái Lan. Mô hình tốt trên dữ liệu nghiên cứu, nhưng thực tế gặp vấn đề: ánh sáng phòng chụp, ảnh bị từ chối vì chất lượng thấp, đường truyền mạng chậm, và quy trình chuyển tuyến làm bệnh nhân phải đi lại. Đây là ví dụ tốt nhất cho câu "mô hình tốt chưa phải sản phẩm tốt", và liên quan trực tiếp hướng D1.
- **Kelly et al. (2019):** khung tổng quát về các rào cản: đánh giá, quy định, khả năng giải thích, tích hợp.
- **Automation bias** (thiên lệch tin vào máy): Dratsch et al. (2023, *Radiology*) cho thấy khi AI đưa ra phân loại BI-RADS **sai**, độ chính xác của bác sĩ đọc phim tuyến vú giảm rõ, nhất là ở người ít kinh nghiệm.
- **Mệt mỏi vì cảnh báo** (alert fatigue): khi tỷ lệ bệnh thấp, PPV thấp nên phần lớn cảnh báo là nhầm (note 18). Bác sĩ dần bỏ qua cảnh báo, kể cả cảnh báo đúng.
- **Tích hợp hệ thống:** PACS, HIS, worklist, độ trễ (note 17); hạ tầng ở cơ sở y tế tuyến dưới.

---

## 4.10. Giám sát sau triển khai (monitoring)

- Dữ liệu và thực hành lâm sàng thay đổi, nên hiệu năng giảm dần nếu không theo dõi. Pianykh et al. (2020) bàn về học liên tục trong chẩn đoán hình ảnh.
- **Feng et al. (2022):** đề xuất áp dụng tư duy cải tiến chất lượng (quality improvement) của bệnh viện vào AI: giám sát liên tục, phát hiện suy giảm, cập nhật có kiểm soát.
- **Thu hồi thiết bị:** Lee et al. (2025): 43,4% số lần thu hồi thiết bị AI xảy ra trong năm đầu sau cấp phép (note 8).
- **Cập nhật mô hình:** mô hình khóa so với mô hình được train lại; cần kế hoạch thay đổi được duyệt trước (PCCP, note 8).
- **Biện pháp kỹ thuật:** kiểm tra đầu vào (từ chối ca ngoài phân phối), theo dõi phân phối đầu vào và đầu ra, ghi log, so sánh định kỳ với nhãn đến sau (note 17).

---

## 4.11. An toàn và bảo mật (safety, security)

- **Tấn công đối kháng (adversarial attack):** Finlayson et al. (2019, *Science*) cho thấy nhiễu rất nhỏ, mắt người không thấy, có thể làm mô hình ảnh y khoa đổi kết luận. Nhóm tác giả cũng cảnh báo động cơ thao túng kết quả, ví dụ để được thanh toán bảo hiểm.
- **Độ bền (robustness):** mô hình nhạy với nhiễu tự nhiên như mờ, nén JPEG, khác độ sáng. Có thể kiểm tra bằng cách đánh giá trên ảnh đã thêm nhiễu.
- **An ninh hệ thống:** mô hình chạy trong mạng bệnh viện nên phải đáp ứng yêu cầu an ninh mạng như mọi thiết bị y tế kết nối mạng.

---

## 4.12. Thách thức riêng của LLM y khoa

Chi tiết ở [`13-ba-the-he-ai-y-te-rule-dl-foundation-model.md`](13-ba-the-he-ai-y-te-rule-dl-foundation-model.md), mục Med-PaLM:

- **Ảo giác:** trả lời trôi chảy nhưng sai.
- **Benchmark trắc nghiệm khác ca thật:** Hager et al. (2024) cho thấy LLM kém bác sĩ khi xử lý ca bệnh thật từ MIMIC-IV.
- **Rò rỉ benchmark:** câu hỏi thi có thể đã nằm trong dữ liệu pretrain.
- **Quyền riêng tư** khi gửi dữ liệu bệnh nhân vào dịch vụ bên ngoài (mục 4.5).
- **Quy định:** theo các báo cáo, đến 09/2026 FDA chưa cấp phép thiết bị dựa trên LLM (note 8).

---

## 4.13. Từ thách thức đến thiết kế đồ án

| Thách thức | Biện pháp trong đồ án | Ở đâu trong repo |
|---|---|---|
| Dữ liệu và nhãn | Data card; ưu tiên test có nhãn đồng thuận; thí nghiệm ít nhãn | [`docs/08-dataset.md`](../../docs/08-dataset.md); `docs/10`, mục 8 |
| Khái quát hóa | Giữ riêng test ngoài; chạy một lần sau khi khóa cấu hình | [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md), buổi 3 và 10; note 17 |
| Rò rỉ dữ liệu | Chia theo bệnh nhân; thống kê chuẩn hóa chỉ tính trên train | [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md); note 17 |
| Shortcut | Đánh giá theo camera, máy; Grad-CAM có sanity check; che vùng ảnh | [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md); note 16 |
| Hidden stratification, bias | Metric theo nhóm con (camera, tuổi, giới) kèm CI; nói rõ tiêu chí fairness | [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md), D4; `docs/10`, mục 7 |
| Quyền riêng tư | Tuân thủ DUA; không commit dữ liệu; không gửi dữ liệu PhysioNet vào API LLM | `.gitignore`; note 15 |
| Quy định | Thảo luận mục đích sử dụng và con đường cấp phép trong *Discussion* | Note 8 |
| Giải thích | Saliency để tìm shortcut, không để "chứng minh" | Buổi 12 |
| Báo cáo | Điền CLAIM 2024 ngay từ khi thiết kế; STARD cho độ chính xác chẩn đoán | [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md) |
| Overlap với dữ liệu pretrain của foundation model | Kiểm tra trước khi chọn bộ test | [`docs/08-dataset.md`](../../docs/08-dataset.md), mục 2 |
| Quy trình, giám sát | Bàn về PPV ở tỷ lệ bệnh thực tế, độ trễ, kiểm tra chất lượng đầu vào trong *Discussion* | Note 17, 18 |

---

## 4.14. Tài liệu bổ sung

**Đã có từ trước.**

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

**Bổ sung theo 12 nhóm thách thức.**

| Nhóm | Tài liệu | Link |
|---|---|---|
| Dữ liệu, nhãn | Karimi D. et al., "Deep learning with noisy labels: Exploring techniques and remedies in medical image analysis," *Med. Image Anal.* 65:101759 (2020) | <https://doi.org/10.1016/j.media.2020.101759> |
| Dữ liệu, nhãn | Joskowicz L. et al., "Inter-observer variability of manual contour delineation of structures in CT," *Eur. Radiol.* 29:1391–1399 (2019) | <https://doi.org/10.1007/s00330-018-5695-5> |
| Dữ liệu, nhãn | Rädsch T. et al., "Labelling instructions matter in biomedical image analysis," *Nat. Mach. Intell.* 5:273–283 (2023) | <https://doi.org/10.1038/s42256-023-00625-5> |
| Dữ liệu, nhãn | Northcutt C.G. et al., "Pervasive Label Errors in Test Sets Destabilize Machine Learning Benchmarks," NeurIPS 2021, arXiv 2103.14749 | <https://arxiv.org/abs/2103.14749> |
| Khái quát hóa | Castro D.C. et al., "Causality matters in medical imaging," *Nat. Commun.* 11:3673 (2020) | <https://doi.org/10.1038/s41467-020-17478-w> |
| Khái quát hóa | Bandi P. et al., "From Detection of Individual Metastases to Classification of Lymph Node Status at the Patient Level: The CAMELYON17 Challenge," *IEEE TMI* 38:550–560 (2019) | <https://doi.org/10.1109/TMI.2018.2867350> |
| Khái quát hóa | Koh P.W. et al., "WILDS: A Benchmark of in-the-Wild Distribution Shifts," ICML 2021, arXiv 2012.07421 | <https://arxiv.org/abs/2012.07421> |
| Shortcut | Ong Ly C. et al., "Shortcut learning in medical AI hinders generalization: method for estimating AI model generalization without external data," *npj Digit. Med.* 7:124 (2024) | <https://doi.org/10.1038/s41746-024-01118-4> |
| Fairness | Hardt M. et al., "Equality of Opportunity in Supervised Learning," NeurIPS 2016, arXiv 1610.02413 | <https://arxiv.org/abs/1610.02413> |
| Fairness | Kleinberg J. et al., "Inherent Trade-Offs in the Fair Determination of Risk Scores," arXiv 1609.05807 | <https://arxiv.org/abs/1609.05807> |
| Fairness | Chouldechova A., "Fair prediction with disparate impact," arXiv 1610.07524 | <https://arxiv.org/abs/1610.07524> |
| Fairness | Glocker B. et al., "Algorithmic encoding of protected characteristics in chest X-ray disease detection models," *eBioMedicine* 89:104467 (2023) | <https://doi.org/10.1016/j.ebiom.2023.104467> |
| Fairness | Zong Y. et al., "MEDFAIR: Benchmarking Fairness for Medical Imaging," ICLR 2023, arXiv 2210.01725 | <https://arxiv.org/abs/2210.01725> |
| Quyền riêng tư | Schwarz C.G. et al., "Identification of Anonymous MRI Research Participants with Face-Recognition Software," *NEJM* 381:1684–1686 (2019) | <https://doi.org/10.1056/NEJMc1908881> |
| Quyền riêng tư | Rieke N. et al., "The future of digital health with federated learning," *npj Digit. Med.* 3:119 (2020) | <https://doi.org/10.1038/s41746-020-00323-1> |
| Quyền riêng tư | GDPR, Quy định (EU) 2016/679 (EUR-Lex) | <https://eur-lex.europa.eu/eli/reg/2016/679/oj> |
| Quyền riêng tư | Luật Bảo vệ dữ liệu cá nhân 91/2025/QH15, tin hiệu lực từ 01/01/2026 (Cổng thông tin Hà Tĩnh; trang ThuVienPhapLuat trả về lỗi 403 khi kiểm) | <https://hatinh.gov.vn/vi/bai-viet/luat-bao-ve-du-lieu-ca-nhan-chinh-thuc-co-hieu-luc-thi-hanh-tu-ngay-112026> |
| Đạo đức | Char D.S. et al., "Implementing Machine Learning in Health Care — Addressing Ethical Challenges," *NEJM* 378:981–983 (2018) | <https://doi.org/10.1056/NEJMp1714229> |
| Giải thích | Ghassemi M. et al., "The false hope of current approaches to explainable artificial intelligence in health care," *Lancet Digit. Health* 3:e745–e750 (2021) | <https://doi.org/10.1016/S2589-7500(21)00208-9> |
| Người–máy | Dratsch T. et al., "Automation Bias in Mammography: The Impact of Artificial Intelligence BI-RADS Suggestions on Reader Performance," *Radiology* 307:e222176 (2023) | <https://doi.org/10.1148/radiol.222176> |
| Giám sát | Feng J. et al., "Clinical artificial intelligence quality improvement: towards continual monitoring and updating of AI algorithms in healthcare," *npj Digit. Med.* 5:66 (2022) | <https://doi.org/10.1038/s41746-022-00611-y> |
| An toàn | Finlayson S.G. et al., "Adversarial attacks on medical machine learning," *Science* 363:1287–1289 (2019) | <https://doi.org/10.1126/science.aaw4399> |

Các tài liệu khác được nhắc (Adebayo 2018, Saporta 2022, Kaissis 2020, Kapoor 2023, Lee 2025, Hager 2024, Coppock 2024, Agniel 2018, Gymrek 2013, Carlini 2023) có ở `docs/05` hoặc ở note 8, 12, 13, 15, 17.

## 4.15. Câu hỏi mở

1. Trong Zech 2018, vì sao việc mô hình nhận ra bệnh viện lại làm tăng AUROC nội bộ? Thiết kế nào sẽ phát hiện được vấn đề này?
2. Chọn một dataset fundus trong [`docs/08-dataset.md`](../../docs/08-dataset.md). Liệt kê các shortcut có thể có (camera, chất lượng ảnh, ký hiệu trên ảnh) và cách kiểm tra từng cái.
3. Beede 2020 cho thấy những vấn đề nào mà AUROC không đo được? Paper của nhóm có thể thảo luận vấn đề nào trong mục *Limitations*?
4. Với mô hình sàng lọc DR, bạn chọn tiêu chí fairness nào (equal opportunity, equalized odds, calibration theo nhóm)? Vì sao demographic parity không phù hợp?
5. Một bệnh viện muốn chia sẻ dữ liệu MRI não cho nhóm nghiên cứu. Liệt kê các bước để giảm rủi ro nhận diện lại người bệnh. Federated learning giải quyết được phần nào?
6. Theo Ghassemi 2021, nếu không thể tin hoàn toàn vào saliency map, nhóm nên dùng gì để thuyết phục rằng mô hình đáng tin?
7. Xếp 12 nhóm thách thức theo mức độ liên quan với đồ án của nhóm. Ba nhóm nào cần được nhắc trong *Limitations*?
