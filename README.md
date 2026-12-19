# Nhóm 6 — Đề 6: Phân tích Kết quả Học tập (UCI Student Performance)

Dự án này khai thác bộ dữ liệu **UCI Student Performance** nhằm phân tích mối liên hệ giữa thói quen tự học, tỷ lệ vắng mặt với kết quả điểm cuối kỳ của học sinh, đồng thời đánh giá những lưu ý quan trọng khi rút ra kết luận từ dữ liệu.

## Research questions (Câu hỏi dẫn dắt)

1. Thời gian tự học, số buổi vắng liên quan thế nào đến điểm cuối kỳ?
2. Cần thận trọng gì khi kết luận?

## Data source and permission (Nguồn dữ liệu và quyền sử dụng)

* **Bộ dữ liệu (Dataset):** [UCI Student Performance Dataset](https://uci.edu) (UCI Machine Learning Repository)
* **Giấy phép / Quyền sử dụng:** Dữ liệu công khai phục vụ mục đích học thuật, nghiên cứu và giảng dạy.

## Main results (Kết quả chính)

* **Tác động của thời gian tự học & số buổi vắng (Trả lời câu hỏi 1):**
  * **Thời gian tự học (`studytime`):** Có mối tương quan thuận mức độ vừa phải với điểm cuối kỳ (`G3`). Nhóm học sinh duy trì thời gian tự học đều đặn hàng tuần thường có mức điểm trung bình cao hơn và ít bị điểm liệt hơn.
  * **Số buổi vắng (`absences`):** Có mối tương quan nghịch với điểm số; việc nghỉ học quá nhiều làm giảm đáng kể khả năng đạt điểm cao ở kỳ thi cuối kỳ, tuy nhiên một số trường hợp vắng ít vẫn đạt điểm thấp do thiếu nền tảng kiến thức trước đó.
* **Những điểm cần thận trọng khi kết luận (Trả lời câu hỏi 2):**
  * **Tương quan không đồng nghĩa với nhân quả (Correlation $\neq$ Causation):** Không thể kết luận máy móc rằng chỉ cần tăng giờ tự học hoặc đi học đầy đủ là chắc chắn đạt điểm cao, vì điểm cuối kỳ (`G3`) chịu chi phối mạnh bởi nhiều biến nhiễu khác như điểm các kỳ trước (`G1`, `G2`), trình độ học vấn của phụ huynh, việc học thêm và sức khỏe.
  * **Giới hạn của mẫu dữ liệu:** Dữ liệu được khảo sát tại 2 trường trung học ở Bồ Đào Nha nên mang tính đặc thù khu vực, không thể khái quát hóa cho mọi môi trường giáo dục; đồng thời biến *thời gian tự học* mang tính tự khai báo nên có thể tồn tại sai số chủ quan.

## Run from beginning (Hướng dẫn chạy từ đầu)

1. Sao chép (Clone) kho lưu trữ này về máy hoặc tải toàn bộ dự án dưới dạng tệp nén ZIP.
2. Đảm bảo môi trường đã cài đặt **Python 3.x** và **Jupyter Notebook** (hoặc **Google Colab**).
3. Cài đặt các thư viện cần thiết: `pip install pandas numpy matplotlib seaborn scikit-learn`
4. Mở tệp mã nguồn phân tích (`.ipynb`) và chọn **Run All** để tái lập toàn bộ quá trình làm sạch dữ liệu, vẽ biểu đồ trực quan và kiểm định kết quả.

## Team responsibility (Phân công nhiệm vụ nhóm)

* **Phạm Nguyễn Thành An (Nhóm trưởng):** Lập kế hoạch dự án, điều phối công việc, tổ chức cấu trúc kho lưu trữ `Group06` và kiểm tra kết quả cuối cùng.
* **Nguyễn Thanh Tùng:** Thu thập dữ liệu **UCI Student Performance**, làm sạch dữ liệu, xử lý giá trị thiếu/ngoại lai và xuất tệp dữ liệu sạch.
* **Đỗ Đức Anh:** Phân tích dữ liệu khám phá (EDA), thống kê mối tương quan giữa `studytime`, `absences` với điểm cuối kỳ (`G3`).
* **Nguyễn Hoàng Long:** Xây dựng mã nguồn phân tích, kiểm định mô hình và đánh giá các yếu tố nhiễu ảnh hưởng đến kết luận.
* **Minh Quân:** Trực quan hóa biểu đồ, soạn thảo tài liệu `README.md` và tổng hợp báo cáo `MINH_CHUNG_LAM_VIEC_NHOM.md`.

## AI use (Sử dụng công cụ AI)

* Nhóm sử dụng công cụ AI (**Gemini / ChatGPT**) để hỗ trợ gợi ý hướng phân tích cho 2 câu hỏi dẫn dắt của Đề 6, gỡ lỗi cú pháp vẽ biểu đồ Python và định dạng tài liệu Markdown. Toàn bộ dữ liệu, mã nguồn và lập luận kết luận đều được 5 thành viên trực tiếp thực hiện và kiểm chứng.
