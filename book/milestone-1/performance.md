# Performance Evaluation

## 7.1. Mục tiêu đánh giá

Phần này tổng hợp quy mô xử lý và trạng thái hoàn thành của các giai đoạn crawling trong shard Member 5. Các chỉ số thời gian chạy và mức sử dụng tài nguyên chỉ được báo cáo khi có log đo lường xác thực.

## 7.2. Môi trường thực nghiệm

### 7.2.1. Google Colab

Google Colab CPU-only được xác định là môi trường benchmark chính thức. Tuy nhiên, hiện chưa có log benchmark hoàn chỉnh để xác nhận kết quả runtime và mức sử dụng tài nguyên.

### 7.2.2. Cấu hình CPU và RAM

Chưa có số liệu kiểm chứng về cấu hình CPU, RAM trung bình hoặc RAM cực đại trong lần chạy benchmark chính thức. Vì vậy, không đưa ra các giá trị ước lượng.

### 7.2.3. Phiên bản thư viện

Phiên bản thư viện cần được truy nguyên từ môi trường chạy và các tệp cấu hình tương ứng. Không suy đoán phiên bản nếu chưa có bằng chứng.

### 7.2.4. Cấu hình thực nghiệm

Các thống kê trong phần này sử dụng dữ liệu tổng hợp của shard Member 5 với 5.000 paper IDs và 7.806 version tasks.

## 7.3. Phương pháp đo lường

### 7.3.1. Thời gian xử lý

Runtime cần được đo riêng cho từng giai đoạn và lưu trong log. Hiện chưa có số liệu xác thực để báo cáo.

### 7.3.2. Mức sử dụng RAM

RAM trung bình và cực đại cần được đo trong quá trình chạy. Hiện chưa có log kiểm chứng.

### 7.3.3. Dung lượng lưu trữ

Dung lượng archive và dữ liệu TeX/Bib được sử dụng để mô tả quy mô dữ liệu, không thay thế cho peak disk hoặc final output size.

### 7.3.4. Tỷ lệ thành công và thất bại

Tỷ lệ được tính từ số lượng tác vụ và trạng thái thực tế. Các trạng thái không thành công vẫn được giữ trong thống kê.

## 7.4. Kết quả thực nghiệm

### 7.4.1. Discovery và Version Resolution

Entry Discovery hoàn thành 5.000/5.000 paper IDs. Quy trình ghi nhận 7.806 version tasks.

### 7.4.2. Source Crawling

| Trạng thái | Số version tasks |
|---|---:|
| `success` | 7.217 |
| `no_tex_bib` | 543 |
| `http_error` | 41 |
| `invalid_archive` | 5 |
| **Tổng** | **7.806** |

Tất cả version tasks đều có terminal status. Tuy nhiên, chỉ 7.217 tác vụ có trạng thái `success`.

### 7.4.3. Source Extraction

Tổng dung lượng archive là 30.901.471.478 bytes. Dung lượng TeX/Bib sau lọc được ghi nhận là 1.645.848.429 bytes.

Đây là số liệu dung lượng tổng hợp, không phải chỉ số peak disk hoặc dung lượng đầu ra cuối cùng.

### 7.4.4. Reference Crawling

Semantic Scholar ghi nhận 4.994 trạng thái `ok`, 6 trạng thái `not_found` và 0 trạng thái `failed`. Tổng số references thô là 198.107, trong đó 92.563 references đủ điều kiện theo schema M1.

## 7.5. Phân tích kết quả

Discovery hoàn thành toàn bộ phạm vi 5.000 paper IDs. Source crawling ghi nhận đầy đủ trạng thái cho 7.806 version tasks, nhưng có 46 trường hợp `http_error` hoặc `invalid_archive`. Ngoài ra, 543 tác vụ có trạng thái `no_tex_bib`, cần được phân biệt với lỗi tải source.

Reference Crawling có tỷ lệ trạng thái `ok` đạt 99,88% trên 5.000 bài báo. Tuy nhiên, số references đủ điều kiện thấp hơn tổng số references thô do có các references không chứa arXiv ID.

## 7.6. Nhận xét và đánh giá

Các kết quả hiện có cho phép đánh giá quy mô dữ liệu và mức độ hoàn thành của từng giai đoạn. Tuy nhiên, chưa đủ bằng chứng để kết luận về hiệu năng thời gian hoặc mức sử dụng tài nguyên.

Cần thực hiện benchmark chính thức trên Google Colab CPU-only và lưu runtime, RAM trung bình/cực đại, peak disk và final output size trước khi đưa ra kết luận hiệu năng.