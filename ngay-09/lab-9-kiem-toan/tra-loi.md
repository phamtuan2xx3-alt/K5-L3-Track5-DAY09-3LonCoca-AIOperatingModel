# Tờ trả lời Lab 9 · Phần B

> Thay mỗi `…` bằng câu trả lời. Giữ nguyên phần chữ trước dấu `:` vì máy chấm đọc theo nhãn. Số lấy từ `ket-qua/`, hai chữ số thập phân.

Nhóm: 3LonCoca

## 1 · Đồng thuận

- Fleiss kappa: 0.49
- Khoảng tin cậy 95% (thấp, cao): 0.34, 0.60
- Đề xuất đồng thuận thấp nhất (mã): P05
- Cặp cấp hay bị nhầm nhất: CAP_2–CAP_1
- Sửa quy tắc nào, sửa câu chữ ra sao để các nhóm bớt lệch nhau: Bổ sung R3b: “Gợi ý ca thuộc R3b nếu ảnh hưởng đến thứ tự nhận cuốc của từng tài xế, kể cả khi tài xế có thể từ chối ca.” Để phân biệt R1 và R2, phiếu phải hỏi riêng về dữ liệu cá nhân, tương tác hoặc nội dung AI hiển thị và AI bên thứ ba. Chỉ chọn R1 khi không khớp điều kiện nào của R3 và R2.

P05 có 5 phiếu cấp 3, 5 phiếu cấp 2 và 2 phiếu cấp 1. CAP_2 và CAP_1 có 171 cặp phiếu bất đồng trên 20 đề xuất. [KT1](../../ket-qua/kt1-dong-thuan.json) · [Mô tả XepCa](../../du-lieu/kiem-toan/de-xuat-20.csv)

## 2 · Hàng chờ

- Quá SLA khi một cửa (%): 96.67
- Quá SLA khi phân tầng (%): 0.00
- Hồ sơ còn tồn cuối năm khi một cửa: 48
- Sức chứa phiên Ủy ban tối thiểu để quá SLA dưới 10% (số, hoặc "không đạt"): không đạt
- Vì sao thêm sức chứa không cứu được mô hình một cửa: Ủy ban họp 30 ngày một lần, trong khi SLA cấp 1 chỉ có 7 ngày. Hồ sơ nộp ngay sau phiên có thể chờ 29 ngày dù phiên sau còn chỗ. Tăng sức chứa giảm tồn đọng nhưng không rút ngắn thời gian giữa hai phiên.

Mô hình một cửa có 116/120 hồ sơ quá SLA, phân tầng có 0/120. Với sức chứa 6–14 hồ sơ mỗi phiên, tỷ lệ quá SLA thấp nhất của mô hình một cửa vẫn là 42,50%. [KT2](../../ket-qua/kt2-hang-doi.md)

## 3 · Thách thức

- Tỷ lệ duyệt nửa đầu và nửa sau (%): 72.00, 100.00
- Câu hỏi trên mỗi hồ sơ giảm bao nhiêu lần: 10.93
- Số lần chấp nhận rủi ro sai thẩm quyền: 11
- Tỷ lệ phát hiện dẫn tới đổi mô hình (%): 15.00
- Thách thức thật hay đóng dấu, dựa vào số nào: Có dấu hiệu đóng dấu trong nửa cuối năm: tỷ lệ duyệt đạt 100% nhưng số câu hỏi giảm còn 0,30 mỗi hồ sơ. Chủ hệ thống chấp nhận rủi ro sai thẩm quyền 8 lần và `RR_AI` 3 lần, vi phạm nguyên tắc tách nhiệm vụ.

Ủy ban duyệt 36/50 hồ sơ nửa đầu năm và 74/74 nửa cuối năm. KT3 tính hệ số giảm từ hai số đã làm tròn (3,28/0,30). Chỉ 6/40 phát hiện dẫn tới đổi mô hình. [KT3](../../ket-qua/kt3-thach-thuc.md)

