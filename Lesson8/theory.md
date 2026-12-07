# Buổi 8: JavaScript cơ bản

## Mục tiêu

- Chạy JavaScript trên trình duyệt và xem kết quả trong Console.
- Khai báo biến, nhận biết kiểu dữ liệu và chuyển kiểu.
- Sử dụng toán tử, câu lệnh rẽ nhánh và vòng lặp để giải bài toán đơn giản.

## 1. Cách chạy JavaScript trên trình duyệt

### 1.1. Chuẩn bị và xem kết quả

Tạo thư mục bài học với hai file `index.html` và `script.js`. Mở HTML bằng trình duyệt hoặc Live Server. Nhấn **F12**, chọn tab **Console** để xem dữ liệu và lỗi.

```javascript
console.log("Xin chào JavaScript!");
console.log(5 + 3); // 8
```

Chạy riêng từng ví dụ trong bài. Khi chép nhiều ví dụ vào cùng một file, đổi tên biến bị trùng để tránh lỗi khai báo lại `let` hoặc `const` trong cùng phạm vi.

### 1.2. Liên kết script trong head

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Học JavaScript</title>
    <script src="script.js" defer></script>
</head>
<body>
    <h1>Mở Console để xem kết quả</h1>
</body>
</html>
```

Với script thường có `src`, `defer` cho phép tải file trong khi HTML tiếp tục được phân tích, rồi thực thi sau khi HTML được phân tích xong. Nó không đợi tất cả ảnh tải xong. Nếu có nhiều script defer, chúng chạy theo thứ tự trong tài liệu.

### 1.3. Viết script trực tiếp trong body

Đặt thẻ `<script>` gần cuối `<body>`, trước `</body>`.

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript trong body</title>
</head>
<body>
    <h1>JavaScript cơ bản</h1>

    <script>
        const courseName = "Lớp học Web";
        console.log(`Xin chào ${courseName}!`);
    </script>
</body>
</html>
```

Script chạy khi trình duyệt đọc đến vị trí của nó. Các phần tử HTML phía trên đã được phân tích. Thuộc tính `defer` không có tác dụng với script thường viết trực tiếp và không có `src`.

### 1.4. Liên kết file script ở cuối body

File `index.html`:

```html
<!DOCTYPE html>
<html lang="vi">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript từ file ngoài</title>
</head>
<body>
    <h1>Mở Console để xem kết quả</h1>
    <script src="script.js"></script>
</body>
</html>
```

File `script.js`:

```javascript
console.log("JavaScript từ file ngoài đã hoạt động!");
```

Các phần tử HTML phía trên được phân tích trước khi script chạy. Trong file `.js`, viết trực tiếp JavaScript, không bọc thêm thẻ `<script>`.

### 1.5. Comment và lỗi cơ bản

```javascript
// Comment một dòng

/*
Comment nhiều dòng
*/

console.log("Kiểm tra Console sau mỗi lần sửa bài.");
```

- `SyntaxError` thường do sai cú pháp, thiếu dấu nháy hoặc ngoặc.
- `ReferenceError` có thể xuất hiện khi truy cập biến chưa được khai báo.
- `TypeError` có thể xuất hiện khi thao tác không phù hợp, chẳng hạn gán lại `const`.

Nhấn vào đường dẫn và số dòng trong Console để tìm vị trí lỗi.

## 2. Biến và quy tắc đặt tên

### 2.1. Khai báo, gán giá trị và gán lại

Biến là tên dùng để tham chiếu đến một giá trị trong chương trình.

```javascript
let studentScore;     // Khai báo, giá trị ban đầu là undefined
studentScore = 8;     // Gán một giá trị
studentScore = 9.5;   // Gán lại
console.log(studentScore); // 9.5

let studentName = "An"; // Khai báo kèm giá trị ban đầu
```

### 2.2. Quy tắc đặt tên

