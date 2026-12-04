# Lab 5 · Ai được xem, ở dạng nào, trong bao lâu · Nhóm …

> Điền trong giờ. Mỗi ô "…" phải được thay bằng nội dung thật trước khi chạy `python3 -m labkit`.
> Ghi đúng kết quả máy in ra; không chạy lại cho tới khi đẹp.

## Chặng 1 · Nhận diện dữ liệu cá nhân trong chat (tập dev)

| Lần chạy | Bộ nhận diện đã có | Precision | Recall | F1 | Báo nhầm đáng chú ý nhất |
|---|---|---:|---:|---:|---|
| Khởi đầu | EMAIL, SDT đơn giản | … | … | … | … |
| Sau khi sửa | … | … | … | … | … |

- Bộ nhận diện nào khó nhất, vì sao: …
- Một báo nhầm nhóm cố ý chấp nhận (và vì sao chấp nhận được): …
- Nguồn của các mẫu regex (`Nhóm` hoặc tên công cụ AI và phần nhóm sửa): …

## Chặng 2 · Che theo người nhận

| Loại | Toán tử trong `chinh-sach-che.json` | Người nhận bản đã che | Vì sao chọn toán tử này |
|---|---|---|---|
| SDT | … | … | … |
| CCCD | … | … | … |
| STK | … | … | … |
| THE | … | … | … |
| HO_TEN | … | … | … |

- Nhà khoa học dữ liệu cần nối chat với chuyến theo khách mà không thấy số điện thoại. Toán tử nào làm được, và vì sao `thay` không làm được: …
- Ai giữ khóa `CASECO_KHOA_TOKEN` (không phải người nhận dữ liệu), và nhân viên tổng đài được thấy số thật trong trường hợp nào: …
- Bản `ket-qua/chat_kiem_da_che.csv` có được dán vào trợ lý AI công cộng không? Trả lời theo lớp dữ liệu của bản đã che: …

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
| XOA | … |
| AN_DANH | … |
| LUU_TRU_LANH | … |
| GIỮ PHÁP LÝ | … |

- Ba tập có sàn luật vận tải (`chuyen_di`, `du_lieu_gsht`, `hinh_anh_lai_xe`): văn bản, điều, số tháng tối thiểu; và vì sao `diem_gps_tho` không theo sàn GSHT: …
- Tập dữ liệu nhóm chưa chắc căn cứ pháp lý, và câu hỏi gửi Pháp chế: …
- Vì sao dữ liệu đang giữ pháp lý không được xóa dù đã hết hạn, và ai được gỡ lệnh giữ: …
- Ai ký lệnh xóa, và bằng chứng xóa lưu ở đâu: …

**Kết luận:** …
