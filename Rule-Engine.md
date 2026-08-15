# Rule Engine — Quy tắc cảnh báo đỏ

Lớp an toàn số 1 và số 3, viết hoàn toàn bằng câu lệnh `if`, **không dùng học máy**. Toàn bộ nằm ở `quy_tac.py`. Đây là phần học sinh tự viết và chịu trách nhiệm hoàn toàn.

> **Bắt buộc:** Bộ quy tắc này phải được **bác sĩ duyệt và ký** trước khi dùng. Các ngưỡng lấy từ tài liệu y khoa (WHO, hướng dẫn hô hấp tuyến cơ sở), không phải học sinh tự nghĩ.

## Bảng tra nhịp thở theo tuổi

Trẻ càng nhỏ thở càng nhanh. Một bé 2 tuổi thở 30 lần/phút là **bình thường**, nhưng người lớn thở 30 lần/phút là dấu hiệu suy hô hấp. Dùng một ngưỡng cố định cho mọi lứa tuổi sẽ báo động giả với gần như mọi trẻ nhỏ. Vì vậy có ba hàm tra cứu dùng chung cho cả hệ thống (`tao_du_lieu.py`, `app.py` đều gọi từ đây — bác sĩ chỉ ký duyệt một chỗ):

| Hàm | Ý nghĩa | Ngưỡng theo tuổi |
|---|---|---|
| `nhip_tho_binh_thuong(tuoi)` | Mức bình thường | <1t: 40 · <3t: 30 · <6t: 25 · <12t: 20 · ≥12t: 16 |
| `nguong_tho_nhanh_nguy_hiem(tuoi)` | Báo động đỏ (WHO "fast breathing") | <1t: >50 · 1–4t: >40 · ≥5t: >30 |
| `nguong_tho_hoi_nhanh(tuoi)` | "Hơi nhanh" (lớp 3) | bình thường + 6, kẹp dưới ngưỡng đỏ |

> **Chi tiết tinh tế (`nguong_tho_hoi_nhanh`):** phần kẹp `min(bình_thường+6, ngưỡng_đỏ−1)` xử lý chỗ hai bảng tra chồng chéo ở đúng mốc 5 tuổi (bình thường 25 → +6 = 31, nhưng ngưỡng đỏ chỉ 30). Không kẹp thì dải "cần chú ý" của trẻ 5 tuổi rỗng, khiến một bé 5 tuổi thở 30 l/p bị bỏ sót hoàn toàn.

## Lớp 1 — Sáu quy tắc cảnh báo đỏ

Hàm `kiem_tra_canh_bao_do(ca)` trả về danh sách lý do; danh sách rỗng = không trúng quy tắc nào. Trúng bất kỳ quy tắc nào → **CAO ngay**.

| # | Quy tắc | Điều kiện | Bài học y khoa |
|---|---|---|---|
| 1 | **SpO2 rất thấp** | `spo2 < 90` | Có người thiếu oxy nặng vẫn tỉnh táo, không thấy khó thở ("silent hypoxia"). Không được bỏ sót. |
| 1b | **Thiếu oxy nhẹ + khó thở** | `spo2 < 92` và `dyspnea == 1` | Cũng là suy hô hấp. |
| 2 | **Đau ngực + khó thở đột ngột** | `chest_pain` và `dyspnea` và `days_sick <= 1` | Loại trừ thuyên tắc phổi / tràn khí màng phổi — phổi nghe có thể vẫn sạch. |
| 3 | **Trẻ nhỏ khó thở** | `age < 5` và `dyspnea == 1` | Trẻ dưới 5 tuổi suy hô hấp rất nhanh, không thể chờ theo dõi (nhóm nguy cơ cao theo WHO). |
| 4 | **Người già sốt + thở nhanh** | `age > 65` và `fever` và `respiratory_rate > 24` | Người già viêm phổi có thể không sốt cao rõ, nên chỉ cần sốt nhẹ kèm thở nhanh đã đáng lo. |
| 5 | **Sốt cao kéo dài + mệt** | `temperature > 39` và `days_sick > 3` và `fatigue` | Dấu hiệu nhiễm trùng nặng dai dẳng. |
| 6 | **Thở rất nhanh theo tuổi** | `respiratory_rate > nguong_tho_nhanh_nguy_hiem(age)` | Suy hô hấp bất kể nguyên nhân. Ngưỡng **phải theo tuổi**. |

> **Chi tiết code:** Quy tắc 1 và 1b dùng `elif` chứ không phải hai `if` riêng — một ca SpO2 88% có khó thở trúng cả hai, và bản trước in hai dòng lý do gần trùng nhau làm loãng phần giải thích. Đuôi câu lý do cũng đổi theo ca để không tự mâu thuẫn ("kèm khó thở" vs "chưa thấy khó thở").

## Lớp 3 — Hậu kiểm

### `dem_dau_hieu_dang_ngo(ca)` — đếm dấu hiệu "hơi đáng lo"

Trả về danh sách các dấu hiệu chưa đủ báo động đỏ nhưng đáng chú ý:

- `spo2 < 95` (phân biệt < 92 "thấp" và 92–94 "hơi thấp")
- Nhịp thở > `nguong_tho_hoi_nhanh(age)`
- `temperature > 38.5`
- `comorbidity == 1` (có bệnh nền)
- `days_sick > 5`
- `age > 65`
- `fatigue` và `dyspnea` cùng lúc

> **Chi tiết tinh tế:** điều kiện là `spo2 < 95` (không phải `92 <= spo2 < 95`). Bản trước bỏ trống khoảng 90–91% khiến thang bị **ngược**: SpO2 93% + sốt được nâng mức, còn SpO2 91% + sốt (thiếu oxy nặng hơn) lại để nguyên Thấp. Đó đúng loại sai mà lớp hậu kiểm được dựng ra để chặn.

### `dau_hieu_nang_don_doc(ca)` — chỉ số bất thường đứng một mình

Trả về dấu hiệu khi `spo2 < 92` **hoặc** `temperature > 39`, kể cả khi không có dấu hiệu nào khác. Đây là lý do tồn tại của trường hợp 2 trong hậu kiểm (xem [Kiến trúc 3 lớp](Kien-truc-3-lop)).

### `hau_kiem(muc_ai, ca)` — hàm quyết định

```text
Nếu AI nói Trung bình/Cao  -> giữ nguyên (không can thiệp)
Nếu AI nói Thấp:
    có dau_hieu_nang_don_doc   -> nâng lên Trung bình
    hoặc >= 2 dau_hieu_dang_ngo -> nâng lên Trung bình
    ngược lại                   -> giữ Thấp
```

## Baseline: `MoHinhChiQuyTac`

Một lớp "mô hình" chỉ dùng quy tắc, **không có học máy**, nhưng có `.predict()` giống sklearn để đem so sánh trực tiếp. Nó trả lời câu hỏi quan trọng nhất: *"AI có thật sự cần thiết không, hay vài câu `if` là đủ?"*

> **Chi tiết code:** baseline này gọi **đúng** hàm `hau_kiem()` của lớp 3 thay vì chép lại điều kiện. Bản trước chép tay, nên khi lớp 3 học thêm cách nâng mức mới (dấu hiệu nặng đơn độc) thì baseline vẫn dùng luật cũ — hai chỗ lệch nhau mà không lỗi nào báo ra, làm bảng so sánh trong báo cáo thành so sánh sai.

Kết quả so sánh baseline này với AI: xem [Kết quả & Đánh giá](Ket-qua-danh-gia).
