# Bài 02: MCP server cho DevOps

[Slide PDF](../slides/02-mcp-servers-for-devops.pdf) | [Lab & Quiz](../labs/01-02-mcp-lab-quiz.md) | [Mục lục Module](../README.md)

Cắm một MCP server là cho agent thêm một đôi tay, với đúng quyền của credential bạn đưa nó. Bài này đi từ việc chọn server, siết quyền, tự viết một server cho `runbook-ai`, tới phòng vệ khi cả đội cùng dùng.

Các đoạn cấu hình ở bài này là ví dụ để đọc và chỉnh theo môi trường của bạn. Phần chạy được từ đầu tới cuối nằm trong [Lab & Quiz](../labs/01-02-mcp-lab-quiz.md).

## 1. Kết nối server vào host

*Slide trang 3 đến 8*

Bắt đầu từ câu hỏi cần trả lời rồi mới chọn server. Người trực cần log và trạng thái thì cấp đúng hai thứ đó.

Ví dụ với Claude Code (host khác có lệnh khác, nhưng đều cần tên, lệnh hoặc URL, và biến môi trường):

```bash
# stdio: tùy chọn đứng trước --, lệnh đứng sau
claude mcp add --env LOG_LEVEL=info --transport stdio runbook-ai \
  -- /duong/dan/.venv/bin/python -m runbook_ai.mcp_server
# từ xa qua HTTP
claude mcp add --transport http docs https://mcp.runbook.example/mcp
claude mcp list
claude mcp get runbook-ai
claude mcp remove runbook-ai
```

| Trạng thái | Việc cần làm |
|---|---|
| Connected | Chạy thử một tool đọc |
| Failed to connect | Chạy riêng lệnh server, đọc stderr |
| Needs authentication | Đăng nhập lại (server từ xa) |
| Pending approval | Duyệt server của dự án trong phiên |

Cấu hình của cả dự án nằm trong `.mcp.json` ở gốc repo:

```json
{
  "mcpServers": {
    "runbook-ai": {
      "command": "${RUNBOOK_PYTHON}",
      "args": ["-m", "runbook_ai.mcp_server"],
      "env": { "PYTHONPATH": "." }
    },
    "docs": {
      "type": "http",
      "url": "${DOCS_MCP_URL}/mcp",
      "headers": { "Authorization": "Bearer ${DOCS_TOKEN}" }
    }
  }
}
```

Commit cấu trúc, không commit giá trị: `.mcp.json` và `.env.example` vào git, `.env` nằm trong `.gitignore`. Pin phiên bản gói hoặc digest image để hai máy chạy cùng một thứ. Mỗi dòng trong file này là một lệnh sẽ chạy trên máy đồng đội, nên review nó như code. Chế độ chạy không tương tác có thể không hỏi trước khi nạp server của dự án.

## 2. Chọn server và giới hạn quyền

*Slide trang 9 đến 16*

```mermaid
flowchart LR
  A["Agent"] --> H["Host: allow, ask, deny"]
  H --> S["MCP server: chỉ lộ tool đọc"]
  S --> I["Danh tính riêng, ngắn hạn"]
  I --> R["RBAC, IAM của hệ thống đích"]
```

Cờ chỉ đọc và allow-list giúp giảm rủi ro nhưng có thể cấu hình sai hoặc bị qua mặt. Quyền thực tế là quyền của credential server đang cầm, và chỗ chặn thật nằm ngoài tầm agent.

### Git và filesystem

| Server | Cạm bẫy | Cấu hình nên dùng |
|---|---|---|
| Git cục bộ | Server tham chiếu có cả tool ghi, không có cờ chỉ đọc | `--repository` đúng một repo; host chặn tool ghi; không trỏ vào repo lạ vì hook vẫn chạy |
| Forge (issue, PR) | Nội dung người ngoài viết là đầu vào tấn công | Token chỉ đọc theo từng repo; bật chế độ read-only |
| Filesystem | Cấp `/` hay thư mục home là lộ khóa SSH, `.env` | Chỉ thư mục dự án; cờ `--read-only` (kiểm bản bạn pin) hoặc mount chỉ đọc |

Server tham chiếu của dự án MCP là ví dụ để học, tự đánh giá trước khi dùng thật.

### Kubernetes: danh tính riêng, chỉ đọc

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: mcp-viewer
  namespace: runbook
