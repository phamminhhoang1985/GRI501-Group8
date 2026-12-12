# Dàn ý Individual Project Proposal (30%) — Nguyễn Công Trọng

> **Môn:** GRI501 (GRI501-SP27-MSA36HN) — Graduation Internship | **Giảng viên:** Đức Lê Minh (le.m.duc@gmail.com)
> **Nhóm:** Group 8 | **Vai trò:** Thành viên — phụ trách license & dữ liệu tham chiếu
> **Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
> **Căn chỉnh chiến lược quốc gia:** QĐ 21/2026/QĐ-TTg (hiệu lực 1/7/2026) — **Nhóm 1** (Công nghệ số: AI, dữ liệu lớn, điện toán biên/chạy cục bộ) và **Nhóm 7** (An ninh mạng — an toàn chuỗi cung ứng phần mềm).

## Tiêu đề đề tài (dùng cho registry `MSA36HN-project-registry`)

**Develop a License-Aware Reference Corpus and SPDX-Based Risk Classifier to Detect Open-Source License Violations in AI-Generated Code**

Domain gợi ý cho registry: *Kỹ thuật:* AI/NLP for code, Software Engineering; *Nghiệp vụ:* Software supply-chain security / license compliance.

> **Lưu ý cách dùng:** Đây là **dàn ý** (không phải bản proposal hoàn chỉnh). Hãy viết bản tiếng Anh trên Google Doc theo template MSE, bám đúng các heading bên dưới, viết thành đoạn văn hoàn chỉnh (hạn chế gạch đầu dòng), trích dẫn IEEE [1], [2–4] bằng Zotero, và chia sẻ quyền Edit cho le.m.duc@gmail.com. Các số liệu baseline lấy từ báo cáo/benchmark trong repo `DoAn` (Local-Code-Guard) — **hãy mở lại file gốc để đối chiếu trước khi trích dẫn**. Các bài báo ở mục 7 là *gợi ý để tìm và kiểm chứng trên Google Scholar* (xác nhận năm, nơi đăng, DOI trước khi đưa vào Zotero).

---

## 0. Cover page

- Tiêu đề: (như trên) | Giảng viên: Đức Lê Minh | Nhóm: Group 8 | Họ tên + MSSV: Nguyễn Công Trọng (MSSV: ___) | Địa điểm/năm: *Hanoi, 2026*.
- Google Doc đặt tên dạng: `GRI501_G8_Individual_Nguyễn_Công_Trọng` và bật **version log** (bảng ở đầu hoặc cuối tài liệu: phiên bản, ngày, người sửa, nội dung sửa, góp ý đã xử lý) — tiêu chí Presentation (10đ).

## 1. Introduction

### 1.1 Context

Việc dùng mã chép (hoặc do AI tái tạo) từ dự án GPL/AGPL vào sản phẩm thương mại có thể buộc công khai mã nguồn hoặc gây tranh chấp pháp lý; trong chuỗi cung ứng phần mềm ô tô/nhúng, tuân thủ giấy phép là yêu cầu bắt buộc. Đề tài thuộc Nhóm 7 (an ninh mạng, an toàn chuỗi cung ứng) và Nhóm 1 của QĐ 21/2026.
Phát hiện clone chỉ cho biết ‘giống mã nào’; giá trị thực nằm ở bước **kết luận giấy phép của nguồn và rủi ro đối với dự án đang phát triển** — đó là phạm vi của đề tài này.

### 1.2 Problem statement

Local-Code-Guard mới ánh xạ tên giấy phép → mức rủi ro bằng bảng tĩnh nhỏ và kho tham chiếu ít, nên không đáng tin ở quy mô thực, và bỏ qua các tình huống phổ biến (đa giấy phép, giấy phép theo phiên bản, ngoại lệ, mã không rõ giấy phép).
Câu hỏi: *làm sao xây kho tham chiếu có nhãn giấy phép đáng tin và bộ phân loại rủi ro dựa trên SPDX để đánh giá đúng mức vi phạm với mã do AI sinh ra?*

### 1.3 Research gap

Các công cụ như ScanCode, FOSSology nhận diện giấy phép trong **tệp/gói**, ít liên kết với phát hiện clone **mức hàm** do AI sinh; các nghiên cứu về license + LLM mới ở giai đoạn đầu và thường dựa vào dịch vụ đám mây.
Thiếu ma trận tương thích dùng được ngoại tuyến cho bối cảnh phần mềm thương mại + testbed có nhãn cho mã AI-sinh.

