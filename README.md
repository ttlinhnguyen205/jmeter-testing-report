# Lab – Apache JMeter Testing using GitHub Codespaces

## 1. Giới thiệu

Trong bài thực hành này, sinh viên nghiên cứu công cụ kiểm thử hiệu năng **Apache JMeter** và triển khai môi trường làm việc trên **GitHub Codespaces**. Mục tiêu của bài thực hành là tìm hiểu quy trình tạo Test Plan, thực hiện kiểm thử tải cơ bản bằng command line và phân tích báo cáo HTML do JMeter sinh ra.

Apache JMeter là công cụ mã nguồn mở phổ biến dùng để thực hiện **Performance Testing**, **Load Testing** và đánh giá khả năng phản hồi của hệ thống thông qua việc mô phỏng nhiều request gửi tới server.


## 2. Môi trường và công cụ sử dụng

### 2.1 Môi trường thực hiện

* GitHub Repository
* GitHub Codespaces
* Ubuntu Linux Environment
* Java OpenJDK 17
* Apache JMeter 5.6.3

### 2.2 Môi trường kiểm thử

| Thành phần       | Giá trị             |
| ---------------- | ------------------- |
| Công cụ kiểm thử | Apache JMeter 5.6.3 |
| Môi trường chạy  | GitHub Codespaces   |
| Hệ điều hành     | Ubuntu Linux        |
| Website kiểm thử | https://example.com |
| Kiểu kiểm thử    | Load Testing        |
| Phương thức      | GET                 |
| Protocol         | HTTPS               |
| Endpoint         | /                   |

### 2.3 Cấu trúc thư mục project

```text
jmeter-tests/        → chứa file Test Plan (.jmx)
results/             → chứa file kết quả và HTML report
screenshots/         → ảnh chụp kết quả thực nghiệm
README.md            → báo cáo bài thực hành
```


## 3. Quá trình thực hiện

### 3.1 Cài đặt Java

Apache JMeter yêu cầu môi trường Java Runtime để hoạt động.

Tiến hành cài đặt Java OpenJDK:

```bash
sudo apt update
sudo apt install -y openjdk-17-jdk
java -version
```

Sau khi cài đặt hoàn tất, kiểm tra version để đảm bảo Java hoạt động bình thường trên GitHub Codespaces.

### 3.2 Cài đặt Apache JMeter

Tải Apache JMeter từ website chính thức và giải nén:

```bash
wget https://dlcdn.apache.org/jmeter/binaries/apache-jmeter-5.6.3.tgz

tar -xvzf apache-jmeter-5.6.3.tgz

mv apache-jmeter-5.6.3 jmeter
```

Kiểm tra cài đặt:

```bash
./jmeter/bin/jmeter -v
```

### 3.3 Tạo Test Plan

File kiểm thử được lưu tại:

```text
jmeter-tests/test-google.jmx
```

Bài kiểm thử sử dụng **HTTP GET Request** gửi tới:

```text
https://example.com
```

Thông số cấu hình:

* Number of Threads (Users): **20**
* Ramp-up Time: **10 giây**
* Loop Count: **20**
* Protocol: **HTTPS**
* Method: **GET**

Mục tiêu của cấu hình này là mô phỏng nhiều request được gửi liên tục trong khoảng thời gian ngắn để quan sát hiệu năng phản hồi của hệ thống.

### 3.4 Chạy kiểm thử

JMeter được chạy ở chế độ **Non-GUI Mode** để phù hợp với môi trường GitHub Codespaces.

Lệnh thực thi:

```bash
./jmeter/bin/jmeter -n \
-t jmeter-tests/test-google.jmx \
-l results/result.jtl \
-e -o results/html-report
```

Sau khi hoàn thành, JMeter sinh ra:

* `result.jtl` : file lưu dữ liệu thực nghiệm
* `html-report/` : báo cáo HTML tự động


## 4. Nội dung đã học về JMeter

### 4.1 Test Plan

Test Plan là thành phần gốc của Apache JMeter dùng để quản lý toàn bộ kịch bản kiểm thử.

Trong bài thực hành này, Test Plan bao gồm cấu hình Thread Group, HTTP Request và cơ chế xuất HTML Report phục vụ quá trình thu thập và phân tích dữ liệu kiểm thử.

### 4.2 Thread Group

Thread Group được dùng để mô phỏng người dùng ảo gửi request đồng thời tới hệ thống.

Trong bài thực hành, Thread Group được cấu hình với:

* Number of Threads (Users): **20**
* Ramp-up Time: **10 giây**
* Loop Count: **20**

Thiết lập này cho phép tạo tải kiểm thử gồm nhiều request liên tục nhằm đánh giá khả năng phản hồi của hệ thống.

### 4.3 HTTP Request

HTTP Request được sử dụng để gửi request kiểm thử tới endpoint:

```text
https://example.com
```

Thông số cấu hình:

* Method: **GET**
* Protocol: **HTTPS**

HTTP Request chịu trách nhiệm gửi request tới server và nhận response để phục vụ quá trình đánh giá hiệu năng.

