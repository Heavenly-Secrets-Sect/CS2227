# 14. Thuật ngữ y khoa cho người làm AI

Đọc paper AI y khoa và nói chuyện với bác sĩ đều cần thuật ngữ lâm sàng. Note này gồm hai phần:

- **Phần A–G:** bảng thuật ngữ Anh–Việt theo chủ đề, ưu tiên các thuật ngữ gặp trong môn học và trong hướng D1 (võng mạc).
- **Phần H:** các **hệ thống thuật ngữ chuẩn** (SNOMED CT, ICD, LOINC, RadLex, UMLS, MeSH), tức "thuật ngữ y khoa" theo nghĩa hệ thống mã hóa dùng trong bệnh án điện tử.

**Lưu ý:** bản dịch tiếng Việt là cách dịch thường gặp, có thể khác giữa các bệnh viện và giáo trình. Khi viết paper bằng tiếng Anh, dùng thuật ngữ gốc. Khi định nghĩa một bệnh hay một thang phân độ trong paper, **trích nguồn chuẩn** (ví dụ thang ICDR của Wilkinson et al. 2003), không trích note này. Ngày tra: **25/12/2026**.

---

## A. Thiết kế nghiên cứu và đánh giá

| Thuật ngữ | Tiếng Việt | Nghĩa và lưu ý cho người làm AI |
|---|---|---|
| Retrospective study | Nghiên cứu hồi cứu | Dùng dữ liệu đã có sẵn. Phần lớn nghiên cứu AI là hồi cứu |
| Prospective study | Nghiên cứu tiến cứu | Thu dữ liệu mới theo kế hoạch, sau khi đã khóa mô hình. Bằng chứng mạnh hơn |
| Randomized controlled trial (RCT) | Thử nghiệm ngẫu nhiên có đối chứng | Bằng chứng mạnh nhất, ví dụ MASAI (note 1) |
| Cohort | Đoàn hệ | Nhóm người được theo dõi theo thời gian |
| Case–control | Bệnh–chứng | Chọn ca bệnh và ca chứng riêng. Dễ tạo **tỷ lệ bệnh giả tạo** |
| Reference standard / ground truth / gold standard | Tiêu chuẩn tham chiếu / nhãn chuẩn / tiêu chuẩn vàng | CLAIM 2024 khuyên dùng **reference standard** (`docs/07`). Phải ghi rõ nhãn đến từ đâu: sinh thiết, đồng thuận bác sĩ hay trích từ báo cáo |
| Inter-rater / intra-rater agreement | Độ đồng thuận giữa người đọc / của cùng một người đọc | Đo bằng Cohen's kappa, ICC. Đặt **giới hạn trên** thực tế cho hiệu năng mô hình |
| Adjudication / arbitration | Phân xử | Người thứ ba quyết định khi hai người đọc bất đồng (VinDr-Mammo, note 9) |
| Prevalence | Tỷ lệ hiện mắc | Tỷ lệ người có bệnh tại một thời điểm. **PPV và NPV phụ thuộc prevalence** |
| Incidence | Tỷ lệ mới mắc | Số ca mới trong một khoảng thời gian |
| Sensitivity (recall, TPR) | Độ nhạy | TP / (TP + FN). Tỷ lệ người bệnh được phát hiện |
| Specificity (TNR) | Độ đặc hiệu | TN / (TN + FP). Tỷ lệ người không bệnh được xác định đúng |
| PPV (precision) | Giá trị dự đoán dương (ví dụ số ở note 18) | TP / (TP + FP). Giảm mạnh khi prevalence thấp (note 10, câu hỏi 1) |
| NPV | Giá trị dự đoán âm | TN / (TN + FN) |
| Operating point / threshold | Điểm vận hành / ngưỡng | Ngưỡng xác suất để ra quyết định. Phải chọn trên tập validation |
| Screening vs diagnosis | Sàng lọc và chẩn đoán | Sàng lọc làm trên người chưa có triệu chứng, cần độ nhạy cao. Chẩn đoán xác định bệnh ở người có triệu chứng |
| Triage | Phân luồng | Sắp xếp ưu tiên ca đọc (CADt, note 8) |
| Referable | Cần chuyển tuyến | Mức bệnh cần chuyển cho bác sĩ chuyên khoa, ví dụ "referable DR" |
| Internal / external validation (testing) | Kiểm định nội bộ / ngoài | Ngoài nghĩa là dữ liệu từ cơ sở, thời gian hoặc quần thể khác |
| Enriched dataset | Tập dữ liệu được làm giàu | Tăng tỷ lệ ca bệnh so với thực tế (note 9, 10) |
| Outcome / endpoint | Kết cục / tiêu chí đánh giá | Ví dụ interval cancer trong MASAI |
| Confounder | Yếu tố gây nhiễu | Biến liên quan cả đến đầu vào lẫn nhãn, như bệnh viện hay loại máy. Nguồn gốc của shortcut |
| Follow-up | Theo dõi | Ví dụ ca âm tính phải theo dõi 2 năm mới chắc là âm tính (K233108, note 9) |
| Interval cancer | Ung thư giữa kỳ | Ung thư phát hiện giữa hai lần sàng lọc, sau một lần sàng lọc âm tính |
| Recall rate | Tỷ lệ gọi lại | Tỷ lệ người được gọi lại làm thêm xét nghiệm sau sàng lọc |