### 1.4 SMART objectives

Một mục tiêu chính + 2–3 mục tiêu cụ thể (Session 2), mỗi mục tiêu có chỉ số, ngưỡng và thời hạn trong 3 tháng:

1. **Mục tiêu chính:** Trong 12 tuần, xây kho tham chiếu có nhãn giấy phép (SPDX) quy mô lớn và bộ phân loại rủi ro, đánh giá trên testbed mã AI-sinh.
2. **MT1:** Mở rộng kho tham chiếu từ ~20 lên ≥ 20.000 hàm từ ≥ 100 repo FOSS với nhãn SPDX; ≥ 95% hàm có nhãn xác minh bằng ScanCode/đọc LICENSE.
3. **MT2:** Bộ nhận diện SPDX (header, `SPDX-License-Identifier`, file `LICENSE`) đạt F1 ≥ 90% trên tập ≥ 300 file có nhãn thủ công; ma trận tương thích cho ≥ 10 giấy phép phổ biến (MIT, BSD-2/3, Apache-2.0, MPL-2.0, LGPL-2.1/3.0, GPL-2.0/3.0, AGPL-3.0, Unlicense).
4. **MT3:** Testbed ≥ 100 mẫu (≥ 50 mã AI-sinh gần giống mã license mạnh) — độ chính xác phân loại mức rủi ro ≥ 85% và so sánh với ScanCode (độ trùng khớp, thời gian).

### 1.5 Research questions

1. RQ1: Tỷ lệ tệp trong repo FOSS có thông tin giấy phép tự động nhận diện được (SPDX tag, header, LICENSE) là bao nhiêu và độ chính xác ra sao?
2. RQ2: Ma trận tương thích và các quy tắc (phiên bản, ngoại lệ, đa giấy phép) cải thiện độ chính xác phân loại rủi ro so với bảng `LICENSE_RISK_MAP` cố định?
3. RQ3: Khi mã do AI sinh ra trùng với mã có license mạnh, bộ phân loại đề xuất phát hiện đúng mức rủi ro đến đâu?
4. RQ4: Kết quả so với ScanCode/FOSSology về độ chính xác và chi phí?

### 1.6 Scope

**Trong phạm vi:**

- Kho tham chiếu mức hàm cho Python (mở rộng, có nhãn SPDX, nguồn gốc repo, commit, đường dẫn).
- Bộ nhận diện giấy phép (SPDX ID, header, LICENSE) + chuẩn hoá biểu thức SPDX (OR/AND/WITH).
- Ma trận tương thích với 3 kịch bản dự án đích: phần mềm đóng thương mại, SaaS nội bộ, dự án mở.
- Testbed mã AI-sinh + đối sánh ScanCode/FOSSology.

**Ngoài phạm vi (nói rõ để tránh bị trừ điểm ‘thiếu tập trung’ hoặc trùng với 4 bạn còn lại):**

- Không phải tư vấn pháp lý; kết quả là *mức rủi ro kỹ thuật* cần luật sư xác nhận.
- Không làm thuật toán clone (Quân/Sơn), tối ưu CPU (Nam), workflow CI (Hoàng); chỉ cung cấp API tra cứu license và dữ liệu cho họ.

## 2. Background and Related Work

Mỗi nhóm chủ đề dưới đây là một tiểu mục; mỗi tiểu mục dẫn ≥2–3 bài (tổng ≥10 bài trong Zotero để đạt **Excellent** tiêu chí Literature review). Kết thúc phần này bằng một bảng so sánh (TABLE I) *công trình – kỹ thuật – dữ liệu – điểm mạnh – hạn chế – liên hệ với đề tài của bạn* và 1 đoạn chốt gap.

- **2.1 Giấy phép mã nguồn mở & vi phạm** — nghiên cứu về license usage/inconsistencies trên GitHub, nhận thức của lập trình viên.
- **2.2 Công cụ nhận diện giấy phép** — ScanCode, FOSSology, SPDX, REUSE, license-identification tools.
- **2.3 Tương thích giấy phép** — ma trận/ontology, công cụ kiểm tra tương thích.
- **2.4 LLM, memorization & license** — mã sinh ra trùng dữ liệu huấn luyện, đánh giá tuân thủ license.
- **2.5 Xây dựng corpus mã** — The Stack/BigCode (license-aware), chất lượng nhãn, khử trùng lặp.
- **2.6 Mối liên hệ pháp lý–kỹ thuật** — nêu hạn chế/ethics.

