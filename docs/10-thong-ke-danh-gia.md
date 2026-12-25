# Cookbook thống kê đánh giá cho D1/D4

Tài liệu cho **Eval lead** (xem `04-ke-hoach-paper.md`, mục 2 "Quy tắc thực nghiệm"). Mục tiêu:

- mọi số trong paper có CI 95% và kiểm định đúng;
- không rò rỉ bệnh nhân giữa các tập;
- dùng chung một module Python cho cả nhóm.

Áp dụng cho D1 (RETFound/DINOv2/ImageNet trên fundus, DR grading 0–4, external test, low-label). D4 là trục calibration và fairness đi kèm.

## 0. Cách dùng

- Toàn bộ code nằm trong **một module** `cs2227_stats.py`. Ghép các khối có tiêu đề `# ==== [S0]` … `# ==== [S9]` theo thứ tự là ra file module.
- Các khối `# ==== [D0]` … `# ==== [D9]` là script demo trên **dữ liệu giả lập**. Ghép theo thứ tự thành `demo.py`. Mỗi khối có output thật ngay bên dưới.
- Khi đưa vào repo code của nhóm, đặt module ở `src/eval/` (gợi ý). Không commit dữ liệu thật.

**Môi trường đã chạy thử** (venv tạm ở `/tmp`, không cài vào repo), ngày 23/12/2026:

| Gói | Phiên bản |
|---|---|
| Python | 3.12 (venv `uv`) |
| numpy | 2.5.5 |
| scipy | 1.18.1 |
| scikit-learn | 1.10.0 |
| statsmodels | 0.15.0 |
| fairlearn | 0.16.0 |
| torch (CPU) | 2.16.0 |
| pandas | 3.1.2 |

Demo chạy hết khoảng 25 giây trên CPU laptop. Bootstrap là phần chậm nhất.

**Dữ liệu giả lập.** 800 bệnh nhân, 90% có 2 mắt, tổng 1521 ảnh. Grade ICDR 0–4 lệch về 0, hai mắt cùng bệnh nhân tương quan. Có `sex` và `camera` (Canon/Topcon/Zeiss). Hai mô hình giả:

- **A** ("RETFound"): ít nhiễu hơn, nhưng kém trên máy Zeiss và quá tự tin (overconfident);
- **B** ("ImageNet ViT"): nhiễu hơn.

Các con số dưới đây **chỉ minh họa cách tính**. Không phải kết quả của nhóm.

```python
# ==== [S0] imports ====
"""cs2227_stats.py - cookbook thong ke danh gia cho do an CS2227 (DR grading, fundus)."""
from __future__ import annotations

import numpy as np
import pandas as pd
from scipy import stats
from sklearn.metrics import (roc_auc_score, average_precision_score, roc_curve,
                             cohen_kappa_score, brier_score_loss)
from sklearn.model_selection import (GroupKFold, StratifiedGroupKFold,
                                     GroupShuffleSplit)
```

```python
# ==== [D0] du lieu gia lap ====
import numpy as np, pandas as pd
from scipy import stats
from cs2227_stats import *

rng = np.random.default_rng(2026)
P = 800                                            # so benh nhan
sev = rng.gamma(0.6, 1.2, P)                       # muc benh tiem an theo benh nhan
rows = []
for p in range(P):
    n_eye = 2 if rng.random() < 0.9 else 1        # 10% chi co 1 mat
    for e in range(n_eye):
        g = int(np.clip(np.round(sev[p] + rng.normal(0, 0.5)), 0, 4))
        rows.append((f"P{p:04d}", "OD" if e == 0 else "OS", g))
df = pd.DataFrame(rows, columns=["patient_id", "eye", "grade"])
pat = df.patient_id.drop_duplicates().to_frame()
pat["sex"] = rng.choice(["F", "M"], len(pat))
pat["camera"] = rng.choice(["Canon", "Topcon", "Zeiss"], len(pat), p=[.5, .3, .2])
df = df.merge(pat, on="patient_id")


def model_logits(noise, scale, camera_shift=0.0):
    pe = df.patient_id.map(dict(zip(pat.patient_id, rng.normal(0, noise / 2, len(pat)))))
    lat = df.grade + pe.values + rng.normal(0, noise, len(df))
    lat = lat - camera_shift * (df.camera == "Zeiss")    # mo hinh kem hon tren Zeiss
    return -scale * (lat.values[:, None] - np.arange(5)[None, :]) ** 2

logit_A = model_logits(0.55, 3.0, camera_shift=0.6)   # "RETFound": tot nhung qua tu tin
logit_B = model_logits(0.75, 3.0)                      # "ImageNet ViT"
prob_A, prob_B = softmax(logit_A), softmax(logit_B)
print(df.shape, df.patient_id.nunique(), "grade counts:", df.grade.value_counts().sort_index().tolist())
```

```text
(1521, 5) 800 grade counts: [726, 528, 162, 66, 39]
```

---

## 1. Split theo bệnh nhân (patient-level split)

Vai trò của từng tập (train để fit, validation để select, test để final check), cách chọn giữa holdout, CV và nested CV: [`../notes/buoi-01/17-training-va-inference.md`](../notes/buoi-01/17-training-va-inference.md), mục 17.3.

**Vì sao.** Hai mắt của cùng một bệnh nhân rất giống nhau. Nếu một mắt ở train, mắt kia ở test, thì kết quả bị thổi phồng (data leakage). Đơn vị chia luôn là **patient ID**, không phải ảnh.

| Công cụ sklearn | Khi nào dùng | Ghi chú |
|---|---|---|
| `GroupShuffleSplit` | Chia 1 lần train/val/test | `test_size` tính theo **số nhóm** (bệnh nhân), không phải số ảnh |
| `GroupKFold` | Cross-validation, không cần stratify | Từ sklearn 1.6 có `shuffle`, `random_state` (chỉ xáo thứ tự nhóm) |
| `StratifiedGroupKFold` | CV có giữ tỷ lệ lớp **và** giữ nhóm | Nên dùng cho DR vì grade 3–4 hiếm. Stratify chỉ gần đúng |

**Xử lý 2 mắt / bệnh nhân**

- Nhãn bệnh nhân để stratify: lấy **grade nặng nhất** của 2 mắt.
- Huấn luyện và đánh giá ở mức ảnh (mắt) vẫn được. Nhưng CI phải dùng **cluster bootstrap** theo bệnh nhân (mục 3).
- Nếu báo cáo ở mức bệnh nhân (sàng lọc): gộp điểm 2 mắt bằng `max`. Ghi rõ cách gộp trong Methods.
- DeLong (mục 4) giả định các mẫu độc lập. Với 2 mắt/bệnh nhân, nên chạy DeLong ở **mức bệnh nhân**, hoặc dùng paired cluster bootstrap ở mức ảnh.
- Lưu file split (CSV `patient_id, split, fold`) vào repo. Gọi `assert_no_patient_overlap` trong mọi script train.
- External test (Messidor-2, IDRiD, BRSET) là bệnh nhân khác hẳn. Vẫn kiểm tra trùng ảnh với dữ liệu pretrain của FM (quy tắc 6).

```python
# ==== [S1] split theo benh nhan ====
def patient_label(df: pd.DataFrame, pid="patient_id", grade="grade") -> pd.Series:
    """Nhan muc benh nhan = grade nang nhat trong 2 mat (dung de stratify)."""
    return df.groupby(pid)[grade].max()


def make_patient_folds(df, n_splits=5, seed=0, pid="patient_id", grade="grade"):
    """StratifiedGroupKFold: moi benh nhan chi o 1 fold, stratify theo grade cua anh."""
    sgkf = StratifiedGroupKFold(n_splits=n_splits, shuffle=True, random_state=seed)
    fold = np.full(len(df), -1)
    for k, (_, te) in enumerate(sgkf.split(df, df[grade], groups=df[pid])):
        fold[te] = k
    return fold


def train_val_test_split(df, test_size=0.2, val_size=0.1, seed=0, pid="patient_id"):
    """GroupShuffleSplit 2 lan: (train+val) | test, roi train | val. Ti le tinh theo so benh nhan."""
    g = df[pid].values
    gss = GroupShuffleSplit(n_splits=1, test_size=test_size, random_state=seed)
    trv, te = next(gss.split(df, groups=g))
    gss2 = GroupShuffleSplit(n_splits=1, test_size=val_size / (1 - test_size),
                             random_state=seed + 1)
    tr, va = next(gss2.split(df.iloc[trv], groups=g[trv]))
    return trv[tr], trv[va], te


def assert_no_patient_overlap(df, idx_sets: dict, pid="patient_id"):
    """Bao loi neu 1 patient_id xuat hien o >1 tap."""
    names = list(idx_sets)
    ids = {n: set(df[pid].values[idx_sets[n]]) for n in names}
    for i in range(len(names)):
        for j in range(i + 1, len(names)):
            inter = ids[names[i]] & ids[names[j]]
            assert not inter, f"Ro ri: {len(inter)} benh nhan chung {names[i]}/{names[j]}"
    return {n: len(v) for n, v in ids.items()}


def eye_to_patient(df, score_col, pid="patient_id", grade="grade", agg="max"):
    """Gop 2 mat -> 1 dong/benh nhan (bao cao muc benh nhan). agg='max' hop voi sang loc."""
    return df.groupby(pid).agg(y=(grade, "max"), s=(score_col, agg)).reset_index()
```

