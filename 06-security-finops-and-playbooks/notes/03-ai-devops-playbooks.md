# Quy trình, prompt và playbook AI cho DevOps

[Slide PDF](../slides/03-ai-devops-playbooks.pdf) | [Lab & Quiz](../labs/01-03-security-finops-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 03, kèm thư viện prompt đầy đủ.

## Dùng AI mà vẫn giỏi lên

*Slide trang 3 đến 8*

Với việc mới, tự làm một lần cho hiểu cơ chế rồi mới để AI tăng tốc. Không giải thích được đầu ra trong hai câu thì chưa merge. **Luật để thực thi, AI để phân tích và đề xuất.**

| Vai | AI làm | Bạn kiểm soát |
|---|---|---|
| Gia sư | Giải thích, chỉ chỗ sai | Bạn viết, AI góp ý |
| Đồng kỹ sư | Sinh code, IaC, test | Cổng kiểm rồi duyệt |
| Agent được điều phối | Gọi tool nhiều bước | Duyệt mọi tác dụng phụ |

Mức trưởng thành: L0 thủ công, L1 hỏi đáp rời, L2 đã nối tool, L3 có kiểm soát, L4 tự chạy có giám sát. Trước khi giao việc hỏi ba câu: bạn biết AI dễ sai chỗ nào không, kết quả đảo ngược được không, bạn giải thích được không.

## Luồng đầu cuối

*Slide trang 9 đến 13*

```mermaid
flowchart LR
  C[Code] --> S[CI, scan] --> D[Deploy] --> O[Observe] --> R[RCA] --> B[Chat ops] --> P[Postmortem]
  P -.-> C
```

Bốn luồng hay gặp: ra dịch vụ mới, xử lý sự cố, review bảo mật, tối ưu chi phí. Với coding agent: ngữ cảnh ngắn, nêu ràng buộc trước, xin kế hoạch, duyệt, thực thi, đọc diff; đổi việc thì mở phiên mới.

Một playbook tốt trả lời năm câu: khi nào dùng, các bước, cổng ở đâu, đầu ra là gì, bẫy nào hay gặp.

## Sáu playbook

*Slide trang 14 đến 21*

| Playbook | Các bước | Cổng không được bỏ | Bẫy |
|---|---|---|---|
| RCA | Ghi nhận, tự đoán, AI đối chiếu, kiểm chứng, sửa nhỏ, postmortem | Người kiểm giả thuyết | Đóng incident theo lời AI |
| IaC | AI sinh, lint, scan, policy, AI giải thích, đọc plan, gate chi phí | Đọc plan | CI xanh là merge |
| Chẩn đoán MCP | Phạm vi, chỉ đọc, tóm tắt, đề xuất, thực thi, xác nhận | Chỉ đọc khi chẩn đoán | Cấp quyền ghi từ đầu |
| Sự cố qua chat | Alert, tóm tắt, hỏi trạng thái, đề xuất, yêu cầu, duyệt, audit | Người thứ hai cho production | Lệnh chạy không xác nhận |
| Phát hành LLM | Eval, guard vào, guard ra, gateway, quan sát, go/no-go | Eval đạt | Tin bản demo |
| Chi phí | Ước tính, ngưỡng, trần, phát hiện, tối ưu | Trần cứng | Chỉ xem hoá đơn cuối tháng |

Tác dụng phụ không đảo ngược được thì luôn có người quyết.

## Thư viện prompt

*Slide trang 23 đến 24*

Khuôn chung: bối cảnh, việc, ràng buộc, cách làm, đầu ra. Thay phần trong `<...>`. Nhãn rủi ro: **[đọc]** dùng thoải mái, **[sửa]** phải qua cổng kiểm và review, **[prod]** người duyệt từng hành động.

> [!WARNING]
> Dán log, plan hay dữ liệu chi phí vào công cụ bên ngoài là gửi dữ liệu đi. Che khoá, tên khách hàng và địa chỉ nội bộ trước.

### Coding agent

**[đọc] Làm quen repo lạ**

```text
Chỉ đọc, chưa sửa gì. Mô tả kiến trúc repo này: entrypoint,
luồng dữ liệu, biến môi trường bắt buộc. Chỉ ra 3 chỗ dễ hỏng
nhất nếu sửa mà không hiểu, kèm đường dẫn file.
```

**[sửa] Kế hoạch rồi mới code**

```text
Việc cần làm: <mô tả kết quả>.
Ràng buộc: giữ phong cách hiện có, không thêm dependency,
có test. Nêu kế hoạch và file sẽ đụng, CHỜ tôi duyệt rồi mới sửa.
```

**[sửa] Sửa bug theo giả thuyết**

```text
Triệu chứng: <mô tả>. Cách tái hiện: <lệnh>. Log: <dán, đã che>.
Đừng vá vội. Nêu 3 giả thuyết theo khả năng và cách kiểm từng cái.
Sau khi tôi xác nhận, đề xuất sửa nhỏ nhất kèm test hồi quy.
```

**[đọc] Giải thích PR cho người review**

```text
Giải thích diff này cho reviewer: đổi gì, vì sao, rủi ro,
chỗ cần test kỹ và 3 câu nên hỏi tác giả.
Phần nào bạn suy đoán thì đánh dấu là suy đoán.
```

**[sửa] Refactor theo bước**

```text
Refactor <file hoặc hàm> để <mục tiêu>. Không đổi hành vi.
Chia thành các bước, mỗi bước chạy test được và hoàn tác được.
Dừng sau mỗi bước để tôi xem diff.
```

**[sửa] Viết test cho code cũ**

```text
Viết test cho <module>: đường đi đúng, 3 ca biên, 1 ca lỗi.
Không sửa code đang test. Chỗ nào khó test thì nói vì sao.
```

**[sửa] Soạn tệp hướng dẫn agent**

```text
Đọc repo và đề xuất nội dung AGENTS.md: lệnh build, test, lint,
quy ước, và những việc không được làm. Tối đa 40 dòng.
Chỉ ghi điều kiểm được từ repo.
```

### MCP và chẩn đoán

**[đọc] Thiết kế cấu hình MCP**

```text
Tôi cần nối agent với <danh sách hệ thống> qua MCP.
Với mỗi server nêu: quyền tối thiểu, secret cần, tool nào có
tác dụng phụ và cách tắt nó. Ưu tiên chỉ đọc.
```

**[đọc] Chẩn đoán cụm chỉ đọc**

```text
Chỉ dùng tool đọc. Trong namespace <ns>: liệt kê pod không Ready,
kèm event và 20 dòng log cuối. Nhóm theo triệu chứng, nêu 3 khả
năng và lệnh đọc để phân biệt. KHÔNG restart, scale hay sửa gì.
```

**[đọc] Khám phá metric**

```text
Tìm metric liên quan tới <độ trễ, lỗi, độ bão hoà> của <service>.
Đề xuất 3 truy vấn PromQL, giải thích từng cái. Chỉ dùng metric
có thật; không thấy thì nói không thấy.
```

**[sửa] Viết một MCP tool nhỏ**

```text
Viết MCP server Python có một tool <tên> để <chức năng>.
Schema vào ra rõ, kiểm tham số, chỉ đọc. Kèm test và cách thử.
Nêu mọi tác dụng phụ có thể có.
```

**[đọc] Gỡ lỗi kết nối MCP**

```text
Server <tên> không hiện tool trong client. Đưa checklist theo thứ
tự khả năng cao trước: file cấu hình, lệnh khởi động, transport,
biến môi trường, log. Mỗi mục kèm cách kiểm.
```

### IaC và CI/CD

**[sửa] Sinh Terraform có ràng buộc**

```text
Viết Terraform cho <hạ tầng>. Ràng buộc: tag <danh sách>, không
secret trong code, có variables và outputs, ghim phiên bản provider.
Liệt kê giả định và finding bạn đoán scanner sẽ báo.
```

**[đọc] Giải thích finding**

```text
Scanner báo: <dán>. Với mỗi mục: rủi ro thật trong bối cảnh
<mô tả>, mức ưu tiên, sửa nhỏ nhất. Cái nào có thể báo nhầm thì
nêu lý do và cách tôi kiểm. Không đề xuất tắt rule.
```

**[sửa] Viết policy**

```text
Viết policy Rego chặn: <quy tắc>. Kèm test cho một ca đạt và
hai ca trượt. Thông báo lỗi phải nói cách sửa.
```

**[sửa] Sinh pipeline**

```text
Viết workflow CI: lint, test, build, scan, ước tính chi phí,
chờ người duyệt, deploy. Quyền tối thiểu cho token, ghim action
theo commit. Nêu chỗ tôi phải cấu hình secret hoặc OIDC.
```

**[prod] Soát trước khi apply**

```text
Đây là terraform plan: <dán, đã che>. Đóng vai reviewer khó tính:
liệt kê tài nguyên bị xoá hoặc thay thế, quyền hoặc cổng mở rộng,
chi phí có thể tăng, và việc tôi phải xác nhận trước khi apply.
```

### Quan sát và sự cố

**[đọc] RCA có kỷ luật**

```text
Sự cố: <triệu chứng, thời điểm, service>. Tôi đoán: <giả thuyết>.
Dữ liệu: <metric, log, deploy>. Đừng kết luận. Xếp 3 giả thuyết,
mỗi cái kèm bằng chứng, dữ liệu bác bỏ nó và truy vấn nên chạy.
```

**[đọc] Tóm tắt log nhiễu**

```text
Đây là log quanh thời điểm sự cố: <dán, đã che>.
Nhóm theo mẫu, dựng timeline, chỉ dòng bất thường đầu tiên.
Trích nguyên dòng làm bằng chứng, không diễn giải thêm.
```

**[sửa] Cảnh báo theo burn rate**

```text
SLO: <mục tiêu> cho <service>. Viết luật cảnh báo nhiều cửa sổ
theo burn rate, giải thích ngưỡng và for. Kèm test cho luật.
```

**[sửa] Soạn runbook cho bot**

```text
Viết runbook cho sự cố <tên>. Mỗi bước ghi hành động, câu lệnh,
kết quả kỳ vọng, hậu kiểm, cách hoàn tác, khi nào chuyển cấp.
Đánh dấu bước nào cần người duyệt.
```

**[prod] Thêm lệnh vận hành cho bot**

```text
Tôi muốn bot chạy <lệnh>. Thiết kế schema tham số có giới hạn,
bước xác nhận gắn đúng tham số, người được duyệt, audit log và
rollback. Mặc định là từ chối.
```

### Bảo mật và chi phí

**[sửa] Viết ca red team**

```text
Ứng dụng của tôi: <mô tả, nguồn dữ liệu, tool>. Viết ca test phòng
thủ cho injection trực tiếp, gián tiếp, rò dữ liệu, quá quyền.
Dùng dữ liệu giả. Mỗi ca nêu điều kiện đạt kiểm được bằng code.
```

**[đọc] Thiết kế guardrail nhiều lớp**

```text
Luồng: <mô tả>. Đề xuất chốt chặn ở đầu vào, đầu ra và trước
tool. Phân biệt chốt xác định và chốt xác suất, nêu độ trễ, chi
phí, và điều gì xảy ra khi một chốt lỗi.
```

**[sửa] Cấu hình gateway theo đội**

```text
Thiết kế khoá, ngân sách, rate limit và fallback cho các đội
<danh sách>. Ghi rõ điều gì bị từ chối khi hết hạn mức và ai
được nâng hạn mức. Không đặt khoá thật trong file.
```

**[đọc] Phân tích spike chi phí**

```text
Dữ liệu chi phí: <dán, đã che>. Spike do khoá, tính năng, model
nào? Request nhiều hơn hay to hơn? Đề xuất 3 cách giảm, mỗi cách
kèm rủi ro chất lượng và cách đo.
```

### Đội nhóm

**[đọc] Chuẩn hoá prompt của đội**

```text
Tạo mẫu prompt cho việc <loại>: bối cảnh bắt buộc, điều cấm,
định dạng đầu ra, và một ví dụ tốt. Đủ ngắn để người mới dùng
được ngay.
```

**[đọc] Đánh giá mức sẵn sàng**

```text
Đây là quy trình <tên> của đội: <mô tả>. Đánh giá trước khi đưa
agent vào: cổng kiểm, audit, rollback, người duyệt. Thiếu gì,
rủi ro ra sao, làm gì trước tiên.
```

**[sửa] Viết ADR**

```text
Viết ADR cho quyết định <quyết định>: bối cảnh, phương án đã cân
nhắc, quyết định, hệ quả, số đo để xem lại và ngày xem lại.
Không bịa số liệu; chỗ thiếu thì để trống.
```

### Câu chèn thêm

```text
Không chắc thì nói không chắc và liệt kê điều tôi cần kiểm.
```

```text
Nêu các giả định bạn đang dùng trước khi trả lời.
```

```text
Đưa thay đổi nhỏ nhất, đảo ngược được, kèm cách rollback.
```

```text
Cho hai phương án và cái giá của từng cái, chọn một và nói vì sao.
```

```text
Làm bản tối giản chạy được đã. Đừng thêm thứ tôi chưa yêu cầu.
```

## Đưa vào đội

*Slide trang 22 đến 29*

| Chặng | Trọng tâm | Kiểm được bằng |
|---|---|---|
| Tuần 1 đến 4 | Nền tảng | Tệp ngữ cảnh, MCP chỉ đọc, cổng lint và scan trên PR |
| Tuần 5 đến 8 | Vận hành, guardrail | Cảnh báo burn rate, postmortem đã kiểm, bộ eval |
| Tuần 9 đến 12 | Đo lường | Trần chi phí, số trước và sau, checklist production |

Pilot một playbook trên một repo, đặt guardrail, đo, chuẩn hoá, rồi mới mở rộng. Đo lead time, tần suất deploy, tỉ lệ deploy lỗi, thời gian phục hồi, thời gian review, chi phí mỗi 1000 request, tỉ lệ đạt eval.

Tự chấm 0 đến 4 (chưa làm, cần hướng dẫn, tự làm được, vững có kiểm soát, dạy được người khác) theo ba nhóm: nền tảng (mục tiêu 4), AI-native và đang lên (mục tiêu 3). Học theo chỗ hổng.

Sẵn sàng production:

- [ ] Quyền tối thiểu, dữ liệu lọc theo đội, red team đạt
- [ ] Timeout, đường lùi khi nhà cung cấp lỗi, rollback đã thử
- [ ] Metric, log, chi phí theo tính năng, cảnh báo có người nhận
- [ ] Ngân sách, trần cứng, giới hạn vòng agent
- [ ] Chủ tính năng, audit, cách tắt

## Những điều đáng nhớ

1. Hiểu trước, tăng tốc sau.
2. Luật thực thi, AI đề xuất.
3. Playbook phải có cổng và đầu ra.
4. Pilot, đo, rồi mới mở rộng.

## Câu hỏi tự kiểm tra

1. Playbook nào đội bạn cần nhất, cổng nào trong đó đang thiếu?
2. Lần gần nhất bạn debug một sự cố không nhờ AI là khi nào?
3. Số nền nào bạn phải ghi trước khi bật công cụ mới?

Tiếp theo: [Lab & Quiz Module 6](../labs/01-03-security-finops-lab-quiz.md).

Thấy chỗ chưa đúng? Bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
