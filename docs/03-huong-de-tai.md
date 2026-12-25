# Các hướng đề tài có thể phát triển thành paper

**Cách tra.** Tra ngày **23/12/2026** (kiểm lại trích dẫn và novelty cùng ngày, xem [`11-cap-nhat-novelty-venue.md`](11-cap-nhat-novelty-venue.md)) bằng web search và trang abs của arXiv. Paper nào cũng đã được tìm thấy với tiêu đề và tác giả khớp. Venue nào chưa xác nhận thì có ghi chú. Link dataset có đánh dấu "(chưa kiểm link)" thì cần mở kiểm tra trước khi dùng.

**Cảnh báo về novelty.** Mục "Khoảng trống" của từng hướng chỉ phản ánh những gì tìm được trong lần tra này, **không phải** kết luận "chưa ai làm". Trước khi khóa câu hỏi nghiên cứu (hết buổi 8), nhóm cần tra lại trên Google Scholar, arXiv, Semantic Scholar và ghi ngày tra vào `PREREG.md`.

**Ràng buộc chung:**

- dữ liệu công khai;
- GPU Colab hoặc Kaggle (khoảng 16 GB VRAM, số giờ giới hạn);
- nhóm 5–6 người, khoảng 8 tuần làm thật;
- phải bám các CĐR G2.1–G2.4, G3.2.

## Tổng quan và khuyến nghị

| Hướng | Chủ đề | Bám buổi | Chi phí GPU | Rủi ro | Khuyến nghị |
|---|---|---|---|---|---|
| **D1** | Foundation model võng mạc so với ImageNet: external validation và ít nhãn | 4, 6, 10, 11 | Thấp–TB | Dataset BRSET cần credential | ⭐ **Chọn chính** |
| D2 | Phân đoạn u não BraTS khi thiếu modality MRI | 5, 10, 11 | **Cao** | Train 3D trên Colab rất chật | Chỉ chọn nếu có GPU riêng |
| D3 | Fusion ảnh và dữ liệu lâm sàng khi thiếu metadata | 11 | Thấp | Paper cùng chủ đề vừa ra 10/2026 | Dự phòng tốt |
| D4 | Calibration và fairness theo nhóm con khi đổi bệnh viện | 10, 12 | Rất thấp | Dễ bị xem chỉ là phân tích | **Ghép vào D1** làm trục đánh giá |
| D5 | VLM y tế few-shot và PEFT, test trên site khác | 11 | Rất thấp | Cạnh tranh cao | Dự phòng hoặc ghép vào D1 |

**Đề xuất cho nhóm: D1, với D4 làm trục đánh giá và D5 làm nhánh mở rộng.** Lý do:

- Hướng này đi thẳng theo mạch của môn: buổi 4 phân loại AMD trên fundus, buổi 11 học RETFound, buổi 12 calibration và fairness.
- Mọi thí nghiệm đều là ảnh 2D, chạy linear probe hoặc LoRA, vừa GPU Kaggle.
- Cùng một pipeline cho ra đủ các phần mà paper cần: so sánh mô hình, kiểm định thống kê, external validation, calibration, subgroup.

---

## D1. Foundation model võng mạc so với ImageNet: external validation và low-label ⭐

**Câu hỏi nghiên cứu gợi ý**

- **RQ1.** Khi đánh giá trên **site ngoài**, retinal FM (RETFound, VisionFM, FLAIR) có hơn foundation model tổng quát (DINOv2/v3) và ImageNet CNN/ViT không?
- **RQ2.** Lợi thế đó (nếu có) thay đổi thế nào ở các mức 1, 5, 10 và 100% nhãn?
- **RQ3.** Mô hình nào giữ được calibration tốt và chênh lệch nhỏ giữa các nhóm con (giới, tuổi, loại máy) khi đổi domain?

**Thiết kế tối thiểu**

