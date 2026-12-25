# 11. Quá trình phát triển của Artificial Intelligence

Note này tóm tắt lịch sử AI từ thập niên 1940 đến 2026. Với mỗi giai đoạn, note ghi lại ba thứ: ý tưởng chính, mốc AI y tế cùng thời, và buổi học liên quan. Mục **When** trong [`06-5w-ml-trong-y-te.md`](06-5w-ml-trong-y-te.md) là bản rút gọn chỉ cho y tế; note này là bức tranh chung.

Ngày tra: **25/12/2026**. Bài báo đã kiểm qua Crossref (DOI) hoặc arXiv API.

---

## 11.1. AI, ML, DL, foundation model: quan hệ giữa các khái niệm

```
Artificial Intelligence  (máy thực hiện việc cần "trí thông minh")
└── Machine Learning      (học từ dữ liệu thay vì viết quy tắc)
    └── Deep Learning     (mạng nơ-ron nhiều lớp, tự học đặc trưng)
        └── Foundation model / LLM  (mô hình rất lớn, pretrain trên dữ liệu khổng lồ,
                                      tinh chỉnh cho nhiều tác vụ)
```

- **AI theo hướng ký hiệu** (symbolic AI): tri thức viết thành quy tắc và logic, ví dụ hệ chuyên gia MYCIN.
- **AI theo hướng kết nối** (connectionist AI): tri thức nằm trong trọng số của mạng nơ-ron.

Lịch sử AI phần lớn là cuộc luân phiên giữa hai hướng này. Hướng kết nối thắng thế từ khoảng 2012.

---

## 11.2. Các giai đoạn

### Giai đoạn 0. Tiền đề (1943–1955)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 1943 | McCulloch & Pitts: mô hình toán của nơ-ron | Nơ-ron nhân tạo đầu tiên: đầu vào nhị phân, ngưỡng, đầu ra nhị phân |
| 1950 | Turing, "Computing Machinery and Intelligence" | Đặt câu hỏi "máy có thể suy nghĩ không?" và đề xuất *imitation game* (phép thử Turing) |

### Giai đoạn 1. Khai sinh và lạc quan (1956–1973)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 1956 | **Hội thảo Dartmouth** (McCarthy, Minsky, Rochester, Shannon). Đề xuất viết năm 1955 | Thuật ngữ "Artificial Intelligence" ra đời. Được coi là năm khai sinh của ngành |
| 1958 | **Perceptron** (Rosenblatt) | Mạng một lớp có **học** trọng số từ dữ liệu. Tiền thân của mạng nơ-ron hiện đại |
| 1966 | ELIZA (Weizenbaum) | Chatbot đầu tiên, đóng vai nhà trị liệu tâm lý bằng luật so khớp mẫu. Người dùng gán cho nó sự thấu hiểu mà nó không có ("hiệu ứng ELIZA"), một bài học vẫn đúng với LLM |
| 1969 | Minsky & Papert, sách *Perceptrons* | Chỉ ra perceptron một lớp không học được hàm XOR. Góp phần làm nghiên cứu mạng nơ-ron chững lại |

### Giai đoạn 2. Mùa đông AI thứ nhất (khoảng 1974–1980)

- Kỳ vọng quá cao, kết quả không đạt; máy tính yếu, dữ liệu ít.
- Báo cáo Lighthill (Anh, 1973) phê phán nghiên cứu AI; kinh phí ở Anh và Mỹ bị cắt.
- **Bài học:** đây là chu kỳ "thổi phồng → thất vọng" đầu tiên, và nó sẽ lặp lại.

### Giai đoạn 3. Hệ chuyên gia và sự trở lại của mạng nơ-ron (1980–1987)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 1970s–1980s | **Hệ chuyên gia**: MYCIN (tư vấn kháng sinh, Shortliffe & Buchanan 1975), XCON (cấu hình máy tính, dùng thương mại) | AI có giá trị thương mại lần đầu. **Y tế là một trong những lĩnh vực ứng dụng đầu tiên** |
| 1982 | Mạng Hopfield | Mạng hồi quy làm bộ nhớ liên kết. Góp phần đưa Hopfield tới giải Nobel Vật lý 2024 |
| 1986 | **Lan truyền ngược** (backpropagation), Rumelhart, Hinton & Williams, *Nature* | Huấn luyện được mạng nhiều lớp, giải quyết giới hạn XOR của perceptron. Đây là thuật toán của mọi mạng ở buổi 4–6 |

