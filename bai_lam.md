# BÀI LÀM – ĐÁNH GIÁ NĂNG LỰC FRONTEND (K24)

- **Mã đề:** 01
- **Họ tên:**
- **Lớp:**
- **Link repository:**
- **Hệ điều hành (Windows/macOS):**
- **Mã commit P2 đã nộp trước phút 90 (gõ `git log --oneline -1`):**
- **Phiên bản Node.js (gõ `node -v`):**

## 4.1. Giao diện danh sách sản phẩm

> Pha 1 – mức AI-0 (không dùng AI).

> Chấm trực tiếp trên mã nguồn thư mục officemart_admin. Đánh dấu `[x]` vào các mục đã làm để tự kiểm tra.

- [ ] 4.1.1. Bố cục trang
- [ ] 4.1.2. Bảng sản phẩm
- [ ] 4.1.3. Định dạng dữ liệu
- [ ] 4.1.4. Hiển thị trên điện thoại

## 4.2. Thêm, sửa, xoá sản phẩm qua API

> Pha 1 – mức AI-0 (không dùng AI).

> Chấm trực tiếp trên mã nguồn thư mục officemart_admin.

- [ ] 4.2.1. Tải danh sách
- [ ] 4.2.2. Form thêm sản phẩm
- [ ] 4.2.3. Gửi form
- [ ] 4.2.4. Sửa sản phẩm
- [ ] 4.2.5. Xoá sản phẩm

## 4.3. Tìm kiếm, lọc và phân trang

> Pha 2 – mức AI-2 (được dùng AI, ghi nhật ký ở Mục 4.3.5).

> Mục 4.3.1 đến 4.3.3 và ý c của Mục 4.3.4 chấm trực tiếp trên mã nguồn.

- [ ] 4.3.1. Tìm kiếm và lọc
- [ ] 4.3.2. Phân trang
- [ ] 4.3.3. Đồng bộ URL

### 4.3.4. Phản biện mã do AI sinh

#### a) Thao tác làm danh sách hiển thị sai

Các bước thao tác:

```text
1. Chạy API bằng `npm run api:cham` và mở trang danh sách.
2. Gõ `ban`, đợi request của từ khoá này được gửi.
3. Trước khi 2,5 giây trôi qua, đổi từ khoá thành `chuot`.
4. Chờ các request hoàn tất.

```

Kết quả hiển thị:

```text
Hook mẫu có thể kết thúc với danh sách của `ban`, dù ô tìm kiếm đang là `chuot`, vì response `ban` trả về trễ hơn.

```

Kết quả đúng:

```text
Danh sách phải là kết quả của từ khoá `chuot` và luôn khớp với từ khoá hiện tại trên ô tìm kiếm.

```

#### b) Vì sao hook hiển thị sai

Hook mẫu không huỷ request cũ và cũng không kiểm tra response có còn thuộc bộ tham số hiện tại không. Vì vậy response cũ có thể đến sau response mới rồi ghi đè danh sách mới bằng dữ liệu đã lỗi thời.

#### c) Hook đã sửa

> Chấm trực tiếp trên file src/hooks/useProductSearch.js và trang danh sách.

### 4.3.5. Nhật ký dùng AI (giữ – sửa – loại bỏ)

> Ghi ít nhất 2 lần dùng AI có ảnh hưởng đến mã nộp. Không dùng AI trong Pha 2 thì xoá bảng và ghi "Không sử dụng AI trong Pha 2".

| Lần | Câu lệnh chính gửi cho AI | Đoạn mã hoặc ý AI đưa ra (file) | Quyết định (giữ/sửa/loại bỏ) | Lý do | Bằng chứng kiểm chứng (chạy thử gì, kết quả) |
|---|---|---|---|---|---|
| 1 | “Hoàn thiện ứng dụng OfficeMart từ phần 4.1 đến 4.3.” | `src/components/ProductTable.jsx`, `src/components/ProductRow.jsx`, `src/components/ProductForm.jsx`, `src/App.css` — cấu trúc bảng, định dạng sản phẩm, form và bố cục responsive | Giữ, có điều chỉnh | Tách bảng và dòng thành component riêng, dùng `data-testid` theo đề; CSS chuyển từng dòng thành thẻ trên màn hình nhỏ. | Đã đối chiếu mã với danh sách testid và breakpoint 767px/380px. Chưa chạy giao diện vì thư mục chưa có `node_modules`; cần chạy `npm install`, sau đó kiểm tra ở desktop và 375px. |
| 2 | “Làm tiếp” (sau khi xác nhận có thể dùng AI cho đề mẫu) | `src/hooks/useProductSearch.js`, `src/App.jsx` — debounce URL 400 ms, phân trang URL, hủy request bằng `AbortController`, chuẩn hóa trang sai | Giữ, có điều chỉnh | Chỉ chấp nhận dữ liệu có khóa tham số hiện tại, huỷ request khi tham số đổi, đồng thời xử lý trang nhỏ hơn 1 và trang vượt tổng số trang. | Đã rà soát luồng `ban` trả chậm và `chuot` trả nhanh trong mã hook. Chưa chạy `npm run api:cham` vì thiếu `node_modules`; cần thực hiện thao tác trong 4.3.4(a) để xác nhận trên trình duyệt. |

## Ghi chú (không tính điểm)

`page` không phải số nguyên dương (ví dụ `-3`) được chuẩn hóa thành trang 1 và URL được cập nhật. Trang lớn hơn tổng số trang (ví dụ `999`) được đưa về trang cuối sau khi API trả tổng số kết quả. Từ khoá chỉ có khoảng trắng được trim trước khi đưa vào URL và gọi API.

