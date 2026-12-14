# Buổi 10: Date, Object và các phương thức Array

## 1. Date — Thời gian

### 1.1. Khái niệm và múi giờ

Date là đối tượng biểu diễn một mốc thời gian. Giá trị bên trong là số mili giây tính từ `1970-01-01T00:00:00Z` (UTC). Các phương thức như `getHours()` và `getDate()` đọc giá trị theo múi giờ của môi trường chạy, thường là múi giờ thiết bị. Ở Việt Nam thường dùng UTC+7.

### 1.2. Khởi tạo Date

```javascript
const now = new Date(); // Thời điểm hiện tại

// Năm, tháng, ngày, giờ, phút, giây, mili giây theo giờ địa phương
const meeting = new Date(2026, 11, 14, 9, 30, 0, 0);
// Tháng 11 trong constructor tương ứng tháng 12

const epoch = new Date(0); // Mốc bắt đầu Unix epoch
const fromString = new Date("2026-12-14");
```

- `new Date()` lấy thời điểm hiện tại.
- `new Date(year, month, day, hours, minutes, seconds, milliseconds)` tạo thời điểm theo các thành phần địa phương. Tháng bắt đầu từ 0 đến 11.
- `new Date(milliseconds)` tạo thời điểm từ số mili giây kể từ Unix epoch.
- `new Date(dateString)` phân tích chuỗi ngày giờ.

Chuỗi chỉ có ngày như `"2026-12-14"` được hiểu theo UTC. Chuỗi ngày giờ không có múi giờ như `"2026-12-14T09:30:00"` được hiểu theo giờ địa phương. Ghi rõ độ lệch khi cần thời điểm xác định.

```javascript
const appointment = new Date("2026-12-14T09:30:00+07:00");
console.log(appointment.toISOString()); // 2026-12-14T02:30:00.000Z
```

### 1.3. Lấy thông tin — Getters

```javascript
const date = new Date(2026, 11, 14, 9, 30, 15);

console.log(date.getFullYear()); // 2026
console.log(date.getMonth()); // 11, tương ứng tháng 12
console.log(date.getDate()); // 14, ngày trong tháng
console.log(date.getDay()); // 1, thứ Hai
console.log(date.getHours()); // 9
console.log(date.getMinutes()); // 30
console.log(date.getSeconds()); // 15
console.log(date.getTime()); // Timestamp của date, đơn vị mili giây
console.log(Date.now()); // Timestamp tại thời điểm gọi
```

- `getFullYear()` lấy năm đầy đủ.
- `getMonth()` trả tháng từ 0 đến 11. Cộng 1 khi cần số tháng thông thường.
- `getDate()` lấy ngày trong tháng, từ 1 đến 31.
- `getDay()` lấy thứ trong tuần, từ 0 đến 6. Chủ Nhật là 0.
- `getHours()`, `getMinutes()`, `getSeconds()` lấy giờ, phút, giây địa phương.
- `getTime()` lấy timestamp của một đối tượng Date. `Date.now()` lấy timestamp hiện tại.

### 1.4. Thay đổi thông tin — Setters

Các phương thức `setFullYear()`, `setMonth()`, `setDate()`, `setHours()` thay đổi trực tiếp đối tượng Date và trả về timestamp mới.

```javascript
const date = new Date(2026, 11, 14, 9, 30);
date.setFullYear(2027);
date.setDate(20);
date.setHours(10, 0, 0, 0);

console.log(date.getFullYear()); // 2027
console.log(date.getDate()); // 20
console.log(date.getHours()); // 10
```

Giá trị vượt phạm vi có thể tự chuyển sang tháng hoặc năm kế tiếp. Chạy riêng từng ví dụ trong bài để tránh khai báo trùng `const`.

## 2. Object — Đối tượng

### 2.1. Duyệt bằng for...in

```javascript
const student = {
    name: "An",
    age: 20,
    isActive: true
};

for (const key in student) {
    if (Object.hasOwn(student, key)) {
        console.log(key, student[key]);
    }
}
```

`for...in` duyệt tên thuộc tính dạng chuỗi có thể liệt kê, gồm cả thuộc tính kế thừa. `Object.hasOwn()` kiểm tra thuộc tính thuộc trực tiếp đối tượng. Dùng `student[key]` để đọc theo tên được lưu trong biến `key`.

