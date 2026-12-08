# Hướng dẫn website ks. — kelalalasoi.github.io

> Web đang chạy tại **https://kelalalasoi.github.io** (repo `kelalalasoi/kelalalasoi.github.io`). Ở mọi chỗ bên dưới có chữ `kllls`, hãy hiểu là `kelalalasoi`.

Tài liệu này giúp bạn đưa website lên GitHub Pages và tự cập nhật nó về sau: sửa chữ, thêm ảnh, thêm link, thêm bài viết. Bạn không cần biết lập trình, chỉ cần làm theo từng bước và chép đúng các khối mẫu.

---

## 0. Lưu ý quan trọng về cái tên `kllls.github.io`

GitHub chỉ cấp địa chỉ dạng `TÊN.github.io` khi **tên repo trùng với tên tài khoản GitHub** của bạn.

- Tài khoản GitHub bạn đang dùng (theo Notion) là **`kelalalasoi`**. Nếu tạo repo `kllls.github.io` trong tài khoản này, web sẽ **không** chạy ở địa chỉ kllls.github.io.
- Có 3 cách để có địa chỉ đẹp:

| Cách | Làm gì | Địa chỉ web |
|---|---|---|
| **A. Đổi tên tài khoản** | GitHub → Settings → Account → *Change username* → `kllls` (nếu tên còn trống) | `https://kllls.github.io` |
| **B. Tạo tài khoản mới** tên `kllls` | Đăng ký tài khoản mới với username `kllls` | `https://kllls.github.io` |
| **C. Giữ tài khoản cũ** | Đặt tên repo là `kelalalasoi.github.io` | `https://kelalalasoi.github.io` |

> Nếu chọn cách A: các link cũ dạng `github.com/kelalalasoi/...` (ví dụ link dự án trong trang Projects) sẽ tự chuyển hướng một thời gian, nhưng nên sửa lại cho chắc (xem mục 4.9).
>
> Bạn cũng có thể dùng tên miền riêng **kllls.com** với bất kỳ cách nào (xem mục 5).

Phần dưới đây viết theo cách A hoặc B (username là `kllls`). Nếu bạn chọn cách C, thay `kllls` bằng `kelalalasoi` ở mọi chỗ.

---

## 1. Trong thư mục có gì

```
kelalalasoi.github.io/
├── index.html                 ← Trang chủ (có bông cúc pixel)
├── research.html              ← Research: publications, working papers, dự án, hội thảo
├── experience.html            ← Professional experience: giảng dạy, NielsenIQ, học vấn, giải thưởng
├── observations.html          ← Danh sách essay
├── semantic-satiation.html    ← Bài essay mẫu
├── about.html                 ← About me
├── assets/
│   ├── favicon.svg            ← Biểu tượng bông cúc trên tab trình duyệt
│   └── images/                ← Để ảnh vào đây
├── files/                     ← Để file PDF vào đây
├── .nojekyll                  ← File ẩn, BẮT BUỘC giữ lại
└── HUONG-DAN.md               ← Chính là file này
```

- Mỗi trang là **một file .html độc lập**: chữ, màu sắc, chú mèo đều nằm trong file đó.
- Chú mèo có ở mọi trang **trừ trang chủ**. Bông cúc **chỉ có ở trang chủ**.

---

## 2. Đưa website lên lần đầu

### Cách 1 — Dùng trình duyệt, không cần cài gì (khuyên dùng)

1. Đăng nhập GitHub bằng tài khoản `kllls`.
2. Bấm **+** (góc trên bên phải) → **New repository**.
3. Ở **Repository name**, gõ đúng: `kllls.github.io`
4. Chọn **Public**, không tick "Add a README". Bấm **Create repository**.
5. Ở trang repo trống, bấm link **uploading an existing file**.
6. Giải nén file zip, mở thư mục `kllls.github.io`, chọn **toàn bộ** file và thư mục bên trong rồi kéo thả vào trang GitHub.
   - Trên Mac: nhấn **Cmd + Shift + .** trong Finder để hiện file ẩn `.nojekyll`, rồi kéo nó vào cùng.
   - Trên Windows: File Explorer → View → tick **Hidden items**.
   - Thư mục rỗng (`files/`, `assets/images/`) đã có sẵn file `.gitkeep` bên trong nên sẽ được tải lên.
7. Kéo xuống dưới, ở ô commit gõ `First version`, bấm **Commit changes**.
8. Vào **Settings** → **Pages** (menu bên trái):
   - **Source**: *Deploy from a branch*
   - **Branch**: `main`, thư mục `/ (root)` → **Save**
9. Đợi 1–3 phút rồi mở **https://kllls.github.io**. Xong!

### Cách 2 — Dùng dòng lệnh (git)

