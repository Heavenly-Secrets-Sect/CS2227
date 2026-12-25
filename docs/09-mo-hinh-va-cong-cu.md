# Mô hình, trọng số và công cụ cho D1/D5

**Cách tra.** Tra ngày **23/12/2026**. Model ID trên Hugging Face (HF) được kiểm bằng API `https://huggingface.co/api/models/<id>`. License lấy từ file `LICENSE` trên GitHub hoặc tag `license:` trên HF. Kiến trúc, input size và mean/std lấy từ code hoặc README chính thức. Chỗ nào không kiểm được thì ghi **(chưa xác nhận)**.

**Trạng thái chạy thử.** Snippet được chạy trong một venv tạm (Python 3.12, CPU macOS, ảnh giả ngẫu nhiên), venv này đã xóa sau khi tra. Phiên tra bị dừng trước khi chạy xong mọi snippet; chỗ nào không ghi **đã chạy** thì coi là chưa chạy. File này **chưa qua vòng kiểm tra độc lập** như các file 06, 07, 08, 10, 11. Không cài gì vào repo. Trọng số chỉ cache ở `/tmp`. Mạng lúc tra chậm (khoảng 100–350 KB/s, HF có lúc mất kết nối), nên các trọng số lớn chưa tải được. Mỗi snippet đều ghi **đã chạy** hoặc **chưa chạy**.

Phiên bản thư viện lúc chạy thử: torch 2.16.0, timm 1.0.32, transformers 5.27.1, open_clip 4.3.0, peft 0.22.0, scikit-learn 1.10.0, torchmetrics 1.9.0, netcal 1.4.0, fairlearn 0.16.0, MONAI 1.6.2 (chạy với torch 2.9.1, xem mục 5).

---

## 1. Bảng mô hình

Ký hiệu cột **Gated**:

- "auto": phải đăng nhập HF và điền form, được duyệt tự động;
- "manual": phải chờ người duyệt;
- "không": tải tự do.

Cột **T4 16 GB** là **ước lượng** batch size ở 224 px, mixed precision fp16. Đây không phải số đo. Nhóm phải đo lại bằng `torch.cuda.max_memory_allocated()` trên Kaggle trước khi khóa cấu hình.

### 1.1. Retinal foundation model

| Mô hình | Backbone | Dữ liệu pretrain | Trọng số | Gated | License | Input, mean/std | Tham số | T4 16 GB (ước lượng) |
|---|---|---|---|---|---|---|---|---|
| **RETFound-MAE** | ViT-L/16, MAE, `qkv_bias=True`, global avg pool + `fc_norm` | 904.170 ảnh CFP và 736.442 ảnh OCT, hai model riêng (paper Nature 2023, xem [`07-kien-thuc-buoi-10-12.md`](07-kien-thuc-buoi-10-12.md)). Bản CFP có EyePACS | GitHub `rmaphoh/RETFound`. HF: `YukunZhou/RETFound_mae_natureCFP` (CFP), `YukunZhou/RETFound_mae_natureOCT`, `YukunZhou/RETFound_mae_meh`, `YukunZhou/RETFound_mae_shanghai`. File `<ID>.pth`, khóa `"model"` | auto | Repo: **CC BY-NC 4.0**. License trên model card chưa đọc được vì card bị gated **(chưa xác nhận)** | 224; ImageNet mean/std (`util/datasets.py`) | ~300M (README); timm ViT-L/16 có 303M | LP: 64–128. LoRA: 16–32. Full FT: 8–16, lên ~32 nếu bật grad checkpointing. README dùng batch 24 |
| **RETFound-DINOv2** | ViT-L/14 (timm `vit_large_patch14_dinov2`, `img_size=224`) | MEH (khoảng 904K ảnh AlzEye, riêng tư, khởi tạo từ DINOv2 ViT-L, theo HF model card và arXiv 2509.03421; xem [`08-dataset.md`](08-dataset.md)) hoặc Shanghai | HF: `YukunZhou/RETFound_dinov2_meh`, `YukunZhou/RETFound_dinov2_shanghai`. Khóa `"teacher"` | auto | **CC BY-NC 4.0** (repo) | 224; ImageNet mean/std | ~300M | Giống RETFound-MAE |
| **VisionFM** (bản Fundus) | ViT-B/16 (DINO-style, khóa `"teacher"`) | 3,4 triệu ảnh, 8 modality, hơn 0,5 triệu người (README) | GitHub `ABILab-CUHK/VisionFM`. Google Drive (link trong README, mục 3.1). **Không có trên HF** | Không (Drive) | **CC BY-NC 4.0** | 224; mean/std riêng cho Fundus: mean (0.4237, 0.2609, 0.1284), std (0.2948, 0.2017, 0.1367) (`utils.get_stats`) | ~86M | LP: 256. LoRA: ~64. Full FT: 32–64 |
| **FLAIR** | ResNet-50 (torchvision) + Bio_ClinicalBERT, projection 512 | 288.307 ảnh từ 38 bộ dữ liệu công khai (arXiv 2308.07898) | GitHub `jusiro/FLAIR`. HF: `jusiro2/FLAIR` (`model.safetensors`, 533 MB) | Không | **Apache 2.0** cho cả code và trọng số (README) | 512, pad vào canvas vuông. Chỉ chia /255, **không** chuẩn hóa mean/std (`preprocess_image`) | ResNet-50 ~25M + BERT ~110M | 512 px: full FT ~16–32 |
| **RET-CLIP** | ViT-B/16 + RoBERTa-wwm-ext-base-**chinese** (dựa trên Chinese-CLIP) | 193.865 bệnh nhân (arXiv 2405.14137) | GitHub `sStonemason/RET-CLIP`. Google Drive. **Không có trên HF** | Không | Repo **không có file LICENSE** **(chưa xác nhận)** | Theo Chinese-CLIP, 224 **(chưa xác nhận)** | ViT-B ~86M | Như ViT-B |
| **RetiZero** | RETFound ViT-L + LoRA r=8, Bio_ClinicalBERT | 341.896 ảnh fundus, hơn 400 bệnh (README) | GitHub `LooKing9218/RetiZero`. Google Drive. **Không có trên HF** chính thức | Không | Repo **không có file LICENSE** **(chưa xác nhận)** | 224; ImageNet mean/std (`clip_modules/modeling/model.py`) | ~300M + BERT | Như ViT-L |
| **DINORET / BE-DINORET** | DINOv2 ViT-B, adapt thêm trên ảnh võng mạc (BE dùng block expansion) | Ảnh CFP công khai. Số ảnh **(chưa xác nhận)** | GitHub `cm090999/dinoret`. HF: `cmerk/dinoret` (`dinoret.pth`, `bedinoret.pth`, `loradinoret.pth`) | **manual** | **CC BY-NC 4.0** (cả HF tag và LICENSE trên repo) | **(chưa xác nhận)**, có lẽ 224 và ImageNet mean/std như RETFound | ~86M (BE có thêm block) | Như ViT-B |

