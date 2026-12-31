# Quy trình brief → UI (P4–P6 + QA)
## P4 · Nền tảng (chưa sửa code)
Viết brief 5 câu (tầng 1) → viết DESIGN.md theo reference đã chọn: màu, kiểu chữ, cỡ chữ, khoảng cách, bố cục, điều cấm → duyệt rồi mới code.
## P5 · Ráp trang
Mobile trước: header, hero một câu, lưới nội dung, footer. Thẻ và nút đủ trạng thái (đang tải, trống, lỗi, thiếu ảnh). Chụp 390 và 1440 px. Giữ dữ liệu thật.
## P6 · Hoàn thiện
Chỉ thêm ảnh/icon ở chỗ giúp hiểu nhanh hơn, ưu tiên ảnh thật. Cuối cùng 1 chuyển động nhẹ, tắt được khi giảm chuyển động. Kiểm tra tương phản, quét khóa, deploy.

## Ảnh AI — 6 bước
Brief (đặt ở đâu, tỉ lệ) → Art direction (phong cách, màu) → Prompt (chủ thể, bố cục) → Generate nhiều bản chọn 1 → Review (tay, chữ, bản quyền) → Optimize (nén, alt text).

## Tầng 9 — Quality checklist
| Kiểm tra | Đạt khi |
|---|---|
| Responsive: 390, 768, 1440 px | Không vỡ, không tràn chữ |
| Accessibility: tương phản, bàn phím | Ai cũng đọc và bấm được |
| Performance: ảnh, tốc độ | Hiện trong 3 giây |
| Security: quét API key/token (Gitleaks) | Không lộ khóa |
| Release | Có link mở được trên máy khác |

## Design QA loop
Review (desktop + mobile) → Comment đúng chỗ kèm ảnh mẫu → Agent sửa rồi tự chụp kiểm → Sign off.
Theo nghiên cứu ds-fidelity: tự chụp màn hình so với reference là cải thiện lớn nhất; file luật chỉ làm sạch code.
