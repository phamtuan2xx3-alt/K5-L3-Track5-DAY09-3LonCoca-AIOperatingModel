# Charter quản trị dữ liệu CaseCo · v0 · Nhóm 3LonCoca

> Charter này lớn dần qua 13 ngày. Chép các mục đã điền ở Ngày 2–8 từ fork Ngày 8. Ngày 9 điền mục "Bộ máy quản trị AI". Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

## Glossary & catalog

- Ai sở hữu chương trình catalog (chức danh): …
- Baseline độ phủ "đủ cả ba" (owner, mô tả đã duyệt, dữ liệu cá nhân) trên các dòng catalog, ngày đo (lấy từ `python3 -m labkit`): …
- Mục tiêu sau 90 ngày (số, hạn và một chỉ số chất lượng đi kèm): …
- Quy tắc mô tả do AI viết: …
- Luồng duyệt thuật ngữ (ai đề xuất, ai duyệt, trạng thái nào): …
- Nhịp rà lại catalog và glossary: …
- Chỉ số này có thể bị "làm đẹp" thế nào, và nhóm chặn bằng cách nào: …

## Lineage và chất lượng dữ liệu

Điền ở Ngày 4 (chép từ fork Ngày 4).

> Thay dòng "Điền ở Ngày 4." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Owner chương trình chất lượng dữ liệu (chức danh): <một chức danh, không phải đơn vị hay Data Engineering>
> - CDE trọng yếu và số quy tắc của mỗi CDE: <từ capstone/chat-luong/quy-tac-cde.md>
> - Mức sự cố 1/2/3 và SLA khoanh vùng: <từ capstone/chat-luong/sla.csv>
> - Quy tắc nào chặn pipeline, quy tắc nào chỉ cảnh báo, và vì sao: <...>
> - Lineage cột và thay đổi nguồn nguy hiểm nhất: <link capstone/chat-luong/lineage-cot.md>
> - Hợp đồng với bên cung cấp: số ngày báo trước khi đổi kiểu hoặc đơn vị: <...>
> - Chi phí một lỗi theo quy tắc 1-10-100 (phòng ngừa, sửa, để lọt): <một ví dụ của CaseCo>
> - Kết quả do trợ lý AI nháp được duyệt thế nào (skill caseco-dq-rule, caseco-dq-incident): <...>
> - Nhịp rà quy tắc và ngưỡng: <...>

## Phân loại, truy cập và vòng đời

Điền ở Ngày 5.

> Thay dòng "Điền ở Ngày 5." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Bốn lớp dữ liệu của CaseCo và quy tắc xử lý tối thiểu của mỗi lớp (lưu, truyền, chia sẻ, dán vào công cụ AI): <...>
> - Cách lớp nội bộ khớp với phân loại pháp lý (dữ liệu cá nhân cơ bản, nhạy cảm; dữ liệu quan trọng, cốt lõi): <...>
> - Ai duyệt phân loại một trường mới, và trong bao lâu: <...>
> - Mô hình truy cập (RBAC, ABAC hay kết hợp) và một ví dụ điều kiện ABAC: <link ngay-05/ma-tran-truy-cap.csv>
> - Ai duyệt cấp quyền vào dữ liệu Hạn chế, và nhịp rà quyền: <...>
> - Kỹ thuật bảo vệ cho từng lớp khi lưu, khi hiển thị, khi đưa sang phân tích: <...>
> - Khóa token và khóa mã hóa do ai giữ, ở đâu: <...>
> - Lịch lưu giữ, người ký lệnh xóa, cách lưu bằng chứng xóa, và ai được đặt hoặc gỡ lệnh giữ pháp lý: <link ngay-05/lich-luu-giu.csv>
> - Một câu hỏi về căn cứ pháp lý đã gửi Pháp chế và đang chờ trả lời: <...>

## Bảo vệ dữ liệu cá nhân

Điền ở Ngày 6.

> Thay dòng "Điền ở Ngày 6." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Cơ sở pháp lý cho ba hoạt động xử lý chính của CaseCo, theo Luật 91/2025 (Điều 9 hoặc Điều 19): <...>
> - Cách xin, lưu bằng chứng và cho rút lại sự đồng ý (theo từng mục đích, không mặc định): <...>
> - Quy trình yêu cầu của chủ thể: kênh nhận, cách xác minh, owner chịu hạn, thời hạn theo Nghị định 356 Điều 5: <link ngay-06/ban-do-muc-dich.csv>
> - Danh sách các chặng chuyển dữ liệu ra nước ngoài và tình trạng hồ sơ đánh giá: <...>
> - DPIA đã làm, kết luận, rủi ro còn lại và người ký: <link ngay-06/dpia.md>
> - Kỹ thuật tăng cường quyền riêng tư cho dữ liệu chia sẻ, công bố (k, l, ngưỡng gộp tối thiểu): <link ngay-06/khai-quat.json>
> - Nhân sự bảo vệ dữ liệu cá nhân và người nhận báo cáo vi phạm: <...>

