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
| `best_config.json` | 26 | 16 | 17 | 32.3 |

- **Tham số đã đổi trong `best_config.json`:** `score_thr` 0.1 → **0.4**, `min_points` 0 → **10**. Các tham số khác giữ nguyên.
- **Sweep** (lưới `score_thr` = 0.1…0.5 × `min_points` = 0/5/10): chi phí giảm dần khi tăng `score_thr`, từ 37.6 xuống 32.3. Có 4 cấu hình đồng hạng 32.3: (0.4, 10) và (0.5, 0/5/10). Ở `score_thr=0.5` thì `min_points` không còn tác dụng, vì mọi hộp score trên 0.5 đều đã có trên 10 điểm.
- **Kết quả leave-one-out:**
  ```
  s01f53: cấu hình chọn {'score_thr': '0.4', 'min_points': '10'} → 12.6 (tốt nhất có thể 12.2)
  s02f17: cấu hình chọn {'score_thr': '0.3', 'min_points': '10'} → 6.8 (tốt nhất có thể 4.1)
  s05f12: cấu hình chọn {'score_thr': '0.5', 'min_points': '0'} → 16.0 (tốt nhất có thể 13.4)
  ```
- **Cấu hình có ổn định không?** Không hẳn. Ba lần bỏ một frame thì sweep chọn ba cấu hình khác nhau (0.3, 0.4, 0.5). Khoảng cách tới cấu hình tốt nhất của frame bị bỏ ra lần lượt là 0.4, 2.7 và 2.6 điểm. Với 3 frame, sweep gần như đang chọn theo vài hộp lẻ.
- **Vì sao tôi vẫn chọn (0.4, 10):** trong 4 cấu hình đồng hạng, đây là cấu hình **ít bỏ sót nhất** (thêm 16, so với 20 ở `score_thr=0.5`). Tập B có 12 frame với cảnh vật khác tập A. Ở đó, một hộp đúng bị cắt nhầm tốn 1.0, còn một hộp thừa giữ lại chỉ tốn 0.3, nên tôi ưu tiên ngưỡng thấp hơn khi chi phí trên tập A bằng nhau. Đây cũng là cấu hình leave-one-out chọn cho s01f53, và nó nằm giữa hai lựa chọn còn lại (0.3 và 0.5).

## 3. Trước/sau (bước 8)

![so sánh](../../d14_201/compare/s05f12.jpg)

- `scripts/pp_compare.py` báo **giảm 14%** công sửa trên tập A (37.6 → 32.3). Theo từng frame: s01f53 15.3 → 12.6, s02f17 8.9 → 5.3, nhưng **s05f12 13.4 → 14.4, tức tăng**.
- **Vì sao s05f12 tệ hơn (ảnh trên):** số hộp phải xóa vẫn là 13, không giảm chút nào. Các hộp thừa ở frame này là bồn hoa có trụ đá, bụi cây và dải phân cách ở ngã tư, và model chấm chúng **score khoảng 0.6**, cao hơn ngưỡng 0.4. Ngược lại, ngưỡng mới lại cắt mất một người đi xe máy thật bên trái (score 0.36), nên số "thêm" tăng từ 6 lên 7. Với những hộp thừa có hình khối giống xe, lọc theo score không phân biệt được.
- **Dự đoán ở mục 1 đúng một phần.**
  - *Đúng hướng:* `score_thr` là tham số có tác dụng chính. Tăng nó làm giảm số xóa (52 → 26) và đổi lại tăng số thêm (13 → 16). `min_points` chỉ giúp thêm 0.3–0.6 điểm.
  - *Sai mức:* tôi đoán ngưỡng tối ưu khoảng 0.3 và chi phí còn 28–30. Thực tế ở 0.3 chỉ bớt được 10 hộp xóa (52 → 42, chi phí 34.6), và tốt nhất chỉ xuống được 32.3 ở ngưỡng 0.4–0.5. Tôi đã đánh giá thấp score của hộp thừa: nhiều hộp trên bồn hoa và bụi cây được chấm 0.4–0.6, không phải dưới 0.3 như tôi nghĩ khi nhìn ảnh BEV.
  - *Chi phí còn lại* (thêm 16, sửa 17, tương đương 24.5 trên 32.3 điểm) chủ yếu không do lọc gây ra: model không có lớp Truck, bỏ sót xe van và người ở xa, và đáy hộp hay bị lơ lửng. Ngưỡng lọc không sửa được những lỗi này.

