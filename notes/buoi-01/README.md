# Buổi 1 (24/12/2026): Tổng quan AI trong y tế

> Buổi **1/15**. Buổi trước: không có. Buổi sau: buổi 2, dự kiến 31/12/2026 (chưa tạo thư mục).

Theo đề cương ([`docs/01-de-cuong.md`](../../docs/01-de-cuong.md), mục 5), buổi 1 gồm bốn nội dung: tổng quan AI trong y tế, các loại dữ liệu và phương thức chụp ảnh, bài toán phân loại và phân đoạn, và thách thức khi triển khai. Đánh giá: A1 (trắc nghiệm ngắn, chuyên cần). CĐR liên quan: G1.1, G1.2.

## Các note

| # | Note | Nội dung |
|---|---|---|
| 0 | [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md) | **Ghi chép trên lớp**: cách tính điểm, lộ trình theo tuần, chia nhóm, việc của nhóm trưởng; so sánh với đề cương |
| 1 | [`01-toan-canh-ai-y-te.md`](01-toan-canh-ai-y-te.md) | Lịch sử ngắn, các mốc (Gulshan 2016, IDx-DR 2018, MASAI 2026), thiết bị AI được FDA cấp phép, khung pháp lý SaMD |
| 2 | [`02-du-lieu-va-phuong-thuc-chup.md`](02-du-lieu-va-phuong-thuc-chup.md) | Các loại dữ liệu, modality, định dạng file, nguồn dữ liệu công khai, chuẩn bị dữ liệu cho ML |
| 3 | [`03-bai-toan-phan-loai-phan-doan.md`](03-bai-toan-phan-loai-phan-doan.md) | Phân loại, phân đoạn, phát hiện, tiên lượng; đơn vị dự đoán; chọn metric |
| 4 | [`04-thach-thuc-trien-khai.md`](04-thach-thuc-trien-khai.md) | **12 nhóm thách thức**: dữ liệu và nhãn; khái quát hóa; shortcut và phân tầng ẩn; bias và fairness (tiêu chí, bất khả thi); quyền riêng tư (HIPAA, GDPR, Luật 91/2025/QH15, federated learning); quy định và trách nhiệm; giải thích; bằng chứng và tái lập; quy trình và automation bias; giám sát; an toàn; LLM. Mỗi nhóm có ví dụ và biện pháp cho đồ án |
| 5 | [`05-tai-lieu-bo-sung.md`](05-tai-lieu-bo-sung.md) | Bảng tổng hợp tài liệu bổ sung, thứ tự đọc gợi ý, trạng thái kiểm chứng |
| 6 | [`06-5w-ml-trong-y-te.md`](06-5w-ml-trong-y-te.md) | **5W1H** của ML trong y tế: What, Why, Who, When, Where, How; có bảng tóm tắt một trang |
| 7 | [`07-hoc-co-giam-sat-va-khong-giam-sat.md`](07-hoc-co-giam-sat-va-khong-giam-sat.md) | Supervised và unsupervised learning (nền tảng buổi 1–3): ERM, overfitting, train/val/test, k-means, PCA, ví dụ y khoa, trắc nghiệm |
| 8 | [`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md) | **FDA và AI y tế**: khi nào phần mềm là thiết bị, hạng rủi ro, 510(k)/De Novo/PMA, De Novo mốc (Viz.ai, IDx-DR), danh sách thiết bị AI, văn bản FDA (GMLP, PCCP, CDS 2026), phản biện bằng chứng |
| 9 | [`09-vindr-du-lieu-viet-nam.md`](09-vindr-du-lieu-viet-nam.md) | **VinDr**: dataset ảnh y khoa từ Việt Nam (VinDr-CXR, VinDr-Mammo, SpineXR, PCXR, RibCXR); quy trình gán nhãn, truy cập, hạn chế; sản phẩm VinDr-Mammo được FDA cấp phép (K233108) |
| 10 | [`10-vinbrain-draid.md`](10-vinbrain-draid.md) | **VinBrain và DrAid**: công ty, thương vụ NVIDIA (12/2024), hai hồ sơ FDA (K221241 X-quang ngực, K241543 phân đoạn gan) đọc từ bản tóm tắt gốc; so sánh ba sản phẩm AI Việt Nam được FDA cấp phép |
| 11 | [`11-lich-su-phat-trien-ai.md`](11-lich-su-phat-trien-ai.md) | **Lịch sử phát triển AI** 1943–2026: 9 giai đoạn (Turing, Dartmouth, mùa đông AI, hệ chuyên gia, ML thống kê, deep learning, Transformer, generative AI), dòng thời gian một trang, nối với các buổi học, bài học từ lịch sử |
| 12 | [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md) | **BERT, CLIP, DALL-E, ConvNeXt**: ý tưởng cốt lõi, kỹ thuật tối ưu, biến thể y khoa (BioBERT, ClinicalBERT, CheXbert, BiomedCLIP, CheXzero, CONCH, RoentGen, MedNeXt) kèm ID Hugging Face và license; bảng chọn mô hình cho đồ án |
| 13 | [`13-ba-the-he-ai-y-te-rule-dl-foundation-model.md`](13-ba-the-he-ai-y-te-rule-dl-foundation-model.md) | **Ba thế hệ AI y tế**: luật và đặc trưng thủ công → deep learning trên ảnh có nhãn → foundation model (**RETFound** cho võng mạc, **Med-PaLM** cho văn bản); so sánh trên bài toán phân độ DR |
| 14 | [`14-thuat-ngu-y-khoa.md`](14-thuat-ngu-y-khoa.md) | **Thuật ngữ y khoa** Anh–Việt: thiết kế nghiên cứu, ảnh y khoa, võng mạc (ICDR, DME, AMD), X-quang ngực, tuyến vú (BI-RADS), u não; hệ thống mã chuẩn (ICD, SNOMED CT, LOINC, RadLex, UMLS); viết tắt |
| 15 | [`15-dinh-dang-du-lieu-lam-sang.md`](15-dinh-dang-du-lieu-lam-sang.md) | **Định dạng dữ liệu lâm sàng**: **6 kiểu dữ liệu** (bảng, ảnh, tín hiệu sinh học, văn bản lâm sàng, omics, âm thanh và video); phân loại **có cấu trúc / bán cấu trúc / phi cấu trúc** kèm ví dụ (bảng xét nghiệm, HL7 v2, header DICOM, ghi chú tự do, báo cáo theo mẫu); dạng dài/rộng; HL7 v2, CDA, **FHIR**; OMOP, i2b2, openEHR, CDISC, MEDS; tín hiệu (WFDB, EDF), gen (FASTQ, BAM, VCF); rò rỉ theo thời gian, thiếu không ngẫu nhiên, ẩn danh; MIMIC-IV, eICU; văn bản Việt Nam (TT 13/2025, QĐ 130); checklist |
| 16 | [`16-bon-loai-ca-anh-cxr-fundus-ct-brats.md`](16-bon-loai-ca-anh-cxr-fundus-ct-brats.md) | **Bốn loại ca ảnh**: X-quang ngực, ảnh fundus, CT volume, ca BraTS. Mỗi loại có: thu nhận, file và mảng dữ liệu, tiền xử lý, nhãn, dataset, bẫy, code mở ca; bảng so sánh nhanh; checklist khi mở ca mới |
| 17 | [`17-training-va-inference.md`](17-training-va-inference.md) | **Training phase và inference phase**: **Fit model (train) – Select model (validation) – Final check (test)**, holdout, CV, nested CV, test ngoài; cái gì fit trên train/validation; vòng lặp huấn luyện; siêu tham số; bộ nhớ GPU; tái lập; `model.eval()`; tiền xử lý giống hệt; hậu xử lý (ngưỡng, calibration, gộp, sliding window); TTA; độ bất định; tối ưu tốc độ; triển khai và giám sát; checklist trước khi chạy test |
| 18 | [`18-sensitivity-specificity-dice-iou.md`](18-sensitivity-specificity-dice-iou.md) | **Sensitivity, specificity, Dice/IoU**: ví dụ có số liệu (sàng lọc 1.000 người), đánh đổi qua ngưỡng, SnNout/SpPin, Wilson CI, bảng PPV/NPV theo tỷ lệ bệnh, likelihood ratio; Dice = F1 theo voxel, vật thể nhỏ, trung bình theo ca và gộp, vùng rỗng, IoU trong phát hiện; bảng chọn metric |
| 19 | [`19-shortcut-learning.md`](19-shortcut-learning.md) | **Shortcut learning**: định nghĩa và sơ đồ nhân quả; vì sao xảy ra; 12 loại shortcut trong ảnh y khoa; ba nghiên cứu đọc kỹ (Zech, Badgeley, DeGrave); 10 cách phát hiện; giảm shortcut ở mức dữ liệu, huấn luyện, đánh giá; thí nghiệm cho D1; checklist; code probe, baseline metadata, che võng mạc |
| 20 | [`20-claim-2024.md`](20-claim-2024.md) | **CLAIM 2024**: điểm cần nhớ và thuật ngữ (reference standard, tuning, internal/external testing); so với STARD-AI, TRIPOD+AI, MI-CLAIM, CLEAR; **ánh xạ 44 mục vào đồ án D1**; các mục phải thiết kế từ đầu; dùng CLAIM để phản biện paper; mẫu điền checklist |

## Mục tiêu sau buổi 1

- [ ] Kể được ít nhất 5 loại dữ liệu y khoa và đặc điểm gây khó cho ML của từng loại.
- [ ] Phân biệt CT (cường độ tuyệt đối, HU) với MRI (cường độ tương đối).
- [ ] Phân biệt phân loại, phân đoạn, phát hiện; biết mỗi loại dùng metric nào.
- [ ] Giải thích được domain shift, shortcut learning, hidden stratification bằng một ví dụ có trích dẫn.
- [ ] Biết CLAIM 2024 gồm gì, mục nào phải thiết kế từ buổi 3, và dùng CLAIM để phản biện một paper.
- [ ] Phát hiện được shortcut bằng ít nhất ba cách (nhóm con, baseline metadata, che vùng ảnh) và đề xuất được thí nghiệm kiểm tra shortcut cho đề tài.
- [ ] Kể được 12 nhóm thách thức của AI y tế (dữ liệu và nhãn, khái quát hóa, shortcut, bias và fairness, quyền riêng tư, quy định, giải thích, bằng chứng, quy trình, giám sát, an toàn, LLM), mỗi nhóm một ví dụ.
- [ ] Hiểu vì sao AUROC nội bộ cao chưa đủ để dùng lâm sàng.
- [ ] Trả lời được 5W1H của ML trong y tế, và viết được 5W1H cho đề tài của nhóm.
- [ ] Giải thích được vì sao mô hình phân tích ảnh y khoa là thiết bị y tế theo FDA, và khác biệt giữa 510(k), De Novo, PMA.
- [ ] Kể được các giai đoạn phát triển của AI và giải thích vì sao deep learning bùng nổ sau 2012.
- [ ] Nêu được ý tưởng cốt lõi của BERT, CLIP, DALL-E/mô hình khuếch tán và ConvNeXt, và một biến thể y khoa của mỗi họ.
- [ ] So sánh được ba thế hệ AI y tế (luật/đặc trưng thủ công, DL trên ảnh có nhãn, foundation model) qua ví dụ RETFound và Med-PaLM.
- [ ] Đọc được thuật ngữ lâm sàng cơ bản của hướng đề tài (ICDR, referable DR, BI-RADS, sensitivity/specificity/PPV).
- [ ] Tính và diễn giải được sensitivity, specificity, PPV, NPV từ ma trận nhầm lẫn; tính được Dice/IoU và biết các bẫy khi lấy trung bình.
- [ ] Giải thích được ba vai trò Fit model / Select model / Final check của train, validation, test, và vì sao test chỉ chạy một lần.
- [ ] Phân biệt training phase và inference phase: cái gì được fit ở đâu, mô hình chạy ở chế độ nào, và các lỗi ở ranh giới hai giai đoạn.
- [ ] Mở và kiểm tra được một ca CXR, fundus, CT và BraTS: kích thước, kiểu dữ liệu, metadata, nhãn, shortcut có thể có.
- [ ] Kể được 6 kiểu dữ liệu y khoa (bảng, ảnh, tín hiệu sinh học, văn bản, omics, âm thanh/video), mỗi kiểu một ví dụ, một dataset và họ mô hình phù hợp.
- [ ] Phân loại được dữ liệu y khoa thành có cấu trúc, bán cấu trúc, phi cấu trúc, mỗi loại cho một ví dụ và một cách xử lý.
- [ ] Biết các định dạng dữ liệu lâm sàng chính (FHIR, OMOP, WFDB/EDF) và ba bẫy: rò rỉ theo thời gian, thiếu không ngẫu nhiên, ẩn danh.
- [ ] Phân biệt supervised, unsupervised, semi-, self- và weakly supervised; mỗi loại cho một ví dụ y khoa.

## Ghi chép trên lớp

Xem [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md). Tóm tắt:

- Điểm: quá trình 20% (điểm danh, trả lời QA, đặt câu hỏi cho nhóm thuyết trình), thuyết trình bài báo 30% (buổi 7–9), đồ án 50% (buổi 13–15). Vắng quá 3 buổi bị trừ 50%.
- Nhóm tối thiểu 5 người, chia ngay buổi 1; thứ tự thuyết trình bốc ngẫu nhiên. Đồ án làm theo dạng một paper.
- Nhóm trưởng: điểm danh nhóm, gửi tên paper, nộp báo cáo và nhật ký đóng góp, đề xuất cộng điểm quá trình.
- Trên lớp có hai điểm khác đề cương: thành phần điểm quá trình, và nội dung buổi 1–3 có nhắc unsupervised learning. Chi tiết ở mục 0.2.

## Việc cần làm sau buổi 1

Trích từ [`README.md`](../../README.md) và [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md):

- [ ] Lập nhóm 5–6 người, chọn nhóm trưởng, tạo `CONTRIBUTIONS.md` (mẫu ở [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md), mục 0.4).
- [ ] Chọn paper thuyết trình trước khi bốc thăm thứ tự.
- [ ] Đăng ký credential PhysioNet (khóa CITI).
- [ ] Đọc lướt 5 hướng đề tài trong [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md); bỏ phiếu trước buổi 2.
- [ ] Đọc bắt buộc: Rajpurkar 2022, Kelly 2019, Varoquaux & Cheplygina 2022.
- [ ] Cài môi trường Colab/Kaggle; đọc thử 1 file DICOM và 1 file NIfTI (code ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 2.3).

## Ôn tập

Trắc nghiệm A1 buổi 1 có sẵn ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), mục 1.4. Câu hỏi mở thêm nằm cuối mỗi note. Trắc nghiệm về supervised/unsupervised ở note 7, mục 7.7.
