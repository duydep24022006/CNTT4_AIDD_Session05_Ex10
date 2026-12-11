# Phân tích hội thoại và kế hoạch tách việc (Bài 10)

Tài liệu gốc: [`docs/chat-log.md`](./chat-log.md)

## 1. Tách các việc và những điều đã chốt

Từ đoạn hội thoại bị trộn lẫn của Nam và tin nhắn bổ sung của chị Linh, toàn bộ yêu cầu tách thành **3 việc độc lập**:

| Mã việc | Tên việc | Phạm vi tệp dự kiến | Những điều đã chốt (kể cả yêu cầu của chị Linh) |
|---|---|---|---|
| **Việc 1** | Thêm ô tìm theo nội dung ở màn **Lịch của tôi** | `src/MyBookings.jsx`, `src/styles.css` | - Có ô nhập từ khóa tìm theo nội dung (`title`) ở màn `Lịch của tôi`.<br>- Lọc **ngay khi gõ** (không cần bấm nút Tìm).<br>- **Không phân biệt chữ hoa chữ thường** (ví dụ gõ `demo` vẫn khớp `Demo cho khách`).<br>- *(Chị Linh)* Khi có lịch nhưng tìm không ra lịch nào khớp từ khóa thì hiển thị đúng thông báo: **`Không tìm thấy lịch phù hợp`**.<br>- Khi người dùng chưa có lịch nào ngay từ đầu vẫn giữ nguyên trạng thái rỗng ban đầu (`Bạn chưa có lịch đặt phòng nào.`). |
| **Việc 2** | Hiện số lịch mỗi phòng theo ngày chọn được ở màn **Phòng họp** | `server/index.js`, `src/Rooms.jsx`, `src/styles.css` | - Màn `Phòng họp` có ô chọn ngày (`<input type="date">`), ngày mặc định là **`14/12/2026`** (`2026-12-14`) *(Chị Linh)*.<br>- Mỗi thẻ phòng hiển thị số lịch đặt của phòng đó trong ngày đang chọn, tính từ dữ liệu thật ở backend (ví dụ `GET /api/rooms?date=YYYY-MM-DD`).<br>- *(Chị Linh)* **Lịch đã hủy (`cancelled_at IS NOT NULL`) không được đếm.** |
| **Việc 3** | Đổi tiêu đề màn **Đặt phòng** thành **`Đặt phòng mới`** | `src/main.jsx` | - Đổi tiêu đề `TITLES.book` từ `'Đặt phòng họp'` sang `'Đặt phòng mới'`.<br>- Giữ nguyên nhãn nút điều hướng và hoạt động của form đặt phòng. |

---

## 2. So sánh các cách tổ chức hội thoại

| Tiêu chí | Cách 1: Mỗi việc 1 hội thoại riêng (3 hội thoại, xong việc nào kiểm & commit riêng việc đó) | Cách 2: 2 hội thoại theo tầng (Hội thoại 1: Việc 1 + Việc 3 thuần frontend; Hội thoại 2: Việc 2 có backend) | Cách 3: 1 hội thoại làm tuần tự từng việc (chốt & commit từng bước) |
|---|---|---|---|
| **Dễ kiểm** | **Rất cao** — Mỗi phiên chỉ chạm đúng tệp của 1 việc, `git diff` gọn, dễ kiểm từng tiêu chí và chạy build độc lập. | **Khá** — Việc 2 tách riêng tốt, nhưng Hội thoại 1 trộn 2 thay đổi UI khác màn hình nên khi đối chiếu phải kiểm 2 nơi cùng lúc. | **Trung bình** — Về cuối phiên, lịch sử dài dễ làm người kiểm bỏ sót yêu cầu bổ sung giữa chừng (như câu của chị Linh). |
| **Dễ bỏ một việc** | **Rất cao** — Muốn bỏ/hoãn bất kỳ việc nào chỉ cần không mở phiên đó hoặc `git revert` đúng 1 commit sạch. | **Khá** — Dễ bỏ Việc 2, nhưng nếu muốn bỏ riêng Việc 1 hoặc Việc 3 trong Hội thoại 1 phải tách diff thủ công. | **Thấp đến trung bình** — Nếu chưa commit sạch từng bước, các sửa đổi dễ chồng lấn trong working tree. |
| **Số lần phải giải thích lại** | **3 lần** (nhưng mỗi lần rất ngắn, chỉ nêu đúng phạm vi 1 việc dựa theo `docs/handoff.md`). | **2 lần** (ít hơn 1 lần mở phiên, nhưng phiên 1 phải mô tả 2 màn khác nhau). | **1 lần** mở đầu, nhưng khi lẫn việc lại tốn thêm nhiều lượt nhắc lại để agent không làm nhầm. |
| **Nguy cơ lẫn việc** | **Rất thấp** — Ngữ cảnh cô lập hoàn toàn, agent không nhầm giữa các yêu cầu và không bao giờ hỏi *"Bạn muốn làm tiếp phần nào?"*. | **Trung bình** — Có thể lẫn phạm vi giữa màn `Lịch của tôi` và `Đặt phòng` nếu phát sinh sửa thêm. | **Cao** — Giống hệt sự cố trong `chat-log.md`: khi người dùng chen thêm yêu cầu mới, agent mất định hướng trạng thái từng việc. |

