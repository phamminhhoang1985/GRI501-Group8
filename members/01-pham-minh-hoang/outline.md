# Dàn ý Individual Project Proposal (30%) — Phạm Minh Hoàng

> **Môn:** GRI501 (GRI501-SP27-MSA36HN) — Graduation Internship | **Giảng viên:** Đức Lê Minh (le.m.duc@gmail.com)
> **Nhóm:** Group 8 | **Vai trò:** Group 8 Leader (nhóm trưởng, nộp bài nhóm)
> **Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
> **Căn chỉnh chiến lược quốc gia:** QĐ 21/2026/QĐ-TTg (hiệu lực 1/7/2026) — **Nhóm 1** (Công nghệ số: AI, dữ liệu lớn, điện toán biên/chạy cục bộ) và **Nhóm 7** (An ninh mạng — an toàn chuỗi cung ứng phần mềm).

## Tiêu đề đề tài (dùng cho registry `MSA36HN-project-registry`)

**Develop a CPU-Only Local Scanning Workflow (CLI, Pre-commit, CI) to Detect Code-Clone and License Risks in AI-Assisted Development**

Domain gợi ý cho registry: *Kỹ thuật:* AI/NLP for code, Software Engineering; *Nghiệp vụ:* Software supply-chain security / license compliance.

> **Lưu ý cách dùng:** Đây là **dàn ý** (không phải bản proposal hoàn chỉnh). Hãy viết bản tiếng Anh trên Google Doc theo template MSE, bám đúng các heading bên dưới, viết thành đoạn văn hoàn chỉnh (hạn chế gạch đầu dòng), trích dẫn IEEE [1], [2–4] bằng Zotero, và chia sẻ quyền Edit cho le.m.duc@gmail.com. Các số liệu baseline lấy từ báo cáo/benchmark trong repo `DoAn` (Local-Code-Guard) — **hãy mở lại file gốc để đối chiếu trước khi trích dẫn**. Các bài báo ở mục 7 là *gợi ý để tìm và kiểm chứng trên Google Scholar* (xác nhận năm, nơi đăng, DOI trước khi đưa vào Zotero).

---

## 0. Cover page

- Tiêu đề: (như trên) | Giảng viên: Đức Lê Minh | Nhóm: Group 8 | Họ tên + MSSV: Phạm Minh Hoàng (MSSV: ___) | Địa điểm/năm: *Hanoi, 2026*.
- Google Doc đặt tên dạng: `GRI501_G8_Individual_Phạm_Minh_Hoàng` và bật **version log** (bảng ở đầu hoặc cuối tài liệu: phiên bản, ngày, người sửa, nội dung sửa, góp ý đã xử lý) — tiêu chí Presentation (10đ).

## 1. Introduction

### 1.1 Context

Trợ lý lập trình AI (GitHub Copilot, ChatGPT, Cursor…) đã trở thành một phần của quy trình phát triển phần mềm; nhiều nghiên cứu cho thấy mô hình sinh mã có thể tái tạo nguyên văn hoặc gần nguyên văn đoạn mã trong dữ liệu huấn luyện, trong đó có mã giấy phép copyleft (GPL/AGPL). Doanh nghiệp (đặc biệt trong ngành ô tô/nhúng) thường **không được phép đưa mã nguồn ra dịch vụ đám mây bên ngoài** để quét, và nhiều máy phát triển không có GPU.
Chiến lược công nghệ quốc gia (QĐ 21/2026/QĐ-TTg) ưu tiên AI/điện toán biên (Nhóm 1) và an ninh mạng, an toàn chuỗi cung ứng (Nhóm 7) — đề tài nằm đúng giao điểm của hai nhóm này. *(Viết 1–2 câu số liệu mở đầu có trích dẫn Zotero, ví dụ về tỷ lệ mã do AI sinh ra hoặc tỷ lệ mã sinh ra trùng mã có license.)*

### 1.2 Problem statement

