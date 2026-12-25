# 15. Định dạng dữ liệu lâm sàng (clinical data)

Note 2 và `docs/06` (buổi 2) đã nói về định dạng **ảnh** (DICOM, NIfTI). Note này bổ sung các định dạng của **dữ liệu lâm sàng không phải ảnh**: bệnh án điện tử, xét nghiệm, sinh hiệu, thuốc, ghi chú, tín hiệu sinh lý (ECG, EEG), dữ liệu gen, cùng các chuẩn để lưu trữ và trao đổi chúng.

**Vì sao cần cho môn học.**

- Đề cương có CĐR **G2.4: mô hình đa phương thức, kết hợp ảnh với dữ liệu bảng hoặc văn bản** (buổi 11, fusion).
- Metadata của dataset ảnh (tuổi, giới, bệnh kèm, máy chụp) chính là dữ liệu lâm sàng. Hướng D4 dùng chúng để phân tích nhóm con.
- Rất nhiều lỗi rò rỉ dữ liệu xuất phát từ việc không hiểu **thời gian** trong dữ liệu lâm sàng.

Mã hóa thuật ngữ (ICD, SNOMED CT, LOINC, RadLex) có ở [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md), mục H. Note này tập trung vào **cấu trúc và định dạng**. Ngày tra: **25/12/2026**.

---

## 15.1. Các loại dữ liệu lâm sàng

Có ba cách phân loại bổ sung cho nhau:

- theo **kiểu dữ liệu** (data modality): 6 nhóm lớn, mỗi nhóm cần họ mô hình riêng (15.1.1);
- theo **nguồn** trong bệnh viện: dữ liệu đến từ đâu (15.1.2);
- theo **mức độ cấu trúc**: máy đọc được đến đâu, quyết định cách xử lý trước khi đưa vào mô hình (15.1.3).

### 15.1.1. Theo kiểu dữ liệu: 6 nhóm

| Nhóm | Gồm những gì | Dạng dữ liệu | Định dạng | Mức độ cấu trúc | Họ mô hình thường dùng | Buổi |
|---|---|---|---|---|---|---|
| **1. Dữ liệu bảng** (tabular) | Nhân khẩu học, xét nghiệm, sinh hiệu rời rạc, chẩn đoán (mã), thuốc, điểm số lâm sàng, metadata của dataset ảnh | Hàng × cột; thường kèm thời gian (chuỗi thời gian không đều) | CSV, Parquet, SQL; FHIR, OMOP | Có cấu trúc | Logistic regression, Random Forest, **gradient boosting (XGBoost)**; MLP, FT-Transformer; **TabPFN**; RNN/GRU-D cho chuỗi thời gian | 3, 11 |
| **2. Ảnh y khoa** (medical images) | X-quang, CT, MRI, PET, siêu âm (ảnh tĩnh), fundus, OCT, ảnh da, nội soi (ảnh tĩnh), WSI | Mảng 2D, 3D hoặc 4D; có spacing và hướng | DICOM, NIfTI, PNG/JPEG, SVS | Phi cấu trúc (điểm ảnh) cộng header bán cấu trúc | CNN, ViT, mô hình lai, U-Net, **foundation model** (RETFound, MedSAM) | 2–6, 10–12 |
| **3. Tín hiệu sinh học** (biosignals) | ECG, EEG, EMG, PPG (đồng hồ thông minh), monitor tim thai (CTG), đường huyết liên tục (CGM), dạng sóng ICU (huyết áp động mạch), đa ký giấc ngủ | Chuỗi thời gian **lấy mẫu đều**, tần số cao, nhiều kênh | WFDB, EDF/EDF+, DICOM Waveform, HDF5 | Phi cấu trúc (dạng sóng) cộng header có cấu trúc | CNN 1D, ResNet 1D, RNN/LSTM, Transformer; đặc trưng thủ công (nhịp tim, khoảng QT, biến thiên nhịp tim) | 3, 4 (ý tưởng tương tự với ảnh) |
| **4. Văn bản lâm sàng** (clinical text) | Ghi chú lâm sàng, tóm tắt ra viện, **báo cáo chẩn đoán hình ảnh**, báo cáo giải phẫu bệnh, tài liệu y văn | Chuỗi token; viết tắt, phủ định, thời gian tương đối | TXT, trường văn bản trong EHR, HL7 CDA | Phi cấu trúc (hoặc bán cấu trúc nếu theo mẫu) | Luật/từ khóa; **BERT y khoa** (ClinicalBERT, CXR-BERT); **LLM** (Med-PaLM, MedGemma) | 11 (note 12, 13) |
| **5. Dữ liệu omics** | **Genomics** (DNA, biến thể), **transcriptomics** (biểu hiện gen, RNA-seq, đơn bào), **proteomics**, **metabolomics**, epigenomics, microbiome | Rất nhiều chiều (hàng chục nghìn gen) trên ít mẫu: p ≫ n | FASTQ, BAM/CRAM, VCF; ma trận đếm (h5ad của AnnData); mzML (khối phổ) | Từ phi cấu trúc (đoạn đọc) đến có cấu trúc (ma trận biểu hiện) | Hồi quy có điều chuẩn (LASSO); deep learning chuyên dụng (DeepVariant); foundation model đơn bào (scGPT) | Ngoài trọng tâm; liên quan radiogenomics (BraTS MGMT, buổi 5) |
| **6. Âm thanh và video** (audio, video) | **Âm thanh:** tiếng tim, tiếng phổi (ống nghe điện tử), tiếng ho, giọng nói (Parkinson, trầm cảm), đọc báo cáo bằng giọng nói. **Video:** nội soi tiêu hóa, video phẫu thuật, siêu âm tim (cine), dáng đi | Âm thanh: tín hiệu 1D (chuyển thành spectrogram 2D). Video: chuỗi khung ảnh theo thời gian | WAV, MP3; MP4; DICOM multi-frame | Phi cấu trúc | Âm thanh: CNN trên spectrogram, Transformer âm thanh. Video: CNN 2D cộng mô hình thời gian, CNN 3D, video Transformer | Mở rộng của buổi 4, 6 |

#### (1) Dữ liệu bảng

- **Ví dụ bài toán:** dự đoán tử vong hoặc tái nhập viện từ MIMIC-IV; dự đoán nguy cơ biến chứng từ xét nghiệm. Trong đồ án ảnh, metadata (tuổi, giới, máy chụp) là dữ liệu bảng dùng cho phân tích nhóm con (D4) và fusion (buổi 11).
- **Điều cần biết:** trên dữ liệu bảng, **mô hình cây (gradient boosting) vẫn thường mạnh hơn deep learning** (Grinsztajn et al., NeurIPS 2022). Gần đây TabPFN (Hollmann et al., *Nature* 2025), một foundation model cho dữ liệu bảng, cho kết quả tốt trên dataset nhỏ. Baseline bảng **bắt buộc phải có** XGBoost hoặc Random Forest.
- **Bẫy:** rò rỉ theo thời gian, thiếu không ngẫu nhiên, đơn vị không thống nhất (mục 15.6). Chuỗi thời gian lâm sàng lấy mẫu **không đều**; GRU-D (Che et al. 2018) là một cách đưa thông tin "thiếu" và "khoảng cách thời gian" vào mô hình.
- **Dataset:** MIMIC-IV, eICU-CRD (mục 15.7); metadata của BRSET (`docs/08`).

#### (2) Ảnh y khoa

