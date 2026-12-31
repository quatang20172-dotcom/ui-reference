# Checklist tự kiểm tra trước khi giao (bắt buộc, chạy bằng máy khi có thể)
1. **Tương phản**: chữ thường ≥ 4.5:1, chữ lớn/nút ≥ 3:1 (axe-core hoặc APCA). Không chữ tối trên nền cam/ảnh, không chữ trắng trên vàng.
2. **Không tràn ngang**: `document.documentElement.scrollWidth <= innerWidth` ở 320, 375, 768, 1440 px. Băng chữ/marquee một dòng, không bị kẹt khung.
3. **Lớp phủ đóng đúng**: menu, drawer, modal đóng khi bấm ra ngoài, bấm Esc, và trả focus về nút mở. Không modal chồng modal quá 2 lớp.
4. **Đủ trạng thái**: mỗi nút có hover/focus ring/disabled/loading; mỗi danh sách có loading (skeleton khớp hình), trống, lỗi, thiếu ảnh. Ảnh có khung tỉ lệ cố định (không nhảy trang).
5. **Đúng hệ**: chỉ dùng màu/chữ/radius trong tokens.css; một bộ icon có nhãn; không nội dung bịa (số liệu, đánh giá) ngoài sample-data; không lộ API key (Gitleaks).

Sau đó: chụp 375 + 1440 px, đặt cạnh ảnh trong `screenshots/` của reference, sửa chỗ lệch, chụp lại.