Công cụ phát hiện clone/license hiện có hoặc (i) chạy trên đám mây/cần GPU, (ii) tách rời khỏi quy trình hằng ngày của lập trình viên (phải chạy thủ công), hoặc (iii) chỉ giải quyết **một** loại rủi ro (clone *hoặc* license). Vì vậy mã do AI gợi ý thường được commit mà không qua kiểm tra clone/license nào.
Vấn đề cụ thể của đề tài: *thiếu một quy trình quét cục bộ, chỉ dùng CPU, nhúng vào CLI–pre-commit–CI, tổng hợp được cả tín hiệu clone lẫn rủi ro giấy phép trong một báo cáo chuẩn hoá, đủ nhanh để không cản trở lập trình viên.*

### 1.3 Research gap

Các hệ thống SCA/clone hiện hữu (ví dụ ScanCode, FOSSology, SourcererCC, NiCad) không được thiết kế quanh **vòng lặp phát triển có AI hỗ trợ** và ràng buộc **CPU + offline**; ít công trình đo **độ trễ theo từng commit/PR, RAM đỉnh và mức chấp nhận của lập trình viên** cho một phễu clone + license.
Trong `DoAn` đã có lõi phát hiện (Tier 1/Tier 2) nhưng chưa có lớp tích hợp quy trình, chưa có định dạng báo cáo chuẩn công nghiệp (SARIF) và chưa có bộ mẫu mã do AI sinh ra để đánh giá end-to-end.

### 1.4 SMART objectives

Một mục tiêu chính + 2–3 mục tiêu cụ thể (Session 2), mỗi mục tiêu có chỉ số, ngưỡng và thời hạn trong 3 tháng:

1. **Mục tiêu chính:** Trong 12 tuần, thiết kế và hiện thực workflow quét cục bộ CPU-only (CLI + pre-commit + CI + báo cáo JSON/SARIF) trên nền Local-Code-Guard, và đánh giá end-to-end trên ≥200 mẫu mã (gồm ≥50 mẫu do AI sinh ra).
2. **MT1 (Hiệu năng):** Quét một commit thông thường (≤20 hàm thay đổi) có độ trễ trung bình ≤5 giây ở chế độ ‘chỉ quét diff’ trên laptop CPU 4–8 nhân, RAM đỉnh ≤2 GB (ngưỡng chốt lại sau khi đo baseline ở tuần 3).
3. **MT2 (Chất lượng tổng hợp):** Báo cáo hợp nhất clone + license đạt F1 ≥ 85% và tỷ lệ cảnh báo giả end-to-end ≤ 10% trên tập kiểm thử end-to-end.
4. **MT3 (Khả dụng):** Báo cáo SARIF 2.1.0 hợp lệ (qua validator) và hiển thị được trong VS Code/GitHub code scanning; khảo sát SUS ≥ 68 với ≥ 8 lập trình viên (nhóm + đồng nghiệp).

### 1.5 Research questions

1. RQ1: Workflow CLI–pre-commit–CI cục bộ trên CPU có thể đạt độ trễ và RAM ở mức nào để lập trình viên chấp nhận được?
2. RQ2: Việc hợp nhất tín hiệu clone và license thành một mức rủi ro duy nhất ảnh hưởng thế nào đến tỷ lệ cảnh báo giả/bỏ sót so với dùng riêng từng tín hiệu?
3. RQ3: Mã do trợ lý AI sinh ra khác mã người viết thế nào về tỷ lệ bị gắn cờ clone/license khi quét bằng workflow này?
4. RQ4: Lập trình viên đánh giá mức độ hữu ích và gây phiền của cảnh báo (usability) ra sao?

### 1.6 Scope

**Trong phạm vi:**

- Ngôn ngữ Python (theo repo hiện tại), có thể thêm giao diện mở rộng cho ngôn ngữ khác do bạn Quân phát triển.
- Tích hợp: CLI, Git pre-commit hook (khung pre-commit), GitHub Actions/GitLab CI chạy runner CPU.
- Đầu ra: JSON + SARIF; tổng hợp rủi ro dựa trên kết quả Tier 1/Tier 2 và `LICENSE_RISK_MAP` (do Trọng nâng cấp).
- Tập đánh giá end-to-end gồm mã người viết + mã do ≥2 trợ lý AI sinh ra theo prompt chuẩn hoá.

