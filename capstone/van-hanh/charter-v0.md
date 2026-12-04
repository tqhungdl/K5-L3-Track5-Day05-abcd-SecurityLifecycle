# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Nguồn: `ngay-02/lab-hoi-dong.md` trên nhánh `ngay-02-nhom-7` của repo Ngày 2. R người làm · A người ký, đúng một mỗi dòng · C hỏi ý kiến trước · I báo sau.

| Quyết định | TGĐ | CT HĐ | TK VH | TK TC | MKT | Steward | DPO | DE |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Đổi hệ số cước theo tuyến |  | I | A | C |  | R |  | C |
| Đổi đơn vị tiền hoặc cách tổng hợp doanh thu theo kênh |  | I |  | A | C | R |  | C |
| Dùng số điện thoại hành khách cho SMS khuyến mãi |  | I | A |  | C | R | C | R |
| Chia sẻ dữ liệu chuyến đi cho đối tác bên ngoài | I | A | C |  | C | R | C | I |
| Mua công cụ catalog 2 tỷ đồng mỗi năm | A | R | C | C |  |  |  | C |

TGĐ Tổng giám đốc · CT HĐ Chủ tịch hội đồng dữ liệu · TK VH Trưởng khối Vận hành · TK TC Trưởng khối Tài chính · MKT Trưởng Marketing · Steward steward của mảng · DPO nhân sự bảo vệ dữ liệu cá nhân · DE Trưởng Data Engineering (custodian, không làm A).

- Owner dữ liệu chuyến đi, hành khách và tài xế: Trưởng khối Vận hành. Owner dữ liệu thanh toán và doanh thu: Trưởng khối Tài chính. Owner trường đồng ý tiếp thị: Trưởng Marketing. Các owner này dùng thống nhất ở `ngay-05/phan-loai-truong.csv`.
- Ngày 12 rà lại bảng này.

## Glossary & catalog

Mục này tổng hợp glossary, catalog và Charter của fork Ngày 3. Chức danh điều phối, mục tiêu và luồng duyệt dưới đây là đề xuất từ Ngày 3, chờ nhóm xác nhận và đối chiếu RACI Ngày 2.

- **Owner chương trình catalog.** Ngày 3 đề xuất Chủ tịch Hội đồng Dữ liệu phụ trách chương trình. Steward quản lý nội dung hằng ngày, Data Engineering vận hành công cụ. Trong catalog, mỗi bộ dữ liệu có chức danh owner nghiệp vụ riêng.
- **Độ phủ ban đầu.** Kết quả labkit Ngày 3 ngày 02/12/2026 ghi 0/11 bộ có owner, 0/11 có mô tả đã duyệt và 3/11 có đánh dấu dữ liệu cá nhân. Số bộ đủ cả ba tiêu chí là 0/11 (0%).
- **Mục tiêu 90 ngày.** Bản Ngày 3 đề xuất đạt 11/11 bộ đủ cả ba tiêu chí trước ngày 02/03/2027. Chỉ số chất lượng đi kèm là 0 mô tả sai đơn vị, kỳ báo cáo hoặc nguồn trong lượt rà soát 11 bộ.
- **Duyệt mô tả catalog.** Đánh dấu mô tả nháp là chưa duyệt và chỉ tính vào độ phủ sau khi được xác nhận. Steward đối chiếu schema, SQL và ngoại lệ. Owner xác nhận và lưu bằng chứng duyệt.
- **Luồng duyệt thuật ngữ.** Steward đề xuất và lấy ý kiến owner cùng người dùng dữ liệu. Theo đề xuất Ngày 3, thuật ngữ dùng trong một khối do trưởng khối duyệt, thuật ngữ dùng qua nhiều khối do Chủ tịch Hội đồng Dữ liệu duyệt. Trạng thái đi từ nháp, chờ duyệt, đã duyệt đến ngừng dùng. Mỗi định nghĩa ghi rõ sự kiện, khoảng thời gian và nguồn. Ví dụ, định nghĩa nháp “Chuyến hoàn thành” lấy chuyến có trạng thái `hoan_thanh` từ `chuyen_di` và xếp tuần theo `ket_thuc_luc` theo giờ Việt Nam.
- **Nhịp rà soát.** Rà hằng tuần trong lab, sau đó mỗi tháng. Rà thêm khi schema, đơn vị, logic SQL hoặc owner thay đổi.
- **Kiểm soát cách đo.** Giữ cả 11 bộ trong mẫu số. Chỉ tính mô tả đã đối chiếu nguồn và có bằng chứng duyệt. Theo dõi riêng số bản nháp và số mô tả sai để tránh tăng độ phủ bằng cách điền cho đủ ô.

