# Module 2: Model Context Protocol (MCP) & Kết nối Công cụ Hạ tầng

Module này nối coding agent với hệ thống thật mà không trao chìa khóa toàn quyền. Bạn đi từ kiến trúc và giao thức, tới chọn và cấu hình server cho DevOps, rồi tự viết một server cho `runbook-ai` kèm lớp chính sách có người duyệt và audit.

Bạn nên học lần lượt từ Bài 01. Bản MD đọc ngay trên GitHub và tiện copy lệnh, bản PDF có sơ đồ đầy đủ.

## Mục lục

| Bài | Nội dung | Đọc nhanh (MD) | PDF | Trạng thái |
|:---:|---|---|---|---|
| 01 | Kiến trúc và giao thức MCP: Host, Client, Server, ba primitive, transport, vòng đời | [md](notes/01-mcp-architecture.md) | [pdf](slides/01-mcp-architecture.pdf) | Hoàn thành |
| 02 | MCP server cho DevOps: Git, Kubernetes, Docker, database, cloud, server riêng và bảo mật | [md](notes/02-mcp-servers-for-devops.md) | [pdf](slides/02-mcp-servers-for-devops.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 01-02** | [md](labs/01-02-mcp-lab-quiz.md) | [pdf](labs/01-02-mcp-lab-quiz.pdf) | Hoàn thành |

## Cần chuẩn bị gì

- Python 3.10 trở lên và một terminal (macOS, Linux hoặc WSL).
- Lab 2 và 3 cần cài `mcp` và `pytest` trong môi trường ảo.
- Node.js chỉ cần cho phần tùy chọn dùng MCP Inspector.
- Không cần Docker, cluster, API key hay mô hình thật cho các bài lab.

Quay lại [mục lục chính](../README.md).