```python
# ==== [D1] split ====
tr, va, te = train_val_test_split(df, test_size=0.2, val_size=0.1, seed=0)
print("so benh nhan moi tap:", assert_no_patient_overlap(df, {"train": tr, "val": va, "test": te}))
print("so anh moi tap:", len(tr), len(va), len(te))
fold = make_patient_folds(df, n_splits=5, seed=0)
leak = df.groupby("patient_id").apply(lambda d: d.index.map(lambda i: fold[i]).nunique()).max()
print("so fold toi da cua 1 benh nhan:", leak)
print("ty le grade>=2 theo fold:", [round(float((df.grade[fold == k] >= 2).mean()), 3) for k in range(5)])
# 2 mat/benh nhan: gop ve muc benh nhan (lay max diem referable cua 2 mat)
df["sA_ref"] = referable_score(softmax(logit_A))
pl = eye_to_patient(df.iloc[te], "sA_ref", agg="max")
print(f"AUROC muc benh nhan (max 2 mat): {roc_auc_score(referable(pl.y), pl.s):.3f}, n={len(pl)} benh nhan")
# Bay: KFold thuong (khong group) lam ro ri
from sklearn.model_selection import KFold
f2 = np.zeros(len(df), int)
for k, (_, t) in enumerate(KFold(5, shuffle=True, random_state=0).split(df)): f2[t] = k
print("KFold thuong: so benh nhan bi chia 2 fold =",
      int((df.assign(f=f2).groupby("patient_id").f.nunique() > 1).sum()))
```

```text
so benh nhan moi tap: {'train': 560, 'val': 80, 'test': 160}
so anh moi tap: 1057 155 309
so fold toi da cua 1 benh nhan: 1
ty le grade>=2 theo fold: [0.18, 0.174, 0.174, 0.174, 0.174]
AUROC muc benh nhan (max 2 mat): 0.975, n=160 benh nhan
KFold thuong: so benh nhan bi chia 2 fold = 588
```

Đọc kết quả:

- Không bệnh nhân nào nằm ở 2 tập. Mỗi bệnh nhân chỉ thuộc 1 fold.
- Tỷ lệ grade ≥ 2 giữa các fold gần như bằng nhau (0.174–0.180), nhờ stratify.
- `KFold` thường (không group) làm **588/800 bệnh nhân** bị tách sang 2 fold. Đây là lỗi rò rỉ phổ biến nhất.

---

## 2. Metric phân loại

| Metric | Hàm | Dùng cho | Lưu ý |
|---|---|---|---|
| AUROC macro one-vs-rest | `roc_auc_score(y, P, multi_class="ovr", average="macro")` | DR 5 lớp | `P` là ma trận xác suất, mỗi hàng cộng bằng 1 |
| AUROC nhị phân | `roc_auc_score(y_bin, score)` | Referable DR | Metric chính nên chọn cho D1 |
| AUPRC | `average_precision_score` | Lớp dương hiếm | Báo cáo kèm prevalence. Baseline của AUPRC = prevalence |
| Sensitivity @ specificity cố định | `sens_at_spec` (tự viết, dựa trên `roc_curve`) | Sàng lọc | **Chọn ngưỡng trên validation**, rồi áp nguyên ngưỡng đó lên test |
| Quadratic weighted kappa (QWK) | `cohen_kappa_score(y, y_hat, weights="quadratic")` | DR grading có thứ tự | Phạt nặng lỗi lệch xa (0↔4). Cần nhãn dự đoán rời rạc (argmax hoặc ngưỡng) |

**Định nghĩa referable DR.** Gulshan 2016 (JAMA) định nghĩa referable DR là "moderate or worse diabetic retinopathy or referable diabetic macular edema". Trên thang ICDR (Wilkinson 2003), mức này tương ứng **grade ≥ 2**, hoặc có DME. Bộ dữ liệu nào không có nhãn DME thì dùng grade ≥ 2 và ghi rõ trong paper. Điểm referable của mô hình là `P(grade ≥ 2) = P2 + P3 + P4`.

Metrics Reloaded (Maier-Hein 2024) khuyên chọn metric theo bài toán lâm sàng, và báo cáo prevalence khi dùng metric phụ thuộc prevalence (PPV, AUPRC).

```python
# ==== [S2] metric phan loai ====
def referable(grade):
    """Referable DR = ICDR >= 2 (moderate NPDR tro len). Neu co nhan DME thi OR them vao."""
    return (np.asarray(grade) >= 2).astype(int)


def referable_score(prob):
    """Diem referable tu xac suat 5 lop: P(grade>=2)."""
    return prob[:, 2:].sum(axis=1)


def auroc_macro_ovr(y, prob):
    return roc_auc_score(y, prob, multi_class="ovr", average="macro")


def auprc(y_bin, score):
    return average_precision_score(y_bin, score)


def sens_at_spec(y_bin, score, spec=0.90):
    """Sensitivity lon nhat voi specificity >= spec. Tra ve (sens, threshold)."""
    fpr, tpr, thr = roc_curve(y_bin, score)
    ok = fpr <= 1 - spec
    i = np.argmax(np.where(ok, tpr, -1))
    return float(tpr[i]), float(thr[i])


def sens_spec_at_threshold(y_bin, score, thr):
    """Ap nguong (chon tren validation) len test."""
    y_bin = np.asarray(y_bin); pred = np.asarray(score) >= thr
    sens = pred[y_bin == 1].mean(); spec = (~pred[y_bin == 0]).mean()
    return float(sens), float(spec)


def qwk(y, y_pred):
    return cohen_kappa_score(y, y_pred, weights="quadratic")
```

```python
# ==== [D2] metric ====
T = df.iloc[te].reset_index(drop=True)
yA, pA, pB = T.grade.values, prob_A[te], prob_B[te]
yr = referable(yA); sA, sB = referable_score(pA), referable_score(pB)
print(f"macro OvR AUROC A={auroc_macro_ovr(yA, pA):.3f} B={auroc_macro_ovr(yA, pB):.3f}")
print(f"referable AUROC A={roc_auc_score(yr, sA):.3f} AUPRC A={auprc(yr, sA):.3f} prevalence={yr.mean():.3f}")
# nguong chon tren VALIDATION, ap len test
sens_v, thr = sens_at_spec(referable(df.grade.values[va]), referable_score(prob_A[va]), spec=0.90)
print(f"val: sens@spec90={sens_v:.3f} thr={thr:.3f}; test (thr co dinh):",
      tuple(round(x, 3) for x in sens_spec_at_threshold(yr, sA, thr)))
print(f"QWK A={qwk(yA, pA.argmax(1)):.3f} B={qwk(yA, pB.argmax(1)):.3f}")
```

```text
macro OvR AUROC A=0.898 B=0.861
referable AUROC A=0.960 AUPRC A=0.905 prevalence=0.191
val: sens@spec90=0.833 thr=0.383; test (thr co dinh): (0.864, 0.928)
QWK A=0.811 B=0.756
```

Đọc kết quả:

- Ngưỡng chọn trên validation cho spec 0.90 là 0.383. Áp lên test được sens 0.864 / spec 0.928.
- Trên test, sens và spec không bằng đúng mức chọn trên validation. Đó là điều bình thường, và **phải** báo cáo số trên test.
- Nếu chọn ngưỡng ngay trên test thì kết quả bị lạc quan.

---

## 3. Bootstrap CI 95%

**Nguyên tắc** (Efron 1979; Efron & Tibshirani 1993):

- Bốc lại mẫu có hoàn lại, cùng kích thước. Tính lại metric B lần (B ≥ 1000; nên dùng 2000).
- CI percentile = phân vị 2.5% và 97.5% của B giá trị.

| Biến thể | Khi nào | Cài đặt |
|---|---|---|
| Bootstrap theo ảnh | Mỗi bệnh nhân 1 ảnh | `bootstrap_ci(metric, y, s)` |
| Stratified bootstrap | Lớp dương rất hiếm, muốn giữ prevalence | `stratify=y` |
| **Cluster bootstrap** theo bệnh nhân | Nhiều ảnh / bệnh nhân (2 mắt) | `groups=patient_id`: bốc lại **bệnh nhân**, lấy tất cả ảnh của họ |
| **Paired bootstrap** | So 2 mô hình trên cùng tập test | Cùng chỉ số bốc lại cho cả 2. CI của hiệu A − B. p ≈ 2·min(P(Δ≤0), P(Δ≥0)) |

Lưu ý:

- Mẫu bốc lại chỉ có 1 lớp thì AUROC không xác định. sklearn 1.10 trả về NaN kèm cảnh báo, bản cũ hơn raise `ValueError`. Module loại các lần đó. Nếu bị loại nhiều (nhóm con nhỏ), CI không đáng tin. Hãy ghi số dương tính `pos` cạnh CI.
- Cluster bootstrap thường cho CI **rộng hơn** bootstrap theo ảnh khi hai mắt tương quan mạnh. Trong demo, mức chênh nhỏ (0.927–0.986 so với 0.928–0.984).
- Seed: bootstrap đánh giá độ bất định do **mẫu test**. Còn mean ± std qua ≥ 3 seed đánh giá độ bất định do **huấn luyện**. Báo cáo cả hai (quy tắc 4).

