<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>أسيل | مطورة ويب ومصممة UI/UX</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@400;600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg: #0f172a;
      --surface: #1e293b;
      --surface-light: #273549;
      --text: #f8fafc;
      --muted: #cbd5e1;
      --accent: #38bdf8;
      --accent-2: #818cf8;
      --border: rgba(148, 163, 184, 0.18);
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

    .skip-link {
      position: absolute;
      top: -100px;
      right: 16px;
      background: var(--accent);
      color: #0f172a;
      padding: 10px 18px;
      border-radius: 8px;
      font-weight: 700;
      text-decoration: none;
      z-index: 1000;
      transition: top 0.2s ease;
    }

    .skip-link:focus {
      top: 16px;
    }

    header {
      position: sticky;
      top: 0;
      background: rgba(15, 23, 42, 0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid var(--border);
      z-index: 100;
    }

    .container {
      max-width: 1100px;
      margin: 0 auto;
      padding: 0 20px;
    }

    .nav {
      display: flex;
      align-items: center;
      justify-content: space-between;
      min-height: 72px;
      gap: 16px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 12px;
      text-decoration: none;
      color: var(--text);
      font-weight: 800;
      font-size: 1.15rem;
    }

    .brand-badge {
      width: 40px;
      height: 40px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #0f172a;
      display: grid;
      place-items: center;
      font-weight: 800;
      font-size: 1.1rem;
    }

    .nav-links {
      display: flex;
      list-style: none;
      gap: 24px;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-weight: 600;
      transition: color 0.2s ease;
    }

    .nav-links a:hover,
    .nav-links a:focus-visible {
      color: var(--accent);
    }

    .hero {
      padding: 84px 0 64px;
      display: grid;
      grid-template-columns: 1.3fr 0.7fr;
      gap: 36px;
      align-items: center;
    }

    .hero-tag {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      background: rgba(56, 189, 248, 0.12);
      color: var(--accent);
      font-weight: 700;
      font-size: 0.9rem;
      margin-bottom: 16px;
    }

    h1 {
      font-size: clamp(2rem, 4vw, 3rem);
      line-height: 1.25;
      margin-bottom: 16px;
    }

    .hero p {
      color: var(--muted);
      font-size: 1.05rem;
      margin-bottom: 28px;
      max-width: 60ch;
    }

    .btn {
      display: inline-block;
      padding: 12px 24px;
      border-radius: 12px;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #0f172a;
      font-weight: 800;
      text-decoration: none;
      border: none;
      cursor: pointer;
      transition: transform 0.2s ease, opacity 0.2s ease;
    }

    .btn:hover {
      transform: translateY(-2px);
      opacity: 0.95;
    }

    .profile-card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 28px;
      text-align: center;
    }

    .avatar {
      width: 96px;
      height: 96px;
      margin: 0 auto 16px;
      border-radius: 50%;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #0f172a;
      display: grid;
      place-items: center;
      font-size: 2.2rem;
      font-weight: 800;
    }

    .role-sub {
      color: var(--muted);
      font-size: 0.95rem;
      margin-top: 6px;
    }

    section {
      padding: 64px 0;
    }

    .section-title {
      font-size: 1.75rem;
      margin-bottom: 24px;
    }

    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(260px, 1fr));
      gap: 20px;
    }

    .card {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 16px;
      padding: 24px;
      transition: border-color 0.2s ease, transform 0.2s ease;
    }

    .card:hover {
      border-color: var(--accent);
      transform: translateY(-3px);
    }

    .card h3 {
      margin-bottom: 10px;
      font-size: 1.2rem;
    }

    .card p {
      color: var(--muted);
      font-size: 0.96rem;
    }

    .contact-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 32px;
      max-width: 640px;
    }

    .form-group {
      margin-bottom: 16px;
    }

    label {
      display: block;
      margin-bottom: 6px;
      font-weight: 700;
    }

    input,
    textarea {
      width: 100%;
      padding: 12px 14px;
      border-radius: 10px;
      border: 1px solid var(--border);
      background: var(--surface-light);
      color: var(--text);
      font-family: inherit;
      font-size: 1rem;
    }

    input:focus,
    textarea:focus {
      outline: 2px solid var(--accent);
      border-color: transparent;
    }

    .status-msg {
      margin-top: 12px;
      font-weight: 700;
      color: var(--accent);
      min-height: 24px;
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 28px 0;
      text-align: center;
      color: var(--muted);
      font-size: 0.92rem;
    }

    @media (max-width: 820px) {
      .hero {
        grid-template-columns: 1fr;
        padding-top: 56px;
      }

      .nav-links {
        gap: 14px;
        font-size: 0.92rem;
      }
    }
  </style>