- Phân biệt hoa và thường, ví dụ `user` khác `User`.
- Không bắt đầu bằng chữ số, không chứa khoảng trắng hoặc dấu gạch ngang.
- Có thể dùng chữ cái, chữ số, `_` và `$`, với điều kiện ký tự đầu phù hợp.
- Không dùng từ khóa dành riêng như `let`, `if`, `for` làm tên biến.
- Dùng `camelCase` và tên mô tả ý nghĩa, ví dụ `totalPrice`, `isCompleted`.

### 2.3. const

`const` khai báo biến phải có giá trị ban đầu và không thể gán lại. Ưu tiên dùng khi không cần gán lại biến.

```javascript
const taxRate = 0.1;
console.log(taxRate);
// taxRate = 0.2; // TypeError nếu chạy
```

Nếu giá trị là object hoặc array, dữ liệu bên trong vẫn có thể thay đổi.

```javascript
const user = { name: "An" };
user.name = "Bình";
console.log(user.name); // Bình
// user = { name: "Lan" }; // Không thể gán lại biến
```

### 2.4. let

`let` cho phép gán lại. Biến có phạm vi khối, ví dụ khối của `if`.

```javascript
let age = 20;
age = 21;

if (age >= 18) {
    let statusMessage = "Đã đủ tuổi";
    console.log(statusMessage);
}

// console.log(statusMessage); // Không truy cập được ngoài khối
```

### 2.5. var

`var` là cách khai báo cũ, có phạm vi hàm thay vì phạm vi khối. Ở cấp cao nhất, hành vi còn phụ thuộc môi trường script hoặc module. Trong bài tập này ưu tiên `const` và `let`.

```javascript
var oldName = "Minh";
var oldName = "Lan"; // Có thể khai báo lại trong cùng phạm vi
console.log(oldName); // Lan
```

## 3. Kiểu dữ liệu, chuyển kiểu và Truthy/Falsy

### 3.1. Number

Lưu trữ số nguyên và số thập phân.

```javascript
const quantity = 10;
const price = 19.99;
console.log(quantity * price); // 199.89999999999998
```

Một số phép tính thập phân có sai số do cách biểu diễn số. Khi mới học, dùng ví dụ số nguyên để tập trung vào logic.

### 3.2. String

Chuỗi đặt trong nháy đơn, nháy kép hoặc backtick. Template literal dùng backtick và `${...}` để chèn biểu thức.

```javascript
const name = "Lan";
const greeting = `Xin chào, ${name}!`;
console.log(greeting); // Xin chào, Lan!
console.log("Lớp " + "Web"); // Lớp Web
```

### 3.3. Boolean

Có hai giá trị `true` và `false`, thường dùng cho trạng thái và điều kiện.

```javascript
const isCompleted = true;
const isAdult = 20 >= 18;
console.log(isAdult); // true
```

### 3.4. Undefined và Null

- `undefined` là giá trị của biến khai báo bằng `let` mà chưa gán giá trị.
- `null` thường được chủ động dùng để biểu diễn trạng thái chưa có dữ liệu.

```javascript
let address;
const selectedProduct = null;
console.log(address); // undefined
console.log(selectedProduct); // null
```

### 3.5. Object và Array

Object lưu các thuộc tính, array lưu danh sách có thứ tự với chỉ mục bắt đầu từ 0. Array là một dạng object. Buổi này chỉ cần nhận biết và đọc dữ liệu cơ bản.

```javascript
const product = { title: "Sách", price: 50000 };
const colors = ["Đỏ", "Xanh", "Vàng"];

console.log(product.title); // Sách
console.log(colors[0]); // Đỏ
console.log(colors.length); // 3
```

JavaScript còn có hai kiểu nguyên thủy `bigint` và `symbol`, có thể tìm hiểu thêm khi cần số nguyên lớn hoặc giá trị định danh duy nhất.

### 3.6. typeof

`typeof` trả về chuỗi mô tả kiểu giá trị.

```javascript
console.log(typeof 10); // "number"
console.log(typeof "Hello"); // "string"
console.log(typeof false); // "boolean"
console.log(typeof undefined); // "undefined"
console.log(typeof null); // "object" — đặc điểm lịch sử của JavaScript
console.log(typeof []); // "object"
console.log(Array.isArray([])); // true
```

