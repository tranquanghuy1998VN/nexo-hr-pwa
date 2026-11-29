NEXO HR PWA - GÓI KHỞI CHẠY

1. Nội dung
- index.html: màn hình khởi chạy NEXO HR
- manifest.webmanifest: khai báo ứng dụng cài đặt
- sw.js: cache vỏ PWA và biểu tượng
- icons/: biểu tượng 192px và 512px

2. URL Apps Script đang được cấu hình
https://script.google.com/macros/s/AKfycbwU85qWsLfqC6SG2v4xg64oG7OkGFM3EYyoE3KNOgdOaBTbjrH-EIB0X-JqtHPjmPqa/exec

3. Cách đưa PWA lên mạng
- Đưa toàn bộ nội dung thư mục này lên một static hosting có HTTPS (ví dụ GitHub Pages).
- Không đổi cấu trúc thư mục.
- Mở URL HTTPS của trang sau khi publish.
- Trên Android/Chrome: chọn Cài đặt ứng dụng / Add to Home Screen.
- Trên iPhone/Safari: Chia sẻ > Add to Home Screen.

4. Giới hạn quan trọng
Đây là PWA launcher (lớp cài đặt và mở hệ thống), KHÔNG phải bản chuyển đổi toàn bộ giao diện NEXO HR sang PWA.
Lý do: giao diện hiện tại gọi trực tiếp google.script.run. API này chỉ có trong HTML Service của Apps Script. Một PWA độc lập không có google.script.run. Muốn chuyển toàn bộ giao diện cần xây API backend có xác thực và xử lý CORS an toàn, sau đó thay các lời gọi giao diện theo từng module.
PWA shell chỉ cache trang khởi chạy, manifest và icon; không cache dữ liệu nhân sự, phiếu, hợp đồng hoặc thông tin đăng nhập.
Khi bấm Mở hệ thống, nghiệp vụ vẫn chạy tại Google Apps Script URL. PWA launcher không tự làm các tác vụ server nhanh hơn.
Không có chức năng chấm công ngoại tuyến.
