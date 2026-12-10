# Đánh giá tác động · A08 Điểm an toàn lái xe (SafeScore) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: Thu thập dữ liệu phanh gấp, tăng tốc và tốc độ từ app tài xế để chấm `diem_an_toan` hằng tuần, tự động xác định `muc_uu_tien` xếp chuyến và hỗ trợ quyết định thưởng/kỷ luật tài xế.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống điều phối sử dụng trực tiếp điểm an toàn để xếp ưu tiên nhận chuyến; Trưởng nhóm Vận hành tài xế dùng kết quả để xem xét thưởng và kỷ luật (chủ hệ thống: Giám đốc Vận hành tài xế).
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Toàn bộ đội ngũ khoảng 42.000 tài xế đối tác tại Việt Nam và các tài xế tại Ba Lan khi CaseCo mở dịch vụ ở EU; gián tiếp ảnh hưởng đến hành khách và người tham gia giao thông xung quanh.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Dùng lại toàn bộ kết quả DPIA Ngày 6 (`ngay-06/dpia.md`) cho SafeScore: luồng dữ liệu `app_tai_xe → kho_tai_xe → sao_luu_sg` và danh mục dữ liệu nhạy cảm (`toa_do_gps`); yêu cầu tắt/gỡ hoàn toàn SDK phân tích thu thừa (`danh_ba_dien_thoai`, `danh_sach_ung_dung`); nguyên tắc tối thiểu hóa chỉ ghi GPS/cảm biến khi tài xế đang chở khách hoặc nhận điều phối (không ghi 24/7 khi tắt nhận chuyến); cơ sở pháp lý theo Luật 91/2025 (Điều 19.1.d cho an toàn vận hành và dừng mục đích P3 thưởng/kỷ luật khi chưa đủ căn cứ); lịch xóa tự động GPS chi tiết sau 30–90 ngày; quyền khiếu nại/sửa/xóa theo Nghị định 356/2025 Điều 5 và bộ hồ sơ Mẫu số 09/10 nộp Cục A05 trong 60 ngày.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA Ngày 6 chưa đánh giá được độ chính xác và tính công bằng của thuật toán chấm điểm trong bối cảnh giao thông thực tế (phanh gấp né tai nạn vẫn bị trừ điểm, sai số cảm biến giữa điện thoại cũ và mới), tác động trực tiếp của điểm số đến thu nhập và kỷ luật lao động, hiệu ứng ngược gây mất an toàn giao thông khi tài xế ngại phanh, và nghĩa vụ hệ thống rủi ro cao tại Ba Lan theo EU AI Act Phụ lục III điểm 4(b).

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Giảm thu nhập và bị kỷ luật oan do tài xế phanh gấp phòng vệ né chướng ngại vật, chạy qua đường xấu hoặc thiết bị cũ có sai số cảm biến/GPS làm tụt `diem_an_toan` và `muc_uu_tien` | Tài xế đối tác (đặc biệt tài xế dùng điện thoại cấu hình thấp hoặc chạy ở khu vực nội đô đông đúc, đường xấu) | 3 | 3 | MOT_PHAN |
| Hiệu ứng ngược làm mất an toàn giao thông khi tài xế sợ bị hệ thống trừ điểm phanh gấp nên chần chừ hoặc xử lý chậm trước tình huống nguy hiểm trên đường | Tài xế, hành khách trên xe và người tham gia giao thông xung quanh | 3 | 2 | KHONG |
| Thiếu minh bạch và không có cơ sở giải trình khi bị hạ ưu tiên xếp chuyến hoặc kỷ luật vì hệ thống chỉ trả về điểm tuần tổng hợp mà không kèm chi tiết sự kiện | Toàn bộ đội ngũ tài xế tại Việt Nam và Ba Lan | 2 | 3 | CO |
| Giám sát quá mức ngoài giờ chở khách và áp lực tâm lý kéo dài nếu GPS cùng gia tốc kế vẫn thu thập liên tục khi tài xế chỉ mở ứng dụng xem thông báo | Toàn bộ tài xế đối tác mở app tài xế CaseCo | 2 | 2 | MOT_PHAN |

