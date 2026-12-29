# Bài 1: Đỏ đúng lý do hay sai lý do

Họ tên: ...
Lớp: CNTT3

Hà viết năm bản nháp test cho Task 1 của plan "tìm kiếm và lọc" (hàm `foldText(text)` trong `src/utils/text.js`, chưa có code). Các bản nháp nằm ở `todo-api/draft-tests/`. Đề và tiêu chí: `todo-api/docs/specs/search-and-filter.md` (tiêu chí 2 đến 6), Task 1 trong `todo-api/docs/plans/search-and-filter.md`.

**Chạy từng tệp** (đứng trong thư mục `todo-api`, Git Bash hoặc PowerShell):

```
node --test draft-tests/a-lowercase.test.js
node ../check.mjs red draft-tests/a-lowercase.test.js
```

Làm tương tự với `b-letter-d`, `c-real-titles`, `d-spaces`, `e-no-diacritics`.

## Phần A. Ghi kết quả trước khi sửa, rồi sửa

Cột "Trước khi sửa" ghi đúng một trong ba cụm: `Đỏ đúng lý do`, `Đỏ sai lý do`, `Xanh khi chưa có code`.
Cột "Dòng lỗi hoặc dấu hiệu" chép dòng lỗi thật (ví dụ `Cannot find module ...`) hoặc điều bạn thấy (ví dụ `pass 2` khi chưa có code).
Cột cuối trả lời câu của buổi 11: sau khi sửa, code `foldText` sai chỗ nào thì test này đỏ?

| Tệp | Trước khi sửa | Dòng lỗi hoặc dấu hiệu | Đã sửa gì | Code sai chỗ nào thì test này đỏ |
|---|---|---|---|---|
| a-lowercase | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | giữ nguyên | Khi `foldText` không đổi chữ hoa thành chữ thường, không bỏ dấu tiếng Việt, không đổi `Đ` thành `d`, hoặc xử lý sai chuỗi rỗng `""` (không trả về `""`). |
| b-letter-d | Đỏ sai lý do | `SyntaxError: missing ) after argument list` | Thêm dấu `)` bị thiếu ở cuối lời gọi `assert.equal(...)` trong test đầu (dòng 7). | Khi `foldText` không đổi `Đ`/`đ` thành `d` (chỉ `normalize('NFD')` mà quên thay riêng `đ`/`Đ`), hoặc không đổi chữ hoa thành chữ thường / không bỏ dấu. |
| c-real-titles | Đỏ sai lý do | `Cannot find module '../data/task.json'` | Sửa `require('../data/task.json')` thành `require('../data/tasks.json')` (dòng 4). | Khi `foldText` không đổi chữ hoa thành chữ thường, không bỏ dấu tiếng Việt (tiêu chí 2, 3), hoặc không đổi `Đ` thành `d` (tiêu chí 4) trên tên việc thật. |
| d-spaces | Xanh khi chưa có code | `pass 2` khi chưa có `src/utils/text.js` (test gọi `cleanTitle` có sẵn trong `../src/utils/input` thay vì `foldText`) | Đổi import sang `const { foldText } = require('../src/utils/text')`, sửa hai test gọi `foldText` với kết quả mong đợi `'dang nhap'` và `''`. | Khi `foldText` không cắt khoảng trắng đầu/cuối, không gộp nhiều khoảng trắng liên tiếp ở giữa thành một dấu cách, không trả về `""` cho chuỗi chỉ có khoảng trắng (ví dụ trả `null` hoặc giữ nguyên `'   '`), hoặc không xử lý chữ thường/dấu/`đ`. |
| e-no-diacritics | Đỏ đúng lý do | `Cannot find module '../src/utils/text'` | Thay `console.log(result)` ở test 1 bằng `assert.equal(foldText('Sửa lỗi đăng nhập'), 'sua loi dang nhap')`; thay `assert.ok(...)` ở test 2 bằng `assert.equal(foldText('VIẾT HƯỚNG DẪN'), 'viet huong dan')`. | Khi `foldText` không bỏ dấu tiếng Việt (tiêu chí 3), không đổi chữ hoa có dấu thành chữ thường không dấu (tiêu chí 2), hoặc không đổi `đ` thành `d`. |

Tệp nào đã đúng thì cột "Đã sửa gì" ghi `giữ nguyên`.

## Phần B. Một câu

Tệp `e-no-diacritics` đỏ đúng lý do. Vì sao vẫn phải sửa? Vì lúc chưa có `src/utils/text.js`, lỗi xảy ra ngay ở dòng `require` nên thân test chưa từng chạy; khi có code rồi thì test 1 không có `assert` (chỉ `console.log`) còn test 2 chỉ dùng `assert.ok(...)` nên sẽ luôn xanh dù `foldText` trả về kết quả sai (miễn khác rỗng/falsy).

## Tự kiểm trước khi nộp

- [x] Không tạo `src/utils/text.js` (bài này chỉ sửa test, code là việc của agent ở buổi sau).
- [x] Không xóa test nào trong năm tệp; không dùng `skip`, `todo`, `only`.
- [x] Đứng trong thư mục `ex1`, chạy `node check-ex1.mjs`: mọi dòng là `Đạt`.
