# C2 — Mở lại việc đã xong — Trả lời bằng chữ

## Bản agent đề xuất (bản sai)

```js
function reopen(list, id) {
  const task = list.find(t => t.id === id);
  task.done = false;
  return list;
}
```

## Giải thích từng dòng của bản agent

- `const task = list.find(t => t.id === id);` — Tìm trong danh sách gốc phần tử có mã bằng `id` và giữ **tham chiếu** tới chính đối tượng đó (không tạo bản sao). Nếu không có mã nào khớp, `find` trả về `undefined`. Dòng này tự nó chưa sai, nhưng nó lấy đúng đối tượng gốc nên mở đường cho lỗi mutate ở dòng sau, và không lường trường hợp `undefined`.
- `task.done = false;` — Gán `done = false` ngay trên đối tượng gốc. **Sai yêu cầu 1 (không mutate):** sửa thẳng phần tử trong `tasks` gốc, làm hỏng bản dùng cho màn hình lịch sử. **Sai yêu cầu 2 (không làm hỏng trang):** khi `id` không có trong danh sách thì `task` là `undefined`, câu lệnh này ném `TypeError: Cannot set properties of undefined`, làm hỏng trang.
- `return list;` — Trả về **chính mảng gốc** đã nhận vào, không phải mảng mới. **Sai yêu cầu 1 (phải tạo bản sao):** người gọi nhận lại đúng mảng cũ (đã bị đổi tại chỗ) nên không còn bản gốc nguyên vẹn để so sánh hay hiển thị lịch sử.

## Bản đã sửa (bản đúng)

```js
function reopen(list, id) {
  return list.map((task) => (task.id === id ? { ...task, done: false } : task));
}
```

## Giải thích từng dòng của bản đã sửa

- `return list.map((task) => (task.id === id ? { ...task, done: false } : task));` — `map` luôn tạo **mảng mới** (khác tham chiếu với `list`), nên không trả lại mảng gốc. Với phần tử khớp `id`, dùng spread `{ ...task, done: false }` tạo **đối tượng mới** có `done: false`, không chạm vào đối tượng gốc. Với phần tử không khớp, giữ nguyên tham chiếu cũ nên nội dung không đổi. Khi `id` không có trong danh sách, mọi phần tử đều rơi vào nhánh `: task`, `map` trả về mảng mới giống hệt bản cũ, **không ném lỗi**. Với danh sách rỗng, `map` trả về mảng rỗng mới. Nhờ đó thỏa **cả hai yêu cầu**: không mutate danh sách/đối tượng gốc, và mã không khớp thì trả bản sao nguyên trạng mà không làm hỏng trang.

## Bảng ví dụ

| Lời gọi | Bản trả về | Danh sách gốc sau lời gọi |
|---|---|---|
| `reopen(tasks, 'T3')` | 8 việc, T3 chưa xong (`done: false`) | T3 vẫn đã xong (`done: true`) — không đổi |
| `reopen(tasks, 'T9')` | 8 việc như cũ, không báo lỗi | không đổi |
