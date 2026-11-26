# Báo cáo Day 14 — Bùi Quang Huy — 2A202603201

- Mã học viên dùng với `--student`: `201`
- `seed_tag` trong `frames_A.txt`: `393590736f`

## 1. Dự đoán trước sweep (bước 5b)

Viết sau khi đã sửa tay tập A (`ref_A.json`) và **trước** khi chạy `scripts/pp_sweep.py`.

Cấu hình gốc (`score_thr=0.1`, `min_points=0`) trên 3 frame tập A: GT 62, dự đoán 101, khớp 49 → **xóa 52, thêm 13, sửa 18 → chi phí 37.6**. Phần xóa chiếm 0.3 × 52 = 15.6, tức khoảng 41% chi phí.

- **Tham số tôi nghĩ giảm công sửa nhiều nhất:** `score_thr`, tăng lên khoảng **0.3**, kết hợp `min_points` khoảng **5**. Tôi dự đoán chi phí giảm còn khoảng 28–30, nhờ số hộp phải xóa giảm từ 52 xuống còn khoảng 15–20.
- **Vì sao (từ ảnh BEV và 7 camera của tập A):**
  - **Hộp thừa nhiều hơn hẳn hộp sót** (52 so với 13). Hộp thừa gần như toàn là Cyclist/Pedestrian trên thân cây, Car trên bồn hoa, bụi cây và dải phân cách, xe máy đang dựng, cột đèn. Ngoài ra mỗi frame đều có 1 hộp Car nằm ngay tại gốc tọa độ, chính là xe mình (score 0.32–0.43).
  - **Hầu hết hộp thừa có score thấp**, khoảng 0.2–0.45. Ngược lại, xe thật ở gần (dưới 25 m) đều có score trên 0.6. Vì vậy tăng `score_thr` sẽ cắt được phần lớn hộp thừa mà ít mất hộp đúng.
  - **Không nên đẩy ngưỡng quá cao (0.5).** Một số vật thật có score thấp: người đi xe đạp và người giao hàng ở 15–25 m (score 0.4–0.5), xe ở xa trên 30 m (score 0.4–0.6). Mất một hộp đúng tốn 1.0 điểm, gấp hơn 3 lần lợi ích của việc bỏ một hộp thừa (0.3). Vì vậy tôi đoán điểm tối ưu nằm ở khoảng 0.3, chứ không phải 0.5.
  - **`min_points` chỉ giúp thêm một chút.** Nhiều hộp thừa ở bụi cây vẫn có hàng trăm điểm LiDAR, nên ngưỡng số điểm chủ yếu loại được các hộp "ma" ở xa (0–10 điểm). Ở ngưỡng cao (10), nó có nguy cơ cắt mất người hoặc xe ở xa 35–45 m (chỉ khoảng 20–40 điểm).
  - **Phần "thêm" và "sửa" gần như không giảm được nhờ lọc.** Model KITTI không biết Truck (xe ben phía sau ở s05f12), bỏ sót xe van và người ở xa, và đáy hộp của nhiều xe bị lơ lửng. Lọc chỉ bớt được hộp, không tạo thêm hộp đúng.

## 2. Tập A: sửa tay và tune

| Cấu hình | Xóa | Thêm | Sửa | Chi phí |
|---|---:|---:|---:|---:|
| Gốc | 52 | 13 | 18 | 37.6 |
| `best_config.json` | | | | |

- Tham số đã đổi trong `best_config.json`: ...
- Kết quả leave-one-out (dán các dòng `scripts/pp_sweep.py` in ra): ...
- Cấu hình có ổn định trên từng frame không? Vì sao tôi vẫn chọn (hoặc không chọn) nó: ...

## 3. Trước/sau (bước 8)

![so sánh](../../d14_201/compare/<frame>.jpg)

- `scripts/pp_compare.py` báo giảm (hoặc tăng) ...% công sửa trên tập A.
- Dự đoán ở mục 1 đúng hay sai? Giải thích bằng số box xóa/thêm/sửa: ...

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_201/frames_B.txt --config d14_201/best_config.json --gt d14_201/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| | | | |

- Loại box tốn công sửa nhất ở tập B: ...

## 5. Giới hạn

- Nêu ít nhất 2 giới hạn (ví dụ: chỉ 3 frame tune; model KITTI không có Truck/Bus; chi phí là công thức, chưa phải thời gian sửa thật): ...

### Ghi chú gán nhãn (vật không chắc)

- `s01f53` — xe van tối màu phía trước bên phải, khoảng 40 m, gần như không có điểm LiDAR (bị bụi cây và nhóm người che) — LOW_VISIBILITY, không vẽ.
- `s02f17` — người đi bộ ở quảng trường phía sau bên trái, xa, không tách được cụm điểm — LOW_VISIBILITY, không vẽ.
