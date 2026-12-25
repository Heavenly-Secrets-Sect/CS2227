# 0. Ghi chép trên lớp, buổi 1 (24/12/2026)

Phần 0.1 là ghi chép của người học trong buổi học, chỉ sửa chính tả và sắp xếp lại. Giảng viên nói theo **tuần**; repo đánh số theo **buổi** (xem quy ước ở [`../README.md`](../README.md)). Môn học một buổi mỗi tuần, nên "tuần N" của giảng viên được ghi lại thành "buổi N". Phần 0.2 so sánh với đề cương. Phần 0.3 và 0.4 là phần bổ sung.

## 0.1. Ghi chép

### Đánh giá và quy định

- Môn học có 15 buổi. **Vắng quá 3 buổi thì bị trừ 50% số điểm.**
- Điểm gồm ba phần:

| Thành phần | Thời điểm | Tỷ lệ | Gồm |
|---|---|---|---|
| Điểm quá trình | Cả học kỳ | 20% | Điểm danh, trả lời câu hỏi trên lớp (QA), đặt câu hỏi cho nhóm thuyết trình |
| Thuyết trình bài báo | Buổi 7–9 | 30% | Trình bày và phản biện một bài nghiên cứu |
| Đồ án cuối kỳ | Buổi 13–15 | 50% | Thuyết trình đồ án, làm theo dạng một paper |

- Thứ tự thuyết trình của các nhóm được **bốc ngẫu nhiên**.

### Nội dung trọng tâm

- Xử lý ảnh y tế.
- Machine learning, deep learning và các foundation model.
- Kết hợp ảnh với dữ liệu lâm sàng (multimodal).
- Thuyết trình bài báo và làm đồ án.

### Lộ trình theo buổi

| Buổi (giảng viên gọi là "tuần") | Nội dung |
|---|---|
| 1–3 | Kiến thức nền tảng, chủ yếu là học có giám sát (supervised) và học không giám sát (unsupervised) |
| 4–6 | CNN, Transformer, mô hình lai (hybrid, kết hợp CNN và Transformer). Trong ghi chép gốc ghi "tuần 4–12"; có thể ý là phần CNN/Transformer kéo dài đến hết buổi 12, xen giữa là các buổi thuyết trình |
| 7–9 | Thuyết trình bài nghiên cứu |
| 10–12 | Mô hình lai và các chủ đề nâng cao |
| 13–15 | Thuyết trình đồ án, làm giống một paper |

### Nhóm

- Chia nhóm ngay buổi 1, **tối thiểu 5 người**.
- Đồ án làm theo cấu trúc của một bài nghiên cứu khoa học.
- **Nhóm trưởng** phụ trách:
  - [ ] điểm danh sĩ số nhóm;
  - [ ] gửi tên paper chọn để thuyết trình;
  - [ ] nộp báo cáo và nhật ký đóng góp;
  - [ ] đề xuất cộng điểm quá trình cho thành viên.

## 0.2. So sánh với đề cương

Đối chiếu với [`docs/01-de-cuong.md`](../../docs/01-de-cuong.md). Những điểm khác nhau nên hỏi lại giảng viên hoặc theo thông báo chính thức.

| Mục | Trên lớp | Đề cương | Ghi chú |
|---|---|---|---|
| Tỷ lệ điểm | 20 / 30 / 50 | 20 / 30 / 50 | Khớp |
| Thành phần điểm quá trình | Điểm danh, trả lời QA, đặt câu hỏi cho nhóm thuyết trình | Trắc nghiệm ngắn (10%) và chuyên cần (10%) | **Khác.** Trên lớp không nhắc trắc nghiệm, nhưng có thêm phần đặt câu hỏi cho nhóm khác. Nên chuẩn bị cả hai: ôn trắc nghiệm và ghi câu hỏi khi nghe thuyết trình |
| Quy định vắng | Vắng quá 3 buổi, trừ 50% | Vắng quá 3 buổi **tính từ buổi 4 trở đi**, trừ 50% | Đề cương chi tiết hơn; an toàn nhất là không vắng buổi nào từ buổi 4 |
| Số người mỗi nhóm | Tối thiểu 5 | 5–6 | Gần khớp; đề cương có giới hạn trên là 6 |
| Buổi 1–3 | Supervised và unsupervised learning | Buổi 1: tổng quan; buổi 2: xử lý ảnh; buổi 3: radiomics, SVM, RF, đánh giá | Trên lớp có nhắc **unsupervised**, đề cương không ghi. Unsupervised cũng là nền cho học tự giám sát ở buổi 11 |
| Buổi 4–6 | CNN, Transformer, hybrid | Buổi 4: CNN; buổi 5: phân đoạn U-Net; buổi 6: ViT, Swin | Đề cương để hybrid ở buổi 10 |
| Buổi 7–9, 10–12, 13–15 | | | Khớp |
| Đánh số buổi và ngày | Gọi là "tuần" | 15 buổi, đánh số buổi | Nếu lớp nghỉ một tuần (ví dụ Tết), **số buổi giữ nguyên, chỉ ngày học bị lùi**. Repo luôn theo số buổi |

