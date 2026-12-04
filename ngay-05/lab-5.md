# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm abcd

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | 1.00 | 0.14 | 0.25 | 0 báo nhầm |
| Sau khi sửa | EMAIL, SDT, CCCD, BIEN_SO, STK, THE | 1.00 | 0.70 | 0.83 | 0 báo nhầm |

- Bộ nhận diện khó nhất là STK vì độ dài có thể trùng với số điện thoại, CCCD hoặc mã nội bộ. Mẫu STK chỉ qua ngưỡng khi có ngữ cảnh tài khoản. Với SDT, cần thử cả cách viết liền, có dấu phân cách và dạng quốc tế `+84`.
- Báo nhầm đề xuất chấp nhận: trong câu thử giả lập “Tài khoản có mã nội bộ 111111111 để đối soát”, script gắn nhãn STK cho mã nội bộ. Che nhầm mã này có thể chấp nhận nếu người nhận bản đã che không cần đối soát theo mã. Nhóm cần xác nhận theo người nhận cụ thể. Lần chạy chính thức trên dev có 0 báo nhầm.
- Tài liệu tham khảo: mẫu EMAIL có sẵn của đề và [Handout 13](../docs/handouts/13-huong-dan-lab-5.md). Sau lần thử đầu, mẫu SDT được bổ sung cách chia nhóm chữ số ở dạng `+84` rồi kiểm lại trên tập dev.

Kết quả riêng sáu loại bắt buộc trên dev: 59 đúng, 0 báo nhầm, 0 bỏ sót. Dòng Tổng của script còn tính 20 nhãn HO_TEN và 5 nhãn DIA_CHI thuộc phần tùy chọn.

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | `token` | Nhà khoa học dữ liệu | Giữ khóa nối theo khách ở dạng mã thay thế để phân tích chat và chuyến. |
| CCCD | `thay:<CCCD>` | Nhà khoa học dữ liệu | Giữ ngữ cảnh hội thoại có nhắc đến căn cước và bỏ toàn bộ giá trị. |
| STK | `thay:<STK>` | Nhà khoa học dữ liệu | Giữ ngữ cảnh trao đổi về tài khoản và bỏ số gốc. |
| THE | `thay:<THE>` | Nhà khoa học dữ liệu | Giữ ngữ cảnh trao đổi về thẻ và bỏ cả số gốc lẫn các số cuối. |
| HO_TEN | `thay:<HO_TEN>` (dự phòng) | Nhà khoa học dữ liệu | Giữ vị trí xuất hiện tên khi có phát hiện. Bộ nhận diện hiện tại chưa có loại này. |
| EMAIL | `thay:<EMAIL>` | Nhà khoa học dữ liệu | Giữ ngữ cảnh liên hệ và bỏ cả địa chỉ email. |
| BIEN_SO | `thay:<BIEN_SO>` | Nhà khoa học dữ liệu | Giữ ngữ cảnh trao đổi về xe và bỏ giá trị có thể liên kết với tài xế. |
| DIA_CHI | `thay:<DIA_CHI>` (dự phòng) | Nhà khoa học dữ liệu | Giữ ngữ cảnh hội thoại có địa chỉ khi có phát hiện. Bộ nhận diện hiện tại chưa có loại này. |

- **Nối theo khách.** Dùng `token` cho số điện thoại. Cùng số sau chuẩn hóa và cùng khóa sẽ cho cùng token ở cả nguồn chat và nguồn chuyến. `thay` gộp mọi số vào cùng một nhãn nên mất khóa nối. Chỉ token hóa trường cần nối vì token ổn định cũng cho phép liên kết bản ghi giữa các tập. Bản xuất của lab minh họa cơ chế bằng khóa tạm thời cho lần chạy.
- **Giữ khóa và xem số thật.** Đề xuất Data Engineering giữ khóa trong kho bí mật và thực hiện token hóa cho các nguồn được phép nối. Nhà khoa học dữ liệu chỉ nhận token. Theo ma trận, tổng đài chỉ xem số thật để gọi lại đúng khách khi có ticket hỗ trợ và đang trong ca. Luồng cấp quyền giới hạn dữ liệu theo ticket được giao.
- **Chia sẻ bản đã che.** Xử lý bản xuất ở lớp `MAT` trong phạm vi lab. Token vẫn liên kết được các bản ghi và phần chat tự do có thể còn thông tin bị bỏ sót, nên bản này không được dán vào trợ lý AI công cộng.
- **Rà bản xuất.** Script xử lý 180 tin nhắn và thay thế cả 157 đoạn đã nhận diện, giữ nguyên mã tin, kênh và thời điểm. Rà nhanh 10 dòng đầu không thấy chuỗi dạng email hoặc dãy 9–16 số liền, nhưng có một dòng khớp từ ngữ liên quan tên hoặc địa chỉ. Rà toàn tệp cũng còn các chuỗi số liên tục cần phân biệt với mã nghiệp vụ hoặc dữ liệu cá nhân. Tập kiểm không có nhãn trong repo và `HO_TEN`, `DIA_CHI` chưa có bộ nhận diện, nên kết quả này chỉ xác nhận việc che các đoạn đã phát hiện.

## Chặng 3 · Ma trận truy cập trên 10 yêu cầu

