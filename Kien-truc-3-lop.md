# Kiến trúc 3 lớp an toàn

Đây là **trái tim của đề tài**. Mô hình AI chỉ là **một** trong ba lớp. Toàn bộ logic ghép nằm ở `he_thong.py`, lớp `HeThongBreathSafe.danh_gia()`.

## Nguyên tắc cốt lõi

> **AI không bao giờ được phép một mình kết luận rằng một ca là AN TOÀN.**

Vì sao? Vì hai loại sai lầm **không ngang nhau**:
- **Bỏ sót** một ca viêm phổi nặng → có thể khiến một người chết.
- **Báo động giả** → chỉ khiến nhân viên y tế mất vài phút xem lại.

Hệ thống cố tình lệch về phía cẩn thận: thà báo thừa còn hơn bỏ sót. Đây là lý do có tới ba lớp thay vì để AI quyết hết.

## Luồng đầy đủ

```mermaid
flowchart TD
    IN[Đầu vào: 1 ca, 11 thông tin] --> CHECK{Đủ số đo?<br/>Không NaN, không chữ}
    CHECK -- Thiếu/không phải số --> ERR[Từ chối: yêu cầu đo lại<br/>Không đoán thay khi thiếu số]
    CHECK -- Đủ --> L1{LỚP 1: Rule Engine<br/>kiem_tra_canh_bao_do}
    L1 -- Trúng >= 1 quy tắc --> CAO[Kết luận CAO<br/>nguon = quy_tac<br/>độ tin cậy = 1.0]
    L1 -- Không trúng --> L2[LỚP 2: AI dự đoán<br/>gồm kiểm tra OOD lớp 0]
    L2 --> L3{LỚP 3: hau_kiem<br/>AI có nói Thấp không?}
    L3 -- AI nói TB/Cao --> KEEP[Giữ nguyên mức AI<br/>nguon = ai]
    L3 -- AI nói Thấp + có dấu hiệu --> UP[Nâng lên Trung bình<br/>nguon = hau_kiem]
    L3 -- AI nói Thấp, sạch --> LOW[Giữ Thấp<br/>nguon = ai]
    CAO --> OUT[KetQua: mức + nguồn + lý do + xác suất + OOD]
    KEEP --> OUT
    UP --> OUT
    LOW --> OUT
```

## Chốt chặn 0 — Kiểm tra dữ liệu đầu vào

Trước cả ba lớp, `danh_gia()` chặn hai thứ:
1. **Thiếu tên cột** → báo lỗi liệt kê thông tin còn thiếu.
2. **Giá trị rỗng / không phải số / NaN** → **từ chối trả lời**, yêu cầu đo lại.

> **Vì sao quan trọng:** Random Forest của scikit-learn (từ 1.4) xử lý NaN mà **không báo lỗi** — nó vẫn trả về dự đoán trông bình thường kèm phần trăm độ tin cậy. Thử bỏ trống SpO2 ở ca TC01: hệ thống vẫn kết luận "Cao" — đúng đáp án, nhưng **đúng do may**, vì nó không đọc được chỉ số quan trọng nhất. Ở công cụ sàng lọc, *"không biết" phải khác "bình thường"*.

## Lớp 1 — Quy tắc cảnh báo đỏ

Chạy **trước** AI. Nếu ca trúng bất kỳ quy tắc nào (SpO2 thấp, trẻ nhỏ khó thở, đau ngực đột ngột…) → kết luận **CAO ngay**, độ tin cậy 1.0, `nguon = "quy_tac"`. AI vẫn được chạy để lấy xác suất hiển thị tham khảo, nhưng **không dùng để quyết định** — quy tắc y khoa thắng.

Chi tiết 6 quy tắc: xem [Rule Engine](Rule-Engine).

## Lớp 0 — Phát hiện ca lạ (OOD)

Nằm bên trong bước dự đoán của AI (`health-core`). Nếu ca quá khác dữ liệu huấn luyện (đo bằng khoảng cách Mahalanobis + Isolation Forest) → gắn cờ **ca lạ**, khuyến cáo không tin AI mà chuyển tuyến. Chi tiết: xem [Mô hình AI & Hiệu chuẩn](Mo-hinh-AI).

Lưu ý tinh tế trong `KetQua.nen_tin_ai`: nếu kết luận đến từ **quy tắc** (không phải AI), thì "ca lạ" **không làm giảm giá trị** của kết luận — vì AI đâu có tham gia quyết định.

## Lớp 2 — AI phân loại 3 mức

Random Forest cost-sensitive đã **hiệu chuẩn xác suất**, phân 3 mức: Thấp (0) / Trung bình (1) / Cao (2). Đây là lớp duy nhất "học máy".

## Lớp 3 — Hậu kiểm

Chốt chặn cuối: **không cho AI nói "Thấp" quá dễ dàng**. Nếu AI nói Thấp (mức 0), hệ thống nâng lên **Trung bình** khi rơi vào **một trong hai** trường hợp:

1. **Có ≥ 2 dấu hiệu đáng ngờ** (`dem_dau_hieu_dang_ngo`) — SpO2 < 95, thở hơi nhanh theo tuổi, sốt > 38.5°C, có bệnh nền, bệnh > 5 ngày, tuổi > 65, vừa mệt vừa khó thở.
2. **Có ≥ 1 chỉ số bất thường nặng đứng đơn độc** (`dau_hieu_nang_don_doc`) — SpO2 < 92 **hoặc** nhiệt độ > 39°C.

> **Vì sao cần trường hợp 2?** Lớp hậu kiểm cũ chỉ nâng khi có ≥ 2 dấu hiệu. Nhưng một ca **nhiệt độ 42°C, mọi thứ khác bình thường** chỉ đếm được 1 dấu hiệu → hệ thống kết luận "Thấp", trong khi thẻ chỉ số trên màn hình lại tô đỏ "Nhiệt độ 42.0°C — Bất thường". Hai kết luận trái ngược nhau trên cùng một khung. Trường hợp 2 chặn đúng lỗi đó, và **không tự nghĩ ra ngưỡng mới** — dùng đúng hai ngưỡng (SpO2 < 92, nhiệt độ > 39) đã có trong phiếu duyệt.

Hậu kiểm chỉ nâng lên **Trung bình**, không nâng thẳng lên Cao — vì thiếu dấu hiệu đi kèm nên chưa đủ căn cứ báo động đỏ.

## Kết quả trả về: `KetQua`

Mỗi ca trả về một đối tượng `KetQua` gồm: `muc` (0/1/2), `ten_muc`, `do_tin_cay`, `nguon` (`quy_tac`/`ai`/`hau_kiem`), `ly_do` (danh sách câu giải thích), `xac_suat` (cả 3 mức), `ood`. Nhờ trường `nguon`, giao diện hiển thị rõ **kết luận đến từ đâu** — một điểm minh bạch quan trọng khi trình bày.

## Vì sao gộp thành `.predict()` giống sklearn?

`HeThongBreathSafe` cũng có hàm `predict(X)` cho nhiều ca, trả về mảng mức nguy cơ giống giao diện sklearn. Nhờ đó **hệ thống 3 lớp đầy đủ đem so sánh trực tiếp** với các mô hình đơn lẻ bằng `compare_models()` — xem [Kết quả & Đánh giá](Ket-qua-danh-gia).
