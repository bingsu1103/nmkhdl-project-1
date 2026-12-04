# Milestone 2: Phân tích cấu trúc và chuẩn hóa dữ liệu

## 1. Giới thiệu

Milestone 2 tập trung phân tích mã nguồn bài báo thu thập được từ Milestone 1, trích xuất các thành phần nội dung và tổ chức chúng thành những bảng dữ liệu có cấu trúc. Kết quả được sử dụng làm đầu vào cho quá trình gán nhãn và đối sánh tài liệu tham khảo ở Milestone 3.

## 2. Mục tiêu

- Phân tích nội dung source TeX của các bài báo.
- Trích xuất các thành phần như câu, công thức, tiêu đề, hình và thông tin tài liệu.
- Xây dựng cấu trúc phân cấp của tài liệu.
- Trích xuất và tổ chức dữ liệu references và BibTeX.
- Chuẩn hóa và lưu trữ dữ liệu theo cấu trúc thống nhất để phục vụ các bước tiếp theo.

## 3. Phạm vi xử lý dữ liệu

Phần thống kê trong báo cáo này phản ánh kết quả shard Member 5 với 5.000 publications. Các bảng đầu ra gồm papers, references, elements, hierarchy và bibtex.

## 4. Quy trình xử lý tổng quát

Quy trình gồm các bước chính:

1. Tiếp nhận source đã được thu thập từ Milestone 1.
2. Phân tích cấu trúc tài liệu và nội dung TeX.
3. Trích xuất các thành phần nội dung và thông tin tham khảo.
4. Tổ chức dữ liệu thành các bảng có cấu trúc.
5. Kiểm tra số lượng bản ghi và tính hợp lệ của dữ liệu đầu ra.

## 5. Cấu trúc báo cáo

- **Thống kê và phân tích dữ liệu:** tổng hợp quy mô và phân bố các bảng đầu ra.
- **Cấu trúc dữ liệu đầu ra:** mô tả các bảng Elements, Hierarchy và BibTeX.
- **Phân tích cấu trúc phân cấp:** trình bày quá trình xử lý cấu trúc tài liệu.
- **Chuẩn hóa dữ liệu:** mô tả các bước tổ chức và chuẩn hóa nội dung.
- **Đánh giá hiệu năng:** tổng hợp quy mô lưu trữ và các chỉ số hiệu năng hiện có.
- **Thảo luận và kết luận:** đánh giá kết quả, hạn chế và khả năng sử dụng cho Milestone 3.