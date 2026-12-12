# Dàn ý Individual Project Proposal (30%) — Lê Thanh Phương Nam

> **Môn:** GRI501 (GRI501-SP27-MSA36HN) — Graduation Internship | **Giảng viên:** Đức Lê Minh (le.m.duc@gmail.com)
> **Nhóm:** Group 8 | **Vai trò:** Thành viên — phụ trách tối ưu CPU (ONNX/ANN) *(phân công tạm, nhóm xác nhận)*
> **Chủ đề nhóm:** *CPU-Based Local Detection of Code Clones and Open-Source License Violations in AI-Assisted Development*
> **Căn chỉnh chiến lược quốc gia:** QĐ 21/2026/QĐ-TTg (hiệu lực 1/7/2026) — **Nhóm 1** (Công nghệ số: AI, dữ liệu lớn, điện toán biên/chạy cục bộ) và **Nhóm 7** (An ninh mạng — an toàn chuỗi cung ứng phần mềm).

## Tiêu đề đề tài (dùng cho registry `MSA36HN-project-registry`)

**Optimise ONNX Quantisation and Vector-Index Configuration to Reduce CPU Latency of Semantic Code-Clone Detection Without Losing Accuracy**

Domain gợi ý cho registry: *Kỹ thuật:* AI/NLP for code, Software Engineering; *Nghiệp vụ:* Software supply-chain security / license compliance.

> **Lưu ý cách dùng:** Đây là **dàn ý** (không phải bản proposal hoàn chỉnh). Hãy viết bản tiếng Anh trên Google Doc theo template MSE, bám đúng các heading bên dưới, viết thành đoạn văn hoàn chỉnh (hạn chế gạch đầu dòng), trích dẫn IEEE [1], [2–4] bằng Zotero, và chia sẻ quyền Edit cho le.m.duc@gmail.com. Các số liệu baseline lấy từ báo cáo/benchmark trong repo `DoAn` (Local-Code-Guard) — **hãy mở lại file gốc để đối chiếu trước khi trích dẫn**. Các bài báo ở mục 7 là *gợi ý để tìm và kiểm chứng trên Google Scholar* (xác nhận năm, nơi đăng, DOI trước khi đưa vào Zotero).

---

## 0. Cover page

- Tiêu đề: (như trên) | Giảng viên: Đức Lê Minh | Nhóm: Group 8 | Họ tên + MSSV: Lê Thanh Phương Nam (MSSV: ___) | Địa điểm/năm: *Hanoi, 2026*.
- Google Doc đặt tên dạng: `GRI501_G8_Individual_Lê_Thanh_Phương_Nam` và bật **version log** (bảng ở đầu hoặc cuối tài liệu: phiên bản, ngày, người sửa, nội dung sửa, góp ý đã xử lý) — tiêu chí Presentation (10đ).

## 1. Introduction

### 1.1 Context

Điện toán biên/chạy cục bộ (Nhóm 1 của QĐ 21/2026) đòi hỏi mô hình nơ-ron nhỏ, nhanh trên CPU. Lượng tử hoá INT8 thường được kỳ vọng giảm 2–4 lần kích thước và tăng tốc, nhưng với Transformer (đặc biệt có LayerNorm/GELU/softmax) lượng tử hoá động ngây thơ có thể làm sai lệch mạnh embedding.
Một công cụ quét mã dùng trong pre-commit phải trả kết quả trong vài giây; độ trễ 66–104 ms/hàm và kho tham chiếu lớn làm tổng thời gian không chấp nhận được.

### 1.2 Problem statement

Trong `DoAn`, INT8 động vừa chậm hơn FP32 vừa phá vỡ phân bố cosine (Specificity 0%), nên không dùng được; FP32 nặng ~502 MB. Chưa có cấu hình ONNX + chỉ mục vector được tối ưu có kiểm chứng độ chính xác.
Câu hỏi: *cấu hình lượng tử hoá/suy luận/chỉ mục nào giảm độ trễ và bộ nhớ nhiều nhất mà vẫn giữ F1 và specificity gần FP32?*

### 1.3 Research gap

Nhiều nghiên cứu lượng tử hoá Transformer tập trung vào NLP và GPU; **ít đánh giá trên mô hình mã (UniXcoder) cho tác vụ truy hồi/clone trên CPU**, đặc biệt về ‘sụp’ cosine và ngưỡng tương đồng.
Chưa có so sánh hệ thống giữa static/dynamic/mixed-precision INT8, tối ưu luồng/batching và ANN (HNSW, IVF-PQ) trong cùng một phễu phát hiện clone ở quy mô hàng chục nghìn hàm.

