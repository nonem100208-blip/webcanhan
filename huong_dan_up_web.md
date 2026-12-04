# HƯỚNG DẪN ĐƯA WEBSITE LÊN TÊN MIỀN VANTIENKHANH.ID.VN

Để đưa trang web của bạn lên hoạt động công khai với tên miền `vantienkhanh.id.vn`, hãy thực hiện theo 3 bước cực kỳ đơn giản dưới đây.

---

## BƯỚC 1: Đưa mã nguồn lên mạng (Sử dụng Vercel - Miễn phí)
Bạn có thể đưa code lên trực tiếp từ máy tính của 
mình bằng lệnh Vercel CLI (đã có sẵn trên máy):

1. **Mở PowerShell/CMD** tại thư mục dự án `C:\web cá nhân`.
2. **Chạy lệnh sau**:
   ```bash
   npx vercel
   ```
3. **Các câu hỏi hiện ra, bạn chỉ cần trả lời như sau**:
   * *Set up and deploy “C:\web cá nhân”?* -> Nhập **Y** và ấn Enter.
   * *Which scope do you want to deploy to?* -> Ấn **Enter** (chọn tài khoản của bạn).
   * *Link to existing project?* -> Nhập **N** (để tạo dự án mới) và ấn Enter.
   * *What’s your project’s name?* -> Ấn **Enter** (hoặc đặt tên dự án tùy ý, ví dụ `vantienkhanh-profile`).
   * *In which directory is your code located?* -> Ấn **Enter** (chọn mặc định `./`).
   * *Want to modify these settings? (Build settings)* -> Nhập **N** và ấn Enter.
4. **Đăng nhập**: Nếu là lần đầu chạy Vercel, trình duyệt sẽ tự động mở ra trang đăng nhập. Bạn hãy chọn **Log in with GitHub** hoặc **Email** để đăng nhập tài khoản Vercel của bạn.
5. **Hoàn thành**: Đợi khoảng 10 giây, Vercel sẽ cung cấp cho bạn một đường dẫn dạng `https://vantienkhanh-profile.vercel.app`.

---

## BƯỚC 2: Cấu hình tên miền `vantienkhanh.id.vn` trên Vercel

1. Truy cập vào trang quản trị của Vercel: [https://vercel.com/dashboard](https://vercel.com/dashboard).
2. Nhấp vào dự án bạn vừa tạo (ví dụ: `vantienkhanh-profile`).
3. Đi tới **Settings** (Cài đặt) -> Chọn mục **Domains** (Tên miền) ở menu bên trái.
4. Nhập tên miền của bạn: `vantienkhanh.id.vn` vào ô nhập liệu rồi bấm **Add**.
5. Chọn tùy chọn đề xuất (recommend) của Vercel rồi bấm **Add** để lưu lại.

---

## BƯỚC 3: Trỏ DNS tại Mắt Bão về Vercel

Bây giờ, bạn chỉ cần cấu hình để khi người dùng gõ `vantienkhanh.id.vn` thì Mắt Bão sẽ dẫn tới máy chủ Vercel:

1. Đăng nhập vào trang quản trị dịch vụ của **Mắt Bão** (nơi bạn đăng ký tên miền).
2. Vào mục **Quản lý Tên miền** -> Chọn tên miền `vantienkhanh.id.vn`.
3. Tìm đến phần **Cấu hình DNS** (hoặc **Quản lý Bản ghi / Cấu hình Record**).
4. Thêm/chỉnh sửa 2 bản ghi (record) sau:

| Loại (Type) | Tên bản ghi (Host/Name) | Giá trị (Value/Address) |
| :--- | :--- | :--- |
| **A** | `@` *(hoặc để trống)* | `76.76.21.21` |
| **CNAME** | `www` | `cname.vercel-dns.com.` |

*Lưu ý: Sau khi lưu cấu hình tại Mắt Bão, có thể mất từ 5 phút đến tối đa 1 tiếng để hệ thống mạng toàn cầu cập nhật (mạng Vercel sẽ tự động cấp chứng chỉ bảo mật SSL HTTPS cho tên miền của bạn sau khi cập nhật thành công).*
