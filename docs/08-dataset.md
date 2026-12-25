# Danh mục dataset đã kiểm chứng

**Cách tra.** Tra ngày **23/12/2026** bằng web search và mở trực tiếp trang chính thức, paper mô tả, README GitHub. Không tải dữ liệu y tế nào về máy. Mỗi số liệu đều ghi nguồn. Cái gì không mở được hoặc không tìm thấy trong nguồn gốc thì đánh dấu **(chưa xác nhận)**.

**Giới hạn của lần tra này:**

- Trang Kaggle (competition, data, rules) chỉ tải được tiêu đề. Số liệu EyePACS và APTOS lấy từ nguồn thứ cấp: paper, TensorFlow Datasets, bản mirror. **Điều khoản (rules) Kaggle chưa đọc được.**
- Mọi trang `*.grand-challenge.org` (ODIR, RIADD, ADAM, AIROGS) trả về lỗi 403. Số liệu lấy từ paper mô tả, Zenodo, IEEE DataPort, GitHub.
- nature.com chuyển sang trang đăng nhập, nên đọc bản trên PMC. Supplement của VisionFM trên NEJM AI trả về lỗi 403.
- Nhóm cần mở lại các trang này bằng trình duyệt có đăng nhập trước khi khóa `PREREG.md`.

**Ký hiệu.** ✅ có; ❌ không; ? chưa xác nhận. "PID" là patient ID, cần để split theo bệnh nhân (patient-level split).

---

## 1. Dataset fundus cho D1

### 1.1. Bảng tổng quan

| Dataset | Số ảnh | Số bệnh nhân | Nhãn chính | PID | 2 mắt/BN | Nhân khẩu | Truy cập | License |
|---|---|---|---|---|---|---|---|---|
| EyePACS (Kaggle DR 2015) | 88.702 (35.126 train + 53.576 test) | 44.351 | DR 0–4 | ✅ qua tên file (`<id>_left`) | ✅ | ❌ | Kaggle, chấp nhận rules | ? (rules chưa đọc được) |
| APTOS 2019 | 3.662 train + 1.928 test | ? | DR 0–4 | ❌ (?) | ? | ❌ | Kaggle | ? |
| Messidor-2 | 1.748 | 874 | Bản gốc không có nhãn. Nhãn ICDR 0–4 + DME của Krause et al. (Google) | ✅ theo exam (ghép cặp qua spreadsheet đi kèm, theo trang ADCIS) | ✅ | ❌ (?) | Form ADCIS, link hết hạn sau 7 ngày | Chỉ nghiên cứu và giáo dục, cấm phân phối lại |
| Messidor (gốc) | 1.200 | ? | Grade 0–3 riêng của Messidor (**không phải ICDR**) + nguy cơ phù hoàng điểm 0–2 | ? | ? | ❌ | Form ADCIS | Như Messidor-2 |
| IDRiD | 516 | ? | DR ICDR 0–4, DME 0–2, mask tổn thương, tọa độ OD/fovea | ❌ (?) | ? | ❌ | IEEE DataPort, cần tài khoản miễn phí | CC BY 4.0 |
| BRSET | 16.266 | 8.524 | DR ICDR 0–4 và SDRG, 13 bệnh đa nhãn (có AMD, phù hoàng điểm), chất lượng ảnh | ✅ `patient_id` | ✅ `exam_eye` | Tuổi (thiếu 33,5%), giới, máy chụp, bệnh kèm. **Không có chủng tộc** | PhysioNet **credentialed** (CITI + DUA) | PhysioNet Credentialed Health Data License 1.5.0 |
| mBRSET | 5.164 | 1.291 | DR `final_icdr` 0–4, phù hoàng điểm | ✅ cột `patient` (PhysioNet) | ✅ có `laterality` | Tuổi, giới, học vấn, bảo hiểm, bệnh kèm. Không có chủng tộc | PhysioNet **credentialed** | PhysioNet Credentialed Health Data License 1.5.0 |
| ODIR-5K | 10.000 | 5.000 | 8 lớp đa nhãn theo bệnh nhân (N, D, G, C, A, H, M, O). **Không có độ DR** | ✅ | ✅ | Tuổi, giới | Mở (Google Drive, Baidu, Academic Torrents) | **Không ghi license** |
| RFMiD | 3.200 | ? | 46 tình trạng, đa nhãn | ? | ? | ❌ | IEEE DataPort, cần tài khoản | CC BY 4.0 |
| RFMiD 2.0 | 860 | ? | Đa nhãn, 51 bệnh (mô tả Zenodo; các nguồn khác ghi 49–51) | ? | ? | ❌ | Zenodo mở | CC BY 4.0 |
| ADAM (iChallenge-AMD) | 1.200 | ? | AMD/không AMD (267/933), mask OD và tổn thương, tọa độ fovea | ? | ? | Chỉ số tổng hợp (47% nữ, tuổi TB 53,19) | Đăng ký trên trang challenge và chờ duyệt | ? (DataPort ghi CC BY 4.0 nhưng không chứa file) |
| DDR (OIA-DDR) | 13.673 | 9.598 | DR 0–4 + ungradable; 757 ảnh có mask tổn thương | ? | ? | ? | Mở (Google Drive, Baidu) | CC BY-NC-SA 4.0 |
| FGADR | 2.842 (Seg-set 1.842 + Grade-set 1.000) | Mỗi BN giữ 1 ảnh | DR 0–4, mask 6 loại tổn thương | Ngầm định 1 ảnh/BN | ❌ | ❌ | Ký Research Use Agreement và gửi email. **Grade-set chưa phát hành** | Thỏa thuận riêng, phi thương mại, cấm phân phối lại |
| AIROGS | 112.732 (101.442 train + 11.290 test) | 60.071 | Glaucoma RG/NRG (nhị phân) | Có nhưng **chưa công bố** | ? | Chỉ tuổi TB tổng hợp | Zenodo mở (54,9 GB) | CC BY-NC-ND 4.0 |
| PAPILA | 488 | 244 | Glaucoma: lành/nghi ngờ/glaucoma; đường viền đĩa và lõm thị | ✅ | ✅ | Tuổi, giới, khúc xạ, IOP, độ dày giác mạc, chiều dài trục... | figshare mở | **Không ghi license cho dữ liệu** (figshare API: `license` = null). CC BY 4.0 là license của bài báo |

### 1.2. Chi tiết từng dataset

#### EyePACS (Kaggle Diabetic Retinopathy Detection 2015)

- **Link:** <https://www.kaggle.com/c/diabetic-retinopathy-detection>. Trang chỉ tải được tiêu đề. Bản mô tả gốc của Kaggle được chép lại trên Academic Torrents: <https://academictorrents.com/details/08c244595c6cc4ec403b21023cf99c2b085cbc72>.
- **Paper:** không có descriptor chính thức. TensorFlow Datasets trích là "Kaggle and EyePacs, 2015". Mô tả thứ cấp hay được dẫn: Quellec et al., arXiv:1610.07086.
- **Quy mô** (theo arXiv:1610.07086):
  - 88.702 ảnh: 35.126 train và 53.576 test;
  - 44.351 bệnh nhân: 17.563 ở train và 26.788 ở test;
  - mỗi mắt một ảnh.
