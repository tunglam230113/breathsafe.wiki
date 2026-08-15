# Cài đặt & Chạy

Hướng dẫn đưa BreathSafe từ mã nguồn đến màn hình sàng lọc. Toàn bộ chạy trên Windows; các lệnh cũng dùng được trên macOS/Linux.

## Yêu cầu

- **Python 3.12** (khớp `python_version` ghim trong README triển khai).
- Kết nối mạng cho lần cài thư viện đầu tiên.
- (Tuỳ chọn) **micro** nếu muốn dùng nút ghi tiếng ho.

## Cài đặt (làm một lần)

```bash
pip install -r requirements.txt
python tao_du_lieu.py      # sinh 2.000 ca mô phỏng -> du_lieu_mo_phong.csv
python huan_luyen.py       # huấn luyện + đánh giá + lưu mo_hinh_breathsafe.joblib
```

Ba lệnh này chạy **theo thứ tự**: `huan_luyen.py` cần file dữ liệu do `tao_du_lieu.py` sinh ra, và `app.py` cần file mô hình `.joblib` do `huan_luyen.py` sinh ra. Thiếu bước nào thì bước sau báo lỗi rõ ràng, chỉ cần chạy bước trước.

Thư viện tính toán khó nằm trong gói `health-core` trên PyPI (đã có trong `requirements.txt`). Xem [Mô hình AI & Hiệu chuẩn](Mo-hinh-AI) và [Tính trung thực học thuật](Trung-thuc-hoc-thuat) để biết vì sao.

## Mở app

### Cách 1 — bản desktop (khuyến nghị khi trình bày)

> Nhấp đúp vào **`BreathSafe.bat`**

App mở như một cửa sổ phần mềm riêng (Chrome/Edge chế độ "app", không thanh địa chỉ). Đóng cửa sổ là app tự tắt. Ở bản này nút **Ghi tiếng ho** thu âm thẳng từ micro bằng Python, không phải xin quyền micro trình duyệt nên không bị Chrome chặn. `chay_desktop.py` tự truyền `--server.address 127.0.0.1` nên **không** lộ ra mạng LAN.

### Cách 2 — bản web (để phát triển)

```bash
streamlit run app.py --server.address localhost
```

> ⚠️ **Đừng bỏ cờ `--server.address localhost`.** File `.streamlit/config.toml` không còn ghim địa chỉ (để Hugging Face Spaces đọc được), nên lệnh trần `streamlit run app.py` sẽ lắng nghe trên **mọi card mạng** — người khác cùng mạng LAN có thể mở app và đọc trang Lịch sử ca.

## Chạy lại kết quả

Mỗi lần chạy `python huan_luyen.py` sẽ sinh lại các file kết quả:

| File | Nội dung |
|---|---|
| `ket_qua_so_sanh.csv` | Bảng so sánh 5 mô hình trên tập test |
| `ket_qua_ca_kinh_dien.csv` | Kết quả từng ca trong bộ 20 ca |
| `ket_qua_ca_kinh_dien_tong_hop.csv` | Tổng hợp: số ca khớp của "chỉ AI" và "hệ thống đầy đủ" |
| `reliability_diagram.png` | Biểu đồ độ tin cậy trước/sau hiệu chuẩn |
| `mo_hinh_breathsafe.joblib` | Mô hình đã huấn luyện (~7 MB) |

> **Quan trọng:** nếu chạy lại `huan_luyen.py` thì **phải cập nhật lại các con số trong báo cáo và README** cho khớp file kết quả. Một con số trong báo cáo không khớp file sinh ra nó là điều giám khảo phát hiện trong 30 giây.

## Triển khai lên Hugging Face Spaces

Repo song sinh của dự án được deploy dạng **Streamlit Space**. Khối YAML đầu README là cấu hình Space (`sdk: streamlit`, `app_file: app.py`, `sdk_version` khớp `requirements.txt`).

| Điểm | Lưu ý |
|---|---|
| **Cổng** | Spaces chỉ cho Streamlit dùng cổng mặc định 8501 — đừng thêm `port`. |
| **Địa chỉ** | Đừng thêm lại `address` vào `.streamlit/config.toml`. |
| **Micro** | Space không có micro nên nút Ghi tiếng ho tự tắt; chỉ dùng được qua ô tải file. |
| **Mô hình** | `mo_hinh_breathsafe.joblib` **phải** được đẩy lên, nếu không app dừng ở màn hình "Chưa có mô hình". |
| **Dữ liệu nhạy cảm** | `du_lieu_ho/` và `phan_hoi_bac_si.json` nằm trong `.gitignore` — kiểm tra `git status` trước khi commit. |

## Chạy test

Phần thư viện có bộ test riêng (xem kho `breathsafe-package`):

```bash
cd breathsafe-package
python -m pytest -v
```
