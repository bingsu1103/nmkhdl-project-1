# Cấu trúc dữ liệu đầu ra (Dataset Structure)

## 1. Tổng quan

Milestone 2 tổ chức kết quả parsing thành các bảng dữ liệu có cấu trúc. Đối với Member 5, các bảng đầu ra gồm papers, references, elements, hierarchy và bibtex.

| Bảng | Số lượng bản ghi | Số lượng tệp | Dung lượng |
|---|---:|---:|---:|
| Papers | 5.000 | 1 | 0,71 MB |
| References | 92.563 | 19 | 15,54 MB |
| Elements | 2.170.295 | 435 | 205,03 MB |
| Hierarchy | 3.073.796 | 615 | 57,06 MB |
| BibTeX | 1.206.910 | 242 | 137,09 MB |

Các bảng được chia thành nhiều tệp để tổ chức dữ liệu và thuận tiện cho việc xử lý theo từng phần.

## 2. Bảng Elements

Bảng Elements lưu các thành phần nội dung được trích xuất từ tài liệu. Tổng số bản ghi là 2.170.295, gồm:

- Sentence: 1.812.750.
- Formula: 191.335.
- Heading: 99.713.
- Figure: 51.989.
- Document: 7.013.

Các loại phần tử cho phép biểu diễn nhiều thành phần khác nhau của một bài báo thay vì chỉ lưu toàn bộ nội dung dưới dạng văn bản phẳng.

## 3. Bảng Hierarchy

Bảng Hierarchy có 3.073.796 bản ghi, biểu diễn thông tin cấu trúc phân cấp được trích xuất từ tài liệu.

Bảng này hỗ trợ lưu giữ quan hệ giữa các thành phần trong tài liệu và cung cấp thông tin cấu trúc cho các bước phân tích tiếp theo.

## 4. Bảng BibTeX

Bảng BibTeX có 1.206.910 bản ghi, được tổ chức thành 242 tệp. Dữ liệu BibTeX lưu thông tin trích dẫn được trích xuất từ source, phục vụ việc phân tích và liên kết tài liệu tham khảo.

Số lượng BibTeX entries không đồng nghĩa với số lượng references có arXiv ID trong bảng References; hai bảng có mục đích và phạm vi dữ liệu khác nhau.

## 5. Cơ chế định danh phần tử (Element ID)

Element ID được sử dụng để nhận diện các phần tử và hỗ trợ liên kết chúng với dữ liệu tài liệu tương ứng. Khi xử lý dữ liệu, cần giữ tính nhất quán của định danh giữa các tệp và các bảng liên quan.

Chi tiết thuật toán tạo ID cần được đối chiếu với implementation thực tế trước khi mô tả sâu hơn về cách kết hợp các trường hoặc bảo đảm tính duy nhất.

## 6. Khử trùng lặp nội dung giữa các phiên bản

Quá trình xử lý cần phân biệt phần tử lặp lại giữa các phiên bản với phần tử thuộc các vị trí khác nhau trong tài liệu. Việc khử trùng lặp phải giữ được khả năng truy nguyên về publication và phiên bản nguồn.

Hiện chưa có số liệu thống kê trước/sau deduplication được xác nhận trong báo cáo này. Vì vậy, không đưa ra tỷ lệ loại bỏ trùng lặp hoặc khẳng định toàn bộ nội dung trùng đã được loại bỏ.

## 7. Tổ chức và lưu trữ dữ liệu

Dữ liệu được lưu thành các bảng riêng và chia thành nhiều tệp. Cách tổ chức này giúp việc đọc, kiểm tra và sử dụng dữ liệu ở các giai đoạn sau thuận tiện hơn.

Các tệp dữ liệu lớn được quản lý bên ngoài code repository theo quy ước của dự án. Code repository chỉ lưu mã nguồn, tài liệu và các artifact cần thiết để tái lập quy trình, không đưa toàn bộ corpus và dữ liệu Parquet lớn vào repository.