## Quản trị AI

Điền ở Ngày 7.

> Thay dòng "Điền ở Ngày 7." bằng các ý dưới đây, mỗi ý một gạch đầu dòng, không để lại "…":
>
> - Số hệ thống AI trong danh mục, số hệ thống tác động cao, hệ thống ưu tiên quản trị trước và vì sao: <link capstone/khung-ai/danh-muc-ai.csv>
> - Kiểm soát của quản trị dữ liệu (Ngày 3–6) được dùng lại ở giai đoạn nào của vòng đời AI: <link ngay-07/vong-doi.csv>
> - Kiểm soát mới riêng cho AI và giai đoạn của nó (ví dụ kiểm định trước phát hành, giám sát trôi dạt): <...>
> - Quy tắc bắt buộc datasheet trước khi một tập dữ liệu được dùng để huấn luyện, và ai duyệt datasheet: <link ngay-07/datasheet.md>
> - Thuộc tính nhạy cảm được giữ riêng để kiểm định thay vì đưa vào mô hình: <link ngay-07/quyet-dinh-thuoc-tinh.csv>
> - Bốn yêu cầu kiểm được rút từ nguyên tắc AI của OECD (chỉ số, ngưỡng, owner, nhịp kiểm): <link ngay-07/yeu-cau-kiem-duoc.csv>

## Tuân thủ pháp luật về AI

- **Thị trường và luật áp dụng:** CaseCo hoạt động tại Việt Nam, chuẩn bị mở dịch vụ tại Ba Lan (EU). Áp dụng Luật 134/2025/QH15, NĐ 142/2026/NĐ-CP và QĐ 33/2026/QĐ-TTg cho hoạt động tại Việt Nam; EU AI Act (Điều 2) cho hệ thống đưa ra thị trường EU hoặc có đầu ra được dùng ở EU. Luật 91/2025 về dữ liệu cá nhân vẫn áp dụng theo phạm vi của luật. Đây là phương án quản trị giả định theo tài liệu Lab, không phải xác nhận CaseCo đã triển khai.
- **Xếp loại:** Theo 7 hệ thống AI trong danh mục tham khảo, giả định xem xét mở rộng sang Ba Lan: EU có 3 CAO (A05, A08, A10), 1 MINH_BACH (A06), 3 TOI_THIEU (A01, A03, A11); Việt Nam có 0 CAO, 1 TRUNG_BINH (A06), 6 THAP. A05, A08, A10 chênh lệch lớn giữa hai luật; A05/A08 được xếp CAO theo giả định chức năng ảnh hưởng điều kiện làm việc của tài xế theo Phụ lục III điểm 4(b), vẫn cần Pháp chế xác minh trước khi triển khai thực tế tại EU. A11 chỉ xếp tối thiểu theo giả định xác minh 1:1, không dùng để quản lý lao động. Xem [xep-loai-rui-ro.csv](../khung-ai/xep-loai-rui-ro.csv).
- **Tự phân loại và ký hồ sơ:** Nhà cung cấp tự phân loại trước khi đưa hệ thống vào sử dụng (Điều 10 Luật 134/2025). Owner nghiệp vụ trong bảng xếp loại chịu trách nhiệm lập, ký xác nhận nội bộ hồ sơ với Pháp chế/DPO rà soát; người đại diện có thẩm quyền của CaseCo ký và gửi hồ sơ phân loại mức trung bình/cao qua Cổng một cửa về AI. Khi mua hệ thống (A11), Owner kiểm bằng chứng phân loại của nhà cung cấp, phối hợp phân loại lại nếu sửa đổi hoặc đổi mục đích làm tăng rủi ro. IT/Data Engineering hỗ trợ kỹ thuật và bằng chứng, không tự ký thay Owner. Rà lại trước mỗi phiên bản hoặc khi đổi chức năng, thị trường, vai trò hay nhóm bị ảnh hưởng.
- **Ba ưu tiên và thời hạn nội bộ:** (1) Với nhóm trung bình/minh bạch (`A06`), hoàn tất tự phân loại, hồ sơ thông báo và minh bạch AI (`EU-T50-1`, `VN-PL`, `VN-MB`) với hạn nội bộ `2027-01` (lưu ý Điều 50 EU đã có hiệu lực từ 02/08/2026 theo tài liệu Lab); với nhóm thấp (`A01`, `A03`, `A11`), hoàn tất hồ sơ tự phân loại Việt Nam (`VN-PL`) hạn `2027-03`. (2) Với các hệ thống rủi ro cao theo EU AI Act (`A05`, `A08`, `A10`), xây dựng đầy đủ quản lý rủi ro, quản trị dữ liệu, giám sát của con người và thông báo cho người lao động (`EU-RM`, `EU-DG`, `EU-HO`, `EU-D-WORK`), có hồ sơ kỹ thuật, nhật ký, kiểm thử và quyền dừng. (3) Nếu CaseCo là nhà cung cấp ngoài EU hoặc triển khai tại Ba Lan, hoàn tất đánh giá sự phù hợp và chỉ định đại diện ủy quyền tại EU (`EU-CA`, `EU-AR`); toàn bộ nghĩa vụ mục (2) và (3) đặt hạn nội bộ **`2027-09`** (trước mốc 02/12/2027 cho Phụ lục III 3 tháng theo bản tóm tắt Lab). Chặn đưa vào sử dụng khi thiếu nghĩa vụ đến hạn.
- **Khung quản lý:** Dùng NIST AI RMF để tổ chức thực thi: GOVERN giao Owner, chính sách và năng lực AI; MAP nhận diện hệ thống, bối cảnh, người bị ảnh hưởng và phạm vi pháp luật; MEASURE kiểm thử công bằng, an toàn, độ chính xác và minh bạch; MANAGE ưu tiên rủi ro, chặn phát hành, ứng phó và khiếu nại. Dùng ISO/IEC 42001 làm khung tham chiếu hệ thống quản lý AI, chuẩn hóa quy trình, bằng chứng, đánh giá nội bộ và cải tiến liên tục. Hai khung hỗ trợ tuân thủ chứ không thay thế nghĩa vụ pháp luật; không tuyên bố đã được chứng nhận.

