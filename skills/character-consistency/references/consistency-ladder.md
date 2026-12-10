# Thang 5 bậc giữ tính nhất quán (chắt lọc từ style-consistency-ai)

> Nguyên tắc: bắt đầu bậc thấp nhất có thể thắng; nâng bậc chỉ khi bậc dưới thất bại rõ + bậc trên giải quyết được một lỗi đo được.

## Bậc 1 · Corrective guidelines — rẻ nhất, hay hiệu quả nhất

- **Chỉ viết thứ model hay làm sai.** Không mô tả art style/nhân vật cả cục khi đã có ref — ref lo phần đó.
- Bắt đầu tối thiểu. Sinh → quan sát lỗi → thêm **một dòng ngắn cho mỗi lỗi**. Giữ guideline khi nó: sửa lỗi lặp · củng cố đặc điểm quan trọng · làm rõ nét lạ · ngăn artifact phổ biến · tăng consistency.
- **Delta-only prompting:** prompt chỉ mô tả thay đổi (pose, hành động, biểu cảm, bối cảnh). Phần không nhắc → lấy từ ref. Cắt bỏ mọi mô tả nhân vật/style nếu user lỡ viết.
- Lưu guideline bền vững (`references/nhi-guidelines.md`) và kèm vào **mọi** lần sinh.

## Bậc 2 · Reference & atlas — neo thị giác

**A. Master reference / atlas** — một sheet sạch neo *identity lõi* mỗi lần sinh:
- Gồm: nhiều góc rõ (trước, nghiêng, sau tối thiểu) · đặc trưng tỷ lệ mặt · chi tiết hay sai (close-up).
- Tránh: nền phức tạp · nhiều nhân vật · text nhãn dày · chi tiết nhỏ xíu · nhồi quá nhiều pose.
- Tấm đơn lẻ tốt nhất *là* atlas tạm thời nếu chưa có sheet.

**B. Closest-reference selection** — không gắn ref ngẫu nhiên; chọn theo thứ tự ưu tiên:
1. Pose & tư thế thân → 2. Góc máy & orientation → 3. Biểu cảm → 4. Hành động.
Model giữ identity tốt nhất khi chỉ phải đổi một chút nhỏ.

**Ghép ref:** model nhận nhiều ref → gắn *gần nhất + atlas*; chỉ nhận 1 ref → atlas cho ảnh identity-critical, ref gần nhất cho các ảnh khác; đang **edit ảnh có sẵn** → ảnh đó là ref chính, prompt chỉ nói phần sửa.

## Bậc 3 · Dataset system — cho sản xuất đa dạng

- **10–20 ảnh đa dạng nhưng nhất quán:** đổi pose, biểu cảm, hành động, góc máy, orientation, tỷ lệ khung (toàn thân/bán thân/close-up); **giữ nguyên:** kích thước/tỷ lệ khung, nền trung tính, chất lượng, độ rõ.
- Một outlier đầu độc cả set: audit kích thước/style/chất lượng trước.
- **Tag từng ảnh** (pose/góc/biểu cảm) để tìm ref gần nhất; guideline theo đúng bậc 1.
- Test bằng prompt production thật, không bằng pose "đẹp dễ".
- **Fix ladder cho lỗi lặp:** (1) thêm/sửa guideline ngắn → (2) sửa tag ảnh liên quan → (3) thay ảnh gây pattern xấu → (4) loại ảnh làm giảm consistency → (5) thêm ví dụ mạnh cho pose/góc còn thiếu.

## Bậc 4 · Pipeline & model routing — khi identity sập trong bối cảnh

- **Tách 2 giai đoạn:** (1) *Identity stage* — nhân vật đứng một mình trên nền trung tính (kể cả khi user đòi bãi biển), model mạnh giữ identity; (2) *Composition stage* — đưa kết quả sang bước edit thêm bối cảnh, prompt chỉ nói phần cảnh.
- Test model **theo từng giai đoạn**, không theo tổng thể: identity stage đo consistency/anatomy/chi tiết; composition stage đo mức nhân vật bị đụng + chất lượng cảnh + viền ghép.
- So sánh có hệ thống: cùng prompt + cùng ref qua từng model, chấm theo consistency · hiểu prompt · pose · biểu cảm · anatomy · chi tiết (nốt ruồi, ngón tay) · artifact · xử lý nền.

## Bậc 5 · Post-process & training — nặng nhất, vào sau cùng

- **Refinement pass:** dùng model edit ảnh-to-ảnh *sau* khi sinh để sửa lỗi lặp (màu, anatomy, tỷ lệ, chất liệu, polish). Đánh đổi: ~2× thời gian; cho phép bỏ qua.
- **Chỉ vào bậc 5** khi 1–4 đã có mà lỗi cụ thể vẫn lặp, và lớp mới giải quyết một lỗi đo được.