## 0.3. Việc cần làm ngay

Gộp với danh sách trong [`README.md`](README.md):

- [ ] Chốt nhóm (5–6 người) và nhóm trưởng; gửi danh sách cho giảng viên.
- [ ] Tạo `CONTRIBUTIONS.md` ở gốc repo để làm nhật ký đóng góp (mẫu ở 0.4).
- [ ] Chọn paper thuyết trình (buổi 7–9) **trước khi bốc thăm thứ tự**, vì nhóm thuyết trình sớm sẽ có ít thời gian chuẩn bị. Nên chọn paper gốc của hướng đồ án: [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md), giai đoạn 2.
- [ ] Ôn supervised và unsupervised learning cho buổi 1–3 (tài liệu ở 0.4).
- [ ] Mỗi buổi có nhóm thuyết trình, chuẩn bị sẵn 1–2 câu hỏi theo khung phản biện trong [`docs/02-lo-trinh-hoc-tap.md`](../../docs/02-lo-trinh-hoc-tap.md) (split theo bệnh nhân, test ngoài, baseline, CI, khả năng tái lập). Câu hỏi này được tính vào điểm quá trình.

## 0.4. Tài liệu bổ sung cho các ý trên lớp

**Supervised và unsupervised learning (buổi 1–3).** Hai giáo trình trong đề cương đều đọc miễn phí trên mạng:

| Tài liệu | Phần nên đọc | Link |
|---|---|---|
| Prince S.J.D., *Understanding Deep Learning*, MIT Press, 2023 | Chương 1 (giới thiệu các loại học), chương 2 (supervised learning), chương 14 (unsupervised learning) | <https://udlbook.github.io/udlbook/> |
| Zhang A. et al., *Dive into Deep Learning*, Cambridge University Press, 2023 | Chương 1, mục "Kinds of Machine Learning Problems" | <https://d2l.ai/chapter_introduction/index.html> |

**Đọc và thuyết trình một bài báo (buổi 7–9).**

| Tài liệu | Vì sao đọc | Link |
|---|---|---|
| Keshav S., "How to read a paper," *ACM SIGCOMM Computer Communication Review* 37(3):83–84 (2007) | Cách đọc ba lượt; 2 trang | <https://doi.org/10.1145/1273445.1273458> |
| Varoquaux & Cheplygina 2022 | Danh sách lỗi phương pháp luận để đặt câu hỏi phản biện | [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục A |
| CLAIM 2024 | Dùng như checklist khi phản biện bài ảnh y khoa | [`docs/05-tai-lieu-tham-khao.md`](../../docs/05-tai-lieu-tham-khao.md), mục H |

**Đồ án theo dạng paper.** Dàn ý, quy tắc thực nghiệm và mốc thời gian ở [`docs/04-ke-hoach-paper.md`](../../docs/04-ke-hoach-paper.md).

**Nhật ký đóng góp.** Có thể ghi vai trò theo **CRediT** (Contributor Roles Taxonomy, NISO), là bộ 14 vai trò chuẩn mà nhiều tạp chí dùng, ví dụ *Conceptualization*, *Methodology*, *Software*, *Formal analysis*, *Writing – original draft*. Paper nộp sau này thường yêu cầu mục này. Link: <https://credit.niso.org/>.

Mẫu `CONTRIBUTIONS.md`:

```markdown
| Ngày | Thành viên | Việc đã làm | Vai trò CRediT | Link (commit, file, slide) |
|---|---|---|---|---|
| 24/12/2026 | ... | Lập nhóm, tạo repo | Project administration | ... |
```

*Kiểm chứng:* DOI của Keshav 2007 đã tra qua Crossref; các link UDL, D2L, CRediT đã mở được ngày 25/12/2026.
