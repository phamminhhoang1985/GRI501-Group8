# GRI501 Group 8 — Bộ khung dự án Claude Code

Bộ khung này giúp 5 thành viên **Group 8** môn **GRI501-SP27-MSA36HN** (giảng viên: Đức Lê Minh, `le.m.duc@gmail.com`) viết **Individual Project Proposal (30%)** một cách đồng nhất, đúng rubric và đúng chuẩn IEEE, để sau đó tổng hợp thành **Group Proposal (60%) + 10–12 slide**.

- **Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
- **Code nền:** dự án `DoAn` (Local-Code-Guard, quét mã cục bộ chỉ bằng CPU).
- **Căn chỉnh chiến lược quốc gia:** QĐ 21/2026/QĐ-TTg — Nhóm 1 (Công nghệ số: AI, điện toán biên/chạy cục bộ) và Nhóm 7 (An ninh mạng).

> **Quan trọng:** Claude chỉ là trợ lý. Bạn vẫn là tác giả, vẫn phải tự đọc bài báo thật, tự kiểm chứng trích dẫn và số liệu trước khi đưa vào Google Doc.

## 1. Phân công trong nhóm

| Thư mục | Thành viên | Mảng phụ trách |
|---|---|---|
| `members/01-pham-minh-hoang/` | Phạm Minh Hoàng (nhóm trưởng) | Quy trình quét cục bộ trên CPU: CLI, pre-commit, CI, SARIF |
| `members/02-doan-dam-quan/` | Đoàn Đàm Quân | Tầng 1: bộ lọc clone cú pháp AST + MinHash/LSH |
| `members/03-duong-long-son/` | Dương Long Sơn | Tầng 2: clone ngữ nghĩa Type-3/4 bằng UniXcoder + FAISS |
| `members/04-le-thanh-phuong-nam/` | Lê Thanh Phương Nam | Tối ưu lượng tử hóa ONNX và chỉ mục vector trên CPU |
| `members/05-nguyen-cong-trong/` | Nguyễn Công Trọng | Kho tham chiếu gắn giấy phép, nhận diện SPDX và phân loại rủi ro |

Mỗi thư mục đã có sẵn `outline.md` — dàn ý đề tài cá nhân của bạn.

## 2. Cấu trúc bộ khung

```text
.
├── README.md                  ← file này
├── CLAUDE.md                  ← luật làm việc cho Claude Code (tự động được đọc)
├── .claude/commands/          ← 3 lệnh mẫu
│   ├── summarize-paper.md
│   ├── check-rubric.md
│   └── check-ieee.md
├── docs/
│   ├── tom_tat_mon_hoc.md     ← tóm tắt yêu cầu môn học
│   ├── rubrics.md             ← rubric 8 tiêu chí / 100 điểm
│   └── article_summary_template.md ← mẫu tóm tắt bài báo
├── members/<tên>/
│   ├── outline.md
│   ├── papers/                ← .bib, PDF, ghi chú bài báo thật
│   └── drafts/                ← bản nháp từng mục
└── group/                     ← proposal nhóm và kế hoạch 12 slide
```

## 3. Hướng dẫn nhanh (từng bước)

### Bước 1 — Lấy bộ khung về máy

- **Nếu bộ khung nằm trên Git:** `git clone https://github.com/phamminhhoang1985/GRI501-Group8.git` rồi `cd` vào thư mục vừa clone.
- **Nếu nhận file `.zip`:** giải nén rồi `cd` vào thư mục `gri501-group8-claude-kit`.

Nếu có `DoAn`, nên đặt `DoAn` cạnh thư mục này (hoặc copy vào trong) để Claude đọc được đúng module bạn phụ trách.

### Bước 2 — Mở bằng Claude Code

