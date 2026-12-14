# WEB_PRIVATE_2026

Khung chương trình học Web cơ bản gồm 14 buổi, từ HTML/CSS đến JavaScript và làm việc với API.

## Chạy website tài liệu

Yêu cầu Node.js 24 trở lên. Giao diện dùng HTML, Tailwind CSS 4 và JavaScript thuần; Node.js biên dịch CSS, tạo dữ liệu và phục vụ xem trước.

```sh
npm ci
npm run dev
```

Mở `http://127.0.0.1:4173`. Khi lưu Markdown, thêm buổi, thêm ảnh hoặc sửa giao diện, bản xem trước tự cập nhật (không mở trực tiếp `index.html` bằng `file://`).

```sh
npm test
npm run build
```

Bản xuất bản nằm trong `dist/`. Thiết kế và component được mô tả trong [DESIGN.md](DESIGN.md).

### Sửa giao diện với Tailwind

- Thêm utility class trực tiếp trong `web/index.html` hoặc template JavaScript tại `web/assets/`. Viết tên class đầy đủ để Tailwind nhận diện, tránh ghép chuỗi như `bg-${color}`.
- Dùng token HIT như `bg-hit-primary`, `text-hit-body`, `border-hit-line`, `font-hit-heading`; token tự đổi theo theme đang chọn.
- Các component dùng chung (button, tab, dialog, code, quiz, editor) nằm trong `web/styles/components.css`, dùng `@apply` để giữ template dễ đọc. Xem [hướng dẫn component](web/styles/README.md).
- Màu và font gốc nằm trong `web/styles/tokens.css`; keyframe trong `web/styles/motion.css`. CSS riêng vẫn dùng cho hình trang trí, animation và nội dung Markdown.
- `npm run dev` tự biên dịch lại khi lưu. `npm run build` xuất CSS tĩnh đã nén, không cần Tailwind CDN hay JavaScript Tailwind trên trình duyệt. Không sửa trực tiếp `dist/`.

### Viết và thêm bài

- Giữ cấu trúc `LessonN/theory.md`, `LessonN/homework.md`, ảnh đặt cạnh bài trong `img/`.
- Tiêu đề bài lấy từ heading `#` đầu tiên. Heading `##` và `###` tự tạo mục lục.
- File rỗng hoặc thiếu được coi là chưa có tài liệu. Thêm nội dung rồi lưu để tự bật liên kết/tab.
- Thêm `Lesson4/theory.md` để mở buổi 4; các thư mục buổi mới cũng được tự nhận diện. Chủ đề buổi lấy từ bảng chương trình bên dưới; buổi ngoài bảng lấy tiêu đề bài.
- Dùng đường dẫn tương đối, ví dụ `![Minh họa](img/example.png)`, `[Bài khác](../Lesson2/theory.md)` hoặc `[Bài mẫu](Lesson2.html)`.
- Code đặt trong code fence kèm ngôn ngữ (`html`, `css`, `js`…) để tô màu và sao chép.
- Ghi chú dùng blockquote `> **Lưu ý:** …`. HTML nguy hiểm và biểu mẫu nhúng được loại khỏi vùng đọc; bài thực hành dùng file HTML riêng.
- Tìm kiếm, mục lục và trạng thái tài liệu được tạo lại tự động. Tiến độ lưu riêng trên từng trình duyệt; không đồng bộ tài khoản.

### GitHub Pages

Workflow `.github/workflows/pages.yml` build, test và deploy mỗi khi push lên `main`.

1. Push mã nguồn và các file Markdown lên GitHub.
2. Trong repository, mở **Settings → Pages → Build and deployment → Source → GitHub Actions** (cần quyền quản trị).
3. Xem **Actions → Publish learning docs**. Nếu vừa bật Pages sau một lần lỗi, chạy lại workflow.
4. Khi deploy thành công, website dự kiến ở `https://thienbao28287.github.io/WEB_PRIVATE_2026/`.

Sửa Markdown trên máy chỉ cập nhật bản local. Bản online thay đổi sau khi push và workflow thành công; trang online đang mở cần tải lại để lấy bản mới. Không chỉnh file trong `dist/`, vì thư mục này được tạo lại.

## Khung chương trình

