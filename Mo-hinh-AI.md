# Mô hình AI & Hiệu chuẩn

Trang này giải thích **lớp 2 (AI)** và **lớp 0 (OOD)** — phần "học máy" của hệ thống. Toàn bộ thuật toán khó nằm trong thư viện `health-core` (PyPI); dự án gọi nó như gọi `scikit-learn`.

> **Về `health-core`:** thư viện này **do phụ huynh viết và đăng lên PyPI**, không phải học sinh viết — đã ghi rõ trong bảng "ai làm gì". Học sinh dùng nó như dùng `pandas`: hiểu nó làm gì và vì sao cần, nhưng không tự cài đặt lại thuật toán bên trong. Xem [Tính trung thực học thuật](Trung-thuc-hoc-thuat).

## Mô hình lõi: Random Forest cost-sensitive

Lớp AI dùng `RiskScreeningModel` từ `health-core`, bên trong là **Random Forest** với **trọng số lớp lệch** (cost-sensitive): mức Cao được đặt trọng số cao hơn nhiều để mô hình "ngại" bỏ sót ca nguy hiểm. Huấn luyện bằng:

```python
from health_core import RiskScreeningModel
mo_hinh = RiskScreeningModel(feature_names=DAC_TRUNG, random_state=42)
mo_hinh.train(X_train_val, y_train_val)   # tự cắt validation bên trong để hiệu chuẩn
```

`.train()` tự tách một phần validation bên trong để **hiệu chuẩn xác suất**, nên `huan_luyen.py` gộp train + validation lại rồi mới đưa vào.

## Hiệu chuẩn xác suất (Calibration)

**Vấn đề:** một mô hình có thể nói "nguy cơ 80%" nhưng thực tế chỉ đúng 60% số lần → **overconfident** → nguy hiểm trong y khoa.

**Cách đo — ECE (Expected Calibration Error):** chia các dự đoán thành bin theo xác suất, so sánh xác suất mô hình nói với tỉ lệ đúng thực tế trong từng bin, lấy trung bình có trọng số. ECE càng nhỏ càng đáng tin. **Mục tiêu đề tài: ECE < 0.05.**

**Cách sửa:** Platt scaling / Isotonic regression để kéo xác suất về đúng thực tế.

**Kết quả:** ECE lớp "Cao" trên tập test đạt **0.017** (chỉ AI) — dưới ngưỡng mục tiêu. `huan_luyen.py` còn vẽ `reliability_diagram.png` so sánh trước/sau hiệu chuẩn để đưa vào báo cáo.

> **Lưu ý trung thực:** con số ECE **để báo cáo** là cột ECE trong bảng so sánh (đo trên tập **test**), không phải số in ra ở bước 5 (đo trên **validation**, có lợi cho mô hình).

## Phát hiện ca lạ — OOD (Lớp 0)

**Vấn đề:** khi gặp ca có triệu chứng kỳ lạ (khác xa dữ liệu huấn luyện), mô hình vẫn tự tin đưa ra dự đoán → sai một cách nguy hiểm.

**Giải pháp:** trước khi tin AI, kiểm tra ca này có "giống" dữ liệu huấn luyện không, bằng **hai phương pháp song song**:
1. **Isolation Forest** — phát hiện outlier bằng cây quyết định.
2. **Khoảng cách Mahalanobis** — khoảng cách thống kê đến tâm phân phối, so với ngưỡng phân vị 95% của tập huấn luyện.

Ca bị gắn cờ **OOD** khi cả hai đều cảnh báo → hệ thống khuyến cáo *không tin AI, chuyển tuyến*. Kết quả OOD nằm trong `KetQua.ood`; thuộc tính `KetQua.la_ca_la` cho biết ca có lạ không.

> **Điểm tinh tế:** nếu kết luận đến từ **quy tắc** (lớp 1) chứ không phải AI, thì cờ "ca lạ" **không làm giảm** giá trị kết luận — vì AI không tham gia quyết định (xem `KetQua.nen_tin_ai`).

## "Lý do" mà app hiển thị — nói cho đúng

Khi kết quả đến từ AI, app hiển thị vài câu lý do. **Đây KHÔNG phải lời giải thích thật của mô hình.** Random Forest có 200 cây, không thể nói chính xác vì sao nó chọn mức này cho **ca này**. Những gì hiển thị là:
- Các dấu hiệu bất thường mà **quy tắc** tự kiểm tra được, cộng với
- Danh sách thông tin mà mô hình **nói chung** dựa vào nhiều nhất (feature importance trung bình — `top_features`).

Muốn giải thích đúng từng ca phải dùng **SHAP** — ngoài phạm vi đề tài. Báo cáo phải ghi rõ điều này, đừng nói *"mô hình cảnh báo ca NÀY vì SpO2"*.

## Bốn cơ chế kỹ thuật nâng cao (đều trong `health-core`)

| Cơ chế | Giải quyết vấn đề gì |
|---|---|
| **Calibration** | Mô hình overconfident → xác suất không đáng tin |
| **OOD detection** | Ca lạ → AI tự tin sai |
| **Cost-sensitive learning** | Bỏ sót ca Cao nguy hiểm hơn báo động giả |
| **Feedback loop (retrain)** | AI một chiều, không học từ bác sĩ |

Cơ chế feedback loop dùng ở `retrain.py`: khi nhân viên y tế không đồng ý với AI, ghi lại kèm lý do; định kỳ huấn luyện lại với data đã chỉnh, trong đó **data phản hồi có trọng số cao hơn** data gốc. Xem trang [Giao diện](Giao-dien) mục "Phản hồi bác sĩ".
