# Báo cáo Day 13 — Nguyễn Thanh Sơn, 2A202603318
## 1. Kết luận trước
- **Họ và tên:** Nguyễn Thanh Sơn
- **Mã học viên:** 2A202603318
- **Task:** `D13-2A202603318`
- **Lớp:** 2B
- **10 frame được giao:** `s01f01`, `s01f58`, `s02f09`, `s02f35`, `s03f09`, `s03f32`, `s04f03`, `s04f27`, `s05f01`, `s05f31`.
- **Hệ điều hành:** Windows 11
- **Trình duyệt:** Google Chrome
- **Phiên bản CVAT:** CVAT 2.84
- **MSSV người ngồi cạnh:** không có ai ngồi cạnh

### Kết luận

Em đã thực hiện gán nhãn cuboid 3D trên 10 frame được giao, bao gồm các đối tượng thuộc những class như Car, Truck và Pedestrian. Tổng số cuboid đã gán là **TODO**; frame có ít cuboid nhất là **TODO**, do số lượng vật thể xuất hiện hoặc khả năng quan sát được trong frame hạn chế.

Kết quả selfcheck có **TODO cuboid bị gắn cờ trên tổng số TODO cuboid**. Em tự tin hơn ở việc xác định vị trí và kích thước các vật thể có nhiều điểm LiDAR; phần còn yếu nhất là kiểm tra hướng yaw, vị trí đáy và ước lượng kích thước đối với những vật thể ở xa hoặc có dữ liệu điểm thưa.

### Cách sử dụng CVAT

1. **Thay đổi góc nhìn:** Sử dụng chế độ nhìn từ trên xuống (Top), xoay góc nhìn và di chuyển vùng quan sát để kiểm tra vị trí, hướng và hình dạng vật thể trong không gian 3D.
2. **Vẽ và chỉnh sửa cuboid:** Chọn công cụ Shape để tạo cuboid, nháy đúp vào cuboid để chỉnh sửa kích thước và vị trí; kiểm tra lại bằng các góc nhìn Top, Side và Front.
3. **Kiểm tra hướng và ảnh camera:** Bật `Cuboid orientation` để hiển thị mũi tên hướng yaw, đồng thời sử dụng `preview` để đối chiếu cuboid với ảnh camera và kiểm tra độ khớp của nhãn.

## 2. Đọc frame (Bước 2)

| Frame | Phía trước xe ở cạnh nào của ảnh nhìn từ trên xuống; +x, +y chỉ về đâu | Mặt đường (phẳng/dốc; thấp hơn LiDAR ~ m) | Vật xa nhất đọc được (~ m) | Loại vật thấy | Vật phía sau / hai bên | Cụm chưa đọc được |
|---|---|---|---|---|---|---|
| s01f01 | Cần xác định theo ảnh top và ký hiệu trục | Cần quan sát mặt đường | Khoảng 65.96 m (theo dữ liệu cuboid, cần xác nhận vật xa nhất trong frame) | Car, Pedestrian và các vật thể khác nếu quan sát được | Cần quan sát ảnh | Cần quan sát ảnh |
| s03f32 | Cần xác định theo ảnh top và ký hiệu trục | Cần quan sát mặt đường | Khoảng 65.96 m (theo dữ liệu cuboid) | Car và các vật thể khác nếu quan sát được | Cần quan sát ảnh | Cần quan sát ảnh |

### Tám frame lướt

| Frame | Phía trước ở cạnh nào của ảnh nhìn từ trên xuống | Điều lạ (nếu có) |
|---|---|---|
| s01f01 | Cần xác định theo ảnh top | |
| s01f58 | Cần xác định theo ảnh top | |
| s02f09 | Cần xác định theo ảnh top | |
| s02f35 | Cần xác định theo ảnh top | |
| s03f09 | Cần xác định theo ảnh top | |
| s03f32 | Cần xác định theo ảnh top | |
| s04f03 | Cần xác định theo ảnh top | |
| s04f27 | Cần xác định theo ảnh top | |