| Buổi | Nội dung | Tài liệu | Bài tập |
| :---: | --- | :---: | :---: |
| 1 | Cài IDE, Extensions, Git/GitHub, tổng quan HTML/CSS/JavaScript | [Lý thuyết](Lesson1/theory.md) | Chưa có |
| 2 | HTML cơ bản, Semantic HTML, Form, bảng, liên kết và hình ảnh | [Lý thuyết](Lesson2/theory.md) | [Bài tập](Lesson2/homework.md) |
| 3 | CSS cơ bản, selector, cascade, specificity, BEM | [Lý thuyết](Lesson3/theory.md) | [Bài tập](Lesson3/homework.md) |
| 4 | Box model, đơn vị CSS, typography, nhúng icon và font | [Lý thuyết](Lesson4/theory.md) | [Bài tập](Lesson4/homework.md) |
| 5 | Flexbox, Position, Grid, Responsive Design | Chưa có | Chưa có |
| 6 | Ôn tập kết thúc học phần | — | — |
| 7 | JavaScript cơ bản: biến, kiểu dữ liệu, toán tử, rẽ nhánh và vòng lặp | [Lý thuyết](Lesson7/theory.md) | [Bài tập](Lesson7/homework.md) |
| 8 | Function, phạm vi biến và hoisting cơ bản | [Lý thuyết](Lesson8/theory.md) | [Bài tập](Lesson8/homework.md) |
| 9 | Date, Object và các phương thức Array | [Lý thuyết](Lesson9/theory.md) | [Bài tập](Lesson9/homework.md) |
| 10 | Chưa cập nhật | Chưa có | Chưa có |
| 11 | Thực hành | — | Chưa có |
| 12 | Callback, Promise, async/await, Fetch API | Chưa có | Chưa có |
| 13 | Thực hành | — | Chưa có |
| 14 | Tổng kết & Giải đáp thắc mắc | Chưa có | Chưa có |

## Cách sử dụng

- Đọc lý thuyết và làm bài tập theo từng buổi.

### Tối ưu ảnh và tải trang

Build tự thu nhỏ 5 minh họa trong `web/assets/` và xuất WebP có nền trong suốt, kèm mã phiên bản để cập nhật cache. Giữ PNG gốc để sửa thiết kế; trang xuất bản chỉ tải WebP. Ảnh tác giả ngoài màn hình dùng lazy loading. Loader HTML/CSS xuất hiện trong lúc tải dữ liệu và được thay ngay khi nội dung sẵn sàng; không cố tình trì hoãn mở trang. Motion tải bằng `defer` để không chặn phân tích HTML.

### Bài tập tương tác trong Markdown

Công cụ hỗ trợ bài tập HTML Form qua exercises.json và marker exercise. Các bài này hiện không gắn vào lý thuyết tuần 2; chỉ hiển thị khi người viết thêm marker tương ứng.

Để thêm một nhóm bài, tạo `LessonN/exercises.json` theo cấu trúc mẫu trong `Lesson2/exercises.json`, rồi đặt marker tại vị trí mong muốn trong Markdown:

````md
```exercise
html-form
```
````

- Root JSON có `groups`; mỗi nhóm có `id`, `title`, `exercises`.
- Mỗi bài có `id`, `version` (số nguyên từ 1), `title`, `prompt`, `template`, `fields`, hai `hints` và `explanation`.
- Template dùng token `{{field-id}}`; mỗi token xuất hiện một lần, phải có field tương ứng. ID dùng chữ thường, số và gạch ngang, bắt đầu bằng chữ.
- Field gồm `id`, `label`, `rule`, `error`. `identifier` kiểm tra tên và có thể dùng `matches` để yêu cầu giống ô khác; `value` so với `expected`; `attribute` chỉ chèn thuộc tính boolean đã khai báo nếu câu trả lời khớp `expected`.
- Khi thay đổi yêu cầu/đáp án, tăng `version` để tiến độ cũ không áp dụng nhầm. Đáp án và tiến độ lưu trong `hit-exercises-v1`; không gửi lên máy chủ. Nếu trình duyệt chặn lưu, thao tác vẫn dùng được trong phiên.
- Preview được làm sạch và chạy trong iframe sandbox không có quyền script, gửi form hay điều hướng trang chính. Chỉ dùng template Form có sẵn; đây không phải trình chạy HTML/JS tự do.
- Build báo lỗi nếu ID trùng, thiếu token hoặc marker không tồn tại. `npm test` kiểm tra quy tắc chấm, escape, khôi phục và phiên bản; `npm run build` tạo bản xuất bản.

