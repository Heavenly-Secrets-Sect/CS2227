# Cập nhật novelty, kiểm lại trích dẫn và venue

**Cách tra.** Tra ngày **23/12/2026** bằng web search, trang abs của arXiv và trang chính thức của venue. Chỉ ghi paper và link đã mở được. Chỗ nào chưa chắc thì ghi "(chưa xác nhận)". File này **bổ sung** cho `docs/03-huong-de-tai.md` và `docs/04-ke-hoach-paper.md`, không thay thế.

---

## A. Tra lại novelty

### A1. D1: paper mới chưa có trong docs/03

**Cảnh báo chính.** **FOCUS** (NeurIPS 2026) chồng lấn trực tiếp với phần lớn D1. Nhóm phải đọc kỹ FOCUS trước khi khóa RQ.

Ký hiệu cột "Chồng lấn với D1":

- **FM**: so nhiều retinal FM;
- **Gen**: có DINOv2/v3;
- **IN**: có baseline ImageNet;
- **Ext**: external validation DR;
- **LL**: low-label;
- **Cal**: calibration;
- **Fair**: subgroup.

| Paper | Venue, năm | Họ làm gì | Chồng lấn với D1 | Link |
|---|---|---|---|---|
| Restrepo D. et al., "FOCUS: Benchmarking Retinal Model Generalization from Foundation Vision Encoders to Multimodal LLMs" | **NeurIPS 2026**, Evaluations & Datasets Track (comment arXiv v3, 06/11/2026) | 10 bộ fundus (§3.1): BRSET, mBRSET, PAPILA, RFMiD, RFMiD 2.0, IDRiD, Messidor-2, REFUGE, G1020, JSIEC1000. Task nhị phân: any DR, referable DR, GON. Mô hình (Bảng 2, Bảng 10): VM tổng quát ViT-L/16, DINOv2-L, DINOv3-ViT-L; VM nhãn khoa 6 biến thể RETFound (CFP, OCT, MEH, Shanghai, DINOv2-MEH, DINOv2-Shanghai) và VisionFM-Fundus; VLM CLIP, SigLIP2, MedSigLIP, EyeCLIP, RET-CLIP, FLAIR; MLLM Qwen3-VL, Gemma-3, LLaVA-NeXT, MedGemma (+ LoRA SFT). **Quan trọng:** linear probe của VM/VLM được train trên train split và test trên test split **của cùng một dataset** (Phụ lục C.1); chỉ phần LoRA SFT của MLLM mới train BRSET/mBRSET rồi test các dataset khác (§3.3, Phụ lục C.2). Đo AUROC, AUPRC, accuracy, F1, ECE (10 bin đều, theo xác suất lớp dương, Phụ lục G), gap tuổi (chia theo trung vị) và giới chỉ trên BRSET, mBRSET, PAPILA (§3.3, Phụ lục H–I), gap theo chất lượng ảnh chỉ trên BRSET/mBRSET. Kết quả: VM tổng quát có AUROC trung bình cao nhất (Finding 1, Bảng 4). Với 6 VLM, linear probe tăng AUROC ở đa số mô hình nhưng **tăng fairness gap ở cả 6** (Finding 2, Hình 3) | FM, Gen, Cal, Fair: **rất cao**. Đã đọc toàn văn HTML v3 kể cả phụ lục A–T (23/12/2026). **Không có**: ImageNet CNN (chỉ có ViT-L/16 supervised, không ghi dữ liệu pretrain); chia ngân sách nhãn (chỉ có bootstrap refit trên toàn bộ train set, Phụ lục L.1); temperature/Platt/isotonic (ECE thô, probe logistic cố định C = 1, Phụ lục E.1); subgroup theo máy chụp (thiết bị chỉ ở mức dataset, mBRSET = mobile, Bảng 4); EyePACS, APTOS; DeLong (chỉ có bootstrap + Benjamini–Hochberg cho delta SFT, Phụ lục K.1); **train nguồn → test đích cho encoder FM** | <https://arxiv.org/abs/2609.33158> |
| Yew S.M.E. et al., "Are Traditional Deep Learning Model Approaches as Effective as a Retinal-Specific Foundation Model for Ocular and Systemic Disease Detection?" | arXiv 01/2025 (arXiv API không có `journal_ref`; dblp chỉ có bản CoRR, tra 23/12/2026) | So RETFound với ResNet50, ViT-base, SwinV2 pretrain ImageNet. Fine-tune với 100%, 50%, 20% dữ liệu và với 100/200/400 ảnh. Test ngoài trên IDRiD, Messidor-2, ODIR-5k… Kết quả: DL truyền thống ngang RETFound ở bệnh mắt khi có nhiều dữ liệu | IN, Ext, LL: **cao**. Không có VisionFM, FLAIR, DINOv2. Theo abstract: chỉ AUC và Z-test Bonferroni, không có calibration hay fairness (chưa đọc full text) | <https://arxiv.org/abs/2501.12016> |
| Zou K. et al., "RetBench: Which Ophthalmic Foundation Model Performs Best and Why?" | OMIA 2025 (LNCS), Springer | Benchmark RETFound, VisionFM, RetiZero, DINORET cho glaucoma, DR, AMD và bệnh toàn thân | FM, Ext. Không có FLAIR | <https://doi.org/10.1007/978-3-032-10351-2_8> |
| Queiroz D. et al., "Does Data-Efficient Generalization Exacerbate Bias in Foundation Models?" | Workshop FAILED, ECCV 2024 | Fine-tune RETFound trên BRSET. So với supervised theo giới và tuổi. Khi giảm dữ liệu thì **bias tăng** | LL × Fair trên BRSET. Chỉ có RETFound, in-domain | <https://arxiv.org/abs/2408.16154> |
| Tang L.Y.W., "From Canon to Nikon: Camera Domain Shift and Potential Equity Implications in Retinal AI" | arXiv 10/2026 | Dùng BRSET với RETFound frozen. Đo chênh lệch hiệu năng giữa máy Canon và Nikon trên 12 task | Fair theo **loại máy**, đúng subgroup mà D1 định làm. Chỉ một FM, không có external | <https://arxiv.org/abs/2610.29104> |
| Huang H., Razavian N., "Uncertainty of Vision Medical Foundation Models" | arXiv 08/2026 | So FM chuyên ngành (gồm retinal) với FM tổng quát về calibration và conformal prediction. Kết quả: FM chuyên ngành calibrate tốt hơn, và re-calibration không xóa được chênh lệch | Cal, Gen | <https://arxiv.org/abs/2608.30390> |
| Jebeli M. et al., "Beyond Accuracy: Benchmarking Uncertainty Quantification in Retinal Disease Screening" | arXiv 11/2026 | Benchmark UQ trên 32 bộ fundus (DR, AMD, glaucoma). So 6 chiến lược UQ trên 3 cấu hình ViT. Kết quả: FM chuyên ngành không bảo đảm tin cậy hơn | Cal (ECE, selective, conformal) | <https://arxiv.org/abs/2611.23344> |
| Mardhani K., "Uncertainty-Aware Last-Layer Adaptation of RETFound for Referable Diabetic Retinopathy Screening Under Dataset Shift" | arXiv 06/2026 | RETFound frozen. So head Bayesian, temperature scaling, SNGP. Train APTOS, test DDR | Cal + Ext cho DR, nhưng chỉ có RETFound | <https://arxiv.org/abs/2607.02569> |
| Verma A. et al., "Explainable Diabetic Retinopathy Classification Using Vision Foundation Models" | arXiv 08/2026 | DINOv2, CLIP, ViT với linear probe, LoRA, full FT. Train ODIR, test APTOS. Có reliability diagram và Grad-CAM so với mask IDRiD | Gen, Ext, Cal (một phần). Không có retinal FM | <https://arxiv.org/abs/2608.28207> |
| Djoumessi K. et al., "Do Foundation Models Improve Diabetic Retinopathy Lesion Segmentation? A Controlled Multi-Dataset Validation" | arXiv 12/2026 (under review) | Bài toán **phân đoạn** tổn thương DR. So FLAIR, RETFound, MedSAM, RetSAM với encoder ImageNet tương ứng. Test ngoài, 3 seed, paired bootstrap | Khác task, nhưng **thiết kế** rất giống D1. Nên dùng làm mẫu | <https://arxiv.org/abs/2612.32485> |
| Sharma R., "Shortcut or Overlap? Separating Demographic Reliance from Genuine Biology in Medical Vision Foundation Models" | arXiv 11/2026 | Kiểm định shortcut theo tuổi và giới trên 6 FM (fundus, CXR) | Fair. Có thể dùng làm phân tích phụ | <https://arxiv.org/abs/2611.38022> |
| Wu et al., "An eyecare foundation model for clinical assistance: a randomized controlled trial" (EyeFM) | *Nature Medicine* 2025 | FM đa phương thức cho mắt, có RCT | Bối cảnh cho Related Work, không trùng thiết kế | <https://doi.org/10.1038/s41591-025-03900-7> |
| Luo Y. et al., "FairCLIP: Harnessing Fairness in Vision-Language Learning" (Harvard-FairVLMed) | CVPR 2024 | Dataset fairness cho VLM, task glaucoma trên ảnh SLO | Fair. Khác task (không phải DR) | <https://arxiv.org/abs/2403.19949> |
| Li M. et al., "FairFedMed: Benchmarking Group Fairness in Federated Medical Imaging with FairLoRA" | arXiv 2025 | Benchmark fairness trong federated learning, có fundus và OCT | Fair. Thiết lập FL, ít trùng | <https://arxiv.org/abs/2508.00873> |
| Engelmann J., Bernabeu M.O., "Training a high-performance retinal foundation model with half-the-data and 400 times less compute" (RETFound-Green) | arXiv 2024 | Retinal FM nhẹ, có thể dùng làm thêm một đối thủ rẻ | FM | <https://arxiv.org/abs/2405.00117> |
| Zoellin J. et al., "Block Expanded DINORET: Adapting Natural Domain Foundation Models for Retinal Imaging Without Catastrophic Forgetting" | arXiv 2024 | Adapt DINOv2 cho võng mạc (DINORET) | FM, Gen | <https://arxiv.org/abs/2409.17332> |

