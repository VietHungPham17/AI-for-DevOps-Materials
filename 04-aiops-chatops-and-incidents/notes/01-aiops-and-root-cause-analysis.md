# AIOps và phân tích nguyên nhân gốc

[Slide PDF](../slides/01-aiops-and-root-cause-analysis.pdf) | [Lab & Quiz](../labs/01-03-aiops-incident-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 01. Bạn nên từng xem dashboard và biết runbook-ai gồm api, worker, Redis, PostgreSQL.

## Từ chỗ nhìn thấy tới chỗ hiểu

*Slide trang 3 đến 8*

Thêm biểu đồ không tự làm sự cố ngắn lại. Ba lớp công việc trả lời ba câu khác nhau.

| Lớp | Câu hỏi của bạn | Kết quả |
|---|---|---|
| Monitoring | Cái đã biết trước có đang hỏng không? | Cảnh báo theo luật |
| Observability | Vì sao hệ đang cư xử lạ? | Dữ liệu đủ chi tiết để hỏi tiếp |
| AIOps | Trong đống tín hiệu này nên nhìn đâu trước? | Gom nhóm, điểm lạ, giả thuyết |

Ngưỡng cố định có một điểm mù: nó không biết giờ nào trong ngày. Job nạp tài liệu lúc 2 giờ sáng làm hàng đợi vọt lên, người trực bị gọi dậy vô ích, và sau vài lần họ tắt tiếng cả kênh.

### SLO và ngân sách lỗi

- **SLI** là con số đo trải nghiệm, ví dụ phần trăm câu hỏi được trả lời thành công.
- **SLO** là mức bạn muốn SLI đạt. **SLA** là lời hứa với khách, đi kèm chế tài.
- **Error budget** bằng 100% trừ SLO. Với 99,9% trong 30 ngày, ngân sách tương đương khoảng 43 phút ngừng hẳn.
- **Burn rate** cho biết ngân sách đang bị tiêu nhanh gấp mấy lần tốc độ "vừa đủ hết kỳ".

Thời gian từ lúc hỏng tới lúc xong gồm phát hiện, điều tra và sửa. Điều tra thường chiếm phần lớn: mở nhiều tab, so giờ, hỏi nhau xem ai vừa đổi gì.

> [!NOTE]
> AIOps không thay luật cảnh báo. Cách chia việc hợp lý là thống kê lo phát hiện, agent lo điều tra, người lo quyết định.

## Tín hiệu và metric của runbook-ai

*Slide trang 9 đến 12*

| Tín hiệu | Dùng khi muốn biết |
|---|---|
| Metrics | Có gì lệch, lệch từ phút nào |
| Logs | Thông báo lỗi cụ thể quanh phút đó |
| Traces | Một request chậm ở chặng nào |
| Profiles | Hàm nào đang ngốn CPU hay RAM |
| Events | Deploy, scale, đổi cấu hình vừa diễn ra |

Ba khung gợi ý nên đo gì: **RED** cho dịch vụ, **USE** cho tài nguyên, **bốn tín hiệu vàng** cho cái nhìn chung.

Bộ metric tối thiểu của runbook-ai gồm số request, thời gian trả lời câu hỏi, thời gian gọi mô hình, thời gian gọi embedding, độ sâu hàng đợi, số lỗi ingest và số token đã dùng. Counter đọc bằng `rate()` hoặc `increase()`, gauge đọc trực tiếp, histogram dùng để tính p95.

Trên Kubernetes dùng Prometheus Operator, mỗi service cần một `ServiceMonitor` có nhãn mà Prometheus chịu chọn. Trang Targets chưa báo UP thì biểu đồ trống không nói lên điều gì.

## Phát hiện bất thường

*Slide trang 13 đến 18*

Đi từ đơn giản lên: thống kê (z-score, IQR, MAD), rồi mô hình dự báo chuỗi thời gian, rồi phương pháp dựa trên cây hoặc học sâu. Chỉ nâng bậc khi số đo cho thấy bậc hiện tại bỏ lỡ hoặc báo giả quá nhiều.

Một dải bất thường cần **đường nền**, **độ rộng** và **biên tối thiểu**. Đoạn PromQL dưới đây lấy nền một ngày và lùi một giờ:

```promql
avg_over_time(runbook:embedding_p95:5m[1d] offset 1h)
  + clamp_min(3 * stddev_over_time(runbook:embedding_p95:5m[1d] offset 1h), 0.2)
```

`offset 1h` giữ cho đường nền không nuốt luôn đoạn đang hỏng. Nếu cửa sổ nền trượt sát hiện tại, sau ít phút giá trị xấu trở thành "bình thường" và cảnh báo tự tắt trong khi lỗi còn nguyên. Lab 1 cho bạn thấy z-score trượt 60 phút chỉ giữ cảnh báo độ trễ được 2 phút.

### Cảnh báo theo burn rate

Thay vì ngưỡng tỉ lệ lỗi cố định, hãy gọi người khi ngân sách cháy nhanh. Một bộ mức hay dùng để khởi đầu:

| Burn rate | Cửa sổ dài và ngắn | Hành động |
|---|---|---|
| 14,4 | 1 giờ và 5 phút | Page |
| 6 | 6 giờ và 30 phút | Page |
| 1 | 3 ngày và 6 giờ | Tạo ticket |

Cửa sổ dài giúp bỏ qua đỉnh chớp nhoáng, cửa sổ ngắn giúp cảnh báo tắt sớm khi lỗi đã hết. Khi viết PromQL, cộng tử và mẫu bằng `sum()` trước rồi mới chia.

Một cảnh báo đáng gửi phải có việc để làm và mô tả điều người dùng cảm nhận. Job định kỳ đã biết thì ghi vào danh sách ngoại lệ có khung giờ, đỉnh một hai điểm thì thêm `for:`.

## Gom cảnh báo rồi điều tra

*Slide trang 19 đến 26*

Dịch vụ embedding chậm kéo theo hàng đợi ùn. Đó là hai cảnh báo nhưng một câu chuyện, nên chỉ cần một incident. Gom theo thời gian là cách rẻ nhất, gom theo quan hệ phụ thuộc chính xác hơn. Vài file YAML ghi service nào gọi service nào đã là một đồ thị tri thức đủ dùng lúc đầu.

```mermaid
flowchart LR
  A[Cảnh báo] --> B[Gom thành incident]
  B --> C[Đặt giả thuyết]
  C --> D[Thu bằng chứng]
  D --> E{Có gì bác bỏ?}
  E -- có --> C
  E -- không --> F[Đề xuất cho người]
```

Prompt điều tra nên đòi tên metric, giá trị, thời điểm cho từng ý, kèm điều có thể bác bỏ nó. Đầu ra theo JSON cố định thì script đối chiếu được từng con số với dữ liệu thật.

| Cạm bẫy | Cách chặn |
|---|---|
| Hai việc trùng giờ bị coi là nhân quả | Đòi cơ chế nối hai đầu và thứ tự thời gian |
| Số liệu không có thật | So từng bằng chứng với nguồn |
| Bám mãi giả thuyết đầu | Bắt nêu ít nhất một giả thuyết khác |
| Lặp truy vấn | Trần số lượt và ngân sách token |

Muốn biết hệ AIOps tốt tới đâu, hãy tự gây lỗi ở môi trường thử: dừng worker, làm embedding chậm, chạy job lớn đúng lịch. Ghi lại thời gian phát hiện, số incident và số lần báo giả.

### Một bản điều tra đọc thế nào

Với sự cố mẫu chiều 09/12, bản điều tra đạt yêu cầu trông như sau.

| Phần | Nội dung |
|---|---|
| Giả thuyết | Embedding chậm khiến worker tụt lại |
| Ủng hộ | p95 embedding lên 3 giây, tốc độ xử lý giảm |
| Sẽ bác bỏ nếu | Hàng đợi đã dài ra trước khi độ trễ tăng |
| Đã loại | Upload dồn dập, vì tốc độ tải lên vẫn như ngày thường |
| Chưa biết | Vì sao dịch vụ embedding chậm |

Dòng "chưa biết" quan trọng không kém dòng giả thuyết. Nó chỉ ra việc tiếp theo là mở log của dịch vụ embedding, thay vì vội khởi động lại worker.

## Mô hình cũng cần vận hành

*Slide trang 27 đến 28*

Ứng dụng được build từ code. Mô hình còn phụ thuộc dữ liệu và tham số, nên cổng nhận có thêm ngưỡng chất lượng. **Data drift** là đầu vào đổi khác, **concept drift** là ý nghĩa của "đúng" đổi khác. Drift là lý do để người phụ trách xem lại, không phải nút tự huấn luyện lại.

> [!WARNING]
> Trước khi rollback mô hình embedding, kiểm số chiều vector. Khác số chiều thì dữ liệu đã lưu trong pgvector không dùng lại được.

## Những điều đáng nhớ

- Page theo triệu chứng người dùng thấy và theo tốc độ cháy ngân sách lỗi.
- Đường nền phải tránh học đoạn đang hỏng.
- Gom cảnh báo trước khi điều tra.
- Kết luận của mô hình chỉ có giá trị khi kiểm được bằng số.

## Câu hỏi tự kiểm tra

1. Vì sao nâng ngưỡng cố định không giải quyết được job chạy đêm?
2. Burn rate 14,4 kéo dài một giờ tiêu bao nhiêu phần ngân sách 30 ngày?
3. Dữ liệu nào sẽ bác bỏ giả thuyết "embedding chậm làm hàng đợi ùn"?

Tiếp theo: [Bài 02, ChatOps và human-in-the-loop](02-chatops-and-human-in-the-loop.md). Thấy chỗ chưa đúng, bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