## 3. Proposed Solution

### 3.1 Solution description

Mô tả giải pháp đối chiếu từng gap ở 1.3 (gap → thành phần giải pháp tương ứng). Phần này chiếm **25 điểm** — viết kỹ nhất.

### 3.2 Phần đang có trong repo `DoAn` (baseline có thể tái sử dụng)

- `database.py` — `ReferenceDatabase` (SQLite) với cột `license` cho từng hàm tham chiếu.
- `pipeline.py` — `LICENSE_RISK_MAP`: GPL/AGPL = CRITICAL, LGPL = HIGH, MPL = MEDIUM, Apache/MIT/BSD = LOW.
- `local_code_guard/dataset_builder.py` — `BASE_REFERENCE_FUNCTIONS` (kho tham chiếu khởi tạo, cỡ ~vài chục hàm).
- `setup_data.py`, `data/reference_code.db`, `view_db.py` — dựng/xem cơ sở dữ liệu.
- `data/synthetic_testset.json` — 500 mẫu kiểm thử synthetic (dùng chung cả nhóm).

**Baseline đo được trong `DoAn` (dùng làm điểm xuất phát để chứng minh cải thiện):**

- Kho tham chiếu rất nhỏ (~20 hàm cơ sở) và nhãn giấy phép gán thủ công qua bảng ánh xạ cố định.
- Mức rủi ro suy ra từ chuỗi tên giấy phép (GPL/AGPL…) — **chưa có** bộ đọc SPDX identifier, header bản quyền hay file `LICENSE`; chưa có ma trận tương thích; chưa xử lý đa giấy phép (`OR`/`AND`/`WITH`), phiên bản (GPL-2.0-only vs -or-later).
- Chưa có testbed ‘mã AI sinh ra vi phạm giấy phép’ để đo độ chính xác của phân loại rủi ro cuối cùng.

### 3.3 Architecture diagram

Vẽ sơ đồ bằng Google Drawings / draw.io / Mermaid (hình: caption dưới, sentence case; ghi nguồn nếu tái sử dụng). Gợi ý nội dung sơ đồ:

```text
Source repos (FOSS)  ──►  Corpus Builder (NEW)
   clone/download → select permissive+copyleft repos
   ├─ License Detector (NEW): SPDX-License-Identifier / header / LICENSE file
   ├─ Function extractor (reuse Tree-sitter from Tier 1)
   └─ Dedup + provenance (repo, commit, path, license)
        │
        ▼
 ReferenceDatabase (SQLite, extended schema: spdx_id, expression, version, source_url, sha)
        │
 query by matched reference function id (from Tier 1 / Tier 2)
        ▼
 SPDX Risk Classifier (NEW)
   ├─ normalise SPDX expression (OR / AND / WITH)
   ├─ compatibility matrix × target-project profile (proprietary / SaaS / open)
   └─ risk: CRITICAL / HIGH / MEDIUM / LOW / UNKNOWN + explanation
        ▼
 Output to risk aggregator / reports (JSON, SARIF)
```

### 3.4 Technology and tool justification (TABLE II)

| Công nghệ/công cụ | Vai trò | Lý do chọn (và phương án thay thế đã cân nhắc) |
|---|---|---|
| SQLite (mở rộng schema) | Lưu kho tham chiếu + nguồn gốc | Đã dùng, không cần máy chủ, chạy offline. |
| SPDX license list + license-expression (Python) | Chuẩn hoá nhãn giấy phép | Chuẩn quốc tế; thay thế: tự regex (dễ sai). |
| ScanCode Toolkit / FOSSology | Ground truth và so sánh | Công cụ tham chiếu phổ biến. |
| Tree-sitter | Tách hàm (dùng lại module của Quân) | Nhất quán toàn dự án. |
| GitHub API / git clone (offline sau khi tải) | Thu thập repo | Nhanh; tuân thủ giới hạn API và điều khoản. |
| pytest + dữ liệu vàng | Kiểm thử bộ nhận diện | Đảm bảo hồi quy. |

### 3.5 Methodology (15 điểm) — ABC framework (Stol & Fitzgerald, 2018)

