# Yêu cầu cho lệnh `rename`

Họ tên: ...
Lớp: ...

Nhiệm vụ: viết khung bốn phần cho lệnh mới `rename`, dựa trên `HOP_DONG.md` (hợp đồng app hiện tại) và đề bài bên dưới. Việc giao cho agent làm ở Chặng 5 chứ không phải yêu cầu bạn tự sửa mã.

## Việc cần làm (đề bài)

Thêm lệnh `rename <số> <tên mới>`: đổi tên một việc đã có.

- Làm được: in `Đã đổi tên #<số>: <tên cũ> -> <tên mới>`. Khi `list`, việc đó hiện tên mới.
- Số của việc và trạng thái xong / chưa xong giữ nguyên. Việc khác không bị đụng tới.
- Tên mới có thể gồm nhiều từ, kể cả khi gõ không có dấu nháy (ví dụ `node todo.js rename 1 Gửi lịch demo` thì tên mới là `Gửi lịch demo`).
- Không làm được thì in **một dòng** nêu lý do, thoát với mã 1 và giữ nguyên dữ liệu. Có bốn trường hợp: số không hợp lệ (ví dụ `abc`), số không có trong danh sách (ví dụ `99`), thiếu tên mới, tên mới chỉ có khoảng trắng.
- Ba lệnh cũ `add`, `list`, `done` phải chạy y như trước.
- Chỉ sửa `todo.js`. Không cài gói npm, không đổi cách lưu của `todos.json`.

## Khung của bạn

Giữ đúng bốn nhãn đầu dòng. Tiêu chí hoàn thành 5 đến 7 gạch; mỗi gạch là một lệnh cụ thể cộng kết quả mong đợi.

```text
Mục tiêu: Thêm lệnh `rename <số> <tên mới>` để đổi tên một việc đã có.
Bối cảnh: Dự án chạy bằng `node todo.js`; hiện có các lệnh `add`, `list`, `done`. Dữ liệu được lưu trong `todos.json` cùng thư mục với `todo.js`. Hãy dựa vào đề bài trong tệp này và hợp đồng `HOP_DONG.md`.
Ràng buộc: Chỉ sửa `todo.js`; không cài gói npm, không đổi cách lưu `todos.json`. Giữ nguyên số, trạng thái của việc được đổi tên, các việc khác và cách hoạt động của `add`, `list`, `done`.
Tiêu chí hoàn thành:
- `node todo.js rename 2 "Gửi lịch demo cho khách"` in `Đã đổi tên #2: Gửi lịch demo -> Gửi lịch demo cho khách`.
- `node todo.js list` hiển thị `#1 [x] Đặt phòng họp` và `#2 [ ] Gửi lịch demo cho khách` sau khi đổi tên; số và trạng thái được giữ nguyên.
- `node todo.js rename 2 Gửi lịch demo mới` in `Đã đổi tên #2: Gửi lịch demo cho khách -> Gửi lịch demo mới`.
- `node todo.js rename abc X` in một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
- `node todo.js rename 99 X` in một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
- `node todo.js rename 1` và `node todo.js rename 1 "   "` mỗi lệnh in một dòng lý do, thoát mã 1 và giữ nguyên dữ liệu.
- `node todo.js add "Việc cũ"`, `node todo.js done 3` và `node todo.js list` vẫn chạy như trước; việc #3 được thêm rồi hiển thị ở trạng thái `[x]`.
```

## Tự kiểm

- [ ] Chạy `node kiem_khung.js YEU_CAU.md 5 7`: mọi dòng phải là `ĐẠT` (công cụ chỉ kiểm hình thức).
- [ ] Mục tiêu chỉ một việc.
- [ ] Bối cảnh cho agent biết tệp nào, lệnh nào đang có, dữ liệu lưu ở đâu.
- [ ] Ràng buộc nêu rõ cái gì không được đụng tới.
- [ ] Mỗi tiêu chí là một lệnh gõ được cộng kết quả mong đợi, không có chữ "chạy được", "không lỗi" trống trơn.
- [ ] Có trường hợp thành công, bốn trường hợp lỗi và lệnh cũ.
