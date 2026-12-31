# Cấu trúc một giao diện — 9 tầng
Nguồn: Nghiên Connect #8 (Jack Vĩ, 26/12/2026).

| Nhóm | # | Tầng | Gồm |
|---|---|---|---|
| Nền tảng | 1 | Strategy · Định hướng | Goal, Audience, Key action, Content, Sitemap |
| | 2 | Foundations · Luật gốc | Color, Typeface, Typography, Spacing, Shape, Elevation, Iconography |
| | 3 | Layout · Bố cục | Breakpoint, Page shell, Container, Section, Grid, Stack |
| Ráp trang | 4 | Components · Linh kiện | Button, Input, Tag, Card, Navigation, Modal… |
| | 5 | Sections · Khối | Header, Hero, Features, Social proof, FAQ, CTA, Footer |
| | 6 | Pages · Trang | Home, Listing, Detail, Contact, 404 |
| Hoàn thiện | 7 | Visual assets | Photo, Screenshot, Illustration, AI imagery, Texture |
| | 8 | Motion | Feedback, State, Transition, Scroll, Ambient |
| | 9 | Quality | Responsive, Accessibility, Performance, Security, Release |

Tầng 2–4 = design system, viết trong DESIGN.md.

## Tầng 1 — 5 câu phải trả lời trước khi code
1. Goal: làm trang này để được gì?
2. Audience: ai xem, xem bằng thiết bị gì?
3. Key action: xem xong bấm vào đâu? (1 hành động chính)
4. Content: có nội dung thật nào? (ảnh, số, sản phẩm, lời khách)
5. Sitemap: vậy cần những trang nào?

Ví dụ: News Radar → đọc tin nhanh / người theo dõi Bitcoin / mở bài gốc / tin + nguồn + lý do AI giữ / danh sách + chi tiết.

## Tầng 5 — mỗi khối trả lời 1 câu của người xem
Header: tôi đang ở đâu? · Hero: đây là gì? · Features: giúp gì cho tôi? · Social proof: tin được không? · FAQ: còn lo gì? · CTA: giờ bấm đâu? · Footer: cần thì liên hệ ai?
Khối không trả lời câu nào → bỏ.

## Tầng 8 — Motion
Thêm CUỐI CÙNG, 1 chuyển động nhẹ, tôn trọng `prefers-reduced-motion`.
