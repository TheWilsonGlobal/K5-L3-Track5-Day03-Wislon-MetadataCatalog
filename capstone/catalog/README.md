# Catalog dữ liệu CaseCo

> Ví dụ hư cấu ở CaseCo. Owner của file này: steward dữ liệu. Bắt đầu ở Lab 3 (Ngày 3), cập nhật suốt khóa.

Catalog trả lời: có dữ liệu gì, ở đâu, của ai, nghĩa là gì. Lineage nằm ở các file `lineage-*.md` cùng thư mục.

Quy tắc, kiểm tra tự động sẽ báo lỗi nếu sai:

- Owner là **một chức danh**, không phải một đơn vị. IT và Data Engineering là custodian, không làm owner.
- Cột “Dữ liệu cá nhân” ghi **Có** hoặc **Không**.
- Mỗi bộ dữ liệu xuất hiện trong một sơ đồ lineage phải có một dòng ở đây.
- Mô tả do AI viết mà chưa ai duyệt: mở đầu bằng `[AI, chưa duyệt]`. Dòng đó chưa được tính là đã có mô tả.

| Bộ dữ liệu | Mô tả | Owner | Steward | Custodian | Dữ liệu cá nhân | CDE | Nguồn tạo ra |
| --- | --- | --- | --- | --- | --- | --- | --- |
| su_kien_ung_dung | Nhật ký sự kiện đặt, hủy, kết thúc chuyến trên ứng dụng đặt xe | Trưởng khối Vận hành | Data Steward Khối Vận hành | Data Engineering | Không | chuyen_id, loai, luc | Ứng dụng đặt xe |
| chuyen_di | Dữ liệu gốc từng chuyến đi trên ứng dụng kèm kênh, trạng thái và giá cước | Trưởng khối Vận hành | Data Steward Khối Vận hành | Data Engineering | Có | chuyen_id, kenh, trang_thai, ket_thuc_luc, gia_cuoc_vnd | Ứng dụng đặt xe |
| thanh_toan | Dữ liệu giao dịch thanh toán và hoàn tiền cho từng chuyến đi | Trưởng khối Tài chính | Data Steward Khối Tài chính | Data Engineering | Không | thanh_toan_id, chuyen_id, so_tien, don_vi, trang_thai | Hệ thống thanh toán |
| stg_chuyen_di | Bảng staging lọc các chuyến đi có trạng thái hoàn thành | Trưởng khối Vận hành | Data Steward Khối Vận hành | Data Engineering | Có | chuyen_id, kenh, ket_thuc_luc, gia_cuoc_vnd | du-lieu/sql/01_stg_chuyen_di.sql |
| stg_thanh_toan | Bảng staging lọc các giao dịch thanh toán thành công (giữ nguyên cột đơn vị) | Trưởng khối Tài chính | Data Steward Khối Tài chính | Data Engineering | Không | chuyen_id, so_tien, don_vi, thanh_toan_luc | du-lieu/sql/02_stg_thanh_toan.sql |
| doanh_thu_theo_kenh | Bảng tổng hợp số chuyến hoàn thành và tổng tiền thanh toán theo ngày và kênh | Trưởng khối Tài chính | Data Steward Khối Tài chính | Data Engineering | Không | ngay, kenh, so_chuyen, doanh_thu_vnd | du-lieu/sql/03_doanh_thu_theo_kenh.sql |
| dashboard_doanh_thu | Bảng tổng hợp doanh thu theo tuần (bắt đầu thứ Hai) và % biến động tuần | Trưởng nhóm Phân tích kinh doanh | Data Steward Phân tích kinh doanh | Nhóm Phân tích kinh doanh | Không | tuan_bat_dau, kenh, doanh_thu_vnd, thay_doi_pct | du-lieu/sql/04_dashboard_doanh_thu.sql |
| phan_bo_ngan_sach | Bảng tính tỷ trọng phân bổ ngân sách quảng cáo tuần tới theo doanh thu tuần gần nhất | Trưởng khối Marketing | Data Steward Khối Marketing | Nhóm Phân tích kinh doanh | Không | tuan_bat_dau, kenh, ty_le_ngan_sach_pct | du-lieu/sql/05_phan_bo_ngan_sach.sql |
| tai_xe_ung_dung | Thông tin tài xế tự cập nhật trên ứng dụng tài xế (có thể chứa bản ghi trùng đuôi `-B`) | Trưởng khối Vận hành | Data Steward Khối Vận hành | Đội Ứng dụng di động | Có | tai_xe_id, sdt, bien_so | Ứng dụng tài xế |
| tai_xe_ho_so | Hồ sơ tài xế đã được Nhóm Quản lý tài xế kiểm tra và xác minh giấy tờ | Trưởng khối Vận hành | Data Steward Khối Vận hành | Nhóm Quản lý tài xế | Có | tai_xe_id, ho_ten, bien_so | Nhóm Quản lý tài xế |
| tai_xe_thanh_toan | Thông tin tài xế và tài khoản ngân hàng nhận tiền trong hệ thống thanh toán | Trưởng khối Tài chính | Data Steward Khối Tài chính | Đội Hệ thống thanh toán | Có | tai_xe_id, tai_khoan_nhan_tien | Hệ thống thanh toán |

Cột CDE: ghi tên các cột là phần tử dữ liệu trọng yếu (sai thì ảnh hưởng lớn, hoặc vào báo cáo quan trọng), ví dụ `gia_cuoc_vnd`.
