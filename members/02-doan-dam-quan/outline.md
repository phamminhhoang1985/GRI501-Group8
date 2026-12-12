# Dàn ý Individual Project Proposal (30%) — Đoàn Đàm Quân

> **Môn:** GRI501 (GRI501-SP27-MSA36HN) — Graduation Internship | **Giảng viên:** Đức Lê Minh (le.m.duc@gmail.com)
> **Nhóm:** Group 8 | **Vai trò:** Thành viên — phụ trách Tier 1 (cú pháp)
> **Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
> **Căn chỉnh chiến lược quốc gia:** QĐ 21/2026/QĐ-TTg (hiệu lực 1/7/2026) — **Nhóm 1** (Công nghệ số: AI, dữ liệu lớn, điện toán biên/chạy cục bộ) và **Nhóm 7** (An ninh mạng — an toàn chuỗi cung ứng phần mềm).

## Tiêu đề đề tài (dùng cho registry `MSA36HN-project-registry`)

**Develop an AST-Normalised MinHash-LSH Filter to Detect Syntactic Code Clones in AI-Assisted Development on CPU**

Domain gợi ý cho registry: *Kỹ thuật:* AI/NLP for code, Software Engineering; *Nghiệp vụ:* Software supply-chain security / license compliance.

> **Lưu ý cách dùng:** Đây là **dàn ý** (không phải bản proposal hoàn chỉnh). Hãy viết bản tiếng Anh trên Google Doc theo template MSE, bám đúng các heading bên dưới, viết thành đoạn văn hoàn chỉnh (hạn chế gạch đầu dòng), trích dẫn IEEE [1], [2–4] bằng Zotero, và chia sẻ quyền Edit cho le.m.duc@gmail.com. Các số liệu baseline lấy từ báo cáo/benchmark trong repo `DoAn` (Local-Code-Guard) — **hãy mở lại file gốc để đối chiếu trước khi trích dẫn**. Các bài báo ở mục 7 là *gợi ý để tìm và kiểm chứng trên Google Scholar* (xác nhận năm, nơi đăng, DOI trước khi đưa vào Zotero).

---

## 0. Cover page

- Tiêu đề: (như trên) | Giảng viên: Đức Lê Minh | Nhóm: Group 8 | Họ tên + MSSV: Đoàn Đàm Quân (MSSV: ___) | Địa điểm/năm: *Hanoi, 2026*.
- Google Doc đặt tên dạng: `GRI501_G8_Individual_Đoàn_Đàm_Quân` và bật **version log** (bảng ở đầu hoặc cuối tài liệu: phiên bản, ngày, người sửa, nội dung sửa, góp ý đã xử lý) — tiêu chí Presentation (10đ).

## 1. Introduction

### 1.1 Context

Mã do AI sinh ra thường là biến thể cú pháp của mã đã có (đổi tên biến, đổi thứ tự câu lệnh, thêm/bớt dòng). Việc phát hiện nhanh các clone Type-1/2/3 là tầng đầu của mọi hệ thống phát hiện vi phạm bản quyền mã nguồn.
Chạy cục bộ trên CPU đòi hỏi tầng đầu phải **rất nhanh và nhẹ** để chỉ những ca khó mới phải chạy mô hình nơ-ron nặng ở tầng sau. Thuộc Nhóm 1 (AI/điện toán biên) và Nhóm 7 (an ninh mạng) của QĐ 21/2026.

### 1.2 Problem statement

Bộ lọc AST + MinHash/LSH hiện tại đạt precision tối đa nhưng recall chỉ 54.75%; ngoài ra chỉ hỗ trợ Python, chưa lọc mã mẫu và chưa biết hành vi khi kho tham chiếu lớn gấp hàng nghìn lần.
Câu hỏi thiết kế: *làm sao nâng recall của tầng cú pháp trong khi giữ độ trễ ở mức vài ms/hàm và chỉ mục vừa RAM máy cá nhân?*

### 1.3 Research gap

Các công cụ cú pháp kinh điển (SourcererCC, NiCad, DECKARD) được đánh giá chủ yếu trên Java/C và mã do người viết; **thiếu đánh giá cho mã do AI sinh ra** và cho chuẩn hoá AST bằng Tree-sitter đa ngôn ngữ trên CPU cá nhân.
Chưa có nghiên cứu hệ thống về tương quan giữa (kích thước shingle, số band × row) với recall/độ trễ/RAM *theo từng loại clone* trong bối cảnh phễu hai tầng.