### Ba điều camera cho biết

1. Màu sắc, hình dạng và đặc điểm nhận dạng của phương tiện.
2. Loại phương tiện hoặc người tham gia giao thông khi hình dạng 3D khó phân biệt.
3. Các chi tiết như đèn, biển báo, kính xe và tình trạng che khuất theo góc nhìn camera.

### Ba điều LiDAR cho biết

1. Khoảng cách và vị trí của vật thể trong không gian 3D.
2. Kích thước, hình dạng và độ cao tương đối của vật thể.
3. Mật độ điểm phản xạ, giúp đánh giá vật thể có nhiều hay ít dữ liệu hình học.
## 3. Ba cuboid có hướng dẫn (Bước 3)

| Vật | Frame, idx | Class | Mũi tên yaw đúng hướng? | Đáy chạm đường? | Đã kiểm Top/Side/Front + ảnh? | Kích thước trong bảng 4.3? |
|---|---|---|---|---|---|---|
| (a) xe con gần | s01f01, idx 1 | Car | Cần đối chiếu trên CVAT | Có vẻ sát mặt đường (ground_gap 0.09 m) | Cần xác nhận | Dài 4.302 m, rộng 1.640 m, cao 1.413 m; cần đối chiếu bảng 4.3 |
| (b) xe buýt hoặc xe tải | s03f09, idx 8 | Truck | Cần đối chiếu trên CVAT | Cần kiểm tra | Cần xác nhận | Dài 3.32 m; có cảnh báo chiều dài thấp hơn khoảng tham chiếu Truck |
| (c) người đi bộ hoặc xe hai bánh | s01f01, idx 10 | Pedestrian | Cần đối chiếu trên CVAT | Có vẻ sát mặt đường (ground_gap 0.04 m) | Cần xác nhận | Dài 0.427 m, rộng 0.610 m, cao 1.703 m; cần đối chiếu bảng 4.3 |

### Vòng hiệu chuẩn

Qua quá trình hiệu chuẩn, em cần chú ý nhất đến cách xác định hướng yaw, vị trí đáy cuboid so với mặt đường và cách đặt cuboid sát với hình dạng thực tế của vật thể. Đặc biệt, với các vật thể ở xa hoặc có ít điểm LiDAR, cần đối chiếu thêm ảnh camera và các góc nhìn Top/Side/Front, không chỉ dựa vào đám mây điểm.

### Các vật bỏ qua vì không đủ cơ sở

Em chưa ghi nhận thêm vật thể nào cần bỏ qua nếu chưa kiểm tra lại trực tiếp trên CVAT. Với những vật thể bị che khuất nhiều, quá ít điểm hoặc không đủ căn cứ xác định class, cần cân nhắc không gán nhãn thay vì tự suy đoán.

## 4. Bốn hiện tượng chất lượng (Bước 4)

| Hiện tượng | Frame / tên ảnh / nguồn | Nguyên nhân (giả thuyết) | Thấy gì trên point cloud | Hệ quả khi gán (theo guideline) |
|---|---|---|---|---|
| 1. Bóng che | s01f01 / ảnh s01f01 / nguồn: task cá nhân | Giả thuyết: một phương tiện ở phía trước che khuất một phần phương tiện phía sau | Cụm điểm của phương tiện phía sau không đầy đủ, một số mặt bị thiếu và chỉ còn nhìn thấy phần thân xe | Chỉ gán cuboid theo phần hình dạng có đủ căn cứ; không tự suy đoán phần bị che khuất |
| 2. Thưa ở xa | s03f32 / ảnh s03f32 / nguồn: task cá nhân | Giả thuyết: khoảng cách xa làm mật độ điểm LiDAR giảm | Một xe Car ở khoảng cách khoảng 65.96 m chỉ có 12 điểm, hình dạng không rõ ràng | Cần đối chiếu ảnh camera và các góc nhìn; thận trọng khi xác định kích thước, hướng và class |
| 3. Phản xạ thấp / ít điểm bất thường | s02f35 / ảnh s02f35 / nguồn: task cá nhân | Giả thuyết: bề mặt vật thể phản xạ LiDAR kém hoặc góc chiếu khiến tín hiệu phản hồi yếu | Một số vùng trên vật thể có mật độ điểm thấp, đám mây điểm bị khuyết và không liên tục | Không tự mở rộng cuboid để lấp vùng thiếu điểm; cần kết hợp ảnh camera và các góc nhìn |
| 4. Điểm lạ | s04f03 / ảnh s04f03 / nguồn: task cá nhân | Giả thuyết: nhiễu cảm biến hoặc phản xạ từ vật thể xung quanh | Có thể xuất hiện một số điểm rời rạc nằm ngoài cụm điểm chính | Không gán các điểm rời rạc thành vật thể riêng nếu không đủ cơ sở xác định đối tượng |

