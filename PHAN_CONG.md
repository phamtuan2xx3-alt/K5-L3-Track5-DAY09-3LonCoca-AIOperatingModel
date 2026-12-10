# Kế Hoạch Phân Công Song Song (3 Thành Viên) · Track 5 · Ngày 9 (AI Operating Model)

- **Nhóm:** 3LonCoca (`K5-L3-Track5-DAY09-3LonCoca-AIOperatingModel`)
- **Lớp:** L3 Track 5
- **Thành viên (3 người):**
  1. `@phamtuan2xx3-alt` — Phạm Quang Tuấn (`2A202603824`)
  2. `@NguyenQuangDao` — Nguyễn Quang Đạo (`2A202603614`)
  3. `@uscalurn` — Nguyễn Minh Nhân (`2A202603723`)
- **Nguyên tắc phân công:** Chia **3 luồng việc độc lập hoàn toàn về file** để làm song song tối đa, tránh xung đột Git (`merge conflict`). Mỗi file đầu ra chỉ có **1 người giữ file chính**, có đánh dấu rõ các **điểm phải đợi nhau** trước khi tích hợp và chạy tự kiểm cuối.

---

## 1. Tài liệu từ lab cũ cần tham chiếu

Repo Ngày 9 đã có sẵn toàn bộ dữ liệu gốc trong `du-lieu/`, không cần copy code hay script từ lab cũ. Nhóm chỉ **tham chiếu/lấy lại có chọn lọc từ 3 lab cũ**:

| Lab cũ | Tài liệu tham chiếu | Dùng vào việc gì ở Ngày 9 | Ghi chú thống nhất |
|---|---|---|---|
| **Ngày 6** | `ngay-06/dpia.md` (DPIA cho FaceCheck & SafeScore) | Điền mục `2. Dùng lại từ DPIA` (luồng dữ liệu, cơ sở pháp lý, biện pháp bảo vệ dữ liệu) trong cả 2 file đánh giá tác động (`ngay-09/danh-gia-tac-dong.md` và `capstone/khung-ai/danh-gia-tac-dong.md`) và mục Ngày 9 của Charter. | `@phamtuan2xx3-alt` gửi `dpia.md` Ngày 6 cho Đạo và Nhân ngay đầu buổi. |
| **Ngày 8** | `capstone/khung-ai/danh-muc-ai.csv`, `xep-loai-rui-ro.csv`, `capstone/van-hanh/charter-v0.md` | - Dùng lại quy ước phân loại Ngày 8 ở bước phân cấp Lab 9: **tài xế ở Ba Lan được coi là người lao động (EU Phụ lục III điểm 4)**.<br>- Đồng bộ mục `## Tuân thủ pháp luật về AI` (và Ngày 2–7 nếu có) vào `capstone/van-hanh/charter-v0.md` cho hồ sơ Checkpoint 2. | Vì nhóm mới là **3LonCoca**, giữ nguyên bản tham khảo sẵn của `danh-muc-ai.csv` và `xep-loai-rui-ro.csv` trong repo Ngày 9 để thống nhất 7 hệ thống (`la_ai = CO`). |
| **Ngày 2** | `K5-L3-Track5-DAY02-GI-GovernanceCouncil` | Tham chiếu cơ chế vận hành của **Hội đồng quản trị dữ liệu (Data Governance Council)** để mô tả cách kết nối với **Ủy ban Quản trị AI** trong mục `## Bộ máy quản trị AI` của `charter-v0.md`. | Dùng khi hoàn thiện Charter ở cuối buổi. |

---

## 2. Sơ đồ luồng làm việc song song (3 người)