- Train trên EyePACS (chia val theo bệnh nhân); test ngoài chính trên **Messidor-2** (nhãn Krause) và **mBRSET**; BRSET là test phụ. IDRiD, APTOS chỉ để đối chiếu. Không dùng APTOS làm nguồn train vì APTOS không có patient ID.
- Bộ nào model đã thấy lúc pretrain thì không tính là test ngoài sạch cho model đó: với FLAIR chỉ mBRSET và FGADR là sạch, Messidor-2 chưa rõ. Bảng kết quả cần cột "đã thấy lúc pretrain". Chi tiết ở [`08-dataset.md`](08-dataset.md), mục 2 và 4.
- Các chế độ train: linear probe, LoRA, full fine-tune (nếu đủ GPU).
- Metric:
  - AUROC (diện tích dưới đường cong ROC) và quadratic kappa cho DR grading;
  - ECE (Expected Calibration Error, sai số hiệu chỉnh xác suất);
  - chênh lệch metric theo subgroup;
  - bootstrap CI 95%;
  - DeLong khi so AUC.
- Bẫy cần tránh: **dữ liệu test đã nằm trong dữ liệu pretrain của FM.** Theo README của FLAIR, FLAIR đã pretrain trên APTOS, IDRiD, EyePACS, ODIR, RFMiD, PAPILA, BRSET, DDR, AIROGS (Guo J. et al., ReVision, arXiv 2512.14499, Extended Data Fig. 1 cũng ghi nhận APTOS và IDRiD). RETFound đã pretrain trên EyePACS. Test FM trên các bộ này thì kết quả bị rò rỉ: phải ghi rõ và loại khỏi test của model tương ứng. Bảng đầy đủ ở [`08-dataset.md`](08-dataset.md).

**Paper liên quan (2023–2026)**

| Paper | Ghi chú | Link |
|---|---|---|
| Zhou Y. et al., "A foundation model for generalizable disease detection from retinal images" (RETFound), *Nature* 2023 | Paper gốc, dùng cho A2 | <https://doi.org/10.1038/s41586-023-06555-x> |
| Qiu J. et al., "VisionFM: a Multi-Modal Multi-Task Vision Foundation Model for Generalist Ophthalmic Artificial Intelligence," *NEJM AI* 2024 | Retinal FM đối thủ | <https://arxiv.org/abs/2310.04992> |
| Silva-Rodríguez J. et al., "A Foundation Language-Image Model of the Retina (FLAIR): Encoding Expert Knowledge in Text Supervision," *Medical Image Analysis* 99:103357, 2025 | Vision-language cho fundus | <https://doi.org/10.1016/j.media.2024.103357>, <https://arxiv.org/abs/2308.07898> |
| Hou et al., "Can a Natural Image-Based Foundation Model Outperform a Retina-Specific Model in Detecting Ocular and Systemic Diseases?", *Ophthalmology Science* 2026. Bản arXiv 2025 có tên "Is an Ultra Large Natural Image-Based Foundation Model Superior to…" | DINOv2 hơn RETFound ở bệnh mắt, RETFound hơn ở bệnh toàn thân | <https://doi.org/10.1016/j.xops.2025.100923>, <https://arxiv.org/abs/2502.06289> |
| Zhou Y. et al., "Generalist versus Specialist Vision Foundation Models for Ocular Disease and Oculomics," arXiv 2025 | DINOv3 so với RETFound-DINOv2; fine-tune và linear probe | <https://arxiv.org/abs/2509.03421> |
| Isztl D. et al., "Compact vision models match domain-specific foundation models for several retinal imaging classification tasks: A systematic benchmark," *PLOS ONE* 21(8): e0356202, 2026. Bản arXiv có tên "When Do Domain-Specific Foundation Models Justify Their Cost?…" | Model nhỏ thường đủ dùng; FM chỉ có lợi ở DR grading | <https://doi.org/10.1371/journal.pone.0356202>, <https://arxiv.org/abs/2511.22001> |
| Zou K. et al., "FusionFM: Fusing Eye-specific Foundational Models for Optimized Ophthalmic Diagnosis," arXiv 2025 | So RETFound, VisionFM, RetiZero, DINORET có external validation | <https://arxiv.org/abs/2508.11721> |
| Zou K. et al., "RetBench: Which Ophthalmic Foundation Model Performs Best and Why?", OMIA 2025 (LNCS) | Benchmark RETFound, VisionFM, RetiZero, DINORET; không có FLAIR | <https://doi.org/10.1007/978-3-032-10351-2_8> |
| Restrepo D. et al., "FOCUS: Benchmarking Retinal Model Generalization from Foundation Vision Encoders to Multimodal LLMs," NeurIPS 2026 (Evaluations & Datasets Track) | **Đối thủ gần nhất.** RETFound, VisionFM, FLAIR, DINOv2/v3 trên 10 bộ fundus, có ECE và gap tuổi/giới. Nhưng linear probe train và test trong cùng dataset. Phân tích chi tiết ở [`11-cap-nhat-novelty-venue.md`](11-cap-nhat-novelty-venue.md) | <https://arxiv.org/abs/2609.33158> |
| Yew S.M.E. et al., "Are Traditional Deep Learning Model Approaches as Effective as a Retinal-Specific Foundation Model for Ocular and Systemic Disease Detection?", arXiv 2025 | RETFound so với ImageNet CNN/ViT ở nhiều mức dữ liệu, test ngoài IDRiD, Messidor-2 | <https://arxiv.org/abs/2501.12016> |

