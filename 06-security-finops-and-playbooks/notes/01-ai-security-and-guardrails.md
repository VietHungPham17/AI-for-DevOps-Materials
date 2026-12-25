# Bảo mật hệ thống AI và guardrail

[Slide PDF](../slides/01-ai-security-and-guardrails.pdf) | [Lab & Quiz](../labs/01-03-security-finops-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 01. Bạn nên biết `runbook-ai` nhận tài liệu, cắt đoạn, lưu vector rồi ghép đoạn liên quan vào prompt để trả lời.

## Quyền càng rộng, rủi ro càng lớn

*Slide trang 3 đến 8*

Coding agent đọc mã, MCP server chạm cụm, công cụ sinh IaC đổi hạ tầng, bot chat chạy lệnh thật. Mỗi bậc thêm một cách gây hại. Câu hỏi đầu tiên nên là: nếu AI làm sai hoặc bị lừa, điều tệ nhất xảy ra được là gì?

Khác biệt gốc so với bảo mật web: prompt không tách bạch được đâu là lệnh, đâu là dữ liệu. SQL injection vá được bằng truy vấn có tham số, prompt injection chưa có cách vá tương đương.

```mermaid
flowchart LR
  U[Tài liệu tải lên] -->|không tin cậy| A[api, worker]
  A --> V[(pgvector)]
  V --> P[Ghép prompt]
  Q[Câu hỏi] -->|không tin cậy| P
  P -->|dữ liệu rời hệ thống| M[Dịch vụ mô hình]
  M -->|không tin cậy| R[Trả lời]
```

Threat model gọn trong năm câu: lộ gì, sai lệch gì, ngừng ra sao, bị đốt chi phí thế nào, tổn hại uy tín ra sao.

### Hai danh sách OWASP

| Mã | Ứng dụng LLM, bản 2026 | Mã | Ứng dụng agentic |
|---|---|---|---|
| LLM01 | Prompt Injection | ASI01 | Agent Goal Hijack |
| LLM02 | Sensitive Information Disclosure | ASI02 | Tool Misuse and Exploitation |
| LLM03 | Excessive Agency | ASI03 | Identity and Privilege Abuse |
| LLM04 | Supply Chain | ASI04 | Agentic Supply Chain Vulnerabilities |
| LLM05 | Data and Model Poisoning | ASI05 | Unexpected Code Execution |
| LLM06 | Unbounded Consumption | ASI06 | Memory & Context Poisoning |
| LLM07 | Misinformation | ASI07 | Insecure Inter-Agent Communication |
| LLM08 | Hidden Context Exposure | ASI08 | Cascading Failures |
| LLM09 | Vector and Embedding Weaknesses | ASI09 | Human-Agent Trust Exploitation |
| LLM10 | Improper Output Handling | ASI10 | Rogue Agents |

Danh sách LLM công bố tháng 8/2026, danh sách agentic công bố tháng 12/2025.

## Injection và rò rỉ

*Slide trang 9 đến 17*

- **Trực tiếp:** kẻ tấn công gõ payload vào ô chat hay API.
- **Gián tiếp:** payload nằm trong tài liệu, log, trang web, mô tả tool, chờ được truy xuất. Người vô can hỏi và lãnh hậu quả.

Lệnh có thể giấu bằng ký tự zero-width, comment HTML, CSS ẩn, chữ trắng trong PDF, base64 trong metadata, hoặc giả thẻ hệ thống. RAG và fine-tune không vá được lỗ này.

> [!WARNING]
> Một phiên có đủ **nội dung lạ**, **dữ liệu riêng** và **đường gửi ra ngoài** thì một câu cài sẵn đủ để tuồn dữ liệu. Bỏ được một trong ba, chuỗi đứt.

Ví dụ đã công bố: CVE-2025-32711 trên Microsoft 365 Copilot (6/2025, đã vá), chèn lệnh khiến thông tin bị lộ qua mạng.

Agent còn bị **lệch mục tiêu** qua kết quả tool, **nhiễm bộ nhớ** dài hạn và **mô tả tool độc**. Giảm rủi ro bằng cách nhắc lại mục tiêu, lọc kết quả tool và chặn đường ra.

### Các đường rò dữ liệu

| Đường | Ví dụ | Chặn |
|---|---|---|
| Câu trả lời | Đoạn của đội khác | Lọc theo đội trong truy vấn |
| Log, trace | Prompt ghi nguyên văn | Che trước khi ghi |
| Cache | Trả nhầm người | Khoá gồm phạm vi quyền |
| Nhà cung cấp mô hình | Dữ liệu rời hệ thống | Phân loại, tối thiểu hoá |
| Repo | Khoá, dữ liệu mẫu | Quét secret, dữ liệu giả |

Dặn trong system prompt không phải biện pháp bảo mật. Đoạn đã vào ngữ cảnh thì coi như có thể lộ.

```sql
SELECT chunk_id, content FROM chunks
WHERE team = :team
ORDER BY embedding <=> :query_vector LIMIT 5;
```

### Đầu ra và chuỗi cung ứng

Đầu ra của mô hình là dữ liệu không tin cậy: không `eval`, parse JSON rồi kiểm schema, allowlist hành động, chỉ cho hiển thị link và ảnh từ host đã khai.

Model, thư viện, MCP server và dữ liệu nạp đều là chuỗi cung ứng. Tháng 3/2026, `litellm` 1.82.7 và 1.82.8 trên PyPI bị cài mã đánh cắp thông tin. Ghim phiên bản có hash, dùng image theo digest, máy từng cài bản lỗi thì rà soát và đổi mọi secret.

## Phòng thủ nhiều lớp

*Slide trang 18 đến 23*

| Lớp | Việc | Bản chất |
|---|---|---|
| Làm sạch đầu vào | Bỏ ký tự ẩn, comment, giới hạn kích thước | Lọc |
| Guardrail, classifier | Chấm câu hỏi và đoạn trích | Xác suất |
| Prompt có ranh giới | Tách chỉ dẫn khỏi dữ liệu, escape thẻ | Xác suất |
| **Quyền tool tối thiểu** | Không cấp thì không gọi được | Xác định |
| **Kiểm đầu ra** | Schema, allowlist | Xác định |
| Ghi vết, red team | Biết đã xảy ra gì | Bằng chứng |

Guardrail có ba kiểu: dịch vụ quản lý của cloud, framework lập trình được (NeMo Guardrails), classifier mở (họ Llama Guard). Đo cả hai lỗi là để lọt và chặn nhầm; guardrail lỗi thì đường có tác dụng phụ phải đóng.

Quyền chia ba tầng: đọc tự chạy, ghi phải có người duyệt, còn lại bị từ chối kể cả tool chưa khai báo.

Lab 1 đo với mô hình giả: không lớp nào 6/6 mẫu tấn công thành công, bật đủ còn 1/6. Mẫu còn lại là **lời khuyên sai**, không chứa lệnh hay link, phải chặn bằng duyệt nguồn tài liệu và người kiểm.

## Kiểm tra và vận hành

*Slide trang 24 đến 28*

Red team là vòng lặp: viết ca, chạy tự động khi đổi prompt, RAG hay model, đọc, vá đúng tầng, giữ ca làm test hồi quy. Công cụ như promptfoo, garak, PyRIT giúp sinh ca; dữ liệu đặc thù của đội thì tự viết.

> [!NOTE]
> Qua hết test chỉ nói rằng các ca bạn đã nghĩ ra không còn lọt. Đừng xoá hay nới ca để cho qua.

Checklist trước khi phát hành:

- [ ] Deny mặc định cho dữ liệu và tool
- [ ] Hành động rủi ro có người duyệt
- [ ] Nội dung không tin cậy được làm sạch và đánh dấu
- [ ] Đầu ra qua schema và allowlist
- [ ] Che khoá, dữ liệu cá nhân ở đầu vào, đầu ra, log
- [ ] Có giới hạn token, số vòng, ngân sách
- [ ] Red team gắn với commit
- [ ] Có nút tắt và runbook sự cố

Khi nghi bị khai thác: thu quyền (chuyển chỉ đọc), cách ly tài liệu và xoá cache, đổi khoá, giữ bằng chứng, rồi mới điều tra phạm vi và vá.

## Những điều đáng nhớ

1. Mọi tài liệu, log, kết quả tool đều là nội dung không tin cậy.
2. Bộ lọc giảm số lần trúng, bảng quyền giới hạn thiệt hại.
3. Phân quyền truy xuất nằm trong truy vấn, không nằm trong prompt.
4. Red team chạy liên tục, ca đã lọt thành test hồi quy.

## Câu hỏi tự kiểm tra

1. Nếu bộ lọc bị lách hoàn toàn, điều tệ nhất hệ của bạn làm được là gì?
2. Trong ba thứ (nội dung lạ, dữ liệu riêng, đường gửi ra), hệ của bạn bỏ được cái nào?
3. Audit hiện có trả lời được "tài liệu nào đã vào prompt này" không?

Tiếp theo: [Bài 02, Governance và FinOps](02-governance-and-finops.md).

Thấy chỗ chưa đúng? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