### 1.4 SMART objectives

Một mục tiêu chính + 2–3 mục tiêu cụ thể (Session 2), mỗi mục tiêu có chỉ số, ngưỡng và thời hạn trong 3 tháng:

1. **Mục tiêu chính:** Trong 12 tuần, xây dựng và đánh giá bộ lọc cú pháp AST-chuẩn-hoá + MinHash-LSH được tuning, đa ngôn ngữ (Python + JavaScript/TypeScript), nâng recall Tier 1.
2. **MT1:** Nâng recall Tier 1 từ 54.75% lên ≥ 65% (tập synthetic của `DoAn`) giữ precision ≥ 95%, độ trễ ≤ 5 ms/hàm.
3. **MT2:** Thêm hỗ trợ JavaScript/TypeScript qua Tree-sitter với ≥ 90% hàm được tách đúng trên mẫu kiểm thử 100 hàm; có unit test.
4. **MT3:** Chỉ mục LSH mở rộng tới ≥ 100.000 hàm với truy vấn ≤ 10 ms/hàm và RAM ≤ 1.5 GB; so sánh với SourcererCC/NiCad trên một tập con BigCloneBench/CodeSearchNet (≥ 1.000 cặp).

### 1.5 Research questions

1. RQ1: Mỗi bước chuẩn hoá AST ($VAR/$FUNC/$INT/$FLOAT/$STR, loại docstring/comment, sắp xếp lại) đóng góp bao nhiêu vào recall Type-2/3?
2. RQ2: Cấu hình shingle size và bands×rows nào cân bằng tốt nhất giữa recall, precision, độ trễ và RAM?
3. RQ3: Lọc boilerplate làm giảm bao nhiêu cảnh báo giả mà không mất clone thật?
4. RQ4: Bộ lọc đề xuất so với SourcererCC/NiCad về chất lượng và tốc độ trên cùng dữ liệu?

### 1.6 Scope

**Trong phạm vi:**

- Tier 1 (`ast_preprocessor` + `minhash_filter`): chuẩn hoá, shingling, MinHash, LSH, ngưỡng.
- Ngôn ngữ: Python (có sẵn) + JavaScript/TypeScript (mở rộng).
- Quy mô: từ 20 hàm (hiện tại) đến ≥100.000 hàm tham chiếu.
- So sánh baseline: SourcererCC/NiCad (chạy được hoặc dùng số liệu đã công bố, ghi rõ).

**Ngoài phạm vi (nói rõ để tránh bị trừ điểm ‘thiếu tập trung’ hoặc trùng với 4 bạn còn lại):**

- Không làm embedding/semantic Type-4 (Sơn), lượng tử hoá ONNX/ANN (Nam), phân loại license (Trọng), tích hợp CI/pre-commit (Hoàng).
- Không tự huấn luyện mô hình học sâu.

## 2. Background and Related Work

Mỗi nhóm chủ đề dưới đây là một tiểu mục; mỗi tiểu mục dẫn ≥2–3 bài (tổng ≥10 bài trong Zotero để đạt **Excellent** tiêu chí Literature review). Kết thúc phần này bằng một bảng so sánh (TABLE I) *công trình – kỹ thuật – dữ liệu – điểm mạnh – hạn chế – liên hệ với đề tài của bạn* và 1 đoạn chốt gap.

- **2.1 Phân loại clone & benchmark** — Type-1…4, BigCloneBench, CodeSearchNet; SLR về clone detection.
- **2.2 Kỹ thuật token/AST** — CCFinder, DECKARD, NiCad, SourcererCC, tree/AST-based approaches.
- **2.3 MinHash & LSH** — Broder (resemblance), Indyk–Motwani (LSH), tuning bands×rows (S-curve).
- **2.4 Code duplication trong ML/mã GitHub** — DéjàVu, tác động của trùng lặp mã.
- **2.5 Tree-sitter / parsing đa ngôn ngữ** và chuẩn hoá định danh.
- **2.6 Tổng hợp gap** — bảng so sánh kỹ thuật cú pháp theo kích thước dữ liệu/ngôn ngữ/độ trễ.

## 3. Proposed Solution

### 3.1 Solution description

Mô tả giải pháp đối chiếu từng gap ở 1.3 (gap → thành phần giải pháp tương ứng). Phần này chiếm **25 điểm** — viết kỹ nhất.

### 3.2 Phần đang có trong repo `DoAn` (baseline có thể tái sử dụng)

