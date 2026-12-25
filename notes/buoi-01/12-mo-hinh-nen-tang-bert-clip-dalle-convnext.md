# 12. Bốn họ mô hình nền tảng: BERT, CLIP, DALL-E, ConvNeXt

Note này giới thiệu bốn họ mô hình hay gặp nhất khi đọc paper AI y khoa hiện nay. Với mỗi họ, note trình bày ý tưởng cốt lõi, các kỹ thuật tối ưu, các biến thể y khoa phổ biến, và cách dùng trong đồ án. Đây là phần "nhìn trước": chi tiết kỹ thuật được học ở buổi 4, 6, 10 và 11.

| Họ | Loại | Dữ liệu vào → ra | Vai trò trong AI y khoa | Buổi |
|---|---|---|---|---|
| **BERT** | Transformer encoder cho văn bản | Văn bản → biểu diễn (embedding) từng token và cả câu | Đọc báo cáo, ghi chú lâm sàng; **trích nhãn từ báo cáo**; bộ mã hóa văn bản trong CLIP y khoa | 11 (fusion, ảnh–văn bản) |
| **CLIP** | Học tương phản ảnh–văn bản | Ảnh và văn bản → hai embedding trong cùng không gian | Phân loại **zero-shot**, truy vấn ảnh bằng văn bản, foundation model ảnh–văn bản | 11 |
| **DALL-E** (và mô hình khuếch tán) | Sinh ảnh từ văn bản | Văn bản → ảnh | Tạo **dữ liệu tổng hợp**, tăng cường dữ liệu, bảo vệ quyền riêng tư; còn ở mức nghiên cứu | 11, 12 |
| **ConvNeXt** | CNN hiện đại | Ảnh → đặc trưng, nhãn | **Baseline mạnh** cho phân loại; khối cơ bản cho phân đoạn (MedNeXt) | 4, 6, 10 |

Quan hệ giữa các họ:

- Bộ mã hóa văn bản của CLIP là một Transformer giống BERT. CLIP y khoa thường **thay luôn bằng một BERT y khoa** (BiomedCLIP dùng PubMedBERT; FLAIR dùng Bio_ClinicalBERT).
- DALL-E 2 **dùng CLIP** để nối văn bản với ảnh.
- ConvNeXt có thể làm bộ mã hóa ảnh cho CLIP (OpenCLIP có các bản ConvNeXt).

Ngày tra: **25/12/2026**. Bài báo kiểm qua Crossref hoặc arXiv API. ID mô hình và license kiểm qua Hugging Face API. Code trong note **chưa chạy**; code đã chạy cho timm, BiomedCLIP và LoRA nằm ở [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md).

---

## 12.1. BERT

### Ý tưởng cốt lõi

**BERT** (*Bidirectional Encoder Representations from Transformers*; Devlin et al., NAACL 2019) là phần **encoder** của Transformer, được pretrain tự giám sát trên văn bản lớn (BooksCorpus và Wikipedia tiếng Anh). Sau đó mô hình được **tinh chỉnh** cho từng tác vụ.

- **Hai chiều (bidirectional):** mỗi token nhìn được cả ngữ cảnh bên trái lẫn bên phải. GPT thì chỉ nhìn bên trái.
- **Hai mục tiêu pretrain:**
  1. **Masked Language Modeling (MLM):** chọn ngẫu nhiên 15% token để dự đoán lại. Trong số đó, 80% được thay bằng `[MASK]`, 10% thay bằng token ngẫu nhiên, 10% giữ nguyên.
  2. **Next Sentence Prediction (NSP):** đoán câu B có đứng ngay sau câu A không. RoBERTa sau này cho thấy NSP không cần thiết.
- **Đầu vào:** `[CLS] câu A [SEP] câu B [SEP]`, tách từ bằng WordPiece (khoảng 30.000 từ vựng), **tối đa 512 token**.
- **Kích thước:** BERT-base có 12 lớp, 768 chiều, 12 head, khoảng 110 triệu tham số. BERT-large có 24 lớp, 1.024 chiều, khoảng 340 triệu tham số.
- **Dùng cho tác vụ:** vector `[CLS]` cho phân loại câu hoặc văn bản; vector từng token cho nhận dạng thực thể (NER).

### Tối ưu và biến thể tổng quát

| Biến thể | Thay đổi | Ý nghĩa |
|---|---|---|
| RoBERTa (Liu et al., 2019) | Bỏ NSP, che token động mỗi epoch, nhiều dữ liệu và batch lớn hơn | Cho thấy BERT gốc **chưa được huấn luyện đủ**. Bài học: công thức huấn luyện quan trọng ngang kiến trúc |
| DistilBERT (Sanh et al., 2019) | Chưng cất tri thức (knowledge distillation) | Nhỏ hơn khoảng 40%, nhanh hơn, giữ gần hết hiệu năng. Hợp với GPU Colab |
| Tiếp tục pretrain theo miền (Gururangan et al., 2020, "Don't Stop Pretraining") | Pretrain thêm MLM trên văn bản của miền đích | Cải thiện rõ khi miền khác xa Wikipedia, ví dụ y khoa |
| LoRA (Hu et al., 2021) | Chỉ học ma trận hạng thấp cộng vào trọng số | Tinh chỉnh mô hình lớn với ít bộ nhớ |