### 1.4 SMART objectives

Một mục tiêu chính + 2–3 mục tiêu cụ thể (Session 2), mỗi mục tiêu có chỉ số, ngưỡng và thời hạn trong 3 tháng:

1. **Mục tiêu chính:** Trong 12 tuần, tìm cấu hình ONNX + chỉ mục vector giảm độ trễ Tier 2 trên CPU mà không làm giảm chất lượng đáng kể.
2. **MT1:** Đạt ≤ 40 ms/hàm (giảm ≥ 40% so với 66.02 ms) với F1 ≥ 87% và Specificity ≥ 90% (giữ trong 2 điểm F1 so với FP32).
3. **MT2:** Kích thước mô hình giảm ≥ 50% (≤ ~250 MB) và RAM đỉnh giảm tương ứng.
4. **MT3:** Với kho 50.000–100.000 vector, truy vấn ANN (HNSW hoặc IVF-PQ) nhanh ≥ 10× so với `IndexFlatIP` với recall@k ≥ 0.95 so với tìm kiếm chính xác.

### 1.5 Research questions

1. RQ1: Vì sao dynamic INT8 làm sụp cosine trên UniXcoder, và static quantization có calibration / MatMul-only INT8 / mixed precision khắc phục được tới mức nào?
2. RQ2: Tổ hợp số luồng (`intra_op_threads`), batch size và độ dài chuỗi nào cho throughput/độ trễ tốt nhất trên CPU mục tiêu?
3. RQ3: HNSW và IVF-PQ so với `IndexFlatIP`: đánh đổi giữa recall@k, độ trễ, RAM và thời gian dựng chỉ mục?
4. RQ4: Tối ưu có ảnh hưởng thế nào đến F1/Specificity cuối của phễu?

### 1.6 Scope

**Trong phạm vi:**

- Mô hình: UniXcoder (ONNX); biến thể FP32, dynamic INT8, MatMul-only INT8, static INT8 (calibration), FP16/mixed (nếu CPU hỗ trợ), có thể thử graph optimisation/fusion.
- Suy luận: ONNX Runtime CPU, luồng/batch/độ dài chuỗi; đo trên 1–2 cấu hình CPU thực tế.
- Chỉ mục: `IndexFlatIP`, `IndexHNSWFlat`, `IndexIVFPQ` (FAISS).

**Ngoài phạm vi (nói rõ để tránh bị trừ điểm ‘thiếu tập trung’ hoặc trùng với 4 bạn còn lại):**

- Không đổi mô hình/thuật toán phân loại (Sơn), không MinHash/AST (Quân), không license (Trọng), không workflow CI (Hoàng).
- Không dùng GPU, không training/QAT đầy đủ (chỉ PTQ; QAT chỉ nêu là hướng mở).

## 2. Background and Related Work

Mỗi nhóm chủ đề dưới đây là một tiểu mục; mỗi tiểu mục dẫn ≥2–3 bài (tổng ≥10 bài trong Zotero để đạt **Excellent** tiêu chí Literature review). Kết thúc phần này bằng một bảng so sánh (TABLE I) *công trình – kỹ thuật – dữ liệu – điểm mạnh – hạn chế – liên hệ với đề tài của bạn* và 1 đoạn chốt gap.

- **2.1 Lượng tử hoá mạng nơ-ron** — integer-only inference, PTQ vs QAT, calibration (min–max, entropy, percentile).
- **2.2 Lượng tử hoá Transformer** — Q8BERT, I-BERT, outlier/LayerNorm gây khó, LLM.int8().
- **2.3 ONNX Runtime & tối ưu suy luận CPU** — graph optimisation, threading, batching.
- **2.4 ANN search** — HNSW, Product Quantization/IVF-PQ, ANN-Benchmarks, FAISS.
- **2.5 Nén mô hình** — distillation, pruning (nêu như hướng thay thế, không thực hiện).
- **2.6 Embedding anisotropy/‘cosine collapse’** — vì sao embedding co cụm và ảnh hưởng ngưỡng.

## 3. Proposed Solution

### 3.1 Solution description

Mô tả giải pháp đối chiếu từng gap ở 1.3 (gap → thành phần giải pháp tương ứng). Phần này chiếm **25 điểm** — viết kỹ nhất.