**Dataset**

| Dataset | Truy cập | Link |
|---|---|---|
| BRSET: 16.266 ảnh, 8.524 bệnh nhân, có metadata | PhysioNet, **credentialed** (cần học CITI). **Đăng ký ngay sau buổi 1** | <https://physionet.org/content/brazilian-ophthalmological/> |
| EyePACS, APTOS 2019 | Kaggle, cần đăng ký | (chưa kiểm link) |
| Messidor-2 | Form của ADCIS | (chưa kiểm link) |
| IDRiD | IEEE DataPort, mở | (chưa kiểm link) |
| ODIR-5K, RFMiD, ADAM (AMD) | grand-challenge hoặc Kaggle | (chưa kiểm link) |

**Khoảng trống (cập nhật 23/12/2026, sau khi đọc toàn văn FOCUS).** FOCUS (NeurIPS 2026) đã benchmark chung RETFound, VisionFM, FLAIR và DINOv2/v3 trên nhiều dataset fundus, kèm ECE và gap tuổi/giới. Vì vậy **không được** viết "chưa ai benchmark chung các FM này". Những gì FOCUS chưa làm (đã đối chiếu phụ lục):

- train nguồn → test đích cho encoder FM (FOCUS train và test linear probe trong cùng dataset, Phụ lục C.1);
- baseline ImageNet CNN (ResNet, ConvNeXt, EfficientNet);
- đường cong low-label;
- post-hoc recalibration (temperature scaling) khi đổi site;
- subgroup theo loại máy chụp; EyePACS; DeLong.

Yew 2025 có low-label và ImageNet baseline nhưng không có VisionFM, FLAIR, DINOv2, calibration hay fairness. FusionFM/RetBench không có FLAIR. Paper DME (Arellano & Orlando, SIPAIM 2025, arXiv 2510.07277) so RETFound, FLAIR và EfficientNet-B0; EfficientNet-B0 ngang hoặc hơn hai FM.

**Định vị lại D1:** mở rộng FOCUS theo trục **ngân sách nhãn × đổi site × recalibration**, kèm subgroup camera/tuổi/giới. RQ chỉnh lại nằm ở [`11-cap-nhat-novelty-venue.md`](11-cap-nhat-novelty-venue.md), mục A2.

**Phương án nếu không có BRSET:** dùng ODIR-5K (có tuổi và giới) cho phần phân tích subgroup.

---

## D2. Phân đoạn u não BraTS khi thiếu modality MRI

**RQ gợi ý.** Khi **cùng ngân sách GPU-giờ** và đánh giá trên BraTS 2023/2024, nnU-Net (ResEnc-M) train với modality dropout có ngang hoặc hơn các mô hình chuyên cho missing-modality, Swin UNETR và MedSAM/MedSAM2 có box prompt không? Đánh giá trên đủ 15 tổ hợp modality.

