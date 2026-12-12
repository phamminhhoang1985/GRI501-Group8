# Dàn ý Individual Project Proposal (30%) — Dương Long Sơn

> **Môn:** GRI501 (GRI501-SP27-MSA36HN) — Graduation Internship | **Giảng viên:** Đức Lê Minh (le.m.duc@gmail.com)
> **Nhóm:** Group 8 | **Vai trò:** Thành viên — phụ trách Tier 2 (ngữ nghĩa Type-3/4)
> **Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
> **Căn chỉnh chiến lược quốc gia:** QĐ 21/2026/QĐ-TTg (hiệu lực 1/7/2026) — **Nhóm 1** (Công nghệ số: AI, dữ liệu lớn, điện toán biên/chạy cục bộ) và **Nhóm 7** (An ninh mạng — an toàn chuỗi cung ứng phần mềm).

## Tiêu đề đề tài (dùng cho registry `MSA36HN-project-registry`)

**Develop a UniXcoder-Embedding and FAISS Retrieval Method to Detect Semantic (Type-3/4) Code Clones in AI-Generated Code on CPU**

Domain gợi ý cho registry: *Kỹ thuật:* AI/NLP for code, Software Engineering; *Nghiệp vụ:* Software supply-chain security / license compliance.

> **Lưu ý cách dùng:** Đây là **dàn ý** (không phải bản proposal hoàn chỉnh). Hãy viết bản tiếng Anh trên Google Doc theo template MSE, bám đúng các heading bên dưới, viết thành đoạn văn hoàn chỉnh (hạn chế gạch đầu dòng), trích dẫn IEEE [1], [2–4] bằng Zotero, và chia sẻ quyền Edit cho le.m.duc@gmail.com. Các số liệu baseline lấy từ báo cáo/benchmark trong repo `DoAn` (Local-Code-Guard) — **hãy mở lại file gốc để đối chiếu trước khi trích dẫn**. Các bài báo ở mục 7 là *gợi ý để tìm và kiểm chứng trên Google Scholar* (xác nhận năm, nơi đăng, DOI trước khi đưa vào Zotero).

---

## 0. Cover page

- Tiêu đề: (như trên) | Giảng viên: Đức Lê Minh | Nhóm: Group 8 | Họ tên + MSSV: Dương Long Sơn (MSSV: ___) | Địa điểm/năm: *Hanoi, 2026*.
- Google Doc đặt tên dạng: `GRI501_G8_Individual_Dương_Long_Sơn` và bật **version log** (bảng ở đầu hoặc cuối tài liệu: phiên bản, ngày, người sửa, nội dung sửa, góp ý đã xử lý) — tiêu chí Presentation (10đ).

## 1. Introduction

### 1.1 Context

Trợ lý AI thường *viết lại* một thuật toán đã tồn tại bằng cấu trúc khác (đổi vòng lặp thành đệ quy, đổi thư viện, đổi tên và thứ tự câu lệnh): đó là clone ngữ nghĩa Type-3/4 mà so khớp cú pháp bỏ lỡ. Đây là kịch bản rủi ro license điển hình của lập trình có AI hỗ trợ.
Các mô hình biểu diễn mã (CodeBERT, GraphCodeBERT, UniXcoder) cho phép so sánh ngữ nghĩa bằng embedding, nhưng triển khai thực tế cần chạy được trên CPU cục bộ. Thuộc Nhóm 1 (AI chạy cục bộ) và Nhóm 7 của QĐ 21/2026.

### 1.2 Problem statement

Tier 2 hiện có Type-4 recall chỉ 28% và tỷ lệ báo nhầm Non-clone 8%, nghĩa là bỏ sót nhiều clone ngữ nghĩa và còn làm phiền người dùng bằng cảnh báo giả.
Câu hỏi: *làm sao nâng chất lượng phát hiện Type-3/4 (đặc biệt cho mã do AI sinh ra) mà không cần GPU và không làm chậm phễu quá mức?*

### 1.3 Research gap

Phần lớn nghiên cứu clone ngữ nghĩa dựa trên học sâu được đánh giá trên BigCloneBench/POJ-104 với GPU và mã do người viết; **thiếu đánh giá cho mã do LLM sinh ra** và cho cấu hình **embedding đóng băng + truy hồi vector + re-ranking nhẹ** chạy CPU.
Ngưỡng tương đồng thường chọn thủ công; ít công trình hiệu chỉnh ngưỡng riêng cho từng loại clone và dùng hard negatives (hàm giống bề mặt nhưng khác chức năng).