## 5. Số từ cuboid của tôi (Bước 5)

Nguồn dữ liệu:
- `submission/D13-2A202603318-bangA.csv`
- `submission/D13-2A202603318-tukiem.csv`

### 5.1. Kiểm tra tọa độ và kích thước cuboid

| Cuboid (frame, idx, class) | z (m) | h (m) | z đáy (m) | dist_m (m) | r (m) | yaw_deg |
|---|---:|---:|---:|---:|---:|---:|
| s01f01, 1, Car | -1.020 | 1.413 | -1.726 | 4.17 | 4.30 | 269.3° |
| s01f01, 7, Car | -1.260 | 1.497 | -2.008 | 30.78 | 30.80 | 90.1° |
| s03f32, 5, Car | -1.199 | 1.500 | -1.948 | 65.96 | 65.97 | 270.2° |

### 5.2. Phân tích khoảng cách và kích thước

**(a) Cuboid gần nhất và xa nhất**

- Gần nhất: `s01f01`, idx 1, Car: dist_m = 4.17 m, r = 4.30 m.
- Xa nhất: `s03f32`, idx 5, Car: dist_m = 65.96 m, r = 65.97 m.

**(b) So sánh kích thước**

- Người đi bộ (`s01f01`, idx 10): l = 0.427 m, w = 0.610 m, h = 1.703 m.
- Xe con (`s01f01`, idx 1): l = 4.302 m, w = 1.640 m, h = 1.413 m.

Xe con có chiều dài, chiều rộng và chiều cao nằm trong khoảng tham chiếu của class Car. Kích thước người đi bộ tương đối hợp lý, tuy nhiên cần đối chiếu thêm với bảng 4.3 để xác nhận.

**(c) Kiểm tra hướng yaw**

- Xe cùng chiều: `s01f01`, idx 1, yaw = 269.3°, gần 270°.
- Xe ngược chiều: `s01f01`, idx 5, yaw = 87.7°, gần 90°.

Kết quả phù hợp với quy luật hướng yaw được hướng dẫn trong bài.

### 5.3. Mật độ điểm theo khoảng cách

| Cuboid (frame, idx, class) | dist_m (m) | Số điểm (points_in) |
|---|---:|---:|
| s01f01, 1, Car | 4.17 | 2804 |
| s01f01, 4, Car | 16.88 | 613 |
| s01f01, 7, Car | 30.78 | 201 |
| s03f32, 5, Car | 65.96 | 12 |

**Nhận xét:**

Khi khoảng cách tăng từ khoảng 4.17 m lên 16.88 m, số điểm giảm từ 2804 xuống 613 điểm. Ở khoảng cách 30.78 m chỉ còn 201 điểm và khi tăng lên 65.96 m chỉ còn 12 điểm. Điều này cho thấy mật độ điểm LiDAR giảm rõ rệt khi vật thể ở xa.