```mermaid
flowchart LR
    subgraph P0["Chuẩn bị chung (10 phút đầu)"]
        S0["Cả 3 người: pull main, chạy check_setup.py\nĐọc tom-tat-bo-may-va-mrm.md & quy-tac-phan-cap.md"]
    end

    subgraph W1["Luồng song song độc lập"]
        T1["@phamtuan2xx3-alt\n1. ba-tuyen.csv (6đ)\n2. tiep-nhan.csv + so-dang-ky-lab.md (28đ)\n3. lab-9.md (6đ)\n4. capstone/so-dang-ky-ai.csv"]
        D1["@NguyenQuangDao\n1. cam-su-dung.md (6đ)\n2. hoi-dong.md (8đ)\n3. ngay-09/danh-gia-tac-dong.md (16đ)\n4. capstone/chinh-sach-ai.md (8/9 mục)"]
        N1["@uscalurn (Độc lập 100%)\n1. Lab 9 Phần B: kt1..kt4 + tra-loi.md (30đ)\n2. Checkpoint 2: capstone/danh-gia-tac-dong.md\n   (chọn sẵn A08 SafeScore)"]
    end

    SYNC1["Điểm đồng bộ 1\nTuấn gửi ba-tuyen.csv -> Đạo chốt Mục 3 chính sách\nTuấn + Đạo chạy kiem_so_dang_ky.py"]
    SYNC2["Điểm đồng bộ 2\nĐạo gửi cam-su-dung.md + chinh-sach-ai.md -> Tuấn viết Charter Ngày 9\nNhân soát chéo 3 lỗi chí mạng Phần A"]
    FINAL["Chốt cuối & Nộp bài\nĐạo & Nhân gửi INDIVIDUAL -> Tuấn cập nhật TEAM.md\nChạy labkit & labkit --capstone -> Push main"]

    P0 --> T1
    P0 --> D1
    P0 --> N1
    T1 --> SYNC1
    D1 --> SYNC1
    SYNC1 --> SYNC2
    D1 --> SYNC2
    N1 --> SYNC2
    SYNC2 --> FINAL
```

---

## 3. Chi tiết 3 nhánh việc độc lập & các điểm phải đợi nhau

> **Lưu ý chạy lệnh trên Windows PowerShell:** Luôn bật UTF-8 trước khi chạy script kiểm tra:
> ```powershell
> $env:PYTHONUTF8 = "1"
> py check_setup.py
> ```
> Tuyệt đối **không sửa bất kỳ file nào trong `du-lieu/`**.

### Nhánh 1 — Phạm Quang Tuấn (`@phamtuan2xx3-alt`)
*Trục Ba tuyến, Tiếp nhận, Sổ đăng ký & Tích hợp cuối (40đ Lab 9 Phần A + Sổ đăng ký + Charter + QA/Nộp bài)*

- **Việc làm ngay độc lập (không đợi ai):**
  1. Gửi file `ngay-06/dpia.md` (Ngày 6) cho `@NguyenQuangDao` và `@uscalurn` để làm mục DPIA.
  2. **Chu trình 1 (6đ):** Điền `ngay-09/ba-tuyen.csv` (7 vai `V1–V7`, tuyến, người nhận báo cáo trong `du-lieu/to-chuc.csv`, lý do). Tự kiểm: `py scripts/kiem_ba_tuyen.py`.
  3. **Lab 9 bước 1–4 (28đ):** Điền `ngay-09/tiep-nhan.csv` cho `T1–T4` (sàng lọc cấm, phân cấp `R0–R3c`, người phê duyệt, bằng chứng, kết quả, chủ sở hữu nghiệp vụ, tháng thẩm định lại). Tự kiểm & sinh sổ: `py scripts/kiem_tiep_nhan.py` → tạo `ket-qua/so-dang-ky-lab.md`.
  4. **Lab 9 bước 6 (6đ):** Viết `ngay-09/lab-9.md` (trả lời 3 câu bằng ví dụ cụ thể từ `tiep-nhan.csv` và `ket-qua/so-dang-ky-lab.md`, ghi nguồn đã kiểm lại).
  5. **Capstone — Sổ đăng ký AI:** Điền `capstone/khung-ai/so-dang-ky-ai.csv` cho 7 hệ thống `la_ai = CO`.
- **Điểm phải đợi:**
  - **Đợi Đạo** hoàn thành `ngay-09/cam-su-dung.md` và `capstone/khung-ai/chinh-sach-ai.md` → Tuấn mới điền mục `## Bộ máy quản trị AI` trong `capstone/van-hanh/charter-v0.md` cho khớp 3 sử dụng bị cấm và nội dung chính sách AI (đồng thời chép bổ sung mục Ngày 8 từ fork cũ nếu cần).
  - **Đợi Đạo** xong `chinh-sach-ai.md` → cùng chạy `py scripts/kiem_so_dang_ky.py`.
  - **Đợi Đạo và Nhân** đẩy phần bài & gửi mục `INDIVIDUAL` → Tuấn cập nhật `TEAM.md`, chạy chốt `py -m labkit` và `py -m labkit --capstone`, đẩy lên `main`.

---

### Nhánh 2 — Nguyễn Quang Đạo (`@NguyenQuangDao`)
*Trục Sử dụng bị cấm, Ủy ban, Đánh giá tác động Lab & Chính sách AI (30đ Lab 9 Phần A + Chính sách AI Capstone)*

