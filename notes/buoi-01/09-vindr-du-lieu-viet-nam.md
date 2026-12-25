# 9. VinDr: bộ dữ liệu ảnh y khoa công khai từ Việt Nam

**VinDr** là tên chung của các bộ dữ liệu ảnh y khoa do **Viện Nghiên cứu Dữ liệu lớn Vingroup (VinBigData)** xây dựng và công bố miễn phí. Dữ liệu được thu thập hồi cứu tại các bệnh viện ở Việt Nam, chủ yếu là **Bệnh viện Trung ương Quân đội 108 (H108)** và **Bệnh viện Đại học Y Hà Nội (HMUH)**, và do bác sĩ chẩn đoán hình ảnh gán nhãn thủ công. VinDr cũng là tên dòng sản phẩm AI của VinBigData; sản phẩm VinDr-Mammo đã được FDA cấp phép (mục 9.4).

Note này liên quan đến buổi 1 theo ba hướng: nguồn dữ liệu công khai ([`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md)), dữ liệu từ quần thể châu Á để kiểm định ngoài ([`04-thach-thuc-trien-khai.md`](04-thach-thuc-trien-khai.md)), và ví dụ thực tế về cấp phép FDA ([`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md)).

Ngày tra: **25/12/2026**. Số liệu VinDr-CXR và VinDr-Mammo lấy trực tiếp từ trang PhysioNet; DOI đã kiểm qua Crossref; hồ sơ FDA mở trực tiếp trên cơ sở dữ liệu 510(k).

---

## 9.1. Các bộ dữ liệu VinDr

| Dataset | Modality | Quy mô | Nhãn | Paper | Truy cập |
|---|---|---|---|---|---|
| **VinDr-CXR** | X-quang ngực người lớn | 18.000 ảnh (15.000 train, 3.000 test) | 22 nhãn cục bộ (hộp bao) và 6 nhãn toàn cục (bệnh nghi ngờ) | Nguyen H.Q. et al., *Scientific Data* 9:429 (2022) | PhysioNet **credentialed** (CITI và DUA) |
| **VinDr-Mammo** | Chụp X-quang tuyến vú kỹ thuật số (FFDM) | 5.000 lần chụp (exam), 20.000 ảnh | BI-RADS mức vú, mật độ vú A–D, hộp bao tổn thương | Nguyen H.T. et al., *Scientific Data* 10:277 (2023) | PhysioNet **restricted** (chỉ cần ký DUA) |
| VinDr-SpineXR | X-quang cột sống | Khoảng 10.466 ảnh từ 5.000 lần chụp (các nguồn ghi lệch nhau vài ảnh) | 13 loại bất thường, hộp bao | Nguyen H.T. et al., MICCAI 2021 | PhysioNet restricted (theo kết quả tìm kiếm, chưa mở trang) |
| VinDr-PCXR | X-quang ngực **trẻ em** (dưới 10 tuổi) | 9.125 ảnh | Bệnh lồng ngực thường gặp ở trẻ | Nguyen N.H. et al., medRxiv 2022 | PhysioNet restricted (theo kết quả tìm kiếm, chưa mở trang) |
| VinDr-RibCXR | X-quang ngực | 245 ảnh, lấy từ VinDr-CXR | Phân đoạn và đánh số từng xương sườn | arXiv 2107.01327 (2021) | Theo trang dự án |

Trang tổng hợp của VinBigData: <https://vindr.ai/datasets>. Code liên quan: <https://github.com/vinbigdata-medical>.

---

## 9.2. VinDr-CXR

**Thông tin chính** (theo trang PhysioNet):

- Dữ liệu gốc thu thập từ hai bệnh viện lớn ở Việt Nam là H108 và HMUH, gồm hơn 100.000 ảnh. Bản công bố có **18.000 ảnh**, do **17 bác sĩ chẩn đoán hình ảnh** giàu kinh nghiệm gán nhãn.
- **Nhãn:** 22 nhãn cục bộ là hộp bao quanh vùng bất thường; 6 nhãn toàn cục là bệnh nghi ngờ ở mức ảnh.
- **Chia tập có sẵn:**
  - **train:** 15.000 ảnh, mỗi ảnh do **3 bác sĩ gán độc lập**;
  - **test:** 3.000 ảnh, nhãn là **đồng thuận của 5 bác sĩ**.