### 1.4 SMART objectives

Một mục tiêu chính + 2–3 mục tiêu cụ thể (Session 2), mỗi mục tiêu có chỉ số, ngưỡng và thời hạn trong 3 tháng:

1. **Mục tiêu chính:** Trong 12 tuần, nâng chất lượng Tier 2 cho Type-3/4 bằng hiệu chỉnh ngưỡng, hard negatives, so sánh mô hình embedding và re-ranking nhẹ, vẫn chạy CPU-only.
2. **MT1:** Tăng Type-4 recall từ 28% lên ≥ 50% trên tập kiểm thử đã mở rộng, đồng thời giảm FPR Non-clone từ 8% xuống ≤ 4%.
3. **MT2:** Giữ F1 tổng ≥ 89% (không thấp hơn baseline 89.13% quá 1 điểm) và độ trễ ≤ 100 ms/hàm (baseline 66.02 ms).
4. **MT3:** So sánh có kiểm soát ≥ 3 mô hình (CodeBERT, GraphCodeBERT, UniXcoder) trên cùng dữ liệu; báo cáo ROC-AUC/PR-AUC theo từng loại clone.

### 1.5 Research questions

1. RQ1: Ngưỡng cosine/Jaccard tối ưu cho Type-3 và Type-4 là bao nhiêu khi hiệu chỉnh bằng ROC/PR trên validation set?
2. RQ2: Hard negatives và re-ranking nhẹ (ví dụ kết hợp cosine + đặc trưng cấu trúc) cải thiện Type-4 recall và FPR đến mức nào?
3. RQ3: UniXcoder so với CodeBERT/GraphCodeBERT: đánh đổi giữa chất lượng và độ trễ trên CPU?
4. RQ4: Chất lượng Tier 2 trên mã do AI sinh khác mã người viết ra sao?

### 1.6 Scope

**Trong phạm vi:**

- Tầng 2 (embedding + truy hồi vector + quyết định ngưỡng); dữ liệu Python.
- So sánh 3 mô hình đã xuất ONNX hoặc có thể xuất ONNX; tinh chỉnh nhẹ (nếu thực hiện) chỉ dùng CPU hoặc không fine-tune mà chỉ huấn luyện bộ phân loại/re-ranker nhỏ (logistic regression, gradient boosting) trên đặc trưng cosine + Jaccard.
- Dữ liệu: `synthetic_testset.json` mở rộng + tập AI-sinh (do Sơn tạo bằng prompt “viết lại hàm X theo cách khác”) + tập con CodeSearchNet/BigCloneBench.

**Ngoài phạm vi (nói rõ để tránh bị trừ điểm ‘thiếu tập trung’ hoặc trùng với 4 bạn còn lại):**

- Không tối ưu lượng tử hoá/ANN (Nam), không chuẩn hoá AST/MinHash (Quân), không license (Trọng), không CI/pre-commit (Hoàng).
- Không pre-train mô hình mới, không dùng GPU.

## 2. Background and Related Work

Mỗi nhóm chủ đề dưới đây là một tiểu mục; mỗi tiểu mục dẫn ≥2–3 bài (tổng ≥10 bài trong Zotero để đạt **Excellent** tiêu chí Literature review). Kết thúc phần này bằng một bảng so sánh (TABLE I) *công trình – kỹ thuật – dữ liệu – điểm mạnh – hạn chế – liên hệ với đề tài của bạn* và 1 đoạn chốt gap.

- **2.1 Clone ngữ nghĩa (Type-3/4) & benchmark** — BigCloneBench, POJ-104, Google Code Jam, CodeXGLUE clone detection.
- **2.2 Mô hình biểu diễn mã** — CodeBERT, GraphCodeBERT, UniXcoder, CodeT5; embedding đối chiếu (contrastive).
- **2.3 Mạng nơ-ron cho clone** — ASTNN, FA-AST + GNN, TBCNN; so với embedding đóng băng.
- **2.4 Truy hồi vector** (chỉ ở mức dùng FAISS, phần ANN chuyên sâu thuộc Nam).
- **2.5 Hiệu chỉnh ngưỡng & hard negative mining** — ROC/PR, calibration, contrastive hard negatives.
- **2.6 Khả năng khái quát hoá** — nghiên cứu về generalizability của mô hình clone trên dữ liệu mới.

