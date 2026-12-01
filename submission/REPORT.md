# Báo cáo Day 16 · Triển khai chatbot trên cloud

## Lượt chạy

| Trường | Giá trị |
| --- | --- |
| Cloud và cách triển khai | AWS CLI và CloudFormation, chạy chatbot trên ECS Fargate |
| Tên lab và Region | `day16-binh-aws`, `us-east-1` (N. Virginia) |
| Release, provider và model | `v1`, `gemini`, `gemini-3.5-flash-lite` |
| Image digest | `sha256:b8ef4cf8bfa9ff3c1daeb53d0ea5d4e348249f37845b65882b1c2919e3a78b91` |

## Deploy và kiểm chứng API

Chạy `./aws/lab.sh deploy v1` từ thư mục gốc repo trong Ubuntu/WSL. CloudFormation cập nhật stack thành công, image được đẩy lên Amazon ECR và dịch vụ ECS Fargate hoàn tất triển khai.

```text
Successfully created/updated stack - day16-binh-aws
Deployed v1 (sha256:b8ef4cf8bfa9ff3c1daeb53d0ea5d4e348249f37845b65882b1c2919e3a78b91). Run aws/lab.sh endpoint to get the task URL.
```

Chạy `./aws/lab.sh verify`. Các request `GET /healthz`, `GET /version` và `POST /chat` trả HTTP `200`. Chatbot trả lời bằng tiếng Việt và phản hồi có mã request để đối chiếu log.

```text
DAY16_SMOKE {"status":"ok","version":"v1","model":"gemini-3.5-flash-lite","provider":"gemini","request_id":"3ef1edc4987f4a629d480b12d75d014e","reply":"Theo ghi chú Day 16, các bước triển khai chatbot trên cloud gồm:\n\n1. **Đóng gói và lưu trữ Image**: Đóng gói ứng dụng thành container image và lưu trữ vào kho lưu trữ (như **AWS ECR** hoặc **GCP Artifact Registry**).\n2. **Triển khai và Vận hành Dịch vụ**: Chạy container trên nền tảng cloud (ví dụ: **AWS ECS với Fargate** hoặc **GCP Cloud Run**).\n3. **Theo dõi (Logging)**: Thu thập log của ứng dụng (qua **CloudWatch** hoặc **Cloud Logging**).\n4. **Quản lý Bảo mật (Secrets)**: Cung cấp các thông tin xác thực/API key khi container khởi động, đồng thời giữ giá trị của chúng tách biệt hoàn toàn khỏi image và log."}
```

## Đối chiếu log

Chạy `./aws/lab.sh logs` để đọc CloudWatch Logs. Sự kiện `chat_ok` lúc `2026-12-01T16:36:42.645Z` có cùng `request_id` và release `v1` với phản hồi API. Log ghi nhận độ trễ `3912 ms` và `3` lượt gọi công cụ.

```text
chat_ok request_id=3ef1edc4987f4a629d480b12d75d014e version=v1 latency_ms=3912 tool_calls=3
```

## Danh tính, đường request và secret

- **Danh tính triển khai.** Phiên đăng nhập AWS CLI trong Ubuntu/WSL dùng profile `day16-personal` với danh tính chủ tài khoản AWS. Phiên này điều khiển CloudFormation, đẩy image lên ECR và cấu hình tham số chứa key.
- **Danh tính runtime.** CloudFormation tạo ECS task execution role riêng. ECS dùng role này khi khởi động task để kéo image từ ECR, gửi log vào CloudWatch và đọc đúng tham số SSM chứa key.
- **Đường request.** `verify` tìm địa chỉ IPv4 công cộng của task ECS đang healthy và gọi HTTP đến container trên cổng `8080`. Security group giới hạn kết nối đến theo IPv4 `/32` của máy chạy `verify`. Container gọi Gemini qua HTTPS và gửi log ứng dụng vào CloudWatch.
- **Nơi lưu key.** Script lấy Gemini API key từ `.env` và ghi vào AWS Systems Manager Parameter Store dưới dạng `SecureString`. Task definition tham chiếu ARN của tham số. Khi task khởi động, ECS đọc giá trị và đưa vào biến `LLM_API_KEY` trong container.

## Dọn tài nguyên

Đã chạy lệnh dưới đây trong thư mục gốc repo để thu hồi tài nguyên của lab `day16-binh-aws` tại `us-east-1`.

```bash
./aws/lab.sh destroy
```

Script chờ CloudFormation xóa stack rồi kiểm tra việc thu hồi các tham số SSM do lab tạo. Terminal xác nhận thu hồi thành công.

```text
cleanup_ok lab=day16-binh-aws
```

## Phần tự chọn hoặc lỗi còn gặp

Lần deploy đầu gặp lỗi Buildx `unable to prepare context` khi đọc thư mục `app` qua đường dẫn Windows. Lần chạy lại đã build image, cập nhật cùng stack và vượt qua kiểm chứng API. Lượt chạy ghi nhận release `v1`.

