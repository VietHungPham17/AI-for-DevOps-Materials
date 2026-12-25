# AI-Native DevOps và Context Engineering

[Slide PDF](../slides/01-ai-native-devops-and-context.pdf) | [Lab & Quiz](../labs/01-02-ai-coding-agents-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 01. Bạn nên biết Git, chạy được lệnh trong terminal và từng đọc một file YAML.

## Vì sao DevOps cần làm cùng AI

*Slide trang 3 đến 8*

Cấu hình, cảnh báo, ticket lặp lại, runbook cũ và công cụ mới cùng đổ về một đội nhỏ. Số người tăng chậm, số việc tăng nhanh.

**Toil** là việc tay chân, lặp đi lặp lại, làm xong không để lại gì bền hơn. Giao việc nào bạn **kiểm được kết quả**.

| Việc | Agent làm được | Bạn vẫn giữ |
|---|---|---|
| Viết pipeline mới | Dựng bản nháp theo mẫu của repo | Duyệt quyền, secret, điều kiện deploy |
| Đọc log lúc sự cố | Lọc, gom lỗi, gợi ý hướng tra | Kết luận nguyên nhân, quyết định xử lý |
| Sửa manifest hàng loạt | Đổi theo một quy tắc trên nhiều file | Đọc diff, triển khai thử trước |
| Cập nhật runbook | Soạn lại từ script và cấu hình | Chạy thử từng bước |

### Autocomplete, Chat và Coding Agent

| Kiểu | Bạn làm gì | Ai chạy thử và đọc lỗi |
|---|---|---|
| Autocomplete | Gõ dở, nhận hoặc bỏ gợi ý | Bạn |
| Chat | Hỏi, tự chép đoạn code | Bạn |
| Coding Agent | Giao mục tiêu | Agent, rồi bạn duyệt |

Ba câu hỏi để chọn: việc có nhiều bước không, có cách kiểm kết quả không, sai thì có hoàn tác được không. Việc như xóa tài nguyên trên production thì tự làm.

> [!IMPORTANT]
> Giao việc cho agent không phải giao trách nhiệm. Người bấm merge vẫn chịu trách nhiệm khi hệ thống hỏng.

## Agent làm việc ra sao

*Slide trang 9 đến 16*

```mermaid
flowchart LR
  G[Mục tiêu] --> R[Đọc]
  R --> P[Lên kế hoạch]
  P --> E[Sửa]
  E --> V{Kiểm chứng đạt?}
  V -- chưa --> R
  V -- rồi --> H[Báo cáo để bạn duyệt]
```

Vòng lặp chỉ tốt bằng bước kiểm chứng. Không có test hay lệnh kiểm, agent chỉ còn cách tự tin rằng mình đúng.

Ví dụ xuyên suốt là **`runbook-ai`**, hệ thống nội bộ cho đội vận hành tải runbook lên và hỏi đáp khi trực sự cố. Khi được hỏi vì sao upload chậm, một phiên tốt sẽ đọc `api.py`, đọc `processing.py`, chạy `demo.py` để đo, rồi mới đề xuất. Nó chưa sửa gì vì bạn chưa cho phép.

### Context window và context rot

**Context window** là toàn bộ văn bản mô hình nhìn thấy trong một lượt, tính bằng token. Quy ước dự án, định nghĩa tool, file đã đọc, output lệnh và hội thoại đều chiếm chỗ. Log dài và file đọc cả cụm phình nhanh nhất.

| Dấu hiệu context rot | Cách xử lý |
|---|---|
| Quay lại cách làm đã loại | Mở phiên mới, nêu rõ cách đã loại |
| Quên ràng buộc nói lúc đầu | Ghi ràng buộc vào file quy ước hoặc spec |
| Sửa lan sang chỗ không nhờ | Một phiên một việc |
| Vòng sửa lỗi lặp mãi | Dừng, tự đọc lỗi, đổi hướng |

### Hallucination

Mô hình sinh câu chữ hợp lý, không phải câu chữ đã kiểm. Ba kiểu hay gặp: cờ lệnh không có, khóa YAML bịa, và báo “test đạt hết” khi test chưa hề chạy.

> [!TIP]
> Điều gì kiểm được bằng lệnh thì để lệnh trả lời: `--help`, validate, dry run, đọc output thật.

### Chi phí

Mỗi lượt, lịch sử được gửi lại cho mô hình nên phiên càng dài càng đắt. Caching giúp rẻ hơn nhưng không miễn phí. Đổi việc thì mở phiên mới, lọc log trước khi đưa vào, đặt trần số lượt và ngân sách.

### Phân quyền

| Cho chạy luôn | Hỏi trước | Luôn chặn |
|---|---|---|
| Đọc file trong repo | Cài package | Đọc `.env`, private key |
| Chạy test, lint | Sửa file CI/CD | `git push` vào main |
| `git status`, `git diff` | Gọi API bên ngoài | Xóa hạ tầng, xóa dữ liệu |

> [!WARNING]
> Câu “đừng xóa database” trong prompt là lời nhờ. Quyền của token, sandbox và luật deny mới là hàng rào.

## Context Engineering

*Slide trang 17 đến 23*

Agent chỉ biết những gì nằm trong context: prompt, file quy ước, code, output lệnh, kết quả từ tool. Luật ngầm của đội mà chỉ nằm trong đầu bạn thì với agent là không tồn tại.

### File quy ước dự án

Nhiều công cụ đọc `AGENTS.md`. Công cụ dùng tên khác, ví dụ Claude Code với `CLAUDE.md`, chỉ cần một dòng trỏ sang:

```markdown
@AGENTS.md
```

Năm phần nên có:

| Phần | Ví dụ trong `runbook-ai` |
|---|---|
| Cấu trúc | Thư mục nào làm gì |
| Lệnh | `./scripts/check.sh` |
| Quy ước | Gọi mạng phải có timeout |
| Điều cấm | Không sửa test, không đọc `.env`, không push |
| Định nghĩa xong | `CHECK OK` và tóm tắt phần chưa kiểm được |

Giữ file ngắn, không ghi secret, và sửa nó mỗi khi agent mắc cùng một lỗi lần thứ hai.

### Chia nhỏ việc

Việc “tách xử lý tài liệu ra chạy nền” chia được thành bốn bước: viết test nghiệm thu, thêm hàng đợi, thêm worker, đổi API sang 202. Việc còn quá to nếu bạn không nói được sau bước này sẽ chạy lệnh gì để biết là đúng.

### Tiêu chí nghiệm thu

| Mơ hồ | Kiểm được |
|---|---|
| Upload phải nhanh | Trả về dưới 200 ms, mã 202, trạng thái `pending` |
| Không được mất tài liệu | Job lỗi thì trạng thái `failed` và có log kèm id |
| Chạy lại phải an toàn | Cùng job hai lần, số đoạn không đổi |
| Đừng sửa lung tung | `git diff --stat` chỉ có file trong phạm vi |

### Spec năm phần

```markdown
## Bối cảnh
upload() xử lý ngay trong request.

## Cần làm
upload() đẩy id vào queue, trả 202.

## Phạm vi
Được sửa: runbook_ai/, demo.py
Không được sửa: tests/, scripts/

## Nghiệm thu
./scripts/check.sh in CHECK OK

## Cách làm
Trình bày kế hoạch, chờ duyệt.
```

## Công cụ và lộ trình

*Slide trang 24 đến 27*

| Nhóm | Ví dụ | Hợp khi | Cần để ý |
|---|---|---|---|
| CLI agent | Claude Code, Codex CLI, Aider, OpenCode | Lệnh, script, pipeline | Thấy những gì shell của bạn thấy |
| IDE agent | Cursor, GitHub Copilot, Cline | Vừa đọc vừa sửa trong editor | Dễ chấp nhận theo quán tính |
| Cloud agent | Copilot cloud agent, Codex cloud, Devin | Việc rõ ràng, chạy lâu, song song | Code và secret rời khỏi máy bạn |

Nhiều sản phẩm có cả ba dạng và tính năng đổi nhanh. Hãy thử trên một việc thật của đội, rồi hỏi: dữ liệu được xử lý ra sao, hành động có được ghi log không, chi phí bao nhiêu.

Lộ trình sáu module:

1. AI Coding Agents (đang xem)
2. Model Context Protocol và công cụ hạ tầng
3. AI cho IaC và CI/CD
4. AIOps, ChatOps và ứng phó sự cố
5. Hạ tầng LLM và MLOps
6. Bảo mật, FinOps và playbook triển khai

## Những điều đáng nhớ

*Slide trang 28*

- Agent khác chat ở vòng lặp tự đọc, sửa, chạy và đọc kết quả.
- Context có hạn và dễ bẩn: đưa đúng phần cần, một phiên một việc.
- Ràng buộc nặng phải thành quyền, không chỉ là lời dặn.
- Giao việc bằng spec có phạm vi và tiêu chí đo được.

## Câu hỏi tự kiểm tra

1. Vì sao phiên làm việc quá dài vừa đắt vừa dễ sai?
2. Viết lại tiêu chí “chạy ổn” thành thứ kiểm được.
3. Trong quyền của đội bạn, điều gì đang chỉ là lời dặn?

Tiếp theo: [Bài 02, AI Coding Agent trong thực chiến](02-ai-coding-agents-in-practice.md). Thấy chỗ chưa đúng, bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
