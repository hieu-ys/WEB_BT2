# BÀI TẬP 2:
NGÀY GIAO: 19/10/2025
==============================
DEADLINE: 26/10/2025
==============================
1. Sử dụng github để ghi lại quá trình làm, tạo repo mới, để truy cập public, edit file `readme.md`:
   chụp ảnh màn hình (CTRL+Prtsc) lúc đang làm, paste vào file `readme.md`, thêm mô tả cho ảnh.
2. NỘI DUNG BÀI TẬP:
2.1. Cài đặt Apache web server:
- Vô hiệu hoá IIS: nếu iis đang chạy thì mở cmd quyền admin để chạy lệnh: iisreset /stop
- Download apache server, giải nén ra ổ D, cấu hình các file:
  + D:\Apache24\conf\httpd.conf
  + D:Apache24\conf\extra\httpd-vhosts.conf
  để tạo website với domain: fullname.com
  code web sẽ đặt tại thư mục: `D:\Apache24\fullname` (fullname ko dấu, liền nhau)
- sử dụng file `c:\WINDOWS\SYSTEM32\Drivers\etc\hosts` để fake ip 127.0.0.1 cho domain này
  ví dụ sv tên là: `Đỗ Duy Cốp` thì tạo website với domain là fullname ko dấu, liền nhau: `doduycop.com`
- thao tác dòng lệnh trên file `D:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache.
2.2. Cài đặt nodejs và nodered => Dùng làm backend:
- Cài đặt nodejs:
  + download file `https://nodejs.org/dist/v20.19.5/node-v20.19.5-x64.msi`  (đây ko phải bản mới nhất, nhưng ổn định)
  + cài đặt vào thư mục `D:\nodejs`
