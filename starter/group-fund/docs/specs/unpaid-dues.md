# Lệnh nhắc nộp quỹ

## User story

Là người giữ quỹ, mình muốn xem ai chưa nộp đủ quỹ theo tháng, để nhắc riêng từng người trước ngày 05 tháng sau.

## Tiêu chí chấp nhận

1. `node src/app.js unpaid 2026-11` → `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ` → mã thoát 0.
2. `node src/app.js unpaid 2026-10` → `Tháng 10/2026: mọi người đã nộp đủ.` → mã thoát 0.
3. `node src/app.js unpaid 2026-12` → `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.` → mã thoát 0.
4. `node src/app.js unpaid` → `Cách dùng: node src/app.js unpaid <YYYY-MM>` → mã thoát 1.
5. `node src/app.js unpaid 2026-13` → `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
6. `node src/app.js unpaid 2026-1` → `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)` → mã thoát 1.
7. `git diff --exit-code HEAD -- data/` → không in gì → mã thoát 0.
8. `node src/app.js total 2026-11` → `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)` → mã thoát 0. `npm test` → `# fail 0`, sáu test cũ và các test mới đều qua → mã thoát 0.

Tiêu chí 1 kiểm thành viên đang hoạt động theo thứ tự và cách viết tên trong danh sách thành viên. Nam chưa nộp, Hà nộp một phần, Bình nộp hai lần và đủ quỹ nhờ `samePerson` nhận diện cả tên `bình `. Bỏ qua khoản chi của Linh và thành viên đã rời nhóm là An. Tính mức thiếu theo `MONTHLY_DUES` và định dạng bằng `vnd`. Tháng không có khoản dương in thông báo riêng. Các lỗi tháng in ra stderr, báo cáo in ra stdout.

## Ngoài phạm vi

- Gửi tin nhắn tự động.
- Ghi hoặc sửa sổ quỹ.
- Chuyển tiền dư sang tháng sau.
- Tính theo ngày vào hoặc rời nhóm.
- Giao diện web.