### Giai đoạn 4. Mùa đông AI thứ hai (khoảng 1987–1993)

- Hệ chuyên gia khó bảo trì, không tự học được, và đổ vỡ khi gặp trường hợp ngoài quy tắc.
- Thị trường máy chuyên dụng cho AI (Lisp machine) sụp đổ.
- **Bài học cho AI y tế:** quy tắc do người viết không bao phủ được sự đa dạng của lâm sàng. ML sinh ra để học trực tiếp từ dữ liệu.

### Giai đoạn 5. Học máy thống kê (1990s–2000s)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 1989, 1998 | **LeNet**: CNN đọc chữ số viết tay (LeCun et al.) | CNN đầu tiên dùng thực tế (đọc mã bưu chính, séc ngân hàng). Tổ tiên trực tiếp của CNN ở buổi 4 |
| 1995 | **SVM** (Cortes & Vapnik) | Lý thuyết vững, hiệu quả với dữ liệu nhỏ. Dùng ở buổi 3 cùng radiomics |
| 1997 | **LSTM** (Hochreiter & Schmidhuber) | Mạng hồi quy nhớ được phụ thuộc dài; dùng cho chuỗi (ECG, văn bản) đến trước Transformer |
| 1997 | **Deep Blue** (IBM) thắng Kasparov ở cờ vua | Thắng bằng tìm kiếm và sức mạnh tính toán, không phải học |
| 2001 | **Random Forest** (Breiman) | Mạnh với dữ liệu bảng; vẫn là baseline tốt cho dữ liệu lâm sàng dạng bảng (buổi 3, 11) |
| 1990s–2000s | **CAD mammography** được FDA phê duyệt và dùng rộng ở Mỹ | Đặc trưng thủ công cộng bộ phân loại. Không cải thiện độ chính xác khi đọc thực tế (Fenton 2007) |

Đặc điểm của giai đoạn này: **đặc trưng do người thiết kế** (feature engineering) và bộ phân loại học từ dữ liệu. Đây chính là quy trình radiomics của buổi 3.

### Giai đoạn 6. Deep learning (2006–2017)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 2006 | Deep belief nets (Hinton, Osindero & Teh) | Huấn luyện mạng sâu bằng pretrain từng lớp không giám sát. Khơi lại sự quan tâm đến mạng sâu |
| 2009 | **ImageNet** (Deng et al.): bản công bố năm 2009 có khoảng 3,2 triệu ảnh, sau mở rộng lên hơn 14 triệu ảnh có nhãn | Dữ liệu lớn có nhãn. Trọng số "ImageNet pretrained" ở buổi 4 có nguồn gốc từ đây |
| 2012 | **AlexNet** thắng ImageNet với khoảng cách lớn (Krizhevsky, Sutskever & Hinton) | CNN chạy trên GPU. **Được coi là điểm bắt đầu của kỷ nguyên deep learning** |
| 2013–2014 | VAE (Kingma & Welling); **GAN** (Goodfellow et al.) | Mô hình sinh. Có ứng dụng trong ảnh y khoa như phát hiện bất thường (AnoGAN, note 7) và tạo dữ liệu tổng hợp |
| 2015 | **ResNet**; **U-Net**; bài tổng quan "Deep learning" (LeCun, Bengio & Hinton, *Nature*) | Mạng rất sâu nhờ kết nối tắt (buổi 4); kiến trúc phân đoạn ảnh y khoa (buổi 5) |
| 2016 | **AlphaGo** (Silver et al., *Nature*, 01/2016, mô tả trận thắng kỳ thủ chuyên nghiệp Fan Hui); tháng 3/2016 thắng Lee Sedol | Deep learning cộng học tăng cường cộng tìm kiếm |
| 2016–2018 | Gulshan 2016 (DR), Esteva 2017 (da); IDx-DR được FDA cho phép (2018) | Deep learning đạt mức chuyên gia trên bài toán y khoa cụ thể; thiết bị AI tự chủ đầu tiên |
| 2018 | Bengio, Hinton và LeCun nhận **Giải Turing** | Công nhận deep learning |