- Cài đặt nodered:
  + chạy cmd, vào thư mục `D:\nodejs`, chạy lệnh `npm install -g --unsafe-perm node-red --prefix "D:\nodejs\nodered"`
  + download file: https://nssm.cc/release/nssm-2.24.zip
    giải nén được file nssm.exe
    copy nssm.exe vào thư mục `D:\nodejs\nodered\`
  + tạo file "D:\nodejs\nodered\run-nodered.cmd" với nội dung (5 dòng sau):
@echo off
REM fix path
set PATH=D:\nodejs;%PATH%
REM Run Node-RED
node "D:\nodejs\nodered\node_modules\node-red\red.js" -u "D:\nodejs\nodered\work" %*
  + mở cmd, chuyển đến thư mục: `D:\nodejs\nodered`
  + cài đặt service `a1-nodered` bằng lệnh: nssm.exe install a1-nodered "D:\nodejs\nodered\run-nodered.cmd"
  + chạy service `a1-nodered` bằng lệnh: `nssm start a1-nodered`
2.3. Tạo csdl tuỳ ý trên mssql (sql server 2022), nhớ các thông số kết nối: ip, port, username, password, db_name, table_name
2.4. Cài đặt thư viện trên nodered:
- truy cập giao diện nodered bằng url: http://localhost:1880
- cài đặt các thư viện: node-red-contrib-mssql-plus, node-red-node-mysql, node-red-contrib-telegrambot, node-red-contrib-moment, node-red-contrib-influxdb, node-red-contrib-duckdns, node-red-contrib-cron-plus
- Sửa file `D:\nodejs\nodered\work\settings.js` : 
  tìm đến chỗ adminAuth, bỏ comment # ở đầu dòng (8 dòng), thay chuỗi mã hoá mật khẩu bằng chuỗi mới
    adminAuth: {
        type: "credentials",
        users: [{
            username: "admin",
            password: "chuỗi_mã_hoá_mật_khẩu",
            permissions: "*"
        }]
    },   
   với mã hoá mật khẩu có thể thiết lập bằng tool: https://tms.tnut.edu.vn/pw.php
- chạy lại nodered bằng cách: mở cmd, vào thư mục `D:\nodejs\nodered` và chạy lệnh `	`
  khi đó nodered sẽ yêu cầu nhập mật khẩu mới vào được giao diện cho admin tại: http://localhost:1880
2.5. tạo api back-end bằng nodered:
- tại flow1 trên nodered, sử dụng node `http in` và `http response` để tạo api
- thêm node `MSSQL` để truy vấn tới cơ sở dữ liệu
- logic flow sẽ gồm 4 node theo thứ tự sau (thứ tự nối dây): 
  1. http in  : dùng GET cho đơn giản, URL đặt tuỳ ý, ví dụ: /timkiem
  2. function : để tiền xử lý dữ liệu gửi đến
  3. MSSQL: để truy vấn dữ liệu tới CSDL, nhận tham số từ node tiền xử lý
  4. http response: để phản hồi dữ liệu về client: Status Code=200, Header add : Content-Type = application/json
  có thể thêm node `debug` để quan sát giá trị trung gian.
- test api thông qua trình duyệt, ví dụ: http://localhost:1880/timkiem?q=thị
2.6. Tạo giao diện front-end:
- html form gồm các file : index.html, fullname.js, fullname.css
  cả 3 file này đặt trong thư mục: `D:\Apache24\fullname`
  nhớ thay fullname là tên của bạn, viết liền, ko dấu, chữ thường, vd tên là Đỗ Duy Cốp thì fullname là `doduycop`
  khi đó 3 file sẽ là: index.html, doduycop.js và doduycop.css
- index.html và fullname.css: trang trí tuỳ ý, có dấu ấn cá nhân, có form nhập được thông tin.
- fullname.js: lấy dữ liệu trên form, gửi đến api nodered đã làm ở bước 2.5, nhận về json, dùng json trả về để tạo giao diện phù hợp với kết quả truy vấn của bạn.
2.7. Nhận xét bài làm của mình:
- đã hiểu quá trình cài đặt các phần mềm và các thư viện như nào?
- đã hiểu cách sử dụng nodered để tạo api back-end như nào?
- đã hiểu cách frond-end tương tác với back-end ra sao?
====================================================================================================

# BÀI LÀM:
1. BƯỚC 1: Cài đặt Apache web server
   - Vô hiệu hóa IIS trên cmd admin:
  <img width="1233" height="982" alt="image" src="https://github.com/user-attachments/assets/67a69656-01b7-44ad-b854-a391493eb1df" />
  - Dowload Apache server và giải nén ra ổ riêng:
    <img width="1913" height="858" alt="image" src="https://github.com/user-attachments/assets/fba9132e-451f-445f-8515-80497defeba5" />
    <img width="1335" height="733" alt="image" src="https://github.com/user-attachments/assets/06685a5f-95d1-41ee-aee5-01a8bcd074a4" />
- Cấu hình file G:\Apache24\conf\httpd.conf:
  <img width="337" height="122" alt="image" src="https://github.com/user-attachments/assets/85781924-cc0d-4456-8c35-1947a2a30e1c" />
  <img width="418" height="56" alt="image" src="https://github.com/user-attachments/assets/4e6dbbd4-f626-49bd-b58a-daf3f642116a" />
  
  Bỏ dấu "#" tại các dòng:
    LoadModule php_module "G:/PHP/php8apache2_4.dll"
    AddHandler application/x-httpd-php .php
    PHPIniDir "G:/PHP"

  Include conf/extra/httpd-vhosts.conf
  LoadModule rewrite_module modules/mod_rewrite.so
  LoadModule ssl_module modules/mod_ssl.so
  LoadModule headers_module modules/mod_headers.so
  
  DocumentRoot "G:/Apache24/htdocs"
<Directory "G:/Apache24/htdocs">
    Options Indexes FollowSymLinks
    AllowOverride All
    Require all granted
</Directory>

- Cấu hình file G:Apache24\conf\extra\httpd-vhosts.conf:
  <img width="976" height="605" alt="image" src="https://github.com/user-attachments/assets/e0b99291-dab6-4331-a2b3-1cff65a8a5da" />
- Cấu hình thêm file hosts:
  <img width="874" height="746" alt="image" src="https://github.com/user-attachments/assets/1d456c45-cc3a-4139-86be-2f048b26f8e8" />
- Tạo file web trong thư mục G:\Apache\phamtrunghieu:
  <img width="860" height="362" alt="image" src="https://github.com/user-attachments/assets/562fb594-e97c-48a0-b2ff-3d77c3137dde" />
- thao tác dòng lệnh trên file `G:\Apache24\bin\httpd.exe` với các tham số `-k install` và `-k start` để cài đặt và khởi động web server apache:
- Ta được kết quả như sau:
  <img width="818" height="666" alt="image" src="https://github.com/user-attachments/assets/8fd5d987-54ce-4958-8a12-fee896595a96" />
2. Cài Nodejs và Nodered làm backend:
  <img width="693" height="454" alt="image" src="https://github.com/user-attachments/assets/20eb4e0f-a171-4a2b-bb66-908160b05547" />

- Chuyển vào ổ chứa tệp nodejs:
  <img width="1008" height="514" alt="image" src="https://github.com/user-attachments/assets/08d48785-87d5-4d31-979b-52b92b6b2bd2" />
- Cài đặt Nodered:
  + Vào cmd chạy lệnh: G:\nodejs`, chạy lệnh `npm install -g --unsafe-perm node-red --prefix "G:\nodejs\nodered
  + Download file: https://nssm.cc/release/nssm-2.24.zip và giải nén file nssm.exe vào thư mục `D:\nodejs\nodered\`
<img width="1161" height="627" alt="image" src="https://github.com/user-attachments/assets/c137038a-48c3-4826-889a-1e77984f2312" />

  + tạo file "G:\nodejs\nodered\run-nodered.cmd" với nội dung (5 dòng sau):
    <img width="1083" height="290" alt="image" src="https://github.com/user-attachments/assets/b12f8aad-0eaf-4ce8-8d44-dbbb73186004" />
    
  + Mở cmd cài đặt và chạy service `a1-nodered`:
    <img width="698" height="168" alt="image" src="https://github.com/user-attachments/assets/6336df3f-3815-4255-acab-0bd5d8697e23" />
    <img width="634" height="242" alt="image" src="https://github.com/user-attachments/assets/c3c7bc33-123d-4cbb-8679-6cf49d46233a" />

3. Tạo SQL theo chủ đề riêng:
   <img width="423" height="502" alt="image" src="https://github.com/user-attachments/assets/3ca9cdeb-ebc8-478a-81e0-417103939f9c" />

4. Cài đặt thư viện trên nodered:
   - Truy cập (http://localhost:1880) để vào giao diện nodered và cài đặt các thư viện
     <img width="1647" height="1032" alt="image" src="https://github.com/user-attachments/assets/db928ce7-d385-4626-ae07-119957138458" />
   - Sửa file G:\nodejs\nodered\work\settings.js với mã hóa mật khẩu thiết lập bằng https://tms.tnut.edu.vn/pw.php
     <img width="959" height="327" alt="image" src="https://github.com/user-attachments/assets/7986ab9f-3a5f-4a7a-a43a-5d659f44e4c4" />
   - Reset lại nodered và vào lại, đăng nhập để truy cập với giao diện admin:
     <img width="517" height="147" alt="image" src="https://github.com/user-attachments/assets/4af047e9-9a68-4247-90a4-807ddeeb8615" />
     <img width="1622" height="876" alt="image" src="https://github.com/user-attachments/assets/6eecb315-a981-44c5-bca0-ef23632848ed" />
     
  5. tạo api back-end bằng nodered:
     - Tạo các httpin, function,Mssql, http respones đơn giản để test
       <img width="943" height="399" alt="image" src="https://github.com/user-attachments/assets/cfb48642-3913-431e-8910-d6a224e170a4" />

6. Tạo frontend và test api từ backend có trả tín hiệu về front không:
   <img width="1840" height="958" alt="image" src="https://github.com/user-attachments/assets/56b8499d-aa11-4429-9673-a0ab2d5a204b" />

7. Nhận xét bài làm của mình:
   - Vô hiệu hóa IIS trước khi cài đặt và sử dụng Apache
   - Cài đặt cấu hình các file trong Apache
   - Cài đặt được Nodejs và biết cách sử dụng nodered ( tạo flow bao gồm các httpin, function, mssql,httml respones)
   - Frontend tương tác với backend Node-RED thông qua các API HTTP. Khi người dùng nhập dữ liệu và nhấn gửi, JavaScript dùng fetch() để gửi yêu cầu POST đến Node-RED. Node-RED nhận dữ liệu qua node http in, xử lý bằng function, lưu vào SQL Server qua node MSSQL, rồi phản hồi bằng http response. Tương tự, frontend có thể gửi GET để lấy hoặc tra cứu dữ liệu, và Node-RED sẽ trả kết quả về dưới dạng JSON để hiển thị trên giao diện.

       









  









