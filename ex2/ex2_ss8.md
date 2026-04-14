`  `Nguyên nhân: Trong Spring MVC, khi dùng @Valid, đối tượng BindingResult phải đứng ngay sau DTO được validate.

`  `Hiện trạng: Bạn đặt Model model chen giữa EmployeeDto và BindingResult.  

Hậu quả: Spring không gắn lỗi vào bindingResult. Khi dữ liệu sai (tuổi < 18), framework không có nơi chứa lỗi nên ném thẳng ngoại lệ MethodArgumentNotValidException -> trang trắng 400 Bad Request.

` `Giải pháp: Đặt lại thứ tự tham số:

java

public String saveEmployee(

`    `@Valid @ModelAttribute("employee") EmployeeDto employee,

`    `BindingResult bindingResult,

`    `Model model) { ... }

