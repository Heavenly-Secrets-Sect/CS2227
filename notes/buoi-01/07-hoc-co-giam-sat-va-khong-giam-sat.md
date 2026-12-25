# 7. Học có giám sát và học không giám sát

Trên lớp, giảng viên nói buổi 1–3 (giảng viên gọi là "tuần 1–3") tập trung vào **supervised** và **unsupervised learning** (xem [`00-ghi-chep-tren-lop.md`](00-ghi-chep-tren-lop.md)). Đề cương không ghi rõ phần unsupervised, và `docs/` trước đây cũng chưa có note riêng cho phần này. Note này bổ sung nền tảng đó, với ví dụ y khoa.

## 7.1. Phân loại các kiểu học

| Kiểu học | Dữ liệu train | Mục tiêu | Ví dụ y khoa | Buổi |
|---|---|---|---|---|
| **Có giám sát** (supervised) | Cặp (x, y): ảnh và nhãn | Học hàm f(x) ≈ y | Phân loại DR, phân đoạn u | 3–6, 10 |
| **Không giám sát** (unsupervised) | Chỉ có x | Tìm cấu trúc: cụm, chiều ẩn, phân phối | Phân cụm nhóm con bệnh, phát hiện bất thường | 1–3, 12 (t-SNE/UMAP) |
| **Bán giám sát** (semi-supervised) | Một ít (x, y) và nhiều x | Tận dụng dữ liệu chưa nhãn | Pseudo-label ảnh fundus chưa gán nhãn | 11 |
| **Tự giám sát** (self-supervised) | Chỉ có x; tự tạo nhãn từ dữ liệu | Học biểu diễn để tinh chỉnh sau | RETFound (masked autoencoder), SimCLR | 11 |
| **Giám sát yếu** (weakly supervised) | Nhãn thô: mức ảnh thay vì mức pixel; nhãn trích từ báo cáo | Học bài toán chi tiết từ nhãn thô | Định vị tổn thương bằng CAM; WSI với nhãn mức slide | 11, 12 |
| **Học tăng cường** (reinforcement) | Tương tác và phần thưởng | Học chính sách | Liều điều trị động. Ngoài phạm vi môn | |

Tham khảo: Prince, *Understanding Deep Learning*, chương 1; Zhang et al., *Dive into Deep Learning*, chương 1.

## 7.2. Học có giám sát

**Thiết lập.** Có tập dữ liệu {(x_i, y_i)}. Chọn họ mô hình f_θ và hàm mất mát L. Học θ bằng cách cực tiểu hóa **rủi ro thực nghiệm** (empirical risk):

  θ* = argmin_θ (1/N) Σ_i L(f_θ(x_i), y_i) + λ·R(θ)

với R(θ) là thành phần điều chuẩn (regularization).

| Bài toán | Đầu ra | Loss thường dùng |
|---|---|---|
| Phân loại nhị phân | Xác suất p ∈ [0, 1] | Binary cross-entropy |
| Phân loại nhiều lớp | Vector xác suất (softmax) | Cross-entropy |
| Đa nhãn (multi-label), ví dụ CXR có nhiều bệnh cùng lúc | Mỗi nhãn một sigmoid | BCE cho từng nhãn |
| Hồi quy | Số thực | MSE, MAE |
| Phân đoạn | Xác suất mỗi pixel | Cross-entropy kết hợp Dice (buổi 5) |

**Tổng quát hóa (generalization).** Mục tiêu là sai số thấp trên **dữ liệu mới**, không phải trên dữ liệu train.

- **Underfitting:** mô hình quá đơn giản, sai cả train lẫn validation.
- **Overfitting:** mô hình nhớ dữ liệu train, sai trên validation. Hay gặp trong y khoa vì dataset nhỏ (vài trăm đến vài nghìn ca).
- **Bias–variance:** mô hình phức tạp hơn thì bias giảm, variance tăng. Với deep learning, quan hệ này phức tạp hơn (hiện tượng *double descent*, Prince chương 8).
- Cách chống overfitting: thêm dữ liệu, augmentation (buổi 2), điều chuẩn (weight decay, dropout), early stopping, **transfer learning** từ mô hình pretrained (buổi 4, 11).

**Train / validation / test.**

| Tập | Dùng để | Không được dùng để |
|---|---|---|
| Train | Học tham số | |
| Validation | Chọn siêu tham số, early stopping, chọn ngưỡng | Báo cáo kết quả cuối |
| Test nội bộ | Ước lượng hiệu năng trên cùng phân phối | Tuning |
| **Test ngoài** (external) | Ước lượng hiệu năng ở cơ sở khác | Bất cứ quyết định nào trước khi khóa mô hình |

Vai trò Fit / Select / Final check và quy trình đầy đủ của hai giai đoạn huấn luyện, suy luận: [`17-training-va-inference.md`](17-training-va-inference.md).

