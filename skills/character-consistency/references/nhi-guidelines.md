# Corrective Guidelines — Mẫn Nhi (bậc 1, kèm mọi prompt)

> Kỷ luật bậc 1: **chỉ thêm dòng mới khi một lỗi lặp lại** trong sinh ảnh. Các dòng dưới đây củng cố
> đặc điểm nhận dạng quan trọng (được phép giữ thường trực). Không mô tả style/khuôn mặt cả cục ở đây.

## Dòng nhận dạng (ghép cuối prompt khi CÓ ref ảnh)

```
Keep every identity detail exactly as in the reference photos. The beauty mark stays below her LEFT eye only. Grey-brown contact lenses. Wispy see-through bangs and hairline unchanged. Lower lip fuller than upper lip.
```

## Dòng cho ảnh TOÀN THÂN / bán thân

```
Same slim toned body as the reference: long legs, narrow waist with soft abs, natural hands with five fingers each.
```

## Dòng ngăn artifact hay gặp (thêm khi cần, không nhồi sẵn)

- Ngón tay dị dạng → `natural hands, five fingers each, relaxed fingers`
- Thừa tay / tay thứ 3 (đã xảy ra 2026-12) → `exactly two arms and two hands in total, no extra limbs`
- Nốt ruồi nhân bản (đã xảy ra 2026-12) → `exactly ONE beauty mark below her LEFT eye only, no other marks or moles anywhere on the face`
- Tay áo/bow lệch phom (đã xảy ra 2026-12) → soi riêng tay áo + nơ + cổ váy ở MỌI shot; đối chiếu với ảnh ĐÃ DUYỆT gần nhất, đừng so với trí nhớ
- Mất hàng móc-cúc (đã xảy ra 2026-12) → checklist váy bắt buộc đủ 5 chi tiết: tay áo / nơ / cổ bèo / HÀNG MÓC-CÚC dọc thân / tầng bèo váy
- Da nhựa/ảnh ảo → xem §8D `PROFILE.md` (danh sách từ cấm) + §8C (camera spec)
- Viền tóc halo → `fine hair edges blending naturally into the background, no halo`
- Đổi mặt kiểu "anh em" (sibling face) → siết delta-only + đổi ref gần pose hơn

## Ngưỡng cập nhật

- Lỗi cũ hết lặp → **xóa** dòng guideline đó (giữ prompt nhẹ).
- Thay đổi bất di bất dịch (vd. đổi vị trí nốt ruồi) → không sửa ở đây, sửa `PROFILE.md` §10 khi Nhi yêu cầu rõ ràng.