### 1.2. Foundation model tổng quát

| Mô hình | Backbone | Dữ liệu pretrain | Trọng số | Gated | License | Input, mean/std | Tham số | T4 16 GB (ước lượng) |
|---|---|---|---|---|---|---|---|---|
| **DINOv2** | ViT-S/B/L/g, patch 14 | LVD-142M | torch.hub `facebookresearch/dinov2` (`dinov2_vits14`, `dinov2_vitb14`, `dinov2_vitl14`, `*_reg`). HF: `facebook/dinov2-small`, `facebook/dinov2-base`, `facebook/dinov2-large`. timm: `timm/vit_small_patch14_dinov2.lvd142m`, `timm/vit_base_patch14_dinov2.lvd142m`, `timm/vit_large_patch14_dinov2.lvd142m` | Không | **Apache 2.0** | ImageNet mean/std. timm mặc định 518 px; dùng 224 bằng `img_size=224` | S ~22M, B ~86M, L ~300M | ViT-B: LP 256, LoRA ~64, FT 32–64 |
| **DINOv3** | ViT-S/B/L/H+/7B patch 16, ConvNeXt T/S/B/L | LVD-1689M | GitHub `facebookresearch/dinov3`, phải xin URL trọng số qua form. HF (transformers ≥ 4.56): `facebook/dinov3-vits16-pretrain-lvd1689m`, `facebook/dinov3-vitb16-pretrain-lvd1689m`, `facebook/dinov3-vitl16-pretrain-lvd1689m`, `facebook/dinov3-convnext-base-pretrain-lvd1689m`. Bản timm: `timm/vit_small_patch16_dinov3.lvd1689m`, `timm/vit_base_patch16_dinov3.lvd1689m`, `timm/vit_large_patch16_dinov3.lvd1689m` | `facebook/*`: **manual**. `timm/*`: không gated, nhưng vẫn chịu DINOv3 License | **DINOv3 License** riêng (cập nhật 19/08/2025). Cho phép dùng, sửa và phân phối. Phải ghi nhận DINOv3 khi công bố. Cấm dùng cho quân sự, ITAR, vi phạm trade controls | 256 (theo README và card timm); ImageNet mean/std cho bản LVD | S ~21M, B ~86M, L 303M | Như DINOv2 cùng cỡ |
| **BiomedCLIP** (D5) | ViT-B/16 (timm) + PubMedBERT, context 256 | PMC-15M: 15 triệu cặp hình–chú thích | HF: `microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224` (`open_clip_pytorch_model.bin`, 784 MB) | Không | Tag HF: **MIT**. Model card ghi chỉ dùng cho nghiên cứu: "Any deployed use case … commercial or otherwise … is out of scope" | 224; mean/std của CLIP (0.4815, 0.4578, 0.4082) / (0.2686, 0.2613, 0.2758) (`open_clip_config.json`) | Ảnh 86,2M; tổng 195,9M (đã đo khi dựng kiến trúc) | LP: 256. LoRA: ~64 |

