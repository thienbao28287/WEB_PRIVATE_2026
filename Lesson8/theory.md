# Buổi 8: Function, Scope và Hoisting cơ bản

## 1. Function (Hàm) trong JavaScript

### 1.1. Khái niệm

Function là một khối mã thực hiện một nhiệm vụ cụ thể và có thể tái sử dụng nhiều lần bằng cách gọi hàm.

### 1.2. Các cách khai báo phổ biến

#### 1.2.1. Function Declaration — Hàm khai báo

Khai báo bằng từ khóa `function` và tên hàm. Hàm được khởi tạo trước khi thực thi các câu lệnh trong phạm vi chứa nó, nên có thể gọi trước vị trí khai báo.

```javascript
function tinhTong(a, b) {
    return a + b;
}

console.log(tinhTong(3, 5)); // 8
```

#### 1.2.2. Function Expression — Hàm biểu thức

Tạo một hàm rồi gán vào biến. Biểu thức hàm có thể có tên hoặc ẩn danh.

```javascript
const tinhHieu = function (a, b) {
    return a - b;
};

console.log(tinhHieu(8, 3)); // 5
```

Với cách dùng `const` ở trên, gọi hàm sau khi câu lệnh khai báo và gán giá trị đã được thực thi.

#### 1.2.3. Arrow Function — Hàm mũi tên

Arrow Function có cú pháp ngắn gọn và không có `this` riêng. Nó lấy `this` từ ngữ cảnh bao quanh tại nơi được tạo.

```javascript
const tinhTich = (a, b) => a * b;

console.log(tinhTich(4, 5)); // 20
```

Khi thân hàm là một biểu thức, kết quả biểu thức được trả về tự động. Khi dùng thân khối `{}`, viết `return` nếu cần trả kết quả.

```javascript
const tinhThuong = (a, b) => {
    return a / b;
};

console.log(tinhThuong(10, 2)); // 5
```

### 1.3. Tham số và đối số

Tham số (parameter) là tên được khai báo trong định nghĩa hàm. Đối số (argument) là giá trị truyền vào khi gọi hàm.

```javascript
function nhanDoi(number) { // number là tham số
    return number * 2;
}

console.log(nhanDoi(6)); // 6 là đối số, kết quả là 12
```

#### 1.3.1. Default Parameters — Tham số mặc định

Giá trị mặc định được dùng khi bỏ qua đối số hoặc truyền `undefined`.

```javascript
function chaoHoi(ten = "bạn") {
    return `Xin chào, ${ten}!`;
}

console.log(chaoHoi()); // Xin chào, bạn!
console.log(chaoHoi("An")); // Xin chào, An!
console.log(chaoHoi(undefined)); // Xin chào, bạn!
console.log(chaoHoi(null)); // Xin chào, null!
```

#### 1.3.2. return — Trả kết quả

`return` trả kết quả về nơi gọi và kết thúc lần thực thi hàm ngay lập tức. Nếu thực thi đến cuối hàm mà không gặp `return`, hoặc gặp `return;`, kết quả trả về là `undefined`.

```javascript
function kiemTraTuoi(age) {
    if (age < 18) {
        return "Chưa đủ tuổi";
    }

    return "Đủ tuổi";
}

console.log(kiemTraTuoi(16)); // Chưa đủ tuổi
```

```javascript
function inLoiChao() {
    console.log("Xin chào!");
}

const ketQua = inLoiChao(); // Console hiển thị Xin chào!
console.log(ketQua); // undefined
```

`console.log()` hiển thị thông tin trong Console. Muốn dùng kết quả tính toán ở nơi gọi, hàm cần trả kết quả bằng `return`.

## 2. Scope (Phạm vi biến)

### 2.1. Khái niệm

Scope quyết định những vị trí trong code có thể truy cập một biến. Các ví dụ dưới đây nên chạy riêng để dễ quan sát và tránh khai báo trùng tên.

### 2.2. Global Scope — Phạm vi toàn cục

Trong script thông thường, biến khai báo ở cấp ngoài cùng thuộc phạm vi toàn cục và có thể được truy cập trong các phạm vi con, trừ khi bị biến cùng tên ở phạm vi gần hơn che khuất.

```javascript
const courseName = "Lớp Web";

function gioiThieu() {
    console.log(courseName);
}

gioiThieu(); // Lớp Web
```

Với file chạy bằng `<script type="module">`, khai báo cấp ngoài cùng thuộc phạm vi module. Trong script thường trên trình duyệt, `var` cấp ngoài cùng có thể tạo thuộc tính trên `window`, còn `let` và `const` không tạo thuộc tính đó.

### 2.3. Function Scope — Phạm vi hàm

Biến khai báo bên trong hàm được truy cập trong phạm vi hàm và các phạm vi con phù hợp. Bên ngoài không thể truy cập trực tiếp biến cục bộ đó.

```javascript
function hienThiDiem() {
    const score = 9;
    console.log(score);
}

hienThiDiem(); // 9
// console.log(score); // ReferenceError nếu chạy
```

