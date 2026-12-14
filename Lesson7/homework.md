# BTVN Tuần 7

> Ghi chú: Hiển thị kết quả của các câu hỏi bằng `console.log()`.

## Cho danh sách sản phẩm

```javascript
const products = [
  {
    id: 1,
    name: "Bàn phím cơ",
    price: 1200000,
    stock: 15,
    discountCode: "SALE10",
    isFeatured: true,
  },
  {
    id: 2,
    name: "Chuột không dây",
    price: 450000,
    stock: 0,
    discountCode: "",
    isFeatured: false,
  },
  {
    id: 3,
    name: "Tai nghe chụp tai",
    price: "850000",
    stock: 8,
    discountCode: null,
    isFeatured: true,
  },
  {
    id: 4,
    name: "Lót chuột cỡ lớn",
    price: 150000,
    stock: 25,
    discountCode: "0",
    isFeatured: false,
  },
  {
    id: 5,
    name: "Giá đỡ laptop",
    price: 320000,
    stock: -2,
    discountCode: undefined,
    isFeatured: false,
  },
];
```

## Câu 1: Xuất danh sách

a) Dùng vòng lặp xuất ra danh sách tất cả sản phẩm (tên và giá) bằng template literal.

b) Dùng vòng lặp xuất ra danh sách tên các sản phẩm đang nổi bật (`isFeatured === true`).

c) Dùng vòng lặp xuất ra danh sách sản phẩm có mã giảm giá hợp lệ (giá trị `discountCode` là truthy).

## Câu 2: Kiểm tra điều kiện

a) Dùng vòng lặp kiểm tra và in ra những sản phẩm có tồn kho âm (stock nhỏ hơn 0) để báo lỗi dữ liệu.

b) Dùng vòng lặp kiểm tra xem trong mảng có sản phẩm nào hết hàng (`stock === 0`) hay không và in kết quả.

c) Dùng vòng lặp kiểm tra từng sản phẩm xem price có đang là kiểu number hay không, in tên sản phẩm kèm kết quả kiểm tra.

## Câu 3: Tính tổng và thống kê

a) Dùng vòng lặp tính tổng số lượng tồn kho hợp lệ (chỉ cộng các sản phẩm có stock lớn hơn 0).

b) Dùng vòng lặp tính tổng giá trị hàng tồn kho của toàn bộ danh sách (nhớ chuyển price sang số trước khi nhân với stock).

c) Dùng vòng lặp đếm xem có bao nhiêu sản phẩm còn hàng (stock lớn hơn 0) và bao nhiêu sản phẩm không còn hàng.

## Câu 4: Điều khiển vòng lặp (break / continue)

a) Dùng vòng lặp duyệt danh sách, bỏ qua (continue) các sản phẩm có stock nhỏ hơn hoặc bằng 0 và in tên các sản phẩm còn lại.

b) Dùng vòng lặp duyệt danh sách và dừng hẳn (break) khi gặp sản phẩm có `id === 3`, in các sản phẩm đã duyệt trước đó.
