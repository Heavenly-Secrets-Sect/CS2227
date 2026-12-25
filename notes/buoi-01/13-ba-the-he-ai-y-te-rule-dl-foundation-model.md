# 13. Ba thế hệ AI y tế: luật và đặc trưng thủ công → deep learning trên ảnh có nhãn → foundation model

AI phân tích dữ liệu y khoa đã đi qua ba cách tiếp cận lớn. Ba cách này không thay thế nhau hoàn toàn: cả ba vẫn được dùng song song, và đồ án của nhóm sẽ so sánh chúng (baseline ML truyền thống, CNN ImageNet, foundation model; xem [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md)).

| | **Thế hệ 1: luật và đặc trưng thủ công** | **Thế hệ 2: deep learning trên ảnh có nhãn** | **Thế hệ 3: foundation model** |
|---|---|---|---|
| Thời kỳ chính | 1970s–2012 | 2012–2022 | 2021–nay |
| Ai quyết định "nhìn vào đâu" | **Con người** viết luật hoặc thiết kế đặc trưng | **Mạng nơ-ron** tự học đặc trưng từ ảnh có nhãn | Mô hình học biểu diễn từ **dữ liệu khổng lồ chưa nhãn** (hoặc ảnh–văn bản), sau đó thích nghi với ít nhãn |
| Dữ liệu cần | Ít (hàng chục đến hàng trăm ca) | Nhiều ảnh **có nhãn** (hàng chục nghìn trở lên) | Pretrain: hàng trăm nghìn đến hàng tỷ mẫu, không cần nhãn. Thích nghi: ít nhãn |
| Một mô hình làm | Một tác vụ | Một tác vụ | **Nhiều tác vụ** |
| Giải thích | Dễ (luật rõ ràng, đặc trưng có tên) | Khó (cần saliency, buổi 12) | Khó hơn nữa |
| Điểm yếu chính | Không bao phủ hết sự đa dạng; đặc trưng nhạy với máy chụp | **Tốn nhãn**; domain shift; shortcut | Rò rỉ dữ liệu pretrain; tốn tài nguyên; ảo giác (LLM); đánh giá khó |
| Ví dụ võng mạc | Lọc Frangi tách mạch máu; phát hiện vi phình mạch bằng phép toán hình thái | Gulshan 2016 (DR); De Fauw 2018 (OCT) | **RETFound** (2023) |
| Ví dụ văn bản | MYCIN, luật if–then; công cụ trích nhãn từ báo cáo dựa trên luật (CheXpert labeler, NegBio) | BERT tinh chỉnh (CheXbert) | **Med-PaLM** (2023), Med-PaLM 2 |
| Buổi học | 2, 3 | 4, 5, 6, 10 | 11 |

Lịch sử AI nói chung ở [`11-lich-su-phat-trien-ai.md`](11-lich-su-phat-trien-ai.md); các họ mô hình (BERT, CLIP, ConvNeXt) ở [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md). Ngày tra: **25/12/2026**.

---

## 13.1. Thế hệ 1: luật và đặc trưng thủ công

### (a) Hệ dựa trên luật (rule-based)

Tri thức chuyên gia được viết thành luật "nếu … thì …" hoặc thành chuỗi bước xử lý ảnh cố định.

**Trong lâm sàng:**

- **Hệ chuyên gia** như MYCIN (thập niên 1970, tư vấn kháng sinh; note 11).
- **Thang điểm lâm sàng** dạng luật, cộng điểm theo các tiêu chí. Đây chưa phải AI, nhưng là **baseline lâm sàng** mà mô hình ML phải vượt qua.
- **Trích nhãn từ báo cáo bằng luật:** CheXpert labeler và NegBio tìm từ khóa, phát hiện phủ định ("no pneumothorax") và độ không chắc chắn. Nhãn của CheXpert, ChestX-ray14 và MIMIC-CXR-JPG được tạo theo cách này, nên có nhiễu (note 2, note 12).

**Trong xử lý ảnh:** luật dựa trên cường độ, hình dạng và vị trí.

