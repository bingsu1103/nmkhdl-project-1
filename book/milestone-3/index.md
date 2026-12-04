# Milestone 3: Matching và dự đoán tài liệu tham khảo

## 1. Mục tiêu

Milestone 3 xây dựng quy trình đối sánh các mục BibTeX với references trong các bài báo arXiv. Quy trình bao gồm gán nhãn, chia tập dữ liệu, huấn luyện mô hình matching, đánh giá và xuất kết quả dự đoán.

## 2. Phạm vi dữ liệu

Member 5 được phân công 5.000 bài báo ở M1. Tuy nhiên, số liệu prediction export trong lần chạy M3 final có phạm vi riêng:

| Chỉ tiêu | Kết quả |
|---|---:|
| Publications trong prediction export | 605 |
| Prediction rows | 58.052 |
| Parquet shards | 12 |
| Train rows | 57.820 |
| Validation rows | 105 |
| Test rows | 127 |

Do đó, 5.000 publications là phạm vi shard được giao ở M1, còn 605 publications là số publication xuất hiện trong prediction export M3 của Member 5. Hai số liệu mô tả hai phạm vi khác nhau.

## 3. Gán nhãn

Thông tin về manual labels, automatic labels và publication-level split được trình bày tại [Gán nhãn và chia tập dữ liệu](labeling-and-split.md).

Lưu ý: lần chạy M3 final sử dụng các file nhãn đầu vào trong thư mục QA group input. Không mặc định các thống kê của file nhãn local hiện tại là thống kê chính xác của lần chạy này nếu chưa đối chiếu file đầu vào.

## 4. Huấn luyện và lựa chọn mô hình

Pipeline lựa chọn mô hình **`pairwise_logistic`** theo kết quả validation trong báo cáo M3 final.

## 5. Kết quả đánh giá

| Metric | Validation | Test |
|---|---:|---:|
| MRR – matched entries only | 1,0000 | 1,0000 |
| MRR – all labeled entries | 0,7073 | 0,8846 |
| Hit rate – all labeled entries | 0,7073 | 0,8846 |
| Total labeled queries | 82 | 104 |
| Hits | 58 | 92 |
| Unranked | 24 | 12 |

MRR = 1,0000 trên matched entries only chỉ áp dụng cho các entry có ground truth xuất hiện trong candidate list. Không được diễn giải chỉ số này thành kết quả hoàn hảo trên toàn bộ labeled entries.

Chi tiết xem [Huấn luyện và đánh giá mô hình](model-evaluation.md).

## 6. Kết quả dự đoán

Prediction export của Member 5 gồm 58.052 rows, chia thành 12 Parquet shards. Kết quả kiểm định kỹ thuật được ghi nhận `valid: true`, không có errors hoặc warnings.

Chi tiết xem [Prediction và hạn chế](limitations-and-predictions.md).

## 7. Artifact

Các artifact M3 gồm evaluation report, split manifest, model artifact và prediction Parquet shards. Dataset cá nhân Member 5:

[HollamickDawn/nmkhdl-project-1-member-5](https://huggingface.co/datasets/HollamickDawn/nmkhdl-project-1-member-5)

Notebook phân tích kết quả: [Member 5 – M3 Prediction and Evaluation](member-5-evaluation.ipynb).