**Ba yếu tố làm deep learning thành công:** dữ liệu lớn (ImageNet), tính toán (GPU), và cải tiến thuật toán (ReLU, dropout, batch normalization, kết nối tắt). Cả ba đều là vấn đề trong y khoa: dữ liệu ít và tốn nhãn, nên **transfer learning** từ ImageNet trở thành cách làm chuẩn (buổi 4).

### Giai đoạn 7. Transformer và foundation model (2017–2022)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 2017 | **Transformer**, "Attention Is All You Need" (Vaswani et al.) | Bỏ hồi quy, chỉ dùng attention; song song hóa tốt. Nền tảng của LLM và ViT |
| 2018 | **BERT** (Devlin et al.); GPT đầu tiên | Pretrain tự giám sát trên văn bản, rồi tinh chỉnh |
| 2020 | **GPT-3** (Brown et al.): 175 tỷ tham số, học từ vài ví dụ trong prompt (few-shot) | Năng lực mới xuất hiện khi tăng quy mô |
| 2020 | **Scaling laws** (Kaplan et al.) | Loss giảm theo quy luật lũy thừa khi tăng tham số, dữ liệu và tính toán. Giải thích cuộc đua mô hình lớn |
| 2020 | **DDPM** (Ho et al.): mô hình khuếch tán | Nền tảng của tạo ảnh hiện đại |
| 2021 | **ViT** (buổi 6); **CLIP** (học ảnh–văn bản, buổi 11) | Transformer cho ảnh; học từ cặp ảnh–chú thích |
| 2021 | **AlphaFold 2** (Jumper et al., *Nature*) | Dự đoán cấu trúc protein với độ chính xác gần thực nghiệm. Đóng góp vào giải Nobel Hóa học 2024 |
| 2021 | Thuật ngữ **"foundation model"** (Bommasani et al., Stanford) | Mô hình pretrain lớn làm nền cho nhiều tác vụ, kèm rủi ro |
| 2023 | Foundation model y khoa: RETFound, MedSAM, BiomedCLIP (buổi 11) | Áp dụng cùng ý tưởng cho ảnh y khoa. Hướng D1 của nhóm nằm ở đây |

### Giai đoạn 8. Generative AI và LLM (2022–nay)

| Năm | Mốc | Ý nghĩa |
|---|---|---|
| 2022 (03) | InstructGPT: huấn luyện theo phản hồi của người (RLHF) (Ouyang et al.) | Làm LLM làm theo chỉ dẫn và hữu ích hơn |
| 2022 (30/11) | **ChatGPT** ra mắt | Generative AI đến với công chúng |
| 2023 | Med-PaLM (Singhal et al., *Nature*): LLM đạt điểm qua ngưỡng ở bộ câu hỏi kiểu thi bác sĩ Mỹ (USMLE) | LLM y khoa; đánh giá trên câu hỏi thi khác với đánh giá trên bệnh nhân thật |
| 2024 (09) | Mô hình "suy luận" (reasoning), ví dụ OpenAI o1 | Mô hình dành thêm tính toán để "suy nghĩ" trước khi trả lời |
| 2024 (10) | **Nobel Vật lý**: Hopfield và Hinton (mạng nơ-ron). **Nobel Hóa học**: Baker, Hassabis và Jumper (thiết kế và dự đoán cấu trúc protein) | AI được công nhận ở cấp khoa học cơ bản |
| 2025 | DeepSeek-R1 (*Nature*): năng lực suy luận học bằng học tăng cường | Mô hình suy luận mở trọng số |
| 2024–2026 | EU AI Act có hiệu lực và áp dụng theo giai đoạn; FDA có hơn 1.600 thiết bị AI nhưng theo các báo cáo chưa có thiết bị dựa trên generative AI | Quản lý bắt đầu theo kịp. Xem [`08-fda-va-ai-y-te.md`](08-fda-va-ai-y-te.md) |
| 2026 | Stanford AI Index 2026: năng lực tiếp tục tăng, đặc biệt ở agent (AI tự thực hiện chuỗi tác vụ); khả năng đo lường và quản lý chưa theo kịp | Báo cáo tổng hợp hằng năm, nên đọc để có số liệu cập nhật |

---

## 11.3. Dòng thời gian một trang