Trọng tâm của môn học. Thẻ ca bệnh cho X-quang ngực, fundus, CT volume và BraTS ở [`16-bon-loai-ca-anh-cxr-fundus-ct-brats.md`](16-bon-loai-ca-anh-cxr-fundus-ct-brats.md). Chi tiết khác ở [`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md), [`docs/06`](../../docs/06-kien-thuc-buoi-01-06.md) (buổi 2–6) và [`docs/08-dataset.md`](../../docs/08-dataset.md). Nhắc lại ba điểm khác ảnh tự nhiên: (a) cường độ có ý nghĩa vật lý (HU của CT) hoặc không (MRI); (b) ảnh 3D có spacing và hướng; (c) nhiều ảnh thuộc cùng một bệnh nhân.

#### (3) Tín hiệu sinh học

- **Ví dụ:**
  - Hannun et al. (*Nat. Med.* 2019): CNN phân loại 12 loại nhịp trên ECG một đạo trình từ thiết bị đeo, đạt mức bác sĩ tim mạch.
  - Attia et al. (*Lancet* 2019): **AI-ECG** phát hiện bệnh nhân có rung nhĩ từ ECG ghi lúc **nhịp xoang bình thường**, tức nhận ra dấu hiệu mà bác sĩ không thấy bằng mắt.
  - Perez et al. (*NEJM* 2019, Apple Heart Study): đồng hồ thông minh dùng PPG cảnh báo rung nhĩ, nghiên cứu trên hơn 400 nghìn người.
- **Điều cần biết:** tín hiệu được lấy mẫu đều nên có thể coi như "ảnh 1D". Nhiều ý tưởng của buổi 4 (CNN, ResNet) áp dụng trực tiếp với tích chập 1D.
- **Bẫy:** khác thiết bị thì khác tần số lấy mẫu, bộ lọc phần cứng và vị trí điện cực (domain shift); nhiễu do cử động; nhãn nhịp cần chuyên gia; **chia theo bệnh nhân** vì một người có rất nhiều đoạn ghi.
- **Dataset:** PTB-XL (ECG 12 đạo trình); MIMIC-IV-ECG; Sleep-EDF (EEG giấc ngủ); các PhysioNet Challenge hằng năm.

#### (4) Văn bản lâm sàng

- **Ví dụ bài toán:** trích nhãn từ báo cáo X-quang (CheXbert); nhận dạng thực thể (bệnh, thuốc, liều); phân loại ghi chú; tóm tắt; hỏi đáp y khoa (Med-PaLM).
- **Điều cần biết:** chi tiết ở [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md) (BERT) và [`13-ba-the-he-ai-y-te-rule-dl-foundation-model.md`](13-ba-the-he-ai-y-te-rule-dl-foundation-model.md) (Med-PaLM); ví dụ ghi chú tự do ở mục 15.1.3 (d).
- **Bẫy:** báo cáo viết **sau** khi xem ảnh nên không dùng làm đầu vào cho mô hình chẩn đoán từ ảnh; khó ẩn danh; **không gửi dữ liệu PhysioNet vào API LLM bên ngoài** (mục 15.9).
- **Dataset:** MIMIC-IV-Note (ghi chú ra viện và báo cáo chẩn đoán hình ảnh, credentialed); báo cáo đi kèm MIMIC-CXR; các bộ dữ liệu chia sẻ của n2c2 (trang n2c2 trả về lỗi 403 khi kiểm tự động).

#### (5) Dữ liệu omics

- **Ví dụ:**
  - **DeepVariant** (Poplin et al., *Nat. Biotechnol.* 2018): CNN gọi biến thể di truyền bằng cách biến dữ liệu đọc trình tự thành ảnh.
  - **scGPT** (Cui et al., *Nat. Methods* 2024): foundation model cho dữ liệu đơn bào.
  - **Radiogenomics:** dự đoán đặc điểm gen từ ảnh, ví dụ trạng thái methyl hóa MGMT từ MRI trong BraTS 2021 Task 2 (buổi 5, `docs/06`).
- **Điều cần biết:** số chiều rất lớn so với số mẫu, nên dễ overfit; cần điều chuẩn mạnh và chọn đặc trưng trong vòng cross-validation (giống radiomics).
- **Bẫy:** **batch effect** (khác lô xử lý, khác máy giải trình tự); **phân tầng quần thể** (tổ tiên di truyền gây nhiễu); **riêng tư**: Gymrek et al. (*Science* 2013) suy ra danh tính người tham gia từ dữ liệu gen công khai kết hợp với cơ sở dữ liệu phả hệ. Dữ liệu gen về bản chất không ẩn danh hoàn toàn được.
- **Kho dữ liệu:** TCGA (ung thư; Weinstein et al., *Nat. Genet.* 2013; cổng GDC), UK Biobank (Sudlow et al., *PLoS Med.* 2015; gen, ảnh, EHR của khoảng nửa triệu người), GTEx (biểu hiện gen theo mô).

#### (6) Âm thanh và video

- **Ví dụ âm thanh:**
  - Phát hiện tiếng thổi tim (murmur): dataset **CirCor DigiScope** (Oliveira et al. 2022), dùng trong PhysioNet Challenge 2022.
  - Tiếng ho để sàng lọc COVID-19: Coswara (Sharma et al. 2020) và nhiều bộ khác.
- **Bài học quan trọng:** Coppock et al. (*Nat. Mach. Intell.* 2024) đánh giá lại trên dữ liệu lớn, có kiểm soát yếu tố gây nhiễu, và thấy bộ phân loại COVID-19 từ âm thanh **không tốt hơn một bảng hỏi triệu chứng đơn giản**. Kết quả tốt trước đó phần lớn do **yếu tố gây nhiễu và sai lệch tuyển chọn**, cùng kiểu với shortcut ở note 4.
- **Ví dụ video:**
  - **EchoNet-Dynamic** (Ouyang et al., *Nature* 2020): video siêu âm tim, đánh giá chức năng tim (phân suất tống máu) theo từng nhịp.
  - **Nội soi đại tràng:** Wang et al. (*Gut* 2019), thử nghiệm ngẫu nhiên tiến cứu, cho thấy hệ thống phát hiện polyp thời gian thực **tăng tỷ lệ phát hiện polyp và u tuyến**. Dataset ảnh nội soi: Kvasir.
  - **Video phẫu thuật:** EndoNet và bộ Cholec80 (Twinanda et al., *IEEE TMI* 2017) nhận dạng giai đoạn phẫu thuật nội soi túi mật.
- **Bẫy:** giọng nói và khuôn mặt là **dữ liệu định danh**; khác micro hoặc khác máy nội soi thì khác phân phối; khung hình liên tiếp rất giống nhau nên phải **chia theo video và theo bệnh nhân**, không chia theo khung hình.

#### Kết hợp nhiều kiểu dữ liệu (đa phương thức)

| Kết hợp | Ví dụ | Liên quan |
|---|---|---|
| Ảnh + bảng | Fundus + tuổi, HbA1c, thời gian mắc đái tháo đường; X-quang ngực + xét nghiệm (MIMIC-CXR với MIMIC-IV) | **Buổi 11 (fusion)**, CĐR G2.4 |
| Ảnh + văn bản | Ảnh + báo cáo: CLIP y khoa, BiomedCLIP, FLAIR | Buổi 11; note 12 |
| Ảnh + omics | Radiogenomics; WSI + biểu hiện gen | Buổi 5 (MGMT) |
| Tín hiệu + bảng | ECG + tuổi, giới | |
| Nhiều loại cùng lúc | Med-PaLM M (văn bản, ảnh, gen) | Note 13 |

Chi tiết các cách fusion (early, intermediate, late) có ở [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md), mục 11.5.



### 15.1.2. Theo nguồn trong bệnh viện

| Loại | Ví dụ | Đặc điểm dữ liệu | Định dạng hay gặp | Mức độ cấu trúc |
|---|---|---|---|---|
| **Nhân khẩu học** | Tuổi, giới, dân tộc, bảo hiểm | Tĩnh, một dòng mỗi bệnh nhân | Bảng (CSV, SQL) | Có cấu trúc |
| **Lần khám / nhập viện** | Ngày vào, ngày ra, khoa, chuyển khoa | Theo đợt điều trị (encounter) | Bảng | Có cấu trúc |
| **Chẩn đoán, thủ thuật** | Đái tháo đường type 2, phẫu thuật tim | Mã ICD, SNOMED CT; gán khi ra viện hoặc khi thanh toán | Bảng mã | Có cấu trúc (mã hóa) |
| **Xét nghiệm** | HbA1c, creatinine, công thức máu | Chuỗi thời gian **không đều**; có đơn vị, khoảng tham chiếu | Bảng dạng dài (long format), mã LOINC | Có cấu trúc. Riêng phần nhận xét kết quả (vi sinh, giải phẫu bệnh) là văn bản tự do |
| **Sinh hiệu** | Nhịp tim, huyết áp, SpO₂, nhiệt độ | Đo dày ở ICU, thưa ở khoa thường | Bảng dạng dài; hoặc tín hiệu liên tục | Có cấu trúc (giá trị rời) hoặc phi cấu trúc (dạng sóng liên tục) |
| **Thuốc** | Kê đơn, cấp phát, truyền dịch | Có liều, đường dùng, thời gian bắt đầu và kết thúc | Bảng; mã thuốc (RxNorm ở Mỹ, ATC của WHO) | Có cấu trúc. Hướng dẫn dùng thuốc thường là văn bản |
| **Văn bản** | Ghi chú lâm sàng, tóm tắt ra viện, **báo cáo chẩn đoán hình ảnh** | Văn bản tự do, viết tắt, phủ định | TXT, trường văn bản trong cơ sở dữ liệu; HL7 CDA | **Phi cấu trúc**. Báo cáo theo mẫu thì bán cấu trúc |
| **Ảnh y khoa** | CT, MRI, X-quang, fundus, WSI | Ma trận điểm ảnh rất lớn | DICOM, NIfTI, PNG (note 2) | **Phi cấu trúc** (điểm ảnh) cộng bán cấu trúc (header DICOM) |
| **Tín hiệu sinh lý** | ECG, EEG, đường huyết liên tục, dạng sóng ICU | Tần số lấy mẫu cao (100–1.000 Hz), nhiều kênh | WFDB, EDF/EDF+, DICOM Waveform, HDF5 | **Phi cấu trúc** (dạng sóng) cộng header có cấu trúc |
| **Dữ liệu gen** | Giải trình tự, biến thể | Rất lớn; cần quy trình xử lý riêng | FASTQ, BAM/CRAM, VCF | FASTQ/BAM gần như phi cấu trúc; VCF bán cấu trúc |
| **Bệnh nhân tự báo cáo** | Thang điểm đau, bảng câu hỏi | Chủ quan, thiếu nhiều | Bảng | Có cấu trúc (câu chọn) hoặc phi cấu trúc (câu trả lời mở) |
| **Âm thanh, video** | Đọc báo cáo bằng giọng nói, video nội soi, cine siêu âm | Dung lượng lớn, theo thời gian | WAV/MP3, MP4, DICOM multi-frame | Phi cấu trúc |
| **Tài liệu scan** | Giấy chuyển viện, kết quả từ nơi khác, đơn thuốc viết tay | Ảnh chụp văn bản | PDF, JPEG | Phi cấu trúc; cần OCR trước |

### 15.1.3. Theo mức độ cấu trúc

| | **Có cấu trúc** (structured) | **Bán cấu trúc** (semi-structured) | **Phi cấu trúc** (unstructured) |
|---|---|---|---|
| Định nghĩa | Theo **lược đồ cố định**: hàng và cột, kiểu dữ liệu rõ, thường có mã chuẩn | Có **thẻ hoặc khóa** đánh dấu từng phần, nhưng lược đồ linh hoạt, có thể lồng nhau, có thể chứa văn bản tự do bên trong | **Không có lược đồ** mà máy hiểu trực tiếp |
| Ví dụ y khoa | Bảng nhân khẩu học; mã ICD-10; kết quả xét nghiệm có mã LOINC; sinh hiệu theo giờ; danh sách thuốc; nhãn DR 0–4 trong file CSV của dataset | Tin nhắn HL7 v2; FHIR JSON; HL7 CDA (XML); **header DICOM**; XML thanh toán BHYT (QĐ 130); báo cáo theo mẫu (BI-RADS, DICOM SR); file VCF | **Ghi chú lâm sàng tự do**; báo cáo đọc phim viết tự do; **điểm ảnh** CT, MRI, fundus, WSI; dạng sóng ECG/EEG; ghi âm; video; tài liệu scan, chữ viết tay |
| Lưu ở đâu | Cơ sở dữ liệu quan hệ (SQL), CSV, Parquet | JSON, XML, cơ sở dữ liệu tài liệu, header file | File nhị phân, trường văn bản dài, PACS |
| Máy truy vấn được? | Có, ngay lập tức (SQL) | Có, sau khi phân tích cú pháp (parse) | Không, phải **trích xuất** trước |
| Mô hình ML phù hợp | Logistic regression, Random Forest, gradient boosting; MLP; TabPFN (`docs/11`) | Làm phẳng thành bảng, rồi dùng như dữ liệu có cấu trúc; phần văn bản bên trong xử lý như phi cấu trúc | Ảnh: CNN, ViT, foundation model (buổi 4–6, 11). Văn bản: BERT, LLM (note 12, 13). Tín hiệu: CNN 1D, Transformer |
| Điểm mạnh | Dễ phân tích, dễ chia sẻ, dễ kiểm tra chất lượng | Linh hoạt, giữ được ngữ cảnh và quan hệ | **Giàu thông tin nhất**: sắc thái, suy luận của bác sĩ, chi tiết hình ảnh |
| Điểm yếu | Mất sắc thái; mã chọn cho thanh toán có thể sai lệch lâm sàng | Mỗi hệ thống dùng một kiểu; cần chuyển đổi | Khó xử lý; ẩn danh khó; tốn tài nguyên |
| Buổi học | 3 (ML truyền thống), 11 (fusion) | 2 (DICOM), 11 | 2–6, 10–12 |

#### Ví dụ cụ thể (dữ liệu tự tạo để minh họa, không phải bệnh nhân thật)

**(a) Có cấu trúc: bảng xét nghiệm và nhãn dataset.**

```
subject_id | charttime        | loinc  | test        | value | unit  | flag
P001       | 2026-12-20 08:30 | 4548-4 | HbA1c       | 7.2   | %     | H
P001       | 2026-12-20 08:30 | 2160-0 | Creatinine  | 1.1   | mg/dL |

image_id     | patient_id | eye   | dr_grade_icdr | dme | camera
P001_OD_01   | P001       | right | 2             | 0   | Canon CR-2
P001_OS_01   | P001       | left  | 1             | 0   | Canon CR-2
```

Bảng nhãn của dataset ảnh (như file CSV của BRSET) cũng là dữ liệu có cấu trúc. Cột `patient_id` là thứ giúp **chia theo bệnh nhân**.

**(b) Bán cấu trúc: tin nhắn HL7 v2 trả kết quả xét nghiệm.**

```
MSH|^~\&|LAB|HOSP_A|EHR|HOSP_A|20261220083000||ORU^R01|MSG0001|P|2.5
PID|1||P001^^^HOSP_A^MR||NGUYEN^VAN A||19700101|M
OBR|1||LAB789|4548-4^Hemoglobin A1c^LN
OBX|1|NM|4548-4^Hemoglobin A1c^LN||7.2|%|4.0-5.6|H|||F
```

Mỗi dòng là một *segment* (MSH: thông tin tin nhắn, PID: bệnh nhân, OBR: chỉ định, OBX: kết quả). Các trường phân tách bằng `|`, thành phần con bằng `^`. Cấu trúc có, nhưng mỗi bệnh viện có thể dùng trường theo cách riêng. FHIR JSON (ví dụ ở mục 15.3) là phiên bản hiện đại của cùng thông tin này.

**(c) Bán cấu trúc và phi cấu trúc trong cùng một file: DICOM.**

```
(0008,0060) Modality                    CS: 'CR'
(0018,5101) View Position               CS: 'PA'
(0010,0010) Patient's Name              PN: 'NGUYEN^VAN A'      ← PHI, phải ẩn danh
(0010,1010) Patient's Age               AS: '056Y'
(0028,0030) Pixel Spacing               DS: [0.139, 0.139]
(0008,0070) Manufacturer                LO: 'VendorX'
(7FE0,0010) Pixel Data                  OW: <2.500 × 2.048 giá trị>   ← phi cấu trúc
```

Header là bán cấu trúc: mỗi thẻ (tag) có mã, kiểu và giá trị. Phần `Pixel Data` là phi cấu trúc. Lưu ý: `View Position` (PA hay AP) và `Manufacturer` là **có cấu trúc và có thể thành shortcut** (note 4, note 14).

**(d) Phi cấu trúc: ghi chú lâm sàng tự do.**

```
BN nam 56t, ĐTĐ type 2 ~10 năm, THA. Đường huyết kiểm soát kém, HbA1c gần nhất 7.2%.
Than nhìn mờ mắt P 2 tháng nay. Không đau mắt. Đã khám mắt 1 lần năm ngoái, ko rõ kq.
Khám: TL MP 6/12, MT 6/9. Soi đáy mắt: vi phình mạch và xuất huyết chấm rải rác 2 mắt,
không thấy tân mạch. Chuyển khám chuyên khoa mắt.
```

Thông tin rất giàu (thời gian mắc bệnh, triệu chứng, kết quả khám) nhưng máy không đọc trực tiếp được. Các khó khăn điển hình: **viết tắt** (BN, ĐTĐ, THA, TL, MP/MT), **phủ định** ("không thấy tân mạch", "không đau mắt"), **không chắc chắn** ("ko rõ kq"), **thời gian tương đối** ("2 tháng nay", "năm ngoái"), lỗi gõ, và **trộn ngôn ngữ**. Với văn bản tiếng Việt còn có thêm vấn đề gõ không dấu.

**(e) Báo cáo đọc phim: tự do và theo mẫu.**

*Viết tự do (phi cấu trúc):*

```
Phim ngực thẳng PA. Bóng tim không to. Không thấy tràn khí màng phổi.
Mờ nhẹ đáy phổi phải, theo dõi viêm phổi, đề nghị đối chiếu lâm sàng.
```

*Theo mẫu (bán cấu trúc), ví dụ báo cáo tuyến vú theo BI-RADS:*

```
Mật độ vú: C (mô dày không đồng nhất)
Vú phải: Khối 12 mm, 1/4 trên ngoài, bờ không đều
Vú trái: Không có bất thường
Phân loại BI-RADS: Vú phải 4; Vú trái 1
Khuyến nghị: Sinh thiết vú phải
```

Báo cáo theo mẫu giúp **trích nhãn dễ và chính xác hơn** nhiều. Đó là lý do VinDr-Mammo có nhãn BI-RADS và mật độ vú cho từng vú (note 9). Các hội chẩn đoán hình ảnh cũng khuyến nghị báo cáo có cấu trúc (ESR 2018; Schwartz et al. 2011).

**(f) Phi cấu trúc: ảnh và tín hiệu.**

- Ảnh fundus là mảng khoảng 2.000 × 2.000 × 3 giá trị. Thông tin như "có vi phình mạch" nằm ẩn trong điểm ảnh.
- ECG 12 đạo trình trong 10 giây ở 500 Hz là 12 × 5.000 giá trị (như PTB-XL).

#### Chuyển phi cấu trúc thành có cấu trúc

Phần lớn công việc AI y khoa là **biến dữ liệu phi cấu trúc thành thông tin có cấu trúc**:

| Từ | Thành | Cách làm | Ví dụ trong repo |
|---|---|---|---|
| Báo cáo X-quang tự do | 14 nhãn bệnh | Luật (CheXpert labeler, NegBio) hoặc BERT (CheXbert) | note 12, 13 |
| Ghi chú lâm sàng | Chẩn đoán, thuốc, mốc thời gian | Trích xuất thông tin (NER, trích quan hệ), BERT y khoa, LLM | Wang et al. 2018; note 12 |
| Ảnh | Nhãn, mask, đặc trưng số | Radiomics, CNN, foundation model | buổi 3–6, 11 |
| Ảnh | Đặc trưng do người định nghĩa (số vi phình mạch, tỷ lệ lõm/đĩa) | Phát hiện hoặc phân đoạn rồi đếm, đo | note 13 |
| Tín hiệu | Nhịp tim, khoảng QT, nhãn nhịp | Xử lý tín hiệu, CNN 1D | mục 15.4 |
| Tài liệu scan | Văn bản | OCR, rồi NLP | |

**Ngược lại**, mô hình fusion ở buổi 11 thường kết hợp **cả hai**: đặc trưng ảnh (từ dữ liệu phi cấu trúc) với tuổi, HbA1c, thời gian mắc bệnh (dữ liệu có cấu trúc).

#### Bẫy theo từng loại

- **Có cấu trúc không có nghĩa là chính xác.** Mã ICD chọn cho thanh toán; giá trị thiếu không ngẫu nhiên; đơn vị khác nhau giữa các nguồn (mục 15.6).
- **Bán cấu trúc dễ bị làm phẳng sai.** Một bệnh nhân có nhiều `Observation` cùng mã; trường bị bỏ trống thay vì có giá trị "không".
- **Phi cấu trúc khó ẩn danh nhất:** tên, ngày, địa điểm lẫn trong câu; trên ảnh có thể có chữ "in cháy" (burned-in) ghi tên bệnh nhân.
- **Nhãn trích từ dữ liệu phi cấu trúc có nhiễu.** Mô hình học cả lỗi của bộ trích xuất.
- **Trích xuất tự động phải làm trên tập train và được kiểm định riêng**, không dùng thông tin của tập test để tinh chỉnh bộ trích xuất.

## 15.2. Dữ liệu bảng: dạng rộng và dạng dài

Dữ liệu EHR gốc gần như luôn ở **dạng dài** (long format, còn gọi là dạng sự kiện): mỗi dòng là **một lần đo**.

```
subject_id | charttime           | itemid | label       | value | unit
10001      | 2150-03-01 08:00    | 50912  | Creatinine  | 1.2   | mg/dL
10001      | 2150-03-01 20:00    | 50912  | Creatinine  | 1.5   | mg/dL
10001      | 2150-03-02 08:00    | 50971  | Potassium   | 4.1   | mEq/L
```

Mô hình ML thường cần **dạng rộng** (wide format): mỗi dòng là một bệnh nhân hoặc một cửa sổ thời gian, mỗi cột là một đặc trưng.

```
subject_id | creatinine_last_24h | creatinine_max_24h | potassium_last_24h | ...
10001      | 1.5                 | 1.5                | 4.1                | ...
```

**Chuyển từ dạng dài sang dạng rộng** đòi hỏi các quyết định thiết kế ảnh hưởng trực tiếp đến kết quả:

| Quyết định | Ví dụ | Bẫy |
|---|---|---|
| **Thời điểm dự đoán** (prediction time) | Dự đoán lúc 24 giờ sau nhập viện | Chỉ được dùng dữ liệu **trước** thời điểm này |
| **Cửa sổ quan sát** | 24 giờ đầu | Bệnh nhân nằm viện ngắn hơn cửa sổ thì sao? |
| **Cách gộp** | Giá trị cuối, min, max, trung bình, số lần đo | **Số lần đo cũng là thông tin**, vì bác sĩ cho xét nghiệm nhiều hơn khi lo lắng |
| **Xử lý thiếu** | Điền giá trị cuối, điền trung vị, thêm cột "có đo hay không" | Thiếu **không ngẫu nhiên** (mục 15.6) |
| **Đơn vị** | Glucose mg/dL và mmol/L | Trộn đơn vị giữa các bệnh viện; cần chuẩn hóa |

---

## 15.3. Chuẩn lưu trữ và trao đổi

### (a) Chuẩn trao đổi giữa các hệ thống

| Chuẩn | Năm, tổ chức | Định dạng | Dùng để | Ghi chú cho người làm AI |
|---|---|---|---|---|
| **HL7 v2** | Từ cuối thập niên 1980, HL7 International | Văn bản phân tách bằng ký tự `\|` và `^`, chia theo *segment* (MSH, PID, OBX…) | Gửi tin nhắn giữa các hệ thống trong bệnh viện: kết quả xét nghiệm, nhập viện, chỉ định | Vẫn phổ biến nhất trong bệnh viện; khó đọc; mỗi bệnh viện dùng một kiểu |
| **HL7 CDA** | HL7 | XML | **Tài liệu lâm sàng** có cấu trúc: tóm tắt ra viện, kết quả | Phần văn bản người đọc được kèm phần mã hóa máy đọc được |
| **HL7 FHIR** | HL7, bản R4 (2019) phổ biến nhất, sau đó R5 | **JSON** hoặc XML qua **REST API**. Đơn vị dữ liệu là *Resource*: `Patient`, `Observation`, `Condition`, `MedicationRequest`, `ImagingStudy`… | Trao đổi dữ liệu hiện đại; ứng dụng chạy trên EHR (SMART on FHIR, Mandel et al. 2016) | Chuẩn nên biết nhất nếu muốn triển khai mô hình vào bệnh viện |
| **DICOM** | NEMA | Nhị phân, header dạng tag | Ảnh, kèm cả báo cáo có cấu trúc (DICOM SR) và dạng sóng (DICOM Waveform) | `docs/06`, buổi 2 |

**Ví dụ một FHIR `Observation`** (rút gọn, minh họa cấu trúc):

```json
{
  "resourceType": "Observation",
  "status": "final",
  "code": { "coding": [{ "system": "http://loinc.org", "code": "4548-4",
                         "display": "Hemoglobin A1c/Hemoglobin.total in Blood" }] },
  "subject": { "reference": "Patient/123" },
  "effectiveDateTime": "2026-12-20T08:30:00+07:00",
  "valueQuantity": { "value": 7.2, "unit": "%", "system": "http://unitsofmeasure.org", "code": "%" }
}
```

Mỗi giá trị đều đi kèm **mã chuẩn** (LOINC), **đơn vị chuẩn** (UCUM), **thời gian có múi giờ**, và liên kết tới bệnh nhân. Đây là những thứ CSV thường bỏ mất.

### (b) Mô hình dữ liệu chung cho nghiên cứu (common data model)

Dùng để **gộp dữ liệu nhiều bệnh viện** về cùng một cấu trúc, nhờ đó một đoạn code phân tích chạy được ở nhiều nơi.

| Mô hình | Tổ chức | Cấu trúc | Ghi chú |
|---|---|---|---|
| **OMOP CDM** | OHDSI (Hripcsak et al. 2015) | Các bảng chuẩn: `person`, `visit_occurrence`, `condition_occurrence`, `drug_exposure`, `measurement`, `observation`… Mã hóa theo bộ từ vựng chuẩn của OMOP (chủ yếu SNOMED CT, RxNorm, LOINC) | Phổ biến nhất cho nghiên cứu quan sát đa trung tâm; có công cụ phân tích chung |
| **i2b2** | Murphy et al. 2010 | Mô hình dạng "star schema" quanh bảng sự kiện | Truy vấn cohort trong bệnh viện |
| **openEHR** | openEHR Foundation | Mô hình hai tầng: mô hình tham chiếu cộng *archetype* định nghĩa khái niệm lâm sàng | Thiết kế EHR lâu dài |
| **CDISC SDTM / ADaM** | CDISC | Bảng theo "domain" (DM nhân khẩu, AE biến cố bất lợi, LB xét nghiệm…) | **Thử nghiệm lâm sàng**; FDA yêu cầu cho hồ sơ thuốc |
| **MEDS** (*Medical Event Data Standard*) | Cộng đồng nghiên cứu ML, 2024 | Mỗi sự kiện là bộ tối thiểu (mã bệnh nhân, thời gian, mã sự kiện, giá trị tùy chọn), lưu bằng Parquet | Chuẩn gọn **dành riêng cho ML** trên EHR. Không thay thế OMOP hay FHIR mà chuyển đổi được từ chúng. Có benchmark MEDS-DEV và công cụ MEDS-Tab |

### (c) Định dạng file khi làm ML

| Định dạng | Ưu điểm | Nhược điểm |
|---|---|---|
| CSV / CSV.gz | Đơn giản, đọc được bằng mọi công cụ. MIMIC phát hành dạng này | Không có kiểu dữ liệu, chậm với file lớn, dễ lỗi định dạng ngày |
| **Parquet** | Lưu theo cột, nén tốt, giữ kiểu dữ liệu, đọc nhanh (pandas, polars, DuckDB) | Không mở bằng trình soạn thảo văn bản |
| SQL (PostgreSQL, BigQuery, DuckDB) | Truy vấn và nối bảng mạnh. MIMIC có sẵn trên BigQuery | Cần cài đặt cơ sở dữ liệu |
| JSON (FHIR), XML (CDA, XML BHYT Việt Nam) | Giữ cấu trúc lồng nhau | Phải "làm phẳng" trước khi đưa vào mô hình |
| HDF5 | Mảng lớn: tín hiệu, đặc trưng | Không hợp với dữ liệu bảng quan hệ |

---

## 15.4. Tín hiệu sinh lý

| Định dạng | Dùng cho | Cấu trúc | Công cụ |
|---|---|---|---|
| **WFDB** (PhysioNet) | ECG, dạng sóng ICU | File `.hea` (header dạng văn bản: số kênh, tần số lấy mẫu, đơn vị) + `.dat` (tín hiệu nhị phân) + `.atr` (chú thích như nhịp, nhãn) | Thư viện Python `wfdb` |
| **EDF / EDF+** (Kemp et al. 1992, 2003) | **EEG**, giấc ngủ | Header cố định cộng các bản ghi dữ liệu. EDF+ có thêm chú thích theo thời gian | `mne`, `pyedflib` |
| DICOM Waveform | ECG từ máy hiện đại | Theo chuẩn DICOM | `pydicom` |
| SCP-ECG, HL7 aECG (XML) | ECG 12 đạo trình | Chuẩn riêng cho ECG | Công cụ chuyên dụng |

**Ví dụ dataset:** PTB-XL (Wagner et al., *Sci. Data* 2020) có 21.837 ECG 12 đạo trình theo bài báo gốc (các phiên bản sau trên PhysioNet có thể chênh lệch vài chục bản ghi), mỗi bản 10 giây, định dạng WFDB, có sẵn cách chia 10 fold theo bệnh nhân.

**Lưu ý:** tín hiệu từ các máy khác nhau có **tần số lấy mẫu, đơn vị và bộ lọc phần cứng** khác nhau. Đây là domain shift của tín hiệu, tương tự khác máy chụp với ảnh.

## 15.5. Dữ liệu gen (giới thiệu)

| Định dạng | Chứa gì |
|---|---|
| FASTA / **FASTQ** (Cock et al. 2010) | Trình tự; FASTQ có thêm điểm chất lượng cho từng base |
| **SAM / BAM / CRAM** (Li et al. 2009) | Đoạn đọc đã gióng (align) lên hệ gen tham chiếu |
| **VCF** (Danecek et al. 2011) | Biến thể di truyền so với hệ gen tham chiếu |

Dữ liệu gen nằm ngoài phạm vi chính của môn, nhưng xuất hiện trong mô hình đa phương thức (ví dụ Med-PaLM M có dữ liệu gen, note 13).

---

## 15.6. Những điểm đặc thù cần hiểu trước khi dùng dữ liệu lâm sàng

### (a) Thời gian và rò rỉ theo thời gian

- **Mọi đặc trưng phải có sẵn trước thời điểm dự đoán.** Ví dụ rò rỉ: dùng mã chẩn đoán ICD (thường gán **khi ra viện**) để dự đoán bệnh ngay khi nhập viện.
- **Thời điểm ghi nhận khác thời điểm đo.** Một xét nghiệm có thời điểm lấy mẫu, thời điểm có kết quả và thời điểm nhập vào hệ thống. Chỉ thời điểm **có kết quả** mới là lúc bác sĩ, và mô hình, được biết giá trị đó.
- **Báo cáo chẩn đoán hình ảnh được viết sau khi xem ảnh.** Dùng báo cáo làm đầu vào cho mô hình chẩn đoán từ ảnh là rò rỉ nhãn (note 12).

### (b) Thiếu dữ liệu không ngẫu nhiên

- Xét nghiệm được chỉ định **vì bác sĩ nghi ngờ**. Chỉ riêng việc "có xét nghiệm hay không" đã mang thông tin về bệnh. Agniel et al. (*BMJ* 2018) cho thấy **thời điểm và tần suất xét nghiệm** dự đoán sống còn tốt hơn chính giá trị xét nghiệm.
- Hệ quả: mô hình có thể học **hành vi của bác sĩ** thay vì sinh lý bệnh, và hỏng khi quy trình chỉ định xét nghiệm thay đổi.
- Cách làm: thêm cột chỉ báo "có đo" (missing indicator); báo cáo tỷ lệ thiếu theo từng biến; thử độ nhạy của kết quả với các cách điền khác nhau (Wells et al. 2013).

### (c) Ẩn danh

- **HIPAA Safe Harbor** (Mỹ) liệt kê **18 loại định danh** phải xóa, gồm tên, ngày (trừ năm), địa chỉ chi tiết, số điện thoại, mã hồ sơ, ảnh khuôn mặt… Trang HHS trả về lỗi 403 khi kiểm tự động, cần mở bằng trình duyệt.
- **MIMIC dịch ngày (date shifting):** mọi ngày của một bệnh nhân bị dịch ngẫu nhiên vào **tương lai** cùng một khoảng (tính theo ngày), nên khoảng thời gian giữa các sự kiện vẫn đúng. Vì vậy dữ liệu MIMIC có năm kiểu "2150" (như ví dụ ở 15.2). Hệ quả: **không suy ra được mùa trong năm hay năm thực**, nên không chia train/test theo thời gian thực một cách chính xác (MIMIC-IV cung cấp nhóm năm gần đúng `anchor_year_group` cho mục đích này).
- **Văn bản tự do** khó ẩn danh nhất: tên, ngày, địa điểm nằm lẫn trong câu.

### (d) Dữ liệu là sản phẩm của quy trình chăm sóc

- Mã ICD được chọn cho **thanh toán**, không hoàn toàn phản ánh lâm sàng (note 14).
- Cùng một khái niệm có thể nằm ở nhiều bảng với nhiều mã, ví dụ nhịp tim đo bằng máy và đo tay.
- Đơn vị, khoảng tham chiếu và quy trình thay đổi theo thời gian và theo bệnh viện.

---

## 15.7. Ví dụ dataset lâm sàng công khai

| Dataset | Nội dung | Cấu trúc | Truy cập |
|---|---|---|---|
| **MIMIC-IV** (Johnson et al., *Sci. Data* 2023), phiên bản hiện tại **3.1** | Bệnh nhân ICU và cấp cứu tại Beth Israel Deaconess Medical Center (Boston), giai đoạn 2008–2022. Hơn 65.000 bệnh nhân ICU và hơn 200.000 bệnh nhân cấp cứu | Chia theo **module**: `hosp` (`patients`, `admissions`, `transfers`, `labevents`, `d_labitems`, `microbiologyevents`, thuốc, chẩn đoán…), `icu` (`icustays`, `chartevents`, `d_items`…); thêm các module ED, ghi chú, liên kết với MIMIC-CXR. File CSV.gz; có trên BigQuery | PhysioNet **credentialed** (CITI và DUA), như MIMIC-CXR và BRSET |
| MIMIC-III (Johnson et al., *Sci. Data* 2016) | Bản trước, ICU 2001–2012 | Một schema chung | Credentialed |
| **eICU-CRD** (Pollard et al., *Sci. Data* 2018) | ICU từ nhiều bệnh viện ở Mỹ | Đa trung tâm, hợp để **kiểm định ngoài** cho mô hình train trên MIMIC | Credentialed |
| PTB-XL | ECG 12 đạo trình | WFDB | PhysioNet (mở) |

**Liên kết với dữ liệu ảnh:** MIMIC-CXR có cùng `subject_id` với MIMIC-IV, nên **ghép được ảnh X-quang ngực với xét nghiệm, sinh hiệu và ghi chú**. Đây là nguồn dữ liệu phổ biến cho fusion ảnh–lâm sàng (buổi 11). Với hướng D1, BRSET và mBRSET có metadata lâm sàng (tuổi, giới, bệnh kèm) ngay trong file nhãn ([`docs/08-dataset.md`](../../docs/08-dataset.md)).

---

## 15.8. Bối cảnh Việt Nam

| Văn bản | Nội dung | Trạng thái (theo nguồn thứ cấp, cần đối chiếu văn bản gốc) |
|---|---|---|
| **Thông tư 13/2025/TT-BYT** (Bộ Y tế, 06/06/2025) | Hướng dẫn triển khai **hồ sơ bệnh án điện tử**. Thay thế Thông tư 46/2018/TT-BYT | Hiệu lực từ 21/07/2025. Bệnh viện phải hoàn thành chậm nhất 30/09/2025; các cơ sở khám chữa bệnh khác chậm nhất 31/12/2026 |
| **Quyết định 130/QĐ-BYT** (18/01/2023) | **Chuẩn và định dạng dữ liệu đầu ra** phục vụ quản lý, giám định và thanh toán chi phí khám chữa bệnh BHYT. Dữ liệu mô tả bằng **XML, mã hóa UTF-8**. Thay thế Quyết định 4210/QĐ-BYT (2017) | Đã được sửa đổi, bổ sung bởi các quyết định sau (3176/QĐ-BYT, 4750/QĐ-BYT). Mốc dừng nhận dữ liệu theo chuẩn 4210 khác nhau giữa các nguồn |

**Ý nghĩa cho nghiên cứu:** dữ liệu khám chữa bệnh ở Việt Nam thường đi qua chuẩn **XML thanh toán BHYT**, với chẩn đoán mã hóa theo ICD-10. Nếu nhóm có cơ hội làm với dữ liệu bệnh viện trong nước, cấu trúc này quyết định những biến nào có sẵn. Dữ liệu dạng này phục vụ **thanh toán**, nên có cùng hạn chế với mã ICD đã nêu ở mục 15.6(d).

---

## 15.9. Checklist khi nhận một bộ dữ liệu lâm sàng

- [ ] Có **từ điển dữ liệu** (data dictionary) không? Mỗi cột nghĩa là gì, đơn vị gì, lấy từ đâu?
- [ ] Có mã bệnh nhân để **chia theo bệnh nhân** không? Có mã lần khám không?
- [ ] Mỗi biến có **dấu thời gian** không? Thời điểm dự đoán là khi nào? Biến nào chỉ có sau thời điểm đó?
- [ ] Tỷ lệ thiếu theo từng biến; thiếu có liên quan đến nhãn không?
- [ ] Đơn vị có thống nhất giữa các nguồn không?
- [ ] Nhãn lấy từ đâu: mã ICD, xét nghiệm, ghi chú, hay bác sĩ gán lại?
- [ ] Đã ẩn danh đến mức nào? Có dịch ngày không?
- [ ] License và DUA cho phép làm gì (ví dụ PhysioNet cấm chia sẻ lại dữ liệu và cấm gửi dữ liệu vào dịch vụ bên ngoài như API của LLM)?
- [ ] Ghi tất cả vào **data card** của đồ án ([`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md), buổi 2).

