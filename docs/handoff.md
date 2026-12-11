# Tài liệu bàn giao (Handoff) — Hai việc còn lại

## 1. Trạng thái hiện tại của dự án
- **Cơ sở mã nguồn:** Dự án `starter-booking-app` (React + Vite ở cổng `5190`, Node HTTP + SQLite ở cổng `5191`).
- **Việc đã hoàn thành và commit riêng:**
  - **Việc 1:** Đã thêm ô tìm kiếm theo nội dung (`title`) ở màn **Lịch của tôi** (`src/MyBookings.jsx`, `src/styles.css`): lọc ngay khi gõ, không phân biệt chữ hoa chữ thường, hiển thị đúng `"Không tìm thấy lịch phù hợp"` khi không khớp, giữ nguyên Đổi giờ / Hủy lịch và `npm run build` đạt.
- **Cách tổ chức tiếp theo:** Mở **mỗi việc 1 hội thoại mới**, hoàn thành, kiểm thử trên trình duyệt và **commit riêng từng việc** trước khi chuyển sang việc còn lại.

---

## 2. Việc cần làm tiếp #1 (Việc 2): Hiện số lịch mỗi phòng theo ngày ở màn "Phòng họp"

### Yêu cầu đã chốt (bao gồm yêu cầu của chị Linh)
- Màn **Phòng họp** có ô chọn ngày (`<input type="date">`), **ngày mặc định là `14/12/2026` (`2026-12-14`)**.
- Mỗi thẻ phòng hiển thị số lịch đặt của phòng đó trong ngày đang chọn (dữ liệu thật từ SQLite, không hardcode).
- **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm.**
- Khi người dùng đổi ngày, số lịch trên từng thẻ phòng tự cập nhật.

### Phạm vi tệp được phép sửa
- `server/index.js`: Mở rộng `GET /api/rooms` hỗ trợ query `?date=YYYY-MM-DD`, trả thêm trường `bookingCount` (dùng `LEFT JOIN bookings b ON b.room_id = r.id AND b.date = ? AND b.cancelled_at IS NULL` + `GROUP BY r.id`). Giữ tương thích nếu không truyền `date`.
- `src/Rooms.jsx`: Thêm state `selectedDate` mặc định `'2026-12-14'`, gọi `GET /api/rooms?date=${selectedDate}`, hiển thị ô chọn ngày và số lịch trên từng thẻ phòng.
- `src/styles.css`: Thêm CSS gọn cho thanh chọn ngày/nhãn số lịch bằng đúng biến màu sẵn có (`--primary`, `--border`, `--muted`, `--bg`).

### Không chạm vào
- Không sửa `src/MyBookings.jsx`, `src/BookingForm.jsx`, `src/main.jsx`, `server/db.js`.

### Lời giao gợi ý cho hội thoại mới
```text
Chỉ làm đúng 1 việc: hiển thị số lịch của mỗi phòng theo ngày chọn được ở màn "Phòng họp" (server/index.js, src/Rooms.jsx, src/styles.css).
- Backend: mở rộng GET /api/rooms hỗ trợ query ?date=YYYY-MM-DD, trả thêm bookingCount cho mỗi phòng, CHỈ đếm các bản ghi có cancelled_at IS NULL.
- Frontend: thêm ô chọn ngày <input type="date"> ở đầu màn Phòng họp, mặc định 2026-12-14 (14/12/2026). Mỗi thẻ phòng hiện số lịch trong ngày đang chọn (ví dụ "1 lịch", "0 lịch").
- Không sửa màn Đặt phòng, màn Lịch của tôi hay schema DB. Chạy npm run build, không commit.
```

### Cách kiểm tra trước khi commit
1. Xóa `server/data.db` và chạy lại server để có dữ liệu mẫu ban đầu:
   - Ngày mặc định `2026-12-14`: Phòng Sen = **1 lịch**, Phòng Trúc = **1 lịch**, Phòng Mai = **0 lịch**.
   - Đổi sang `2026-12-15`: Phòng Sen = **0 lịch**, Phòng Trúc = **0 lịch**, Phòng Mai = **1 lịch**.
2. Sang màn **Lịch của tôi**, hủy lịch `Họp nhóm tuần` (Phòng Sen, `2026-12-14`), quay lại màn **Phòng họp**: Phòng Sen ngày `2026-12-14` phải giảm về **0 lịch**.
3. Chạy `npm run build` không lỗi và commit riêng với thông điệp ví dụ: `feat(rooms): hien so lich dat moi phong theo ngay`.

---

## 3. Việc cần làm tiếp #2 (Việc 3): Đổi tiêu đề màn "Đặt phòng"

### Yêu cầu đã chốt
- Đổi tiêu đề hiển thị (`<h1>`) của màn Đặt phòng thành **`Đặt phòng mới`** (hiện đang là `'Đặt phòng họp'`).

### Phạm vi tệp được phép sửa
- `src/main.jsx`: Đổi `TITLES.book` từ `'Đặt phòng họp'` thành `'Đặt phòng mới'`.

### Không chạm vào
- Không sửa nhãn nút điều hướng `"Đặt phòng"` trên `app-nav` (trừ khi có yêu cầu mới).
- Không sửa `src/BookingForm.jsx`, `src/Rooms.jsx`, `src/MyBookings.jsx`, `server/*`.

### Lời giao gợi ý cho hội thoại mới
```text
Chỉ làm đúng 1 việc: trong src/main.jsx, đổi tiêu đề TITLES.book của màn Đặt phòng từ "Đặt phòng họp" thành "Đặt phòng mới". Không sửa bất kỳ tệp hay thành phần nào khác. Chạy npm run build để kiểm tra, không commit.
```

### Cách kiểm tra trước khi commit
1. Mở web ở `http://localhost:5190`, bấm nút **Đặt phòng** trên thanh điều hướng.
2. Kiểm tra tiêu đề `<h1>` hiển thị đúng **`Đặt phòng mới`**, form đặt phòng vẫn đặt được bình thường.
3. Kiểm tra `git diff` chỉ thay đổi đúng 1 dòng trong `src/main.jsx`, chạy `npm run build` không lỗi, rồi commit riêng với thông điệp ví dụ: `chore(book): doi tieu de man dat phong thanh Dat phong moi`.
