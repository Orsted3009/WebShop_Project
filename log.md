## CÁC CÔNG VIỆC CẦN LÀM:
-Thiết kế Layout cho ứng dụng Admin
-Sử dụng AdminLTE4 ,Bootrap5
-Thay đổi file _Layout .cshtml
## Các Controller và Action dự kiến (chức năng dự kiến):

## Home
- Home/Index
- Home/About
## Account
- Account/Login
- Account/Logout
- Account/ChangePassword
## Supplier
- Supplier/Index
- Hiển thị danh sách nhà cung cấp dưới dạng phân trang
- Tìm kiếm nhà cung cấp
- Điều hướng đến các chức năng khác của nhà cung cấp
- Supplier/Create
- Supplier/Edit/{id}
- Supplier/Delete/{id}
## Customer
- Customer/Index
- Customer/Create
- Customer/Edit/{id}
- Customer/Delete/{id}
- Customer/ChangePassword
## Shipper
- Shipper/Index
- Shipper/Create
- Shipper/Edit/{id}
- Shipper/Delete/{id}
## Employee
- Employee/Index
- Employee/Create
- Employee/Edit/{id}
- Employee/Delete/{id}
- Employee/ChangePassword/{id}
- Employee/ChangeRole/{id}
## Category
- Category/Index
- Category/Create
- Category/Edit/{id}
- Category/Delete/{id}
##  Product
- Product/Index
- Product/Detail/{id}
- Product/Create
- Product/Edit/{id}
- Product/Delete/{id}
- Product/ListAttribute/{id}
- Product/CreateAttribute/{id}
- Product/EditAttribute/{id}?attributeId= { attributeId}
- Product/DeleteAttribute/{id}?attributeId= { attributeId}
- Product/ListPhotos/{id}
- Product/CreatePhotos/{id}
- Product/EditPhotos/{id}?photoId= { photoId}
- Product/DeletePhotos/{id}?photoId= { photoId}
## Order
- Order/Index
- Order/Create
- Order/Search
- Order/Create
- Order/Detail/{id}
- Order/EditCartItem/{id}?productId={productId}
- Order/DeleteCartItem/{id}?productId={productId}
- Order/ClearCart
- Order/Accept/{id}
- Order/Shipping/{id}
- Order/Finish/{id}
- Order/Reject/{id}
- Order/Cancel/{id}
- Order/Delete/{id}
-CTRL+RR để đổi tên tất cả các tên cso trong solution

## Các đối tượng Supplier,Customer, Shipper, Employee, Category cần các phép xử lý dữ liệu "tương tự" nhau (crud) đơn giản:
-Tìm kiếm, lấy dữ liệu dưới dạng phân trang
-Truy vấn dữ liệu của 1 bản ghi
-Insert được 1 bản ghi vào bảng 
-Update được 1 bản ghi vào bảng
-Delete được 1 bản ghi vào bảng
-Kiểm tra xem 1 bản ghi có dữ liệu liên quan hay không?(để ngăn chặn không cho xóa)
=>Tạo interface định nghĩa các phép xử lý dữ liệu cần cài đặt trên các đối tượng này
=>Interface IgenericRepository<T> 
Với Customer và Employee, Email được sử dụng làm tên đăng nhập => Email không được trùng => 
Cần có chứ năng kiểm tra email có trùng không? => cần hàm ValidateEmail => interface trên 
chưa đủ chức năng cần cài đặt => Thêm interface xử lý dữ liệu cho Employee và cho Customer kế thừa interface trên.
=>IEmployeeRepository : IgenericRepository<Employee>
=>ICustomerRepository : IgenericRepository<Customer>
Đối với từ điển dữ liệu:
=>Interface cho từ điển dữ liệu 
=>Interface IDataDictionaryRepository<T> 
Đối với mặt hàng:
-Tìm kiếm, hiển thị dữ liệu 
-Lấy được thông tin 1 mặt hàng
-Bổ sung
-Cập nhật
-Xóa
-Mặt hàng đã có dữ liệu liên quan hay chưa? 
-Lấy danh sách thuộc tính 
-Bổ sung thuộc tính
-Cập nhật thuộc tính
-Xóa thuộc tính
-Lấy danh sách ảnh mặt hàng
-Lấy thông tin 1 ảnh mặt hàng
-Bổ sung ảnh mặt hàng
-Cập nhật ảnh mặt hàng
-Xóa ảnh mặt hàng
=>interface IProductRepository
Đối với đơn hàng:
-Tìm kiếm, hiển thị phân trang
-Xem thông tin đầy đủ của đơn hàng
-Bổ sung đơn hàng
-Cập nhật đơn hàng
-Xóa đơn hàng
-Lấy danh sách mặt hàng bán được trong đơn hàng
-Lấy thông tin 1 mặt hàng trong đơn hàng
-Cập nhật thông tin 1 mặt hàng trong đơn hàng
-Xóa 1 mặt hàng trong đơn hàng
=>Interface IOrderRepository
Liên quan đến ài khoản (của Employee, của Customer):
-Kiểm tra thông tin đăng nhập hợp lệ
-Đổi mật khẩu

##Các lớp xử lý dữ liệu đã cài đặt:
-SupplierRepository: IGenericRepository<Supplier>
-ShipperRepository: IGenericRepository<Shipper>
-CategoryRepository: IGenericRepository<Category>
-CustomerRepository: ICustomerRepository
-EmployeeRepository: IEmployeeRepository
-ProductRepository: IProductRepository
-OrderRepository: IOrderRepository
-ProvinceRepository: IDataDictionaryRepository<Province>
-EmployeeAccountRepository: IUserAccountRepository 
-CustomerAccountRepository: IUserAccountRepository
