# Bố cục, khối và trang
## Chọn grid
| Câu hỏi | Grid | Dùng cho |
|---|---|---|
| Một ý, một hình? | Split (chia đôi) | Giới thiệu sản phẩm, hero |
| Các món ngang hàng? | Equal grid | Danh sách tin, sản phẩm |
| Có món quan trọng hơn? | Bento | Tính năng, số liệu (đừng dùng khi mọi món ngang hàng) |
| Ảnh cao thấp lẫn lộn? | Masonry | Thư viện ảnh, tác phẩm (đừng dùng khi cần đọc theo thứ tự) |

Container: full width cho ảnh/video/tường nội dung; fixed width cho chữ, bài viết, form.

## Công thức trang
- Home: Header → Hero → Features → Social proof → CTA → Footer
- Listing: Header → Bộ lọc → Bài nổi bật → Danh sách → Footer (1 bài nổi bật, còn lại nhỏ; thẻ có ảnh, ngày, chuyên mục)
- Detail/Article: Header → Tiêu đề + meta (tác giả, ngày) → cột chữ hẹp, ảnh lớn, mục lục → Bài liên quan → Footer
- Contact: Form (tên, email, nội dung) + kênh trực tiếp + địa chỉ/bản đồ/giờ + xác nhận sau khi gửi
- 404: Header → nút về trang chủ → Footer

## Theo ngành
| Ngành | Component riêng | Section riêng | Page riêng |
|---|---|---|---|
| Shop online | Chọn size, giỏ hàng | Khách đánh giá | Thanh toán |
| Báo, blog | Thẻ bài, tác giả | Bài nổi bật | Bài viết, chuyên mục |
| Sàn giao dịch | Biểu đồ, ô đặt lệnh | Bảng giá | Nạp rút, lịch sử lệnh |
| App AI | Khung chat | Thử ngay | Phòng chat, lịch sử |

## Component library tối thiểu
Actions (Button, Link, Menu) · Inputs (Text field, Select, Checkbox) · Display (Card, Tag, Avatar, Table) · Navigation (Navbar, Tabs, Breadcrumb, Pagination) · Feedback (Toast, Alert, Modal, Loading).