- Loại nghiên cứu: **Solution-seeking** (xây dựng artefact: corpus + classifier) kết hợp một phần **Knowledge-seeking** (đo tỷ lệ/độ chính xác nhận diện giấy phép trên repo thật).
- Chiến lược ABC đề xuất: **Sample study** (lấy mẫu repo/tệp FOSS để đo — generalisability cao hơn) + **Experimental simulation** (testbed AI-sinh có kiểm soát). Nêu rõ trade-off A–B–C; nhóm chốt với giảng viên.
- 3 nghiên cứu: (S1) xây corpus & đo độ phủ nhãn; (S2) đánh giá bộ nhận diện SPDX; (S3) phân loại rủi ro trên testbed AI-sinh + so ScanCode.

**Quy trình phương pháp:**

1. Chọn tiêu chí lấy mẫu repo (ngôn ngữ Python, đa dạng giấy phép, số sao/độ hoạt động, có LICENSE); ghi lại số repo/hàm.
2. Thu thập → tách hàm → khử trùng lặp → gắn nhãn bằng bộ nhận diện; xác thực ngẫu nhiên ≥300 tệp bằng thủ công + ScanCode (đo Cohen’s κ giữa các nguồn nhãn).
3. Hiện thực SPDX parser/normaliser và ma trận tương thích theo kịch bản dự án đích; viết unit test với ca đặc biệt (dual license, -only/-or-later, ngoại lệ).
4. Tạo testbed: chọn hàm từ repo GPL/AGPL/LGPL; yêu cầu ≥2 trợ lý AI viết lại/tái tạo; phối hợp Quân/Sơn chạy phát hiện clone; ghi nhãn rủi ro kỳ vọng.
5. Đánh giá: accuracy/macro-F1 nhận diện giấy phép; độ chính xác mức rủi ro; so sánh ScanCode (độ khớp, thời gian, offline).
6. Phân tích lỗi, hạn chế pháp lý/đạo đức, viết kết luận.

## 4. Project Plan

### 4.1 Phases and 3-month Gantt (12 tuần)

| Giai đoạn | Công việc chính | Tuần | Sản phẩm bàn giao |
|---|---|---|---|
| P1 Literature & baseline | Scholar–Zotero ≥15 bài; kiểm kê schema, LICENSE_RISK_MAP, kho 20 hàm | W1–W3 | Zotero collection, tài liệu schema |
| P2 Thiết kế | Schema mở rộng, tiêu chí lấy mẫu, ma trận tương thích, protocol | W3–W5 | Schema v2, protocol, ma trận v0 |
| P3 Hiện thực | Corpus builder, SPDX detector, classifier, testbed | W5–W8 | Corpus v1 (≥20k hàm), module license |
| P4 Thực nghiệm | S1, S2, S3, so ScanCode | W8–W11 | Bảng kết quả, confusion matrix |
| P5 Hoàn thiện | Proposal v1.0→v2.0, slide License | W10–W12 | Doc cuối + slide 9 |

Vẽ Gantt thành hình (Google Sheets/draw.io), cột = W1…W12, đánh dấu mốc: *M1* (W2: chốt tiêu đề, registry), *M2* (W4: Lit-review ≥10 bài + baseline chạy lại), *M3* (W8: prototype), *M4* (W11: kết quả đánh giá), *M5* (W12: v1.0/v2.0 + slide).

### 4.2 Feasibility, risks and resources

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Giới hạn API/dung lượng khi thu thập | Trung bình | Dùng git clone shallow; giới hạn 100–200 repo; dùng bộ dữ liệu có sẵn (ví dụ license-aware corpora) nếu cần. |
| Nhãn giấy phép sai/thiếu trong repo | Cao | Xác thực chéo ScanCode + kiểm thủ công mẫu; gắn nhãn UNKNOWN thay vì đoán. |
| Vấn đề pháp lý/điều khoản khi lưu mã | Trung bình | Chỉ dùng cho nghiên cứu, lưu hash + nguồn gốc, tôn trọng license; nêu rõ trong ethics. |
| Testbed AI-sinh nhỏ/chủ quan | Trung bình | Prompt chuẩn hoá, nhiều mô hình, mô tả minh bạch và hạn chế. |

**Nguồn lực:** máy CPU-only (không GPU), Python 3.x, repo `DoAn`, Zotero Group library, Google Workspace; công sức ~300 giờ/môn (90 lên lớp + 207 tự học) — ước lượng riêng cho đề tài này khoảng 10–12 giờ/tuần.

## 5. Expected Results

### 5.1 Measurable results

