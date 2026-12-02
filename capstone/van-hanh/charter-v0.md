# Charter quản trị dữ liệu CaseCo · v0 · Nhóm Wilson

> Charter này lớn dần qua 13 ngày. Ngày 3 chỉ bắt buộc mục "Glossary & catalog". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Chép bảng RACI nhóm làm ở Ngày 2 vào đây ở Ngày 12.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): Chủ tịch hội đồng dữ liệu (điều phối liên khối), với Văn phòng Quản trị dữ liệu là đầu mối vận hành chung và các Data Steward từng khối duy trì hằng ngày.
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): 11/11 bộ dữ liệu (100%) và 10/10 thuật ngữ cốt lõi được định nghĩa đầy đủ, đo ngày 02/12/2026.
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): đạt ≥ 95% bảng đang phục vụ báo cáo tài chính, vận hành và marketing có đủ owner, mô tả đã duyệt, phân loại dữ liệu cá nhân và CDE trước ngày 02/03/2027; chỉ số chất lượng đi kèm: 100% các thuật ngữ/bảng CDE có 0 lỗi sai đơn vị tiền tệ (`don_vi != 'VND'` chưa quy đổi) lọt vào `dashboard_doanh_thu`.
- Quy tắc mô tả do AI viết: mọi mô tả hoặc định nghĩa do AI soạn phải bắt đầu bằng nhãn `[AI, chưa duyệt]`, không được tính vào chỉ số độ phủ và không được công bố chính thức cho tới khi Data Steward khối liên quan kiểm tra nguồn SQL/CSV và xóa nhãn duyệt.
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): Data Steward hoặc nhóm nghiệp vụ đề xuất định nghĩa kèm sự kiện, khoảng thời gian và hệ thống nguồn (`Nháp`) → Data Steward rà soát (`Chờ duyệt`) → Trưởng khối duyệt nếu dùng nội bộ một khối, hoặc Chủ tịch hội đồng dữ liệu ký nếu dùng chung nhiều khối (`Đã duyệt`).
- Nhịp rà lại catalog và glossary: rà soát định kỳ mỗi quý một lần (vào tuần đầu quý), và rà soát đột xuất trong vòng 14 ngày trước khi triển khai thay đổi schema hoặc thêm đối tác mới.
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: người làm có thể điền mô tả chung chung (kiểu "dữ liệu doanh thu") hoặc dùng AI viết hàng loạt rồi bỏ nhãn `[AI, chưa duyệt]` để đạt 100% độ phủ; nhóm chặn bằng kiểm tra chéo với SQL thực tế trong `du-lieu/sql/`, yêu cầu bắt buộc 3 thành phần (sự kiện, khoảng thời gian, nguồn) và không tính mô tả còn `[AI, chưa duyệt]` hoặc thiếu người ký duyệt đúng tầng.

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4.

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

## Vòng đời và lưu giữ

Điền ở Ngày 8.