**Khi tinh chỉnh BERT** (các giá trị thường dùng, cần tune lại): learning rate 2e-5 đến 5e-5, 2–4 epoch, có warmup, optimizer AdamW. Văn bản dài hơn 512 token thì cắt bớt hoặc chia đoạn rồi gộp kết quả.

### BERT trong y khoa

| Mô hình | Cách tạo | Dữ liệu | Dùng khi | Hugging Face ID (license) |
|---|---|---|---|---|
| **BioBERT** (Lee et al., *Bioinformatics* 2020) | Khởi tạo từ BERT, pretrain thêm | PubMed abstract, PMC full text | Văn bản y sinh học | `dmis-lab/biobert-v1.1` (không ghi license trên HF) |
| **ClinicalBERT** (Alsentzer et al., 2019) | Khởi tạo từ BioBERT, pretrain thêm | Ghi chú lâm sàng MIMIC-III | **Ghi chú lâm sàng**, báo cáo | `emilyalsentzer/Bio_ClinicalBERT` (MIT) |
| **PubMedBERT / BiomedBERT** (Gu et al., *ACM HEALTH* 2022) | **Pretrain từ đầu** với từ vựng y sinh | PubMed | Văn bản y sinh. Cho thấy pretrain từ đầu tốt hơn khi có đủ dữ liệu miền | `microsoft/BiomedNLP-BiomedBERT-base-uncased-abstract-fulltext` (MIT) |
| **CXR-BERT** (Boecking et al., ECCV 2022, BioViL) | Pretrain chuyên cho báo cáo X-quang ngực | PubMed, MIMIC-III, MIMIC-CXR | Báo cáo CXR, ghép với ảnh | `microsoft/BiomedVLP-CXR-BERT-specialized` (MIT) |
| **CheXbert** (Smit et al., EMNLP 2020) | BERT tinh chỉnh để **gán nhãn tự động** | Báo cáo CXR, nhãn của bác sĩ và của công cụ dựa trên luật | Trích 14 nhãn CheXpert từ báo cáo X-quang ngực | Theo repo của tác giả |
| **RadBERT** | BERT cho báo cáo chẩn đoán hình ảnh | Báo cáo radiology | Văn bản radiology | `StanfordAIMI/RadBERT` (MIT) |
| **GatorTron** (Yang et al., *npj Digit. Med.* 2022) | Mô hình lớn, đến 8,9 tỷ tham số | Hơn 90 tỷ từ, phần lớn là văn bản lâm sàng của UF Health | EHR quy mô lớn | `UFNLP/gatortron-base` (Apache-2.0) |

**Liên quan đến môn học:**

- **Nhãn của dataset ảnh có thể do BERT tạo ra.** Nhãn CheXpert và MIMIC-CXR-JPG được trích tự động từ báo cáo bằng công cụ dựa trên luật (CheXpert labeler, NegBio), và CheXbert là bản cải tiến dùng BERT. Hiệu năng mô hình ảnh bị giới hạn bởi chất lượng của bộ trích nhãn này (note 2).
- **Fusion ảnh và văn bản ở buổi 11:** BERT y khoa mã hóa báo cáo hoặc ghi chú, rồi ghép với đặc trưng ảnh.
- **Văn bản tiếng Việt:** các mô hình trên đều là tiếng Anh. Note này chưa khảo sát BERT y khoa tiếng Việt.

**Bẫy:** báo cáo chứa thông tin cá nhân, nên phải ẩn danh trước khi dùng. Câu phủ định như "không thấy tràn khí" dễ bị mô hình nhầm. Báo cáo được viết **sau** khi bác sĩ xem ảnh, nên dùng báo cáo làm đầu vào cho bài toán chẩn đoán là **rò rỉ nhãn**.

---

## 12.2. CLIP

Phần CLIP, ConVIRT, GLoRIA, BiomedCLIP và loss tương phản (code đã chạy) có ở [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md), mục 11.4. Ở đây chỉ tóm tắt và bổ sung phần tối ưu cùng các biến thể y khoa.

### Ý tưởng cốt lõi

**CLIP** (*Contrastive Language–Image Pre-training*; Radford et al., ICML 2021):

- **Hai bộ mã hóa:** ảnh (ResNet hoặc ViT) và văn bản (Transformer). Mỗi bên chiếu ra một vector, đã chuẩn hóa L2.
- **Loss tương phản đối xứng (InfoNCE):** trong một batch N cặp, kéo N cặp đúng lại gần và đẩy N² − N cặp sai ra xa. Có tham số nhiệt độ học được.
- **Dữ liệu:** 400 triệu cặp ảnh–chú thích lấy từ internet.
- **Zero-shot:** biến mỗi lớp thành câu, ví dụ "a photo of a {lớp}". Ảnh được gán vào lớp có câu gần nhất, không cần train thêm.

