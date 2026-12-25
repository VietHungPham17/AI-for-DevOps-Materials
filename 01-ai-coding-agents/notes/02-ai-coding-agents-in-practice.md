# AI Coding Agent trong thực chiến

[Slide PDF](../slides/02-ai-coding-agents-in-practice.pdf) | [Lab & Quiz](../labs/01-02-ai-coding-agents-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 02. Nên đọc [Bài 01](01-ai-native-devops-and-context.md) trước.

## Quy trình năm bước

*Slide trang 3 đến 9*

```mermaid
flowchart LR
  A[Khảo sát] --> B[Kế hoạch] --> G1{Bạn duyệt}
  G1 --> C[Thực thi từng bước] --> D[Kiểm thử] --> E[Đọc diff] --> G2{Bạn duyệt}
  D -- đỏ --> C
```

### Khảo sát

```text
Đọc AGENTS.md, runbook_ai/ và tests/.
Chưa sửa gì cả.

Trả lời:
1. Một request upload đi qua những hàm nào?
2. Bước nào chậm? Đo bằng demo.py.
3. Test hiện tại đảm bảo điều gì, và bỏ sót điều gì?
4. Bạn còn chưa rõ chỗ nào?
```

Đòi bằng chứng (tên file, tên hàm, số đo) và đối chiếu câu trả lời với code.

### Kế hoạch

| Xem gì | Kế hoạch dùng được |
|---|---|
| Phạm vi | Kể tên từng file sẽ sửa, thêm |
| Thứ tự | Mỗi bước có lệnh kiểm riêng |
| Đường lỗi | Nói rõ job hỏng thì sao |
| Giả định | Liệt kê và chờ bạn xác nhận |
| Ngoài phạm vi | Ghi đề xuất, không tự làm |

### Thực thi và kiểm thử

Bắt đầu từ `git status` sạch trên branch riêng. Mỗi bước đạt thì commit. Hai lần sửa không được thì quay về commit gần nhất và viết lại yêu cầu.

Gom mọi phép kiểm vào một lệnh, `./scripts/check.sh`, để người, agent và CI chạy giống nhau. Script này nằm trong danh sách agent không được sửa.

### Đọc diff theo thứ tự rủi ro

1. `git diff --stat`: có file nào ngoài phạm vi không.
2. Test và script kiểm: có bị sửa, xóa, skip không.
3. Xử lý lỗi: có `except` rỗng hay giá trị mặc định che lỗi không.
4. Ranh giới bên ngoài: secret, đường dẫn cứng, timeout, quyền, lệnh shell.
5. Logic còn lại, từng dòng. Chưa hiểu thì chưa nhận.

## Thực chiến trên runbook-ai

*Slide trang 10 đến 18*

Kiến trúc đích của `runbook-ai`: web, API Python, Redis làm hàng đợi, worker, PostgreSQL với `pgvector` và dịch vụ mô hình. Bản lab thay database bằng SQLite và hàng đợi trong bộ nhớ để chạy được chỉ với Python.

**Nút cổ chai:** `upload()` gọi `process_document()` ngay trong request, mỗi đoạn chờ embedding một lần. Tài liệu 10 đoạn, mỗi đoạn giả lập 100 ms, mất khoảng 1,1 giây.

```mermaid
flowchart LR
  U[Upload] --> A[API: lưu, đẩy id]
  A -- 202 pending --> U
  A --> Q[(Hàng đợi)] --> W[Worker] --> D[(Database)]
```

| Chỉ số | Trước | Sau |
|---|---|---|
| Thời gian mỗi request | khoảng 1,1 giây | dưới 10 ms |
| Mã trả về | 201 `ready` | 202 `pending` |
| Tổng thời gian xử lý ba tài liệu | khoảng 3,4 giây | khoảng 3,4 giây |

> [!NOTE]
> Hàng đợi không làm việc xử lý nhanh hơn. Nó trả lại thời gian cho người đang chờ, đổi lại bạn phải theo dõi trạng thái và độ dài hàng đợi.

### Spec rồi test rồi mới tới code

Spec ghi rõ chữ ký hàm: `upload(store, queue, name, body)` và `run_once(store, queue)`. Nhờ vậy test viết được trước. Hợp đồng đổi từ 201 sang 202 là quyết định của bạn, nên bạn thay test cũ chứ không để agent làm. Chạy test ngay để thấy nó đỏ đúng lý do.

```python
def run_once(store, queue):
    doc_id = queue.pop()
    if doc_id is None:
        return False
    try:
        process_document(store, doc_id)
    except Exception:
        log.exception("processing failed doc_id=%s", doc_id)
        store.set_status(doc_id, "failed")
    queue.ack(doc_id)
    return True
```

`ack` nằm sau phần xử lý. Đảo thứ tự thì worker chết giữa chừng là mất job.

### Trạng thái và độ tin cậy

Tài liệu đi từ `pending` sang `ready` hoặc `failed`. Tài liệu hỏng mà hiện `ready` thì lúc sự cố sẽ tìm không ra.

Với Redis, worker dùng `BLMOVE` để chuyển job sang danh sách đang làm và chỉ `LREM` sau khi xong. Khởi động lại thì trả job dở về hàng đợi, nên bước xử lý phải chạy lặp được. Cách này đủ cho một worker. Nhiều worker cần biết job thuộc ai và quá hạn khi nào, hoặc dùng thư viện hàng đợi.

## Test, review và các bẫy

*Slide trang 19 đến 27*

Nhờ agent viết test thì đòi cả đường hỏng: file rỗng, embedding timeout, job chạy hai lần. Test do agent viết cũng phải review.

Tài liệu sinh từ code cần người kiểm: agent có thể mô tả điều code được kỳ vọng làm thay vì điều đang làm. Thử làm theo tài liệu trên máy sạch.

Rà soát ba lớp: máy kiểm (test, lint, quét secret), một phiên agent mới chỉ nhận diff và spec, rồi người duyệt. Lớp giữa không thay được lớp cuối.

Mô tả Pull Request nên có: vì sao, thay đổi gì, đã kiểm gì, **chưa kiểm gì**, rủi ro và cách quay lui.

| Bẫy | Cách phòng |
|---|---|
| Giao việc quá rộng | Một spec một mục tiêu, liệt kê file được sửa |
| Không đọc diff | Xem `--stat`, đọc theo thứ tự rủi ro |
| Agent skip hoặc nới test | Cấm trong spec, review riêng `tests/`, CI báo số test bị skip |
| Lỗi ẩn sau test xanh | Soi `except`, log, trạng thái |
| Secret vào context | Luật deny, không để secret thật trong repo |

> [!WARNING]
> Đã lỡ đưa secret thật vào phiên thì coi như đã lộ: thu hồi và cấp lại. Xóa tin nhắn không lấy lại được.

## Những điều đáng nhớ

*Slide trang 28*

- Hiểu hệ thống và duyệt kế hoạch trước khi sửa.
- Bước nhỏ, commit khi đạt, hỏng thì quay lại.
- Trọng tài (test, script kiểm) nằm ngoài tầm sửa của agent.
- Diff là thứ bạn ký tên, không phải đoạn tóm tắt.

## Câu hỏi tự kiểm tra

1. Vì sao `ack` phải đứng sau bước xử lý?
2. Vì sao bước xử lý phải an toàn khi chạy lại?
3. Test xanh mà vẫn có lỗi nặng: nêu một ví dụ và cách bắt.

Tiếp theo: [Lab & Quiz Bài 01-02](../labs/01-02-ai-coding-agents-lab-quiz.md). Góp ý bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
