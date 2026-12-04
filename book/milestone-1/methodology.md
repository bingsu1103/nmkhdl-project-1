# Milestone 1 — Crawling

## 1.1. Giới thiệu

### 1.1.1. Bối cảnh và động lực

arXiv là kho lưu trữ các bài báo khoa học ở nhiều lĩnh vực. Dữ liệu bài báo không chỉ bao gồm thông tin mô tả mà còn có nội dung toàn văn và danh sách tài liệu tham khảo. Việc thu thập các thành phần này tạo cơ sở cho những bước phân tích cấu trúc và đối sánh tài liệu tham khảo ở các milestone tiếp theo.

### 1.1.2. Mục tiêu của dự án

Milestone 1 tập trung xây dựng quy trình thu thập dữ liệu có khả năng tái lập, bao gồm xác định danh sách bài báo, giải quyết phiên bản, tải source, trích xuất dữ liệu và thu thập tài liệu tham khảo. Dữ liệu đầu ra cần có manifest và trạng thái xử lý để phục vụ kiểm tra.

### 1.1.3. Phạm vi Milestone 1

Milestone này tập trung vào quá trình crawling và chuẩn bị dữ liệu đầu vào. Việc phân tích chi tiết cấu trúc nội dung, chuẩn hóa và đối sánh tài liệu tham khảo được thực hiện ở các milestone sau.

## 1.2. Phạm vi dữ liệu

### 1.2.1. Nguồn dữ liệu

Nguồn dữ liệu chính là arXiv. Quy trình sử dụng thông tin bài báo để xác định các ID cần xử lý, sau đó thu thập source và dữ liệu tham khảo tương ứng.

### 1.2.2. Phạm vi ID bài báo

Dữ liệu Member 5 bao gồm 5.000 paper IDs thuộc khoảng thời gian được phân công. Danh sách ID được quản lý bằng manifest để bảo đảm phạm vi xử lý nhất quán giữa các bước.

### 1.2.3. Phân công dữ liệu giữa các thành viên

Các thành viên xử lý những shard riêng biệt theo phạm vi ID được phân công. Kết quả của Member 5 được báo cáo riêng, không sử dụng thay cho số liệu tổng hợp của toàn nhóm.

## 1.3. Tổng quan hệ thống

### 1.3.1. Kiến trúc tổng thể

Quy trình được tổ chức thành các giai đoạn nối tiếp: discovery, version resolution, source crawling, source extraction, reference crawling và validation. Mỗi giai đoạn tạo ra dữ liệu hoặc trạng thái làm đầu vào cho giai đoạn tiếp theo.

### 1.3.2. Luồng xử lý dữ liệu

Đầu tiên, hệ thống xác định danh sách bài báo cần xử lý. Tiếp theo, hệ thống giải quyết phiên bản phù hợp, tải source và trích xuất nội dung. Cuối cùng, hệ thống thu thập tài liệu tham khảo và kiểm tra trạng thái, tính đầy đủ của kết quả.

### 1.3.3. Các thành phần chính

Các thành phần chính gồm manifest quản lý danh sách bài báo, dữ liệu trạng thái crawling, khu vực lưu source và kết quả trích xuất, cùng các báo cáo kiểm định. Việc tách riêng các thành phần giúp theo dõi lỗi và tái sử dụng kết quả giữa các giai đoạn.

## 1.4. Các giai đoạn của Milestone 1

### 1.4.1. Entry Discovery

Entry Discovery xác định danh sách bài báo thuộc phạm vi được giao. Kết quả discovery được lưu thành manifest để làm cơ sở cho các bước xử lý tiếp theo.

### 1.4.2. Version Resolution

Version Resolution xác định phiên bản source cần sử dụng cho từng bài báo. Bước này giúp thống nhất đầu vào và tránh xử lý nhiều phiên bản không cần thiết của cùng một bài báo.

### 1.4.3. Source Crawling

Source Crawling tải dữ liệu source từ arXiv theo danh sách và phiên bản đã xác định. Trạng thái tải được ghi nhận để có thể phân biệt các trường hợp thành công và không thành công.

### 1.4.4. Source Extraction

Source Extraction giải nén và chuẩn bị nội dung source để phục vụ parsing ở Milestone 2. Dữ liệu được tổ chức theo cấu trúc thư mục của dự án.

### 1.4.5. Reference Crawling

Reference Crawling thu thập thông tin tài liệu tham khảo của các bài báo. Kết quả được lưu lại để phục vụ quá trình chuẩn hóa và đối sánh ở các milestone tiếp theo.

### 1.4.6. Storage and Validation

Các artifact được lưu theo cấu trúc thống nhất, đi kèm manifest và trạng thái xử lý. Validation được sử dụng để kiểm tra phạm vi dữ liệu và phát hiện những trường hợp chưa hoàn tất.

## 1.5. Kết quả tổng quan

### 1.5.1. Tình trạng triển khai

Đối với shard Member 5, Entry Discovery hoàn thành 5.000/5.000 bài báo. Reference Crawling ghi nhận 4.994 trường hợp thành công, 6 trường hợp không được lập chỉ mục và không có trường hợp thất bại trong kết quả cuối cùng.

### 1.5.2. Phạm vi dữ liệu đã xử lý

Kết quả crawling của Member 5 ghi nhận 5.000 bài báo và 198.107 bản ghi tham khảo thô. Các số liệu này mô tả shard cá nhân, không phải tổng dữ liệu của toàn nhóm.

### 1.5.3. Các vấn đề còn tồn tại

Trong quá trình crawling từng xuất hiện phản hồi giới hạn tốc độ và lỗi gateway. Quy trình cần ghi nhận trạng thái, cho phép tiếp tục xử lý và kiểm tra lại kết quả cuối cùng. Sáu trường hợp không được lập chỉ mục được giữ riêng để tránh nhầm lẫn với lỗi tải dữ liệu.

## 1.6. Cấu trúc báo cáo

Báo cáo được chia thành ba milestone. Milestone 1 trình bày quá trình thu thập dữ liệu; Milestone 2 trình bày parsing và chuẩn hóa; Milestone 3 trình bày gán nhãn, huấn luyện, đánh giá và xuất prediction dataset.