### 2.2. Object.keys()

Trả về mảng tên các thuộc tính riêng, có thể liệt kê và có khóa dạng chuỗi.

```javascript
const student = { name: "An", age: 20 };
console.log(Object.keys(student)); // ["name", "age"]
```

### 2.3. Object.values()

Trả về mảng các giá trị tương ứng với những thuộc tính đó.

```javascript
const student = { name: "An", age: 20 };
console.log(Object.values(student)); // ["An", 20]
```

### 2.4. Object.entries()

Trả về mảng các cặp `[key, value]` của những thuộc tính đó.

```javascript
const student = { name: "An", age: 20 };
console.log(Object.entries(student));
// [["name", "An"], ["age", 20]]
```

## 3. Array cơ bản — Thao tác và chỉnh sửa mảng

### 3.1. Nhóm phương thức thay đổi mảng gốc

#### 3.1.1. push() — Thêm vào cuối

`push()` thêm phần tử vào cuối và trả về độ dài mới.

```javascript
const arr = [1, 2];
const length = arr.push(3);
console.log(arr); // [1, 2, 3]
console.log(length); // 3
```

#### 3.1.2. pop() — Xóa ở cuối

`pop()` xóa và trả về phần tử cuối. Với mảng rỗng, kết quả là `undefined`.

```javascript
const arr = [1, 2, 3];
const last = arr.pop();
console.log(last); // 3
console.log(arr); // [1, 2]
```

#### 3.1.3. unshift() — Thêm vào đầu

`unshift()` thêm phần tử vào đầu và trả về độ dài mới.

```javascript
const arr = [2, 3];
arr.unshift(1);
console.log(arr); // [1, 2, 3]
```

#### 3.1.4. shift() — Xóa ở đầu

`shift()` xóa và trả về phần tử đầu. Với mảng rỗng, kết quả là `undefined`.

```javascript
const arr = [1, 2, 3];
const first = arr.shift();
console.log(first); // 1
console.log(arr); // [2, 3]
```

#### 3.1.5. splice() — Thêm, xóa hoặc thay thế

Cú pháp `array.splice(start, deleteCount, ...items)` xác định vị trí bắt đầu, số phần tử xóa và các phần tử chèn thêm. Kết quả trả về là mảng chứa các phần tử đã xóa.

```javascript
const arr = ["A", "B", "C"];
const removed = arr.splice(1, 1, "X");
console.log(arr); // ["A", "X", "C"]
console.log(removed); // ["B"]

arr.splice(1, 0, "Y"); // Chèn Y, không xóa
console.log(arr); // ["A", "Y", "X", "C"]
```

### 3.2. Nhóm phương thức không thay đổi mảng gốc

#### 3.2.1. join() — Nối thành chuỗi

`join(separator)` nối các phần tử thành chuỗi, mặc định dùng dấu phẩy làm ký tự phân cách.

```javascript
const arr = ["A", "B", "C"];
console.log(arr.join("-")); // "A-B-C"
console.log(arr.join()); // "A,B,C"
```

#### 3.2.2. concat() — Nối mảng

`concat()` trả về mảng mới từ các phần tử của mảng ban đầu và dữ liệu nối thêm.

```javascript
const arr1 = [1, 2];
const arr2 = [3, 4];
const result = arr1.concat(arr2);
console.log(result); // [1, 2, 3, 4]
console.log(arr1); // [1, 2]
```

#### 3.2.3. slice() — Sao chép một phần mảng

`slice(start, end)` lấy từ vị trí `start` đến trước `end`. Bỏ `end` để lấy đến cuối mảng. `slice()` tạo bản sao nông của toàn bộ mảng.

```javascript
const arr = ["A", "B", "C", "D"];
const subArr = arr.slice(1, 3);
console.log(subArr); // ["B", "C"]
console.log(arr); // ["A", "B", "C", "D"]
```

`slice()` và `concat()` tạo mảng mới nhưng các object bên trong vẫn có thể được dùng chung tham chiếu với mảng gốc.

## 4. Array nâng cao — Các phương thức dùng callback

### 4.1. Callback là gì?

