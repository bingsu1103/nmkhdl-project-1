# Entry Discovery and Version Resolution

## 3.1. Tổng quan

Entry Discovery và Version Resolution là hai bước đầu tiên trong quy trình thu thập dữ liệu. Entry Discovery xác định các bài báo thuộc phạm vi xử lý; Version Resolution xác định phiên bản source tương ứng để sử dụng trong các bước crawling tiếp theo.

Hai bước này giúp bảo đảm danh sách đầu vào nhất quán và có thể truy nguyên.

## 3.2. Entry Discovery

### 3.2.1. Mục tiêu và phạm vi

Mục tiêu của Entry Discovery là thu thập danh sách paper IDs thuộc phạm vi được phân công từ arXiv. Đối với Member 5, kết quả discovery gồm 5.000 paper IDs.

### 3.2.2. Quy trình truy vấn arXiv

Quy trình sử dụng truy vấn arXiv để tìm các bài báo phù hợp với phạm vi ID đã xác định. Kết quả truy vấn được thu thập và lưu thành dữ liệu đầu vào cho các bước tiếp theo.

### 3.2.3. Xử lý danh sách ID

Danh sách ID được kiểm tra và quản lý thông qua manifest. Việc sử dụng manifest giúp theo dõi phạm vi xử lý, hạn chế bỏ sót hoặc xử lý trùng lặp và hỗ trợ tái lập quy trình.

### 3.2.4. Cấu trúc dữ liệu metadata

Metadata được sử dụng để nhận diện và quản lý các bài báo trong quá trình crawling. Các thông tin được lưu theo cấu trúc của dự án để liên kết paper ID với những bước xử lý tiếp theo.

## 3.3. Version Resolution

### 3.3.1. Khái niệm phiên bản bài báo

Một bài báo trên arXiv có thể được cập nhật qua nhiều phiên bản. Vì vậy, paper ID và version ID cần được phân biệt để xác định chính xác source được sử dụng trong quá trình thu thập.

### 3.3.2. Quy trình xác định phiên bản

Sau khi có danh sách paper IDs, hệ thống thực hiện xác định phiên bản tương ứng và ghi nhận thông tin vào danh sách tác vụ. Kết quả này được sử dụng làm đầu vào cho Source Crawling.

### 3.3.3. Xử lý bài báo thiếu phiên bản

Những trường hợp không xác định được phiên bản cần được ghi nhận trong trạng thái xử lý riêng. Không tự suy đoán phiên bản thay thế khi không có bằng chứng từ nguồn dữ liệu.

### 3.3.4. Xử lý lỗi và retry

Các lỗi phát sinh trong quá trình truy vấn được ghi nhận để hỗ trợ kiểm tra và thử lại. Đối với những lỗi tạm thời như giới hạn tốc độ hoặc lỗi gateway, quy trình cần kiểm soát retry thay vì xem ngay là lỗi dữ liệu vĩnh viễn.

## 3.4. Đầu ra và cấu trúc lưu trữ

Đầu ra của giai đoạn này gồm danh sách bài báo đã discovery và manifest các tác vụ có thông tin phiên bản. Những dữ liệu này được sử dụng làm đầu vào cho Source Crawling và các bước xử lý tiếp theo.

## 3.5. Kiểm tra tính đầy đủ

Kết quả discovery được đối chiếu với phạm vi ID đã phân công. Với shard Member 5, số lượng discovery đạt 5.000/5.000 paper IDs.

Việc kiểm tra giúp bảo đảm danh sách đầu vào đầy đủ trước khi chuyển sang giai đoạn tải source.

## 3.6. Kết quả và thống kê

| Chỉ số | Kết quả Member 5 |
|---|---:|
| Số paper IDs theo phạm vi | 5.000 |
| Số paper IDs discovery thành công | 5.000 |
| Tỷ lệ hoàn thành discovery | 100% |

Các số liệu trên chỉ mô tả shard Member 5, không đại diện cho toàn bộ dữ liệu của Group 18.

## 3.7. Hạn chế

Kết quả discovery phụ thuộc vào khả năng truy vấn và dữ liệu metadata do arXiv cung cấp. Những trường hợp thiếu metadata hoặc không xác định được phiên bản cần được giữ lại trong trạng thái xử lý để tránh làm sai lệch phạm vi dữ liệu. Ngoài ra, lỗi mạng và giới hạn tốc độ có thể ảnh hưởng đến thời gian hoàn thành crawling.