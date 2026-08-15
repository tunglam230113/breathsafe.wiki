# FAQ giám khảo

Tổng hợp các câu hỏi giám khảo hay hỏi nhất và câu trả lời ngắn gọn. Chi tiết đầy đủ nằm ở hồ sơ dự án (`ho_so/20 câu phản biện.md`, `ho_so/bo_cau_hoi_kiem_tra.md`).

### "Vì sao cần AI, chỉ vài câu `if` không đủ à?"

Có baseline **`MoHinhChiQuyTac`** đúng để trả lời câu này: chỉ Rule Engine đạt Recall 0.850, còn hệ thống có AI đạt 0.917–0.967. AI **có** đóng góp. Nhưng ngược lại, AI một mình cũng không đủ: Rule Engine bắt được 3 ca kinh điển mà AI bỏ sót. Kết luận: **cần cả hai**, đó là lý do có kiến trúc 3 lớp.

### "Vì sao hệ thống đầy đủ có Accuracy thấp hơn chỉ dùng AI?"

Đánh đổi có chủ ý: Rule Engine đẩy nhiều ca lên Cao để **tăng Recall (0.917 → 0.967)**, chấp nhận báo động giả nhiều hơn. Trong y khoa, bỏ sót nguy hiểm hơn báo thừa. Đề tài tối ưu Recall, không tối ưu Accuracy. Xem [Kết quả & Đánh giá](Ket-qua-danh-gia).

### "Ai bảo đó là đáp án đúng của 20 ca?"

Bác sĩ đã duyệt và **ký** (cơ chế `BS_DA_KY` + `da_duyet_hop_le()` chặn tên giả). Nếu chưa ký, app tự hiển thị cảnh báo. Câu trả lời phải là **tờ giấy có chữ ký**, không phải "em tự nghĩ". Xem [Bộ 20 ca kinh điển](Bo-20-ca-kinh-dien).

### "Em có tự viết `health-core` không?"

Không. Phụ huynh viết và đăng lên PyPI — đã ghi rõ trong bảng "ai làm gì". Học sinh dùng như dùng scikit-learn: hiểu và gọi đúng, không tự cài đặt lại thuật toán. Xem [Tính trung thực học thuật](Trung-thuc-hoc-thuat).

### "Calibration là gì?"

Là hiệu chuẩn để "nguy cơ 80%" mà mô hình nói khớp với 80% đúng thực tế. Đo bằng ECE; mục tiêu < 0.05, đề tài đạt 0.017. Xem [Mô hình AI & Hiệu chuẩn](Mo-hinh-AI).

### "AI có thay được bác sĩ không?"

Không, và đề tài không cố gắng như vậy. Nguyên tắc cốt lõi: *AI không bao giờ được một mình kết luận một ca là AN TOÀN*. Ca TC16 (ngộ độc CO, SpO2 vẫn 98%) là bằng chứng hệ thống có điểm mù thật — cần bác sĩ hỏi bệnh sử.

### "Điểm yếu lớn nhất của đề tài?"

Dữ liệu là mô phỏng, không phải bệnh nhân thật → nguy cơ lập luận vòng tròn. Đề tài đối phó bằng hai kiểm chứng độc lập (20 ca bác sĩ duyệt + dataset công khai) và **nêu thẳng** giới hạn này. Xem [Giới hạn](Gioi-han).

### "Phần lý do trên màn hình có phải mô hình tự giải thích không?"

Không. Đó là các dấu hiệu quy tắc tự kiểm tra + feature importance trung bình, **không** phải giải thích từng ca. Giải thích thật cần SHAP, ngoài phạm vi đề tài. Sự trung thực này được ghi rõ ngay trong code (`_giai_thich_ai`).

### "Module tiếng ho có tính vào điểm nguy cơ không?"

Không. Nó là thí nghiệm **đứng riêng**, kết quả hiển thị trong ô riêng. Mức nguy cơ chỉ dựa trên dấu hiệu lâm sàng. Xem [Module tiếng ho](Module-tieng-ho).

---

Còn nhiều câu khác trong hồ sơ. Nguyên tắc chung khi trả lời: **thành thật về giới hạn, rõ ràng về phần mình tự làm, và dẫn được về bằng chứng** (file kết quả, chữ ký bác sĩ, biên bản phỏng vấn).