- **TensorFlow Datasets** chia lại thành train 35.126, validation 10.906, test 42.670. Có vẻ là tách tập test Kaggle thành public và private (chưa xác nhận).
- **Nhãn:**
  - DR 0–4 (No DR, Mild, Moderate, Severe, Proliferative), một bác sĩ chấm. arXiv:1610.07086 nói thang chấm theo ETDRS.
  - Không có nhãn DME hay AMD.
  - **Nhãn nhiễu:** Voets et al. (arXiv:1803.04337) chỉ chấm **khả năng chấm được** (gradability, không chấm lại độ DR; người chấm không phải bác sĩ nhãn khoa) và thấy 19,9% ảnh ungradable.
- **Ảnh:** từ 433×289 đến 5184×3456 px, nhiều loại máy fundus khác nhau. Một số ảnh bị lật ngược.
- **Site:** nhiều cơ sở chăm sóc ban đầu ở California và nơi khác (Mỹ).
- **PID:** tên file có dạng `<subject_id>_left/right`, nên nhóm được 2 mắt theo bệnh nhân. Không có cột PID riêng (chưa xác nhận).
- **Nhân khẩu:** không có.
- **Truy cập:** tài khoản Kaggle và chấp nhận rules của cuộc thi.
- **License:** (chưa xác nhận). Chưa đọc được trang rules. Việc dùng ngoài cuộc thi cho paper học thuật cần một thành viên đăng nhập Kaggle kiểm tra.
- **Split:** train có nhãn. Nhãn test đang lưu hành ở nhiều nơi, nhưng tính chính thức thì (chưa xác nhận).

#### APTOS 2019 Blindness Detection

- **Link:** <https://www.kaggle.com/competitions/aptos2019-blindness-detection>. Trang chỉ tải được tiêu đề; API trả lỗi 401.
- **Paper:** không có descriptor (chưa xác nhận).
- **Quy mô:** 3.662 ảnh train và 1.928 ảnh test. Nhãn test chưa bao giờ công bố. Nguồn: các paper thứ cấp.
- **Phân bố lớp ở train:** 1805 / 370 / 999 / 193 / 295 cho độ 0–4 (nguồn thứ cấp, chưa đối chiếu với Kaggle).
- **Nhãn:** DR 0–4, một bác sĩ chấm. Có báo cáo về nhãn không nhất quán và ảnh trùng.
- **Ảnh và site:**
  - kích thước từ 474×358 đến 3388×2588;
  - Bệnh viện mắt Aravind, kỹ thuật viên chụp ở vùng nông thôn Ấn Độ;
  - nhiều máy chụp (chưa xác nhận câu chữ gốc của Kaggle).
- **PID, 2 mắt, nhân khẩu:** không có. **Không split theo bệnh nhân được.**
- **License:** (chưa xác nhận). Nhãn MIT trên bản mirror Hugging Face không có giá trị pháp lý.

#### Messidor-2

- **Link:** <https://www.adcis.net/en/third-party/messidor2/> (đã mở).
- **Paper:**
  - Decencière et al., *Image Anal Stereol* 33(3), 2014, doi:10.5566/ias.1155;
  - Abràmoff et al., *JAMA Ophthalmol* 131(3), 2013, doi:10.1001/jamaophthalmol.2013.1743.
- **Quy mô:** 1.748 ảnh từ 874 lần khám. Mỗi lần khám có 2 ảnh trung tâm hoàng điểm, mỗi mắt một ảnh.
  - Phần lấy từ Messidor gốc: 529 exam, 1.058 ảnh PNG.
  - Phần mở rộng (Extension): 345 exam, 690 ảnh JPG, chụp ở Bệnh viện Đại học Brest, Pháp, 10/2009–09/2010.
  - Ghép cặp ảnh theo exam bằng spreadsheet đi kèm dataset (trang ADCIS); trang không mô tả quy tắc đặt tên file.
- **Máy:** Topcon TRC NW6, góc 45°.
- **Nhãn:** bản ADCIS **không có ground truth DR**. Phải dùng nhãn của Krause et al.:
  - *Ophthalmology* 125(8), 2018, doi:10.1016/j.ophtha.2018.01.034, arXiv:1710.01711;
  - thang ICDR 5 mức, có adjudicated DME, 3 bác sĩ võng mạc hội chẩn;
  - phát hành ở `kaggle.com/google-brain/messidor2-dr-grades` (trang không tải được);
  - theo snippet tìm kiếm: 1.748 dòng, 1.744 ảnh chấm được (chưa xác nhận);
  - license của bộ nhãn này (chưa xác nhận).
- **Nhân khẩu:** không có (chưa xác nhận).
- **License:** miễn phí cho nghiên cứu và giáo dục. Cấm sao chép, phân phối lại và dùng thương mại. Khi công bố phải ghi nhận LaTIM và các đối tác Messidor.
- **Split:** không có. Thường chỉ dùng làm test ngoài.

#### Messidor (gốc)

- **Link:** <https://www.adcis.net/en/third-party/messidor/> (đã mở). Paper: Decencière 2014, doi:10.5566/ias.1155.
- **Quy mô:** 1.200 ảnh TIFF từ 3 khoa mắt ở Pháp. 800 ảnh chụp có giãn đồng tử, 400 ảnh không.
- **Máy:** Topcon TRC NW6, độ phân giải 1440×960, 2240×1488 hoặc 2304×1536.
- **Nhãn:**
  - retinopathy grade 0–3 theo tiêu chí riêng của Messidor (dựa trên số vi phình mạch, xuất huyết, tân mạch);
  - nguy cơ phù hoàng điểm 0–2.
  - **Không map thẳng được sang ICDR.**
- **Errata trên trang** (chưa sửa trong file): 13 cặp ảnh trùng, 4 ảnh bị sửa nhãn.
- **Lưu ý:** 1.058 ảnh đã nằm trong Messidor-2. **Không dùng cả hai bộ cùng lúc** làm hai test độc lập.

#### IDRiD

- **Link:** <https://ieee-dataport.org/open-access/indian-diabetic-retinopathy-image-dataset-idrid> (đã mở). DOI dữ liệu 10.21227/H25W98.
- **Paper:**
  - Porwal et al., *Data* 3(3):25, 2018, doi:10.3390/data3030025 (đã mở);
  - Porwal et al., *Medical Image Analysis* 2020, doi:10.1016/j.media.2019.101561.
- **Quy mô và split chính thức** (từ challenge ISBI 2018):
  - phần A, phân đoạn: 81 ảnh có mask;
  - phần B, grading: 413 train / 103 test;
  - phần C, định vị đĩa thị và fovea: 413 / 103.
