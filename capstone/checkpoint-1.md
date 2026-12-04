# Checkpoint 1 · Data Governance Charter · Nhóm abcd

> Phiếu tự kiểm trước khi nộp Checkpoint 1 (20% điểm khóa học). Mỗi dòng: đường dẫn tới bằng chứng trong fork của nhóm
> (fork Ngày 2, 3, 4 hoặc 5) và một câu nhóm tự đánh giá. Không còn ô "…" trước khi chạy `python3 -m labkit --checkpoint-1`.

| Phần | Bằng chứng (đường dẫn) | Nhóm tự đánh giá (một câu) |
|---|---|---|
| Vai trò và RACI (Ngày 2) | capstone/van-hanh/charter-v0.md, mục Vai trò (chép từ ngay-02/lab-hoi-dong.md, nhánh ngay-02-nhom-7) | Năm quyết định đều có đúng một A là chức danh; Data Engineering chỉ là R/C/I. |
| Glossary và catalog (Ngày 3) | [Mục Glossary & catalog trong Charter](van-hanh/charter-v0.md#glossary--catalog) và các liên kết nguồn Ngày 3 trong mục này | Số liệu gốc ghi 0/11 bộ đủ cả owner, mô tả đã duyệt và đánh dấu dữ liệu cá nhân, nên cần xác nhận từng mục trước khi công bố độ phủ. |
| Quy tắc chất lượng, SLA, lineage cột (Ngày 4) | [Thẻ quy tắc](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/quy-tac-cde.md) · [Bảng SLA](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/sla.csv) · [Lineage và phân tích tác động](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/lineage-cot.md) · [Hợp đồng chất lượng](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/hop-dong-chat-luong.md) · [Nhật ký sự cố DQ-1](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/ngay-04/nhat-ky-su-co.md) | Nhóm đã có 15 quy tắc cho 10 CDE, SLA theo ba mức và lineage cột doanh thu, đồng thời còn cần xác minh nguyên nhân hệ thống thanh toán xuất đơn vị nghìn đồng trong DQ-1. |
| Phân loại trường (Ngày 5) | [Bảng phân loại](../ngay-05/phan-loai-truong.csv) | Đã phân loại 20 trường, trong đó trường token thẻ có giải thích về giả danh và còn cảnh báo cần rà. |
| Ma trận truy cập (Ngày 5) | [Ma trận](../ngay-05/ma-tran-truy-cap.csv) và [báo cáo Lab 5](../ngay-05/lab-5.md) | Đã rà 10 yêu cầu, với giới hạn theo ticket và hồ sơ cần được thực thi tại nguồn cấp dữ liệu. |
| Lịch lưu giữ (Ngày 5) | [Lịch lưu giữ](../ngay-05/lich-luu-giu.csv) và [báo cáo Lab 5](../ngay-05/lab-5.md) | Đã mô phỏng đủ 10 tập và xác định 1.989.000 dòng hết hạn đang giữ pháp lý, còn các thời hạn nội bộ cần xác nhận với Pháp chế. |

## Soát chéo owner

Cùng một CDE phải có cùng owner ở mọi nơi. Ghi owner nhóm dùng cho ba CDE ở từng file.

| CDE | RACI (Ngày 2) | Catalog (Ngày 3) | owners.md (Ngày 4) | phan-loai-truong.csv (Ngày 5) | Khớp? |
|---|---|---|---|---|---|
| gia_cuoc_vnd | Trưởng khối Vận hành (A dòng "Đổi hệ số cước theo tuyến") | Chưa xác minh owner cấp trường từ nguồn Ngày 3 | Trưởng khối Vận hành | Trưởng khối Vận hành | Khớp giữa Ngày 2, 4 và 5. Còn Ngày 3. |
| trang_thai | Trưởng khối Vận hành (owner dữ liệu chuyến đi trong phân vai hội đồng) | Chưa xác minh owner cấp trường từ nguồn Ngày 3 | Trưởng khối Vận hành | Không thuộc 20 trường phân loại; theo bảng chuyen_di là Trưởng khối Vận hành | Khớp Ngày 2 và 4. Ngày 5 chỉ có đối chiếu cấp bảng, còn Ngày 3. |
| tai_xe_id / hồ sơ tài xế | Trưởng khối Vận hành (owner dữ liệu chuyến đi trong phân vai hội đồng) | Chưa xác minh owner cấp trường từ nguồn Ngày 3 | Trưởng khối Vận hành (`chuyen_di.tai_xe_id`) | Trưởng khối Vận hành (mọi trường tai_xe.*) | Cùng chức danh trong các nguồn đã ghi. Cần đối chiếu đúng trường khóa ngoại và hồ sơ riêng ở Ngày 3. |

## Điểm yếu nhất nhóm tự thấy

Điểm yếu ưu tiên là thiếu bằng chứng owner từ catalog Ngày 3 cho cả ba CDE. Steward cần đối chiếu catalog theo đúng bảng và trường, ghi phạm vi owner đang khai báo, rồi xin xác nhận của owner nghiệp vụ trước khi đánh dấu nhất quán giữa bốn ngày.