- `ast_preprocessor.py` — `ASTPreprocessor.extract_functions` dùng Tree-sitter (Python) tách hàm, chuẩn hoá định danh/literal thành `$VAR`, `$FUNC`, `$INT`, `$FLOAT`, `$STR` để bắt Type-2.
- `minhash_filter.py` — `MinHashFilter` dùng `datasketch`: 128 hoán vị, shingle 3 token, ngưỡng Jaccard ≥ 0.80 (clone cú pháp), ≥ 0.98 xem như Type-1.
- `tests/test_ast.py`, `tests/test_minhash.py` — bộ kiểm thử đơn vị làm nền cho thực nghiệm.

**Baseline đo được trong `DoAn` (dùng làm điểm xuất phát để chứng minh cải thiện):**

- Chỉ riêng Tier 1: Precision 100%, **Recall 54.75%**, F1 70.76%, độ trễ **2.07 ms/hàm**.
- Nhận xét: rất chính xác và rất nhanh nhưng bỏ sót nhiều clone (Type-3/4) — nhiệm vụ của Tier 1 là *lọc nhanh* nên mục tiêu là **tăng recall cú pháp (Type-1/2/3 gần) mà không đánh mất precision/độ trễ**, giảm số ca phải đẩy lên Tier 2.
- Hạn chế khác: chỉ Python; chưa lọc boilerplate (getter/setter, `__init__`, import); tham số (128 perm, shingle 3, ngưỡng 0.80) chưa được tuning có hệ thống; chỉ mục LSH chưa kiểm thử ở quy mô hàng chục nghìn hàm.

### 3.3 Architecture diagram

Vẽ sơ đồ bằng Google Drawings / draw.io / Mermaid (hình: caption dưới, sentence case; ghi nguồn nếu tái sử dụng). Gợi ý nội dung sơ đồ:

```text
source code (Python / JS / TS)
        │
        ▼
 Tree-sitter parser ──► extract_functions (function-level units)
        │
        ▼
 AST normalisation: $VAR $FUNC $INT $FLOAT $STR
   + remove comments/docstrings + boilerplate filter (NEW)
        │
        ▼
 Token k-shingles (k = 3 → tuned, NEW) 
        │
        ▼
 MinHash signature (128 perm → tuned, datasketch)
        │
        ▼
 LSH index (bands × rows tuned, NEW; persistent, scalable)
        │
  Jaccard ≥ 0.98 → Type-1  | ≥ 0.80 → syntactic clone
        │
        ▼
 candidates → Tier 2 (semantic) or report
```

### 3.4 Technology and tool justification (TABLE II)

| Công nghệ/công cụ | Vai trò | Lý do chọn (và phương án thay thế đã cân nhắc) |
|---|---|---|
| Tree-sitter (Python, JS/TS grammar) | Phân tích cú pháp đa ngôn ngữ | Nhanh, chạy cục bộ, có sẵn trong `DoAn`; thay thế: `ast` module (chỉ Python), ANTLR (chậm hơn/nặng hơn). |
| datasketch (MinHash, MinHashLSH) | Chữ ký & chỉ mục LSH | Đã dùng; thay thế: tự cài MinHash bằng numpy (tốn công, ít lợi). |
| Python + numpy | Tiền xử lý, đo đạc | Đồng bộ phần còn lại của dự án. |
| pytest | Kiểm thử | Mở rộng `tests/test_ast.py`, `tests/test_minhash.py`. |
| BigCloneBench / CodeSearchNet (tập con) | Dữ liệu đánh giá | Chuẩn trong cộng đồng; dùng tập con để vừa CPU. |
| SourcererCC / NiCad | Baseline đối chứng | Công cụ chuẩn cho clone cú pháp. |

### 3.5 Methodology (15 điểm) — ABC framework (Stol & Fitzgerald, 2018)

- Loại nghiên cứu: **Solution-seeking** (cải tiến một thành phần + đánh giá thực nghiệm).
- Chiến lược ABC đề xuất: **Laboratory/Experimental simulation** trên benchmark (control cao, generalisability thấp–trung bình); bổ sung bước so sánh với công cụ tham chiếu để tăng độ tin cậy. Nêu rõ ưu/nhược theo A–B–C và biện luận vì sao phù hợp (nhóm chốt lại với giảng viên).
- Kế hoạch 3 nghiên cứu: (S1) ablation chuẩn hoá AST; (S2) grid search shingle/bands/rows; (S3) scaling + so sánh SourcererCC/NiCad.

**Quy trình phương pháp:**

