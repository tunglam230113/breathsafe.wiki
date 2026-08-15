# Bộ 20 ca lâm sàng kinh điển

Định nghĩa ở `ca_kinh_dien.py` (`CA_KINH_DIEN`). Đây là **bằng chứng hệ thống hiểu y khoa**, không phải học thuộc quy tắc.

## Vì sao cần bộ ca này?

Giám khảo không có thời gian đọc 2.000 dòng dữ liệu mô phỏng. Nhưng họ sẽ hỏi: *"Hệ thống có xử lý đúng các ca kinh điển trong sách y khoa không?"*

Mỗi ca là một **bài học y khoa nổi tiếng** — tình huống mà người mới thường đánh giá sai. Bộ này kiểm tra kiểu **clinical validation**, khác với đo accuracy trung bình trên tập test. Điểm mấu chốt: **các ca này KHÔNG sinh ra từ quy tắc của học sinh**, nên chúng kiểm tra mô hình thật sự.

## Có cả đối chứng âm

Bộ có **5 ca đối chứng âm** (ca nhẹ): **TC04, TC07, TC14, TC15, TC19**. Đối chứng âm rất quan trọng — nếu chỉ toàn ca nặng, một mô hình luôn nói "Cao" sẽ đạt 100% mà vẫn vô dụng.

## Vài ca tiêu biểu

| ID | Ca | Bài học |
|---|---|---|
| TC01 | Viêm phổi không điển hình ở người già (không sốt rõ nhưng SpO2 91%) | Người già có thể không sốt rõ dù viêm phổi nặng |
| TC02 | Trẻ 3 tuổi croup, khó thở thanh quản | Trẻ nhỏ khó thở là cấp cứu |
| TC03 | Thuyên tắc phổi (khó thở + đau ngực đột ngột, không sốt không ho) | Không được bỏ sót PE |
| TC04 | Cảm cúm thông thường (đối chứng âm) | Không over-alert với mọi ca sốt + ho |
| TC16 | Ngộ độc khí CO (SpO2 máy đo vẫn 98%) | Máy SpO2 đánh lừa — hệ thống **bỏ sót** ca này |
| TC18 | Lao kê (sốt kéo dài 21 ngày, dấu hiệu hô hấp nhẹ) | Hệ thống **bỏ sót** ca này |
| TC19 | Viêm phế quản cấp ở trẻ < 2 tuổi (đối chứng âm) | Ngưỡng nhịp thở phải theo tuổi |

## Kết quả

| | Số ca khớp |
|---|---|
| Chỉ AI | 15/20 |
| **Hệ thống đầy đủ** | **18/20** (vượt mục tiêu 17/20) |

Rule Engine bắt được **3 ca mà AI bỏ sót** — bằng chứng lớp 1 không thừa. Hai ca hệ thống vẫn bỏ sót (**TC16** ngộ độc CO, **TC18** lao kê) được phân tích thẳng thắn ở [Giới hạn](Gioi-han).

## ⚠️ Cổng xác nhận chuyên môn

Các nhãn "đáp án đúng" (`expected_label`) do **học sinh soạn** dựa trên tài liệu y khoa phổ thông. Chúng **chưa có giá trị chuyên môn** cho đến khi bác sĩ đọc lại từng ca, sửa giá trị chưa hợp lý, xác nhận, và **ký tên** vào bản in.

Code có cơ chế chặn nói dối:

```python
BS_DA_KY = False          # chỉ đổi True SAU khi có bản in ký thật
TEN_BAC_SI_DUYET = ""     # tên thật, nơi công tác
NGAY_DUYET = ""           # YYYY-MM-DD
```

Hàm `da_duyet_hop_le()` chỉ trả về `True` khi **cả hai**: `BS_DA_KY = True` **và** tên không rơi vào danh sách `TEN_GIA_MAU` (chặn trường hợp điền tạm "Nguyễn Văn A" rồi quên sửa — khi đó app sẽ hiển thị "đã được duyệt bởi Nguyễn Văn A", một khẳng định sai trước mặt giám khảo).

Khi chưa ký, `huan_luyen.py` in cảnh báo và app hiển thị nhãn cảnh báo. Khi giám khảo hỏi *"ai bảo đó là đáp án đúng?"*, câu trả lời phải là **tờ giấy có chữ ký**, không phải "em tự nghĩ" hay "em hỏi AI".
