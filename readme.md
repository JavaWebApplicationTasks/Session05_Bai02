A. Mô tả luồng dữ liệu (Data Flow)

View A (dish-list.html): Người dùng nhấn vào nút hoặc đường dẫn "Chỉnh sửa" ứng với một món ăn. Trình duyệt gửi một request GET kèm theo ID món ăn (VD: /bai3/edit/1).

Controller (AdminDishController): Nhận ID thông qua @PathVariable. Gọi phương thức getDishById(id) từ Service.

Service (AdminDishService): Tìm kiếm món ăn trong danh sách dựa trên ID. Trả về đối tượng Dish hoặc null.

Điều hướng & Đẩy dữ liệu: * Nếu tìm thấy: Controller đẩy đối tượng Dish vào Model với key là "dish" và trả về View B (edit-dish.html).

Nếu không tìm thấy: Controller thêm thông báo lỗi vào Model, lấy lại danh sách mới và điều hướng người dùng quay lại View A.

View B (edit-dish.html): Sử dụng các biểu thức Thymeleaf để tự động điền dữ liệu cũ vào form.

B. Các biểu thức Thymeleaf sử dụng

th:object="${dish}": Khai báo đối tượng đích cho toàn bộ form.

th:field="*{name}": Liên kết thuộc tính name của đối tượng với ô input (tự động tạo id, name và điền value).

@{/bai3/edit/{id}(id=${dish.id})}: Tạo đường dẫn động chuẩn SEO.