Callback là hàm được truyền làm đối số cho một hàm khác. Các phương thức dưới đây gọi callback để xử lý hoặc kiểm tra phần tử.

```javascript
const nums = [1, 2, 3];
nums.forEach((item, index) => {
    console.log(index, item);
});
// 0 1
// 1 2
// 2 3
```

Với `forEach`, `map`, `filter`, `find`, `some` và `every`, callback thường nhận `item`, `index`, `array`. Các phương thức này không tự sửa mảng gốc, nhưng code bên trong callback vẫn có thể làm thay đổi mảng hoặc object được tham chiếu.

### 4.2. forEach() — Thực hiện hành động

Duyệt các phần tử để thực hiện hành động. `forEach()` trả về `undefined`, bỏ qua giá trị return của callback. `break` và `continue` không dùng để điều khiển forEach như vòng lặp thông thường.

```javascript
const nums = [1, 2, 3];
nums.forEach((item) => {
    console.log(item * 10);
});
// Lần lượt in 10, 20, 30
```

### 4.3. map() — Biến đổi dữ liệu

Trả về mảng mới cùng độ dài, với giá trị mỗi phần tử lấy từ kết quả callback. Với thân hàm dùng `{}`, cần `return` để trả giá trị mong muốn. Arrow Function dạng biểu thức trả về tự động.

```javascript
const nums = [1, 2, 3];
const doubled = nums.map((item) => item * 2);
console.log(doubled); // [2, 4, 6]

const tripled = nums.map((item) => {
    return item * 3;
});
console.log(tripled); // [3, 6, 9]
```

### 4.4. filter() — Lọc dữ liệu

Trả về mảng mới gồm các phần tử có kết quả callback truthy. Không tìm thấy phần tử phù hợp thì trả mảng rỗng.

```javascript
const nums = [1, 2, 3, 4];
const evens = nums.filter((item) => item % 2 === 0);
console.log(evens); // [2, 4]
```

### 4.5. find() — Tìm phần tử đầu tiên

Trả về phần tử đầu tiên có kết quả callback truthy rồi dừng duyệt. Nếu không có kết quả, trả về `undefined`.

```javascript
const nums = [5, 12, 130];
const found = nums.find((item) => item > 10);
console.log(found); // 12
console.log(nums.find((item) => item < 0)); // undefined
```

### 4.6. some() — Kiểm tra có ít nhất một phần tử

Trả về `true` ngay khi tìm được phần tử thỏa điều kiện. Mảng rỗng trả về `false`.

```javascript
const nums = [1, 8, 7];
const hasEven = nums.some((item) => item % 2 === 0);
console.log(hasEven); // true
```

### 4.7. every() — Kiểm tra tất cả phần tử

Trả về `false` ngay khi có phần tử không thỏa điều kiện. Nếu tất cả đều thỏa, trả về `true`. Với mảng rỗng, kết quả là `true`.

```javascript
const nums = [2, 4, 7];
const allEven = nums.every((item) => item % 2 === 0);
console.log(allEven); // false
```

### 4.8. sort() — Sắp xếp mảng

`sort()` thay đổi mảng gốc và trả về chính mảng đó. Nếu không truyền hàm so sánh, các giá trị được chuyển thành chuỗi và so sánh theo thứ tự đơn vị mã UTF-16.

```javascript
const nums = [10, 2, 30, 5];
nums.sort();
console.log(nums); // [10, 2, 30, 5], thứ tự theo chuỗi

nums.sort((a, b) => a - b);
console.log(nums); // [2, 5, 10, 30]

nums.sort((a, b) => b - a);
console.log(nums); // [30, 10, 5, 2]
```

Với hàm so sánh `compareFn(a, b)`:

- Trả số âm để xếp `a` trước `b`.
- Trả số dương để xếp `a` sau `b`.
- Trả 0 để giữ thứ tự tương đối của hai phần tử.

Nếu cần giữ mảng gốc, có thể sao chép trước khi sắp xếp.

```javascript
const original = [10, 2, 30, 5];
const sorted = original.slice().sort((a, b) => a - b);
console.log(original); // [10, 2, 30, 5]
console.log(sorted); // [2, 5, 10, 30]
```
