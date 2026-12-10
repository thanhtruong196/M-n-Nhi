# Expression Card — Template cho Mẫn Nhi

> Dùng cho concept có diễn xuất/biểu cảm rõ. Điền TRƯỚC khi sinh, ghi observed SAU khi sinh.

## Template (copy & điền)

```yaml
character_id: MANH-NHI
baseline_set: references/ (12 ảnh neutral đã duyệt)
candidate_id: <shoot-date>-<concept>-v1

source_references:
  - id: <file trong references/>   # ref gần pose/góc nhất
    role: identity_anchor
  - id: <file trong references/>   # ref gần biểu cảm nhất (nếu có)
    role: expression_anchor

identity_lock:
  preserve: [facial geometry, eye & lid shape, hairline, skin texture,
             beauty mark below LEFT eye, established asymmetries, apparent age]
  do_not_change: [age, facial proportions ngoài expression được chỉ định,
                  geometry môi/mặt dưới trung tính ngoài expression được chỉ định]

dramatic_beat:
  trigger: ""        # vừa xảy ra gì?
  objective: ""      # nhân vật muốn gì lúc này?
  subtext: ""        # đang giấu/kìm/cho phép điều gì?
  emotional_read: "" # diễn giải cho khán giả — không chẩn đoán

requested_expression:
  brow_forehead:   {action: "", target_intensity: "A-E"}
  eyelids_eyes:    {action: "", gaze: "", target_intensity: "A-E"}
  cheeks_nose:     {action: "", target_intensity: "A-E"}
  mouth_lips_jaw:  {action: "", target_intensity: "A-E"}
  symmetry: "bilateral | left-biased | right-biased | natural asymmetry"

body_camera_and_light:
  head_pose: ""
  gaze: ""
  shot_and_crop: ""
  lighting: ""     # nêu rõ nguồn sáng chiếu lên mặt

observed_expression:   # điền SAU khi sinh
  brow_forehead: ""
  eyelids_eyes: ""
  cheeks_nose: ""
  mouth_lips_jaw: ""
  intensity_by_region: ""

review:
  checks:
    identity_match:     {status: "pass|review|fail|not_assessable", reason: ""}
    mouth_lower_face:   {status: "pass|review|fail|not_assessable", reason: ""}
    expression_match:   {status: "pass|review|fail|not_assessable", reason: ""}
    intensity_match:    {status: "pass|review|fail|not_assessable", reason: ""}
  library_decision: "adopt | restricted_use | regenerate"
```

## Ví dụ đã điền — "Trầm tư mơ màng" (default signature)

```yaml
character_id: MANH-NHI
candidate_id: 2026-12-10-demo-pensive-v1
source_references:
  - id: references/face-34-right-grey-hoodie.png
    role: identity_anchor
dramatic_beat:
  trigger: "Đang ngồi chờ ai đó bên cửa sổ"
  objective: "Giữ vẻ bình thản, không cho ai thấy đang mong"
  subtext: "Một chút mong nhớ bị kìm lại"
  emotional_read: "Trầm tư, mơ màng, hơi xa xôi"
requested_expression:
  brow_forehead:   {action: "thư giãn hoàn toàn, không cau", target_intensity: "A"}
  eyelids_eyes:    {action: "mí hơi nặng, nhìn xa qua camera", gaze: "just past the lens", target_intensity: "B"}
  cheeks_nose:     {action: "không đổi", target_intensity: "A"}
  mouth_lips_jaw:  {action: "môi hé nhẹ, khoé môi nghỉ tự nhiên", target_intensity: "A"}
  symmetry: "natural asymmetry"
body_camera_and_light:
  head_pose: "three-quarter, cằm hơi ngửa nhẹ"
  gaze: "just past the camera"
  shot_and_crop: "close-up"
  lighting: "soft window light from the left"
```
