# Kế Hoạch Phân Công Song Song (3 Thành Viên) · Track 5 · Ngày 9 (AI Operating Model)

- **Nhóm:** 3LonCoca (`K5-L3-Track5-DAY09-3LonCoca-AIOperatingModel`)
- **Lớp:** L3 Track 5
- **Thành viên (3 người):**
  1. `@phamtuan2xx3-alt` — Phạm Quang Tuấn (`2A202603824`)
  2. `@NguyenQuangDao` — Nguyễn Quang Đạo (`2A202603614`)
  3. `@uscalurn` — Nguyễn Minh Nhân (`2A202603723`)
- **Nguyên tắc phân công:**
  - **Chỉ duy nhất `@phamtuan2xx3-alt` phụ trách toàn bộ các phần có dùng/tham chiếu lab cũ (Ngày 2, Ngày 6, Ngày 7–8).**
  - **`@NguyenQuangDao` và `@uscalurn` làm 100% độc lập chỉ trong repo Ngày 9**, không cần mở hay tra cứu bất kỳ lab cũ nào.
  - Mỗi file đầu ra chỉ có **1 người giữ file chính** để tránh xung đột Git (`merge conflict`), ghi rõ các điểm phải đợi nhau trước khi tích hợp.

---

## 1. Tài liệu từ lab cũ (Chỉ `@phamtuan2xx3-alt` xử lý)

Repo Ngày 9 đã có sẵn dữ liệu gốc trong `du-lieu/`, không cần copy code hay script từ lab cũ. Riêng các phần liên kết với lab cũ được gom trọn cho **`@phamtuan2xx3-alt`**:

| Lab cũ | Tài liệu tham chiếu | Dùng vào việc gì ở Ngày 9 | Ghi chú |
|---|---|---|---|
| **Ngày 6** | `ngay-06/dpia.md` (DPIA cho FaceCheck & SafeScore) | Điền mục `2. Dùng lại từ DPIA` trong cả 2 file đánh giá tác động (`ngay-09/danh-gia-tac-dong.md` và `capstone/khung-ai/danh-gia-tac-dong.md`) và mục Ngày 9 của Charter. | `@phamtuan2xx3-alt` làm trọn cả 2 file đánh giá tác động, không cần gửi sang cho Đạo hay Nhân. |
| **Ngày 7–8** | `capstone/khung-ai/danh-muc-ai.csv`, `xep-loai-rui-ro.csv`, `capstone/van-hanh/charter-v0.md` | Điền `capstone/khung-ai/so-dang-ky-ai.csv` (7 hệ thống `la_ai = CO`) và ghép mục Ngày 8 (cùng Ngày 2–7 nếu có) vào `capstone/van-hanh/charter-v0.md` cho sạch Checkpoint 2. | Vì nhóm mới là **3LonCoca**, giữ nguyên bản tham khảo sẵn của `danh-muc-ai.csv` và `xep-loai-rui-ro.csv` trong repo Ngày 9 cho thống nhất. |
| **Ngày 2** | `K5-L3-Track5-DAY02-GI-GovernanceCouncil` | Tham chiếu cơ chế vận hành của **Hội đồng quản trị dữ liệu (Data Governance Council)** để mô tả cách nối với **Ủy ban Quản trị AI** trong mục `## Bộ máy quản trị AI` của `charter-v0.md`. | Chỉ `@phamtuan2xx3-alt` đọc để viết Charter. |

---

## 2. Sơ đồ luồng làm việc song song (3 người)