```bash
cd đường/dẫn/tới/kllls.github.io
git init
git add .
git commit -m "First version"
git branch -M main
git remote add origin https://github.com/kllls/kllls.github.io.git
git push -u origin main
```

Sau đó bật Pages như bước 8 ở Cách 1.

### Cách 3 — Dùng GitHub Desktop (có giao diện)

1. Tải **GitHub Desktop** và đăng nhập.
2. **File → Add local repository** → chọn thư mục `kllls.github.io` → nếu được hỏi thì chọn *create a repository*.
3. Bấm **Publish repository**, bỏ tick *Keep this code private*.
4. Bật Pages như bước 8 ở Cách 1.

---

## 3. Quy trình sửa website hằng ngày

### A. Sửa nhanh ngay trên GitHub (hợp với sửa chữ, thêm link)

1. Vào `github.com/kllls/kllls.github.io` và bấm vào file cần sửa, ví dụ `research.html`.
2. Bấm biểu tượng **bút chì ✏️** (Edit this file).
3. Dùng **Ctrl + F / Cmd + F** để tìm đoạn chữ cần sửa, rồi sửa.
4. Bấm **Commit changes…** → ghi chú ngắn (ví dụ `Update teaching`) → **Commit changes**.
5. Đợi 1–2 phút rồi tải lại trang web. Nếu chưa thấy thay đổi, nhấn **Ctrl + Shift + R** (Mac: **Cmd + Shift + R**).

### B. Sửa trên máy (hợp với thay đổi lớn, thêm nhiều ảnh)

1. Mở thư mục bằng một trình soạn thảo, ví dụ **VS Code** (miễn phí).
2. Xem thử trước khi đưa lên: **nhấn đúp `index.html`** để mở bằng trình duyệt.
3. Đưa lên GitHub:
   - Dùng GitHub Desktop: viết ghi chú → **Commit to main** → **Push origin**.
   - Hoặc dùng dòng lệnh:
     ```bash
     git add .
     git commit -m "Mô tả ngắn thay đổi"
     git push
     ```

### Quy tắc vàng (tránh làm hỏng trang)

- Mỗi thẻ mở `<div ...>` phải có thẻ đóng `</div>`; `<a ...>` đi với `</a>`; `<span ...>` đi với `</span>`.
- **Sao chép cả khối** từ chỗ mở đến chỗ đóng, rồi chỉ sửa phần chữ bên trong.
- Không xoá các đoạn `<style>` và `<script>`.
- Lỡ sửa hỏng: vào file trên GitHub → **History** → chọn bản cũ → nút **⋯** → xem lại, rồi chép nội dung bản cũ đè lên.

---

## 4. Công thức cho các việc hay làm

### 4.1. Sửa chữ

Tìm (Ctrl/Cmd + F) đúng đoạn chữ đang hiện trên web và gõ đè lên. Ví dụ, để đổi câu giới thiệu ở trang chủ, mở `index.html` và tìm `Researcher. Educator. Observer.`

**Các chỗ còn để trống [trong ngoặc vuông]** mà bạn nên điền:

- `research.html`: `[working title]` (tên đề cương Ph.D), `[Add a line on how you teach it.]`, `[What you took back to the classroom.]`
- `thoughts.html`: các fragment Nº 009–011
- Câu hỏi mẫu ở trang chủ (Nº 013, 014) và 3 câu "Open questions" ở `research.html` là **câu ví dụ do tôi viết**, bạn nên thay bằng câu của mình.

Mẹo: tìm ký tự `[` để thấy tất cả chỗ còn trống.

### 4.2. Thêm hoặc sửa link

```html
<a href="https://địa-chỉ-trang.com">Chữ hiển thị ↗</a>
```

- Link tới trang khác trong web của bạn: `href="research.html"`
- Link tới một phần trong trang: `href="research.html#teaching"`
- Link tới PDF của bạn: `href="files/ten-file.pdf"`

### 4.3. Thêm ảnh

1. **Chuẩn bị ảnh:**
   - Đặt tên **không dấu, không khoảng trắng, viết thường**, ví dụ `hoi-thao-2026.jpg`.
   - Nên dưới 500 KB. Có thể nén ảnh miễn phí tại squoosh.app.
2. **Tải lên:** trên GitHub, vào thư mục `assets/images/` → **Add file → Upload files** → kéo ảnh vào → **Commit changes**.
3. **Chèn vào trang** ở chỗ bạn muốn:
   ```html
   <figure style="margin: 48px 0">
     <img src="assets/images/hoi-thao-2026.jpg" alt="Mô tả ngắn nội dung ảnh"
          style="width: 100%; height: auto; display: block; filter: grayscale(1)">
     <figcaption class="mono" style="margin-top: 12px">Fig. 1 — Chú thích ảnh</figcaption>
   </figure>
   ```
   - `filter: grayscale(1)` biến ảnh thành đen trắng cho hợp phong cách web. Muốn giữ màu thì xoá phần đó.
   - Luôn điền `alt` (mô tả ảnh) cho người dùng trình đọc màn hình.
   - **Tên file phân biệt chữ hoa và chữ thường**: `Anh.JPG` khác `anh.jpg`.

