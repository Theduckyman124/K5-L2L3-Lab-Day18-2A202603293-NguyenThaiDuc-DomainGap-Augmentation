# Báo cáo Day 18

Giữ đúng bốn mục dưới đây. Mỗi mục cần ít nhất 80 ký tự văn xuôi. Bảng, tiêu đề và dòng gợi ý không được tính. Thay các dấu `…` ở chỗ cần điền.

Mã số: 2A202603293
Link fork GitHub: https://github.com/Theduckyman124/K5-L2L3-Lab-Day18-2A202603293-NguyenThaiDuc-DomainGap-Augmentation
Nơi train và thiết bị (CPU/GPU): Máy cá nhân, CPU AMD Ryzen 7 8845HS.

## 1. Dữ liệu và rà nhãn

> Ghi số box giữ, chỉnh, thêm và xóa từ lệnh `labels`. Nêu lỗi gán nhãn và một trường hợp khó quyết định. Dẫn ít nhất hai tên ảnh.

Rà 24 ảnh test có 109 car và 22 person: giữ 128 box, chỉnh 1, thêm 2, xóa 14. Rà 30 ảnh train có 145 car và 15 person: giữ 151, chỉnh 1, thêm 8, xóa 25. Lỗi thường gặp là box car thừa ôm phần nắp ca-pô sát đáy ảnh; tôi xóa box này ở `r045`. Trường hợp khó là người đi bộ nhỏ và xa lề đường: ở `r058` tôi thêm ba box person để tránh bỏ sót.

## 2. Baseline và domain gap

> Lấy số liệu từ hàng `synth_only` trong `compare`. Điền AP50 synth trừ AP50 thật vào dòng dưới, làm tròn đến một chữ số thập phân. Dẫn tên ảnh có vật bị bỏ sót và nêu một khác biệt giữa ảnh thật với ảnh mô phỏng.

Domain gap (điểm AP50): 67.6

| Baseline | AP50 thật | AP50 car (ảnh thật) | AP50 person (ảnh thật) | AP50 synth |
|---|---:|---:|---:|---:|
| real_only | 48.1 | 62.8 | 33.5 | 75.2 |
| synth_only | 32.2 | 47.1 | 17.3 | 99.8 |

Ở hàng `synth_only`, AP50 trên ảnh mô phỏng là 99.8 còn trên ảnh thật là 32.2, tạo gap 67.6 điểm. Ảnh `r028` trong `synth_only_misses.jpg` cho thấy mô hình bỏ sót nhiều xe và người đi bộ nhỏ ở xa tại giao lộ. Ảnh thật có phố đông xe, biển hiệu và nền cảnh tự nhiên; ảnh CARLA dùng đường mô phỏng với vật thể 3D, ánh sáng và sương được dựng sẵn, nên khác biệt hình ảnh có thể làm mô hình khó áp dụng từ synthetic sang ảnh thật.

## 3. Quá trình thử nghiệm

> Với mỗi lượt, ghi giả thuyết, thay đổi, kết quả và quyết định cho lượt sau. Nêu cách lọc và số ảnh mô phỏng đã dùng. Dẫn ảnh để nhận xét vật thể và box sau biến đổi.

Ở `thu1`, giả thuyết 200 ảnh synthetic sẽ giúp mô hình học đa dạng hơn; tôi trộn chúng với 30 ảnh thật, không lọc và không augmentation, nhưng AP50 thật chỉ 44.0, dưới `real_only` (48.1), nên giảm synthetic xuống 100. `thu2` kiểm tra liệu ít synthetic hơn có cải thiện kết quả; giữ nguyên các mục khác, AP50 đạt 50.3, nên tôi giữ 100 ảnh để thử lật ngang. Ở `thu3`, giả thuyết `fliplr=0.5` sẽ tăng biến thiên hướng xe; AP50 là 50.4 (car 69.0, person 31.8), gần như không đổi, nên tôi thêm augmentation nâng cao. `thu4` kiểm tra mosaic 0.5 cùng lật ngang để ghép bối cảnh; AP50 lên 55.8 (car 71.8, person 39.9), là kết quả tốt nhất. Cả bốn lượt dùng seed 0, cùng 30 ảnh thật, và lấy 200 hoặc 100 trong 448 ảnh synthetic mà không lọc. `thu3_batch.jpg` cho thấy box còn ôm xe và người sau lật; `thu4_batch.jpg` cho thấy box bám vật thể trong các ô mosaic, dù một số vật bị cắt ở mép ô.

## 4. Kết quả và kết luận

> Dán bảng từ `python scripts/lab.py compare`. Ghi cấu hình đã chọn, chênh lệch AP50 so với `real_only` và một giới hạn của việc chọn cấu hình trên cùng 24 ảnh thật.

| Thử nghiệm | Thật+Synth+Aug | Bước | imgsz | freeze | AP50 thật | car | person | Recall | Precision | AP50 synth |
|---|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| real_only | 30+0+0 | 400 | 480 | 10 | 48.1 | 62.8 | 33.5 | 56.5 | 66.7 | 75.2 |
| synth_only | 0+448+0 | 400 | 480 | 10 | 32.2 | 47.1 | 17.3 | 30.5 | 90.9 | 99.8 |
| thu4 | 30+100+0 | 400 | 480 | 10 | 55.8 | 71.8 | 39.9 | 58.0 | 76.8 | 99.8 |
| thu3 | 30+100+0 | 400 | 480 | 10 | 50.4 | 69.0 | 31.8 | 55.0 | 74.2 | 99.8 |
| thu2 | 30+100+0 | 400 | 480 | 10 | 50.3 | 62.0 | 38.6 | 55.0 | 70.6 | 99.8 |
| thu1 | 30+200+0 | 400 | 480 | 10 | 44.0 | 65.1 | 22.9 | 53.4 | 72.2 | 99.8 |

Tôi chọn `thu4` (30 ảnh thật + 100 ảnh synthetic, lật ngang 0.5 và mosaic 0.5): AP50 ảnh thật 55.8, cao hơn `real_only` 7.7 điểm. Giới hạn là các cấu hình đều được chọn trên cùng 24 ảnh thật; tập nhỏ này có thể làm thứ hạng dao động hoặc khiến lựa chọn khớp riêng với ảnh kiểm tra, nên cần xác nhận trên một tập thật độc lập.