`var` có phạm vi hàm. `let` và `const` còn tuân theo phạm vi khối chứa chúng.

### 2.4. Block Scope — Phạm vi khối

`let` và `const` có phạm vi trong khối, chẳng hạn thân `if`, `for` hoặc `while`. `var` không tạo phạm vi mới chỉ vì được đặt trong các khối này.

```javascript
if (true) {
    var a = 10;
    let b = 20;
    const c = 30;

    console.log(b, c); // 20 30
}

console.log(a); // 10
// console.log(b); // ReferenceError nếu chạy
// console.log(c); // ReferenceError nếu chạy
```

Nếu khối trên nằm trong một hàm, `a` vẫn bị giới hạn trong hàm đó.

### 2.5. Lexical Scope — Phạm vi từ vựng

Phạm vi truy cập phụ thuộc vị trí khai báo trong mã nguồn. Hàm con có thể truy cập biến ở các phạm vi cha bao quanh nó. Phạm vi cha không thể truy cập trực tiếp biến cục bộ của hàm con.

```javascript
function hamCha() {
    const parentMessage = "Biến của hàm cha";

    function hamCon() {
        const childMessage = "Biến của hàm con";
        console.log(parentMessage);
        console.log(childMessage);
    }

    hamCon();
    // console.log(childMessage); // ReferenceError nếu chạy
}

hamCha();
```

## 3. Hoisting cơ bản

### 3.1. Khái niệm

Hoisting là cách mô tả khả năng sử dụng một số khai báo trước vị trí viết của chúng. JavaScript thiết lập các binding trong giai đoạn chuẩn bị phạm vi trước khi thực thi câu lệnh. Mã nguồn không thực sự được di chuyển lên đầu file.

Cách truy cập trước khai báo phụ thuộc loại khai báo. Phần gán giá trị của biến vẫn chạy khi thực thi đến câu lệnh tương ứng.

### 3.2. Function Declaration

Hàm được khởi tạo kèm thân hàm trước khi các câu lệnh trong phạm vi được thực thi.

```javascript
sayHi(); // Hello!

function sayHi() {
    console.log("Hello!");
}
```

Các ví dụ trong bài dùng Function Declaration trực tiếp ở cấp script hoặc trong hàm, tránh khai báo hàm trong nhánh điều kiện khi tìm hiểu hoisting cơ bản.

### 3.3. var

Binding của `var` được tạo và khởi tạo bằng `undefined` trước khi thực thi các câu lệnh. Giá trị gán được cập nhật khi chạy đến phép gán.

```javascript
console.log(x); // undefined
var x = 5;
console.log(x); // 5
```

### 3.4. let, const và Temporal Dead Zone

Binding của `let` và `const` đã tồn tại trong phạm vi nhưng chưa được khởi tạo cho đến khi thực thi khai báo. Khoảng thời gian từ lúc vào phạm vi đến khi khởi tạo được gọi là **Temporal Dead Zone (TDZ)**.

Truy cập biến trong TDZ gây `ReferenceError`.

```javascript
// console.log(y); // ReferenceError nếu chạy
let y = 10;
console.log(y); // 10

// console.log(z); // ReferenceError nếu chạy
const z = 20;
console.log(z); // 20
```

### 3.5. Function Expression và Arrow Function

Hành vi trước khi gán hàm phụ thuộc từ khóa khai báo biến chứa hàm.

```javascript
// tinhHieu(5, 2); // ReferenceError vì tinhHieu đang ở TDZ
const tinhHieu = function (a, b) {
    return a - b;
};

// tinhTich(5, 2); // ReferenceError vì tinhTich đang ở TDZ
const tinhTich = (a, b) => a * b;

console.log(tinhHieu(5, 2)); // 3
console.log(tinhTich(5, 2)); // 10
```

Khi dùng `var`, biến có giá trị `undefined` trước phép gán. Gọi `undefined` như một hàm gây `TypeError`.

```javascript
console.log(tinhTong); // undefined
// tinhTong(2, 3); // TypeError nếu chạy

var tinhTong = function (a, b) {
    return a + b;
};

console.log(tinhTong(2, 3)); // 5
```

## 4. Quy tắc khi thực hành

- Ưu tiên `const`, dùng `let` khi cần gán lại giá trị.
- Khai báo biến trước khi sử dụng để tránh truy cập trong TDZ hoặc dùng nhầm `undefined`.
- Đặt hàm và vị trí gọi theo thứ tự dễ đọc, nắm rõ khác biệt giữa Function Declaration và biểu thức hàm.
- Dùng tham số để nhận dữ liệu đầu vào và `return` để trả kết quả.
- Giữ biến trong phạm vi cần sử dụng để dễ kiểm soát dữ liệu.
- Các dòng minh họa gây lỗi đã được comment. Bỏ comment từng dòng khi muốn kiểm tra, rồi quan sát lỗi trong Console.