## Bộ máy quản trị AI

- **Ủy ban Quản trị AI và kết nối Hội đồng quản trị dữ liệu (Ngày 2):** Ủy ban Quản trị AI (`UB_AI`) do Giám đốc Rủi ro (`CRO`) chủ trì, thành viên gồm Giám đốc Pháp chế (`GC`), Cán bộ bảo vệ dữ liệu cá nhân (`DPO`), Giám đốc Công nghệ (`CTO`), Trưởng phòng Rủi ro AI (`RR_AI`) và các giám đốc nghiệp vụ sở hữu hệ thống AI; họp định kỳ hằng tháng (12 phiên/năm) và họp đột xuất khi có sự cố nghiêm trọng. Ủy ban AI nối trực tiếp với Hội đồng quản trị dữ liệu (Ngày 2) qua việc dùng chung danh mục tài sản/dữ liệu, chung chủ sở hữu nghiệp vụ (như Giám đốc Vận hành / Giám đốc Vận hành tài xế), chung đầu mối `DPO` và lịch họp lồng ghép hằng tháng để hệ thống AI không phải xin duyệt hai lần nhưng vẫn rạch ròi thẩm quyền (Hội đồng dữ liệu quyết định việc chia sẻ/sử dụng dữ liệu cá nhân nhạy cảm; Ủy ban Quản trị AI phê duyệt hệ thống `CAP_3` và chính sách AI).
- **Ba tuyến cho AI:** Tuyến 1 gồm Nhóm Khoa học dữ liệu (`V1`, báo cáo `CTO`) và chủ sở hữu nghiệp vụ như Giám đốc Vận hành tài xế (`V2`, báo cáo `COO`) sở hữu rủi ro; Tuyến 2 gồm Nhóm Kiểm định mô hình (`V3`, `KD`, báo cáo `CRO` — độc lập hoàn toàn với `CTO`), Phòng Rủi ro AI (`V4`, báo cáo `CRO`) và DPO (`V5`, báo cáo `GC`); Tuyến 3 là Kiểm toán nội bộ (`V6`, báo cáo Ủy ban Kiểm toán `UB_KT` thuộc `HDQT`). Xem [ba-tuyen.csv](../../ngay-09/ba-tuyen.csv).
- **Chính sách AI (bản phác thảo) và ba sử dụng bị cấm quan trọng nhất:** Áp dụng cho toàn bộ vòng đời AI (hệ thống tự xây, mua ngoài và công cụ công cộng) và toàn bộ CM1–CM5; ba sử dụng bị cấm cụ thể tại CaseCo gồm: (1) suy ra cảm xúc tài xế từ giọng nói tổng đài như `GiongNoi` (CM1), (2) dùng dân tộc, tôn giáo, quốc tịch hoặc biến thay thế như họ, quê quán để xếp hạng ứng viên `DriverFast` (CM2), và (3) thu thập ảnh khuôn mặt hàng loạt, không chọn lọc từ internet hoặc camera để lập kho nhận dạng cho `FaceCheck` (CM4). Xem [chinh-sach-ai.md](../khung-ai/chinh-sach-ai.md) và [cam-su-dung.md](../../ngay-09/cam-su-dung.md).
- **Sổ đăng ký AI:** Theo dõi đủ 7 hệ thống AI (`la_ai = CO`), gồm 3 hệ thống `CAP_2` (`A01`, `A03`, `A06`) và 4 hệ thống `CAP_3` (`A05` chuyển chủ sở hữu sang `Giám đốc Vận hành` thuộc Tuyến 1 để đảm bảo tách nhiệm vụ, `A08`, `A10` v1 đang chạy / bản nâng cấp v2 bị Ủy ban `TRA_LAI` ở Chu trình 3, và `A11` đang `CHO_PHE_DUYET`). Phòng Rủi ro AI (`RR_AI`) giữ sổ và đối chiếu với nhật ký triển khai khi thay đổi phiên bản, mục đích hoặc trạng thái (tối thiểu hằng quý). Với 3 hệ thống `CAP_3` đang vận hành nhưng chưa có kiểm định độc lập (`A05`, `A08`, `A10` v1), chủ nghiệp vụ trình `UB_AI` phương án tạm dừng cơ chế tự động giữ tiền cuốc/thưởng/kỷ luật/từ chối và Nhóm Kiểm định (`KD`) hoàn thành `EV-KD` chậm nhất trước `2027-03`, thẩm định lại định kỳ vào `2027-09`. Xem [so-dang-ky-ai.csv](../khung-ai/so-dang-ky-ai.csv).
- **Quy trình tiếp nhận:** Mọi hệ thống mới hoặc thay đổi mục đích phải nộp phiếu tiếp nhận (`EV-HS`) qua Phòng Rủi ro AI để sàng lọc cấm (`CAM`/`R0` → `RR_AI` từ chối, báo `UB_AI`), rồi phân cấp: `CAP_1` (`CHU_HT` tự duyệt; cần `EV-HS`, `EV-TDG`; thẩm định lại khi đổi mục đích); `CAP_2` (`RR_AI` duyệt, thêm `DPO` nếu có `R2a`; cần `EV-HS`, `EV-TDG` + `EV-DPIA`/`EV-MB`/`EV-NCC`; thẩm định lại sau 24 tháng); `CAP_3` (`UB_AI` duyệt sau khi `KD` ký `EV-KD`, thêm `DPO` khi có dữ liệu cá nhân; cần đủ `EV-HS`, `EV-AIIA`, `EV-DS`, `EV-KD`, `EV-MC`, `EV-GS`, `EV-CN`, `EV-PC` + `EV-DPIA`/`EV-NCC`; thẩm định lại sau 12 tháng).
- **Hệ thống đánh giá tác động trước Checkpoint 2 và phần dùng lại từ DPIA Ngày 6:** Chọn **`A08` Điểm an toàn lái xe (SafeScore)** (hệ thống `CAP_3` tác động rộng nhất tới ~42.000 tài xế và chưa kiểm định độc lập); dùng lại trực tiếp từ DPIA Ngày 6 luồng dữ liệu `app_tai_xe → kho_tai_xe → sao_luu_sg`, cơ sở pháp lý `P2`/`P5` (giữ dừng `P3` thưởng/kỷ luật), biện pháp gỡ SDK thu thừa, chỉ ghi GPS khi đang có cuốc xe, xóa tự động sau 30–90 ngày và hồ sơ Mẫu số 09/10 Cục A05, đồng thời bổ sung đánh giá tác hại thuật toán và nghĩa vụ EU AI Act Phụ lục III điểm 4(b). Xem [danh-gia-tac-dong.md](../khung-ai/danh-gia-tac-dong.md).