```mermaid
flowchart LR
    subgraph P0["Chuẩn bị chung (10 phút đầu)"]
        S0["Cả 3 người: pull main, chạy check_setup.py\nĐọc tom-tat-bo-may-va-mrm.md & quy-tac-phan-cap.md"]
    end

    subgraph W1["3 luồng độc lập song song"]
        T1["@phamtuan2xx3-alt (Ôm trọn lab cũ)\n1. ngay-09/danh-gia-tac-dong.md (16đ)\n2. capstone/khung-ai/so-dang-ky-ai.csv\n3. capstone/khung-ai/danh-gia-tac-dong.md (A08 SafeScore)"]
        D1["@NguyenQuangDao (0 lab cũ · 42đ)\n1. hoi-dong.md (8đ)\n2. tiep-nhan.csv + so-dang-ky-lab.md (28đ)\n3. lab-9.md (6đ)"]
        N1["@uscalurn (0 lab cũ · 42đ + CS AI)\n1. ba-tuyen.csv (6đ)\n2. cam-su-dung.md (6đ)\n3. capstone/khung-ai/chinh-sach-ai.md\n4. Phần B: kt1..kt4 + tra-loi.md (30đ)"]
    end

    SYNC1["Điểm đồng bộ\nNhân gửi ba-tuyen.csv, cam-su-dung.md, chinh-sach-ai.md cho Tuấn\nTuấn điền Charter Ngày 9 & chạy chung kiem_so_dang_ky.py"]
    FINAL["Chốt cuối & Nộp bài\nĐạo & Nhân push + gửi INDIVIDUAL\nTuấn cập nhật TEAM.md, chạy labkit & labkit --capstone -> Push main"]

    P0 --> T1
    P0 --> D1
    P0 --> N1
    N1 --> SYNC1
    T1 --> SYNC1
    D1 --> FINAL
    SYNC1 --> FINAL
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
*Ôm trọn toàn bộ các phần có dùng lab cũ (Ngày 2, 6, 7–8) + Tích hợp cuối (16đ Lab 9 Phần A + Sổ đăng ký + Đánh giá tác động Capstone + Charter + QA/Nộp bài)*

- **Việc làm ngay độc lập (không đợi ai):**
  1. **Lab 9 bước 5 (16đ):** Viết `ngay-09/danh-gia-tac-dong.md` cho **T1 BonusFit** (đọc phiếu T1 trong `du-lieu/de-xuat-tiep-nhan.md` + `du-lieu/tom-tat-danh-gia-tac-dong.md` + dùng lại luồng dữ liệu, cơ sở pháp lý, biện pháp từ `ngay-06/dpia.md`). Tự kiểm: `py scripts/kiem_danh_gia.py`.
  2. **Capstone — Sổ đăng ký AI:** Điền `capstone/khung-ai/so-dang-ky-ai.csv` cho 7 hệ thống `la_ai = CO` dựa trên danh mục và bảng xếp loại Ngày 7–8.
  3. **Capstone — Đánh giá tác động (Checkpoint 2, hạn trước Ngày 10):** Viết `capstone/khung-ai/danh-gia-tac-dong.md` cho **`A08 SafeScore`** (hệ thống cấp 3 rủi ro cao nhất, dùng trực tiếp DPIA Ngày 6 của SafeScore). Tự kiểm: `py scripts/kiem_danh_gia.py capstone/khung-ai/danh-gia-tac-dong.md`.
- **Điểm phải đợi:**
  - **Đợi Nhân** hoàn thành `ngay-09/ba-tuyen.csv`, `ngay-09/cam-su-dung.md` và `capstone/khung-ai/chinh-sach-ai.md` → Tuấn điền mục `## Bộ máy quản trị AI` trong `capstone/van-hanh/charter-v0.md` (nối với Hội đồng quản trị dữ liệu Ngày 2, dẫn DPIA Ngày 6 và ghép mục Ngày 8 nếu cần) và chạy chung `py scripts/kiem_so_dang_ky.py`.
  - **Đợi Đạo và Nhân** đẩy phần bài & gửi mục `INDIVIDUAL` → Tuấn cập nhật `TEAM.md`, chạy chốt `py -m labkit` và `py -m labkit --capstone`, soát 3 lỗi bị trừ nặng theo `RUBRIC.md` rồi đẩy lên `main`.

---

### Nhánh 2 — Nguyễn Quang Đạo (`@NguyenQuangDao`)
*Độc lập 100%, KHÔNG dùng lab cũ (42đ Lab 9 Phần A)*

- **Việc làm ngay độc lập hoàn toàn (không cần mở lab cũ):**
  1. **Chu trình 3 (8đ):** Viết `ngay-09/hoi-dong.md` (đọc `du-lieu/ho-so-hoi-dong.md`, đóng vai Ủy ban quyết định hồ sơ DriverFast v2, liệt kê bằng chứng còn thiếu theo mã trong `du-lieu/bang-chung.csv`, nêu 2 lý do và việc phải làm). Tự kiểm: `py scripts/kiem_hoi_dong.py`.
  2. **Lab 9 bước 1–4 (28đ):** Điền `ngay-09/tiep-nhan.csv` cho `T1–T4` theo `du-lieu/de-xuat-tiep-nhan.md` và `du-lieu/quy-tac-phan-cap.md` (lưu ý theo `docs/handouts/22-huong-dan-lab-9.md`: *tài xế ở Ba Lan được coi là người lao động*, không cần mở repo Ngày 8). Chạy `py scripts/kiem_tiep_nhan.py` để tự kiểm và sinh `ket-qua/so-dang-ky-lab.md`.
  3. **Lab 9 bước 6 (6đ):** Viết `ngay-09/lab-9.md` (trả lời 3 câu bằng ví dụ cụ thể từ `tiep-nhan.csv` và `ket-qua/so-dang-ky-lab.md` mình vừa làm, ghi nguồn đã kiểm lại).