| Yêu cầu | Kết quả máy in | Nhóm có đồng ý không | Nếu không, nhóm sửa gì trong ma trận |
|---|---|---|---|
| Y01 | CẤP — họ tên và số điện thoại ở dạng `DAY_DU` | Đồng ý. Tổng đài cần xác định và gọi lại đúng khách khi có ticket và đang trong ca. | — |
| Y02 | TỪ CHỐI — số CCCD của tài xế | Đồng ý. Gọi lại khách không cần số CCCD của tài xế. | — |
| Y03 | CẤP MỘT PHẦN — giá cước ở dạng `TONG_HOP`, từ chối kinh độ điểm đón | Đồng ý. Chỉ cấp số liệu giá gộp. Nếu bài toán cần thông tin địa lý, đánh giá nhu cầu dùng vùng đã tổng hợp. | — |
| Y04 | CẤP MỘT PHẦN — số điện thoại ở dạng `TOKEN`, từ chối lịch sử chuyến | Đồng ý. Token hỗ trợ nối theo khách khi cả hai nguồn có khóa nối tương thích. Yêu cầu này chưa có đầu ra lịch sử chuyến phù hợp để thực hiện phép nối. | — |
| Y05 | TỪ CHỐI — email và trường đồng ý tiếp thị | Đồng ý. Quy trình gửi chiến dịch kiểm tra trạng thái đồng ý và gửi tới danh sách đủ điều kiện. Marketing không cần quyền đọc trực tiếp hai cột nguồn. | — |
| Y06 | TỪ CHỐI — kinh độ điểm đón | Đồng ý. Gửi khuyến mãi không cần vị trí chính xác của từng chuyến. | — |
| Y07 | CẤP — ảnh và số CCCD ở dạng `DAY_DU` | Đồng ý với quyền trên hai trường phục vụ đối chiếu hồ sơ, khi có ticket và đang trong ca. | — |
| Y08 | TỪ CHỐI — khai báo sức khỏe | Đồng ý. Xếp ca chỉ cần trạng thái đủ điều kiện đã được xác nhận. Yêu cầu còn thiếu ticket và nằm ngoài ca. | — |
| Y09 | TỪ CHỐI — nội dung chat | Đồng ý. Yêu cầu nằm ngoài ca. Tra cứu khiếu nại cần qua bản chat đã che trong luồng hỗ trợ. | — |
| Y10 | CẤP — doanh thu theo kênh tuần ở dạng `TONG_HOP` | Đồng ý. Số liệu gộp theo kênh và tuần đủ cho phân tích theo kênh. | — |

- **Tách nhiệm vụ:** Nhân viên vận hành đối chiếu ảnh và số CCCD trong hồ sơ được giao. Người phê duyệt quyền truy cập hồ sơ là người khác với nhân viên thực hiện đối chiếu.
- **Phạm vi theo trường:** Script tra theo vai trò và lớp. Luồng gọi lại khách cần giới hạn `DAY_DU` ở họ tên và số điện thoại của khách trên ticket. Luồng duyệt hồ sơ cần giới hạn `DAY_DU` ở ảnh và số CCCD của hồ sơ được giao. Hai giới hạn này cần được áp dụng ở nguồn cấp dữ liệu.

## Chặng 4 · Lịch lưu giữ

| Việc | Tổng số dòng (từ `kiem_luu_giu.py`) |
|---|---:|
| XOA | 222.868.000 |
| AN_DANH | 2.860.000 |
| LUU_TRU_LANH | 0 |
| GIỮ PHÁP LÝ | 1.989.000 |

- **Sàn lưu giữ vận tải.** Dữ liệu hợp đồng điện tử trong `chuyen_di` có sàn 36 tháng theo điểm c khoản 2 Điều 18 [Nghị định 158/2024/NĐ-CP](https://congbao.chinhphu.vn/tai-ve-van-ban-so-158-2024-nd-cp-43540-53503?format=pdf#page=26). Khoản 5 Điều 11 [Thông tư 71/2024/TT-BCA](https://congbao.chinhphu.vn/tai-ve-van-ban-so-71-2024-tt-bca-43215-52808?format=pdf#page=6) quy định 12 tháng cho `du_lieu_gsht` và 3 tháng cho `hinh_anh_lai_xe`. `diem_gps_tho` đến từ ứng dụng, ngoài phạm vi nguồn thiết bị GSHT của điều này.
- **Câu hỏi cho Pháp chế.** Với ảnh CCCD dùng để duyệt hồ sơ tài xế, CaseCo có nghĩa vụ giữ ảnh gốc sau khi xác minh hay có thể chỉ giữ kết quả xác minh? Nếu phải giữ ảnh, thời hạn là bao lâu và tính từ mốc nào? Câu hỏi đang ở dạng đề xuất, chưa gửi.
- **Giữ pháp lý.** Dữ liệu chịu lệnh giữ còn hiệu lực phải được bảo toàn làm chứng cứ, kể cả sau hạn thường lệ. Theo quy trình đề xuất, Trưởng ban Pháp chế đặt hoặc gỡ lệnh bằng văn bản và ghi ngày hiệu lực vào sổ giữ pháp lý. Khi lệnh hết hiệu lực, đánh giá lại theo lịch.
- **Lệnh và bằng chứng xóa.** Owner nghiệp vụ ký lệnh theo từng tập sau khi kiểm tra lệnh giữ. Data Engineering thực hiện và lưu biên bản tại kho kiểm toán hạn chế quyền. Biên bản ghi mã lệnh, phạm vi, thời điểm, người duyệt, người chạy và kết quả, tránh ghi lại nội dung dữ liệu đã xóa.

**Kết luận.** Lần mô phỏng ngày 03/12/2026 xác định 1.989.000 dòng hết hạn vẫn cần giữ làm chứng cứ. Kết quả này dùng để kiểm tra lịch. Trước khi áp dụng ngoài mô phỏng, cần xác nhận phạm vi nghĩa vụ và thời hạn đề xuất với Pháp chế.
