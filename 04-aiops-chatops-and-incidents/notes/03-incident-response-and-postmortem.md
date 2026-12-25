# Ứng phó sự cố, runbook và postmortem

[Slide PDF](../slides/03-incident-response-and-postmortem.pdf) | [Lab & Quiz](../labs/01-03-aiops-incident-lab-quiz.md) | [Mục lục Module](../README.md)

Bản đọc nhanh của Bài 03, dùng lại incident của Bài 01 và phân quyền của Bài 02.

## Từ cảnh báo tới đúng người

*Slide trang 3 đến 8*

Ứng phó gồm bốn pha: phát hiện, phân loại, giảm thiểu, học lại. Sự cố mẫu ở đây là embedding chậm làm worker tụt lại, hàng đợi của runbook-ai dài ra và tài liệu mới chưa tra cứu được.

Máy làm phân loại tốt vì việc này lặp lại: bỏ cảnh báo trùng, gắn thêm ngữ cảnh, gợi ý mức độ, gọi đúng người trực.

| Mức | Ví dụ | Phản ứng |
|---|---|---|
| SEV1 | Đội đang cứu sự cố khác mà không tra cứu được | Page ngay, cử người điều phối |
| SEV2 | Tra cứu rất chậm hoặc mất tài liệu | Page người trực |
| SEV3 | Tài liệu mới lâu xuất hiện | Xử lý trong giờ làm |
| SEV4 | Lỗi vặt có đường vòng | Tạo ticket |

Đây chỉ là ma trận mẫu. Đội bạn chốt ngưỡng riêng và ghi vào Git trước khi cần tới.

Sự cố lớn cần tách vai: người điều phối, người sửa, người thông tin. Tin đầu tiên nên cho biết chuyện gì, từ khi nào, ai bị ảnh hưởng, đã đo được gì, vừa đổi gì và ai đang giữ. Người vào sau đọc timeline thay vì hỏi lại người đang gõ lệnh.

## Duyệt một hành động

*Slide trang 9 đến 13*

Một đề xuất đủ để duyệt có giả thuyết, bằng chứng, điều chưa kiểm, việc sẽ làm, cách hoàn tác và phạm vi ảnh hưởng.

```text
Giả thuyết: dịch vụ embedding chậm
Bằng chứng: embed p95 từ 0,3s lên 3,0s lúc 14:00
Đề xuất: chuyển worker sang embedding dự phòng
Hoàn tác: tắt cờ
Phạm vi: chỉ worker
```

Năm câu nên tự hỏi:

1. Hoàn tác được không, đã thử chưa?
2. Bằng chứng có số và giờ cụ thể không?
3. Ảnh hưởng lan tới đâu?
4. Độ tin cậy được đo hay chỉ là mô hình tự ghi?
5. Trước đây đã có lần nào làm vậy chưa?

> [!WARNING]
> Không hoàn tác được, bằng chứng mâu thuẫn, hoặc sự cố chưa từng gặp: ngừng làm theo gợi ý và để người quyết.

Phần tự động phải có trần: danh sách hành động cho phép, giới hạn số worker, số lần mỗi giờ, và đường leo thang khi chạm trần.

## Runbook chạy được

*Slide trang 14 đến 18*

Mỗi bước trong `runbook.json` khai báo điều kiện trước, hành động, điều kiện sau và cách hoàn tác.

```json
{
  "id": "use-fallback",
  "write": true,
  "action": {"name": "use_fallback", "args": [true]},
  "undo": {"name": "use_fallback", "args": [false]},
  "pre": [{"metric": "embed_p95", "op": ">", "value": 1.0}],
  "post": [{"metric": "embed_p95", "op": "<", "value": 1.0}]
}
```

```mermaid
flowchart LR
  P[Tiền kiểm] --> A[Chờ duyệt]
  A --> R[Kiểm lại]
  R --> X[Thực thi]
  X --> V{Hậu kiểm đạt?}
  V -- đạt --> N[Bước sau]
  V -- không --> U[Hoàn tác và leo thang]
```

- Kiểm lại sau khi duyệt, vì trong lúc chờ tình hình có thể đã khác.
- Lệnh chạy không lỗi chưa phải thành công. Phải đo lại triệu chứng.
- Engine mặc định dry-run. Chạy thật cần `--execute` và duyệt từng bước ghi.
- Chỉ hoàn tác bước vừa hỏng, bước đã qua hậu kiểm thì giữ.

