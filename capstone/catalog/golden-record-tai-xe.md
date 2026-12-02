# Golden record · Tài xế

> Ví dụ hư cấu ở CaseCo. Ba hệ thống cùng giữ thông tin tài xế: `tai_xe_ung_dung`, `tai_xe_ho_so`, `tai_xe_thanh_toan`. File này ghi quy tắc chọn nguồn (survivorship) cho từng trường.

**Owner của dữ liệu tài xế:** Trưởng khối Vận hành
**Steward:** Data Steward Khối Vận hành

| Trường | Nguồn ưu tiên 1 | Nguồn ưu tiên 2 | Khi hai nguồn mâu thuẫn |
| --- | --- | --- | --- |
| Họ tên | `tai_xe_ho_so` | `tai_xe_thanh_toan` | Luôn lấy `tai_xe_ho_so` vì đã đối chiếu CCCD/giấy tờ (ví dụ `TX0023`: lấy `Hoàng Thị An` có dấu thay vì `Hoang Thi An` hoặc viết hoa không dấu). |
| Số điện thoại liên lạc | `tai_xe_thanh_toan` | `tai_xe_ung_dung` | Lấy nguồn có `cap_nhat` mới hơn giữa `tai_xe_thanh_toan` và `tai_xe_ung_dung` nếu đã qua OTP; với `TX0023` (`2026-11-05` vs `2024-12-03`), tạm giữ `09xx xxx 802` nhưng gửi thông báo xác nhận OTP trước khi khóa số cũ. |
| Biển số xe | `tai_xe_ho_so` | `tai_xe_ung_dung` | Không ghi đè tự động khi `tai_xe_ung_dung` khác `tai_xe_ho_so` (ví dụ `TX0023`: `51A-xxx.63` vs `51A-xxx.12`); giữ `tai_xe_ho_so` và mở yêu cầu Nhóm Quản lý tài xế kiểm tra giấy đăng ký xe mới trong 24 giờ. |
| Tài khoản nhận tiền | `tai_xe_thanh_toan` | `tai_xe_ho_so` | Chỉ lấy `tai_xe_thanh_toan`; nếu có yêu cầu đổi tài khoản hoặc mâu thuẫn tên chủ tài khoản với `tai_xe_ho_so.ho_ten`, tạm giữ chi trả và yêu cầu Data Steward Khối Tài chính xác minh thủ công (không gộp tự động). |

## Bản ghi trùng

Ứng dụng tài xế có các mã kết thúc bằng `-B`: cùng một người đăng ký hai lần. Quy tắc gộp của nhóm:

- Phát hiện bản ghi trùng (`TX0007-B`, `TX0031-B`, `TX0058-B`, `TX0084-B`, `TX0102-B` trong `tai_xe_ung_dung`) bằng cách đối chiếu cặp `(tai_xe_ho_so.ho_ten chuẩn hóa, bien_so)` hoặc `tai_khoan_nhan_tien` với mã gốc không có hậu tố `-B`.
- Giữ mã tài xế gốc đã xác minh trong `tai_xe_ho_so` (không có `-B`) làm mã chính thức trên golden record; lưu mã `-B` vào bảng ánh xạ `tai_xe_id_cu -> tai_xe_id_chinh` để không mất lịch sử.
- Toàn bộ chuyến đi cũ gắn với mã `-B` trong `chuyen_di` được ánh xạ về mã gốc thông qua bảng ánh xạ (giữ nguyên nhật ký gốc để kiểm toán, chỉ hợp nhất ở tầng phân tích/báo cáo).
- Mọi thao tác gộp và khóa tài khoản `-B` phải được Data Steward Khối Vận hành đối soát giấy tờ và **Trưởng khối Vận hành** phê duyệt trước khi áp dụng.
