# Ghi chép Lab 9

> Người chạy ghi. Mỗi câu hai đến bốn câu văn, dùng ví dụ từ `ngay-09/tiep-nhan.csv` hoặc `ket-qua/so-dang-ky-lab.md`.

## Ba câu

- Đề xuất nào nhóm phân cấp khác nhau lúc đầu, và quy tắc nào giải quyết: T1 BonusFit và T4 GiongNoi có thể bị nhầm với hệ thống vận hành thông thường, nhưng quy tắc R3b và R3c giải quyết: BonusFit ra mức thưởng và mục tiêu cho từng tài xế, còn GiongNoi phân tích giọng nói và bị CM1 cấm. T3 SacDien được giữ ở CAP_1 vì chỉ dùng dữ liệu gộp không cá nhân; T2 TomTat lên CAP_2 vì xử lý dữ liệu cá nhân và dùng mô hình bên thứ ba.
- Nếu Ủy ban Quản trị AI chỉ có 30 phút mỗi tháng, sổ đăng ký và quy tắc phân cấp giúp Ủy ban thế nào: Sổ đăng ký (`ket-qua/so-dang-ky-lab.md`) cho Ủy ban nhìn nhanh mã hệ thống, cấp, quy tắc, người phê duyệt, kết quả tiếp nhận và tháng thẩm định lại; quy tắc phân cấp loại T4 (`CAM`/`TU_CHOI`) ngay bước sàng lọc cấm và phân quyền T3 (`CAP_1`) cho `CHU_HT`, T2 (`CAP_2`) cho `RR_AI;DPO`. Nhờ đó buổi họp Ủy ban chỉ tập trung vào hồ sơ cấp 3 như T1 BonusFit thay vì xem lại từng đề xuất thường ngày.
- Với BonusFit, bằng chứng nào khó có nhất, và vì sao: EV-DPIA cập nhật là bằng chứng khó có nhất vì T1 xử lý lịch sử chuyến, thu nhập, giờ trực tuyến của cả tài xế Việt Nam lẫn tài xế Ba Lan, đồng thời đặt mục tiêu/mức thưởng cá nhân hóa không có người duyệt từng mức. Chủ hệ thống phải lập EV-DPIA (cùng EV-AIIA, EV-CB) để DPO rà soát và phê duyệt, chứng minh cơ sở pháp lý, quyền phản đối xử lý, quyền khiếu nại và biện pháp giảm thiểu xuyên biên giới trước khi mở sang EU.

## Nguồn đã kiểm lại

- `ngay-09/tiep-nhan.csv`
- `ket-qua/so-dang-ky-lab.md`
- `du-lieu/quy-tac-phan-cap.md`
- `du-lieu/ho-so-hoi-dong.md`
- `du-lieu/tom-tat-bo-may-va-mrm.md`
- `du-lieu/tom-tat-danh-gia-tac-dong.md`