**Ngoài phạm vi (nói rõ để tránh bị trừ điểm ‘thiếu tập trung’ hoặc trùng với 4 bạn còn lại):**

- Không cải tiến thuật toán AST/MinHash (thuộc Quân), mô hình embedding/ngưỡng (thuộc Sơn), lượng tử hoá/ANN (thuộc Nam), bộ phân loại giấy phép SPDX (thuộc Trọng).
- Không xây IDE plugin hoàn chỉnh, không dịch vụ đám mây, không tư vấn pháp lý về giấy phép.

## 2. Background and Related Work

Mỗi nhóm chủ đề dưới đây là một tiểu mục; mỗi tiểu mục dẫn ≥2–3 bài (tổng ≥10 bài trong Zotero để đạt **Excellent** tiêu chí Literature review). Kết thúc phần này bằng một bảng so sánh (TABLE I) *công trình – kỹ thuật – dữ liệu – điểm mạnh – hạn chế – liên hệ với đề tài của bạn* và 1 đoạn chốt gap.

- **2.1 AI code generation & rủi ro license/memorization** — Codex/Copilot evaluation, nghiên cứu về mã sinh ra trùng dữ liệu huấn luyện, an toàn mã do AI sinh.
- **2.2 Software supply-chain security & SCA** — công cụ SCA, quy trình DevSecOps, shift-left security.
- **2.3 Static-analysis tooling in CI/pre-commit & developer adoption** — vì sao lập trình viên bỏ công cụ phân tích tĩnh (false positive, độ trễ).
- **2.4 Định dạng báo cáo & tích hợp** — SARIF, GitHub code scanning, SonarQube generic issue format.
- **2.5 Usability evaluation** — System Usability Scale (SUS), NASA-TLX, nghiên cứu về mức chấp nhận công cụ.
- **2.6 (Tổng quan rất ngắn, để bạn khác đi sâu)** — tham chiếu sang clone detection/embedding/quantization/license ở mức 1–2 câu và trỏ tới đề tài của 4 bạn.

## 3. Proposed Solution

### 3.1 Solution description

Mô tả giải pháp đối chiếu từng gap ở 1.3 (gap → thành phần giải pháp tương ứng). Phần này chiếm **25 điểm** — viết kỹ nhất.

### 3.2 Phần đang có trong repo `DoAn` (baseline có thể tái sử dụng)

- `scan.py` — điểm vào CLI quét file/thư mục, in và xuất kết quả; cơ sở để bọc thành pre-commit hook và bước CI.
- `pipeline.py` — lớp `HybridDetectionPipeline` với các hàm `scan_code`, `scan_file`, `scan_directory`; chứa phễu 2 tầng và `LICENSE_RISK_MAP` (đầu vào cho tổng hợp rủi ro).
- `reports/scan_output.json` — định dạng báo cáo JSON hiện tại; cần đối chiếu schema để thiết kế ánh xạ sang SARIF 2.1.0.
- `thao_tac_demo.md` — kịch bản demo CLI hiện có; dùng làm cơ sở cho kịch bản usability test và demo slide.

**Baseline đo được trong `DoAn` (dùng làm điểm xuất phát để chứng minh cải thiện):**

- Đường ống đầy đủ (Hybrid FP32): Precision 97.62%, Recall 82.0%, F1 89.13%, 66.02 ms/hàm (số liệu của toàn phễu — đề tài này dùng làm ‘đầu vào’ cho workflow, không tối ưu lại mô hình).
- Hiện chỉ có CLI chạy tay; **chưa có** pre-commit hook, CI template, báo cáo SARIF, chưa có chế độ ‘chỉ quét phần thay đổi (diff)’, chưa có tập mẫu code do AI sinh ra, mới hỗ trợ Python.
- Cần đo thêm (việc của đề tài): thời gian khởi động (load model ONNX), thời gian quét theo kích thước commit/PR, RAM đỉnh, tỷ lệ cảnh báo giả end-to-end.

