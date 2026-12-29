# truong-thptleduan
<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Trường THPT Lê Duẩn - Tây Ninh</title>
  <style>
    :root {
      --primary: #0b4f8c;
      --primary-dark: #073663;
      --accent: #e63946;
      --gold: #f4b400;
      --bg: #f4f7fb;
      --card: #ffffff;
      --text: #1f2937;
      --muted: #6b7280;
      --radius: 12px;
      --shadow: 0 6px 20px rgba(11, 79, 140, 0.08);
    }

    * { box-sizing: border-box; margin: 0; padding: 0; }
    html { scroll-behavior: smooth; }
    body {
      font-family: "Segoe UI", Roboto, Arial, sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.65;
    }

    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 18px 20px;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.15);
    }
    .header-inner {
      max-width: 1080px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 14px;
    }
    .header-inner img {
      width: 56px;
      height: 56px;
      border-radius: 50%;
      background: #fff;
      object-fit: cover;
      border: 2px solid var(--gold);
      flex-shrink: 0;
    }
    header h1 { font-size: 1.7rem; letter-spacing: 0.4px; }
    header p { font-size: 0.95rem; opacity: 0.92; }

    nav {
      background-color: var(--primary-dark);
      padding: 10px 16px;
      position: sticky;
      top: 0;
      z-index: 100;
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 10px;
    }
    nav a {
      color: #fff;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.92rem;
      padding: 6px 12px;
      border-radius: 6px;
      transition: background 0.2s;
    }
    nav a:hover { background-color: rgba(255, 255, 255, 0.2); }
    nav a.ext-link { background-color: var(--gold); color: #1f2937; }

    main { max-width: 1080px; margin: 28px auto; padding: 0 16px 40px; }
    section {
      background: var(--card);
      border-radius: var(--radius);
      padding: 24px;
      margin-bottom: 24px;
      box-shadow: var(--shadow);
      border: 1px solid rgba(11, 79, 140, 0.08);
    }
    h2 {
      color: var(--primary-dark);
      font-size: 1.4rem;
      border-left: 5px solid var(--accent);
      padding-left: 12px;
      margin-bottom: 16px;
    }
    h3 { color: var(--primary); font-size: 1.12rem; margin: 14px 0 8px; }
    p { margin-bottom: 10px; }
    mark { background-color: #fff3b0; padding: 2px 6px; border-radius: 4px; }
    blockquote {
      background-color: #eff6ff;
      border-left: 4px solid var(--primary);
      padding: 12px 16px;
      margin: 14px 0;
      font-style: italic;
      color: var(--primary-dark);
      border-radius: 0 8px 8px 0;
    }
    ul, ol { padding-left: 24px; margin-bottom: 12px; }
    li { margin-bottom: 6px; }

    .btn-link {
      display: inline-block;
      margin-top: 6px;
      padding: 10px 18px;
      background-color: var(--primary);
      color: #fff;
      text-decoration: none;
      font-weight: 600;
      border-radius: 8px;
      transition: background 0.2s, transform 0.2s;
    }
    .btn-link:hover { background-color: var(--primary-dark); transform: translateY(-2px); }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; margin-top: 10px; font-size: 0.95rem; }
    th, td { border: 1px solid #d1d5db; padding: 10px 12px; text-align: left; }
    thead th { background-color: var(--primary); color: #fff; }
    tbody tr:nth-child(even) { background-color: #f8fafc; }
    tbody tr:hover { background-color: #e0f2fe; }

    fieldset {
      border: 2px solid #bfdbfe;
      border-radius: 10px;
      padding: 18px;
      background-color: #f8fbff;
    }
    legend { color: var(--primary-dark); font-weight: 700; padding: 0 10px; }
    .form-group { margin-bottom: 14px; }
    label.field-label { display: block; font-weight: 600; margin-bottom: 6px; }
    input[type="text"], input[type="email"], input[type="date"], select, textarea {
      width: 100%;
      padding: 10px 12px;
      border: 1px solid #cbd5e1;
      border-radius: 8px;
      font-size: 0.95rem;
      font-family: inherit;
    }
    .inline-options { display: flex; flex-wrap: wrap; gap: 16px; }
    .inline-options label { display: flex; align-items: center; gap: 6px; cursor: pointer; }
    .form-actions { display: flex; gap: 12px; margin-top: 16px; }
    input[type="submit"], input[type="reset"] {
      padding: 10px 22px;
      border: none;
      border-radius: 8px;
      font-weight: 600;
      font-size: 0.95rem;
      cursor: pointer;
    }
    input[type="submit"] { background-color: var(--primary); color: #fff; }
    input[type="reset"] { background-color: #e5e7eb; color: #1f2937; }

    .gallery {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
      gap: 16px;
      margin-top: 12px;
    }
    .gallery figure {
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      overflow: hidden;
      cursor: pointer;
      transition: transform 0.2s, box-shadow 0.2s;
    }
    .gallery figure:hover { transform: translateY(-3px); box-shadow: 0 8px 18px rgba(11, 79, 140, 0.12); }
    .gallery img { width: 100%; height: 185px; object-fit: cover; display: block; background: #e5e7eb; }
    .gallery figcaption { padding: 10px 12px; font-size: 0.88rem; font-weight: 500; }

    .lightbox {
      display: none;
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.88);
      z-index: 2000;
      align-items: center;
      justify-content: center;
      padding: 20px;
    }
    .lightbox.active { display: flex; }
    .lightbox img { max-width: 92%; max-height: 85vh; border-radius: 10px; }
    .lightbox-close {
      position: absolute;
      top: 18px;
      right: 24px;
      font-size: 2rem;
      color: #fff;
      background: none;
      border: none;
      cursor: pointer;
    }

    .iframe-container {
      width: 100%;
      height: 420px;
      border: 2px solid #cbd5e1;
      border-radius: 10px;
      overflow: hidden;
      margin-top: 12px;
      background-color: #e5e7eb;
    }
    iframe { width: 100%; height: 100%; border: 0; }
    .note { font-size: 0.85rem; color: var(--muted); margin-top: 8px; }

    footer {
      background-color: var(--primary-dark);
      color: #e5e7eb;
      text-align: center;
      padding: 22px 16px;
      font-size: 0.9rem;
    }
    footer a { color: var(--gold); text-decoration: none; font-weight: 600; }
  </style>
</head>
<body>
  <header>
    <div class="header-inner">
      <img src="IMG_7405.png" alt="Logo trường" onerror="this.style.display='none'" />
      <div>
        <h1>TRƯỜNG THPT LÊ DUẨN</h1>
        <p><b>Tỉnh Tây Ninh</b> — <i>Ươm mầm tri thức, vững bước tương lai</i></p>
      </div>
    </div>
  </header>

  <nav>
    <a href="#gioi-thieu">Giới thiệu</a>
    <a href="#danh-sach">Hoạt động &amp; Danh sách</a>
    <a href="#bang-thong-tin">Bảng thông tin</a>
    <a href="#dang-ky">Form đăng ký</a>
    <a href="#thu-vien-anh">Thư viện ảnh</a>
    <a href="#nhung-trang">Iframe</a>
    <a class="ext-link" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">
      Cổng thông tin trường ↗
    </a>
  </nav>

  <main>
    <section id="gioi-thieu">
      <h2>1. Giới Thiệu Chung (Định dạng chữ &amp; Liên kết)</h2>
      <p>
        <b>Trường THPT Lê Duẩn</b> là cơ sở giáo dục trung học phổ thông tại huyện Tân Châu, tỉnh Tây Ninh.
        Với truyền thống <u>dạy tốt – học tốt</u>, nhà trường luôn chú trọng xây dựng môi trường học tập
        <mark>thân thiện, năng động và sáng tạo</mark>.
      </p>
      <p>
        <i>Dưới sự chỉ đạo của Ban Giám hiệu</i> cùng đội ngũ giáo viên tận tâm, nhiều thế hệ học sinh
        đã đạt thành tích cao trong học tập và các phong trào cấp tỉnh.
        <small>(Cập nhật cho năm học 2026 – 2027)</small>
      </p>
      <blockquote>“Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.” — Hồ Chí Minh</blockquote>
      <p>
        Trang chính thức:
        <a class="btn-link" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">
          http://thptleduan.giaoductayninh.vn/
        </a>
      </p>
    </section>

    <section id="danh-sach">
      <h2>2. Hoạt Động &amp; Công Tác Đoàn (Danh sách)</h2>
      <h3>A. Các phong trào nổi bật (&lt;ul&gt;)</h3>
      <ul>
        <li>Chuyên mục <b>“Mỗi tuần một câu chuyện”</b> rèn luyện kỹ năng sống và bài học đạo đức.</li>
        <li>CLB Âm nhạc và Hội diễn văn nghệ <i>Giai Điệu Tuổi Hồng</i> chào mừng ngày 20/11 và 26/3.</li>
        <li>Chương trình hướng nghiệp &amp; trao học bổng khuyến học <b>“Ánh Sáng Tân Hưng”</b>.</li>
        <li>Hội thao bóng đá, kéo co, trò chơi dân gian gắn kết các chi đoàn.</li>
      </ul>

      <h3>B. Tiêu chí xét danh hiệu “Học sinh 3 tốt” (&lt;ol&gt;)</h3>
      <ol>
        <li><b>Đạo đức tốt:</b> Điểm rèn luyện loại Tốt, tích cực tham gia hoạt động Đoàn – Hội.</li>
        <li><b>Học tập tốt:</b> Đạt học lực Giỏi trở lên, có tinh thần tự học và sáng tạo.</li>
        <li><b>Thể lực tốt:</b> Đạt chuẩn rèn luyện thể chất hoặc tham gia giải thể thao cấp trường/tỉnh.</li>
      </ol>
    </section>

    <section id="bang-thong-tin">
      <h2>3. Cơ Cấu Nhân Sự &amp; Lịch Hoạt Động (Bảng)</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>STT</th>
              <th>Chức vụ / Chương trình</th>
              <th>Người phụ trách / Chi tiết</th>
              <th>Thời gian</th>
            </tr>
          </thead>
          <tbody>
            <tr><td>1</td><td>Hiệu trưởng</td><td>Thầy Nguyễn Hải Nguyên</td><td>Năm học 2026 – 2027</td></tr>
            <tr><td>2</td><td>Phó Hiệu trưởng</td><td>Cô Hoàng Thị Thanh Vân</td><td>Năm học 2026 – 2027</td></tr>
            <tr><td>3</td><td>Bí thư Đoàn trường</td><td>Thầy Nguyễn Tuấn Tuyến</td><td>Nhiệm kỳ hiện tại</td></tr>
            <tr><td>4</td><td>Phó Bí thư Đoàn trường</td><td>Cô Trần Thị Thùy Dương</td><td>Nhiệm kỳ hiện tại</td></tr>
            <tr><td>5</td><td>Tiếp sức mùa thi</td><td>Hỗ trợ thí sinh kỳ thi tuyển sinh 10 &amp; THPT</td><td>Tháng 06/2026</td></tr>
          </tbody>
        </table>
      </div>
    </section>

    <section id="dang-ky">
      <h2>4. Phiếu Đăng Ký Tham Gia Hoạt Động Đoàn (Form)</h2>
      <form onsubmit="alert('Đăng ký thành công! Cảm ơn bạn đã gửi thông tin.'); return false;">
        <fieldset>
          <legend>Thông tin đoàn viên / học sinh</legend>
          <div class="form-group">
            <label class="field-label" for="hoten">Họ và tên:</label>
            <input type="text" id="hoten" name="hoten" placeholder="Nhập họ và tên của bạn" required />
          </div>
          <div class="form-group">
            <label class="field-label" for="email">Email liên hệ:</label>
            <input type="email" id="email" name="email" placeholder="example@gmail.com" required />
          </div>
          <div class="form-group">
            <label class="field-label" for="ngaysinh">Ngày sinh:</label>
            <input type="date" id="ngaysinh" name="ngaysinh" />
          </div>
          <div class="form-group">
            <label class="field-label" for="lop">Lớp / Khối:</label>
            <select id="lop" name="lop">
              <option value="10">Khối 10</option>
              <option value="11">Khối 11</option>
              <option value="12" selected>Khối 12</option>
            </select>
          </div>
          <div class="form-group">
            <span class="field-label">Giới tính:</span>
            <div class="inline-options">
              <label><input type="radio" name="gioitinh" value="nam" /> Nam</label>
              <label><input type="radio" name="gioitinh" value="nu" checked /> Nữ</label>
            </div>
          </div>
          <div class="form-group">
            <span class="field-label">Hoạt động muốn tham gia:</span>
            <div class="inline-options">
              <label><input type="checkbox" name="hd" value="vannghe" /> Văn nghệ</label>
              <label><input type="checkbox" name="hd" value="thethao" /> Thể thao / Kéo co</label>
              <label><input type="checkbox" name="hd" value="tinhnguyen" /> Tiếp sức mùa thi</label>
              <label><input type="checkbox" name="hd" value="hocbong" /> Hướng nghiệp</label>
            </div>
          </div>
          <div class="form-group">
            <label class="field-label" for="ghichu">Ghi chú / Đề xuất:</label>
            <textarea id="ghichu" name="ghichu" rows="3" placeholder="Nhập lời nhắn hoặc câu hỏi của bạn..."></textarea>
          </div>
          <div class="form-actions">
            <input type="submit" value="Gửi đăng ký" />
            <input type="reset" value="Nhập lại" />
          </div>
        </fieldset>
      </form>
    </section>

    <section id="thu-vien-anh">
      <h2>5. Thư Viện Hình Ảnh</h2>
      <p>Nhấn vào từng ảnh để xem phóng to:</p>
      <div class="gallery">
        <figure onclick="openLightbox('IMG_7407.jpeg')"><img src="IMG_7407.jpeg" alt="Lễ Khai giảng năm học 2026-2027" /><figcaption>Lễ Khai giảng năm học 2026 – 2027</figcaption></figure>
        <figure onclick="openLightbox('IMG_7406.jpeg')"><img src="IMG_7406.jpeg" alt="Chương trình hướng nghiệp Ánh Sáng Tân Hưng" /><figcaption>Hướng nghiệp &amp; Học bổng "Ánh Sáng Tân Hưng"</figcaption></figure>
        <figure onclick="openLightbox('IMG_7404.jpeg')"><img src="IMG_7404.jpeg" alt="Giao lưu diễn giả hướng nghiệp" /><figcaption>Chia sẻ "Bạn nên làm gì sau khi tốt nghiệp?"</figcaption></figure>
        <figure onclick="openLightbox('IMG_7403.jpeg')"><img src="IMG_7403.jpeg" alt="Tuyên truyền pháp luật dưới cờ" /><figcaption>Sinh hoạt tuyên truyền pháp luật tại sân trường</figcaption></figure>
        <figure onclick="openLightbox('IMG_7402.jpeg')"><img src="IMG_7402.jpeg" alt="Cùng bạn chọn ngành nghề trong kỷ nguyên số" /><figcaption>Tư vấn chọn ngành nghề trong kỷ nguyên số</figcaption></figure>
        <figure onclick="openLightbox('IMG_7401.jpeg')"><img src="IMG_7401.jpeg" alt="Giai Điệu Tuổi Hồng 20/11" /><figcaption>Văn nghệ "Giai Điệu Tuổi Hồng" 20/11</figcaption></figure>
        <figure onclick="openLightbox('IMG_7400.jpeg')"><img src="IMG_7400.jpeg" alt="Tiếp sức mùa thi 2026" /><figcaption>Chiến dịch Tiếp sức mùa thi 2026</figcaption></figure>
        <figure onclick="openLightbox('IMG_7399.jpeg')"><img src="IMG_7399.jpeg" alt="Đại hội Đại biểu Đoàn TNCS Hồ Chí Minh" /><figcaption>Đại hội Đại biểu Đoàn trường</figcaption></figure>
        <figure onclick="openLightbox('IMG_7398.jpeg')"><img src="IMG_7398.jpeg" alt="Sinh hoạt giao lưu đoàn viên" /><figcaption>Sinh hoạt giao lưu cùng lực lượng vũ trang</figcaption></figure>
      </div>
    </section>

    <section id="nhung-trang">
      <h2>6. Nhúng Cổng Thông Tin Nhà Trường (Iframe)</h2>
      <p>
        Khung <code>&lt;iframe&gt;</code> bên dưới liên kết trực tiếp tới
        <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">
          http://thptleduan.giaoductayninh.vn/
        </a>.
      </p>
      <div class="iframe-container">
        <iframe src="http://thptleduan.giaoductayninh.vn/" title="Cổng thông tin Trường THPT Lê Duẩn" loading="lazy"></iframe>
      </div>
      <p class="note">
        * Nếu trang đích bị chặn trong iframe trên GitHub Pages (HTTPS/HTTP), hãy bấm nút <b>Cổng thông tin trường ↗</b> ở thanh menu.
      </p>
    </section>
  </main>

  <div class="lightbox" id="lightbox" onclick="closeLightbox()">
    <button class="lightbox-close" aria-label="Đóng">&times;</button>
    <img id="lightboxImg" src="" alt="Ảnh phóng to" />
  </div>

  <footer>
    <p>&copy; 2026 Trường THPT Lê Duẩn – Tây Ninh</p>
    <p>Trang chính thức: <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a></p>
  </footer>

  <script>
    function openLightbox(src) {
      document.getElementById("lightboxImg").src = src;
      document.getElementById("lightbox").classList.add("active");
    }
    function closeLightbox() {
      document.getElementById("lightbox").classList.remove("active");
    }
  </script>
</body>
</html>
