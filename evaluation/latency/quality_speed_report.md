# Chất lượng–tốc độ: YOLOv8s và YOLOv8s-P2

## Giao thức đo

- Đo lúc 2026-12-01T03:53:27.693910+00:00 trên macOS-15.7-arm64-arm-64bit-Mach-O (arm); PyTorch 2.14.0, Ultralytics 8.4.153, device `mps`.
- Test: 480 ảnh gốc, hash `488eed2bd670c39988c741d0214df47ef9b5c4f3ff442eb4259c6f3b7163e459`; imgsz=1024, batch=1, conf suy luận=0.001, NMS IoU=0.7, max_det=300; warm-up=12, đo 3 lượt/ảnh/checkpoint.
- Đồng bộ thiết bị trước/sau `predict`; end-to-end bao gồm đọc/giải mã ảnh, predict (preprocess, forward, NMS), chuyển box sang CPU và lọc confidence + tạo danh sách kết quả. Không gồm nạp model và warm-up, không gồm ghi CSV/hình.
- Model-only lấy `Results.speed['inference']` của Ultralytics (batch=1), không cộng vào end-to-end lần thứ hai. Median/p95 tính trên 1.440 mẫu ảnh mỗi cấu hình (480 × 3). B0/B2 và B1/Proposed dùng chung suy luận nhưng lọc threshold được bấm giờ độc lập.
- Cột bộ nhớ trên MPS là mức driver allocation cao nhất *được lấy mẫu* trong khi chạy từng checkpoint; không phải GPU peak tuyệt đối.
- Chất lượng (F2, Recall, mAP) giữ nguyên từ `evaluation/B0_B1_yolov8s_week10/week10_primary_metrics.csv` chạy trên Kaggle CUDA. Latency đo trên thiết bị hiện tại, nên đây là biểu đồ kết hợp hai môi trường. Không diễn giải biểu đồ thành đánh giá chất lượng và latency đồng thời trên cùng GPU.

## Bảng tổng hợp

| Cấu hình | Model | F2 | R-small | R-critical | mAP50-95 | End-to-end median/p95 (ms) | Model-only median/p95 (ms) | MPS allocation mẫu (MB) |
|---|---|---:|---:|---:|---:|---:|---:|---:|
| B0 | B0 | 0.8925 | 0.9548 | 0.9604 | 0.4222 | 80.70 / 111.20 | 38.39 / 50.23 | 1184.5 |
| B1 | B1 | 0.8808 | 0.9400 | 0.9493 | 0.4083 | 97.01 / 131.52 | 49.88 / 67.12 | 1153.0 |
| B2 | B0 | 0.8486 | 0.9329 | 0.9765 | 0.4222 | 80.62 / 111.15 | 38.39 / 50.23 | 1184.5 |
| Proposed | B1 | 0.8658 | 0.9096 | 0.9641 | 0.4083 | 96.94 / 131.44 | 49.88 / 67.12 | 1153.0 |

- Trên mps, tỷ số latency end-to-end median B1/B0 = **1.20×** (B0 80.70 ms; B1 97.01 ms). P2 không cải thiện đồng thời Recall small và F2 so với B0 trên test đã khóa; đánh đổi tăng/giảm latency được mô tả bằng số đo trên phần cứng này.
- B2/Proposed chỉ đổi ngưỡng hậu xử lý; thời gian model-only của mỗi cặp B0/B2 và B1/Proposed là cùng một lần suy luận. Chênh lệch end-to-end nếu có do lượng output và lọc/ngữ cảnh đo, không phải một mạng khác.
- Không áp dụng số patch/ảnh: P2 là thay đổi kiến trúc detection head, không phải SAHI/tiling. Không suy ra FPS thời gian thực nếu chưa đặt ngưỡng ứng dụng.

## Biểu đồ và dữ liệu gốc

- [F2 so với latency](../figures/f2_vs_latency.png)
- [Recall small so với latency](../figures/small_recall_vs_latency.png)
- `per_image_latency.csv`: các thành phần thời gian theo ảnh/lượt/cấu hình.
- `latency_summary.csv`: median/p95 và metric test đã khóa.
- `model_resources.csv`: checkpoint, tham số và bộ nhớ lấy mẫu.
- Tái chạy: mở `scripts/19_benchmark_inference_latency.ipynb` và chọn Run All trong Jupyter. Không thay ngưỡng hay test split.