Cài Claude Code nếu chưa có (xem hướng dẫn chính thức tại https://docs.claude.com/en/docs/claude-code), sau đó trong thư mục bộ khung gõ:

```bash
claude
```

Claude Code tự đọc `CLAUDE.md`, nên nó đã biết cấu trúc đề xuất, rubric, quy định IEEE và **3 quy tắc bắt buộc** ở mục 5.

Nói cho Claude biết bạn là ai, ví dụ: *"Tôi là Dương Long Sơn, hãy đọc outline của tôi trong members/03-duong-long-son/."*

### Bước 3 — Đưa tài liệu thật vào `papers/`

1. Tìm bài trên Google Scholar (ưu tiên ~5 năm gần nhất), đọc Abstract + Conclusion, lưu vào **collection riêng của bạn** trong Zotero Group library của Group 8.
2. Trong Zotero, chọn các bài đã lưu → chuột phải → **Export Collection/Items…** → định dạng **BibTeX** → lưu file vào `members/<thư-mục-của-bạn>/papers/` (ví dụ `references.bib`).
3. Có thể chép thêm PDF bài báo hoặc ghi chú/tóm tắt bài vào cùng thư mục `papers/`.

Claude **chỉ được trích dẫn** những bài có trong `papers/` của bạn.

### Bước 4 — Dùng 3 lệnh mẫu

Gõ `/` trong Claude Code để thấy danh sách lệnh.

| Lệnh | Dùng khi nào | Ví dụ |
|---|---|---|
| `/summarize-paper` | Tóm tắt một bài báo thật theo mẫu của thầy, kèm đoạn note để dán vào Zotero | `/summarize-paper members/03-duong-long-son/papers/unixcoder.pdf` |
| `/check-rubric` | Rà bản nháp theo 8 tiêu chí rubric, kiểm tra ≥10 trích dẫn đã kiểm chứng, mục tiêu SMART, khung ABC, ranh giới đề tài | `/check-rubric members/03-duong-long-son/drafts/proposal_draft.md` |
| `/check-ieee` | Rà hình thức IEEE: trích dẫn [1], không APA/Harvard, đoạn văn thay gạch đầu dòng, caption bảng/hình, sẵn sàng cho IEEE journal một cột | `/check-ieee members/03-duong-long-son/drafts/proposal_draft.md` |

Cách làm gợi ý: viết từng mục theo `outline.md` vào `drafts/` (ví dụ `drafts/01_introduction.md`), mỗi khi xong vài mục thì chạy `/check-rubric` và `/check-ieee`, sửa rồi mới chuyển sang Google Doc.

### Bước 5 — Cập nhật dần lên Google Doc (version log)

Tiêu chí **Presentation (10 điểm)** chấm cả **version log của Google Doc**. Vì vậy:

1. Tạo Google Doc cá nhân từ template MSE, thêm bảng **version log** (phiên bản, ngày, người sửa, nội dung sửa, góp ý đã xử lý).
2. Sau mỗi buổi làm việc và sau mỗi vòng literature review (**Workshop 2.3, 3.2, 4.2**), chuyển phần đã hoàn thành lên Google Doc và ghi thêm một dòng version log.
3. Chèn trích dẫn bằng **plugin Zotero** trong Google Docs để có *embedded Zotero citation*.
4. Chia sẻ quyền **Edit** cho `le.m.duc@gmail.com` và các thành viên nhóm.
5. **Không** viết hết ở máy rồi dán một lần vào phút cuối — như vậy version log sẽ trống.

Khi nộp bản cuối, theo yêu cầu của thầy: nộp **file text chứa link** Google Doc (bài nhóm thêm link Google Slides).

## 4. Ba quy tắc bắt buộc

1. **Không bịa tài liệu tham khảo.** Chỉ trích dẫn bài có thật trong `papers/` của bạn hoặc file `.bib` Zotero đã kiểm chứng. Danh sách bài gợi ý trong `outline.md` mục 7.3 chỉ để đi tìm, **chưa được kiểm chứng**. Nếu thiếu nguồn, Claude sẽ ghi `[CITATION NEEDED]` để bạn tự tìm.
2. **Không bịa số liệu.** Chỉ dùng số đã đo thật trong `DoAn` (và đối chiếu lại file gốc) hoặc số bạn tự chạy và lưu log. Mục tiêu chưa đạt được chỉ viết trong *Expected Results* / *Evaluation Plan*.
3. **Cập nhật Google Doc dần dần** để có version log tốt (xem Bước 5).

## 5. Lưu ý khi làm việc chung

- Chỉ sửa trong thư mục `members/<tên-của-bạn>/` của mình để tránh xung đột khi nhiều người cùng đẩy lên Git.
- Không đưa file nhạy cảm (mật khẩu, token, `.env`) vào repo.
- Phần tổng hợp bài nhóm xem `group/README.md`.