### Lựa chọn

Chọn **Cách 1: Mỗi việc 1 hội thoại riêng, hoàn thành -> kiểm thử -> commit riêng rồi mới bàn giao/làm việc tiếp theo**.

**Lý do chọn:**
- Đáp ứng trực tiếp quy tắc nghiệp vụ: *"Mỗi việc phải kiểm và commit riêng được."*
- Tránh triệt để nguyên nhân gốc rễ khiến hội thoại của Nam bị tắc (3 việc đan xen, yêu cầu chị Linh rơi vào giữa chừng).
- Cho phép làm xong và commit sạch **Việc 1** ngay trong đợt này, đồng thời bàn giao rõ ràng **Việc 2** và **Việc 3** qua `docs/handoff.md` để mở 2 hội thoại mới độc lập.

---

## 3. Lời giao cho từng việc (theo Cách 1)

### Lời giao Việc 1 (thực hiện và commit ngay)
> Làm việc trên `starter-booking-app` (thư mục dự án hiện tại). Chỉ làm đúng **1 việc**: thêm ô tìm kiếm theo nội dung ở màn **"Lịch của tôi"** (`src/MyBookings.jsx`, bổ sung CSS nhẹ trong `src/styles.css` nếu cần).
> Yêu cầu cụ thể:
> - Đặt một ô nhập tìm kiếm theo nội dung cuộc họp (`booking.title`) phía trên danh sách lịch (chỉ hiển thị khi người dùng có ít nhất 1 lịch).
> - Lọc ngay khi người dùng gõ, **không phân biệt chữ hoa chữ thường**.
> - Nếu có lịch nhưng không có lịch nào khớp từ khóa tìm kiếm, hiển thị khối `.empty-state` với đúng thông báo: `Không tìm thấy lịch phù hợp`.
> - Không sửa backend, không đụng màn `Phòng họp` và `Đặt phòng`, giữ nguyên chức năng Đổi giờ và Hủy lịch.
> - Chạy `npm run build` để kiểm tra, không commit.

### Lời giao Việc 2 (bàn giao trong `docs/handoff.md`)
> Mở hội thoại mới trên dự án hiện tại sau khi đã có commit của Việc 1. Chỉ làm đúng **1 việc**: hiển thị số lịch đặt của từng phòng trong một ngày chọn được ở màn **"Phòng họp"** (`server/index.js`, `src/Rooms.jsx`, `src/styles.css`).
> Yêu cầu cụ thể:
> - Mở rộng `GET /api/rooms` nhận query `date` (định dạng `YYYY-MM-DD`, ví dụ `?date=2026-12-14`), trả thêm trường `bookingCount` cho từng phòng; **chỉ đếm lịch chưa hủy (`cancelled_at IS NULL`)**. Nếu không truyền `date`, vẫn giữ tương thích API hiện có.
> - Ở màn `Phòng họp`, thêm ô chọn ngày (`<input type="date">`) với giá trị mặc định là **`2026-12-14`** (`14/12/2026`).
> - Khi đổi ngày, gọi lại `GET /api/rooms?date=<ngày>` và hiển thị số lịch tương ứng trên từng thẻ phòng (ví dụ `1 lịch`, `0 lịch`).
> - Không sửa màn `Đặt phòng` và `Lịch của tôi`. Chạy `npm run build`, kiểm thử cả lịch chưa hủy và lịch đã hủy trước khi commit riêng.

### Lời giao Việc 3 (bàn giao trong `docs/handoff.md`)
> Mở hội thoại mới trên dự án hiện tại. Chỉ làm đúng **1 việc**: đổi tiêu đề màn **"Đặt phòng"** (`TITLES.book` trong `src/main.jsx`) từ `'Đặt phòng họp'` thành **`'Đặt phòng mới'`**.
> - Không sửa nhãn nút điều hướng, không sửa `BookingForm.jsx` hay các màn khác.
> - Chạy `npm run build` và mở màn Đặt phòng kiểm tra tiêu đề `<h1>` hiển thị đúng `Đặt phòng mới` trước khi commit riêng.
