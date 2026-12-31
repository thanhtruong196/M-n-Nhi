---
name: character-consistency
description: Giữ nhân vật (Mẫn Nhi) "on-model" qua mọi lần tạo/chỉnh ảnh — tỷ lệ mặt, màu mắt, nốt ruồi, kiểu tóc, body, thần thái. Dùng cho mọi yêu cầu tạo ảnh có mặt Mẫn Nhi, đặc biệt khi ảnh bị drift (lệch mặt) hoặc cần quy trình dataset/atlas.
---

# Character Consistency — Giữ nhân vật đúng "model"

> Nguồn cảm hứng: [GenielabsOpenSource/style-consistency-ai](https://github.com/GenielabsOpenSource/style-consistency-ai)
> (PolyForm NC 1.0 — kỹ thuật được chắt lọc & diễn đạt lại cho studio này, không sao chép nguyên văn).

Hai nguyên tắc chi phối mọi thứ:

1. **Sửa đơn giản nhất trước.** Có một *thang* kỹ thuật từ 1 dòng guideline đến fine-tune. Luôn bắt đầu ở bậc thấp nhất có thể giải quyết vấn đề, chỉ nâng bậc khi bậc dưới demonstrably thất bại.
2. **Edit nhỏ nhất có thể.** Model giữ danh tính tốt nhất khi ref đã gần đích và prompt chỉ nói phần **delta** (điều thay đổi). Mọi kỹ thuật trong thang đều nhằm thu nhỏ thứ model phải "tự bịa".

## Thang 5 bậc (chi tiết: `references/consistency-ladder.md`)

| # | Bậc | Khi nào dùng | Trạng thái studio |
|---|---|---|---|
| 1 | **Corrective guidelines** | Lỗi lặp đi lặp lại (ngón tay, nốt ruồi, màu lens…) | ✅ Đang dùng — `references/nhi-guidelines.md` |
| 2 | **Reference / atlas** | Có ảnh gốc, danh tính drift rộng | ✅ Đang dùng — `references/` + closest-ref selection |
| 3 | **Dataset system** | Sản xuất nhiều pose/góc/biểu cảm | ✅ 12 ảnh = dataset nền; tag theo bảng §7 `PROFILE.md` |
| 4 | **Pipeline & routing** | Danh tính ok nhưng sập trong bối cảnh phức tạp | 🟡 Khi cần: tách 2 giai đoạn (đứng một mình trên nền trung tính → mới thêm bối cảnh) |
| 5 | **Post-process / training** | Lỗi cụ thể vẫn lặp sau bậc 1–4 | 🔴 Chỉ khi thật sự cần |

## Vòng lặp mỗi lần sinh ảnh (áp dụng mọi bậc)

1. **Phân loại yêu cầu** — chân dung/toàn thân; đứng một mình hay trong bối cảnh; pose/góc/biểu cảm nào.
2. **Gom conditioning tốt nhất hiện có** — guideline bậc 1 + ref gần nhất (bậc 2–3), atlas nếu có.
3. **Prompt delta-only.** Chỉ mô tả thay đổi; KHÔNG mô tả lại khuôn mặt (khi đã truyền ảnh) — mô tả dài "đánh nhau" với ref và gây drift.
4. **Sinh ảnh** bằng công cụ hiện có (`generate_image`).
5. **Verify** theo checklist đặc điểm nhận dạng (xem cổng review ở `skills/genai-portrait/` + checklist §4 `skills/photorealistic-person-consistency/`). Nêu rõ: phần nào on-model, phần nào drift.
6. **Lệch → sửa bậc rẻ nhất:** siết guideline → đổi ref → đổi pipeline → đổi model → sửa asset → mới cân nhắc bậc cao hơn. Báo cho Nhi biết đang sửa gì và vì sao.

## Debug drift: soát cả luồng

Khi output lặp lỗi, soát từng khâu trước khi đổ lỗi model: yêu cầu gốc → prompt thực gửi → guideline/tag kèm theo → ref được chọn → ảnh trung gian (nếu pipeline nhiều bước) → kết quả. Phần lớn "lỗi model" thực ra là prompt phình to, ref chọn sai, hoặc asset bẩn.

## Bố cục asset (đã ánh xạ vào repo này)

```
M-n-Nhi/
├── PROFILE.md            # identity + guidelines + prompt blocks (thay identity.md)
├── references/           # dataset 12 ảnh đã tag theo góc (thay dataset/ + atlas)
└── skills/               # kho skill vận hành
```
