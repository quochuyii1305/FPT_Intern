- Static Memory: + static với biến cục bộ: nếu biến đó thêm static, giá trị của nó sẽ được giữ nguyên giữa các lần gọi hàm
		+ static với biến toàn cục: nó chỉ được được trong file đó


- Stack Memory: Khi gọi một hàm, hệ thống tạo một stack frame trên stack để chứa: 
			+ biến cục bộ, 
			+ tham số truyền vào, 
			+ địa chỉ quay về sau khi hàm kết thúc. 
	+ Khi hàm kết thức toàn bộ frame bị hủy tự động, hoạt động theo nguyên tắc LIFO


- Heap Memory: vùng nhớ lớn hơn stack, được dùng khi: kích thước dữ liệu chỉ biết lúc runtime, cần cấu trúc linh hoạt như linked list, tree, graph, Cấp phát: new, giải phải delete[]


- Tham chiếu trong C++: khi tạo biến tham chiếu, không cần cấp phát vùng nhớ cho nó, và khi khai báo bắt buộc phải gán giá trị cho nó, và giá trị đấy sẽ gắn với nó suốt từ đầu đến cuối, không thể gán bằng biến khác như con trỏ, reference là alias của 1 biến còn pointer là biến để lưu địa chỉ của biến khác

- Thứ tự của catch có ảnh hưởng gì đến chương trình không?
	- Có vì chương trình duyệt các khối catch theo thứ tự từ trên xuống dưới và sẽ dừng 
	lại ở khối đầu tiên khớp với lỗi, vì thế bắt buộc phải đặt catch lỗi cụ thể lên 
	trước catch lỗi tổng quát



- Preprocessr: chuyển các file mã nguồn .c,.cpp cùng các file header .h thành file .i
- Compiler: chuyển các file.i thành các file.s
- Assembler: chuyển các fie.s thành các file.o
- Linker: chuyển các file.o để hoàn thành tiến trình


- inlucde thư viện: <>: ưu tiên dùng thư viện trong C++ trước
		    "": ưu tiên dùng thư viện do mình viết trước

- khi khởi tạo vector sẽ cấp phát capacity, khi vượt quá capacity, thì sẽ đc cấp phát capicity mới gấp đôi capacity ban đầu vì nó tưởng  cấp phát mới đc tạo, sau đó copy toàn bộ phần tử cũ sang capacity mới, rồi giải phóng capacity cũ, sau đó thêm phần tử mới vào

- khác nhau giữa linkedlist và vector: vector thì các phần tử sẽ nằm liên kết nhau trong vùng nhớ, còn linked list nó không nằm liên tiếp nhau vì bản thân object đấy đã biết thằng tiếp theo nó là thằng nào rồi




- Khi bạn truyền tham trị ( truyền giá trị ), hệ thống sẽ tạo ra một bản sao hoàn toàn mới của biến đó trong bộ nhớ Stack để hàm sử dụng, thì khi kết thức hàm, vùng nhớ stack đấy tự giải phóng nên giá trị biến đó không được lưu


- Khi bạn truyền tham chiếu ( & ), hệ thống không tạo ra bản sao nào cả. Thay vào đó, nó truyền chính ô nhớ của biến gốc vào hàm dưới một cái "bí danh" (alias).

- Tính đóng gói: các data mà không muốn người dùng trực tiếp động vào, thì phải đặt vào private, người khác chỉ được truy cập qua các thuộc tính get, set
- Tính trừu tượng: chỉ cần biết function đấy các tác dụng gì chứ không cần biết nó hoạt động như nào.





