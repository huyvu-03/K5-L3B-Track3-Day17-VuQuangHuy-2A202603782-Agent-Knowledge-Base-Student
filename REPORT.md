# Báo cáo Lab Day 17 — Agent Knowledge Base

> Sao chép tệp này thành `REPORT.md` ở gốc repo. Tối đa 4 trang. Mỗi nhận định nên dẫn về một con số hoặc một câu hỏi cụ thể (`q11`, `q14`…).

**Họ tên:** Vũ Quang Huy · **MSSV:** 2A202603782 · **Provider / model:** `LLM_PROVIDER=openai`, `MODEL_STRONG=gpt-4o-mini`, `MODEL_FAST=gpt-5-nano`

## 0. Đọc repo (mục 0.1)

1. **Vì sao benchmark công bằng giữa các hệ thống? Token của các thread song song được cộng vào đâu?**

   Sáu hệ thống trả lời cùng một bộ câu hỏi, dùng cùng mô hình tạo câu trả lời và được chấm bằng cùng mô hình. Điểm khác nhau là cách mỗi hệ thống tìm và cung cấp ngữ cảnh. Mỗi luồng theo dõi token riêng. Khi `llm.imap()` chạy song song, `_merge(parent, child)` cộng token của từng luồng vào bộ đếm của luồng gọi. Benchmark ghi nhận mức sử dụng trước khi gọi mô hình chấm, nên chi phí được báo cáo cho từng hệ thống không bao gồm chi phí chấm.

2. **Metadata của một trang trong `data/raw/`; `prev/next`, `links`, `symbols` dùng ở phần nào?**

   Các trường gồm `url`, `title`, `section`, `prev`, `next`, `links` và `symbols`. `prev` và `next` ghi lại trang trước và trang sau theo thứ tự điều hướng của tài liệu. Ở Phần 3, công cụ `follow_links` đọc `links` để tìm các trang được liên kết. Ở Phần 5, liên kết giữa các trang và các ký hiệu API trong `symbols` được dùng để xây dựng đồ thị tri thức.

3. **Các loại câu hỏi trong `questions.json`; loại nào bạn đoán flat RAG sẽ thua (ghi lại để đối chiếu ở mục 7)?**

   Sáu loại là `single_hop`, `multi_hop`, `cross_component`, `conflict`, `aggregation` và `unanswerable`. Một giả thuyết có thể kiểm tra là flat RAG sẽ gặp khó với nhóm `conflict`. Chẳng hạn, ở `q11` về xuất PDF, nhiều đoạn xếp hạng cao có thể lặp lại cùng một nhận định, khiến nguồn đưa ra thông tin trái ngược nằm ngoài nhóm kết quả đầu.

## 1. Khám phá corpus

| Section | Số trang |
|---|---|
| … | … |

Trang dài nhất / ngắn nhất: … · Số cặp gần trùng: … · Top symbol: …

Nhận xét (2–4 câu): đặc điểm nào làm chunk-level retrieval khó?

## 2. Chunking, BM25, flat RAG

| Câu hỏi | Gold page | `fixed` top-6 có gold? | `heading` top-6 có gold? |
|---|---|---|---|
| … | … | … | … |

Vì sao breadcrumb và tokenizer tách `camelCase` giúp BM25?

## 3. Agentic loop

| Câu | Số bước | Chuỗi hành động | Dừng vì |
|---|---|---|---|
| (dừng ngay bước 1) | | | |
| (phải `follow_links`) | | | |
| q24 hoặc q25 | | | |

Agentic tốn thêm bao nhiêu lời gọi LLM / token so với flat?

## 4. Compiled wiki

- Dòng `CONFLICT:` tìm được (trích nguyên văn) và kết quả kiểm tra trên trang gốc: …
- Chi phí index wiki (`out/index_costs.json`): … lời gọi, … token vào / … token ra.

## 5. Knowledge graph

| Loại node / quan hệ | Số lượng | Lớp |
|---|---|---|
| … | … | … |

- Tỉ lệ triple bị loại: sai ontology …%, sai evidence …%.
- 3 triple hữu ích nhất: …
- 1 triple sai lọt qua bộ lọc, và vì sao lọt: …

## 6. GraphRAG

- q11: trang nào lọt vào subgraph? So với top-6 của flat: …
- Bỏ hub cut-off thì sao (số node, chất lượng câu trả lời): …

## 7. Benchmark

Dán bảng chính từ `out/benchmark.md`:

| system | accuracy | gold-page recall | latency (s) | LLM calls | tokens in / out | cost / q (USD) | errors |
|---|---|---|---|---|---|---|---|

1. Hệ thống thắng ở từng loại câu, và vì sao (1–2 câu cụ thể làm dẫn chứng): …
2. Recall có giải thích được accuracy không? Trường hợp recall cao mà vẫn sai: …
3. Điểm hoà vốn của wiki / graph (cách tính và kết quả): …
4. Kiểm tra tay 5 câu: đồng ý với judge …/5. Thiên lệch có thể có khi judge cùng model với generator: …

Giới hạn của kết quả (cỡ mẫu, số lần chạy, giá token có thật hay placeholder): …

## 8. Khuyến nghị

> *"Với một bộ tài liệu SDK thật của công ty, tôi sẽ chọn … vì …"*

(3–5 câu, dựa trên số liệu ở mục 7.)
