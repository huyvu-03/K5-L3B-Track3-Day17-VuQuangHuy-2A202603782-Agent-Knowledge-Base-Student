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

| Mục tài liệu | Số trang |
|---|---|
| `about` | 5 |
| `basics` | 8 |
| `best-practices` | 7 |
| `examples` | 13 |
| `features` | 12 |
| `graph-nexus` | 3 |
| `installing` | 10 |
| `integrations` | 6 |
| `site` | 1 |
| `timeline-js` | 24 |
| `timeline-react` | 21 |
| **Tổng** | **110** |

- **Độ dài phần nội dung Markdown.** Trang ngắn nhất là `examples-teammessages` (105 ký tự). Trang dài nhất là `graph-nexus-timeline-js-api` (41.246 ký tự).
- **Ký hiệu API theo số trang.** `Chart.load` (12), `Chart.layout` (10), `Chart.foreground` (8), `Chart.expand` (6) và `Chart.merge` (6).
- **Trang gần trùng.** Có 15 cặp đạt ngưỡng tương đồng Jaccard từ 0,65 trở lên, tính trên tập các cụm ba từ liên tiếp. Cặp có độ tương đồng cao nhất là `graph-nexus-timeline-js-handling-time` và `graph-nexus-timeline-react-handling-time` (0,99).

**Nhận xét.** Hai trang *Handling Time* của Timeline JS và Timeline React có độ tương đồng Jaccard 0,99. Với câu hỏi chỉ nhắm đến một framework, các đoạn gần trùng từ cả hai trang có thể cùng xếp hạng cao và chiếm chỗ của những đoạn cung cấp thông tin bổ sung. Đây là giả thuyết cần kiểm tra bằng kết quả truy hồi ở Phần 2.

## 2. Chunking, BM25, flat RAG

So sánh bằng BM25 với 6 đoạn xếp hạng cao nhất. Mỗi ô ghi số trang chuẩn tìm được trên tổng số trang chuẩn của câu hỏi. Hai câu không có trang chuẩn (`q24`, `q25`) được loại khỏi phép đo. Khi đối chiếu trên Windows, chỉ dùng tên tệp trong mã trang.