| Bài toán | Luật / thuật toán cổ điển | Liên quan buổi |
|---|---|---|
| Tách phổi trên CT | Ngưỡng HU (phổi khoảng −700 đến −600 HU, xem bảng HU trong `docs/06`) → thành phần liên thông → phép toán hình thái để lấp lỗ | Buổi 2: HU, windowing |
| Tách mạch máu võng mạc | **Lọc Frangi** (Frangi et al., MICCAI 1998): dùng trị riêng của ma trận Hessian để làm nổi cấu trúc dạng ống ở nhiều thang | Buổi 2, 3 |
| Tìm đĩa thị (optic disc) | Vùng sáng nhất, hình tròn, nơi các mạch máu hội tụ; biến đổi Hough tìm đường tròn | Buổi 2 |
| Phát hiện vi phình mạch | Phép toán hình thái (top-hat) tìm chấm tối nhỏ, sau đó loại mạch máu | Buổi 3 |
| Tách vùng chung | Ngưỡng Otsu, region growing, watershed | Buổi 2 |

**Điểm mạnh:** không cần dữ liệu train; dễ giải thích; chạy nhanh. **Điểm yếu:** tham số (ngưỡng, kích thước) phải chỉnh tay và **dễ hỏng khi đổi máy chụp, đổi độ sáng, hay gặp bệnh lý lạ**.

### (b) Đặc trưng thủ công cộng với bộ phân loại học từ dữ liệu

Con người thiết kế **đặc trưng**, máy học **cách kết hợp** chúng. Đây là bước chuyển từ luật sang học máy.

```
Ảnh → tiền xử lý → (phân đoạn ROI) → trích đặc trưng thủ công → chọn đặc trưng → SVM / RF / logistic → nhãn
```

| Nhóm đặc trưng | Ví dụ | Mô tả gì |
|---|---|---|
| Thống kê bậc 1 | Mean, độ lệch chuẩn, độ lệch (skewness), entropy của histogram | Phân bố cường độ |
| Kết cấu (texture) | **GLCM**, GLRLM, **LBP** | Mẫu lặp lại, độ thô hay mịn của mô |
| Hình dạng | Thể tích, độ tròn, độ gồ ghề của biên | Hình thái tổn thương |
| Biên và hướng | **HOG**, đạo hàm Gabor | Cạnh, hướng cấu trúc |
| Đặc trưng do bác sĩ định nghĩa | Số vi phình mạch, diện tích xuất tiết, tỷ lệ lõm/đĩa thị (cup-to-disc ratio) | Dấu hiệu lâm sàng có tên gọi |

**Radiomics** là phiên bản hệ thống hóa của cách làm này: trích hàng trăm đặc trưng định lượng từ ROI. **IBSI** (Zwanenburg et al., *Radiology* 2020) chuẩn hóa định nghĩa đặc trưng để các nhóm khác nhau tái lập được kết quả. Chi tiết GLCM, LBP, HOG kèm code đã chạy ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 3.

**Một ví dụ chuyển tiếp:** hệ thống phát hiện DR của nhóm Abràmoff ban đầu dùng các bộ phát hiện tổn thương thủ công. Abràmoff et al. (*IOVS* 2016) **tích hợp CNN vào các bộ phát hiện tổn thương** và cải thiện hiệu năng trên Messidor-2. Hệ thống này về sau trở thành IDx-DR, được FDA cho phép năm 2018 (note 8). Cấu trúc theo từng tổn thương có tên gọi lâm sàng vẫn được giữ, giúp dễ giải thích hơn.

**Điểm yếu chung:** đặc trưng thủ công **nhạy với máy chụp và tham số chụp**. Cùng một khối u chụp ở hai máy có thể cho đặc trưng kết cấu khác nhau. Thêm nữa, số đặc trưng thường lớn hơn số bệnh nhân (p ≫ n), nên dễ overfit nếu chọn đặc trưng ngoài vòng cross-validation (`docs/06`, buổi 3).

---

## 13.2. Thế hệ 2: deep learning trên ảnh có nhãn

### Ý tưởng

Bỏ bước thiết kế đặc trưng. Đưa thẳng ảnh và nhãn vào CNN (về sau là ViT), và mạng **tự học đặc trưng** qua backpropagation (học có giám sát, note 7). Thường khởi tạo từ trọng số **ImageNet** (transfer learning, buổi 4).

```
Ảnh (đã chuẩn hóa) → CNN/ViT pretrain ImageNet → tinh chỉnh với nhãn y khoa → nhãn
```

### Các nghiên cứu mốc

