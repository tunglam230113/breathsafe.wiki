# Giới hạn — nêu thẳng

Nêu thẳng giới hạn là một phần của tính trung thực khoa học. Giám khảo đánh giá cao đề tài biết rõ mình yếu ở đâu hơn đề tài giấu.

1. **Dữ liệu là mô phỏng, không phải bệnh nhân thật.** Đây là giới hạn lớn nhất. Học sinh viết quy tắc sinh nhãn, rồi mô hình học từ nhãn đó — nên điểm cao trên tập test chỉ chứng minh mô hình *học thuộc được quy tắc*, KHÔNG chứng minh nó đúng về y khoa (lập luận vòng tròn). Vì vậy có hai kiểm chứng độc lập: [bộ 20 ca kinh điển](Bo-20-ca-kinh-dien) do bác sĩ duyệt, và đối chứng dataset công khai.

2. **Máy đo SpO2 có thể đánh lừa hệ thống.** Người ngộ độc khí CO vẫn hiện SpO2 98% — hệ thống bỏ sót ca **TC16**. Bằng chứng rõ nhất cho thấy AI không thay được bác sĩ hỏi bệnh sử.

3. **Phần "lý do" chưa phải giải thích thật của mô hình.** Random Forest có 200 cây, không thể nói chính xác vì sao nó chọn mức này cho ca này. Muốn làm đúng phải dùng **SHAP** — ngoài phạm vi đề tài.

4. **Có thể có thiên lệch.** Người sống lâu năm ở vùng núi cao thường có SpO2 nền thấp hơn — hệ thống có thể báo động thừa với nhóm này.

5. **Ranh giới 3 mức nguy cơ do học sinh chọn** để tỉ lệ ra 50:30:20. Thực tế ranh giới là mờ, không sắc nét.

6. **n = 3 nhân viên y tế không đủ để kết luận thống kê.** Đây là đánh giá định tính khám phá, không phải nghiên cứu thống kê.

## Hai ca hệ thống vẫn bỏ sót

| Ca | Vì sao bỏ sót |
|---|---|
| **TC16** — ngộ độc khí CO | Máy đo SpO2 vẫn hiện 98% vì CO gắn vào hemoglobin giống oxy. Không chỉ số sinh tồn nào bất thường → mọi lớp đều "thấy" ca bình thường. |
| **TC18** — lao kê | Sốt kéo dài 21 ngày nhưng dấu hiệu hô hấp nhẹ, không trúng ngưỡng cấp tính nào. |

Cả hai được giữ nguyên trong bộ ca **cố tình** — để cho thấy hệ thống có điểm mù thật, và điểm mù đó nằm ở chỗ *"triệu chứng sinh tồn bình thường không có nghĩa là an toàn"*.

## Checklist bắt buộc trước khi đem đi thi

- [ ] Bác sĩ duyệt và **ký** bộ quy tắc trong `quy_tac.py`
- [ ] Bác sĩ duyệt và **ký** bộ 20 ca trong `ca_kinh_dien.py`, rồi đổi `BS_DA_KY = True`
- [ ] Đối chứng với ít nhất 1 dataset công khai (Kaggle / Coswara / COUGHVID)
- [ ] Thu mẫu âm thanh ho **có phiếu đồng ý**
- [ ] Phỏng vấn 3 nhân viên y tế, ghi biên bản

> Không có chữ ký bác sĩ, các nhãn "đáp án đúng" chỉ là ý kiến của học sinh.