```python
# ==== [S3] bootstrap ====
def _cluster_index(groups):
    """Map moi cluster -> mang chi so anh cua no."""
    groups = np.asarray(groups)
    uniq, inv = np.unique(groups, return_inverse=True)
    order = np.argsort(inv, kind="stable")
    bounds = np.cumsum(np.bincount(inv))
    return np.split(order, bounds[:-1])


def bootstrap_ci(metric, *arrays, groups=None, n_boot=2000, alpha=0.05, seed=0,
                 stratify=None):
    """Percentile bootstrap CI cho metric(*arrays).
    groups != None -> cluster bootstrap: boc lai BENH NHAN, lay tat ca anh cua ho.
    stratify (chi khi groups=None) -> boc lai rieng trong tung lop (giu prevalence)."""
    rng = np.random.default_rng(seed)
    arrays = [np.asarray(a) for a in arrays]
    n = len(arrays[0])
    point = metric(*arrays)
    clusters = _cluster_index(groups) if groups is not None else None
    reps = []
    for _ in range(n_boot):
        if clusters is not None:
            pick = rng.integers(0, len(clusters), len(clusters))
            idx = np.concatenate([clusters[c] for c in pick])
        elif stratify is not None:
            s = np.asarray(stratify)
            idx = np.concatenate([rng.choice(np.where(s == v)[0], (s == v).sum())
                                  for v in np.unique(s)])
        else:
            idx = rng.integers(0, n, n)
        try:
            reps.append(metric(*[a[idx] for a in arrays]))
        except ValueError:          # sklearn cu: mau chi co 1 lop -> raise
            continue
    reps = np.asarray(reps, float)
    reps = reps[np.isfinite(reps)]  # sklearn moi tra NaN (khong raise) khi mau chi co 1 lop
    lo, hi = np.quantile(reps, [alpha / 2, 1 - alpha / 2])
    return float(point), float(lo), float(hi), reps


def paired_bootstrap(metric, y, s_a, s_b, groups=None, n_boot=2000, alpha=0.05, seed=0):
    """So 2 mo hinh tren CUNG mau boc lai. Tra ve diff (A-B), CI, p hai phia."""
    d = lambda y_, a_, b_: metric(y_, a_) - metric(y_, b_)
    point, lo, hi, reps = bootstrap_ci(d, y, s_a, s_b, groups=groups,
                                       n_boot=n_boot, alpha=alpha, seed=seed)
    p = 2 * min((reps <= 0).mean(), (reps >= 0).mean())
    return point, lo, hi, min(p, 1.0)
```

```python
# ==== [D3] bootstrap ====
pt, lo, hi, _ = bootstrap_ci(roc_auc_score, yr, sA, n_boot=2000, seed=1)
print("AUROC A, bootstrap theo anh   :", fmt_ci(pt, lo, hi))
pt, lo, hi, _ = bootstrap_ci(roc_auc_score, yr, sA, groups=T.patient_id.values, n_boot=2000, seed=1)
print("AUROC A, bootstrap theo benh nhan:", fmt_ci(pt, lo, hi))
qa = lambda y, p: qwk(y, p)
pt, lo, hi, _ = bootstrap_ci(qa, yA, pA.argmax(1), groups=T.patient_id.values, n_boot=2000, seed=1)
print("QWK A, cluster bootstrap:", fmt_ci(pt, lo, hi))
d, lo, hi, p = paired_bootstrap(roc_auc_score, yr, sA, sB, groups=T.patient_id.values, n_boot=2000, seed=1)
print(f"paired bootstrap dAUROC(A-B)={d:.3f} [95% CI {lo:.3f}–{hi:.3f}], p={p:.4f}")
d, lo, hi, p = paired_bootstrap(qwk, yA, pA.argmax(1), pB.argmax(1), groups=T.patient_id.values, n_boot=2000, seed=1)
print(f"paired bootstrap dQWK(A-B)={d:.3f} [95% CI {lo:.3f}–{hi:.3f}], p={p:.4f}")
```

```text
AUROC A, bootstrap theo anh   : 0.960 [95% CI 0.928–0.984]
AUROC A, bootstrap theo benh nhan: 0.960 [95% CI 0.927–0.986]
QWK A, cluster bootstrap: 0.811 [95% CI 0.744–0.856]
paired bootstrap dAUROC(A-B)=0.041 [95% CI -0.005–0.093], p=0.0920
paired bootstrap dQWK(A-B)=0.055 [95% CI -0.001–0.109], p=0.0530
```

---

## 4. DeLong test cho 2 AUC tương quan

**Bối cảnh.** Hai mô hình được chấm trên **cùng** bệnh nhân, nên hai AUC tương quan với nhau. DeLong, DeLong & Clarke-Pearson (1988):

- coi AUC là thống kê Mann–Whitney;
- ước lượng ma trận hiệp phương sai qua *structural components* (placement values) của từng mẫu dương và âm;
- z = (AUC_A − AUC_B) / sqrt(Var_A + Var_B − 2·Cov_AB), p hai phía từ phân phối chuẩn.

**Fast DeLong** (Sun & Xu 2014, IEEE SPL 21(11):1389–1393) tính đúng các components đó bằng **midrank**:

- độ phức tạp O(N log N) thay vì O(m·n);
- ra kết quả giống hệt bản gốc, chỉ nhanh hơn.

Giả định và lưu ý:

- Các mẫu độc lập. Có 2 mắt/bệnh nhân thì chạy DeLong trên điểm **mức bệnh nhân**, hoặc dùng paired cluster bootstrap (mục 3).
- Chỉ dùng cho AUC nhị phân (referable DR, hoặc từng lớp OvR). Không dùng cho QWK. Với QWK, dùng paired bootstrap.
- So nhiều cặp (ví dụ RETFound so với 4 baseline) thì hiệu chỉnh Holm (mục 5).

```python
# ==== [S4] DeLong (fast, Sun & Xu 2014) ====
def _midrank(x):
    """Midrank (hang trung binh khi co gia tri bang nhau), 1-based."""
    j = np.argsort(x, kind="mergesort")
    z = x[j]
    n = len(x)
    t = np.zeros(n)
    i = 0
    while i < n:
        k = i
        while k < n and z[k] == z[i]:
            k += 1
        t[i:k] = 0.5 * (i + k - 1) + 1
        i = k
    out = np.empty(n)
    out[j] = t
    return out


def fast_delong(y, scores):
    """y: (N,) 0/1; scores: (K, N) diem cua K mo hinh tren cung mau.
    Tra ve aucs (K,), cov (K,K) theo DeLong 1988, tinh O(N log N) theo Sun & Xu 2014."""
    y = np.asarray(y).astype(bool)
    scores = np.atleast_2d(np.asarray(scores, float))
    X, Y = scores[:, y], scores[:, ~y]          # positives, negatives
    m, n = X.shape[1], Y.shape[1]
    K = scores.shape[0]
    tx = np.array([_midrank(X[r]) for r in range(K)])
    ty = np.array([_midrank(Y[r]) for r in range(K)])
    tz = np.array([_midrank(np.concatenate([X[r], Y[r]])) for r in range(K)])
    aucs = tz[:, :m].sum(axis=1) / (m * n) - (m + 1.0) / (2.0 * n)
    v01 = (tz[:, :m] - tx) / n                  # structural components cua positives
    v10 = 1.0 - (tz[:, m:] - ty) / m            # ... cua negatives
    sx = np.atleast_2d(np.cov(v01))
    sy = np.atleast_2d(np.cov(v10))
    return aucs, sx / m + sy / n


def delong_test(y, s_a, s_b):
    """DeLong cho 2 AUC tuong quan (cung benh nhan). Tra ve dict."""
    aucs, cov = fast_delong(y, np.vstack([s_a, s_b]))
    diff = aucs[0] - aucs[1]
    var = cov[0, 0] + cov[1, 1] - 2 * cov[0, 1]
    z = diff / np.sqrt(var) if var > 0 else 0.0
    p = 2 * stats.norm.sf(abs(z))
    h = stats.norm.ppf(0.975) * np.sqrt(var)
    return dict(auc_a=float(aucs[0]), auc_b=float(aucs[1]), diff=float(diff), ci=(diff - h, diff + h),
                z=float(z), p=float(p), cov=cov)


def delong_ci(y, s, alpha=0.05):
    """CI cua 1 AUC theo phuong sai DeLong (giong pROC ci.auc mac dinh)."""
    auc, cov = fast_delong(y, s)
    se = np.sqrt(cov[0, 0]); zc = stats.norm.ppf(1 - alpha / 2)
    return float(auc[0]), float(max(auc[0] - zc * se, 0)), float(min(auc[0] + zc * se, 1))


def naive_delong(y, s_a, s_b):
    """Ban O(m*n) theo dinh nghia goc DeLong 1988 - chi de doi chieu."""
    y = np.asarray(y).astype(bool)
    out = []
    for s in (s_a, s_b):
        X, Y = s[y][:, None], s[~y][None, :]
        psi = (X > Y) + 0.5 * (X == Y)
        out.append((psi.mean(), psi.mean(1), psi.mean(0)))
    m, n = y.sum(), (~y).sum()
    V10 = np.vstack([o[1] for o in out]); V01 = np.vstack([o[2] for o in out])
    S = np.cov(V10) / m + np.cov(V01) / n
    d = out[0][0] - out[1][0]
    z = d / np.sqrt(S[0, 0] + S[1, 1] - 2 * S[0, 1])
    return out[0][0], out[1][0], z, 2 * stats.norm.sf(abs(z))
```