### 4.4. Đưa các file PDF về website của bạn (nên làm sớm)

Hiện một số PDF đang được lưu trên dịch vụ cũ (`img1.wsimg.com`, tức website GoDaddy cũ). Nếu bạn huỷ dịch vụ đó, các link này sẽ hỏng.

1. Tải các PDF đó về máy: bài podcasts (`1297.pdf`), luận văn Bambino, sổ tay Tinh Vân.
2. Đổi tên cho gọn, ví dụ `podcasts-fpt-2022.pdf`, `bambino-thesis.pdf`, `tinh-van-handbook.pdf`.
3. Tải lên thư mục `files/` trên GitHub.
4. Trong `research.html` và `observations.html`, tìm `img1.wsimg.com` và thay cả link bằng `files/ten-file.pdf`.

### 4.5. Thêm một bài essay mới

1. Trên GitHub, mở `semantic-satiation.html` → bấm nút **Copy raw file** (biểu tượng 2 tờ giấy).
2. Quay lại trang repo → **Add file → Create new file** → đặt tên, ví dụ `number-zero-part-1.html` → dán nội dung.
3. Sửa các phần sau:
   - `<title>…</title>`: tên bài
   - Dòng `03 / Observations / 2023` và năm viết, thời gian đọc, chủ đề ở cột trái
   - `<h1 …>` (tiêu đề) và dòng phụ in nghiêng ngay dưới
   - Nội dung bài: mỗi đoạn là `<p style="margin: 0">…</p>`, tiêu đề phụ là `<h2 class="h2">…</h2>`
   - Phần References
   - Link "Next →" ở cuối trang
4. **Commit changes.**
5. Mở `observations.html`, tìm dòng của bài cần gắn link. Bài chưa có trang riêng sẽ có dạng:
   ```html
   <div class="row"><span class="mono" …>2023</span><span class="t">The formation and development of the number 0 — Part I</span>…</div>
   ```
   Đổi `<div class="row">` thành `<a href="number-zero-part-1.html" class="row">` và đổi `</div>` ở cuối dòng đó thành `</a>`.
6. Muốn bài hiện ở trang chủ: trong `index.html`, chép một khối `<a href=… > … </a>` trong phần **From the archive** rồi sửa.

### 4.6. Thêm một bài publication (trang research.html)

Chép một khối `<div class="pub"> … </div>` trong phần Publications, dán lên đầu danh sách và sửa năm, loại bài, tiêu đề, tác giả, tạp chí, DOI. Tên của bạn được in đậm bằng `<strong …>Nguyen, T.T.C.</strong>`.

### 4.6b. (Cũ) Thêm một "Unfinished thought" — trang này đã bỏ, bỏ qua mục này

Trong `thoughts.html`, chép khối này và dán lên **đầu** danh sách (sau dòng `<section style="display: grid; …">`):

```html
<div style="display: flex; flex-direction: column; gap: 18px; padding: 36px 0 40px; border-bottom: 1px solid #C9C8C3">
<span class="mono">Nº 015 · People · Dec</span>
<p style="margin: 0; font-family: 'Cormorant Garamond', serif; font-size: 28px; line-height: 1.25">Suy nghĩ của bạn ở đây.</p>
</div>
```

Nhớ tăng số `Fragments · 014` ở đầu trang. Có thể cập nhật luôn hai fragment ở trang chủ (`index.html`, phần "Unfinished thoughts").

### 4.7. Thêm nghiên cứu, dự án, bài đọc

- **Nghiên cứu** (`research.html`): chép một khối từ `<a href="…" class="row">` đến `</a>` (hoặc `<div class="row">` đến `</div>` nếu không có link), dán vào danh sách và sửa năm, tên, mô tả, loại, trạng thái.
- **Dự án** (`projects.html`): chép một khối
  ```html
  <a href="LINK" class="card"><span class="mono">2026 · Python</span><span class="t">Tên dự án ↗</span></a>
  ```
- **Bài đọc** (`reading.html`): chép một khối
  ```html
  <div class="it"><span class="t">Tên bài báo</span><span class="a">Tác giả · Năm</span></div>
  ```
  Khối **cuối cùng** của mỗi nhóm có thêm `style="border-bottom: 1px solid #C9C8C3"` để kẻ đường dưới. Nếu thêm vào cuối nhóm thì chuyển phần này sang khối mới.
- **Công bố khoa học**: phần "Publications" trong `research.html` đang dẫn tới Google Scholar. Muốn liệt kê bài, chép một khối `class="row"` vào ngay trên phần đó.

### 4.8. Sửa mục Teaching