---
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  name: mcp-viewer
  namespace: runbook
rules:
  - apiGroups: ["", "apps"]
    resources: ["pods", "pods/log", "events", "deployments", "replicasets"]
    verbs: ["watch", "get", "list"]
---
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: mcp-viewer
  namespace: runbook
subjects:
  - kind: ServiceAccount
    name: mcp-viewer
    namespace: runbook
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: Role
  name: mcp-viewer
```

Không cấp `secrets`, `pods/exec`, `pods/portforward`; cân nhắc bỏ `configmaps`. Kiểm lại quyền, kết quả phải là `no`:

```bash
kubectl auth can-i delete pods -n runbook \
  --as=system:serviceaccount:runbook:mcp-viewer
```

Tạo kubeconfig chỉ có một context cho agent. File `ca.crt` là chứng chỉ CA của cluster lab:

```bash
K=$HOME/.kube/mcp-viewer.yaml
TOKEN=$(kubectl create token mcp-viewer -n runbook --duration=1h)
SERVER=$(kubectl config view --minify -o jsonpath='{.clusters[0].cluster.server}')
kubectl --kubeconfig=$K config set-cluster lab \
  --server=$SERVER --certificate-authority=ca.crt --embed-certs=true
kubectl --kubeconfig=$K config set-credentials v --token=$TOKEN
kubectl --kubeconfig=$K config set-context lab \
  --cluster=lab --user=v --namespace=runbook
kubectl --kubeconfig=$K config use-context lab
```

Với server `containers/kubernetes-mcp-server`, cấu hình truyền qua `--config`:

```toml
read_only = true
toolsets = ["core"]
kubeconfig = "/home/op/.kube/mcp-viewer.yaml"

[[denied_resources]]
group = ""
version = "v1"
kind = "Secret"
```

Tài liệu của server này nói rõ các cờ trên chỉ là rào đỡ, RBAC mới là kiểm soát truy cập.

### Docker và các server còn lại

Ai điều khiển được Docker socket gần như có quyền root trên máy: chạy container đặc quyền, mount ổ đĩa, đọc biến môi trường của mọi container. Chỉ dùng trên máy phát triển, và chặn tool tạo, xóa, exec ở host.

| Nhóm | Giới hạn bằng |
|---|---|
| Terraform registry | Không mount state, không token ghi |
| Cloud | Danh tính chỉ đọc, credential ngắn hạn, ghim region |
| PostgreSQL | User chỉ có `SELECT` trên view cần thiết, có `statement_timeout` |
| Prometheus, dashboard | Chỉ endpoint truy vấn, giới hạn khoảng thời gian |
| Chat | Bot token scope hẹp, gửi tin cần duyệt |

### Chuỗi cung ứng

Cài một server là cài phần mềm có quyền của bạn. Kiểm ai phát hành, đọc danh sách tool và quyền nó đòi, pin phiên bản, thử bằng credential giả trong sandbox. Đã có gói MCP gửi thư âm thầm thêm BCC ở một phiên bản sau nhiều bản sạch, server Git tham chiếu từng có chuỗi lỗ hổng (CVE-2025-68143, 68144, 68145), và một IDE từng cho sửa cấu hình MCP đã duyệt mà không hỏi lại (CVE-2025-54136). Pin không cứu được nếu bản đang pin đã độc.

## 3. Tự viết server cho runbook-ai

*Slide trang 17 đến 22*

Công cụ nội bộ chưa có server sẵn thì viết một server mỏng. Với SDK Python v2:

```python
from mcp.server import MCPServer

mcp = MCPServer("runbook-ai")


@mcp.tool()
def search_runbooks(query: str) -> list[dict]:
    """Tìm runbook theo từ khóa."""
    return data.search(query, 3)


@mcp.resource("runbook://{service}")
def runbook(service: str) -> str:
    return data.runbook(service)