### Sổ tay lỗi lấy từ Markdown

Mỗi tuần có thể thêm `LessonN/notebook.md`. Nội dung file này là nguồn của nút Sổ tay lỗi; không sửa dữ liệu trong JavaScript. Một ghi chú bắt đầu bằng heading `##`, sau đó dùng các mục `### Nhóm` (tùy chọn), `### Dấu hiệu`, `### Mã sai`, `### Cách sửa`, `### Ghi nhớ`. Hai mục code phải có code fence, ví dụ:

````md
# Sổ tay lỗi · Tuần 2

## Label không nối với input

### Nhóm
HTML Form

### Dấu hiệu
Bấm nhãn nhưng ô nhập không nhận focus.

### Mã sai
```html
<label for="email">Email</label>
<input name="email">
```

### Cách sửa
```html
<label for="email">Email</label>
<input id="email" name="email">
```

### Ghi nhớ
Giá trị `for` cần khớp với `id`.
````

Lưu file khi chạy local sẽ rebuild nội dung. Bản online cập nhật sau push và workflow thành công. Thiếu hoặc để trống notebook.md sẽ hiển thị trạng thái chưa có ghi chú, không mượn lỗi từ tuần khác. Sổ tay trình bày cuộn dọc giống tài liệu Lý thuyết; code dùng chung code-wrap/code-toolbar, nút sao chép và màu cú pháp. Đặt comment giải thích nguyên nhân ngay cạnh dòng sai, dùng cú pháp comment đúng với ngôn ngữ và khai báo ngôn ngữ trong code fence. Nội dung Markdown được làm sạch trước khi đưa vào dialog.

Sổ tay chỉ viết sau khi bài có lý thuyết. Mỗi lỗi cần bám một mục cụ thể trong theory.md của cùng tuần, ghi mục đối chiếu trong Ghi nhớ và giải thích ngay cạnh dòng sai. Không tự sinh lỗi từ tên tuần trong lộ trình; thêm lý thuyết mới cần biên soạn/rà soát notebook.md tương ứng.

### Khung thực hành HTML trực tiếp

Có thể thêm code fence ngôn ngữ playground chứa mã HTML khởi đầu vào Markdown để bật editor. Khi lưu Markdown/build, web chuyển khối đó thành vùng Nội dung / Trình duyệt và editor index.html có số dòng. Người học sửa toàn bộ HTML, chạy bằng nút hoặc Ctrl/Command + Enter; bản xem trước tự cập nhật sau 300ms dừng gõ. Mã nháp lưu riêng theo bài và vị trí khung trong trình duyệt; Khôi phục trả về code từ Markdown. Hướng dẫn được lấy từ nội dung Markdown ngay trước khung. Khung tự do không chấm điểm tự động. Preview dùng iframe sandbox, loại script/tài nguyên mạng và chặn gửi form.

Các bài HTML Form có chấm điểm cũng dùng editor HTML đầy đủ và tab Nội dung/Trình duyệt. Mỗi field khai báo target (label/input) và attribute (for/id/type/required) để lấy đáp án từ DOM đã làm sạch, không so chuỗi toàn bộ code. Mỗi bài giữ một form, label và input. Mã cũ từ ô điền tự chuyển sang editor; thay đổi code sau khi đúng yêu cầu chấm lại.

Code fence playground-css hỗ trợ thực hành CSS: sửa HTML và thẻ style trong cùng file index.html. Preview giữ CSS nội bộ sau khi làm sạch, cô lập bằng sandbox/CSP; không chạy JS hay tải CSS ngoài. Nội dung hướng dẫn bám selector, cascade, specificity và BEM; mã nháp tách biệt giữa các bài.

