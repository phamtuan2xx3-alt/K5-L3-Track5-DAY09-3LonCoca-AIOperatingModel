# Chính sách AI của CaseCo · bản phác thảo

## 1. Mục đích và phạm vi

CaseCo quản lý rủi ro trong toàn bộ vòng đời AI, gồm hệ thống tự xây, mua ngoài và công cụ AI công cộng dùng cho công việc. AI là hệ thống tạo dự đoán, nội dung, khuyến nghị hoặc quyết định từ dữ liệu đầu vào.

## 2. Nguyên tắc

- Công bằng: Nhóm Kiểm định đối chiếu tỷ lệ duyệt DriverFast theo nhóm tuổi và giới tính trước khi phê duyệt.
- Minh bạch: Chatbot thông báo đang sử dụng AI ngay từ lượt đầu; chủ hệ thống lưu hội thoại thử làm bằng chứng.
- Quyền khiếu nại: Nhóm Xử lý khiếu nại tài xế xem lại quyết định giữ tiền cuốc của A05 trong 24 giờ và ghi kết quả.
- Trách nhiệm giải trình: Hồ sơ phát hành ghi phiên bản, chủ nghiệp vụ và quyết định phê duyệt.

## 3. Vai trò

- Tuyến 1: Nhóm Khoa học dữ liệu (V1) xây mô hình, báo cáo CTO. Giám đốc Vận hành tài xế (V2) sở hữu SafeScore, báo cáo COO, chịu trách nhiệm về thưởng và kỷ luật.
- Tuyến 2: Nhóm Kiểm định (V3, `KD`) và Phòng Rủi ro AI (V4) báo cáo CRO. `KD` kiểm định độc lập và đề nghị dừng phát hành khi cần. Phòng Rủi ro AI quản lý sổ, phản biện đánh giá rủi ro. DPO (V5) báo cáo GC, duyệt DPIA và đồng duyệt hồ sơ có dữ liệu cá nhân.
- Tuyến 3: Kiểm toán nội bộ (V6) đánh giá độc lập hai tuyến, báo cáo `UB_KT`.
- Cơ quan quản trị: Ủy ban Kiểm toán (V7, `UB_KT`) giám sát kiểm soát nội bộ và báo cáo HĐQT.
- Ủy ban Quản trị AI (`UB_AI`) do CRO chủ trì, quyết định hồ sơ cấp 3.

## 4. Phân cấp rủi ro

Phòng Rủi ro AI sàng lọc CM1–CM5 trước khi phân cấp. Hồ sơ khớp mục cấm được ghi `CAM`/`R0` và từ chối. Các hồ sơ còn lại ghi bậc EU, mức Việt Nam theo phạm vi áp dụng và chọn cấp nội bộ cao nhất trong các quy tắc phù hợp.

- `CAP_3`: EU hoặc Việt Nam xếp rủi ro cao (R3a); quyết định hoặc hỗ trợ quyết định về việc làm, thu nhập, khóa tài khoản, quyền dùng dịch vụ (R3b); xử lý sinh trắc học (R3c).
- `CAP_2`: Chưa thuộc cấp 3 nhưng xử lý dữ liệu cá nhân (R2a), tương tác hoặc cung cấp nội dung AI cho khách hàng, tài xế (R2b), sử dụng AI bên thứ ba (R2c).
- `CAP_1`: Các trường hợp còn lại (R1).

[Quy tắc CaseCo](../../du-lieu/quy-tac-phan-cap.md)

## 5. Phê duyệt và bằng chứng

Chỉ triển khai khi đủ bằng chứng và được phê duyệt đúng thẩm quyền.

