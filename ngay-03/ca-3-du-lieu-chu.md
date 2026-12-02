# Kiểm tra nhanh · Ca 3 · Target Canada (mùa thu 2012)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 3, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/target-canada-du-lieu-chu.md`.

**Nhóm:** Wilson (solo — `TheWilsonGlobal`)
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện (tự mô phỏng solo)

## 1. Lỗi nên bị chặn ở đâu?

| Lỗi | Lẽ ra phải chặn ở bước nào, bằng quy tắc gì |
| --- | --- |
| Inch thay vì cm | Chặn tại cổng nhập dữ liệu chủ (schema/validation gate) bằng trường `don_vi_do` bắt buộc thuộc `{cm}` và kiểm tra ngưỡng kích thước hợp lệ theo loại sản phẩm trước khi lưu. |
| Sai thứ tự dài · rộng · cao | Chặn ở bước kiểm tra định dạng/ràng buộc đầu vào (ví dụ đối chiếu thể tích hoặc quy tắc `chieu_dai >= chieu_rong` theo chuẩn đóng gói, kèm đối soát mẫu vật lý). |
| Sai đơn vị tiền | Chặn ở bước tiếp nhận thanh toán/nhập giá bằng trường `don_vi` bắt buộc kiểm tra bằng `VND` (hoặc quy đổi bắt buộc trước khi ghi vào bảng tổng hợp). |
| Dữ liệu giả để "cho qua" | Chặn bằng quy tắc từ chối giá trị mặc định/giả (như `0`, `9999`, chuỗi rỗng) ở trường bắt buộc và tách riêng môi trường kiểm thử khỏi dữ liệu vận hành. |

## 2. Nguồn sự thật

> "Nguồn sự thật" cho một sản phẩm (hoặc một tài xế ở CaseCo) nghĩa là gì? Một hai câu.

- "Nguồn sự thật" (golden record / system of record) là nơi lưu giá trị chuẩn, đã được xác minh và quy định ưu tiên chọn nguồn cho từng thuộc tính của một thực thể dùng chung. Khi các hệ thống khác nhau mâu thuẫn, mọi quy trình nghiệp vụ phải tra cứu và tin theo bản ghi chuẩn này.

## 3. Áp vào CaseCo: tài xế Nguyễn Văn An

> Tài xế xuất hiện ở ba hệ thống. Với mỗi trường, hệ thống nào thắng và vì sao?

| Trường | Hệ thống ưu tiên 1 | Lý do |
| --- | --- | --- |
| Họ tên | `tai_xe_ho_so` | Đã được Nhóm Quản lý tài xế đối chiếu CCCD/giấy tờ gốc và có dấu tiếng Việt chuẩn. |
| Biển số | `tai_xe_ho_so` | Đã xác minh trên giấy đăng ký xe; không để tài xế tự đổi trực tiếp làm sai thông tin phương tiện. |
| Số điện thoại | `tai_xe_thanh_toan` | Gắn với xác thực giao dịch tài chính và thường có ngày cập nhật gần hơn (vẫn cần xác nhận OTP nếu khác `tai_xe_ung_dung`). |
| Tài khoản nhận tiền | `tai_xe_thanh_toan` | Hệ thống thanh toán quản lý trực tiếp tài khoản ngân hàng chi trả; sai trường này sẽ chuyển tiền nhầm người. |

## 4. Năm cam kết cho hợp đồng dữ liệu

> Mỗi cam kết phải kiểm tra được: có đơn vị, có ngưỡng bằng số, có số ngày báo trước.

1. Trường `gia_cuoc_vnd` luôn tính bằng đồng Việt Nam (`VND`), là số nguyên `>= 10.000` cho `>= 99,9%` chuyến `hoan_thanh`.
2. Cột `don_vi` trong `thanh_toan` phải là `VND` (hoặc được quy đổi về `VND` tại staging), tỷ lệ bản ghi sai/chưa quy đổi đơn vị `= 0%` mỗi ngày.
3. Tỷ lệ bản ghi `chuyen_di` có `kenh` hợp lệ trong `{ung_dung, doi_tac, doanh_nghiep}` đạt `100%` mỗi ngày.
4. Dữ liệu ngày T-1 có mặt trước `05:30` UTC+7 với tỷ lệ đúng hạn `>= 99,5%` mỗi tháng.
5. Mọi thay đổi schema, đơn vị tiền tệ hoặc định nghĩa trạng thái phải được báo trước ít nhất `14` ngày qua kênh `#data-contracts` và được `Trưởng khối Vận hành` (hoặc `Trưởng khối Tài chính` với bảng thanh toán) phê duyệt.
