# Bài 01: Kiến trúc và giao thức MCP

[Slide PDF](../slides/01-mcp-architecture.pdf) | [Lab & Quiz](../labs/01-02-mcp-lab-quiz.md) | [Mục lục Module](../README.md)

Coding agent đọc được code trong repo, nhưng sự cố thì nằm ở cluster, database, pipeline. Model Context Protocol (MCP) là đường chuẩn để agent chạm vào những nơi đó. Bài này trả lời ba câu: ai quyết định, cái gì đi qua đường truyền, và hỏng thì nhìn ở đâu.

Nội dung theo đặc tả MCP bản `2026-07-28`, kèm những gì bạn còn gặp ở server và client đời trước.

## 1. Vì sao cần một giao thức

*Slide trang 3 đến 8*

Không có chuẩn chung, mỗi cặp ứng dụng và công cụ là một tích hợp riêng: 3 ứng dụng với 4 công cụ là 12 tích hợp. Mỗi tích hợp tự nghĩ cách xác thực, mô tả tham số và báo lỗi. Có MCP thì còn 3 client và 4 server, và thêm một ứng dụng chỉ cần nó nói được MCP.

MCP là chuẩn mở dựa trên JSON-RPC 2.0, từ cuối 2025 thuộc Agentic AI Foundation dưới Linux Foundation.

| Dễ hiểu nhầm | Thực tế |
|---|---|
| MCP thay thế REST API | MCP server thường gọi chính REST API đó |
| MCP là framework agent | Lập kế hoạch và chọn tool là việc của host và mô hình |
| Server tự quyết gọi gì | Server chỉ công bố khả năng rồi trả lời khi được gọi |
| Cắm vào là an toàn | Thực thi bảo mật là việc của host, server và người vận hành |

Với function calling, bạn khai tool ngay trong code ứng dụng. Host vẫn dùng function calling để đưa tool cho mô hình, còn MCP chuẩn hóa phần phía sau: tool định nghĩa ở server, host hỏi `tools/list` lúc chạy, và host nào hỗ trợ MCP đều dùng lại được.

Nếu đã có REST API, hãy giữ nguyên và viết một MCP server mỏng phía trước, chỉ lộ những việc bạn thật sự muốn agent làm. Một trăm endpoint không nên thành một trăm tool.

## 2. Kiến trúc và đường truyền

*Slide trang 9 đến 16*

```mermaid
flowchart LR
  subgraph H["Host: ứng dụng AI"]
    M["Mô hình và vòng lặp agent"]
    C1["Client 1"]
    C2["Client 2"]
  end
  C1 <-->|stdio| S1["Server git"]
  C2 <-->|HTTP| S2["Server tài liệu từ xa"]
```

- **Host** là ứng dụng bạn đang dùng. Nó giữ mô hình, phần hỏi duyệt, credential và allow-list.
- **Client** là thành phần trong host, mỗi client nối đúng một server.
- **Server** công bố khả năng và trả lời. Nó có vòng đời riêng: tiến trình con, daemon trên máy hoặc dịch vụ từ xa.

Coi mọi server như plugin chưa đáng tin. Hỏi người dùng trước khi nạp server mới và trước thao tác có tác dụng phụ; không đưa thừa biến môi trường; tắt được tool không cần.

> [!NOTE]
> Hai server không nối nhau vẫn gây hại cho nhau được. Mô hình đọc mô tả tool và kết quả của tất cả cùng một lúc, nên một server độc hại có thể viết chỉ dẫn để mô hình gọi tool của server khác.

Giao thức có hai tầng. Tầng dữ liệu là JSON-RPC: **request** (có `id`, cần trả lời), **response** (`result` hoặc `error`) và **notification** (không có `id`). Tầng vận chuyển có hai lựa chọn:

| Câu hỏi | stdio | Streamable HTTP |
|---|---|---|
| Server chạy ở đâu | Máy của bạn, do host mở | Dịch vụ cả đội truy cập |
| Xác thực | Quyền của user, biến môi trường | OAuth 2.1 hoặc token |
| Trạng thái chung, khởi động tốn kém | Kém phù hợp | Phù hợp |
| Audit tập trung | Phải gom log từng máy | Ghi tại một chỗ |
| Rủi ro chính | Tiến trình có toàn quyền của user | Cửa mạng mới: auth, TLS, Origin |

HTTP kèm SSE kiểu hai endpoint đã lỗi thời từ bản `2025-03-26`. Với Streamable HTTP, request mang header `MCP-Protocol-Version`, `Mcp-Method`, `Mcp-Name` và chúng phải khớp với body. Server phải kiểm `Origin`; chạy cục bộ thì chỉ nghe `127.0.0.1`.