## B. Ảnh y khoa chung

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Modality | Phương thức chụp | CT, MRI, X-quang, siêu âm, fundus, OCT… (note 2) |
| Radiograph / X-ray | Phim X-quang | |
| Computed tomography (CT) | Chụp cắt lớp vi tính | Đơn vị Hounsfield (HU) |
| Magnetic resonance imaging (MRI) | Chụp cộng hưởng từ | Các chuỗi xung T1, T2, FLAIR, T1Gd |
| Contrast agent / contrast-enhanced | Thuốc cản quang (CT), thuốc tương phản (MRI) / có tiêm thuốc | Ảnh có thuốc và không thuốc khác hẳn nhau; ghi rõ khi mô tả dữ liệu |
| Phase (arterial, venous, delayed) | Pha (động mạch, tĩnh mạch, muộn) | CT nhiều pha, ví dụ K241543 (note 10) |
| Slice / slice thickness | Lát cắt / độ dày lát cắt | |
| Voxel / spacing | Điểm ảnh 3D / khoảng cách giữa các voxel | |
| Window level / window width | Mức cửa sổ / độ rộng cửa sổ | `docs/06`, buổi 2 |
| PACS | Hệ thống lưu trữ và truyền ảnh | Nơi ảnh DICOM được lưu ở bệnh viện |
| Region of interest (ROI) | Vùng quan tâm | |
| Lesion / finding | Tổn thương / dấu hiệu | "Finding" là điều bác sĩ ghi nhận trên ảnh, có thể không phải bệnh |
| Benign / malignant | Lành tính / ác tính | |
| Biopsy / histopathology | Sinh thiết / mô bệnh học | Thường là reference standard mạnh nhất cho ung thư |
| H&E staining | Nhuộm Hematoxylin–Eosin | Nhuộm chuẩn trong giải phẫu bệnh |
| Whole-slide image (WSI) | Ảnh tiêu bản toàn phần | Hàng tỷ pixel |
| Radiologist / ophthalmologist / pathologist | Bác sĩ chẩn đoán hình ảnh / nhãn khoa / giải phẫu bệnh | |
| Report (radiology report) | Báo cáo (kết quả đọc phim) | Gồm phần *Findings* (mô tả) và *Impression* (kết luận) |

## C. Nhãn khoa và ảnh võng mạc (hướng D1)

