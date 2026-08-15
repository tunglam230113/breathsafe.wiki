# BreathSafe — Wiki dự án

**Trợ lý AI hỗ trợ nhân viên y tế tuyến xã sàng lọc sớm nguy cơ bệnh hô hấp.**

> ⚠️ **Không phải thiết bị y tế.** Hệ thống chỉ **hỗ trợ sàng lọc** — không chẩn đoán, không kê đơn, không thay thế bác sĩ. Nguyên tắc cốt lõi: *AI không bao giờ được một mình kết luận rằng một ca là AN TOÀN.*

Đây là đề tài Khoa học Kỹ thuật (KHKT) cấp THCS. Wiki này giải thích **hệ thống làm gì, hoạt động ra sao, và những gì nó cố tình không làm** — viết cho giám khảo, giáo viên, và người muốn hiểu hoặc chạy lại dự án.

---

## BreathSafe là gì?

Một người bệnh đến trạm y tế xã. Nhân viên y tế nhập 11 thông tin cơ bản (tuổi, SpO2, nhịp thở, triệu chứng…). Hệ thống trả về **một trong ba mức nguy cơ** — Thấp / Trung bình / Cao — kèm **lý do** và **khuyến nghị hành động**.

Điểm khác biệt: kết luận **không phải do AI quyết một mình**. Nó đi qua **3 lớp an toàn**, trong đó AI chỉ là một lớp ở giữa, bị kẹp giữa hai lớp quy tắc y khoa do con người viết và bác sĩ duyệt.

```mermaid
flowchart TD
    A[Người bệnh đến trạm y tế] --> L1{LỚP 1<br/>Quy tắc cảnh báo đỏ}
    L1 -- Trúng quy tắc --> CAO[CAO ngay<br/>không hỏi AI]
    L1 -- Không trúng --> L0{LỚP 0<br/>Ca có lạ không? OOD}
    L0 -- Ca quá lạ --> REJECT[Từ chối dự đoán<br/>khuyến cáo chuyển tuyến]
    L0 -- Bình thường --> L2[LỚP 2<br/>AI phân loại 3 mức<br/>Random Forest đã hiệu chuẩn]
    L2 --> L3{LỚP 3<br/>Hậu kiểm}
    L3 -- AI nói Thấp nhưng<br/>có dấu hiệu đáng ngờ --> NANG[Nâng lên Trung bình]
    L3 -- Không cần nâng --> KQ[Kết quả + lý do + khuyến nghị]
    NANG --> KQ
    CAO --> KQ
```

---

## Kết quả nổi bật (dữ liệu mô phỏng, tập test 300 ca)

| Mô hình | Recall (Cao) | Bỏ sót (Cao) | F1 macro | ECE | Accuracy |
|---|---:|---:|---:|---:|---:|
| Chỉ Rule Engine | 0.850 | 0.150 | 0.768 | — | 0.770 |
| Logistic Regression | 0.817 | 0.183 | 0.808 | 0.029 | 0.823 |
| Decision Tree | 0.917 | 0.083 | 0.862 | 0.021 | 0.857 |
| Chỉ AI (RF + hiệu chuẩn) | 0.917 | 0.083 | **0.903** | **0.017** | **0.903** |
| **HỆ THỐNG ĐẦY ĐỦ** | **0.967** | **0.033** | 0.792 | — | 0.783 |

- **Bộ 20 ca kinh điển:** chỉ AI đạt 15/20 → **hệ thống đầy đủ đạt 18/20** (vượt mục tiêu 17/20).
- Hệ thống tối ưu **Recall (bắt được ca nguy hiểm)**, chấp nhận đánh đổi Accuracy. Xem lý do ở [Kết quả & Đánh giá](Ket-qua-danh-gia).

---

## Bắt đầu từ đâu?

| Bạn là… | Nên đọc trang |
|---|---|
| Muốn chạy thử ngay | [Cài đặt & Chạy](Cai-dat-va-chay) |
| Muốn hiểu thiết kế cốt lõi | [Kiến trúc 3 lớp an toàn](Kien-truc-3-lop) |
| Giám khảo / giáo viên | [FAQ giám khảo](FAQ-giam-khao) · [Tính trung thực học thuật](Trung-thuc-hoc-thuat) |
| Quan tâm phần kỹ thuật | [Mô hình AI & Hiệu chuẩn](Mo-hinh-AI) · [Rule Engine](Rule-Engine) |
| Muốn biết giới hạn | [Giới hạn — nêu thẳng](Gioi-han) |

Toàn bộ mục lục nằm ở thanh bên phải (**Sidebar**).

---

## Bản đồ nhanh toàn hệ thống

| Thành phần | File nguồn | Vai trò |
|---|---|---|
| Đặc trưng đầu vào | `dac_trung.py` | 11 thông tin, đúng thứ tự cột |
| Lớp 1 + Lớp 3 | `quy_tac.py` | Rule Engine cảnh báo đỏ + hậu kiểm |
| Lớp 0 + Lớp 2 | `health-core` (PyPI) | OOD + AI + hiệu chuẩn |
| Ghép 3 lớp | `he_thong.py` | Trái tim hệ thống |
| Sinh dữ liệu | `tao_du_lieu.py` | 2.000 ca mô phỏng |
| Huấn luyện + đánh giá | `huan_luyen.py` | Train, so sánh, chấm 20 ca |
| 20 ca kinh điển | `ca_kinh_dien.py` | Kiểm chứng lâm sàng |
| Giao diện | `app.py` | Streamlit 7 trang |
| Module tiếng ho | `am_thanh.py`, `huan_luyen_tieng_ho.py` | Thí nghiệm đứng riêng |