Trong `research.html`, tìm `Selling Skills` và `O.P. Jindal Global University`. Muốn thêm môn, chép cả khối `<div style="display: flex; flex-direction: column; gap: 8px; padding: 24px 0; …">…</div>`.

### 4.9. Đổi link mạng xã hội ở chân trang

Mở `index.html` và tìm phần `aria-label="Elsewhere"`. Mỗi dòng `<a href="…">` là một link (Google Scholar, LinkedIn, GitHub, Tableau, Kaggle). Nếu đổi username GitHub, nhớ sửa link `github.com/kelalalasoi` ở đây và trong `projects.html`.

### 4.10. Chú mèo và bông cúc

- **Mèo đi nhanh hay chậm:** trong mỗi trang có mèo, tìm `transition:transform 5s` và dòng `}, 5000);` ở cuối file. Đổi cả hai cho khớp nhau, ví dụ `8s` và `8000` để mèo đi chậm hơn.
- **Bỏ mèo khỏi một trang:** xoá cả khối `<button id="kit" … </button>` ở đầu phần body của trang đó.
- **Thêm mèo vào trang mới:** khi tạo trang bằng cách chép từ một trang có mèo (cách ở 4.5), mèo sẽ có sẵn.
- **Câu chữ của bông cúc:** trong `index.html`, tìm `Not everything needs an answer.`, `An answer.` và `Not an answer.`

### 4.11. Màu và chữ (nếu muốn chỉnh giao diện)

| Vai trò | Mã màu |
|---|---|
| Chữ chính, đường kẻ đậm | `#171717` |
| Nền | `#F1F0EC` |
| Chữ phụ | `#5C5B57` / `#3F3E3B` |
| Đường kẻ mảnh | `#C9C8C3` |
| Màu nhấn khi rê chuột qua link | `#777D73` |

Font chữ: **Cormorant Garamond** (tiêu đề), **Inter** (nội dung), **IBM Plex Mono** (nhãn nhỏ), **Silkscreen** (chữ pixel, chỉ dùng cho bông cúc).

---

## 5. Dùng tên miền riêng kllls.com (tuỳ chọn)

1. GitHub → repo → **Settings → Pages → Custom domain** → gõ `kllls.com` → **Save**. GitHub sẽ tự tạo file `CNAME`.
2. Vào nơi bạn mua tên miền (có vẻ là GoDaddy) → phần **DNS** → thêm các bản ghi:
   - 4 bản ghi **A** cho `@`: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - 1 bản ghi **CNAME** cho `www` → `kllls.github.io`
   - Xoá các bản ghi A hoặc chuyển hướng cũ đang trỏ về website GoDaddy.
3. Đợi từ vài phút đến 24 giờ, rồi tick **Enforce HTTPS** trong Settings → Pages.
4. **Trước khi đổi DNS**, làm mục 4.4 (đưa PDF về `files/`) để link không bị hỏng.

> Các địa chỉ IP trên lấy theo tài liệu GitHub Pages. Nếu GitHub cảnh báo lỗi DNS, kiểm tra lại tại docs.github.com → *Managing a custom domain for your GitHub Pages site*.

---

## 6. Lỗi thường gặp

| Hiện tượng | Cách xử lý |
|---|---|
| Trang báo **404** | Đợi thêm 2–3 phút; kiểm tra tên repo đúng là `kllls.github.io`; kiểm tra Pages đã bật nhánh `main`; file trang chủ phải tên đúng `index.html`. |
| **Ảnh không hiện** | Kiểm tra tên file và đường dẫn có khớp nhau đến từng chữ hoa, chữ thường không; ảnh phải nằm trong `assets/images/`. |
| **Giao diện vỡ** sau khi sửa | Thường do xoá mất một thẻ đóng (`</div>`, `</a>`). Vào **History** để so với bản trước. |
| Sửa rồi mà **không thấy thay đổi** | Đợi 1–2 phút; nhấn Ctrl/Cmd + Shift + R; xem tab **Actions** trong repo, có dấu ✅ là đã xong. |
| Mèo và hoa đứng yên | Máy bạn đang bật chế độ giảm chuyển động (Reduce motion). Đây là chủ đích, để tôn trọng người cần chế độ đó. |

---

## 7. Danh sách việc nên làm sau khi web chạy

- [ ] Chọn cách A, B hoặc C ở mục 0
- [ ] Đưa web lên (mục 2)
- [ ] Điền các chỗ `[ … ]` (mục 4.1)
- [ ] Thay câu ví dụ bằng câu của bạn (trang chủ, `research.html`)
- [ ] Đưa PDF về thư mục `files/` (mục 4.4)
- [ ] Tạo trang riêng cho các essay còn lại (mục 4.5)
- [ ] (Tuỳ chọn) Gắn tên miền kllls.com (mục 5)