### A2. Kết luận cho D1

**Phần đã bị phủ.** Khoảng trống ghi ở docs/03 (dòng 74) **không còn đúng nguyên văn**. FOCUS đã benchmark chung RETFound, VisionFM, FLAIR và DINOv2/v3 cho DR trên 10 dataset (có Messidor-2, IDRiD, BRSET), kèm ECE và gap theo tuổi và giới. Tuy nhiên, với encoder FM, mỗi linear probe được train và test **trong cùng một dataset** (Phụ lục C.1). Đó là đánh giá đa dataset, chưa phải external validation theo kiểu train site A → test site B.

**Phần còn trống** (đã đối chiếu với toàn văn FOCUS v3, kể cả phụ lục):

1. **Đường cong low-label × domain shift × calibration.** Yew 2025 có low-label nhưng không có calibration và fairness, cũng không có FLAIR hay DINOv2. Queiroz 2024 chỉ có RETFound, in-domain. FOCUS không chia ngân sách nhãn (Phụ lục L.1 chỉ refit bootstrap trên toàn bộ train set).
2. **Baseline ImageNet CNN** đặt cạnh tất cả FM trong cùng protocol. FOCUS không có ResNet, ConvNeXt hay EfficientNet; baseline tổng quát duy nhất không phải SSL/CLIP là ViT-L/16 (Bảng 2).
3. **Post-hoc recalibration khi đổi site.** Temperature scaling fit trên validation nguồn thì có còn hiệu quả ở site đích không? FOCUS chỉ báo ECE thô, không recalibrate (Phụ lục E.1, G).
4. **Subgroup theo loại máy** (Canon/Nikon trong BRSET) đặt cạnh tuổi và giới. Tang 2026 chỉ dùng một FM, FOCUS không phân tích camera.
5. **Train nguồn EyePACS → test Messidor-2/IDRiD/BRSET** cho encoder FM, kèm DeLong và Holm. FOCUS không dùng EyePACS, và với VM/VLM không có thiết lập train một dataset rồi test dataset khác (Phụ lục C.1). Đây là khoảng trống rõ nhất, nhưng nên kiểm tra thêm dashboard/repo của FOCUS (cột "Shift" ở Bảng 3 không được định nghĩa trong bài).