1. Chạy lại baseline Tier 1 trên `data/synthetic_testset.json` (500 mẫu) ≥3 lần, lưu log.
2. Mở rộng tập kiểm thử: thêm biến thể do AI sinh (yêu cầu mô hình viết lại/biến đổi hàm) và tập con BigCloneBench/CodeSearchNet có nhãn.
3. S1 — Ablation: bật/tắt từng bước chuẩn hoá (định danh, literal, comment, thứ tự), đo ΔRecall/ΔPrecision theo Type-1/2/3.
4. S2 — Grid search: shingle k∈{2,3,4,5}, num_perm∈{64,128,256}, (bands,rows)∈ các cặp thoả b×r=num_perm, ngưỡng Jaccard∈[0.5,0.95]; chọn điểm trên đường Pareto (F1 vs ms vs RAM) bằng validation set tách biệt.
5. S3 — Scaling: tăng kho tham chiếu 10³→10⁴→10⁵ hàm (lấy từ repo FOSS), đo thời gian xây chỉ mục, RAM, ms/truy vấn; so sánh SourcererCC/NiCad.
6. Phân tích thống kê (lặp, mean±std; kiểm định cặp đôi nếu có), viết kết luận và hạn chế.

## 4. Project Plan

### 4.1 Phases and 3-month Gantt (12 tuần)

| Giai đoạn | Công việc chính | Tuần | Sản phẩm bàn giao |
|---|---|---|---|
| P1 Literature & baseline | Scholar–Zotero ≥15 bài; chạy lại baseline Tier 1 | W1–W3 | Zotero collection, log baseline |
| P2 Thiết kế | Thiết kế chuẩn hoá mở rộng, protocol ablation/grid, tập dữ liệu | W3–W5 | Sơ đồ, protocol, dataset v1 |
| P3 Hiện thực | Boilerplate filter, JS/TS parser, LSH persistent, test | W5–W8 | Module v0.5 + unit test |
| P4 Thực nghiệm | S1, S2, S3, so sánh SourcererCC/NiCad | W8–W11 | Bảng/biểu đồ kết quả |
| P5 Hoàn thiện | Viết proposal v1.0→v2.0, slide Tier 1 | W10–W12 | Doc cuối + slide 6 |

Vẽ Gantt thành hình (Google Sheets/draw.io), cột = W1…W12, đánh dấu mốc: *M1* (W2: chốt tiêu đề, registry), *M2* (W4: Lit-review ≥10 bài + baseline chạy lại), *M3* (W8: prototype), *M4* (W11: kết quả đánh giá), *M5* (W12: v1.0/v2.0 + slide).

### 4.2 Feasibility, risks and resources

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Không chạy được SourcererCC/NiCad | Trung bình | Dùng số liệu đã công bố trên cùng benchmark, nêu rõ; hoặc dùng NiCad (nhẹ hơn). |
| Tăng recall làm giảm precision | Trung bình | Chọn điểm trên Pareto, ràng buộc precision ≥95%; tầng 2 sẽ lọc tiếp. |
| Grammar JS/TS tách hàm phức tạp (arrow, class method) | Trung bình | Giới hạn các dạng hàm hỗ trợ ở phiên bản 1, nêu trong scope. |
| RAM tăng khi kho lớn | Trung bình | Persistent LSH/ Redis-less on-disk, giảm num_perm, lưu signature dạng uint32/uint8. |

**Nguồn lực:** máy CPU-only (không GPU), Python 3.x, repo `DoAn`, Zotero Group library, Google Workspace; công sức ~300 giờ/môn (90 lên lớp + 207 tự học) — ước lượng riêng cho đề tài này khoảng 10–12 giờ/tuần.

## 5. Expected Results

### 5.1 Measurable results

- Recall Tier 1 ≥65% với precision ≥95%, ≤5 ms/hàm (MT1) kèm bảng ablation.
- Hỗ trợ JS/TS với unit test (MT2).
- Biểu đồ scaling tới 100.000 hàm và bảng so sánh với SourcererCC/NiCad (MT3); khuyến nghị cấu hình tối ưu (shingle, bands×rows, ngưỡng).

### 5.2 Deliverables (products)

- Mã nguồn module Tier 1 nâng cấp (`ast_preprocessor.py`, `minhash_filter.py`, adapter JS/TS) + test.
- Bộ dữ liệu đánh giá có nhãn Type-1/2/3 (kèm script sinh) và file cấu hình tối ưu.
- Báo cáo kết quả ablation/grid/scaling; proposal cá nhân + slide Tier 1.

