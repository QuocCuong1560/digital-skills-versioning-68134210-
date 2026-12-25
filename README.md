# digital-skills-versioning<68134210>
Struct (viết tắt của structure - kiểu dữ liệu cấu trúc) là kiểu dữ liệu do lập trình viên tự định nghĩa để gom nhiều biến có thể khác kiểu nhau vào chung một khối, nhằm biểu diễn một thực thể hay bản ghi hoàn chỉnh.
Thay vì phải tách rời từng biến như maSV, hoTen, diemTB cho mỗi người (rất rối khi quản lý hàng trăm, hàng nghìn bản ghi), struct gom chúng lại thành một đơn vị thống nhất.

Vì sao struct hữu ích?

• Dễ tổ chức dữ liệu: gom các thuộc tính liên quan (sách, sản phẩm, tọa độ, hóa đơn...) vào một chỗ.
• Dễ mở rộng: tạo được mảng struct (ví dụ danh sách 100 sinh viên), struct lồng nhau hoặc truyền cả cụm dữ liệu vào hàm.
• Tối ưu bộ nhớ cấp thấp: trong C/C++, có thể dùng bit fields để kiểm soát số bit cho từng trường.

Lưu ý theo ngôn ngữ

• C: struct chủ yếu chứa dữ liệu; thường đi kèm typedef để gọi tên gọn hơn.
• C++: gần giống class (có thể có phương thức, constructor, kế thừa), chỉ khác ở quyền truy cập mặc định là public (của class là private).
• C# / Go / Rust: struct có quy tắc riêng về kiểu giá trị, bộ nhớ hoặc cách gắn hành vi, nên không đồng nhất 100% với C.
Nếu muốn xem sâu hơn, bạn có thể tham khảo bài hướng dẫn Struct trong C/C++ trên VietJack hoặc bài phân tích bản chất struct trên Dạy Nhau Học.
Cho mình biết ngôn ngữ lập trình bạn đang học hoặc làm việc (C, C++, C#, Go, Rust...) để mình giải thích cú pháp, cấp phát bộ nhớ và ví dụ thực tế đúng chuẩn nhất.
Đây là dự án  mới