# Kiểm tra nhanh · Ca 1 · Public Health England (7/2020)

> Không chấm điểm. Nhóm điền trong 5 phút tổng kết sau Ca 1, đẩy lên fork cùng bài lab.
> Đọc trước `docs/ho-so-ca/phe-dinh-nghia-tu-vong.md`.

**Nhóm:** Wilson (solo — `TheWilsonGlobal`)
**Vai trong ca này:** trưởng nhóm · thư ký · người trình bày · người phản biện (tự mô phỏng solo)

## 1. Ba phương án, mỗi phương án một câu

| Phương án | Định nghĩa "ca tử vong do COVID" (sự kiện + cửa sổ thời gian + nguồn) |
| --- | --- |
| A · giữ nguyên | Người có kết quả xét nghiệm dương tính với SARS-CoV-2 tử vong ở bất kỳ thời điểm nào sau xét nghiệm (không giới hạn cửa sổ ngày), tổng hợp từ hệ thống báo cáo ca nhiễm và tử vong của PHE. |
| B · 28 ngày | Người tử vong trong vòng 28 ngày kể từ ngày lấy mẫu xét nghiệm dương tính đầu tiên được xác nhận trong phòng thí nghiệm, đối chiếu từ dữ liệu xét nghiệm và đăng ký tử vong PHE. |
| C · 60 ngày | Người tử vong trong vòng 60 ngày kể từ ngày xét nghiệm dương tính (hoặc sau 60 ngày nếu giấy chứng tử có ghi COVID-19), tổng hợp từ hệ thống giám sát PHE và hồ sơ chứng tử. |

## 2. Dữ liệu sai hay định nghĩa sai?

> Một hai câu: hệ thống của PHE có ghi sai ca tử vong nào không, hay vấn đề nằm ở chỗ khác?

- Hệ thống không ghi sai dữ liệu xét nghiệm hay ngày tử vong; vấn đề nằm ở **định nghĩa và phạm vi thời gian** giữa các vùng (Anh không đặt cửa sổ ngày nên cộng dồn mọi ca tử vong sau xét nghiệm dương tính, khác với cách đếm có cửa sổ thời gian của các vùng khác).

## 3. Ai ký định nghĩa?

> Tên chức danh (không phải phòng ban) của người duyệt, và vì sao không phải đội dữ liệu.

- Giám đốc Y tế / Lãnh đạo cơ quan y tế công cộng cấp quốc gia (hoặc Chủ tịch hội đồng thống nhất phương pháp báo cáo liên vùng), vì đây là định nghĩa công bố chính thức cho toàn bộ bốn vùng và ảnh hưởng đến chính sách công; đội dữ liệu chỉ là custodian thực thi truy vấn.

## 4. Áp vào CaseCo: "chuyến hoàn thành"

> Viết một định nghĩa đủ ba thành phần cho CaseCo. Ba con số ở Phụ lục 3 (5.083, 4.894, 5.247)
> khác nhau vì sao? Định nghĩa của nhóm cho ra con số nào?

- Định nghĩa: Chuyến đi có tài xế bấm kết thúc chuyến (`trang_thai = 'hoan_thanh'`) theo `ket_thuc_luc` (UTC+7, từ 00:00 thứ Hai đến 23:59 Chủ nhật) trên bảng `chuyen_di` của ứng dụng đặt xe, không tính chuyến hủy.
- Con số và lý do: Ba con số khác nhau vì ba khối đếm ba sự kiện và nguồn khác nhau (`5.083` theo `chuyen_di` kết thúc chuyến, `4.894` theo `thanh_toan` trừ hoàn tiền ≤ 7 ngày, `5.247` theo `su_kien_ung_dung` đặt không hủy trong 120 giây). Định nghĩa chuẩn "Chuyến hoàn thành (Vận hành)" ở trên cho ra **5.083** chuyến (giai đoạn 2/11–29/11/2026).
