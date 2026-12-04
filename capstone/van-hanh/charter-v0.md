# Charter quản trị dữ liệu CaseCo · v0 · Nhóm …

> Charter này lớn dần qua 13 ngày. **Checkpoint 1 (Ngày 5)** chấm bốn mục: Vai trò (RACI Ngày 2), Glossary & catalog (Ngày 3), Lineage và chất lượng dữ liệu (Ngày 4), Phân loại, truy cập và vòng đời (Ngày 5). Chép ba mục đầu từ fork của các ngày trước. Các mục khác để nguyên dòng "Điền ở Ngày …".

## Phạm vi và mục tiêu

Điền ở Ngày 12.

## Vai trò

Điền ở Ngày 5: chép bảng RACI nhóm làm ở Ngày 2 vào đây (bắt buộc cho Checkpoint 1). Ngày 12 rà lại.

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
