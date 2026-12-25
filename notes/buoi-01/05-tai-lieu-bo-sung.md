# 5. Tài liệu bổ sung buổi 1: tổng hợp và thứ tự đọc

## 5.1. Cách kiểm chứng

- Mọi DOI dưới đây đã tra qua Crossref API ngày **25/12/2026**: tên bài, tác giả đầu, tạp chí, năm, tập và trang khớp metadata.
- URL trang web (FDA, DICOM, TCIA, PhysioNet, ...) đã mở được ngày 25/12/2026, trừ trang IMDRF (lỗi kết nối khi kiểm).
- Số liệu trích trong note (số thiết bị FDA, kết quả MASAI, AUROC của mô hình sepsis) lấy từ tóm tắt bài hoặc trang chính thức. **Trước khi đưa vào paper, hãy đọc bản gốc** và lấy BibTeX từ link DOI.
- Tài liệu đã có trong [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md) được đánh dấu "(đã có)" và không liệt kê lại link ở bảng 5.3.

## 5.2. Thứ tự đọc gợi ý

**Mức 1: bắt buộc trước buổi 2 (khoảng 3 giờ).**

1. Rajpurkar et al. 2022 (đã có). Bức tranh chung.
2. Kelly et al. 2019 (đã có). Rào cản triển khai.
3. Varoquaux & Cheplygina 2022 (đã có). Lỗi phương pháp luận; đọc kỹ vì liên quan đồ án.

**Mức 2: nên đọc trong tuần 1–2 (chọn theo hướng đề tài).**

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

## 5.5. Gợi ý bổ sung vào `docs/05-tai-lieu-tham-khao.md`

Nếu nhóm thấy hữu ích, có thể chuyển các bài sau vào `docs/05` vì sẽ được trích trong paper: Beede 2020, Oakden-Rayner 2020, Finlayson 2021, Gichoya 2022, Reinke 2024, DECIDE-AI 2022.