Credential ở lại máy không có nghĩa dữ liệu ở lại máy: kết quả tool vẫn được gửi tới nhà cung cấp mô hình.

## 3. Ba primitive

*Slide trang 17 đến 22*

| Primitive | Ai kích hoạt | Dùng cho | Method |
|---|---|---|---|
| Tool | Mô hình | Hàm thực thi, có thể có tác dụng phụ | `tools/list`, `tools/call` |
| Resource | Ứng dụng | Dữ liệu chỉ đọc có URI | `resources/list`, `resources/read` |
| Prompt | Người dùng | Mẫu câu lệnh có tham số | `prompts/list`, `prompts/get` |

**Mô tả tool là giao diện dành cho mô hình.** Đặt tên có động từ và danh từ (`get_pod_logs`), nói rõ khi nào nên gọi, khai `required`, giá trị mặc định và giới hạn trên. Cờ `readOnlyHint` chỉ là lời server tự khai.

Một phần tử trong kết quả `tools/list` trông như sau:

```json
{
  "name": "search_runbooks",
  "description": "Tìm runbook theo từ khóa. Gọi khi cần cách xử lý một triệu chứng.",
  "inputSchema": {
    "type": "object",
    "properties": {
      "query": { "type": "string", "minLength": 2 },
      "limit": { "type": "integer", "default": 3, "maximum": 10 }
    },
    "required": ["query"]
  }
}
```

**Hai loại lỗi.** Không đọc được request hoặc không biết tool: lỗi giao thức trong trường `error`. Tool đã chạy nhưng thất bại: trả `result` với `isError: true` kèm thông báo, để mô hình đổi tham số rồi gọi lại. Một số SDK trả cả “không có tool này” dưới dạng `isError`, nên client cần xử lý cả hai.

**Resource** được định danh bằng URI do server đặt, ví dụ `runbook://worker`. Kết quả có `ttlMs` và `cacheScope` để client biết được cache thế nào. Muốn theo dõi thay đổi thì mở `subscriptions/listen`.

**Prompt** đóng gói quy trình của người hiểu hệ thống, ví dụ `diagnose_ingestion`. Sửa một chỗ, mọi host nhận bản mới, nên hãy review nó như code.

## 4. Vòng đời và quyền điều khiển

*Slide trang 23 đến 29*

Đến bản `2025-11-25`, client mở phiên bằng `initialize` rồi `notifications/initialized`. Bản `2026-07-28` bỏ cả hai và không còn phiên. Mỗi request tự khai phiên bản, thông tin client và khả năng trong `_meta`; `server/discover` cho biết server hỗ trợ gì. Cần nhớ giữa các lần gọi thì server cấp một handle trong kết quả và nhận lại nó như tham số, và vẫn phải kiểm quyền trên handle đó.

Server và client đời trước vẫn còn nhiều. Client đời mới gửi `server/discover` trước; nhận lỗi lạ hoặc im lặng quá timeout thì lùi về `initialize`.

```mermaid
sequenceDiagram
  participant C as Client trong host
  participant S as Server
  C->>S: tools/call (id 1)
  S-->>C: input_required + inputRequests
  Note over C: hỏi người dùng
  C->>S: tools/call (id 2) + inputResponses
  S-->>C: complete
```

`requestState` đi qua tay client, nên server phải ký hoặc mã hóa nếu nó ảnh hưởng tới quyền.

Roots, Sampling và Logging đã bị đánh dấu lỗi thời, còn chạy trong thời gian chuyển tiếp ít nhất mười hai tháng. `ping` và `resources/subscribe` đã bị gỡ.

Quanh giao thức lõi còn có **Tasks** (extension cho tác vụ chạy lâu), **MCP Registry** (còn preview, có tên ở đó không có nghĩa là mã đã được kiểm), **A2A** (agent giao việc cho agent) và **MCP gateway** (một cửa đứng trước nhiều server).

## Những điều đáng nhớ

- Host giữ quyền đồng ý, credential và allow-list.
- Tool do mô hình gọi, resource do ứng dụng nạp, prompt do người chọn.
- Bản mới không có phiên; đời trước thì có.
- Mô tả tool và kết quả tool đều là đầu vào không tin cậy.

## Câu hỏi tự kiểm tra

1. Vì sao MCP không thay thế REST API của bạn?
2. Server cần giữ một index lớn cho cả đội thì chọn transport nào, và thêm rủi ro gì?
3. Tool nhận tham số vượt giới hạn thì nên trả lỗi theo cách nào?
4. Không còn phiên thì server nhớ trạng thái giữa hai lần gọi bằng cách nào?

Tiếp theo: [Bài 02: MCP server cho DevOps](02-mcp-servers-for-devops.md).

Thấy chỗ sai hoặc khó hiểu? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues) nhé.
