# Mức trưởng thành governance của CaseCo · Nhóm Wilson

> Chép điểm nhóm đã chấm ở Ngày 2 rồi cập nhật dòng **Metadata và glossary** theo [handout 08](../../docs/handouts/08-exit-ticket-va-reflection.md). Điểm 1–5. Mọi điểm từ 2 trở lên phải có bằng chứng là **đường dẫn tới một file trong repo** ("cho tôi xem"). Ngày 3 kiểm bằng chứng của dòng Metadata và glossary trong repo này; các dòng khác ghi đường dẫn ở repo Ngày 2.

| Chiều | Điểm (1–5) | Bằng chứng (đường dẫn file) | Bước tiếp theo |
|---|---|---|---|
| Vai trò | 2 | `K5-L3-Track5-Day02-Wilson-GovernanceCouncil/ngay-02/lab-hoi-dong.md` | Gán steward dữ liệu cụ thể cho từng miền nghiệp vụ và tách bạch custodian |
| Cơ quan và quyết định | 2 | `K5-L3-Track5-Day02-Wilson-GovernanceCouncil/capstone/quyet-dinh/0002-mkt07-phan-a-sms-khuyen-mai.md` | Hoàn thiện sổ quyết định cho các ca thay đổi hợp đồng dữ liệu và ngoại lệ |
| Chính sách và tiêu chuẩn | 1 | Chưa có chính sách chuẩn hóa ở Ngày 2 | Soạn chính sách phân loại dữ liệu và chuẩn định dạng trường trọng yếu ở Ngày 3–6 |
| Metadata và glossary | 2 | `capstone/catalog/README.md`, `capstone/thuat-ngu.md`, `capstone/catalog/lineage-tu-dong.md` | Duy trì cập nhật tự động lineage khi thêm bảng mới và lập thêm hợp đồng dữ liệu riêng cho `thanh_toan` (theo mẫu `capstone/catalog/hop-dong-chuyen-di.md`) để khóa quy tắc `don_vi = 'VND'` |
| Chất lượng dữ liệu | 2 | `K5-L3-Track5-Day02-Wilson-GovernanceCouncil/capstone/quyet-dinh/0002-mkt07-phan-a-sms-khuyen-mai.md` | Thiết lập kiểm tra tự động ngưỡng chất lượng (`don_vi`, giá cước) trước khi tổng hợp dashboard ở Ngày 4 |
| Bảo vệ dữ liệu cá nhân | 2 | `K5-L3-Track5-Day02-Wilson-GovernanceCouncil/capstone/quyet-dinh/0003-mkt07-phan-b-chia-se-bao-hiem.md` | Gắn nhãn dữ liệu cá nhân trong catalog và áp dụng kiểm soát truy cập theo mục đích ở Ngày 5 |

Chiều nhóm muốn nâng trước khi hết khóa, và vì sao: Chất lượng dữ liệu và Metadata & glossary (lên mức 3–4), vì ca lỗi `-18,9%` của đối tác `HK02` cho thấy nếu thiếu catalog gắn owner rõ ràng, lineage truy vết tới nguồn ngoài và quy tắc kiểm tra đơn vị tự động trong hợp đồng dữ liệu thì sai số kỹ thuật sẽ đi thẳng vào quyết định cắt ngân sách của Marketing.
