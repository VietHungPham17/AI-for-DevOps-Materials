# Module 4: AIOps, ChatOps & Ứng phó Sự cố

Module này đi theo một sự cố của runbook-ai từ lúc số đo bắt đầu lệch tới lúc viết xong postmortem. Bạn học cách phát hiện và điều tra bằng bằng chứng, đưa việc xử lý vào kênh chat, và cho máy làm bớt mà người vẫn giữ quyền quyết định.

Bạn nên học lần lượt từ Bài 01. Bản MD đọc ngay trên GitHub và tiện copy lệnh, bản PDF có sơ đồ đầy đủ.

## Mục lục

| Bài | Nội dung | Đọc nhanh (MD) | PDF | Trạng thái |
|:---:|---|---|---|---|
| 01 | AIOps và phân tích nguyên nhân gốc | [01-aiops-and-root-cause-analysis.md](notes/01-aiops-and-root-cause-analysis.md) | [01-aiops-and-root-cause-analysis.pdf](slides/01-aiops-and-root-cause-analysis.pdf) | Hoàn thành |
| 02 | ChatOps và human-in-the-loop | [02-chatops-and-human-in-the-loop.md](notes/02-chatops-and-human-in-the-loop.md) | [02-chatops-and-human-in-the-loop.pdf](slides/02-chatops-and-human-in-the-loop.pdf) | Hoàn thành |
| 03 | Ứng phó sự cố, runbook và postmortem | [03-incident-response-and-postmortem.md](notes/03-incident-response-and-postmortem.md) | [03-incident-response-and-postmortem.pdf](slides/03-incident-response-and-postmortem.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 01-03** | [01-03-aiops-incident-lab-quiz.md](labs/01-03-aiops-incident-lab-quiz.md) | [01-03-aiops-incident-lab-quiz.pdf](labs/01-03-aiops-incident-lab-quiz.pdf) | Hoàn thành |

## Cần chuẩn bị gì

- Python 3.10 trở lên và hai cửa sổ terminal (macOS, Linux hoặc WSL). Ba lab chỉ dùng thư viện chuẩn.
- Không cần Slack, cluster, API key hay máy chủ Prometheus. Nền tảng chat và hệ thống phía sau đều được mô phỏng.
- `promtool` đi kèm Prometheus, chỉ dùng cho phần mở rộng kiểm luật cảnh báo của Lab 1.

Quay lại [mục lục chính](../README.md).