- Kho ≥20.000 hàm có nhãn SPDX và provenance (MT1) + báo cáo thống kê (phân bố giấy phép, độ phủ).
- Bộ nhận diện SPDX F1 ≥90% và ma trận tương thích ≥10 giấy phép (MT2).
- Phân loại rủi ro ≥85% đúng trên testbed AI-sinh, so sánh với ScanCode (MT3).

### 5.2 Deliverables (products)

- Dataset kho tham chiếu (SQLite + script dựng lại) và tài liệu schema.
- Module `license_detector`, `risk_classifier` và ma trận tương thích (JSON/YAML) có test.
- Testbed mã AI-sinh vi phạm license (README); proposal cá nhân + slide License.

## 6. Evaluation Plan

| Tiêu chí | Chỉ số / cách đo | Ngưỡng chấp nhận | Công cụ / dữ liệu |
|---|---|---|---|
| Chất lượng nhận diện | Accuracy/macro-F1 SPDX ID; tỷ lệ UNKNOWN | F1≥90% | ≥300 tệp nhãn tay + ScanCode |
| Chất lượng rủi ro | Accuracy mức rủi ro, confusion matrix, under-/over-estimation | ≥85% | Testbed ≥100 mẫu |
| Độ phủ dữ liệu | Số hàm/repo/giấy phép, tỷ lệ hàm có nhãn | ≥20k hàm, ≥95% có nhãn | Thống kê DB |
| Hiệu năng | Thời gian tra cứu license/hàm, dựng DB | ≤ vài ms/tra cứu | SQLite, perf_counter |
| Ổn định | Unit test, kết quả tái lập | 100% pass | pytest |
| Đáp ứng yêu cầu | Offline, giải thích được (explanation), xuất JSON/SARIF | đạt | Checklist |

Nêu rõ **threats to validity** (internal: rò rỉ dữ liệu train/test, tuning trên tập test; external: chỉ Python/tập dữ liệu nhỏ; construct: nhãn synthetic ≠ clone thật) và cách giảm (tách dev/test, lặp ≥3 lần lấy mean±std, báo cáo khoảng tin cậy).

## 7. References (IEEE, quản lý bằng Zotero)

### 7.1 Chiến lược Zotero Group library (không trùng với 4 bạn còn lại)

- Tạo/vào **Zotero Group library chung của Group 8**, mỗi người một *collection* riêng, tên: `G8-Trọng-License`. Gắn tag: `g8, license, spdx, corpus, compliance` + tag trạng thái `to-read / read / cite`.
- Quy trình (Workshop 2.1): Google Scholar, lọc ~5 năm gần nhất (ngoại lệ: bài nền tảng kinh điển), **lướt ≥200 kết quả**, đọc Abstract + Conclusion, lưu vào Zotero; điền *Article summary template* (context, problem, proposal, method, results + threats to validity, limitations) vào note của mỗi bài.
- **Mục tiêu tối thiểu: ≥10 bài đã đọc và được cite thật trong Doc** (cite bằng plugin Zotero để có *embedded Zotero citation*); nên chuẩn bị 15–20 để loại bớt. Chia: ~5 bài nền tảng, ~5 bài gần đây (2021–2026), ~3 bài benchmark/dữ liệu, ~2 bài công cụ cạnh tranh.
- Trước khi thêm bài, kiểm tra trong Group library xem bạn khác đã lưu chưa (tránh trùng); bài dùng chung cho cả nhóm chỉ do nhóm trưởng thêm vào collection *G8-Shared*.
- Ranh giới để không chồng lấn: **bạn chỉ lấy bài về license, SPDX, compliance, license compatibility, corpus có license**; clone cú pháp thuộc Quân, semantic/embedding thuộc Sơn, quantization/ANN thuộc Nam, workflow/AI-assisted risk tổng quát thuộc Hoàng. (Bài LiCoEval nằm ở Trọng; nếu Hoàng cần có thể trích lại từ collection của bạn.)

### 7.2 Từ khóa Google Scholar (copy dán trực tiếp)

- `open source license violation detection source code`
- `SPDX license identifier detection tools ScanCode FOSSology comparison`
- `open source license compatibility matrix analysis`
- `license inconsistencies GitHub empirical study`
- `LLM code generation license compliance memorization copyleft`
- `license-aware code dataset The Stack permissive licenses`
- `software composition analysis license risk proprietary software`
- `software bill of materials SBOM SPDX license compliance`

### 7.3 Danh sách bài gợi ý khởi đầu (cần kiểm chứng trên Scholar trước khi cite)

