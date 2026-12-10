---
name: facs-character-continuity
description: Hệ thống FACS-informed giữ gương mặt nhất quán qua các shot, góc và biểu cảm — coi identity là baseline khóa, biểu cảm là delta có kiểm soát. Dùng khi cần expression library, cảnh có diễn xuất, hoặc review tính liên tục của gương mặt.
license: MIT (bản gốc Cittasana S.R.L.)
---

# FACS Character Continuity — Biểu cảm là delta, không phải gương mặt mới

> Nguồn: [Cittasana/facs-character-continuity](https://github.com/Cittasana/facs-character-continuity) (MIT) —
> chắt lọc & ánh xạ vào studio Mẫn Nhi.

Mục tiêu: diễn xuất đáng tin trên ảnh mà **không để cảnh mới bịa ra gương mặt mới**.

## Ranh giới

- Skill này thiết kế reference pack, expression library, generation brief. **Không** suy luận cảm xúc thật, chẩn đoán, hay kết luận tâm lý từ gương mặt.
- FACS mô tả *hành động cơ mặt nhìn thấy được*; cảm xúc là tầng diễn giải của bối cảnh. Giữ hai tầng tách biệt. Không sao chép tài liệu FACS có bản quyền — mô tả hành động bằng ngôn ngữ gốc.

## 1. Xây Identity Pack trước

Baseline trung tính của Mẫn Nhi đã có trong `references/` (12 ảnh). Ghi nhận 2 lớp thuộc tính:

- **🔒 Locked identity (khóa):** tỷ lệ mặt, hình dáng mắt & mí, vị trí lông mày, mũi – hàm – cằm, form môi & cupid's bow, đường chân tóc, tông da & texture, **nốt ruồi dưới khoé mắt trái**, khoảng cách môi-dưới–cằm, độ lệch tự nhiên (asymmetry) đã thấy ở ref.
  - Miệng & mặt dưới ghi rõ quan hệ **nhìn thấy được** (không bịa số đo): bề rộng miệng so với mốc ổn định · quan hệ môi trên–dưới ở trạng thái nghỉ · đường viền môi & cupid's bow · nhân trung · khoé môi nghỉ & asymmetry tự nhiên · form cằm.
- **🔄 Flexible scene state (đổi được):** biểu cảm, hướng mắt, pose đầu, ánh sáng, trang phục, makeup, máy ảnh, bối cảnh.

Mọi brief sinh ảnh kèm câu no-change ngắn: *giữ locked identity — không đổi tuổi, tỷ lệ mặt, hình mắt, đường chân tóc, texture da, dấu hiệu nhận dạng, geometry môi/mặt dưới trung tính ngoài phần biểu cảm được chỉ định.*

## 2. Chỉ đạo biểu cảm bằng delta

Viết biểu cảm như **điều chỉnh so với baseline trung tính**, không phải gương mặt thay thế. Thứ tự:

1. **Dramatic beat:** sự kiện vừa xảy ra · mục tiêu · subtext · cảm xúc đang bộc lộ/kìm nén/masked.
2. **Visible action plan:** chỉ đạo riêng từng vùng: lông mày/trán · mí/mắt · má/mũi · miệng/môi/hàm · hướng mắt · đầu.
3. **Cường độ:** A (chạm ngưỡng thấy) → E (gần tối đa). **Ưu tiên A–C** trừ khi concept thật sự cần cực đại.
4. **Không gian:** hai bên · một bên có chủ đích · asymmetry tự nhiên. Giữ asymmetry nghỉ đã biết. Khi chỉ một bên: đặt tên bên theo mốc thấy được ("bên có nốt ruồi") **và** nói rõ bên trong ảnh (bên trái ảnh/phải ảnh) — generator hay đảo trái/phải.
5. **Thời gian** (video): onset → apex → hold → release.

Ghi mục tiêu từng vùng **trước khi sinh**; sau đó ghi riêng *thực tế thấy được* trong output. Không "đổi chuẩn" sau khi trượt.

Biểu cảm hợp lệ làm thay đổi tỷ lệ nhìn thấy được (mím môi làm môi thấp hơn, cười dời khoé môi…). Chỉ chấp nhận khi hướng & mức độ khớp action plan. Nếu đường viền môi, bề rộng miệng nghỉ, cupid's bow, nhân trung, cằm/hàm hoặc asymmetry đã biết đổi **ngoài** chuyển động được chỉ định → nghi drift, gán `review`/`not_assessable`, không pass.

## 3. Quy trình sinh ảnh

1. Chọn baseline view khớp góc shot.
2. Chọn expression card sẵn hoặc tạo provisional theo template `references/expression-card-template.md`.
3. Sinh **expression turn-around kiểm soát** trước khi dùng biểu cảm chưa test trong concept quan trọng; mọi view trong series phải cùng action + cường độ so sánh được.
4. Dùng cùng ref đã duyệt + cùng câu identity cố định cho mọi cảnh; chỉ thêm delta biểu cảm + biến số cảnh.
5. **Curate:** chỉ đưa ảnh vào reference library sau khi qua identity review. Không bao giờ để output chưa review thành nguồn sự thật mới.

So sánh identity ở điều kiện so sánh được: pose đầu, perspective, crop, ánh sáng tương đương. Không chênh tỷ lệ 2D giữa các view không khớp pose.

## 4. Cổng Identity Review

Review **mọi** candidate trước khi giao/nâng library. Ghi: ref nguồn · thay đổi yêu cầu · khác biệt thấy được · feature không đánh giá được. Cơ sở đánh giá: *visual review / human approval / measurement*.

Kết quả **tách riêng**, mỗi mục status `pass | review | fail | not_assessable` + lý do ngắn: identity match · mouth/lower-face · expression match · intensity match · pose/camera · wardrobe (khi liên quan). Pass identity ≠ pass biểu cảm. `not_assessable` ≠ pass.

Quyết định library (độc lập từng check):
- **Adopt** — đúng vai trò ghi rõ (neutral baseline / biến thể biểu cảm/cường độ).
- **Restricted use** — chỉ cho scene/góc/trang phục đã nêu.
- **Regenerate** — không duyệt.

Regenerate khi: đặc điểm khóa drift (hình mắt/mí, khoảng cách liên đặc trưng, mũi/hàm, chân tóc, texture da, nốt ruồi, ấn tượng tuổi, đảo asymmetry) · biểu cảm căng phi lý · đổi mặt quá action plan · tự nhiên hoá thành đối xứng lạ · trượt cường độ yêu cầu.

## 5. Định dạng deliverable

Khi Nhi yêu cầu entry character-sheet hoặc prompt cảnh, trả về:
1. Character ID + baseline refs dùng.
2. Tóm tắt locked identity + luật no-change.
3. Expression card: dramatic beat · action plan · cường độ · symmetry · hướng mắt/đầu · timing (nếu có).
4. Prompt generator-ready: neo baseline + **chỉ** delta.
5. Candidate protocol: inputs · thay đổi dự kiến vs thấy được · hạn chế · các check kèm cơ sở · mức dùng được · quyết định library.