## 3. Proposed Solution

### 3.1 Solution description

Mô tả giải pháp đối chiếu từng gap ở 1.3 (gap → thành phần giải pháp tương ứng). Phần này chiếm **25 điểm** — viết kỹ nhất.

### 3.2 Phần đang có trong repo `DoAn` (baseline có thể tái sử dụng)

- `embedding_onnx.py` — `ONNXCodeEmbedder`: UniXcoder xuất ONNX, vector 768 chiều, `max_length=256`.
- `vector_store.py` — `FAISSVectorStore` dùng `IndexFlatIP` (cosine trên vector chuẩn hoá), ngưỡng cosine ≥ 0.70.
- `pipeline.py` — nhánh Tier 2 và quy tắc tách Type-3/Type-4 theo Jaccard (≥ 0.40) cùng ngưỡng cosine.
- `REVIEW\lydokhongchon.md` — ghi chú lý do chọn/không chọn mô hình/cấu hình (đọc kỹ trước khi viết Section 3.4).

**Baseline đo được trong `DoAn` (dùng làm điểm xuất phát để chứng minh cải thiện):**

- Hybrid FP32: Precision 97.62%, Recall 82.0%, F1 89.13%, 66.02 ms/hàm; Type-3 recall 100%.
- **Điểm yếu:** Type-4 recall chỉ **28%**; **8%** mẫu Non-clone bị báo nhầm (false positive).
- Ngưỡng cosine 0.70 và 0.40 (Jaccard) chọn thủ công, chưa hiệu chỉnh bằng ROC/PR; chưa dùng hard negatives; chưa có dữ liệu mã do AI sinh ra có nhãn semantic.

### 3.3 Architecture diagram

Vẽ sơ đồ bằng Google Drawings / draw.io / Mermaid (hình: caption dưới, sentence case; ghi nguồn nếu tái sử dụng). Gợi ý nội dung sơ đồ:

```text
function code (candidates from Tier 1 / all functions)
        │
        ▼
 Tokeniser (UniXcoder, max_length=256 → test 512, chunking NEW)
        │
        ▼
 ONNXCodeEmbedder (768-d, L2-normalised)  [model swap: CodeBERT / GraphCodeBERT / UniXcoder]
        │
        ▼
 FAISSVectorStore (IndexFlatIP) → top-k neighbours + cosine
        │
        ▼
 Re-ranker (NEW): features = cosine, Jaccard, length ratio, AST-depth, ... 
        │   calibrated thresholds (Type-3 vs Type-4, NEW)
        ▼
 Decision: Non-clone | Type-3 | Type-4 (+ score) → Risk aggregator
```

### 3.4 Technology and tool justification (TABLE II)

| Công nghệ/công cụ | Vai trò | Lý do chọn (và phương án thay thế đã cân nhắc) |
|---|---|---|
| UniXcoder (ONNX) | Embedding mã | Mô hình đa phương thức, cho kết quả tốt ở truy hồi mã; baseline hiện tại. |
| CodeBERT, GraphCodeBERT | Mô hình so sánh | Chuẩn đối chứng phổ biến; GraphCodeBERT dùng data-flow. |
| ONNX Runtime (CPU) | Suy luận | Đã dùng; cắm chung với Nam. |
| FAISS (IndexFlatIP) | Truy hồi tương đồng cosine | Chính xác, đơn giản; ANN do Nam đánh giá. |
| scikit-learn | Re-ranker/hiệu chỉnh ngưỡng, ROC/PR | Nhẹ, chạy CPU, dễ giải thích. |
| CodeSearchNet / BigCloneBench / POJ-104 | Dữ liệu và hard negatives | Chuẩn cộng đồng. |

### 3.5 Methodology (15 điểm) — ABC framework (Stol & Fitzgerald, 2018)

- Loại nghiên cứu: **Solution-seeking** (cải tiến phương pháp + đánh giá thực nghiệm).
- Chiến lược ABC đề xuất: **Laboratory experiment/Computer simulation trên benchmark** (control & rigour cao); biện luận hạn chế về generalisability và cách giảm bằng tập AI-sinh. Nhóm chốt cuối với giảng viên.
- 3 nghiên cứu: (S1) hiệu chỉnh ngưỡng + hard negatives; (S2) so sánh mô hình; (S3) re-ranking nhẹ và mã AI-sinh.

