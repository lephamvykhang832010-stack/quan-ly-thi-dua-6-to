# DỰ ÁN WEB APP – QUẢN LÝ ĐIỂM THI ĐUA 6 TỔ

## Có gì trong dự án?
- `index.html`: giao diện ứng dụng thi đua.
- `manifest.webmanifest`: thông tin để cài web app như ứng dụng.
- `sw.js`: lưu bộ giao diện vào bộ nhớ đệm để mở lại khi ngoại tuyến.
- `icons/`: biểu tượng ứng dụng.

## Quan trọng về dữ liệu
Ứng dụng lưu dữ liệu bằng localStorage của trình duyệt trên từng thiết bị.
- Dữ liệu không tự đồng bộ giữa máy tính và điện thoại.
- Xóa dữ liệu trang web/trình duyệt có thể làm mất dữ liệu đã lưu.
- Nên xuất CSV định kỳ để sao lưu.
- Chế độ ngoại tuyến hoạt động sau khi mở ứng dụng ít nhất một lần khi có Internet và service worker đã cài đặt thành công.
- Muốn nhiều người dùng chung dữ liệu ở nhiều thiết bị cần bổ sung máy chủ và cơ sở dữ liệu trực tuyến.

## Cách chạy thử trên máy tính
Không nên mở `index.html` bằng cách nhấp đúp nếu muốn thử chế độ PWA/offline, vì service worker cần localhost hoặc HTTPS.

Cách đơn giản:
1. Cài Node.js từ https://nodejs.org/ (chỉ cần cho bước chạy thử).
2. Mở Terminal/CMD trong thư mục dự án.
3. Chạy: `npx serve .`
4. Mở địa chỉ localhost được in ra (thường là http://localhost:3000).
5. Trên Chrome hoặc Edge, mở menu cài đặt trang và chọn Install app / Cài đặt ứng dụng.

## Cách đưa lên Internet bằng GitHub Pages
1. Tạo hoặc đăng nhập tài khoản GitHub tại https://github.com/.
2. Tạo repository mới, ví dụ `quan-ly-thi-dua-6-to`.
3. Chọn Public, sau đó Create repository.
4. Trong repository, chọn Add file > Upload files.
5. Tải lên TOÀN BỘ nội dung bên trong thư mục dự án (index.html, manifest.webmanifest, sw.js và thư mục icons), không tải file ZIP.
6. Chọn Commit changes.
7. Vào Settings > Pages.
8. Trong Build and deployment, chọn Deploy from a branch.
9. Branch chọn `main`, folder chọn `/ (root)`, bấm Save.
10. Chờ GitHub Pages triển khai; trang sẽ có dạng:
   `https://TEN-TAI-KHOAN.github.io/quan-ly-thi-dua-6-to/`
11. Mở đường dẫn đó bằng Chrome/Edge. Trên Windows, bấm biểu tượng Install trên thanh địa chỉ (nếu xuất hiện), hoặc vào menu trình duyệt > Apps > Install this site as an app.

## Cách dùng khi không có Wi-Fi
1. Mở URL web app khi có Internet lần đầu.
2. Đợi trang tải xong, mở lại trang một lần để trình duyệt đăng ký và lưu bộ giao diện.
3. Cài ứng dụng từ trình duyệt nếu muốn.
4. Tắt Wi-Fi và mở ứng dụng đã cài. Giao diện có thể hoạt động ngoại tuyến nhờ service worker.
5. Dữ liệu đã nhập nằm trên thiết bị/trình duyệt đó.

## Cập nhật ứng dụng
Khi có phiên bản mới, tải các tệp mới lên repository, commit thay đổi, sau đó mở lại web app khi có Internet để nhận bản cập nhật.