```python
# ==== [D4] DeLong + doi chieu ====
r = delong_test(yr, sA, sB)
print(f"DeLong: AUC_A={r['auc_a']:.4f} AUC_B={r['auc_b']:.4f} diff={r['diff']:.4f} "
      f"CI=({r['ci'][0]:.4f}, {r['ci'][1]:.4f}) z={r['z']:.3f} p={r['p']:.2e}")
print("naive O(mn) DeLong (a, b, z, p):", tuple(f"{x:.6g}" for x in naive_delong(yr, sA, sB)))
print("sklearn AUC:", round(roc_auc_score(yr, sA), 6), round(roc_auc_score(yr, sB), 6))
# (a) doi chieu voi bootstrap theo anh (DeLong gia dinh mau doc lap)
_, _, _, reps = bootstrap_ci(lambda y, a, b: roc_auc_score(y, a) - roc_auc_score(y, b),
                             yr, sA, sB, n_boot=5000, seed=7, stratify=yr)
se_dl = np.sqrt(r["cov"][0, 0] + r["cov"][1, 1] - 2 * r["cov"][0, 1])
print(f"SE(diff): DeLong={se_dl:.5f}  bootstrap(5000, stratified)={reps.std(ddof=1):.5f}  "
      f"z_boot={r['diff'] / reps.std(ddof=1):.3f}")
# (b) doi chieu voi gia tri ky vong trong test suite cua R pROC 1.18.5 (aSAH)
# asah.csv: bộ dữ liệu aSAH đi kèm gói R pROC, xuất ra CSV bằng R: write.csv(pROC::aSAH, "asah.csv")
a = pd.read_csv("asah.csv")
ya = (a.outcome == "Poor").astype(int).values
wfns, s100b, ndka = a.wfns.astype(float).values, a.s100b.values, a.ndka.values
for name, s1, s2 in [("wfns vs s100b", wfns, s100b), ("wfns vs ndka", wfns, ndka), ("ndka vs s100b", ndka, s100b)]:
    t = delong_test(ya, s1, s2)
    print(f"aSAH {name}: Z={t['z']:.11f} p={t['p']:.12f} CI=({t['ci'][0]:.10f}, {t['ci'][1]:.10f})")
_, cov = fast_delong(ya, np.vstack([wfns, ndka, s100b]))
print(f"aSAH cov(wfns,ndka)={cov[0,1]:.12g} cov(ndka,s100b)={cov[1,2]:.12g} cov(s100b,wfns)={cov[2,0]:.12g}")
print("aSAH ci.auc(ndka) DeLong:", tuple(round(x, 12) for x in delong_ci(ya, ndka)))
# (c) vi du 5 diem cong bo tren glassboxmedicine.com (2020) chay bang pROC
t = delong_test(np.array([0, 0, 1, 1, 1]), np.array([.1, .2, .6, .7, .8]), np.array([.3, .6, .2, .7, .9]))
print(f"glassbox 5-diem: AUC={t['auc_a']:.7f}, {t['auc_b']:.7f} z={t['z']:.4f} p={t['p']:.4f}")
```

```text
DeLong: AUC_A=0.9598 AUC_B=0.9188 diff=0.0409 CI=(-0.0087, 0.0906) z=1.617 p=1.06e-01
naive O(mn) DeLong (a, b, z, p): ('0.959797', '0.918847', '1.61663', '0.105957')
sklearn AUC: 0.959797 0.918847
SE(diff): DeLong=0.02533  bootstrap(5000, stratified)=0.02513  z_boot=1.629
aSAH wfns vs s100b: Z=2.20898359144 p=0.027175782229 CI=(0.0104061770, 0.1742144192)
aSAH wfns vs ndka: Z=2.79777591869 p=0.005145579707 CI=(0.0634011709, 0.3600405635)
aSAH ndka vs s100b: Z=-1.39077002574 p=0.164295175223 CI=(-0.2876917446, 0.0488706064)
aSAH cov(wfns,ndka)=-0.000532967856762 cov(ndka,s100b)=-0.000756164938057 cov(s100b,wfns)=0.00119615567377
aSAH ci.auc(ndka) DeLong: (0.61195799458, 0.501244999272, 0.722670989888)
glassbox 5-diem: AUC=1.0000000, 0.6666667 z=1.0000 p=0.3173
```

### Kết quả đối chiếu DeLong

| Kiểm tra | Tham chiếu | Kết quả của module | Khớp? |
|---|---|---|---|
| Fast DeLong so với DeLong gốc O(m·n) (`naive_delong`) | Định nghĩa DeLong 1988 | z = 1.61663, p = 0.105957 ở cả hai | ✅ giống tới 6 chữ số |
| AUC so với `sklearn.roc_auc_score` | sklearn | 0.959797 / 0.918847 ở cả hai | ✅ |
| SE(ΔAUC) so với bootstrap 5000 lần (stratified, theo ảnh) | Efron | DeLong 0.02533, bootstrap 0.02513 (lệch < 1%). z 1.617 so với 1.629 | ✅ gần đúng như kỳ vọng |
| `roc.test` wfns vs s100b trên dữ liệu `aSAH` | Giá trị kỳ vọng trong **test suite chính thức của R pROC 1.18.5** (`tests/testthat/test-roc.test.R`) | Z = 2.20898359144, p = 0.027175782229, CI (0.0104061770, 0.1742144192) | ✅ khớp `Z=2.20898359144091`, `p=0.0271757822291882` |
| `roc.test` wfns vs ndka | như trên | Z = 2.79777591869, p = 0.005145579707 | ✅ khớp `2.79777591868904`, `0.00514557970691098` |
| `roc.test` ndka vs s100b | như trên | Z = −1.39077002574, p = 0.164295175223 | ✅ khớp `-1.39077002573558`, `0.164295175223054` |
| `cov()` DeLong của 3 cặp | `test-cov.R` của pROC | −0.000532967856762, −0.000756164938057, 0.00119615567377 | ✅ khớp |
| `ci.auc(ndka)` DeLong | `test-ci.auc.R` của pROC: (0.501244999271703, 0.611957994579946, 0.722670989888189) | (0.501244999272, 0.61195799458, 0.722670989888) | ✅ |
| Ví dụ 5 điểm công bố trên Glass Box Medicine (2020), chạy bằng pROC | AUC 1.0 / 0.6666667, Z = 1, p = 0.3173 | AUC 1.0000000 / 0.6666667, z = 1.0000, p = 0.3173 | ✅ |

Cách đối chiếu với pROC:

- Không có R trên máy. Dữ liệu `aSAH` lấy từ gói nguồn pROC 1.18.5 trên CRAN (`data/aSAH.RData`), đọc bằng `pyreadr` trong venv tạm.
- Giá trị kỳ vọng lấy từ file test của chính gói pROC.
- Quy ước: `outcome == "Poor"` là lớp dương. `wfns` (biến factor) đổi sang số. pROC tự chọn hướng (direction) và cả 3 biến đều cho kết quả cùng hướng "Poor có điểm cao hơn", nên khớp mà không phải đảo dấu.

---

## 5. McNemar, Wilcoxon, Holm, Friedman + Nemenyi

| Tình huống | Kiểm định | Hàm |
|---|---|---|
| 2 mô hình, cùng tập test, so **đúng/sai** ở một ngưỡng | McNemar (exact khi b + c < 25) | `statsmodels.stats.contingency_tables.mcnemar` |
| 2 mô hình, so AUC trên cùng tập | DeLong | `delong_test` |
| 2 mô hình, so metric bất kỳ (QWK, ECE, Dice) trên cùng tập | Paired bootstrap | `paired_bootstrap` |
| 2 mô hình, nhiều cặp giá trị ghép (fold, dataset, seed) | Wilcoxon signed-rank | `scipy.stats.wilcoxon` |
| Nhiều cặp so sánh | Hiệu chỉnh Holm (Holm 1979) | `statsmodels.stats.multitest.multipletests(p, method="holm")` |
| ≥ 3 mô hình trên **nhiều dataset** | Friedman, sau đó Nemenyi (CD diagram) | `scipy.stats.friedmanchisquare` + CD tự tính |

**Lưu ý quan trọng**

- **Wilcoxon với ít cặp không bao giờ có ý nghĩa.** n = 3 seed thì p nhỏ nhất là 0.25. n = 5 thì 0.0625. Cần n ≥ 6 cặp mới có thể đạt p < 0.05 (xem output). Với 3 seed, dùng paired bootstrap hoặc DeLong trên tập test thay vì Wilcoxon qua seed.
- Các fold CV không độc lập (train chồng nhau). Demšar 2006 khuyến nghị Wilcoxon và Friedman cho **các data set độc lập**. Dùng qua fold chỉ nên coi là mô tả.
- **Friedman + Nemenyi** (Demšar 2006):
  - dùng khi so k ≥ 3 mô hình trên N dataset (ví dụ 4 mô hình × {Messidor-2, IDRiD, BRSET, APTOS, …});
  - Nemenyi: hai mô hình khác nhau nếu chênh hạng trung bình ≥ CD = q_α·sqrt(k(k+1)/(6N));
  - D1 chỉ có 3–4 test set, nên Friedman rất yếu. Khi đó báo cáo DeLong từng dataset + Holm là chính, Friedman/CD diagram chỉ là phụ.