**Quy trình phương pháp:**

1. Tái chạy baseline Tier 2 trên tập hiện có; thống kê lỗi (confusion matrix theo loại clone) để hiểu 72% Type-4 bị bỏ sót và 8% FP.
2. Xây tập dữ liệu mở rộng: chia train/validation/test (không rò rỉ theo nhóm hàm gốc); tạo hard negatives (cùng cấu trúc, khác chức năng) và Type-4 do AI viết lại (kiểm tra thủ công/unit test hành vi một mẫu).
3. S1: vẽ ROC/PR, chọn ngưỡng theo mục tiêu (ví dụ recall tối đa với FPR ≤4%); hiệu chỉnh riêng Type-3/Type-4.
4. S2: xuất ONNX và đo 3 mô hình cùng điều kiện (độ dài chuỗi, số luồng) — ghi chú: phối hợp Nam về cấu hình ONNX.
5. S3: huấn luyện re-ranker nhỏ trên đặc trưng; ablation từng đặc trưng; đánh giá mã người vs AI.
6. Phân tích lỗi định tính (10–20 ví dụ), threats to validity, viết kết luận.

## 4. Project Plan

### 4.1 Phases and 3-month Gantt (12 tuần)

| Giai đoạn | Công việc chính | Tuần | Sản phẩm bàn giao |
|---|---|---|---|
| P1 Literature & baseline | Scholar–Zotero ≥15 bài; phân tích lỗi baseline | W1–W3 | Zotero collection, confusion matrix |
| P2 Dữ liệu & thiết kế | Dataset mở rộng, hard negatives, protocol | W3–W5 | Dataset v1 + protocol |
| P3 Hiện thực | Ngưỡng hiệu chỉnh, chuyển mô hình ONNX, re-ranker | W5–W8 | Module Tier 2 v0.5 |
| P4 Thực nghiệm | S1, S2, S3, phân tích lỗi | W8–W11 | Bảng ROC/PR, so sánh mô hình |
| P5 Hoàn thiện | Proposal v1.0→v2.0, slide Tier 2 | W10–W12 | Doc cuối + slide 7 |

Vẽ Gantt thành hình (Google Sheets/draw.io), cột = W1…W12, đánh dấu mốc: *M1* (W2: chốt tiêu đề, registry), *M2* (W4: Lit-review ≥10 bài + baseline chạy lại), *M3* (W8: prototype), *M4* (W11: kết quả đánh giá), *M5* (W12: v1.0/v2.0 + slide).

### 4.2 Feasibility, risks and resources

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Tập Type-4 nhãn chủ quan | Cao | Kiểm chứng bằng unit test hành vi / 2 người gán nhãn, tính Cohen’s κ. |
| Re-ranker overfit tập nhỏ | Trung bình | Cross-validation, giữ test tách biệt, mô hình đơn giản. |
| Xuất ONNX CodeBERT/GraphCodeBERT lỗi | Thấp | Fallback suy luận PyTorch CPU để đo chất lượng; chỉ đo latency bản ONNX khả dụng. |
| Xung đột cấu hình với Nam | Thấp | Chốt cấu hình ONNX chuẩn ở tuần 4. |

**Nguồn lực:** máy CPU-only (không GPU), Python 3.x, repo `DoAn`, Zotero Group library, Google Workspace; công sức ~300 giờ/môn (90 lên lớp + 207 tự học) — ước lượng riêng cho đề tài này khoảng 10–12 giờ/tuần.

## 5. Expected Results

### 5.1 Measurable results

- Type-4 recall ≥50%, FPR ≤4% (MT1) kèm đường ROC/PR theo loại clone.
- F1 tổng ≥89%, ≤100 ms/hàm (MT2).
- Bảng so sánh 3 mô hình (AUC, F1, ms/hàm, kích thước) (MT3) và danh sách đặc trưng re-ranking hữu ích.

### 5.2 Deliverables (products)

- Module Tier 2 nâng cấp (ngưỡng hiệu chỉnh, re-ranker, adapter đa mô hình).
- Tập dữ liệu Type-3/4 + hard negatives + tập AI-sinh (có README).
- Notebook/script đánh giá lặp lại được; proposal cá nhân + slide Tier 2.

