<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Trường THPT Lê Duẩn - Tây Ninh</title>
<style>
:root { --navy:#0a2e5c; --blue:#1565c0; --gold:#fbbf24; --rose:#e11d48; --bg:#eef4fb; --card:#fff; --text:#0f172a; --muted:#64748b; --radius:16px; --shadow:0 12px 30px rgba(10,46,92,.1); }
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:"Segoe UI",Roboto,Arial,sans-serif;background:radial-gradient(circle at top right,#dbeafe,var(--bg) 45%);color:var(--text);line-height:1.65}
.hero{background:linear-gradient(125deg,#071d3a 0%,var(--navy) 48%,var(--blue) 100%);color:#fff;padding:34px 20px}
.hero-inner{max-width:1120px;margin:0 auto;display:flex;align-items:center;justify-content:center;gap:18px;flex-wrap:wrap;text-align:center}
.logo-box{width:78px;height:78px;border-radius:50%;background:#fff;padding:3px;border:3px solid var(--gold);overflow:hidden;flex-shrink:0}
.logo-box img,.logo-box canvas{width:100%;height:100%;border-radius:50%;object-fit:cover;display:block}
.hero h1{font-size:2rem}
.hero p{opacity:.95;margin-top:4px}
.badge-row{display:flex;gap:10px;flex-wrap:wrap;justify-content:center;margin-top:12px}
.badge{background:rgba(255,255,255,.15);border:1px solid rgba(255,255,255,.3);padding:4px 12px;border-radius:999px;font-size:.82rem;font-weight:600}
nav{background:rgba(7,29,58,.96);padding:10px 16px;position:sticky;top:0;z-index:200;display:flex;flex-wrap:wrap;justify-content:center;gap:8px}
nav a{color:#e2e8f0;text-decoration:none;font-weight:600;font-size:.88rem;padding:7px 13px;border-radius:999px}
nav a.ext-link{background:linear-gradient(135deg,#fde047,var(--gold));color:#0f172a}
main{max-width:1120px;margin:26px auto;padding:0 16px 48px}
.stats{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:14px;margin-bottom:24px}
.stat-card{background:var(--card);border-radius:14px;padding:16px 18px;box-shadow:var(--shadow);border-bottom:4px solid var(--blue)}
.stat-card strong{display:block;font-size:1.25rem;color:var(--navy)}
.stat-card span{font-size:.86rem;color:var(--muted)}
section{background:var(--card);border-radius:var(--radius);padding:26px;margin-bottom:24px;box-shadow:var(--shadow);scroll-margin-top:68px}
h2{color:var(--navy);font-size:1.38rem;display:flex;align-items:center;gap:10px;margin-bottom:16px;padding-bottom:10px;border-bottom:2px solid #e2e8f0}
h2::before{content:"";width:6px;height:24px;border-radius:4px;background:linear-gradient(180deg,var(--rose),var(--gold))}
h3{color:var(--blue);font-size:1.08rem;margin:14px 0 8px}
p{margin-bottom:10px}
mark{background:#fef08a;padding:2px 7px;border-radius:5px}
blockquote{background:#f0f7ff;border-left:4px solid var(--blue);padding:14px 18px;margin:14px 0;font-style:italic;color:var(--navy);border-radius:0 12px 12px 0}
ul,ol{padding-left:24px;margin-bottom:12px}
li{margin-bottom:6px}
.btn-link{display:inline-block;margin-top:6px;padding:10px 18px;background:linear-gradient(135deg,var(--blue),var(--navy));color:#fff;text-decoration:none;font-weight:600;border-radius:10px;word-break:break-all}
.table-wrap{overflow-x:auto;border-radius:12px;border:1px solid #dbeafe}
table{width:100%;border-collapse:collapse;min-width:540px}
th,td{padding:12px 14px;text-align:left;border-bottom:1px solid #e2e8f0}
thead th{background:linear-gradient(135deg,var(--navy),var(--blue));color:#fff}
tbody tr:nth-child(even){background:#f8fbff}
fieldset{border:2px solid #bfdbfe;border-radius:14px;padding:20px;background:#f8fbff}
legend{color:var(--navy);font-weight:700;padding:0 10px}
.form-grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:14px}
.form-group{margin-bottom:14px}
label.field-label{display:block;font-weight:600;margin-bottom:6px;color:var(--navy)}
input[type="text"],input[type="email"],input[type="date"],select,textarea{width:100%;padding:11px 13px;border:1.5px solid #cbd5e1;border-radius:10px;font-size:.95rem;font-family:inherit;background:#fff}
.inline-options{display:flex;flex-wrap:wrap;gap:16px}
.inline-options label{display:flex;align-items:center;gap:6px;cursor:pointer}
.form-actions{display:flex;flex-wrap:wrap;gap:12px;margin-top:8px}
button[type="submit"],input[type="reset"]{padding:11px 22px;border:none;border-radius:10px;font-weight:700;font-size:.95rem;cursor:pointer;font-family:inherit}
button[type="submit"]{background:linear-gradient(135deg,var(--blue),var(--navy));color:#fff}
input[type="reset"]{background:#e2e8f0;color:#0f172a}
.form-msg{display:none;margin-top:14px;padding:12px 16px;background:#dcfce7;color:#166534;border:1px solid #86efac;border-radius:10px;font-weight:600}
.gallery{display:grid;grid-template-columns:repeat(auto-fit,minmax(240px,1fr));gap:18px;margin-top:12px}
.gallery figure{background:#f8fafc;border:1px solid #e2e8f0;border-radius:14px;overflow:hidden;cursor:pointer}
.media-slot{position:relative;width:100%;height:195px;background:#e2e8f0}
.media-slot img,.media-slot canvas{width:100%;height:100%;object-fit:cover;display:block}
.media-slot canvas{display:none}
.media-slot.is-fallback img{display:none}
.media-slot.is-fallback canvas{display:block}
.gallery figcaption{padding:12px;font-size:.9rem;font-weight:600;color:var(--navy)}
.tag-fallback{display:block;margin-top:4px;font-size:.76rem;color:var(--muted);font-weight:500}
.lightbox{display:none;position:fixed;inset:0;background:rgba(2,6,23,.9);z-index:2000;align-items:center;justify-content:center;padding:20px}
.lightbox.active{display:flex}
.lightbox img{max-width:92%;max-height:85vh;border-radius:12px}
.lightbox-close{position:absolute;top:18px;right:24px;font-size:2.2rem;color:#fff;background:none;border:none;cursor:pointer}
.iframe-container{width:100%;height:420px;border:2px solid #cbd5e1;border-radius:14px;overflow:hidden;margin-top:12px;background:#f1f5f9}
iframe{width:100%;height:100%;border:0}
.note{font-size:.86rem;color:var(--muted);margin-top:10px}
footer{background:linear-gradient(135deg,#071d3a,var(--navy));color:#e2e8f0;text-align:center;padding:24px 16px;font-size:.92rem}
footer a{color:var(--gold);text-decoration:none;font-weight:600;word-break:break-all}
</style>
</head>
<body>

<header class="hero">
  <div class="hero-inner">
    <div class="logo-box" id="logoBox">
      <img data-file="IMG_7405.png" data-title="LÊ DUẨN" data-c1="#0a2e5c" data-c2="#1565c0" src="IMG_7405.png" alt="Logo trường" />
      <canvas width="200" height="200"></canvas>
    </div>
    <div>
      <h1>TRƯỜNG THPT LÊ DUẨN</h1>
      <p><b>Tỉnh Tây Ninh</b> — <i>Ươm mầm tri thức, vững bước tương lai</i></p>
      <div class="badge-row">
        <span class="badge">Năm học 2026 – 2027</span>
        <span class="badge">Học sinh 3 tốt</span>
        <span class="badge">Tuổi trẻ năng động</span>
      </div>
    </div>
  </div>
</header>

<nav aria-label="Điều hướng chính">
  <a href="#gioi-thieu">Giới thiệu</a>
  <a href="#danh-sach">Hoạt động</a>
  <a href="#bang-thong-tin">Nhân sự</a>
  <a href="#dang-ky">Đăng ký</a>
  <a href="#thu-vien-anh">Thư viện ảnh</a>
  <a href="#nhung-trang">Iframe</a>
  <a class="ext-link" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">Cổng thông tin trường ↗</a>
</nav>

<main>
  <div class="stats">
    <div class="stat-card"><strong>Thầy Hồng</strong><span>Hiệu trưởng nhà trường</span></div>
    <div class="stat-card"><strong>10 Ảnh</strong><span>Kho tư liệu sự kiện &amp; logo</span></div>
    <div class="stat-card"><strong>3 Tốt</strong><span>Đạo đức – Học tập – Thể lực</span></div>
    <div class="stat-card"><strong>2026–2027</strong><span>Năm học triển khai</span></div>
  </div>

  <section id="gioi-thieu">
    <h2>1. Giới Thiệu Chung (Định dạng chữ &amp; Liên kết)</h2>
    <p><b>Trường THPT Lê Duẩn</b> là cơ sở giáo dục trung học phổ thông tại Tây Ninh. Với truyền thống <u>dạy tốt – học tốt</u>, nhà trường luôn xây dựng môi trường học tập <mark>thân thiện, năng động và sáng tạo</mark>.</p>
    <p><i>Dưới sự lãnh đạo của Hiệu trưởng Thầy Hồng</i> cùng tập thể sư phạm tận tâm, học sinh nhà trường tích cực học tập và tham gia phong trào. <small>(Cập nhật năm học 2026 – 2027)</small></p>
    <blockquote>“Vì lợi ích mười năm thì phải trồng cây, vì lợi ích trăm năm thì phải trồng người.” — Hồ Chí Minh</blockquote>
    <p>Cổng thông tin chính thức: <a class="btn-link" href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a></p>
  </section>

  <section id="danh-sach">
    <h2>2. Hoạt Động &amp; Công Tác Đoàn (Danh sách)</h2>
    <h3>A. Các phong trào nổi bật (&lt;ul&gt;)</h3>
    <ul>
      <li>Chuyên mục <b>“Mỗi tuần một câu chuyện”</b> rèn luyện kỹ năng sống và đạo đức.</li>
      <li>Hội diễn văn nghệ <i>Giai Điệu Tuổi Hồng</i> chào mừng 20/11 và 26/3.</li>
      <li>Chương trình hướng nghiệp &amp; trao học bổng khuyến học <b>“Ánh Sáng Tân Hưng”</b>.</li>
      <li>Hội thao bóng đá, kéo co, trò chơi dân gian gắn kết các chi đoàn.</li>
    </ul>
    <h3>B. Tiêu chí “Học sinh 3 tốt” (&lt;ol&gt;)</h3>
    <ol>
      <li><b>Đạo đức tốt:</b> Rèn luyện tốt, tích cực hoạt động Đoàn – Hội.</li>
      <li><b>Học tập tốt:</b> Kết quả học tập cao, chủ động sáng tạo.</li>
      <li><b>Thể lực tốt:</b> Đạt chuẩn rèn luyện thể chất hoặc giải thể thao.</li>
    </ol>
  </section>

  <section id="bang-thong-tin">
    <h2>3. Cơ Cấu Nhân Sự &amp; Lịch Hoạt Động (Bảng)</h2>
    <div class="table-wrap">
      <table>
        <thead>
          <tr><th>STT</th><th>Chức vụ / Chương trình</th><th>Phụ trách / Chi tiết</th><th>Thời gian</th></tr>
        </thead>
        <tbody>
          <tr><td>1</td><td>Hiệu trưởng</td><td>Thầy Hồng</td><td>Năm học 2026 – 2027</td></tr>
          <tr><td>2</td><td>Phó Hiệu trưởng</td><td>Cô Hoàng Thị Thanh Vân</td><td>Năm học 2026 – 2027</td></tr>
          <tr><td>3</td><td>Bí thư Đoàn trường</td><td>Thầy Nguyễn Tuấn Tuyến</td><td>Nhiệm kỳ hiện tại</td></tr>
          <tr><td>4</td><td>Phó Bí thư Đoàn trường</td><td>Cô Trần Thị Thùy Dương</td><td>Nhiệm kỳ hiện tại</td></tr>
          <tr><td>5</td><td>Tiếp sức mùa thi</td><td>Hỗ trợ thí sinh tuyển sinh 10 &amp; THPT</td><td>Tháng 06/2026</td></tr>
        </tbody>
      </table>
    </div>
  </section>

  <section id="dang-ky">
    <h2>4. Phiếu Đăng Ký Tham Gia Hoạt Động Đoàn (Form)</h2>
    <form id="registerForm">
      <fieldset>
        <legend>Thông tin đoàn viên / học sinh</legend>
        <div class="form-grid">
          <div class="form-group"><label class="field-label" for="hoten">Họ và tên:</label><input type="text" id="hoten" name="hoten" placeholder="Nhập họ và tên" required /></div>
          <div class="form-group"><label class="field-label" for="email">Email liên hệ:</label><input type="email" id="email" name="email" placeholder="example@gmail.com" required /></div>
          <div class="form-group"><label class="field-label" for="ngaysinh">Ngày sinh:</label><input type="date" id="ngaysinh" name="ngaysinh" /></div>
          <div class="form-group"><label class="field-label" for="lop">Lớp / Khối:</label><select id="lop" name="lop"><option value="10">Khối 10</option><option value="11">Khối 11</option><option value="12" selected>Khối 12</option></select></div>
        </div>
        <div class="form-group"><span class="field-label">Giới tính:</span><div class="inline-options"><label><input type="radio" name="gioitinh" value="nam" /> Nam</label><label><input type="radio" name="gioitinh" value="nu" checked /> Nữ</label></div></div>
        <div class="form-group"><span class="field-label">Hoạt động muốn tham gia:</span><div class="inline-options"><label><input type="checkbox" name="hd" value="vannghe" /> Văn nghệ</label><label><input type="checkbox" name="hd" value="thethao" /> Thể thao / Kéo co</label><label><input type="checkbox" name="hd" value="tinhnguyen" /> Tiếp sức mùa thi</label><label><input type="checkbox" name="hd" value="hocbong" /> Hướng nghiệp</label></div></div>
        <div class="form-group"><label class="field-label" for="ghichu">Ghi chú / Đề xuất:</label><textarea id="ghichu" name="ghichu" rows="3" placeholder="Nhập lời nhắn hoặc câu hỏi..."></textarea></div>
        <div class="form-actions"><button type="submit">Gửi đăng ký</button><input type="reset" value="Nhập lại" /></div>
        <div class="form-msg" id="formMsg">Đăng ký thành công! Cảm ơn bạn đã gửi thông tin.</div>
      </fieldset>
    </form>
  </section>

  <section id="thu-vien-anh">
    <h2>5. Thư Viện Hình Ảnh</h2>
    <p>Nếu đã tải ảnh lên cùng thư mục với <code>index.html</code> thì hiện ảnh thật; nếu chưa có file thì tự vẽ ảnh nền dự phòng.</p>
    <div class="gallery">
      <figure><div class="media-slot"><img data-file="IMG_7407.jpeg" data-title="KHAI GIẢNG" data-c1="#0a2e5c" data-c2="#1565c0" src="IMG_7407.jpeg" alt="Lễ Khai giảng" /><canvas width="800" height="500"></canvas></div><figcaption>Lễ Khai giảng năm học 2026 – 2027<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7406.jpeg" data-title="ÁNH SÁNG TÂN HƯNG" data-c1="#9d174d" data-c2="#f43f5e" src="IMG_7406.jpeg" alt="Ánh Sáng Tân Hưng" /><canvas width="800" height="500"></canvas></div><figcaption>Hướng nghiệp &amp; Học bổng "Ánh Sáng Tân Hưng"<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7403.jpeg" data-title="PHÁP LUẬT" data-c1="#065f46" data-c2="#10b981" src="IMG_7403.jpeg" alt="Tuyên truyền pháp luật" /><canvas width="800" height="500"></canvas></div><figcaption>Sinh hoạt tuyên truyền pháp luật tại sân trường<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7402.jpeg" data-title="KỶ NGUYÊN SỐ" data-c1="#1e3a8a" data-c2="#06b6d4" src="IMG_7402.jpeg" alt="Chọn ngành nghề" /><canvas width="800" height="500"></canvas></div><figcaption>Tư vấn chọn ngành nghề trong kỷ nguyên số<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7401.jpeg" data-title="TUỔI HỒNG" data-c1="#7c2d12" data-c2="#f59e0b" src="IMG_7401.jpeg" alt="Giai Điệu Tuổi Hồng" /><canvas width="800" height="500"></canvas></div><figcaption>Văn nghệ "Giai Điệu Tuổi Hồng" 20/11<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7400.jpeg" data-title="MÙA THI 2026" data-c1="#1d4ed8" data-c2="#38bdf8" src="IMG_7400.jpeg" alt="Tiếp sức mùa thi" /><canvas width="800" height="500"></canvas></div><figcaption>Chiến dịch Tiếp sức mùa thi 2026<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7399.jpeg" data-title="ĐẠI HỘI ĐOÀN" data-c1="#312e81" data-c2="#6366f1" src="IMG_7399.jpeg" alt="Đại hội Đoàn" /><canvas width="800" height="500"></canvas></div><figcaption>Đại hội Đại biểu Đoàn trường<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7398.jpeg" data-title="GIAO LƯU" data-c1="#14532d" data-c2="#22c55e" src="IMG_7398.jpeg" alt="Sinh hoạt giao lưu" /><canvas width="800" height="500"></canvas></div><figcaption>Sinh hoạt giao lưu cùng lực lượng vũ trang<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_7067.jpg" data-title="LƯU NIỆM" data-c1="#0f172a" data-c2="#475569" src="IMG_7067.jpg" alt="Lưu niệm tập thể" /><canvas width="800" height="500"></canvas></div><figcaption>Lưu niệm tập thể lớp &amp; khen thưởng<span class="tag-fallback"></span></figcaption></figure>
      <figure><div class="media-slot"><img data-file="IMG_6111.jpeg" data-title="KÉO CO" data-c1="#991b1b" data-c2="#ef4444" src="IMG_6111.jpeg" alt="Hội thao kéo co" /><canvas width="800" height="500"></canvas></div><figcaption>Hội thao kéo co tại sân trường<span class="tag-fallback"></span></figcaption></figure>
    </div>
  </section>

  <section id="nhung-trang">
    <h2>6. Nhúng Cổng Thông Tin Nhà Trường (Iframe)</h2>
    <p>Khung <code>&lt;iframe&gt;</code> liên kết tới <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a>.</p>
    <div class="iframe-container"><iframe src="http://thptleduan.giaoductayninh.vn/" title="Cổng thông tin Trường THPT Lê Duẩn"></iframe></div>
    <p class="note">* Nếu khung bị chặn trên GitHub Pages do khác giao thức HTTPS/HTTP, bấm <b>Cổng thông tin trường ↗</b> ở thanh menu.</p>
  </section>
</main>

<div class="lightbox" id="lightbox" role="dialog" aria-modal="true" aria-label="Xem ảnh phóng to">
  <button class="lightbox-close" id="lightboxClose" aria-label="Đóng">&times;</button>
  <img id="lightboxImg" src="" alt="Ảnh phóng to" />
</div>

<footer>
  <p>&copy; 2026 Trường THPT Lê Duẩn – Tây Ninh | Hiệu trưởng: Thầy Hồng</p>
  <p>Trang chính thức: <a href="http://thptleduan.giaoductayninh.vn/" target="_blank" rel="noopener noreferrer">http://thptleduan.giaoductayninh.vn/</a></p>
</footer>

<script>
function drawFallback(canvas, title, c1, c2) {
  const ctx = canvas.getContext("2d");
  const w = canvas.width, h = canvas.height;
  const g = ctx.createLinearGradient(0, 0, w, h);
  g.addColorStop(0, c1);
  g.addColorStop(1, c2);
  ctx.fillStyle = g;
  ctx.fillRect(0, 0, w, h);
  ctx.fillStyle = "rgba(255,255,255,0.14)";
  ctx.beginPath();
  ctx.arc(w * 0.85, h * 0.18, Math.min(w, h) * 0.3, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = "#fff";
  ctx.textAlign = "center";
  ctx.font = "bold " + Math.round(w * 0.055) + "px Arial,sans-serif";
  ctx.fillText(title, w / 2, h * 0.48);
  ctx.fillStyle = "#fde047";
  ctx.font = Math.round(w * 0.032) + "px Arial,sans-serif";
  ctx.fillText("THPT LÊ DUẨN - TÂY NINH", w / 2, h * 0.62);
}

document.querySelectorAll("img[data-file]").forEach(function (img) {
  const file = img.dataset.file;
  const base = file.replace(/\.[a-z0-9]+$/i, "");
  const list = [file, base + ".jpg", base + ".jpeg", base + ".png"];
  let i = 0;
  const slot = img.closest(".media-slot, .logo-box");
  const canvas = slot ? slot.querySelector("canvas") : null;

  function fail() {
    i += 1;
    if (i < list.length) {
      img.src = list[i];
    } else {
      img.removeEventListener("error", fail);
      if (canvas) {
        drawFallback(canvas, img.dataset.title || "LÊ DUẨN", img.dataset.c1 || "#0a2e5c", img.dataset.c2 || "#1565c0");
        if (slot) slot.classList.add("is-fallback");
      }
      const tag = img.closest("figure")?.querySelector(".tag-fallback");
      if (tag) tag.textContent = " (ảnh dự phòng — chưa có " + file + ")";
    }
  }
  img.addEventListener("error", fail);
});

const registerForm = document.getElementById("registerForm");
const formMsg = document.getElementById("formMsg");
registerForm.addEventListener("submit", function (e) { e.preventDefault(); formMsg.style.display = "block"; });
registerForm.addEventListener("reset", function () { formMsg.style.display = "none"; });

const lightbox = document.getElementById("lightbox");
const lightboxImg = document.getElementById("lightboxImg");
document.querySelectorAll(".gallery figure").forEach(function (fig) {
  fig.addEventListener("click", function () {
    const slot = fig.querySelector(".media-slot");
    const img = fig.querySelector("img");
    const canvas = fig.querySelector("canvas");
    if (slot && slot.classList.contains("is-fallback") && canvas) {
      lightboxImg.src = canvas.toDataURL("image/png");
    } else if (img) {
      lightboxImg.src = img.currentSrc || img.src;
    }
    lightbox.classList.add("active");
  });
});
function closeLightbox() { lightbox.classList.remove("active"); lightboxImg.src = ""; }
document.getElementById("lightboxClose").addEventListener("click", closeLightbox);
lightbox.addEventListener("click", function (e) { if (e.target === lightbox) closeLightbox(); });
document.addEventListener("keydown", function (e) { if (e.key === "Escape") closeLightbox(); });
</script>
</body>
</html>