</head>
<body>
  <a class="skip-link" href="#main-content">انتقل إلى المحتوى</a>

  <header>
    <div class="container nav">
      <a class="brand" href="#top" aria-label="Aseel">
        <span class="brand-badge">A</span>
        <span>Aseel</span>
      </a>
      <nav aria-label="التنقل الرئيسي">
        <ul class="nav-links">
          <li><a href="#services">الخدمات</a></li>
          <li><a href="#projects">الأعمال</a></li>
          <li><a href="#contact">تواصل</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main id="main-content">
    <section id="top" class="hero container">
      <div>
        <span class="hero-tag">Web Developer | UI/UX Designer</span>
        <h1>أسيل — مطورة ويب ومصممة UI/UX</h1>
        <p>
          أصمم وأبني واجهات وتجارب مستخدم رقمية حديثة وسريعة الاستجابة تجمع بين وضوح التصميم وسلاسة الأداء البرمجي.
        </p>
        <a class="btn" href="#contact">ابدأ مشروعك</a>
      </div>

      <aside class="profile-card" aria-label="بطاقة تعريف">
        <div class="avatar">A</div>
        <h2>Aseel</h2>
        <p class="role-sub">Web Developer | UI/UX Designer</p>
      </aside>
    </section>

    <section id="services" class="container">
      <h2 class="section-title">الخدمات</h2>
      <div class="grid">
        <article class="card">
          <h3>تطوير مواقع الويب</h3>
          <p>بناء صفحات ومواقع ويب متجاوبة وسريعة بأكواد نظيفة متوافقة مع مختلف الأجهزة والمتصفحات.</p>
        </article>
        <article class="card">
          <h3>تصميم واجهات المستخدم (UI)</h3>
          <p>تصميم واجهات واضحة ومتناسقة من حيث الألوان والخطوط والهوية البصرية.</p>
        </article>
        <article class="card">
          <h3>تحسين تجربة المستخدم (UX)</h3>
          <p>تنظيم تدفق الصفحات وسهولة الوصول للمعلومات لتقديم تجربة استخدام مريحة ومباشرة.</p>
        </article>
      </div>
    </section>

    <section id="projects" class="container">
      <h2 class="section-title">نماذج أعمال</h2>
      <div class="grid">
        <article class="card">
          <h3>موقع تعريفي شخصي</h3>
          <p>صفحة شخصية متكاملة لعرض الهوية المهنية والمهارات بتصميم حديث.</p>
        </article>
        <article class="card">
          <h3>واجهة منصة ويب</h3>
          <p>تصميم وتطوير واجهة منظمة تعتمد على البطاقات الواضحة وسهولة التصفح.</p>
        </article>
      </div>
    </section>

    <section id="contact" class="container">
      <h2 class="section-title">تواصل معي</h2>
      <div class="contact-box">
        <form id="contactForm">
          <div class="form-group">
            <label for="name">الاسم</label>
            <input id="name" name="name" type="text" required placeholder="اكتب اسمك" />
          </div>
          <div class="form-group">
            <label for="message">تفاصيل الرسالة</label>
            <textarea id="message" name="message" rows="4" required placeholder="اكتب رسالتك هنا"></textarea>
          </div>
          <button class="btn" type="submit">إرسال الرسالة</button>
          <p id="formStatus" class="status-msg" role="status" aria-live="polite"></p>
        </form>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>أسيل — مطورة ويب ومصممة UI/UX</p>
    </div>
  </footer>

  <script>
    const form = document.getElementById("contactForm");
    const statusEl = document.getElementById("formStatus");

    form.addEventListener("submit", (event) => {
      event.preventDefault();
      const nameInput = document.getElementById("name").value.trim();
      statusEl.textContent = nameInput
        ? `شكرًا لتواصلك يا ${nameInput}، تم تجهيز رسالتك بنجاح.`
        : "تم تجهيز رسالتك بنجاح.";
      form.reset();
    });
  </script>
</body>
</html>
