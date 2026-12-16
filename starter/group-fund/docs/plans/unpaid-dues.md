# Plan lệnh nhắc nộp quỹ

Bài luyện tập của Phạm Nhật Tân, có Codex hỗ trợ.

Spec: `docs/specs/unpaid-dues.md`.

Dùng CommonJS, giữ nguyên dữ liệu và các test cũ, không cài thêm gói. Sau mỗi task, dừng để Nam đọc diff và commit.

### Task 1: Kiểm tra đối số tháng

**Files:**
- Create: `src/unpaid-report.js`
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `parseMonth` hiện có.
- Produces: nhánh `unpaid` xác thực đối số trước khi đọc dữ liệu.

Tạo mô-đun CommonJS `src/unpaid-report.js` với hàm `unpaidHeading(month, count)` định dạng tiêu đề bằng `monthLabel`, `MONTHLY_DUES` và `vnd`. Task 2 sẽ dùng hàm này.

Run: `node -e "console.log(require('./src/unpaid-report').unpaidHeading(require('./src/month').parseMonth('2026-11'), 2))"`
Expected: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)`, mã thoát 0.

Dùng `console.error` và mã thoát 1. Giữ nguyên nhánh `total`.

Run: `node src/app.js unpaid`
Expected: `Cách dùng: node src/app.js unpaid <YYYY-MM>`, mã thoát 1.

Run: `node src/app.js unpaid 2026-13`
Expected: `Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.

Run: `node src/app.js unpaid 2026-1`
Expected: `Tháng không hợp lệ: 2026-1 (cần dạng YYYY-MM, ví dụ 2026-11)`, mã thoát 1.

Run: `node src/app.js total 2026-11`
Expected: `Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)`, mã thoát 0.

### Task 2: Báo cáo số còn thiếu

**Files:**
- Modify: `src/unpaid-report.js`
- Modify: `src/app.js`

**Interfaces:**
- Consumes: `unpaidHeading` và nhánh `unpaid` (Task 1), `loadEntries`, `loadMembers`, `entriesOfMonth`, `MONTHLY_DUES`, `samePerson`, `monthLabel`, `vnd`.
- Produces: `unpaidLines(entries, members, month)` trả các dòng báo cáo.

Tổng hợp khoản dương theo tháng và thành viên đang hoạt động. Giữ thứ tự thành viên, tính số còn thiếu, định dạng tiêu đề và các dòng chi tiết. `src/app.js` chỉ nạp dữ liệu, gọi hàm, in và trả 0.

Run: `node src/app.js unpaid 2026-11`
Expected: `Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)` → `- Nam: còn thiếu 100.000 đ` → `- Hà: còn thiếu 50.000 đ`, mã thoát 0.

### Task 3: Báo cáo tháng không có người cần nhắc

**Files:**
- Modify: `src/unpaid-report.js`
- Create: `test/unpaid.test.js`

**Interfaces:**
- Consumes: `unpaidLines` và nhánh CLI (Task 2).

Phân biệt tháng không có khoản nộp dương trong sổ với tháng có khoản nộp mà mọi thành viên đang hoạt động đã đủ. Thêm test riêng cho các nhánh CLI, dùng dữ liệu hiện có và không ghi sổ.

Run: `node src/app.js unpaid 2026-10`
Expected: `Tháng 10/2026: mọi người đã nộp đủ.`, mã thoát 0.

Run: `node src/app.js unpaid 2026-12`
Expected: `Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.`, mã thoát 0.

Run: `git diff --exit-code HEAD -- data/`
Expected: không in gì, mã thoát 0.

Run: `npm test`
Expected: `# fail 0`, sáu test cũ và các test mới đều qua, mã thoát 0.
