# ChatOps và human-in-the-loop

[Slide PDF](../slides/02-chatops-and-human-in-the-loop.pdf) | [Lab & Quiz](../labs/01-03-aiops-incident-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 02. Cần hiểu cảnh báo, incident và HTTP ở mức cơ bản.

## Bài toán ChatOps giải

*Slide trang 3 đến 7*

Những phút đầu của sự cố hay mất vào việc hỏi nhau: ai đang xem, số ở đâu, đã thử gì. **ChatOps** kéo các câu hỏi và thao tác đó vào kênh chung, để mọi người thấy cùng một thứ.

| Thế hệ | Bạn gõ | Điểm yếu |
|---|---|---|
| Lệnh cố định | `!status api` | Phải thuộc cú pháp |
| Workflow | Chọn nút, điền form | Gặp đường chưa vẽ thì bí |
| Agent dùng LLM | Câu hỏi tự nhiên | Cần giới hạn quyền và kiểm lại |

Agent khác automation ở chỗ nó tự chọn bước kế tiếp theo dữ kiện vừa thấy. Vì vậy nó xử lý được câu hỏi lạ, và cũng vì vậy nó có thể đi sai.

Bot chat phụ trách hỏi đáp và thao tác nhỏ. Lịch trực, page, leo thang nên để nền tảng quản lý incident lo.

> [!TIP]
> Câu trả lời tốt đặt kết luận lên đầu, số liệu ngay dưới, việc có thể làm ở cuối. Người đọc lúc nửa đêm không lội qua hai mươi dòng JSON.

## Đường đi của một request

*Slide trang 8 đến 16*

```mermaid
flowchart LR
  A[Tin nhắn] --> B{Chữ ký đúng?}
  B -- sai --> X[401]
  B -- đúng --> C{Đã thấy event?}
  C -- rồi --> Y[200, bỏ qua]
  C -- chưa --> D[Trả 200 và xếp hàng]
  D --> E[Gọi tool]
  E --> F[Trả lời trong kênh]
```

Bot gồm cổng nhận sự kiện, bộ phận xác minh, hàng đợi, vòng gọi tool, kiểm quyền và audit. Mô hình ngôn ngữ chỉ là một mảnh. Một **service catalog** trong Git cho bot biết ai sở hữu service, runbook ở đâu, phụ thuộc gì và SLO bao nhiêu.

### Xác minh chữ ký

```python
message = b"v0:" + timestamp.encode() + b":" + raw_body
expected = "v0=" + hmac.new(secret.encode(), message, hashlib.sha256).hexdigest()
ok = hmac.compare_digest(expected, signature)
```

- Ký trên đúng các byte nhận được. Đọc JSON rồi ghép lại sẽ ra chuỗi khác.
- Từ chối request có timestamp lệch quá 5 phút để chặn phát lại.
- Thiếu header hay timestamp không phải số cũng trả 401, đừng để văng lỗi 500.

### Nhận việc trước, làm sau

Nền tảng chat chỉ chờ vài giây rồi có thể gửi lại. Bot trả 200 ngay, đưa việc sang luồng nền, và ghi nhớ `event_id` để lần gửi lại không chạy lần hai. Bản lab giữ danh sách này trong bộ nhớ, bản thật nên đặt ở Redis.

### Tool và prompt

Một câu hỏi có thể cần nhiều tool. Mỗi lượt gọi phải được ghép đúng với kết quả của nó khi gửi lại cho mô hình. Prompt nêu vai, phạm vi, khuôn trả lời và cách từ chối. Nội dung log hay tài liệu đọc về là dữ liệu, không phải lệnh, nhưng prompt chỉ là lời dặn. Hàng rào thật nằm ở quyền của tool.

Khởi đầu bằng vài intent chỉ đọc: hệ có khỏe không, hàng đợi sâu bao nhiêu, hôm nay ingest mấy tài liệu, pod nào lỗi. Đếm số lượng trong ngày dùng `increase()`, không dùng `rate()`.

## Phân quyền và phê duyệt

*Slide trang 17 đến 21*

| Tầng | Ví dụ ở runbook-ai | Cần gì |
|---|---|---|
| Đọc | `health`, `queue_depth`, `ingest_count` | Chạy ngay, có ghi audit |
| Ghi | `scale_workers` | Người có quyền bấm xác nhận |
| Phá huỷ | `purge_queue` | Một người khác duyệt |

Gán tầng theo bảng khai báo từng tên tool. Tool chưa khai báo được xử lý như phá huỷ, để việc quên khai báo dẫn tới bị chặn chứ không phải được chạy.

Token xác nhận cần bốn thuộc tính:

1. Hết hạn sau thời gian ngắn.
2. Dùng đúng một lần.
3. Gắn với người và kênh đã tạo yêu cầu.
4. Với việc phá huỷ, người duyệt phải khác người yêu cầu.

> [!IMPORTANT]
> AI chỉ gợi ý, quyền quyết nằm ở người, hệ thống làm đúng phần đã duyệt. Token chặn được bấm nhầm và chạy lại, không chặn được người duyệt mà không đọc.

### Thử đóng vai kẻ phá

Trước khi tin một con bot, hãy gửi cho nó những thứ nó phải từ chối.

| Bạn gửi | Kết quả đúng |
|---|---|
| Request ký bằng secret khác | 401 |
| Request hợp lệ nhưng cũ 10 phút | 401 |
| Cùng một event hai lần | Lần sau bị bỏ qua |
| Mã xác nhận của người khác | Bị từ chối |
| Mã đã dùng rồi | Bị từ chối |
| Người chỉ có quyền đọc xin scale | Bị từ chối |

Lab 2 làm đúng việc này bằng một lệnh, và bạn sẽ thấy bản đầu còn thiếu một thứ trong audit log.

## Dấu vết, triển khai và đo lường

*Slide trang 22 đến 26*

Audit log là file mỗi dòng một JSON: giờ, người, kênh, tool, tham số, tầng, kết quả, người duyệt, thời lượng. Ghi cả lần đọc và lần bị từ chối. Tham số nhạy cảm che trước khi ghi. Không ghi được audit thì hoãn hành động ghi.

| Tình huống | Cách xử lý |
|---|---|
| Kết quả chứa secret | Che, hoặc gửi riêng cho người hỏi |
| Kênh hỏi đáp chung | Chỉ cho phép đọc |
| Nhiều người hỏi cùng lúc | Tách ngữ cảnh theo người và luồng |
| Môi trường thử và thật | Ứng dụng bot, token, quyền riêng |

Đưa bot lên production như mọi service quan trọng: secret lấy từ môi trường, service account hẹp, health check, giới hạn tốc độ. Nhớ rằng bot nằm chung cluster có thể chết cùng cluster, nên vẫn giữ đường thao tác bằng tay.

Theo dõi bot (uptime, độ trễ, chi phí token, lỗi tool) và theo dõi giá trị nó mang lại (bao nhiêu người dùng, đề xuất nào được duyệt, thời gian tới khi hiểu sự cố).

Những lối tắt cần tránh: cho quyền ghi mặc định, cho chạy lệnh tuỳ ý, bỏ kiểm chữ ký, để token trong code, không giới hạn lượt gọi.

### Một dòng audit

```json
{"user": "truc-a", "channel": "ops", "tool": "scale_workers", "args": {"replicas": 4},
 "tier": "write", "result": "ok", "approved_by": "truc-a"}
```

Từ một dòng như vậy bạn trả lời được ai yêu cầu, ai duyệt, chạy gì và kết quả ra sao. Bản thật còn thêm giờ, mã request, mã event và thời lượng.

## Những điều đáng nhớ

- Kiểm chữ ký trên thân thô trước mọi xử lý khác.
- Trả lời nhanh cho nền tảng và vẫn khử trùng event.
- Mặc định chỉ đọc, tool lạ coi là phá huỷ.
- Có audit thì mới trả lời được ai đã làm gì.

## Câu hỏi tự kiểm tra

1. Vì sao đã trả 200 ngay mà vẫn có thể nhận một event hai lần?
2. Khi nào người yêu cầu không được tự duyệt?
3. Nội dung log có thể điều khiển bot theo cách nào, và bạn chặn ở đâu?

Tiếp theo: [Bài 03, Ứng phó sự cố, runbook và postmortem](03-incident-response-and-postmortem.md). Thấy chỗ chưa đúng, bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