Hai quy tắc riêng của y khoa: **chia theo bệnh nhân**, và mọi bước tiền xử lý có học tham số (scaler, PCA, SMOTE) phải fit **chỉ trên train**. Code mẫu ở [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md); các bẫy rò rỉ ở [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 3.

**Họ mô hình trong môn.**

| Họ | Ví dụ | Buổi |
|---|---|---|
| Tuyến tính | Hồi quy logistic | 3 |
| Dựa trên khoảng cách / lề | k-NN, SVM | 3 |
| Cây | Decision tree, Random Forest, gradient boosting | 3 |
| Mạng nơ-ron | MLP, CNN, ViT, hybrid | 4, 6, 10 |

## 7.3. Học không giám sát

**Ba nhóm bài toán chính.**

| Nhóm | Thuật toán | Ví dụ y khoa |
|---|---|---|
| **Phân cụm** (clustering) | k-means, phân cụm phân cấp, GMM, DBSCAN | Ahlqvist et al. (2018) phân cụm 6 biến lâm sàng, tìm ra **5 nhóm con đái tháo đường người lớn** có nguy cơ biến chứng khác nhau. Seymour et al. (2019) tìm ra **4 kiểu hình sepsis** từ dữ liệu lâm sàng thường quy |
| **Giảm chiều** (dimensionality reduction) | PCA, t-SNE, UMAP, autoencoder | Trực quan hóa đặc trưng của mô hình (buổi 12); nén đặc trưng radiomics trước khi phân loại |
| **Ước lượng mật độ, phát hiện bất thường** (density estimation, anomaly detection) | Autoencoder, GAN, mô hình sinh | Schlegl et al. (2017, AnoGAN): chỉ train trên ảnh OCT võng mạc **bình thường**, rồi phát hiện vùng bất thường mà không cần nhãn bệnh |
| **Học biểu diễn** (representation learning) | Autoencoder, Deep Patient | Miotto et al. (2016): biểu diễn không giám sát từ EHR giúp dự đoán bệnh trong tương lai |

**k-means tóm tắt.** Chọn k tâm cụm. Lặp hai bước cho đến khi hội tụ: (1) gán mỗi điểm cho tâm gần nhất; (2) cập nhật tâm bằng trung bình các điểm trong cụm. Cần chuẩn hóa đặc trưng trước, và phải chọn k (dùng elbow, silhouette).

**PCA tóm tắt.** Tìm các hướng trực giao có phương sai lớn nhất. Đó là các vector riêng của ma trận hiệp phương sai, hoặc tính bằng SVD của ma trận dữ liệu đã trừ trung bình. Giữ m thành phần đầu, đủ để giải thích phần lớn phương sai.

**Bẫy khi dùng unsupervised trong y khoa.**

- **Cụm chưa chắc là bệnh.** Cụm có thể phản ánh máy chụp, bệnh viện hoặc lô xử lý (batch effect) thay vì sinh học. Luôn kiểm tra cụm có tương quan với biến kỹ thuật không.
- **Phải kiểm định lại.** Ahlqvist 2018 lặp lại phân cụm trên các cohort độc lập. Nhóm con chỉ thấy trên một dataset thì chưa đáng tin.
- **t-SNE/UMAP chỉ để nhìn.** Khoảng cách giữa các cụm trên hình và kích thước cụm không mang ý nghĩa định lượng; kết quả phụ thuộc siêu tham số (perplexity, n_neighbors).
- **Fit trên toàn bộ dữ liệu.** Nếu dùng PCA hay clustering làm đặc trưng cho bước có giám sát sau đó, phải fit chỉ trên train. Đây là rò rỉ dữ liệu.

## 7.4. Từ unsupervised đến self-supervised và foundation model

Học tự giám sát (buổi 11) là bước nối giữa hai phần trên. Mô hình tự tạo bài toán "có giám sát" từ dữ liệu chưa nhãn: che một phần ảnh rồi dự đoán phần bị che (MAE, dùng trong RETFound), hoặc kéo hai phiên bản augmentation của cùng một ảnh lại gần nhau (học tương phản, contrastive learning). Biểu diễn học được sau đó được tinh chỉnh bằng một ít nhãn, tức quay lại học có giám sát. Krishnan, Rajpurkar & Topol (2022) tổng quan hướng này trong y khoa.

Đây chính là trục của hướng D1: so sánh foundation model tự giám sát với mô hình pretrained ImageNet có giám sát, theo số lượng nhãn khác nhau. Xem [`docs/03-huong-de-tai.md`](../../docs/03-huong-de-tai.md).

## 7.5. Liên kết trong repo

- Split theo bệnh nhân, rò rỉ, metric: [`docs/06-kien-thuc-buoi-01-06.md`](../../docs/06-kien-thuc-buoi-01-06.md), buổi 3; [`docs/10-thong-ke-danh-gia.md`](../../docs/10-thong-ke-danh-gia.md).
- SSL, RETFound, t-SNE/UMAP: [`docs/07-kien-thuc-buoi-10-12.md`](../../docs/07-kien-thuc-buoi-10-12.md).
- Trọng số foundation model: [`docs/09-mo-hinh-va-cong-cu.md`](../../docs/09-mo-hinh-va-cong-cu.md).

## 7.6. Tài liệu bổ sung

| Tài liệu | Phần nên đọc | Link |
|---|---|---|
| Prince S.J.D., *Understanding Deep Learning* (2023) | Chương 2 (supervised), chương 8 (đo hiệu năng, double descent), chương 14 (unsupervised) | <https://udlbook.github.io/udlbook/> |
| Zhang A. et al., *Dive into Deep Learning* (2023) | Chương 1, mục các kiểu bài toán ML | <https://d2l.ai/chapter_introduction/index.html> |
| James G. et al., *An Introduction to Statistical Learning* (sách miễn phí, có bản Python) | Chương 2 (bias–variance), chương 5 (resampling), chương 12 (unsupervised: PCA, clustering) | <https://www.statlearning.com/> |
| scikit-learn, *Unsupervised learning* (tài liệu chính thức) | Clustering, decomposition, kèm code | <https://scikit-learn.org/stable/unsupervised_learning.html> |
| Deo R.C., "Machine Learning in Medicine," *Circulation* 132:1920–1930 (2015) | Giới thiệu supervised và unsupervised cho người làm y | <https://doi.org/10.1161/CIRCULATIONAHA.115.001593> |
| Ahlqvist E. et al., "Novel subgroups of adult-onset diabetes and their association with outcomes: a data-driven cluster analysis of six variables," *Lancet Diabetes Endocrinol.* 6:361–369 (2018) | Ví dụ phân cụm có kiểm định lại trên cohort khác | <https://doi.org/10.1016/S2213-8587(18)30051-2> |
| Seymour C.W. et al., "Derivation, Validation, and Potential Treatment Implications of Novel Clinical Phenotypes for Sepsis," *JAMA* 321:2003 (2019) | Phân cụm kiểu hình sepsis | <https://doi.org/10.1001/jama.2019.5791> |
| Schlegl T. et al., "Unsupervised Anomaly Detection with Generative Adversarial Networks to Guide Marker Discovery," IPMI 2017, LNCS, tr. 146–157 | Phát hiện bất thường trên OCT, không cần nhãn bệnh | <https://doi.org/10.1007/978-3-319-59050-9_12> |
| Miotto R. et al., "Deep Patient: An Unsupervised Representation to Predict the Future of Patients from the Electronic Health Records," *Sci. Rep.* 6:26094 (2016) | Học biểu diễn không giám sát từ EHR | <https://doi.org/10.1038/srep26094> |
| Krishnan R., Rajpurkar P., Topol E.J., "Self-supervised learning in medicine and healthcare," *Nat. Biomed. Eng.* 6:1346–1352 (2022) | Cầu nối sang buổi 11 | <https://doi.org/10.1038/s41551-022-00914-1> |

## 7.7. Trắc nghiệm tự ôn

1. Dataset CXR có 100.000 ảnh, trong đó chỉ 2.000 ảnh có nhãn do bác sĩ gán. Cách học nào tận dụng được 98.000 ảnh còn lại?
   A. Chỉ supervised  B. Semi-supervised hoặc self-supervised  C. Reinforcement learning  D. Không tận dụng được
2. Phân cụm ảnh MRI tạo ra 3 cụm, và mỗi cụm trùng với một hãng máy chụp. Kết luận đúng nhất là:
   A. Tìm ra 3 nhóm con bệnh mới  B. Cụm phản ánh batch effect hoặc domain, chưa phải sinh học  C. k = 3 là tối ưu  D. Nên dùng t-SNE thay k-means
3. Fit PCA trên toàn bộ dataset, rồi chia train/test để train SVM. Vấn đề là:
   A. PCA chậm  B. Rò rỉ thông tin từ test vào train  C. SVM không dùng được với PCA  D. Không có vấn đề
4. RETFound được pretrain bằng masked autoencoder trên ảnh chưa nhãn, sau đó tinh chỉnh với nhãn bệnh. Hai giai đoạn này lần lượt là:
   A. Supervised rồi unsupervised  B. Self-supervised rồi supervised  C. Unsupervised rồi reinforcement  D. Weakly supervised rồi semi-supervised
5. Train accuracy 99%, validation accuracy 70%. Hiện tượng và một cách xử lý là:
   A. Underfitting, tăng độ phức tạp  B. Overfitting, thêm augmentation hoặc dùng pretrained  C. Data leakage, bỏ validation  D. Bình thường

**Đáp án.** 1-B. 2-B. 3-B. 4-B. 5-B: overfitting. Cũng nên kiểm tra validation có khác phân phối với train không, ví dụ khác bệnh viện.