Kết quả có xu hướng tương đồng với đường cong trong slide bài giảng: xe con có khoảng 1968 điểm ở 0–10 m, 718 điểm ở 10–20 m, 214 điểm ở 20–30 m và 19 điểm ở 60–80 m. Sự khác biệt về số lượng điểm có thể do điều kiện quan sát, góc phản xạ và vị trí vật thể.

### 5.4. Kết quả tự kiểm

Một số cuboid có cảnh báo cần chú ý:

- `s01f01`, idx 3, Car: chiều dài 2.516 m thấp hơn khoảng tham chiếu 3.0–6.0 m; chiều rộng 2.412 m vượt khoảng 1.4–2.3 m.
- `s03f09`, idx 7, Car: chiều rộng 1.295 m và chiều cao 1.000 m thấp hơn khoảng tham chiếu.
- `s03f32`, idx 5, Car: chiều dài 1.595 m và chiều rộng 1.062 m thấp hơn khoảng tham chiếu, đồng thời chỉ có 12 điểm LiDAR.

Các cuboid này cần được kiểm tra lại bằng point cloud và ảnh camera, không tự ý thay đổi kích thước chỉ để hết cảnh báo.

Đặc biệt, `s02f35`, idx 5 có cảnh báo `ground_gap_m = 11.57 m`. Tuy nhiên, từ tọa độ z và chiều cao trong bảng A, z đáy tính được là -1.658 m, gần mặt đường -1.7 m. Vì vậy cần kiểm tra lại dữ liệu tự kiểm hoặc cách tính ground_gap trước khi kết luận cuboid bị lơ lửng.

- Hai cuboid đã sửa sau preview/selfcheck: [Cần bổ sung frame, idx và nội dung sửa thực tế].
- Các cảnh báo giữ nguyên: [Cần bổ sung cảnh báo và lý do thực tế].

### 5.5. Kiểm tra chéo

- MSSV người kiểm tra chéo: [Cần bổ sung].
- Hai số liệu đối chiếu với bảng A: [Cần bổ sung].
- Kết quả: [Khớp / Lệch].
- Nội dung đã điều chỉnh nếu có: [Cần bổ sung].

## 6. Ý nghĩa của nhãn, cách dùng AI và điều còn chưa chắc

### (a) Ý nghĩa của nhãn đối với model

Nhãn 3D cần sử dụng đơn vị mét vì model cần học vị trí và kích thước thực tế của vật thể trong không gian, thay vì chỉ biết vị trí tương đối trên ảnh bằng pixel. Với vật thể ở xa hoặc có ít điểm LiDAR, cần có quy tắc kiểm tra riêng vì dữ liệu hình học thưa dễ khiến cuboid bị lệch hoặc ước lượng sai kích thước.

### (b) Khai báo sử dụng AI

| Công cụ | Câu hỏi chính | Cách sử dụng kết quả |
|---|---|---|
| ChatGPT | Hỏi về cách hiểu và kiểm tra cuboid 3D, các thông số như yaw, z_bottom, dist_m và cách trình bày báo cáo. | Dùng phần giải thích để hiểu các thông số và hỗ trợ phân tích dữ liệu; tự đối chiếu lại với bảng cuboid, Bảng A và kết quả trên CVAT. |

### (c) Điều còn chưa chắc, lỗi phát hiện sau hạn

Em vẫn chưa hoàn toàn chắc chắn về độ chính xác của một số cuboid có ít điểm LiDAR, đặc biệt là các vật thể ở xa. Một số kích thước có dấu hiệu chưa phù hợp với khoảng tham chiếu của class nên cần kiểm tra lại trên khung hình và đám mây điểm.

Ngoài ra, em nhận thấy có trường hợp giá trị ground_gap trong bảng kiểm tra chưa thống nhất với vị trí đáy cuboid tính từ z và height. Em chưa đủ cơ sở để kết luận đây là lỗi annotation hay sai khác trong bước xác định mặt đường, nên cần kiểm tra lại trước khi đưa ra kết luận.