| Paper | Link |
|---|---|
| Isensee F. et al., "nnU-Net Revisited: A Call for Rigorous Validation in 3D Medical Image Segmentation," MICCAI 2024 | <https://arxiv.org/abs/2404.09556> |
| Ma J. et al., "Segment anything in medical images" (MedSAM), *Nature Communications* 2024 | <https://doi.org/10.1038/s41467-024-44824-z> |
| Ma J. et al., "MedSAM2: Segment Anything in 3D Medical Images and Videos," arXiv 2025. Khác với "Medical SAM 2" (arXiv 2408.00874) | <https://arxiv.org/abs/2504.03600> |
| Rudie et al., "The 2024 Brain Tumor Segmentation (BraTS) Challenge: Glioma Segmentation on Post-treatment MRI," arXiv 2024 | <https://arxiv.org/abs/2405.18368> |
| Song P. et al., "Uni-Encoder Meets Multi-Encoders: Representation Before Fusion for Brain Tumor Segmentation with Missing Modalities," CVPR 2026 | <https://arxiv.org/abs/2604.22177> |
| Các paper missing-modality khác (đa số dùng BraTS 2018/2020): MMTSeg, AMGFormer | <https://arxiv.org/abs/2404.14019>, <https://arxiv.org/abs/2601.19349> |

**Dataset:**

- BraTS 2023/2024 trên Synapse, cần đăng ký. Link Zenodo <https://zenodo.org/records/10978907> chỉ là file PDF mô tả cluster 2024, **không chứa ảnh**;
- BraTS 2021 có mirror trên Kaggle (chưa kiểm link).

**Khoảng trống.** Các paper missing-modality ít khi so với nnU-Net train kèm modality dropout, đúng kiểu baseline yếu mà "nnU-Net Revisited" phê phán. **Rủi ro:** train 3D trên Colab buộc phải cắt bớt epoch hoặc fold, và phải báo cáo minh bạch điều này.

---

## D3. Fusion ảnh và dữ liệu lâm sàng khi thiếu metadata

**RQ gợi ý.** Fusion kiểu early, intermediate hay late bền nhất khi metadata bị thiếu? Xét ba kiểu thiếu:

- MCAR: thiếu hoàn toàn ngẫu nhiên;
- MNAR: thiếu phụ thuộc chính giá trị bị thiếu;
- thiếu thật sự đang có trong dataset.

Mỗi kiểu fusion được đánh giá cả trên test ngoài.

| Paper | Link |
|---|---|
| Huang S.-C. et al., "Fusion of medical imaging and electronic health records using deep learning: a systematic review and implementation guidelines," *npj Digital Medicine* 2020 | <https://doi.org/10.1038/s41746-020-00341-z> |
| Caruso C.M., Soda P., Guarrasi V., "MARIA: a Multimodal Transformer Model for Incomplete Healthcare Data," *Computers in Biology and Medicine* 196 (2025) | <https://doi.org/10.1016/j.compbiomed.2025.110843>, <https://arxiv.org/abs/2412.14810> |
| Yao W. et al., "When Does Multimodal Learning Help in Healthcare? A Benchmark on EHR and Chest X-Ray Fusion," arXiv 2026 | <https://arxiv.org/abs/2602.23614> |
| Raghu A. et al., "InSight: AI Mobile Screening Tool for Multiple Eye Disease Detection using Multimodal Fusion," arXiv 2025. Train và đánh giá trên cả BRSET và mBRSET | <https://arxiv.org/abs/2507.12669> |
| Barua A. et al., "Masked Privileged-Information Distillation for Multimodal Skin Lesion Classification Under Missing Clinical Metadata," arXiv 10/2026. Dùng PAD-UFES-20, **rất gần hướng này** | <https://arxiv.org/abs/2610.03991> |

**Dataset:**

- PAD-UFES-20 (2.298 ảnh, 26 trường metadata), Mendeley Data, mở. Bài mô tả dataset: <https://arxiv.org/abs/2007.00478>.
- HAM10000 và ISIC, mở (chưa kiểm link).
- BRSET, credentialed.

