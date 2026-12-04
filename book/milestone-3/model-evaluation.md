# Huấn luyện và đánh giá mô hình

## 1. Mô hình được lựa chọn

Theo báo cáo M3 final ngày 04/12/2026, mô hình được lựa chọn là **`pairwise_logistic`**.

Mô hình thực hiện xếp hạng các candidate references cho từng citation. Kết quả được đánh giá trên hai partition validation và test.

## 2. Chỉ số đánh giá

- **MRR (Mean Reciprocal Rank):** đo thứ hạng nghịch đảo của candidate đúng.
- **Matched entries only:** chỉ tính các entry có ground truth xuất hiện trong danh sách candidate.
- **All labeled entries:** tính trên toàn bộ labeled queries, bao gồm cả các query không có kết quả được xếp hạng.
- **Hit rate:** tỷ lệ labeled queries có kết quả được xếp hạng thành công.

Cần phân biệt MRR trên matched entries only với MRR trên toàn bộ labeled entries vì hai chỉ số sử dụng phạm vi query khác nhau.

## 3. Kết quả Member 5

| Metric | Validation | Test |
|---|---:|---:|
| MRR – matched entries only | 1,0000 | 1,0000 |
| MRR – all labeled entries | 0,7073 | 0,8846 |
| Hit rate – all labeled entries | 0,7073 | 0,8846 |
| Total labeled queries | 82 | 104 |
| Hits | 58 | 92 |
| Unranked | 24 | 12 |

Trên test set, 92/104 labeled queries có kết quả được xếp hạng; 12 queries còn lại không được xếp hạng. MRR = 1,0000 trên matched entries only không đại diện cho toàn bộ test set, vì chỉ xét 92? Không: chỉ xét các entry có ground truth nằm trong candidate list.

Kết quả cần được diễn giải cùng phạm vi ground truth và candidate list, không xem MRR matched entries only là độ chính xác tổng thể của mô hình.

## 4. Phạm vi kết quả

Các số liệu trên là kết quả đánh giá của shard Member 5 trong group M3 final. Báo cáo tổng hợp được lưu trong `m3_eval_report.json`; trạng thái kiểm định export được lưu trong `verification.json`.
