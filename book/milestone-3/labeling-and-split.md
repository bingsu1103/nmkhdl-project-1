# Gán nhãn và chia tập dữ liệu

## 1. Gán nhãn thủ công

Tập manual gồm 100 labels trên 5 publications, mỗi publication có 20 labels. Các nhãn được lưu trong `manual_labels.json`.

## 2. Gán nhãn tự động

Tập automatic gồm 57.679 labels trên 600 publications. Trong đó có 12.079 nhãn được đối sánh với arXiv, tương ứng tỷ lệ 20,94%.

Nhãn tự động hỗ trợ mở rộng dữ liệu huấn luyện, nhưng không nên mặc định xem toàn bộ chúng là ground truth đã được xác minh thủ công.

## 3. Publication-level split

Việc chia train, validation và test được thực hiện theo publication ID. Điều này hạn chế rò rỉ dữ liệu giữa các partition.

| Partition | Publications |
|---|---:|
| Train | 483 |
| Validation | 61 |
| Test | 61 |

Chi tiết mapping được lưu trong `split_manifest.json`.