**Đề xuất thu hẹp RQ:**

- **RQ1 mới.** Khi train trên EyePACS và test trên Messidor-2, IDRiD, BRSET, lợi thế của retinal FM (RETFound, VisionFM, FLAIR) so với DINOv2/v3 và ImageNet CNN/ViT thay đổi thế nào theo ngân sách nhãn (1, 5, 10, 100%)?
- **RQ2 mới.** Ở từng mức nhãn, temperature scaling fit trên site nguồn có giữ được ECE ở site đích không? Có thu hẹp gap theo camera, tuổi, giới không?
- **Bỏ** cách nói "chưa ai benchmark chung các FM này". **Định vị lại** là mở rộng FOCUS theo trục ngân sách nhãn và recalibration. Trích FOCUS làm related work chính, và nếu được thì dùng lại cách harmonize nhãn của họ.
- **Rủi ro** reviewer cho là "incremental so với FOCUS". Cách giảm: đưa kết quả về tương tác **nhãn × shift × calibration** lên làm đóng góp chính, không chỉ bảng xếp hạng mô hình.

### A3. D3: fusion khi thiếu metadata (tra nhanh)

| Paper | Venue, năm | Ghi chú | Link |
|---|---|---|---|
| Caruso C.M. et al., "Resilient Vision-Tabular Multimodal Learning under Modality Missingness" | arXiv 05/2026 | Nhóm tác giả của MARIA. Intermediate fusion với masked self-attention và modality dropout. **Gần D3** | <https://arxiv.org/abs/2605.12031> |
| Hasny M. et al., "No Data? No Problem: Robust Vision-Tabular Learning with Missing Values" (RoVTL) | arXiv 12/2025 | Bền với mức thiếu tabular từ 0 đến 100%. Dùng MRI tim UK Biobank | <https://arxiv.org/abs/2512.19602> |
| Du S. et al., "TIP: Tabular-Image Pre-training for Multimodal Classification with Incomplete Data" | ECCV 2024 | Pretrain bằng masked tabular reconstruction | <https://arxiv.org/abs/2407.07582> |
| Luo J. et al., "TIME: TabPFN-Integrated Multimodal Engine for Robust Tabular-Image Learning" | arXiv 2025 | Dùng TabPFN làm tabular encoder. So nhiều kiểu fusion khi dữ liệu thiếu | <https://arxiv.org/abs/2506.00813> |
| Mendes R.C. et al., "Design Choices for Multimodal Transformer Learning with Missing and Longitudinal Healthcare Data" | arXiv 10/2026 | So attention masking với imputation, cả thiếu tự nhiên và thiếu tổng hợp | <https://arxiv.org/abs/2610.14436> |
| Wang Y. et al., "PRIMA: Pre-Training with Risk-Integrated Image–Metadata Alignment…" | arXiv 02/2026 | Dùng PAD-UFES-20, DINOv3 và Clinical ModernBERT | <https://arxiv.org/abs/2602.23297> |

