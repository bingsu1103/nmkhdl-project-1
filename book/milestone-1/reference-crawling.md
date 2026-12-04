# Reference Crawling

## 5.1. Tổng quan

Reference Crawling thu thập metadata của các tài liệu được trích dẫn trong các bài báo thuộc shard Member 5. Kết quả được sử dụng làm dữ liệu đầu vào cho quá trình phân tích và đối sánh tài liệu tham khảo ở các milestone tiếp theo.

## 5.2. Nguồn dữ liệu Semantic Scholar

Semantic Scholar được sử dụng để truy vấn metadata của các tài liệu tham khảo đủ điều kiện. Kết quả truy vấn được ghi nhận theo trạng thái để phân biệt trường hợp tìm thấy, không tìm thấy và lỗi xử lý.

## 5.3. Quy trình thu thập references

### 5.3.1. Trích xuất references từ bài báo

References được thu thập từ dữ liệu của các bài báo đã xử lý. Các bản ghi thô được giữ lại để phục vụ kiểm tra và đối chiếu với metadata thu được từ nguồn bên ngoài.

### 5.3.2. Xác định references đủ điều kiện

Các references có arXiv ID được xác định là nhóm đủ điều kiện đưa vào bảng references theo schema M1. Những references không có arXiv ID vẫn được giữ trong dữ liệu làm việc, không bị xem là dữ liệu không tồn tại.

### 5.3.3. Truy vấn metadata

Hệ thống sử dụng Semantic Scholar để truy vấn thông tin metadata cho các bài báo thuộc phạm vi xử lý. Kết quả được ghi nhận theo từng paper để có thể kiểm tra tính đầy đủ.

### 5.3.4. Xử lý lỗi API và rate limiting

Các trạng thái trả về được lưu riêng. Những trường hợp không tìm thấy được phân biệt với lỗi truy vấn; không tự tạo metadata hoặc điền giá trị thiếu khi không có nguồn xác thực.

## 5.4. Lưu trữ dữ liệu

### 5.4.1. Raw response

Dữ liệu phản hồi thô được giữ lại để phục vụ truy nguyên và kiểm tra kết quả truy vấn.

### 5.4.2. Metadata chuẩn hóa

Metadata được tổ chức theo schema của dự án. Các trường không có dữ liệu nguồn được giữ thiếu thay vì tự suy diễn.

### 5.4.3. Liên kết bài báo và references

Các references được liên kết với bài báo nguồn để duy trì quan hệ trích dẫn và hỗ trợ các bước đối sánh tiếp theo.

## 5.5. Đánh giá chất lượng dữ liệu

Trong tập references đủ điều kiện, không có bản ghi thiếu title hoặc authors; 234 bản ghi thiếu submission date. Không có arXiv ID không hợp lệ và không có duplicate reference bị loại trong bước dedup.

Các references không có arXiv ID không thuộc bảng references theo schema M1 nhưng vẫn được giữ trong dữ liệu làm việc.

## 5.6. Thống kê kết quả

| Chỉ số | Kết quả Member 5 |
|---|---:|
| Raw references | 198.107 |
| References without arXiv ID | 105.544 |
| Eligible references | 92.563 |
| Semantic Scholar `ok` | 4.994 |
| Semantic Scholar `not_found` | 6 |
| Semantic Scholar `failed` | 0 |
| Eligible references missing submission date | 234 |

Semantic Scholar trả về trạng thái `ok` cho 4.994/5.000 bài báo, tương ứng 99,88%.

## 5.7. Hạn chế và vấn đề về độ bao phủ

Không phải tất cả references đều có arXiv ID. Vì vậy, bảng references theo schema M1 chỉ chứa nhóm đủ điều kiện và không đại diện cho toàn bộ references thô. Ngoài ra, 234 references thiếu submission date; các giá trị này được giữ thiếu để tránh tạo dữ liệu không có căn cứ.