```
1943  McCulloch-Pitts      ┐
1950  Turing test          │ Tiền đề
1956  Dartmouth: "AI"      ┐
1958  Perceptron           │ Lạc quan
1966  ELIZA                │
1969  Perceptrons (XOR)    ┘
1974  ── MÙA ĐÔNG 1 ──
1975  MYCIN                ┐ Hệ chuyên gia (y tế là ứng dụng sớm)
1986  Backpropagation      ┘
1987  ── MÙA ĐÔNG 2 ──
1989  LeNet (CNN)          ┐
1995  SVM                  │ ML thống kê, đặc trưng thủ công
1997  LSTM, Deep Blue      │ (radiomics, CAD)
2001  Random Forest        ┘
2009  ImageNet             ┐
2012  AlexNet              │ Deep learning
2015  ResNet, U-Net        │ (Gulshan 2016, IDx-DR 2018)
2016  AlphaGo              ┘
2017  Transformer          ┐
2020  GPT-3, scaling laws  │ Transformer, foundation model
2021  ViT, CLIP, AlphaFold │ (RETFound, MedSAM 2023)
2022  ChatGPT              ┐
2024  Nobel cho AI         │ Generative AI, LLM, reasoning, agent
2025  Reasoning models     │ (MASAI 2026, quy định AI)
2026  AI Index 2026        ┘
```

---

## 11.4. Nối lịch sử với các buổi học

| Buổi | Nội dung | Thuộc giai đoạn |
|---|---|---|
| 1–3 | Supervised/unsupervised, SVM, Random Forest, radiomics | 5: ML thống kê |
| 4 | CNN, transfer learning từ ImageNet | 6: deep learning (LeNet → AlexNet → ResNet) |
| 5 | U-Net, nnU-Net | 6 |
| 6 | ViT, Swin | 7: Transformer |
| 10 | Mô hình lai CNN–Transformer | 6 và 7 kết hợp |
| 11 | Học tự giám sát, foundation model, CLIP | 7 và 8 |
| 12 | AI đáng tin cậy, quy định | Bài học từ mọi giai đoạn |

---

## 11.5. Bài học từ lịch sử

1. **Chu kỳ thổi phồng lặp lại.** Hai mùa đông AI xảy ra khi lời hứa vượt quá năng lực. Với AI y tế, CAD mammography là một ví dụ thu nhỏ. Khi viết paper, tránh tuyên bố vượt quá bằng chứng: chỉ có test nội bộ thì không nói "sẵn sàng cho lâm sàng".
2. **Dữ liệu, tính toán và thuật toán phải cùng có.** Backpropagation có từ 1986, nhưng phải đến khi có ImageNet và GPU (2009–2012) deep learning mới bùng nổ. Trong y khoa, **dữ liệu có nhãn** thường là nút thắt, nên học tự giám sát và foundation model (buổi 11) rất quan trọng.
3. **Ký hiệu và kết nối bổ sung cho nhau.** Hệ chuyên gia giải thích được nhưng cứng nhắc; mạng nơ-ron linh hoạt nhưng khó giải thích. Yêu cầu giải thích trong y tế (buổi 12) là một phần lý do nhiều người vẫn quan tâm đến kết hợp hai hướng.
4. **Thiên hướng quy nạp (inductive bias) quan trọng khi ít dữ liệu.** CNN giả định tính cục bộ và tính bất biến khi dịch chuyển, nên học tốt với dữ liệu vừa phải. Transformer ít giả định hơn, nên cần nhiều dữ liệu hoặc pretrain. Đây là lý do của mô hình lai ở buổi 10 và của câu hỏi "CNN hay ViT với dataset y khoa nhỏ?" ở buổi 6.
5. **Thắng benchmark khác với giải được bài toán thật.** Deep Blue, AlphaGo hay Med-PaLM đạt kết quả ấn tượng trên bài toán được định nghĩa rõ. Y khoa thật có domain shift, nhãn nhiễu và quy trình phức tạp (note 4).

---

## 11.6. Tài liệu bổ sung

**Sách và tổng quan.**

