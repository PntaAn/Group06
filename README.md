# Nhóm 6 - Phân tích Kết quả Học tập của Sinh viên (Student Performance Analysis)

Dự án này nghiên cứu bộ dữ liệu **Students Performance Dataset** nhằm phân tích mối liên hệ giữa thói quen học tập, tỷ lệ chuyên cần và các yếu tố cá nhân đến điểm số của học sinh/sinh viên.

## Research questions (Câu hỏi nghiên cứu)

1. Thời gian tự học hàng tuần ảnh hưởng như thế nào đến điểm trung bình (GPA) của học sinh/sinh viên?
2. Số buổi nghỉ học và sự hỗ trợ từ gia đình tác động ra sao đến kết quả học tập?

## Data source and permission (Nguồn dữ liệu và quyền sử dụng)

* **Bộ dữ liệu (Dataset):** [Students Performance Dataset (Kaggle)](https://kaggle.com)
* **Giấy phép / Quyền sử dụng:** Dữ liệu được chia sẻ công khai trên nền tảng Kaggle phục vụ cho mục đích học tập và nghiên cứu.

## Main results (Kết quả chính)

* **Thời gian học & Sự hỗ trợ:** Những học sinh/sinh viên dành nhiều thời gian tự học mỗi tuần và nhận được sự quan tâm, hỗ trợ tốt từ gia đình có xu hướng đạt điểm GPA cao hơn rõ rệt.
* **Tỷ lệ nghỉ học:** Số buổi vắng mặt có mối tương quan nghịch chặt chẽ với thành tích học tập (nghỉ học càng nhiều, điểm số càng giảm).
* **Mô hình dự đoán:** Các mô hình học máy (Machine Learning) có khả năng dự đoán và phân loại mức điểm của học sinh/sinh viên với độ chính xác cao dựa trên các đặc điểm hành vi và nhân khẩu học.

## Run from beginning (Hướng dẫn chạy từ đầu)

1. Sao chép (Clone) kho lưu trữ này về máy hoặc tải toàn bộ dự án dưới dạng tệp nén ZIP.
2. Đảm bảo máy tính đã cài đặt sẵn **Python 3.x** và **Jupyter Notebook** (hoặc sử dụng **Google Colab**).
3. Cài đặt các thư viện cần thiết bằng câu lệnh: `pip install pandas numpy matplotlib seaborn scikit-learn`
4. Mở tệp `notebooks/predicting-students-grades.ipynb` và chọn **Run All** để chạy lại toàn bộ quá trình làm sạch dữ liệu, vẽ biểu đồ trực quan và huấn luyện mô hình.

## Team responsibility (Phân công nhiệm vụ nhóm)

* **Phạm Nguyễn Thành An (Nhóm trưởng):** Lập kế hoạch dự án, điều phối công việc, tổ chức cấu trúc kho lưu trữ GitHub và kiểm tra lại toàn bộ mã nguồn cùng kết quả cuối cùng.
* **Nguyễn Thanh Tùng:** Thu thập dữ liệu từ Kaggle, làm sạch dữ liệu, xử lý các giá trị bị thiếu và tiền xử lý các đặc trưng (features).
* **Đỗ Đức Anh:** Thực hiện phân tích dữ liệu khám phá (EDA), thống kê mô tả và trực quan hóa dữ liệu (vẽ các biểu đồ phân tích).
* **Nguyễn Hoàng Long:** Xây dựng, huấn luyện và đánh giá độ chính xác của các mô hình học máy dự đoán điểm số.
* **Minh Quân:** Soạn thảo và định dạng tài liệu `README.md`, tổng hợp các kết quả nghiên cứu chính và chuẩn bị slide thuyết trình.

## AI use (Sử dụng công cụ AI)

* Các công cụ AI (như ChatGPT / Gemini) được sử dụng để hỗ trợ gợi ý câu hỏi nghiên cứu, gỡ lỗi mã nguồn vẽ biểu đồ Python và trình bày định dạng tài liệu `README.md`. Toàn bộ quá trình phân tích dữ liệu, chạy thử nghiệm mã nguồn và diễn giải kết quả cuối cùng đều do các thành viên trong nhóm trực tiếp kiểm tra và xác nhận.