- q_α tính bằng `studentized_range.ppf(0.95, k, inf)/√2` ra 1.960, 2.344, 2.569, 2.728, 2.850 cho k = 2..6. Khớp Bảng 5(a) của Demšar (1.960, 2.343, 2.569, 2.728, 2.850), chỉ khác ở chữ số làm tròn cuối với k = 3.
- Holm kiểm soát FWER và luôn mạnh hơn (hoặc bằng) Bonferroni. Khai báo trong `PREREG.md` **họ** các so sánh (ví dụ: 4 baseline × 3 external set = 12 p-value) trước khi chạy.

```python
# ==== [S5] kiem dinh khac ====
from statsmodels.stats.contingency_tables import mcnemar as _mcnemar
from statsmodels.stats.multitest import multipletests


def mcnemar_test(y, pred_a, pred_b, exact=None):
    """McNemar cho 2 classifier tren cung mau (dung/sai). exact tu dong khi b+c < 25."""
    ca, cb = (pred_a == y), (pred_b == y)
    table = np.array([[np.sum(ca & cb), np.sum(ca & ~cb)],
                      [np.sum(~ca & cb), np.sum(~ca & ~cb)]])
    b_c = table[0, 1] + table[1, 0]
    exact = (b_c < 25) if exact is None else exact
    r = _mcnemar(table, exact=exact, correction=True)
    return table, r.statistic, r.pvalue


def holm(pvals, alpha=0.05):
    reject, p_adj, _, _ = multipletests(pvals, alpha=alpha, method="holm")
    return reject, p_adj


def friedman_nemenyi(scores: np.ndarray, alpha=0.05):
    """scores: (N_datasets, k_models), cao = tot. Tra ve chi2, p, hang TB, CD Nemenyi.
    q_alpha = studentized_range(k, inf) / sqrt(2) (Demsar 2006, bang 5a)."""
    N, k = scores.shape
    chi2, p = stats.friedmanchisquare(*scores.T)
    ranks = np.vstack([stats.rankdata(-row) for row in scores])   # hang 1 = tot nhat
    q = stats.studentized_range.ppf(1 - alpha, k, np.inf) / np.sqrt(2)
    cd = q * np.sqrt(k * (k + 1) / (6.0 * N))
    return float(chi2), float(p), ranks.mean(0), float(cd), float(q)
```

```python
# ==== [D5] McNemar, Wilcoxon, Holm, Friedman-Nemenyi ====
predA, predB = (sA >= 0.5).astype(int), (sB >= 0.5).astype(int)
tab, st, p = mcnemar_test(yr, predA, predB)
print("McNemar table [[A dung&B dung, A dung&B sai],[A sai&B dung, ca 2 sai]]:", tab.tolist(),
      f"stat={st:.3f} p={p:.4f}")
# QWK tren 5 fold x 2 mo hinh (cung fold) -> Wilcoxon
qA = np.array([qwk(df.grade[fold == k], prob_A[fold == k].argmax(1)) for k in range(5)])
qB = np.array([qwk(df.grade[fold == k], prob_B[fold == k].argmax(1)) for k in range(5)])
print("QWK theo fold A:", qA.round(3), "B:", qB.round(3))
print("Wilcoxon 5 cap: p =", round(float(stats.wilcoxon(qA, qB).pvalue), 4), "(n=5 -> p nho nhat co the = 0.0625)")
for n in (3, 5, 6, 10):
    print(f"  n={n}: p exact nho nhat hai phia = {stats.wilcoxon(np.arange(1, n + 1), np.zeros(n)).pvalue:.4f}")
pv = [r["p"], 0.012, 0.030, 0.20]
rej, padj = holm(pv)
print("Holm: p goc", [f"{x:.3g}" for x in pv], "-> p hieu chinh", [f"{x:.3g}" for x in padj], "reject", rej.tolist())
print("q_alpha Nemenyi (alpha=.05) k=2..6:",
      [round(float(stats.studentized_range.ppf(.95, k, np.inf) / np.sqrt(2)), 3) for k in range(2, 7)])
auc_tab = np.array([[.91, .89, .86, .84], [.88, .87, .85, .80], [.85, .86, .82, .79],
                    [.90, .87, .83, .82], [.87, .84, .84, .78], [.83, .82, .80, .77]])
chi2, p, mr, cd, q = friedman_nemenyi(auc_tab)
print(f"Friedman 6 dataset x 4 mo hinh: chi2={chi2:.3f} p={p:.4f}; hang TB={mr.round(2)}; CD={cd:.3f}")
```

```text
McNemar table [[A dung&B dung, A dung&B sai],[A sai&B dung, ca 2 sai]]: [[249, 36], [19, 5]] stat=4.655 p=0.0310
QWK theo fold A: [0.819 0.807 0.834 0.8   0.797] B: [0.771 0.737 0.762 0.718 0.729]
Wilcoxon 5 cap: p = 0.0625 (n=5 -> p nho nhat co the = 0.0625)
  n=3: p exact nho nhat hai phia = 0.2500
  n=5: p exact nho nhat hai phia = 0.0625
  n=6: p exact nho nhat hai phia = 0.0312
  n=10: p exact nho nhat hai phia = 0.0020
Holm: p goc ['0.106', '0.012', '0.03', '0.2'] -> p hieu chinh ['0.212', '0.048', '0.09', '0.212'] reject [False, True, False, False]
q_alpha Nemenyi (alpha=.05) k=2..6: [1.96, 2.344, 2.569, 2.728, 2.85]
Friedman 6 dataset x 4 mo hinh: chi2=16.627 p=0.0008; hang TB=[1.17 1.92 2.92 4.  ]; CD=1.915
```

Đọc kết quả:

- McNemar: b = 36 (A đúng, B sai), c = 19 (A sai, B đúng), p = 0.031.
- Wilcoxon trên 5 fold: A thắng cả 5 fold mà p vẫn chỉ đạt 0.0625.
- Holm: chỉ p = 0.012 còn có ý nghĩa sau hiệu chỉnh (0.048).
- Friedman–Nemenyi: CD = 1.915. Chỉ các cặp có chênh hạng ≥ 1.915 là khác nhau: mô hình 1 với 4 (1.17 so với 4.00) và mô hình 2 với 4 (1.92 so với 4.00). Mô hình 1 với 3 chênh 1.75 < CD, nên chưa khác.

---

## 6. Calibration

| Đại lượng | Định nghĩa | Ghi chú |
|---|---|---|
| ECE (Guo 2017) | Σ_b (n_b/N)·\|acc(b) − conf(b)\| | Mặc định M = 15 bin equal-width (Guo dùng M = 15) |
| ECE equal-mass (adaptive) | Như trên, nhưng mỗi bin có số mẫu bằng nhau | Nixon 2019 gọi là ACE. Ổn định hơn khi confidence dồn về gần 1 |
| MCE | max_b \|acc(b) − conf(b)\| | Rất nhạy với bin ít mẫu. Chỉ là phụ |
| Brier | Binary: mean (p − y)². Multiclass: mean Σ_k (p_k − 1[y=k])² | Proper scoring rule, gồm cả calibration lẫn discrimination |
| Reliability diagram | conf(b) trên trục x, acc(b) trên trục y, kèm đường chéo | Lưu PNG vào `results/`, không vào `docs/` |

**ECE đa lớp: top-label so với classwise**

- *Top-label* (Guo 2017): chỉ xét lớp dự đoán, conf = max p. Đây là "ECE" thông dụng.
- *Classwise / static* (Nixon 2019, SCE): tính ECE nhị phân cho từng lớp trên p_k, rồi lấy trung bình.
- Với DR 5 lớp mất cân bằng, hai số rất khác nhau (demo: 0.170 so với 0.083). Paper **phải ghi rõ** dùng loại nào, số bin, và equal-width hay equal-mass.
- Với referable DR (nhị phân), tính ECE trên `P(grade ≥ 2)`.
- ECE phụ thuộc số bin (demo: 0.164–0.174 khi M = 5–20). Cố định M trong PREREG.

**Temperature scaling** (Guo 2017):

- chia logit cho một số T > 0 duy nhất;
- **fit T trên validation** bằng cách tối thiểu NLL (ở đây dùng LBFGS của PyTorch, tham số hóa log T);
- không đổi argmax, nên accuracy và QWK giữ nguyên. AUROC macro chỉ đổi rất nhỏ (do softmax đổi thứ hạng giữa các lớp không phải argmax);
- với D4: fit T trên validation **in-domain**, rồi đo ECE trên external. Đó chính là câu hỏi "TS có còn tác dụng khi đổi site không".