**Giải phẫu.**

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Fundus / color fundus photograph (CFP) | Đáy mắt / ảnh màu đáy mắt | Dữ liệu chính của D1 |
| Optical coherence tomography (OCT) | Chụp cắt lớp quang học | Ảnh cắt lớp võng mạc |
| Retina | Võng mạc | |
| Macula | Hoàng điểm | Vùng trung tâm, quan trọng cho thị lực |
| Fovea | Hố trung tâm (hoàng điểm) | Điểm thị lực cao nhất |
| Optic disc / optic cup | Đĩa thị / lõm đĩa thị | |
| Cup-to-disc ratio (CDR) | Tỷ lệ lõm/đĩa | Tăng trong glaucoma |
| Retinal vessels (arteries, veins) | Mạch máu võng mạc (động mạch, tĩnh mạch) | |
| OD / OS / OU | Mắt phải / mắt trái / hai mắt | Viết tắt tiếng Latin. Cột "laterality" trong dataset |
| Mydriasis / non-mydriatic | Giãn đồng tử / không giãn đồng tử | Chụp không giãn đồng tử cho ảnh tối hơn, nhiều ảnh không chấm được hơn |
| Gradable / ungradable | Chấm được / không chấm được | Ảnh chất lượng kém. Beede 2020 cho thấy đây là vấn đề lớn khi triển khai |

**Tổn thương của bệnh võng mạc đái tháo đường.**

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Microaneurysm (MA) | Vi phình mạch | Dấu hiệu sớm nhất; chấm đỏ rất nhỏ |
| Intraretinal hemorrhage | Xuất huyết trong võng mạc | Hình chấm hoặc vết |
| Hard exudate | Xuất tiết cứng | Đốm vàng, do lắng đọng lipid |
| Cotton wool spot (soft exudate) | Xuất tiết bông | Đốm trắng mờ, do thiếu máu cục bộ |
| Venous beading | Tĩnh mạch hình chuỗi hạt | Dấu hiệu của DR không tăng sinh nặng |
| IRMA (intraretinal microvascular abnormality) | Bất thường vi mạch trong võng mạc | Dấu hiệu của DR không tăng sinh nặng |
| Neovascularization | Tân mạch | Dấu hiệu của DR **tăng sinh** |
| Vitreous / preretinal hemorrhage | Xuất huyết dịch kính / trước võng mạc | DR tăng sinh |

**Bệnh và thang phân độ.**

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Diabetic retinopathy (DR) | Bệnh võng mạc đái tháo đường | |
| NPDR / PDR | DR không tăng sinh / DR tăng sinh | |
| **ICDR scale** (Wilkinson et al. 2003) | Thang phân độ quốc tế | **0** không có DR; **1** NPDR nhẹ (chỉ có vi phình mạch); **2** NPDR vừa; **3** NPDR nặng (theo quy tắc 4-2-1: xuất huyết nhiều ở cả 4 góc phần tư, hoặc tĩnh mạch hình chuỗi hạt ở ít nhất 2 góc, hoặc IRMA ở ít nhất 1 góc); **4** PDR. Nhãn DR 0–4 của EyePACS, APTOS, BRSET theo thang này |
| Referable DR | DR cần chuyển tuyến | Thường định nghĩa là NPDR vừa trở lên và/hoặc có DME (định nghĩa trong Gulshan 2016). **Định nghĩa khác nhau giữa các paper**, phải ghi rõ |
| Vision-threatening DR | DR đe dọa thị lực | Thường là NPDR nặng, PDR hoặc DME |
| Diabetic macular edema (DME) | Phù hoàng điểm do đái tháo đường | Có thang ICDR riêng cho DME |
| Age-related macular degeneration (AMD) | Thoái hóa hoàng điểm tuổi già | Thể khô và thể ướt; dữ liệu buổi 4 (ADAM) |
| Drusen | Drusen (lắng đọng dưới võng mạc) | Dấu hiệu của AMD |
| Geographic atrophy | Teo địa đồ | AMD thể khô giai đoạn muộn |
| Choroidal neovascularization (CNV) | Tân mạch hắc mạc | AMD thể ướt |
| Glaucoma | Glôcôm (cườm nước) | Tổn thương thần kinh thị giác; dataset AIROGS, PAPILA |
| Intraocular pressure (IOP) | Nhãn áp | |
| Cataract | Đục thủy tinh thể (cườm khô) | Làm ảnh fundus mờ, ảnh hưởng chất lượng ảnh |
| Oculomics | Oculomics | Dự đoán bệnh toàn thân từ ảnh mắt (Poplin 2018, RETFound; note 13) |

