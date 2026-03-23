<!DOCTYPE html>
<html lang="ka">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>HOMEDIC — ექთნები ბინაზე გამოძახებით</title>
  <style>
    @import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&display=swap');

    *, *::before, *::after { margin: 0; padding: 0; box-sizing: border-box; }

    :root {
      --navy: #0f1e3d;
      --navy2: #1a2f5e;
      --blue: #2563eb;
      --blue2: #3b82f6;
      --accent: #e63946;
      --gray-bg: #f0f4fb;
      --gray-light: #dde4f0;
      --text: #0f1e3d;
      --muted: #5a6a8a;
      --white: #ffffff;
    }

    html { scroll-behavior: smooth; }
    body { font-family: 'Inter', sans-serif; color: var(--text); background: var(--white); overflow-x: hidden; }

    /* ===== NAVBAR ===== */
    nav {
      position: fixed; top: 0; left: 0; right: 0; z-index: 1000;
      background: rgba(10, 18, 40, 0.92);
      backdrop-filter: blur(14px);
      display: flex; align-items: center; justify-content: space-between;
      padding: 0 6%; height: 60px;
      border-bottom: 1px solid rgba(255,255,255,0.07);
    }
    .nav-brand {
      font-size: 1.3rem; font-weight: 800; color: white;
      letter-spacing: 0.08em; display: flex; align-items: center; gap: 10px;
    }
    .nav-dot { width: 8px; height: 8px; background: var(--accent); border-radius: 50%; animation: blink 2s infinite; }
    @keyframes blink { 0%,100%{opacity:1} 50%{opacity:0.3} }
    .nav-phone {
      display: flex; align-items: center; gap: 8px;
      color: white; font-size: 0.9rem; font-weight: 600;
      text-decoration: none; letter-spacing: 0.04em;
      background: rgba(37,99,235,0.25); border: 1px solid rgba(37,99,235,0.5);
      padding: 7px 16px; border-radius: 30px;
      transition: background 0.2s;
    }
    .nav-phone:hover { background: rgba(37,99,235,0.45); }

    /* ===== HERO ===== */
    #hero {
      min-height: 100vh;
      background: var(--navy);
      display: flex; align-items: center;
      padding: 80px 6% 60px;
      position: relative; overflow: hidden;
    }

    /* animated grid bg */
    .hero-grid {
      position: absolute; inset: 0;
      background-image:
        linear-gradient(rgba(37,99,235,0.07) 1px, transparent 1px),
        linear-gradient(90deg, rgba(37,99,235,0.07) 1px, transparent 1px);
      background-size: 60px 60px;
      animation: gridMove 20s linear infinite;
    }
    @keyframes gridMove { from{background-position:0 0} to{background-position:60px 60px} }

    /* floating orbs */
    .orb {
      position: absolute; border-radius: 50%;
      filter: blur(80px); pointer-events: none;
    }
    .orb1 { width:500px;height:500px; background:rgba(37,99,235,0.15); top:-100px; right:-100px; animation: float1 8s ease-in-out infinite; }
    .orb2 { width:300px;height:300px; background:rgba(230,57,70,0.10); bottom:-80px; left:10%; animation: float2 10s ease-in-out infinite; }
    .orb3 { width:200px;height:200px; background:rgba(96,165,250,0.12); top:40%; left:40%; animation: float1 12s ease-in-out infinite reverse; }
    @keyframes float1 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(-30px,30px)} }
    @keyframes float2 { 0%,100%{transform:translate(0,0)} 50%{transform:translate(20px,-20px)} }

    .hero-inner {
      max-width: 1200px; margin: 0 auto; width: 100%;
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 60px; align-items: center; position: relative; z-index: 2;
    }

    .hero-badge {
      display: inline-flex; align-items: center; gap: 8px;
      background: rgba(230,57,70,0.12); border: 1px solid rgba(230,57,70,0.35);
      color: #ff8a80; font-size: 0.73rem; font-weight: 700;
      letter-spacing: 0.14em; text-transform: uppercase;
      padding: 6px 16px; border-radius: 30px; margin-bottom: 28px;
      animation: fadeSlideDown 0.8s ease both;
    }
    .hero-badge-dot { width:6px;height:6px;background:#ff8a80;border-radius:50%;animation:pulse 1.5s infinite; }
    @keyframes pulse { 0%,100%{transform:scale(1);opacity:1} 50%{transform:scale(1.6);opacity:0.4} }

    .hero-title {
      font-size: clamp(1.7rem, 3.2vw, 2.6rem);
      font-weight: 800; color: white; line-height: 1.2;
      margin-bottom: 22px; letter-spacing: -0.02em;
      animation: fadeSlideUp 0.9s ease 0.1s both;
    }
    .hero-title .hl {
      background: linear-gradient(90deg, #60a5fa, #a78bfa);
      -webkit-background-clip: text; -webkit-text-fill-color: transparent;
      background-clip: text;
    }

    .hero-sub {
      font-size: 0.93rem; color: rgba(255,255,255,0.65);
      line-height: 1.8; margin-bottom: 38px; max-width: 500px;
      animation: fadeSlideUp 0.9s ease 0.2s both;
    }

    .hero-btn {
      display: inline-flex; align-items: center; gap: 10px;
      background: linear-gradient(135deg, var(--blue), #1d4ed8);
      color: white; font-size: 0.9rem; font-weight: 700;
      padding: 15px 32px; border-radius: 10px;
      text-decoration: none; border: none; cursor: pointer;
      box-shadow: 0 8px 32px rgba(37,99,235,0.4);
      transition: transform 0.2s, box-shadow 0.2s;
      animation: fadeSlideUp 0.9s ease 0.3s both;
    }
    .hero-btn:hover { transform: translateY(-3px); box-shadow: 0 14px 40px rgba(37,99,235,0.55); }
    .hero-btn-arrow { transition: transform 0.2s; }
    .hero-btn:hover .hero-btn-arrow { transform: translateX(5px); }

    .hero-img-wrap {
      position: relative; display: flex; justify-content: center;
      animation: fadeSlideUp 1s ease 0.4s both;
    }
    .hero-img-card {
      position: relative; border-radius: 20px; overflow: hidden;
      border: 1px solid rgba(255,255,255,0.1);
      box-shadow: 0 30px 80px rgba(0,0,0,0.5);
    }
    .hero-img-card img { width: 100%; max-width: 440px; display: block; }
    .hero-img-overlay {
      position: absolute; inset: 0;
      background: linear-gradient(to top, rgba(15,30,61,0.6) 0%, transparent 50%);
    }

    /* floating stats */
    .hero-stat {
      position: absolute;
      background: rgba(255,255,255,0.08);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(255,255,255,0.15);
      border-radius: 14px; padding: 12px 18px;
      color: white;
    }
    .hero-stat-num { font-size: 1.3rem; font-weight: 800; color: #60a5fa; }
    .hero-stat-label { font-size: 0.72rem; color: rgba(255,255,255,0.6); margin-top: 2px; }
    .stat1 { top: -20px; left: -30px; animation: floatStat 4s ease-in-out infinite; }
    .stat2 { bottom: 30px; right: -30px; animation: floatStat 4s ease-in-out infinite 2s; }
    @keyframes floatStat { 0%,100%{transform:translateY(0)} 50%{transform:translateY(-10px)} }

    @keyframes fadeSlideDown { from{opacity:0;transform:translateY(-20px)} to{opacity:1;transform:translateY(0)} }
    @keyframes fadeSlideUp { from{opacity:0;transform:translateY(30px)} to{opacity:1;transform:translateY(0)} }

    /* ===== SECTIONS ===== */
    section { padding: 90px 6%; }
    .section-inner { max-width: 1100px; margin: 0 auto; }
    .section-label {
      font-size: 0.7rem; font-weight: 700; letter-spacing: 0.16em;
      text-transform: uppercase; color: var(--blue); margin-bottom: 10px;
    }
    .section-title {
      font-size: clamp(1.4rem, 2.8vw, 2rem); font-weight: 800;
      color: var(--navy); margin-bottom: 14px; line-height: 1.25; letter-spacing: -0.02em;
    }
    .section-desc { font-size: 0.93rem; color: var(--muted); max-width: 580px; line-height: 1.8; }

    /* reveal animation */
    .reveal {
      opacity: 0; transform: translateY(40px);
      transition: opacity 0.7s ease, transform 0.7s ease;
    }
    .reveal.visible { opacity: 1; transform: translateY(0); }
    .reveal-delay-1 { transition-delay: 0.1s; }
    .reveal-delay-2 { transition-delay: 0.2s; }
    .reveal-delay-3 { transition-delay: 0.3s; }
    .reveal-delay-4 { transition-delay: 0.4s; }

    /* ===== PRINCIPLES ===== */
    #principles { background: var(--gray-bg); }

    .principles-grid {
      display: grid; grid-template-columns: repeat(3,1fr);
      gap: 24px; margin-top: 52px;
    }
    .p-card {
      background: white; border-radius: 18px;
      padding: 36px 28px; border: 1px solid var(--gray-light);
      position: relative; overflow: hidden;
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .p-card::before {
      content: ''; position: absolute;
      top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, var(--blue), #a78bfa);
      transform: scaleX(0); transform-origin: left;
      transition: transform 0.4s ease;
    }
    .p-card:hover::before { transform: scaleX(1); }
    .p-card:hover { transform: translateY(-6px); box-shadow: 0 20px 50px rgba(15,30,61,0.12); }
    .p-card-icon {
      width: 56px; height: 56px;
      background: linear-gradient(135deg, var(--navy), var(--blue));
      border-radius: 14px; display: flex; align-items: center; justify-content: center;
      margin-bottom: 22px;
      box-shadow: 0 8px 20px rgba(37,99,235,0.25);
    }
    .p-card h3 { font-size: 1rem; font-weight: 700; color: var(--navy); margin-bottom: 10px; }
    .p-card p { font-size: 0.86rem; color: var(--muted); line-height: 1.75; }

    /* ===== SERVICES ===== */
    #services { background: white; }

    .services-layout {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 28px; margin-top: 52px;
    }
    .svc-card {
      border-radius: 18px; overflow: hidden;
      position: relative; min-height: 200px;
      background: var(--navy);
      display: flex; flex-direction: column; justify-content: flex-end;
      padding: 28px; cursor: default;
      transition: transform 0.3s, box-shadow 0.3s;
      border: 1px solid rgba(255,255,255,0.05);
    }
    .svc-card:hover { transform: translateY(-5px); box-shadow: 0 20px 50px rgba(15,30,61,0.2); }
    .svc-bg {
      position: absolute; inset: 0;
      background: linear-gradient(135deg, var(--navy2) 0%, #0a1628 100%);
    }
    .svc-accent-line {
      position: absolute; top: 0; left: 0; right: 0; height: 3px;
      background: linear-gradient(90deg, var(--blue), var(--blue2));
      transform: scaleX(0); transform-origin: left;
      transition: transform 0.4s;
    }
    .svc-card:hover .svc-accent-line { transform: scaleX(1); }
    .svc-num {
      position: absolute; top: 24px; right: 24px;
      font-size: 3.5rem; font-weight: 900;
      color: rgba(255,255,255,0.04); line-height: 1;
      font-variant-numeric: tabular-nums;
    }
    .svc-icon {
      width: 44px; height: 44px;
      background: rgba(37,99,235,0.2); border: 1px solid rgba(37,99,235,0.4);
      border-radius: 12px; display: flex; align-items: center; justify-content: center;
      margin-bottom: 16px; position: relative; z-index: 1;
    }
    .svc-card h3 { font-size: 1rem; font-weight: 700; color: white; margin-bottom: 8px; position: relative; z-index: 1; }
    .svc-card p { font-size: 0.83rem; color: rgba(255,255,255,0.55); line-height: 1.65; position: relative; z-index: 1; }

    /* ===== PROTOCOL ===== */
    #protocol {
      background: var(--navy);
      position: relative; overflow: hidden;
    }
    #protocol::before {
      content: ''; position: absolute; inset: 0;
      background-image: radial-gradient(circle at 20% 50%, rgba(37,99,235,0.12) 0%, transparent 50%),
                        radial-gradient(circle at 80% 20%, rgba(167,139,250,0.08) 0%, transparent 40%);
    }
    #protocol .section-title { color: white; }
    #protocol .section-label { color: #60a5fa; }
    #protocol .section-desc { color: rgba(255,255,255,0.55); }

    .protocol-timeline {
      display: flex; gap: 0; margin-top: 56px;
      position: relative;
    }
    .protocol-timeline::before {
      content: ''; position: absolute;
      top: 28px; left: 28px; right: 28px; height: 1px;
      background: linear-gradient(90deg, transparent, rgba(96,165,250,0.4), rgba(167,139,250,0.4), transparent);
    }
    .pt-item {
      flex: 1; padding: 0 20px; text-align: center; position: relative; z-index: 1;
    }
    .pt-dot {
      width: 56px; height: 56px; margin: 0 auto 24px;
      background: linear-gradient(135deg, var(--blue), #7c3aed);
      border-radius: 50%; display: flex; align-items: center; justify-content: center;
      font-size: 1.1rem; font-weight: 800; color: white;
      box-shadow: 0 0 0 8px rgba(37,99,235,0.12), 0 8px 24px rgba(37,99,235,0.3);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .pt-item:hover .pt-dot {
      transform: scale(1.1);
      box-shadow: 0 0 0 12px rgba(37,99,235,0.15), 0 12px 32px rgba(37,99,235,0.4);
    }
    .pt-step { font-size: 0.68rem; font-weight: 700; letter-spacing: 0.14em; text-transform: uppercase; color: #60a5fa; margin-bottom: 8px; }
    .pt-item h3 { font-size: 0.97rem; font-weight: 700; color: white; margin-bottom: 10px; }
    .pt-item p { font-size: 0.84rem; color: rgba(255,255,255,0.55); line-height: 1.7; }

    /* ===== SAFETY ===== */
    #safety { background: var(--gray-bg); }

    .safety-wrap {
      display: grid; grid-template-columns: 1fr 1fr;
      gap: 64px; align-items: center;
    }
    .safety-visual {
      position: relative;
    }
    .safety-img-main {
      width: 100%; border-radius: 20px;
      box-shadow: 0 24px 60px rgba(15,30,61,0.18);
      display: block;
    }
    .safety-badge-float {
      position: absolute; bottom: -20px; left: -20px;
      background: white; border-radius: 16px;
      padding: 16px 22px; box-shadow: 0 12px 40px rgba(15,30,61,0.15);
      display: flex; align-items: center; gap: 14px;
      animation: floatStat 5s ease-in-out infinite;
    }
    .safety-badge-icon {
      width: 44px; height: 44px;
      background: linear-gradient(135deg, var(--blue), #7c3aed);
      border-radius: 12px; display: flex; align-items: center; justify-content: center;
      flex-shrink: 0;
    }
    .safety-badge-text strong { display: block; font-size: 0.9rem; font-weight: 700; color: var(--navy); }
    .safety-badge-text span { font-size: 0.76rem; color: var(--muted); }

    .safety-text .section-title { margin-bottom: 16px; }
    .safety-quote {
      background: white; border-radius: 16px;
      padding: 24px 28px; margin-top: 28px;
      border: 1px solid var(--gray-light);
      position: relative; overflow: hidden;
      box-shadow: 0 4px 20px rgba(15,30,61,0.06);
    }
    .safety-quote::before {
      content: '"'; position: absolute; top: -10px; left: 16px;
      font-size: 6rem; font-weight: 900; line-height: 1;
      color: rgba(37,99,235,0.08); font-family: Georgia, serif;
    }
    .safety-quote p { font-size: 0.93rem; color: var(--text); line-height: 1.8; font-style: italic; position: relative; z-index: 1; }

    /* ===== STEPS ===== */
    #steps { background: white; }

    .steps-wrap {
      display: grid; grid-template-columns: repeat(3,1fr);
      gap: 24px; margin-top: 52px;
    }
    .step-card {
      background: var(--gray-bg); border-radius: 18px;
      padding: 36px 28px; position: relative; overflow: hidden;
      border: 1px solid var(--gray-light);
      transition: transform 0.3s, box-shadow 0.3s;
    }
    .step-card:hover { transform: translateY(-5px); box-shadow: 0 16px 44px rgba(15,30,61,0.1); }
    .step-num-bg {
      position: absolute; bottom: -10px; right: -10px;
      font-size: 7rem; font-weight: 900; line-height: 1;
      color: rgba(15,30,61,0.04); pointer-events: none;
    }
    .step-circle {
      width: 52px; height: 52px;
      background: var(--navy); color: white;
      font-size: 1.1rem; font-weight: 800; border-radius: 14px;
      display: flex; align-items: center; justify-content: center;
      margin-bottom: 20px;
      box-shadow: 0 6px 20px rgba(15,30,61,0.2);
    }
    .step-card h3 { font-size: 1rem; font-weight: 700; color: var(--navy); margin-bottom: 10px; }
    .step-card p { font-size: 0.86rem; color: var(--muted); line-height: 1.7; }

    /* ===== CONTACT ===== */
    #contact {
      background: var(--navy); position: relative; overflow: hidden;
    }
    #contact::before {
      content: ''; position: absolute; inset: 0;
      background: radial-gradient(ellipse at 50% 100%, rgba(37,99,235,0.15) 0%, transparent 60%);
    }
    #contact .section-title { color: white; }
    #contact .section-label { color: #60a5fa; }

    .contact-grid {
      display: grid; grid-template-columns: repeat(3,1fr);
      gap: 20px; margin-top: 48px; position: relative; z-index: 1;
    }
    .c-card {
      background: rgba(255,255,255,0.05);
      border: 1px solid rgba(255,255,255,0.1);
      border-radius: 18px; padding: 28px 24px;
      transition: background 0.25s, transform 0.25s;
    }
    .c-card:hover { background: rgba(255,255,255,0.09); transform: translateY(-4px); }
    .c-icon {
      width: 48px; height: 48px;
      background: rgba(37,99,235,0.2); border: 1px solid rgba(37,99,235,0.35);
      border-radius: 14px; display: flex; align-items: center; justify-content: center;
      margin-bottom: 16px;
    }
    .c-label { font-size: 0.68rem; font-weight: 700; letter-spacing: 0.12em; text-transform: uppercase; color: rgba(255,255,255,0.4); margin-bottom: 6px; }
    .c-card a, .c-card span { font-size: 0.97rem; font-weight: 600; color: white; text-decoration: none; transition: color 0.2s; }
    .c-card a:hover { color: #60a5fa; }
    .social-row { display: flex; gap: 10px; margin-top: 4px; }
    .s-btn {
      display: inline-flex; align-items: center; gap: 6px;
      background: rgba(255,255,255,0.08); border: 1px solid rgba(255,255,255,0.12);
      color: white; font-size: 0.83rem; font-weight: 600;
      padding: 8px 16px; border-radius: 8px; text-decoration: none;
      transition: background 0.2s;
    }
    .s-btn:hover { background: rgba(255,255,255,0.16); }

    footer {
      background: #070d1c; color: rgba(255,255,255,0.3);
      text-align: center; font-size: 0.78rem; padding: 18px;
    }

    /* ===== RESPONSIVE ===== */
    @media (max-width: 900px) {
      .hero-inner { grid-template-columns: 1fr; }
      .hero-img-wrap { display: none; }
      .principles-grid { grid-template-columns: 1fr; }
      .services-layout { grid-template-columns: 1fr; }
      .protocol-timeline { flex-direction: column; gap: 32px; }
      .protocol-timeline::before { display: none; }
      .safety-wrap { grid-template-columns: 1fr; }
      .safety-visual { display: none; }
      .steps-wrap { grid-template-columns: 1fr; }
      .contact-grid { grid-template-columns: 1fr; }
    }
    @media (max-width: 600px) {
      section { padding: 64px 4%; }
      nav { padding: 0 4%; }
    }
  </style>
</head>
<body>

<!-- NAVBAR -->
<nav>
  <div class="nav-brand">
    <div class="nav-dot"></div>
    HOMEDIC
  </div>
  <a href="tel:557292542" class="nav-phone">
    <svg width="14" height="14" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.81 19.79 19.79 0 01.01 1.18 2 2 0 012 0h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.09 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 14.92v2z"/></svg>
    557 29 25 42
  </a>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-grid"></div>
  <div class="orb orb1"></div>
  <div class="orb orb2"></div>
  <div class="orb orb3"></div>
  <div class="hero-inner">
    <div class="hero-text">
      <div class="hero-badge">
        <div class="hero-badge-dot"></div>
        ექთნები ბინაზე გამოძახებით
      </div>
      <h1 class="hero-title">
        კლინიკური უსაფრთხოება და<br/>
        <span class="hl">პერსონალიზებული ზრუნვა</span><br/>
        თქვენს გარემოში.
      </h1>
      <p class="hero-sub">
        ჩვენი საქმიანობა ეფუძნება სამედიცინო ეთიკას, პაციენტის ავტონომიის პრინციპსა და მკაცრ კლინიკურ პროტოკოლებს. სტაციონარული სტანდარტის ადაპტაცია ინდივიდუალურ სივრცეში — ეს ჩვენი პროფესიული პასუხისმგებლობაა.
      </p>
      <a href="#services" class="hero-btn">
        იხილეთ მომსახურება
        <svg class="hero-btn-arrow" width="16" height="16" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M5 12h14M12 5l7 7-7 7"/></svg>
      </a>
    </div>
    <div class="hero-img-wrap">
      <div class="hero-img-card">
        <img src="https://lobechat-cloud.d35842305b91be4b48e06ff9a9ad83f5.r2.cloudflarestorage.com/assets/492883/3ea2e303-de45-47d0-89cc-7f0b1b736345.gif?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=9fda88cd2c5fa3fd2c9f4f92fb1f5820%2F20260323%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260323T185449Z&X-Amz-Expires=7200&X-Amz-Signature=79ae736e443c93f2fef1a57422d010308fb011ba9a04d38b347a56af567e6d26&X-Amz-SignedHeaders=host&x-id=GetObject" alt="სამედიცინო გუნდი" />
        <div class="hero-img-overlay"></div>
      </div>
      <div class="hero-stat stat1">
        <div class="hero-stat-num">24/7</div>
        <div class="hero-stat-label">ხელმისაწვდომობა</div>
      </div>
      <div class="hero-stat stat2">
        <div class="hero-stat-num">100%</div>
        <div class="hero-stat-label">სტერილური პროტოკოლი</div>
      </div>
    </div>
  </div>
</section>

<!-- PRINCIPLES -->
<section id="principles">
  <div class="section-inner">
    <div class="section-label reveal">ჩვენი საფუძვლები</div>
    <h2 class="section-title reveal reveal-delay-1">ფუნდამენტური პრინციპები</h2>
    <p class="section-desc reveal reveal-delay-2">სამი სვეტი, რომელზეც დგას ჩვენი ყოველი ვიზიტი.</p>
    <div class="principles-grid">
      <div class="p-card reveal reveal-delay-1">
        <div class="p-card-icon">
          <svg width="24" height="24" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/></svg>
        </div>
        <h3>კლინიკური კომპეტენცია</h3>
        <p>ჩვენი გუნდი შედგება პრაქტიკოსი სპეციალისტებისგან, რომელთა გამოცდილება კრიტიკულ მედიცინასა და ინტენსიურ თერაპიაში მაღალკვალიფიციური დახმარების გარანტიაა.</p>
      </div>
      <div class="p-card reveal reveal-delay-2">
        <div class="p-card-icon">
          <svg width="24" height="24" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
        </div>
        <h3>სტერილობის აბსოლუტური პროტოკოლი</h3>
        <p>ასეპტიკისა და ანტისეპტიკის ნორმების მკაცრი დაცვა. ჩვენი მუშაობის პროცესი სრულად გამჭვირვალეა და ეფუძნება საერთაშორისო ჰიგიენურ სტანდარტებს.</p>
      </div>
      <div class="p-card reveal reveal-delay-3">
        <div class="p-card-icon">
          <svg width="24" height="24" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><polyline points="12 6 12 12 16 14"/></svg>
        </div>
        <h3>დროითი რეგლამენტი</h3>
        <p>ოპერატიული რეაგირება და პროცესების ზუსტი დაგეგმვა ჩვენი მომსახურების განუყოფელი ნაწილია. ჩვენ პატივს ვცემთ პაციენტის დროს და ვუზრუნველყოფთ ასისტენციას დათქმულ ვადებში.</p>
      </div>
    </div>
  </div>
</section>

<!-- SERVICES -->
<section id="services">
  <div class="section-inner">
    <div class="section-label reveal">პროცედურები</div>
    <h2 class="section-title reveal reveal-delay-1">მომსახურების სფერო</h2>
    <p class="section-desc reveal reveal-delay-2">ოთხი ძირითადი სამედიცინო მიმართულება, სრული კლინიკური სტანდარტით.</p>
    <div class="services-layout">
      <div class="svc-card reveal reveal-delay-1">
        <div class="svc-bg"></div>
        <div class="svc-accent-line"></div>
        <div class="svc-num">01</div>
        <div class="svc-icon">
          <svg width="20" height="20" fill="none" stroke="#60a5fa" stroke-width="2" viewBox="0 0 24 24"><path d="M12 2a10 10 0 100 20A10 10 0 0012 2z"/><path d="M12 8v4l3 3"/></svg>
        </div>
        <h3>ინექციური მანიპულაციები</h3>
        <p>ნემსის გაკეთების სრული ციკლი (კუნთშიდა, კანქვეშა, ინტრავენური) უსაფრთხოების წესების სრული დაცვით.</p>
      </div>
      <div class="svc-card reveal reveal-delay-2">
        <div class="svc-bg"></div>
        <div class="svc-accent-line"></div>
        <div class="svc-num">02</div>
        <div class="svc-icon">
          <svg width="20" height="20" fill="none" stroke="#60a5fa" stroke-width="2" viewBox="0 0 24 24"><path d="M7 16.5a4.5 4.5 0 009 0V6a3 3 0 00-6 0v10"/><path d="M10 6h4"/></svg>
        </div>
        <h3>ინტრავენური ინფუზიური თერაპია</h3>
        <p>ორგანიზმის სითხოვანი და მედიკამენტური ბალანსის აღდგენა ექიმის დანიშნულების შესაბამისად, მუდმივი მეთვალყურეობის ქვეშ.</p>
      </div>
      <div class="svc-card reveal reveal-delay-3">
        <div class="svc-bg"></div>
        <div class="svc-accent-line"></div>
        <div class="svc-num">03</div>
        <div class="svc-icon">
          <svg width="20" height="20" fill="none" stroke="#60a5fa" stroke-width="2" viewBox="0 0 24 24"><path d="M3 9l9-7 9 7v11a2 2 0 01-2 2H5a2 2 0 01-2-2z"/><polyline points="9 22 9 12 15 12 15 22"/></svg>
        </div>
        <h3>ჭრილობების მართვა</h3>
        <p>რთული ჭრილობების პირველადი და მეორადი დამუშავება, ნახვევების შეცვლა და აღდგენის ხელშემწყობი მეთოდების გამოყენება.</p>
      </div>
      <div class="svc-card reveal reveal-delay-4">
        <div class="svc-bg"></div>
        <div class="svc-accent-line"></div>
        <div class="svc-num">04</div>
        <div class="svc-icon">
          <svg width="20" height="20" fill="none" stroke="#60a5fa" stroke-width="2" viewBox="0 0 24 24"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>
        </div>
        <h3>ინვაზიური დახმარება</h3>
        <p>შარდის ბუშტის კათეტერის დაყენება, შეცვლა ან მოხსნა მაქსიმალური სიფრთხილითა და ჰიგიენური ნორმების დაცვით.</p>
      </div>
    </div>
  </div>
</section>

<!-- PROTOCOL -->
<section id="protocol">
  <div class="section-inner" style="position:relative;z-index:1;">
    <div class="section-label reveal">სამუშაო პროცესი</div>
    <h2 class="section-title reveal reveal-delay-1">კლინიკური პროტოკოლის დინამიკა</h2>
    <p class="section-desc reveal reveal-delay-2">ყოველი ვიზიტი სამ ეტაპად სტრუქტურირებული, გამჭვირვალე პროცესია.</p>
    <div class="protocol-timeline">
      <div class="pt-item reveal reveal-delay-1">
        <div class="pt-dot">I</div>
        <div class="pt-step">ეტაპი პირველი</div>
        <h3>ვალიდაცია და ანამნეზი</h3>
        <p>ნებისმიერი ინტერვენცია იწყება სამედიცინო დანიშნულების ვერიფიკაციითა და პაციენტის მიმდინარე სტატუსის შეფასებით. ჩვენ ვადასტურებთ კლინიკურ მიზანშეწონილობას.</p>
      </div>
      <div class="pt-item reveal reveal-delay-2">
        <div class="pt-dot">II</div>
        <div class="pt-step">ეტაპი მეორე</div>
        <h3>პერსონალიზებული მოდელირება</h3>
        <p>მანიპულაციის ტექნიკა და მასალების შერჩევა ხდება ინდივიდუალურად, პაციენტის ბიოლოგიური თავისებურებების გათვალისწინებით.</p>
      </div>
      <div class="pt-item reveal reveal-delay-3">
        <div class="pt-dot">III</div>
        <div class="pt-step">ეტაპი მესამე</div>
        <h3>პოსტ-პროცედურული მონიტორინგი</h3>
        <p>ვიზიტი არ სრულდება მანიპულაციის დასრულებით. ვუზრუნველყოფთ პაციენტის მდგომარეობის დინამიკურ დაკვირვებას გვერდითი რეაქციების გამოსარიცხად.</p>
      </div>
    </div>
  </div>
</section>

<!-- SAFETY -->
<section id="safety">
  <div class="section-inner">
    <div class="safety-wrap">
      <div class="safety-visual reveal">
        <img class="safety-img-main"
          src="https://lobechat-cloud.d35842305b91be4b48e06ff9a9ad83f5.r2.cloudflarestorage.com/assets/492883/b5dcd78e-4cc4-4b7d-9b76-f1e7e85fbbba.jpeg?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Content-Sha256=UNSIGNED-PAYLOAD&X-Amz-Credential=9fda88cd2c5fa3fd2c9f4f92fb1f5820%2F20260323%2Fus-east-1%2Fs3%2Faws4_request&X-Amz-Date=20260323T185449Z&X-Amz-Expires=7200&X-Amz-Signature=846b0dac5d989059a7d5c315bbe09c01ab8af5f5a1f7313e668663f74e6e9b56&X-Amz-SignedHeaders=host&x-id=GetObject"
          alt="სამედიცინო უსაფრთხოება"
        />
        <div class="safety-badge-float">
          <div class="safety-badge-icon">
            <svg width="20" height="20" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M9 12l2 2 4-4m5.618-4.016A11.955 11.955 0 0112 2.944a11.955 11.955 0 01-8.618 3.04A12.02 12.02 0 003 9c0 5.591 3.824 10.29 9 11.622 5.176-1.332 9-6.03 9-11.622 0-1.042-.133-2.052-.382-3.016z"/></svg>
          </div>
          <div class="safety-badge-text">
            <strong>სტერილური პაკეტი</strong>
            <span>გაიხსნება თქვენს თანდასწრებით</span>
          </div>
        </div>
      </div>
      <div class="safety-text">
        <div class="section-label reveal">სტერილობა</div>
        <h2 class="section-title reveal reveal-delay-1">უსაფრთხოების სტანდარტი</h2>
        <p class="section-desc reveal reveal-delay-2">ნდობა, რომელიც ეფუძნება ფაქტებს.</p>
        <div class="safety-quote reveal reveal-delay-3">
          <p>ყოველი ინვაზიური ინსტრუმენტის პირველადი გახსნა თქვენი თანდასწრებით სრულდება. ეს არის ჩვენი პროფესიული პასუხისმგებლობა და თქვენი სიმშვიდის გარანტია.</p>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- STEPS -->
<section id="steps">
  <div class="section-inner">
    <div class="section-label reveal">როგორ ვმუშაობთ</div>
    <h2 class="section-title reveal reveal-delay-1">მომსახურების სამი ნაბიჯი</h2>
    <div class="steps-wrap">
      <div class="step-card reveal reveal-delay-1">
        <div class="step-num-bg">1</div>
        <div class="step-circle">1</div>
        <h3>რეზერვირება</h3>
        <p>სატელეფონო კავშირის მეშვეობით ირჩევთ საჭირო პროცედურას და თქვენთვის სასურველ დროს.</p>
      </div>
      <div class="step-card reveal reveal-delay-2">
        <div class="step-num-bg">2</div>
        <div class="step-circle">2</div>
        <h3>ვერიფიკაცია</h3>
        <p>ჩვენი სპეციალისტი ახდენს სამედიცინო დანიშნულების გადამოწმებას და დეტალების დაზუსტებას.</p>
      </div>
      <div class="step-card reveal reveal-delay-3">
        <div class="step-num-bg">3</div>
        <div class="step-circle">3</div>
        <h3>ინტერვენცია</h3>
        <p>პერსონალიზებული სამედიცინო დახმარების გაწევა დათქმულ ვადებში, უსაფრთხოების სტანდარტების სრული დაცვით.</p>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <div class="section-inner">
    <div class="section-label reveal" style="position:relative;z-index:1;">კავშირი</div>
    <h2 class="section-title reveal reveal-delay-1" style="position:relative;z-index:1;">საკონტაქტო ინფორმაცია</h2>
    <div class="contact-grid">
      <div class="c-card reveal reveal-delay-1">
        <div class="c-icon">
          <svg width="20" height="20" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M22 16.92v3a2 2 0 01-2.18 2 19.79 19.79 0 01-8.63-3.07A19.5 19.5 0 013.07 9.81 19.79 19.79 0 01.01 1.18 2 2 0 012 0h3a2 2 0 012 1.72c.127.96.361 1.903.7 2.81a2 2 0 01-.45 2.11L6.09 7.91a16 16 0 006 6l1.27-1.27a2 2 0 012.11-.45c.907.339 1.85.573 2.81.7A2 2 0 0122 14.92v2z"/></svg>
        </div>
        <div class="c-label">ტელეფონი</div>
        <a href="tel:557292542">557 29 25 42</a>
      </div>
      <div class="c-card reveal reveal-delay-2">
        <div class="c-icon">
          <svg width="20" height="20" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M4 4h16c1.1 0 2 .9 2 2v12c0 1.1-.9 2-2 2H4c-1.1 0-2-.9-2-2V6c0-1.1.9-2 2-2z"/><polyline points="22,6 12,13 2,6"/></svg>
        </div>
        <div class="c-label">ელ-ფოსტა</div>
        <a href="mailto:getmedic@gmail.com">getmedic@gmail.com</a>
      </div>
      <div class="c-card reveal reveal-delay-3">
        <div class="c-icon">
          <svg width="20" height="20" fill="none" stroke="white" stroke-width="2" viewBox="0 0 24 24"><path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/></svg>
        </div>
        <div class="c-label">სოციალური ქსელები</div>
        <div class="social-row">
          <a href="#" class="s-btn">
            <svg width="13" height="13" fill="currentColor" viewBox="0 0 24 24"><path d="M18 2h-3a5 5 0 00-5 5v3H7v4h3v8h4v-8h3l1-4h-4V7a1 1 0 011-1h3z"/></svg>
            Facebook
          </a>
          <a href="#" class="s-btn">
            <svg width="13" height="13" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"/><path d="M16 11.37A4 4 0 1112.63 8 4 4 0 0116 11.37z"/><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"/></svg>
            Instagram
          </a>
        </div>
      </div>
    </div>
  </div>
</section>

<footer>© 2026 HOMEDIC. ყველა უფლება დაცულია.</footer>

<script>
  // Scroll reveal
  const reveals = document.querySelectorAll('.reveal');
  const io = new IntersectionObserver((entries) => {
    entries.forEach(e => { if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); } });
  }, { threshold: 0.12 });
  reveals.forEach(el => io.observe(el));

  // Hero btn smooth scroll
  document.querySelector('.hero-btn').addEventListener('click', e => {
    e.preventDefault();
    document.querySelector('#services').scrollIntoView({ behavior: 'smooth' });
  });

  // Navbar background on scroll
  const nav = document.querySelector('nav');
  window.addEventListener('scroll', () => {
    nav.style.background = window.scrollY > 40
      ? 'rgba(7,13,28,0.97)'
      : 'rgba(10,18,40,0.92)';
  });
</script>
</body>
</html>
