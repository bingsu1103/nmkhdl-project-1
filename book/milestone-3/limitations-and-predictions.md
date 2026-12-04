# Prediction và hạn chế

## 1. Prediction output

Prediction export của Member 5 trong lần chạy M3 final gồm:

| Chỉ tiêu | Kết quả |
|---|---:|
| Publications | 605 |
| Prediction rows | 58.052 |
| Số Parquet shards | 12 |
| Train rows | 57.820 |
| Validation rows | 105 |
| Test rows | 127 |

Mỗi prediction row chứa `arxiv_id`, `partition`, `citation_key`, `groundtruth_arxiv_id` và tối đa 5 candidate (`cand_1` đến `cand_5`).

Không có bản ghi trùng theo cặp `(arxiv_id, citation_key)` trong export Member 5.

## 2. Kiểm định và artifact

File `verification.json` ghi nhận `valid: true`; export không có errors hoặc warnings.

Các artifact liên quan gồm:

- `m3_eval_report.json`
- `verification.json`
- `split_manifest.json`
- `matching_model.pkl`
- Các Parquet shards trong `tables/predictions/`

Dataset cá nhân Member 5:

[HollamickDawn/nmkhdl-project-1-member-5](https://huggingface.co/datasets/HollamickDawn/nmkhdl-project-1-member-5)

## 3. Hạn chế

- MRR = 1,0000 trên matched entries only chỉ phản ánh các entry có ground truth nằm trong candidate list.
- Trên test set, hit rate tính trên toàn bộ labeled entries là 0,8846; còn 12/104 queries không được xếp hạng.
- `verification.valid: true` xác nhận các kiểm tra kỹ thuật của export, không chứng minh toàn bộ ground-truth labels đều chính xác.
- Lần chạy M3 final sử dụng file nhãn từ thư mục QA group input. Không thể khẳng định các nhãn trong file local mới nhất đã được sử dụng nếu chưa đối chiếu đúng file đầu vào.
- Kết quả Member 5 chỉ đại diện cho shard và prediction export của Member 5, không đại diện cho toàn bộ dữ liệu của Group 18.
