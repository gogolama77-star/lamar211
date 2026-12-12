<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>موقعي الإلكتروني | مرحباً بك</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --text: #f8fafc;
      --muted: #cbd5e1;
      --primary: #38bdf8;
      --primary-dark: #0284c7;
      --border: rgba(148, 163, 184, 0.2);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: "Cairo", sans-serif;
      background-color: var(--bg);
      color: var(--text);
      line-height: 1.7;
    }

    .container {
      width: min(1100px, 92%);
      margin-inline: auto;
    }

    .navbar {
      position: sticky;
      top: 0;
      z-index: 100;
      background: rgba(15, 23, 42, 0.9);
      backdrop-filter: blur(10px);
      border-bottom: 1px solid var(--border);
    }

    .nav-content {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 68px;
    }

    .logo {
      color: var(--primary);
      text-decoration: none;
      font-size: 1.4rem;
      font-weight: 800;
    }

    .nav-links {
      display: flex;
      gap: 1.5rem;
    }

    .nav-links a {
      color: var(--text);
      text-decoration: none;
      font-weight: 600;
      transition: color 0.2s ease;
    }

    .nav-links a:hover {
      color: var(--primary);
    }

    .menu-btn {
      display: none;
      background: none;
      border: 1px solid var(--border);
      color: var(--text);
      font-size: 1.25rem;
      padding: 0.25rem 0.6rem;
      border-radius: 8px;
      cursor: pointer;
    }

    .hero {
      padding: 4.5rem 0;
    }

    .hero-grid {
      display: grid;
      grid-template-columns: 1.4fr 1fr;
      gap: 2rem;
      align-items: center;
    }

    .badge {
      display: inline-block;
      background: rgba(56, 189, 248, 0.15);
      color: var(--primary);
      padding: 0.3rem 0.85rem;
      border-radius: 999px;
      font-size: 0.9rem;
      font-weight: 700;
      margin-bottom: 1rem;
    }

    .hero h1 {
      font-size: clamp(2rem, 4vw, 3rem);
      line-height: 1.25;
      margin-bottom: 1rem;
    }

    .hero p {
      color: var(--muted);
      margin-bottom: 1.75rem;
    }

    .hero-actions {
      display: flex;
      flex-wrap: wrap;
      gap: 1rem;
    }

    .btn {
      display: inline-block;
      padding: 0.75rem 1.4rem;
      border-radius: 10px;
      text-decoration: none;
      font-family: inherit;
      font-weight: 700;
      border: none;
      cursor: pointer;
      transition: transform 0.15s ease, background-color 0.2s ease;
    }

    .btn:hover {
      transform: translateY(-2px);
    }

    .btn-primary {
      background: var(--primary);
      color: #0f172a;
    }

    .btn-primary:hover {
      background: var(--primary-dark);
      color: #fff;
    }

    .btn-secondary {
      background: var(--surface);
      color: var(--text);
      border: 1px solid var(--border);
    }

    .hero-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 1.5rem;
      display: grid;
      gap: 1rem;
    }

    .stat {
      background: rgba(15, 23, 42, 0.55);
      padding: 1rem;
      border-radius: 12px;
      display: flex;
      flex-direction: column;
    }

    .stat strong {
      color: var(--primary);
      font-size: 1.4rem;
    }

    .stat span {
      color: var(--muted);
      font-size: 0.95rem;
    }

    .section {
      padding: 4rem 0;
    }

    .alt-bg {
      background: rgba(30, 41, 59, 0.45);
    }

    .section-title {
      text-align: center;
      font-size: 2rem;
      margin-bottom: 2rem;
    }

    .cards-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(240px, 1fr));
      gap: 1.5rem;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 14px;
      padding: 1.5rem;
    }

    .card h3 {
      margin-bottom: 0.6rem;
      color: var(--primary);
    }

    .card p,
    .about-box p {
      color: var(--muted);
    }

    .about-box,
    .contact-box {
      max-width: 700px;
      text-align: center;
    }

    .contact-form {
      display: grid;
      gap: 1rem;
      text-align: right;
    }

    .contact-form input,
    .contact-form textarea {
      width: 100%;
      padding: 0.85rem 1rem;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface);
      color: var(--text);
      font-family: inherit;
      font-size: 1rem;
    }

    .contact-form input:focus,
    .contact-form textarea:focus {
      outline: 2px solid var(--primary);
      border-color: transparent;
    }

    .form-status {
      color: var(--primary);
      font-weight: 600;
      min-height: 1.5rem;
    }

    .footer {
      border-top: 1px solid var(--border);
      padding: 1.5rem 0;
      text-align: center;
      color: var(--muted);
    }

    @media (max-width: 768px) {
      .hero-grid {
        grid-template-columns: 1fr;
      }

      .menu-btn {
        display: block;
      }

      .nav-links {
        display: none;
        position: absolute;
        top: 68px;
        inset-inline: 0;
        background: var(--bg);
        border-bottom: 1px solid var(--border);
        flex-direction: column;
        padding: 1rem 4%;
        gap: 1rem;
      }

      .nav-links.open {
        display: flex;
      }
    }
  </style>
