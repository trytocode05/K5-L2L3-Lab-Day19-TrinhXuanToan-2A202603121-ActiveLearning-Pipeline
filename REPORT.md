# Báo cáo Day 19 · Active learning

## 1. Dữ liệu

- **Weight khởi tạo:** `yolo26n.pt` (COCO), dùng nhất quán ở các vòng.
- **Bộ test:** 30 ảnh; 79 box `car`, 10 box `truck`, 8 box `pedestrian` (97 box).
- **Cách chọn 20 ảnh vòng 0:** `al.py init --seed 42` lấy mẫu có seed và luân phiên giữa các đoạn ghi, đồng thời tránh ảnh cùng đoạn cách nhau dưới 3 giây. Lưu ý về quy trình: các box vòng 0 khởi đầu từ prelabel YOLO26n rồi được rà soát, không được vẽ hoàn toàn từ đầu như hướng dẫn lab.
- **Quy ước tự thêm:** Không bổ sung quy ước ngoài guideline. Với hai box trùng ở `d19_129.jpg`, giữ lớp `car` theo quyết định rà nhãn và loại box `truck` bị trùng.

## 2. Kết quả từng phase

| Model | Ảnh train | mAP50 | Precision | Recall | F1 | AP50 car | AP50 truck | AP50 pedestrian |
|---|---:|---:|---:|---:|---:|---:|---:|---:|
| baseline | 0 | 0.873 | 0.878 | 0.887 | 0.882 | 0.932 | 0.714 | 0.972 |
| round0 | 20 | 0.702 | 0.828 | 0.794 | 0.811 | 0.922 | 0.356 | 0.830 |
| round1 | 35 | 0.738 | 0.748 | 0.825 | 0.784 | 0.908 | 0.449 | 0.858 |
| round2 | 50 | 0.778 | 0.810 | 0.835 | 0.822 | 0.932 | 0.534 | 0.868 |

AP50 đo AP theo lớp tại IoU 0,50; mAP50 là trung bình AP50 trên các lớp có nhãn test.

## 3. Từng vòng active learning

| Vòng | Số ảnh đã duyệt / số ảnh được chọn | Số box giữ / chỉnh / đổi lớp / thêm / xóa | ID ảnh bất định tiêu biểu và vì sao model phân vân |
|---|---:|---|---|
| round1 | 15/15 | 78 / 0 / 0 / 0 / 0 | `d19_157.jpg` (0.9101; 5 box) và `d19_129.jpg` (0.8554; 13 box): điểm bất định cao theo confidence của các box. |
| round2 | 15/15 | 38 / 0 / 0 / 0 / 10 | `d19_109.jpg`, `d19_186.jpg` (đều 0.5000; 0 box): model không đề xuất box, nên pipeline vẫn giữ điểm 0.5 để ưu tiên kiểm tra khả năng bỏ sót. |

## 4. Phân tích

- **So sánh với baseline COCO:** mAP50 giảm từ 0.873 ở baseline xuống 0.702 sau round0, rồi tăng lên 0.738 ở round1 và 0.778 ở round2. Ở round2, AP50 `car` là 0.932 (bằng baseline), `truck` là 0.534 (thấp hơn baseline 0.714), `pedestrian` là 0.868 (thấp hơn baseline 0.972).
- **Theo lớp:** `truck` tăng nhiều nhất từ round0 đến round2 (+0.178 AP50), nhưng vẫn là lớp yếu nhất; tập test chỉ có 10 box truck và pickup dễ gây nhầm lớp. `car` tăng ít nhất (+0.010) nhưng giữ AP50 cao; `pedestrian` tăng +0.038.
- **Ví dụ lỗi:** ở `d19_266.jpg`, round2 còn bỏ sót pedestrian; các người trong ảnh nhỏ và đứng gần nhau, có thể khó tách box. Ở `d19_037.jpg`, round2 dự đoán pickup là `truck` (confidence 0.86) trong khi nhãn guideline là `car`; hình dáng pickup có thể khiến model nhầm lớp.
- **Ảnh được chọn so với round0:** round0 dùng lấy mẫu phân bố theo đoạn ghi với seed 42; các vòng sau ưu tiên uncertainty và lọc ảnh gần trùng/thời gian gần. Ví dụ round1 chọn `d19_157.jpg`, còn round2 chọn `d19_109.jpg` và `d19_186.jpg`, hai ảnh không có box gợi ý.

## 5. Giới hạn

- Bộ test 30 ảnh từ ba đoạn ghi có quy mô nhỏ và các frame trong cùng đoạn có thể tương quan, nên metric chưa đại diện cho mọi điều kiện giao thông. Ngoài ra, test ban đầu dùng prelabel YOLO26n trước khi rà nhãn; vì vậy đánh giá không hoàn toàn độc lập với model và cần được diễn giải thận trọng.
- Dừng ở round2, là vòng bắt buộc cuối trong quy trình chính. **Kế hoạch đề xuất nếu có thêm hai giờ (chưa thực hiện):** dành khoảng 60 phút rà lại các lỗi `truck`/`pedestrian`, tập trung vào pickup bị nhầm lớp ở `d19_037.jpg` và pedestrian bị bỏ sót ở `d19_266.jpg`; dành 40 phút bổ sung và kiểm tra nhãn cho một tập test độc lập chưa dùng prelabel; dành 20 phút đánh giá lại model cuối trên tập test đó và cập nhật phần giới hạn/kết quả trong báo cáo. Kế hoạch này ưu tiên lớp yếu nhất theo AP50 hiện tại (`truck`: 0.534) và khắc phục hạn chế test đã nêu ở trên.