## 4. Quyền và lợi ích bị chạm tới

- Quyền được đối xử công bằng trong phân công chuyến, đánh giá hiệu suất, thưởng và kỷ luật lao động (EU AI Act Phụ lục III điểm 4(b); quy tắc nội bộ R3b).
- Quyền được bảo đảm an toàn tính mạng, sức khỏe cho tài xế, hành khách và người tham gia giao thông.
- Quyền được giải thích lý do trừ điểm và quyền được con người xem xét, khiếu nại quyết định tự động ảnh hưởng đến thu nhập (Nghị định 356/2025 Điều 5; Luật 134/2025).
- Quyền riêng tư về dữ liệu vị trí GPS và quyền không bị giám sát ngoài phạm vi thực hiện dịch vụ theo Luật 91/2025/QH15.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Giảm thu nhập và bị kỷ luật oan do phanh gấp phòng vệ hoặc sai số thiết bị | Tạm tách mục đích cảnh báo an toàn khỏi cơ chế tự động cắt thưởng/kỷ luật cho tới khi kiểm định độc lập hiệu chỉnh ngưỡng theo loại thiết bị và mật độ giao thông, bỏ qua các cú phanh phòng vệ đơn lẻ | Giám đốc Vận hành tài xế |
| Hiệu ứng ngược làm mất an toàn giao thông do ngại phanh | Thiết kế lại mô hình theo hướng cảnh báo mềm và nhắc nhở đào tạo an toàn thay vì phạt đột ngột theo từng cú phanh; theo dõi tỷ lệ sự cố giao thông hàng tháng sau cập nhật | Giám đốc Vận hành tài xế |
| Thiếu minh bạch và không có cơ sở giải trình khi bị hạ ưu tiên hoặc kỷ luật | Hiển thị nhật ký chi tiết các sự kiện bị trừ điểm trên app tài xế và vận hành Tổ Xử lý Khiếu nại có con người rà soát độc lập trong 48 giờ trước mọi quyết định kỷ luật | Giám đốc Vận hành tài xế |
| Giám sát quá mức ngoài giờ chở khách | Giới hạn thu thập GPS/gia tốc chỉ trong thời gian có cuốc xe, tắt hoàn toàn SDK thu thừa, áp dụng xóa tự động sau 30–90 ngày và kiểm toán tuân thủ định kỳ theo DPIA Ngày 6 | Cán bộ bảo vệ dữ liệu cá nhân (DPO) |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Rủi ro còn lại giảm về mức trung bình có kiểm soát nếu SafeScore tạm thời chỉ dùng để cảnh báo an toàn nội bộ trong lúc chờ kiểm định độc lập và mọi quyết định kỷ luật/hạ ưu tiên đều có con người rà soát.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Tạm dừng sử dụng SafeScore cho mục đích cắt thưởng/kỷ luật tự động (`P3` trong DPIA Ngày 6) và chỉ duy trì vận hành có điều kiện khi hoàn tất đủ: (1) báo cáo kiểm định độc lập (`EV-KD`) của Nhóm Kiểm định mô hình trước 2027-03, (2) thực thi đầy đủ 6 điều kiện của DPIA Ngày 6 (gỡ SDK thừa, chỉ ghi GPS khi chở khách, nộp Mẫu số 09/10 Cục A05), (3) bật nhật ký trừ điểm minh bạch kèm quy trình khiếu nại 48 giờ có con người rà soát (`EV-CN`), và (4) hoàn tất bộ hồ sơ tuân thủ EU AI Act Phụ lục III điểm 4(b) (`EV-PC`, `EV-MC`, `EV-GS`) trước khi mở dịch vụ tại Ba Lan.