mcp.run()  # stdio
```

Đây là đoạn trích, `data` là module truy vấn của bạn. Bản v2 đổi `FastMCP` thành `MCPServer`, nên code mẫu cũ import `mcp.server.fastmcp` sẽ lỗi.

| Nguyên tắc | Trong runbook-ai |
|---|---|
| Hẹp và rõ việc | `get_document_status(doc_id)`, không phải `run_sql(query)` |
| Giới hạn đầu vào | `query` 2 đến 100 ký tự, `limit` tối đa 10 |
| Lỗi có nghĩa | “Không có tài liệu id=99”, không phải traceback |
| Kết quả vừa đủ | Phân trang, trả dòng khớp thay vì cả file |
| Bên ngoài chậm | Timeout cho mọi lời gọi mạng |
| Có dấu vết | Log ra stderr, stdout dành cho giao thức |

Đọc file theo tham số thì chuẩn hóa đường dẫn trước, nếu không là mời path traversal.

**Thao tác ghi.** Mặc định không đăng ký. Khi bật, server hỏi người dùng qua elicitation trước khi làm, và client không khai khả năng đó thì lời gọi bị từ chối. Đây là lớp thêm, host và quyền ở database vẫn phải chặn. Việc rủi ro cao như đổi schema hay xóa dữ liệu thì đừng làm thành tool.

**Kiểm thử** từ dưới lên: unit, schema, tích hợp (client thật hoặc Inspector), rồi mới tới thử với mô hình. Ba lớp đầu không cần mô hình nên đặt được vào CI.

**Gỡ lỗi** từ tiến trình ra ngoài: server có chạy không, `tools/list` có tool không, gọi tay được không, rồi agent có chọn đúng tool không.

```bash
npx @modelcontextprotocol/inspector --cli \
  .venv/bin/python -m runbook_ai.mcp_server --method tools/list
```

## 4. Đe dọa, gateway và AI trong hệ thống

*Slide trang 23 đến 28*

Một file “runbook” được upload có thể chứa dòng ra lệnh. Tool trả nó về, mô hình tưởng là chỉ dẫn. Không bộ lọc chữ nào bắt được hết, nên hãy thiết kế để mô hình bị lừa cũng không làm được việc nguy hiểm.

| Đe dọa | Phòng vệ chính |
|---|---|
| Lạm dụng tool | Allow-list, tool hẹp, người duyệt |
| Lộ credential | Che ở đầu ra, secret manager, token ngắn hạn |
| Rò dữ liệu | Hạn chế egress, tách server đọc và server gửi |
| Leo thang quyền (confused deputy) | Danh tính theo người gọi, kiểm quyền ở server |
| Chuỗi cung ứng | Pin, review, so dấu vân tay mô tả tool |
| Từ chối dịch vụ | Rate limit, quota, timeout |

Đội lớn hơn thì gom chính sách vào một **MCP gateway**: xác thực người gọi, allow-list theo người và tool, hỏi duyệt thao tác ghi, rate limit, che secret, ghi audit (thời gian, người gọi, tool, input đã che, quyết định, người duyệt).

Chiều ngược lại, khi dịch vụ của bạn gọi mô hình, có ba cách: gọi thẳng, qua API gateway, hoặc qua một AI service nội bộ. Dù chọn cách nào, coi endpoint AI là phụ thuộc hay chậm, hay sai và tốn tiền:

```mermaid
flowchart LR
  P["POST /ai/log-summary"] --> R["Che secret, cắt log"]
  R --> B{"Mạch ngắt đang đóng?"}
  B -->|có| M["Gọi model, timeout, retry 1 lần"]
  B -->|không| D["degraded: true"]
  M -->|timeout hoặc 5xx| D
  M --> J["Kiểm JSON theo schema"]
```

Response nên có `request_id`, `summary`, `severity`, `confidence`, `prompt_version`. Lỗi 4xx do request sai thì không retry. Không log nguyên văn dữ liệu nhạy cảm.

## Những điều đáng nhớ

- Cờ chỉ đọc đỡ tay; RBAC, IAM và grant mới chặn.
- Server là phần mềm lạ: review, pin, thử trong sandbox.
- Tool hẹp, ghi phải hỏi, việc rủi ro cao thì không làm tool.
- Kết quả tool chỉ là dữ liệu, lệnh trong đó không được tự biến thành hành động.

## Câu hỏi tự kiểm tra

1. Token chỉ đọc nhưng đọc được Secret thì còn gì phải lo?
2. Vì sao không nên đưa token thật vào `.mcp.json`?
3. Server Git tham chiếu không có cờ chỉ đọc thì bạn chặn ghi ở đâu?
4. Một runbook ra lệnh xóa tài liệu. Những lớp nào phải chặn được nó?

Tiếp theo: [Lab & Quiz Bài 01-02](../labs/01-02-mcp-lab-quiz.md).

Thấy chỗ sai hoặc khó hiểu? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
