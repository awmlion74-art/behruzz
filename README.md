<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>СММ Академия — Ведение в социальных сетях</title>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;800&family=Inter:wght@300;400;500&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }
    :root {
      --bg: #0a0a12; --card: #13131f; --card2: #1a1a2e;
      --accent1: #7c3aed; --accent2: #ec4899; --accent3: #06b6d4;
      --text: #f1f0fb; --muted: #8b8aa0; --border: rgba(255,255,255,0.08);
    }
    html { scroll-behavior: smooth; }
    body { background: var(--bg); color: var(--text); font-family: 'Inter', sans-serif; overflow-x: hidden; }

    /* NAV */
    nav {
      position: fixed; top: 0; left: 0; width: 100%; z-index: 200;
      background: rgba(10,10,18,0.9); backdrop-filter: blur(16px);
      border-bottom: 1px solid rgba(124,58,237,0.15);
      display: flex; align-items: center; justify-content: space-between;
      padding: 14px 60px;
    }
    .logo { font-family:'Montserrat',sans-serif; font-weight:800; font-size:1.3rem;
      background: linear-gradient(90deg,var(--accent1),var(--accent2));
      -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    .nav-links { display:flex; gap:28px; list-style:none; }
    .nav-links a { color:var(--muted); text-decoration:none; font-size:0.88rem; font-weight:500; transition:color .3s; }
    .nav-links a:hover { color:var(--text); }
    .nav-btn { background:linear-gradient(135deg,var(--accent1),var(--accent2)); color:#fff; border:none;
      padding:10px 22px; border-radius:50px; font-weight:600; cursor:pointer; font-size:0.88rem; transition:transform .2s,box-shadow .2s; }
    .nav-btn:hover { transform:translateY(-2px); box-shadow:0 8px 24px rgba(124,58,237,0.4); }

    /* HERO */
    .hero { min-height:100vh; display:flex; flex-direction:column; align-items:center; justify-content:center;
      text-align:center; padding:120px 20px 60px; position:relative; overflow:hidden; }
    .hero-bg { position:absolute; inset:0; z-index:0;
      background: radial-gradient(ellipse 60% 50% at 20% 40%,rgba(124,58,237,0.18) 0%,transparent 70%),
        radial-gradient(ellipse 50% 40% at 80% 60%,rgba(236,72,153,0.15) 0%,transparent 70%),
        radial-gradient(ellipse 40% 40% at 60% 20%,rgba(6,182,212,0.1) 0%,transparent 70%); }
    .floaters { position:absolute; inset:0; pointer-events:none; z-index:0; }
    .floater { position:absolute; font-size:2rem; opacity:0.1; animation:float 6s ease-in-out infinite; }
    .floater:nth-child(1){top:15%;left:8%;animation-delay:0s}
    .floater:nth-child(2){top:25%;right:10%;animation-delay:1s}
    .floater:nth-child(3){top:55%;left:5%;animation-delay:2s}
    .floater:nth-child(4){top:70%;right:7%;animation-delay:.5s}
    .floater:nth-child(5){top:40%;left:20%;animation-delay:1.5s}
    .floater:nth-child(6){top:80%;left:30%;animation-delay:2.5s}
    @keyframes float { 0%,100%{transform:translateY(0) rotate(0)} 50%{transform:translateY(-20px) rotate(5deg)} }
    .hero-badge { display:inline-block; background:rgba(124,58,237,0.15); border:1px solid rgba(124,58,237,0.4);
      color:#a78bfa; padding:6px 18px; border-radius:50px; font-size:.8rem; font-weight:600;
      letter-spacing:.1em; text-transform:uppercase; margin-bottom:28px; animation:fadeDown .8s ease both; }
    .hero h1 { font-family:'Montserrat',sans-serif; font-size:clamp(2.5rem,6vw,5rem); font-weight:800;
      line-height:1.1; max-width:900px; position:relative; z-index:1; animation:fadeDown .9s ease both .1s; }
    .hero h1 span { background:linear-gradient(90deg,var(--accent1),var(--accent2),var(--accent3));
      -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    .hero-sub { margin-top:24px; font-size:1.1rem; color:var(--muted); max-width:600px; line-height:1.7;
      position:relative; z-index:1; animation:fadeDown 1s ease both .2s; }
    .hero-btns { margin-top:40px; display:flex; gap:16px; flex-wrap:wrap; justify-content:center;
      position:relative; z-index:1; animation:fadeDown 1.1s ease both .3s; }
    .btn-primary { background:linear-gradient(135deg,var(--accent1),var(--accent2)); color:#fff;
      padding:15px 34px; border-radius:50px; font-weight:700; font-size:1rem; text-decoration:none;
      transition:transform .2s,box-shadow .3s; display:inline-block; }
    .btn-primary:hover { transform:translateY(-3px); box-shadow:0 12px 32px rgba(124,58,237,0.5); }
    .btn-outline { border:1px solid rgba(255,255,255,0.2); color:var(--text); padding:15px 34px;
      border-radius:50px; font-weight:600; font-size:1rem; text-decoration:none;
      transition:border-color .3s,background .3s; display:inline-block; }
    .btn-outline:hover { border-color:var(--accent1); background:rgba(124,58,237,0.1); }
    .hero-stats { margin-top:64px; display:flex; gap:48px; flex-wrap:wrap; justify-content:center;
      position:relative; z-index:1; animation:fadeDown 1.2s ease both .4s; }
    .stat { text-align:center; }
    .stat-num { font-family:'Montserrat',sans-serif; font-size:2.4rem; font-weight:800;
      background:linear-gradient(90deg,var(--accent1),var(--accent3));
      -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    .stat-label { font-size:.85rem; color:var(--muted); margin-top:4px; }

    /* SECTIONS */
    section { padding:100px 20px; }
    .container { max-width:1100px; margin:0 auto; }
    .section-label { font-size:.75rem; font-weight:700; letter-spacing:.15em; text-transform:uppercase;
      color:var(--accent1); margin-bottom:12px; }
    .section-title { font-family:'Montserrat',sans-serif; font-size:clamp(1.8rem,3.5vw,2.8rem);
      font-weight:800; line-height:1.2; margin-bottom:16px; }
    .section-desc { color:var(--muted); font-size:1.05rem; line-height:1.7; max-width:560px; }

    /* WHAT */
    .what-grid { display:grid; grid-template-columns:1fr 1fr; gap:60px; align-items:center; margin-top:60px; }
    .what-text p { color:var(--muted); line-height:1.8; margin-bottom:16px; }
    .what-cards { display:flex; flex-direction:column; gap:14px; }
    .mini-card { background:var(--card); border:1px solid var(--border); border-radius:16px;
      padding:18px 22px; display:flex; align-items:center; gap:16px;
      transition:transform .3s,border-color .3s; opacity:0; transform:translateX(40px); }
    .mini-card.visible { animation:slideInRight .6s ease forwards; }
    .mini-card:hover { transform:translateX(4px); border-color:rgba(124,58,237,0.4); }
    .mini-icon { width:42px; height:42px; border-radius:12px; display:flex; align-items:center;
      justify-content:center; font-size:1.3rem; flex-shrink:0; }
    .mini-card h4 { font-size:.93rem; font-weight:600; margin-bottom:2px; }
    .mini-card p { font-size:.82rem; color:var(--muted); }

    /* PLATFORMS (ОБНОВЛЕННЫЕ СТИЛИ) */
    #platforms { background:rgba(124,58,237,0.03); }
    .platforms-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:24px; margin-top:48px; }
    
    .platform-link { text-decoration: none; color: inherit; display: block; }
    
    .platform-card { 
      background: var(--card); 
      border: 1px solid var(--border); 
      border-radius: 20px;
      overflow: hidden; 
      display: flex;
      flex-direction: column;
      height: 100%;
      transition: transform .3s, box-shadow .3s, border-color .3s;
      opacity: 0; 
      transform: translateY(30px); 
    }
    .platform-card.visible { animation: fadeUp .6s ease forwards; }
    
    /* Контейнер для картинки */
    .platform-img-container {
      width: 100%;
      height: 140px;
      overflow: hidden;
      position: relative;
    }
    .platform-img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform 0.5s ease;
    }
    
    /* Эффект наведения на всю карточку */
    .platform-card:hover { 
      transform: translateY(-8px); 
      box-shadow: 0 20px 48px rgba(0,0,0,0.5); 
      border-color: rgba(124,58,237,0.4); 
    }
    .platform-card:hover .platform-img {
      transform: scale(1.1); /* Анимация увеличения картинки */
    }
    
    .platform-content {
      padding: 24px 20px;
      text-align: center;
      display: flex;
      flex-direction: column;
      flex-grow: 1;
      justify-content: space-between;
    }
    .platform-icon-wrap {
      font-size: 2rem;
      margin-top: -45px;
      background: var(--card2);
      width: 54px;
      height: 54px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
      margin-left: auto;
      margin-right: auto;
      border: 2px solid var(--border);
      position: relative;
      z-index: 2;
    }
    .platform-card h3 { font-size: 1.1rem; font-weight: 700; margin: 12px 0 8px; }
    .platform-card p { font-size: .85rem; color: var(--muted); line-height: 1.5; margin-bottom: 14px; flex-grow: 1; }
    .platform-tag { display: inline-block; padding: 4px 12px; border-radius: 50px; font-size: .72rem; font-weight: 600; margin-top: auto; }

    /* STEPS */
    .steps-list { margin-top:60px; display:flex; flex-direction:column; }
    .step { display:grid; grid-template-columns:80px 1fr; gap:24px; padding:32px 0;
      border-bottom:1px solid rgba(255,255,255,0.06); opacity:0; transform:translateY(20px); }
    .step.visible { animation:fadeUp .5s ease forwards; }
    .step-num { font-family:'Montserrat',sans-serif; font-size:3rem; font-weight:800; line-height:1;
      color:rgba(124,58,237,0.2); text-align:center; padding-top:4px; }
    .step h3 { font-size:1.12rem; font-weight:700; margin-bottom:8px; }
    .step p { color:var(--muted); line-height:1.7; font-size:.93rem; }
    .step-tags { display:flex; gap:8px; flex-wrap:wrap; margin-top:12px; }
    .tag { padding:4px 12px; border-radius:50px; font-size:.75rem; font-weight:500;
      background:rgba(124,58,237,0.12); border:1px solid rgba(124,58,237,0.25); color:#a78bfa; }

    /* QUIZ SECTION */
    #quiz { background:rgba(6,182,212,0.03); }
    .quiz-wrapper { background:var(--card); border:1px solid var(--border); border-radius:24px;
      padding:48px; margin-top:48px; max-width:700px; margin-left:auto; margin-right:auto; }
    .quiz-question { font-family:'Montserrat',sans-serif; font-size:1.3rem; font-weight:700;
      margin-bottom:28px; line-height:1.4; }
    .quiz-options { display:flex; flex-direction:column; gap:12px; }
    .quiz-option { background:transparent; border:1px solid rgba(255,255,255,0.12); border-radius:14px;
      padding:16px 22px; color:var(--text); font-size:.95rem; font-weight:500; cursor:pointer;
      text-align:left; transition:all .25s; display:flex; align-items:center; gap:14px; }
    .quiz-option:hover { border-color:var(--accent1); background:rgba(124,58,237,0.08); }
    .quiz-option.correct { border-color:#10b981; background:rgba(16,185,129,0.12); color:#6ee7b7; }
    .quiz-option.wrong { border-color:#ef4444; background:rgba(239,68,68,0.1); color:#fca5a5; }
    .quiz-option.disabled { pointer-events:none; opacity:.5; }
    .quiz-option.correct.disabled { opacity:1; }
    .quiz-option.wrong.disabled { opacity:1; }
    .quiz-icon { width:28px; height:28px; border-radius:50%; border:1px solid rgba(255,255,255,0.15);
      display:flex; align-items:center; justify-content:center; font-size:.85rem; flex-shrink:0; }
    .quiz-feedback { margin-top:24px; padding:18px 22px; border-radius:14px; font-size:.93rem;
      line-height:1.6; display:none; }
    .quiz-feedback.show { display:block; }
    .quiz-feedback.ok { background:rgba(16,185,129,0.1); border:1px solid rgba(16,185,129,0.3); color:#6ee7b7; }
    .quiz-feedback.fail { background:rgba(239,68,68,0.08); border:1px solid rgba(239,68,68,0.25); color:#fca5a5; }
    .quiz-nav { display:flex; justify-content:space-between; align-items:center; margin-top:28px; }
    .quiz-progress { font-size:.83rem; color:var(--muted); }
    .quiz-next { background:linear-gradient(135deg,var(--accent1),var(--accent2)); color:#fff;
      border:none; padding:12px 28px; border-radius:50px; font-weight:600; font-size:.9rem;
      cursor:pointer; transition:transform .2s,box-shadow .2s; display:none; }
    .quiz-next.show { display:block; }
    .quiz-next:hover { transform:translateY(-2px); box-shadow:0 8px 24px rgba(124,58,237,0.4); }
    .quiz-result { text-align:center; padding:20px 0; display:none; }
    .quiz-result.show { display:block; }
    .quiz-result h3 { font-family:'Montserrat',sans-serif; font-size:1.8rem; font-weight:800; margin-bottom:12px; }
    .quiz-result p { color:var(--muted); font-size:1rem; margin-bottom:24px; }
    .quiz-score { font-size:4rem; font-weight:800; font-family:'Montserrat',sans-serif;
      background:linear-gradient(90deg,var(--accent1),var(--accent2));
      -webkit-background-clip:text; -webkit-text-fill-color:transparent; }
    .quiz-restart { background:transparent; border:1px solid rgba(255,255,255,0.2); color:var(--text);
      padding:12px 28px; border-radius:50px; font-weight:600; cursor:pointer; transition:all .25s; }
    .quiz-restart:hover { border-color:var(--accent1); background:rgba(124,58,237,0.1); }

    /* TOOLS */
    #tools { background:rgba(124,58,237,0.03); }
    .tools-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(155px,1fr)); gap:16px; margin-top:48px; }
    .tool-card { background:var(--card); border:1px solid var(--border); border-radius:18px;
      padding:26px 14px; text-align:center; transition:transform .3s,border-color .3s,box-shadow .3s;
      opacity:0; cursor:pointer; }
    .tool-card.visible { animation:fadeUp .5s ease forwards; }
    .tool-card:hover { transform:translateY(-6px); border-color:rgba(6,182,212,0.4); box-shadow:0 16px 40px rgba(0,0,0,0.35); }
    .tool-emoji { font-size:2rem; margin-bottom:10px; }
    .tool-card h4 { font-size:.9rem; font-weight:700; margin-bottom:4px; }
    .tool-card p { font-size:.78rem; color:var(--muted); line-height:1.4; }
    .tool-hint { font-size:.72rem; color:var(--accent3); margin-top:8px; font-weight:500; }

    /* MODAL */
    .modal-overlay { position:fixed; inset:0; background:rgba(0,0,0,0.75); z-index:1000;
      display:flex; align-items:center; justify-content:center; padding:20px;
      opacity:0; pointer-events:none; transition:opacity .3s; backdrop-filter:blur(6px); }
    .modal-overlay.open { opacity:1; pointer-events:all; }
    .modal { background:#14142a; border:1px solid rgba(124,58,237,0.25); border-radius:24px;
      max-width:620px; width:100%; max-height:88vh; overflow-y:auto;
      transform:scale(.92) translateY(20px); transition:transform .3s; position:relative;}
    .modal-overlay.open .modal { transform:scale(1) translateY(0); }
    .modal-img { width:100%; height:240px; object-fit:cover; border-radius:22px 22px 0 0; }
    .modal-body { padding:32px; }
    .modal-tag { display:inline-block; background:rgba(124,58,237,0.15); border:1px solid rgba(124,58,237,0.3);
      color:#a78bfa; padding:4px 14px; border-radius:50px; font-size:.75rem; font-weight:600;
      margin-bottom:14px; }
    .modal-title { font-family:'Montserrat',sans-serif; font-size:1.5rem; font-weight:800; margin-bottom:12px; }
    .modal-desc { color:var(--muted); line-height:1.8; font-size:.95rem; margin-bottom:20px; }
    .modal-features { list-style:none; display:flex; flex-direction:column; gap:10px; margin-bottom:24px; }
    .modal-features li { display:flex; align-items:center; gap:10px; font-size:.9rem; color:var(--muted); }
    .modal-features li::before { content:'✓'; color:#10b981; font-weight:700; flex-shrink:0; }
    .modal-close { position:absolute; top:20px; right:20px; background:rgba(255,255,255,0.08);
      border:none; color:var(--text); width:36px; height:36px; border-radius:50%;
      font-size:1.2rem; cursor:pointer; transition:background .2s; z-index:10; }
    .modal-close:hover { background:rgba(255,255,255,0.15); }
    .modal-header-wrap { position:relative; }
    .modal-link { display:inline-block; background:linear-gradient(135deg,var(--accent1),var(--accent2));
      color:#fff; padding:12px 28px; border-radius:50px; font-weight:700; font-size:.9rem;
      text-decoration:none; transition:transform .2s,box-shadow .2s; }
    .modal-link:hover { transform:translateY(-2px); box-shadow:0 8px 24px rgba(124,58,237,0.4); }

    /* METRICS */
    .metrics-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(220px,1fr)); gap:20px; margin-top:48px; }
    .metric-card { background:var(--card); border:1px solid var(--border); border-radius:20px; padding:30px 22px;
      border-left:3px solid var(--accent1); opacity:0; transform:translateY(20px); }
    .metric-card.visible { animation:fadeUp .5s ease forwards; }
    .metric-card:nth-child(2){border-left-color:var(--accent2)}
    .metric-card:nth-child(3){border-left-color:var(--accent3)}
    .metric-card:nth-child(4){border-left-color:#f59e0b}
    .metric-val { font-family:'Montserrat',sans-serif; font-size:2rem; font-weight:800; margin-bottom:6px; }
    .metric-card h4 { font-size:.93rem; font-weight:600; margin-bottom:6px; }
    .metric-card p { font-size:.82rem; color:var(--muted); line-height:1.5; }

    /* TIPS */
    #tips { background:rgba(236,72,153,0.03); }
    .tips-grid { display:grid; grid-template-columns:repeat(auto-fit,minmax(300px,1fr)); gap:22px; margin-top:48px; }
    .tip-card { background:var(--card); border:1px solid var(--border); border-radius:20px;
      padding:30px 26px; transition:transform .3s,border-color .3s; opacity:0; transform:translateY(30px); }
    .tip-card.visible { animation:fadeUp .6s ease forwards; }
    .tip-card:hover { transform:translateY(-6px); border-color:rgba(236,72,153,0.3); }
    .tip-num { font-family:'Montserrat',sans-serif; font-size:.75rem; font-weight:700;
      color:var(--accent2); letter-spacing:.1em; text-transform:uppercase; margin-bottom:14px; }
    .tip-card h3 { font-size:1.02rem; font-weight:700; margin-bottom:10px; }
    .tip-card p { font-size:.88rem; color:var(--muted); line-height:1.7; }

    /* CTA */
    .cta-section { text-align:center; padding:100px 20px;
      background:radial-gradient(ellipse 70% 60% at 50% 50%,rgba(124,58,237,0.1) 0%,transparent 70%); }
    .cta-section h2 { font-family:'Montserrat',sans-serif; font-size:clamp(2rem,4vw,3.2rem);
      font-weight:800; margin-bottom:20px; }
    .cta-section p { color:var(--muted); font-size:1.05rem; margin-bottom:40px; max-width:500px; margin-left:auto; margin-right:auto; }

    /* FOOTER */
    footer { border-top:1px solid rgba(255,255,255,0.07); padding:40px 60px;
      display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:16px; }
    .footer-copy { font-size:.85rem; color:var(--muted); }
    .footer-links { display:flex; gap:24px; }
    .footer-links a { font-size:.85rem; color:var(--muted); text-decoration:none; transition:color .3s; }
    .footer-links a:hover { color:var(--text); }

    /* ANIMATIONS */
    @keyframes fadeDown { from{opacity:0;transform:translateY(-24px)} to{opacity:1;transform:translateY(0)} }
    @keyframes fadeUp { from{opacity:0;transform:translateY(30px)} to{opacity:1;transform:translateY(0)} }
    @keyframes slideInRight { from{opacity:0;transform:translateX(40px)} to{opacity:1;transform:translateX(0)} }

    @media(max-width:768px) {
      nav{padding:14px 20px} .nav-links{display:none}
      .what-grid{grid-template-columns:1fr} footer{padding:30px 20px;flex-direction:column;text-align:center}
      .quiz-wrapper{padding:28px 20px}
    }
  </style>
</head>
<body>

<nav>
  <div class="logo">СММ Академия</div>
  <ul class="nav-links">
    <li><a href="#what">О СММ</a></li>
    <li><a href="#platforms">Платформы</a></li>
    <li><a href="#steps">Стратегия</a></li>
    <li><a href="#tools">Инструменты</a></li>
    <li><a href="#quiz">Тест</a></li>
    <li><a href="#tips">Советы</a></li>
  </ul>
  <button class="nav-btn">Начать</button>
</nav>

<section class="hero">
  <div class="hero-bg"></div>
  <div class="floaters">
    <div class="floater">📱</div><div class="floater">💬</div>
    <div class="floater">📊</div><div class="floater">🚀</div>
    <div class="floater">❤️</div><div class="floater">🎯</div>
  </div>
  <div class="hero-badge">✦ Всё о социальных сетях</div>
  <h1>Ведение деятельности<br/><span>в социальных сетях</span></h1>
  <p class="hero-sub">От стратегии до аналитики — полное руководство по продвижению бизнеса и личного бренда в digital-пространстве.</p>
  <div class="hero-btns">
    <a href="#steps" class="btn-primary">Начать изучение →</a>
    <a href="#platforms" class="btn-outline">Выбрать платформу</a>
  </div>
  <div class="hero-stats">
    <div class="stat"><div class="stat-num">5.1B</div><div class="stat-label">пользователей соцсетей</div></div>
    <div class="stat"><div class="stat-num">63%</div><div class="stat-label">времени онлайн — в соцсетях</div></div>
    <div class="stat"><div class="stat-num">×3.2</div><div class="stat-label">ROI от SMM-стратегии</div></div>
  </div>
</section>

<section id="what">
  <div class="container">
    <div class="what-grid">
      <div class="what-text">
        <div class="section-label">Что такое СММ</div>
        <h2 class="section-title">Управление присутствием бренда в сети</h2>
        <p>СММ (Social Media Marketing) — это комплекс действий по созданию контента, выстраиванию коммуникации с аудиторией и продвижению бренда через социальные платформы.</p>
        <p>Грамотное ведение аккаунтов позволяет привлекать клиентов, выстраивать доверие и превращать подписчиков в покупателей.</p>
        <a href="#steps" class="btn-primary" style="margin-top:28px;display:inline-block;">Узнать стратегию →</a>
      </div>
      <div class="what-cards">
        <div class="mini-card"><div class="mini-icon" style="background:rgba(124,58,237,0.15);">🎯</div><div><h4>Целевой охват</h4><p>Показывайте контент тем, кому он действительно нужен</p></div></div>
        <div class="mini-card"><div class="mini-icon" style="background:rgba(236,72,153,0.15);">💡</div><div><h4>Контент-стратегия</h4><p>Системный подход к созданию и публикации материалов</p></div></div>
        <div class="mini-card"><div class="mini-icon" style="background:rgba(6,182,212,0.15);">📈</div><div><h4>Рост аудитории</h4><p>Органическое и платное привлечение подписчиков</p></div></div>
        <div class="mini-card"><div class="mini-icon" style="background:rgba(245,158,11,0.15);">🤝</div><div><h4>Вовлечённость</h4><p>Диалог с аудиторией, комментарии, сторис, опросы</p></div></div>
      </div>
    </div>
  </div>
</section>

<section id="platforms">
  <div class="container">
    <div class="section-label">Платформы</div>
    <h2 class="section-title">Где продвигаться?</h2>
    <p class="section-desc">У каждой платформы своя аудитория и формат. Выбирайте те, где живут ваши клиенты.</p>
    <div class="platforms-grid">
      
      <a href="https://www.instagram.com" target="_blank" class="platform-link">
        <div class="platform-card">
          <div class="platform-img-container">
            <img class="platform-img" src="https://images.unsplash.com/photo-1611267254323-4db7b39c732c?w=500&q=80" alt="Instagram">
          </div>
          <div class="platform-content">
            <div class="platform-icon-wrap">📸</div>
            <h3>Instagram</h3>
            <p>Визуальный контент, Reels, сторис, магазин. Идеально для lifestyle и товаров.</p>
            <div class="platform-tag" style="background:rgba(236,72,153,0.15);color:#f472b6;">2 млрд пользователей</div>
          </div>
        </div>
      </a>

      <a href="https://telegram.org" target="_blank" class="platform-link">
        <div class="platform-card">
          <div class="platform-img-container">
            <img class="platform-img" src="https://images.unsplash.com/photo-1614680376739-414d95ff43df?w=500&q=80" alt="Telegram">
          </div>
          <div class="platform-content">
            <div class="platform-icon-wrap">✈️</div>
            <h3>Telegram</h3>
            <p>Каналы, боты, чаты. Высокая вовлечённость. Сильный инструмент для экспертов.</p>
            <div class="platform-tag" style="background:rgba(6,182,212,0.15);color:#38bdf8;">900 млн пользователей</div>
          </div>
        </div>
      </a>

      <a href="https://www.tiktok.com" target="_blank" class="platform-link">
        <div class="platform-card">
          <div class="platform-img-container">
            <img class="platform-img" src="https://images.unsplash.com/photo-1598550476439-6847785fce6e?w=500&q=80" alt="TikTok">
          </div>
          <div class="platform-content">
            <div class="platform-icon-wrap">🎵</div>
            <h3>TikTok</h3>
            <p>Короткие видео, вирусный охват. Молодая аудитория, быстрый рост.</p>
            <div class="platform-tag" style="background:rgba(124,58,237,0.15);color:#a78bfa;">1.5 млрд пользователей</div>
          </div>
        </div>
      </a>

      <a href="https://www.youtube.com" target="_blank" class="platform-link">
        <div class="platform-card">
          <div class="platform-img-container">
            <img class="platform-img" src="https://images.unsplash.com/photo-1611162617213-7d7a39e9b1d7?w=500&q=80" alt="YouTube">
          </div>
          <div class="platform-content">
            <div class="platform-icon-wrap">▶️</div>
            <h3>YouTube</h3>
            <p>Длинный и короткий видеоформат. Долгосрочное доверие и SEO-трафик.</p>
            <div class="platform-tag" style="background:rgba(239,68,68,0.15);color:#f87171;">2.7 млрд пользователей</div>
          </div>
        </div>
      </a>

      <a href="https://www.linkedin.com" target="_blank" class="platform-link">
        <div class="platform-card">
          <div class="platform-img-container">
            <img class="platform-img" src="https://images.unsplash.com/photo-1560179707-f14e90ef3623?w=500&q=80" alt="LinkedIn">
          </div>
          <div class="platform-content">
            <div class="platform-icon-wrap">💼</div>
            <h3>LinkedIn</h3>
            <p>B2B, экспертный контент, нетворкинг. Для профессионального бренда.</p>
            <div class="platform-tag" style="background:rgba(59,130,246,0.15);color:#60a5fa;">1 млрд пользователей</div>
          </div>
        </div>
      </a>

    </div>
  </div>
</section>

<section id="steps">
  <div class="container">
    <div class="section-label">Стратегия</div>
    <h2 class="section-title">Как выстроить работу в соцсетях</h2>
    <p class="section-desc">Пошаговый процесс от анализа до масштабирования.</p>
    <div class="steps-list">
      <div class="step"><div class="step-num">01</div><div><h3>Анализ целевой аудитории</h3><p>Определите кто ваш client: возраст, интересы, боли и желания. Создайте подробный портрет покупателя.</p><div class="step-tags"><span class="tag">Опросы</span><span class="tag">Анализ конкурентов</span><span class="tag">Персонажи</span></div></div></div>
      <div class="step"><div class="step-num">02</div><div><h3>Выбор платформ и форматов</h3><p>Не нужно присутствовать везде. Выберите 1–2 платформы, где сосредоточена ваша аудитория.</p><div class="step-tags"><span class="tag">Видео</span><span class="tag">Карусели</span><span class="tag">Сторис</span><span class="tag">Тексты</span></div></div></div>
      <div class="step"><div class="step-num">03</div><div><h3>Контент-план и рубрики</h3><p>Разработайте систему рубрик: обучающий, развлекательный, продающий и личный контент.</p><div class="step-tags"><span class="tag">Контент-план</span><span class="tag">Рубрики</span><span class="tag">Частота постов</span></div></div></div>
      <div class="step"><div class="step-num">04</div><div><h3>Оформление профиля</h3><p>Аватар, шапка профиля, highlights — всё это первое впечатление. Профиль должен за 3 секунды отвечать на вопрос «зачем подписываться».</p><div class="step-tags"><span class="tag">Визуальный стиль</span><span class="tag">Bio</span><span class="tag">Highlights</span></div></div></div>
      <div class="step"><div class="step-num">05</div><div><h3>Публикация и взаимодействие</h3><p>Регулярность важнее частоты. Отвечайте на комментарии, задавайте вопросы, проводите опросы.</p><div class="step-tags"><span class="tag">Регулярность</span><span class="tag">Комментарии</span><span class="tag">Коллаборации</span></div></div></div>
      <div class="step"><div class="step-num">06</div><div><h3>Аналитика и оптимизация</h3><p>Раз в неделю анализируйте показатели: охват, вовлечённость, переходы, продажи.</p><div class="step-tags"><span class="tag">Охват</span><span class="tag">ER</span><span class="tag">Конверсия</span></div></div></div>
    </div>
  </div>
</section>

<section id="tools">
  <div class="container">
    <div class="section-label">Инструменты</div>
    <h2 class="section-title">Чем пользуются СММ-специалисты</h2>
    <p class="section-desc">Нажмите на любой инструмент — узнайте подробнее о его возможностях.</p>
    <div class="tools-grid">
      <div class="tool-card" onclick="openTool('canva')"><div class="tool-emoji">🎨</div><h4>Canva</h4><p>Дизайн постов и сторис</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('later')"><div class="tool-emoji">📅</div><h4>Later</h4><p>Планирование публикаций</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('metricool')"><div class="tool-emoji">📊</div><h4>Metricool</h4><p>Аналитика соцсетей</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('capcut')"><div class="tool-emoji">🎬</div><h4>CapCut</h4><p>Монтаж видео для Reels</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('chatgpt')"><div class="tool-emoji">🤖</div><h4>ChatGPT</h4><p>Генерация текстов</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('linktree')"><div class="tool-emoji">🔗</div><h4>Linktree</h4><p>Мультиссылка в профиле</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('publer')"><div class="tool-emoji">🔍</div><h4>Publer</h4><p>Анализ конкурентов</p><div class="tool-hint">Нажмите для деталей →</div></div>
      <div class="tool-card" onclick="openTool('manychat')"><div class="tool-emoji">📧</div><h4>ManyChat</h4><p>Чат-боты для директа</p><div class="tool-hint">Нажмите для деталей →</div></div>
    </div>
  </div>
</section>

<section id="quiz">
  <div class="container">
    <div class="section-label">Проверь себя</div>
    <h2 class="section-title">Тест по СММ</h2>
    <p class="section-desc">Ответьте на вопросы и узнайте, насколько хорошо вы разбираетесь в социальных сетях.</p>
    <div class="quiz-wrapper">
      <div id="quiz-main">
        <div class="quiz-question" id="q-text"></div>
        <div class="quiz-options" id="q-options"></div>
        <div class="quiz-feedback" id="q-feedback"></div>
        <div class="quiz-nav">
          <div class="quiz-progress" id="q-progress"></div>
          <button class="quiz-next" id="q-next" onclick="nextQuestion()">Следующий вопрос →</button>
        </div>
      </div>
      <div class="quiz-result" id="quiz-result">
        <div class="quiz-score" id="result-score"></div>
        <h3 id="result-title"></h3>
        <p id="result-desc"></p>
        <button class="quiz-restart" onclick="restartQuiz()">Пройти заново</button>
      </div>
    </div>
  </div>
</section>

<section id="metrics">
  <div class="container">
    <div class="section-label">Метрики</div>
    <h2 class="section-title">Как измерить эффективность</h2>
    <p class="section-desc">Следите за этими показателями, чтобы понимать, работает ли ваша стратегия.</p>
    <div class="metrics-grid">
      <div class="metric-card"><div class="metric-val" style="color:var(--accent1)">ER</div><h4>Вовлечённость</h4><p>Лайки + комментарии + сохранения / охват × 100%. Норма: 2–5%.</p></div>
      <div class="metric-card"><div class="metric-val" style="color:var(--accent2)">Reach</div><h4>Охват</h4><p>Уникальные пользователи, увидевшие ваш контент. Показывает реальный масштаб.</p></div>
      <div class="metric-card"><div class="metric-val" style="color:var(--accent3)">CTR</div><h4>Клики по ссылке</h4><p>Процент перешедших по ссылке. Мерило интереса к офферу.</p></div>
      <div class="metric-card"><div class="metric-val" style="color:#f59e0b">ROI</div><h4>Возврат инвестиций</h4><p>Доход от SMM минус затраты. Главная бизнес-метрика.</p></div>
    </div>
  </div>
</section>

<section id="tips">
  <div class="container">
    <div class="section-label">Лайфхаки</div>
    <h2 class="section-title">Советы для роста аккаунта</h2>
    <p class="section-desc">Проверенные практики от практикующих СММ-специалистов.</p>
    <div class="tips-grid">
      <div class="tip-card"><div class="tip-num">Совет 01</div><h3>Публикуйте в «золотое время»</h3><p>Анализируйте, когда ваша аудитория онлайн. Обычно утро (8–10) и вечер (19–22).</p></div>
      <div class="tip-card"><div class="tip-num">Совет 02</div><h3>Используйте хэштеги точечно</h3><p>Не гонитесь за миллионными хэштегами. Используйте нишевые теги с охватом 50–500 тысяч.</p></div>
      <div class="tip-card"><div class="tip-num">Совет 03</div><h3>Сторис — ваш главный инструмент</h3><p>Сторис смотрят до 70% подписчиков. Используйте опросы, вопросы и слайдеры.</p></div>
      <div class="tip-card"><div class="tip-num">Совет 04</div><h3>Батчинг контента</h3><p>Снимайте весь контент за один день в неделю. Экономит время и сохраняет единый стиль.</p></div>
      <div class="tip-card"><div class="tip-num">Совет 05</div><h3>Коллаборации с другими авторами</h3><p>Совместные публикации дают доступ к чужой аудитории. Ищите авторов со смежной нишей.</p></div>
      <div class="tip-card"><div class="tip-num">Совет 06</div><h3>Отвечайте на комментарии в первый час</h3><p>Алгоритмы оценивают активность сразу после публикации. Это резко увеличивает охват.</p></div>
    </div>
  </div>
</section>

<section class="cta-section">
  <h2>Готовы начать <span style="background:linear-gradient(90deg,var(--accent1),var(--accent2));-webkit-background-clip:text;-webkit-text-fill-color:transparent;">расти в соцсетях?</span></h2>
  <p>Применяйте эти знания на практике — и ваш аккаунт начнёт работать как инструмент продаж.</p>
  <a href="#steps" class="btn-primary">Начать прямо сейчас →</a>
</section>

<footer>
  <div class="logo">СММ Академия</div>
  <div class="footer-copy">© 2024 Все права защищены</div>
  <div class="footer-links">
    <a href="#what">О СММ</a><a href="#platforms">Платформы</a><a href="#tips">Советы</a>
  </div>
</footer>

<div class="modal-overlay" id="modal-overlay" onclick="closeModal(event)">
  <div class="modal" id="modal">
    <div class="modal-header-wrap">
      <img id="modal-img" class="modal-img" src="" alt=""/>
      <button class="modal-close" onclick="closeModalBtn()">✕</button>
    </div>
    <div class="modal-body">
      <div class="modal-tag" id="modal-tag"></div>
      <div class="modal-title" id="modal-title"></div>
      <div class="modal-desc" id="modal-desc"></div>
      <ul class="modal-features" id="modal-features"></ul>
      <a id="modal-link" class="modal-link" href="#" target="_blank">Открыть сайт →</a>
    </div>
  </div>
</div>

<script>
const tools = {
  canva: {
    tag: 'Дизайн',
    title: 'Canva — визуальный редактор',
    img: 'https://images.unsplash.com/photo-1611532736597-de2d4265fba3?w=800&q=80',
    desc: 'Canva — это онлайн-платформа для создания профессионального визуального контента без навыков дизайна. Тысячи готовых шаблонов для постов, сторис, баннеров, презентаций и многого другого.',
    features: ['Более 250 000 готовых шаблонов', 'Брендкит: сохраните цвета и шрифты компании', 'Командная работа в реальном времени', 'Экспорт в любой формат: PNG, MP4, PDF', 'Планировщик публикаций в соцсети'],
    link: 'https://canva.com'
  },
  later: {
    tag: 'Планирование',
    title: 'Later — умный планировщик',
    img: 'https://images.unsplash.com/photo-1484480974693-6ca0a78fb36b?w=800&q=80',
    desc: 'Later помогает планировать, составлявать расписание и автоматически публиковать контент во все соцсети. Визуальный редактор ленты позволяет увидеть, как будет выглядеть ваш профиль.',
    features: ['Автопостинг в Instagram, TikTok, Facebook', 'Визуальный планировщик ленты Instagram', 'Аналитика лучшего времени для публикаций', 'Linkin.bio — мультиссылка в профиле', 'Командный доступ и комментарии'],
    link: 'https://later.com'
  },
  metricool: {
    tag: 'Аналитика',
    title: 'Metricool — аналитика всех соцсетей',
    img: 'https://images.unsplash.com/photo-1551288049-bebda4e38f71?w=800&q=80',
    desc: 'Metricool объединяет аналитику всех ваших соцсетей в одном дашборде. Отслеживайте рост, вовлечённость и сравнивайте с конкурентами. Идеальный инструмент для СММ-специалистов и агентств.',
    features: ['Единый дашборд для всех платформ', 'Анализ конкурентов и их стратегий', 'Отчёты с белым лейблом для клиентов', 'Отслеживание хэштегов и упоминаний', 'Планировщик с рекомендациями по времени'],
    link: 'https://metricool.com'
  },
  capcut: {
    tag: 'Видеомонтаж',
    title: 'CapCut — монтаж для соцсетей',
    img: 'https://images.unsplash.com/photo-1536240478700-b869ad10e128?w=800&q=80',
    desc: 'CapCut — бесплатный видеоредактор от ByteDance, созданный специально для создания коротких вирусных видео. Поддерживает автоматические субтитры, тренды TikTok и мощные ИИ-функции.',
    features: ['Автоматические субтитры на русском', 'Тысячи трендовых шаблонов и эффектов', 'ИИ-удаление фона без зелёного экрана', 'Синхронизация с музыкой в один клик', 'Экспорт в 4K для YouTube Shorts и Reels'],
    link: 'https://capcut.com'
  },
  chatgpt: {
    tag: 'ИИ-инструмент',
    title: 'ChatGPT — ИИ-помощник для контента',
    img: 'https://images.unsplash.com/photo-1677442136019-21780ecad995?w=800&q=80',
    desc: 'ChatGPT помогает СММ-специалистам генерировать идеи для контента, писать посты, придумывать заголовки, создавать рубрики и отвечать на комментарии. Экономит до 60% времени на создание текстов.',
    features: ['Генерация постов для любой соцсети', 'Создание контент-плана на месяц', 'Адаптация текста под разные платформы', 'Ответы на негативные комментарии', 'Написание технических заданий для дизайнеров'],
    link: 'https://chat.openai.com'
  },
  linktree: {
    tag: 'Мультиссылка',
    title: 'Linktree — все ссылки в одном месте',
    img: 'https://images.unsplash.com/photo-1432888622747-4eb9a8efeb07?w=800&q=80',
    desc: 'Linktree создаёт одну страницу со всеми вашими важными ссылками. Вместо одной ссылки в профиле — целый каталог: сайт, магазин, Telegram, WhatsApp, каталог и всё остальное.',
    features: ['Неограниченное количество ссылок', 'Аналитика кликов по каждой ссылке', 'Встроенные видео и музыкальные плееры', 'Приём оплаты прямо со страницы', 'Кастомизация под ваш брендинг'],
    link: 'https://linktr.ee'
  },
  publer: {
    tag: 'Анализ',
    title: 'Publer — планировщик и аналитика',
    img: 'https://images.unsplash.com/photo-1460925895917-afdab827c52f?w=800&q=80',
    desc: 'Publer — мощный инструмент для планирования публикаций и глубокого анализа эффективности контента. Поддерживает более 15 социальных платформ и предоставляет детальную статистику.',
    features: ['Автопостинг в 15+ соцсетей', 'Анализ лучших хэштегов по нише', 'Watermark для защиты фото', 'RSS-автоматизация публикаций', 'Детальные отчёты по каждому посту'],
    link: 'https://publer.io'
  },
  manychat: {
    tag: 'Чат-боты',
    title: 'ManyChat — автоматизация директа',
    img: 'https://images.unsplash.com/photo-1531746790731-6c087fecd65a?w=800&q=80',
    desc: 'ManyChat позволяет создавать чат-боты для Instagram Direct, Facebook Messenger и Telegram без навыков программирования. Автоматизируйте ответы, квалифицируйте лиды и совершайте продажи 24/7.',
    features: ['Боты для Instagram, Facebook, Telegram', 'Автоответы на ключевые слова в комментариях', 'Квалификация лидов через диалог', 'Интеграция с CRM и email-сервисами', 'Аналитика конверсии и воронок продаж'],
    link: 'https://manychat.com'
  }
};

const questions = [
  { q:'Что такое ER (Engagement Rate)?', options:['Количество подписчиков','Процент вовлечённости аудитории','Стоимость рекламы','Количество просмотров'], correct:1, explanation:'ER — это отношение взаимодействий (лайки, комментарии, сохранения) к охвату, умноженное на 100%. Норма — 2–5% для крупных аккаунтов.' },
  { q:'Какой формат контента даёт наибольший органический охват в Instagram?', options:['Статичные фото','Карусели','Reels (короткие видео)','Текстовые посты'], correct:2, explanation:'Reels — приоритетный формат для алгоритмов Instagram. Платформа активно продвигает короткие видео, давая им в 3–5 раз больший органический охват.' },
  { q:'Что такое контент-план?', options:['Бюджет на рекламу','График публикаций с темами и форматами','Список подписчиков','Анализ конкурентов'], correct:1, explanation:'Контент-план — это заранее составленный календарь публикаций с указанием тем, форматов, рубрик и времени выхода каждого поста.' },
  { q:'Для какой аудитории лучше всего подходит LinkedIn?', options:['Подростки 13–17 лет','B2C продажи одежды','B2B и профессиональный нетворкинг','Геймеры и стримеры'], correct:2, explanation:'LinkedIn — это профессиональная сеть для бизнес-аудитории. Лучше всего подходит для B2B, поиска партнёров, рекрутинга и развития экспертного личного бренда.' },
  { q:'Что такое «золотое время» для публикаций?', options:['Когда конкуренты не публикуют','Когда ваша аудитория наиболее активна онлайн','Утро понедельника для всех ниш','Ночные часы для большего охвата'], correct:1, explanation:'«Золотое время» — это период, когда именно ваша аудитория максимально активна. Его можно найти в аналитике каждой платформы в разделе «Аудитория».' },
  { q:'Какой инструмент лучше всего подойдёт для создания визуального контента без дизайнерских навыков?', options:['Photoshop','Canva','Excel','Google Docs'], correct:1, explanation:'Canva — онлайн-редактор с тысячами готовых шаблонов. Не требует дизайнерских навыков и позволяет быстро создавать профессиональные посты, сторис и баннеры.' }
];

let current = 0, score = 0, answered = false;

function renderQuestion() {
  const q = questions[current];
  document.getElementById('q-text').textContent = q.q;
  document.getElementById('q-progress').textContent = `Вопрос ${current+1} из ${questions.length}`;
  document.getElementById('q-feedback').className = 'quiz-feedback';
  document.getElementById('q-feedback').textContent = '';
  document.getElementById('q-next').className = 'quiz-next';
  answered = false;
  const opts = document.getElementById('q-options');
  opts.innerHTML = '';
  q.options.forEach((o, i) => {
    const btn = document.createElement('button');
    btn.className = 'quiz-option';
    btn.innerHTML = `<span class="quiz-icon">${String.fromCharCode(65+i)}</span>${o}`;
    btn.onclick = () => selectAnswer(i);
    opts.appendChild(btn);
  });
}

function selectAnswer(i) {
  if (answered) return;
  answered = true;
  const q = questions[current];
  const btns = document.querySelectorAll('.quiz-option');
  btns.forEach((b, idx) => {
    b.classList.add('disabled');
    if (idx === q.correct) b.classList.add('correct');
    else if (idx === i && i !== q.correct) b.classList.add('wrong');
  });
  const fb = document.getElementById('q-feedback');
  if (i === q.correct) {
    score++;
    fb.className = 'quiz-feedback show ok';
    fb.innerHTML = '✅ Верно! ' + q.explanation;
  } else {
    fb.className = 'quiz-feedback show fail';
    fb.innerHTML = '❌ Неверно. ' + q.explanation;
  }
  document.getElementById('q-next').className = 'quiz-next show';
  if (current === questions.length - 1) {
    document.getElementById('q-next').textContent = 'Узнать результат →';
  }
}

function nextQuestion() {
  current++;
  if (current >= questions.length) {
    showResult(); return;
  }
  renderQuestion();
}

function showResult() {
  document.getElementById('quiz-main').style.display = 'none';
  const res = document.getElementById('quiz-result');
  res.className = 'quiz-result show';
  document.getElementById('result-score').textContent = score + '/' + questions.length;
  if (score >= 5) {
    document.getElementById('result-title').textContent = '🏆 Отличный результат!';
    document.getElementById('result-desc').textContent = 'Вы отлично разбираетесь в СММ! Применяйте эти знания на практике.';
  } else if (score >= 3) {
    document.getElementById('result-title').textContent = '👍 Хороший старт!';
    document.getElementById('result-desc').textContent = 'Базовые знания есть. Рекомендуем ещё раз изучить разделы выше.';
  } else {
    document.getElementById('result-title').textContent = '📚 Нужно учиться!';
    document.getElementById('result-desc').textContent = 'Прочитайте все разделы на этой странице — и пройдите тест снова!';
  }
}

function restartQuiz() {
  current = 0; score = 0; answered = false;
  document.getElementById('quiz-main').style.display = 'block';
  document.getElementById('quiz-result').className = 'quiz-result';
  renderQuestion();
}

function openTool(key) {
  const t = tools[key];
  document.getElementById('modal-img').src = t.img;
  document.getElementById('modal-img').alt = t.title;
  document.getElementById('modal-tag').textContent = t.tag;
  document.getElementById('modal-title').textContent = t.title;
  document.getElementById('modal-desc').textContent = t.desc;
  document.getElementById('modal-link').href = t.link;
  const ul = document.getElementById('modal-features');
  ul.innerHTML = '';
  t.features.forEach(f => { const li = document.createElement('li'); li.textContent = f; ul.appendChild(li); });
  document.getElementById('modal-overlay').classList.add('open');
  document.body.style.overflow = 'hidden';
}

function closeModal(e) {
  if (e.target === document.getElementById('modal-overlay')) closeModalBtn();
}
function closeModalBtn() {
  document.getElementById('modal-overlay').classList.remove('open');
  document.body.style.overflow = '';
}
document.addEventListener('keydown', e => { if (e.key === 'Escape') closeModalBtn(); });

const observer = new IntersectionObserver((entries) => {
  entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold: 0.12 });
document.querySelectorAll('.platform-card,.step,.tool-card,.metric-card,.tip-card,.mini-card').forEach(el => observer.observe(el));

['.platforms-grid .platform-link','.tools-grid .tool-card','.tips-grid .tip-card',
 '.metrics-grid .metric-card','.what-cards .mini-card','.steps-list .step'].forEach(sel => {
  document.querySelectorAll(sel).forEach((el, i) => { el.style.animationDelay = (i*0.1)+'s'; });
});

document.querySelectorAll('a[href^="#"]').forEach(l => {
  l.addEventListener('click', e => {
    // Делаем плавный скролл только если это внутренняя ссылка хедера
    if(l.classList.contains('platform-link')) return;
    e.preventDefault();
    const t = document.querySelector(l.getAttribute('href'));
    if (t) t.scrollIntoView({behavior:'smooth'});
  });
});

renderQuestion();
</script>
</body>
</html>
