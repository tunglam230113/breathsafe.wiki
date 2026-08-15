# Tính trung thực học thuật

Phần này quan trọng ngang phần kỹ thuật ở một cuộc thi KHKT. Nguyên tắc: **người lớn hỗ trợ là chuyện được phép và bình thường — thứ bị cấm là GIẤU sự hỗ trợ đó.**

## Bảng "ai làm gì"

| Thành phần | HS tự làm | Có hỗ trợ | Dùng thư viện |
|---|:---:|:---:|:---:|
| Ý tưởng đề tài | ✅ | | |
| Bộ quy tắc lâm sàng (`quy_tac.py`) | ✅ viết | ✅ BS duyệt | |
| Thang điểm sinh dữ liệu (`tao_du_lieu.py`) | ✅ | ✅ BS duyệt | |
| 20 ca kinh điển (`ca_kinh_dien.py`) | ✅ soạn | ✅ BS duyệt + ký | |
| Ghép 3 lớp an toàn (`he_thong.py`) | ✅ | ✅ GV debug | |
| Train Random Forest | | | ✅ scikit-learn |
| **Thư viện `health-core`** (calibration, OOD, âm thanh, feedback loop) | | **❌ HS không viết — phụ huynh viết và đăng lên PyPI** | ✅ sklearn, scipy, librosa |
| Hiểu và gọi đúng `health-core` vào hệ thống | ✅ | | |
| Giao diện (`app.py`) | ✅ | | ✅ Streamlit |
| Phỏng vấn nhân viên y tế | ✅ | ✅ PH dẫn đi | |
| Viết báo cáo | ✅ | ✅ GV sửa văn | |

## Câu trả lời mẫu khi bị hỏi

**"Em có tự viết hết không?"**

> *"Em dùng thư viện scikit-learn để train Random Forest, giống như dùng máy tính bỏ túi để giải toán — em hiểu thuật toán hoạt động ra sao, nhưng không tự lập trình lại từ đầu vì điều đó không phải mục tiêu của đề tài."*

**"`health-core` là thư viện của ai? Em có tự viết không?"**

> *"Thư viện đó không phải em viết ạ. Bố em viết và đăng lên PyPI — em có ghi rõ trong bảng 'ai làm gì'. Em dùng nó giống như em dùng scikit-learn: em hiểu nó làm gì và vì sao đề tài em cần nó, nhưng em không tự lập trình lại các thuật toán bên trong.*
>
> *Phần em tự làm và chịu trách nhiệm hoàn toàn là: bộ quy tắc cảnh báo đỏ, kiến trúc 3 lớp an toàn, bộ 20 ca lâm sàng kinh điển, cách sinh dữ liệu, giao diện, và việc ghép tất cả lại. Nếu thầy cô muốn hỏi em bất kỳ dòng nào trong những phần đó, em xin trả lời ạ."*

Nếu bị hỏi tiếp **"em có hiểu calibration là gì không?"** — phải trả lời được (câu trả lời có sẵn ở trang **Về hệ thống** của app và ở [Mô hình AI & Hiệu chuẩn](Mo-hinh-AI)). Dùng thư viện mà không hiểu thì mới đáng trách; dùng thư viện của người khác mà hiểu rõ mình đang dùng gì thì hoàn toàn bình thường.

## Vì sao phải khai thật

Giám khảo tra PyPI mất 30 giây: package đăng gần ngày thi, tác giả là người lớn. Nếu bảng "ai làm gì" đã ghi sẵn điều đó thì **không có gì để bới** — người lớn hỗ trợ là được phép. Nhưng nếu bảng ghi "HS tự làm" mà thực tế không phải, thì không chỉ mất điểm phần thư viện: **mọi phần khác đều bị nghi ngờ**, kể cả những phần học sinh thật sự tự làm.

> Khai thật chính là thứ **bảo vệ** công sức thật của học sinh.
