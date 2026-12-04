# Thảo luận và kết luận (Discussion and Conclusion)

## 1. Tổng quan kết quả

Milestone 2 đã tạo ra năm bảng dữ liệu chính cho shard Member 5:

| Bảng | Số lượng bản ghi |
|---|---:|
| Papers | 5.000 |
| References | 92.563 |
| Elements | 2.170.295 |
| Hierarchy | 3.073.796 |
| BibTeX | 1.206.910 |

Các bảng được chia thành nhiều tệp, với tổng dung lượng ghi nhận là 415,43 MB.

## 2. Đánh giá hiệu quả phân tích và chuẩn hóa

Kết quả parsing cung cấp nhiều dạng dữ liệu khác nhau, từ nội dung văn bản và công thức đến cấu trúc phân cấp và thông tin trích dẫn.

Bảng Elements lưu các thành phần nội dung; bảng Hierarchy biểu diễn cấu trúc tài liệu; bảng References và BibTeX cung cấp dữ liệu phục vụ xử lý trích dẫn. Việc tách riêng các bảng giúp các giai đoạn sau có thể sử dụng dữ liệu theo từng mục đích.

Tuy nhiên, số lượng bản ghi đầu ra không đồng nghĩa với việc toàn bộ nội dung của mọi publication đã được phân tích hoàn chỉnh. Cần sử dụng validation report và trạng thái xử lý để đánh giá chính xác mức độ bao phủ.

## 3. Những hạn chế còn tồn tại

Một số hạn chế cần được lưu ý:

- Chưa có thống kê tổng hợp xác nhận tỷ lệ parsing thành công trên toàn bộ publications.
- Chưa có số liệu trước và sau deduplication để đánh giá định lượng hiệu quả khử trùng lặp.
- Chưa có log benchmark xác nhận runtime và RAM cực đại.
- Cấu trúc LaTeX không đồng nhất có thể ảnh hưởng đến khả năng trích xuất đầy đủ nội dung.
- Cần tiếp tục kiểm tra khả năng liên kết và truy nguyên giữa các bảng đầu ra.

Những hạn chế này cần được trình bày rõ ràng thay vì suy diễn kết quả từ số lượng bản ghi cuối cùng.

## 4. Khả năng đáp ứng yêu cầu Milestone 3

Các bảng đầu ra cung cấp dữ liệu phục vụ Milestone 3:

- References là nguồn dữ liệu cho quá trình đối sánh tài liệu tham khảo.
- BibTeX cung cấp thông tin trích dẫn để hỗ trợ nhận diện tài liệu.
- Papers cung cấp thông tin định danh publication.
- Elements và Hierarchy cung cấp nội dung và cấu trúc tài liệu phục vụ phân tích bổ sung.

Việc sử dụng dữ liệu ở Milestone 3 cần tiếp tục kiểm tra tính nhất quán của định danh, liên kết và phạm vi dữ liệu giữa các bảng.

## 5. Kết luận

Milestone 2 đã hoàn thành việc tạo và tổ chức năm bảng dữ liệu chính cho shard Member 5, bao gồm 5.000 papers, 92.563 references, 2.170.295 elements, 3.073.796 hierarchy records và 1.206.910 BibTeX entries.

Các kết quả này tạo nền tảng dữ liệu cho Milestone 3. Tuy nhiên, những đánh giá về tỷ lệ parsing thành công, hiệu quả deduplication và hiệu năng thời gian vẫn cần thêm log và báo cáo kiểm chứng trước khi đưa ra kết luận định lượng.