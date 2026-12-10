---
name: genai-portrait
description: Chụp & hậu kỳ chân dung kiểu nhiếp ảnh gia — giữ identity, mạch lạc quang học, review bằng mắt, mask/alpha, ngân sách retry. Dùng cho mọi ảnh chân dung Mẫn Nhi cần edit (đổi nền, relight, chỉnh trang phục…) hoặc cần so sánh candidate.
---

# GenAI Portrait — Tư duy nhiếp ảnh gia cho mọi bức chân dung

> Nguồn: [grapeot/genai_portrait_skill](https://github.com/grapeot/genai_portrait_skill) (MIT).
> CLI `genai-portrait` đã cài sẵn trong sandbox (`~/.local/bin/genai-portrait`): `inspect` (contact sheet) &
> `apply-alpha` dùng được offline; `edit` cần API key Gemini/OpenAI — trong studio này phần sinh ảnh chạy qua
> công cụ generate ảnh tích hợp, CLI chỉ hỗ trợ so sánh/hậu kỳ.

## Mục tiêu

Bức cuối phải: đúng ý Nhi · **vẫn chắc chắn là cùng một người** (trừ khi yêu cầu đổi người) · trông như **một tấm ảnh chụp thật sự**, không phải nhân vật dán vào pixel đã sửa.

**Tiêu chí chốt: identity preservation + mạch lạc nhiếp ảnh, KHÔNG phải "prompt đẹp" hay style ấn tượng.**

## Tiêu chí nghiệm thu (đủ hết mới giao)

- Thay đổi được yêu cầu hiện rõ.
- Subject vẫn là cùng một người với ref nguồn.
- Chi tiết nhận dạng ổn định (trừ khi được yêu cầu đổi): geometry mặt, mắt, lông mày, mũi, miệng, hàm, tai, tóc/đường chân tóc, biểu cảm, pose, geometry body, trang phục, chữ trên ảnh.
- Ánh sáng **một khối**: hướng key light, độ mềm, độ cao, fill ratio, độ sáng nền, nhiệt màu, rim light, tông da, phản xạ vải, phối cảnh, DOF, crop, viền — phải cùng một câu chuyện vật lý.
- Low-key = cấu trúc sáng–bóng **cục bộ**, không phải tối lùm toàn cục. Vùng mặt bắt sáng vẫn đủ sáng, vùng bóng tối tự nhiên.
- Không artifact: lỗ chân lông giả, loang da, da sáp, texture HDR, gọng kính méo, mắt lệch, tai hỏng, chữ vỡ, halo quanh tóc, viền phát sáng, đường ghép nền.
- Tóc tơi & viền bán trong suốt hòa tự nhiên vào nền đích.
- **Đã so sánh bằng mắt** ảnh cuối với ảnh nguồn + ít nhất một candidate bị loại (trừ khi one-shot rõ ràng là đủ).

## Review kiểu nhiếp ảnh

Xem ảnh ở kích thước thường + zoom: mặt, mắt, tóc (đường chân tóc, viền), tai, miệng, hàm, chữ trên đồ, viền nền. Hỏi: *"Cảnh này chụp thật được thế không?"* — kiểm tra hướng nguồn sáng, catchlight, liên tục bóng, tách subject–nền, spill màu, rolloff highlight, da & vải có phản ứng cùng môi trường không.

**Candidate đẹp nhất chưa chắc thắng** — ưu tiên identity + độ tin nhiếp ảnh hơn style mạnh.

## Kỹ thuật prompt khi ghép nhiều ảnh tham chiếu

Ảnh **đầu tiên** phải được tuyên bố trong prompt là **nguồn duy nhất** cho identity & geometry:

```
Use IMAGE 1 as the sole authoritative source for identity, facial geometry, expression,
eyes, eyebrows, nose, mouth, jaw, ears, hairstyle, skin, body, clothing, pose, and crop.
Use IMAGE 2 only as a lighting/environment reference.
```

Ảnh tham chiếu khác chỉ được đóng góp **đúng thuộc tính được chỉ định** (ánh sáng/màu/nền) — không trộn mặt.

## Lỗi đã biết (nhớ mặt để né)

- **Edit lặp tích tụ texture da giả** (lỗ chân lông, loang, grain bẩn kiểu HDR) → đừng edit tiếp candidate đó; **quay về ảnh gốc sạch nhất**.
- **Model "đổi người"**: ra kết quả bóng bẩy nhưng là *anh em* của Nhi chứ không phải Nhi → candidate đó FAIL kể cả khi đẹp.
- **Trộn identity** khi ghép nhiều ảnh → ảnh identity phải là authority duy nhất.
- **Mask viền tóc:** mask cứng ăn mất tóc tơi; feather rộng tạo halo → inspect viền trên nền đích thật; chọn matting/backing-plate/sinh lại theo lỗi thấy được.

## Ngân sách retry & dừng

- Retry **từ ảnh gốc** khi: identity drift · texture da nhựa · méo chi tiết · viền nhiễm bẩn.
- **Siết prompt** khi identity ổn mà thay đổi yêu cầu quá yếu.
- Đổi chiến lược sau khi cùng một loại lỗi lặp.
- Ngân sách mặc định: **2–4 lần thử khác biệt thực chất**; nhiều hơn chỉ khi đang test giả thuyết mới. Dừng khi best candidate pass — sửa thêm sẽ đánh đổi identity lấy style.

## Riêng tư

Ảnh chân dung thật của Nhi là dữ liệu riêng tư. Không đăng/commit payload API, prompt riêng tư, hay đường dẫn tuyệt đối ra nơi công khai. (`shoots/` là thư mục làm việc; chỉ ảnh được chốt mới commit.)