```python
# ==== [S6] calibration ====
def _bin_edges(conf, n_bins, strategy):
    if strategy == "uniform":                    # equal-width
        return np.linspace(0, 1, n_bins + 1)
    q = np.quantile(conf, np.linspace(0, 1, n_bins + 1))   # equal-mass (adaptive)
    q[0], q[-1] = 0.0, 1.0
    return q


def calib_bins(conf, correct, n_bins=15, strategy="uniform"):
    """Tra ve list (conf_tb, acc_tb, so_mau) cua cac bin khong rong."""
    conf = np.asarray(conf, float); correct = np.asarray(correct, float)
    edges = _bin_edges(conf, n_bins, strategy)
    b = np.clip(np.searchsorted(edges, conf, side="right") - 1, 0, len(edges) - 2)
    rows = []
    for k in range(len(edges) - 1):
        m = b == k
        if m.any():
            rows.append((conf[m].mean(), correct[m].mean(), m.sum()))
    return np.array(rows)


def ece_mce(conf, correct, n_bins=15, strategy="uniform"):
    r = calib_bins(conf, correct, n_bins, strategy)
    gap = np.abs(r[:, 0] - r[:, 1])
    return float((gap * r[:, 2]).sum() / r[:, 2].sum()), float(gap.max())


def top_label_ece(prob, y, n_bins=15, strategy="uniform"):
    """ECE kieu Guo 2017: chi xet lop du doan (max prob)."""
    return ece_mce(prob.max(1), prob.argmax(1) == y, n_bins, strategy)[0]


def classwise_ece(prob, y, n_bins=15, strategy="uniform"):
    """Classwise/static calibration error (Nixon 2019, SCE): TB ECE nhi phan tren tung lop."""
    K = prob.shape[1]
    return float(np.mean([ece_mce(prob[:, k], y == k, n_bins, strategy)[0] for k in range(K)]))


def brier_multiclass(prob, y):
    onehot = np.eye(prob.shape[1])[y]
    return float(np.mean(np.sum((prob - onehot) ** 2, axis=1)))


def reliability_diagram(conf, correct, path, n_bins=15, strategy="uniform", title=""):
    import matplotlib
    matplotlib.use("Agg")
    import matplotlib.pyplot as plt
    r = calib_bins(conf, correct, n_bins, strategy)
    fig, ax = plt.subplots(figsize=(4, 4))
    ax.plot([0, 1], [0, 1], "--", color="gray", lw=1)
    ax.plot(r[:, 0], r[:, 1], "o-", lw=1.5)
    ax.set_xlabel("Confidence"); ax.set_ylabel("Accuracy"); ax.set_title(title)
    fig.tight_layout(); fig.savefig(path, dpi=150); plt.close(fig)


def fit_temperature(val_logits, val_y, max_iter=100):
    """Temperature scaling (Guo 2017): toi uu NLL tren VALIDATION bang LBFGS. Tham so log T de T>0."""
    import torch
    logits = torch.as_tensor(val_logits, dtype=torch.float64)
    y = torch.as_tensor(val_y, dtype=torch.long)
    log_t = torch.zeros(1, dtype=torch.float64, requires_grad=True)
    opt = torch.optim.LBFGS([log_t], lr=0.1, max_iter=max_iter, line_search_fn="strong_wolfe")
    nll = torch.nn.CrossEntropyLoss()

    def closure():
        opt.zero_grad()
        loss = nll(logits / log_t.exp(), y)
        loss.backward()
        return loss
    opt.step(closure)
    return float(log_t.exp())


def softmax(z):
    z = z - z.max(1, keepdims=True)
    e = np.exp(z)
    return e / e.sum(1, keepdims=True)
```

```python
# ==== [D6] calibration + temperature scaling ====
yv = df.grade.values[va]
for nm, pr in [("A", pA), ("B", pB)]:
    print(f"{nm}: ECE top-label equal-width={top_label_ece(pr, yA):.4f} equal-mass={top_label_ece(pr, yA, strategy='quantile'):.4f} "
          f"MCE={ece_mce(pr.max(1), pr.argmax(1) == yA)[1]:.4f} classwise={classwise_ece(pr, yA):.4f} "
          f"Brier(5 lop)={brier_multiclass(pr, yA):.4f} Brier(referable)={brier_score_loss(yr, referable_score(pr)):.4f}")
Tm = fit_temperature(logit_A[va], yv)
pA_ts = softmax(logit_A[te] / Tm)
print(f"Temperature A (fit tren val, LBFGS) T={Tm:.3f}")
print(f"A sau TS: ECE top-label={top_label_ece(pA_ts, yA):.4f} equal-mass={top_label_ece(pA_ts, yA, strategy='quantile'):.4f} "
      f"classwise={classwise_ece(pA_ts, yA):.4f} Brier={brier_multiclass(pA_ts, yA):.4f}; "
      f"argmax khong doi: {(pA_ts.argmax(1) == pA.argmax(1)).all()}; "
      f"AUROC macro {auroc_macro_ovr(yA, pA):.4f}->{auroc_macro_ovr(yA, pA_ts):.4f}")
reliability_diagram(pA.max(1), pA.argmax(1) == yA, "rel_A.png", title="A truoc TS")
reliability_diagram(pA_ts.max(1), pA_ts.argmax(1) == yA, "rel_A_ts.png", title="A sau TS")
print("ECE theo so bin (A, equal-width):", {b: round(top_label_ece(pA, yA, n_bins=b), 4) for b in (5, 10, 15, 20)})
```

```text
A: ECE top-label equal-width=0.1699 equal-mass=0.1813 MCE=0.2308 classwise=0.0826 Brier(5 lop)=0.5005 Brier(referable)=0.0603
B: ECE top-label equal-width=0.2264 equal-mass=0.2291 MCE=0.3749 classwise=0.1058 Brier(5 lop)=0.5994 Brier(referable)=0.1113
Temperature A (fit tren val, LBFGS) T=2.732
A sau TS: ECE top-label=0.0960 equal-mass=0.0826 classwise=0.0471 Brier=0.4478; argmax khong doi: True; AUROC macro 0.8981->0.8985
ECE theo so bin (A, equal-width): {5: 0.1638, 10: 0.1638, 15: 0.1699, 20: 0.1739}
```

Đọc kết quả:

- Mô hình A quá tự tin, T = 2.73 > 1.
- Sau TS, top-label ECE giảm từ 0.170 xuống 0.096, Brier từ 0.501 xuống 0.448. Argmax giữ nguyên.
- Hình reliability diagram được lưu ra `rel_A*.png` ở thư mục chạy, không đưa vào repo.

---

## 7. Fairness và subgroup

**Nên báo cáo** cho mỗi nhóm (giới, nhóm tuổi, loại máy, site):

1. **Subgroup AUROC + CI 95%** (cluster bootstrap), kèm `n` và số ca dương. Nhóm có < 10–20 ca dương thì CI rất rộng, nên ghi chú.
2. **Gap max − min** của AUROC (hoặc ECE), kèm **CI của gap**. Tính lại gap trên mỗi mẫu bootstrap, không trừ hai CI cho nhau.
3. Ở **ngưỡng vận hành cố định** (chọn trên validation):
   - TPR, FPR, FNR theo nhóm;
   - **equalized odds difference** = max(chênh TPR, chênh FPR) giữa các nhóm (Hardt 2016; fairlearn `equalized_odds_difference`, mặc định `agg="worst_case"`).
4. **Underdiagnosis rate** = FNR theo nhóm: tỷ lệ người bệnh bị mô hình bỏ sót. Seyyed-Kalantari 2021 (Nature Medicine) đo underdiagnosis trên X-quang ngực là tỷ lệ bệnh nhân có bệnh nhưng bị gán "No finding". Với DR, tương ứng là FNR của referable DR theo nhóm.

Hàm fairlearn dùng ở đây (đã kiểm tra có trong API fairlearn):

- `MetricFrame(metrics=..., y_true=..., y_pred=..., sensitive_features=...)`, tham số keyword-only, với `.by_group` và `.difference(method="between_groups")`;
- `true_positive_rate`, `false_negative_rate`, `false_positive_rate`, `selection_rate`;
- `equalized_odds_difference(y_true, y_pred, *, sensitive_features, method="between_groups", agg="worst_case")`.

```python
# ==== [S7] fairness / subgroup ====
def subgroup_auroc(y, s, group, patient=None, n_boot=1000, seed=0):
    """AUROC + CI 95% (cluster bootstrap neu co patient) cho tung nhom; them gap max-min."""
    y, s, group = map(np.asarray, (y, s, group))
    rows = []
    for g in np.unique(group):
        m = group == g
        pt, lo, hi, _ = bootstrap_ci(roc_auc_score, y[m], s[m],
                                     groups=None if patient is None else np.asarray(patient)[m],
                                     n_boot=n_boot, seed=seed)
        rows.append(dict(group=g, n=m.sum(), pos=int(y[m].sum()), auroc=pt, lo=lo, hi=hi))
    out = pd.DataFrame(rows)
    return out, float(out.auroc.max() - out.auroc.min())


def gap_ci(y, s, group, patient, n_boot=1000, seed=0):
    """CI cua gap AUROC max-min (boc lai benh nhan, tinh lai gap moi lan)."""
    def gap(y_, s_, g_):
        a = [roc_auc_score(y_[g_ == v], s_[g_ == v]) for v in np.unique(g_)]
        return max(a) - min(a)
    pt, lo, hi, _ = bootstrap_ci(gap, y, s, group, groups=patient, n_boot=n_boot, seed=seed)
    return pt, lo, hi


def fairness_report(y, pred, group):
    """Dung fairlearn: TPR/FNR/FPR theo nhom, equalized odds difference.
    Underdiagnosis rate = FNR (Seyyed-Kalantari 2021 dung ti le 'No finding' sai o nguoi benh)."""
    from fairlearn.metrics import (MetricFrame, true_positive_rate, false_negative_rate,
                                   false_positive_rate, selection_rate,
                                   equalized_odds_difference)
    mf = MetricFrame(metrics={"TPR": true_positive_rate, "FNR": false_negative_rate,
                              "FPR": false_positive_rate, "sel_rate": selection_rate},
                     y_true=y, y_pred=pred, sensitive_features=group)
    eod = equalized_odds_difference(y, pred, sensitive_features=group)
    return mf.by_group, mf.difference(method="between_groups"), eod
```

