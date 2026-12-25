# Module 5: Hạ tầng AI/LLM & Nền tảng MLOps

Module này đưa phần mô hình của runbook-ai vào hạ tầng có kiểm soát. Bạn học cách chọn giữa gọi API và tự host, ước lượng GPU, dựng RAG trên pgvector, rồi phát hành, theo dõi và rollback model cùng prompt như mọi thành phần khác.

Bạn nên học lần lượt từ Bài 01. Bản MD đọc ngay trên GitHub và tiện copy lệnh, bản PDF có sơ đồ đầy đủ.

## Mục lục

| Bài | Nội dung | Đọc nhanh (MD) | PDF | Trạng thái |
|:---:|---|---|---|---|
| 01 | Vận hành hạ tầng AI/LLM và RAG | [01-llm-infrastructure-and-rag.md](notes/01-llm-infrastructure-and-rag.md) | [01-llm-infrastructure-and-rag.pdf](slides/01-llm-infrastructure-and-rag.pdf) | Hoàn thành |
| 02 | MLOps cho DevOps | [02-mlops-for-devops.md](notes/02-mlops-for-devops.md) | [02-mlops-for-devops.pdf](slides/02-mlops-for-devops.pdf) | Hoàn thành |
|  | **Lab & Quiz Bài 01-02** | [01-02-llm-mlops-lab-quiz.md](labs/01-02-llm-mlops-lab-quiz.md) | [01-02-llm-mlops-lab-quiz.pdf](labs/01-02-llm-mlops-lab-quiz.pdf) | Hoàn thành |

## Cần chuẩn bị gì

- Python 3.10 trở lên và một terminal (macOS, Linux hoặc WSL). Ba lab chỉ dùng thư viện chuẩn.
- Không cần GPU, cloud, Docker hay API key. Embedding và mô hình trả lời đều là bản giả xác định.
- PostgreSQL kèm pgvector và Ollama chỉ dùng cho phần mở rộng tùy chọn của Lab 1.

Quay lại [mục lục chính](../README.md).