### 3.3 Architecture diagram

Vẽ sơ đồ bằng Google Drawings / draw.io / Mermaid (hình: caption dưới, sentence case; ghi nguồn nếu tái sử dụng). Gợi ý nội dung sơ đồ:

```text
[Developer / AI assistant]
        │  git commit / pull request
        ▼
 ┌───────────────┐     ┌───────────────────────┐
 │ pre-commit    │ ──► │  scan.py (CLI)        │ ◄── CI runner (CPU) 
 │ hook (diff)   │     │  scan_file/directory  │
 └───────────────┘     └──────────┬────────────┘
                                  ▼
                   HybridDetectionPipeline.scan_code
        Tier 1: AST normalise + MinHash/LSH  (Quân)
        Tier 2: UniXcoder ONNX + FAISS       (Sơn, Nam)
        License lookup + SPDX risk           (Trọng)
                                  ▼
            Risk Aggregator (CLEAN / LOW / MEDIUM / HIGH / CRITICAL)
                                  ▼
        Report writer: JSON  +  SARIF 2.1.0  +  console summary
                                  ▼
          Block / warn / allow (exit code)  → developer feedback
```

### 3.4 Technology and tool justification (TABLE II)

| Công nghệ/công cụ | Vai trò | Lý do chọn (và phương án thay thế đã cân nhắc) |
|---|---|---|
| Python 3, CLI (argparse/typer) | Giao diện `scan.py` | Đã dùng trong repo; dễ đóng gói pip. |
| pre-commit framework / Git hooks | Chạy quét trên file staged | Chuẩn công nghiệp, cấu hình bằng YAML; thay thế: hook thô bash (khó bảo trì). |
| GitHub Actions / GitLab CI (runner CPU) | Quét PR | Miễn phí cho repo nhỏ; không cần GPU. |
| SARIF 2.1.0 (OASIS) | Báo cáo chuẩn | Hiển thị trực tiếp trong VS Code/GitHub; thay thế: JSON riêng (không tương thích công cụ). |
| git diff + cache (hash nội dung → kết quả) | Chỉ quét phần đổi | Giảm độ trễ; đây là đóng góp kỹ thuật chính để đạt MT1. |
| psutil / time.perf_counter / tracemalloc | Đo độ trễ và RAM | Nhẹ, thuần Python. |
| Mã do AI sinh (Copilot/ChatGPT/…) | Tập kiểm thử | Cần prompt chuẩn hoá và ghi rõ phiên bản mô hình. |

### 3.5 Methodology (15 điểm) — ABC framework (Stol & Fitzgerald, 2018)

