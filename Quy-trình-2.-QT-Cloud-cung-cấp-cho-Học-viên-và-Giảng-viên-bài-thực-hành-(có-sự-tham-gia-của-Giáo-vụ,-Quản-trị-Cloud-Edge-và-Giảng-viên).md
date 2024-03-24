```mermaid
graph TD;
A[1. Giáo vụ gửi thông tin số lượng, thời gian học viên học] --> B[2. Giảng viên chốt lịch dạy, kiểm tra giáo án, bài thực hành];
B --> C[3. Giảng viên thông báo số lượng POD cần chuẩn bị cho Trợ giảng Kỹ thuật/QT Cloud];
C --> D[4. Trợ Giảng Kỹ thuật/QT Cloud sao chép/Khôi phục các Images Snapshot khi có sẵn POD6];
C --> E[5. Giảng viên thay đổi thực hành trên POD6, chốt lại để QT Cloud sao chép POD6 mới];
D --> F[5. Giáo vụ nhận lại bảng danh sách học viên đã được Kinh Doanh chốt gửi QT Cloud];
E --> F[QT Cloud chốt thông tin thực hành gửi lại Giáo vụ, Giáo vụ gửi từng Học viên tài khoản thực hành];
