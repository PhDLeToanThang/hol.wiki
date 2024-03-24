```mermaid
graph TD;
A[1. Bộ phận kinh doanh đào tạo] --> B[2. Kinh doanh gửi yêu cầu tới Bộ phận Giáo Vụ];
B --> C[3. Giáo vụ thông tin số lượng và thời gian học viên học gửi Trợ giảng Kỹ thuật/QT Cloud];
C --> D[4. Trợ Giảng Kỹ thuật/QT Cloud sao chép/Khôi phục các Images Snapshot khi có sẵn POD6];
D --> E[5. Giáo vụ nhận lại bảng danh sách học viên đã được Kinh Doanh chốt];
E --> F[QT Cloud chốt thông tin thực hành, Giáo vụ gửi từng Học viên tài khoản thực hành];