- Loại nghiên cứu: **Solution-seeking** (xây dựng và đánh giá một workflow/artefact — hướng design science).
- Chiến lược ABC đề xuất: **Experimental simulation** (chạy workflow trên kho mã/commit mô phỏng, kiểm soát được: *rigour* cao, *realism* trung bình) kết hợp **Judgement study** nhỏ (khảo sát SUS ≥8 lập trình viên: *generalisability*/*realism* tốt hơn). Trong bảng 8 chiến lược của Workshop 3.1, nêu rõ chiến lược nào ưu tiên A (generalisability), B (control), C (realism) và lý do — **nhóm chốt lại lựa chọn cuối với giảng viên**.
- Trong kế hoạch 3 tháng nêu 3 nghiên cứu nhỏ: (S1) đo hiệu năng/RAM; (S2) đo chất lượng end-to-end trên mã người vs AI; (S3) khảo sát usability.

**Quy trình phương pháp:**

1. Thiết lập môi trường đo chuẩn (CPU, RAM, hệ điều hành, phiên bản thư viện) và chạy lại baseline `DoAn` ≥3 lần.
2. Thu thập/tạo tập mã: (a) `data/synthetic_testset.json` làm nền; (b) mã người viết từ repo FOSS có license rõ ràng; (c) mã do ≥2 trợ lý AI sinh theo ≥20 prompt chuẩn hoá (tác vụ thuật toán, I/O, web, crypto…).
3. Hiện thực lớp tích hợp: `diff` → quét chọn lọc → cache → tổng hợp rủi ro → JSON/SARIF → mã thoát.
4. Thực nghiệm S1 (hiệu năng) theo kích thước commit (1, 5, 20, 100 hàm) và số lõi CPU (1, 2, 4, 8).
5. Thực nghiệm S2 (chất lượng end-to-end): so sánh 3 cấu hình — chỉ clone, chỉ license, hợp nhất; báo cáo Precision/Recall/F1/FPR có khoảng tin cậy.
6. Thực nghiệm S3 (usability): nhiệm vụ cài đặt + xử lý 3 cảnh báo, đo thời gian hoàn thành, SUS, phỏng vấn ngắn.
7. Phân tích, thảo luận threats to validity, viết báo cáo; cập nhật version log sau mỗi vòng góp ý v1.0 → v2.0.

## 4. Project Plan

### 4.1 Phases and 3-month Gantt (12 tuần)

| Giai đoạn | Công việc chính | Tuần | Sản phẩm bàn giao |
|---|---|---|---|
| P1 Khởi động & Literature | Chốt tiêu đề/registry, Scholar–Zotero ≥15 bài, chạy lại baseline | W1–W3 | Doc v0.1, Zotero collection, log baseline |
| P2 Thiết kế | Kiến trúc workflow, schema SARIF, protocol thực nghiệm, prompt AI | W3–W5 | Sơ đồ kiến trúc, protocol, bộ prompt |
| P3 Hiện thực | Pre-commit hook, chế độ diff, cache, SARIF writer, mẫu CI YAML | W5–W8 | Prototype v0.5 + test |
| P4 Thực nghiệm | S1 hiệu năng, S2 end-to-end, S3 usability | W8–W11 | Số liệu, bảng, biểu đồ |
| P5 Hoàn thiện | Viết proposal v1.0 → v2.0, slide, rà soát IEEE/version log | W10–W12 | Doc cuối, slide phần cá nhân |

Vẽ Gantt thành hình (Google Sheets/draw.io), cột = W1…W12, đánh dấu mốc: *M1* (W2: chốt tiêu đề, registry), *M2* (W4: Lit-review ≥10 bài + baseline chạy lại), *M3* (W8: prototype), *M4* (W11: kết quả đánh giá), *M5* (W12: v1.0/v2.0 + slide).

### 4.2 Feasibility, risks and resources

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Độ trễ khởi động model lớn làm hook chậm | Cao | Daemon/lazy-load, chỉ gọi Tier 2 khi Tier 1 không kết luận, cache theo hash. |
| Thiếu tập mã AI sinh ra đại diện | Trung bình | Prompt chuẩn hoá, ≥2 mô hình, ghi lại phiên bản; chấp nhận quy mô vừa phải. |
| Phụ thuộc kết quả từ 4 bạn (Tier 1/2, license) | Trung bình | Định nghĩa interface/stub sớm (tuần 3) để làm song song, dùng bản `DoAn` hiện tại làm mặc định. |
| Khó tuyển người khảo sát | Thấp | Dùng đồng nghiệp/lớp; tối thiểu 8 người, nêu rõ hạn chế cỡ mẫu. |

**Nguồn lực:** máy CPU-only (không GPU), Python 3.x, repo `DoAn`, Zotero Group library, Google Workspace; công sức ~300 giờ/môn (90 lên lớp + 207 tự học) — ước lượng riêng cho đề tài này khoảng 10–12 giờ/tuần.

## 5. Expected Results

### 5.1 Measurable results

- Độ trễ quét/commit và RAM đỉnh đạt MT1 (số thực đo, có biểu đồ theo kích thước commit và số lõi).
- F1 end-to-end ≥85%, FPR ≤10% (MT2) trên tập ≥200 mẫu; bảng so sánh 3 cấu hình.
- SARIF hợp lệ, hiển thị trên VS Code; SUS ≥68 (MT3).

### 5.2 Deliverables (products)

- Gói workflow: `.pre-commit-config.yaml`, mẫu `ci.yml`, module `sarif_writer`, chế độ `--diff` cho `scan.py`.
- Tập dữ liệu mã người/AI có nhãn (kèm README, license).
- Tài liệu hướng dẫn cài đặt 1 trang + video/GIF demo (dựa trên `thao_tac_demo.md`).
- Proposal cá nhân (Google Doc) + phần slide phụ trách.

## 6. Evaluation Plan

| Tiêu chí | Chỉ số / cách đo | Ngưỡng chấp nhận | Công cụ / dữ liệu |
|---|---|---|---|
| Hiệu năng | ms/commit, ms/hàm, thời gian khởi động, throughput (hàm/giây) | ≤5 s/commit (diff), cold start ≤10 s | `time.perf_counter`, 4 mức kích thước commit |
| Tài nguyên | RAM đỉnh (MB), CPU% | ≤2 GB | `psutil`/`tracemalloc` |
| Chất lượng | Precision/Recall/F1, FPR/FNR end-to-end | F1≥85%, FPR≤10% | Tập ≥200 mẫu có nhãn |
| Ổn định | Tỷ lệ lỗi/crash trên 500 lần chạy, kết quả lặp lại | 0 crash, kết quả xác định | Chạy lặp, seed cố định |
| Khả dụng | SUS, thời gian hoàn thành nhiệm vụ, số cảnh báo bị bỏ qua | SUS≥68 | Khảo sát ≥8 người |
| Đáp ứng yêu cầu | Checklist: offline, CPU-only, SARIF hợp lệ, CI chạy | 100% đạt | Validator SARIF, log CI |

Nêu rõ **threats to validity** (internal: rò rỉ dữ liệu train/test, tuning trên tập test; external: chỉ Python/tập dữ liệu nhỏ; construct: nhãn synthetic ≠ clone thật) và cách giảm (tách dev/test, lặp ≥3 lần lấy mean±std, báo cáo khoảng tin cậy).

## 7. References (IEEE, quản lý bằng Zotero)

### 7.1 Chiến lược Zotero Group library (không trùng với 4 bạn còn lại)

- Tạo/vào **Zotero Group library chung của Group 8**, mỗi người một *collection* riêng, tên: `G8-Hoàng-Workflow`. Gắn tag: `g8, workflow, ai-assisted, supply-chain` + tag trạng thái `to-read / read / cite`.
- Quy trình (Workshop 2.1): Google Scholar, lọc ~5 năm gần nhất (ngoại lệ: bài nền tảng kinh điển), **lướt ≥200 kết quả**, đọc Abstract + Conclusion, lưu vào Zotero; điền *Article summary template* (context, problem, proposal, method, results + threats to validity, limitations) vào note của mỗi bài.
- **Mục tiêu tối thiểu: ≥10 bài đã đọc và được cite thật trong Doc** (cite bằng plugin Zotero để có *embedded Zotero citation*); nên chuẩn bị 15–20 để loại bớt. Chia: ~5 bài nền tảng, ~5 bài gần đây (2021–2026), ~3 bài benchmark/dữ liệu, ~2 bài công cụ cạnh tranh.
- Trước khi thêm bài, kiểm tra trong Group library xem bạn khác đã lưu chưa (tránh trùng); bài dùng chung cho cả nhóm chỉ do nhóm trưởng thêm vào collection *G8-Shared*.
- Ranh giới để không chồng lấn: **bạn chỉ tìm bài về workflow, DevSecOps, AI code generation risk, SARIF, usability**; không thu thập bài về MinHash/AST (Quân), embedding/semantic clone (Sơn), quantization/ANN (Nam), SPDX/license compatibility (Trọng).

### 7.2 Từ khóa Google Scholar (copy dán trực tiếp)

- `"AI code generation" license compliance memorization open-source`
- `"GitHub Copilot" OR "LLM code generation" license violation copyleft`
- `software supply chain security "software composition analysis" tools evaluation`
- `static analysis tools developers adoption false positives "pre-commit" OR "continuous integration"`
- `SARIF static analysis results interchange format`
- `DevSecOps shift-left security scanning pipeline latency`
- `System Usability Scale developer tools evaluation`
- `"on-premise" OR "local" code scanning privacy "source code" confidential LLM`

### 7.3 Danh sách bài gợi ý khởi đầu (cần kiểm chứng trên Scholar trước khi cite)

1. M. Chen et al., “Evaluating large language models trained on code,” arXiv:2107.03374, 2021 (Codex).
2. H. Pearce et al., “Asleep at the keyboard? Assessing the security of GitHub Copilot’s code contributions,” IEEE S&P, 2022.
3. N. Nguyen and S. Nadi, “An empirical evaluation of GitHub Copilot’s code suggestions,” MSR, 2022.
4. N. Carlini et al., “Quantifying memorization across neural language models,” ICLR, 2023.
5. Y. Xu et al., “LiCoEval: Evaluating LLMs on license compliance in code generation,” arXiv, 2024 *(kiểm chứng tên/năm)*.
6. B. Johnson et al., “Why don’t software developers use static analysis tools to find bugs?,” ICSE, 2013.
7. C. Sadowski et al., “Lessons from building static analysis tools at Google,” Commun. ACM, 2018.
8. P. Ombredanne, “Free and open source software license compliance: Tools for software composition analysis,” Computer, IEEE, 2020.
9. OASIS, “Static Analysis Results Interchange Format (SARIF) Version 2.1.0,” OASIS Standard, 2020.
10. P. Vaithilingam et al., “Expectation vs. experience: Evaluating the usability of code generation tools powered by LLMs,” CHI EA, 2022.
11. J. Brooke, “SUS: A ‘quick and dirty’ usability scale,” in Usability Evaluation in Industry, 1996.
12. K.-J. Stol and B. Fitzgerald, “The ABC of software engineering research,” ACM TOSEM, 2018 *(dùng chung cả nhóm — chỉ nhóm trưởng thêm vào G8-Shared)*.
13. Một–hai bài mới (2023–2026) về an toàn chuỗi cung ứng phần mềm/AI-assisted development tìm qua Scholar.

Định dạng IEEE mẫu: *[1] A. Author, B. Author, “Title,” in Proc. Conf., City, Year, pp. x–y.* Bảng: caption trên, IN HOA, số La Mã (TABLE I). Hình: caption dưới.

---

## 8. Đóng góp của đề tài này vào Group 8 Proposal (60%) và 10–12 slide

Tiêu đề nhóm là **khái quát tối thiểu** (Workshop 2.2) của 5 đề tài cá nhân. Phần đóng góp của Phạm Minh Hoàng:

- Là **nhóm trưởng**: viết Introduction chung (context, problem, gap, SMART, RQ) và Section 4–6 mức nhóm (plan, expected results, evaluation tổng hợp end-to-end).
- Cung cấp **kiến trúc tổng thể** và cổng tích hợp mà 4 đề tài còn lại cắm vào (interface Tier 1 / Tier 2 / License / Optimised model).
- Chạy **đánh giá end-to-end cuối cùng** ghép mô-đun của 4 bạn → số liệu chính của proposal nhóm.
- Tổng hợp literature review nhóm từ 5 collection Zotero, thống nhất IEEE, kiểm tra version log, nộp file text chứa link Doc + Slides.

**Slide phụ trách (cấu trúc 12 slide gợi ý: 1 Title–Team; 2 Context & problem; 3 Gap, objectives, RQ; 4 Related work; 5 Overall architecture; 6 Tier-1 syntactic filter; 7 Tier-2 semantic detection; 8 CPU optimisation; 9 License engine; 10 Workflow integration & demo; 11 Plan/Gantt & risks; 12 Expected results, evaluation, references):**

- Slide 1–3 (Title, Context & problem, Gap/Objectives/RQ)
- Slide 5 (Overall architecture) và Slide 10 (Workflow integration & demo)
- Slide 11–12 (Plan/Gantt, Expected results & evaluation) — tổng hợp từ cả nhóm

**Quy tắc ghép để proposal nhóm không bị ‘cắt dán cơ học’:** (a) thống nhất chung *một* câu problem statement và *một* bộ thuật ngữ (clone Type-1/2/3/4, risk level) ở nhóm trưởng; (b) literature review nhóm = tổng hợp theo luồng phễu từ 5 collection Zotero; (c) cả 5 người cùng dùng *một* bộ dữ liệu đánh giá chung (`data/synthetic_testset.json` + tập mở rộng) để số liệu so sánh được với nhau; (d) mỗi người viết 1 mục con trong Section 3 và 6 của Doc nhóm, nhóm trưởng thống nhất văn phong; (e) nhóm trưởng nộp file text chứa link Doc + Slides (Slides để công khai xem, Doc share Edit cho le.m.duc@gmail.com).

## 9. Checklist đạt Excellent (90–100 điểm)

| # | Tiêu chí (điểm) | Cần có để đạt Excellent | Tự kiểm tra |
|---|---|---|---|
| 1 | Research Induction (10) | Context → problem → gap → mục tiêu SMART → RQ → scope rõ ràng, có số liệu mở đầu | ☐ |
| 2 | Literature review (10) | **≥10 công trình liên quan, cite bằng Zotero (embedded)**, có bảng so sánh & gap | ☐ |
| 3 | Methodology (15) | Nêu strategy theo ABC, quy trình lặp lại được, biến độc lập/phụ thuộc, dữ liệu, kiểm soát nhiễu | ☐ |
| 4 | Proposed solution (25) | Mô tả giải pháp ↔ gap, **sơ đồ kiến trúc**, bảng công nghệ có lý do chọn/thay thế | ☐ |
| 5 | Expected results (10) | Kết quả **đo được** (số, ngưỡng) + sản phẩm bàn giao cụ thể | ☐ |
| 6 | Project plan (10) | Giai đoạn, **Gantt 3 tháng** (hình), khả thi–rủi ro–nguồn lực | ☐ |
| 7 | Evaluation plan (10) | Tiêu chí cụ thể (hiệu năng, ổn định, usability, đáp ứng yêu cầu), baseline, threats to validity | ☐ |
| 8 | Presentation (10) | Google Doc **đúng template MSE**, có **version log**, IEEE nhất quán, hình/bảng đúng quy cách, văn phong học thuật | ☐ |

- ☐ Có số liệu baseline `DoAn` được tái chạy và ghi log
- ☐ Có phần mô tả cách bạn *không* trùng với 4 bạn còn lại
- ☐ Có ảnh chụp/GIF demo pre-commit và báo cáo SARIF trong Doc

**Lỗi hay mất điểm cần tránh:** trộn APA/Harvard với IEEE; dùng gạch đầu dòng thay cho đoạn văn; hình/bảng không có caption hoặc không dẫn nguồn; mục tiêu không đo được; đề tài trùng lặp với bạn khác; quên chia sẻ Edit cho giảng viên; nộp link thay vì file text chứa link (bản cuối).

## 10. Việc cần làm ngay (7 ngày tới)

1. Điền tiêu đề cá nhân + domain vào registry `MSA36HN-project-registry` (chốt trong 2 tuần đầu).
2. Tạo Google Doc từ template MSE, thêm version log, share Edit cho giảng viên + nhóm; dán link vào cột Group Gdoc (nhóm trưởng).
3. Chạy lại baseline trong `DoAn` trên máy mình, lưu log/ảnh chụp làm bằng chứng (repo không có `.git` → sao lưu bản chạy).
4. Chạy 5–6 truy vấn Scholar ở 7.2, lưu ≥15 bài vào collection riêng trong Zotero Group library.
5. Họp nhóm 30 phút chốt dữ liệu đánh giá chung và thuật ngữ chung.