| Phân cấp | Thẩm quyền | Bằng chứng |
|---|---|---|
| `CAM` | `RR_AI` từ chối, báo `UB_AI` | `EV-HS`, lý do từ chối |
| `CAP_1` | `CHU_HT` | `EV-HS`, `EV-TDG` |
| `CAP_2` | `RR_AI` | `EV-HS`, `EV-TDG`; R2a thêm `EV-DPIA` và chữ ký DPO; R2b thêm `EV-MB`; R2c thêm `EV-NCC` |
| `CAP_3` | `UB_AI` | `EV-HS`, `EV-KD`, `EV-AIIA`, `EV-DS`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC` |

Cấp 3 phải có kiểm định độc lập do `KD` ký. Hồ sơ có dữ liệu cá nhân cần `EV-DPIA` và chữ ký DPO; sử dụng AI bên thứ ba cần `EV-NCC`.

Hồ sơ thiếu bằng chứng phải được trả lại, ghi rõ người bổ sung và hạn nộp. Chủ hệ thống không tự phê duyệt cấp 2 hoặc cấp 3.

[Mã bằng chứng](../../du-lieu/bang-chung.csv)

## 6. Sử dụng bị cấm

Áp dụng toàn bộ CM1–CM5. Ba trường hợp cụ thể tại CaseCo:

- GiongNoi: Suy ra cảm xúc tài xế từ giọng nói tổng đài, kể cả để ưu tiên cuốc.
- DriverFast: Dùng dân tộc, tôn giáo, quốc tịch hoặc biến thay thế như họ, quê quán để xếp hạng ứng viên.
- FaceCheck: Thu thập ảnh khuôn mặt hàng loạt, không chọn lọc từ internet hoặc camera để lập kho nhận dạng.

Lý do và cách kiểm tra được quy định tại [Chu trình 2](../../ngay-09/cam-su-dung.md).

## 7. Sổ đăng ký và tiếp nhận

- Chủ nghiệp vụ nộp `EV-HS` trước khi xây, mua, sử dụng hoặc đổi mục đích. Phòng Rủi ro AI trả hồ sơ thiếu thông tin (`BO_SUNG`), từ chối đề xuất bị cấm (`TU_CHOI`) hoặc ghi nhận hồ sơ chờ duyệt (`TIEP_NHAN`).
- Mỗi hệ thống `la_ai = CO` phải có một dòng trong sổ, gồm mã, tên, mục đích, chủ nghiệp vụ, bậc EU, mức Việt Nam, cấp nội bộ, quy tắc, người duyệt, trạng thái, lần kiểm định gần nhất và hạn thẩm định lại.
- Phòng Rủi ro AI đối chiếu sổ với nhật ký triển khai khi thay đổi phiên bản, mục đích hoặc trạng thái.

## 8. Giám sát, thẩm định lại, ngoại lệ

- Chủ hệ thống theo dõi chỉ số, xử lý vượt ngưỡng và báo sự cố cho Phòng Rủi ro AI. Thẩm định lại cấp 3 mỗi 12 tháng, cấp 2 mỗi 24 tháng; mọi cấp phải thẩm định lại trước khi đổi mục đích.
- A05, A08 và A10 (v1) đang vận hành nhưng chưa có kiểm định độc lập. Chủ nghiệp vụ trình ngay `UB_AI` phương án tạm dừng sử dụng kết quả AI để tự động giữ tiền cuốc, thưởng, kỷ luật hoặc tự động từ chối. Chỉ tiếp tục vận hành dài hạn khi đáp ứng đủ bằng chứng và được phê duyệt đúng thẩm quyền; Nhóm Kiểm định (`KD`) hoàn thành `EV-KD` chậm nhất trước `2027-03` và thẩm định lại định kỳ vào `2027-09`.
- `UB_AI` xét ngoại lệ trong phạm vi chính sách cho phép, như phát hiện buồn ngủ vì an toàn theo CM1. Phòng Rủi ro AI lưu mục đích, biện pháp kiểm soát, người chịu trách nhiệm, thời hạn và quyết định. Ngoại lệ không thay thế kiểm định hoặc thẩm quyền phê duyệt.

## 9. Chủ sở hữu chính sách

Trưởng phòng Rủi ro AI (`RR_AI`) sở hữu văn bản; `UB_AI` phê duyệt chính sách và các sửa đổi. Đề xuất rà soát ngày 30/06/2027 hoặc sớm hơn khi quy tắc phân cấp thay đổi.