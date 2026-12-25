# Governance và FinOps cho hệ thống AI

[Slide PDF](../slides/02-governance-and-finops.pdf) | [Lab & Quiz](../labs/01-03-security-finops-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 02. Bạn nên biết token là đơn vị tính tiền của mô hình.

## Ai được làm gì

*Slide trang 3 đến 8*

Xếp theo **hành động**, không theo công cụ.

| Mức | Ví dụ |
|---|---|
| Tự do | Giải thích log, tóm tắt, viết nháp |
| Qua cổng kiểm | Code, test, Terraform, đề xuất nguyên nhân gốc |
| Người duyệt | Apply production, xoá hoặc sửa dữ liệu, đổi secret, merge nhánh bảo vệ, scale tốn thêm tiền |

**Audit** nối bằng một request id: người hỏi, request, model và phiên bản prompt, tool và tham số đã che, người duyệt, kết quả. Ghi cả lần bị từ chối.

Ví dụ nhanh cho `runbook-ai`:

- Hỏi runbook: tự do trong phạm vi đội của người hỏi.
- Nạp tài liệu mới: qua cổng kiểm, ghi người tải lên.
- Xoá kho vector: người duyệt, có bản sao lưu.

**Version và có chủ:** tệp hướng dẫn agent, system prompt, tên model, cấu hình guardrail, bảng quyền, bộ eval. PR ghi phần AI tạo. Quyết định lớn viết ADR. Mỗi tính năng AI có một người chịu trách nhiệm và một nút tắt.

### Khung tuân thủ

| Khung | Là gì |
|---|---|
| EU AI Act | Luật của EU, chia theo mức rủi ro, nhiều mốc áp dụng |
| NIST AI RMF | Khung quản lý rủi ro AI, tự nguyện |
| ISO/IEC 42001 | Chuẩn hệ thống quản lý AI, chứng nhận được |

> [!IMPORTANT]
> Regulation (EU) 2026/1744 đã lùi nghĩa vụ cho hệ rủi ro cao: nhóm Annex III từ 2/12/2027, nhóm Annex I từ 2/8/2028. Một số nghĩa vụ khác đã áp dụng từ trước. Hỏi bộ phận pháp lý trước khi kết luận.

## Tiền đi đâu

*Slide trang 9 đến 13*

`runbook-ai` gọi mô hình ở hai chỗ: **embed** khi nạp (mỗi đoạn một lần) và **sinh câu trả lời** khi hỏi (mỗi câu, kèm ngữ cảnh).

```text
chi_phí = input_token × giá_input + output_token × giá_output
```

Với giá **giả định** 5 và 25 USD mỗi triệu token, một câu 3500 input và 300 output tốn 0,025 USD; 110 câu một ngày là 2,75 USD.

Agent gửi lại lịch sử ở mỗi vòng nên tổng chi phí tăng theo bình phương số bước. Trong Lab 3, vòng lặp 120 bước tốn 25,92 USD, gấp nhiều lần một ngày hỏi đáp bình thường. Cần giới hạn số vòng, ngân sách phiên và điểm dừng.

Tự host thì GPU rỗi vẫn tính tiền: giá mỗi token tỉ lệ nghịch với tỉ lệ sử dụng. Nhớ cộng dự phòng, lưu trữ và công vận hành khi so với API.

## Bốn đòn bẩy

*Slide trang 14 đến 22*

| Đòn bẩy | Làm gì | Rủi ro |
|---|---|---|
| Cache | Không trả hai lần | Trả nhầm, trả cũ, lộ chéo |
| Routing | Việc dễ dùng model nhỏ | Chất lượng giảm âm thầm |
| Cắt context | Gửi ít hơn | Cắt mất đoạn có đáp án |
| Gateway | Đo, giới hạn, chặn | Thêm điểm hỏng và kho khoá |

**Prompt cache** nằm ở nhà cung cấp, khớp phần đầu prompt y hệt, vẫn gọi mô hình. **Semantic cache** nằm phía bạn, trả lại câu trả lời cũ khi câu hỏi đủ giống.

Khoá cache phải gồm **phạm vi quyền**, **phiên bản kho** và **câu hỏi đã chuẩn hoá**, kèm TTL và xoá theo sự kiện.

```mermaid
flowchart LR
  Q[Câu hỏi] --> K{Có trong cache<br/>đúng đội, đúng phiên bản?}
  K -- có --> A[Trả lời đã lưu]
  K -- không --> R{Câu khó?}
  R -- không --> S[Model nhỏ]
  R -- có --> L[Model lớn]
```

### Rẻ nhất có thể là sai nhiều nhất

| Cấu hình trong Lab 3 | USD | Đúng | Lộ chéo đội |
|---|---|---|---|
| Model lớn cho mọi câu | 15,00 | 600 / 600 | 0 |
| Cache chỉ theo câu hỏi | 0,12 | 104 / 600 | 397 |
| Cache thiếu phiên bản kho | 0,38 | 300 / 600 | 0 |
| Cache đủ ba phần | 0,75 | 600 / 600 | 0 |
| Routing theo độ dài câu | 1,41 | 400 / 600 | 0 |
| Cache đủ và routing theo dạng | 0,34 | 600 / 600 | 0 |

**Gateway** phát virtual key theo đội và tính năng, đặt ngân sách cứng, rate limit, fallback. Không đưa khoá gốc vào ứng dụng, chạy nhiều replica, ghim phiên bản đã kiểm. Fallback sang nhà cung cấp khác là đổi nơi dữ liệu đi tới, cần duyệt trước.

## Chặn trước khi hoá đơn tới

*Slide trang 23 đến 28*

Gắn nhãn mỗi request từ danh tính đã xác thực: user, team, feature, env, model. Bốn câu phải trả lời được là ai tiêu, model và tính năng nào, còn bao nhiêu ngân sách, đổi lại được gì.

| Lớp | Ví dụ |
|---|---|
| Phòng ngừa | Ước tính chi phí IaC trên PR, giới hạn token, trần ở gateway |
| Phát hiện | Mốc 50, 80, 100%; so với đường nền theo giờ |
| Tối ưu | Cache, routing, cắt context, bỏ lời gọi thừa |

> [!WARNING]
> Cảnh báo ngân sách của cloud hay console thường không chặn chi tiêu. Trần cứng đặt ở gateway hoặc ứng dụng.

Luật spike (giả sử gateway xuất metric chi phí):

```promql
sum by (team) (increase(runbook_llm_cost_usd_total[1h]))
  > 3 * sum by (team) (increase(runbook_llm_cost_usd_total[1h] offset 1d))
and
sum by (team) (increase(runbook_llm_cost_usd_total[1h])) > 1
```

Đọc luật này theo ba ý:

- So với cùng giờ hôm trước, nên tải tăng theo nhịp ngày không báo nhầm.
- Sàn 1 USD bỏ qua các khoản quá nhỏ, dù tỉ lệ tăng lớn.
- Nhóm theo `team` để cảnh báo tới đúng người.

Khi spike: khoanh theo khoá và tính năng; xem số request tăng (vòng lặp, lạm dụng) hay mỗi request to hơn (context phình); chặn đúng khoá; sửa gốc. Mỗi tuần dành 30 phút xem phân bổ, ba tính năng tốn nhất, tỉ lệ trúng cache và chọn một việc tối ưu có chủ.

## Những điều đáng nhớ

1. Xếp quyền theo hành động và ghi thành bảng.
2. Một request id nối từ người hỏi tới thay đổi đã xảy ra.
3. Luôn đặt số đo chất lượng cạnh số tiền.
4. Cảnh báo chỉ báo, trần cứng mới chặn.

## Câu hỏi tự kiểm tra

1. Tối nay một agent lặp không dừng thì thứ gì chặn nó, sau bao nhiêu tiền?
2. Khoá cache của bạn có gồm quyền và phiên bản dữ liệu không?
3. Ai là người chịu trách nhiệm cho tính năng AI tốn nhất của đội?

Tiếp theo: [Bài 03, Quy trình, prompt và playbook](03-ai-devops-playbooks.md).

Thấy chỗ chưa đúng? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
