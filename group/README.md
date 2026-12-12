# Group 8 — Proposal nhóm (60%) và 10–12 slide

Thư mục này dành cho phần làm chung của nhóm: **Group Project Proposal (60%)** (Google Doc) và **10–12 slide** thuyết trình (Google Slides, để công khai xem). Nhóm trưởng nộp file text chứa link Doc + Slides; Doc chia sẻ quyền Edit cho `le.m.duc@gmail.com`.

**Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development* — là **khái quát tối thiểu** của 5 đề tài cá nhân (Workshop 2.2).

## Gợi ý chia file trong thư mục này

- `group_proposal_draft.md` — bản nháp proposal nhóm theo cùng template MSE (bìa + 7 mục).
- `slides_outline.md` — nội dung từng slide.
- `shared_terminology.md` — bộ thuật ngữ chung (clone Type-1/2/3/4, Tier 1/Tier 2, mức rủi ro CLEAN/LOW/MEDIUM/HIGH/CRITICAL).
- `version_log.md` — bản sao version log của Google Doc nhóm (không bắt buộc).

## Phân bổ 12 slide cho 5 thành viên

| Slide | Nội dung | Phụ trách chính |
|---|---|---|
| 1 | Title – Team (số nhóm, tiêu đề nhóm, họ tên đủ thành viên) | Phạm Minh Hoàng |
| 2 | Context & problem (AI-assisted development, rủi ro clone/license, yêu cầu chạy cục bộ trên CPU) | Phạm Minh Hoàng |
| 3 | Gap, objectives (SMART), research questions | Phạm Minh Hoàng (tổng hợp từ 5 đề tài) |
| 4 | Related work (tổng hợp literature review của 5 nhánh + bảng so sánh) | Cả nhóm; Hoàng ghép |
| 5 | Overall architecture (sơ đồ phễu 2 tầng + license + workflow) | Cả nhóm; Hoàng ghép |
| 6 | Tier-1 syntactic filter (AST + MinHash/LSH) | Đoàn Đàm Quân |
| 7 | Tier-2 semantic detection (UniXcoder + FAISS, Type-3/4) | Dương Long Sơn |
| 8 | CPU optimisation (ONNX quantisation, chỉ mục vector) | Lê Thanh Phương Nam |
| 9 | License engine (SPDX, ma trận tương thích, kho tham chiếu) | Nguyễn Công Trọng |
| 10 | Workflow integration & demo (CLI, pre-commit, CI, SARIF) | Phạm Minh Hoàng |
| 11 | Plan / Gantt & risks | Phạm Minh Hoàng (gom kế hoạch 5 người) |
| 12 | Expected results, evaluation, references | Cả nhóm; mỗi người đóng góp bảng/biểu đồ của mình |

## Cách tổng hợp literature review của 5 người

1. **Một câu problem statement và một bộ thuật ngữ chung** do nhóm trưởng chốt trước khi ghép.
2. **Gom theo luồng phễu**, không ghép cơ học theo từng người:
   - Bối cảnh chung: AI code generation, rủi ro memorization/license, software supply-chain security (collection của Hoàng, collection `G8-Shared`).
   - Tier 1: syntactic clone detection, AST, MinHash/LSH (`G8-Quân-Tier1`).
   - Tier 2: semantic clone detection, code embeddings (`G8-Sơn-Tier2`).
   - CPU: quantisation Transformer, ANN trên CPU (`G8-Nam-CPU-Opt`).
   - License: SPDX, nhận diện và tương thích giấy phép, license-aware corpus (`G8-Trọng-License`).
   - Kết: đoạn tổng hợp nêu gap chung của cả hệ thống.
3. **Mỗi bài chỉ xuất hiện một lần** trong danh sách tham khảo nhóm; nếu nhiều người cùng dùng, nhóm trưởng giữ một mục.
4. **Chỉ dùng bài đã kiểm chứng** trong Zotero Group library; trích dẫn IEEE bằng plugin Zotero.
5. **Section 3 (Proposed Solution) và Section 6 (Evaluation)** của proposal nhóm: mỗi người viết một mục con cho mảng của mình, nhóm trưởng thống nhất văn phong.
6. **Dữ liệu đánh giá chung:** cả 5 người dùng cùng tập `data/synthetic_testset.json` (+ tập mở rộng) để số liệu so sánh được với nhau. Số liệu phải là số đo thật; mục tiêu chưa đo chỉ ghi ở Expected Results.
7. Cập nhật Google Doc nhóm dần theo các vòng Workshop 2.3 / 3.2 / 4.2 và ghi version log.

Có thể dùng `/check-rubric group/group_proposal_draft.md` và `/check-ieee group/group_proposal_draft.md` cho bản nháp nhóm (khi đó nói rõ với Claude đây là bài nhóm).
