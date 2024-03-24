```mermaid
graph TD;
A[1. Giảng viên thống nhất tài nguyên vCPU, vRAM, vNIC, VD, vGPU cho máy ảo PODv6] --> B[2. QT Cloud khởi tạo mới 1 VM hoặc Clone VM PODv6 đã có];
B --> C[3. QT Cloud cấu hình khởi tạo POD v6 theo cấu hình Giảng viên yêu cầu];
C --> D[4. Giảng viên làm bài mới trên POD v6 mới, bổ sung dựa vào CLI iShare2 
 Máy Virtio Manager chuyển định dạng ảo hóa từ các VM có sẵn];
C --> E[5. Giảng viên xóa,sửa,bổ sung thay đổi 
thực hành trên VM PODv6 đã có từ trước];
D --> F[5. Giảng viên thông báo lại để QT Cloud sao chép POD6 mới khi hoàn thành];
E --> F[6. QT Cloud chốt thông tin thực hành gửi lại Giáo vụ, 
Giáo vụ gửi từng Học viên tài khoản thực hành];