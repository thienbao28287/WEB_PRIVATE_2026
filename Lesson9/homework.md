# BTVN Tuần 9

Hãy copy mảng dữ liệu dưới đây vào trình soạn thảo code của bạn để bắt đầu làm bài.

```javascript
const projects = [
    { id: 1, name: "Website Bán Hàng", budget: 15000000, status: "completed", deadline: "2026-10-15" },
    { id: 2, name: "App Quản Lý Chi Tiêu", budget: 8000000, status: "in-progress", deadline: "2026-12-25" },
    { id: 3, name: "Hệ Thống Đặt Vé", budget: 25000000, status: "in-progress", deadline: "2026-11-30" },
    { id: 4, name: "Landing Page Sự Kiện", budget: 5000000, status: "completed", deadline: "2026-09-01" },
    { id: 5, name: "Nền Tảng Học Trực Tuyến", budget: 40000000, status: "pending", deadline: "2027-02-10" }
];
```

## Yêu cầu bài tập

Mỗi câu sử dụng phương thức tương ứng.

1. **Dùng `forEach()`** để in thông tin từng dự án theo định dạng `"Dự án: [name] - Ngân sách: [budget] VNĐ"`.

2. **Dùng `map()`** để tạo mảng mới `projectSummaries` chỉ chứa các object rút gọn gồm hai thuộc tính `name` và `isHighBudget`. `isHighBudget` là `true` nếu `budget >= 15000000`, ngược lại là `false`.

3. **Dùng `filter()`** để lọc danh sách các dự án đang thực hiện (`status === "in-progress"`) và có ngân sách trên `10.000.000`.

4. **Dùng `find()`** để tìm dự án đầu tiên có trạng thái đã hoàn thành (`status === "completed"`).

5. **Dùng `some()`** để kiểm tra trong danh sách có ít nhất một dự án đang ở trạng thái chờ (`status === "pending"`) hay không.

6. **Dùng `every()`** để kiểm tra tất cả các dự án có ngân sách tối thiểu từ `5.000.000` trở lên hay không.

7. **Dùng `sort()`** để sắp xếp danh sách dự án theo `budget` giảm dần. Nên sao chép mảng trước khi sort bằng `[...projects]` nếu muốn giữ thứ tự mảng gốc.

8. **Kết hợp `filter()` và `Date`** để lọc các dự án bị trễ hạn so với ngày mốc `14/12/2026`. Dự án trễ hạn có `status !== "completed"` và `new Date(deadline) < new Date("2026-12-14")`.

9. **Dùng `Object.entries()`** với dự án đầu tiên (`projects[0]`) và in từng cặp `key: value` của dự án đó.
