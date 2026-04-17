1\. Phân tích & Đề xuất đa giải pháp

Giải pháp 1: <input type="hidden">

- Mỗi bước form sẽ có các trường ẩn để giữ dữ liệu từ bước trước.
- Khi submit sang bước tiếp theo, dữ liệu được đẩy lại về server và render ra form mới kèm hidden fields.
- Ưu điểm: không chiếm RAM server, dữ liệu nằm ở client.
- Nhược điểm: dễ bị người dùng sửa bằng F12 -> rủi ro bảo mật.

Giải pháp 2: @SessionAttributes

- Spring MVC cho phép giữ đối tượng DTO trong session suốt quá trình wizard.
- Mỗi bước form sẽ bind dữ liệu vào cùng một DTO trong session.
- Đến bước 3, lấy DTO từ session, lưu DB, rồi xóa khỏi session.
- Ưu điểm: dữ liệu an toàn hơn, không bị sửa trực tiếp từ client.
- Nhược điểm: nếu nhiều người dùng bỏ dở, session phình to -> nguy cơ tràn RAM.

2\. So sánh & Lựa chọn

|Tiêu chí|Giải pháp 1: Hidden Input|Giải pháp 2: @SessionAttributes|
| :- | :- | :- |
|Bảo mật|Thấp (người dùng sửa HTML)|Cao (dữ liệu nằm ở server)|
|Độ phức tạp khi code|Trung bình (chèn hidden)|Thấp (Spring quản lý session)|
|Rủi ro bộ nhớ server|Không (client giữ data)|Có (session phình to nếu không dọn)|

` `Nên chọn giải pháp 2 – @SessionAttributes, nhưng phải có cơ chế dọn session sau khi lưu DB để tránh tràn RAM.