### 4.4 HTML Report và Dashboard

Apache JMeter hỗ trợ sinh HTML Report giúp trực quan hóa kết quả kiểm thử.

Trong bài thực hành, HTML Report được sử dụng để theo dõi:

* Dashboard tổng quan
* Statistics
* Response Time
* Transactions Per Second
* Terminal Output

Các thành phần này hỗ trợ phân tích hiệu năng hệ thống một cách trực quan và thuận tiện hơn.


## 5. Kết quả kiểm thử

### 5.1 Dashboard tổng quan

![Dashboard](screenshots/dashboard.png)

Dashboard hiển thị các thông số tổng quan của bài kiểm thử như APDEX Score, số lượng request, response time trung bình, throughput và tỷ lệ lỗi.

Kết quả cho thấy bài test hoạt động ổn định và toàn bộ request được thực hiện thành công.

### 5.2 Statistics

![Statistics](screenshots/statistics.png)

Kết quả thống kê thu được:

* Total Samples: **400**
* Error Rate: **0.00%**
* Average Response Time: **≈ 21 ms**
* Minimum Response Time: **11 ms**
* Maximum Response Time: **427 ms**
* Throughput: **≈ 41 requests/second**

#### Phân tích kết quả Statistics

Trong quá trình thực hiện kiểm thử, hệ thống đã xử lý thành công **400 requests** mà không xuất hiện lỗi.

**Error Rate = 0.00%** cho thấy toàn bộ request đều được server phản hồi thành công.

**Average Response Time ≈ 21 ms** phản ánh thời gian phản hồi thấp trong môi trường thử nghiệm, cho thấy hệ thống đáp ứng nhanh với lượng tải được thiết lập.

Ngoài ra, **Throughput khoảng 41 requests/second** cho thấy hệ thống có khả năng xử lý request ổn định trong quá trình thực hiện bài kiểm thử.

### 5.3 Response Times Over Time

![Response Time](screenshots/response_time.png)

Biểu đồ **Response Times Over Time** dùng để theo dõi sự thay đổi của thời gian phản hồi theo thời gian thực thi bài kiểm thử.

Do bài test được cấu hình chạy trong thời gian ngắn nên JMeter gom dữ liệu theo granularity 1 phút, dẫn tới số lượng điểm dữ liệu hạn chế. Tuy nhiên, biểu đồ vẫn phản ánh được xu hướng response time ổn định trong suốt quá trình chạy test.

### 5.4 Transactions Per Second

![Transactions Per Second](screenshots/transactions_per_second.png)

Biểu đồ **Transactions Per Second** mô tả số lượng transaction được xử lý theo thời gian.

Kết quả cho thấy hệ thống duy trì được tốc độ xử lý transaction ổn định trong điều kiện tải được thiết lập.

### 5.5 Terminal Output

![Terminal Output](screenshots/terminal.png)

Terminal Output xác nhận quá trình chạy JMeter đã hoàn thành thành công.

Một số thông số đáng chú ý:

* Tổng số requests: **400**
* Throughput: **≈ 40 requests/second**
* Average Response Time: **≈ 21 ms**
* Error Count: **0**

Kết quả này phù hợp với dữ liệu hiển thị trong HTML Report.

## 6. Nhận xét và đánh giá

Thông qua bài thực hành có thể rút ra một số nhận xét:

* Apache JMeter hỗ trợ hiệu quả cho việc kiểm thử hiệu năng thông qua cơ chế mô phỏng nhiều request đồng thời.
* Chế độ **Non-GUI Mode** phù hợp với môi trường cloud development như GitHub Codespaces.
* Báo cáo HTML của JMeter cung cấp nhiều thông tin hữu ích như APDEX, Statistics, Throughput và Response Time.
* Trong bài thực nghiệm, hệ thống phản hồi tốt với thời gian phản hồi thấp và tỷ lệ lỗi bằng 0.

Tuy nhiên, bài kiểm thử hiện tại mới ở mức cơ bản với thời gian chạy tương đối ngắn.

Để đánh giá sâu hơn có thể tăng:

* số lượng thread (users)
* thời gian chạy test
* workload mô phỏng
* stress/load testing phức tạp hơn


## 7. Kết luận

Qua bài thực hành, sinh viên đã thực hiện thành công việc cài đặt và sử dụng Apache JMeter trên GitHub Codespaces, xây dựng Test Plan, chạy kiểm thử bằng command line và phân tích báo cáo kết quả.

Bài thực hành giúp làm quen với quy trình kiểm thử hiệu năng cơ bản và tạo nền tảng cho các bài toán **Load Testing** và **Performance Analysis** trong các dự án thực tế.


## 8. Tài liệu tham khảo

1. Video hướng dẫn JMeter do giảng viên cung cấp:
   https://www.youtube.com/watch?v=NTyY8wKSvik

2. Apache JMeter Official Documentation:
   https://jmeter.apache.org/

3. Apache JMeter User Manual:
   https://jmeter.apache.org/usermanual/index.html