```python
# ==== [D7] fairness ====
tab, gap = subgroup_auroc(yr, sA, T.camera.values, patient=T.patient_id.values, n_boot=1000)
print(tab.round(3).to_string(index=False)); print(f"gap max-min = {gap:.3f}")
print("gap CI:", fmt_ci(*gap_ci(yr, sA, T.camera.values, T.patient_id.values, n_boot=1000)))
by, diff, eod = fairness_report(yr, (sA >= thr).astype(int), T.camera.values)
print(by.round(3)); print("chenh lech max-min:", diff.round(3).to_dict()); print(f"equalized_odds_difference = {eod:.3f}")
```

```text
 group   n  pos  auroc    lo    hi
 Canon 144   32  0.979 0.954 0.997
Topcon  85   17  0.972 0.930 0.997
 Zeiss  80   10  0.920 0.811 0.992
gap max-min = 0.059
gap CI: 0.059 [95% CI 0.008–0.162]
                       TPR    FNR    FPR  sel_rate
sensitive_feature_0                               
Canon                0.906  0.094  0.071     0.257
Topcon               0.941  0.059  0.132     0.294
Zeiss                0.600  0.400  0.014     0.088
chenh lech max-min: {'TPR': 0.341, 'FNR': 0.341, 'FPR': 0.118, 'sel_rate': 0.207}
equalized_odds_difference = 0.341
```

Đọc kết quả:

- Mô hình A kém trên Zeiss (đúng như giả lập). AUROC chỉ thấp hơn 0.059, nhưng ở ngưỡng cố định FNR của Zeiss là **0.40**, so với 0.06–0.09 ở các máy khác.
- Equalized odds difference = 0.341.
- Bài học: chỉ nhìn AUROC theo nhóm có thể bỏ sót chênh lệch lớn ở **ngưỡng vận hành**.
- Zeiss chỉ có 10 ca dương, nên CI rất rộng (0.811–0.992).

---

## 8. Low-label (1/5/10/100%)

Quy tắc lấy mẫu:

- Lấy mẫu **theo bệnh nhân**, không theo ảnh. Lấy bệnh nhân nào thì lấy cả 2 mắt.
- **Stratify** theo nhãn bệnh nhân (max grade). Ép mỗi lớp có ít nhất 1 bệnh nhân (`min_per_class`). Vì thế 1% thực tế = 7 bệnh nhân, không phải 5.6. Ghi số bệnh nhân và số ảnh thật vào bảng.
- **Lồng nhau** (nested): 1% ⊂ 5% ⊂ 10% ⊂ 100% với cùng seed. Nhờ vậy đường cong phản ánh lượng nhãn, không phản ánh việc đổi tập con.
- Chỉ cắt **tập train**. Validation và test giữ nguyên ở mọi mức.
- Lặp **≥ 5 seed** ở mức 1% và 5% (phương sai lớn), ≥ 3 seed ở các mức còn lại.
- Báo cáo đường cong: trục x là % nhãn (log scale) hoặc số bệnh nhân, trục y là AUROC mean ± std qua seed. Mỗi seed có thể kèm bootstrap CI trên test.
- Lưu danh sách `patient_id` của từng (fraction, seed) vào CSV để tái lập.

```python
# ==== [S8] low-label ====
def low_label_subsets(df, fractions=(0.01, 0.05, 0.10, 1.0), seed=0,
                      pid="patient_id", grade="grade", min_per_class=1):
    """Lay mau theo BENH NHAN, stratify theo nhan benh nhan (max grade), long nhau:
    1% ⊂ 5% ⊂ 10% ⊂ 100% voi cung seed. Tra ve {frac: mang patient_id}."""
    rng = np.random.default_rng(seed)
    lab = patient_label(df, pid, grade)
    perm = {c: rng.permutation(lab.index[lab == c].values) for c in np.unique(lab)}
    out = {}
    for f in fractions:
        take = []
        for c, ids in perm.items():
            k = max(min_per_class, int(round(f * len(ids))))
            take.append(ids[:k])                  # lay prefix -> long nhau
        out[f] = np.concatenate(take)
    return out
```

```python
# ==== [D8] low-label ====
trdf = df.iloc[tr].reset_index(drop=True)
curve = []
for seed in range(5):
    subs = low_label_subsets(trdf, seed=seed)
    assert set(subs[0.01]) <= set(subs[0.05]) <= set(subs[0.10]) <= set(subs[1.0])
    for f, ids in subs.items():
        n_img = trdf.patient_id.isin(ids).sum()
        # gia lap: hieu nang tang theo log(so benh nhan) + nhieu theo seed
        auc = 0.95 - 0.12 * np.exp(-len(ids) / 60) + rng.normal(0, 0.003 / np.sqrt(f))
        curve.append(dict(frac=f, seed=seed, n_pat=len(ids), n_img=n_img, auroc=auc))
cv = pd.DataFrame(curve)
print(cv[cv.seed == 0][["frac", "n_pat", "n_img"]].to_string(index=False))
print(cv.groupby("frac").auroc.agg(["mean", "std"]).round(3).to_string())
lab = patient_label(trdf)
print("phan bo nhan benh nhan 1% seed0:", lab.loc[low_label_subsets(trdf, seed=0)[0.01]].value_counts().sort_index().to_dict())
```

```text
 frac  n_pat  n_img
 0.01      7     14
 0.05     29     57
 0.10     57    111
 1.00    560   1057
       mean    std
frac              
0.01  0.850  0.015
0.05  0.869  0.025
0.10  0.903  0.011
1.00  0.950  0.002
phan bo nhan benh nhan 1% seed0: {0: 2, 1: 2, 2: 1, 3: 1, 4: 1}
```

(AUROC ở đây là số giả lập để minh họa format bảng. Khi chạy thật, thay bằng kết quả train.)

---

## 9. Mẫu bảng và câu viết kết quả

```python
# ==== [S9] dinh dang ket qua ====
def fmt_ci(point, lo, hi, nd=3):
    return f"{point:.{nd}f} [95% CI {lo:.{nd}f}–{hi:.{nd}f}]"
```

```python
# ==== [D9] cau viet ====
pt, lo, hi, _ = bootstrap_ci(roc_auc_score, yr, sA, groups=T.patient_id.values, n_boot=2000, seed=1)
print(f"Model A dat AUROC {fmt_ci(pt, lo, hi)} cho referable DR tren tap test (n={T.patient_id.nunique()} benh nhan, {len(T)} anh).")
```

```text
Model A dat AUROC 0.960 [95% CI 0.927–0.986] cho referable DR tren tap test (n=160 benh nhan, 309 anh).
```

**Bảng chính (mẫu).** Referable DR, train EyePACS, CI 95% theo cluster bootstrap 2000 lần, p theo DeLong so với RETFound, hiệu chỉnh Holm. Các ô `x.xxx` là chỗ trống, điền từ file kết quả của nhóm.

| Mô hình | Chế độ | AUROC internal | AUROC Messidor-2 | AUROC IDRiD | QWK Messidor-2 | ECE (15 bin, top-label) | p (Holm) |
|---|---|---|---|---|---|---|---|
| RETFound | LoRA | x.xxx [x.xxx–x.xxx] | x.xxx [x.xxx–x.xxx] | … | … | … | — |
| DINOv2 ViT-B | LoRA | … | … | … | … | … | 0.0xx |
| ImageNet ViT-B | Full FT | … | … | … | … | … | <0.001 |

Quy ước khi điền bảng:

- 3 chữ số thập phân cho AUROC, kappa, ECE.
- p < 0.001 thì ghi "<0.001", không ghi `1.06e-01`.
- Có cột n bệnh nhân / n ảnh, hoặc ghi ở chú thích.
- Ghi rõ đơn vị bootstrap (bệnh nhân) và số lần lặp.

**Bảng subgroup (mẫu)**

| Nhóm | n bệnh nhân (ca dương) | AUROC [CI 95%] | FNR @ ngưỡng val | ECE |
|---|---|---|---|---|
| Canon | … | 0.979 [0.954–0.997] | 0.094 | … |
| Zeiss | … | 0.920 [0.811–0.992] | 0.400 | … |
| Gap max − min | | 0.059 [0.008–0.162] | 0.341 (EOD) | … |

**Câu mẫu** (tiếng Anh, viết cho paper):

- "On the external Messidor-2 set, RETFound achieved an AUROC of 0.912 [95% CI 0.894–0.929] for referable DR, compared with 0.887 [0.866–0.906] for the ImageNet baseline (ΔAUROC 0.025, DeLong p = 0.004; Holm-adjusted p = 0.012)."
- "Confidence intervals were obtained by patient-level (cluster) bootstrap with 2,000 resamples; both eyes of a patient were resampled together."
- "Temperature scaling, fitted on the internal validation set, reduced top-label ECE (15 equal-width bins) from 0.170 to 0.096 without changing accuracy."
- "The false negative rate for referable DR was 0.40 on Zeiss images versus 0.09 on Canon images (equalized odds difference 0.34), despite a modest AUROC gap (0.059 [0.008–0.162])."
- "With 1% of labels (7 patients), AUROC was 0.850 ± 0.015 (mean ± SD over 5 seeds)."

Các số trong câu mẫu đầu tiên chỉ là ví dụ định dạng, giống yêu cầu đề bài. **Không** chép vào paper.

