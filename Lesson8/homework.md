# BTVN Tuần 8

## Quản lý danh sách người dùng (users)

> Ghi chú: Hiển thị kết quả của các câu hỏi bằng `console.log()`.

```javascript
const users = [
    {
        id: 1,
        name: "Nguyễn Minh Anh",
        age: 22,
        points: 120,
        referralCode: "VIP2026",
        isActive: true,
    },
    {
        id: 2,
        name: "Trần Hoàng Nam",
        age: "25",
        points: 0,
        referralCode: "",
        isActive: false,
    },
    {
        id: 3,
        name: "Lê Thu Hà",
        age: 19,
        points: 85,
        referralCode: null,
        isActive: true,
    },
    {
        id: 4,
        name: "Phạm Gia Huy",
        age: 28,
        points: 200,
        referralCode: "0",
        isActive: false,
    },
    {
        id: 5,
        name: "Đỗ Phương Linh",
        age: 24,
        points: -15,
        referralCode: undefined,
        isActive: true,
    },
];
```

## Câu 1. Xuất danh sách

- **a)** Dùng vòng lặp xuất ra danh sách tất cả người dùng (tên và điểm thưởng) bằng template literal.
- **b)** Dùng vòng lặp xuất ra danh sách tên các người dùng đang hoạt động (`isActive === true`).
- **c)** Dùng vòng lặp xuất ra danh sách người dùng có mã giới thiệu hợp lệ (giá trị `referralCode` là truthy).

## Câu 2. Kiểm tra điều kiện

- **a)** Dùng vòng lặp kiểm tra và in ra những người dùng có điểm thưởng âm (`points` nhỏ hơn 0) để báo lỗi dữ liệu.
- **b)** Dùng vòng lặp kiểm tra xem trong mảng có người dùng nào có điểm bằng 0 (`points === 0`) hay không và in kết quả.
- **c)** Dùng vòng lặp kiểm tra từng người dùng xem `age` có đang là kiểu `number` hay không, in tên người dùng kèm kết quả kiểm tra.

## Câu 3. Tính tổng và thống kê

- **a)** Dùng vòng lặp tính tổng điểm thưởng hợp lệ (chỉ cộng các người dùng có `points` lớn hơn 0).
- **b)** Dùng vòng lặp tính tổng quy đổi điểm của toàn bộ danh sách (giả sử mỗi điểm trị giá `1000` VNĐ; nhớ chuyển `age` hoặc `points` theo đúng kiểu số trước khi tính toán — ở đây chuyển `points` sang số bằng `Number(user.points)` rồi nhân `1000`).
- **c)** Dùng vòng lặp đếm xem có bao nhiêu người dùng có điểm dương (`points` lớn hơn 0) và bao nhiêu người dùng không có điểm dương (`points` nhỏ hơn hoặc bằng 0).

## Câu 4. Điều khiển vòng lặp (break / continue)

- **a)** Dùng vòng lặp duyệt danh sách, bỏ qua (`continue`) các người dùng có `points` nhỏ hơn hoặc bằng 0 và in tên các người dùng còn lại.
- **b)** Dùng vòng lặp duyệt danh sách và dừng hẳn (`break`) khi gặp người dùng có `id === 3`, in các người dùng đã duyệt trước đó.