## D. X-quang ngực

Thuật ngữ chuẩn: *Fleischner Society: Glossary of Terms for Thoracic Imaging* (Hansell et al., *Radiology* 2008).

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| PA / AP / lateral view | Tư thế sau–trước / trước–sau / nghiêng | Phim AP thường chụp tại giường cho bệnh nhân nặng, nên **tư thế chụp có thể là shortcut** |
| Pneumothorax | Tràn khí màng phổi | DrAid K221241 (note 10) |
| Pleural effusion | Tràn dịch màng phổi | |
| Consolidation | Đông đặc | |
| Atelectasis | Xẹp phổi | |
| Cardiomegaly | Tim to | |
| Pulmonary edema | Phù phổi | |
| Nodule / mass | Nốt / khối | Theo Fleischner, nốt có đường kính đến 3 cm; lớn hơn gọi là khối |
| Opacity | Vùng mờ (tăng đậm độ) | |
| Support devices (chest tube, line, tube) | Dụng cụ hỗ trợ (ống dẫn lưu, catheter, ống nội khí quản) | **Ống dẫn lưu là shortcut kinh điển cho tràn khí màng phổi** (Oakden-Rayner 2020, note 4) |
| Tuberculosis (TB) | Lao | VinBrain có sản phẩm sàng lọc lao (note 10) |

## E. Chụp X-quang tuyến vú

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Mammography / FFDM / DBT | Chụp X-quang tuyến vú / chụp số toàn trường / chụp cắt lớp tuyến vú | |
| CC / MLO view | Tư thế trên–dưới / chếch trong–ngoài | 4 phim chuẩn cho mỗi lần chụp (note 9) |
| **BI-RADS** (ACR) | Hệ thống báo cáo và dữ liệu hình ảnh tuyến vú | **0** chưa đủ thông tin, cần chụp thêm; **1** âm tính; **2** lành tính; **3** có thể lành tính; **4** nghi ngờ ác tính; **5** rất nghi ngờ ác tính; **6** ác tính đã có sinh thiết xác nhận |
| Breast density A–D | Mật độ vú A–D | A gần như toàn mỡ; B có rải rác mô tuyến xơ; C mô dày không đồng nhất; D rất dày. Mô dày làm khó đọc (AUC thấp nhất ở mật độ C, note 9) |
| Mass / calcification / architectural distortion / asymmetry | Khối / vôi hóa / biến dạng cấu trúc / bất đối xứng | Các loại tổn thương trong VinDr-Mammo |
| Double reading | Đọc đôi | Hai bác sĩ đọc độc lập, quy trình chuẩn ở châu Âu |

## F. Thần kinh và ung thư não (buổi 5)

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Glioma / glioblastoma | U thần kinh đệm / u nguyên bào thần kinh đệm | Dataset BraTS |
| Enhancing tumor (ET) | Phần u ngấm thuốc | |
| Tumor core (TC) / whole tumor (WT) | Lõi u / toàn bộ khối u | Các vùng đánh giá của BraTS |
| Peritumoral edema | Phù quanh u | |
| Necrosis | Hoại tử | |

## G. Lâm sàng chung và bệnh án

| Thuật ngữ | Tiếng Việt | Ghi chú |
|---|---|---|
| Electronic health record (EHR/EMR) | Bệnh án điện tử | Dữ liệu dạng bảng và văn bản |
| Clinical note / discharge summary | Ghi chú lâm sàng / tóm tắt ra viện | Dữ liệu cho BERT y khoa (note 12) |
| Comorbidity | Bệnh kèm | Có trong metadata của BRSET |
| Diagnosis / prognosis | Chẩn đoán / tiên lượng | |
| Phenotype | Kiểu hình | Phân cụm kiểu hình (note 7) |
| Patient-level split | Chia theo bệnh nhân | Nguyên tắc số một của môn học |
| De-identification / PHI | Ẩn danh / thông tin sức khỏe định danh | Header DICOM và báo cáo đều chứa PHI |
| Informed consent / IRB | Đồng thuận tham gia / hội đồng đạo đức | Dataset hồi cứu thường được miễn đồng thuận (VinDr-Mammo, note 9) |

