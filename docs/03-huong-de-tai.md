# Các hướng đề tài có thể phát triển thành paper

**Cách tra.** Tra ngày **23/12/2026** bằng web search và trang abs của arXiv. Paper nào cũng đã được tìm thấy với tiêu đề và tác giả khớp. Venue nào chưa xác nhận thì có ghi chú. Link dataset có đánh dấu "(chưa kiểm link)" thì cần mở kiểm tra trước khi dùng.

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

- Train trên EyePACS (hoặc APTOS); test ngoài trên Messidor-2, IDRiD, BRSET.
- Các chế độ train: linear probe, LoRA, full fine-tune (nếu đủ GPU).
- Metric:
  - AUROC (diện tích dưới đường cong ROC) và quadratic kappa cho DR grading;
  - ECE (Expected Calibration Error, sai số hiệu chỉnh xác suất);
  - chênh lệch metric theo subgroup;
  - bootstrap CI 95%;
  - DeLong khi so AUC.
- Bẫy cần tránh: theo arXiv 2512.14499, **FLAIR đã thấy APTOS và IDRiD lúc pretrain**. Nếu test FLAIR trên hai bộ này thì kết quả bị rò rỉ. Phải ghi rõ và loại khỏi test.

**Paper liên quan (2023–2026)**

| Paper | Ghi chú | Link |
|---|---|---|
| Zhou Y. et al., "A foundation model for generalizable disease detection from retinal images" (RETFound), *Nature* 2023 | Paper gốc, dùng cho A2 | <https://doi.org/10.1038/s41586-023-06555-x> |
| Qiu J. et al., "VisionFM: a Multi-Modal Multi-Task Vision Foundation Model for Generalist Ophthalmic Artificial Intelligence," *NEJM AI* 2024 | Retinal FM đối thủ | <https://arxiv.org/abs/2310.04992> |
| Silva-Rodríguez J. et al., FLAIR (vision-language cho fundus) | Venue journal chưa xác nhận | <https://arxiv.org/abs/2308.07898> |
| Hou et al., "Is an Ultra Large Natural Image-Based Foundation Model Superior to a Retina-Specific Model for Detecting Ocular and Systemic Diseases?", arXiv 2025 (sau đăng *Ophthalmology Science*) | DINOv2 hơn RETFound ở bệnh mắt, RETFound hơn ở bệnh toàn thân | <https://arxiv.org/abs/2502.06289> |
| Zhou Y. et al., "Generalist versus Specialist Vision Foundation Models for Ocular Disease and Oculomics," arXiv 2025 | DINOv3 so với RETFound-DINOv2; fine-tune và linear probe | <https://arxiv.org/abs/2509.03421> |
| Isztl D. et al., "When Do Domain-Specific Foundation Models Justify Their Cost? A Systematic Evaluation Across Retinal Imaging Tasks," *PLOS ONE* 2026 | Model nhỏ thường đủ dùng; FM chỉ có lợi ở DR grading | <https://arxiv.org/abs/2511.22001> |
| Zou K. et al., "FusionFM: Fusing Eye-specific Foundational Models for Optimized Ophthalmic Diagnosis," arXiv 2025 | So RETFound, VisionFM, RetiZero, DINORET có external validation | <https://arxiv.org/abs/2508.11721> |

**Dataset**

| Dataset | Truy cập | Link |
|---|---|---|
| BRSET: 16.266 ảnh, 8.524 bệnh nhân, có metadata | PhysioNet, **credentialed** (cần học CITI). **Đăng ký ngay tuần 1** | <https://physionet.org/content/brazilian-ophthalmological/> |
| EyePACS, APTOS 2019 | Kaggle, cần đăng ký | (chưa kiểm link) |
| Messidor-2 | Form của ADCIS | (chưa kiểm link) |
| IDRiD | IEEE DataPort, mở | (chưa kiểm link) |
| ODIR-5K, RFMiD, ADAM (AMD) | grand-challenge hoặc Kaggle | (chưa kiểm link) |

**Khoảng trống (theo lần tra 23/12/2026).** Chưa tìm thấy nghiên cứu nào benchmark **chung** RETFound, VisionFM, FLAIR và DINOv2/v3 với ImageNet CNN/ViT trên DR external validation kèm đường cong low-label và calibration theo subgroup. FusionFM/RetBench không có FLAIR; paper DME (arXiv 2510.07277) chỉ so RETFound với FLAIR.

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

- BraTS 2023/2024 trên Synapse, cần đăng ký: <https://zenodo.org/records/10978907> (mô tả cluster 2024);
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
| Caruso C.M., Soda P., Guarrasi V., "MARIA: a Multimodal Transformer Model for Incomplete Healthcare Data," arXiv 2024 (có thể là bản *Computers in Biology and Medicine* 2025, chưa xác nhận) | <https://arxiv.org/abs/2412.14810> |
| Yao W. et al., "When Does Multimodal Learning Help in Healthcare? A Benchmark on EHR and Chest X-Ray Fusion," arXiv 2026 | <https://arxiv.org/abs/2602.23614> |
| Raghu A. et al., "InSight: AI Mobile Screening Tool for Multiple Eye Disease Detection using Multimodal Fusion," arXiv 2025. Train BRSET, test mBRSET | <https://arxiv.org/abs/2507.12669> |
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
| "Fairness and Robustness of CLIP-Based Models for Chest X-rays," arXiv 2025 | <https://arxiv.org/abs/2507.21291> |
| Calibration trong benchmark fairness cho ung thư da (ISIC), arXiv 2025 | <https://arxiv.org/abs/2511.07700> |
| "Can saliency maps flag chest radiograph classifier errors at a new hospital? An external validation study," arXiv 2026 | <https://arxiv.org/abs/2611.05011> |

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
| "RET-CLIP: A Retinal Image Foundation Model Pre-trained with Clinical Diagnostic Reports," arXiv 2024 (venue chưa xác nhận) | <https://arxiv.org/abs/2405.14137> |

**Khoảng trống.** Benchmark của Shakeri chủ yếu đánh giá in-domain, chưa thấy nghiên cứu nào đánh giá few-shot và PEFT trên **site khác** kèm calibration. Hướng này có thể làm **nhánh RQ phụ của D1**, dùng chung dữ liệu fundus.
