# AI cho Infrastructure as Code

[Slide PDF](../slides/01-ai-for-infrastructure-as-code.pdf) | [Lab & Quiz](../labs/01-02-iac-cicd-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 01. Bạn nên đọc được một file Terraform và một manifest Kubernetes cơ bản.

## Từ mô tả ý định tới code

*Slide trang 3 đến 8*

Viết tay là chép mẫu, sửa biến, chạy plan rồi sửa lỗi. Với AI, công sức chuyển sang hai đầu: **viết yêu cầu** và **review kết quả**.

- **Vibe mode**: hỏi tự do, chạy thử. Hợp để khám phá ở tài khoản lab.
- **Spec mode**: yêu cầu viết ra trước, code sinh sau. Dùng cho mọi thứ sẽ lên production.

```mermaid
flowchart LR
  S[Spec] --> P[Plan] --> H1{Bạn duyệt} --> G[Generate] --> V[Verify] --> H2{Bạn duyệt} --> A[Apply]
  V -- đỏ --> G
```

### Spec hạ tầng của runbook-ai

```markdown
## Người dùng và mục tiêu
Đội vận hành cần PostgreSQL có pgvector và Redis để chạy runbook-ai.

## Ràng buộc
- Không có địa chỉ công khai
- Mọi nơi lưu dữ liệu đều mã hóa
- Không dùng quyền "*" trong IAM

## Nghiệm thu
- terraform validate và test đạt
- Scanner và policy không còn lỗi
- Tag: project, environment, owner, cost_center

## Ngoài phạm vi
Tạo cluster, DNS, CI/CD.
```

Ràng buộc đặt lên đầu để thu hẹp đáp án. Tiêu chí nghiệm thu phải chạy được bằng lệnh.

### AI làm tốt gì, làm kém gì

| Nên giao | Phải giữ |
|---|---|
| Boilerplate: biến, output, khung module | Quyết định kiến trúc, chia tài khoản và mạng |
| Chuyển đổi định dạng | Quy ước tag, đặt tên, module nội bộ |
| Giải thích plan | Đánh giá tuân thủ (compliance) |
| Lặp sửa theo lỗi linter, scanner | Migration làm đổi hoặc mất dữ liệu |
| Rà thiếu mã hóa, thiếu tag; nháp policy | Lệnh apply, destroy, thao tác state |

Nạp ngữ cảnh trước khi sinh: spec, ràng buộc, file quy ước dự án, code đang có, và schema provider thật (tra registry, ví dụ qua MCP server của Terraform). Thiếu gì thì agent sẽ đoán. Một prompt đủ nên nêu ba loại giới hạn: kiến trúc, bảo mật, chi phí.

```text
Sinh module Terraform cho PostgreSQL và Redis của runbook-ai theo infra/SPEC.md.
Ràng buộc: dùng VPC có sẵn, không tạo cluster mới, không địa chỉ công khai.
Bảo mật: mã hóa khi lưu, IAM liệt kê rõ tài nguyên, secret lấy từ kho secret.
Chi phí: môi trường dev, cỡ nhỏ nhất đủ chạy, một vùng.
Trình bày plan trước và chờ tôi duyệt rồi mới viết code.
```

## Review code trông đúng

*Slide trang 9 đến 13*

Đoạn HCL mở database cho `0.0.0.0/0`, bật `publicly_accessible`, chọn máy lớn và bỏ qua snapshot cuối vẫn qua được `terraform validate`. Lỗi kiểu này im lặng.

### Checklist bảy mục

- **Ingress**: nguồn cụ thể; chỉ load balancer mới công khai.
- **Mã hóa**: bật ở database, cache, ổ đĩa, hàng đợi.
- **IAM**: hành động và tài nguyên liệt kê rõ.
- **Tag**: đủ bộ tag của đội.
- **Mạng**: dữ liệu ở subnet riêng.
- **Secret**: không nằm trong code hay `tfvars`.
- **Chi phí**: cỡ và số bản sao hợp môi trường.

### Ba lớp phòng vệ

| Lớp | Bắt được | Bỏ sót |
|---|---|---|
| AI sinh | Cấu trúc đúng cú pháp | Trường bịa, mặc định lỏng |
| Người review | Sai ý định, sai ngữ cảnh | Mệt, đọc lướt |
| Cổng tự động | Lỗi đã viết thành luật | Luật chưa viết |

> [!NOTE]
> Dựng cổng tự động **trước** khi nhận module AI sinh đầu tiên. Dựng sau thì đã có nợ, và đội dễ chọn cách tắt luật.

### Đọc plan

Đọc `replace` và `destroy` trước, vì chúng chạm vào dữ liệu. Nhờ AI giải thích thì bắt nó nêu địa chỉ resource làm bằng chứng.

```text
Đây là tóm tắt terraform plan và SPEC.md.
1. Tạo, sửa, xóa, tạo lại những gì?
2. Thay đổi nào chạm tới dữ liệu?
3. Điểm nào trái với ràng buộc trong spec?
4. Khoản nào làm chi phí tăng nhiều nhất?
5. Ba chỗ tôi phải tự kiểm trước khi apply?
Với mỗi ý, ghi địa chỉ resource làm bằng chứng. Không chắc thì nói không chắc.
```

Plan JSON và state có thể chứa mật khẩu. Đưa vào bản tóm tắt đã lọc, không dán nguyên file.

## Cổng tự động

*Slide trang 14 đến 21*

Xếp cổng từ rẻ tới đắt: `fmt`, `validate`, `tflint`, scanner, `plan`, policy, người duyệt. Năm mức kiểm chứng để nói chung một ngôn ngữ:

1. Đúng cú pháp.
2. Triển khai được.
3. Đúng ý định.
4. Đạt lint.
5. Đạt bảo mật.

### Scanner và AI review

Scanner chạy luật cố định, lần nào cũng như nhau, dùng được để chặn merge. AI review hiểu ngữ cảnh và hỏi được “code này có khớp spec không”, nhưng có thể bỏ sót hoặc bịa, nên chỉ để góp ý. Công cụ hay dùng: `tflint`, checkov hoặc `trivy config`, OPA với Conftest, Sentinel.

Sửa lỗi scanner **theo từng nhóm**. Skip phải tại chỗ và kèm lý do; code cũ nhiều lỗi thì tạo baseline. Với checkov bản mã nguồn mở, luật không tự có mức độ, nên chặn theo ID luật. Luôn thử cổng bằng một file cố tình sai.

> [!WARNING]
> `--hard-fail-on HIGH` trên bản checkov không nối nền tảng trả phí có thể thoát mã 0 dù vẫn còn lỗi.

### Policy trên plan JSON

```bash
terraform plan -out=runbook.tfplan
terraform show -json runbook.tfplan > plan.json
conftest test -p policy plan.json
```

Cú pháp Rego của OPA 1.x cần `contains` và `if`:

```rego
package main

deny contains msg if {
    some r in input.resource_changes
    r.type == "aws_db_instance"
    r.change.after != null
    object.get(r.change.after, "storage_encrypted", false) != true
    msg := sprintf("%s: chưa mã hóa", [r.address])
}
```

Những chỗ policy hay bắt hụt:

- Resource bị xóa có `change.after` là `null`, phải xét `change.actions`.
- `tags` vắng hoặc `null` làm biểu thức bị bỏ qua.
- Mã hóa và chặn public của S3 nằm ở resource riêng.
- `aws_rds_cluster` khác `aws_db_instance`.
- Giá trị chỉ biết sau apply nằm ở `after_unknown`.

AI viết Rego khá nhanh; việc của bạn là đọc test và kiểm có ca phải chặn lẫn ca phải cho qua.

### terraform test và chi phí

`mock_provider` cho phép kiểm logic module mà không cần tài khoản cloud. Nó không chứng minh cloud sẽ chấp nhận; muốn thế phải dựng môi trường tạm rồi hủy.

```hcl
mock_provider "aws" {}

run "database_is_private" {
  command = plan

  assert {
    condition     = !aws_db_instance.runbook.publicly_accessible
    error_message = "không được công khai"
  }
}
```

Công cụ ước tính chi phí như Infracost cho biết PR làm hóa đơn tăng bao nhiêu. Đặt ngưỡng cần thêm người duyệt.

## State, vòng đời và gói ứng dụng

*Slide trang 22 đến 28*

### State

State ở backend từ xa: mã hóa, versioning, khóa. Chỉ job apply được ghi. Với backend S3 dùng `use_lockfile = true`; `dynamodb_table` đã bị đánh dấu ngừng dùng.

Một sự cố được công bố rộng đầu năm 2026: thiếu file state, agent được phép chạy lệnh hủy và xóa cả hạ tầng lẫn dữ liệu production. Các hàng rào: state từ xa, `deletion_protection` và `prevent_destroy`, backup ngoài Terraform, role tối thiểu, apply chỉ qua CI.

### Drift, import, phiên bản

- Chạy `terraform plan -detailed-exitcode` theo lịch; mã 2 nghĩa là có thay đổi. Phân loại: sửa tay, cloud đổi mặc định, hay tài nguyên cần import.
- Import xong, `plan` phải báo không đổi.
- Ghim `required_version`, provider, module và commit `.terraform.lock.hcl`.
- Tách dev, staging, prod bằng thư mục và backend riêng.
- Terraform lo hạ tầng mà cluster chạy trên đó; thứ trong cluster giao cho GitOps hoặc operator.
- OpenTofu là fork mã nguồn mở, tính năng đã dần khác Terraform. Pulumi viết bằng ngôn ngữ lập trình, đổi lại đội phải học thêm.

### Dockerfile

```dockerfile
FROM python:3.13-slim@sha256:<digest> AS build
COPY requirements.txt .
RUN pip install --no-cache-dir --prefix=/install -r requirements.txt

FROM python:3.13-slim@sha256:<digest>
RUN useradd --uid 10001 app
COPY --from=build /install /usr/local
COPY runbook_ai/ /app/runbook_ai/
WORKDIR /app
USER 10001
CMD ["python", "-m", "runbook_ai.server"]
```

Ghim digest, build nhiều tầng, chỉ chép thứ cần kèm `.dockerignore`, không chạy root. Thứ đã vào một layer thì ai kéo image cũng đọc được, nên secret được cấp lúc chạy.

### Manifest Kubernetes

```yaml
resources:
  requests: {cpu: 100m, memory: 128Mi}
  limits: {memory: 256Mi}
securityContext:
  runAsNonRoot: true
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities: {drop: [ALL]}
```

Thêm readinessProbe, ServiceAccount riêng, `secretKeyRef`, Service `ClusterIP`. Kiểm ba tầng: schema (`kubeconform`), server (`kubectl apply --dry-run=server`, cần cluster), policy của đội. Quyền cloud cho pod dùng EKS Pod Identity hoặc IRSA. Với pgvector trên PostgreSQL do cloud quản lý, chỉ cần engine hỗ trợ và `CREATE EXTENSION vector`.

## Những điều đáng nhớ

*Slide trang 30*

- Spec trước, code sau.
- Trông đúng chưa phải đúng; validate chỉ là mức thấp nhất.
- Cổng kiểm có trước module AI sinh, và luật phải có test.
- State và quyền ghi không giao cho agent.

## Câu hỏi tự kiểm tra

1. Vì sao code trông đúng nguy hiểm hơn code sai cú pháp?
2. Lớp nào bắt được lỗi sai ý định mà scanner không bắt?
3. Một luật chỉ xét `change.after` bỏ lọt điều gì?
4. Vì sao phải dựng cổng trước module AI sinh đầu tiên?

Tiếp theo: [Bài 02](02-ai-in-cicd-pipelines.md). Góp ý bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
