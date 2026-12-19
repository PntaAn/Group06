# Minh chứng làm việc nhóm — Nhóm 6, Đề 6: Kết quả học tập (UCI Student Performance)

Nhóm 6 làm việc trực tiếp qua nền tảng GitHub trong buổi thực hành ngày **19/12/2026**: **5/5 thành viên** đều tham gia đầy đủ, thực hiện phân tích bộ dữ liệu **UCI Student Performance** xoay quanh 2 câu hỏi dẫn dắt của **Đề 6** (*mối liên hệ của thời gian tự học, số buổi vắng đến điểm cuối kỳ và những lưu ý thận trọng khi kết luận*).

- **Kho lưu trữ dự án:** [PntaAn/Group06](https://github.com)
- **Danh sách Pull Requests:** tab [Pull requests](https://github.com) (các yêu cầu hợp nhất đã được duyệt nằm ở mục `Closed`)
- **Lịch sử hoạt động & đóng góp:** tab [Commits](https://github.com)

## 1. Phân công vai trò

| STT | Thành viên | MSSV | Tài khoản GitHub | Vai trò | Phụ trách chính & Sản phẩm bàn giao |
|---|---|---|---|---|---|
| 1 | Phạm Nguyễn Thành An | [MSSV của An] | `@PntaAn` | Trưởng nhóm | Khởi tạo kho lưu trữ `Group06`, phân quyền cộng tác viên, rà soát và duyệt gộp (merge) toàn bộ tệp vào nhánh `main`. |
| 2 | Nguyễn Thanh Tùng | [MSSV của Tùng] | `@sktt1tungcter-cloud` | Kỹ sư dữ liệu | Thu thập bộ dữ liệu **UCI Student Performance**, kiểm tra cấu trúc biến (`studytime`, `absences`, `G1`, `G2`, `G3`) và xuất tệp dữ liệu đã làm sạch (`Clean file.csv`). |
| 3 | Đỗ Đức Anh | [MSSV của Đức Anh] | `@[user-duc-anh]` | Phân tích dữ liệu | Thực hiện phân tích khám phá (EDA) giải quyết Câu hỏi 1: đo lường mức độ tương quan giữa thời gian tự học, số buổi vắng với điểm cuối kỳ. |
| 4 | Nguyễn Hoàng Long | [MSSV của Long] | `@[user-hoang-long]` | Kiểm định & Mô hình | Lập trình phân tích đa biến, đánh giá tác động của các biến nhiễu và thiên lệch mẫu để giải quyết Câu hỏi 2 (*cần thận trọng gì khi kết luận*). |
| 5 | Minh Quân | [MSSV của Quân] | `@[user-minh-quan]` | Trực quan & Tài liệu | Thiết kế biểu đồ trực quan, biên soạn `README.md` theo đúng 2 câu hỏi dẫn dắt của Đề 6 và tổng hợp báo cáo minh chứng làm việc nhóm. |

## 2. Quy trình làm việc

Để đảm bảo dữ liệu và mã nguồn phân tích cho 2 câu hỏi dẫn dắt không bị xung đột, nhánh `main` được kiểm soát theo quy trình 2 bước trước khi hoàn thiện:

mermaid
flowchart LR
    A[Thành viên chuẩn bị tệp] --> B[Upload file / Tạo PR]
    B --> C{Đúng dữ liệu UCI & định dạng?}
    C -- Đúng --> D[Trưởng nhóm / Thành viên khác duyệt]
    D --> E[Hợp nhất vào nhánh main]
    C -- Sai --> F[Đổi tên, chỉnh sửa hoặc xóa file lỗi]
    F --> B

## 3. Tiến trình buổi làm việc

| Giai đoạn | Thời gian dự kiến | Nội dung công việc chi tiết |
|---|---|---|
| **Đầu buổi** | 15 phút đầu | Trưởng nhóm (Thành An) tạo kho lưu trữ `Group06`, thiết lập giấy phép `MIT License`, mời đủ 5 thành viên tham gia và tiếp nhận **Đề 6: Kết quả học tập (UCI Student Performance)**. |
| **Giữa buổi** | 45 phút tiếp theo | Thanh Tùng tải dữ liệu gốc UCI về làm sạch; Đức Anh và Hoàng Long lập trình phân tích biểu đồ phân tán, ma trận tương quan cho `studytime`, `absences` với điểm `G3` và phân tích các biến nhiễu (`G1`, `G2`). |
| **Cuối buổi** | 30 phút cuối | Minh Quân hoàn thiện `README.md` bám sát 2 câu hỏi dẫn dắt của đề bài và lập bảng minh chứng làm việc nhóm; cả nhóm rà soát lại toàn bộ tệp trên nhánh `main` và xác nhận chạy thông suốt. |

## 4. Khó khăn và cách xử lý

| Vấn đề phát sinh thực tế | Nguyên nhân & Cách nhóm đã xử lý |
|---|---|
| **Nhầm lẫn nguồn dữ liệu ban đầu** | Ban đầu nhóm tham khảo bộ dữ liệu kết quả học tập trên Kaggle, nhưng sau khi đối chiếu lại đề bài chính thức (**Đề 6: UCI Student Performance**), nhóm đã thống nhất sử dụng đúng bộ dữ liệu của UCI với các biến chuẩn (`studytime`, `absences`, `G1`, `G2`, `G3`). |
| **Tải nhầm tệp rỗng và tệp thiếu đuôi định dạng** | Một số tệp tải lên ban đầu bị thiếu phần mở rộng (`File Raw`) hoặc tệp nén trống (`student-performance-analysis.zip`). Nhóm đã đối chiếu lại dung lượng, xóa các tệp lỗi và giữ lại đúng tệp dữ liệu chuẩn. |
| **Thao tác phức tạp khi dùng GitHub trên điện thoại** | Giao diện di động thu gọn nút chức năng và dễ lệch định dạng Markdown. Nhóm đã kiểm tra tệp trên máy trước và dùng thẻ `Preview` để rà soát lỗi hiển thị trước khi bấm `Commit changes`. |

## 5. Sử dụng AI

- **Công cụ sử dụng:** Nhóm sử dụng **Gemini (Google)** và **ChatGPT (OpenAI)** làm trợ lý hỗ trợ trong quá trình thực hành.
- **Phạm vi hỗ trợ:** AI được dùng để gợi ý các góc độ phản biện cho Câu hỏi 2 (*tương quan và nhân quả, biến nhiễu, sai số tự báo cáo*), giải thích ý nghĩa các cột dữ liệu của UCI Student Performance, hướng dẫn thao tác GitHub trên điện thoại và định dạng bảng biểu Markdown.
- **Cam kết kiểm chứng:** Toàn bộ dữ liệu đầu vào từ UCI, mã nguồn phân tích, biểu đồ và nội dung trả lời 2 câu hỏi dẫn dắt đều do 5 thành viên trong nhóm trực tiếp thực hiện, đối chiếu và chịu trách nhiệm.