## 6. Evaluation Plan

| Tiêu chí | Chỉ số / cách đo | Ngưỡng chấp nhận | Công cụ / dữ liệu |
|---|---|---|---|
| Chất lượng | Precision/Recall/F1 theo Non-clone/Type-3/Type-4; ROC-AUC, PR-AUC; FPR | Type-4 R≥50%, FPR≤4% | Test set tách biệt |
| Hiệu năng | ms/hàm (embed + search) | ≤100 ms/hàm | perf_counter, CPU cố định số luồng |
| Tài nguyên | RAM, kích thước mô hình | ghi nhận | psutil |
| Ổn định/lặp lại | Std qua 5 seed/5 fold | std ≤2 điểm F1 | Cross-validation |
| Khái quát | So sánh mã người vs AI-sinh | chênh F1 ≤5 điểm | Tập AI-sinh |
| Đáp ứng yêu cầu | Chạy offline, CPU-only | đạt | Checklist |

Nêu rõ **threats to validity** (internal: rò rỉ dữ liệu train/test, tuning trên tập test; external: chỉ Python/tập dữ liệu nhỏ; construct: nhãn synthetic ≠ clone thật) và cách giảm (tách dev/test, lặp ≥3 lần lấy mean±std, báo cáo khoảng tin cậy).

## 7. References (IEEE, quản lý bằng Zotero)

### 7.1 Chiến lược Zotero Group library (không trùng với 4 bạn còn lại)

- Tạo/vào **Zotero Group library chung của Group 8**, mỗi người một *collection* riêng, tên: `G8-Sơn-Tier2`. Gắn tag: `g8, tier2, semantic-clone, embedding, unixcoder, faiss` + tag trạng thái `to-read / read / cite`.
- Quy trình (Workshop 2.1): Google Scholar, lọc ~5 năm gần nhất (ngoại lệ: bài nền tảng kinh điển), **lướt ≥200 kết quả**, đọc Abstract + Conclusion, lưu vào Zotero; điền *Article summary template* (context, problem, proposal, method, results + threats to validity, limitations) vào note của mỗi bài.
- **Mục tiêu tối thiểu: ≥10 bài đã đọc và được cite thật trong Doc** (cite bằng plugin Zotero để có *embedded Zotero citation*); nên chuẩn bị 15–20 để loại bớt. Chia: ~5 bài nền tảng, ~5 bài gần đây (2021–2026), ~3 bài benchmark/dữ liệu, ~2 bài công cụ cạnh tranh.
- Trước khi thêm bài, kiểm tra trong Group library xem bạn khác đã lưu chưa (tránh trùng); bài dùng chung cho cả nhóm chỉ do nhóm trưởng thêm vào collection *G8-Shared*.
- Ranh giới để không chồng lấn: **bạn chỉ lấy bài về semantic clone, pre-trained code models, embedding đối chiếu, hiệu chỉnh ngưỡng**; MinHash/AST/duplication thuộc Quân, quantization/ANN/HNSW/ONNX tối ưu thuộc Nam, license/SPDX thuộc Trọng, workflow/AI risk thuộc Hoàng.

### 7.2 Từ khóa Google Scholar (copy dán trực tiếp)

- `semantic code clone detection "Type-4" deep learning BigCloneBench`
- `UniXcoder unified cross-modal pre-training code representation`
- `CodeBERT GraphCodeBERT code clone detection comparison`
- `code embeddings contrastive learning hard negatives code search`
- `generalizability code clone detection pre-trained models`
- `AST neural network clone detection ASTNN flow-augmented`
- `LLM-generated code semantic similarity detection rewritten code`
- `threshold calibration ROC precision-recall imbalanced similarity`

### 7.3 Danh sách bài gợi ý khởi đầu (cần kiểm chứng trên Scholar trước khi cite)