---

## H. Hệ thống thuật ngữ và mã hóa chuẩn

Bệnh viện không lưu bệnh bằng văn bản tự do mà bằng **mã chuẩn**. Khi lấy nhãn từ bệnh án điện tử (ví dụ "bệnh nhân có đái tháo đường không"), nhãn thường đến từ các mã này.

| Hệ thống | Do ai quản lý | Mã hóa gì | Ví dụ dùng trong AI |
|---|---|---|---|
| **ICD-10 / ICD-11** | WHO | Chẩn đoán và nguyên nhân tử vong; dùng cho thống kê và thanh toán bảo hiểm. ICD-11 có hiệu lực từ 2022 | Nhãn bệnh lấy từ mã ICD trong EHR. **Nhãn nhiễu**, vì mã được chọn cho mục đích thanh toán, không chính xác lâm sàng hoàn toàn |
| **SNOMED CT** | SNOMED International | Khái niệm lâm sàng chi tiết, có quan hệ phân cấp ("là một", "vị trí tại") | Chuẩn hóa thuật ngữ giữa các bệnh viện; ánh xạ nhãn giữa các dataset |
| **LOINC** | Regenstrief Institute | Xét nghiệm và quan sát lâm sàng (ví dụ mã cho HbA1c) | Ghép dữ liệu xét nghiệm từ nhiều nguồn cho mô hình fusion |
| **RadLex** | RSNA | Thuật ngữ chẩn đoán hình ảnh: giải phẫu, dấu hiệu, kỹ thuật chụp | Trích nhãn từ báo cáo, chuẩn hóa tên dấu hiệu |
| **UMLS** | U.S. National Library of Medicine | **Siêu từ điển** liên kết hàng trăm hệ thuật ngữ (SNOMED, ICD, MeSH, RadLex…) qua mã khái niệm chung (CUI) | Công cụ NLP y khoa dùng để nhận dạng khái niệm |
| **MeSH** | U.S. National Library of Medicine | Từ khóa chủ đề để đánh chỉ mục PubMed | Tìm tài liệu chính xác trên PubMed |
| **DICOM** | NEMA | Định dạng và metadata ảnh y khoa | `docs/06`, buổi 2 |
| **HL7 FHIR** | HL7 International | Chuẩn trao đổi dữ liệu y tế qua API | Lấy dữ liệu EHR có cấu trúc khi triển khai |

**Với bối cảnh Việt Nam:** bệnh viện thường dùng mã ICD-10 cho chẩn đoán và thanh toán bảo hiểm y tế. Note này chưa kiểm văn bản quy định cụ thể của Bộ Y tế.

Cấu trúc và định dạng lưu trữ (FHIR, OMOP, MEDS, dạng dài/rộng) ở [`15-dinh-dang-du-lieu-lam-sang.md`](15-dinh-dang-du-lieu-lam-sang.md).

**Bài học cho đồ án:** khi một dataset ghi nhãn "diabetes", cần biết nhãn đó đến từ đâu: mã ICD, do bệnh nhân tự khai, hay từ xét nghiệm. Mỗi nguồn có độ tin cậy khác nhau, và điều này cần ghi vào data card.

---

## I. Viết tắt thường gặp