### 3.2 Phần đang có trong repo `DoAn` (baseline có thể tái sử dụng)

- `tests/export_onnx.py` — xuất UniXcoder sang ONNX và các biến thể lượng tử hoá.
- `models/unixcoder.onnx` (FP32, ~502 MB), `models/unixcoder_int8.onnx` (dynamic INT8, ~126 MB), `models/unixcoder_matmul_int8.onnx` (**chưa được benchmark**).
- `reports/benchmark_results_int8.json` và `benchmark.py` — kết quả và script đo hiện có.
- `embedding_onnx.py` (`intra_op_threads`, session options) và `vector_store.py` (`IndexFlatIP`).

**Baseline đo được trong `DoAn` (dùng làm điểm xuất phát để chứng minh cải thiện):**

- FP32: **66.02 ms/hàm**, F1 89.13%.
- Dynamic INT8: **103.63 ms/hàm (chậm hơn FP32)**; cosine bị ‘sụp’: Recall 100% nhưng **Specificity 0%** vì 100/100 mẫu Non-clone vượt ngưỡng 0.70 (embedding bị co về một vùng).
- Biến thể `matmul_int8` chưa đo; chưa thử static quantization có calibration, chưa tinh chỉnh batching/threading; `IndexFlatIP` là tìm kiếm vét cạn nên sẽ tuyến tính theo kích thước kho.

### 3.3 Architecture diagram

Vẽ sơ đồ bằng Google Drawings / draw.io / Mermaid (hình: caption dưới, sentence case; ghi nguồn nếu tái sử dụng). Gợi ý nội dung sơ đồ:

```text
UniXcoder FP32 (PyTorch)
        │ export_onnx.py
        ▼
 ONNX FP32  ──► variants:
   ├─ dynamic INT8      (baseline: slow + cosine collapse)
   ├─ MatMul-only INT8  (exists, NOT benchmarked)
   ├─ static INT8 + calibration set (NEW)
   └─ mixed precision (keep LayerNorm/softmax in FP32) (NEW)
        │
        ▼
 ONNX Runtime CPU: intra_op_threads × batch × max_length grid (NEW)
        │
        ▼
 Embeddings (768-d) ──► FAISS: Flat | HNSW | IVF-PQ  (NEW)
        │
        ▼
 Evaluation harness: ms/fn, throughput, RAM, size, F1, specificity, recall@k vs FP32+Flat
```

### 3.4 Technology and tool justification (TABLE II)

| Công nghệ/công cụ | Vai trò | Lý do chọn (và phương án thay thế đã cân nhắc) |
|---|---|---|
| ONNX Runtime + onnxruntime.quantization | Suy luận và lượng tử hoá (dynamic/static, QDQ/QOperator) | Sẵn trong repo; hỗ trợ calibration; thay thế: PyTorch quantization (khó triển khai CPU nhẹ). |
| Calibration dataset (~200–1000 hàm) | Hiệu chỉnh thang lượng tử | Cần đại diện cho phân bố mã; lấy từ kho FOSS, tách khỏi tập test. |
| FAISS (Flat, HNSW, IVF-PQ) | Chỉ mục vector | Chuẩn công nghiệp; thay thế: hnswlib, Annoy. |
| psutil/perf_counter/onnxruntime profiling | Đo độ trễ, RAM, profile operator | Tìm toán tử nghẽn. |
| Python/numpy/pandas/matplotlib | Phân tích & biểu đồ | Đồng bộ dự án. |

### 3.5 Methodology (15 điểm) — ABC framework (Stol & Fitzgerald, 2018)

- Loại nghiên cứu: **Solution-seeking** (tối ưu kỹ thuật + đánh giá thực nghiệm).
- Chiến lược ABC đề xuất: **Laboratory experiment** (benchmark có kiểm soát, phần cứng cố định — rigour/control cao, generalisability thấp vì phụ thuộc CPU) kèm **Computer simulation** cho thí nghiệm scaling với vector tổng hợp; nêu rõ trade-off A–B–C. Nhóm chốt với giảng viên.
- 3 nghiên cứu: (S1) chẩn đoán + sửa cosine collapse; (S2) grid suy luận; (S3) ANN scaling.

**Quy trình phương pháp:**

