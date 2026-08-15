# Kết quả & Đánh giá

`huan_luyen.py` làm 7 bước và sinh ra các con số dưới đây. **Mọi số đều chép từ file kết quả CSV** — chạy lại thì phải cập nhật lại.

## Bảy bước của `huan_luyen.py`

1. Đọc dữ liệu, chia 70/15/15.
2. Huấn luyện 4 mô hình + ghép hệ thống 3 lớp đầy đủ.
3. So sánh cả 5 trên tập test.
4. Cross-validation 5 fold (kiểm tra độ ổn định).
5. Đo hiệu chuẩn (ECE) trước/sau, vẽ reliability diagram.
6. Kiểm tra trên 20 ca kinh điển (chạy hai lần: chỉ AI vs hệ thống đầy đủ).
7. Lưu mô hình `.joblib`.

## Bảng so sánh (dữ liệu mô phỏng, tập test 300 ca)

| Mô hình | Recall (Cao) | Bỏ sót (Cao) | F1 macro | ECE | Accuracy |
|---|---:|---:|---:|---:|---:|
| Chỉ Rule Engine | 0.850 | 0.150 | 0.768 | — | 0.770 |
| Logistic Regression | 0.817 | 0.183 | 0.808 | 0.029 | 0.823 |
| Decision Tree | 0.917 | 0.083 | 0.862 | 0.021 | 0.857 |
| Chỉ AI (RF + hiệu chuẩn) | 0.917 | 0.083 | **0.903** | **0.017** | **0.903** |
| **HỆ THỐNG ĐẦY ĐỦ** | **0.967** | **0.033** | 0.792 | — | 0.783 |

> **Đọc cột `Recall (Cao)` trước tiên** — đó là chỉ số quan trọng nhất (tỉ lệ bắt được ca nguy hiểm). Accuracy chỉ để tham khảo: một mô hình luôn nói "Thấp" vẫn đạt ~50%.

## Hai câu giám khảo chắc chắn hỏi

**"Vì sao HỆ THỐNG ĐẦY ĐỦ có Accuracy/F1 THẤP HƠN chỉ dùng AI?"**

Vì Rule Engine cố tình đẩy nhiều ca lên mức Cao. Nó **đánh đổi**: bắt được nhiều ca nguy hiểm hơn (Recall 0.917 → **0.967**) nhưng báo động giả nhiều hơn (Accuracy 0.903 → 0.783). Đây là **lựa chọn có chủ ý**, không phải lỗi. Bỏ sót một ca viêm phổi nặng có thể khiến một người chết; một báo động giả chỉ tốn của nhân viên y tế vài phút xem lại. Đề tài **tối ưu Recall, không tối ưu Accuracy**.

**"Vì sao cột ECE của Rule Engine và Hệ thống đầy đủ để trống?"**

Vì hai mô hình đó **không đưa ra xác suất**. Khi Rule Engine kết luận "SpO2 = 88% kèm khó thở là nguy hiểm", đó là một quyết định y khoa dứt khoát, không phải con số xác suất — nên không có gì để hiệu chuẩn. ECE chỉ có ý nghĩa với phần AI, và phần đó đã đạt mục tiêu (< 0.05).

## Bộ 20 ca kinh điển

- Chỉ AI: **15/20** → Hệ thống đầy đủ: **18/20** (mục tiêu 17/20).
- Rule Engine bắt được **3 ca AI bỏ sót**.
- Hai ca vẫn bỏ sót: TC16 (ngộ độc CO), TC18 (lao kê) — xem [Giới hạn](Gioi-han).

Chi tiết: [Bộ 20 ca kinh điển](Bo-20-ca-kinh-dien).

## Độ ổn định

Cross-validation 5 fold (F1 macro, Decision Tree) được in kèm độ lệch chuẩn. Nếu độ lệch chuẩn lớn, kết quả chỉ là may mắn của một lần chia dữ liệu — nên bước này là bằng chứng kết quả không phải ngẫu nhiên.

## Cảnh báo diễn giải

Mọi con số ở đây đo trên **dữ liệu mô phỏng**. Điểm cao chứng minh mô hình học thuộc được quy tắc, **không** chứng minh nó đúng y khoa. Giá trị thật đến từ hai kiểm chứng độc lập: bộ 20 ca do bác sĩ duyệt và đối chứng dataset công khai. Đọc kỹ [Giới hạn — nêu thẳng](Gioi-han).
