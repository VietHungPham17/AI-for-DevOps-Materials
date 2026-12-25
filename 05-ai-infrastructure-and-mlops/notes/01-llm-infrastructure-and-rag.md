# Vận hành hạ tầng AI/LLM và RAG

[Slide PDF](../slides/01-llm-infrastructure-and-rag.pdf) | [Lab & Quiz](../labs/01-02-llm-mlops-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 01. Bạn nên biết runbook-ai gồm api, worker, Redis, PostgreSQL.

## Mô hình là hạ tầng

*Slide trang 3 đến 7*

Dịch vụ mô hình tốn tiền, giữ khoá, ghi log và đụng tới production, nên hãy quản trị nó như database hay load balancer. Cả stack gồm ứng dụng, gateway hoặc wrapper, dịch vụ mô hình và lớp quản trị bao quanh.

| Nguyên tắc | Làm gì | Bỏ qua thì |
|---|---|---|
| Quyền tối thiểu | Tách quyền chạy (chỉ gọi mô hình) và quyền triển khai | Lộ khoá là mất cả hạ tầng, khó audit |
| Tag và chủ sở hữu | project, environment, owner, cost center, độ nhạy dữ liệu | Không truy được chi phí |
| Quan sát ngay | Request id, mã lỗi, retry, vượt quota, độ trễ, token | Lỗi xảy ra mà không điều tra được |
| Chi phí | Budget, cảnh báo, hạn mức | Hoá đơn tăng mà không ai hay |
| Tái tạo được | Mọi thành phần nằm trong repo | Cấu hình lệch, phụ thuộc trí nhớ một người |

> [!WARNING]
> Budget trên cloud thường chỉ cảnh báo và báo trễ. Muốn chặn cứng thì đặt quota ở gateway hoặc trong ứng dụng.

Khai báo bằng code cho bạn pull request để review và `plan` để thấy trước thay đổi. Chạy `plan` định kỳ để phát hiện cấu hình bị sửa tay. Cách viết Terraform và chặn thay đổi trong pipeline đã có ở Module 3.

Bốn lỗi hay gặp: role thiếu quyền gọi đúng endpoint (thêm đúng quyền đó, đừng cấp rộng), tag không truyền xuống module con, quên cảnh báo và budget, khoá nằm trong biến thường hay file cấu hình.

## Gọi API hay tự host

*Slide trang 8 đến 13*

| Chế độ | Hợp khi | Bạn phải lo |
|---|---|---|
| API nhà cung cấp | Bắt đầu, lưu lượng thất thường | Khoá, quota, dữ liệu gửi đi, giá đổi |
| Tự host (Ollama cho máy đơn, vLLM cho nhiều request) | Dữ liệu không được ra ngoài, tải đều và lớn | GPU, bản vá, dung lượng |
| Không có mô hình (trả trích đoạn) | Dự phòng cuối cùng | Chất lượng tìm kiếm |

```mermaid
flowchart TD
  A{Dữ liệu được gửi ra ngoài?} -->|Không| S[Tự host]
  A -->|Được| B{Tải đủ lớn và đều?}
  B -->|Không| H[Gọi API]
  B -->|Có| C{Có người vận hành GPU?}
  C -->|Không| H
  C -->|Có| T[Đo thử rồi cân nhắc tự host]
```

Điểm hoà vốn là một phép chia, giá thì bạn tự điền:

```text
chi phí 1 request = (token_vào * giá_vào + token_ra * giá_ra) / 1000000
số request hoà vốn = chi phí cố định mỗi tháng của tự host / chi phí 1 request
```

**Chuỗi dự phòng:** mô hình chính, mô hình dự phòng, mô hình cục bộ nhỏ, rồi trả trích đoạn kèm nguồn. Đặt timeout, retry có backoff và giới hạn cho lỗi tạm thời, thêm circuit breaker để bỏ qua bậc đang hỏng. Đếm số lần phải xuống bậc.

**Gateway** là một cửa đi tới mô hình: khoá ảo cho từng dịch vụ, quota, định tuyến, log token. Đổi lại là thêm một điểm hỏng đơn, nên chạy tách khỏi ứng dụng và có nhiều bản.

## GPU và phục vụ mô hình

*Slide trang 14 đến 20*

Bộ nhớ GPU gồm ba phần:

- **Trọng số:** số tham số nhân byte mỗi tham số. 8 tỉ tham số ở 16 bit khoảng 16 GB.
- **KV cache:** byte mỗi token nhân độ dài context nhân số request đồng thời.
- **Phần dư** cho runtime.

Ví dụ với 32 lớp, 8 KV head, head 128, context 8192 token:

| Cấu hình | Trọng số | KV cache | Tổng ước lượng |
|---|---|---|---|
| 16 bit, 8 request | 16 GB | 8,6 GB | 28,3 GB |
| 4 bit, 8 request | 4 GB | 8,6 GB | 14,5 GB |
| 16 bit, 32 request | 16 GB | 34,4 GB | 57,9 GB |

> [!NOTE]
> Đây là ước lượng để chọn máy. Con số thật phụ thuộc model và server, phải đo.

**Quantization** đổi độ chính xác lấy bộ nhớ. Bản quantize là một phiên bản model khác, phải qua đánh giá lại.

**Độ trễ** gồm xếp hàng, đọc prompt (prefill) và sinh từng token. **Time to first token** là thứ người dùng thấy trước. **Continuous batching** cho request mới vào ngay khi một slot trống, tăng throughput trên cùng phần cứng; batch quá lớn làm từng request chậm đi.

**Trên Kubernetes:** node cần driver và device plugin, GPU khai ở `limits` (nếu khai cả `requests` thì hai số bằng nhau), dùng node pool riêng, tính cold start do kéo image và nạp trọng số.

| Số đo | Tăng nghĩa là | Việc nên làm |
|---|---|---|
| Request đang chờ | Đến nhanh hơn xử lý | Thêm bản sao, giới hạn đầu vào |
| KV cache đã dùng | Gần đầy | Giảm context tối đa hoặc số đồng thời |
| Time to first token | Hàng đợi dài, prompt phình | Ghép ít đoạn hơn |
| OOM | Trọng số cộng cache vượt dung lượng | Context ngắn, quantize, GPU lớn hơn |
| GPU rảnh mà chậm | Nghẽn nơi khác | Đo từng chặng |

vLLM mở trang `/metrics` cho Prometheus. Tên metric đổi theo phiên bản, đối chiếu bản bạn chạy.

## Vector database và RAG

*Slide trang 21 đến 27*

```mermaid
flowchart LR
  U[Tải lên] --> Q[Redis] --> W[worker cắt đoạn] --> E1[embed] --> DB[(pgvector)]
  H[Câu hỏi] --> E2[embed cùng model] --> DB
  DB --> P[Ghép prompt] --> M[Mô hình] --> A[Trả lời kèm nguồn]
```

**Cắt đoạn:** đoạn quá ngắn mất ngữ cảnh, quá dài thì loãng và tốn token. Cắt theo tiêu đề và đoạn văn trước, dùng overlap để câu ở ranh giới không bị chẻ đôi, chọn bằng số đo trên câu hỏi chuẩn.

**Số chiều:** cột `vector(n)` phải khớp model. Đổi model embedding thì embed lại toàn bộ, kể cả khi số chiều trùng nhau. Index HNSW và IVFFlat trên kiểu `vector` nhận tối đa 2000 chiều.

> [!WARNING]
> Dùng bản pgvector đã vá. Lỗi tràn bộ đệm khi dựng HNSW song song được sửa ở 0.8.2, các bản sau còn sửa thêm lỗi ở IVFFlat. Bản 1.0 (tháng 12/2026) đổi một số mặc định, đọc ghi chú nâng cấp trước.

| Index | Đặc điểm | Nút chỉnh lúc hỏi |
|---|---|---|
| Không index | Chính xác, đủ nhanh khi ít dữ liệu | Không có |
| HNSW | Recall tốt, dựng chậm, tốn bộ nhớ | `hnsw.ef_search` |
| IVFFlat | Dựng nhanh, nên tạo khi đã có dữ liệu | `ivfflat.probes` |

Thêm index thì đo recall so với tìm chính xác. Ngoài vector còn có **lọc theo quyền** (ở truy vấn, không nhờ mô hình giữ bí mật), **hybrid search** cho mã lỗi và tên service, **rerank**, **ngưỡng từ chối** và **trích nguồn**. Lọc kèm index gần đúng có thể trả ít hơn k kết quả; pgvector từ 0.8 có iterative scan, bản 1.0 bật sẵn cho HNSW.

| Bạn đang thiếu | Cách làm |
|---|---|
| Định dạng, quy tắc trả lời | Sửa prompt, ép schema |
| Kiến thức nội bộ hay đổi | RAG |
| Hành vi mà prompt không đạt nổi | Fine-tune |
| Số liệu đang diễn ra | Gọi công cụ (Module 2) |

## Những điều đáng nhớ

*Slide trang 28 đến 29*

- Dịch vụ mô hình là hạ tầng: có chủ, quyền tối thiểu, log, hạn mức, nằm trong repo.
- Yêu cầu về dữ liệu quyết định trước, chi phí tính sau.
- KV cache phình theo context và số request đồng thời.
- Câu trả lời sai thì kiểm đoạn lấy về trước khi đổ lỗi cho model.

## Câu hỏi tự kiểm tra

1. Vì sao budget cloud không phải là trần chi phí?
2. Server OOM khi đông người hỏi, bạn giảm tham số nào trước?
3. Model embedding mới cùng số chiều với model cũ, vì sao vẫn phải nạp lại?

Tiếp theo: [Bài 02, MLOps cho DevOps](02-mlops-for-devops.md). Thấy chỗ chưa đúng, bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