**Kết luận D3.** Phần **phương pháp** fusion bền với dữ liệu thiếu đã khá đông (MARIA, Caruso 2026, RoVTL, TIP, TIME, Barua 2026). Phần còn có thể đóng góp vẫn là **benchmark có kiểm soát**: so early, intermediate và late fusion theo các cơ chế MCAR và MNAR, kèm external validation và calibration. Chưa thấy paper nào làm đủ bốn trục này trên PAD-UFES-20 hoặc BRSET (chưa xác nhận).

### A4. D5: VLM few-shot và PEFT trên site khác (tra nhanh)

| Paper | Venue, năm | Ghi chú | Link |
|---|---|---|---|
| Restrepo D. et al., FOCUS (xem A1) | NeurIPS 2026 | Đã có zero-shot và linear probe (train/test trong cùng dataset, Phụ lục C.1) cho FLAIR, RET-CLIP, EyeCLIP trên 10 dataset, kèm ECE. Không có few-shot k-shot | <https://arxiv.org/abs/2609.33158> |
| Silva-Rodríguez J. et al., "Full Conformal Adaptation of Medical Vision-Language Models" | IPMI 2025 | Adapt few-shot gắn với conformal prediction, dùng 3 VLM y tế chuyên theo modality | <https://arxiv.org/abs/2506.06076> |
| Ngo X.C., Le N., "Learning to Adapt and Calibrate: Score Distribution Alignment for Few-Shot Uncertainty Prediction in Medical VLMs" | arXiv 09/2026 | Few-shot kết hợp calibration và conformal khi có distribution shift | <https://arxiv.org/abs/2609.10333> |
| Jiang T. et al., "TCLA: Training-Free Class-wise Logit Adaptation for Medical Vision-Language Models" | arXiv 07/2026 | Adapt few-shot không cần train, nhắm tới dữ liệu OOD. Không có fundus | <https://arxiv.org/abs/2607.09562> |
| Mehta D. et al., "Interpretable Few-Shot Retinal Disease Diagnosis with Concept-Guided Prompting of Vision-Language Models" | IPMI 2025 | Prompt learning few-shot cho fundus | <https://arxiv.org/abs/2503.02917> |

**Kết luận D5.** Khoảng trống ghi ở docs/03 ("chưa thấy few-shot/PEFT trên site khác kèm calibration") **đã hẹp lại**. FOCUS làm zero-shot và linear probe cho VLM võng mạc trên 10 dataset (probe train/test trong cùng dataset). Ngo 2026 và Silva-Rodríguez 2025 làm few-shot kèm calibration hoặc conformal. Phần còn trống: **so k-shot × nhiều kiểu PEFT (LoRA, prompt, adapter) cho FLAIR, RET-CLIP, BiomedCLIP trên DR, với site đích tách biệt**. Nên giữ D5 làm **nhánh phụ** của D1, không tách thành paper riêng.

