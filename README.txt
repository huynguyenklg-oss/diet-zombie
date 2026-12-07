DIỆT ZOMBIE - by Huy Kun - ĐÓNG GÓI FILE .IPA (iOS) KHÔNG CẦN MAC
=================================================================

Cách làm: dùng GitHub Actions (máy Mac ảo miễn phí của GitHub) để build ra .ipa chưa ký,
rồi dùng Sideloadly hoặc AltStore để ký bằng Apple ID của mày và cài vào iPhone.

BƯỚC 1 - ĐƯA DỰ ÁN LÊN GITHUB
  1. Tạo repo mới trên github.com (để Private cũng được).
  2. Tải toàn bộ nội dung thư mục này lên repo, GIỮ NGUYÊN cấu trúc:
        www/index.html
        capacitor.config.json
        package.json
        .github/workflows/build-ipa.yml
     Nếu kéo thả không lên được thư mục ".github", dùng "Add file > Create new file",
     gõ tên  .github/workflows/build-ipa.yml  rồi dán nội dung file đó vào.

BƯỚC 2 - BUILD
  1. Vào tab "Actions" của repo > chọn "Build IPA" > bấm "Run workflow".
  2. Đợi khoảng 10-20 phút. Xong thì bấm vào lần chạy đó, kéo xuống mục "Artifacts",
     tải "DietZombie-ipa" về, giải nén ra file DietZombie.ipa.

BƯỚC 3 - CÀI VÀO IPHONE
  Sideloadly (https://sideloadly.io):
  1. Cài Sideloadly. Trên Windows cần iTunes và iCloud bản tải từ trang Apple (không dùng bản Microsoft Store).
  2. Cắm iPhone vào máy tính, bấm "Tin cậy" trên điện thoại.
  3. Kéo DietZombie.ipa vào Sideloadly, nhập Apple ID, bấm Start.
  4. Trên iPhone: Cài đặt > Cài đặt chung > VPN & Quản lý thiết bị > chọn Apple ID của mày > Tin cậy.
  5. Nếu iPhone yêu cầu: Cài đặt > Quyền riêng tư & Bảo mật > Chế độ nhà phát triển > Bật, rồi khởi động lại.

LƯU Ý:
  - Apple ID miễn phí: app hết hạn sau 7 ngày, phải cài lại. AltStore có thể tự làm mới cho mày.
    Tối đa khoảng 3 app cài kiểu này cùng lúc.
  - Không đưa lên App Store được bằng cách này (cần tài khoản Apple Developer trả phí và Mac hoặc build ký chính thức).
  - Bản iOS chơi offline. Bảng xếp hạng chung và thử thách ngày kiểu online không dùng được,
    game tự chuyển sang bảng điểm lưu trên máy.
  - Âm thanh game bị tắt khi công tắc gạt chuông (silent) của iPhone đang bật. Hãy bật chuông.
  - iPhone không hỗ trợ rung từ web, nên hiệu ứng rung khi bị cắn sẽ không chạy.
  - Khi sửa game: thay www/index.html bằng bản mới, commit, rồi chạy lại "Build IPA".