- **Nhãn:** DR ICDR 0–4, DME 0–2.
- **Ảnh:** 4288×2848, máy Kowa VX-10α, góc 50°.
- **Site:** Phòng khám mắt Bệnh viện Sushrusha, Nanded, Ấn Độ.
- **PID, nhân khẩu:** không có (chưa xác nhận).
- **License:** CC BY 4.0.
- **Lưu ý:** bình luận trên DataPort báo thiếu một số nhãn grading trong CSV train.

#### BRSET

- **Link:** <https://physionet.org/content/brazilian-ophthalmological/> (đã mở). Bản 1.0.2 ngày 27/07/2026, DOI 10.13026/mysn-8b26.
- **Paper:** Nakayama et al., *PLOS Digital Health* 3(7):e0000454, 2024, doi:10.1371/journal.pdig.0000454.
- **Quy mô:** 16.266 ảnh, 8.524 bệnh nhân, 3 trung tâm nhãn khoa ở São Paulo, Brazil, giai đoạn 2010–2020.
- **Máy:**
  - Canon CR-2: 10.592 ảnh;
  - Nikon NF505 (tên theo trang PhysioNet): 5.674 ảnh;
  - ảnh JPEG chưa tiền xử lý, chụp có giãn đồng tử.
- **Nhãn:**
  - DR theo ICDR và SDRG;
  - 13 bệnh: DR, phù hoàng điểm, sẹo, nevus, AMD, tắc mạch, bệnh võng mạc tăng huyết áp, drusen, xuất huyết, bong võng mạc, cận thị, tăng tỉ lệ C/D, khác;
  - chất lượng ảnh.
- **ICDR ở 2.579 bệnh nhân đái tháo đường:** 1.922 / 107 / 181 / 127 / 242.
- **PID:** có cột `patient_id` và `exam_eye` (1 = phải, 2 = trái).
- **Nhân khẩu:**
  - tuổi (thiếu 33,5%), giới (61,8% nữ);
  - thời gian mắc đái tháo đường, insulin, bệnh kèm, quốc tịch, máy chụp;
  - **không có chủng tộc**.
- **Truy cập:** credentialed, cần khóa CITI "Data or Specimens Only Research" và ký DUA. **Đăng ký ngay sau buổi 1.**
- **Split:** không có. Paper tự chia phân tầng 70/30.

#### mBRSET

- **Link:** <https://physionet.org/content/mbrset/> (đã mở). Bản 1.0 ngày 26/06/2024, DOI 10.13026/qxpd-1y65.
- **Paper:** Wu, Restrepo, Nakayama et al., *Scientific Data*, 2025, doi:10.1038/s41597-025-04627-3. DOI lấy từ bản ghi DOAJ vì trang nature.com không tải được. Preprint: medRxiv 10.1101/2024.07.11.24310293.
- **Quy mô:** 5.164 ảnh, 1.291 bệnh nhân đái tháo đường, chiến dịch ở Itabuna, Bahia, Brazil, 11/2022.
- **Máy:** Phelcom Eyer, máy cầm tay gắn smartphone. 1600×1600 px, góc 45°.
- **Nhãn:**
  - `final_icdr`: 3.750 / 272 / 568 / 82 / 212 (bảng trên PhysioNet; 281 ảnh thiếu nhãn này);
  - `final_edema` (phù hoàng điểm);
  - 2 bác sĩ chấm, có người hội chẩn; weighted kappa ICDR = 0,863.
- **Nhân khẩu:** tuổi (TB 61,4), giới (65,1% nữ), học vấn, bảo hiểm, nhiều bệnh kèm. Chủng tộc: **không có** ở v1.0, tác giả dự định bổ sung sau (trang PhysioNet mBRSET).
- **PID:** cột `patient`; mắt: `laterality`; ảnh: `file` (trang PhysioNet mBRSET).
- **Truy cập:** credentialed, như BRSET.
- **Giá trị cho D1:** cùng quốc gia với BRSET nhưng **khác hẳn loại máy** (máy cầm tay). Hợp để đo domain shift do thiết bị.

#### ODIR-5K

- **Link:**
  - <https://github.com/nkicsl/OIA-ODIR> (đã mở);
  - Academic Torrents: <https://academictorrents.com/details/cf3b8d5ecdd4284eb9b3a80fcfe9b1d621548f72> (đã mở);
  - `odir2019.grand-challenge.org` trả lỗi 403.
- **Paper:** Li N., Li T., Hu C., Wang K., Kang H., "A Benchmark of Ocular Disease Intelligent Recognition: One Shot for Multi-disease Detection", arXiv:2102.07978 (trang abs arXiv). Venue: arXiv không ghi journal-ref (chưa xác nhận).
- **Quy mô:** 10.000 ảnh của 5.000 bệnh nhân, cả 2 mắt.
- **Nhãn:** 8 lớp đa nhãn **theo bệnh nhân**, không theo mắt. Lớp D = DR nhưng không có độ.
- **Máy:** Canon, Zeiss, Kowa..., độ phân giải không đồng nhất.
- **Site:** nhiều bệnh viện ở Trung Quốc.
- **Nhân khẩu:** tuổi và giới. Đây là **phương án subgroup nếu không có BRSET**.
- **License:** không ghi. Nhiều paper đã dùng, nhưng tính hợp lệ (chưa xác nhận).
- **Split:** 3.500 train / 500 off-site test / 1.000 on-site test, chia theo bệnh nhân. Nhãn test có được công bố không (chưa xác nhận); torrent chỉ có file annotation của train.

#### RFMiD và RFMiD 2.0

- **RFMiD:**
  - link <https://ieee-dataport.org/open-access/retinal-fundus-multi-disease-image-dataset-rfmid> (đã mở); `riadd.grand-challenge.org` trả lỗi 403;
  - paper: Pachade et al., *Data* 6(2):14, 2021, doi:10.3390/data6020014;
  - 3.200 ảnh, 46 tình trạng, Sushrusha Hospital, Nanded, Ấn Độ (**cùng nơi với IDRiD**);
  - 3 máy: TOPCON 3D OCT-2000 (2.427 ảnh), Kowa VX-10α (467), TOPCON TRC-NW300 (306);
  - split 1.920 / 640 / 640; CC BY 4.0;
  - bình luận trên DataPort (2021–2025) báo file CSV ground truth bị trống hoặc không tải được, không nói riêng tập test. Cần tải thử để xác nhận;
  - challenge RIADD dùng 28 lớp (gộp các bệnh ≤10 ảnh vào OTHER).
- **RFMiD 2.0:**
  - link <https://zenodo.org/record/7505822> (đã mở); paper Panchal et al., *Data* 8(2):29, 2023, doi:10.3390/data8020029;
  - 860 ảnh, Jalna và Nanded, Ấn Độ;
  - máy TOPCON TRC-NW300 và Zeiss FF450;
  - split khoảng 60/20/20; CC BY 4.0.
- **Lưu ý:** IDRiD, RFMiD và RFMiD 2.0 cùng vùng và dùng chung một phần máy (Kowa VX-10α). **Không nên coi là các site độc lập với nhau.**

#### ADAM (iChallenge-AMD, ISBI 2020)

