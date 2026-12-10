# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: Dự báo độ nhạy tiền thưởng của từng tài xế để đặt mục tiêu số chuyến và mức thưởng tuần riêng cho mỗi người.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng tự động gửi mục tiêu vào ứng dụng tài xế mỗi thứ Hai hàng tuần, không có bước người duyệt từng mức (chủ hệ thống là Giám đốc Vận hành tài xế).
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế tại Việt Nam và tài xế tại Ba Lan khi mở dịch vụ ở EU; gián tiếp ảnh hưởng hành khách và người đi đường nếu tài xế chạy quá giờ để đạt thưởng.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): BonusFit sử dụng dữ liệu riêng (lịch sử chuyến, thu nhập theo tuần, giờ trực tuyến, tỷ lệ nhận cuốc) nhưng chạy trên cùng nền tảng `app_tai_xe` và `kho_tai_xe` đã làm DPIA ở Ngày 6 (`ngay-06/dpia.md`). Nhóm kế thừa các yêu cầu bảo vệ dữ liệu nền tảng từ DPIA Ngày 6: gỡ bỏ SDK phân tích thu thừa trên app (`danh_ba_dien_thoai`, `danh_sach_ung_dung`), cấm hộp thoại ép đồng ý gắn với quyền nhận chuyến (Điều 9 Luật 91/2025), quy trình tiếp nhận và xử lý quyền xem, sửa, xóa, phản đối theo Nghị định 356/2025 Điều 5 (phản hồi trong 2 ngày làm việc, thực hiện trong 10 đến 20 ngày, tối đa 30 ngày nếu có bên ngoài), lịch xóa dữ liệu định kỳ, và quy trình lập hồ sơ Mẫu số 09, Mẫu số 10 nộp Cục A05 trong 60 ngày nếu `kho_tai_xe` tiếp tục sao lưu sang Singapore (`sao_luu_sg`).
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA Ngày 6 chỉ đánh giá cho FaceCheck và SafeScore, chưa bao phủ 4 trường dữ liệu của BonusFit và chưa xét nghĩa vụ dữ liệu tại Ba Lan (EU), nên cần cập nhật DPIA riêng cho BonusFit. Ngoài ra, DPIA không đánh giá được các tác hại thuật toán: tính công bằng thu nhập giữa các tài xế cùng khu vực, nguy cơ ép tài xế chạy quá giờ mất an toàn giao thông (tiệm cận CM5), thiếu giải thích và kênh khiếu nại quyết định thưởng tự động, cũng như nghĩa vụ hệ thống rủi ro cao tại Ba Lan theo EU AI Act Phụ lục III điểm 4(b).

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Đặt mục tiêu thưởng thiếu công bằng giữa các tài xế cùng khu vực hoặc cùng ca (người bị đánh giá cần tiền hoặc ít nhạy thưởng bị ép số chuyến cao hơn) | Tài xế đối tác tại Việt Nam và Ba Lan (nhất là tài xế chạy toàn thời gian) | 3 | 3 | MOT_PHAN |
| Tài xế cố chạy quá giờ để đạt ngưỡng thưởng tuần, làm tăng nguy cơ tai nạn giao thông (tiệm cận hành vi thao túng CM5) | Tài xế, hành khách và người đi đường | 3 | 2 | KHONG |
| Mục tiêu gửi thẳng vào app mỗi thứ Hai không có người duyệt, tài xế khó biết căn cứ và không kịp khiếu nại khi dữ liệu tỷ lệ nhận cuốc bị lệch | Khoảng 42.000 tài xế ở Việt Nam và tài xế Ba Lan | 2 | 3 | CO |
| Tài xế mới, tài xế bán thời gian hoặc ở khu vực ít cuốc bị bất lợi kéo dài do mô hình chỉ học theo lịch sử chuyến | Tài xế mới, tài xế bán thời gian và tài xế khu vực ngoại thành | 2 | 2 | CO |

## 4. Quyền và lợi ích bị chạm tới

