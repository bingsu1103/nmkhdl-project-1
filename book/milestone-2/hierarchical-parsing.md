# Phân tích cấu trúc phân cấp (Hierarchical Parsing)

## 1. Tổng quan

Hierarchical Parsing tập trung biểu diễn cấu trúc tổ chức của tài liệu từ mã nguồn LaTeX. Kết quả được lưu trong bảng Hierarchy, gồm 3.073.796 bản ghi đối với shard Member 5.

Việc giữ cấu trúc phân cấp giúp dữ liệu không chỉ phản ánh nội dung riêng lẻ mà còn lưu thông tin về cách các thành phần được tổ chức trong tài liệu.

## 2. Nhận diện cấu trúc mã nguồn LaTeX

Mã nguồn LaTeX có thể chứa các lệnh cấu trúc tài liệu, nội dung văn bản, biểu thức toán học và tham chiếu đến các tệp bên ngoài. Quá trình phân tích cần nhận diện các thành phần này để tổ chức dữ liệu phù hợp.

Các phần tử nội dung được thể hiện trong bảng Elements, trong khi thông tin cấu trúc được lưu trong bảng Hierarchy.

## 3. Xác định đường dẫn biên dịch (Compilation Path)

Tài liệu LaTeX có thể sử dụng một tệp chính để kết nối nhiều thành phần source. Việc xác định đúng đường dẫn tài liệu chính là điều kiện quan trọng để phân tích nội dung theo đúng cấu trúc.

Không phải mọi source đều có cấu trúc giống nhau. Các trường hợp thiếu tệp chính hoặc có cấu trúc phức tạp cần được ghi nhận để tránh suy diễn nội dung không được phân tích.

## 4. Phân tích tài liệu LaTeX nhiều tệp (Multi-file Parsing)

Một tài liệu có thể được tổ chức thành nhiều tệp TeX và các tài nguyên liên quan. Việc phân tích cần xem xét mối liên hệ giữa các thành phần thay vì coi mỗi tệp là một tài liệu độc lập.

Cách tổ chức này hỗ trợ duy trì cấu trúc tổng thể của publication trong quá trình trích xuất.

## 5. Trích xuất cấu trúc phân cấp

Kết quả cấu trúc được lưu trong bảng Hierarchy. Đối với Member 5, bảng này có 3.073.796 bản ghi, được chia thành 615 tệp.

Bảng Hierarchy cung cấp dữ liệu phục vụ việc biểu diễn quan hệ giữa các thành phần tài liệu. Bảng Elements lưu các thành phần nội dung tương ứng, với 2.170.295 bản ghi.

## 6. Xử lý các phiên bản của tài liệu

Một publication trên arXiv có thể có nhiều phiên bản. Do đó, việc tổ chức dữ liệu cần giữ khả năng xác định publication và phiên bản nguồn để tránh nhầm lẫn giữa các lần cập nhật.

Việc so sánh hoặc hợp nhất nội dung giữa các phiên bản cần có quy tắc rõ ràng và phải bảo toàn khả năng truy nguyên. Báo cáo hiện không đưa ra số liệu định lượng về số phần tử trùng hoặc được hợp nhất giữa các phiên bản.

## 7. Các thách thức và hạn chế trong quá trình phân tích

Các tài liệu LaTeX có thể khác nhau về cấu trúc thư mục, cách tổ chức tệp và cách sử dụng lệnh định dạng. Tài liệu nhiều tệp cũng làm tăng độ phức tạp khi xác định cấu trúc tổng thể.

Ngoài ra, một số source có thể thiếu thành phần hoặc không đủ điều kiện để phân tích hoàn chỉnh. Vì vậy, số lượng bản ghi đầu ra không tự động chứng minh rằng tất cả publications đều có cấu trúc được trích xuất đầy đủ.