- **Điểm phải đợi & đồng bộ với Tuấn:**
  - **Không phải đợi ai** khi làm bài, nhưng cần đồng bộ với bài của Tuấn ở 2 điểm: (i) thống nhất `T1 BonusFit` ở cấp `CAP_3` (`quy_tac = R3a;R3b;R2a;R2b`, bằng chứng tối thiểu `EV-HS;EV-AIIA;EV-DS;EV-KD;EV-MC;EV-GS;EV-CN;EV-PC;EV-DPIA`), và (ii) câu 3 trong `ngay-09/lab-9.md` (*"Với BonusFit, bằng chứng nào khó có nhất, và vì sao"*) bám sát phân tích đánh giá tác động của Tuấn.
  - Xong bài thì push lên `main` và gửi đoạn `INDIVIDUAL` cho Tuấn cập nhật `TEAM.md`.

---

### Nhánh 3 — Nguyễn Minh Nhân (`@uscalurn`)
*Độc lập 100%, KHÔNG dùng lab cũ (12đ Chu trình 1–2 + Chính sách AI + 30đ Lab 9 Phần B)*

- **Việc làm ngay độc lập hoàn toàn (không cần mở lab cũ):**
  1. **Chu trình 1 (6đ):** Điền `ngay-09/ba-tuyen.csv` (7 vai `V1–V7` theo `du-lieu/vai-tro.csv`, tuyến, người nhận báo cáo theo `du-lieu/to-chuc.csv`, lý do). Tự kiểm: `py scripts/kiem_ba_tuyen.py`.
  2. **Chu trình 2 (6đ):** Viết `ngay-09/cam-su-dung.md` (3 sử dụng bị cấm cụ thể cho CaseCo, mỗi mục đủ 3 ý: *Không được*, *Vì sao*, *Kiểm bằng cách*; xem ví dụ trong `du-lieu/khung-chinh-sach-ai.md`). Tự kiểm: `py scripts/kiem_cam.py`.
  3. **Capstone — Chính sách AI:** Viết trọn 9 mục trong `capstone/khung-ai/chinh-sach-ai.md` theo `du-lieu/khung-chinh-sach-ai.md`. Vì Nhân giữ luôn `ba-tuyen.csv` (Mục 3) và `cam-su-dung.md` (Mục 6) nên **tự đồng bộ được ngay, không phải đợi ai**.
  4. **Lab 9 Phần B — Kiểm toán bộ máy (30đ, hạn trước Ngày 10):**
     - Chạy lần lượt 4 script kiểm toán để sinh kết quả vào `ket-qua/`:
       - `py scripts/kt1_dong_thuan.py` → `ket-qua/kt1-dong-thuan.json` & `.md` (6đ)
       - `py scripts/kt2_hang_doi.py` → `ket-qua/kt2-hang-doi.json` & `.md` (6đ)
       - `py scripts/kt3_thach_thuc.py` → `ket-qua/kt3-thach-thuc.json` & `.md` (6đ)
       - `py scripts/kt4_so_dang_ky.py` → `ket-qua/kt4-so-dang-ky.json` & `.md` (4đ)
     - Đọc `ngay-09/lab-9-kiem-toan/bao-cao-thuong-nien-quan-tri-ai.md`, đối chiếu số liệu từ `kt1–kt4` để bắt lỗi **Governance theatre** (8đ).
     - Điền hoàn chỉnh `ngay-09/lab-9-kiem-toan/tra-loi.md` (ghi tên nhóm `3LonCoca`, giữ nguyên nhãn trước dấu `:`, số làm tròn 2 chữ số thập phân).
