# Giao diện — 7 trang

Giao diện viết bằng **Streamlit** (`app.py`), có 7 trang. Mở bằng `BreathSafe.bat` (desktop) hoặc `streamlit run app.py --server.address localhost` (web) — xem [Cài đặt & Chạy](Cai-dat-va-chay).

| Trang | Việc nó làm |
|---|---|
| **Sàng lọc** | Nhập một ca → mức nguy cơ + lý do + khuyến nghị. Có nút **tải phiếu kết quả** ra HTML, mở bằng trình duyệt rồi Ctrl+P để in hoặc lưu PDF. |
| **Sàng lọc hàng loạt** | Tải lên CSV nhiều ca, chấm cả bộ một lượt, tải kết quả về. Nếu file có cột `expected` hoặc `risk_level`, app tự chấm điểm và đếm **số ca Cao bị bỏ sót** — công cụ để làm mục "đối chứng dataset công khai". |
| **Lịch sử ca** | Mọi ca đã sàng lọc trong phiên, kèm biểu đồ phân bố mức nguy cơ và **tỉ lệ kết luận đến từ quy tắc so với từ AI**. Tải về CSV. Chỉ nằm trong bộ nhớ — tắt app là mất, không lưu lén file bệnh nhân nào. |
| **Phản hồi bác sĩ** | Ghi lại ý kiến bất đồng của nhân viên y tế để `retrain.py` học lại (feedback loop). |
| **Ca lâm sàng** | Bộ 20 ca kinh điển, kèm nút **chạy lại tại chỗ** bằng đúng mô hình app đang nạp. |
| **Về hệ thống** | Ba lớp an toàn, bốn cơ chế, bảng so sánh mô hình, reliability diagram. |
| **Giới hạn** | Những gì hệ thống không làm được — nêu thẳng. |

## Vài điểm thiết kế đáng chú ý

- **Minh bạch nguồn kết luận:** mỗi kết quả ghi rõ đến từ **quy tắc / AI / hậu kiểm** (trường `nguon` trong `KetQua`). Người xem biết ngay lớp nào quyết định.
- **Không lưu dữ liệu bệnh nhân:** trang Lịch sử ca chỉ giữ trong RAM của phiên; đóng app là xoá sạch.
- **Chặn dữ liệu bẩn:** trang Sàng lọc hàng loạt xử lý được file CSV có ô ghi chữ ("khong do", "97%") mà không làm chết cả file — nhờ chốt chặn kiểu dữ liệu trong `he_thong.py` (xem [Kiến trúc 3 lớp](Kien-truc-3-lop)).
- **Phiếu in được:** phiếu kết quả xuất HTML để in/PDF, dùng khi bàn giao cho tuyến trên.

## Feedback loop (Phản hồi bác sĩ → retrain)

Trang Phản hồi bác sĩ ghi các ca mà nhân viên y tế **không đồng ý** với AI, kèm lý do, vào `phan_hoi_bac_si.json` (file này nằm trong `.gitignore`, không đẩy lên). `retrain.py` huấn luyện lại mô hình với data gốc + data phản hồi, trong đó **data phản hồi có trọng số cao hơn** vì là kiến thức chuyên môn đã kiểm chứng. Xem cơ chế ở [Mô hình AI & Hiệu chuẩn](Mo-hinh-AI).
