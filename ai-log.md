# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào |
|---|---|---|---|
| 1 | Sửa màn "Phòng họp" (`ex05/app/src/Rooms.jsx`) theo `docs/design/` và `GET /api/rooms`: (1) Phạm vi: chỉ dựng danh sách phòng (tên, sức chứa) và nút "Đặt phòng này", bấm đặt ở phòng nào thì form chọn sẵn phòng đó; (2) Nguồn dữ liệu: lấy hoàn toàn từ `GET /api/rooms`, xóa mảng `ROOMS` cứng; (3) Khi mâu thuẫn: ưu tiên dữ liệu API thật và quy tắc nghiệp vụ thay vì mockup; (4) Không dựng: ảnh phòng và số "lịch hôm nay" từ mockup. | Agent đã sửa `ex05/app/src/Rooms.jsx` gọi `GET /api/rooms`, bỏ dữ liệu mockup (`ROOMS`, ảnh, số lịch hôm nay), giữ lại danh sách phòng + nút "Đặt phòng này" và chạy `npm run build` thành công. | Mở `http://localhost:5190/` qua browser subagent, kiểm tra 3 phòng thật (`Phòng Sen`, `Phòng Trúc`, `Phòng Mai`) và bấm "Đặt phòng này" ở từng phòng để xác nhận form chọn sẵn đúng phòng. |

## 2. Một chỗ agent làm lệch hoặc làm thiếu

- Lệch gì: Không có chỗ lệch sau khi sửa. Trước khi sửa, `Rooms.jsx` dùng mảng `ROOMS` cứng từ mockup (6 phòng giả, có ảnh và số lịch hôm nay), nên bấm đặt `Phòng Điều Hành` (id 4) bị lệch với dữ liệu thật từ `GET /api/rooms` (chỉ có 3 phòng id 1–3).
- Phát hiện bằng cách nào: Mở web tại `http://localhost:5190/`, đối chiếu với `GET /api/rooms` và đọc `ex05/app/src/Rooms.jsx`.
- Đã xử lý và kiểm lại ra sao: Giao lại với lời giao đủ 4 ý (màn & tài liệu, phạm vi, nguồn dữ liệu, ưu tiên khi mâu thuẫn + phần không dựng), chạy `npm run build` và kiểm tra trực tiếp từng phòng trên trình duyệt (lưu ảnh tại `evidence/before-rooms.png`, `evidence/after-rooms.png`, `evidence/after-booking-preselect.png`).