- **Link:**
  - `amd.grand-challenge.org` trả lỗi 403; trang Baidu iChallenge trả lỗi 500;
  - <https://ieee-dataport.org/documents/adam-automatic-detection-challenge-age-related-macular-degeneration> mở được nhưng không chứa file.
- **Paper:** Fang et al., *IEEE TMI* 41(10), 2022, doi:10.1109/TMI.2022.3172773, arXiv:2202.07983.
- **Quy mô:** 1.200 ảnh, Trung tâm Nhãn khoa Trung Sơn (Zhongshan Ophthalmic Center), Trung Quốc. Dữ liệu từ bệnh viện tuyến trên, nên tỉ lệ AMD cao hơn thực tế.
- **Máy:**
  - Zeiss Visucam 500: 2124×2056, 824 ảnh;
  - Canon CR-2: 1444×1444, 376 ảnh.
- **Nhãn:** AMD/không AMD, cộng mask tổn thương (drusen, xuất tiết, xuất huyết, sẹo).
- **Split:** 400 train / 400 validation / 400 test, mỗi phần 89 AMD.
- **Truy cập:** đăng ký và chờ duyệt. License và nhãn test (chưa xác nhận).
- **Dùng cho:** nhánh AMD (bám buổi 4).

#### DDR

- **Link:** <https://github.com/nkicsl/DDR-dataset> (đã mở). Trang ScienceDirect trả lỗi 403.
- **Paper:** Li et al., *Information Sciences* 501:511–522, 2019, doi:10.1016/j.ins.2019.06.011.
- **Quy mô:** 13.673 ảnh, 9.598 bệnh nhân.
- **Nhãn:** DR 0–4 cộng ungradable; 757 ảnh có mask tổn thương.
- **Site:** 147 bệnh viện ở 23 tỉnh Trung Quốc (chỉ từ nguồn thứ cấp, chưa xác nhận).
- **Split:** 6.835 / 2.733 / 4.105 (nguồn thứ cấp, chưa xác nhận).
- **License:** CC BY-NC-SA 4.0. Bản mirror Hugging Face ghi CC BY 4.0 là sai; theo license chính thức.
- **PID, nhân khẩu:** (chưa xác nhận).

#### FGADR

- **Link:** <https://csyizhou.github.io/FGADR/> (đã mở).
- **Paper:** Zhou et al., *IEEE TMI* 40(3):818–828, 2021, doi:10.1109/TMI.2020.3037771, arXiv:2008.09772.
- **Quy mô:**
  - Seg-set: 1.842 ảnh, DR 0–4, phân bố 101/212/595/647/287 (lệch về độ nặng), có mask 6 loại tổn thương;
  - Grade-set: 1.000 ảnh, **chưa phát hành**.
- **Site:** bệnh viện đối tác, chủ yếu ở UAE.
- **PID:** chỉ giữ một ảnh tốt nhất cho mỗi bệnh nhân, nên không có cặp 2 mắt.
- **Máy, nhân khẩu:** không có thông tin.
- **Truy cập:** ký Research Use Agreement của IIAI. Phi thương mại, cấm phân phối lại, có thể bị thu hồi.

#### AIROGS

- **Link:** <https://zenodo.org/records/5793241> (đã mở). `airogs.grand-challenge.org` trả lỗi 403.
- **Paper:** de Vente et al., *IEEE TMI* 43(1):542–557, 2024, doi:10.1109/TMI.2023.3313786, arXiv:2302.01738.
- **Quy mô:**
  - train: 101.442 ảnh, 54.274 bệnh nhân; RG chiếm 3,2%;
  - test: 11.290 ảnh, **đóng** (không công bố ảnh lẫn nhãn).
- **Site:** khoảng 500 điểm sàng lọc EyePACS ở Mỹ, nhiều loại máy.
- **Lưu ý:** **cùng nguồn EyePACS** với Kaggle DR 2015. Có thể trùng bệnh nhân hoặc ảnh với EyePACS (chưa xác nhận).
- **PID và nhân khẩu theo từng ảnh:** chưa công bố.
- **License:** CC BY-NC-ND 4.0. Không phân phối lại ảnh đã chỉnh sửa.
- **Dùng cho:** chỉ liên quan nếu mở rộng sang glaucoma. Không cần cho DR.

#### PAPILA

- **Link:**
  - <https://pmc.ncbi.nlm.nih.gov/articles/PMC9184612> (đã mở);
  - figshare trang web trả lỗi 403, nhưng API <https://api.figshare.com/v2/articles/14798004> mở được: 1 file `PAPILA.zip` (~591 MB), trường license để trống; DOI dữ liệu 10.6084/m9.figshare.14798004.
- **Paper:** Kovalyk et al., *Scientific Data* 9:291, 2022, doi:10.1038/s41597-022-01388-1.
- **Quy mô:** 488 ảnh, 244 bệnh nhân (cả 2 mắt), Murcia, Tây Ban Nha.
- **Máy:** Topcon TRC-NW400, ảnh 2576×1934.
- **Nhãn:** glaucoma theo từng mắt: 333 lành / 87 glaucoma / 68 nghi ngờ.
- **Nhân khẩu:** tuổi (14–90), giới và nhiều chỉ số lâm sàng. **License dữ liệu: không ghi** (bản ghi figshare không có license; CC BY 4.0 chỉ áp cho bài báo Sci Data). Tác giả yêu cầu trích dẫn bài báo.
- **Split:** tác giả khuyến nghị 5-fold, giữ 2 mắt của một bệnh nhân trong cùng fold.
- **Liên quan D1:** ít, vì là glaucoma. Chỉ dùng nếu mở rộng sang bài toán đó.

---

## 2. Overlap với dữ liệu pretrain của foundation model

**Vì sao quan trọng.** Nếu foundation model đã thấy ảnh test lúc pretrain, kết quả "external" sẽ bị thổi phồng. Ngay cả pretrain tự giám sát (SSL, không nhãn) cũng đã thấy phân phối ảnh của site đó. Với model vision-language như FLAIR, nhãn còn được đưa vào dưới dạng text, nên rò rỉ nặng hơn.

### 2.1. Dữ liệu pretrain theo từng model

