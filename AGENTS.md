# AGENTS.md — UI Reference Repo
Mục đích: biến brief ngôn ngữ tự nhiên của khách thành UI chất lượng, không "AI slop".

## Thứ tự đọc (bắt buộc)
1. `foundations/01-cau-truc-9-tang.md` — khung 9 tầng, trả lời 5 câu Strategy TRƯỚC khi vẽ.
2. `foundations/02-chong-ai-slop.md` — reject list. Vi phạm = làm lại.
3. `foundations/03-tu-vung.md` — gọi đúng tên pattern khi lên kế hoạch.
4. `foundations/04-bo-cuc-va-trang.md` — chọn grid + công thức trang theo ngành.
5. `catalog.json` → chọn 1 reference chính + tối đa 1 phụ theo ngành/vibe/tông màu; block trong `components/` có thể ghép từ nhiều mẫu nhưng luôn dùng tokens của mẫu chính.
6. Viết `DESIGN.md` của dự án theo `foundations/06-design-md-template.md`. KHÔNG chép logo, tên, màu nhận diện của reference — học cách chọn, rồi tự chọn.
7. Dựng theo `foundations/05-quy-trinh.md` (mobile trước, đủ trạng thái).
8. QA: chạy `foundations/07-checklist.md`, chụp 375 / 768 / 1440 px, so với screenshot reference, sửa, chụp lại.

Dùng như skill: xem `SKILL.md` (cài cả repo làm plugin skill).

## Ưu tiên khi luật đá nhau
Brief khách > Reject list (02) > DESIGN.md dự án > Reference > Thư viện mặc định.

## Khi nào phải hỏi lại khách
Thiếu Goal hoặc Key action; không có nội dung thật (ảnh, số liệu, sản phẩm); khách nêu thương hiệu có màu/logo riêng mà chưa gửi.

## Stack mặc định
React + Tailwind v4 + shadcn/ui, icon Lucide HOẶC Phosphor (không trộn). Thư viện khác: tra `libraries/links.json` theo tầng.