| Nghiên cứu | Dữ liệu và nhãn | Kết quả và ý nghĩa |
|---|---|---|
| **Gulshan et al. (*JAMA* 2016)** | 128.175 ảnh fundus, mỗi ảnh được **3–7 người chấm** (54 bác sĩ nhãn khoa và bác sĩ nội trú ở Mỹ) | Inception-v3 phát hiện **DR cần chuyển tuyến** (referable DR) với AUC khoảng 0,99 trên EyePACS-1 và Messidor-2. Ví dụ mẫu mực về **nhãn chất lượng cao, nhiều người chấm** |
| CheXNet (Rajpurkar et al., arXiv 2017) | ChestX-ray14, 112.120 ảnh, nhãn trích tự động từ báo cáo | DenseNet-121 phát hiện viêm phổi, so sánh với 4 bác sĩ. Sau đó bị phản biện về chất lượng nhãn và cách so sánh |
| **Ting et al. (*JAMA* 2017)** | Dữ liệu sàng lọc DR ở Singapore cùng nhiều bộ kiểm định ngoài từ các quần thể đa sắc tộc | Kiểm định ngoài trên **nhiều quần thể và nhiều loại camera**. Phát hiện cả DR, glaucoma nghi ngờ và AMD |
| **De Fauw et al. (*Nat. Med.* 2018)** | OCT 3D, Moorfields | **Hai giai đoạn:** mạng phân đoạn tạo bản đồ mô, sau đó mạng phân loại đưa ra quyết định chuyển tuyến. Bản đồ mô **không phụ thuộc máy chụp**, nên chỉ cần train lại mạng phân đoạn khi đổi máy OCT. Thiết kế tốt cho domain shift (buổi 10) |
| Poplin et al. (*Nat. Biomed. Eng.* 2018) | Fundus từ UK Biobank và EyePACS | Dự đoán tuổi, giới, hút thuốc, huyết áp từ ảnh võng mạc. Mở đầu hướng **oculomics** (dự đoán bệnh toàn thân từ ảnh mắt) |

### Vấn đề lớn nhất: nhãn

| Vấn đề | Ví dụ | Hệ quả |
|---|---|---|
| **Tốn kém** | Gulshan 2016 cần 54 bác sĩ chấm hơn 128 nghìn ảnh nhiều lần | Ít nhóm làm được; các bệnh hiếm thiếu dữ liệu |
| **Nhiễu** | Nhãn trích tự động từ báo cáo (ChestX-ray14, CheXpert) | Mô hình học cả lỗi của bộ trích nhãn |
| **Bất đồng giữa bác sĩ** | Phân độ DR, BI-RADS | Giới hạn trên thực tế của hiệu năng; cần nhãn đồng thuận hoặc phân xử (VinDr, note 9) |
| **Một mô hình một tác vụ** | Muốn thêm bệnh mới thì phải gán nhãn và train lại | Khó mở rộng |
| **Domain shift** | Đổi camera hoặc bệnh viện | Hiệu năng giảm (Zech 2018, note 4) |

Chính các vấn đề này dẫn tới thế hệ 3: **học biểu diễn từ dữ liệu chưa nhãn**, sau đó chỉ cần ít nhãn cho mỗi tác vụ.

---

## 13.3. Thế hệ 3: foundation model

**Foundation model** (Bommasani et al., 2021): mô hình lớn, pretrain trên dữ liệu rất lớn (thường **tự giám sát**, không cần nhãn), làm **nền** để thích nghi cho nhiều tác vụ. Thích nghi bằng linear probe, LoRA, tinh chỉnh toàn bộ, hoặc zero-shot qua prompt.

### 13.3.1. RETFound: foundation model cho ảnh võng mạc

Chi tiết kỹ thuật (số ảnh, kiến trúc, tỷ lệ che, cách tinh chỉnh) đã có ở [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md), mục 11.3. Trọng số, license và cách tải ở [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md), mục 1.1. Phần dưới là tóm tắt theo góc nhìn "ba thế hệ".