1. D. Guo et al., “UniXcoder: Unified cross-modal pre-training for code representation,” ACL, 2022.
2. Z. Feng et al., “CodeBERT: A pre-trained model for programming and natural languages,” Findings of EMNLP, 2020.
3. D. Guo et al., “GraphCodeBERT: Pre-training code representations with data flow,” ICLR, 2021.
4. S. Lu et al., “CodeXGLUE: A machine learning benchmark dataset for code understanding and generation,” NeurIPS Datasets & Benchmarks, 2021.
5. H. Husain et al., “CodeSearchNet challenge: Evaluating the state of semantic code search,” arXiv:1909.09436, 2019.
6. J. Zhang et al., “A novel neural source code representation based on abstract syntax tree (ASTNN),” ICSE, 2019.
7. W. Wang et al., “Detecting code clones with graph neural network and flow-augmented abstract syntax tree,” SANER, 2020.
8. L. Mou et al., “Convolutional neural networks over tree structures for programming language processing (TBCNN),” AAAI, 2016.
9. Y. Wang et al., “CodeT5: Identifier-aware unified pre-trained encoder-decoder models for code understanding and generation,” EMNLP, 2021.
10. A. Sonnekalb et al., “Generalizability of code clone detection on CodeBERT,” ASE, 2022.
11. N. Reimers and I. Gurevych, “Sentence-BERT: Sentence embeddings using Siamese BERT-networks,” EMNLP-IJCNLP, 2019.
12. J. Davis and M. Goadrich, “The relationship between precision-recall and ROC curves,” ICML, 2006.
13. A. Neelakantan et al., “Text and code embeddings by contrastive pre-training,” arXiv:2201.10005, 2022.

Định dạng IEEE mẫu: *[1] A. Author, B. Author, “Title,” in Proc. Conf., City, Year, pp. x–y.* Bảng: caption trên, IN HOA, số La Mã (TABLE I). Hình: caption dưới.

---

## 8. Đóng góp của đề tài này vào Group 8 Proposal (60%) và 10–12 slide

Tiêu đề nhóm là **khái quát tối thiểu** (Workshop 2.2) của 5 đề tài cá nhân. Phần đóng góp của Dương Long Sơn:

- Cung cấp **Tier 2** — bộ phát hiện ngữ nghĩa và cấu hình ngưỡng cuối cùng của phễu; số liệu Type-3/4 là chỉ số chất lượng chính của proposal nhóm.
- Phối hợp Nam: cấu hình ONNX/ANN không được làm tụt chất lượng bạn đã đo (đồng bộ tập kiểm thử chung).
- Viết literature review nhánh semantic clone + Section 3 ‘Semantic detection’ và Section 6 phần chất lượng.

**Slide phụ trách (cấu trúc 12 slide gợi ý: 1 Title–Team; 2 Context & problem; 3 Gap, objectives, RQ; 4 Related work; 5 Overall architecture; 6 Tier-1 syntactic filter; 7 Tier-2 semantic detection; 8 CPU optimisation; 9 License engine; 10 Workflow integration & demo; 11 Plan/Gantt & risks; 12 Expected results, evaluation, references):**

- Slide 7 — Tier-2 semantic detection (embedding, ngưỡng, kết quả Type-3/4)
- Biểu đồ ROC/PR đóng góp vào Slide 12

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

- ☐ Có confusion matrix theo loại clone trước/sau cải tiến
- ☐ Tập test tách biệt hoàn toàn khỏi lúc chọn ngưỡng
- ☐ Có phân tích lỗi định tính ít nhất 10 ví dụ

**Lỗi hay mất điểm cần tránh:** trộn APA/Harvard với IEEE; dùng gạch đầu dòng thay cho đoạn văn; hình/bảng không có caption hoặc không dẫn nguồn; mục tiêu không đo được; đề tài trùng lặp với bạn khác; quên chia sẻ Edit cho giảng viên; nộp link thay vì file text chứa link (bản cuối).

## 10. Việc cần làm ngay (7 ngày tới)

1. Điền tiêu đề cá nhân + domain vào registry `MSA36HN-project-registry` (chốt trong 2 tuần đầu).
2. Tạo Google Doc từ template MSE, thêm version log, share Edit cho giảng viên + nhóm; dán link vào cột Group Gdoc (nhóm trưởng).
3. Chạy lại baseline trong `DoAn` trên máy mình, lưu log/ảnh chụp làm bằng chứng (repo không có `.git` → sao lưu bản chạy).
4. Chạy 5–6 truy vấn Scholar ở 7.2, lưu ≥15 bài vào collection riêng trong Zotero Group library.
5. Họp nhóm 30 phút chốt dữ liệu đánh giá chung và thuật ngữ chung.