### 1.3. Baseline ImageNet (timm)

| Mô hình | timm/HF ID gợi ý | License (tag HF) | Input, mean/std | Tham số (không head, timm) | T4 16 GB (ước lượng) |
|---|---|---|---|---|---|
| ResNet-50 | `timm/resnet50.a1_in1k` (hoặc `timm/resnet50.tv2_in1k`) | Apache 2.0 (tv2: BSD-3) | 224 (test 288); ImageNet | 23,5M (đã đo) | FT: 64–128 |
| EfficientNet-B0 / B3 | `timm/efficientnet_b0.ra_in1k`, `timm/efficientnet_b3.ra2_in1k` | Apache 2.0 | B0: 224; B3: 288 (test 320); ImageNet | B0: 4,0M (đã đo) | FT: 64–128 |
| ViT-B/16 | `timm/vit_base_patch16_224.augreg2_in21k_ft_in1k` | Apache 2.0 | 224; mean/std (0.5, 0.5, 0.5) | ~86M | FT: 32–64 |
| ViT-L/16 | `timm/vit_large_patch16_224.augreg_in21k_ft_in1k` | Apache 2.0 | 224; mean/std (0.5, 0.5, 0.5) | ~303M | FT: 8–16 (có GC: ~32) |
| ConvNeXt-B / T | `timm/convnext_base.fb_in22k_ft_in1k`, `timm/convnext_tiny.fb_in22k_ft_in1k` | Apache 2.0 | 224 (test 288); ImageNet | B: 87,6M; T: ~28M | B: FT 32–64 |