| Câu hỏi | RETFound (Zhou et al., *Nature* 2023) |
|---|---|
| Học từ gì? | Khoảng **1,6 triệu ảnh võng mạc không nhãn**: 904.170 ảnh màu đáy mắt (CFP) và 736.442 ảnh OCT. Hai mô hình riêng cho CFP và OCT |
| Học bằng cách nào? | **Masked autoencoder (MAE)** trên ViT-Large: che 75% (CFP) hoặc 85% (OCT) số patch, rồi tái tạo phần bị che. Khởi tạo từ MAE đã pretrain trên ImageNet |
| Dùng thế nào? | Bỏ decoder, thêm head phân loại, tinh chỉnh với ảnh có nhãn của từng tác vụ |
| Làm được gì? | Chẩn đoán bệnh mắt (DR, glaucoma…); tiên lượng; **oculomics**: dự đoán nguy cơ đột quỵ, nhồi máu cơ tim, suy tim, Parkinson từ ảnh mắt |
| Lợi ích so với thế hệ 2 | Đạt hiệu năng tốt hơn với **ít nhãn hơn**; khái quát hóa tốt hơn sang dữ liệu ngoài, theo báo cáo của tác giả |
| Phiên bản sau | RETFound-DINOv2 (khởi tạo từ DINOv2). Zhou et al. (arXiv 2509.03421, 2025) so sánh foundation model tổng quát (DINOv2/v3) với foundation model chuyên võng mạc |

**Lưu ý khi dùng RETFound trong đồ án D1:**