### Tối ưu và biến thể tổng quát

| Kỹ thuật | Ý tưởng | Dùng khi |
|---|---|---|
| **Prompt engineering và prompt ensembling** | Viết nhiều câu mô tả cho mỗi lớp rồi lấy trung bình embedding | Zero-shot. Rất nhạy với cách viết prompt, đặc biệt trong y khoa |
| **Linear probe** | Giữ nguyên encoder, chỉ train một lớp tuyến tính trên đặc trưng ảnh | Baseline rẻ, ổn định. Code ở `docs/09` |
| **CoOp** (Zhou et al., IJCV 2022) | Học "vector prompt" thay cho câu viết tay | Few-shot |
| **CLIP-Adapter** (Gao et al., 2021) | Thêm module nhỏ sau encoder | Few-shot, ít tham số |
| **WiSE-FT** (Wortsman et al., CVPR 2022) | Nội suy trọng số giữa mô hình zero-shot và mô hình đã tinh chỉnh | Giữ **độ bền với domain shift** sau khi tinh chỉnh |
| **SigLIP** (Zhai et al., ICCV 2023) | Thay softmax bằng loss sigmoid theo từng cặp | Không cần batch rất lớn; hiệu quả hơn khi tài nguyên hạn chế |
| **OpenCLIP** (Cherti et al., CVPR 2023) | Bản mở, huấn luyện lại trên LAION, có scaling laws | Có nhiều backbone (ViT, ConvNeXt), license mở |

**Lưu ý thực hành:** loss tương phản cần **batch lớn** (CLIP gốc dùng 32.768) để có nhiều cặp âm. Với GPU Colab hay Kaggle, **không pretrain CLIP từ đầu**; hãy dùng trọng số có sẵn rồi linear probe, LoRA hoặc tinh chỉnh với learning rate nhỏ.

### CLIP trong y khoa

| Mô hình | Miền | Dữ liệu pretrain | Điểm chính | Hugging Face ID (license) |
|---|---|---|---|---|
| ConVIRT (Zhang et al., MLHC 2022) | CXR, xương | Ảnh và báo cáo | Tiền thân y khoa của CLIP | (đã có trong `docs/05`) |
| GLoRIA (Huang et al., ICCV 2021) | CXR | CheXpert | Ghép cả toàn cục lẫn cục bộ (vùng ảnh với từ) | (đã có trong `docs/05`) |
| **MedCLIP** (Wang et al., EMNLP 2022) | CXR | Ảnh và văn bản **không ghép cặp** | Tách rời ảnh và văn bản để tăng dữ liệu; xử lý "âm tính giả" khi hai báo cáo khác nhau nhưng cùng nghĩa | Theo repo |
| **CheXzero** (Tiu et al., *Nat. Biomed. Eng.* 2022) | CXR | MIMIC-CXR | **Zero-shot** phát hiện bệnh lý trên CXR, đạt mức gần bác sĩ trên một số bệnh mà không cần nhãn | Theo repo |
| **BiomedCLIP** (Zhang et al., *NEJM AI* 2025) | Đa miền | PMC-15M: 15 triệu cặp từ bài báo khoa học | Encoder văn bản là PubMedBERT. Phổ biến làm baseline | `microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224` (MIT) |
| **PLIP** (Huang et al., *Nat. Med.* 2023) | Giải phẫu bệnh | Ảnh và chú thích trên Twitter y khoa | Nguồn dữ liệu sáng tạo; zero-shot và truy vấn | `vinid/plip` (không ghi license trên HF) |
| **CONCH** (Lu et al., *Nat. Med.* 2024) | Giải phẫu bệnh | Hơn 1 triệu cặp ảnh–chú thích | Một trong các foundation model giải phẫu bệnh mạnh | `MahmoodLab/CONCH` (**gated**, CC-BY-NC-ND-4.0) |
| **FLAIR** (Silva-Rodríguez et al., *MedIA* 2025) | **Fundus** | 38 dataset fundus | Dùng tri thức chuyên gia làm văn bản giám sát. **Đã thấy nhiều dataset test công khai** | Xem [`docs/09`](../../docs/09-mo-hinh-va-cong-cu.md) |
| RET-CLIP (Du et al., MICCAI 2024) | Fundus | Dữ liệu riêng của Bệnh viện Tongren | Ghép ảnh hai mắt với báo cáo chẩn đoán | Xem `docs/03` |

**Liên quan đồ án D1/D5:** BiomedCLIP và FLAIR là các mô hình ảnh–văn bản được nhắc trong [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md). Trước khi dùng, kiểm tra **ma trận rò rỉ pretrain** ở [`docs/08-dataset.md`](../../docs/08-dataset.md), mục 2: FLAIR đã thấy APTOS, IDRiD, EyePACS, BRSET và nhiều bộ khác.

**Bẫy:**

- Kết quả zero-shot **dao động mạnh theo prompt**. Phải cố định prompt trước khi xem test, và báo cáo nguyên văn prompt trong paper.
- Mô hình CLIP y khoa có thể kém công bằng giữa các nhóm con (xem Sourget et al., FAIMI 2025 trong `docs/03`).
- Văn bản pretrain từ bài báo khoa học (PMC) khác với báo cáo lâm sàng thật.