- **Điểm phải đợi:**
  - **Không phải đợi ai** khi làm bài.
  - Cần đẩy sớm `ba-tuyen.csv`, `cam-su-dung.md`, `chinh-sach-ai.md` cho Tuấn viết Charter Ngày 9 và chạy chung `py scripts/kiem_so_dang_ky.py` cùng `so-dang-ky-ai.csv`; cuối giờ gửi đoạn `INDIVIDUAL` cho Tuấn cập nhật `TEAM.md`.

---

## 4. Ma trận sở hữu file (Chống xung đột Git)

| File | Người giữ file chính (Owner) | Dùng lab cũ? | Mốc nộp |
|---|---|---|---|
| `ngay-09/danh-gia-tac-dong.md` | `@phamtuan2xx3-alt` | Có (DPIA Ngày 6) | Cuối Lab 9 (Phần A) |
| `capstone/khung-ai/so-dang-ky-ai.csv` | `@phamtuan2xx3-alt` | Có (Ngày 7–8) | Capstone (23:59 cùng ngày) |
| `capstone/van-hanh/charter-v0.md` | `@phamtuan2xx3-alt` | Có (Ngày 2, 6, 8) | Capstone (23:59 cùng ngày) |
| `capstone/khung-ai/danh-gia-tac-dong.md` | `@phamtuan2xx3-alt` | Có (DPIA Ngày 6) | Checkpoint 2 (trước Ngày 10) |
| `TEAM.md` | `@phamtuan2xx3-alt` *(gom `INDIVIDUAL` của cả 3)* | Không | Cuối buổi |
| `ngay-09/hoi-dong.md` | `@NguyenQuangDao` | Không | Cuối Lab 9 (Phần A) |
| `ngay-09/tiep-nhan.csv` | `@NguyenQuangDao` | Không | Cuối Lab 9 (Phần A) |
| `ket-qua/so-dang-ky-lab.md` | `@NguyenQuangDao` *(script `kiem_tiep_nhan.py` sinh ra)* | Không | Cuối Lab 9 (Phần A) |
| `ngay-09/lab-9.md` | `@NguyenQuangDao` | Không | Cuối Lab 9 (Phần A) |
| `ngay-09/ba-tuyen.csv` | `@uscalurn` | Không | Cuối Lab 9 (Phần A) |
| `ngay-09/cam-su-dung.md` | `@uscalurn` | Không | Cuối Lab 9 (Phần A) |
| `capstone/khung-ai/chinh-sach-ai.md` | `@uscalurn` | Không | Capstone (23:59 cùng ngày) |
| `ket-qua/kt1-dong-thuan.{json,md}` | `@uscalurn` *(script `kt1` sinh ra)* | Không | Lab 9 Phần B (trước Ngày 10) |
| `ket-qua/kt2-hang-doi.{json,md}` | `@uscalurn` *(script `kt2` sinh ra)* | Không | Lab 9 Phần B (trước Ngày 10) |
| `ket-qua/kt3-thach-thuc.{json,md}` | `@uscalurn` *(script `kt3` sinh ra)* | Không | Lab 9 Phần B (trước Ngày 10) |
| `ket-qua/kt4-so-dang-ky.{json,md}` | `@uscalurn` *(script `kt4` sinh ra)* | Không | Lab 9 Phần B (trước Ngày 10) |
| `ngay-09/lab-9-kiem-toan/tra-loi.md` | `@uscalurn` | Không | Lab 9 Phần B (trước Ngày 10) |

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

## 7. Mốc nộp cá nhân bắt buộc (Cả 3 thành viên)

Theo `SUBMISSION.md`, `RUBRIC.md` và `docs/handouts/23-phieu-ra-lop-va-bai-ve-nha.md`:
1. **Phiếu ra lớp (cá nhân, trên giấy, cuối buổi · 0–2 điểm):** mỗi bạn tự viết và nộp tại lớp.
2. **Bài cá nhân sau buổi trên LMS (tối đa 400 chữ, trước Ngày 10):** dựa trên đánh giá tác động Capstone của nhóm — thống nhất cả 3 thành viên đều dùng chung hệ thống **`A08 SafeScore`** (`capstone/khung-ai/danh-gia-tac-dong.md`).
3. **Link fork trên LMS & đọc chéo:** sau khi Tuấn chạy `py -m labkit --capstone` và push xong cuối buổi, cả 3 thành viên nộp **link fork `K5-L3-Track5-DAY09-3LonCoca-AIOperatingModel`** trên LMS và điền tên **nhóm đọc chéo sổ đăng ký AI** vào dòng 5 của `TEAM.md`.
