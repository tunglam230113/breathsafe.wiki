# Dữ liệu & Đặc trưng

## 11 đặc trưng đầu vào

Mô hình dùng đúng 11 thông tin, **đúng thứ tự** khai báo trong `dac_trung.py` (`DAC_TRUNG`). Thứ tự quan trọng vì mô hình chỉ nhìn thấy con số, không thấy tên cột — mọi file khác đều lấy thứ tự từ đây để không bao giờ lệch cột.

| # | Tên | Tiếng Việt | Kiểu |
|---|---|---|---|
| 1 | `age` | Tuổi | năm |
| 2 | `fever` | Sốt | 0/1 |
| 3 | `temperature` | Nhiệt độ | °C |
| 4 | `cough` | Ho | 0/1 |
| 5 | `dyspnea` | Khó thở | 0/1 |
| 6 | `spo2` | SpO2 (oxy trong máu) | % |
| 7 | `respiratory_rate` | Nhịp thở | lần/phút |
| 8 | `chest_pain` | Đau ngực | 0/1 |
| 9 | `fatigue` | Mệt nhiều | 0/1 |
| 10 | `days_sick` | Số ngày bệnh | ngày |
| 11 | `comorbidity` | Bệnh nền | 0/1 |

Ba mức nguy cơ: `MUC_NGUY_CO = {0: "Thấp", 1: "Trung bình", 2: "Cao"}`.

### Vì sao KHÔNG dùng giới tính?

Dữ liệu có thu thập giới tính để **phân tích**, nhưng mô hình **không** dùng nó làm đặc trưng, vì hai lý do:
1. Tài liệu y khoa tham khảo không cho thấy giới tính làm đổi ngưỡng nguy hiểm của SpO2 hay nhịp thở.
2. Đưa vào mà không có cơ sở rõ ràng thì mô hình có thể học ra **thiên lệch** (cảnh báo nhẹ hơn cho một giới chỉ vì tình cờ trong dữ liệu mô phỏng). Không đưa vào là lựa chọn an toàn hơn.

## Sinh dữ liệu mô phỏng

`tao_du_lieu.py` sinh **2.000 ca mô phỏng** theo một **thang điểm nguy cơ** do học sinh viết (đã được bác sĩ duyệt), phân phối mục tiêu **50% Thấp : 30% Trung bình : 20% Cao**. Các ngưỡng nhịp thở theo tuổi lấy chung từ `quy_tac.py` nên không bao giờ lệch với Rule Engine.

## ⚠️ Giới hạn lớn nhất: đây là dữ liệu mô phỏng

> Học sinh viết quy tắc sinh nhãn, rồi mô hình học từ chính nhãn đó. Nên điểm cao trên tập test chỉ chứng minh mô hình **học thuộc được quy tắc**, KHÔNG chứng minh nó đúng về y khoa. Đây là **lập luận vòng tròn** — và giám khảo sẽ hỏi.

Vì vậy dự án có **hai kiểm chứng độc lập**, không sinh ra từ quy tắc của học sinh:
1. **[Bộ 20 ca kinh điển](Bo-20-ca-kinh-dien)** do bác sĩ duyệt.
2. **Đối chứng với dataset công khai** (Kaggle / Coswara / COUGHVID) qua trang Sàng lọc hàng loạt.

Xem thêm ở [Giới hạn — nêu thẳng](Gioi-han).

## Chia dữ liệu: 70 / 15 / 15

`huan_luyen.py` chia **70% train / 15% validation / 15% test**, dùng `stratify` để cả ba phần giữ đúng tỉ lệ 50:30:20.

- **train** — để mô hình học.
- **validation** — để hiệu chuẩn xác suất và chọn tham số.
- **test** — chỉ dùng đúng **một lần** ở cuối để báo cáo.

> Nếu dùng tập test để chỉnh tham số rồi lại báo cáo trên chính nó, kết quả sẽ đẹp giả tạo — lỗi **data leakage**, phổ biến nhất trong đề tài học sinh. Việc cắt test ra trước và không đụng tới cho đến cuối chính là để tránh lỗi này.
