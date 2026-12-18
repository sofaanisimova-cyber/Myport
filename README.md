# Myport<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Портфолио — Творчество, Тексты, Код</title>
  <style>
    :root {
      --bg: #07080d;
      --surface: rgba(255, 255, 255, 0.04);
      --border: rgba(255, 255, 255, 0.09);
      --text: #eef0f6;
      --muted: #98a0b3;
      --accent: #7c5cff;
      --accent-2: #00d4ff;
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
      font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Inter, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.6;
      overflow-x: hidden;
    }

    /* Анимированный фон */
    .bg-glow {
      position: fixed;
      inset: 0;
      z-index: -2;
      overflow: hidden;
      pointer-events: none;
    }

    .orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(110px);
      opacity: 0.35;
      animation: float 16s ease-in-out infinite alternate;
    }

    .orb-1 {
      width: 420px;
      height: 420px;
      background: var(--accent);
      top: -120px;
      left: -80px;
    }

    .orb-2 {
      width: 380px;
      height: 380px;
      background: var(--accent-2);
      bottom: -100px;
      right: -80px;
      animation-delay: -6s;
    }

    .grid-overlay {
      position: fixed;
      inset: 0;
      z-index: -1;
      pointer-events: none;
      background-image:
        linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
        linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px);
      background-size: 56px 56px;
      mask-image: radial-gradient(circle at center, black 35%, transparent 85%);
    }

    @keyframes float {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(70px, 50px) scale(1.12); }
    }

    .container {
      max-width: 1080px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Навигация */
    header {
      position: sticky;
      top: 0;
      z-index: 10;
      backdrop-filter: blur(14px);
      background: rgba(7, 8, 13, 0.65);
      border-bottom: 1px solid var(--border);
    }

    nav {
      display: flex;
      justify-content: space-between;
      align-items: center;
      height: 68px;
    }

    .logo {
      font-weight: 700;
      font-size: 1.05rem;
      letter-spacing: 0.4px;
      text-decoration: none;
      color: var(--text);
    }

    .logo span {
      background: linear-gradient(90deg, var(--accent), var(--accent-2));
      -webkit-background-clip: text;
      color: transparent;
    }

    .nav-links {
      display: flex;
      gap: 24px;
      list-style: none;
    }

    .nav-links a {
      color: var(--muted);
      text-decoration: none;
      font-size: 0.95rem;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--text);
    }

    /* Hero */
    .hero {
      padding: 120px 0 90px;
      max-width: 780px;
    }

    .badge {
      display: inline-block;
      padding: 6px 14px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: var(--surface);
      font-size: 0.85rem;
      color: var(--muted);
      margin-bottom: 24px;
    }

    h1 {
      font-size: clamp(2.4rem, 6vw, 4.2rem);
      line-height: 1.08;
      letter-spacing: -1.5px;
      margin-bottom: 22px;
    }

    .gradient-text {
      background: linear-gradient(90deg, #b69cff, #7c5cff, #00d4ff);
      background-size: 200% auto;
      -webkit-background-clip: text;
      color: transparent;
      animation: shine 6s linear infinite;
    }

    @keyframes shine {
      to { background-position: 200% center; }
    }

    .hero p {
      font-size: 1.15rem;
      color: var(--muted);
      margin-bottom: 34px;
      max-width: 600px;
    }

    .actions {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
    }

    .btn {
      display: inline-flex;
      align-items: center;
      padding: 12px 24px;
      border-radius: 12px;
      text-decoration: none;
      font-weight: 600;
      font-size: 0.95rem;
      transition: transform 0.2s, box-shadow 0.2s, background 0.2s;
      cursor: pointer;
      border: 1px solid transparent;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent), #5b8cff);
      color: #fff;
      box-shadow: 0 8px 30px rgba(124, 92, 255, 0.35);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 12px 36px rgba(124, 92, 255, 0.5);
    }

    .btn-secondary {
      background: var(--surface);
      border-color: var(--border);
      color: var(--text);
    }

    .btn-secondary:hover {
      background: rgba(255, 255, 255, 0.08);
      transform: translateY(-2px);
    }

    /* Секции */
    section {
      padding: 80px 0;
    }

    .section-head {
      display: flex;
      justify-content: space-between;
      align-items: end;
      flex-wrap: wrap;
      gap: 20px;
      margin-bottom: 36px;
    }

    h2 {
      font-size: clamp(1.7rem, 3.5vw, 2.3rem);
      letter-spacing: -0.6px;
    }

    /* Фильтры */
    .filters {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
    }

    .filter-btn {
      background: var(--surface);
      color: var(--muted);
      border: 1px solid var(--border);
      padding: 8px 16px;
      border-radius: 999px;
      font-size: 0.88rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .filter-btn:hover,
    .filter-btn.active {
      background: var(--text);
      color: var(--bg);
      border-color: var(--text);
    }

    /* Сетка проектов */
    .grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 20px;
    }

    .card {
      position: relative;
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 20px;
      padding: 28px;
      overflow: hidden;
      transition: transform 0.25s ease, border-color 0.25s ease;
    }

    .card::before {
      content: "";
      position: absolute;
      inset: 0;
      background: radial-gradient(
        400px circle at var(--x, 50%) var(--y, 50%),
        rgba(124, 92, 255, 0.16),
        transparent 60%
      );
      opacity: 0;
      transition: opacity 0.3s;
      pointer-events: none;
    }

    .card:hover {
      transform: translateY(-4px);
      border-color: rgba(124, 92, 255, 0.45);
    }

    .card:hover::before {
      opacity: 1;
    }

    .card.hidden {
      display: none;
    }

    .tag {
      display: inline-block;
      font-size: 0.78rem;
      color: var(--accent-2);
      letter-spacing: 0.5px;
      text-transform: uppercase;
      margin-bottom: 12px;
    }

    .card h3 {
      font-size: 1.25rem;
      margin-bottom: 10px;
    }

    .card p {
      color: var(--muted);
      font-size: 0.95rem;
      margin-bottom: 20px;
    }

    .card a {
      color: var(--text);
      text-decoration: none;
      font-size: 0.9rem;
      font-weight: 600;
      display: inline-flex;
      align-items: center;
      gap: 6px;
    }

    .card a:hover {
      color: var(--accent-2);
    }

    /* О себе / Контакты */
    .about-box {
      background: var(--surface);
      border: 1px solid var(--border);
      border-radius: 24px;
      padding: 40px;
      display: grid;
      grid-template-columns: 1.2fr 0.8fr;
      gap: 32px;
      align-items: center;
    }

    .skills {
      display: flex;
      flex-wrap: wrap;
      gap: 10px;
    }

    .skill {
      padding: 8px 14px;
      border-radius: 10px;
      background: rgba(255, 255, 255, 0.05);
      border: 1px solid var(--border);
      font-size: 0.88rem;
      color: var(--text);
    }

    footer {
      border-top: 1px solid var(--border);
      padding: 36px 0 48px;
      text-align: center;
      color: var(--muted);
      font-size: 0.9rem;
    }

    /* Анимация появления при прокрутке */
    .reveal {
      opacity: 0;
      transform: translateY(24px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }

    .reveal.visible {
      opacity: 1;
      transform: translateY(0);
    }

    @media (max-width: 720px) {
      .hero { padding: 80px 0 60px; }
      .about-box { grid-template-columns: 1fr; padding: 28px; }
      .nav-links { gap: 14px; }
    }
  </style>
</head>
<body>
  <div class="bg-glow">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
  </div>
  <div class="grid-overlay"></div>

  <header>
    <div class="container">
      <nav>
        <a href="#" class="logo">Твоё<span>Имя</span></a>
        <ul class="nav-links">
          <li><a href="#projects">Проекты</a></li>
          <li><a href="#about">Обо мне</a></li>
          <li><a href="#contact">Контакты</a></li>
        </ul>
      </nav>
    </div>
  </header>

  <main class="container">
    <section class="hero reveal">
      <div class="badge">Открыт к новым идеям и проектам</div>
      <h1>Создаю на стыке <span class="gradient-text">кода, текстов и творчества</span></h1>
      <p>
        Собираю аккуратные веб-проекты, пишу живые тексты и придумываю интерактивные штуки,
        которые хочется исследовать.
      </p>
      <div class="actions">
        <a href="#projects" class="btn btn-primary">Смотреть работы</a>
        <a href="#contact" class="btn btn-secondary">Связаться</a>
      </div>
    </section>

    <section id="projects" class="reveal">
      <div class="section-head">
        <h2>Избранные работы</h2>
        <div class="filters">
          <button class="filter-btn active" data-filter="all">Все</button>
          <button class="filter-btn" data-filter="code">Код</button>
          <button class="filter-btn" data-filter="text">Тексты</button>
          <button class="filter-btn" data-filter="creative">Творчество</button>
        </div>
      </div>

      <div class="grid">
        <article class="card" data-category="code">
          <span class="tag">Код</span>
          <h3>Веб-инструмент / Сайт</h3>
          <p>Краткое описание проекта: какую задачу решает, на чём написан и чем интересен.</p>
          <a href="#" target="_blank">Открыть проект →</a>
        </article>

        <article class="card" data-category="text">
          <span class="tag">Тексты</span>
          <h3>Статья или лонгрид</h3>
          <p>Серия заметок, редактура или авторский материал с упором на чистый стиль и структуру.</p>
          <a href="#" target="_blank">Читать →</a>
        </article>

        <article class="card" data-category="creative">
          <span class="tag">Творчество</span>
          <h3>Интерактивная история</h3>
          <p>Текстовый квест или визуальный эксперимент, где сюжет реагирует на выбор читателя.</p>
          <a href="#" target="_blank">Попробовать →</a>
        </article>
      </div>
    </section>

    <section id="about" class="reveal">
      <div class="about-box">
        <div>
          <h2 style="margin-bottom: 14px;">Обо мне</h2>
          <p style="color: var(--muted);">
            Замени этот абзац парой предложений о себе: чем занимаешься, что тебя вдохновляет
            и какие проекты сейчас в работе.
          </p>
        </div>
        <div class="skills">
          <span class="skill">HTML / CSS / JS</span>
          <span class="skill">Python</span>
          <span class="skill">Редактура и сторителлинг</span>
          <span class="skill">Геймдизайн и сюжеты</span>
          <span class="skill">Веб-анимации</span>
        </div>
      </div>
    </section>

    <section id="contact" class="reveal" style="text-align: center;">
      <h2 style="margin-bottom: 14px;">Поговорим о проекте?</h2>
      <p style="color: var(--muted); margin-bottom: 28px;">
        Напиши в Telegram или на почту — обычно отвечаю в течение дня.
      </p>
      <div class="actions" style="justify-content: center;">
        <a href="mailto:hello@example.com" class="btn btn-primary">hello@example.com</a>
        <a href="https://t.me/" target="_blank" class="btn btn-secondary">Telegram</a>
        <a href="https://github.com/" target="_blank" class="btn btn-secondary">GitHub</a>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      © 2026 ТвоёИмя. Собрано с любовью к деталям.
    </div>
  </footer>

  <script>
    // Подсветка карточек по движению мыши
    document.querySelectorAll('.card').forEach(card => {
      card.addEventListener('mousemove', e => {
        const rect = card.getBoundingClientRect();
        card.style.setProperty('--x', `${e.clientX - rect.left}px`);
        card.style.setProperty('--y', `${e.clientY - rect.top}px`);
      });
    });

    // Фильтр категорий
    const filterBtns = document.querySelectorAll('.filter-btn');
    const cards = document.querySelectorAll('.card');

    filterBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        filterBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const filter = btn.dataset.filter;

        cards.forEach(card => {
          const match = filter === 'all' || card.dataset.category === filter;
          card.classList.toggle('hidden', !match);
        });
      });
    });

    // Плавное появление секций при прокрутке
    const observer = new IntersectionObserver(entries => {
      entries.forEach(entry => {
        if (entry.isIntersecting) {
          entry.target.classList.add('visible');
        }
      });
    }, { threshold: 0.12 });

    document.querySelectorAll('.reveal').forEach(el => observer.observe(el));
  </script>
</body>
</html>