1. Chuẩn hoá môi trường đo: ghi CPU/RAM/OS/phiên bản ONNX Runtime/FAISS; warm-up, ≥30 lần lặp, báo cáo trung vị & p95.
2. Chạy lại FP32 & dynamic INT8; chẩn đoán: so sánh embedding FP32 vs INT8 theo lớp (cosine giữa hai biểu diễn), xác định lớp/toán tử gây lệch; vẽ phân bố cosine Clone vs Non-clone.
3. S1: benchmark `matmul_int8` (chưa đo), static quantization với calibration (so sánh min–max/entropy/percentile), mixed precision (loại trừ LayerNorm/Softmax/GELU khỏi lượng tử hoá); đánh giá F1/Specificity và hiệu chỉnh lại ngưỡng nếu cần (phối hợp Sơn).
4. S2: grid `intra_op_threads` ∈ {1,2,4,8}, batch ∈ {1,4,8,16}, max_length ∈ {128,256}; ghi throughput/độ trễ; sắp xếp theo độ dài để giảm padding.
5. S3: sinh/ghi nhận 10³–10⁵ embedding; so Flat vs HNSW (M, efConstruction, efSearch) vs IVF-PQ (nlist, m, nbits): recall@k, ms/truy vấn, RAM, thời gian dựng.
6. Chọn cấu hình đề xuất trên đường Pareto (độ trễ–F1–RAM); xác nhận lại trên tập test; viết threats to validity.

## 4. Project Plan

### 4.1 Phases and 3-month Gantt (12 tuần)

| Giai đoạn | Công việc chính | Tuần | Sản phẩm bàn giao |
|---|---|---|---|
| P1 Literature & baseline | Scholar–Zotero ≥15 bài; tái chạy FP32/INT8; chẩn đoán collapse | W1–W3 | Zotero collection, log, phân bố cosine |
| P2 Thiết kế | Protocol đo, calibration set, lưới tham số | W3–W5 | Protocol + dataset calibration |
| P3 Hiện thực | Static/mixed quantization, harness benchmark, ANN index | W5–W8 | Mô hình biến thể + script |
| P4 Thực nghiệm | S1, S2, S3 | W8–W11 | Bảng/biểu đồ Pareto |
| P5 Hoàn thiện | Proposal v1.0→v2.0, slide CPU | W10–W12 | Doc cuối + slide 8 |

Vẽ Gantt thành hình (Google Sheets/draw.io), cột = W1…W12, đánh dấu mốc: *M1* (W2: chốt tiêu đề, registry), *M2* (W4: Lit-review ≥10 bài + baseline chạy lại), *M3* (W8: prototype), *M4* (W11: kết quả đánh giá), *M5* (W12: v1.0/v2.0 + slide).

### 4.2 Feasibility, risks and resources

| Rủi ro | Mức độ | Biện pháp giảm thiểu |
|---|---|---|
| Mọi biến thể INT8 vẫn làm tụt chất lượng | Cao | Giữ mixed precision/FP32 cho lớp nhạy cảm; thử FP16/graph optimisation; kết quả âm vẫn là đóng góp nếu phân tích tốt. |
| CPU khác nhau cho kết quả khác nhau (VNNI/AVX512) | Trung bình | Ghi cấu hình; đo trên ≥2 máy; không khái quát hoá quá mức. |
| Bộ nhớ khi dựng chỉ mục 100k | Trung bình | Giới hạn N, dùng IVF-PQ, tính toán theo lô. |
| Xung đột ngưỡng với Sơn | Thấp | Đồng bộ tập test, chốt giao thức hiệu chỉnh ở tuần 4. |

**Nguồn lực:** máy CPU-only (không GPU), Python 3.x, repo `DoAn`, Zotero Group library, Google Workspace; công sức ~300 giờ/môn (90 lên lớp + 207 tự học) — ước lượng riêng cho đề tài này khoảng 10–12 giờ/tuần.

## 5. Expected Results

### 5.1 Measurable results

- Cấu hình tối ưu đạt ≤40 ms/hàm, F1 ≥87%, Specificity ≥90% (MT1) và mô hình nhỏ ≥50% (MT2).
- Giải thích cơ chế ‘sụp cosine’ của dynamic INT8 + khuyến nghị cấu hình.
- Biểu đồ scaling ANN với recall@k ≥0.95 và tăng tốc ≥10× (MT3).

### 5.2 Deliverables (products)

- Script xuất/lượng tử hoá ONNX tái lập (`export_onnx.py` mở rộng) và các file model tối ưu.
- Harness benchmark (`benchmark.py` mở rộng) + báo cáo JSON.
- Cấu hình đề xuất cho `embedding_onnx.py`/`vector_store.py`; proposal cá nhân + slide CPU.

