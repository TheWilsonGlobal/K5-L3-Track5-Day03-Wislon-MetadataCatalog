# Lab 3 · Catalog và lineage cho CaseCo

> Ví dụ hư cấu ở CaseCo. Ghi chép của nhóm trong giờ lab, xuất từ trang lab-ngay-3.html.

**Nhóm:** Wilson (solo — `@TheWilsonGlobal`)
**Ngày:** 02/12/2026

## Phân công

| Mảng | Người làm |
| --- | --- |
| Nghiệp vụ: thuật ngữ, catalog, golden record | TheWilsonGlobal (tự mô phỏng solo) |
| Kỹ thuật: chạy pipeline, lineage tự động, tìm lỗi | TheWilsonGlobal (tự mô phỏng solo) |

## Câu hỏi kỹ thuật

1. Kênh nào có một tuần giảm khoảng 18%? Có mấy kênh như vậy?
   - Có **2 kênh** giảm khoảng 18–19% trong một tuần: `doanh_nghiep` giảm **-18,4%** ở tuần bắt đầu `2026-11-16` (từ 30.393.000 xuống 24.801.000 đồng) và `doi_tac` giảm **-18,9%** ở tuần bắt đầu `2026-11-23` (từ 42.556.000 xuống 34.519.025 đồng).
2. Nếu `thanh_toan` đổi, những bảng nào phía sau bị ảnh hưởng?
   - Chạy `python scripts/lineage.py --tac-dong thanh_toan` cho thấy **4 bảng** phía sau bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.
3. Mức giảm nào là lỗi dữ liệu, mức nào là dao động thật? Bằng chứng:
   - `doi_tac` tuần `2026-11-23` (`-18,9%`) là **lỗi dữ liệu**: số chuyến thực tế tăng từ `280` lên `294`, nhưng `du-lieu/raw/thanh_toan.csv` có **67 dòng** của đối tác `HK02` (từ `2026-11-23` đến `2026-11-29`) ghi cột `don_vi = 'nghin_VND'` thay vì `'VND'` (ví dụ `so_tien = 102`), và `du-lieu/sql/03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(t.so_tien)` mà không kiểm tra hay quy đổi `don_vi`.
   - `doanh_nghiep` tuần `2026-11-16` (`-18,4%`) là **dao động thật**: toàn bộ giao dịch vẫn dùng `don_vi = 'VND'`, số chuyến giảm tương ứng từ `205` xuống `172` chuyến (doanh thu bình quân ~144–148 nghìn đồng/chuyến giữ ổn định).
4. Ba định nghĩa “chuyến hoàn thành” cho ba con số nào?
   - Định nghĩa A (`du-lieu/sql/phan-tich/dinh-nghia-a.sql` · Vận hành, `chuyen_di` `trang_thai = 'hoan_thanh'`): **5.083** chuyến.
   - Định nghĩa B (`du-lieu/sql/phan-tich/dinh-nghia-b.sql` · Tài chính, `thanh_toan` `thanh_cong` không hoàn tiền trong 7 ngày): **4.894** chuyến.
   - Định nghĩa C (`du-lieu/sql/phan-tich/dinh-nghia-c.sql` · Marketing, `su_kien_ung_dung` đặt không hủy trong 120 giây): **5.247** lượt.

## Phiếu chấm của quan sát viên

| Tiêu chí | Điểm | Ghi chú |
| --- | --- | --- |
| Thuật ngữ đủ ba thành phần | 20 | Tự đánh giá solo: cả 10 thuật ngữ đều có sự kiện, khoảng thời gian (UTC+7), hệ thống nguồn và ngoại lệ |
| Người duyệt đúng tầng | 20 | Tự đánh giá solo: thuật ngữ đơn khối do Trưởng khối ký; thuật ngữ liên khối do Chủ tịch hội đồng dữ liệu ký |
| Catalog có owner nghiệp vụ | 20 | Tự đánh giá solo: đủ 11/11 dòng, owner là chức danh nghiệp vụ, tách bạch steward và custodian |
| Lineage và lỗi | 20 | Tự đánh giá solo: chỉ ra đủ 6 cạnh SQL, tìm đúng 67 dòng `nghin_VND` của `HK02` và phân biệt với dao động thật |
| Hợp đồng kiểm tra được | 20 | Tự đánh giá solo: có đơn vị VND, 5 quy tắc có ngưỡng bằng số, báo trước 14 ngày qua `#data-contracts` |
| Tổng | 100/100 | Tự đánh giá nháp của nhóm solo Wilson (chờ giảng viên chấm chính thức) |
