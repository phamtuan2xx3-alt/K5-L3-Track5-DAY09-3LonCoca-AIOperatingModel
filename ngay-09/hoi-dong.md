# Ủy ban Quản trị AI · DriverFast v2 · chu trình 3

> Đọc `du-lieu/ho-so-hoi-dong.md`. Quyết định là `DUYET`, `TU_CHOI` hoặc `TRA_LAI`. Mã bằng chứng lấy trong `du-lieu/bang-chung.csv`, cách nhau bằng `;`.
> Chạy `python3 scripts/kiem_hoi_dong.py`.

- Quyết định: TRA_LAI
- Bằng chứng còn thiếu: EV-AIIA;EV-DPIA;EV-KD;EV-MC;EV-GS;EV-CN;EV-PC
- Lý do 1: V2 đổi từ quyết định có nhân viên đảo đề xuất sang tự động từ chối hồ sơ theo ngưỡng 0,2, đồng thời mở rộng sang Ba Lan, trong khi datasheet và DPIA vẫn chỉ mới dữ liệu/phạm vi Việt Nam. Vì vậy chưa thể chứng minh rủi ro, sai sót và tác động lao động ở quy mô mới là có kiểm soát.
- Lý do 2: Báo cáo kiểm định EV-KD do chính Nhóm Khoa học dữ liệu viết, không phải kiểm định độc lập, và hồ sơ chưa có model card đầy đủ, giám sát sau triển khai, cơ chế con người/khiếu nại hay ý kiến pháp chế cho Ba Lan.
- Việc phải làm hoặc điều kiện: Chủ hệ thống cập nhật EV-DPIA và EV-AIIA cho cả quyết định tự động lẫn thị trường Ba Lan; Nhóm Kiểm định độc lập soát lại v2 và hoàn thiện EV-KD; Phát triển hoàn thiện EV-MC; Chủ hệ thống nộp EV-GS và EV-CN có ngưỡng dừng cùng kênh khiếu nại; Pháp chế nộp EV-PC. Toàn bộ hồ sơ phải được nộp trước 2026-12-31 để Uỷ ban xem xét lại.
