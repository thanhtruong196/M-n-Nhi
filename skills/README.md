# 🎯 Kho Skill — Studio Mẫn Nhi

4 skill đã được **học & cài** để mọi bức ảnh của Nhi đạt độ chuẩn cao nhất. Mỗi skill phụ trách một lớp trong quy trình chụp.

## Danh mục

| Skill | Vai trò | Nguồn |
|---|---|---|
| [`photorealistic-person-consistency/`](photorealistic-person-consistency/SKILL.md) | **Luật tối thượng**: identity lock 100%, chất liệu ảnh chụp thật, đồng bộ ánh sáng, tự kiểm tra | Bộ quy tắc do Mẫn Nhi cung cấp |
| [`character-consistency/`](character-consistency/SKILL.md) | Giữ nhân vật on-model: thang 5 bậc (guidelines → atlas/dataset → pipeline → post-process), delta-only prompting, chọn ref gần nhất | [GenielabsOpenSource/style-consistency-ai](https://github.com/GenielabsOpenSource/style-consistency-ai) *(PolyForm NC — chắt lọc & diễn đạt lại)* |
| [`facs-character-continuity/`](facs-character-continuity/SKILL.md) | Biểu cảm = delta từ baseline; expression card; cổng identity review (pass/review/fail) | [Cittasana/facs-character-continuity](https://github.com/Cittasana/facs-character-continuity) *(MIT)* |
| [`genai-portrait/`](genai-portrait/SKILL.md) | Tư duy nhiếp ảnh gia: nghiệm thu, review bằng mắt, ghép nhiều ref, lỗi đã biết, ngân sách retry | [grapeot/genai_portrait_skill](https://github.com/grapeot/genai_portrait_skill) *(MIT)* — CLI `genai-portrait` đã cài (`~/.local/bin`) |

## Thứ tự áp dụng trong MỌI buổi chụp

```
Yêu cầu của Nhi
   │
   ├─ 1. photorealistic-person-consistency  ← luật tối thượng, override mọi thứ
   ├─ 2. character-consistency              ← chọn ref, viết prompt delta-only
   ├─ 3. facs-character-continuity          ← nếu concept có diễn xuất/biểu cảm
   ├─ 4. genai-portrait                     ← nghiệm thu & hậu kỳ
   └─ 5. PROFILE.md §8–§10                  ← identity block, quy ước bất di bất dịch
```

## File đi kèm

- `character-consistency/references/consistency-ladder.md` — chi tiết thang 5 bậc
- `character-consistency/references/nhi-guidelines.md` — corrective guidelines của Nhi (bậc 1)
- `facs-character-continuity/references/expression-card-template.md` — template + ví dụ đã điền

## Ghi chú cài đặt (2026-12-10)

- Đã khảo sát 3 repo nguồn & chắt lọc kỹ thuật vào các SKILL.md trên.
- Đã cài `genai-portrait` CLI (bản 0.1.0) vào sandbox: `inspect` (contact sheet so sánh) & `apply-alpha` dùng offline; `edit` cần API key Gemini/OpenAI (không dùng trong studio — sinh ảnh chạy qua công cụ tích hợp).
- License: 2 repo MIT (dùng được thoải mái, có ghi nguồn); style-consistency-ai là PolyForm Noncommercial — chỉ dùng phi thương mại, nội dung được diễn đạt lại chứ không copy nguyên văn.