- **Việc làm ngay độc lập (không đợi ai):**
  1. **Chu trình 2 (6đ):** Viết `ngay-09/cam-su-dung.md` (3 sử dụng bị cấm cụ thể cho CaseCo, mỗi mục đủ 3 ý: *Không được*, *Vì sao*, *Kiểm bằng cách*; đối chiếu ví dụ trong `du-lieu/khung-chinh-sach-ai.md`). Tự kiểm: `py scripts/kiem_cam.py`.
  2. **Chu trình 3 (8đ):** Viết `ngay-09/hoi-dong.md` (đọc `du-lieu/ho-so-hoi-dong.md`, đóng vai Ủy ban quyết định hồ sơ DriverFast v2, liệt kê bằng chứng còn thiếu theo mã trong `du-lieu/bang-chung.csv`, nêu 2 lý do và việc phải làm). Tự kiểm: `py scripts/kiem_hoi_dong.py`.
  3. **Lab 9 bước 5 (16đ):** Viết `ngay-09/danh-gia-tac-dong.md` cho **T1 BonusFit** (đọc phiếu T1 trong `du-lieu/de-xuat-tiep-nhan.md` + `du-lieu/tom-tat-danh-gia-tac-dong.md` + `ngay-06/dpia.md` Tuấn gửi; nêu ít nhất 3 tác hại kèm người chịu, mức nghiêm trọng/khả năng 1–3, đảo ngược được, biện pháp và người chịu trách nhiệm). Tự kiểm: `py scripts/kiem_danh_gia.py`.
  4. **Capstone — Chính sách AI:** Viết trước 8/9 mục trong `capstone/khung-ai/chinh-sach-ai.md` theo `du-lieu/khung-chinh-sach-ai.md` (Mục 6 đưa 3 sử dụng bị cấm từ Chu trình 2 vào).
- **Điểm phải đợi:**
  - **Đợi Tuấn** gửi nhanh kết quả `ngay-09/ba-tuyen.csv` (~5–10 phút đầu) để hoàn thiện **Mục 3. Vai trò** trong `capstone/khung-ai/chinh-sach-ai.md` cho khớp hoàn toàn 3 tuyến.
  - **Đợi Tuấn** hoàn thành `capstone/khung-ai/so-dang-ky-ai.csv` rồi mới chạy được `py scripts/kiem_so_dang_ky.py` (vì script kiểm tra đồng thời cả `so-dang-ky-ai.csv` và `chinh-sach-ai.md`).

---

### Nhánh 3 — Nguyễn Minh Nhân (`@uscalurn`)
*Trục Kiểm toán Phần B (Độc lập 100%) & Đánh giá tác động Capstone (30đ Lab 9 Phần B + Checkpoint 2)*

