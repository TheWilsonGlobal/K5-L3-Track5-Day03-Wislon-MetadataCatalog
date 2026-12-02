# Lineage tự động · sinh từ SQL

> Ví dụ hư cấu ở CaseCo. File này do `python3 scripts/lineage.py --ghi` sinh ra từ `du-lieu/sql/0*.sql`. Đừng sửa tay: sửa SQL rồi chạy lại.

```mermaid
flowchart LR
    chuyen_di --> stg_chuyen_di
    thanh_toan --> stg_thanh_toan
    stg_chuyen_di --> doanh_thu_theo_kenh
    stg_thanh_toan --> doanh_thu_theo_kenh
    doanh_thu_theo_kenh --> dashboard_doanh_thu
    dashboard_doanh_thu --> phan_bo_ngan_sach
```

| Nguồn | Đích | Tìm thấy trong |
| --- | --- | --- |
| chuyen_di | stg_chuyen_di | `du-lieu/sql/01_stg_chuyen_di.sql` |
| thanh_toan | stg_thanh_toan | `du-lieu/sql/02_stg_thanh_toan.sql` |
| stg_chuyen_di | doanh_thu_theo_kenh | `du-lieu/sql/03_doanh_thu_theo_kenh.sql` |
| stg_thanh_toan | doanh_thu_theo_kenh | `du-lieu/sql/03_doanh_thu_theo_kenh.sql` |
| doanh_thu_theo_kenh | dashboard_doanh_thu | `du-lieu/sql/04_dashboard_doanh_thu.sql` |
| dashboard_doanh_thu | phan_bo_ngan_sach | `du-lieu/sql/05_phan_bo_ngan_sach.sql` |

## Đối chiếu với catalog

- Mọi bộ dữ liệu trong lineage đều đã có dòng trong catalog.

## So với lineage vẽ tay

> Ghi ít nhất một khác biệt giữa sơ đồ này và sơ đồ vẽ tay, và vì sao công cụ không thấy (hoặc vì sao nhóm vẽ sai). Có thể ghi ở đây hoặc ở mục cuối của `lineage-doanh-thu-theo-kenh.md`.

- Công cụ đọc trực tiếp `du-lieu/sql/0*.sql` nên chỉ thấy 6 cạnh tạo bảng trong pipeline; công cụ **không thấy** bước tiếp nhận dữ liệu từ đối tác `HK02` vào `thanh_toan` (nơi đổi đơn vị `VND` sang `nghin_VND`), **không thấy** nhánh `su_kien_ung_dung` trong `du-lieu/sql/phan-tich/dinh-nghia-c.sql`, và không tự nhận biết phép `SUM(t.so_tien)` ở `03_doanh_thu_theo_kenh.sql` là điểm làm sai lệch con số khi thiếu kiểm tra `don_vi`.