| Model | Dữ liệu pretrain (CFP) | Nguồn đã mở |
|---|---|---|
| **RETFound-MAE** (Nature 2023) | 904.170 CFP: 815.468 từ MEH-MIDAS (Moorfields, riêng tư) và **88.702 từ Kaggle EyePACS**. Không nêu dataset công khai nào khác. Đánh giá downstream trên APTOS-2019, IDRiD, MESSIDOR-2, PAPILA, Glaucoma Fundus, JSIEC, Retina, OCTID | Methods, mục "Datasets for developing RETFound": <https://pmc.ncbi.nlm.nih.gov/articles/PMC10550819/>; <https://github.com/rmaphoh/RETFound_MAE> (`BENCHMARK.md`) |
| **RETFound-DINOv2** | Model card ghi "pre-trained with DINOV2 on a part of AlzEye data" (riêng tư, Moorfields). Preprint arXiv:2509.03421 (Zhou et al., "Generalist versus Specialist Vision Foundation Models...") mô tả "904K retinal images from the AlzEye cohort, initialised from DINOv2-ViT-large" (câu này lấy từ snippet tìm kiếm của PDF; trang abs không chứa câu này). Paper gốc của weight: "Revealing the Impact of Pre-training Data on Medical Foundation Models" (Research Square rs-6080254; README dẫn tới Nature Communications). **Không thấy dataset công khai nào** trong mô tả, nhưng chưa đọc được Methods đầy đủ (PDF arXiv lỗi kết nối). Lưu ý: GitHub còn phát hành `RETFound_mae_meh`, `*_shanghai`; phải ghi rõ dùng checkpoint nào (`RETFound_mae_natureCFP` mới là bản Nature 2023 có EyePACS) | <https://huggingface.co/YukunZhou/RETFound_dinov2_meh>; <https://github.com/rmaphoh/RETFound_MAE>; <https://arxiv.org/abs/2509.03421> |
| **VisionFM** (NEJM AI 2024) | 3.396.918 ảnh, 560.457 người, 26 quốc gia/vùng, 8 modality. Paper nói "internal pre-training data outweighs external public data", tức **có** dùng dữ liệu công khai, nhưng **không nêu tên** dataset nào. Đã kiểm lại 23/12/2026: arXiv chỉ có v1 (14 trang), **không có appendix hay bảng nguồn dữ liệu pretrain**; README GitHub cũng không liệt kê. Bộ công khai được nêu tên chỉ xuất hiện ở vai trò eval: iChallenge-AMD (ADAM), DeepDRiD, DRAC, IDRiD, OCTID, DRIVE. Supplement trên NEJM AI trả lỗi 403. **Toàn bộ danh sách: (chưa xác nhận)** | <https://arxiv.org/abs/2310.04992>; <https://github.com/ABILab-CUHK/VisionFM> |
| **FLAIR** (Medical Image Analysis 2025, doi:10.1016/j.media.2024.103357) | "FUNDUS assembly": **38 dataset**, 288.307 ảnh, 101 nhóm nhãn (paper Table 1, bảng trong README). Trong đó có EYEPACS (01), MESIDOR (02), IDRID (03), RFMid (04), ODIR-5K (08), PAPILA (09), APTOS (15), BRSET (27), OIA-DDR (28), AIROGS (29) | <https://github.com/jusiro/FLAIR>; <https://arxiv.org/html/2308.07898v2> |
| **RET-CLIP** (arXiv 2405.14137) | Chỉ dùng RET-Clinical, dữ liệu riêng: 193.865 mẫu (mỗi mẫu là cặp ảnh 2 mắt) từ Bệnh viện Tongren, Bắc Kinh. Paper **không nêu** dataset fundus công khai nào trong pretrain, nhưng encoder ảnh và text được **khởi tạo từ weight Chinese-CLIP** (ảnh-text web), nên không loại trừ hoàn toàn được ảnh võng mạc lẻ từ web. Đánh giá downstream trên IDRiD, APTOS-2019, PAPILA, Glaucoma Fundus, JSIEC, Retina, RFMiD, ODIR | <https://arxiv.org/html/2405.14137> |
| **DINOv2** (LVD-142M) | 142.109.386 ảnh, lọc từ 1,2 tỉ ảnh web, dùng các bộ seed: ImageNet-1k/22k, Caltech101, CUB, DTD, Aircraft, Flowers, Food-101, Pets, Cars, SUN397, VOC, ADE20K, Cityscapes, Mapillary, KITTI, NYU Depth, SUN RGB-D, Google Landmarks v2, AmsterTime, Met, Oxford/Paris. **Không có bộ y tế hay fundus nào trong danh sách seed.** Không loại trừ được ảnh võng mạc lẻ từ web | Appendix Table 15: <https://arxiv.org/html/2304.07193> |
| **DINOv3** (LVD-1689M) | Lọc từ khoảng 17 tỉ ảnh Instagram công khai, cộng ImageNet-1k/22k và Mapillary. Không nhắc dữ liệu y tế. Danh sách seed (chưa xác nhận) | <https://arxiv.org/html/2508.10104> |
| *RetiZero* (tham khảo) | 341.896 ảnh từ 29 dataset công khai, sách và nguồn online. Mục Data Availability liệt kê APTOS, Messidor, IDRiD, ODIR, RFMiD, DDR, AIROGS, Kaggle DR... Phân chia pretrain và eval nằm ở Supplementary Table 14, chưa mở được (chưa xác nhận) | <https://arxiv.org/html/2406.09317v3> |

**Kiểm lại nhận định "FLAIR đã thấy APTOS và IDRiD"** (đang ghi trong `03-huong-de-tai.md`):

- **Đúng.** README FLAIR liệt kê APTOS (15) và IDRID (03) trong tập pretrain (mở lại ngày 23/12/2026).
- arXiv 2512.14499 (ReVision) viết ở chú thích Extended Data Fig. 1: "FLAIR has been extensively pretrained on APTOS-2019 and IDRID for DR grading".
- Thực tế **FLAIR còn thấy nhiều hơn:** EyePACS, ODIR-5K, RFMiD, PAPILA, BRSET, DDR, AIROGS.
- **Messidor với FLAIR thì mơ hồ:**
  - README có "02_MESIDOR", nhưng link trỏ tới trang Messidor-2;
  - paper mục 4.2 nói MESSIDOR (cùng REFUGE, FIVES) "are removed from the training data" trong thí nghiệm domain shift;
  - không rõ weight đã phát hành có loại Messidor ra hay không (chưa xác nhận). Kiểm lại 23/12/2026: cả README lẫn paper (arXiv v2, 15/01/2025) **không nói** checkpoint công bố được train trên phần nào;
  - bảng 38 dataset trong README là "assembly", **không hẳn là tập pretrain của checkpoint**: nó chứa cả ACRIMA, DeepDRiD, MMAC (paper nói "not used in pre-training or adaptation") và MESSIDOR, REFUGE, FIVES (paper nói bị loại khỏi training). Vì vậy "mơ hồ" là đúng cho Messidor-2. Với các bộ còn lại trong bảng (APTOS, IDRiD, EyePACS...) vẫn phải coi là **đã thấy**, vì paper không nói đã giữ lại phần test.

### 2.2. Ma trận overlap

Y = có trong pretrain; N = không có trong nguồn đã đọc; ? = chưa xác nhận; (eval) = paper gốc dùng để đánh giá downstream. (eval) vẫn dùng làm test được, nhưng nên ghi chú vì tác giả có thể đã tune trên bộ đó.