---

## 12.3. DALL-E và mô hình khuếch tán

### Ba thế hệ DALL-E

| Phiên bản | Năm | Cách hoạt động |
|---|---|---|
| **DALL-E** (Ramesh et al., ICML 2021) | 2021 | Nén ảnh thành token rời rạc bằng **discrete VAE**, rồi một Transformer **tự hồi quy** (12 tỷ tham số) sinh lần lượt token văn bản rồi token ảnh |
| **DALL-E 2** (Ramesh et al., 2022, "unCLIP") | 2022 | Văn bản → embedding văn bản CLIP → **prior** sinh embedding ảnh CLIP → **decoder khuếch tán** sinh ảnh. Dùng CLIP làm cầu nối |
| **DALL-E 3** (OpenAI, 2023) | 2023 | Cải thiện độ bám sát prompt bằng cách **viết lại chú thích** (recaptioning) dữ liệu train cho chi tiết hơn; tích hợp vào ChatGPT |

Sau đó OpenAI chuyển sang tạo ảnh trực tiếp trong GPT-4o (thông báo "Introducing 4o Image Generation", 2025).

**DALL-E không công khai trọng số.** Vì vậy nghiên cứu y khoa hầu như dùng các **mô hình khuếch tán mở** như Stable Diffusion, không dùng DALL-E. Hiểu DALL-E chủ yếu để hiểu ý tưởng sinh ảnh có điều kiện bằng văn bản.

### Mô hình khuếch tán: ý tưởng cốt lõi

- **DDPM** (Ho et al., 2020): **quá trình xuôi** thêm nhiễu Gaussian dần qua T bước cho đến khi ảnh thành nhiễu thuần. Mạng nơ-ron (thường là **U-Net**, cùng kiến trúc với buổi 5) học **quá trình ngược**: dự đoán nhiễu để khử dần.
- **Loss** rất đơn giản: sai số bình phương giữa nhiễu thật và nhiễu dự đoán.
- **Có điều kiện theo văn bản:** embedding văn bản (từ CLIP hoặc từ mô hình ngôn ngữ) được đưa vào U-Net qua cross-attention.

### Tối ưu

| Kỹ thuật | Ý tưởng | Lợi ích |
|---|---|---|
| **Latent diffusion** (Rombach et al., CVPR 2022; nền của Stable Diffusion) | Khuếch tán trong **không gian ẩn** của một autoencoder thay vì trên pixel | Giảm mạnh tính toán; là lý do sinh ảnh chạy được trên GPU phổ thông |
| **DDIM** (Song et al., 2020) | Bộ lấy mẫu không ngẫu nhiên | Giảm số bước lấy mẫu từ cỡ 1.000 xuống vài chục |
| **Classifier-free guidance** (Ho & Salimans, 2022) | Trộn dự đoán có điều kiện và không điều kiện theo một hệ số | Ảnh bám sát prompt hơn, đổi lại giảm đa dạng |
| Tinh chỉnh bằng LoRA | Chỉ học phần hạng thấp | Thích nghi Stable Diffusion cho ảnh y khoa với ít tài nguyên |

### Mô hình sinh ảnh trong y khoa

| Nghiên cứu | Nội dung | Bài học |
|---|---|---|
| **RoentGen** (Chambon et al., arXiv 2022; Bluethgen et al., *Nat. Biomed. Eng.* 2024) | Tinh chỉnh Stable Diffusion trên cặp CXR và báo cáo MIMIC-CXR để **sinh X-quang ngực từ văn bản** | Ảnh y khoa có thể sinh có điều kiện theo mô tả lâm sàng. Có repo `stanfordmimi/RoentGen-v2` trên HF (gated, MIT) |
| Pinaya et al. (2022) | Latent diffusion sinh **MRI não 3D** có điều kiện theo tuổi, giới, thể tích não | Sinh ảnh 3D có điều kiện theo đặc điểm bệnh nhân |
| Khader et al. (*Sci. Rep.* 2023) | DDPM sinh ảnh y khoa 3D (MRI, CT) | Dữ liệu tổng hợp hỗ trợ học tự giám sát |
| **Ktena et al. (*Nat. Med.* 2024)** | Dùng dữ liệu sinh bởi mô hình khuếch tán để tăng cường dữ liệu train cho giải phẫu bệnh, CXR và da liễu | **Cải thiện độ bền và độ công bằng** của bộ phân loại khi có domain shift. Liên quan trực tiếp hướng D4 |
| Kazerouni et al. (*MedIA* 2023) | Tổng quan mô hình khuếch tán trong ảnh y khoa | Điểm bắt đầu để đọc |

**Bẫy, đặc biệt quan trọng trong y khoa:**

