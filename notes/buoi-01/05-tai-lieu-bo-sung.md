# 5. Tài liệu bổ sung buổi 1: tổng hợp và thứ tự đọc

## 5.1. Cách kiểm chứng

- Mọi DOI dưới đây đã tra qua Crossref API ngày **25/12/2026**: tên bài, tác giả đầu, tạp chí, năm, tập và trang khớp metadata.
- URL trang web (FDA, DICOM, TCIA, PhysioNet, ...) đã mở được ngày 25/12/2026, trừ trang IMDRF (lỗi kết nối khi kiểm).
- Số liệu trích trong note (số thiết bị FDA, kết quả MASAI, AUROC của mô hình sepsis) lấy từ tóm tắt bài hoặc trang chính thức. **Trước khi đưa vào paper, hãy đọc bản gốc** và lấy BibTeX từ link DOI.
- Tài liệu đã có sẵn trong [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục A–I, được đánh dấu "(đã có)" và không liệt kê lại link ở bảng 5.3.

## 5.2. Thứ tự đọc gợi ý

**Mức 1: bắt buộc trước buổi 2 (khoảng 3 giờ).**

1. Rajpurkar et al. 2022 (đã có). Bức tranh chung.
2. Kelly et al. 2019 (đã có). Rào cản triển khai.
3. Varoquaux & Cheplygina 2022 (đã có). Lỗi phương pháp luận; đọc kỹ vì liên quan đồ án.

**Mức 1b: để nắm khung tổng quát.** Rajkomar, Dean & Kohane 2019 (note 6, 5W1H). Để ôn supervised/unsupervised cho buổi 1–3: *Understanding Deep Learning* chương 2 và 14 (note 7).

**Mức 2: nên đọc trước buổi 3 (chọn theo hướng đề tài).**

| Nếu nhóm chọn | Đọc thêm |
|---|---|
| D1 (fundus, foundation model) | Gulshan 2016 (đã có), Abràmoff 2018, Beede 2020, RETFound (đã có) |
| D4 (calibration, fairness) | Oakden-Rayner 2020, Seyyed-Kalantari 2021 (đã có), Gichoya 2022, Chen 2023 |
| Hướng CXR | Zech 2018 (đã có), DeGrave 2021, Johnson 2019 (MIMIC-CXR) |
| Hướng phân đoạn | Maier-Hein 2024 và Reinke 2024 (Metrics Reloaded) |

**Mức 3: tham khảo khi viết paper.** Wu 2021 và Muehlematter 2021 (bằng chứng khi cấp phép), Nagendran 2020 và Han 2024 (chất lượng bằng chứng), MASAI 2023/2026 (ví dụ RCT), DECIDE-AI, SPIRIT-AI, CONSORT-AI.

## 5.3. Bảng tổng hợp tài liệu mới (không trùng `docs/05`)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Tổng quan | Topol, *Nat. Med.* 25:44–56 (2019) | 1 | <https://doi.org/10.1038/s41591-018-0300-7> |
| Tổng quan | Esteva et al., *Nat. Med.* 25:24–29 (2019) | 1 | <https://doi.org/10.1038/s41591-018-0316-z> |
| Tổng quan | Litjens et al., *Med. Image Anal.* 42:60–88 (2017) | 1, 3 | <https://doi.org/10.1016/j.media.2017.07.005> |
| Tổng quan | Rajpurkar & Lungren, *NEJM* 388:1981–1990 (2023) | 1 | <https://doi.org/10.1056/NEJMra2301725> |
| Tổng quan | Moor et al., *Nature* 616:259–265 (2023) | 1 | <https://doi.org/10.1038/s41586-023-05881-4> |
| Tổng quan | Thirunavukarasu et al., *Nat. Med.* 29:1930–1940 (2023) | 1 | <https://doi.org/10.1038/s41591-023-02448-8> |
| Mốc lâm sàng | Abràmoff et al., *npj Digit. Med.* 1:39 (2018) | 1 | <https://doi.org/10.1038/s41746-018-0040-6> |
| Mốc lâm sàng | McKinney et al., *Nature* 577:89–94 (2020) | 1 | <https://doi.org/10.1038/s41586-019-1799-6> |
| Mốc lâm sàng | Lång et al., *Lancet Oncol.* 24:936–944 (2023) | 1 | <https://doi.org/10.1016/S1470-2045(23)00298-X> |
| Mốc lâm sàng | Gommers et al., *Lancet* 407:505–514 (2026) | 1 | <https://doi.org/10.1016/S0140-6736(25)02464-X> |
| Quy định | Wu et al., *Nat. Med.* 27:582–584 (2021) | 1 | <https://doi.org/10.1038/s41591-021-01312-x> |
| Quy định | Muehlematter et al., *Lancet Digit. Health* 3:e195–e203 (2021) | 1 | <https://doi.org/10.1016/S2589-7500(20)30292-2> |
| Dữ liệu | Willemink et al., *Radiology* 295:4–15 (2020) | 2 | <https://doi.org/10.1148/radiol.2020192224> |
| Dữ liệu | Lundervold & Lundervold, *Z. Med. Phys.* 29:102–127 (2019) | 2 | <https://doi.org/10.1016/j.zemedi.2018.11.002> |
| Dữ liệu | Johnson et al., *Sci. Data* 6:317 (2019) | 2 | <https://doi.org/10.1038/s41597-019-0322-0> |
| Dữ liệu | Clark et al., *J. Digit. Imaging* 26:1045–1057 (2013) | 2 | <https://doi.org/10.1007/s10278-013-9622-7> |
| Metric | Reinke et al., *Nat. Methods* 21:182–194 (2024) | 3 | <https://doi.org/10.1038/s41592-023-02150-0> |
| Domain shift | Wong et al., *JAMA Intern. Med.* 181:1065 (2021) | 4 | <https://doi.org/10.1001/jamainternmed.2021.2626> |
| Domain shift | Finlayson et al., *NEJM* 385:283–286 (2021) | 4 | <https://doi.org/10.1056/NEJMc2104626> |
| Domain shift | Pianykh et al., *Radiology* 297:6–14 (2020) | 4 | <https://doi.org/10.1148/radiol.2020200038> |
| Shortcut | Geirhos et al., *Nat. Mach. Intell.* 2:665–673 (2020) | 4 | <https://doi.org/10.1038/s42256-020-00257-z> |
| Shortcut | DeGrave et al., *Nat. Mach. Intell.* 3:610–619 (2021) | 4 | <https://doi.org/10.1038/s42256-021-00338-7> |
| Shortcut | Winkler et al., *JAMA Dermatol.* 155:1135 (2019) | 4 | <https://doi.org/10.1001/jamadermatol.2019.1735> |
| Stratification | Oakden-Rayner et al., ACM CHIL 2020, tr. 151–159 | 4 | <https://doi.org/10.1145/3368555.3384468> |
| Bias | Obermeyer et al., *Science* 366:447–453 (2019) | 4 | <https://doi.org/10.1126/science.aax2342> |
| Bias | Larrazabal et al., *PNAS* 117:12592–12594 (2020) | 4 | <https://doi.org/10.1073/pnas.1919012117> |
| Bias | Gichoya et al., *Lancet Digit. Health* 4:e406–e414 (2022) | 4 | <https://doi.org/10.1016/S2589-7500(22)00063-2> |
| Bias | Chen et al., *Nat. Biomed. Eng.* 7:719–742 (2023) | 4 | <https://doi.org/10.1038/s41551-023-01056-8> |
| Bằng chứng | Liu et al., *Lancet Digit. Health* 1:e271–e297 (2019) | 4 | <https://doi.org/10.1016/S2589-7500(19)30123-2> |
| Bằng chứng | Nagendran et al., *BMJ* 368:m689 (2020) | 4 | <https://doi.org/10.1136/bmj.m689> |
| Bằng chứng | Han et al., *Lancet Digit. Health* 6:e367–e373 (2024) | 4 | <https://doi.org/10.1016/S2589-7500(24)00047-5> |
| Triển khai | Beede et al., CHI 2020, tr. 1–12 | 4 | <https://doi.org/10.1145/3313831.3376718> |
| Báo cáo | Vasey et al., DECIDE-AI, *Nat. Med.* 28:924–933 (2022) | 4 | <https://doi.org/10.1038/s41591-022-01772-9> |
| Báo cáo | Cruz Rivera et al., SPIRIT-AI, *Nat. Med.* 26:1351–1363 (2020) | 4 | <https://doi.org/10.1038/s41591-020-1037-7> |
| Báo cáo | Liu et al., CONSORT-AI, *Nat. Med.* 26:1364–1374 (2020) | 4 | <https://doi.org/10.1038/s41591-020-1034-x> |

### Bổ sung cho note 6 (5W1H) và note 7 (supervised, unsupervised)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Tổng quan | Rajkomar, Dean & Kohane, *NEJM* 380:1347–1358 (2019) | 6 | <https://doi.org/10.1056/NEJMra1814259> |
| Tổng quan | Beam & Kohane, *JAMA* 319:1317 (2018) | 6 | <https://doi.org/10.1001/jama.2017.18391> |
| Tổng quan | Obermeyer & Emanuel, *NEJM* 375:1216–1219 (2016) | 6 | <https://doi.org/10.1056/NEJMp1606181> |
| Tổng quan | Deo, *Circulation* 132:1920–1930 (2015) | 6, 7 | <https://doi.org/10.1161/CIRCULATIONAHA.115.001593> |
| Lịch sử | Shortliffe & Buchanan, *Math. Biosci.* 23:351–379 (1975) (MYCIN) | 6 | <https://doi.org/10.1016/0025-5564(75)90047-4> |
| Lịch sử | Fenton et al., *NEJM* 356:1399–1409 (2007) (CAD) | 6 | <https://doi.org/10.1056/NEJMoa066099> |
| Lịch sử | Lehman et al., *JAMA Intern. Med.* 175:1828 (2015) (CAD) | 6 | <https://doi.org/10.1001/jamainternmed.2015.5231> |
| Lịch sử | Krizhevsky et al., NeurIPS 2012 (AlexNet) | 6 | <https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html> |
| Quy trình | Chen, Liu & Peng, *Nat. Mater.* 18:410–414 (2019) | 6 | <https://doi.org/10.1038/s41563-019-0345-0> |
| Đọc paper | Liu et al., *JAMA* 322:1806 (2019) | 6 | <https://doi.org/10.1001/jama.2019.16489> |
| Đọc paper | Keshav, *ACM SIGCOMM CCR* 37(3):83–84 (2007) | 0 | <https://doi.org/10.1145/1273445.1273458> |
| Unsupervised | Ahlqvist et al., *Lancet Diabetes Endocrinol.* 6:361–369 (2018) | 7 | <https://doi.org/10.1016/S2213-8587(18)30051-2> |
| Unsupervised | Seymour et al., *JAMA* 321:2003 (2019) | 7 | <https://doi.org/10.1001/jama.2019.5791> |
| Unsupervised | Schlegl et al., IPMI 2017, LNCS, tr. 146–157 (AnoGAN) | 7 | <https://doi.org/10.1007/978-3-319-59050-9_12> |
| Unsupervised | Miotto et al., *Sci. Rep.* 6:26094 (2016) (Deep Patient) | 7 | <https://doi.org/10.1038/srep26094> |
| Self-supervised | Krishnan, Rajpurkar & Topol, *Nat. Biomed. Eng.* 6:1346–1352 (2022) | 7 | <https://doi.org/10.1038/s41551-022-00914-1> |

### Bổ sung cho note 8 (FDA)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Quy định | Muehlematter et al., *Lancet Digit. Health* 5(9):e618–e626 (2023) (mạng predicate 510(k)) | 8 | <https://doi.org/10.1016/S2589-7500(23)00126-7> |
| Quy định | Chouffani El Fassi et al., *Nat. Med.* 30(10):2718–2720 (2024) | 8 | <https://doi.org/10.1038/s41591-024-03203-3> |
| Quy định | Lee et al., *JAMA Health Forum* 6(8):e253172 (2025) (thu hồi thiết bị AI) | 8 | <https://doi.org/10.1001/jamahealthforum.2025.3172> |

### Bổ sung cho note 9 (VinDr)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Dataset | Nguyen H.Q. et al., VinDr-CXR, *Sci. Data* 9:429 (2022) | 9 | <https://doi.org/10.1038/s41597-022-01498-w> |
| Dataset | Nguyen H.T. et al., VinDr-Mammo, *Sci. Data* 10:277 (2023) | 9 | <https://doi.org/10.1038/s41597-023-02100-7> |
| Dataset | Nguyen H.T. et al., VinDr-SpineXR, MICCAI 2021 | 9 | <https://doi.org/10.1007/978-3-030-87240-3_28> |
| Dataset | Nguyen N.H. et al., VinDr-PCXR, medRxiv (2022) | 9 | <https://doi.org/10.1101/2022.03.04.22271937> |

### Bổ sung cho note 20 (CLAIM 2024)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| CLAIM | Mongan et al., CLAIM 2020, *Radiol. AI* 2(2):e200029 | 20 | <https://doi.org/10.1148/ryai.2020200029> |
| CLAIM | Tejani et al., CLAIM 2024, *Radiol. AI* 6(4):e240300 | 20 | <https://doi.org/10.1148/ryai.240300> |
| Độ chính xác chẩn đoán | Sounderajah et al., STARD-AI, *Nat. Med.* 31:3283–3289 (2025) | 20 | <https://doi.org/10.1038/s41591-025-03953-8> |
| Mô hình lâm sàng | Norgeot et al., MI-CLAIM, *Nat. Med.* 26:1320–1324 (2020) | 20 | <https://doi.org/10.1038/s41591-020-1041-y> |
| Radiomics | Kocak et al., CLEAR (2023); METRICS (2024), *Insights Imaging* | 20 | Note 20, mục 20.8 |

### Bổ sung cho note 19 (shortcut learning)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Ví dụ | Badgeley et al., *npj Digit. Med.* 2:31 (2019) | 19 | <https://doi.org/10.1038/s41746-019-0105-1> |
| Ví dụ | Nauta et al., *Diagnostics* 12:40 (2021) | 19 | <https://doi.org/10.3390/diagnostics12010040> |
| Ví dụ | Jabbour et al., MLHC 2020, PMLR 126 | 19 | <https://proceedings.mlr.press/v126/jabbour20a.html> |
| Tổng quan | Banerjee et al., *J. Am. Coll. Radiol.* 20:842–851 (2023) | 19 | <https://doi.org/10.1016/j.jacr.2023.06.025> |
| Phát hiện | Brown et al., *Nat. Commun.* 14:4314 (2023) (shortcut testing) | 19 | <https://doi.org/10.1038/s41467-023-39902-7> |
| Giảm | Sagawa et al., Group DRO, arXiv 1911.08731 | 19 | <https://arxiv.org/abs/1911.08731> |
| Giảm | Arjovsky et al., IRM, arXiv 1907.02893 | 19 | <https://arxiv.org/abs/1907.02893> |

### Bổ sung cho note 4 (12 nhóm thách thức, cập nhật 25/12/2026)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Nhãn | Karimi et al., *MedIA* 65:101759 (2020) (nhãn nhiễu) | 4 | <https://doi.org/10.1016/j.media.2020.101759> |
| Nhãn | Rädsch et al., *Nat. Mach. Intell.* 5:273–283 (2023) | 4 | <https://doi.org/10.1038/s42256-023-00625-5> |
| Nhãn | Northcutt et al., arXiv 2103.14749 (lỗi nhãn ở tập test) | 4 | <https://arxiv.org/abs/2103.14749> |
| Khái quát hóa | Castro et al., *Nat. Commun.* 11:3673 (2020) | 4 | <https://doi.org/10.1038/s41467-020-17478-w> |
| Khái quát hóa | Koh et al., WILDS, arXiv 2012.07421 | 4 | <https://arxiv.org/abs/2012.07421> |
| Shortcut | Ong Ly et al., *npj Digit. Med.* 7:124 (2024) | 4 | <https://doi.org/10.1038/s41746-024-01118-4> |
| Fairness | Hardt et al., arXiv 1610.02413; Kleinberg et al., arXiv 1609.05807; Chouldechova, arXiv 1610.07524 | 4 | Note 4, mục 4.14 |
| Fairness | Glocker et al., *eBioMedicine* 89:104467 (2023); Zong et al., MEDFAIR, arXiv 2210.01725 | 4 | Note 4, mục 4.14 |
| Quyền riêng tư | Schwarz et al., *NEJM* 381:1684–1686 (2019) | 4 | <https://doi.org/10.1056/NEJMc1908881> |
| Quyền riêng tư | Rieke et al., *npj Digit. Med.* 3:119 (2020) (federated learning) | 4 | <https://doi.org/10.1038/s41746-020-00323-1> |
| Đạo đức | Char et al., *NEJM* 378:981–983 (2018) | 4 | <https://doi.org/10.1056/NEJMp1714229> |
| Giải thích | Ghassemi et al., *Lancet Digit. Health* 3:e745–e750 (2021) | 4 | <https://doi.org/10.1016/S2589-7500(21)00208-9> |
| Người–máy | Dratsch et al., *Radiology* 307:e222176 (2023) | 4 | <https://doi.org/10.1148/radiol.222176> |
| Giám sát | Feng et al., *npj Digit. Med.* 5:66 (2022) | 4 | <https://doi.org/10.1038/s41746-022-00611-y> |
| An toàn | Finlayson et al., *Science* 363:1287–1289 (2019) | 4 | <https://doi.org/10.1126/science.aaw4399> |

### Bổ sung cho note 18 (sensitivity, specificity, Dice/IoU)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Chẩn đoán | Altman & Bland, *BMJ* 308:1552 (1994) (sensitivity, specificity) | 18 | <https://doi.org/10.1136/bmj.308.6943.1552> |
| Chẩn đoán | Altman & Bland, *BMJ* 309:102 (1994) (predictive values) | 18 | <https://doi.org/10.1136/bmj.309.6947.102> |
| Chẩn đoán | Deeks & Altman, *BMJ* 329:168–169 (2004) (likelihood ratio) | 18 | <https://doi.org/10.1136/bmj.329.7458.168> |
| Chẩn đoán | Ransohoff & Feinstein, *NEJM* 299:926–930 (1978) (spectrum bias) | 18 | <https://doi.org/10.1056/NEJM197810262991705> |
| Báo cáo | Bossuyt et al., STARD 2015, *BMJ* 351:h5527 | 18 | <https://doi.org/10.1136/bmj.h5527> |
| Phân đoạn | Taha & Hanbury, *BMC Med. Imaging* 15:29 (2015) | 18 | <https://doi.org/10.1186/s12880-015-0068-x> |
| Phân đoạn | Dice 1945; Jaccard 1912 (bài gốc) | 18 | Note 18, mục 18.9 |

### Bổ sung cho note 17 (training và inference)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Training | Goyal et al., arXiv 1706.02677 (warmup, batch lớn) | 17 | <https://arxiv.org/abs/1706.02677> |
| Training | Ioffe & Szegedy, BatchNorm, arXiv 1502.03167 | 17 | <https://arxiv.org/abs/1502.03167> |
| Training | Srivastava et al., Dropout, *JMLR* 15 (2014) | 17 | <https://jmlr.org/papers/v15/srivastava14a.html> |
| Chọn mô hình | Varma & Simon, *BMC Bioinformatics* 7:91 (2006) (nested CV) | 17 | <https://doi.org/10.1186/1471-2105-7-91> |
| Chọn mô hình | Cawley & Talbot, *JMLR* 11 (2010) | 17 | <https://jmlr.org/papers/v11/cawley10a.html> |
| Chọn mô hình | Raschka, arXiv 1811.12808 (2018) | 17 | <https://arxiv.org/abs/1811.12808> |
| Rò rỉ | Kapoor & Narayanan, *Patterns* 4:100804 (2023) | 17 | <https://doi.org/10.1016/j.patter.2023.100804> |
| Tái lập | Pineau et al., arXiv 2003.12206 | 17 | <https://arxiv.org/abs/2003.12206> |
| Inference | Gal & Ghahramani, MC dropout, arXiv 1506.02142 | 17 | <https://arxiv.org/abs/1506.02142> |
| Inference | Lakshminarayanan et al., deep ensemble, arXiv 1612.01474 | 17 | <https://arxiv.org/abs/1612.01474> |
| Triển khai | Rabanser et al., "Failing Loudly," arXiv 1810.11953 | 17 | <https://arxiv.org/abs/1810.11953> |
| Triển khai | Sculley et al., "Hidden Technical Debt in ML Systems," NeurIPS 2015 | 17 | <https://papers.nips.cc/paper_files/paper/2015/hash/86df7dcfd896fcaf2674f757a2463eba-Abstract.html> |

### Bổ sung cho note 16 (bốn loại ca ảnh)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| CXR | Bustos et al., PadChest, *MedIA* 66:101797 (2020) | 16 | <https://doi.org/10.1016/j.media.2020.101797> |
| CXR | Irvin et al., CheXpert, arXiv 1901.07031 (2019) | 16 | <https://arxiv.org/abs/1901.07031> |
| Fundus | Fu et al., EyeQ, MICCAI 2019, arXiv 1907.05345 | 16 | <https://arxiv.org/abs/1907.05345> |
| CT | Armato et al., LIDC-IDRI, *Med. Phys.* 38:915–931 (2011) | 16 | <https://doi.org/10.1118/1.3528204> |
| CT | Setio et al., LUNA16, *MedIA* 42:1–13 (2017) | 16 | <https://doi.org/10.1016/j.media.2017.06.015> |
| CT | Wasserthal et al., TotalSegmentator, *Radiol. AI* 5:e230024 (2023) | 16 | <https://doi.org/10.1148/ryai.230024> |

### Bổ sung cho note 15 (định dạng dữ liệu lâm sàng)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Dataset | Johnson et al., MIMIC-IV, *Sci. Data* 10:1 (2023) | 15 | <https://doi.org/10.1038/s41597-022-01899-x> |
| Dataset | Pollard et al., eICU-CRD, *Sci. Data* 5:180178 (2018) | 15 | <https://doi.org/10.1038/sdata.2018.178> |
| Dataset | Wagner et al., PTB-XL, *Sci. Data* 7:154 (2020) | 15 | <https://doi.org/10.1038/s41597-020-0495-6> |
| Chuẩn | Mandel et al., SMART on FHIR, *JAMIA* 23:899–908 (2016) | 15 | <https://doi.org/10.1093/jamia/ocv189> |
| Chuẩn | Hripcsak et al., OHDSI (2015) | 15 | <https://doi.org/10.3233/978-1-61499-564-7-574> |
| Chất lượng dữ liệu | Agniel et al., *BMJ* 361:k1479 (2018) | 15 | <https://doi.org/10.1136/bmj.k1479> |
| Phi cấu trúc | Kong, *Healthc. Inform. Res.* 25:1 (2019) | 15 | <https://doi.org/10.4258/hir.2019.25.1.1> |
| Phi cấu trúc | Wang et al., *J. Biomed. Inform.* 77:34–49 (2018) (trích xuất thông tin lâm sàng) | 15 | <https://doi.org/10.1016/j.jbi.2017.11.011> |
| Báo cáo theo mẫu | ESR, *Insights Imaging* 9:1–7 (2018) | 15 | <https://doi.org/10.1007/s13244-017-0588-8> |
| Bảng | Grinsztajn et al., NeurIPS 2022 (mô hình cây so với deep learning) | 15 | <https://arxiv.org/abs/2207.08815> |
| Bảng | Hollmann et al., TabPFN, *Nature* 637:319–326 (2025) | 15 | <https://doi.org/10.1038/s41586-024-08328-6> |
| Tín hiệu | Attia et al., AI-ECG, *Lancet* 394:861–867 (2019) | 15 | <https://doi.org/10.1016/S0140-6736(19)31721-0> |
| Omics | Gymrek et al., *Science* 339:321–324 (2013) (riêng tư dữ liệu gen) | 15 | <https://doi.org/10.1126/science.1229566> |
| Âm thanh | Coppock et al., *Nat. Mach. Intell.* 6:229–242 (2024) (COVID từ âm thanh) | 15 | <https://doi.org/10.1038/s42256-023-00773-8> |
| Video | Ouyang et al., EchoNet-Dynamic, *Nature* 580:252–256 (2020) | 15 | <https://doi.org/10.1038/s41586-020-2145-8> |
| Video | Wang et al., *Gut* 68:1813–1819 (2019) (RCT nội soi) | 15 | <https://doi.org/10.1136/gutjnl-2018-317500> |

Các trang chuẩn (FHIR, HL7 v2/CDA, OMOP, openEHR, CDISC, MEDS, EDF+, WFDB) và văn bản Việt Nam (TT 13/2025/TT-BYT, QĐ 130/QĐ-BYT) ở note 15, mục 15.11.

### Bổ sung cho note 13 (ba thế hệ AI y tế) và note 14 (thuật ngữ)

| Chủ đề | Tài liệu | Note | Link |
|---|---|---|---|
| Thế hệ 1 | Frangi et al., MICCAI 1998 (lọc mạch máu) | 13 | <https://doi.org/10.1007/BFb0056195> |
| Thế hệ 1 | Zwanenburg et al., *Radiology* 295:328–338 (2020) (IBSI) | 13 | <https://doi.org/10.1148/radiol.2020191145> |
| Chuyển tiếp | Abràmoff et al., *IOVS* 57:5200 (2016) | 13 | <https://doi.org/10.1167/iovs.16-19964> |
| Thế hệ 2 | Ting et al., *JAMA* 318:2211 (2017) | 13 | <https://doi.org/10.1001/jama.2017.18152> |
| Thế hệ 2 | De Fauw et al., *Nat. Med.* 24:1342–1350 (2018) | 13 | <https://doi.org/10.1038/s41591-018-0107-6> |
| Thế hệ 2 | Poplin et al., *Nat. Biomed. Eng.* 2:158–164 (2018) | 13 | <https://doi.org/10.1038/s41551-018-0195-0> |
| Thế hệ 3 | Singhal et al., Med-PaLM 2, *Nat. Med.* 31:943–950 (2025) | 13 | <https://doi.org/10.1038/s41591-024-03423-7> |
| Thế hệ 3 | Tu et al., Med-PaLM M, *NEJM AI* 1 (2024) | 13 | <https://doi.org/10.1056/AIoa2300138> |
| Thế hệ 3 | Tu et al., AMIE, *Nature* 642:442–450 (2025) | 13 | <https://doi.org/10.1038/s41586-025-08866-7> |
| Thế hệ 3 | Hager et al., *Nat. Med.* 30:2613–2622 (2024) | 13 | <https://doi.org/10.1038/s41591-024-03097-1> |
| Thuật ngữ | Wilkinson et al., *Ophthalmology* 110:1677–1682 (2003) (thang ICDR) | 14 | <https://doi.org/10.1016/S0161-6420(03)00475-5> |
| Thuật ngữ | Hansell et al., *Radiology* 246:697–722 (2008) (Fleischner glossary) | 14 | <https://doi.org/10.1148/radiol.2462070712> |

Các trang hệ thống thuật ngữ (ICD-11, SNOMED CT, LOINC, RadLex, UMLS, MeSH, FHIR) ở note 14, mục J.

### Bổ sung cho note 12 (BERT, CLIP, DALL-E, ConvNeXt)

Khoảng 45 tài liệu (bài báo gốc, biến thể y khoa, kỹ thuật tối ưu, repo) chia theo bốn họ mô hình ở [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md), mục 12.7. ID mô hình trên Hugging Face và license được kiểm qua Hugging Face API ngày 25/12/2026.

### Bổ sung cho note 11 (lịch sử AI)

Khoảng 30 bài báo gốc từ McCulloch & Pitts (1943) đến DeepSeek-R1 (2025), đã kiểm DOI qua Crossref hoặc qua arXiv API, liệt kê theo giai đoạn ở [`11-lich-su-phat-trien-ai.md`](11-lich-su-phat-trien-ai.md), mục 11.6. Sách nên đọc: Russell & Norvig (AIMA), Goodfellow et al. (*Deep Learning*), LeCun, Bengio & Hinton (2015).

Hồ sơ FDA của VinBrain (K221241, K241543) và VinDr-Mammo (K233108) cùng các nguồn báo chí về VinBrain có link ở note 9 (mục 9.6) và note 10 (mục 10.5).

Các trang và văn bản FDA (PCCP, CDS 2026, dự thảo vòng đời 2025, nguyên tắc minh bạch, hồ sơ De Novo) có link ở note 8, mục 8.8.

## 5.4. Trang web và công cụ

| Nguồn | Dùng để | Link |
|---|---|---|
| FDA, danh sách AI-Enabled Medical Devices | Số liệu thiết bị được cấp phép | <https://www.fda.gov/medical-devices/artificial-intelligence-enabled-medical-devices/list-artificial-intelligence-enabled-medical-devices> |
| EUR-Lex, Quy định (EU) 2024/1689 | Văn bản AI Act | <https://eur-lex.europa.eu/eli/reg/2024/1689/oj> |
| IMDRF, SaMD Key Definitions | Định nghĩa SaMD (chưa mở được khi kiểm) | <https://www.imdrf.org/documents/software-medical-device-samd-key-definitions> |
| DICOM Standard | Tra cứu chuẩn | <https://www.dicomstandard.org/current> |
| NIfTI | Đặc tả định dạng | <https://nifti.nimh.nih.gov/> |
| NIBIB, CT | Nguyên lý CT | <https://www.nibib.nih.gov/science-education/science-topics/computed-tomography-ct> |
| TCIA | Kho ảnh ung thư | <https://www.cancerimagingarchive.net/> |
| PhysioNet, MIMIC-CXR | Dữ liệu CXR kèm báo cáo | <https://physionet.org/content/mimic-cxr/> |
| Stanford AIMI | CheXpert và dataset khác | <https://aimi.stanford.edu/shared-datasets> |
| Grand Challenge | Challenge và leaderboard | <https://grand-challenge.org/challenges/> |
| MedMNIST | Dataset nhỏ để thử pipeline | <https://medmnist.com/> |
| Metrics Reloaded | Công cụ gợi ý metric | <https://metrics-reloaded.dkfz.de/> |
| WHO, *Ethics and governance of AI for health* (2021) | 6 nguyên tắc đạo đức | <https://www.who.int/publications/i/item/9789240029200> |
| FDA/Health Canada/MHRA, *Good Machine Learning Practice* (2021) | 10 nguyên tắc phát triển | <https://www.fda.gov/medical-devices/software-medical-device-samd/good-machine-learning-practice-medical-device-development-guiding-principles> |
| *Understanding Deep Learning* (Prince) | Giáo trình, đọc miễn phí | <https://udlbook.github.io/udlbook/> |
| *Dive into Deep Learning* | Giáo trình, đọc miễn phí | <https://d2l.ai/> |
| *An Introduction to Statistical Learning* | Supervised, unsupervised cơ bản | <https://www.statlearning.com/> |
| scikit-learn, Unsupervised learning | Tài liệu và code | <https://scikit-learn.org/stable/unsupervised_learning.html> |
| VinBigData, danh sách dataset VinDr | Dataset Việt Nam | <https://vindr.ai/datasets> |
| Stanford HAI, AI Index Report 2026 | Số liệu AI hằng năm | <https://hai.stanford.edu/ai-index/2026-ai-index-report> |
| CRediT (NISO) | Vai trò trong nhật ký đóng góp | <https://credit.niso.org/> |

## 5.5. Đã chuyển vào `docs/05-tai-lieu-tham-khao.md`

Ngày 25/12/2026, 30 tài liệu quan trọng nhất (gồm 3 bài phản biện về cấp phép của FDA, 2 bài dataset VinDr, 5 bài về ConvNeXt, MedNeXt, ClinicalBERT, CheXzero, dữ liệu tổng hợp, và 4 bài về thang ICDR, De Fauw 2018, Med-PaLM 2, Hager 2024) của buổi 1 đã được thêm vào [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục J. Đây là các bài nhiều khả năng sẽ được trích trong paper.