| Dataset | RETFound-MAE | RETFound-DINOv2 | VisionFM | FLAIR | RET-CLIP | DINOv2/v3 |
|---|---|---|---|---|---|---|
| EyePACS (Kaggle 2015) | **Y** | N (?) | ? | **Y** | N | N |
| APTOS 2019 | N (eval) | N (?) | ? | **Y** | N (eval) | N |
| Messidor (gốc) | N | N (?) | ? | mơ hồ | N | N |
| Messidor-2 | N (eval) | N (?) | ? | mơ hồ | N | N |
| IDRiD | N (eval) | N (?) | ? (eval, README VisionFM) | **Y** | N (eval) | N |
| BRSET | N | N (?) | ? | **Y** | N | N |
| mBRSET | N | N (?) | ? | N | N | N |
| ODIR-5K | N | N (?) | ? | **Y** | N (eval) | N |
| RFMiD / RFMiD 2.0 | N | N (?) | ? | **Y** (link trỏ RFMiD 2.0; phiên bản ?) | N (eval RFMiD) | N |
| ADAM | N | N (?) | ? (eval) | N | N | N |
| DDR | N | N (?) | ? | **Y** | N | N |
| FGADR | N | N (?) | ? | N | N | N |
| AIROGS | N, nhưng cùng nguồn EyePACS (?) | N (?) | ? | **Y** | N | N |
| PAPILA | N (eval) | N (?) | ? | **Y** | N (eval) | N |

**Hệ quả:**

- Với **FLAIR**, các test sau bị rò rỉ: APTOS, IDRiD, EyePACS, ODIR, RFMiD, PAPILA, BRSET, DDR, AIROGS.
  - Test **sạch** cho FLAIR: mBRSET, FGADR, ADAM.
  - Messidor-2 thì phải ghi rõ là mơ hồ.
- Với **RETFound-MAE** (checkpoint `RETFound_mae_natureCFP`), chỉ EyePACS bị rò rỉ, và là **toàn bộ 88.702 ảnh**, gồm cả tập test Kaggle. Lấy EyePACS làm **nguồn train** vẫn được, vì nó không phải test, nhưng val/test nội bộ cắt từ EyePACS thì RETFound và FLAIR đã thấy, nên kết quả in-domain không so sánh công bằng. Các checkpoint `RETFound_mae_meh`, `*_shanghai` có dữ liệu khác, phải kiểm riêng nếu dùng.
- Với **RETFound-DINOv2**: chỉ thấy dữ liệu AlzEye riêng tư cộng khởi tạo DINOv2 (LVD-142M), nên các bộ công khai trên là N, chưa đọc được Methods đầy đủ.
- **RET-CLIP, DINOv2/v3:** không thấy overlap với các bộ công khai trên (RET-CLIP khởi tạo từ Chinese-CLIP; DINOv3 chưa có danh sách seed retrieval, nhưng không thấy bộ y tế nào trong phần dữ liệu đã nêu).
- **VisionFM:** chưa xác nhận được với bộ nào, nên **chưa có test nào được coi là sạch** cho VisionFM. arXiv v1 không có appendix (đã kiểm 23/12/2026). Cần đọc supplement NEJM AI (doi:10.1056/AIoa2300221) trước khi đưa VisionFM vào bảng chính. Nếu không xác nhận được thì ghi vào Limitations.
- **AIROGS và EyePACS** cùng nguồn EyePACS Mỹ, nên đừng coi là hai site độc lập.

---

## 3. Dataset cho các hướng phụ (ngắn gọn)

| Dataset | Link đã mở | Paper | Quy mô | Nhãn | Metadata cho subgroup | Truy cập / license | Split |
|---|---|---|---|---|---|---|---|
| BraTS 2021 | Trang Synapse và mirror Kaggle **không tải được** (chưa xác nhận link) | Baid et al., arXiv:2107.02314 | 2.040 BN; 1.251 train / 219 val (nguồn thứ cấp) | ET, ED, NCR; Task 2: MGMT | Không có. Metadata bị xóa khi chuyển DICOM sang NIfTI | Đăng ký Synapse. License dữ liệu (chưa xác nhận) | Nhãn val và test ẩn |
| BraTS 2023 (GLI) | Synapse syn51156910 (theo kết quả tìm kiếm, chưa mở được) | Không tìm thấy descriptor riêng. arXiv 2305.17033 là **BraTS-PEDs** (trẻ em), không phải adult glioma | Theo nguồn thứ cấp giống 2021: 1.251 / 219 | Như 2021 | (chưa xác nhận) | Synapse | Như 2021 |
| BraTS 2024 (sau điều trị) | <https://zenodo.org/records/10978907> chỉ là file PDF mô tả, **không có ảnh** | arXiv:2405.18368 | Khoảng 2.200 ca, 7 site. Con số trong paper không khớp nhau (chưa xác nhận) | ET, NETC, SNFH, RC | (chưa xác nhận) | Synapse | 70/10/20; val và test ẩn |
| PAD-UFES-20 | <https://data.mendeley.com/datasets/zr7vgbcyr2/1> | Pacheco et al., *Data in Brief* 2020, doi:10.1016/j.dib.2020.106221 | 2.298 ảnh smartphone, 1.373 BN, 1.641 tổn thương | 6 lớp (BCC, SCC, ACK, SEK, MEL, NEV) | Tối đa 26 trường: tuổi, vị trí, **Fitzpatrick**, đường kính... | Mở, CC BY 4.0 | Không có |
| HAM10000 | Dataverse doi:10.7910/DVN/DBW86T không tải được; đọc qua PMC6091241 | Tschandl et al., *Sci Data* 2018, doi:10.1038/sdata.2018.161 | 10.015 ảnh dermoscopy | 7 lớp | Có lesion ID. Các trường tuổi/giới/vị trí (chưa xác nhận). Không có loại da | Mở, CC BY-NC 4.0 | Không có |
| ISIC 2019 | <https://challenge.isic-archive.com/data/> | (ghi nguồn BCN_20000, HAM10000, MSK) | 25.331 train / 8.238 test | Số lớp (chưa xác nhận) | Tuổi, giới, vị trí giải phẫu | CC BY-NC | Train/test |
| ISIC 2020 | Như trên; PMC7843971 | Rotemberg et al., *Sci Data* 2021, doi:10.1038/s41597-021-00815-z | 33.126 train (2.056 BN) / 10.982 test | Lành/ác tính | **Patient ID**, giới, tuổi, vị trí | Ảnh CC BY-NC 4.0, metadata CC0 | Nhãn test ẩn |
| NIH ChestX-ray14 | Trang Box không tải được; dùng thông cáo NIH 09/2017 | Wang et al., CVPR 2017, arXiv:1705.02315 (bản ChestX-ray8) | 112.120 ảnh, 30.805 BN | 14 bệnh, gán nhãn bằng NLP nên nhiễu | Tuổi, giới, view (chưa xác nhận). Không có chủng tộc | Mở. Không có license chính thức, yêu cầu trích dẫn | `train_val_list` / `test_list` (chưa xác nhận) |
| CheXpert | <https://stanfordmlgroup.github.io/competitions/chexpert/>; <https://aimi.stanford.edu/datasets/chexpert-chest-x-rays> | Irvin et al., AAAI 2019, arXiv:1901.07031 | 224.316 ảnh, 65.240 BN | 14 observation, có nhãn uncertain | **Chủng tộc** qua "CheXpert Demo Data" (DOI 10.71718/6dj3-2097). Tuổi và giới (chưa xác nhận) | Đăng nhập Stanford AIMI. License (chưa xác nhận) | Val 200 / test 500 study |
| MIMIC-CXR(-JPG) | <https://physionet.org/content/mimic-cxr/>; <https://physionet.org/content/mimic-cxr-jpg/> | Johnson et al., *Sci Data* 2019, doi:10.1038/s41597-019-0322-0 | 377.110 ảnh, 65.379 BN | Báo cáo text. Bản JPG có 14 nhãn CheXpert/NegBio | Tuổi, giới, chủng tộc qua liên kết MIMIC-IV (chưa xác nhận) | **Credentialed** (CITI + DUA), PhysioNet Credentialed Health Data License 1.5.0 | `mimic-cxr-2.0.0-split.csv.gz` |
| Fitzpatrick17k | <https://github.com/mattgroh/fitzpatrick17k> | Groh et al., arXiv:2104.09957 | 16.577 ảnh, 114 bệnh | Bệnh và **Fitzpatrick I–VI** | Loại da | CSV chứa URL (một số link chết) hoặc form xin. CC BY-NC-SA 3.0 | Không có |
| VinDr-CXR | <https://physionet.org/content/vindr-cxr/> (mở ngày 25/12/2026) | Nguyen H.Q. et al., *Sci Data* 9:429 (2022), doi:10.1038/s41597-022-01498-w | 18.000 ảnh CXR từ 2 bệnh viện Việt Nam (H108, HMUH) | 22 nhãn cục bộ (hộp bao), 6 nhãn toàn cục; train do 3 bác sĩ gán độc lập, test là đồng thuận của 5 bác sĩ | Patient ID (chưa xác nhận). Quần thể Việt Nam | **Credentialed** (CITI + DUA), PhysioNet Credentialed Health Data License 1.5.0 | 15.000 train / 3.000 test |
| VinDr-Mammo | <https://physionet.org/content/vindr-mammo/> (mở ngày 25/12/2026) | Nguyen H.T. et al., *Sci Data* 10:277 (2023), doi:10.1038/s41597-023-02100-7 | 5.000 lần chụp, 20.000 ảnh FFDM, H108 và HMUH | BI-RADS mức vú, mật độ A–D, hộp bao tổn thương BI-RADS 3–5; đọc đôi và có phân xử | **Mật độ vú** dùng làm trục nhóm con; tuổi (chưa xác nhận) | **Restricted**: chỉ cần ký DUA, không yêu cầu CITI. PhysioNet Restricted Health Data License 1.5.0 | 4.000 / 1.000 lần chụp, phân tầng lặp |
| DDI | <https://ddi-dataset.github.io/> | Daneshjou et al., *Science Advances* 2022, doi:10.1126/sciadv.abq6147 | 656 ảnh, 570 BN | Lành/ác tính, có sinh thiết | **Fitzpatrick I–VI** | Đăng ký Stanford AIMI. Phi thương mại, cấm phân phối lại và tạo bản phái sinh | Không có |

