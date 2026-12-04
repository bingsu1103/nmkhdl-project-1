# Chuẩn hóa dữ liệu (Standardization)

## 1. Tổng quan

Sau khi phân tích source, dữ liệu cần được tổ chức và chuẩn hóa để có thể sử dụng thống nhất trong các bước tiếp theo. Milestone 2 tạo ra các bảng riêng cho nội dung, cấu trúc tài liệu, references và BibTeX.

## 2. Làm sạch nội dung

Nội dung trích xuất được phân loại theo loại phần tử, bao gồm sentence, formula, heading, figure và document. Việc phân loại giúp tách nội dung văn bản khỏi các thành phần cấu trúc khác của tài liệu.

Các trường dữ liệu cần được lưu theo cấu trúc thống nhất để thuận tiện cho việc đọc, kiểm tra và liên kết giữa các bảng.

## 3. Chuẩn hóa biểu thức toán học

Biểu thức toán học được phân loại thành nhóm formula trong bảng Elements. Việc tách riêng công thức giúp bảo toàn sự khác biệt giữa nội dung toán học và văn bản thông thường.

Không giả định rằng mọi biểu thức đều được chuyển thành cùng một dạng biểu diễn nếu chưa có bằng chứng từ implementation và dữ liệu đầu ra.

## 4. Loại bỏ nội dung trùng lặp (Element Deduplication)

Khử trùng lặp nhằm hạn chế các bản ghi nội dung lặp lại không cần thiết. Quá trình này cần bảo toàn khả năng truy nguyên phần tử về tài liệu và vị trí nguồn.

Việc đánh giá hiệu quả deduplication cần dựa trên số lượng bản ghi trước và sau xử lý. Hiện chưa có số liệu đối chiếu được xác nhận trong báo cáo này.

## 5. Trích xuất tài liệu tham khảo

References được tổ chức thành bảng riêng với 92.563 bản ghi. Dữ liệu này phục vụ việc liên kết bài báo nguồn với các tài liệu được trích dẫn và là đầu vào cho Milestone 3.

Cần phân biệt bảng References với dữ liệu BibTeX: References biểu diễn các bản ghi tài liệu tham khảo theo schema của dự án, trong khi BibTeX lưu các entry trích dẫn trích xuất từ source.

## 6. Chuẩn hóa và khử trùng lặp BibTeX

Dữ liệu BibTeX được lưu thành bảng riêng với 1.206.910 bản ghi. Việc tổ chức riêng giúp thuận tiện cho quá trình kiểm tra thông tin trích dẫn và sử dụng trong các bước đối sánh.

Chưa có số liệu xác nhận về số entry BibTeX bị loại do trùng lặp hoặc tỷ lệ deduplication. Vì vậy, không đưa ra kết luận định lượng về hiệu quả khử trùng lặp.

## 7. Các thách thức trong quá trình chuẩn hóa

Các thách thức chính bao gồm sự khác nhau về cách biểu diễn nội dung trong source LaTeX, sự đa dạng của biểu thức toán học, cấu trúc tài liệu nhiều tệp và sự không đồng nhất của thông tin trích dẫn.

Ngoài ra, việc chuẩn hóa phải duy trì liên kết giữa nội dung và tài liệu nguồn. Nếu chỉ làm sạch nội dung mà mất thông tin định danh hoặc cấu trúc, dữ liệu sẽ khó sử dụng cho các bước phân tích tiếp theo.