</head>
<body>
  <header class="navbar">
    <div class="container nav-content">
      <a href="#" class="logo">موقعي</a>
      <nav class="nav-links" id="navLinks">
        <a href="#home">الرئيسية</a>
        <a href="#features">المزايا</a>
        <a href="#about">نبذة</a>
        <a href="#contact">تواصل معنا</a>
      </nav>
      <button class="menu-btn" id="menuBtn" aria-label="القائمة">☰</button>
    </div>
  </header>

  <main>
    <section class="hero" id="home">
      <div class="container hero-grid">
        <div class="hero-text">
          <span class="badge">ملف واحد جاهز للنشر</span>
          <h1>موقع عصري وسريع مصمم بعناية</h1>
          <p>
            هذا الملف يجمع التصميم والهيكل والتفاعل في صفحة واحدة ليعمل مباشرة
            عند رفعه على GitHub Pages.
          </p>
          <div class="hero-actions">
            <a href="#features" class="btn btn-primary">استكشف المزايا</a>
            <a href="#contact" class="btn btn-secondary">راسلنا الآن</a>
          </div>
        </div>
        <div class="hero-card">
          <div class="stat">
            <strong>1 ملف</strong>
            <span>سهل الرفع على GitHub</span>
          </div>
          <div class="stat">
            <strong>100%</strong>
            <span>متجاوب مع الجوال والحاسوب</span>
          </div>
          <div class="stat">
            <strong>سريع</strong>
            <span>يعمل فوراً بدون إعدادات</span>
          </div>
        </div>
      </div>
    </section>

    <section class="section" id="features">
      <div class="container">
        <h2 class="section-title">أبرز المزايا</h2>
        <div class="cards-grid">
          <article class="card">
            <h3>ملف واحد متكامل</h3>
            <p>كل التنسيقات والأكواد مدمجة داخل ملف index.html واحد لسهولة النشر.</p>
          </article>
          <article class="card">
            <h3>تصميم متجاوب</h3>
            <p>يتكيف تلقائياً مع الهاتف والجهاز اللوحي والحاسوب باللغة العربية.</p>
          </article>
          <article class="card">
            <h3>جاهز للاستضافة</h3>
            <p>ارفع الملف على GitHub وفعّل Pages ليصبح موقعك متاحاً برابط مباشر.</p>
          </article>
        </div>
      </div>
    </section>

    <section class="section alt-bg" id="about">
      <div class="container about-box">
        <h2 class="section-title">عن المشروع</h2>
        <p>
          صفحة ويب متكاملة معدة للاستضافة على GitHub Pages مع دعم كامل للغة العربية
          والعرض المتجاوب على مختلف الأجهزة.
        </p>
      </div>
    </section>

    <section class="section" id="contact">
      <div class="container contact-box">
        <h2 class="section-title">تواصل معنا</h2>
        <form id="contactForm" class="contact-form">
          <input type="text" id="nameInput" placeholder="الاسم الكامل" required />
          <input type="email" id="emailInput" placeholder="البريد الإلكتروني" required />
          <textarea id="messageInput" rows="4" placeholder="اكتب رسالتك هنا..." required></textarea>
          <button type="submit" class="btn btn-primary">إرسال الرسالة</button>
          <p id="formStatus" class="form-status" aria-live="polite"></p>
        </form>
      </div>
    </section>
  </main>

  <footer class="footer">
    <div class="container">
      <p>© <span id="year"></span> جميع الحقوق محفوظة.</p>
    </div>
  </footer>

  <script>
    const menuBtn = document.getElementById("menuBtn");
    const navLinks = document.getElementById("navLinks");
    const contactForm = document.getElementById("contactForm");
    const formStatus = document.getElementById("formStatus");
    const yearEl = document.getElementById("year");

    if (yearEl) {
      yearEl.textContent = new Date().getFullYear();
    }

    if (menuBtn && navLinks) {
      menuBtn.addEventListener("click", () => {
        navLinks.classList.toggle("open");
      });

      navLinks.querySelectorAll("a").forEach((link) => {
        link.addEventListener("click", () => {
          navLinks.classList.remove("open");
        });
      });
    }

    if (contactForm && formStatus) {
      contactForm.addEventListener("submit", (event) => {
        event.preventDefault();
        const name = document.getElementById("nameInput").value.trim();
        formStatus.textContent = `شكراً لك يا ${name}، تم استلام رسالتك بنجاح.`;
        contactForm.reset();
      });
    }
  </script>
</body>
</html>
