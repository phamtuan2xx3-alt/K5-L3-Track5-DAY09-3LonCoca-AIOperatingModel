# Ba sử dụng bị cấm cho chính sách AI của CaseCo · chu trình 2

> Mỗi mục trả lời ba câu: không được làm gì, vì sao, kiểm bằng cách nào. Gọi tên dữ liệu, quyết định hay hệ thống cụ thể của CaseCo.
> Xem ví dụ “chưa dùng được” và “dùng được” trong `du-lieu/khung-chinh-sach-ai.md`. Chạy `python3 scripts/kiem_cam.py`.

## Cấm 1

- Không được: Suy ra cảm xúc của tài xế từ giọng nói trong cuộc gọi tổng đài, kể cả để ưu tiên cuốc như đề xuất GiongNoi.
- Vì sao: Tiếng ồn và cách nói có thể làm sai điểm thái độ, khiến tài xế mất cuốc.
- Kiểm bằng cách: Phòng Rủi ro AI xem đầu ra trên phiếu GiongNoi. Nếu có điểm cảm xúc, ghi CM1 và từ chối ngay lúc tiếp nhận.

## Cấm 2

- Không được: Dùng dân tộc, tôn giáo, quốc tịch hoặc biến thay thế như họ, quê quán để xếp hạng ứng viên tài xế trong DriverFast.
- Vì sao: Hai hồ sơ có cùng năng lực có thể nhận kết quả khác nhau chỉ vì xuất thân.
- Kiểm bằng cách: Nhóm Kiểm định đối chiếu danh sách biến với mã tạo đặc trưng. Nếu thấy biến cấm, ghi vào báo cáo và đề nghị chặn phát hành.

## Cấm 3

- Không được: Thu thập ảnh khuôn mặt hàng loạt, không chọn lọc từ internet hoặc camera để lập kho nhận dạng cho FaceCheck.
- Vì sao: Người ngoài nền tảng có thể bị đưa vào kho nhận dạng dù chưa từng đăng ký làm tài xế.
- Kiểm bằng cách: Nhóm Kiểm định đối chiếu nguồn từng lô với nhật ký nhập ảnh của FaceCheck. Yêu cầu loại lô ảnh quét đại trà và báo Phòng Rủi ro AI.