- Quyền được đối xử công bằng về thu nhập và điều kiện làm việc, không bị phân biệt đối xử (EU AI Act Phụ lục III điểm 4(b); quy tắc R3b và CM2 của CaseCo).
- Quyền an toàn tính mạng và sức khỏe khi tham gia giao thông của tài xế, hành khách và cộng đồng.
- Quyền yêu cầu xem, sửa, xóa dữ liệu và phản đối xử lý dữ liệu theo Luật 91/2025 và Nghị định 356/2025 Điều 5; nguyên tắc hệ thống AI không thay thế trách nhiệm người ra quyết định theo Luật 134/2025 và yêu cầu giám sát con người (`EU-HO`) với hệ thống rủi ro cao tại EU, được đánh giá tác động theo ISO/IEC 42005:2025.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Đặt mục tiêu thưởng thiếu công bằng giữa các tài xế cùng khu vực/ca | Đặt biên độ trần và sàn công bằng cho mục tiêu chuyến và đơn giá thưởng theo từng khu vực/nhóm ca; kiểm định công bằng định kỳ và loại biến nhạy cảm hoặc biến thay thế (CM2) | Giám đốc Vận hành tài xế |
| Tài xế cố chạy quá giờ để đạt ngưỡng thưởng tuần | Gắn trần giờ lái an toàn cứng vào thuật toán để không sinh mục tiêu vượt ngưỡng an toàn, chia thưởng theo nhiều bậc lũy tiến thay vì ngưỡng mất trắng, và rà soát chống thao túng theo CM5 | Giám đốc Vận hành tài xế |
| Mục tiêu gửi tự động không có người duyệt và thiếu kênh khiếu nại | Bổ sung bước rà soát phân phối mục tiêu trước mỗi đợt phát thứ Hai, giải thích cách tính ngay trên app và vận hành Tổ Xử lý Khiếu nại rà soát, bù thưởng trong 48 giờ | Giám đốc Vận hành tài xế |
| Bất lợi kéo dài cho tài xế mới, bán thời gian hoặc khu vực ít cuốc | Áp dụng gói thưởng cố định minh bạch trong 30 ngày đầu cho tài xế mới, theo dõi chênh lệch nhóm hàng quý, phối hợp kiểm định độc lập (`KD`) và hoàn thiện hồ sơ EU AI Act trước khi mở ở Ba Lan | Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Mức rủi ro còn lại ở ngưỡng trung bình có kiểm soát (vẫn có thể lệch nhẹ khi nhu cầu từng khu vực biến động theo tuần), chấp nhận được nếu duy trì trần giờ lái, biên độ công bằng và rà soát khiếu nại 48 giờ.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Chưa triển khai đại trà; chỉ chạy thí điểm giới hạn tại Việt Nam sau khi có đủ bộ bằng chứng `CAP_3`: `EV-HS`, `EV-DS`, `EV-AIIA` đã qua Phòng Rủi ro AI phản biện, báo cáo kiểm định độc lập và công bằng (`EV-KD`, `EV-CB`), bản DPIA cập nhật riêng cho BonusFit do DPO duyệt (`EV-DPIA`), Model Card (`EV-MC`), thiết kế giám sát con người với trần giờ lái và kênh khiếu nại 48 giờ (`EV-CN`), kế hoạch giám sát (`EV-GS`), thông báo minh bạch (`EV-MB`), và ý kiến Pháp chế (`EV-PC`) cho Ba Lan (hoãn mở tại Ba Lan cho tới khi đủ nghĩa vụ EU AI Act).
- Người ký: Giám đốc Vận hành tài xế (chủ hệ thống ký đề xuất); Trưởng phòng Rủi ro AI (ký xác nhận phản biện `EV-AIIA`); Ủy ban Quản trị AI (Chủ tịch: Giám đốc Rủi ro) và Cán bộ bảo vệ dữ liệu cá nhân (DPO) ký phê duyệt cuối.