- **Rò rỉ pretrain:** bản CFP đã pretrain trên **toàn bộ 88.702 ảnh EyePACS**. Không dùng EyePACS làm test ngoài cho RETFound ([`docs/08-dataset.md`](../../docs/08-dataset.md), mục 2).
- **License:** CC BY-NC 4.0 (phi thương mại), trọng số gated trên Hugging Face.
- **Không mặc định hơn baseline.** Benchmark FOCUS (NeurIPS 2026) và RetBench so sánh RETFound với VisionFM, FLAIR, DINOv2/v3 trên cùng điều kiện; kết quả phụ thuộc tác vụ và dataset ([`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md)). Đây chính là khoảng trống mà D1 khai thác.

### 13.3.2. Med-PaLM: foundation model cho văn bản y khoa

**Med-PaLM** là dòng mô hình ngôn ngữ lớn (LLM) y khoa của Google, xây trên PaLM.

| Phiên bản | Bài báo | Nội dung chính |
|---|---|---|
| **Med-PaLM** | Singhal et al., "Large language models encode clinical knowledge," *Nature* 620:172–180 (2023); arXiv 2212.13138 | Đề xuất bộ đánh giá **MultiMedQA**: 6 bộ câu hỏi có sẵn (MedQA kiểu USMLE, MedMCQA, PubMedQA, LiveQA, MedicationQA, câu hỏi lâm sàng trong MMLU) cộng bộ mới **HealthSearchQA**. Flan-PaLM (540 tỷ tham số) đạt 67,6% trên MedQA, **vượt ngưỡng đỗ** của kỳ thi USMLE. Sau đó dùng **instruction prompt tuning** (học một ít vector prompt với ví dụ do bác sĩ viết) để tạo Med-PaLM. Bác sĩ đánh giá câu trả lời theo nhiều trục: đúng với đồng thuận khoa học, hiểu và suy luận đúng, nguy cơ gây hại, thiên lệch |
| **Med-PaLM 2** | Singhal et al., "Toward expert-level medical question answering with large language models," *Nat. Med.* 31:943–950 (2025); arXiv 2305.09617 | Đạt khoảng 86,5% trên MedQA. Trong đánh giá theo cặp, bác sĩ thường đánh giá câu trả lời của Med-PaLM 2 cao hơn câu trả lời của bác sĩ ở nhiều trục |
| **Med-PaLM M** | Tu et al., "Towards Generalist Biomedical AI," *NEJM AI* 1 (2024) | **Đa phương thức:** một mô hình xử lý văn bản, ảnh (X-quang ngực, da liễu, giải phẫu bệnh, tuyến vú) và dữ liệu gen. Bộ đánh giá MultiMedBench |
| AMIE | Tu et al., "Towards conversational diagnostic artificial intelligence," *Nature* 642:442–450 (2025) | LLM **hội thoại chẩn đoán**, đánh giá bằng kịch bản thi lâm sàng với bệnh nhân giả lập (diễn viên đóng vai) qua chat văn bản |

**Med-PaLM không công khai trọng số.** Mô hình mở gần nhất cùng hãng là **MedGemma** (Sellergren et al., arXiv 2507.05201, 2025), trên Hugging Face là `google/medgemma-4b-it`: gated, license riêng theo điều khoản *Health AI Developer Foundations*.

**Phản biện, rất quan trọng khi đọc paper LLM y khoa:**

- **Câu hỏi trắc nghiệm khác bệnh nhân thật.** Đạt điểm cao trên MedQA không chứng minh mô hình ra quyết định lâm sàng tốt. Hager et al. (*Nat. Med.* 2024) đánh giá LLM trên ca bệnh thật từ MIMIC-IV và thấy LLM **kém bác sĩ**: không theo hướng dẫn điều trị, nhạy với thứ tự trình bày thông tin, và khó tự thu thập đủ thông tin.
- **Ảo giác (hallucination):** câu trả lời trôi chảy nhưng sai, có thể nguy hiểm.
- **Rò rỉ benchmark:** câu hỏi thi có thể đã nằm trong dữ liệu pretrain.
- **Đánh giá bằng người** tốn kém, và kết quả phụ thuộc người đánh giá.
- **Quy định:** theo các báo cáo, đến 09/2026 FDA chưa cấp phép thiết bị y tế nào dựa trên LLM (note 8).

### 13.3.3. Các foundation model y khoa khác (đọc thêm)

| Miền | Mô hình | Ở đâu trong repo |
|---|---|---|
| Võng mạc | VisionFM, FLAIR, RET-CLIP, RetiZero, DINORET | `docs/09`, mục 1.1 |
| Phân đoạn đa miền | MedSAM | `docs/07`, mục 11.3 |
| Ảnh–văn bản y sinh | BiomedCLIP | `docs/07`; note 12 |
| X-quang ngực | CheXzero (zero-shot) | note 12 |
| Đa miền ảnh y khoa | REMEDIS (học tự giám sát, Azizi et al. 2023) | `docs/05`, mục E |
| Giải phẫu bệnh | PLIP, CONCH | note 12 |
| Tổng quát (không chuyên y khoa) | DINOv2/v3 | `docs/09`, mục 1.2 |

---

## 13.4. So sánh trên cùng một bài toán: phân độ DR từ ảnh fundus

| Bước | Thế hệ 1 | Thế hệ 2 | Thế hệ 3 |
|---|---|---|---|
| Tiền xử lý | Chuẩn hóa màu, tách kênh xanh lá, tìm và che đĩa thị | Resize, chuẩn hóa theo ImageNet | Resize, chuẩn hóa theo mô hình pretrain |
| Biểu diễn | Đếm vi phình mạch, xuất huyết, xuất tiết; đặc trưng kết cấu | CNN pretrain ImageNet tự học | RETFound/FLAIR pretrain trên ảnh võng mạc |
| Huấn luyện | SVM / RF trên vài chục đặc trưng | Tinh chỉnh toàn bộ với hàng chục nghìn ảnh có nhãn | Linear probe hoặc LoRA với 1–10% nhãn |
| Giải thích | Có tên tổn thương | Grad-CAM (cần sanity check) | Grad-CAM, attention (cần sanity check) |
| Rủi ro chính | Ngưỡng không hợp với camera mới | Shortcut, domain shift | Rò rỉ pretrain; so sánh không công bằng |
| Trong đồ án D1 | Baseline 1 (buổi 3) | Baseline 2 (buổi 4, 6) | Thí nghiệm chính (buổi 11) |

**Câu hỏi nghiên cứu mà D1 trả lời** chính là "thế hệ 3 có thực sự hơn thế hệ 2 khi kiểm định ngoài, với ít nhãn, và có calibration tốt không?" (`docs/03-huong-de-tai.md`).

---

## 13.5. Tài liệu bổ sung

**Thế hệ 1.**

| Tài liệu | Link |
|---|---|
| Frangi A.F. et al., "Multiscale vessel enhancement filtering," MICCAI 1998, LNCS, tr. 130–137 | <https://doi.org/10.1007/BFb0056195> |
| Zwanenburg A. et al., "The Image Biomarker Standardization Initiative: Standardized Quantitative Radiomics for High-Throughput Image-based Phenotyping," *Radiology* 295:328–338 (2020) | <https://doi.org/10.1148/radiol.2020191145> |
| Abràmoff M.D. et al., "Improved Automated Detection of Diabetic Retinopathy on a Publicly Available Dataset Through Integration of Deep Learning," *IOVS* 57:5200 (2016) | <https://doi.org/10.1167/iovs.16-19964> |
| Shortliffe & Buchanan (1975), MYCIN | Xem note 6 và note 11 |

**Thế hệ 2.**

| Tài liệu | Link |
|---|---|
| Gulshan V. et al., *JAMA* 316 (2016) | Đã có trong `docs/05`, mục B |
| Rajpurkar P. et al., "CheXNet: Radiologist-Level Pneumonia Detection on Chest X-Rays with Deep Learning," arXiv 1711.05225 (2017) | <https://arxiv.org/abs/1711.05225> |
| Ting D.S.W. et al., "Development and Validation of a Deep Learning System for Diabetic Retinopathy and Related Eye Diseases Using Retinal Images From Multiethnic Populations With Diabetes," *JAMA* 318:2211 (2017) | <https://doi.org/10.1001/jama.2017.18152> |
| De Fauw J. et al., "Clinically applicable deep learning for diagnosis and referral in retinal disease," *Nat. Med.* 24:1342–1350 (2018) | <https://doi.org/10.1038/s41591-018-0107-6> |
| Poplin R. et al., "Prediction of cardiovascular risk factors from retinal fundus photographs via deep learning," *Nat. Biomed. Eng.* 2:158–164 (2018) | <https://doi.org/10.1038/s41551-018-0195-0> |

**Thế hệ 3: RETFound và foundation model ảnh.**

| Tài liệu | Link |
|---|---|
| Zhou Y. et al., RETFound, *Nature* 622 (2023) | Đã có trong `docs/05`, mục E |
| Zhou Y. et al., "Generalist versus Specialist Vision Foundation Models for Ocular Disease and Oculomics," arXiv 2509.03421 (2025) | <https://arxiv.org/abs/2509.03421> |
| Bommasani R. et al., "On the Opportunities and Risks of Foundation Models," arXiv 2108.07258 | <https://arxiv.org/abs/2108.07258> |
| Moor M. et al., "Foundation models for generalist medical artificial intelligence," *Nature* 616 (2023) | Đã có ở note 1 |

**Thế hệ 3: Med-PaLM và LLM y khoa.**

| Tài liệu | Link |
|---|---|
| Singhal K. et al., "Large language models encode clinical knowledge" (Med-PaLM), *Nature* 620:172–180 (2023) | <https://doi.org/10.1038/s41586-023-06291-2> |
| Singhal K. et al., "Toward expert-level medical question answering with large language models" (Med-PaLM 2), *Nat. Med.* 31:943–950 (2025) | <https://doi.org/10.1038/s41591-024-03423-7> |
| Tu T. et al., "Towards Generalist Biomedical AI" (Med-PaLM M), *NEJM AI* 1 (2024) | <https://doi.org/10.1056/AIoa2300138> |
| Tu T. et al., "Towards conversational diagnostic artificial intelligence" (AMIE), *Nature* 642:442–450 (2025) | <https://doi.org/10.1038/s41586-025-08866-7> |
| Hager P. et al., "Evaluation and mitigation of the limitations of large language models in clinical decision-making," *Nat. Med.* 30:2613–2622 (2024) | <https://doi.org/10.1038/s41591-024-03097-1> |
| Sellergren A. et al., "MedGemma Technical Report," arXiv 2507.05201 (2025) | <https://arxiv.org/abs/2507.05201> |
| Google Research, trang Med-PaLM | <https://sites.research.google/med-palm/> |
| Google DeepMind, trang MedGemma | <https://deepmind.google/models/gemma/medgemma/> |
| Thirunavukarasu A.J. et al., "Large language models in medicine," *Nat. Med.* 29 (2023) | Đã có ở note 1 |

## 13.6. Câu hỏi mở

1. Một đặc trưng kết cấu GLCM cho AUC 0,85 ở bệnh viện A nhưng chỉ 0,65 ở bệnh viện B. Liệt kê các nguyên nhân có thể (gợi ý: tham số chụp, cách chuẩn hóa, cách vẽ ROI).
2. Thiết kế hai giai đoạn của De Fauw 2018 giải quyết domain shift như thế nào? Có thể áp dụng ý tưởng này cho fundus không?
3. RETFound được tinh chỉnh với 10% nhãn và đạt kết quả ngang CNN ImageNet tinh chỉnh với 100% nhãn. Kết luận này cần kiểm tra thêm điều gì trước khi tin (gợi ý: rò rỉ pretrain, cùng ngân sách tuning, kiểm định ngoài)?
4. Med-PaLM đạt 67,6% trên MedQA. Vì sao con số này không đủ để kết luận mô hình dùng được trong lâm sàng? Hager 2024 đánh giá theo cách nào khác?
5. Trong ba thế hệ, thế hệ nào dễ được FDA cấp phép nhất hiện nay, và vì sao?