---

## B. Kiểm lại trích dẫn trong docs/03

Cách kiểm:

- arXiv: dùng arXiv API (`export.arxiv.org/api/query?id_list=…`) để lấy tiêu đề, tác giả, `journal_ref` và comment; với 2512.14499 mở thêm bản HTML.
- DOI: resolve qua doi.org và lấy metadata từ Crossref.

### B1. Venue chưa xác nhận

| Dòng docs/03 | Paper | Kết quả | Đề xuất sửa |
|---|---|---|---|
| 58 | FLAIR | **Đã xác nhận**: *Medical Image Analysis* 99, 103357 (2025) | Ghi: Silva-Rodríguez J. et al., "A Foundation Language-Image Model of the Retina (FLAIR): Encoding Expert Knowledge in Text Supervision," *Medical Image Analysis* 99:103357, 2025. DOI <https://doi.org/10.1016/j.media.2024.103357> |
| 59 | Hou et al. | **Lệch tiêu đề.** Bản journal có tên khác: "Can a Natural Image-Based Foundation Model Outperform a Retina-Specific Model in Detecting Ocular and Systemic Diseases?", *Ophthalmology Science*, 2026 (Crossref ghi 01/2026) | Ghi cả hai tên. DOI <https://doi.org/10.1016/j.xops.2025.100923> |
| 115 | MARIA | **Đã xác nhận**: *Computers in Biology and Medicine* 196 (2025). Tiêu đề và tác giả khớp | Bỏ chữ "chưa xác nhận". DOI <https://doi.org/10.1016/j.compbiomed.2025.110843> |
| 174 | RET-CLIP | **Đã xác nhận** qua comment trên arXiv: "Accepted by MICCAI 2024". Tác giả đầu là Du J. | Ghi: Du J. et al., MICCAI 2024 |

### B2. Các arXiv ID

| ID | Dòng docs/03 | Tiêu đề và tác giả thực tế | Kết quả | Đề xuất sửa |
|---|---|---|---|---|
| 2604.22177 | 90 | "Uni-Encoder Meets Multi-Encoders…", Song P. et al. Comment: "CVPR 2026 Poster" | **Khớp** | — |
| 2601.19349 | 91 | "AMGFormer: Adaptive Multi-Granular Transformer for Brain Tumor Segmentation with Missing Modalities", Guo C. et al. Dùng BraTS 2018/2020/2021 | **Khớp** | Có thể ghi tác giả đầu |
| 2602.23614 | 116 | "When Does Multimodal Learning Help in Healthcare? A Benchmark on EHR and Chest X-Ray Fusion", Yao W. et al. | **Khớp** | — |
| 2610.03991 | 118 | "Masked Privileged-Information Distillation for Multimodal Skin Lesion Classification Under Missing Clinical Metadata", Barua A. et al., 02/10/2026 | **Khớp** | — |
| 2611.05011 | 141 | "Can saliency maps flag chest radiograph classifier errors at a new hospital? An external validation study", Chapagai A. et al., 03/11/2026 | **Khớp** | Thêm tác giả: Chapagai A. et al. |
| 2512.14499 | 50 | Tên paper: "Native Intelligence Emerges from Large-Scale Clinical Practice: A Retinal Foundation Model with Deployment Efficiency" (**ReVision**), Guo J. et al. Ý dẫn ở docs/03 **đúng**: Extended Data Fig. 1 ghi "FLAIR has been extensively pretrained on APTOS-2019 and IDRID for DR grading" | **Khớp nội dung**. docs/03 không ghi tên paper | Ghi: "theo Guo J. et al. (ReVision, arXiv 2512.14499, Extended Data Fig. 1)". Nên đối chiếu thêm danh sách dataset pretrain trong chính paper FLAIR |
| 2511.22001 | 61 | Bản arXiv khớp: "When Do Domain-Specific Foundation Models Justify Their Cost?…", Isztl D. et al. `journal_ref`: *PLOS ONE* 21(8): e0356202 (2026). **Bản PLOS ONE có tên khác**: "Compact vision models match domain-specific foundation models for several retinal imaging classification tasks: A systematic benchmark" | **Lệch tiêu đề** (giữa bản journal và bản arXiv) | Ghi tên bản PLOS ONE. DOI <https://doi.org/10.1371/journal.pone.0356202> |
| 2509.03421 | 60 | "Generalist versus Specialist Vision Foundation Models for Ocular Disease and Oculomics", Zhou Y. et al. So DINOv2/v3 với RETFound-MAE và RETFound-DINOv2, cả fine-tune và linear probe | **Khớp** | — |
| 2508.11721 | 62, 74 | "FusionFM: Fusing Eye-specific Foundational Models for Optimized Ophthalmic Diagnosis", Zou K. et al. Benchmark RETFound, VisionFM, RetiZero, DINORET. **Không có FLAIR** | **Khớp** | Dòng 74 nhắc "RetBench" nhưng chưa có trích dẫn. RetBench là một paper riêng: Zou K. et al., OMIA 2025, DOI <https://doi.org/10.1007/978-3-032-10351-2_8> |
| 2510.07277 | 74 | "Evaluating Fundus-Specific Foundation Models for Diabetic Macular Edema Detection", Arellano F.J., Orlando J.I. SIPAIM 2025. Bản v2 sửa lỗi nhãn | **Lệch nhẹ.** Paper so RETFound, FLAIR **và EfficientNet-B0**, không phải "chỉ RETFound với FLAIR". EfficientNet-B0 ngang hoặc tốt hơn hai FM | Sửa dòng 74. Ghi venue SIPAIM 2025 |