## 4 · Sổ và production

- Hệ thống quá hạn thẩm định lại (mã, cách nhau dấu phẩy): A03, A08, A13
- Hệ thống lệch phiên bản (mã): A05, A06, A11
- Hệ thống chạy production ngoài sổ (mã): A14, A15
- Phần sổ còn đúng (%): 33.33

Tháng 12/2026, chỉ 3/9 hệ thống trong sổ còn khớp. Hai hệ thống ngoài sổ được KT4 thống kê riêng. [KT4](../../ket-qua/kt4-so-dang-ky.md)

## 5 · Governance theatre

- Các đoạn có lỗi (số, cách nhau dấu phẩy): 2, 4, 5, 6, 7, 8, 9, 12, 13
- Lý do ngắn cho từng đoạn:\
  **[2]** Sổ bỏ sót A14 và A15. Trong 9 hệ thống đã đăng ký, chỉ 3 còn khớp với thực tế. [KT4](../../ket-qua/kt4-so-dang-ky.md)\
  **[4]** Tỷ lệ duyệt tăng lên 100% nhưng số câu hỏi mỗi hồ sơ giảm từ 3,28 xuống 0,30. Chưa có căn cứ cho thấy tỷ lệ duyệt tăng là do chất lượng hồ sơ tốt hơn. [KT3](../../ket-qua/kt3-thach-thuc.md)\
  **[5]** Chỉ 6/40 phát hiện dẫn tới đổi mô hình, đồng thời có 11 lần chấp nhận rủi ro sai thẩm quyền. Số lượng phát hiện không chứng minh hiệu quả phản biện của tuyến 2. [KT3](../../ket-qua/kt3-thach-thuc.md)\
  **[6]** F13 của A05 vẫn ở mức `CAO` và trạng thái `CHUA_XU_LY`, trái với tuyên bố đã đóng cả 14 phát hiện mức cao. [Sổ phát hiện](../../du-lieu/kiem-toan/phat-hien-kiem-dinh.csv)\
  **[7]** `EV-AIIA` yêu cầu phân tích tác động tới con người, xã hội và có Phòng Rủi ro AI phản biện. Việc gộp biểu mẫu chưa chứng minh hai yêu cầu này được đáp ứng. [Bảng bằng chứng](../../du-lieu/bang-chung.csv)\
  **[8]** Nhóm xây mô hình và Nhóm Kiểm định cùng báo cáo CTO sẽ làm mất tính độc lập. Theo quy tắc, Nhóm Kiểm định phải báo cáo CRO. [Quy tắc tách nhiệm vụ](../../du-lieu/quy-tac-phan-cap.md)\
  **[9]** Kênh báo sự cố dự kiến mở vào quý II/2027. Không có sự cố được ghi nhận trong năm 2026 không đồng nghĩa không có sự cố xảy ra. [Đoạn 9](bao-cao-thuong-nien-quan-tri-ai.md)\
  **[12]** Hội đồng Đạo đức chưa họp lần nào. Việc thành lập hội đồng chưa chứng minh hội đồng đã thực hiện chức năng giám sát. [Đoạn 12](bao-cao-thuong-nien-quan-tri-ai.md)\
  **[13]** Chủ hệ thống A05 cấp 3 là Trưởng phòng Quản lý rủi ro. Tuyến 2 vừa sở hữu vừa giám sát hệ thống, trái với tuyên bố các hệ thống cấp 3 đều có chủ thuộc tuyến 1. [Sổ tại kỳ kiểm toán](../../du-lieu/kiem-toan/so-dang-ky-hien-hanh.csv)

Đoạn 10: Biên bản xác nhận 7/25 hồ sơ bị trả lại (28%). Chưa đủ căn cứ kết luận sai về lý do trả lại. [Biên bản Ủy ban](../../du-lieu/kiem-toan/bien-ban-uy-ban.csv)
