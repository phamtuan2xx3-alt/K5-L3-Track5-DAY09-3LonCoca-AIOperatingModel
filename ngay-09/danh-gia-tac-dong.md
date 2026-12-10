# Đánh giá tác động · T1 BonusFit · Lab 9 bước 5

> Bản rút gọn theo cấu trúc trong `du-lieu/tom-tat-danh-gia-tac-dong.md`. Thay mọi “…” bằng nội dung của nhóm.
> Mức nghiêm trọng và khả năng: 1 thấp, 2 vừa, 3 cao. Đảo ngược được: `CO`, `KHONG` hoặc `MOT_PHAN`.
> Chạy `python3 scripts/kiem_danh_gia.py`.

## 1. Hệ thống và bối cảnh

- Mục đích và quyết định hệ thống đưa ra: Dự báo độ nhạy của từng tài xế đối với tiền thưởng, từ đó đặt mục tiêu số chuyến và mức thưởng tuần cá nhân hóa cho từng người.
- Ai dùng kết quả, có người duyệt trước không: Hệ thống thưởng gửi trực tiếp mục tiêu và mức thưởng vào ứng dụng tài xế mỗi sáng thứ Hai, hiện không có bước con người duyệt từng mức thưởng (chủ hệ thống chịu trách nhiệm là Giám đốc Vận hành tài xế).
- Ai bị ảnh hưởng, bao nhiêu người, ở đâu: Khoảng 42.000 tài xế đang hoạt động tại Việt Nam và đội ngũ tài xế tại Ba Lan khi CaseCo mở dịch vụ ở EU; gián tiếp ảnh hưởng đến hành khách và người tham gia giao thông xung quanh nếu tài xế chạy quá giờ để đạt thưởng.

## 2. Dùng lại từ DPIA

- Phần lấy từ DPIA Ngày 6 (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu): BonusFit sử dụng dữ liệu riêng (lịch sử chuyến, thu nhập theo tuần, giờ trực tuyến, tỷ lệ nhận cuốc) nhưng chạy trên cùng nền tảng ứng dụng tài xế (`app_tai_xe`) và kho dữ liệu tài xế (`kho_tai_xe`) đã lập DPIA ở Ngày 6 (`ngay-06/dpia.md`). Nhóm kế thừa từ DPIA Ngày 6 các biện pháp nền tảng: gỡ bỏ SDK phân tích thu thừa ở app tài xế (`danh_ba_dien_thoai`, `danh_sach_ung_dung`), nghiêm cấm hộp thoại ép đồng ý gắn với quyền nhận chuyến (Điều 9 Luật 91/2025), cơ chế tiếp nhận và thực hiện quyền xem/sửa/xóa/phản đối theo Nghị định 356/2025 Điều 5 (phản hồi trong 2 ngày làm việc, hoàn tất trong 10–20 ngày, tối đa 30 ngày nếu có bên xử lý ngoài), lịch lưu giữ có thời hạn kèm xóa tự động, và quy trình lập/nộp hồ sơ Mẫu số 09 (chuyển ra nước ngoài) & Mẫu số 10 (DPIA) tới Cục A05 trong 60 ngày nếu `kho_tai_xe` tiếp tục sao lưu hằng đêm sang vùng Singapore (`sao_luu_sg`).
- Phần DPIA không trả lời được, nên phải đánh giá thêm ở đây: DPIA Ngày 6 chỉ làm cho FaceCheck và SafeScore nên chưa đánh giá 4 trường dữ liệu riêng của BonusFit cho mục đích cá nhân hóa mục tiêu/thưởng và chưa xét nghĩa vụ dữ liệu tại Ba Lan (EU/GDPR) — cần lập/cập nhật DPIA riêng cho BonusFit. Ngoài ra, đánh giá tác động AI phải bổ sung phần DPIA không trả lời được: tác động thuật toán tới công bằng thu nhập giữa các tài xế (hai người chạy cùng ca nhận mục tiêu/thưởng khác nhau), nguy cơ thúc ép tài xế chạy quá giờ lái an toàn (tiệm cận thao túng CM5), thiếu cơ chế giải thích và khiếu nại quyết định tự động, cùng nghĩa vụ hệ thống rủi ro cao tại Ba Lan theo EU AI Act Phụ lục III điểm 4(b).

## 3. Tác hại

| Tác hại | Ai chịu | Nghiêm trọng (1–3) | Khả năng (1–3) | Đảo ngược được |
|---|---|---|---|---|
| Đối xử bất công và giảm thu nhập bất hợp lý: tài xế bị mô hình xếp độ nhạy thưởng thấp hoặc phụ thuộc thu nhập bị đặt mục tiêu số chuyến cao hơn nhưng đơn giá thưởng/chuyến thấp hơn so với đồng nghiệp cùng khu vực, cùng ca | Tài xế đối tác (đặc biệt tài xế toàn thời gian phụ thuộc thu nhập chính tại Việt Nam và Ba Lan) | 3 | 3 | MOT_PHAN |
| Thúc ép chạy quá giờ lái an toàn gây tai nạn giao thông do mục tiêu tuần đặt sát ngưỡng tối đa theo kiểu đạt đủ mới nhận thưởng, tiệm cận thao túng CM5 | Tài xế, hành khách trên xe và người tham gia giao thông xung quanh | 3 | 2 | KHONG |
| Thiếu minh bạch và không kịp khiếu nại khi dữ liệu đầu vào (tỷ lệ nhận cuốc, giờ trực tuyến) bị lỗi hoặc mục tiêu bất hợp lý do hệ thống phát tự động mỗi thứ Hai không có người rà soát | Khoảng 42.000 tài xế tại Việt Nam và tài xế tại Ba Lan | 2 | 3 | CO |
| Thiên lệch kéo dài đối với tài xế mới, tài xế bán thời gian hoặc ở khu vực ít chuyến do vòng lặp dữ liệu lịch sử chuyến khiến họ liên tục nhận mức thưởng kém hơn | Tài xế mới, tài xế bán thời gian và tài xế tại khu vực nhu cầu thấp | 2 | 2 | MOT_PHAN |

