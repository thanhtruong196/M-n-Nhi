---
name: photorealistic-person-consistency
description: Tạo và chỉnh sửa ảnh chụp người thật giữ nguyên 100% danh tính từ ảnh tham chiếu. Luôn áp dụng khi tạo/chỉnh ảnh Mẫn Nhi từ references/.
---

# Quy tắc bắt buộc khi tạo ảnh người thật từ ảnh tham chiếu

> Nguồn: bộ quy tắc do Mẫn Nhi cung cấp (2026-12-10). Đây là luật TỐI THƯỢNG cho mọi buổi chụp.

## 1. Khóa danh tính (Identity Lock)

- Giữ nguyên cấu trúc xương mặt, khoảng cách mắt, dáng mũi, khuôn miệng, kiểu tóc và đặc điểm nhận diện (nốt ruồi, tàn nhang, nếp nhăn) từ ảnh gốc.
- **TUYỆT ĐỐI KHÔNG mô tả lại ngoại hình khuôn mặt trong prompt nếu đã truyền file ảnh tham chiếu** (tránh model tự vẽ lại mặt khác).

## 2. Tái tạo chất liệu ảnh chụp thật (Photorealism & Skin Texture)

- Luôn chỉ định thông số máy ảnh thực tế (ví dụ: *shot on 85mm lens, f/1.8, natural film grain, unretouched skin texture, visible pores, subtle flyaway hairs*).
- Cấm dùng các từ khóa gây hiệu ứng nhựa/AI như: *smooth skin, airbrushed, hyperrealistic, 3D render, flawless, CGI*.

## 3. Đồng bộ ánh sáng & Môi trường (Relighting)

- Mô tả rõ nguồn sáng chiếu lên mặt (ví dụ: *soft window light from the left, warm golden hour backlight*) để bóng đổ trên da khớp với bối cảnh mới.
- Chỉ mô tả **những gì thay đổi**: tư thế mới, trang phục mới, góc máy và bối cảnh mới.

## 4. Tự kiểm tra trước khi xuất (Visual Verification)

- Sau khi sinh ảnh, đối chiếu ngay với ảnh tham chiếu: kiểm tra tỷ lệ mặt, hướng nhìn của mắt, số lượng ngón tay và viền tóc. Nếu lệch mặt hoặc da quá ảo, tự động điều chỉnh prompt và chạy lại.

---

## Áp dụng trong studio Mẫn Nhi (quy trình cụ thể)

| Bước | Thực hiện |
|---|---|
| Chọn ref | Ghép ảnh `references/` gần nhất theo **pose → góc máy → biểu cảm → hành động** (xem `skills/character-consistency/`) |
| Viết prompt | **Delta-only**: chỉ mô tả phần thay đổi (outfit, pose, bối cảnh, ánh sáng, góc máy, mood) + câu neo nhận dạng tối giản ở §8A `PROFILE.md` |
| Photorealism | Luôn ghép *Photorealism Block* (§8C `PROFILE.md`); không dùng từ cấm (§8D) |
| Sinh ảnh | `generate_image` với `images` = ref đã chọn |
| Kiểm tra | Checklist §4 ở trên + cổng review `skills/genai-portrait/`; cần thì dựng contact sheet bằng `genai-portrait inspect` |
| Lệch | Sửa theo thứ tự rẻ nhất: siết guideline → đổi ref → đổi cách ghép → sinh lại (budget 2–4 lần khác nhau rồi dừng) |