| Tài liệu | Ghi chú | Link |
|---|---|---|
| Russell S. & Norvig P., *Artificial Intelligence: A Modern Approach*, 4th ed. (2020) | Giáo trình AI chuẩn; chương 1 có lịch sử AI | <https://aima.cs.berkeley.edu/> |
| Goodfellow I., Bengio Y., Courville A., *Deep Learning*, MIT Press (2016) | Đọc miễn phí; chương 1 có lịch sử deep learning | <https://www.deeplearningbook.org/> |
| Prince S.J.D., *Understanding Deep Learning* (2023) | Giáo trình của môn | <https://udlbook.github.io/udlbook/> |
| LeCun Y., Bengio Y., Hinton G., "Deep learning," *Nature* 521:436–444 (2015) | Tổng quan ngắn, do ba người nhận giải Turing viết | <https://doi.org/10.1038/nature14539> |
| Schmidhuber J., "Deep learning in neural networks: An overview," *Neural Networks* 61:85–117 (2015) | Lịch sử chi tiết, nhiều trích dẫn gốc | <https://doi.org/10.1016/j.neunet.2014.09.003> |
| Stanford HAI, *AI Index Report 2026* | Số liệu cập nhật hằng năm | <https://hai.stanford.edu/ai-index/2026-ai-index-report> |

**Bài báo gốc theo giai đoạn** (DOI kiểm qua Crossref, arXiv kiểm qua arXiv API).