**ConvNeXt V2:** trọng số timm `timm/convnextv2_tiny.fcmae_ft_in22k_in1k` mang license **CC-BY-NC-4.0** (phi thương mại), khác với ConvNeXt V1 (Apache 2.0). Ý tưởng cốt lõi và cách tinh chỉnh ConvNeXt, BERT y khoa, CLIP y khoa và mô hình khuếch tán: [`../notes/buoi-01/12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](../notes/buoi-01/12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md).

**Quy tắc chung.** Với model timm, luôn lấy mean/std bằng `timm.data.resolve_data_config({}, model=m)`, đừng hard-code. Bản ViT augreg dùng mean/std (0.5, 0.5, 0.5), không phải ImageNet mean/std. Các giá trị input, test size và mean/std trong bảng trên được đọc từ `timm.models.get_pretrained_cfg` (timm 1.0.32).

### 1.4. Lưu ý license và rò rỉ cho paper

- **Hạn chế thương mại (NC):** RETFound, RETFound-DINOv2, VisionFM và DINORET đều theo CC BY-NC 4.0. Đồ án và paper học thuật thì không vướng. Không được đưa vào sản phẩm thương mại.
- **Chỉ dùng nghiên cứu:** BiomedCLIP gắn tag MIT nhưng model card loại trừ mọi deployed use.
- **License riêng:** DINOv3. Paper phải ghi nhận việc dùng DINO Materials.
- **Chưa rõ license:** RET-CLIP và RetiZero. Hỏi tác giả hoặc ghi rõ trong paper.
- **Rò rỉ dữ liệu pretrain:** bảng overlap đã kiểm nằm ở [`08-dataset.md`](08-dataset.md), mục 2. Tóm tắt: FLAIR đã thấy APTOS, IDRiD, EyePACS, BRSET và nhiều bộ khác; Messidor còn mơ hồ (README có 02_MESIDOR nhưng paper nói đã giữ lại để đánh giá). RETFound-MAE (CFP) đã thấy EyePACS. Danh sách pretrain của VisionFM, RetiZero và DINORET **(chưa kiểm hết)**.
- **RET-CLIP dùng text encoder tiếng Trung.** Zero-shot bằng prompt tiếng Anh sẽ không có ý nghĩa. Với D1, chỉ dùng phần vision encoder.

---

## 2. Mã tải và trích đặc trưng

Cache trọng số ra ngoài repo:

```bash
export HF_HOME=/kaggle/working/hf   # hoặc /tmp/hf; KHÔNG đặt trong repo
export TORCH_HOME=/kaggle/working/torch
huggingface-cli login               # cần cho model gated (RETFound, DINOv3 facebook/*, DINORET)
```

### 2.1. timm (ResNet, EfficientNet, ConvNeXt, ViT, DINOv2/v3 bản timm): **đã chạy**

Đã chạy với trọng số thật:

- `resnet50.a1_in1k`: feature (2, 2048), input 224, ImageNet mean/std;
- `efficientnet_b0.ra_in1k`: feature (2, 1280), input 224, ImageNet mean/std;
- `vit_small_patch16_dinov3.lvd1689m`: feature (2, 384) ở cả 256 px (mặc định) và 224 px, 21,6M tham số, ImageNet mean/std.

Trọng số DINOv3 được tải bằng `curl` rồi nạp qua `pretrained_cfg_overlay=dict(file=".../model.safetensors")`. Lý do: lúc chạy thử, `huggingface_hub` bị treo ở 0 byte. Nếu gặp lỗi này trên Kaggle hoặc Colab, dùng đúng cách đó.

```python
import torch, timm
m = timm.create_model("resnet50.a1_in1k", pretrained=True, num_classes=0).eval()  # num_classes=0 -> trả về feature
cfg = timm.data.resolve_data_config({}, model=m)
tf = timm.data.create_transform(**cfg)            # transform eval đúng với model
with torch.no_grad():
    feat = m(torch.rand(2, *cfg["input_size"]))   # (B, 2048)
```

Với DINOv2 bản timm ở 224 px: `timm.create_model("vit_base_patch14_dinov2.lvd142m", pretrained=True, num_classes=0, img_size=224)`. Cách này giống RETFound khi dựng RETFound-DINOv2.

### 2.2. DINOv2 qua torch.hub (README DINOv2)

```python
import torch
m = torch.hub.load("facebookresearch/dinov2", "dinov2_vits14").eval()
x = torch.rand(2, 3, 224, 224)                    # cạnh phải chia hết cho 14
with torch.no_grad():
    cls = m(x)                                    # (B, 384): CLS token sau norm
    out = m.forward_features(x)                   # dict: x_norm_clstoken, x_norm_patchtokens
```

Trạng thái: **đã chạy** với `dinov2_vits14`. Kết quả: CLS (2, 384), patch tokens (2, 256, 384), 22,1M tham số.

### 2.3. DINOv2/DINOv3 qua transformers

```python
import torch
from transformers import AutoImageProcessor, AutoModel
name = "facebook/dinov2-base"          # hoặc "facebook/dinov3-vitb16-pretrain-lvd1689m" (gated manual)
proc = AutoImageProcessor.from_pretrained(name)
model = AutoModel.from_pretrained(name).eval()
inputs = proc(images=pil_image, return_tensors="pt")
with torch.inference_mode():
    out = model(**inputs)
feat = out.pooler_output               # (B, 768)
```

Trạng thái: **chưa chạy**. Code theo README DINOv3. Nếu không muốn chờ duyệt, dùng bản timm `timm/vit_base_patch16_dinov3.lvd1689m` (không gated, vẫn theo DINOv3 License).

### 2.4. RETFound-MAE và RETFound-DINOv2: **chưa chạy** (gated)

Viết theo `models_vit.py`, `main_finetune.py` và `latent_feature.ipynb` của repo `rmaphoh/RETFound`.

```python
import torch, torch.nn as nn, timm
from functools import partial
from huggingface_hub import hf_hub_download
from timm.models.vision_transformer import VisionTransformer

# --- RETFound-MAE (CFP) ---
p = hf_hub_download("YukunZhou/RETFound_mae_natureCFP", "RETFound_mae_natureCFP.pth")
sd = torch.load(p, map_location="cpu", weights_only=False)["model"]   # checkpoint có object Python -> weights_only=False
mae = VisionTransformer(img_size=224, patch_size=16, embed_dim=1024, depth=24, num_heads=16, mlp_ratio=4,
                        qkv_bias=True, norm_layer=partial(nn.LayerNorm, eps=1e-6),
                        num_classes=0, global_pool="avg", fc_norm=True)   # giống global_pool=True của RETFound
print(mae.load_state_dict(sd, strict=False))   # decoder_*/mask_token bị bỏ qua; fc_norm khởi tạo mới

# --- RETFound-DINOv2 ---
p = hf_hub_download("YukunZhou/RETFound_dinov2_meh", "RETFound_dinov2_meh.pth")
sd = torch.load(p, map_location="cpu", weights_only=False)["teacher"]
sd = {k.replace("backbone.", "").replace("mlp.w12.", "mlp.fc1.").replace("mlp.w3.", "mlp.fc2."): v for k, v in sd.items()}
dv2 = timm.create_model("vit_large_patch14_dinov2.lvd142m", pretrained=False, img_size=224, num_classes=0)
print(dv2.load_state_dict(sd, strict=False))   # kiểm tra missing/unexpected keys!
```

Lưu ý:

- Luôn in kết quả `load_state_dict` ra. Nếu `missing_keys` chứa `blocks.*` thì đổi tên key sai, và lúc đó model đang dùng trọng số ngẫu nhiên.
- `latent_feature.ipynb` chuẩn hóa theo từng ảnh (mean/std của chính ảnh đó). Còn fine-tune thì dùng ImageNet mean/std. Nhóm chọn **một** cách, dùng nhất quán cho mọi mô hình, và ghi vào `PREREG.md`.
- Repo RETFound fine-tune DINOv2 và DINOv3 bằng file `.pth` tải về local. DINOv3 phải xin URL qua form.

### 2.5. VisionFM: **chưa chạy** (trọng số trên Google Drive)

```python
# git clone https://github.com/ABILab-CUHK/VisionFM ; chạy trong thư mục repo
import torch, models, utils                      # module của repo VisionFM
m = models.__dict__["vit_base"](img_size=[224], patch_size=16, num_classes=0, use_mean_pooling=False)
utils.load_pretrained_weights(m, "VFM_Fundus_weights.pth", "teacher", "vit_base", 16)
mean, std = utils.get_stats("Fundus")            # mean/std riêng cho fundus
```

Tải trọng số bằng `gdown` từ link Drive trong README. Script chính thức để trích đặc trưng là `evaluation/extract_features.py`.

### 2.6. FLAIR: **chưa chạy** (533 MB trọng số + Bio_ClinicalBERT, mạng chậm)

```python
# pip install git+https://github.com/jusiro/FLAIR.git
import numpy as np, torch
from flair import FLAIRModel
model = FLAIRModel.from_pretrained("jusiro2/FLAIR").eval()
x = model.preprocess_image(np.array(pil_image))    # /255, resize cạnh dài 512, pad
with torch.no_grad():
    emb = model.vision_model(x)                    # (1, 512), đã project và chuẩn hóa L2
    feat_2048 = model.vision_model.model(x)        # feature ResNet-50 trước projection
```

### 2.7. BiomedCLIP qua open_clip (README model card)

```python
import torch
from open_clip import create_model_from_pretrained, get_tokenizer
mid = "hf-hub:microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224"
model, preprocess = create_model_from_pretrained(mid)
tokenizer = get_tokenizer(mid)
model.eval()
x = preprocess(pil_image).unsqueeze(0)
labels = ["no diabetic retinopathy", "proliferative diabetic retinopathy"]
txt = tokenizer(["this is a fundus photograph showing " + l for l in labels], context_length=256)
with torch.no_grad():
    img_f = model.encode_image(x, normalize=True)       # (1, 512)
    txt_f = model.encode_text(txt, normalize=True)
    probs = (model.logit_scale.exp() * img_f @ txt_f.T).softmax(-1)   # zero-shot
```

Để làm linear probe, lấy `img_f`. Để gắn LoRA, encoder ảnh là `model.visual.trunk`, một timm ViT, nên dùng `target_modules=["qkv"]` (xem mục 3). Trạng thái: **chưa chạy** (phiên tra dừng khi đang tải trọng số).

### 2.8. RET-CLIP, RetiZero, DINORET: **chưa chạy**

- **RET-CLIP:** clone `sStonemason/RET-CLIP` (code dựa trên Chinese-CLIP), tải checkpoint ViT-B/16 từ Drive. Chỉ dùng vision encoder.
- **RetiZero:** clone `LooKing9218/RetiZero`. Dựng `CLIPRModel(vision_type="lora", R=8, ...)` theo `Zeroshot.py`, rồi `load_state_dict(strict=True)` với `RetiZero.pth` (từ Drive).
- **DINORET:** xin quyền trên HF `cmerk/dinoret`. Code fine-tune dùng tham số `--pretrained_checkpoint hf:cmerk/dinoret:dinoret.pth` (README repo `cm090999/dinoret`).

---

## 3. LoRA (peft) và linear probe (sklearn)

### 3.1. LoRA cho ViT timm: **đã chạy**

Đã chạy với `vit_base_patch16_224`, `vit_small_patch14_dinov2` và `vit_base_patch16_dinov3`, trọng số ngẫu nhiên, có forward và backward. Kết quả:

- Tên module Linear trong ViT timm là `qkv`, `proj`, `fc1`, `fc2`, `head`. DINOv3 bản timm (lớp `Eva`) dùng cùng tên.
- Với r=8 trên `qkv` và head 5 lớp, số tham số train là 298.757, bằng 0,35% của ViT-B.

```python
import timm
from peft import LoraConfig, get_peft_model
m = timm.create_model("vit_base_patch16_224.augreg2_in21k_ft_in1k", pretrained=True, num_classes=5)
cfg = LoraConfig(r=8, lora_alpha=16, lora_dropout=0.1,
                 target_modules=["qkv"],           # thêm "proj", "fc1", "fc2" nếu muốn LoRA rộng hơn
                 modules_to_save=["head"])         # head mới được train đầy đủ
pm = get_peft_model(m, cfg)
pm.print_trainable_parameters()
print(pm.targeted_module_names[:3])               # kiểm tra đã gắn đúng chỗ
```

- RETFound-MAE dùng lớp `VisionTransformer` của timm, nên cũng dùng tên `qkv`.
- ConvNeXt timm có `conv_dw`, `mlp.fc1`, `mlp.fc2` và `head.fc`. Có thể dùng regex `r".*\.mlp\.fc\d"` theo ví dụ timm trong docs PEFT.
- FLAIR là ResNet-50 (Conv2d). LoRA vẫn gắn được vào Conv2d, nhưng với CNN thì linear probe hoặc full fine-tune phổ biến hơn.

### 3.2. Linear probe trên feature đã cache: **đã chạy** (feature giả)

```python
import numpy as np
from sklearn.linear_model import LogisticRegression
from sklearn.preprocessing import StandardScaler
from sklearn.pipeline import make_pipeline
from sklearn.metrics import roc_auc_score, cohen_kappa_score
# Xtr, Xte: feature (N, D) lưu bằng np.save; y: nhãn DR 0-4
clf = make_pipeline(StandardScaler(), LogisticRegression(C=1.0, max_iter=2000))
clf.fit(Xtr, ytr)
p = clf.predict_proba(Xte)
auroc = roc_auc_score(yte, p, multi_class="ovr")
qwk = cohen_kappa_score(yte, p.argmax(1), weights="quadratic")
```

- Chọn `C` (ví dụ lưới 1e-3 đến 1e2) trên validation, chia theo bệnh nhân bằng `StratifiedGroupKFold`.
- Không chọn `C` trên test ngoài.
- Với các mức 1, 5 và 10% nhãn: lấy mẫu con theo bệnh nhân, chạy ≥ 3 seed.

---

## 4. Ràng buộc môi trường

### 4.1. Kaggle (tra 23/12/2026)

| Mục | Thông tin | Nguồn |
|---|---|---|
| GPU | **P100 đã ngừng từ 15/09/2026** (tiêu đề thông báo chính thức: "Sunsetting the NVIDIA Tesla P100 GPU on September 15, 2026"). GPU mặc định là **T4 ×2**, tức 2 card riêng, mỗi card 16 GB | Thông báo Kaggle 735239; tài liệu Kaggle CLI `docs/kernels.md`: "NvidiaTeslaT4 (GPU T4 ×2, default GPU)" |
| GPU khác | L4, A100, H100, RTX Pro 6000. Một số chỉ dành cho người dự thi cụ thể hoặc admin | Kaggle CLI docs, "Accelerators available as of Sep 2026" |
| Quota | Khoảng **30 giờ GPU/tuần**, "hoặc cao hơn tùy nhu cầu". Lệnh `kaggle quota` xem được quota thực tế | Blog thứ cấp trích trang Kaggle. Trang docs Kaggle cần JavaScript nên **chưa đọc trực tiếp (chưa xác nhận)** |
| Thời lượng phiên | Tối đa khoảng 12 giờ mỗi phiên GPU | Nguồn thứ cấp **(chưa xác nhận)** |

**Hệ quả.** Viết code để chạy được **trên 1 GPU 16 GB**. Card thứ hai dùng để chạy song song một cấu hình hoặc seed khác (`CUDA_VISIBLE_DEVICES=1`), đơn giản hơn DDP.

### 4.2. Colab free (FAQ chính thức, tra 23/12/2026)

- "notebooks can run for at most 12 hours, depending on availability and your usage patterns."
- "Colab does not publish these limits." Loại GPU "vary over time", không được đảm bảo.
- Free tier thường được cấp T4 16 GB theo nguồn thứ cấp **(chưa xác nhận)**. Kiểm bằng `nvidia-smi`.
- Runtime bị ngắt khi idle. Lưu checkpoint và feature lên Drive thường xuyên.

### 4.3. Mẹo tiết kiệm GPU

Khung tổng quát về bộ nhớ khi train và khi inference, `model.eval()`, hậu xử lý và checklist trước khi chạy test: [`../notes/buoi-01/17-training-va-inference.md`](../notes/buoi-01/17-training-va-inference.md).

- **Cache feature:** chế độ linear probe chỉ cần forward **một lần** cho mỗi (mô hình × dataset). Lưu `.npy` kèm ID ảnh và patient ID. Sau đó mọi thí nghiệm low-label, seed và `C` chạy trên CPU bằng sklearn.
- **Mixed precision:** dùng `torch.autocast("cuda", dtype=torch.float16)` cùng `torch.amp.GradScaler("cuda")`. T4 (kiến trúc Turing) có tensor core cho FP16/INT8/INT4 nhưng không có BF16 (theo trang NVIDIA Tensor Cores và datasheet T4), nên dùng fp16. Chưa chạy `torch.cuda.is_bf16_supported()` trên T4 để xem kết quả **(chưa kiểm trên T4)**.
- **Gradient checkpointing:** với timm, gọi `model.set_grad_checkpointing(True)` (đã kiểm hàm này có trên ViT-L timm). Giảm mạnh bộ nhớ, đổi lại chậm hơn khoảng 20–30% **(ước lượng)**.
- **Gradient accumulation:** dùng khi batch nhỏ, để giữ batch hiệu dụng như nhau giữa các mô hình.
- **Ảnh:** resize trước về 256 hoặc 512 và lưu lại, đỡ phải decode ảnh fundus gốc vài MB mỗi epoch. Dùng `num_workers=2–4` trên Kaggle.
- **Ngân sách:** full fine-tune ViT-L tốn nhiều GPU-giờ nhất. Chỉ chạy cho 2–3 mô hình chính, ghi ở mục Limitations.

---

## 5. Thư viện đánh giá

Tất cả hàm dưới đây đã gọi thử trên dữ liệu giả và chạy được.

| Thư viện | Hàm/lớp | Dùng cho | Docs |
|---|---|---|---|
| torchmetrics | `MulticlassCalibrationError(num_classes, n_bins=15, norm="l1")` (ECE), `BinaryCalibrationError`, `CalibrationError(task=...)`; `MulticlassAUROC`; `MulticlassCohenKappa(weights="quadratic")` | ECE, AUROC, QWK trên GPU | <https://lightning.ai/docs/torchmetrics/stable/classification/calibration_error.html> |
| scikit-learn | `roc_auc_score`, `cohen_kappa_score(weights="quadratic")`, `brier_score_loss`, `calibration.calibration_curve`, `model_selection.StratifiedGroupKFold`, `utils.resample` (bootstrap) | Metric, reliability diagram, split theo bệnh nhân | <https://scikit-learn.org/stable/modules/generated/sklearn.calibration.calibration_curve.html> |
| netcal | `netcal.metrics.ECE(bins=15).measure(p, y)`, `netcal.scaling.TemperatureScaling().fit/transform` | ECE và temperature scaling | <https://efs-opensource.github.io/calibration-framework/> |
| fairlearn | `fairlearn.metrics.MetricFrame(...).by_group / .difference()`, `equalized_odds_difference`, `demographic_parity_difference` | Metric theo subgroup (giới, tuổi, máy chụp) | <https://fairlearn.org/main/api_reference/generated/fairlearn.metrics.MetricFrame.html> |
| MONAI | `monai.metrics.ROCAUCMetric`, `DiceMetric`; transforms | Tùy chọn, chủ yếu cho D2 | <https://monai.readthedocs.io/en/stable/metrics.html> |

**Cảnh báo MONAI.** MONAI 1.6.2 **lỗi khi import** với torch 2.16.0 (`AttributeError: module 'torch.jit' has no attribute 'interface'`). Với torch 2.9.1 thì chạy bình thường (đã thử). D1 không cần MONAI. Nếu dùng, pin phiên bản torch cho khớp.

**Kiểm định:**

- bootstrap CI: tự viết bằng `sklearn.utils.resample`, lấy mẫu lại **theo bệnh nhân**;
- DeLong: không có trong sklearn. Dùng implementation trong [`10-thong-ke-danh-gia.md`](10-thong-ke-danh-gia.md), đã đối chiếu với bộ test của R `pROC`.

---

## 6. Nguồn và kiểm chứng

Tất cả tra ngày **23/12/2026**.

**Hugging Face (API `api/models/<id>` trả về hợp lệ):**

- `YukunZhou/RETFound_mae_natureCFP`, `_mae_natureOCT`, `_mae_meh`, `_mae_shanghai`, `_dinov2_meh`, `_dinov2_shanghai`: gated auto. Model card không đọc được nếu chưa đăng nhập.
- `facebook/dinov2-small|base|large`: Apache 2.0.
- `facebook/dinov3-vits16|vitb16|vitl16-pretrain-lvd1689m`, `facebook/dinov3-convnext-base-pretrain-lvd1689m`: gated manual, license other.
- `timm/vit_small|base|large_patch16_dinov3.lvd1689m`: không gated. Card ghi license DINOv3: <https://huggingface.co/timm/vit_large_patch16_dinov3.lvd1689m>.
- `microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224`: MIT, có kèm phạm vi sử dụng trong card. <https://huggingface.co/microsoft/BiomedCLIP-PubMedBERT_256-vit_base_patch16_224>
- `jusiro2/FLAIR`: Apache 2.0, không gated.
- `cmerk/dinoret`: gated manual, CC BY-NC 4.0.
- Các model timm ở mục 1.3: Apache 2.0, riêng `resnet50.tv2_in1k` là BSD-3.
- Không tìm thấy trên HF bản chính thức của VisionFM, RET-CLIP và RetiZero.

**GitHub (README, LICENSE, code):**

- <https://github.com/rmaphoh/RETFound>: CC BY-NC 4.0; `models_vit.py`, `main_finetune.py`, `util/datasets.py`, `latent_feature.ipynb`.
- <https://github.com/ABILab-CUHK/VisionFM>: CC BY-NC 4.0; `utils.py` (`get_stats`), `evaluation/extract_features.py`.
- <https://github.com/jusiro/FLAIR>: Apache 2.0; `flair/modeling/model.py`.
- <https://github.com/sStonemason/RET-CLIP>: không có LICENSE.
- <https://github.com/LooKing9218/RetiZero>: không có LICENSE; `Zeroshot.py`, `clip_modules/modeling/`.
- <https://github.com/cm090999/dinoret>: CC BY-NC 4.0.
- <https://github.com/facebookresearch/dinov2>: Apache 2.0.
- <https://github.com/facebookresearch/dinov3>: README, phần transforms và model ID trên HF.
- <https://github.com/mlfoundations/open_clip>.

**arXiv (abstract, lấy số liệu pretrain):**

- RET-CLIP: <https://arxiv.org/abs/2405.14137>
- DINORET: <https://arxiv.org/abs/2409.17332>
- FLAIR: <https://arxiv.org/abs/2308.07898>
- BiomedCLIP: <https://arxiv.org/abs/2303.00915>
- DINOv2: <https://arxiv.org/abs/2304.07193>
- DINOv3: <https://arxiv.org/abs/2508.10104>
- Generalist vs Specialist: <https://arxiv.org/abs/2509.03421>. Bài này nói RETFound train trên "nearly one million retinal images", còn README ghi 1,6 triệu (tính cả OCT). Paper Nature (bản PMC10550819) ghi 904.170 CFP và 736.442 OCT, khớp với cả hai cách nói.

**Môi trường:**

- Thông báo P100: <https://www.kaggle.com/product-announcements/735239>. Chỉ đọc được tiêu đề.
- Kaggle CLI docs: <https://github.com/Kaggle/kaggle-cli/blob/main/docs/kernels.md>
- Colab FAQ: <https://research.google.com/colaboratory/faq.html>
- Trang <https://www.kaggle.com/docs/notebooks> không đọc được vì cần JavaScript, nên quota 30 giờ/tuần và giới hạn 12 giờ/phiên **(chưa xác nhận)**.
- Blog thứ cấp dùng để đối chiếu: <https://fastero.com/blog/kaggle-gpu>.
- NVIDIA Tensor Cores (bảng precision theo kiến trúc): <https://www.nvidia.com/en-eu/data-center/tensorcore/>. Datasheet T4: <https://nvidia.com/content/dam/en-zz/Solutions/Data-Center/tesla-t4/t4-tensor-core-datasheet.pdf>. Hai link này lấy từ kết quả web search, chưa mở trực tiếp.

**Docs thư viện (HTTP 200):**

- PEFT custom models (có ví dụ timm): <https://huggingface.co/docs/peft/developer_guides/custom_models>
- PEFT LoRA: <https://huggingface.co/docs/peft/package_reference/lora>
- timm: <https://huggingface.co/docs/timm/index>
- PyTorch AMP: <https://pytorch.org/docs/stable/amp.html>
- PyTorch checkpoint: <https://docs.pytorch.org/docs/stable/checkpoint.html>
- torchmetrics AUROC: <https://lightning.ai/docs/torchmetrics/stable/classification/auroc.html>
- torchmetrics Cohen kappa: <https://lightning.ai/docs/torchmetrics/stable/classification/cohen_kappa.html>
- sklearn LogisticRegression: <https://scikit-learn.org/stable/modules/generated/sklearn.linear_model.LogisticRegression.html>
- sklearn StratifiedGroupKFold: <https://scikit-learn.org/stable/modules/generated/sklearn.model_selection.StratifiedGroupKFold.html>
- fairlearn equalized_odds_difference: <https://fairlearn.org/main/api_reference/generated/fairlearn.metrics.equalized_odds_difference.html>
- netcal trên PyPI: <https://pypi.org/project/netcal/>

**Chưa xác nhận (tổng hợp):**

- license trên model card RETFound;
- license của RET-CLIP và RetiZero;
- số ảnh pretrain của RETFound-DINOv2 và DINORET;
- input size của RET-CLIP và DINORET;
- quota và thời lượng phiên Kaggle;
- loại GPU của Colab free;
- kết quả `torch.cuda.is_bf16_supported()` trên T4 (tài liệu NVIDIA không liệt kê BF16 cho tensor core của Turing);
- mọi con số batch size ở cột T4 (đều là ước lượng).