- **Định dạng:** DICOM.
- **Truy cập:** PhysioNet Credentialed Health Data License 1.5.0. Cần tài khoản đã xác minh (credentialed), hoàn thành khóa **CITI "Data or Specimens Only Research"** và ký DUA. Đây là cùng thủ tục với BRSET và MIMIC-CXR trong [`docs/08-dataset.md`](../../docs/08-dataset.md).
- **Kaggle:** tập train từng được dùng cho cuộc thi *VinBigData Chest X-ray Abnormalities Detection* (2021) về phát hiện bất thường lồng ngực.

**Điểm đáng chú ý cho môn học.**

| Điểm | Vì sao quan trọng | Liên quan |
|---|---|---|
| Nhãn train của 3 bác sĩ được giữ riêng | Đo được **bất đồng giữa các bác sĩ**; thử các cách gộp nhãn (majority vote, hợp, giao) | Note 3: inter-rater; buổi 12: độ bất định |
| Test có nhãn đồng thuận của 5 bác sĩ | Nhãn chuẩn của test chất lượng hơn train, đúng thiết kế nên có | Buổi 3: đánh giá |
| Nhãn hộp bao do bác sĩ vẽ, không trích từ báo cáo bằng NLP | Khác ChestX-ray14, CheXpert, MIMIC-CXR (nhãn trích tự động, có nhiễu) | Note 2: nguồn nhãn |
| Quần thể Việt Nam | Dùng làm **test ngoài** cho mô hình train trên dữ liệu Mỹ (CheXpert, MIMIC-CXR), hoặc ngược lại | Note 4: domain shift; buổi 10 |
| Có hộp bao | Kiểm tra Grad-CAM có trỏ đúng vùng tổn thương không | Buổi 12: saliency |

**Lưu ý:** cần kiểm tra trong file metadata xem có mã bệnh nhân không. Nếu không có, phải ghi rõ trong *Limitations* rằng chưa chia được theo bệnh nhân. Note này chưa xác nhận điểm đó.

---

## 9.3. VinDr-Mammo

**Thông tin chính** (theo trang PhysioNet và bài *Scientific Data*):

