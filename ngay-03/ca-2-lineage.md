# Kiểm tra nhanh · Ca 2 · Citigroup (7/2024)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 2, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/citigroup-lineage.md`.

**Nhóm:** Wilson (solo — `TheWilsonGlobal`)
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện (tự mô phỏng solo)

## 1. Catalog khác lineage ở đâu?

> Mỗi thứ trả lời câu hỏi gì? Một câu cho mỗi thứ.

- Catalog: Trả lời tổ chức đang có những bộ dữ liệu nào, nằm ở đâu, chứa gì, có dữ liệu cá nhân hay cột trọng yếu không và ai là owner/steward/custodian.
- Lineage: Trả lời một con số hoặc bộ dữ liệu đi qua những bước biến đổi nào từ nguồn đến đích, bước nào có thể làm đổi giá trị và ai bị ảnh hưởng khi nguồn thay đổi.

## 2. Chọn phạm vi

> Nhóm chọn hướng A (từ dưới lên), B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu) hay
> C (kiểm soát bù trước)? Bắt đầu với bao nhiêu phần tử dữ liệu trọng yếu, và là những cái nào?

- Chọn **hướng B (từ trên xuống, bắt đầu từ dữ liệu trọng yếu — CDE)** kết hợp kiểm soát ngay ở bước nhập dữ liệu, vì làm toàn bộ bảng cùng lúc sẽ dàn trải không kịp ngăn lỗi trước kỳ báo cáo. Bắt đầu với **5 CDE** trên đường đi doanh thu: `chuyen_id`, `kenh`, `so_tien`, `don_vi`, `doanh_thu_vnd`.

## 3. Ai sở hữu lineage?

> Chức danh chịu trách nhiệm khi lineage sai hoặc lỗi thời.

- **Trưởng khối Tài chính** sở hữu lineage dòng doanh thu theo kênh (`doanh_thu_theo_kenh`), còn **Data Steward Khối Tài chính** và **Data Engineering** (custodian) phối hợp cập nhật khi SQL hoặc nguồn thay đổi.

## 4. Áp vào CaseCo: lineage doanh thu theo kênh

> Năm bước từ nguồn tới con số trên dashboard. Đánh dấu bước làm thay đổi con số và
> ghi ai cần được báo khi bước đó đổi.

| # | Bước | Đổi con số? | Báo cho ai |
| --- | --- | --- | --- |
| 1 | `chuyen_di` → `stg_chuyen_di` (lọc `hoan_thanh`) | Có (thay đổi tập chuyến tính doanh thu) | Trưởng khối Vận hành, Trưởng khối Tài chính |
| 2 | `thanh_toan` → `stg_thanh_toan` (lọc `thanh_cong`, giữ `don_vi`) | Có (lỗi đơn vị ở nguồn sẽ đi thẳng vào staging) | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh |
| 3 | `stg_chuyen_di` + `stg_thanh_toan` → `doanh_thu_theo_kenh` (`SUM(so_tien)`) | Có (cộng gộp `VND` và `nghin_VND` làm sai doanh thu) | Trưởng khối Tài chính, Trưởng nhóm Phân tích kinh doanh, Trưởng khối Marketing |
| 4 | `doanh_thu_theo_kenh` → `dashboard_doanh_thu` (gom tuần, tính `thay_doi_pct`) | Có (sai lệch lan sang tỷ lệ tăng/giảm tuần) | Trưởng nhóm Phân tích kinh doanh, Trưởng khối Marketing |
| 5 | `dashboard_doanh_thu` → `phan_bo_ngan_sach` (chia ngân sách tuần tới) | Có (kênh lỗi bị cắt oan tỷ trọng ngân sách) | Trưởng khối Marketing, Trưởng khối Tài chính |