1. P. Ombredanne, “Free and open source software license compliance: Tools for software composition analysis,” Computer, IEEE, 2020.
2. C. Vendome et al., “License usage and changes: A large-scale study on GitHub,” Empirical Softw. Eng., 2017.
3. C. Vendome et al., “When and why developers adopt and change software licenses,” ICSME, 2015.
4. G. M. Kapitsaki et al., “An insight into license tools for open source software systems,” J. Syst. Softw., 2015.
5. Y. Xu et al., “LiCoEval: Evaluating LLMs on license compliance in code generation,” arXiv, 2024 *(kiểm chứng; chỉ Trọng cite — Hoàng dùng bài khác về AI risk)*.
6. D. M. German et al., “A sentence-matching method for automatic license identification of source code files,” ASE, 2010.
7. D. M. German and M. Di Penta, “A method for open source license compliance of Java applications,” IEEE Softw., 2012.
8. D. A. Almeida et al., “Do software developers understand open source licenses?,” ICPC, 2017.
9. D. Kocetkov et al., “The Stack: 3 TB of permissively licensed source code,” arXiv:2211.15533, 2022.
10. Linux Foundation, “SPDX Specification, Version 2.3,” ISO/IEC 5962:2021.
11. Tài liệu ScanCode Toolkit và SPDX License List — cite dạng online resource.

Định dạng IEEE mẫu: *[1] A. Author, B. Author, “Title,” in Proc. Conf., City, Year, pp. x–y.* Bảng: caption trên, IN HOA, số La Mã (TABLE I). Hình: caption dưới.

---

## 8. Đóng góp của đề tài này vào Group 8 Proposal (60%) và 10–12 slide

Tiêu đề nhóm là **khái quát tối thiểu** (Workshop 2.2) của 5 đề tài cá nhân. Phần đóng góp của Nguyễn Công Trọng:

- Cung cấp **lớp license** biến kết quả ‘giống mã nào’ thành ‘rủi ro giấy phép nào’ — nửa còn lại của tiêu đề nhóm (*Open-Source License Violations*).
- Kho tham chiếu mở rộng là **dữ liệu tham chiếu chung** cho Tier 1 (chỉ mục LSH của Quân), Tier 2 (FAISS của Sơn/Nam) và đánh giá end-to-end của Hoàng.
- Viết literature review nhánh license + Section 3 ‘License engine’ và Section 6 phần rủi ro/độ chính xác license.

**Slide phụ trách (cấu trúc 12 slide gợi ý: 1 Title–Team; 2 Context & problem; 3 Gap, objectives, RQ; 4 Related work; 5 Overall architecture; 6 Tier-1 syntactic filter; 7 Tier-2 semantic detection; 8 CPU optimisation; 9 License engine; 10 Workflow integration & demo; 11 Plan/Gantt & risks; 12 Expected results, evaluation, references):**

- Slide 9 — License engine (SPDX, ma trận tương thích, kho tham chiếu)
- Bảng kết quả so với ScanCode đóng góp vào Slide 12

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

- ☐ Có mô tả schema DB mở rộng và nguồn gốc dữ liệu (provenance)
- ☐ Có phần ethics/giới hạn pháp lý rõ ràng
- ☐ Có đối sánh với ScanCode/FOSSology bằng số liệu

**Lỗi hay mất điểm cần tránh:** trộn APA/Harvard với IEEE; dùng gạch đầu dòng thay cho đoạn văn; hình/bảng không có caption hoặc không dẫn nguồn; mục tiêu không đo được; đề tài trùng lặp với bạn khác; quên chia sẻ Edit cho giảng viên; nộp link thay vì file text chứa link (bản cuối).

## 10. Việc cần làm ngay (7 ngày tới)

1. Điền tiêu đề cá nhân + domain vào registry `MSA36HN-project-registry` (chốt trong 2 tuần đầu).
2. Tạo Google Doc từ template MSE, thêm version log, share Edit cho giảng viên + nhóm; dán link vào cột Group Gdoc (nhóm trưởng).
3. Chạy lại baseline trong `DoAn` trên máy mình, lưu log/ảnh chụp làm bằng chứng (repo không có `.git` → sao lưu bản chạy).
4. Chạy 5–6 truy vấn Scholar ở 7.2, lưu ≥15 bài vào collection riêng trong Zotero Group library.
5. Họp nhóm 30 phút chốt dữ liệu đánh giá chung và thuật ngữ chung.
