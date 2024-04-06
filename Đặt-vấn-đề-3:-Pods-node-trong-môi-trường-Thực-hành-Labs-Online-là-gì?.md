# Gói toàn bộ các mô hình thực hành trong các Nodes hoặc trong 1 POD

Pod là đơn vị thực thi cơ bản của Kubernetes, Docker, Containers, Node, Virtual Machine, và nó là đơn vị nhỏ nhất và đơn giản nhất trong mô hình đối tượng của Kubernetes. 

Hãy cùng tìm hiểu thêm về Pods:

Pods là một nhóm các containers chia sẻ cùng một không gian mạng và lưu trữ. Chúng chứa các ứng dụng hoặc dịch vụ liên quan đến nhau.
Mỗi Pod có địa chỉ IP duy nhất và port để giao tiếp với các Pod khác trong cùng một cluster.
Pods được tạo ra và quản lý bởi Kubernetes. Chúng giúp tối ưu việc triển khai và quản lý ứng dụng trên hạ tầng đám mây.

Ví dụ: _nếu bạn có một ứng dụng web, bạn có thể đặt web server và database server trong cùng một Pod để chúng có thể giao tiếp với nhau một cách hiệu quả_.

Tóm lại, Pods là một phần quan trọng của hệ thống Kubernetes, giúp bạn quản lý và triển khai ứng dụng một cách linh hoạt và hiệu quả.

**Tổng quan về Pods:**

![image](https://github.com/PhDLeToanThang/handonlabs/assets/106635733/c66c5fae-54f6-4768-b721-b86c6b915a6f)


**Nodes:**

Một Pod luôn chạy trên một Node. 
Một Node là một máy worker trong Kubernetes và có thể là máy ảo hoặc máy vật lý, tuỳ thuộc vào cluster. 
Mỗi Node được quản lí bởi Master. Một Node có thể chứa nhiều Pods và Kubernetes master tự động xử lí việc lên lịch trình các Pods thuộc các Nodes ở trong cluster. 
Việc lên lịch trình tự động của Master sẽ tính đến các tài nguyên có sẵn trên mỗi Node.

**Mỗi Node ở Kubernetes chạy ít nhất:**

Kubelet, một quy trình chịu trách nhiệm liên lạc giữa Kubernetes Master và Node; quản lí các Pods và các containers đang chạy trên cùng một máy.
Một container runtime (như Docker, rkt, containers, VMs) chịu trách nhiệm lấy container image từ registry, giải nén container và chạy ứng dụng. 
Các containers chỉ nên được lên lịch trình cùng nhau trong một Pod duy nhất nếu chúng được liên kết chặt chẽ.

**Tổng quan về Node:**

![image](https://github.com/PhDLeToanThang/handonlabs/assets/106635733/1009814a-c2a6-4670-b825-5246618e76b9)
