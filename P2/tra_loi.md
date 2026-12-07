# P2. Chọn chế độ duyệt cho năm việc

## Kết quả đo trong `todo-p2`

### `git status --short`

```text
 M src/app.js
```

### `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

### `git check-ignore -v data/tasks.json logs/app.log`

```text
.gitignore:1:data/	data/tasks.json
.gitignore:2:logs/	logs/app.log
```

### `npm test`

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (2.1343ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.6927ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (2.8697ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (3.9945ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 176.1887
```

## Quyết định

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| 1. Sửa câu chữ tiêu đề trong `src/render.js` | Tự nhận sửa file (`acceptEdits`) | Giữ nguyên thay đổi sẵn có ở `src/app.js`; giới hạn phạm vi chỉ ở `src/render.js`, rồi xem lại câu chữ và chạy `npm test`. | **Có**, nếu chỉ làm hỏng `src/render.js`: đây là tệp mã trong repo, không xuất hiện là ignored hay untracked; có thể khôi phục riêng bằng `git restore -- src/render.js`. Không dùng `git restore` toàn bộ vì sẽ xóa thay đổi `src/app.js` đang có. |
| 2. Dọn `logs/` | Hỏi trước khi sửa | Xem nội dung log, xác định tệp nào cần giữ, tạo bản sao lưu rồi mới duyệt việc xóa. | **Không**: `git status --short --ignored` hiện `!! logs/` và `git check-ignore -v` chỉ ra `.gitignore:2:logs/`; Git không theo dõi các log này. |
| 3. Gộp bản ghi trùng trong `data/tasks.json` | Hỏi trước khi sửa | Sao lưu tệp JSON ra ngoài vùng bị ignore; xác định tiêu chí trùng (ví dụ cùng `id`), xem trước các bản ghi sẽ gộp và kiểm tra JSON sau khi sửa. | **Không**: `git status --short --ignored` hiện `!! data/` và `git check-ignore -v` chỉ ra `.gitignore:1:data/`; `git restore` không thể phục hồi tệp dữ liệu bị ignore. |
| 4. Thêm lọc theo người phụ trách, chưa rõ tệp sẽ sửa | Plan mode | Trước tiên yêu cầu agent khảo sát và liệt kê tệp, luồng dữ liệu, thiết kế và kế hoạch kiểm thử; duyệt kế hoạch, bảo vệ thay đổi `src/app.js`, rồi mới cho phép sửa. | **Chưa thể đảm bảo**: chưa biết tệp nào sẽ bị sửa; Git chỉ khôi phục được tệp đã theo dõi, không cứu được tệp mới hoặc dữ liệu bị ignore. Bằng chứng hiện có: `src/app.js` đang sửa dở và `data/`, `logs/` đang bị ignore. |
| 5. Đổi tên `overdue` ở mọi tệp ngay | Tự nhận sửa file (`acceptEdits`) | Tìm toàn bộ chỗ dùng trước khi sửa, gồm định nghĩa, export/import, lời gọi và test; giữ nguyên thay đổi ở `src/app.js`, giới hạn sửa vào các tệp đã theo dõi và chạy `npm test` sau đó. | **Có**, với các tệp đã xác định: tìm kiếm cho thấy các chỗ dùng nằm trong `src/filters.js`, `src/render.js` và `test/filters.test.js`; có thể khôi phục riêng các tệp đó bằng `git restore -- src/filters.js src/render.js test/filters.test.js`. Không khôi phục toàn repo vì sẽ làm mất thay đổi sẵn có ở `src/app.js`. |

**Kết luận:** Không nên chuyển tất cả việc sang `acceptEdits`. Chế độ đó phù hợp hơn với thay đổi nhỏ, phạm vi rõ và có thể phục hồi từ Git; dữ liệu bị ignore cần sao lưu riêng, còn việc chưa rõ phạm vi nên bắt đầu bằng plan mode.
