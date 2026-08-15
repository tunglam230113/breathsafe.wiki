# Module phân loại tiếng ho (đứng RIÊNG)

App có thể huấn luyện một mô hình chỉ **nghe tiếng ho** để đoán "ho của người khỏe" hay "ho bất thường". Liên quan: `am_thanh.py`, `huan_luyen_tieng_ho.py`, `chuan_bi_coughvid.py`.

> ⚠️ **Đây là một thí nghiệm đứng riêng, KHÔNG cộng vào mức nguy cơ của hệ thống chính.** Khi có mô hình, app hiện kết quả của nó trong một ô riêng có ghi rõ điều đó.

## Nói cho đúng khi trình bày

Đừng nói *"AI nghe tiếng ho rồi chấm điểm nguy cơ"* — **điều đó không đúng**. Mức nguy cơ của hệ thống chính dựa trên **dấu hiệu lâm sàng** (SpO2, nhịp thở, triệu chứng), hoàn toàn không dùng âm thanh.

Theo nhiều nghiên cứu lớn, sàng lọc bệnh qua tiếng ho hoạt động **kém** ngoài thực tế. Vì vậy phải báo cáo **đúng con số AUC/ECE đo được** (xem `ket_qua_tieng_ho.csv`), kể cả khi khiêm tốn.

## Kiểm tra pipeline (không cần dữ liệu)

```bash
python huan_luyen_tieng_ho.py --tu-kiem
```

## Huấn luyện thật với COUGHVID (khuyến nghị)

COUGHVID dùng **nhãn của chuyên gia**, khớp tốt hơn Coswara.

```bash
# 1. Cài ffmpeg (một lần) vì COUGHVID là .webm:
winget install Gyan.FFmpeg
#    Cài xong PHẢI mở cửa sổ lệnh MỚI để nhận ffmpeg.
# 2. Đặt metadata_compiled.csv cạnh script, file .webm vào thư mục du_lieu_ho/
python chuan_bi_coughvid.py    # tạo nhan_tieng_ho.csv từ nhãn chuyên gia
python huan_luyen_tieng_ho.py  # train + đánh giá + lưu mô hình
```

`chuan_bi_coughvid.py` tự gán nhãn nhị phân theo **đa số chuyên gia**, **bỏ qua** các đoạn bác sĩ bất đồng, và **đếm số ca bất đồng đó** — một điểm trung thực đáng đưa vào báo cáo. Dùng Coswara (file `.wav`, không cần ffmpeg) cũng được nhưng nhãn kém khớp hơn.

## Trích đặc trưng

`am_thanh.py` ghi âm và trích đặc trưng **MFCC** từ tiếng ho (dùng `librosa`). Toàn bộ phần xử lý âm thanh khó nằm trong `health-core`.

## Dữ liệu nhạy cảm

Thư mục `du_lieu_ho/` (bản ghi tiếng ho) nằm trong `.gitignore` — **không** đẩy lên GitHub/Spaces. Thu mẫu âm thanh phải có **phiếu đồng ý**.
