# Đánh giá tác động · A08 Điểm an toàn lái xe (SafeScore) · capstone

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Nộp trước Checkpoint 2 (Ngày 10). Chạy `python3 scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: Ghi nhận tọa độ GPS (`toa_do_gps`), tốc độ, phanh gấp và gia tốc từ ứng dụng tài xế để chấm `diem_an_toan` hàng tuần, tự động xếp `muc_uu_tien` nhận chuyến và chuyển sang bộ phận Vận hành xét thưởng, kỷ luật.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống điều phối đọc trực tiếp `muc_uu_tien` để chia chuyến; Trưởng nhóm Vận hành tài xế xem điểm để xử lý thưởng và kỷ luật (chủ hệ thống là Giám đốc Vận hành tài xế).
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Toàn bộ tài xế đối tác tại Việt Nam (khoảng 42.000 tài xế theo quy mô đội ngũ tài xế CaseCo trong tài liệu Ngày 9) và tài xế tại Ba Lan khi mở rộng sang EU, cùng hành khách và người đi đường xung quanh.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): Dùng lại trực tiếp kết quả DPIA Ngày 6 (`ngay-06/dpia.md`) cho SafeScore. Luồng dữ liệu đi từ `app_tai_xe` qua `kho_tai_xe` tới `sao_luu_sg`, xử lý dữ liệu nhạy cảm `toa_do_gps`. Theo bảng mục đích `muc-dich.csv`, giữ `P2` (chấm điểm an toàn điều phối chuyến theo Điều 19 khoản 1 điểm d Luật 91/2025) và `P5` (sao lưu kho tài xế sang Singapore theo Điều 3, 19.1.d, 20), đồng thời dừng hẳn `P3` (xét thưởng tháng và kỷ luật tài xế do `KHONG_CO` cơ sở pháp lý). Các biện pháp dữ liệu giữ nguyên từ DPIA: tắt SDK phân tích thu thừa (`danh_ba_dien_thoai`, `danh_sach_ung_dung`), chỉ ghi GPS và cảm biến khi tài xế đang chạy cuốc, xóa GPS chi tiết sau 30 đến 90 ngày, thực hiện quyền chủ thể theo Nghị định 356/2025 Điều 5 và nộp Mẫu số 09, Mẫu số 10 cho Cục A05 trong 60 ngày.
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA Ngày 6 chưa đánh giá được sai số của mô hình chấm điểm ngoài thực tế (phanh gấp né tai nạn vẫn bị trừ điểm, sai lệch cảm biến trên điện thoại cũ), mức độ ảnh hưởng trực tiếp tới thu nhập và kỷ luật tài xế, phản ứng tâm lý khiến tài xế ngại phanh khi cần, và yêu cầu tuân thủ đối với hệ thống rủi ro cao tại Ba Lan theo EU AI Act Phụ lục III điểm 4(b).

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Tụt điểm an toàn và bị hạ mức ưu tiên nhận chuyến hoặc kỷ luật oan khi tài xế phanh gấp né va chạm, chạy đường xấu hoặc dùng điện thoại cũ có nhiễu cảm biến GPS/gia tốc | Tài xế đối tác (đặc biệt nhóm dùng thiết bị đời cũ hoặc chạy giờ cao điểm nội đô) | 3 | 2 | MOT_PHAN |
| Nguy cơ mất an toàn giao thông ngược: tài xế ngại bị trừ điểm phanh gấp nên xử lý chậm trước tình huống bất ngờ trên đường | Tài xế, hành khách trên xe và người tham gia giao thông | 3 | 1 | KHONG |
| Giám sát vị trí GPS ngoài giờ chở khách và thiếu minh bạch chi tiết từng lần trừ điểm, khiến tài xế không có căn cứ giải trình khi bị hạ ưu tiên | Toàn bộ đội ngũ tài xế mở app CaseCo tại Việt Nam và Ba Lan | 2 | 3 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Quyền riêng tư đối với dữ liệu vị trí GPS và quyền không bị giám sát ngoài thời gian thực hiện cuốc xe theo Luật 91/2025/QH15.
- Quyền kiểm tra, yêu cầu chỉnh sửa dữ liệu cảm biến/GPS sai và phản đối xử lý trong thời hạn luật định theo Nghị định 356/2025 Điều 5.
- Quyền được đánh giá công bằng trong phân công chuyến, thưởng và kỷ luật lao động, có con người xem xét quyết định (`EU-HO`) theo EU AI Act Phụ lục III điểm 4(b), Luật 134/2025 và khung ISO/IEC 42005:2025.
- Quyền an toàn tính mạng và sức khỏe trên đường của tài xế, hành khách và người tham gia giao thông.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Tụt điểm và bị hạ ưu tiên/kỷ luật oan do phanh phòng vệ hoặc nhiễu thiết bị | Tách SafeScore khỏi việc tự động cắt thưởng và kỷ luật cho tới khi kiểm định độc lập hiệu chỉnh ngưỡng theo dòng máy và điều kiện đường, bỏ qua các cú phanh phòng vệ đơn lẻ | Giám đốc Vận hành tài xế |
| Nguy cơ mất an toàn giao thông ngược do tài xế ngại phanh gấp | Chuyển sang thang điểm cảnh báo mềm kết hợp nhắc nhở đào tạo an toàn thay vì trừ nặng theo từng lần phanh, theo dõi tỷ lệ tai nạn/sự cố giao thông hàng tháng | Giám đốc Vận hành tài xế |
| Giám sát GPS ngoài giờ chạy chuyến và thiếu chi tiết giải trình | Chỉ bật ghi GPS/gia tốc khi đang có cuốc xe, tắt hoàn toàn SDK thu thừa, xóa tự động sau 30 đến 90 ngày, hiển thị nhật ký từng lần trừ điểm trên app và xử lý khiếu nại có người duyệt trong 48 giờ (DPO kiểm tra tuân thủ và duyệt DPIA) | Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Rủi ro còn lại giảm xuống mức trung bình có kiểm soát nếu SafeScore tạm thời chỉ đóng vai trò cảnh báo an toàn trong thời gian chờ kiểm định độc lập và mọi quyết định kỷ luật đều phải qua rà soát thủ công.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Dừng sử dụng SafeScore cho mục đích cắt thưởng và kỷ luật tự động (`P3` trong DPIA Ngày 6), chỉ duy trì chạy có điều kiện khi hoàn thành đủ bộ bằng chứng `CAP_3` và các điều kiện áp dụng cho SafeScore trong DPIA Ngày 6: hoàn tất `EV-HS`, `EV-DS`, kiểm định độc lập `EV-KD` và kiểm định công bằng `EV-CB` trước 2027-03; thực thi trọn vẹn điều kiện DPIA (`EV-DPIA` do DPO duyệt: gỡ SDK thu thừa, chỉ ghi GPS khi chở khách, xóa sau 30 đến 90 ngày, nộp Mẫu số 09 và Mẫu số 10 Cục A05 cho luồng sao lưu `P5`); mở nhật ký trừ điểm minh bạch và kênh khiếu nại 48 giờ (`EV-CN`); đồng thời hoàn thiện `EV-AIIA`, `EV-MC`, `EV-GS`, `EV-PC` theo EU AI Act Phụ lục III điểm 4(b) trước khi mở ở Ba Lan.
- Người ký: Giám đốc Vận hành tài xế (chủ hệ thống ký đề xuất); Trưởng phòng Rủi ro AI (ký xác nhận phản biện `EV-AIIA`); Ủy ban Quản trị AI (Chủ tịch: Giám đốc Rủi ro) và Cán bộ bảo vệ dữ liệu cá nhân (DPO) ký phê duyệt cuối.