### B3. Các mục khác kiểm thêm

| Dòng docs/03 | ID | Kết quả | Đề xuất |
|---|---|---|---|
| 57 | 2310.04992 VisionFM | Khớp. `journal_ref`: NEJM AI 2024 | — |
| 91 | 2404.14019 MMTSeg | Khớp (Kang M. et al.). Nay đã đăng *IEEE Trans. Artif. Intell.* 7(9), 2026 | Ghi venue |
| 117 | 2507.12669 InSight | **Lệch.** Theo abstract, mô hình được train **trên cả BRSET và mBRSET** và đánh giá trên cả hai. Không phải "train BRSET, test mBRSET" | Sửa thành "train và đánh giá trên BRSET và mBRSET" |
| 139 | 2507.21291 | Khớp. Sourget T. et al., FAIMI workshop MICCAI 2025 | Thêm tác giả và venue |
| 140 | 2511.07700 | Tiêu đề: "On the Role of Calibration in Benchmarking Algorithmic Fairness for Skin Cancer Detection", Dominique B. et al., MELBA 2025 | Thay mô tả chung bằng tiêu đề chính xác |

**Không có ID nào mở không được.** Cả 19 ID arXiv đều trả về metadata.

---

## C. Venue

Ký hiệu trạng thái:

- **Đã công bố**: có trên trang chính thức.
- **Ước lượng**: lấy theo năm trước, phải kiểm lại.
- **Không tìm thấy**: chưa có thông tin.

### C1. MICCAI 2027 và workshop

