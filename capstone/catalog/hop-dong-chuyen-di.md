# Data contract · Bảng dữ liệu chuyến đi (`chuyen_di`)

> Ví dụ hư cấu ở CaseCo. Hợp đồng giữa bên tạo dữ liệu và các bên dùng. Thay đổi hợp đồng là một quyết định: ghi vào `capstone/quyet-dinh/`.

**Bên tạo (owner):** Trưởng khối Vận hành
**Custodian:** Data Engineering
**Phiên bản:** 1.0.0
**Ngày hiệu lực:** 2026-12-02

## Schema và ý nghĩa

| Trường | Kiểu | Bắt buộc | Ý nghĩa |
| --- | --- | --- | --- |
| chuyen_id | văn bản | Có | Mã chuyến, duy nhất |
| hanh_khach_id | văn bản | Có | Mã hành khách |
| tai_xe_id | văn bản | | Mã tài xế; trống nếu hủy trước khi có tài xế nhận |
| kenh | văn bản | Có | ung_dung, doi_tac hoặc doanh_nghiep |
| doi_tac_id | văn bản | | Mã đối tác khi kenh là doi_tac |
| trang_thai | văn bản | Có | hoan_thanh hoặc huy |
| dat_luc | thời điểm | Có | Lúc khách đặt, giờ Việt Nam |
| ket_thuc_luc | thời điểm | | Lúc tài xế bấm kết thúc chuyến |
| gia_cuoc_vnd | số nguyên | | Giá cước chuyến đi tính bằng đồng Việt Nam (VND), đã gồm VAT, chưa gồm tiền thưởng hoặc phụ phí ngoài ứng dụng; bắt buộc khi `trang_thai = 'hoan_thanh'` |

## Chất lượng

| Quy tắc | Ngưỡng | Đo bằng |
| --- | --- | --- |
| Mã chuyến duy nhất và không trống | 100% dòng có `chuyen_id` duy nhất | Truy vấn kiểm tra trên `chuyen_di`: `SELECT COUNT(DISTINCT chuyen_id) = COUNT(*) FROM chuyen_di` trước 06:00 mỗi ngày |
| Kênh hợp lệ và không trống | 0% dòng thiếu `kenh` hoặc ngoài `{ung_dung, doi_tac, doanh_nghiep}` | Truy vấn kiểm tra trên `chuyen_di`: `SELECT COUNT(*) FROM chuyen_di WHERE kenh NOT IN ('ung_dung','doi_tac','doanh_nghiep') OR kenh IS NULL` = 0 |
| Chuyến hoàn thành phải có `gia_cuoc_vnd` và `ket_thuc_luc` | ≥ 99,9% dòng `trang_thai = 'hoan_thanh'` có `gia_cuoc_vnd >= 10000` và `ket_thuc_luc IS NOT NULL` | Truy vấn kiểm tra bổ sung trên `chuyen_di` trước khi chạy `01_stg_chuyen_di.sql` (hiện file SQL gốc chưa có bước chặn này) |
| Giá trị `doi_tac_id` đầy đủ cho kênh đối tác | 100% dòng có `kenh = 'doi_tac'` phải có `doi_tac_id` không trống | Truy vấn kiểm tra trên `chuyen_di`: `SELECT COUNT(*) FROM chuyen_di WHERE kenh = 'doi_tac' AND (doi_tac_id IS NULL OR doi_tac_id = '')` = 0 |
| Độ trễ đồng bộ dữ liệu hằng ngày | Dữ liệu ngày T-1 có mặt trước 05:30 UTC+7 (tỷ lệ đúng hạn ≥ 99,5% mỗi tháng) | Kiểm tra dấu thời gian hoàn tất đồng bộ bảng `chuyen_di` lúc 05:30 sáng hằng ngày |

## Thay đổi

**Báo trước (ngày):** 14
**Báo qua:** Kênh `#data-contracts` và email thông báo thay đổi schema/định nghĩa tới toàn bộ bên dùng
**Ai duyệt thay đổi:** Trưởng khối Vận hành

## Bên dùng

| Bên dùng | Dùng vào việc gì | Người nhận thông báo |
| --- | --- | --- |
| Khối Tài chính | Đối soát doanh thu chuyến đi với hệ thống thanh toán và báo cáo tài chính | Trưởng khối Tài chính |
| Khối Vận hành | Theo dõi số chuyến hoàn thành, hiệu suất tài xế và vận hành đội xe | Trưởng khối Vận hành |
| Marketing | Tính tỷ trọng doanh thu theo kênh để phân bổ ngân sách quảng cáo tuần | Trưởng khối Marketing |
| Nhóm Phân tích kinh doanh | Làm mới dashboard doanh thu tuần và phân tích xu hướng kênh | Trưởng nhóm Phân tích kinh doanh |