---

## 15.10. Liên kết trong repo

- Định dạng ảnh: [`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md); [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 2.
- Mã thuật ngữ: [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md), mục H.
- Fusion ảnh và dữ liệu bảng (code đã chạy): [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md), mục 11.5.
- Paper vision–tabular gần đây (thiếu modality, TabPFN): [`docs/11-cap-nhat-novelty-venue.md`](../../docs/11-cap-nhat-novelty-venue.md).
- BERT y khoa cho ghi chú lâm sàng: [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md).

## 15.11. Tài liệu bổ sung

**Dataset và kho dữ liệu.**

| Tài liệu | Link |
|---|---|
| Johnson A.E.W. et al., "MIMIC-IV, a freely accessible electronic health record dataset," *Sci. Data* 10:1 (2023) | <https://doi.org/10.1038/s41597-022-01899-x> |
| PhysioNet: MIMIC-IV (v3.1) | <https://physionet.org/content/mimiciv/> |
| MIMIC documentation | <https://mimic.mit.edu/> |
| Johnson A.E.W. et al., "MIMIC-III, a freely accessible critical care database," *Sci. Data* 3:160035 (2016) | <https://doi.org/10.1038/sdata.2016.35> |
| Pollard T.J. et al., "The eICU Collaborative Research Database," *Sci. Data* 5:180178 (2018) | <https://doi.org/10.1038/sdata.2018.178> |
| PhysioNet: eICU-CRD | <https://physionet.org/content/eicu-crd/> |
| Goldberger A.L. et al., "PhysioBank, PhysioToolkit, and PhysioNet," *Circulation* 101 (2000) | <https://doi.org/10.1161/01.CIR.101.23.e215> |
| Wagner P. et al., "PTB-XL, a large publicly available electrocardiography dataset," *Sci. Data* 7:154 (2020) | <https://doi.org/10.1038/s41597-020-0495-6> |

**Chuẩn trao đổi và mô hình dữ liệu.**

| Tài liệu | Link |
|---|---|
| HL7 FHIR (đặc tả hiện hành) | <https://www.hl7.org/fhir/> |
| Mandel J.C. et al., "SMART on FHIR: a standards-based, interoperable apps platform for electronic health records," *JAMIA* 23:899–908 (2016) | <https://doi.org/10.1093/jamia/ocv189> |
| HL7 v2 (trang sản phẩm) | <https://www.hl7.org/implement/standards/product_brief.cfm?product_id=185> |
| HL7 CDA (trang sản phẩm) | <https://www.hl7.org/implement/standards/product_brief.cfm?product_id=7> |
| OMOP Common Data Model (OHDSI) | <https://ohdsi.github.io/CommonDataModel/> |
| Hripcsak G. et al., "Observational Health Data Sciences and Informatics (OHDSI): Opportunities for Observational Researchers," *Stud. Health Technol. Inform.* (2015) | <https://doi.org/10.3233/978-1-61499-564-7-574> |
| Murphy S.N. et al., "Serving the enterprise and beyond with informatics for integrating biology and the bedside (i2b2)," *JAMIA* 17:124–130 (2010) | <https://doi.org/10.1136/jamia.2009.000893> |
| openEHR | <https://www.openehr.org/> |
| CDISC SDTM | <https://www.cdisc.org/standards/foundational/sdtm> |
| MEDS: Medical Event Data Standard (GitHub). Theo thông báo của Columbia, bài chính đăng trên *NEJM AI*; chưa tìm được DOI | <https://github.com/Medical-Event-Data-Standard> |
| Apache Parquet | <https://parquet.apache.org/> |

**Tín hiệu và dữ liệu gen.**

| Tài liệu | Link |
|---|---|
| Kemp B. et al., "A simple format for exchange of digitized polygraphic recordings" (EDF), *Electroencephalogr. Clin. Neurophysiol.* 82:391–393 (1992) | <https://doi.org/10.1016/0013-4694(92)90009-7> |
| Kemp B. & Olivan J., "European data format 'plus' (EDF+)," *Clin. Neurophysiol.* 114:1755–1761 (2003) | <https://doi.org/10.1016/S1388-2457(03)00123-8> |
| EDF+ (trang chính thức) | <https://www.edfplus.info/> |
| WFDB Python (tài liệu; trả về lỗi 429 khi kiểm, do giới hạn tần suất truy cập) | <https://wfdb.readthedocs.io/> |
| Cock P.J.A. et al., "The Sanger FASTQ file format…," *Nucleic Acids Res.* 38:1767–1771 (2010) | <https://doi.org/10.1093/nar/gkp1137> |
| Li H. et al., "The Sequence Alignment/Map format and SAMtools," *Bioinformatics* 25:2078–2079 (2009) | <https://doi.org/10.1093/bioinformatics/btp352> |
| Danecek P. et al., "The variant call format and VCFtools," *Bioinformatics* 27:2156–2158 (2011) | <https://doi.org/10.1093/bioinformatics/btr330> |
| HTS format specifications (SAM/BAM/CRAM/VCF) | <https://samtools.github.io/hts-specs/> |

**Sáu kiểu dữ liệu: bài báo ví dụ.**

| Kiểu | Tài liệu | Link |
|---|---|---|
| Bảng | Chen T. & Guestrin C., "XGBoost," KDD 2016, tr. 785–794 | <https://doi.org/10.1145/2939672.2939785> |
| Bảng | Grinsztajn L. et al., "Why do tree-based models still outperform deep learning on tabular data?," NeurIPS 2022, arXiv 2207.08815 | <https://arxiv.org/abs/2207.08815> |
| Bảng | Gorishniy Y. et al., "Revisiting Deep Learning Models for Tabular Data" (FT-Transformer), arXiv 2106.11959 | <https://arxiv.org/abs/2106.11959> |
| Bảng | Hollmann N. et al., "Accurate predictions on small data with a tabular foundation model" (TabPFN), *Nature* 637:319–326 (2025) | <https://doi.org/10.1038/s41586-024-08328-6> |
| Bảng (chuỗi thời gian) | Che Z. et al., "Recurrent Neural Networks for Multivariate Time Series with Missing Values" (GRU-D), *Sci. Rep.* 8:6085 (2018) | <https://doi.org/10.1038/s41598-018-24271-9> |
| Tín hiệu | Hannun A.Y. et al., "Cardiologist-level arrhythmia detection and classification in ambulatory electrocardiograms using a deep neural network," *Nat. Med.* 25:65–69 (2019) | <https://doi.org/10.1038/s41591-018-0268-3> |
| Tín hiệu | Attia Z.I. et al., "An artificial intelligence-enabled ECG algorithm for the identification of patients with atrial fibrillation during sinus rhythm," *Lancet* 394:861–867 (2019) | <https://doi.org/10.1016/S0140-6736(19)31721-0> |
| Tín hiệu | Perez M.V. et al., "Large-Scale Assessment of a Smartwatch to Identify Atrial Fibrillation," *NEJM* 381:1909–1917 (2019) | <https://doi.org/10.1056/NEJMoa1901183> |
| Omics | Weinstein J.N. et al. (TCGA Research Network), "The Cancer Genome Atlas Pan-Cancer analysis project," *Nat. Genet.* 45:1113–1120 (2013) | <https://doi.org/10.1038/ng.2764> |
| Omics | Sudlow C. et al., "UK Biobank," *PLoS Med.* 12:e1001779 (2015) | <https://doi.org/10.1371/journal.pmed.1001779> |
| Omics | Poplin R. et al., "A universal SNP and small-indel variant caller using deep neural networks" (DeepVariant), *Nat. Biotechnol.* 36:983–987 (2018) | <https://doi.org/10.1038/nbt.4235> |
| Omics | Cui H. et al., "scGPT," *Nat. Methods* 21:1470–1480 (2024) | <https://doi.org/10.1038/s41592-024-02201-0> |
| Omics (riêng tư) | Gymrek M. et al., "Identifying Personal Genomes by Surname Inference," *Science* 339:321–324 (2013) | <https://doi.org/10.1126/science.1229566> |
| Âm thanh | Oliveira J. et al., "The CirCor DigiScope Dataset," *IEEE JBHI* 26:2524–2535 (2022) | <https://doi.org/10.1109/JBHI.2021.3137048> |
| Âm thanh | Sharma N. et al., "Coswara," arXiv 2005.10548 (2020) | <https://arxiv.org/abs/2005.10548> |
| Âm thanh | Coppock H. et al., "Audio-based AI classifiers show no evidence of improved COVID-19 screening over simple symptoms checkers," *Nat. Mach. Intell.* 6:229–242 (2024) | <https://doi.org/10.1038/s42256-023-00773-8> |
| Video | Ouyang D. et al., "Video-based AI for beat-to-beat assessment of cardiac function" (EchoNet-Dynamic), *Nature* 580:252–256 (2020) | <https://doi.org/10.1038/s41586-020-2145-8> |
| Video | Wang P. et al., "Real-time automatic detection system increases colonoscopic polyp and adenoma detection rates," *Gut* 68:1813–1819 (2019) | <https://doi.org/10.1136/gutjnl-2018-317500> |
| Video | Twinanda A.P. et al., "EndoNet: A Deep Architecture for Recognition Tasks on Laparoscopic Videos," *IEEE TMI* 36:86–97 (2017) | <https://doi.org/10.1109/TMI.2016.2593957> |
| Video | Pogorelov K. et al., "KVASIR," ACM MMSys 2017, tr. 164–169 | <https://doi.org/10.1145/3083187.3083212> |

**Trang dataset theo kiểu dữ liệu** (mở ngày 25/12/2026; một số trang lỗi khi kiểm tự động, đã ghi chú).

| Dataset | Kiểu | Link |
|---|---|---|
| MIMIC-IV-Note | Văn bản | <https://physionet.org/content/mimic-iv-note/> |
| MIMIC-IV-ECG | Tín hiệu | <https://physionet.org/content/mimic-iv-ecg/> |
| Sleep-EDF Expanded (lỗi kết nối khi kiểm) | Tín hiệu (EEG) | <https://physionet.org/content/sleep-edfx/> |
| CirCor DigiScope | Âm thanh | <https://physionet.org/content/circor-heart-sound/> |
| EchoNet-Dynamic | Video | <https://echonet.github.io/dynamic/> |
| Kvasir (lỗi kết nối khi kiểm) | Ảnh, video nội soi | <https://datasets.simula.no/kvasir/> |
| CAMMA datasets (Cholec80…) | Video phẫu thuật | <https://camma.unistra.fr/datasets/> |
| GDC Data Portal (TCGA) | Omics | <https://portal.gdc.cancer.gov/> |
| GTEx Portal | Omics | <https://gtexportal.org/> |
| UK Biobank (lỗi 403 khi kiểm tự động) | Đa kiểu | <https://www.ukbiobank.ac.uk/> |

**Dữ liệu có cấu trúc và phi cấu trúc.**

| Tài liệu | Link |
|---|---|
| Kong H.-J., "Managing Unstructured Big Data in Healthcare System," *Healthc. Inform. Res.* 25:1 (2019) | <https://doi.org/10.4258/hir.2019.25.1.1> |
| Wang Y. et al., "Clinical information extraction applications: A literature review," *J. Biomed. Inform.* 77:34–49 (2018) | <https://doi.org/10.1016/j.jbi.2017.11.011> |
| Sheikhalishahi S. et al., "Natural Language Processing of Clinical Notes on Chronic Diseases: Systematic Review," *JMIR Med. Inform.* 7:e12239 (2019) | <https://doi.org/10.2196/12239> |
| European Society of Radiology, "ESR paper on structured reporting in radiology," *Insights Imaging* 9:1–7 (2018) | <https://doi.org/10.1007/s13244-017-0588-8> |
| Schwartz L.H. et al., "Improving Communication of Diagnostic Radiology Findings through Structured Reporting," *Radiology* 260:174–181 (2011) | <https://doi.org/10.1148/radiol.11101913> |

**Chất lượng dữ liệu, thiếu dữ liệu, ẩn danh.**

| Tài liệu | Link |
|---|---|
| Agniel D., Kohane I.S., Weber G.M., "Biases in electronic health record data due to processes within the healthcare system: retrospective observational study," *BMJ* 361:k1479 (2018) | <https://doi.org/10.1136/bmj.k1479> |
| Wells B.J. et al., "Strategies for Handling Missing Data in Electronic Health Record Derived Data," *eGEMs* 1:7 (2013) | <https://doi.org/10.13063/2327-9214.1035> |
| HHS, *Guidance Regarding Methods for De-identification of PHI* (HIPAA Safe Harbor; lỗi 403 khi kiểm tự động) | <https://www.hhs.gov/hipaa/for-professionals/special-topics/de-identification/index.html> |

**Văn bản Việt Nam** (nguồn thứ cấp; cần đối chiếu Công báo).

| Văn bản | Link |
|---|---|
| Thông tư 13/2025/TT-BYT (bản tiếng Anh tóm tắt trên LuatVietnam) | <https://english.luatvietnam.vn/y-te/circular-13-2025-tt-byt-electronic-medical-records-402396-d1.html> |
| Thông tư 13/2025/TT-BYT (CaseLaw) | <https://caselaw.vn/van-ban-phap-luat/587211-thong-tu-so-13-2025-tt-byt-ngay-06-06-2025-cua-bo-truong-bo-y-te-huong-dan-trien-khai-ho-so-benh-an-dien-tu> |
| Quyết định 130/QĐ-BYT (LuatVietnam) | <https://luatvietnam.vn/y-te/quyet-dinh-130-qd-byt-241607-d1.html> |

## 15.12. Câu hỏi mở

1. Xếp các dữ liệu sau vào **một trong 6 kiểu** (bảng, ảnh, tín hiệu, văn bản, omics, âm thanh/video) và **một trong 3 mức** (có cấu trúc, bán cấu trúc, phi cấu trúc): mã ICD-10 E11; header DICOM; ảnh OCT; bảng nhãn CSV của APTOS; báo cáo BI-RADS theo mẫu; ghi chú "BN than mờ mắt 2 tháng"; file FHIR `Patient`; ECG 12 đạo trình; video nội soi; file VCF; bản ghi âm tiếng ho. Với mỗi loại phi cấu trúc, nêu một cách chuyển thành thông tin có cấu trúc.
2. Bạn muốn dự đoán tử vong trong bệnh viện tại thời điểm 24 giờ sau khi vào ICU. Liệt kê ba biến trong MIMIC-IV có thể gây rò rỉ theo thời gian và giải thích vì sao.
3. Vì sao "số lần đo lactate trong 24 giờ" có thể là đặc trưng mạnh? Điều đó có tốt cho mô hình khi triển khai ở bệnh viện khác không?
4. MIMIC dịch ngày vào tương lai. Nếu muốn kiểm định theo thời gian (train trên giai đoạn cũ, test trên giai đoạn mới), bạn làm thế nào?
5. So sánh ưu và nhược điểm của việc dùng OMOP CDM và MEDS cho một dự án ML đa trung tâm.
6. Mô hình fusion ảnh fundus với HbA1c và thời gian mắc đái tháo đường: các biến lâm sàng này lấy ở thời điểm nào so với thời điểm chụp ảnh để không bị rò rỉ?
