# KT02-PTUDPT · Đề 03 — Số hóa hồ sơ

Bài kiểm tra số 2, học phần Phát triển ứng dụng phân tán. Dự án dùng C# và .NET 10.

## Bước 1 · Khởi tạo solution

Mở `KT02-PTUDPT.sln` trong Visual Studio 2026. Từ thư mục chứa solution, chạy các lệnh sau trong Terminal để kiểm tra cấu trúc và biên dịch.

```powershell
dotnet sln KT02-PTUDPT.sln list
dotnet build KT02-PTUDPT.sln
```

| Thư mục | Vai trò dự kiến |
| --- | --- |
| `Client/` | Ứng dụng console gửi mã hồ sơ và số trang, sau đó hiển thị mã phiếu. |
| `Server/` | Dịch vụ gRPC tiếp nhận yêu cầu và gửi phiếu đến RabbitMQ. |
| `Server/Services/` | Nơi triển khai lớp dịch vụ gRPC. |
| `Worker/` | Ứng dụng console nhận và xử lý phiếu độc lập. |
| `Shared/` | Chứa tệp hợp đồng `scan.proto` dùng chung cho Client và Server. |

Ở bước này, cả ba project chỉ in tên khi chạy. Bạn chưa cần khởi động RabbitMQ.

Bước tiếp theo là định nghĩa RPC `QueueScan` cùng các thông điệp yêu cầu và phản hồi trong `Shared/scan.proto`.