- **Ghi nhớ dữ liệu train (memorization).** Carlini et al. (2023) trích lại được ảnh train từ mô hình khuếch tán. Với ảnh bệnh nhân, đây là rủi ro **quyền riêng tư**. Cần kiểm tra ảnh sinh ra có gần trùng ảnh train không (tìm láng giềng gần nhất).
- **FID không phù hợp cho ảnh y khoa.** FID (Heusel et al., 2017) dùng đặc trưng Inception học trên ImageNet. Nên đánh giá bằng: đặc trưng từ mô hình y khoa; **bác sĩ đánh giá** (có phân biệt được ảnh thật và ảnh giả không); và **giá trị thực dụng** (train trên dữ liệu tổng hợp, test trên dữ liệu thật).
- **Ảo giác giải phẫu.** Ảnh trông thật nhưng có thể sai giải phẫu hoặc có tổn thương không tồn tại.
- **Rò rỉ khi chia tập.** Mô hình sinh phải train **chỉ trên tập train**. Nếu train trên toàn bộ dữ liệu rồi dùng ảnh sinh ra để train bộ phân loại, thông tin của tập test đã lọt vào.
- **Theo FDA, đến 09/2026 chưa có thiết bị y tế nào dựa trên generative AI được cấp phép** (thông tin từ nguồn thứ cấp, xem [`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md)). Dữ liệu tổng hợp hiện chủ yếu dùng trong nghiên cứu.

---

## 12.4. ConvNeXt

### Ý tưởng cốt lõi

**ConvNeXt** (Liu et al., CVPR 2022, "A ConvNet for the 2020s") trả lời câu hỏi: **CNN thuần có thua Transformer thật không, hay chỉ thua vì công thức huấn luyện và thiết kế cũ?** Nhóm tác giả "hiện đại hóa" ResNet-50 từng bước theo các lựa chọn thiết kế của Swin Transformer:

| Bước | Thay đổi so với ResNet | Lấy cảm hứng từ |
|---|---|---|
| 1. Công thức huấn luyện | AdamW, 300 epoch, Mixup, CutMix, RandAugment, Random Erasing, label smoothing, stochastic depth, EMA | DeiT, Swin |
| 2. Tỷ lệ tầng | Số block mỗi tầng (3, 3, 9, 3) thay cho (3, 4, 6, 3) | Swin (1:1:3:1) |
| 3. Stem "patchify" | Conv 4×4, stride 4 ở đầu mạng | Chia ảnh thành patch như ViT |
| 4. Depthwise convolution | Mỗi kênh một bộ lọc; tăng độ rộng mạng | Tương tự trộn thông tin trong cửa sổ của self-attention |
| 5. Inverted bottleneck | Khối hẹp → rộng gấp 4 → hẹp | Khối MLP của Transformer |
| 6. Kernel lớn | Depthwise conv **7×7** | Cửa sổ 7×7 của Swin |
| 7. Chi tiết nhỏ | ReLU → **GELU**; ít hàm kích hoạt và lớp chuẩn hóa hơn; BatchNorm → **LayerNorm**; lớp downsampling riêng | Transformer |

Kết quả: ConvNeXt-T đạt khoảng 82% top-1 trên ImageNet-1K, nhỉnh hơn Swin-T (81,3%) với chi phí tương đương. Riêng bước đổi công thức huấn luyện đã nâng ResNet-50 từ 76,1% lên 78,8%.

**Bài học lớn:** công thức huấn luyện quan trọng ngang kiến trúc. Wightman et al. (2021, "ResNet strikes back") cũng cho thấy ResNet-50 huấn luyện lại đúng cách đạt khoảng 80%. Khi so sánh CNN với Transformer trong paper, **hai bên phải dùng công thức huấn luyện tương đương**, nếu không thì so sánh không công bằng ([`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md), khung phản biện: "baseline có công bằng không").

### ConvNeXt V2

**ConvNeXt V2** (Woo et al., CVPR 2023) có hai thay đổi:

- **FCMAE** (*Fully Convolutional Masked Autoencoder*): pretrain tự giám sát kiểu MAE (che ảnh rồi tái tạo) cho CNN. Đây cùng ý tưởng với RETFound (buổi 11).
- **GRN** (*Global Response Normalization*): tăng cạnh tranh giữa các kênh, chống hiện tượng nhiều kênh học giống nhau.

### Vì sao ConvNeXt phổ biến trong y khoa

1. **Thiên hướng quy nạp của CNN** (cục bộ, bất biến khi dịch chuyển) giúp học tốt với **dataset nhỏ**. ViT thì cần nhiều dữ liệu hoặc pretrain mạnh ([`11-lich-su-phat-trien-ai.md`](11-lich-su-phat-trien-ai.md), mục 11.5).
2. **LayerNorm thay BatchNorm**, nên không phụ thuộc batch size. Đây là lợi thế với ảnh 3D hoặc độ phân giải cao, khi batch thường chỉ có 1–4 ảnh.
3. **Chạy được ở nhiều độ phân giải** mà không cần nội suy position embedding như ViT. Hữu ích với ảnh fundus hoặc mammography độ phân giải cao.
4. **Có sẵn trong timm**, với nhiều cỡ (atto đến xxlarge) và trọng số ImageNet-1K/22K.
5. **Phân đoạn:** **MedNeXt** (Roy et al., MICCAI 2023) dùng khối ConvNeXt trong kiến trúc U-Net 3D, kèm kỹ thuật tăng dần kích thước kernel (UpKern). nnU-Net Revisited (Isensee et al., MICCAI 2024) cũng cho thấy CNN được huấn luyện tốt vẫn ngang hoặc hơn nhiều mô hình Transformer trong phân đoạn 3D.
6. Trong hướng D1, ConvNeXt là một trong các **baseline ImageNet CNN** (cùng ResNet và EfficientNet), theo [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md).