| Giai đoạn | Tài liệu | Link |
|---|---|---|
| 0 | McCulloch W.S. & Pitts W., "A logical calculus of the ideas immanent in nervous activity," *Bull. Math. Biophys.* 5:115–133 (1943) | <https://doi.org/10.1007/BF02478259> |
| 0 | Turing A.M., "Computing Machinery and Intelligence," *Mind* LIX:433–460 (1950) | <https://doi.org/10.1093/mind/LIX.236.433> |
| 1 | McCarthy J. et al., "A Proposal for the Dartmouth Summer Research Project on Artificial Intelligence" (1955), in lại trong *AI Magazine* 27(4) (2006). Link DOI trả về lỗi 403 khi kiểm | <https://doi.org/10.1609/aimag.v27i4.1904> |
| 1 | Rosenblatt F., "The perceptron," *Psychological Review* 65:386–408 (1958) | <https://doi.org/10.1037/h0042519> |
| 1 | Weizenbaum J., "ELIZA," *Communications of the ACM* 9:36–45 (1966) | <https://doi.org/10.1145/365153.365168> |
| 3 | Hopfield J.J., "Neural networks and physical systems with emergent collective computational abilities," *PNAS* 79:2554–2558 (1982) | <https://doi.org/10.1073/pnas.79.8.2554> |
| 3 | Rumelhart D.E., Hinton G.E., Williams R.J., "Learning representations by back-propagating errors," *Nature* 323:533–536 (1986) | <https://doi.org/10.1038/323533a0> |
| 5 | LeCun Y. et al., "Backpropagation Applied to Handwritten Zip Code Recognition," *Neural Computation* 1:541–551 (1989) | <https://doi.org/10.1162/neco.1989.1.4.541> |
| 5 | LeCun Y. et al., "Gradient-based learning applied to document recognition," *Proc. IEEE* 86:2278–2324 (1998) | <https://doi.org/10.1109/5.726791> |
| 5 | Cortes C. & Vapnik V., "Support-vector networks," *Machine Learning* 20:273–297 (1995) | <https://doi.org/10.1007/BF00994018> |
| 5 | Hochreiter S. & Schmidhuber J., "Long Short-Term Memory," *Neural Computation* 9:1735–1780 (1997) | <https://doi.org/10.1162/neco.1997.9.8.1735> |
| 5 | Breiman L., "Random Forests," *Machine Learning* 45:5–32 (2001) | <https://doi.org/10.1023/A:1010933404324> |
| 5 | IBM, Deep Blue (trang lịch sử) | <https://www.ibm.com/history/deep-blue> |
| 6 | Hinton G.E., Osindero S., Teh Y.-W., "A Fast Learning Algorithm for Deep Belief Nets," *Neural Computation* 18:1527–1554 (2006) | <https://doi.org/10.1162/neco.2006.18.7.1527> |
| 6 | Deng J. et al., "ImageNet: A large-scale hierarchical image database," CVPR 2009, tr. 248–255 | <https://doi.org/10.1109/CVPR.2009.5206848> |
| 6 | Krizhevsky A. et al., "ImageNet Classification with Deep Convolutional Neural Networks," NeurIPS 2012 | <https://papers.nips.cc/paper_files/paper/2012/hash/c399862d3b9d6b76c8436e924a68c45b-Abstract.html> |
| 6 | Kingma D.P. & Welling M., "Auto-Encoding Variational Bayes," arXiv 1312.6114 (2013) | <https://arxiv.org/abs/1312.6114> |
| 6 | Goodfellow I. et al., "Generative Adversarial Networks," arXiv 1406.2661 (2014) | <https://arxiv.org/abs/1406.2661> |
| 6 | Silver D. et al., "Mastering the game of Go with deep neural networks and tree search," *Nature* 529:484–489 (2016) | <https://doi.org/10.1038/nature16961> |
| 7 | Vaswani A. et al., "Attention Is All You Need," arXiv 1706.03762 (2017) | <https://arxiv.org/abs/1706.03762> |
| 7 | Devlin J. et al., "BERT," arXiv 1810.04805 (2018) | <https://arxiv.org/abs/1810.04805> |
| 7 | Kaplan J. et al., "Scaling Laws for Neural Language Models," arXiv 2001.08361 (2020) | <https://arxiv.org/abs/2001.08361> |
| 7 | Brown T. et al., "Language Models are Few-Shot Learners" (GPT-3), arXiv 2005.14165 (2020) | <https://arxiv.org/abs/2005.14165> |
| 7 | Ho J. et al., "Denoising Diffusion Probabilistic Models," arXiv 2006.11239 (2020) | <https://arxiv.org/abs/2006.11239> |
| 7 | Jumper J. et al., "Highly accurate protein structure prediction with AlphaFold," *Nature* 596:583–589 (2021) | <https://doi.org/10.1038/s41586-021-03819-2> |
| 7 | Bommasani R. et al., "On the Opportunities and Risks of Foundation Models," arXiv 2108.07258 (2021) | <https://arxiv.org/abs/2108.07258> |
| 8 | Ouyang L. et al., "Training language models to follow instructions with human feedback," arXiv 2203.02155 (2022) | <https://arxiv.org/abs/2203.02155> |
| 8 | OpenAI, "Introducing ChatGPT" (30/11/2022) | <https://openai.com/index/chatgpt/> |
| 8 | Singhal K. et al., "Large language models encode clinical knowledge" (Med-PaLM), *Nature* 620:172–180 (2023) | <https://doi.org/10.1038/s41586-023-06291-2> |
| 8 | OpenAI, "Learning to reason with LLMs" (o1, 09/2024) | <https://openai.com/index/learning-to-reason-with-llms/> |
| 8 | Guo D. et al., "DeepSeek-R1 incentivizes reasoning in LLMs through reinforcement learning," *Nature* 645:633–638 (2025); bản arXiv 2501.12948 | <https://doi.org/10.1038/s41586-025-09422-z> |
| 8 | Nobel Vật lý 2024 (thông cáo) | <https://www.nobelprize.org/prizes/physics/2024/press-release/> |
| 8 | Nobel Hóa học 2024 (thông cáo) | <https://www.nobelprize.org/prizes/chemistry/2024/press-release/> |

Các bài về CNN, U-Net, ViT, CLIP, RETFound, MedSAM đã có ở [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục C, D, E. Các mốc AI y tế (Gulshan, IDx-DR, MASAI, CAD) có ở note 1, note 6 và note 8.

Ý tưởng cốt lõi và biến thể y khoa của BERT, CLIP, DALL-E và ConvNeXt: [`12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md`](12-mo-hinh-nen-tang-bert-clip-dalle-convnext.md).

## 11.7. Câu hỏi mở

1. Perceptron một lớp không học được XOR. Backpropagation giải quyết vấn đề này như thế nào? Vì sao phải mất gần 20 năm (1969–1986)?
2. Vì sao hệ chuyên gia như MYCIN không được dùng rộng rãi trong lâm sàng, dù cho kết quả tốt trong nghiên cứu? So sánh với rào cản của mô hình deep learning hiện nay (note 4).
3. Theo scaling laws, tăng dữ liệu giúp mô hình tốt hơn. Trong y khoa, dữ liệu có nhãn bị giới hạn. Học tự giám sát và foundation model giải quyết điều này đến đâu?
4. Chu kỳ "thổi phồng → thất vọng" có thể xảy ra với LLM y khoa không? Dấu hiệu nào nên theo dõi?