## 6. Evaluation Plan

| Tiêu chí | Chỉ số / cách đo | Ngưỡng chấp nhận | Công cụ / dữ liệu |
|---|---|---|---|
| Hiệu năng | ms/hàm (trung vị, p95), throughput (hàm/giây), cold start | ≤40 ms/hàm | onnxruntime, 30 lần lặp |
| Tài nguyên | RAM đỉnh, kích thước file model | ≥50% nhỏ hơn FP32 | psutil, os.stat |
| Chất lượng | F1, Specificity, Recall so với FP32; phân bố cosine; recall@k ANN | F1 giảm ≤2 điểm | Tập test chung với Sơn |
| Khả mở rộng | Độ trễ truy vấn & thời gian dựng vs N | ≥10× Flat @50k–100k | FAISS |
| Ổn định | Độ lệch chuẩn giữa các lần chạy; kết quả xác định | std thấp | Lặp ≥30 |
| Đáp ứng yêu cầu | CPU-only, offline, tương thích pipeline | đạt | Checklist |

Nêu rõ **threats to validity** (internal: rò rỉ dữ liệu train/test, tuning trên tập test; external: chỉ Python/tập dữ liệu nhỏ; construct: nhãn synthetic ≠ clone thật) và cách giảm (tách dev/test, lặp ≥3 lần lấy mean±std, báo cáo khoảng tin cậy).

## 7. References (IEEE, quản lý bằng Zotero)

### 7.1 Chiến lược Zotero Group library (không trùng với 4 bạn còn lại)

- Tạo/vào **Zotero Group library chung của Group 8**, mỗi người một *collection* riêng, tên: `G8-Nam-CPU-Opt`. Gắn tag: `g8, cpu-optimisation, quantization, onnx, ann, hnsw` + tag trạng thái `to-read / read / cite`.
- Quy trình (Workshop 2.1): Google Scholar, lọc ~5 năm gần nhất (ngoại lệ: bài nền tảng kinh điển), **lướt ≥200 kết quả**, đọc Abstract + Conclusion, lưu vào Zotero; điền *Article summary template* (context, problem, proposal, method, results + threats to validity, limitations) vào note của mỗi bài.
- **Mục tiêu tối thiểu: ≥10 bài đã đọc và được cite thật trong Doc** (cite bằng plugin Zotero để có *embedded Zotero citation*); nên chuẩn bị 15–20 để loại bớt. Chia: ~5 bài nền tảng, ~5 bài gần đây (2021–2026), ~3 bài benchmark/dữ liệu, ~2 bài công cụ cạnh tranh.
- Trước khi thêm bài, kiểm tra trong Group library xem bạn khác đã lưu chưa (tránh trùng); bài dùng chung cho cả nhóm chỉ do nhóm trưởng thêm vào collection *G8-Shared*.
- Ranh giới để không chồng lấn: **bạn chỉ lấy bài về quantization, tối ưu suy luận CPU, ONNX Runtime, ANN/HNSW/PQ, anisotropy**; clone cú pháp thuộc Quân, mô hình semantic clone thuộc Sơn, license thuộc Trọng, workflow thuộc Hoàng.

### 7.2 Từ khóa Google Scholar (copy dán trực tiếp)

- `post-training quantization transformer BERT INT8 accuracy degradation`
- `static versus dynamic quantization calibration ONNX Runtime`
- `integer-only inference quantization neural networks efficient`
- `outliers LayerNorm quantization transformer mixed precision`
- `HNSW hierarchical navigable small world approximate nearest neighbor`
- `product quantization nearest neighbor search IVF-PQ FAISS`
- `ANN-Benchmarks approximate nearest neighbor evaluation`
- `embedding anisotropy cosine similarity collapse quantization code models CPU inference`

### 7.3 Danh sách bài gợi ý khởi đầu (cần kiểm chứng trên Scholar trước khi cite)