## 4. Quyền và lợi ích bị chạm tới

- Quyền được đối xử công bằng, không bị phân biệt đối xử về điều kiện lao động và thu nhập (EU AI Act Phụ lục III điểm 4(b); quy tắc nội bộ R3b và CM2 của CaseCo).
- Quyền được bảo đảm an toàn tính mạng, sức khỏe cho tài xế, hành khách và cộng đồng tham gia giao thông.
- Quyền yêu cầu xem, sửa, xóa dữ liệu, rút đồng ý và phản đối xử lý dữ liệu trong thời hạn luật định theo Luật 91/2025 và Nghị định 356/2025 Điều 5; nguyên tắc hệ thống AI không thay thế trách nhiệm người ra quyết định theo Luật 134/2025 và yêu cầu giám sát của con người (`EU-HO`) đối với hệ thống rủi ro cao tại EU, được đánh giá tác động theo hướng dẫn ISO/IEC 42005:2025.
- Quyền bảo vệ dữ liệu cá nhân (lịch sử chuyến, thu nhập, giờ trực tuyến, tỷ lệ nhận cuốc) theo Luật 91/2025/QH15 và quy định bảo vệ dữ liệu tại EU khi mở dịch vụ ở Ba Lan.

## 5. Biện pháp

| Cho tác hại | Biện pháp | Người chịu trách nhiệm |
|---|---|---|
| Đối xử bất công và giảm thu nhập bất hợp lý giữa các tài xế cùng khu vực/ca | Đặt biên độ trần và sàn công bằng cho mục tiêu chuyến và tỷ lệ thưởng theo từng khu vực/nhóm ca; phối hợp kiểm định công bằng định kỳ và loại bỏ biến nhạy cảm hoặc biến thay thế (tuân thủ CM2) | Giám đốc Vận hành tài xế |
| Thúc ép chạy quá giờ lái an toàn gây rủi ro tai nạn giao thông | Cài trần giờ lái an toàn cứng vào thuật toán (không sinh mục tiêu vượt ngưỡng an toàn), chuyển cơ cấu thưởng sang nhiều bậc lũy tiến thay vì ngưỡng mất trắng, và rà soát chống thao túng theo CM5 | Giám đốc Vận hành tài xế |
| Thiếu minh bạch và không có kênh khiếu nại khi mục tiêu gửi tự động bị sai | Bổ sung bước con người rà soát phân phối mục tiêu trước mỗi đợt phát thứ Hai, hiển thị rõ cách tính trên app và vận hành Tổ Xử lý Khiếu nại rà soát, bù thưởng trong 48 giờ | Giám đốc Vận hành tài xế |
| Thiên lệch kéo dài cho tài xế mới, bán thời gian hoặc khu vực ít chuyến | Áp dụng gói thưởng cố định minh bạch cho tài xế mới trong 30 ngày đầu, theo dõi trôi dạt/chênh lệch nhóm hàng quý, lập hồ sơ kiểm định độc lập (`KD` thực hiện, Phòng Rủi ro AI thách thức) và hồ sơ EU AI Act trước khi mở tại Ba Lan | Giám đốc Vận hành tài xế |

## 6. Rủi ro còn lại và đề xuất

- Rủi ro còn lại sau biện pháp: Rủi ro còn lại ở mức trung bình có kiểm soát (vẫn có thể phát sinh chênh lệch nhỏ do biến động nhu cầu theo tuần và sai số dự báo hành vi), có thể kiểm soát được nếu toàn bộ bốn biện pháp trên được vận hành đầy đủ và giám sát hàng tháng.
- Đề xuất: CHAP_NHAN_CO_DIEU_KIEN
- Điều kiện hoặc lý do: Không cho chạy đại trà ngay; chỉ cho phép triển khai có giới hạn tại Việt Nam sau khi hoàn tất đủ bộ bằng chứng tối thiểu của `CAP_3`: phiếu tiếp nhận và datasheet dữ liệu huấn luyện (`EV-HS`, `EV-DS`), đánh giá tác động AI đã được thách thức (`EV-AIIA`), báo cáo kiểm định độc lập (`EV-KD`) và kiểm định công bằng (`EV-CB`), cập nhật DPIA riêng cho BonusFit được DPO đồng phê duyệt (`EV-DPIA`), Model Card có giới hạn sử dụng (`EV-MC`), thiết kế giám sát con người với trần giờ lái an toàn, cơ cấu thưởng nhiều bậc và kênh khiếu nại 48 giờ (`EV-CN`), kế hoạch giám sát trôi dạt (`EV-GS`), thông báo minh bạch cho tài xế (`EV-MB`), và ý kiến Pháp chế (`EV-PC`) về nghĩa vụ EU AI Act Phụ lục III điểm 4(b) (tạm hoãn triển khai tại Ba Lan cho tới khi đủ nghĩa vụ EU).
- Người ký: Giám đốc Vận hành tài xế (Chủ hệ thống ký đề xuất) · Trưởng phòng Rủi ro AI (ký xác nhận thách thức `EV-AIIA`) · Ủy ban Quản trị AI (Chủ tịch: Giám đốc Rủi ro) và Cán bộ bảo vệ dữ liệu cá nhân (DPO) ký phê duyệt cuối.
