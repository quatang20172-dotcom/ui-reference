# Chống AI slop — Reject list
## 3 nguyên nhân gốc trông "giống AI"
1. Câu sáo — nói gì cũng đúng, không nói gì cụ thể.
2. Màu mặc định — kem + cam, tím-neon, gradient tím xanh.
3. Không có ảnh thật — không thấy sản phẩm/tác phẩm.

## 10 lỗi cấm (kèm cách sửa)
| # | Lỗi | Sửa |
|---|---|---|
| 1 | Viền trái nhiều màu trên card/hàng | Bỏ viền, để hàng phẳng |
| 2 | Chữ thừa, câu lặp lại nhãn (placeholder nhắc lại label) | Xóa |
| 3 | Modal trong modal | Một lớp là đủ |
| 4 | Nút chung chung ("OK", "Submit", "Tìm hiểu thêm") | Nói đúng việc: "Gửi bài" |
| 5 | Làm xong là dừng | Tự phê bình rồi xóa bớt |
| 6 | Badge khắp nơi | Chỉ cho việc cần chú ý |
| 7 | Ảnh tải làm trang nhảy | Giữ sẵn chỗ (aspect-ratio) |
| 8 | Chỉ chữ "View" bấm được | Cho bấm cả hàng/thẻ |
| 9 | Tự đoán luồng | Xem app/site thật trước khi dựng |
| 10 | Loading lộn xộn | Một skeleton, khớp hình nội dung |

## Sai → đúng
- Một nút chính mỗi nhóm.
- Radius nhất quán toàn hệ.
- Tương phản đủ đọc (WCAG AA / APCA).
- Nhãn nút nói rõ việc, không emoji ("OK 🚀" ✗ → "Chạy pipeline" ✓).

## Iconography
Một bộ (Phosphor hoặc Lucide), cùng độ dày nét và cỡ, icon luôn kèm nhãn, không dùng emoji làm icon.

## Trạng thái component bắt buộc
Default · Hover · Focus (focus ring) · Loading · Disabled. Với dữ liệu: loading, empty, error, thiếu ảnh.

## Cấm thêm (từ thực nghiệm repo)
Gradient tím, glassmorphism vô cớ, glow, `transition: all`, nhiều thẻ giống hệt nhau, số liệu bịa.