### 3.7. Chuyển kiểu

```javascript
console.log(Number("5")); // 5
console.log(String(123)); // "123"
console.log(Boolean(0)); // false

console.log("5" + 2); // "52"
console.log(Number("5") + 2); // 7
console.log("5" - 2); // 3
```

`+` có thể nối chuỗi, còn phép trừ trong ví dụ chuyển chuỗi số sang số. Nên chuyển kiểu chủ động khi muốn tính toán với dữ liệu dạng chuỗi.

```javascript
const convertedValue = Number("abc");
console.log(convertedValue); // NaN
console.log(Number.isNaN(convertedValue)); // true
console.log(typeof NaN); // "number"
console.log(Number("")); // 0
```

`NaN` biểu thị kết quả số không hợp lệ. Nếu chuỗi rỗng có ý nghĩa là chưa nhập, cần kiểm tra riêng trước khi dùng `Number()`.

### 3.8. Truthy và Falsy

Khi kiểm tra điều kiện, JavaScript diễn giải giá trị theo Boolean.

- Các giá trị falsy thường gặp gồm `false`, `0`, `-0`, `0n`, `""`, `null`, `undefined` và `NaN`.
- Các giá trị còn lại thường là truthy, bao gồm `"0"`, `"false"`, `[]` và `{}`.
- Trình duyệt còn có ngoại lệ lịch sử `document.all`, được xem là falsy. Buổi này tập trung vào các giá trị thông dụng ở trên.

```javascript
console.log(Boolean("")); // false
console.log(Boolean("false")); // true
console.log(Boolean([])); // true
```

## 4. Toán tử

### 4.1. Toán tử số học

- `+`, `-`, `*`, `/` thực hiện cộng, trừ, nhân và chia.
- `%` lấy phần dư, thường dùng kiểm tra chẵn/lẻ.
- `**` tính lũy thừa.

```javascript
console.log(10 / 4); // 2.5
console.log(10 % 3); // 1
console.log(3 ** 2); // 9
console.log(2 + 3 * 4); // 14
console.log((2 + 3) * 4); // 20
```

### 4.2. Toán tử gán

```javascript
let total = 100;
total += 50; // total = total + 50
total -= 20;
total *= 2;
total /= 4;
console.log(total); // 65
```

### 4.3. Toán tử so sánh

- `===`, `!==` so sánh nghiêm ngặt giá trị và kiểu.
- `>`, `<`, `>=`, `<=` so sánh thứ tự.
- `==`, `!=` sử dụng quy tắc so sánh có chuyển kiểu khi cần. Ưu tiên `===`, `!==` trong bài tập.

```javascript
console.log(5 == "5"); // true
console.log(5 === "5"); // false
console.log(7 !== 8); // true
console.log(10 >= 10); // true
```

### 4.4. Toán tử logic

- `&&` trả về toán hạng falsy đầu tiên, hoặc toán hạng cuối nếu tất cả đều truthy.
- `||` trả về toán hạng truthy đầu tiên, hoặc toán hạng cuối nếu tất cả đều falsy.
- `!` chuyển giá trị thành Boolean rồi đảo kết quả.

```javascript
const hasTicket = true;
const hasID = false;
console.log(hasTicket && hasID); // false
console.log(hasTicket || hasID); // true
console.log(!hasTicket); // false

console.log("" || "Khách"); // "Khách"
console.log(true && "Hoạt động"); // "Hoạt động"
```

`&&` và `||` dừng đánh giá sớm khi đã tìm được toán hạng quyết định kết quả. Dùng ngoặc khi kết hợp nhiều điều kiện để thể hiện rõ ý định.

### 4.5. Tăng và giảm

```javascript
let count = 1;
count++;
console.log(count); // 2
count--;
console.log(count); // 1

let value = 3;
console.log(value++); // 3, sau đó value thành 4
console.log(++value); // Tăng thành 5 rồi trả về 5
```

Trong vòng lặp cơ bản, dùng `i++` ở bước cập nhật để dễ đọc.