| Viết tắt | Đầy đủ |
|---|---|
| AUROC / AUPRC | Area under the ROC / precision–recall curve |
| CAD / CADe / CADx / CADt | Computer-aided detection / diagnosis / triage |
| CFP | Color fundus photograph |
| CI | Confidence interval |
| CXR | Chest X-ray |
| DME | Diabetic macular edema |
| DR / NPDR / PDR | Diabetic retinopathy / non-proliferative / proliferative |
| EHR | Electronic health record |
| FFDM | Full-field digital mammography |
| HU | Hounsfield unit |
| ICDR | International Clinical Diabetic Retinopathy (scale) |
| IRB | Institutional review board |
| OCT | Optical coherence tomography |
| PACS | Picture archiving and communication system |
| PHI | Protected health information |
| ROI | Region of interest |
| SaMD | Software as a medical device |
| WSI | Whole-slide image |

---

## J. Nguồn tra cứu thuật ngữ

| Nguồn | Dùng để | Link |
|---|---|---|
| Wilkinson C.P. et al., "Proposed international clinical diabetic retinopathy and diabetic macular edema disease severity scales," *Ophthalmology* 110:1677–1682 (2003) | Định nghĩa chuẩn thang ICDR và DME. **Trích bài này khi định nghĩa nhãn DR trong paper** | <https://doi.org/10.1016/S0161-6420(03)00475-5> |
| Hansell D.M. et al., "Fleischner Society: Glossary of Terms for Thoracic Imaging," *Radiology* 246:697–722 (2008) | Thuật ngữ chuẩn cho ảnh lồng ngực | <https://doi.org/10.1148/radiol.2462070712> |
| ACR BI-RADS | Thuật ngữ và phân loại tuyến vú | <https://www.acr.org/Clinical-Resources/Clinical-Tools-and-Reference/Reporting-and-Data-Systems/BI-RADS> |
| American Academy of Ophthalmology: Diabetic retinopathy | Giải thích DR dễ hiểu | <https://www.aao.org/eye-health/diseases/what-is-diabetic-retinopathy> |
| WHO ICD-11 Browser | Tra mã ICD-11 | <https://icd.who.int/browse/2025-01/mms/en> |
| SNOMED CT | Giới thiệu SNOMED CT | <https://www.snomed.org/what-is-snomed-ct> |
| LOINC | Mã xét nghiệm (trang trả về lỗi 403 khi kiểm, cần mở bằng trình duyệt) | <https://loinc.org/> |
| RadLex (RSNA) | Thuật ngữ chẩn đoán hình ảnh | <https://radlex.org/> |
| UMLS (NLM) | Siêu từ điển thuật ngữ | <https://www.nlm.nih.gov/research/umls/index.html> |
| MeSH Browser (NLM) | Từ khóa PubMed | <https://meshb.nlm.nih.gov/> |
| HL7 FHIR | Chuẩn trao đổi dữ liệu | <https://hl7.org/fhir/> |
| NCI Dictionary of Cancer Terms | Thuật ngữ ung thư | <https://www.cancer.gov/publications/dictionaries/cancer-terms> |
| MedlinePlus Health Topics (NLM) | Giải thích bệnh cho người không chuyên | <https://medlineplus.gov/healthtopics.html> |
| Radiopaedia | Bách khoa chẩn đoán hình ảnh, rất hữu ích (trả về lỗi 403 khi kiểm tự động, cần mở bằng trình duyệt) | <https://radiopaedia.org/> |

## K. Câu hỏi tự ôn

1. Ảnh fundus có vi phình mạch và vài xuất huyết, không có tân mạch, không có phù hoàng điểm, và không thỏa quy tắc 4-2-1. Độ ICDR là bao nhiêu? Có phải "referable DR" theo định nghĩa của Gulshan 2016 không?
2. Vì sao phim AP có thể trở thành shortcut cho mô hình X-quang ngực?
3. Một dataset ghi nhãn ung thư theo BI-RADS 4–5, dataset khác theo kết quả sinh thiết. So sánh AUC giữa hai dataset gặp vấn đề gì?
4. Lấy nhãn "đái tháo đường" từ mã ICD-10 trong EHR có rủi ro gì? Làm sao kiểm tra?
5. PPV của một mô hình sàng lọc thay đổi thế nào khi prevalence giảm từ 10% xuống 1%, nếu sensitivity và specificity giữ nguyên?
