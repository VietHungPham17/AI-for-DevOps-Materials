# MLOps cho DevOps

[Slide PDF](../slides/02-mlops-for-devops.pdf) | [Lab & Quiz](../labs/01-02-llm-mlops-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 02. Bạn nên biết CI/CD cơ bản và đã đọc Bài 01.

## Model không phải một image khác

*Slide trang 3 đến 7*

| | Ứng dụng | Hệ dùng mô hình |
|---|---|---|
| Đầu vào | Code, dependency | Code, dữ liệu, tham số, tiền xử lý, prompt |
| Đầu ra | Lặp lại được | LLM có sampling nên có thể khác |
| Cổng nhận | Test đạt | Điểm so với ngưỡng và bản đang chạy |
| Theo dõi | Lỗi, độ trễ | Thêm chất lượng, drift, chỉ số công việc |
| Rollback | Image cũ | Bản cũ còn hợp với dữ liệu và index |

Một hệ có thể trả mã 200 đều đặn mà câu trả lời ngày càng vô dụng. Vì vậy chất lượng phải được đo như tín hiệu vận hành.

```mermaid
flowchart LR
  D[Dữ liệu] --> T[Chọn hoặc train model] --> E[Đánh giá] --> R[Registry] --> A[Duyệt]
  A --> S[Shadow] --> C[Canary] --> P[Production] --> M[Theo dõi drift]
  M -.quyết định.-> D
```

Ứng dụng chỉ gọi LLM có sẵn thường không train gì: việc "huấn luyện" đổi thành chọn model, sửa prompt, sửa dữ liệu.

Đội data và ML chủ trì chọn dữ liệu và model. DevOps chủ trì phát hành, rollback, cảnh báo. Gọi đội ML khi drift báo mà không rõ lý do, chất lượng giảm, đầu vào có dạng mới, hay chi phí và độ trễ tăng sau khi đổi model.

## Phiên bản và đóng gói

*Slide trang 8 đến 13*

**Experiment tracking:** mỗi lần thử ghi commit, phiên bản dữ liệu, tham số, điểm và nơi để artifact. Bộ đánh giá cũng phải có phiên bản.

**Registry:** phiên bản bất biến, alias (ví dụ `production`, `previous`) là con trỏ. MLflow đã đánh dấu stage (Staging, Production, Archived) là deprecated từ bản 2.9, khuyên dùng alias và tag.

**Hợp đồng và định dạng:** ghi schema vào ra, số chiều embedding, tiền xử lý, checksum trọng số.

> [!WARNING]
> File pickle có thể chạy mã khi nạp. Chỉ nạp nguồn tin cậy, ưu tiên định dạng chỉ chứa dữ liệu như safetensors hoặc ONNX.

**Với app LLM, cả bộ lên phiên bản cùng nhau:** id model trả lời, model embedding và số chiều, prompt template, tham số cắt đoạn và truy xuất, index.

```json
{
  "name": "r3",
  "embedder": {"id": "hash-bigram", "dim": 384},
  "chunk": {"size": 80, "overlap": 10},
  "retrieval": {"top_k": 1, "min_score": 0.12},
  "prompt": "prompts/answer-v1.txt",
  "generator": "extractive-fake"
}
```

Ghi bản phát hành và `request_id` vào log để từ một câu trả lời sai lần ngược được tới prompt, model và index đã tạo ra nó.

## Đánh giá và phát hành

*Slide trang 14 đến 19*

**Golden set** là bộ câu hỏi có đáp án kiểm được: đoạn đúng có trong top-k không (hit@k), có trích đúng nguồn không, câu ngoài phạm vi có bị từ chối không. Lấy câu từ sự cố thật.

| Nhóm metric | Ví dụ |
|---|---|
| Độ tin cậy | Availability, độ trễ, tỉ lệ lỗi |
| Chất lượng model | hit@k, từ chối đúng, precision, recall, F1 |
| Chất lượng dữ liệu | Tỉ lệ rỗng, sai schema, tệp không đọc được |
| Chi phí | Token, giờ GPU, lưu trữ |
| Chỉ số công việc | Thời gian tìm ra runbook |

Cổng nhận gồm sàn tuyệt đối và độ lệch cho phép so với bản đang chạy. Chỉ so tương đối thì chất lượng trượt dần qua nhiều lần phát hành. Ví dụ từ Lab 2 (mô hình giả):

| Chiều | r1 đang chạy | r2 prompt gọn | r3 |
|---|---|---|---|
| hit@k | 1.0 | 1.0 | 1.0 |
| Từ chối đúng | 1.0 | 0.5 | 1.0 |
| Trích nguồn | 1.0 | 0.0 | 1.0 |
| Số từ vào prompt | 102 | 102 | 46 |

**Shadow** cho bản mới chạy song song và chỉ ghi log. **Canary** cho một phần nhỏ người dùng nhận bản mới. Canary của model cần đủ số câu hỏi mới thấy khác biệt. Giữ model và index cũ đủ lâu để quay lại.

## Drift và rollback

*Slide trang 20 đến 26*

- **Data drift:** đầu vào đổi, ví dụ lúc trực hỏi về thành phần mới mà kho chưa có tài liệu.
- **Concept drift:** đáp án đúng cho cùng câu hỏi đổi, ví dụ đội đổi quy trình.

| Tín hiệu | Gợi ý |
|---|---|
| Độ dài, ngôn ngữ, định dạng | Cách dùng đã đổi |
| Tỉ lệ từ lạ | Chủ đề mới |
| Điểm tương đồng top-1 | Truy xuất kém đi |
| Tỉ lệ từ chối | Thiếu tài liệu hoặc sai ngôn ngữ |
| Phản hồi người dùng | Sai dù điểm cao |

PSI đo độ lệch giữa hai phân bố:

```text
PSI = tổng theo từng khoảng của (tỉ lệ mới - tỉ lệ gốc) * ln(tỉ lệ mới / tỉ lệ gốc)
```

Mốc 0,1 và 0,25 là quy ước hay dùng, không phải chuẩn. Mẫu nhỏ thì số nhảy mạnh.

> [!IMPORTANT]
> Drift là tín hiệu điều tra. Người phụ trách xem mẫu rồi mới chọn: sửa pipeline, re-index, rollback, đánh giá model khác, hay tiếp tục theo dõi. Tự train lại có thể học luôn dữ liệu hỏng hoặc bị đầu độc.

**Rollback:** chọn bản ổn định, kiểm prompt và schema, kiểm index có hợp với model cũ, dựng lại nếu không, chuyển dần lưu lượng, theo dõi, ghi postmortem. Không kịp thì chạy chế độ suy giảm: trả trích đoạn theo từ khoá.

**Anti-pattern:** phát hành không qua cổng, không version dữ liệu và prompt, chỉ nhìn một metric, không đo chỉ số công việc, thử model trực tiếp trên production.

> [!TIP]
> Bắt đầu nhỏ được. Bốn việc sau đã che phần lớn rủi ro:
>
> 1. Đưa prompt và tham số truy xuất vào Git.
> 2. Viết vài chục câu hỏi chuẩn từ sự cố thật.
> 3. Cho pipeline chạy bộ câu đó và chặn khi trượt.
> 4. Tập rollback một lần, kể cả dựng lại index.

Với mỗi việc, ghi rõ ai chủ trì và xem lại khi nào. Không có chủ thì golden set sẽ cũ dần cùng tài liệu.

## Những điều đáng nhớ

*Slide trang 27*

- Version cả bộ: model, prompt, embedding, cắt đoạn, index.
- Cổng nhiều chiều, so với bản đang chạy và sàn tuyệt đối.
- Số đo drift chỉ chỗ để xem, không tự chọn cách sửa.
- Rollback phải kiểm index và được tập trước.

## Câu hỏi tự kiểm tra

1. Bản mới có hit@k bằng bản cũ nhưng vẫn bị chặn. Có thể vì chiều nào?
2. Alias đã về bản cũ mà truy vấn báo lệch số chiều, bạn làm gì?
3. Nêu một lỗi mà điểm tương đồng và PSI đều không phát hiện được.

Tiếp theo: [Lab & Quiz Bài 01-02](../labs/01-02-llm-mlops-lab-quiz.md). Thấy chỗ chưa đúng, bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