| Venue | Thông tin | Trạng thái | Nguồn |
|---|---|---|---|
| MICCAI 2027 | Auckland, NZ, **27/09–01/10/2027**. Trang "upcoming conferences" ghi 26/09–01/10 | Đã công bố (ngày, địa điểm) | [news](https://miccai.org/index.php/news/2026/02/18/announcing-miccai-2027-and-miccai-2028-locations), [upcoming](https://miccai.org/upcoming-conferences/) |
| MICCAI 2027 main, hạn paper | "To be announced" | Ước lượng: năm 2026 đăng ký abstract **12/02/2026**, nộp paper **26/02/2026**. Dự kiến năm 2027 rơi vào giữa đến cuối tháng 2 | [MICCAI 2026 dates](https://conferences.miccai.org/2026/en/IMPORTANT-DATES.html) |
| OMIA | OMIA lần 13 họp ngày 01/10/2026. Trang workshop (hdmilab.cn/omia13) mở ra trống, không lấy được hạn | Không tìm thấy hạn | [MICCAI 2026 workshops](https://conferences.miccai.org/2026/en/workshops.asp) |
| FAIMI | Năm 2026: nộp full paper **06/07/2026**, báo kết quả 31/07. Tối đa 8 trang + 2 trang tham khảo, LNCS. Chỉ dự trực tiếp | Ước lượng cho 2027: khoảng đầu tháng 7 | [FAIMI 2026](https://faimi-workshop.github.io/2026-miccai) |
| UNSURE | Năm 2026: mục Important Dates ghi **08/07/2026**, mục Call for Papers ghi 01/07. 8 trang không tính tham khảo | Ước lượng cho 2027: khoảng đầu tháng 7 | [UNSURE](https://unsuremiccai.github.io) |
| DART | **Không có** trong danh sách workshop MICCAI 2026. Proceedings gần nhất trên Springer là DART 2023 | Không tìm thấy (2026, 2027) | [Springer DART](https://link.springer.com/conference/dart) |

### C2. ISBI, MIDL, MIUA

| Venue | Hạn | Trạng thái | Nguồn |
|---|---|---|---|
| ISBI 2027, Lausanne (SwissTech, EPFL), 25–28/05/2027 | Paper 4 trang: **02/11/2026, đã qua**. Docs/04 ghi khoảng 26/10, trang chính thức ghi 02/11 | Đã công bố | [ISBI 2027](https://biomedicalimaging.org/2027/) |
| | **1-page abstract: 01/02/2027**, báo kết quả 15/02/2027 | Đã công bố | như trên |
| | Workshop paper 26/01/2027; challenge paper 26/02/2027 | Đã công bố | như trên |
| MIDL 2027, Porto (Đại học Porto), 14–16/07/2027 | Full paper: đăng ký abstract 30/11/2026, nộp **11/12/2026** (đã lùi từ 04/12). **Đã qua** | Đã công bố | [dates](https://2027.midl.io/important-dates), [CfP](https://2027.midl.io/call-for-papers) |
| | Short paper (3 trang): hạn **TBD** | Đã công bố là TBD | như trên |
| MIUA 2027, Đại học Warwick (Coventry) | Full paper (8–15 trang LNCS): **24/03/2027**, báo kết quả 07/05. Short paper (≤ 3 trang): **10/05/2027**. Ngày hội nghị chưa thấy trên trang đã mở | Đã công bố | [CfP](https://warwick.ac.uk/fac/cross_fac/tia/miua2027/callforpapers/), [trang chính](https://warwick.ac.uk/fac/cross_fac/tia/miua2027/) |

### C3. Hội nghị trong nước và khu vực

| Venue | Thông tin | Trạng thái | Nguồn |
|---|---|---|---|
| RIVF 2027 | Chưa có trang | Ước lượng: RIVF 2026 họp 18/12/2026 tại Hà Nội, hạn nộp 31/08/2026 (sau khi gia hạn). Nguồn chỉ là trang tổng hợp bên thứ ba, rivf2026.org báo 404. Nhà xuất bản IEEE (chưa xác nhận) | [myhuiban](https://www.myhuiban.com/conference/4479?lang=en-us) |
| KSE 2026 | 11–14/11/2026, Kanazawa. Hạn nộp 03/08/2026, đã qua | Đã công bố (đã diễn ra) | [KSE 2026](https://kse2026.kse-conferences.org) |
| KSE 2027 | Chưa có | Ước lượng: hạn khoảng đầu tháng 8/2027 | [kse-conferences.org](https://kse-conferences.org) |
| SoICT 2026 | 04–05/12/2026, TP.HCM. Hạn full paper 20/09/2026 (sau gia hạn). Springer CCIS | Đã công bố (đã diễn ra) | [soict.org](https://soict.org) |
| SoICT 2027 | Chưa có | Ước lượng: hạn khoảng giữa tháng 9/2027 | như trên |
| MAPR 2027 | Chưa có | Ước lượng: MAPR 2026 họp 13–14/08/2026 tại Huế, hạn full paper 15/05/2026. 6 trang IEEE, double-blind, nộp lên IEEE Xplore | [mapr.uit.edu.vn](https://mapr.uit.edu.vn) |
| ACIIDS 2027 | 05–07/04/2027, Bali. Hạn cứng **14/11/2026, đã qua**. Springer LNAI và CCIS | Đã công bố | [ACIIDS 2027](https://aciids.pwr.edu.pl/2027/) |

### C4. Journal

Trang phí của Elsevier, PLOS, Nature, ARVO và AAO chặn truy cập tự động. Vì vậy phí APC phần lớn lấy từ nguồn thứ cấp (công cụ tra journal của University of Melbourne, Manusights). Chỉ IEEE Access là lấy từ trang của chính journal. **Phải xem lại trang chính thức trước khi nộp.**

| Journal | Phạm vi, độ phù hợp | Open access | APC (USD) | Nguồn |
|---|---|---|---|---|
| Computers in Biology and Medicine (Elsevier) | Kỹ thuật y sinh, tin học y tế, deep learning | Hybrid (đăng miễn phí theo kiểu subscription, hoặc trả phí để OA) | Khoảng 3.080 (chưa xác nhận, chỉ thấy trong snippet tìm kiếm) | [JOPE](https://jope.unimelb.edu.au/journal/115148/) |
| Scientific Reports (Nature Portfolio) | Đa ngành. Xét tính đúng đắn kỹ thuật, không lọc theo novelty | Fully OA | 2.850 (EUR 2.490) | [Manusights](https://manusights.com/blog/scientific-reports-apc-open-access), [JOPE](https://jope.unimelb.edu.au/journal/145764/) |
| PLOS ONE | Đa ngành. Nhận cả kết quả âm hoặc null | Fully OA | 2.477 | [JOPE](https://jope.unimelb.edu.au/journal/142511/), [tiêu chí](https://journals.plos.org/plosone/s/criteria-for-publication) |
| IEEE Access | Mọi lĩnh vực của IEEE | Fully gold OA | 2.160 + thuế | [IEEE Access APC](https://ieeeaccess.ieee.org/authors/article-processing-charge/) |
| Translational Vision Science & Technology (ARVO) | Khoa học thị giác, ảnh võng mạc, deep learning. Có mục "Data Science". **Rất hợp D1** | Fully OA | 1.850 (giá niêm yết, theo DOAJ). ARVO có chương trình hỗ trợ phí | [JOPE](https://jope.unimelb.edu.au/journal/132692/) |
| Ophthalmology Science (AAO/Elsevier) | Nhãn khoa, tin học. Chủ đề có deep learning và DR. **Rất hợp D1** | Fully OA | 2.500 (giá niêm yết) | [JOPE](https://jope.unimelb.edu.au/journal/122124/) |

### C5. Hệ quả cho kế hoạch ở docs/04

- **Còn mở tính đến 23/12/2026:**
  - ISBI 2027: 1-page abstract (01/02/2027), workshop paper (26/01/2027);
  - MIUA 2027: full paper (24/03/2027), short paper (10/05/2027).
- **Đã qua:** ISBI 2027 paper 4 trang, MIDL 2027 full paper, ACIIDS 2027.
- **MICCAI 2027 main** có thể rơi vào cuối tháng 2/2027, trước khi môn học kết thúc (01/04/2027). Không thực tế cho nhóm. Mục tiêu hợp lý vẫn là **workshop** (FAIMI, UNSURE, OMIA), hạn dự kiến đầu tháng 7/2027.
- **Cần sửa ở docs/04, mục 4:**
  - ISBI 2027: hạn paper là 02/11/2026, không phải khoảng 26/10. Hạn abstract 01/02/2027 nay đã xác nhận.
  - MIDL 2027: hạn full paper là 11/12/2026, đã qua. Hạn short paper chưa công bố.
  - Có thể thêm MIUA 2027 vào danh sách.
- **DART** có thể không còn tổ chức. Nên bỏ khỏi danh sách ở docs/04, hoặc ghi "(chưa xác nhận)".
- **MIUA 2027 full paper (24/03)** sát ngày nộp báo cáo môn (01/04). Chỉ nên nhắm tới nếu kết quả chính xong trước buổi 13.

---

## Nguồn và kiểm chứng

Ngày tra: **23/12/2026**.

Mọi link ở phần A và B đều đã mở được qua arXiv API, arXiv HTML, doi.org hoặc Crossref. Mọi link ở phần C đều đã mở được trên trang chính thức hoặc trên trang thứ cấp như đã ghi.

**Công cụ:**

- arXiv API cho tiêu đề, tác giả, abstract, `journal_ref` và comment;
- arXiv HTML cho full text của 2512.14499 và 2609.33158;
- doi.org và Crossref API cho các DOI;
- web search để tìm DOI bản journal (FLAIR, Hou, MARIA, RetBench, EyeFM).

**Các trang venue chính:**

- <https://miccai.org/upcoming-conferences/>
- <https://conferences.miccai.org/2026/en/IMPORTANT-DATES.html>
- <https://biomedicalimaging.org/2027/>
- <https://2027.midl.io/important-dates>
- <https://warwick.ac.uk/fac/cross_fac/tia/miua2027/callforpapers/>
- <https://aciids.pwr.edu.pl/2027/>
- <https://faimi-workshop.github.io/2026-miccai>
- <https://unsuremiccai.github.io>
- <https://ieeeaccess.ieee.org/authors/article-processing-charge/>

**Hạn chế:**

- Kết luận "FOCUS không có X" đã được kiểm lại bằng cách đọc toàn văn HTML v3 kể cả phụ lục A–T (23/12/2026). Chưa xem dashboard và repo của FOCUS.
- Không xác nhận được journal của Yew et al. (2501.12016).
- Hạn OMIA và DART 2026 không lấy được.
- Phí APC của Elsevier, PLOS, Nature, ARVO và AAO lấy từ nguồn thứ cấp.
- Hạn của MICCAI 2027 và các hội nghị trong nước năm 2027 chỉ là ước lượng.