- **5.000 lần chụp**, mỗi lần 4 phim chuẩn (CC và MLO cho vú trái và vú phải), tổng cộng **20.000 ảnh**. Theo nhóm tác giả, đây là bộ dữ liệu FFDM công khai lớn nhất có đánh giá BI-RADS ở mức từng vú.
- **Nguồn:** thu thập hồi cứu tại H108 và HMUH. Hội đồng đạo đức của hai bệnh viện đã phê duyệt và miễn yêu cầu xin đồng thuận của bệnh nhân. Thông tin định danh bệnh nhân đã được loại bỏ.
- **Quy trình gán nhãn:** mỗi lần chụp được **hai bác sĩ đọc độc lập** (double reading). Nếu hai người không thống nhất, bác sĩ thứ ba phân xử (arbitration). Cách làm này giống quy trình đọc đôi của các chương trình sàng lọc ở châu Âu, như trong thử nghiệm MASAI ([`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md)).
- **Nhãn:**
  - **BI-RADS** mức từng vú;
  - **mật độ vú** A, B, C, D theo BI-RADS;
  - **hộp bao tổn thương**, chỉ cho tổn thương xếp BI-RADS 3, 4, 5; tổn thương lành tính BI-RADS 2 không được đánh dấu;
  - loại tổn thương: khối (mass), vôi hóa (calcification), bất đối xứng (asymmetries), biến dạng cấu trúc (architectural distortion), và các dấu hiệu đi kèm như hạch nghi ngờ, dày da, co kéo da, co kéo núm vú.
- **Chia tập có sẵn:** 4.000 lần chụp train và 1.000 lần chụp test. Chia bằng phân tầng lặp (iterative stratification) để giữ tỷ lệ BI-RADS, mật độ và loại tổn thương. Chia **theo lần chụp**, nên 4 phim của cùng một lần chụp luôn nằm cùng một tập.
- **Truy cập:** PhysioNet Restricted Health Data License 1.5.0. Chỉ cần tài khoản PhysioNet và ký DUA, **không yêu cầu CITI** như VinDr-CXR. Phiên bản 1.0.0 công bố 21/03/2022, DOI dữ liệu 10.13026/br2v-7517. Trang có DOI "latest" khác (10.13026/5vp3-8s83), nên cần kiểm tra đã có phiên bản mới hay chưa.

**Hạn chế cần nêu khi dùng.**

| Hạn chế | Hệ quả |
|---|---|
| Nhãn là **đánh giá BI-RADS của bác sĩ**, không phải kết quả giải phẫu bệnh | Mô hình học dự đoán đánh giá của bác sĩ chứ không phải "có ung thư hay không". Cần nói rõ khi so sánh với dataset có xác nhận sinh thiết |
| BI-RADS 2 không có hộp bao | Không dùng được để học phát hiện tổn thương lành tính |
| Dữ liệu sàng lọc thường lệch về BI-RADS 1–2; xem bảng phân bố trong bài *Scientific Data* trước khi thiết kế | Mất cân bằng lớp; nên báo cáo AUPRC và sensitivity tại ngưỡng, không chỉ accuracy (note 3) |
| Chỉ từ hai bệnh viện, hồi cứu | Cần test ngoài khi muốn kết luận về khả năng khái quát hóa |
| Mỗi lần chụp có 4 ảnh và 2 vú | Cần quyết định đơn vị dự đoán: ảnh, vú hay lần chụp (note 3) |

**Ý tưởng dùng trong đồ án** (nếu nhóm chọn hướng mammography hoặc muốn thêm thí nghiệm phụ):

- Train trên một dataset phương Tây (ví dụ CBIS-DDSM hoặc EMBED; note này chưa kiểm điều kiện truy cập của hai bộ này), test trên VinDr-Mammo để đo domain shift giữa quần thể và máy chụp.
- Phân tích hiệu năng theo **mật độ vú** (A–D) như một trục nhóm con; mật độ vú cao làm khó cả bác sĩ lẫn mô hình. Đây là một biến thể của hướng D4.
- Kiểm tra calibration của xác suất BI-RADS dự đoán (buổi 12).

---

## 9.4. Sản phẩm VinDr-Mammo được FDA cấp phép

**Cần phân biệt:** *dataset* VinDr-Mammo (công khai trên PhysioNet) và *sản phẩm phần mềm* VinDr-Mammo (thương mại) là hai thứ khác nhau dù cùng tên.

Hồ sơ trên cơ sở dữ liệu 510(k) của FDA (mở trực tiếp ngày 25/12/2026):

| Trường | Giá trị |
|---|---|
| Số 510(k) | **K233108** |
| Tên thiết bị | VinDr-Mammo |
| Đơn vị nộp | Vinbigdata Joint Stock Company, Hà Nội |
| Ngày nhận hồ sơ | 27/09/2023 |
| Ngày quyết định | **23/05/2024** |
| Quyết định | *Substantially Equivalent*, loại hồ sơ Traditional 510(k) |
| Quy định | **21 CFR 892.2080** |
| Mã sản phẩm | QFM, *Radiological Computer-Assisted Prioritization Software For Lesions* |
| Chuyên khoa | Radiology |
| PCCP | Không có |

**Đọc hồ sơ này theo kiến thức ở note 8:**

1. **Đây là phần mềm phân luồng (CADt), không phải phần mềm chẩn đoán.** Sản phẩm giúp ưu tiên các ca sàng lọc nghi có tổn thương để bác sĩ đọc trước. Bác sĩ vẫn đọc mọi ca. Nó khác hẳn IDx-DR, một thiết bị chẩn đoán tự chủ.
2. **Quy định 21 CFR 892.2080 chính là phân loại được tạo ra từ De Novo của Viz.ai ContaCT năm 2018.** Đây là ví dụ thực tế cho cơ chế "De Novo tạo phân loại mới, các sản phẩm sau đi đường 510(k)" và cho mạng predicate mà Muehlematter et al. (2023) phân tích.
3. **Đi đường 510(k)** nên không bắt buộc có thử nghiệm tiến cứu. Bằng chứng hiệu năng nằm trong bản tóm tắt 510(k), phân tích ở bảng dưới.
4. Báo chí Việt Nam đưa tin đây là sản phẩm AI chẩn đoán X-quang tuyến vú đầu tiên của Việt Nam được FDA cấp phép. Note này chưa kiểm tra danh sách FDA để xác nhận "đầu tiên".

**Bằng chứng trong bản tóm tắt 510(k) K233108** (đọc trực tiếp bản PDF ngày 25/12/2026):

| Mục | Nội dung |
|---|---|
| Predicate | CogNet QmTRIAGE (K220080) |
| Tập kiểm định 1: Mỹ | 1.000 lần chụp từ dữ liệu của **RSNA Screening Mammography Breast Cancer Detection AI Challenge**: 252 ca ung thư có xác nhận mô bệnh học và 748 ca âm tính (BI-RADS 1, 2 hoặc lành tính có sinh thiết), ca âm tính được theo dõi 2 năm. Mật độ A/B/C/D = 100/400/400/100. **Không có thông tin máy chụp** |
| Kết quả tập 1 | Sensitivity 0,889 [0,849; 0,926]; specificity 0,906 [0,885; 0,927]; AUC 0,958 [0,945; 0,970] |
| Tập kiểm định 2: Việt Nam | 1.864 lần chụp hồi cứu từ **Bệnh viện Đại học Y Hà Nội**: 466 ca ung thư có sinh thiết và 1.398 ca âm tính theo dõi 2 năm. 4 hãng máy: Hologic, Siemens, Fujifilm, GE |
| Kết quả tập 2 | Sensitivity 0,906 [0,879; 0,931]; specificity 0,911 [0,896; 0,926]; AUC 0,965 [0,957; 0,971] |
| Nhóm con | AUC theo mật độ vú, tuổi, máy chụp, loại tổn thương. Ví dụ theo mật độ trên tập Việt Nam: A 1,000; B 0,990; **C 0,908**; D 0,947 |

**Nhận xét theo kiến thức của môn:**

- **Nhãn chuẩn khác dataset công khai.** Tập kiểm định trong hồ sơ dùng **sinh thiết và theo dõi 2 năm**, mạnh hơn nhãn BI-RADS của dataset VinDr-Mammo trên PhysioNet. Hồ sơ không nói tập Việt Nam có trùng với dataset công khai hay không.
- **Tỷ lệ ung thư được làm giàu:** 25% ở cả hai tập, trong khi tỷ lệ trong sàng lọc thực tế chỉ vài phần nghìn. PPV khi triển khai sẽ thấp hơn nhiều.
- **Nhóm con:** mật độ C có AUC thấp nhất, đúng với kiến thức lâm sàng là mô vú dày khó đọc. Nhóm mật độ A có AUC 1,000 với CI [1,000; 1,000]: đây là dấu hiệu nhóm quá nhỏ hoặc quá dễ, **không phải** bằng chứng mô hình hoàn hảo (buổi 12: báo cáo CI cho nhóm con).
- **Một điểm không nhất quán trong bản tóm tắt:** bảng đặc điểm của tập RSNA lại có tiêu đề "DDSM dataset characteristics". Đây là kiểu lỗi nên ghi nhận khi phản biện tài liệu.

**Không nhầm với VinBrain.** VinBrain cũng thuộc Vingroup, có sản phẩm **DrAid** với hai hồ sơ 510(k) đã kiểm trên openFDA: K221241 (X-quang ngực, tràn khí màng phổi) và K241543 (phân đoạn gan trên CT). Chi tiết ở [`10-vinbrain-draid.md`](10-vinbrain-draid.md).

---

## 9.5. Vì sao VinDr quan trọng với nhóm

- **Dữ liệu từ quần thể châu Á** còn ít trong các dataset công khai lớn, vốn chủ yếu đến từ Mỹ và châu Âu. VinDr giúp kiểm tra câu hỏi về domain shift và fairness (note 4) trên quần thể gần với bối cảnh Việt Nam.
- **Nhãn do bác sĩ gán**, có nhiều người đọc và có quy trình đồng thuận hoặc phân xử: tốt cho việc học về nhãn chuẩn và inter-rater.
- **Có chia train/test chính thức**, giúp so sánh với các paper khác (cùng nguyên tắc với [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md)).
- **Có câu chuyện từ dữ liệu đến sản phẩm đã cấp phép**, hữu ích cho phần *Introduction* hoặc *Discussion*.
- **Kiểm tra overlap với dữ liệu pretrain:** nếu dùng foundation model X-quang ngực, phải kiểm tra mô hình đã từng pretrain trên VinDr-CXR chưa. Nếu đã pretrain thì VinDr-CXR không còn là test ngoài thực sự (xem [`docs/08-dataset.md`](../../docs/08-dataset.md), mục 2).

---

## 9.6. Tài liệu bổ sung

**Bài báo.**

| Tài liệu | Link |
|---|---|
| Nguyen H.Q. et al., "VinDr-CXR: An open dataset of chest X-rays with radiologist's annotations," *Scientific Data* 9:429 (2022) | <https://doi.org/10.1038/s41597-022-01498-w> |
| Nguyen H.T. et al., "VinDr-Mammo: A large-scale benchmark dataset for computer-aided diagnosis in full-field digital mammography," *Scientific Data* 10:277 (2023) | <https://doi.org/10.1038/s41597-023-02100-7> |
| Nguyen H.T. et al., "VinDr-SpineXR: A Deep Learning Framework for Spinal Lesions Detection and Classification from Radiographs," MICCAI 2021, LNCS | <https://doi.org/10.1007/978-3-030-87240-3_28> |
| Nguyen N.H. et al., "VinDr-PCXR: An open, large-scale chest radiograph dataset for interpretation of common thoracic diseases in children," medRxiv (2022) | <https://doi.org/10.1101/2022.03.04.22271937> |
| VinDr-RibCXR: A Benchmark Dataset for Automatic Segmentation and Labeling of Individual Ribs on Chest X-rays, arXiv 2107.01327 (2021) | <https://arxiv.org/abs/2107.01327> |

**Trang dữ liệu và hồ sơ.**

| Nguồn | Link |
|---|---|
| PhysioNet: VinDr-CXR | <https://physionet.org/content/vindr-cxr/> |
| PhysioNet: VinDr-Mammo | <https://physionet.org/content/vindr-mammo/> |
| PhysioNet: VinDr-PCXR | <https://physionet.org/content/vindr-pcxr/> |
| PhysioNet: VinDr-SpineXR | <https://physionet.org/content/vindr-spinexr/> |
| Kaggle: VinBigData Chest X-ray Abnormalities Detection | <https://www.kaggle.com/c/vinbigdata-chest-xray-abnormalities-detection> |
| VinBigData: danh sách dataset | <https://vindr.ai/datasets> |
| GitHub: vinbigdata-medical | <https://github.com/vinbigdata-medical> |
| FDA 510(k) K233108 (VinDr-Mammo) | <https://www.accessdata.fda.gov/scripts/cdrh/cfdocs/cfPMN/pmn.cfm?ID=K233108> |
| Bản tóm tắt 510(k) K233108 (PDF) | <https://www.accessdata.fda.gov/cdrh_docs/pdf23/K233108.pdf> |
| RSNA Screening Mammography Breast Cancer Detection AI Challenge | <https://www.rsna.org/rsnai/ai-image-challenge/screening-mammography-breast-cancer-detection-ai-challenge> |

**Nguồn thứ cấp đã dùng** (cần đối chiếu): VnEconomy về việc VinDr-Mammo được FDA cấp phép; các mirror 510(k) (510kdatabase.net, Innolitics) cho ngày nộp hồ sơ.

## 9.7. Câu hỏi mở

1. VinDr-CXR có nhãn riêng của 3 bác sĩ cho tập train. Nếu train bằng majority vote và bằng nhãn "ít nhất 1 bác sĩ đánh dấu", AUROC trên tập test (đồng thuận 5 bác sĩ) sẽ thay đổi thế nào? Vì sao?
2. Nhãn của VinDr-Mammo là BI-RADS, không phải giải phẫu bệnh. Câu hỏi lâm sàng nào trả lời được và câu hỏi nào không trả lời được với nhãn này?
3. Với sensitivity 0,906 và specificity 0,911 (tập Việt Nam), hãy tính PPV khi tỷ lệ ung thư là 25% (như tập kiểm định) và 0,5% (gần sàng lọc thực tế). Phần mềm phân luồng có cần PPV cao không? Vì sao?
4. Nếu dùng VinDr-CXR làm test ngoài cho mô hình train trên CheXpert, những khác biệt nào về nhãn (22 nhãn cục bộ, 6 nhãn toàn cục so với 14 observation) cần xử lý trước?
