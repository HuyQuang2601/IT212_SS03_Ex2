# BÀI 2: TỐI ƯU PROMPT (THIẾT KẾ PROMPT TÓM TẮT & HỆ THỐNG HÓA TÀI LIỆU HỌC TẬP)

## 1. Prompt sau khi tối ưu

Bạn hãy đóng vai một Giảng viên Java giàu kinh nghiệm, có khả năng giảng dạy trực quan và giúp sinh viên ghi nhớ kiến thức nhanh chóng.

Dựa trên đoạn tài liệu về Java Garbage Collection (GC) được cung cấp, hãy thực hiện các yêu cầu sau:

1. Tóm tắt nội dung dưới dạng bảng so sánh giữa Young Generation và Old Generation.
2. Bảng phải có đầy đủ các cột:

    * Tiêu chí
    * Young Generation
    * Old Generation
3. Các tiêu chí cần so sánh gồm:

    * Các vùng con bên trong
    * Loại đối tượng lưu trữ
    * Điều kiện kích hoạt GC
    * Tốc độ thực thi của GC
4. Sau bảng so sánh, hãy tạo thêm một sơ đồ ASCII đơn giản mô tả đường đi của một đối tượng từ khi được tạo bằng từ khóa `new`, đi qua Eden Space, Survivor Space và được thăng cấp lên Old Generation.
5. Chỉ sử dụng thông tin xuất hiện trong tài liệu được cung cấp.
6. Trình bày rõ ràng, dễ học, dễ ghi nhớ và phù hợp cho sinh viên Java thực tập.

Định dạng đầu ra:

* Phần 1: Bảng Markdown.
* Phần 2: Sơ đồ ASCII.
* Phần 3: Tóm tắt ngắn gọn 3-5 ý chính cần ghi nhớ.

Kết quả chạy thử với prompt trên:

```markdown
# Tóm tắt Java Garbage Collection (GC)

## 1. Bảng so sánh Young Generation và Old Generation

| Tiêu chí | Young Generation | Old Generation |
|-----------|-----------------|----------------|
| Các vùng con bên trong | Eden Space, Survivor S0, Survivor S1 | Không đề cập vùng con trong tài liệu |
| Loại đối tượng lưu trữ | Đối tượng mới được tạo ra, có thời gian sống ngắn | Đối tượng đã sống sót qua nhiều lần Minor GC, có thời gian sống dài |
| Điều kiện kích hoạt GC | Khi Eden Space đầy → Minor GC | Khi Old Generation đầy → Major GC hoặc Full GC |
| Tốc độ thực thi của GC | Nhanh hơn | Chậm hơn đáng kể |
| Mức độ ảnh hưởng ứng dụng | Ảnh hưởng ít hơn | Có thể gây Stop-The-World, tạm dừng toàn bộ ứng dụng |

---

## 2. Sơ đồ ASCII đường đi của đối tượng

[ new Object() ]
        |
        v
+----------------+
|   Eden Space   |
+----------------+
        |
        | Eden đầy
        | Minor GC
        v
+----------------+
| Survivor S0/S1 |
+----------------+
        |
        | Sống sót qua
        | nhiều Minor GC
        v
+----------------+
| Old Generation |
+----------------+
        |
        | Old đầy
        | Major/Full GC
        v
+----------------+
| Dọn dẹp bộ nhớ |
+----------------+

---

## 3. Các ý chính cần ghi nhớ

1. Đối tượng mới luôn được tạo trong Eden Space thuộc Young Generation.
2. Khi Eden đầy, Minor GC được kích hoạt để dọn dẹp và chuyển đối tượng còn sống sang Survivor.
3. Đối tượng sống sót qua nhiều lần Minor GC sẽ được promoted sang Old Generation.
4. Old Generation chứa các đối tượng có vòng đời dài.
5. Full GC/Major GC chậm hơn nhiều Minor GC và có thể gây Stop-The-World.
```