## 4. Tập B

Số đo từ `scripts/pp_prelabel.py --frames d14_201/frames_B.txt --config d14_201/best_config.json --gt d14_201/ref_B.json`:

| Xóa | Thêm | Sửa | Chi phí |
|---:|---:|---:|---:|
| 95 | 19 | 31 | 63.0 |

GT 140 hộp, dự đoán 216 hộp, khớp 121 (chỉ tính trong 50 m). Chi phí theo frame dao động từ 1.1 (s04f31) đến 10.0 (s01f59).

- **Loại box tốn công sửa nhất ở tập B: hộp Car thừa.**
  - Có 56 hộp Car phải xóa, cùng 36 hộp Cyclist và 3 hộp Pedestrian. Phần xóa đóng góp 28.5 điểm, tức 45% chi phí.
  - Hộp Car thừa chủ yếu nằm trên bồn hoa, bụi cây ở dải phân cách và trên xe máy dựng. Đây cũng là loại lỗi đã thấy ở tập A: model chấm chúng score khá cao, nên ngưỡng 0.4 không lọc hết.
  - Hộp Cyclist thừa nằm trên thân cây, cột và xe máy không có người lái.
- **Thêm (19 hộp, 19 điểm):**
  - Lớn nhất là **Truck (5) và Bus (2)**, vì model KITTI không có hai lớp này.
  - Tiếp theo là **Pedestrian (6)** và Cyclist (3), là những vật nhỏ, ở xa hoặc bị che, có score thấp hơn ngưỡng.
- **Sửa (31 hộp, 15.5 điểm):**
  - 23 trong 31 hộp là Car. Lý do chủ yếu là **kích thước lệch quá 0.2 m** (28 lần), sau đó là tâm lệch (6), sai lớp (3) và yaw (2).
  - Hướng hộp của model khá tốt, nhưng chiều dài, rộng, cao thường lệch, nhất là khi vật bị che một phần.

## 5. Giới hạn

- **Chỉ 3 frame để tune.** Leave-one-out cho ba cấu hình khác nhau (0.3, 0.4, 0.5), và s05f12 còn tệ hơn sau khi tune. Mức giảm 14% trên tập A dựa trên vài hộp lẻ, không nên coi là mức giảm chắc chắn trên dữ liệu mới.
- **Không có số đo cấu hình gốc trên tập B.** Tập B chỉ được pre-label bằng cấu hình đã tune, nên tôi không khẳng định cấu hình tune giảm được bao nhiêu % trên tập B.
- **Model học trên KITTI** (LiDAR 64 tia, 3 lớp Car/Pedestrian/Cyclist). Model không biết Truck/Bus, chỉ đổi lớp theo luật kích thước nên sót nhiều xe tải. Nó cũng nhận nhầm bồn hoa, bụi cây và xe máy dựng thành vật thể. Lọc theo score và số điểm chỉ bớt hộp thừa, không tạo ra hộp bị sót.
- **Chi phí là công thức** `0.3·xóa + 1.0·thêm + 0.5·sửa`, không phải thời gian sửa thật. Tôi không đo thời gian, nên không quy đổi ra giờ công.
- **Nhãn tham chiếu do một người sửa**, và vẫn có thể còn sót vật nhỏ, ở xa hoặc bị che, ví dụ nhóm người ở vạch qua đường trong s01f53. Chi phí đo được phụ thuộc vào độ đầy đủ của chính nhãn này.

### Ghi chú gán nhãn (vật không chắc)

- `s01f53` — xe van tối màu phía trước bên phải, khoảng 40 m, gần như không có điểm LiDAR (bị bụi cây và nhóm người che) — LOW_VISIBILITY, không vẽ.
- `s02f17` — người đi bộ ở quảng trường phía sau bên trái, xa, không tách được cụm điểm — LOW_VISIBILITY, không vẽ.
