# Đánh giá hiệu năng (Performance Evaluation)

## 1. Môi trường thực nghiệm

Các kết quả trong phần này thuộc shard Member 5, với dữ liệu đầu vào từ 5.000 publications. Các bảng đầu ra được tạo và lưu thành nhiều tệp để phục vụ kiểm tra và sử dụng ở các bước tiếp theo.

Hiện chưa có log benchmark đầy đủ để xác nhận cấu hình CPU, RAM và thời gian thực thi của lần chạy chính thức. Vì vậy, báo cáo không tự gán cấu hình phần cứng hoặc môi trường chạy khi chưa có bằng chứng.

## 2. Phương pháp đánh giá hiệu năng

Hiệu năng của quy trình parsing có thể được đánh giá qua các nhóm chỉ số:

- Tổng thời gian thực thi từ đầu đến cuối.
- Thời gian xử lý trung bình trên mỗi publication.
- Mức sử dụng RAM tối đa.
- Dung lượng lưu trữ dữ liệu đầu ra.

Các chỉ số này cần được đo trong cùng một môi trường và cùng một lần chạy để bảo đảm khả năng so sánh.

## 3. Tổng thời gian thực thi (End-to-end Running Time)

Chưa có log thời gian bắt đầu và kết thúc của toàn bộ pipeline M2 để xác định tổng thời gian thực thi. Do đó, không đưa ra con số runtime ước lượng.

## 4. Thời gian xử lý trung bình trên mỗi Publication

Chưa có tổng thời gian thực thi đã xác nhận và log phân bố thời gian theo publication. Vì vậy, chưa thể tính thời gian trung bình đáng tin cậy trên mỗi publication.

## 5. Mức sử dụng bộ nhớ RAM tối đa

Chưa có log đo RAM cực đại trong quá trình parsing. Không sử dụng dung lượng các tệp đầu ra để suy ra mức sử dụng RAM.

## 6. Dung lượng lưu trữ dữ liệu đầu ra

Dung lượng dữ liệu đầu ra của Member 5 được ghi nhận như sau:

| Bảng | Số lượng bản ghi | Số tệp | Dung lượng |
|---|---:|---:|---:|
| Papers | 5.000 | 1 | 0,71 MB |
| References | 92.563 | 19 | 15,54 MB |
| Elements | 2.170.295 | 435 | 205,03 MB |
| Hierarchy | 3.073.796 | 615 | 57,06 MB |
| BibTeX | 1.206.910 | 242 | 137,09 MB |
| **Tổng** | **6.548.474** | **1.312** | **415,43 MB** |

Tổng dung lượng là tổng của năm bảng được liệt kê. Đây là dung lượng dữ liệu đầu ra đã ghi nhận, không phải peak disk hoặc tổng dung lượng toàn bộ môi trường chạy.

## 7. Phân tích và đánh giá hiệu năng

Elements là bảng có dung lượng lớn nhất với 205,03 MB. Hierarchy có số lượng bản ghi lớn nhất với 3.073.796 bản ghi nhưng dung lượng 57,06 MB. BibTeX có 1.206.910 bản ghi với dung lượng 137,09 MB.

Kết quả cho thấy quy trình tạo ra nhiều dữ liệu có cấu trúc từ source ban đầu. Tuy nhiên, chưa đủ bằng chứng để kết luận về tốc độ xử lý hoặc mức tiêu thụ tài nguyên.

Để hoàn thiện đánh giá hiệu năng, cần chạy benchmark có ghi nhận runtime, RAM cực đại và dung lượng đĩa sử dụng trong cùng một môi trường thực nghiệm.