**VinDr (dữ liệu Việt Nam):** chi tiết, hạn chế và sản phẩm VinDr-Mammo được FDA cấp phép (510(k) K233108) ở [`../notes/buoi-01/09-vindr-du-lieu-viet-nam.md`](../notes/buoi-01/09-vindr-du-lieu-viet-nam.md). Nếu dùng foundation model X-quang ngực, cần kiểm tra VinDr-CXR có nằm trong dữ liệu pretrain không.

**Đính chính so với `03-huong-de-tai.md`:**

- Link Zenodo của BraTS 2024 chỉ là tài liệu mô tả, không phải nơi tải dữ liệu.
- Số liệu ChestX-ray14 khác với bản ChestX-ray8 trong paper CVPR.

---

## 4. Đề xuất cấu hình train/test cho D1

**Nguyên tắc:**

1. Split theo bệnh nhân ở mọi bộ có PID: EyePACS (qua tên file), BRSET, mBRSET, Messidor-2 (theo exam), ODIR.
2. Thống nhất thang nhãn là **ICDR 0–4**. Bài toán nhị phân chính là **referable DR (ICDR ≥ 2)**, phụ là grading 5 lớp (quadratic kappa).
3. Bộ nào có trong pretrain của một model thì **không** được tính là test ngoài sạch cho model đó. Bảng kết quả phải có cột đánh dấu "đã thấy lúc pretrain".
4. Không dùng Messidor gốc (thang 0–3, trùng với Messidor-2).

**Cấu hình chính (A): train EyePACS, test ngoài nhiều site**

| Vai trò | Dataset | Ghi chú |
|---|---|---|
| Train / val (internal) | EyePACS train (35.126 ảnh), chia val theo bệnh nhân | Nhãn nhiễu. Cân nhắc loại ảnh ungradable. RETFound đã thấy ảnh này lúc pretrain, nhưng dùng làm train thì không phải rò rỉ test |
| Low-label | Lấy mẫu con 1/5/10/100% từ EyePACS train, theo bệnh nhân, phân tầng theo độ DR | |
| Test ngoài 1 | **Messidor-2** + nhãn Krause (ICDR, DME) | Sạch với RETFound (MAE, DINOv2), RET-CLIP, DINOv2/v3; là eval downstream của RETFound. Với FLAIR: mơ hồ, phải ghi chú. VisionFM: ? |
| Test ngoài 2 | **mBRSET** | Sạch với mọi model đã kiểm (VisionFM ?). Có tuổi và giới để phân tích subgroup. Máy cầm tay nên domain shift mạnh |
| Test ngoài 3 | **BRSET** | Có tuổi, giới, máy (Canon/Nikon). **Rò rỉ với FLAIR**: báo cáo riêng, không đưa vào kết luận về FLAIR |
| Test bổ sung | IDRiD (103 ảnh test), APTOS train (3.662 ảnh) | **Rò rỉ với FLAIR.** Không có PID. IDRiD và APTOS là eval downstream của RETFound/RET-CLIP. Chỉ để đối chiếu |

**Cấu hình phụ (B): train BRSET, test mBRSET** (khi đã có credential)

- Cùng quốc gia nhưng khác máy. Hợp để trả lời RQ3 (calibration và subgroup theo tuổi, giới, máy).
- PhysioNet ghi mBRSET "derived from the BRSET v1.0.0 parent project". Khác thành phố (Itabuna vs São Paulo) và thời gian (2022 vs 2010–2020) nên khả năng trùng bệnh nhân thấp, nhưng **chưa xác nhận**. Không có ID chung để kiểm, nên nên kiểm trùng ảnh bằng perceptual hash.
- FLAIR đã thấy BRSET lúc pretrain. Vì BRSET là nguồn train nên không làm hỏng test, nhưng FLAIR có lợi thế không công bằng ở in-domain. Phải ghi vào Limitations.

