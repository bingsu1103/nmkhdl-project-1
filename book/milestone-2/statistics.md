# Thống kê và phân tích dữ liệu (Statistics and Analysis)

## 1. Tổng quan

Phần này tổng hợp quy mô dữ liệu sau khi hoàn thành parsing và chuẩn hóa ở Milestone 2. Các số liệu dưới đây thuộc shard Member 5, gồm 5.000 publications.

## 2. Mức độ bao phủ Publication và Version

Bảng papers có 5.000 bản ghi, tương ứng với 5.000 publications trong phạm vi shard Member 5. Dữ liệu được tổ chức theo paper ID để liên kết với các bảng references, elements, hierarchy và bibtex.

Việc thống kê theo publication cần phân biệt số lượng bài báo với số lượng version hoặc tác vụ xử lý. Một publication có thể có nhiều phiên bản source; vì vậy không sử dụng số lượng version tasks của Milestone 1 thay cho số lượng publications trong bảng papers.

## 3. Tỷ lệ phân tích thành công (Parsing Success Rate)

Kết quả đầu ra của Member 5 ghi nhận dữ liệu trong cả năm bảng chính:

| Bảng | Số lượng bản ghi |
|---|---:|
| Papers | 5.000 |
| References | 92.563 |
| Elements | 2.170.295 |
| Hierarchy | 3.073.796 |
| BibTeX | 1.206.910 |

Các bảng đầu ra đã được tạo và có dữ liệu. Tuy nhiên, chưa có thống kê tổng hợp đủ căn cứ về số publication parsing thành công, parsing thất bại và tỷ lệ thành công theo một định nghĩa thống nhất. Vì vậy, không đưa ra một tỷ lệ phần trăm parsing success chung khi chưa có mẫu số và trạng thái tương ứng.

## 4. Thống kê các phiên bản không có mã nguồn TeX

Milestone 1 ghi nhận 543 version tasks có trạng thái `no_tex_bib`. Đây là trạng thái của quá trình source retrieval, không đồng nghĩa với 543 publications bị parsing thất bại ở Milestone 2.

Các trường hợp này cần được phân biệt với lỗi HTTP, archive không hợp lệ và lỗi parsing. Không suy diễn số lượng publication bị ảnh hưởng nếu chưa đối chiếu manifest version với dữ liệu papers.

## 5. Thống kê số lượng phần tử (Elements)

Bảng Elements có tổng cộng 2.170.295 bản ghi, được phân loại như sau:

| Loại phần tử | Số lượng |
|---|---:|
| Sentence | 1.812.750 |
| Formula | 191.335 |
| Heading | 99.713 |
| Figure | 51.989 |
| Document | 7.013 |
| **Tổng** | **2.170.295** |

Sentence chiếm phần lớn số lượng elements. Các nhóm formula, heading, figure và document cung cấp thông tin bổ sung về nội dung và cấu trúc của tài liệu.

## 6. Thống kê tài liệu tham khảo (References)

Bảng References có 92.563 bản ghi. Đây là số lượng bản ghi references được xuất trong dữ liệu M2, không phải tổng số references thô đã thu thập ở M1.

Dữ liệu references được sử dụng để liên kết bài báo nguồn với các tài liệu được trích dẫn, phục vụ quá trình đối sánh ở Milestone 3.

## 7. Phân tích kết quả khử trùng lặp (Deduplication)

Dữ liệu được tổ chức thành các bảng đầu ra riêng biệt để hỗ trợ kiểm tra và xử lý trùng lặp. Tuy nhiên, hiện chưa có báo cáo thống kê xác nhận số bản ghi trùng trước và sau deduplication cho từng bảng.

Do đó, không đưa ra số lượng bản ghi bị loại hoặc tỷ lệ deduplication khi chưa có validation report tương ứng. Số lượng bản ghi trong bảng đầu ra được trình bày như quy mô dữ liệu cuối cùng đã ghi nhận.