**Khoảng trống.** Fusion có metadata bị thiếu đã có người làm (Barua 2026). Phần đóng góp còn lại là **benchmark có kiểm soát**: các kiểu fusion × các cơ chế thiếu × external validation × calibration.

---

## D4. Calibration và fairness theo nhóm con khi đổi bệnh viện (trục đánh giá)

**RQ gợi ý.** Khi chuyển site (ví dụ train CheXpert, test NIH hoặc MIMIC), chênh lệch ECE giữa các nhóm con thay đổi ra sao? Temperature scaling có thu hẹp chênh lệch đó không? Saliency map có còn trỏ đúng vùng tổn thương không?

| Paper | Link |
|---|---|
| Yang Y. et al., "The limits of fair medical imaging AI in real-world generalization," *Nature Medicine* 2024 | <https://doi.org/10.1038/s41591-024-03113-4> |
| Brown A. et al., "Detecting shortcut learning for fair medical AI using shortcut testing," *Nature Communications* 2023 | <https://doi.org/10.1038/s41467-023-39902-7> |
| Jin R. et al., "FairMedFM: Fairness Benchmarking for Medical Imaging Foundation Models," NeurIPS 2024 Datasets & Benchmarks | <https://arxiv.org/abs/2407.00983> |
| Sourget T. et al., "Fairness and Robustness of CLIP-Based Models for Chest X-rays," FAIMI workshop, MICCAI 2025 | <https://arxiv.org/abs/2507.21291> |
| Dominique B. et al., "On the Role of Calibration in Benchmarking Algorithmic Fairness for Skin Cancer Detection," MELBA 2025 | <https://arxiv.org/abs/2511.07700> |
| Chapagai A. et al., "Can saliency maps flag chest radiograph classifier errors at a new hospital? An external validation study," arXiv 2026 | <https://arxiv.org/abs/2611.05011> |

**Dataset:**

- NIH ChestX-ray14, mở;
- CheXpert, cần đăng ký;
- MIMIC-CXR, credentialed;
- Fitzpatrick17k, mở (<https://arxiv.org/abs/2104.09957>);
- DDI, cần đăng ký.

Các link chưa ghi ở trên đều chưa kiểm.

**Cách dùng.** Nếu đứng riêng, hướng này dễ bị reviewer xem là chỉ phân tích. **Nên ghép vào D1**: áp dụng cùng bộ phân tích calibration, subgroup và saliency cho các mô hình fundus.

---

## D5. VLM y tế few-shot và PEFT, test trên site khác

**RQ gợi ý.** Ở chế độ k-shot, các cách adapt mô hình sau giữ hiệu năng ra sao khi test trên **site khác**, xét cả calibration?

- linear probe;
- CLIP-Adapter;
- LoRA;
- prompt tuning.

Các mô hình được adapt: BiomedCLIP, FLAIR/RET-CLIP và ImageNet ViT.

| Paper | Link |
|---|---|
| Zhang S. et al., BiomedCLIP, *NEJM AI* 2(1) 2025 | <https://doi.org/10.1056/AIoa2400640> |
| Shakeri F. et al., "Few-shot Adaptation of Medical Vision-Language Models," MICCAI 2024 (có code benchmark) | <https://arxiv.org/abs/2409.03868> |
| Shakeri F. et al., "Few-Shot, Now for Real: Medical VLMs Adaptation without Balanced Sets or Validation," MICCAI 2025 | <https://arxiv.org/abs/2506.17500> |
| Dutt R. et al., "Parameter-Efficient Fine-Tuning for Medical Image Analysis: The Missed Opportunity," MIDL 2024 | <https://arxiv.org/abs/2305.08252> |
| Du J. et al., "RET-CLIP: A Retinal Image Foundation Model Pre-trained with Clinical Diagnostic Reports," MICCAI 2024 | <https://arxiv.org/abs/2405.14137> |

**Khoảng trống.** Benchmark của Shakeri chủ yếu đánh giá in-domain, chưa thấy nghiên cứu nào đánh giá few-shot và PEFT trên **site khác** kèm calibration. Hướng này có thể làm **nhánh RQ phụ của D1**, dùng chung dữ liệu fundus.
