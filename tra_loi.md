# Trả lời bài C1: Việc đến hạn hôm nay

## Chỉ ra từng dòng sai của diff và hậu quả

### 1. Dòng 2: `+  const today = now.toISOString().slice(0, 10);`
- **Lỗi và hậu quả:** Hàm dùng `toISOString()` nên lấy ngày theo múi giờ UTC thay vì giờ máy (`todayLocal(now)`). Ở múi giờ Việt Nam (UTC+7), từ 00:00 đến 06:59 sáng (ví dụ 06:30 ngày 08/12/2026), ngày UTC vẫn chậm hơn 1 ngày (`2026-12-07`), khiến mục hiển thị nhầm việc của ngày hôm qua (`T2, T5`) thay vì việc hôm nay (`T4, T6`).

### 2. Dòng 3: `+  return tasks.filter(t => t.due === today);`
- **Lỗi và hậu quả:** Điều kiện lọc chỉ so sánh `t.due === today` mà bỏ sót điều kiện việc chưa hoàn thành (`!t.done`). Do đó, các việc đã làm xong nhưng có hạn trùng hôm nay (như `T5` ngày 07/12 hay `T3` ngày 06/12) vẫn bị liệt kê sai vào mục "Hôm nay cần xong".

---

## Cách sửa đã áp dụng trong `starter/script.js`
- Thay `now.toISOString().slice(0, 10)` bằng `todayLocal(now)` để luôn lấy đúng ngày hiện tại theo giờ máy ở mọi múi giờ.
- Thêm điều kiện `!t.done` vào `filter` (`t.due === today && !t.done`) để chỉ giữ lại các việc chưa xong.
