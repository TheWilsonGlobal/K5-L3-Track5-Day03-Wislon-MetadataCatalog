# Lineage · Doanh thu theo kênh

> Ví dụ hư cấu ở CaseCo. Owner của lineage này là owner của bảng doanh thu theo kênh (ghi trong `README.md`). Vẽ tay ở Lab 3, rồi so với `lineage-tu-dong.md` do `scripts/lineage.py --ghi` sinh ra.

Mọi tên trong sơ đồ phải có một dòng trong catalog (`README.md`).

```mermaid
flowchart LR
    su_kien_ung_dung --> chuyen_di
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Bước | Bộ dữ liệu | Phép biến đổi | Có thể làm đổi con số? | Đổi thì ai phải được báo |
| --- | --- | --- | --- | --- |
| 1 | `stg_chuyen_di` | Lọc `trang_thai = 'hoan_thanh'` từ `chuyen_di` | Có (thay đổi quy tắc lọc trạng thái sẽ đổi mẫu số chuyến) | Trưởng khối Vận hành, Trưởng khối Tài chính |
| 2 | `stg_thanh_toan` | Lọc `trang_thai = 'thanh_cong'` từ `thanh_toan`, giữ cột `don_vi` không chuẩn hóa | Có (không chặn hoặc quy đổi `don_vi != 'VND'` làm sai giá trị tiền) | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh |
| 3 | `doanh_thu_theo_kenh` | `LEFT JOIN` `stg_chuyen_di` với `stg_thanh_toan` theo `chuyen_id`, cộng `SUM(t.so_tien)` và nhóm theo `date(ket_thuc_luc), kenh` | Có (cộng trực tiếp `so_tien` bất kể `don_vi` là `VND` hay `nghin_VND`) | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng khối Marketing |
| 4 | `dashboard_doanh_thu` | Gom theo tuần bắt đầu thứ Hai và tính `thay_doi_pct` so với tuần trước | Có (sai lệch từ `doanh_thu_theo_kenh` làm sai % biến động tuần) | Trưởng nhóm Phân tích kinh doanh, Trưởng khối Marketing |
| 5 | `phan_bo_ngan_sach` | Tính `ty_le_ngan_sach_pct` theo tỷ trọng `doanh_thu_vnd` tuần gần nhất | Có (kênh bị lỗi đơn vị tiền sẽ bị giảm tỷ trọng ngân sách oan) | Trưởng khối Marketing, Trưởng khối Tài chính |

## Phân tích tác động

Nếu `thanh_toan` đổi, theo lineage của nhóm, các bộ dữ liệu bị ảnh hưởng: `stg_thanh_toan`, `doanh_thu_theo_kenh`, `dashboard_doanh_thu`, `phan_bo_ngan_sach`.

Người phải được báo trước: Trưởng khối Tài chính (owner `thanh_toan`, `stg_thanh_toan`, `doanh_thu_theo_kenh`), Trưởng nhóm Phân tích kinh doanh (owner `dashboard_doanh_thu`), Trưởng khối Marketing (owner `phan_bo_ngan_sach`).

## Kết quả của mảng kỹ thuật

- Chạy `scripts/chay_pipeline.py` thấy hai mức giảm khoảng 18–19%: `doanh_nghiep` giảm **-18,4%** ở tuần `2026-11-16` (24.801.000 đồng so với 30.393.000 đồng) và `doi_tac` giảm **-18,9%** ở tuần `2026-11-23` (34.519.025 đồng so với 42.556.000 đồng).
- Kiểm tra `du-lieu/raw/thanh_toan.csv` và `03_doanh_thu_theo_kenh.sql`: `doi_tac` tuần `2026-11-23` là **lỗi dữ liệu** — số chuyến tăng từ `280` lên `294` chuyến, nhưng có **67 giao dịch** của đối tác `HK02` (từ `2026-11-23` đến `2026-11-29`) gửi cột `don_vi = 'nghin_VND'` thay vì `'VND'` (ví dụ `so_tien = 102` thay vì `102000`), và `03_doanh_thu_theo_kenh.sql` cộng thẳng `SUM(t.so_tien)` không quy đổi đơn vị.
- Kiểm tra `doanh_nghiep` tuần `2026-11-16`: toàn bộ giao dịch dùng `don_vi = 'VND'`, số chuyến giảm thật từ `205` xuống `172` chuyến (doanh thu bình quân ~144–148 nghìn đồng/chuyến ổn định) -> đây là **dao động thật** của thị trường.
- Ba truy vấn `du-lieu/sql/phan-tich/dinh-nghia-{a,b,c}.sql` cho ba con số khác nhau giai đoạn 2/11–29/11/2026: Định nghĩa A (`chuyen_di`) = **5.083**, Định nghĩa B (`thanh_toan` trừ hoàn tiền ≤ 7 ngày) = **4.894**, Định nghĩa C (`su_kien_ung_dung` không hủy trong 120 giây) = **5.247**.

## So với lineage tự động

> Sau khi chạy `python3 scripts/lineage.py --ghi`, ghi ít nhất một điểm khác giữa sơ đồ vẽ tay ở trên
> và `lineage-tu-dong.md`, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai).

- Điểm giống nhau: cả hai sơ đồ đều bắt đúng 6 cạnh SQL từ `chuyen_di` và `thanh_toan` qua các bảng staging đến `phan_bo_ngan_sach`.
- Điểm khác biệt: bản vẽ tay có **7 cạnh** (gồm thêm cạnh `su_kien_ung_dung --> chuyen_di` do ứng dụng ghi ngoài SQL), trong khi `scripts/lineage.py --ghi` chỉ phân tích `du-lieu/sql/0*.sql` nên **không thấy** cạnh `su_kien_ung_dung --> chuyen_di`, **không thấy** bước nguồn bên ngoài (file CSV đối tác `HK02` đẩy vào `thanh_toan` nơi xảy ra đổi đơn vị `nghin_VND`), và **không gắn** thông tin bước nào làm đổi con số hay chức danh cần báo như bảng vẽ tay.