- **Việc làm ngay độc lập 100% (không cần đợi ai, không đụng file ai):**
  1. **Lab 9 Phần B — Kiểm toán bộ máy (30đ, hạn trước Ngày 10):**
     - Chạy lần lượt 4 script kiểm toán để sinh file kết quả trong `ket-qua/`:
       - `py scripts/kt1_dong_thuan.py` → `ket-qua/kt1-dong-thuan.json` & `.md` (6đ)
       - `py scripts/kt2_hang_doi.py` → `ket-qua/kt2-hang-doi.json` & `.md` (6đ)
       - `py scripts/kt3_thach_thuc.py` → `ket-qua/kt3-thach-thuc.json` & `.md` (6đ)
       - `py scripts/kt4_so_dang_ky.py` → `ket-qua/kt4-so-dang-ky.json` & `.md` (4đ)
     - Đọc `ngay-09/lab-9-kiem-toan/bao-cao-thuong-nien-quan-tri-ai.md`, đối chiếu số liệu từ `kt1–kt4` để bắt lỗi **Governance theatre** (8đ).
     - Điền hoàn chỉnh `ngay-09/lab-9-kiem-toan/tra-loi.md` (ghi tên nhóm `3LonCoca`, giữ nguyên nhãn trước dấu `:`, số làm tròn 2 chữ số thập phân theo `ket-qua/*.json`).
  2. **Capstone — Đánh giá tác động (Checkpoint 2, hạn trước Ngày 10, làm sớm được ngay):**
     - Cả nhóm **chốt trước ngay từ đầu** chọn **`A08 SafeScore`** làm hệ thống cấp 3 rủi ro cao nhất (chưa kiểm định độc lập, tác động trực tiếp đến thu nhập và kỷ luật toàn bộ tài xế).
     - Dùng thẳng DPIA Ngày 6 của SafeScore (`ngay-06/dpia.md`) để viết `capstone/khung-ai/danh-gia-tac-dong.md` mà không cần đợi `so-dang-ky-ai.csv`.
     - Tự kiểm: `py scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.
- **Điểm phải đợi:**
  - **Không có điểm đợi** cho toàn bộ Phần B và bản nháp Checkpoint 2.
  - Khi làm xong sớm: **đợi Tuấn và Đạo** xong Phần A để soát chéo **3 lỗi bị trừ điểm nặng ở mọi bài** (mục 5 bên dưới) và gửi đoạn `INDIVIDUAL` cho Tuấn ghép vào `TEAM.md`.

---

## 4. Ma trận sở hữu file (Chống xung đột Git)

| File | Người giữ file chính (Owner) | Mốc nộp |
|---|---|---|
| `ngay-09/ba-tuyen.csv` | `@phamtuan2xx3-alt` | Cuối Lab 9 (Phần A) |
| `ngay-09/tiep-nhan.csv` | `@phamtuan2xx3-alt` | Cuối Lab 9 (Phần A) |
| `ket-qua/so-dang-ky-lab.md` | `@phamtuan2xx3-alt` *(script `kiem_tiep_nhan.py` sinh ra)* | Cuối Lab 9 (Phần A) |
| `ngay-09/lab-9.md` | `@phamtuan2xx3-alt` | Cuối Lab 9 (Phần A) |
| `capstone/khung-ai/so-dang-ky-ai.csv` | `@phamtuan2xx3-alt` | Capstone (23:59 cùng ngày) |
| `capstone/van-hanh/charter-v0.md` | `@phamtuan2xx3-alt` | Capstone (23:59 cùng ngày) |
| `TEAM.md` | `@phamtuan2xx3-alt` *(gom `INDIVIDUAL` của cả 3)* | Cuối buổi |
| `ngay-09/cam-su-dung.md` | `@NguyenQuangDao` | Cuối Lab 9 (Phần A) |
| `ngay-09/hoi-dong.md` | `@NguyenQuangDao` | Cuối Lab 9 (Phần A) |
| `ngay-09/danh-gia-tac-dong.md` | `@NguyenQuangDao` | Cuối Lab 9 (Phần A) |
| `capstone/khung-ai/chinh-sach-ai.md` | `@NguyenQuangDao` | Capstone (23:59 cùng ngày) |
| `ket-qua/kt1-dong-thuan.{json,md}` | `@uscalurn` *(script `kt1` sinh ra)* | Lab 9 Phần B (trước Ngày 10) |
| `ket-qua/kt2-hang-doi.{json,md}` | `@uscalurn` *(script `kt2` sinh ra)* | Lab 9 Phần B (trước Ngày 10) |
| `ket-qua/kt3-thach-thuc.{json,md}` | `@uscalurn` *(script `kt3` sinh ra)* | Lab 9 Phần B (trước Ngày 10) |
| `ket-qua/kt4-so-dang-ky.{json,md}` | `@uscalurn` *(script `kt4` sinh ra)* | Lab 9 Phần B (trước Ngày 10) |
| `ngay-09/lab-9-kiem-toan/tra-loi.md` | `@uscalurn` | Lab 9 Phần B (trước Ngày 10) |
| `capstone/khung-ai/danh-gia-tac-dong.md` | `@uscalurn` | Checkpoint 2 (trước Ngày 10) |

---

## 5. Soát 3 lỗi bị trừ nặng theo `RUBRIC.md` trước khi push

1. **Chủ hệ thống là IT, Kỹ thuật dữ liệu hay nhóm xây mô hình:** `chu_so_huu` phải là chức danh nghiệp vụ dùng kết quả (lấy từ `du-lieu/to-chuc.csv`), không phải Data Science hay Kỹ thuật dữ liệu.
2. **Sửa dữ liệu trong `du-lieu/`:** tuyệt đối không sửa bất kỳ file nào trong `du-lieu/` (`git diff du-lieu/` phải rỗng).
3. **Chủ hệ thống tự phê duyệt cấp 2 hoặc cấp 3:** `CHU_HT` không được tự phê duyệt cho `CAP_2` / `CAP_3` (cần `RR_AI` hoặc `UB_AI`, và phải có `DPO` khi hệ thống xử lý dữ liệu cá nhân).

## 6. Lệnh kiểm tra cuối trước khi push

```powershell
$env:PYTHONUTF8 = "1"
py -m labkit
py -m labkit --capstone
py scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md
```