### Trọng số và license

| ID | Ghi chú | License (theo HF) |
|---|---|---|
| `timm/convnext_tiny.fb_in22k_ft_in1k` | ConvNeXt V1 Tiny, pretrain ImageNet-22K, tinh chỉnh 1K | **Apache-2.0** |
| `facebook/convnext-tiny-224` | Bản cho thư viện transformers | Apache-2.0 |
| `timm/convnextv2_tiny.fcmae_ft_in22k_in1k` | ConvNeXt V2 Tiny, pretrain FCMAE | **CC-BY-NC-4.0 (phi thương mại)** |
| `facebook/convnextv2-tiny-22k-224` | Bản cho transformers | Apache-2.0 theo tag trên HF. **Không khớp với bản timm**, cần đọc model card trước khi dùng |

Với đồ án học tập thì license phi thương mại không thành vấn đề. Nếu sau này paper đi kèm sản phẩm, phải ghi rõ license của trọng số.

### Tối ưu khi tinh chỉnh ConvNeXt trên ảnh y khoa (gợi ý, cần tune)

- **Optimizer:** AdamW, learning rate khoảng 1e-4 đến 5e-4 cho phần đầu ra, nhỏ hơn cho backbone (giảm dần theo lớp, layer-wise learning rate decay). Lịch cosine có warmup.
- **Điều chuẩn:** stochastic depth (drop path) khoảng 0,1–0,2; label smoothing; EMA trọng số.
- **Augmentation:** **cẩn thận với Mixup và CutMix** trong y khoa. CutMix có thể cắt mất tổn thương nhỏ nhưng vẫn giữ nhãn "có bệnh". Mixup trộn nhãn thứ bậc như độ DR 0–4 một cách khó diễn giải. Lật trái–phải có thể sai giải phẫu (buổi 2).
- **Hiệu năng trên GPU miễn phí:** mixed precision (AMP), `channels_last`, gradient checkpointing; bắt đầu với bản Tiny hoặc Small.
- **Độ phân giải:** tăng từ 224 lên 384 hoặc 512 thường giúp với tổn thương nhỏ (vi phình mạch trên fundus), đổi lại tốn bộ nhớ hơn.

---

## 12.5. Chọn mô hình nào cho bài toán nào

| Bài toán trong đồ án | Gợi ý | Lý do |
|---|---|---|
| Phân loại ảnh, dataset vài nghìn ảnh | **ConvNeXt-T/S** (ImageNet-22K) cạnh ResNet-50 và EfficientNet làm baseline | Mạnh, ổn định, rẻ |
| Phân loại khi có rất ít nhãn (1–10%) | Foundation model (RETFound, DINOv2) hoặc CLIP y khoa với linear probe | Biểu diễn học sẵn từ dữ liệu lớn |
| Zero-shot hoặc few-shot | BiomedCLIP, FLAIR (fundus), CheXzero (CXR) | Không cần hoặc cần rất ít nhãn |
| Trích nhãn từ báo cáo | CheXbert (CXR), hoặc BERT y khoa tinh chỉnh | Nhãn có cấu trúc từ văn bản tự do |
| Fusion ảnh và ghi chú | ConvNeXt hoặc ViT cho ảnh, kết hợp ClinicalBERT hoặc CXR-BERT | Buổi 11 |
| Phân đoạn 3D | nnU-Net, MedNeXt | Buổi 5 |
| Tăng cường dữ liệu, fairness | Mô hình khuếch tán (theo Ktena 2024) | Thí nghiệm phụ; phải kiểm tra memorization và rò rỉ |

---

## 12.6. Code tối thiểu (chưa chạy)

```python
# ConvNeXt qua timm: thay đầu ra cho 5 lớp DR
import timm
model = timm.create_model("convnext_tiny.fb_in22k_ft_in1k", pretrained=True, num_classes=5,
                          drop_path_rate=0.1)
cfg = timm.data.resolve_data_config({}, model=model)      # mean/std, kích thước đầu vào đúng với trọng số

# BERT y khoa: lấy embedding [CLS] của một câu báo cáo
from transformers import AutoTokenizer, AutoModel
tok = AutoTokenizer.from_pretrained("emilyalsentzer/Bio_ClinicalBERT")
bert = AutoModel.from_pretrained("emilyalsentzer/Bio_ClinicalBERT")
x = tok(["No pneumothorax. Mild cardiomegaly."], return_tensors="pt", truncation=True, max_length=512)
cls = bert(**x).last_hidden_state[:, 0]                  # (1, 768)
```

