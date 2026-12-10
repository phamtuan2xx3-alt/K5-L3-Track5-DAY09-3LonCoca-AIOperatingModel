# TEAM · Track 5 · Day 09

- **Tên nhóm:** 3LonCoca
- **Lớp:** L3 Track 5
- **Nhóm đọc chéo sổ đăng ký AI của chúng tôi:**

## Thành viên

Trên fork công khai, dùng tên GitHub và để trống họ tên, MSSV. Ghi phần việc ở Lab 9 và capstone vào cột Phân công.

| STT | Tên GitHub | Họ và tên | MSSV | Phân công |
|---:|---|---|---|---|
| 1 | phamtuan2xx3-alt | Phạm Quang Tuấn | 2A202603824 | Toàn bộ phần dùng lab cũ (Ngày 2, 6, 7–8): Lab 9 bước 5 (`ngay-09/danh-gia-tac-dong.md` cho BonusFit); Capstone `so-dang-ky-ai.csv`, `capstone/khung-ai/danh-gia-tac-dong.md` (A08 SafeScore) & mục Ngày 9 trong `charter-v0.md`; tổng hợp `TEAM.md` & chạy `labkit` |
| 2 | NguyenQuangDao | Nguyễn Quang Đạo | 2A202603614 | Độc lập hoàn toàn trong repo Ngày 9: Chu trình 3 (`hoi-dong.md`); Lab 9 bước 1–4 (`tiep-nhan.csv`, `ket-qua/so-dang-ky-lab.md`) & bước 6 (`lab-9.md`) |
| 3 | uscalurn | Nguyễn Minh Nhân | 2A202603723 | Chu trình 1 (`ba-tuyen.csv`); Chu trình 2 (`cam-su-dung.md`); chính sách AI Capstone (`chinh-sach-ai.md`); Lab 9 Phần B – Kiểm toán bộ máy (`kt1–kt4`, `tra-loi.md`). |

## Vai trong ba chu trình và Lab 9

Vai đổi sau mỗi chu trình: **Người gõ** (sửa file CSV, JSON, Markdown), **Người đọc** (đọc to phiếu, hồ sơ, đối chiếu quy tắc phân cấp, giữ giờ), **Người chạy** (chạy script, ghi kết quả vào `ngay-09/lab-9.md`).

| Phần | Người gõ | Người đọc | Người chạy |
|---|---|---|---|
| Chu trình 1 · Ba tuyến | uscalurn | phamtuan2xx3-alt | NguyenQuangDao |
| Chu trình 2 · Chính sách và tiếp nhận | phamtuan2xx3-alt | NguyenQuangDao | uscalurn |
| Chu trình 3 · Ủy ban quyết định | NguyenQuangDao | uscalurn | phamtuan2xx3-alt |
| Lab 9 | NguyenQuangDao | phamtuan2xx3-alt | uscalurn |

> *Ghi chú đồng bộ Git:* Bảng trên là vai điều phối luân phiên khi thảo luận nhóm; quyền giữ file chính và push code trên repo tuân theo cột **Phân công** ở trên và `PHAN_CONG.md` để không xung đột Git.

## INDIVIDUAL

Mỗi bạn sao chép mục dưới đây và ghi một việc cụ thể mình đã làm cùng một điều mình học được.

### @phamtuan2xx3-alt

- Việc đã làm: Xây dựng phân công song song (`PHAN_CONG.md`, `TEAM.md`), hoàn thành đánh giá tác động T1 BonusFit (`ngay-09/danh-gia-tac-dong.md`), lập sổ đăng ký AI 7 hệ thống (`capstone/khung-ai/so-dang-ky-ai.csv`), lập đánh giá tác động Checkpoint 2 cho A08 SafeScore (`capstone/khung-ai/danh-gia-tac-dong.md`), đồng bộ mục Ngày 8 và viết mục Bộ máy quản trị AI trong `capstone/van-hanh/charter-v0.md`, soát chéo và chạy `labkit`.
- Điều học được: Cách tách bạch DPIA (quyền riêng tư dữ liệu) với đánh giá tác động AI (công bằng thu nhập, an toàn và giám sát con người), giữ nghiêm tách nhiệm vụ Ba tuyến (không để Tuyến 2 tự sở hữu hệ thống như A05 hay làm thay biện pháp của Tuyến 1), và đồng bộ nhất quán giữa sổ đăng ký AI, chính sách AI và Charter.

### @NguyenQuangDao

- Việc đã làm: Hoàn thành quyết định của Ủy ban Quản trị AI cho hồ sơ DriverFast v2 (`ngay-09/hoi-dong.md`), sàng lọc cấm, phân cấp, xác định người phê duyệt, bằng chứng và ghi sổ tiếp nhận cho bốn đề xuất T1–T4 (`ngay-09/tiep-nhan.csv`, `ket-qua/so-dang-ky-lab.md`) và ghi chép `ngay-09/lab-9.md`.
- Điều học được: Trả lại hồ sơ (`TRA_LAI`) khi thiếu kiểm định độc lập hoặc bằng chứng cốt lõi là quyết định đúng thẩm quyền của Ủy ban; phân tầng tiếp nhận theo quy tắc R0–R3c giúp loại sớm đề xuất bị cấm (T4) và giảm tải để Ủy ban tập trung vào hệ thống rủi ro cao (T1).

### @uscalurn

- Việc đã làm: Hoàn thành bảng ba tuyến, ba mục sử dụng bị cấm, chính sách AI và kiểm toán KT1–KT4. Đối chiếu số liệu với dữ liệu gốc.
- Điều học được: Tỷ lệ phê duyệt cao chưa phản ánh hiệu quả quản trị. Cần kiểm tra tính độc lập, chất lượng phản biện và kết quả thực tế của các biện pháp kiểm soát.