## 6. Evaluation Plan

| Tiêu chí | Chỉ số / cách đo | Ngưỡng chấp nhận | Công cụ / dữ liệu |
|---|---|---|---|
| Chất lượng | Precision/Recall/F1 theo Type-1/2/3 | P≥95%, R≥65% | synthetic_testset + BigCloneBench subset |
| Hiệu năng | ms/hàm (trung vị, p95), thời gian xây chỉ mục | ≤5 ms/hàm | `perf_counter` |
| Tài nguyên | RAM, kích thước chỉ mục theo N hàm | ≤1.5 GB @100k | `tracemalloc`/`psutil` |
| Khả mở rộng | Độ trễ vs N (10³–10⁵) | tăng dưới tuyến tính | Benchmark scaling |
| Ổn định | Kết quả lặp lại (seed MinHash cố định), test pass | 100% pass | pytest |
| Đáp ứng yêu cầu | Đa ngôn ngữ, offline, CPU-only | đạt | Checklist |

Nêu rõ **threats to validity** (internal: rò rỉ dữ liệu train/test, tuning trên tập test; external: chỉ Python/tập dữ liệu nhỏ; construct: nhãn synthetic ≠ clone thật) và cách giảm (tách dev/test, lặp ≥3 lần lấy mean±std, báo cáo khoảng tin cậy).

## 7. References (IEEE, quản lý bằng Zotero)

### 7.1 Chiến lược Zotero Group library (không trùng với 4 bạn còn lại)

- Tạo/vào **Zotero Group library chung của Group 8**, mỗi người một *collection* riêng, tên: `G8-Quân-Tier1`. Gắn tag: `g8, tier1, clone-syntactic, minhash, lsh, ast` + tag trạng thái `to-read / read / cite`.
- Quy trình (Workshop 2.1): Google Scholar, lọc ~5 năm gần nhất (ngoại lệ: bài nền tảng kinh điển), **lướt ≥200 kết quả**, đọc Abstract + Conclusion, lưu vào Zotero; điền *Article summary template* (context, problem, proposal, method, results + threats to validity, limitations) vào note của mỗi bài.
- **Mục tiêu tối thiểu: ≥10 bài đã đọc và được cite thật trong Doc** (cite bằng plugin Zotero để có *embedded Zotero citation*); nên chuẩn bị 15–20 để loại bớt. Chia: ~5 bài nền tảng, ~5 bài gần đây (2021–2026), ~3 bài benchmark/dữ liệu, ~2 bài công cụ cạnh tranh.
- Trước khi thêm bài, kiểm tra trong Group library xem bạn khác đã lưu chưa (tránh trùng); bài dùng chung cho cả nhóm chỉ do nhóm trưởng thêm vào collection *G8-Shared*.
- Ranh giới để không chồng lấn: **bạn chỉ lấy bài về clone cú pháp, token/AST, MinHash/LSH, duplication, benchmark BigCloneBench**; embedding/semantic clone thuộc Sơn, quantization/ANN thuộc Nam, license thuộc Trọng, workflow/AI risk thuộc Hoàng. (Bài SLR Zakeri-Nasrabadi chỉ Quân cite; Sơn dùng bài khác về semantic clone.)

### 7.2 Từ khóa Google Scholar (copy dán trực tiếp)

- `code clone detection syntactic "Type-1" "Type-2" "Type-3" survey`
- `SourcererCC scaling code clone detection big code`
- `NiCad clone detection near-miss text normalization`
- `MinHash LSH source code similarity shingling`
- `locality sensitive hashing "bands" "rows" threshold tuning S-curve`
- `BigCloneBench evaluation clone detection tools recall`
- `AST-based code clone detection Tree-sitter normalization identifiers`
- `code duplication GitHub DéjàVu machine learning models of code`

### 7.3 Danh sách bài gợi ý khởi đầu (cần kiểm chứng trên Scholar trước khi cite)