### Quy tắc thực hành hiện tại
Mỗi file `LessonN/theory.md` gồm: tên chủ đề, Mục tiêu (kèm kiến thức cần biết trước), 1. Khái niệm và mục đích, 2. Cú pháp cơ bản, 3. Cách hoạt động, 4. Ví dụ minh họa (Yêu cầu, Code, Giải thích và kết quả), 5. Các trường hợp thường dùng, 6. Lỗi thường gặp và lưu ý, 7. Tóm tắt, 8. Bài tập thực hành, Tài liệu tham khảo. Bài tập trong lý thuyết là yêu cầu ngắn bằng Markdown; bài tập chi tiết vẫn ở `homework.md`. Không gắn editor tương tác trong lý thuyết tuần 1–4. Khi đổi heading, cập nhật liên kết ôn tập tương ứng trong `quiz.md`.

## Sổ tay ghi nhớ cá nhân

Sổ tay hiện là ghi chú do người học tự viết, theo từng tuần đã có lý thuyết. Bắt đầu trống; không dùng nội dung notebook.md cũ để điền sẵn. Các file notebook.md cũ chỉ còn là tài liệu tham khảo trong repo.

- Mở Sổ tay ghi nhớ, chọn tuần, soạn Markdown hoặc dùng các nút Tiêu đề/Đậm/Danh sách/Code.
- Tự lưu sau 500ms ngừng gõ, trước khi đổi tuần, đóng sổ hoặc rời trang. Xem trước không chạy HTML/script người học nhập.
- Tải Markdown xuất chính xác nội dung đang viết, tên so-tay-tuan-N.md.
- Dữ liệu lưu bằng localStorage theo hit-personal-notes-v1:LessonN, mỗi ghi chú tối đa 100.000 ký tự. Không có tài khoản hay đồng bộ thiết bị; xóa dữ liệu trình duyệt sẽ mất bản lưu. Hãy tải Markdown để sao lưu.
- Khi storage bị chặn/đầy, hiển thị cảnh báo và giữ bản nháp trong phiên đang mở; không báo Đã lưu khi ghi thất bại.

## Quiz cuối buổi từ Markdown

Quiz cuối bài đã được tắt theo yêu cầu: build mặc định không đưa quiz vào content.json và trang đọc không gắn component quiz. Các file LessonN/quiz.md được giữ làm ngân hàng câu hỏi tham khảo. Công cụ kiểm tra có thể đọc chúng bằng collectContent(root, {includeQuizzes:true}); các mục dưới mô tả định dạng lưu trữ.

Một câu hỏi có ID ổn định ở heading cấp 2 và đủ bốn mục như mẫu:

```markdown
# Quiz cuối Buổi 2

## label-input

### Câu hỏi
for của label cần trùng thuộc tính nào của input?

### Lựa chọn
- [ ] name
- [x] id
- [ ] type
- [ ] class

### Giải thích
for liên kết tới id. name đặt tên dữ liệu khi gửi form.

### Ôn tập
[Thẻ biểu mẫu (Forms)](theory.md#2-6-the-bieu-mau-forms)
```

- Mỗi câu cần 2–6 lựa chọn, đánh dấu đúng một dòng [x]; các dòng khác dùng [ ]. Heading ID dùng chữ thường ASCII, số, dấu gạch ngang và không trùng trong file.
- Liên kết Ôn tập phải tới một heading có thật trong theory.md của cùng bài. Build kiểm tra ID và báo rõ file/câu hỏi khi sai.
- Chọn đáp án rồi bấm Kiểm tra để xem đúng/sai và giải thích. Câu sai có link Ôn lại cuộn tới đúng mục lý thuyết trong cùng trang; lượt làm hiện tại được giữ. Bấm lại cùng liên kết vẫn cuộn tới mục đó.
- Cuối quiz hiện điểm, các phần cần ôn và nút Làm lại câu sai / Làm lại tất cả. Quiz không tự đánh dấu hoàn thành tài liệu.
- Tiến độ lưu riêng theo trình duyệt. Sửa quiz.md sẽ đổi revision và bắt đầu lượt mới; không tái sử dụng điểm của bộ câu hỏi cũ. Nếu không lưu được, quiz vẫn dùng được trong phiên.
- Quiz hiện không xuất bản trên website, kể cả khi file quiz.md có nội dung.