**Câu cho phần Methods (thống kê)**

- "Data were split at the patient level using StratifiedGroupKFold (scikit-learn 1.10); no patient appeared in more than one split."
- "AUROCs of paired models were compared with DeLong's test (fast implementation of Sun and Xu), and p-values were adjusted with the Holm procedure across the pre-registered family of comparisons."
- "Calibration was assessed with ECE using 15 equal-width bins (top-label) and, as sensitivity analysis, equal-mass bins and classwise ECE."

**Checklist trước khi nộp**

- [ ] Mọi CI ghi rõ phương pháp, đơn vị bốc lại và số lần lặp.
- [ ] Ngưỡng vận hành chọn trên validation, ghi giá trị ngưỡng.
- [ ] Có tập hợp (family) so sánh cho Holm, khai báo trong PREREG.
- [ ] ECE có đủ loại (top-label/classwise), số bin, equal-width/mass.
- [ ] Subgroup có n và số ca dương. Gap có CI.
- [ ] Số trong bảng truy được về file trong `results/` (quy tắc 7).

---

## 10. Nguồn và kiểm chứng

Ngày tra: **23/12/2026**. "Đã mở" nghĩa là đã mở trang hoặc bản ghi Crossref (`api.crossref.org/works/<DOI>`) và đối chiếu thông tin.

| # | Tài liệu | Dùng cho | Link | Trạng thái |
|---|---|---|---|---|
| 1 | DeLong E.R., DeLong D.M., Clarke-Pearson D.L., "Comparing the Areas under Two or More Correlated Receiver Operating Characteristic Curves: A Nonparametric Approach," *Biometrics* 44(3):837–845, 1988 | DeLong test | <https://doi.org/10.2307/2531595> | Đã mở Crossref (vol, issue, trang đầu 837). Trang cuối 845 là theo trích dẫn thông dụng |
| 2 | Sun X., Xu W., "Fast Implementation of DeLong's Algorithm for Comparing the Areas Under Correlated Receiver Operating Characteristic Curves," *IEEE Signal Processing Letters* 21(11):1389–1393, 2014 | Fast DeLong | <https://doi.org/10.1109/LSP.2014.2337313> | Đã mở Crossref |
| 3 | Guo C., Pleiss G., Sun Y., Weinberger K.Q., "On Calibration of Modern Neural Networks," ICML 2017, PMLR 70:1321–1330 | ECE, MCE, temperature scaling | <https://proceedings.mlr.press/v70/guo17a.html>, <https://arxiv.org/abs/1706.04599> | Đã mở trang PMLR và PDF arXiv. Xác nhận: M = 15 bin; "T is optimized with respect to NLL on the validation set"; TS "does not affect the model's accuracy" |
| 4 | Demšar J., "Statistical Comparisons of Classifiers over Multiple Data Sets," *JMLR* 7:1–30, 2006 | Wilcoxon, Friedman, Nemenyi, CD | <https://jmlr.org/papers/v7/demsar06a.html> | Đã mở trang và PDF. Xác nhận Bảng 5(a): q0.05 = 1.960, 2.343, 2.569, 2.728, 2.850 (k = 2..6) |
| 5 | Holm S., "A Simple Sequentially Rejective Multiple Test Procedure," *Scandinavian Journal of Statistics* 6(2):65–70, 1979 | Holm | <https://www.jstor.org/stable/4615733> | Trang JSTOR chặn truy cập tự động, Crossref không có bản ghi. Vol 6(2):65–70, 1979, JSTOR 4615733 khớp nhiều bản ghi thư mục (bibbase, Wikipedia "Holm–Bonferroni method"), kiểm 23/12/2026 |
| 6 | Efron B., "Bootstrap Methods: Another Look at the Jackknife," *Annals of Statistics* 7(1):1–26, 1979 | Bootstrap | <https://doi.org/10.1214/aos/1176344552> | Đã mở Crossref |
| 7 | Efron B., Tibshirani R.J., *An Introduction to the Bootstrap*, Chapman & Hall, 1993 | Percentile CI | <https://doi.org/10.1201/9780429246593> | Đã mở Crossref: DOI đúng, tác giả Efron, Tibshirani, NXB Chapman and Hall/CRC; Crossref ghi ngày 15/05/1994 (bản ghi CRC). Bản in gốc của Chapman & Hall mang năm 1993, nên trích "1993" là chuẩn; nếu dùng DOI này có thể ghi 1994 |
| 8 | Nixon J., Dusenberry M.W., Zhang L., Jerfel G., Tran D., "Measuring Calibration in Deep Learning," CVPR Workshops 2019 | ECE equal-mass (ACE), classwise (SCE), top-label | <https://arxiv.org/abs/1904.01685> | Đã mở arXiv và ar5iv. Xác nhận định nghĩa SCE và ACE. Venue **đã xác nhận** qua trang CVF Open Access (workshop Uncertainty and Robustness in Deep Visual Learning, CVPRW 2019), bibtex CVF ghi đúng 5 tác giả như trên. Số trang 38–41 không có trong bibtex CVF (chưa xác nhận) |
| 9 | Maier-Hein L. et al., "Metrics reloaded: recommendations for image analysis validation," *Nature Methods* 21(2):195–212, 2024 | Chọn metric | <https://doi.org/10.1038/s41592-023-02151-z> | Đã mở Crossref |
| 10 | Seyyed-Kalantari L. et al., "Underdiagnosis bias of artificial intelligence algorithms applied to chest radiographs in under-served patient populations," *Nature Medicine* 27(12):2176–2182, 2021 | Underdiagnosis rate | <https://doi.org/10.1038/s41591-021-01595-0> | Đã mở Crossref |
| 11 | Hardt M., Price E., Srebro N., "Equality of Opportunity in Supervised Learning," NeurIPS 2016 | Equalized odds | <https://arxiv.org/abs/1610.02413> | Đã mở arXiv |
| 12 | Kumar A., Liang P., Ma T., "Verified Uncertainty Calibration," NeurIPS 2019 | Ước lượng ECE bị lệch, đọc thêm | <https://arxiv.org/abs/1909.10155> | Đã mở arXiv. Phần nói về top-label/classwise chưa đọc full text (chưa xác nhận) |
| 13 | Wilkinson C.P. et al., "Proposed international clinical diabetic retinopathy and diabetic macular edema disease severity scales," *Ophthalmology* 110(9):1677–1682, 2003 | Thang ICDR | <https://doi.org/10.1016/S0161-6420(03)00475-5> | Đã mở Crossref. Nội dung chưa đọc |
| 14 | Gulshan V. et al., "Development and Validation of a Deep Learning Algorithm for Detection of Diabetic Retinopathy in Retinal Fundus Photographs," *JAMA* 316(22):2402–2410, 2016 | Định nghĩa referable DR | <https://doi.org/10.1001/jama.2016.17216> | Đã mở full text. Câu định nghĩa trích nguyên văn ở mục 2 |
| 15 | Robin X. et al., "pROC: an open-source package for R and S+ to analyze and compare ROC curves," *BMC Bioinformatics* 12:77, 2011; gói pROC 1.18.5 trên CRAN | Đối chiếu DeLong | <https://doi.org/10.1186/1471-2105-12-77>, <https://cran.r-project.org/src/contrib/Archive/pROC/pROC_1.18.5.tar.gz> | Đã tải gói nguồn, đọc `tests/testthat/test-roc.test.R`, `test-cov.R`, `test-ci.auc.R` và dữ liệu `aSAH` |
| 16 | "Comparing AUCs of Machine Learning Models with DeLong's Test," Glass Box Medicine, 04/02/2020 | Ví dụ số đối chiếu | <https://glassboxmedicine.com/2020/02/04/comparing-aucs-of-machine-learning-models-with-delongs-test/> | Đã mở (nguồn blog, chỉ dùng phụ) |
| 17 | Tài liệu API scikit-learn 1.10: `GroupKFold`, `StratifiedGroupKFold`, `GroupShuffleSplit`, `cohen_kappa_score` | Split, QWK | <https://scikit-learn.org/stable/api/sklearn.model_selection.html> | Đã mở. `GroupKFold` có `shuffle` từ 1.6. Phiên bản `StratifiedGroupKFold` ra đời chưa xác nhận |
| 18 | Tài liệu API fairlearn: `MetricFrame`, `equalized_odds_difference`, `false_negative_rate`, `true_positive_rate` | Fairness | <https://fairlearn.org/main/api_reference/> | Đã mở. Code chạy với fairlearn 0.16.0. Phiên bản thêm tham số `agg` chưa xác nhận |

**Những điểm chưa xác nhận hoặc cần cẩn thận**

- Nixon 2019 có hai danh sách tác giả. Bản CVPRW 2019 (theo bibtex CVF) là Nixon, Dusenberry, Zhang, Jerfel, Tran. Bản arXiv v2 dài hơn (Nixon, Dusenberry, Jerfel, Nguyen, Liu, Zhang, Tran). Khi trích CVPRW thì dùng danh sách 5 tác giả.
- Holm 1979: chưa mở được trang JSTOR, chỉ khớp qua bản ghi thư mục thứ cấp. Efron & Tibshirani: đã khớp Crossref (xem bảng).
- Gợi ý "chạy DeLong ở mức bệnh nhân khi có 2 mắt" là suy luận từ giả định độc lập của DeLong 1988. Đây không phải trích dẫn từ một hướng dẫn cụ thể.