| Câu hỏi | Trang chuẩn | `fixed` top 6 | `heading` top 6 |
|---|---|---|---|
| `q01` | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q02` | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q03` | `graph-nexus-basics-layout-basics` | Có (1/1) | Có (1/1) |
| `q04` | `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | Có (2/2) | Có (2/2) |
| `q05` | `graph-nexus-features-self-links` | Có (1/1) | Có (1/1) |
| `q06` | `graph-nexus-features-self-links`, `graph-nexus-features-graph-centrality` | Có (2/2) | Có (2/2) |
| `q07` | `graph-nexus-features-graph-centrality` | Có (1/1) | Có (1/1) |
| `q08` | `graph-nexus-basics-map-mode` | Có (1/1) | Có (1/1) |
| `q09` | `graph-nexus-basics-map-mode`, `graph-nexus-basics-combos` | Có (1/2) | Có (1/2) |
| `q10` | `graph-nexus-features-3d-view`, `graph-nexus-basics-map-mode` | Có (1/2) | Có (1/2) |
| `q11` | `graph-nexus-features-pdf-export`, `graph-nexus-about-security`, `graph-nexus-integrations-third-party-libraries` | Có (2/3) | Có (3/3) |
| `q12` | `graph-nexus-features-pdf-export` | Có (1/1) | Có (1/1) |
| `q13` | `graph-nexus-timeline-js-migration` | Có (1/1) | Có (1/1) |
| `q14` | `graph-nexus-timeline-react-migration`, `graph-nexus-timeline-js-migration` | Có (2/2) | Có (2/2) |
| `q15` | `graph-nexus-features-3d-view` | Có (1/1) | Có (1/1) |
| `q16` | `graph-nexus-features-aggregate-links` | Có (1/1) | Có (1/1) |
| `q17` | `graph-nexus-features-aggregate-links`, `graph-nexus-about-alpha-beta-features` | Có (2/2) | Có (2/2) |
| `q18` | `graph-nexus-about-deprecation-process`, `graph-nexus-installing-upgrading` | Có (1/2) | Có (1/2) |
| `q19` | `graph-nexus-installing-upgrading` | Có (1/1) | Có (1/1) |
| `q20` | `graph-nexus-installing-upgrading` | Có (1/1) | Có (1/1) |
| `q21` | `graph-nexus-integrations-webgl` | Có (1/1) | Có (1/1) |
| `q22` | `graph-nexus-features-aggregate-links` | Có (1/1) | Có (1/1) |
| `q23` | `graph-nexus-about-performance`, `graph-nexus-basics-combos`, `graph-nexus-basics-layout-basics` | Có (3/3) | Có (3/3) |
| **Số câu tìm được ít nhất một trang chuẩn** | | **23/23** | **23/23** |

Ở `q11`, `heading` tìm đủ 3 trang chuẩn, còn `fixed` tìm được 2 trang. Trang `graph-nexus-features-pdf-export` đứng thứ 6 với `heading` và nằm ngoài top 6 với `fixed`.

**Nhận xét.** Hai cách chia đoạn đều tìm được ít nhất một trang chuẩn ở 23/23 câu. Tuy nhiên, ở `q11`, cách chia theo tiêu đề tìm đủ 3 trang chuẩn, còn cách chia theo độ dài cố định tìm được 2 trang. Kết quả này cho thấy chỉ đếm số câu có ít nhất một trang chuẩn có thể bỏ qua khác biệt về mức độ bao phủ nguồn.

Breadcrumb đưa tiêu đề trang và đề mục vào mỗi đoạn, giúp BM25 khớp các từ khóa chủ đề ngay cả khi phần nội dung không lặp lại chúng. Tokenizer giữ dạng tên API viết liền và tách thêm các thành phần, chẳng hạn `webGLSupport` thành `web`, `gl` và `support`. Nhờ đó, BM25 có thể khớp cả tên API lẫn các từ người dùng gõ riêng. Thử nghiệm dùng cùng tokenizer cho cả hai cách chia đoạn nên chưa đo riêng tác động của tokenizer hoặc breadcrumb.

## 3. Agentic loop

| Câu | Lần chạy | Số bước | Chuỗi hành động | Lý do dừng | Lượt gọi LLM (agentic / flat) |
|---|---|---:|---|---|---:|
| `q01` | API | 1 | `answer` | Mô hình đánh giá ngữ cảnh đã đủ ngay ở bước đầu. | 2 / 1 |
| `q10` | Mô hình giả lập (stub) | 3 | `follow_links` → `open_page` → `answer` | Stub trả về quyết định đã đủ ngữ cảnh sau khi mở trang. | 4 / 1 |
| `q24` | API | 3 | `search` → `search` → `search` | Lần tìm cuối lặp lại truy vấn và không thêm bằng chứng. | 4 / 1 |

Ở `q24`, agentic trả lời “The documentation does not cover this.” So với flat, agentic gọi thêm 1 lượt ở `q01` và 3 lượt ở `q24`. Trace `q10` minh họa nhánh `follow_links` khi quyết định của mô hình được giả lập. Trong các lần chạy API đã lưu, mô hình chưa chọn nhánh này. Các trace ghi số lượt gọi LLM, nên phép so sánh ở đây dựa trên số lượt gọi.

## 4. Compiled wiki

- Dòng trích nguyên văn từ `data/wiki/export.md`:

  > CONFLICT: PDF export is built into Nexus with no extra dependencies [graph-nexus-features-pdf-export] vs Using PDF export requires importing PDFKit and optionally SVG-to-PDFKit as third-party plugins [graph-nexus-about-security].

- **Đối chiếu nguồn.** Mục *Dependencies* của trang *PDF Export* nói trình ghi PDF được tích hợp sẵn. Trang *Security* nói tính năng xuất PDF cần PDFKit và có thể dùng thêm SVG-to-PDFKit. Trang *Platforms and Dependencies* cũng nêu rằng tính năng xuất PDF dùng PDFKit. Đây là mâu thuẫn về cùng một tính năng. Dòng cảnh báo riêng về thư viện lõi và plugin tùy chọn nói về hai phạm vi khác nhau.
- **Chi phí lập chỉ mục.** Lần dựng đầy đủ xử lý 110 trang, đánh dấu 16 trang gần trùng và tạo 22 bài wiki. Theo `out/index_costs.json`, quy trình ghi nhận 166 lượt gọi mô hình, gồm 34 lượt thử lại khi ghi chú trả về rỗng, với 247.441 token đầu vào, 488.967 token đầu ra và chi phí ước tính 0,2168 USD theo đơn giá đã cấu hình. Số liệu gồm các lượt được đọc lại từ bộ nhớ đệm.

## 5. Knowledge graph

Đồ thị từ 110 trang có **1.229 nút** và **4.506 cạnh có hướng**.

| Lớp | Nút tạo mới theo loại | Cạnh theo quan hệ |
|---|---|---|
| Từ metadata | 441 nút gồm `Page` 110, `Section` 11, `Symbol` 266, `Object` 54 | 1.242 cạnh gồm `IN_SECTION` 110, `NEXT` 95, `LINKS_TO` 347, `MENTIONS` 434, `MEMBER_OF` 256 |
| Trích xuất bằng LLM | 788 nút gồm `Feature` 142, `Method` 92, `Option` 153, `Event` 33, `Library` 69, `Mode` 17, `Component` 80, `Value` 202 | 983 cạnh gồm `REQUIRES` 164, `CONFIGURED_BY` 369, `DEFAULT_IS` 159, `ALTERNATIVE_TO` 64, `REPLACED_BY` 26, `INCOMPATIBLE_WITH` 47, `IGNORES` 29, `PART_OF` 125 |
| Suy ra từ đồ thị | 0 nút mới | 2.281 cạnh gồm `MENTIONED_IN` 1.341 và `RELATED` 940 |

- **Kiểm tra bộ ba.** Trong 1.009 ứng viên, bộ lọc giữ 983 và loại 26. Có 11 ứng viên dùng quan hệ không hợp lệ (1,09%) và 15 ứng viên có trích dẫn không đạt yêu cầu (1,49%).
- **Ba bộ ba hữu ích.** `map mode —REQUIRES→ Leaflet` và `PDF export —REQUIRES→ PDFKit` đều có căn cứ trong trang *Security*. Bộ ba thứ hai lưu lại tuyên bố của nguồn để đối chiếu với trang *PDF Export* ở mục 4. `view3d —INCOMPATIBLE_WITH→ map mode` có căn cứ trong trang *3D View*, nơi ghi rằng `view3d` bị bỏ qua khi hiển thị bản đồ.
- **Bộ ba sai lọt qua.** `chart.foreground —REQUIRES→ chart.setProperties` trích một dòng liệt kê các hàm chính của ví dụ *Advanced Node Styles*. Dòng này có thật và `REQUIRES` là quan hệ hợp lệ, nên bộ ba qua bộ lọc. Nội dung trích dẫn chỉ cho thấy hai hàm cùng xuất hiện trong ví dụ và không chứng minh quan hệ phụ thuộc.
- **Chi phí lập chỉ mục.** 110 lượt gọi LLM, 138.431 token đầu vào, 59.084 token đầu ra và chi phí ước tính 0,0562 USD theo đơn giá đã cấu hình.

## 6. GraphRAG

Với `q11` về phụ thuộc khi xuất PDF, GraphRAG dùng hai bước mở rộng. Ba trang chuẩn (*PDF Export*, *Security* và *Platforms and Dependencies*) đều nằm trong đồ thị con và được dẫn trong ngữ cảnh ở cả hai cấu hình. Danh sách đầy đủ được lưu trong `out/part6_q11.json`.

| Cấu hình GraphRAG | Nút | Cạnh | Trang trong đồ thị con | Trang chuẩn trong ngữ cảnh | Token ngữ cảnh (ước tính) |
|---|---:|---:|---:|---:|---:|
| Ngưỡng bậc 40 | 280 | 666 | 63 | 3/3 | 2.315 |
| Bỏ ngưỡng | 615 | 1.770 | 100 | 3/3 | 2.315 |

- **So với flat.** Sáu đoạn đầu của flat lần lượt thuộc *Platforms and Dependencies*, *Security*, *Architecture*, `graph-nexus`, *Chart Export* và *PDF Export*. Flat cũng tìm được 3/3 trang chuẩn, nhưng đoạn lấy từ *PDF Export* nằm ở mục *Introduction* và thiếu tuyên bố về phụ thuộc trong mục *Dependencies*. Ngữ cảnh GraphRAG dẫn trang này nhưng cũng thiếu tuyên bố đó.
- **Ảnh hưởng của ngưỡng.** Bỏ ngưỡng làm đồ thị con tăng thêm 335 nút và 1.104 cạnh. Bước xếp hạng vẫn chọn đúng cùng một ngữ cảnh, nên câu trả lời giống hệt. Cả flat, GraphRAG và hybrid đều kết luận cần PDFKit mà bỏ sót mâu thuẫn giữa các nguồn. Ở câu này, tìm thấy đúng trang vẫn có thể bỏ sót đoạn chứa bằng chứng cần thiết.

## 7. Benchmark

Kết quả từ `out/benchmark.md` cho 6 hệ thống trên cùng 25 câu. Điểm trung bình dùng thang 0, 0,5 và 1.

| Hệ thống | Điểm TB | Recall trang chuẩn | Độ trễ (giây) | Lượt gọi LLM | Token vào / ra | USD / câu | Lỗi |
|---|---:|---:|---:|---:|---:|---:|---:|
| `closed_book` | 28% | 0% | 2,50 | 1,0 | 52 / 76 | 0,0001 | 0 |
| `flat` | 96% | 93% | 1,81 | 1,0 | 1.005 / 64 | 0,0002 | 0 |
| `agentic` | 94% | 92% | 10,64 | 2,2 | 1.760 / 1.398 | 0,0007 | 0 |
| `wiki` | 92% | 89% | 1,37 | 1,0 | 961 / 28 | 0,0002 | 0 |
| `graph` | 86% | 93% | 2,13 | 1,0 | 2.517 / 65 | 0,0004 | 0 |
| `hybrid` | 84% | 98% | 1,79 | 1,0 | 2.572 / 61 | 0,0004 | 0 |

1. **Theo loại câu.** Theo điểm của mô hình chấm, `flat` dẫn đầu ở `single_hop` (96%) và đồng hạng với `agentic` ở `multi_hop` (100%). `flat`, `agentic` và `wiki` đồng hạng ở `aggregation` (100%). Cả năm hệ thống có truy hồi đạt 100% ở `cross_component` và `unanswerable`. `wiki` dẫn đầu ở `conflict`: ở `q11`, wiki nêu được hai tuyên bố trái ngược, trong khi flat chỉ nêu phía yêu cầu PDFKit. Điểm 100% của wiki ở `aggregation` cần được xem lại vì wiki từ chối trả lời `q07` nhưng vẫn được chấm 1.
2. **Recall và điểm trả lời.** `hybrid` có recall cao nhất (98%) và điểm trung bình 84%. Ở `q11`, `flat` và `graph` đều tìm đủ 3 trang chuẩn nhưng chỉ được 0,5. Phép đo ở mục 6 cho thấy cả hai bỏ sót đoạn nói trình ghi PDF được tích hợp sẵn.
3. **Điểm hòa vốn so với flat.** Chia chi phí lập chỉ mục cho phần phí tiết kiệm trung bình mỗi câu, dùng số liệu trước khi làm tròn theo bảng. Wiki tiết kiệm 0,0000272 USD/câu (0,0001888 − 0,0001616), nên cần khoảng **7.971 câu** để bù 0,2168 USD. Graph tốn khoảng 0,0004184 USD/câu, cao hơn flat, nên không có điểm hòa vốn theo các mức phí đo được.
4. **Đối chiếu thủ công năm câu.** Bản kiểm tra để duyệt đồng ý với mô hình chấm ở **4/5** trường hợp. `flat/q01` nêu đúng API (1), `graph/q11` chỉ nêu một phía (0,5), `hybrid/q23` nêu đúng cơ chế và bố cục Lens (1), và `agentic/q24` từ chối đúng (1). Với `wiki/q14`, mô hình chấm cho 1 dù câu trả lời từ chối và tài liệu có đáp án. Điểm đối chiếu là 0. Dùng cùng mô hình để sinh và chấm có thể ưu ái cách diễn đạt quen thuộc hoặc câu trả lời dài. Năm mẫu chưa đủ để đo các thiên lệch này.
5. **Khoảng tin cậy bootstrap 95%.** Lấy mẫu có hoàn lại 25 câu theo cặp 1.000 lần, với seed 42. Chênh lệch `wiki − flat` là −4 điểm phần trăm (khoảng [−12, +4]), nên dữ liệu chưa phân biệt rõ hai hệ thống. Chênh lệch `graph − flat` là −10 điểm phần trăm (khoảng [−20, −4]) theo điểm của lần chạy này.

**Giới hạn.** Chỉ có 25 câu và một lần chạy cho mỗi cặp hệ thống–câu hỏi. Nhóm `conflict` chỉ có một câu. Điểm phụ thuộc vào `gpt-4o-mini` và có lỗi chấm như `q14`. Chi phí là ước tính theo đơn giá đã cấu hình, lần lượt 0,15 / 0,60 USD cho mô hình mạnh và 0,05 / 0,40 USD cho mô hình nhanh trên một triệu token vào / ra. Phí chấm không nằm trong phí trả lời mỗi câu.

## 8. Khuyến nghị

Với bộ tài liệu SDK tương tự, tôi sẽ triển khai flat RAG trước vì đạt 96% điểm trung bình, dùng một lượt gọi mỗi câu và không cần bước lập chỉ mục bằng LLM. Tôi sẽ thử thêm wiki cho các chủ đề có tài liệu dễ mâu thuẫn, vì wiki xử lý được `q11` trong khi flat chọn một phía. Trước khi quyết định mở rộng, tôi sẽ bổ sung câu hỏi về mâu thuẫn và đối chiếu thêm điểm chấm với người đọc. Trong lần chạy này, độ bao phủ trang cao hơn của hybrid chưa chuyển thành điểm trả lời cao hơn.