**Mitigated** nghĩa là người dùng đã bớt đau. **Resolved** nghĩa là nguyên nhân đã sửa và các biện pháp tạm đã gỡ.

Rollback có giới hạn: cờ bật quên tắt, image cũ không đọc được dữ liệu mới, cột đã xoá không quay lại, email đã gửi thì không thu về được. Hãy thử hoàn tác ở lab trước khi gắn nhãn "hoàn tác được".

### Ba lần chạy đáng thử

| Lần chạy | Điều bạn quan sát |
|---|---|
| `python3 engine.py` | Kế hoạch và cách hoàn tác, không có gì thay đổi |
| `python3 engine.py --execute` | Hỏi duyệt từng bước ghi, hàng đợi giảm dần |
| `python3 engine.py --execute --fallback-bad` | Hậu kiểm rớt, engine hoàn tác rồi leo thang |

Lần thứ ba đáng giá nhất. Một runbook chỉ được thử khi mọi thứ suôn sẻ thì bạn chưa biết nó cư xử ra sao đúng lúc cần. Hãy tập cả nhánh từ chối duyệt: gõ `n` và kiểm rằng không có hành động nào chạy.

## Học sau sự cố

*Slide trang 19 đến 26*

Postmortem không đổ lỗi hỏi vì sao hệ thống để chuyện đó xảy ra. Nội dung gồm tóm tắt, ảnh hưởng, timeline, nguyên nhân, bài học và action item.

Máy gom mốc giờ từ cảnh báo, audit và kênh chat rất nhanh. Phần nguyên nhân thì nó dễ viết trôi chảy mà thiếu chứng cứ. Đánh dấu rõ chỗ suy đoán, để trống có chủ ý, mở lại nguồn của các mốc quan trọng và che dữ liệu nhạy cảm.

| Action item mơ hồ | Action item làm được |
|---|---|
| Theo dõi tốt hơn | Cảnh báo khi hàng đợi vượt 100 và còn tăng, có người chủ trì, hạn hai tuần |
| Xem lại embedding | Thêm timeout và đường dự phòng, tiêm lỗi chậm để kiểm |

Bài học đi về ba nơi: runbook, ngưỡng cảnh báo, service catalog.

### Tự chủ tăng dần

Bắt đầu từ agent chỉ tóm tắt, rồi đề xuất, rồi chạy sau khi được duyệt, cuối cùng mới tự chạy vài việc hẹp và đảo ngược được. Mỗi bậc cần số liệu: đề xuất có được duyệt không, sau đó sự cố hết hay phải leo thang. Người trực vẫn phải tập xử lý bằng tay để không lệ thuộc.

### Mở đầu một bản postmortem

```markdown
## Tóm tắt
Dịch vụ embedding chậm làm tài liệu mới không tra cứu được trong một khoảng thời gian.

## Timeline
- 14:04 cảnh báo độ trễ embedding
- 14:07 cảnh báo hàng đợi

## Chưa rõ
- [SUY ĐOÁN] Vì sao dịch vụ embedding chậm
```

Ghi giờ kèm nguồn của nó. Mốc lấy từ trí nhớ sau vài ngày thường lệch, còn audit log và lịch sử cảnh báo thì không.

## Những điều đáng nhớ

- Phân loại sớm và nói rõ ai giữ vai nào.
- Duyệt dựa trên bằng chứng, phạm vi và đường quay lại.
- Hậu kiểm mới cho biết hành động có tác dụng.
- Postmortem dẫn tới việc cụ thể, có chủ, có hạn.

## Câu hỏi tự kiểm tra

1. Vì sao độ tin cậy cao không đủ để tự động xoá dữ liệu?
2. Hàng đợi đang giảm sau khi chuyển dự phòng, đã đóng incident được chưa?
3. Trong bản nháp postmortem của bạn, câu nào chưa có nguồn?

Tiếp theo: [Lab & Quiz Bài 01-03](../labs/01-03-aiops-incident-lab-quiz.md). Thấy chỗ chưa đúng, bạn [mở issue](https://github.com/VietHungPham17/AI-for-DevOps-Materials/issues).