Nguồn Ngày 3: [glossary](https://github.com/kite1143/K5-L3-Track5-DAY03-ABCXYZ-MetadataCatalog/blob/main/capstone/thuat-ngu.md), [catalog](https://github.com/kite1143/K5-L3-Track5-DAY03-ABCXYZ-MetadataCatalog/blob/main/capstone/catalog/README.md) và [Charter](https://github.com/kite1143/K5-L3-Track5-DAY03-ABCXYZ-MetadataCatalog/blob/main/capstone/van-hanh/charter-v0.md).

## Lineage và chất lượng dữ liệu

- **Owner chương trình chất lượng dữ liệu.** Charter Ngày 4 đề xuất Trưởng khối Vận hành điều phối chương trình. Trưởng khối Vận hành chịu trách nhiệm các CDE của nguồn chuyến đi, còn Trưởng khối Tài chính chịu trách nhiệm các CDE của nguồn thanh toán. [Bảng owner theo CDE](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/skills/caseco-dq-rule/references/owners.md)
- **CDE trọng yếu và số quy tắc.** Có 15 quy tắc cho 10 CDE. Nguồn chuyến đi có `gia_cuoc_vnd` (2), `trang_thai` (2), `tai_xe_id` (2), `kenh` (1), `ghi_nhan_luc` (1), `chuyen_id` (1) và `ket_thuc_luc` (2). Nguồn thanh toán có `don_vi` (1), `so_tien` (2) và `thoi_diem` (1). [Thẻ quy tắc](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/quy-tac-cde.md) · [SQL kiểm tra](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/dq_rules.sql)
- **SLA khoanh vùng sự cố.** Tính từ lúc phát hiện, mức 1 có SLA 2 giờ, mức 2 là 8 giờ và mức 3 là 24 giờ. Steward đối chiếu bằng chứng và báo cho owner cùng các đầu mối theo bảng SLA. [Bảng SLA](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/sla.csv)
- **Hành động khi quy tắc trượt.** DQ-R08 và DQ-R15 chặn công bố lô doanh thu vì sai đơn vị hoặc số tiền làm sai phép tổng. DQ-R01, DQ-R09 và DQ-R10 cảnh báo để rà độ phủ cước, chênh lệch đối soát và độ trễ. Các quy tắc còn lại cách ly dòng hoặc nhóm khóa lỗi khỏi đầu ra bị ảnh hưởng. Trưởng khối Tài chính duyệt việc chặn hoặc phát hành lại báo cáo doanh thu. [Bảng SLA](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/sla.csv)
- **Lineage cột và rủi ro khi đổi nguồn.** `thanh_toan.so_tien` đi qua `stg_thanh_toan.so_tien` rồi được cộng vào `doanh_thu_theo_kenh.doanh_thu_vnd`. Nếu nguồn chuyển từ đồng sang nghìn đồng mà vẫn dùng số nguyên, phép tổng sẽ cộng nguyên trị số. Nhật ký DQ-1 ghi nhận khoản minh họa 160.000 VND chỉ đóng góp 160 VND, chênh 159.840 VND. Cần báo Trưởng khối Tài chính, steward dữ liệu doanh thu, Trưởng Data Engineering và Giám đốc Kinh doanh. [Lineage và phân tích tác động](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/lineage-cot.md) · [Nhật ký sự cố DQ-1](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/ngay-04/nhat-ky-su-co.md)
- **Hợp đồng với bên cung cấp.** Bên cung cấp báo trước 14 ngày khi đổi kiểu hoặc đơn vị, kèm ngày áp dụng và dữ liệu mẫu để đối soát. Mốc này lấy từ hợp đồng chuyến đi và được đề xuất áp dụng cho nguồn thanh toán. Owner nguồn duyệt thay đổi trước khi triển khai. [Hợp đồng chất lượng](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/hop-dong-chat-luong.md)
- **Chi phí lỗi theo quy tắc 1-10-100.** Với một lô lẫn đơn vị tiền, ước tính minh họa là 0,5 giờ công để kiểm ở nguồn, 5 giờ công để đối soát và chạy lại lô đã nạp, hoặc 50 giờ công để lập lại báo cáo và rà các quyết định đã dùng số liệu sai.
- **Duyệt bản nháp từ trợ lý AI.** Với `caseco-dq-rule`, steward đối chiếu nguồn, chạy SQL trên dữ liệu kiểm và trình owner duyệt ngưỡng, mức độ và hành động. Với `caseco-dq-incident`, steward kiểm từng nhận định theo dữ kiện, ghi phần còn thiếu bằng chứng và trình owner xác nhận cách xử lý. [Thẻ quy tắc](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/capstone/chat-luong/quy-tac-cde.md) · [Nhật ký sự cố DQ-1](https://github.com/anhphongtrng/K5-L3-Track5-DAY04-2A202603629-TranNguyenAnhPhong-DataQuality/blob/f06f9b59989725495d4900e2e5807042d26c2142/ngay-04/nhat-ky-su-co.md)
- **Nhịp rà quy tắc và ngưỡng.** Charter Ngày 4 đề xuất steward rà hàng tháng và sau khi nguồn thay đổi hoặc có sự cố mức 1. Steward xem độ phủ, báo động giả và tác động hạ nguồn. Owner duyệt ngưỡng rồi cập nhật đồng bộ thẻ quy tắc, SQL, SLA và hợp đồng.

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