1. B. Jacob et al., “Quantization and training of neural networks for efficient integer-arithmetic-only inference,” CVPR, 2018.
2. H. Wu et al., “Integer quantization for deep learning inference: Principles and empirical evaluation,” arXiv:2004.09602, 2020.
3. O. Zafrir et al., “Q8BERT: Quantized 8-bit BERT,” EMC²-NIPS Workshop, 2019.
4. S. Kim et al., “I-BERT: Integer-only BERT quantization,” ICML, 2021.
5. Y. Bondarenko et al., “Understanding and overcoming the challenges of efficient transformer quantization,” EMNLP, 2021.
6. T. Dettmers et al., “LLM.int8(): 8-bit matrix multiplication for transformers at scale,” NeurIPS, 2022.
7. Y. A. Malkov and D. A. Yashunin, “Efficient and robust approximate nearest neighbor search using hierarchical navigable small world graphs,” IEEE TPAMI, 2020.
8. H. Jégou et al., “Product quantization for nearest neighbor search,” IEEE TPAMI, 2011.
9. J. Johnson, M. Douze, and H. Jégou, “Billion-scale similarity search with GPUs,” IEEE Trans. Big Data, 2021 (FAISS).
10. M. Aumüller et al., “ANN-Benchmarks: A benchmarking tool for approximate nearest neighbor algorithms,” Inf. Syst., 2020.
11. K. Ethayarajh, “How contextual are contextualized word representations? Comparing the geometry of BERT, ELMo, and GPT-2 embeddings,” EMNLP-IJCNLP, 2019.
12. A. Gholami et al., “A survey of quantization methods for efficient neural network inference,” arXiv:2103.13630, 2021.
13. Tài liệu ONNX Runtime (quantization, performance tuning) — cite dạng online resource.

Định dạng IEEE mẫu: *[1] A. Author, B. Author, “Title,” in Proc. Conf., City, Year, pp. x–y.* Bảng: caption trên, IN HOA, số La Mã (TABLE I). Hình: caption dưới.

---

## 8. Đóng góp của đề tài này vào Group 8 Proposal (60%) và 10–12 slide

Tiêu đề nhóm là **khái quát tối thiểu** (Workshop 2.2) của 5 đề tài cá nhân. Phần đóng góp của Lê Thanh Phương Nam:

- Cung cấp **tầng tối ưu CPU** của phễu: cấu hình mô hình/chỉ mục cuối cùng giúp cả nhóm đạt mục tiêu ‘CPU-based, local’ của tiêu đề nhóm.
- Số liệu ms/hàm, RAM, kích thước mô hình là chỉ số hiệu năng chính của proposal nhóm và là đầu vào cho MT1 của Hoàng (độ trễ commit).
- Viết literature review nhánh quantization/ANN + Section 3 ‘CPU optimisation’ và Section 6 phần hiệu năng.

**Slide phụ trách (cấu trúc 12 slide gợi ý: 1 Title–Team; 2 Context & problem; 3 Gap, objectives, RQ; 4 Related work; 5 Overall architecture; 6 Tier-1 syntactic filter; 7 Tier-2 semantic detection; 8 CPU optimisation; 9 License engine; 10 Workflow integration & demo; 11 Plan/Gantt & risks; 12 Expected results, evaluation, references):**

- Slide 8 — CPU optimisation (so sánh biến thể, Pareto, ANN scaling)
- Biểu đồ độ trễ–F1 đóng góp vào Slide 12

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

- ☐ Có chẩn đoán nguyên nhân cosine collapse (không chỉ báo kết quả)
- ☐ Đã benchmark `matmul_int8` (còn thiếu trong repo)
- ☐ Nêu rõ cấu hình CPU và cách đo (warm-up, số lần lặp)

**Lỗi hay mất điểm cần tránh:** trộn APA/Harvard với IEEE; dùng gạch đầu dòng thay cho đoạn văn; hình/bảng không có caption hoặc không dẫn nguồn; mục tiêu không đo được; đề tài trùng lặp với bạn khác; quên chia sẻ Edit cho giảng viên; nộp link thay vì file text chứa link (bản cuối).

## 10. Việc cần làm ngay (7 ngày tới)

1. Điền tiêu đề cá nhân + domain vào registry `MSA36HN-project-registry` (chốt trong 2 tuần đầu).
2. Tạo Google Doc từ template MSE, thêm version log, share Edit cho giảng viên + nhóm; dán link vào cột Group Gdoc (nhóm trưởng).
3. Chạy lại baseline trong `DoAn` trên máy mình, lưu log/ảnh chụp làm bằng chứng (repo không có `.git` → sao lưu bản chạy).
4. Chạy 5–6 truy vấn Scholar ở 7.2, lưu ≥15 bài vào collection riêng trong Zotero Group library.
5. Họp nhóm 30 phút chốt dữ liệu đánh giá chung và thuật ngữ chung.