1. H. Sajnani et al., “SourcererCC: Scaling code clone detection to big-code,” ICSE, 2016.
2. C. K. Roy and J. R. Cordy, “NICAD: Accurate detection of near-miss intentional clones using flexible pretty-printing and code normalization,” ICPC, 2008.
3. J. Svajlenko and C. K. Roy, “Evaluating clone detection tools with BigCloneBench,” ICSME, 2015.
4. L. Jiang et al., “DECKARD: Scalable and accurate tree-based detection of code clones,” ICSE, 2007.
5. T. Kamiya et al., “CCFinder: A multilinguistic token-based code clone detection system for large scale source code,” IEEE TSE, 2002.
6. A. Z. Broder, “On the resemblance and containment of documents,” SEQUENCES, 1997.
7. P. Indyk and R. Motwani, “Approximate nearest neighbors: Towards removing the curse of dimensionality,” STOC, 1998.
8. J. Leskovec et al., *Mining of Massive Datasets*, ch. 3 (Finding Similar Items), Cambridge Univ. Press.
9. C. V. Lopes et al., “DéjàVu: A map of code duplicates on GitHub,” OOPSLA, 2017.
10. M. Allamanis, “The adverse effects of code duplication in machine learning models of code,” Onward!, 2019.
11. A. Zakeri-Nasrabadi et al., “A systematic literature review on source code similarity measurement and clone detection,” J. Syst. Softw., 2023.
12. C. K. Roy, J. R. Cordy, R. Koschke, “Comparison and evaluation of code clone detection techniques and tools: A qualitative approach,” Sci. Comput. Program., 2009.
13. Tài liệu Tree-sitter (docs) và datasketch (docs) — cite dạng online resource.

Định dạng IEEE mẫu: *[1] A. Author, B. Author, “Title,” in Proc. Conf., City, Year, pp. x–y.* Bảng: caption trên, IN HOA, số La Mã (TABLE I). Hình: caption dưới.

---

## 8. Đóng góp của đề tài này vào Group 8 Proposal (60%) và 10–12 slide

Tiêu đề nhóm là **khái quát tối thiểu** (Workshop 2.2) của 5 đề tài cá nhân. Phần đóng góp của Đoàn Đàm Quân:

- Cung cấp **Tier 1** của kiến trúc nhóm: cú pháp/nhanh/lọc ứng viên; thông số tuning (shingle, bands×rows, ngưỡng) trở thành cấu hình mặc định của cả phễu.
- Số liệu recall/độ trễ Tier 1 là đầu vào cho phần *Expected Results* và *Evaluation* nhóm (đóng góp tỷ lệ ca được ‘giải quyết sớm’ giúp giảm tải Tier 2 — liên hệ trực tiếp với tối ưu CPU của Nam).
- Viết mục con ‘Syntactic filter’ trong Section 3 và literature review nhánh clone cú pháp của proposal nhóm.

**Slide phụ trách (cấu trúc 12 slide gợi ý: 1 Title–Team; 2 Context & problem; 3 Gap, objectives, RQ; 4 Related work; 5 Overall architecture; 6 Tier-1 syntactic filter; 7 Tier-2 semantic detection; 8 CPU optimisation; 9 License engine; 10 Workflow integration & demo; 11 Plan/Gantt & risks; 12 Expected results, evaluation, references):**

- Slide 6 — Tier-1 syntactic filter (kiến trúc, chuẩn hoá, kết quả ablation/grid)
- Một biểu đồ/bảng đóng góp vào Slide 11–12 (recall/độ trễ vs. kích thước kho)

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

- ☐ Có bảng ablation và biểu đồ Pareto F1–ms–RAM
- ☐ Nêu rõ cách tách validation/test để tránh tuning trên test
- ☐ Có đoạn so sánh công bằng với SourcererCC/NiCad (cùng dữ liệu hoặc nêu rõ khác biệt)

**Lỗi hay mất điểm cần tránh:** trộn APA/Harvard với IEEE; dùng gạch đầu dòng thay cho đoạn văn; hình/bảng không có caption hoặc không dẫn nguồn; mục tiêu không đo được; đề tài trùng lặp với bạn khác; quên chia sẻ Edit cho giảng viên; nộp link thay vì file text chứa link (bản cuối).

## 10. Việc cần làm ngay (7 ngày tới)

1. Điền tiêu đề cá nhân + domain vào registry `MSA36HN-project-registry` (chốt trong 2 tuần đầu).
2. Tạo Google Doc từ template MSE, thêm version log, share Edit cho giảng viên + nhóm; dán link vào cột Group Gdoc (nhóm trưởng).
3. Chạy lại baseline trong `DoAn` trên máy mình, lưu log/ảnh chụp làm bằng chứng (repo không có `.git` → sao lưu bản chạy).
4. Chạy 5–6 truy vấn Scholar ở 7.2, lưu ≥15 bài vào collection riêng trong Zotero Group library.
5. Họp nhóm 30 phút chốt dữ liệu đánh giá chung và thuật ngữ chung.
