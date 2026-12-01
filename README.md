# NATO FC V2.1 — Cloudflare D1, truy cập trực tiếp
Giữ nguyên giao diện chia đội, thành viên, lịch sử và thống kê. Không có mã đội, đăng nhập hoặc phân quyền. Mở website sẽ tự tải dữ liệu D1. Bấm Tải dữ liệu mới nhất để cập nhật; thay đổi được lưu lên D1. Cơ chế revision ngăn ghi đè khi hai người cùng sửa.

**Cảnh báo:** mọi người biết URL đều có thể đọc, sửa và xóa dữ liệu. Kiểm tra Origin không phải cơ chế xác thực. Nên sao lưu JSON định kỳ và không lưu thông tin nhạy cảm.

## Nếu đã triển khai V2
Giữ nguyên database_id và tên Worker trong wrangler.toml của bản đang chạy. Chép worker.js và public/index.html mới đè lên bản cũ. Chạy `npx wrangler deploy`. Không cần tạo lại D1 hoặc xóa dữ liệu. Secret CLUB_CODE cũ không còn được dùng.

## Nếu chưa triển khai
1. Cài Node.js LTS, mở Terminal trong thư mục này.
2. `npx wrangler login`
3. `npx wrangler d1 create nato-fc-db`
4. Điền database_id vào wrangler.toml.
5. `npx wrangler d1 execute nato-fc-db --remote --file=schema.sql`
6. `npx wrangler deploy`
7. Mở URL workers.dev trả về và chia sẻ cho đội. Không mở index.html trực tiếp.

## Chuyển dữ liệu V1
Xuất JSON từ trình duyệt V1 cũ, sau đó vào Lịch sử & thống kê của V2.1 và nhập bản sao lưu. Thao tác thay thế toàn bộ dữ liệu chung; sao lưu D1 trước khi nhập nếu đã có dữ liệu. Nút Xuất dữ liệu V1 chỉ đọc localStorage trên cùng tên miền.

## Kiểm tra
Mở hai trình duyệt, thêm cầu thủ trên A, tải dữ liệu mới nhất trên B. Thử chia đội, lưu kết quả, kiểm tra lịch sử trên B. Chưa kiểm thử trên Cloudflare thật.
# natofc