BiomedCLIP với open_clip: xem [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md), mục 2.7. Sinh ảnh với Stable Diffusion: dùng thư viện `diffusers`.

---

## 12.7. Tài liệu bổ sung

**BERT.**

| Tài liệu | Link |
|---|---|
| Devlin J. et al., "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding," NAACL 2019, tr. 4171–4186 | <https://doi.org/10.18653/v1/N19-1423> |
| Liu Y. et al., "RoBERTa: A Robustly Optimized BERT Pretraining Approach," arXiv 1907.11692 (2019) | <https://arxiv.org/abs/1907.11692> |
| Sanh V. et al., "DistilBERT," arXiv 1910.01108 (2019) | <https://arxiv.org/abs/1910.01108> |
| Gururangan S. et al., "Don't Stop Pretraining: Adapt Language Models to Domains and Tasks," ACL 2020, arXiv 2004.10964 | <https://arxiv.org/abs/2004.10964> |
| Lee J. et al., "BioBERT," *Bioinformatics* 36:1234–1240 (2020) | <https://doi.org/10.1093/bioinformatics/btz682> |
| Alsentzer E. et al., "Publicly Available Clinical BERT Embeddings," ClinicalNLP 2019, tr. 72–78 | <https://doi.org/10.18653/v1/W19-1909> |
| Gu Y. et al., "Domain-Specific Language Model Pretraining for Biomedical Natural Language Processing" (PubMedBERT), *ACM Trans. Comput. Healthcare* 3:1–23 (2022) | <https://doi.org/10.1145/3458754> |
| Smit A. et al., "CheXbert," EMNLP 2020, arXiv 2004.09167 | <https://arxiv.org/abs/2004.09167> |
| Boecking B. et al., "Making the Most of Text Semantics to Improve Biomedical Vision–Language Processing" (BioViL, CXR-BERT), ECCV 2022, arXiv 2204.09817 | <https://arxiv.org/abs/2204.09817> |
| Yang X. et al., "A large language model for electronic health records" (GatorTron), *npj Digit. Med.* 5:194 (2022) | <https://doi.org/10.1038/s41746-022-00742-2> |
| Hu E.J. et al., "LoRA," arXiv 2106.09685 (2021) | <https://arxiv.org/abs/2106.09685> |

**CLIP** (CLIP gốc, ConVIRT, GLoRIA, BiomedCLIP, FLAIR, RET-CLIP đã có trong `docs/05` và `docs/03`).

| Tài liệu | Link |
|---|---|
| Zhou K. et al., "Learning to Prompt for Vision-Language Models" (CoOp), arXiv 2109.01134 | <https://arxiv.org/abs/2109.01134> |
| Gao P. et al., "CLIP-Adapter," arXiv 2110.04544 | <https://arxiv.org/abs/2110.04544> |
| Wortsman M. et al., "Robust fine-tuning of zero-shot models" (WiSE-FT), arXiv 2109.01903 | <https://arxiv.org/abs/2109.01903> |
| Zhai X. et al., "Sigmoid Loss for Language Image Pre-Training" (SigLIP), arXiv 2303.15343 | <https://arxiv.org/abs/2303.15343> |
| Cherti M. et al., "Reproducible scaling laws for contrastive language-image learning" (OpenCLIP), arXiv 2212.07143 | <https://arxiv.org/abs/2212.07143> |
| Wang Z. et al., "MedCLIP: Contrastive Learning from Unpaired Medical Images and Text," EMNLP 2022, arXiv 2210.10163 | <https://arxiv.org/abs/2210.10163> |
| Tiu E. et al., "Expert-level detection of pathologies from unannotated chest X-ray images via self-supervised learning" (CheXzero), *Nat. Biomed. Eng.* 6:1399–1406 (2022) | <https://doi.org/10.1038/s41551-022-00936-9> |
| Huang Z. et al., "A visual–language foundation model for pathology image analysis using medical Twitter" (PLIP), *Nat. Med.* 29:2307–2316 (2023) | <https://doi.org/10.1038/s41591-023-02504-3> |
| Lu M.Y. et al., "A visual-language foundation model for computational pathology" (CONCH), *Nat. Med.* 30:863–874 (2024) | <https://doi.org/10.1038/s41591-024-02856-4> |
| OpenCLIP (GitHub) | <https://github.com/mlfoundations/open_clip> |

**DALL-E và mô hình khuếch tán.**