**Phương án nếu không có credential PhysioNet:** test ngoài chỉ còn Messidor-2 và FGADR Seg-set (cần ký agreement; DR 0–4; sạch với cả FLAIR). Phân tích subgroup chuyển sang ODIR-5K (tuổi, giới), nhưng ODIR không có độ DR và đã nằm trong pretrain của FLAIR.

**Nhánh AMD (tùy chọn):** ADAM (400/400/400) cho in-domain. Test ngoài bằng nhãn AMD của BRSET (FLAIR đã thấy BRSET) hoặc lớp A của ODIR (FLAIR đã thấy ODIR). Hiện **chưa có cặp AMD nào sạch với FLAIR**.

**Việc phải làm trước khi khóa `PREREG.md`:**

- Đọc rules Kaggle của EyePACS và APTOS (dùng cho paper có được không).
- Đọc supplement NEJM AI của VisionFM để lấy danh sách dataset pretrain.
- Kiểm tra trùng ảnh giữa các bộ (ví dụ perceptual hash): EyePACS với AIROGS; IDRiD với RFMiD; Messidor-2 với Messidor; BRSET với mBRSET; APTOS với IDRiD (đều ở Ấn Độ).

---

## 5. Nguồn và kiểm chứng

Tất cả tra ngày **23/12/2026**.

**Mở được:**

- Messidor-2: <https://www.adcis.net/en/third-party/messidor2/>
- Messidor: <https://www.adcis.net/en/third-party/messidor/>
- Bài Messidor: <https://www.ias-iss.org/ojs/IAS/article/view/1155> (chỉ có abstract)
- IDRiD: <https://ieee-dataport.org/open-access/indian-diabetic-retinopathy-image-dataset-idrid>; <https://www.mdpi.com/2306-5729/3/3/25>
- BRSET: <https://physionet.org/content/brazilian-ophthalmological/>; <https://journals.plos.org/digitalhealth/article?id=10.1371/journal.pdig.0000454>
- mBRSET: <https://physionet.org/content/mbrset/>; <https://github.com/luisnakayama/mBRSET>
- EyePACS (nguồn thứ cấp): <https://www.tensorflow.org/datasets/catalog/diabetic_retinopathy_detection>; <https://academictorrents.com/details/08c244595c6cc4ec403b21023cf99c2b085cbc72>; <https://ar5iv.labs.arxiv.org/html/1610.07086>; <https://ar5iv.labs.arxiv.org/html/1803.04337>
- Nhãn Krause cho Messidor-2: <https://ar5iv.arxiv.org/html/1710.01711>
- APTOS (nguồn thứ cấp): <https://huggingface.co/datasets/bumbledeep/aptos>; <https://github.com/dimitreOliveira/APTOS2019BlindnessDetection>
- ODIR-5K: <https://github.com/nkicsl/OIA-ODIR>; <https://academictorrents.com/details/cf3b8d5ecdd4284eb9b3a80fcfe9b1d621548f72>; <https://ar5iv.labs.arxiv.org/html/2102.07978>
- RFMiD: <https://www.mdpi.com/2306-5729/6/2/14>; <https://ieee-dataport.org/open-access/retinal-fundus-multi-disease-image-dataset-rfmid>
- RFMiD 2.0: <https://zenodo.org/record/7505822>; <https://www.mdpi.com/2306-5729/8/2/29>
- ADAM: <https://ar5iv.labs.arxiv.org/html/2202.07983>; <https://ieee-dataport.org/documents/adam-automatic-detection-challenge-age-related-macular-degeneration>
- DDR: <https://github.com/nkicsl/DDR-dataset>
- FGADR: <https://csyizhou.github.io/FGADR/>; <https://ar5iv.labs.arxiv.org/html/2008.09772>
- AIROGS: <https://zenodo.org/records/5793241>; <https://ar5iv.labs.arxiv.org/html/2302.01738>
- PAPILA: <https://pmc.ncbi.nlm.nih.gov/articles/PMC9184612>
- RETFound: <https://pmc.ncbi.nlm.nih.gov/articles/PMC10550819/>; <https://github.com/rmaphoh/RETFound_MAE>; <https://huggingface.co/YukunZhou/RETFound_dinov2_meh>; <https://arxiv.org/abs/2509.03421> (PDF lỗi kết nối)
- PAPILA (figshare API): <https://api.figshare.com/v2/articles/14798004>; RFMiD 2.0 (Zenodo API): <https://zenodo.org/api/records/7505822>
- VisionFM: <https://arxiv.org/abs/2310.04992>; <https://github.com/ABILab-CUHK/VisionFM>
- FLAIR: <https://github.com/jusiro/FLAIR>; <https://arxiv.org/html/2308.07898v2>
- ReVision: <https://arxiv.org/abs/2512.14499> (bản HTML đầy đủ)
- RET-CLIP: <https://arxiv.org/html/2405.14137>
- DINOv2: <https://arxiv.org/html/2304.07193>
- DINOv3: <https://arxiv.org/html/2508.10104>
- RetiZero: <https://arxiv.org/html/2406.09317v3>
- Hướng phụ: <https://arxiv.org/abs/2107.02314>; <https://arxiv.org/abs/2305.17033>; <https://arxiv.org/html/2405.18368v1>; <https://zenodo.org/records/10978907>; <https://data.mendeley.com/datasets/zr7vgbcyr2/1>; <https://pmc.ncbi.nlm.nih.gov/articles/PMC6091241>; <https://pmc.ncbi.nlm.nih.gov/articles/PMC7843971>; <https://challenge.isic-archive.com/data/>; <https://arxiv.org/abs/1705.02315>; <https://arxiv.org/abs/1901.07031>; <https://stanfordmlgroup.github.io/competitions/chexpert/>; <https://aimi.stanford.edu/datasets/chexpert-chest-x-rays>; <https://aimi.stanford.edu/datasets/chexpert-demo-data>; <https://physionet.org/content/mimic-cxr/>; <https://physionet.org/content/mimic-cxr-jpg/>; <https://github.com/mattgroh/fitzpatrick17k>; <https://ddi-dataset.github.io/>

**Không mở được** (lỗi 403, chỉ tải được tiêu đề, hoặc chuyển sang trang đăng nhập). Cần kiểm tra lại bằng trình duyệt:

- Kaggle: `kaggle.com/c/diabetic-retinopathy-detection` (cả /data và /rules), `kaggle.com/competitions/aptos2019-blindness-detection`, `kaggle.com/google-brain/messidor2-dr-grades`, mirror ODIR và BraTS 2021.
- grand-challenge: `odir2019.grand-challenge.org`, `riadd.grand-challenge.org`, `amd.grand-challenge.org`, `airogs.grand-challenge.org`.
- Baidu iChallenge-AMD (lỗi 500); figshare PAPILA (403); ScienceDirect bài DDR (403).
- nature.com (chuyển trang đăng nhập); supplement NEJM AI của VisionFM (403).
- Synapse BraTS 2021/2023/2024; trang Box của NIH ChestX-ray14; Harvard Dataverse HAM10000.
