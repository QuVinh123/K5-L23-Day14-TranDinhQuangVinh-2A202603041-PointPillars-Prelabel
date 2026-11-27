# Báo cáo Day 14 — Trần Đình Quang Vinh — 2A202603041

- Mã học viên dùng với `--student`: `2A202603041`
- `seed_tag` trong `frames_A.txt`: `08b735074b`

## 1. Dự đoán trước sweep (bước 5b)

Ghi **trước** khi chạy `scripts/pp_sweep.py`, rồi commit và push ngay (lịch sử commit là bằng chứng thời điểm viết). Không sửa phần này sau khi có kết quả.

- Tham số tôi dự đoán sẽ giảm công sửa nhiều nhất: tăng `score_thr` từ `0.1` lên `0.3`, giữ `min_points=0`.
- Vì sao (nhìn ảnh BEV tập A: box thừa nhiều hay box sót nhiều?): Trên tập A, cấu hình gốc có 57 hộp cần xóa và 1 hộp cần thêm. Riêng frame `s01f18` có 23 hộp cần xóa và 1 hộp cần thêm. Tôi dự đoán tăng ngưỡng tin cậy sẽ loại được một phần hộp thừa. Khi chạy sweep, tôi sẽ kiểm tra xem số hộp cần thêm có tăng đủ để làm mất lợi ích này hay không.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 57 | 1 | 2 | 19.1 |
| `best_config.json` | 16 | 2 | 2 | 7.8 |

- `best_config.json` tăng `score_thr` từ `0.1` lên `0.5` và giữ `min_points=0`. Tại ngưỡng `0.5`, cả ba mức `min_points` là `0`, `5` và `10` đều có chi phí `7.8`.
- Kết quả leave-one-out khi chọn cấu hình trên hai frame và chấm trên frame còn lại

```text
s01f18: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 4.1 (tốt nhất có thể 4.1)
s02f21: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 2.2 (tốt nhất có thể 2.2)
s05f31: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 1.5 (tốt nhất có thể 1.5)
```

- Cả ba lượt đều chọn cùng một cấu hình. Chi phí trên từng frame giảm từ `8.9` xuống `4.1`, từ `5.7` xuống `2.2` và từ `4.5` xuống `1.5`. Tôi chọn cấu hình này cho tập B vì kết quả nhất quán trên ba frame A.

## 3. Trước/sau (bước 8)

![So sánh cấu hình gốc và cấu hình đã chọn trên frame s01f18](../../d14_2A202603041/compare/s01f18.jpg)

- Trên tập A, `pp_compare.py` ghi nhận chi phí giảm từ `19.1` xuống `7.8`, tương ứng `59%`.
- Dự đoán đúng về hướng tăng ngưỡng tin cậy. Ở mức `0.3`, số hộp cần xóa giảm từ `57` xuống `47`, với `1` hộp cần thêm và `2` hộp cần sửa. Chi phí giảm còn `16.1`.
- Mức `0.5` có chi phí thấp nhất trong lưới đã thử. So với cấu hình gốc, số hộp cần xóa giảm từ `57` xuống `16`, số hộp cần thêm tăng từ `1` lên `2` và có `2` hộp cần sửa. Việc giảm số hộp phải xóa giúp hạ tổng chi phí.

## 4. Tập B

Chạy `pp_prelabel.py` trên 12 frame B với `best_config.json` và nhãn tham chiếu `ref_B.json`. Trong phạm vi 50 m, script tính 123 nhãn tham chiếu và ghép được 106 hộp trên 139 dự đoán.

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 33 | 17 | 0 | 26.9 |

- `Car` có chi phí cao nhất khi tính theo lớp, với 22 hộp cần xóa và 5 hộp cần thêm, tương ứng 11.6 điểm. Các lượt xóa được tính theo lớp dự đoán, còn các lượt thêm và sửa được tính theo lớp trong nhãn tham chiếu.

## 5. Giới hạn

- Tập A chỉ có ba frame. Kết quả leave-one-out phản ánh độ ổn định trên ba frame này.
- Mô hình được huấn luyện trên KITTI với các lớp Car, Pedestrian và Cyclist. Trong lab, Truck và Bus được suy ra từ kích thước hộp.
- Chi phí sửa được tính theo điểm của công thức `0.3 × xóa + 1.0 × thêm + 0.5 × sửa`. Số liệu trong báo cáo dùng đơn vị điểm.