| Tài liệu | Link |
|---|---|
| Ramesh A. et al., "Zero-Shot Text-to-Image Generation" (DALL-E), arXiv 2102.12092 | <https://arxiv.org/abs/2102.12092> |
| Ramesh A. et al., "Hierarchical Text-Conditional Image Generation with CLIP Latents" (DALL-E 2), arXiv 2204.06125 | <https://arxiv.org/abs/2204.06125> |
| Betker J. et al., "Improving Image Generation with Better Captions" (DALL-E 3), OpenAI (2023) | <https://cdn.openai.com/papers/dall-e-3.pdf> |
| OpenAI, "Introducing 4o Image Generation" (2025) | <https://openai.com/index/introducing-4o-image-generation/> |
| Ho J. et al., "Denoising Diffusion Probabilistic Models," arXiv 2006.11239 | <https://arxiv.org/abs/2006.11239> |
| Song J. et al., "Denoising Diffusion Implicit Models," arXiv 2010.02502 | <https://arxiv.org/abs/2010.02502> |
| Rombach R. et al., "High-Resolution Image Synthesis with Latent Diffusion Models," CVPR 2022, arXiv 2112.10752 | <https://arxiv.org/abs/2112.10752> |
| Ho J. & Salimans T., "Classifier-Free Diffusion Guidance," arXiv 2207.12598 | <https://arxiv.org/abs/2207.12598> |
| Heusel M. et al., "GANs Trained by a Two Time-Scale Update Rule…" (FID), arXiv 1706.08500 | <https://arxiv.org/abs/1706.08500> |
| Chambon P. et al., "RoentGen," arXiv 2211.12737 (2022) | <https://arxiv.org/abs/2211.12737> |
| Bluethgen C. et al., "A vision–language foundation model for the generation of realistic chest X-ray images," *Nat. Biomed. Eng.* 9:494–506 (bản online 2024) | <https://doi.org/10.1038/s41551-024-01246-y> |
| Pinaya W.H.L. et al., "Brain Imaging Generation with Latent Diffusion Models," arXiv 2209.07162 | <https://arxiv.org/abs/2209.07162> |
| Khader F. et al., "Denoising diffusion probabilistic models for 3D medical image generation," *Sci. Rep.* 13:7303 (2023) | <https://doi.org/10.1038/s41598-023-34341-2> |
| Ktena I. et al., "Generative models improve fairness of medical classifiers under distribution shifts," *Nat. Med.* 30:1166–1173 (2024) | <https://doi.org/10.1038/s41591-024-02838-6> |
| Kazerouni A. et al., "Diffusion models in medical imaging: A comprehensive survey," *Med. Image Anal.* 88:102846 (2023) | <https://doi.org/10.1016/j.media.2023.102846> |
| Carlini N. et al., "Extracting Training Data from Diffusion Models," arXiv 2301.13188 | <https://arxiv.org/abs/2301.13188> |
| Hugging Face `diffusers` | <https://github.com/huggingface/diffusers> |

**ConvNeXt.**

| Tài liệu | Link |
|---|---|
| Liu Z. et al., "A ConvNet for the 2020s" (ConvNeXt), CVPR 2022, arXiv 2201.03545 | <https://arxiv.org/abs/2201.03545> |
| Woo S. et al., "ConvNeXt V2: Co-designing and Scaling ConvNets with Masked Autoencoders," CVPR 2023, arXiv 2301.00808 | <https://arxiv.org/abs/2301.00808> |
| Roy S. et al., "MedNeXt: Transformer-driven Scaling of ConvNets for Medical Image Segmentation," MICCAI 2023, arXiv 2303.09975 | <https://arxiv.org/abs/2303.09975> |
| Wightman R. et al., "ResNet strikes back: An improved training procedure in timm," arXiv 2110.00476 | <https://arxiv.org/abs/2110.00476> |
| Loshchilov I. & Hutter F., "Decoupled Weight Decay Regularization" (AdamW), arXiv 1711.05101 | <https://arxiv.org/abs/1711.05101> |
| ConvNeXt (GitHub chính thức) | <https://github.com/facebookresearch/ConvNeXt> |
| Tài liệu timm | <https://huggingface.co/docs/timm/index> |
| Tài liệu Hugging Face transformers | <https://huggingface.co/docs/transformers/index> |

Ba thế hệ AI y tế (luật, DL có nhãn, foundation model) và chi tiết RETFound, Med-PaLM: [`13-ba-the-he-ai-y-te-rule-dl-foundation-model.md`](13-ba-the-he-ai-y-te-rule-dl-foundation-model.md). Thuật ngữ lâm sàng: [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md).

## 12.8. Câu hỏi mở

1. Vì sao dùng báo cáo X-quang làm **đầu vào** cho mô hình chẩn đoán là rò rỉ, trong khi dùng báo cáo để **trích nhãn** hoặc để **pretrain** (như CLIP) thì không?
2. Loss tương phản của CLIP cần batch lớn. Với batch 32 trên Colab, chuyện gì xảy ra với số cặp âm? SigLIP giải quyết vấn đề này thế nào?
3. ConvNeXt dùng LayerNorm thay BatchNorm. Vì sao điều này có lợi khi huấn luyện trên ảnh CT 3D với batch size 2?
4. Nếu dùng mô hình khuếch tán để sinh thêm ảnh fundus cho nhóm con hiếm (ví dụ một hãng camera ít ảnh), cần những kiểm tra gì để tránh rò rỉ, ghi nhớ và ảo giác giải phẫu?
5. Paper của nhóm so sánh ConvNeXt với ViT. Làm sao đảm bảo hai bên dùng "công thức huấn luyện tương đương"?