## 5. Câu lệnh rẽ nhánh

### 5.1. if, else if và else

Kiểm tra điều kiện từ trên xuống. Khối đầu tiên có điều kiện truthy được thực hiện, các nhánh còn lại được bỏ qua. `else` chạy khi không điều kiện nào trước đó đúng.

```javascript
const score = 7.5;

if (score >= 8) {
    console.log("Giỏi");
} else if (score >= 6.5) {
    console.log("Khá");
} else if (score >= 5) {
    console.log("Trung bình");
} else {
    console.log("Yếu");
}
// Kết quả: Khá
```

Sắp xếp điều kiện theo đúng thứ tự. Nếu kiểm tra `score >= 5` trước, điểm cao cũng có thể bị xếp vào nhánh đó.

### 5.2. switch và case

`switch` so khớp biểu thức với các `case` bằng quy tắc so sánh nghiêm ngặt. `break` thoát khỏi switch. Khi thiếu break, chương trình có thể tiếp tục chạy các câu lệnh của case phía dưới.

```javascript
const trafficLight = "red";

switch (trafficLight) {
    case "red":
        console.log("Dừng lại");
        break;
    case "green":
        console.log("Được phép đi");
        break;
    default:
        console.log("Đi chậm và quan sát");
}
```

### 5.3. Toán tử ba ngôi

Cú pháp `điềuKiện ? giáTrịKhiĐúng : giáTrịKhiSai` chọn một trong hai giá trị. Phù hợp với biểu thức lựa chọn ngắn.

```javascript
const age = 19;
const message = age >= 18 ? "Đủ 18 tuổi" : "Chưa đủ 18 tuổi";
console.log(message); // Đủ 18 tuổi
```

## 6. Vòng lặp

### 6.1. for

Phù hợp khi thao tác lặp có biến đếm rõ ràng.

```javascript
for (let i = 1; i <= 3; i++) {
    console.log(`Lần lặp thứ ${i}`);
}
```

1. Khởi tạo `i = 1` một lần.
2. Kiểm tra `i <= 3`. Nếu falsy, kết thúc vòng lặp.
3. Chạy khối lệnh.
4. Thực hiện `i++`, quay lại bước kiểm tra.

Kết quả là ba dòng với số lần lượt 1, 2, 3. Sau khi tăng thành 4, điều kiện sai và vòng lặp kết thúc.

### 6.2. while

Kiểm tra điều kiện trước mỗi lần chạy, vì vậy có thể không chạy lần nào.

```javascript
let battery = 3;

while (battery > 0) {
    console.log(`Pin còn ${battery}`);
    battery--;
}
// In 3, 2, 1 trong các thông báo
```

### 6.3. do...while

Chạy khối lệnh trước rồi kiểm tra điều kiện, vì vậy chạy ít nhất một lần.

```javascript
let number = 5;

do {
    console.log(number); // In 5 một lần
    number++;
} while (number < 5);
```

### 6.4. for...of

Duyệt giá trị của cấu trúc có thể lặp như array hoặc string.

```javascript
const languages = ["HTML", "CSS", "JavaScript"];

for (const language of languages) {
    console.log(language);
}
```

`for...in` duyệt tên thuộc tính dạng chuỗi có thể liệt kê, kể cả thuộc tính kế thừa. Phần này sẽ được tìm hiểu kỹ khi học Object.

### 6.5. break và continue

- `break` thoát ngay khỏi vòng lặp gần nhất.
- `continue` bỏ qua phần còn lại của lượt hiện tại. Với `for`, bước cập nhật vẫn chạy trước khi kiểm tra lượt sau.

```javascript
for (let i = 1; i <= 5; i++) {
    if (i === 2) {
        continue;
    }
    if (i === 4) {
        break;
    }
    console.log(i);
}
// Kết quả: 1, 3
```

### 6.6. Lặp vô hạn và lỗi lệch một lần

Quên cập nhật biến đếm hoặc dùng điều kiện luôn đúng có thể làm chương trình chạy liên tục và treo tab.

```javascript
// Ví dụ lỗi, để comment để tránh chạy vô hạn:
// for (let i = 1; i <= 5; ) {
//     console.log(i);
// }
```

Với `while`, chú ý cập nhật biến trước khi `continue` nếu việc cập nhật nằm phía dưới. Phân biệt `i < n` và `i <= n` để tránh thừa hoặc thiếu một lượt.

## 7. Ví dụ tổng hợp

### 7.1. Yêu cầu

Tính tổng các số chẵn từ 1 đến n. Chấp nhận n là số nguyên dương hoặc chuỗi biểu diễn số nguyên dương.

### 7.2. Code

```javascript
const input = "10";
const n = Number(input);

if (!Number.isInteger(n) || n <= 0) {
    console.log("n phải là số nguyên dương");
} else {
    let sum = 0;

    for (let i = 1; i <= n; i++) {
        if (i % 2 === 0) {
            sum += i;
        }
    }

    console.log(`Tổng các số chẵn từ 1 đến ${n} là ${sum}`);
}
// Kết quả: Tổng các số chẵn từ 1 đến 10 là 30
```

### 7.3. Giải thích

- `Number()` chuyển đầu vào sang số.
- `Number.isInteger()` kiểm tra số nguyên. Điều kiện `n > 0` đảm bảo số dương.
- `% 2 === 0` nhận biết số chẵn.
- `sum` tích lũy kết quả qua từng lượt lặp.

Thử đầu vào `"abc"`, `0`, `-2`, `2.5` và `1` rồi giải thích kết quả. Dùng số nhỏ khi thực hành để tránh vòng lặp quá lâu.

## 8. Lỗi thường gặp và lưu ý

- Viết sai đường dẫn `script.js` khiến file không được tải.
- Nhầm `=` là phép so sánh hoặc quên dấu nháy của chuỗi.
- Gán lại `const`, truy cập biến trước khi khai báo hoặc khai báo trùng tên trong cùng phạm vi.
- Cộng chuỗi số khi chưa chuyển kiểu.
- Cho rằng `"false"` là falsy.
- Viết điều kiện rẽ nhánh sai thứ tự hoặc thiếu `break` trong switch.
- Quên cập nhật biến đếm, dùng sai biên của vòng lặp.

## 9. Tóm tắt

- Dùng Console để quan sát dữ liệu và thông báo lỗi.
- Ưu tiên `const`, dùng `let` khi cần gán lại.
- Kiểm tra kiểu và chuyển dữ liệu về dạng phù hợp trước khi tính toán.
- Dùng rẽ nhánh để lựa chọn hành vi, vòng lặp để lặp thao tác.
- Mỗi ví dụ cần được tự chạy, thay đổi dữ liệu và dự đoán kết quả.

## 10. Bài tập thực hành

### 10.1. Chẵn hoặc lẻ

Khai báo một số nguyên, in kết quả chẵn hoặc lẻ. Thử `0`, một số âm và một số dương.

### 10.2. Xếp loại điểm

Nhận điểm từ 0 đến 10. Báo dữ liệu không hợp lệ nếu ngoài khoảng hoặc không phải số hữu hạn. Xếp loại theo các ngưỡng 8, 6.5 và 5 trong phần rẽ nhánh. Thử đúng tại từng ngưỡng và ngay phía dưới.

### 10.3. Tính tổng

Tính tổng số nguyên từ 1 đến n, với n là số nguyên dương. Với n bằng 10, kết quả cần là 55.

### 10.4. Bảng cửu chương

In bảng nhân của một số từ 1 đến 10 bằng vòng lặp và template literal.

### 10.5. Điều khiển vòng lặp

In các số từ 1 đến 20, bỏ qua số chia hết cho 3 và dừng trước khi in số 16. Sử dụng `continue` và `break`.

## Tài liệu tham khảo

- [Thẻ script](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)
- [JavaScript Guide](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide)
- [Kiểu dữ liệu JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Data_structures)
- [Biểu thức và toán tử](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Expressions_and_operators)
- [Vòng lặp](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Guide/Loops_and_iteration)
