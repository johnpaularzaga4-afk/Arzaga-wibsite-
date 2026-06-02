<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8"/>
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Arzaga</title>
  <link href="https://fonts.googleapis.com/css2?family=Cinzel+Decorative:wght@400;700;900&family=Cormorant+Garamond:ital,wght@0,300;0,400;1,300&display=swap" rel="stylesheet"/>
  <style>
    *, *::before, *::after { margin:0; padding:0; box-sizing:border-box; }
    :root {
      --gold: #c9a84c;
      --gold-light: #e8cb78;
      --gold-dark: #8b6914;
      --cream: #f5f0e8;
      --dark: #0d0b08;
      --dark2: #1a1710;
      --mid: #2e2a20;
      --sidebar-w: 260px;
    }
    html { scroll-behavior: smooth; }
    body {
      background: var(--dark);
      color: var(--cream);
      font-family: 'Cormorant Garamond', Georgia, serif;
      min-height: 100vh;
      display: flex;
      overflow-x: hidden;
    }
    body::before {
      content:''; position:fixed; inset:0;
      background-image:url("data:image/svg+xml,%3Csvg viewBox='0 0 256 256' xmlns='http://www.w3.org/2000/svg'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.9' numOctaves='4' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)' opacity='0.04'/%3E%3C/svg%3E");
      pointer-events:none; z-index:9999; opacity:0.45;
    }

    /* ══ SIDEBAR ══ */
    .sidebar {
      width: var(--sidebar-w);
      min-height: 100vh;
      background: var(--dark2);
      border-right: 1px solid rgba(201,168,76,0.18);
      display: flex;
      flex-direction: column;
      position: fixed;
      top:0; left:0; bottom:0;
      z-index: 200;
      transition: transform 0.35s cubic-bezier(0.4,0,0.2,1);
    }
    .sidebar.collapsed { transform: translateX(calc(-1 * var(--sidebar-w))); }

    .sidebar-brand {
      display: flex; align-items: center; gap: 0.75rem;
      padding: 1.4rem 1.4rem 1.1rem;
      border-bottom: 1px solid rgba(201,168,76,0.15);
      text-decoration: none;
    }
    .sidebar-brand .logo-svg {
      width: 40px; height: 40px; flex-shrink: 0;
      animation: logoGlow 3s ease-in-out infinite alternate;
    }
    @keyframes logoGlow {
      from { filter: drop-shadow(0 0 5px rgba(201,168,76,0.4)); }
      to   { filter: drop-shadow(0 0 14px rgba(232,203,120,0.85)); }
    }
    .sidebar-brand-name {
      font-family: 'Cinzel Decorative', serif;
      font-size: 1.1rem; font-weight: 700;
      color: var(--gold); letter-spacing: 0.1em;
    }

    /* Tabs */
    .sidebar-tabs {
      display: flex;
      border-bottom: 1px solid rgba(201,168,76,0.15);
    }
    .sidebar-tab {
      flex: 1;
      padding: 0.65rem 0.3rem;
      background: none; border: none;
      color: rgba(245,240,232,0.4);
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.72rem; letter-spacing: 0.14em; text-transform: uppercase;
      cursor: pointer;
      border-bottom: 2px solid transparent;
      transition: color 0.3s, border-color 0.3s, background 0.3s;
    }
    .sidebar-tab.active {
      color: var(--gold-light);
      border-bottom-color: var(--gold);
      background: rgba(201,168,76,0.05);
    }
    .sidebar-tab:hover:not(.active) { color: var(--cream); }

    /* Panels */
    .panel { display:none; flex-direction:column; flex:1; overflow-y:auto; }
    .panel.active { display:flex; }

    /* ── MENU PANEL ── */
    .menu-section-title {
      font-size: 0.66rem; letter-spacing: 0.3em; text-transform: uppercase;
      color: rgba(201,168,76,0.5);
      padding: 1rem 1.3rem 0.35rem;
    }
    .menu-item {
      display: flex; align-items: center; gap: 0.7rem;
      padding: 0.65rem 1.3rem;
      color: rgba(245,240,232,0.68);
      font-size: 0.92rem; letter-spacing: 0.05em;
      cursor: pointer;
      border-left: 2px solid transparent;
      transition: all 0.22s;
      text-decoration: none;
    }
    .menu-item:hover, .menu-item.active {
      color: var(--gold-light);
      border-left-color: var(--gold);
      background: rgba(201,168,76,0.07);
    }
    .menu-icon { font-size: 1rem; width: 20px; text-align: center; flex-shrink:0; }
    .menu-badge {
      margin-left: auto;
      background: rgba(201,168,76,0.2); color: var(--gold);
      font-size: 0.68rem; padding: 0.1rem 0.4rem; border-radius: 99px;
    }
    .menu-divider { height:1px; background:rgba(201,168,76,0.1); margin: 0.4rem 1.3rem; }

    /* ── FILES PANEL ── */
    .files-search {
      margin: 0.9rem;
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(201,168,76,0.2);
      color: var(--cream);
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.88rem;
      padding: 0.5rem 0.85rem;
      outline: none;
      width: calc(100% - 1.8rem);
      transition: border-color 0.3s;
    }
    .files-search:focus { border-color: rgba(201,168,76,0.5); }
    .files-search::placeholder { color: rgba(245,240,232,0.28); }
    .files-toolbar { display:flex; gap:0.4rem; padding: 0 0.9rem 0.7rem; }
    .files-btn {
      background: rgba(201,168,76,0.1);
      border: 1px solid rgba(201,168,76,0.25);
      color: var(--gold);
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.76rem; letter-spacing: 0.1em;
      padding: 0.3rem 0.7rem;
      cursor: pointer;
      transition: background 0.2s;
    }
    .files-btn:hover { background: rgba(201,168,76,0.2); }
    .file-group-title {
      font-size: 0.65rem; letter-spacing: 0.28em; text-transform: uppercase;
      color: rgba(201,168,76,0.48);
      padding: 0.5rem 0.9rem 0.2rem;
    }
    .file-item {
      display: flex; align-items: center; gap: 0.6rem;
      padding: 0.5rem 0.9rem;
      cursor: pointer;
      transition: background 0.2s;
    }
    .file-item:hover { background: rgba(201,168,76,0.07); }
    .file-icon { font-size: 0.95rem; flex-shrink:0; }
    .file-name { font-size: 0.85rem; color: rgba(245,240,232,0.72); overflow:hidden; text-overflow:ellipsis; white-space:nowrap; }
    .file-size { margin-left:auto; font-size:0.7rem; color: rgba(245,240,232,0.28); flex-shrink:0; }

    /* ── SETTINGS PANEL ── */
    .settings-group { padding: 0.9rem 1.1rem 0.2rem; }
    .settings-group-title {
      font-size: 0.65rem; letter-spacing: 0.28em; text-transform: uppercase;
      color: rgba(201,168,76,0.48); margin-bottom: 0.6rem;
    }
    .setting-row {
      display: flex; align-items: center; justify-content: space-between;
      padding: 0.55rem 0;
      border-bottom: 1px solid rgba(201,168,76,0.07);
    }
    .setting-label { font-size: 0.88rem; color: rgba(245,240,232,0.75); }
    .setting-sub { font-size: 0.72rem; color: rgba(245,240,232,0.28); margin-top:0.1rem; }
    .toggle { position:relative; width:34px; height:19px; flex-shrink:0; }
    .toggle input { opacity:0; width:0; height:0; }
    .toggle-slider {
      position:absolute; inset:0;
      background: rgba(255,255,255,0.08);
      border: 1px solid rgba(201,168,76,0.22);
      cursor: pointer; transition: background 0.3s;
    }
    .toggle-slider::before {
      content:''; position:absolute;
      width:13px; height:13px; left:2px; top:2px;
      background: rgba(245,240,232,0.35);
      transition: transform 0.3s, background 0.3s;
    }
    .toggle input:checked + .toggle-slider { background: rgba(201,168,76,0.32); }
    .toggle input:checked + .toggle-slider::before { transform:translateX(15px); background:var(--gold); }
    .setting-select {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(201,168,76,0.2);
      color: var(--gold);
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.82rem;
      padding: 0.28rem 0.55rem;
      outline: none; cursor: pointer;
    }
    .color-swatches { display:flex; gap:0.35rem; }
    .swatch {
      width:17px; height:17px; border-radius:50%; cursor:pointer;
      border: 2px solid transparent; transition: border-color 0.2s;
    }
    .swatch.active,.swatch:hover { border-color: var(--cream); }
    .settings-danger {
      margin: 0.8rem 1.1rem 0;
      background: rgba(180,50,50,0.1);
      border: 1px solid rgba(180,50,50,0.28);
      color: #df8080;
      font-family: 'Cormorant Garamond', serif;
      font-size: 0.83rem; letter-spacing: 0.08em;
      padding: 0.5rem 0.9rem;
      cursor: pointer;
      width: calc(100% - 2.2rem);
      text-align: left;
      transition: background 0.25s;
    }
    .settings-danger:hover { background: rgba(180,50,50,0.2); }

    /* Sidebar bottom */
    .sidebar-bottom {
      margin-top: auto;
      border-top: 1px solid rgba(201,168,76,0.12);
      padding: 0.9rem 1.1rem;
      display: flex; align-items: center; gap: 0.7rem;
    }
    .avatar {
      width: 32px; height: 32px;
      background: linear-gradient(135deg, var(--gold-dark), var(--gold));
      border-radius: 50%;
      display:flex; align-items:center; justify-content:center;
      font-family:'Cinzel Decorative',serif; font-size:0.8rem;
      color:var(--dark); font-weight:700; flex-shrink:0;
    }
    .avatar-info { flex:1; min-width:0; }
    .avatar-name { font-size:0.85rem; color:var(--cream); }
    .avatar-role { font-size:0.7rem; color:rgba(245,240,232,0.32); }
    .logout-btn {
      background:none; border:none;
      color:rgba(245,240,232,0.28);
      font-size:1rem; cursor:pointer;
      transition: color 0.2s;
    }
    .logout-btn:hover { color:var(--gold); }

    /* ══ MAIN ══ */
    .main {
      margin-left: var(--sidebar-w);
      flex:1;
      transition: margin-left 0.35s cubic-bezier(0.4,0,0.2,1);
      min-height: 100vh;
      display: flex; flex-direction: column;
    }
    .main.expanded { margin-left:0; }

    /* Topbar */
    .topbar {
      position:sticky; top:0; z-index:100;
      display:flex; align-items:center; gap:1rem;
      padding:0.9rem 2.2rem;
      background: rgba(13,11,8,0.93);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(201,168,76,0.12);
    }
    .toggle-sidebar-btn {
      background:none; border:none;
      color:var(--gold); font-size:1.25rem;
      cursor:pointer; line-height:1;
      padding:0.15rem 0.35rem;
      transition: opacity 0.2s;
    }
    .toggle-sidebar-btn:hover { opacity:0.65; }
    .topbar-title {
      font-family:'Cinzel Decorative',serif;
      font-size:0.88rem; color:var(--gold); letter-spacing:0.14em;
    }
    .topbar-right { margin-left:auto; display:flex; align-items:center; gap:0.9rem; }
    .topbar-search {
      background: rgba(255,255,255,0.04);
      border: 1px solid rgba(201,168,76,0.18);
      color:var(--cream);
      font-family:'Cormorant Garamond',serif; font-size:0.88rem;
      padding:0.42rem 0.9rem; outline:none;
      width:190px;
      transition: border-color 0.3s, width 0.3s;
    }
    .topbar-search:focus { border-color:rgba(201,168,76,0.5); width:250px; }
    .topbar-search::placeholder { color:rgba(245,240,232,0.22); }
    .topbar-icon {
      background:none; border:none;
      color:rgba(245,240,232,0.45); font-size:1.05rem;
      cursor:pointer; position:relative;
      transition: color 0.2s;
    }
    .topbar-icon:hover { color:var(--gold); }
    .topbar-icon.notif::after {
      content:''; position:absolute; top:-2px; right:-2px;
      width:7px; height:7px; background:var(--gold); border-radius:50%;
    }

    /* ── HERO ── */
    .hero {
      position:relative; min-height:90vh;
      display:flex; flex-direction:column;
      align-items:center; justify-content:center;
      text-align:center;
      padding:5rem 2rem 4rem;
      overflow:hidden;
    }
    .hero::after {
      content:''; position:absolute; inset:0;
      background:
        radial-gradient(ellipse 70% 60% at 50% 50%, rgba(201,168,76,0.07) 0%, transparent 70%),
        radial-gradient(ellipse 40% 40% at 20% 80%, rgba(139,105,20,0.08) 0%, transparent 60%);
      pointer-events:none;
    }
    .hero-lines { position:absolute; inset:0; pointer-events:none; overflow:hidden; }
    .hero-lines span {
      position:absolute; display:block; width:1px; height:100%;
      background:linear-gradient(to bottom, transparent, rgba(201,168,76,0.1), transparent);
      animation:lineFade 6s ease-in-out infinite;
    }
    .hero-lines span:nth-child(1){left:15%;animation-delay:0s}
    .hero-lines span:nth-child(2){left:35%;animation-delay:1s}
    .hero-lines span:nth-child(3){left:65%;animation-delay:2s}
    .hero-lines span:nth-child(4){left:85%;animation-delay:0.5s}
    @keyframes lineFade{0%,100%{opacity:0}50%{opacity:1}}

    .hero-logo { position:relative; z-index:2; margin-bottom:2rem; animation:heroEntry 1.2s cubic-bezier(0.16,1,0.3,1) both; }
    .hero-logo-svg { width:130px; height:130px; animation:heroPulse 4s ease-in-out infinite; }
    @keyframes heroPulse {
      0%,100%{filter:drop-shadow(0 0 20px rgba(201,168,76,0.5))}
      50%{filter:drop-shadow(0 0 50px rgba(232,203,120,0.9))}
    }
    @keyframes heroEntry {
      from{opacity:0;transform:translateY(40px) scale(0.85)}
      to{opacity:1;transform:translateY(0) scale(1)}
    }
    .hero-title {
      position:relative; z-index:2;
      font-family:'Cinzel Decorative',serif;
      font-size:clamp(2.5rem,8vw,6rem); font-weight:900; letter-spacing:0.08em;
      background:linear-gradient(135deg,var(--gold-dark) 0%,var(--gold-light) 45%,var(--gold) 65%,var(--gold-dark) 100%);
      -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
      animation:heroEntry 1.2s cubic-bezier(0.16,1,0.3,1) 0.2s both;
    }
    .hero-divider {
      position:relative; z-index:2;
      display:flex; align-items:center; gap:1.2rem;
      margin:1.4rem auto; width:min(340px,80vw);
      animation:heroEntry 1.2s cubic-bezier(0.16,1,0.3,1) 0.35s both;
    }
    .hero-divider::before,.hero-divider::after {
      content:''; flex:1; height:1px;
      background:linear-gradient(to right,transparent,var(--gold),transparent);
    }
    .hero-divider span{font-size:1.1rem;color:var(--gold)}
    .hero-tagline {
      position:relative; z-index:2;
      font-size:clamp(1rem,2.5vw,1.35rem); font-weight:300; font-style:italic;
      color:rgba(245,240,232,0.75); letter-spacing:0.08em; max-width:500px;
      animation:heroEntry 1.2s cubic-bezier(0.16,1,0.3,1) 0.5s both;
    }
    .hero-cta {
      position:relative; z-index:2; margin-top:2.5rem;
      display:flex; gap:1rem; flex-wrap:wrap; justify-content:center;
      animation:heroEntry 1.2s cubic-bezier(0.16,1,0.3,1) 0.65s both;
    }
    .btn-primary {
      font-family:'Cinzel Decorative',serif;
      font-size:0.75rem; letter-spacing:0.22em; text-transform:uppercase;
      color:var(--dark);
      background:linear-gradient(135deg,var(--gold),var(--gold-light));
      border:none; padding:0.9rem 2.4rem; cursor:pointer;
      transition:transform 0.3s, box-shadow 0.3s;
      clip-path:polygon(8px 0%,100% 0%,calc(100% - 8px) 100%,0% 100%);
    }
    .btn-primary:hover{transform:translateY(-2px);box-shadow:0 10px 35px rgba(201,168,76,0.4)}
    .btn-secondary {
      font-family:'Cormorant Garamond',serif;
      font-size:0.95rem; letter-spacing:0.18em; text-transform:uppercase;
      color:var(--gold); background:transparent;
      border:1px solid rgba(201,168,76,0.4);
      padding:0.9rem 2rem; cursor:pointer;
      transition:border-color 0.3s, background 0.3s, transform 0.3s;
    }
    .btn-secondary:hover{border-color:var(--gold);background:rgba(201,168,76,0.07);transform:translateY(-2px)}

    /* Features */
    .section { padding:5rem 3rem; max-width:1000px; margin:0 auto; width:100%; }
    .section-label { font-size:0.74rem; letter-spacing:0.4em; text-transform:uppercase; color:var(--gold); margin-bottom:0.7rem; }
    .section-title {
      font-family:'Cinzel Decorative',serif;
      font-size:clamp(1.4rem,4vw,2.4rem); font-weight:700; color:var(--cream); margin-bottom:3rem;
    }
    .section-title span {
      background:linear-gradient(135deg,var(--gold),var(--gold-light));
      -webkit-background-clip:text; -webkit-text-fill-color:transparent; background-clip:text;
    }
    .cards { display:grid; grid-template-columns:repeat(auto-fit,minmax(240px,1fr)); gap:1.2rem; }
    .card {
      background:linear-gradient(145deg,var(--dark2),var(--mid));
      border:1px solid rgba(201,168,76,0.18);
      padding:2rem; position:relative; overflow:hidden;
      transition:border-color 0.3s, transform 0.3s;
    }
    .card::before {
      content:''; position:absolute; top:0;left:0;right:0; height:2px;
      background:linear-gradient(to right,transparent,var(--gold),transparent);
      transform:scaleX(0); transition:transform 0.4s;
    }
    .card:hover{border-color:rgba(201,168,76,0.45);transform:translateY(-4px)}
    .card:hover::before{transform:scaleX(1)}
    .card-icon{font-size:1.8rem;margin-bottom:1rem}
    .card-title{font-family:'Cinzel Decorative',serif;font-size:0.9rem;font-weight:700;color:var(--gold-light);margin-bottom:0.7rem;letter-spacing:0.06em}
    .card-text{font-size:0.95rem;font-weight:300;color:rgba(245,240,232,0.7);line-height:1.7}

    .ornament {
      display:flex; align-items:center; gap:1.2rem;
      padding:1.5rem 3rem; opacity:0.4;
    }
    .ornament::before,.ornament::after {
      content:''; flex:1; height:1px;
      background:linear-gradient(to right,transparent,var(--gold),transparent);
    }
    .ornament-diamond{width:7px;height:7px;background:var(--gold);transform:rotate(45deg)}

    footer {
      border-top:1px solid rgba(201,168,76,0.15);
      padding:2rem 3rem;
      display:flex; align-items:center; justify-content:space-between; flex-wrap:wrap; gap:1rem;
      margin-top:auto;
    }
    .footer-brand{display:flex;align-items:center;gap:0.5rem;font-family:'Cinzel Decorative',serif;font-size:0.92rem;color:var(--gold);letter-spacing:0.1em}
    .footer-copy{font-size:0.8rem;color:rgba(245,240,232,0.28)}

    /* Overlay for mobile */
    .overlay { display:none; position:fixed; inset:0; background:rgba(0,0,0,0.5); z-index:150; }
    .overlay.visible { display:block; }

    @media(max-width:768px){
      .sidebar{transform:translateX(calc(-1 * var(--sidebar-w)))}
      .sidebar.open{transform:translateX(0)}
      .main{margin-left:0!important}
      .topbar{padding:0.9rem 1.1rem}
      .topbar-search{width:130px}
      .topbar-search:focus{width:170px}
      .section{padding:3rem 1.5rem}
      footer{padding:2rem 1.5rem;flex-direction:column;text-align:center}
      .ornament{padding:1.5rem 1.5rem}
    }
  </style>
</head>
<body>

<div class="overlay" id="overlay" onclick="closeSidebar()"></div>

<!-- ════ SIDEBAR ════ -->
<aside class="sidebar" id="sidebar">

  <a class="sidebar-brand" href="#">
    <svg class="logo-svg" viewBox="0 0 100 100" fill="none">
      <polygon points="50,4 96,28 96,72 50,96 4,72 4,28" stroke="#c9a84c" stroke-width="2" fill="none" opacity="0.6"/>
      <polygon points="50,12 88,32 88,68 50,88 12,68 12,32" stroke="#e8cb78" stroke-width="1" fill="none" opacity="0.3"/>
      <text x="50" y="66" font-family="serif" font-size="42" font-weight="900" fill="url(#sbG)" text-anchor="middle">A</text>
      <rect x="48" y="2"  width="4" height="4" fill="#c9a84c" transform="rotate(45 50 4)"/>
      <rect x="48" y="94" width="4" height="4" fill="#c9a84c" transform="rotate(45 50 96)"/>
      <rect x="2"  y="26" width="4" height="4" fill="#c9a84c" transform="rotate(45 4 28)"/>
      <rect x="94" y="26" width="4" height="4" fill="#c9a84c" transform="rotate(45 96 28)"/>
      <rect x="2"  y="70" width="4" height="4" fill="#c9a84c" transform="rotate(45 4 72)"/>
      <rect x="94" y="70" width="4" height="4" fill="#c9a84c" transform="rotate(45 96 72)"/>
      <defs>
        <linearGradient id="sbG" x1="20" y1="30" x2="80" y2="90" gradientUnits="userSpaceOnUse">
          <stop offset="0%"   stop-color="#8b6914"/>
          <stop offset="40%"  stop-color="#e8cb78"/>
          <stop offset="70%"  stop-color="#c9a84c"/>
          <stop offset="100%" stop-color="#8b6914"/>
        </linearGradient>
      </defs>
    </svg>
    <span class="sidebar-brand-name">Arzaga</span>
  </a>

  <div class="sidebar-tabs">
    <button class="sidebar-tab active" onclick="switchTab('menu',this)">☰ Menu</button>
    <button class="sidebar-tab" onclick="switchTab('files',this)">📁 Files</button>
    <button class="sidebar-tab" onclick="switchTab('settings',this)">⚙ Settings</button>
  </div>

  <!-- MENU -->
  <div class="panel active" id="panel-menu">
    <span class="menu-section-title">Navigation</span>
    <a class="menu-item active" href="#"><span class="menu-icon">⌂</span> Home</a>
    <a class="menu-item" href="#"><span class="menu-icon">◈</span> About</a>
    <a class="menu-item" href="#"><span class="menu-icon">✦</span> Services <span class="menu-badge">3</span></a>
    <a class="menu-item" href="#"><span class="menu-icon">✉</span> Contact</a>
    <div class="menu-divider"></div>
    <span class="menu-section-title">Workspace</span>
    <a class="menu-item" href="#"><span class="menu-icon">📊</span> Dashboard</a>
    <a class="menu-item" href="#"><span class="menu-icon">📁</span> My Files <span class="menu-badge">12</span></a>
    <a class="menu-item" href="#"><span class="menu-icon">📌</span> Pinned</a>
    <a class="menu-item" href="#"><span class="menu-icon">🕑</span> Recent</a>
    <div class="menu-divider"></div>
    <span class="menu-section-title">Account</span>
    <a class="menu-item" href="#"><span class="menu-icon">👤</span> Profile</a>
    <a class="menu-item" href="#"><span class="menu-icon">⚙</span> Settings</a>
    <a class="menu-item" href="#"><span class="menu-icon">❓</span> Help</a>
  </div>

  <!-- FILES -->
  <div class="panel" id="panel-files">
    <input class="files-search" type="text" placeholder="Search files…"/>
    <div class="files-toolbar">
      <button class="files-btn">+ Upload</button>
      <button class="files-btn">New Folder</button>
    </div>
    <span class="file-group-title">📌 Pinned</span>
    <div class="file-item"><span class="file-icon">📄</span><span class="file-name">Brand Guidelines.pdf</span><span class="file-size">2.4 MB</span></div>
    <div class="file-item"><span class="file-icon">📊</span><span class="file-name">Q2 Report.xlsx</span><span class="file-size">890 KB</span></div>
    <span class="file-group-title">📁 Documents</span>
    <div class="file-item"><span class="file-icon">📝</span><span class="file-name">Project Proposal.docx</span><span class="file-size">340 KB</span></div>
    <div class="file-item"><span class="file-icon">📝</span><span class="file-name">Meeting Notes.docx</span><span class="file-size">120 KB</span></div>
    <div class="file-item"><span class="file-icon">📄</span><span class="file-name">Contract v3.pdf</span><span class="file-size">1.1 MB</span></div>
    <span class="file-group-title">🖼 Images</span>
    <div class="file-item"><span class="file-icon">🖼</span><span class="file-name">Logo Assets.zip</span><span class="file-size">5.6 MB</span></div>
    <div class="file-item"><span class="file-icon">🖼</span><span class="file-name">Hero Banner.png</span><span class="file-size">3.2 MB</span></div>
    <span class="file-group-title">🎬 Media</span>
    <div class="file-item"><span class="file-icon">🎬</span><span class="file-name">Intro Video.mp4</span><span class="file-size">48 MB</span></div>
  </div>

  <!-- SETTINGS -->
  <div class="panel" id="panel-settings">
    <div class="settings-group">
      <div class="settings-group-title">Appearance</div>
      <div class="setting-row">
        <div><div class="setting-label">Dark Mode</div><div class="setting-sub">Use dark theme</div></div>
        <label class="toggle"><input type="checkbox" checked/><span class="toggle-slider"></span></label>
      </div>
      <div class="setting-row">
        <div class="setting-label">Accent Color</div>
        <div class="color-swatches">
          <div class="swatch active" style="background:#c9a84c" title="Gold"></div>
          <div class="swatch" style="background:#5b9bd5" title="Blue"></div>
          <div class="swatch" style="background:#7a5bbf" title="Purple"></div>
          <div class="swatch" style="background:#4caf7d" title="Green"></div>
        </div>
      </div>
      <div class="setting-row">
        <div class="setting-label">Font Size</div>
        <select class="setting-select"><option>Small</option><option selected>Medium</option><option>Large</option></select>
      </div>
    </div>
    <div class="settings-group">
      <div class="settings-group-title">Notifications</div>
      <div class="setting-row">
        <div><div class="setting-label">Email Alerts</div><div class="setting-sub">Receive email updates</div></div>
        <label class="toggle"><input type="checkbox" checked/><span class="toggle-slider"></span></label>
      </div>
      <div class="setting-row">
        <div><div class="setting-label">Push Notifications</div><div class="setting-sub">Browser alerts</div></div>
        <label class="toggle"><input type="checkbox"/><span class="toggle-slider"></span></label>
      </div>
      <div class="setting-row">
        <div><div class="setting-label">Sound</div><div class="setting-sub">Notification sounds</div></div>
        <label class="toggle"><input type="checkbox" checked/><span class="toggle-slider"></span></label>
      </div>
    </div>
    <div class="settings-group">
      <div class="settings-group-title">Privacy & Region</div>
      <div class="setting-row">
        <div><div class="setting-label">Analytics</div><div class="setting-sub">Share usage data</div></div>
        <label class="toggle"><input type="checkbox"/><span class="toggle-slider"></span></label>
      </div>
      <div class="setting-row">
        <div class="setting-label">Language</div>
        <select class="setting-select"><option>English</option><option>Filipino</option><option>Español</option></select>
      </div>
    </div>
    <button class="settings-danger" style="margin-top:1rem">⚠ Clear All Data</button>
    <button class="settings-danger" style="margin-top:0.35rem;margin-bottom:1rem">🚪 Sign Out</button>
  </div>

  <div class="sidebar-bottom">
    <div class="avatar">A</div>
    <div class="avatar-info">
      <div class="avatar-name">Arzaga User</div>
      <div class="avatar-role">Administrator</div>
    </div>
    <button class="logout-btn" title="Sign out">↩</button>
  </div>

</aside>

<!-- ════ MAIN ════ -->
<div class="main" id="main">

  <header class="topbar">
    <button class="toggle-sidebar-btn" onclick="toggleSidebar()">☰</button>
    <span class="topbar-title">Arzaga</span>
    <div class="topbar-right">
      <input class="topbar-search" type="text" placeholder="Search…"/>
      <button class="topbar-icon notif" title="Notifications">🔔</button>
      <button class="topbar-icon" title="Profile">👤</button>
    </div>
  </header>

  <!-- HERO -->
  <section class="hero">
    <div class="hero-lines"><span></span><span></span><span></span><span></span></div>

    <div class="hero-logo">
      <svg class="hero-logo-svg" viewBox="0 0 200 200" fill="none">
        <circle cx="100" cy="100" r="90" stroke="#c9a84c" stroke-width="1.5" opacity="0.35" stroke-dasharray="6 4"/>
        <polygon points="100,10 182,55 182,145 100,190 18,145 18,55" stroke="#c9a84c" stroke-width="2" fill="rgba(201,168,76,0.04)"/>
        <polygon points="100,22 170,62 170,138 100,178 30,138 30,62" stroke="#e8cb78" stroke-width="1" fill="none" opacity="0.25"/>
        <line x1="100" y1="10"  x2="100" y2="30"  stroke="#c9a84c" stroke-width="2"/>
        <line x1="100" y1="170" x2="100" y2="190" stroke="#c9a84c" stroke-width="2"/>
        <line x1="18"  y1="55"  x2="35"  y2="65"  stroke="#c9a84c" stroke-width="2"/>
        <line x1="165" y1="135" x2="182" y2="145" stroke="#c9a84c" stroke-width="2"/>
        <line x1="18"  y1="145" x2="35"  y2="135" stroke="#c9a84c" stroke-width="2"/>
        <line x1="165" y1="65"  x2="182" y2="55"  stroke="#c9a84c" stroke-width="2"/>
        <rect x="97"  y="7"   width="6" height="6" fill="#e8cb78" transform="rotate(45 100 10)"/>
        <rect x="97"  y="187" width="6" height="6" fill="#e8cb78" transform="rotate(45 100 190)"/>
        <rect x="15"  y="52"  width="6" height="6" fill="#e8cb78" transform="rotate(45 18 55)"/>
        <rect x="179" y="52"  width="6" height="6" fill="#e8cb78" transform="rotate(45 182 55)"/>
        <rect x="15"  y="142" width="6" height="6" fill="#e8cb78" transform="rotate(45 18 145)"/>
        <rect x="179" y="142" width="6" height="6" fill="#e8cb78" transform="rotate(45 182 145)"/>
        <text x="100" y="138" font-family="Georgia,serif" font-size="100" font-weight="700"
              fill="url(#hG)" text-anchor="middle" letter-spacing="-2">A</text>
        <line x1="60" y1="148" x2="140" y2="148" stroke="#c9a84c" stroke-width="1.5" opacity="0.6"/>
        <rect x="98" y="145" width="4" height="4" fill="#c9a84c" transform="rotate(45 100 147)"/>
        <defs>
          <linearGradient id="hG" x1="60" y1="50" x2="140" y2="150" gradientUnits="userSpaceOnUse">
            <stop offset="0%"   stop-color="#8b6914"/>
            <stop offset="35%"  stop-color="#e8cb78"/>
            <stop offset="65%"  stop-color="#c9a84c"/>
            <stop offset="100%" stop-color="#8b6914"/>
          </linearGradient>
        </defs>
      </svg>
    </div>

    <h1 class="hero-title">Arzaga</h1>
    <div class="hero-divider"><span>✦</span></div>
    <p class="hero-tagline">Where elegance meets purpose — crafted for those who demand excellence.</p>
    <div class="hero-cta">
      <button class="btn-primary">Explore Now</button>
      <button class="btn-secondary">Learn More</button>
    </div>
  </section>

  <div class="ornament"><div class="ornament-diamond"></div><div class="ornament-diamond"></div><div class="ornament-diamond"></div></div>

  <div class="section">
    <p class="section-label">What We Offer</p>
    <h2 class="section-title">Built for <span>Excellence</span></h2>
    <div class="cards">
      <div class="card">
        <div class="card-icon">✦</div>
        <div class="card-title">Premium Quality</div>
        <p class="card-text">Every detail is crafted with precision and care, ensuring an experience that stands apart.</p>
      </div>
      <div class="card">
        <div class="card-icon">◈</div>
        <div class="card-title">Timeless Design</div>
        <p class="card-text">Aesthetic choices rooted in tradition yet forward-looking, creating experiences that endure.</p>
      </div>
      <div class="card">
        <div class="card-icon">⬡</div>
        <div class="card-title">Trusted Excellence</div>
        <p class="card-text">A reputation built on consistency, integrity, and commitment to those we serve.</p>
      </div>
    </div>
  </div>

  <div class="ornament"><div class="ornament-diamond"></div></div>

  <footer>
    <div class="footer-brand">
      <svg width="26" height="26" viewBox="0 0 100 100" fill="none">
        <polygon points="50,4 96,28 96,72 50,96 4,72 4,28" stroke="#c9a84c" stroke-width="2.5" fill="none"/>
        <text x="50" y="67" font-family="serif" font-size="44" font-weight="900" fill="#c9a84c" text-anchor="middle">A</text>
      </svg>
      Arzaga
    </div>
    <span class="footer-copy">© 2026 Arzaga. All rights reserved.</span>
  </footer>

</div>

<script>
  let open = true;

  function toggleSidebar() {
    const sb   = document.getElementById('sidebar');
    const main = document.getElementById('main');
    const ov   = document.getElementById('overlay');
    if (window.innerWidth <= 768) {
      sb.classList.toggle('open');
      ov.classList.toggle('visible');
    } else {
      open = !open;
      sb.classList.toggle('collapsed', !open);
      main.classList.toggle('expanded', !open);
    }
  }

  function closeSidebar() {
    document.getElementById('sidebar').classList.remove('open');
    document.getElementById('overlay').classList.remove('visible');
  }

  function switchTab(id, btn) {
    document.querySelectorAll('.sidebar-tab').forEach(t => t.classList.remove('active'));
    document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
    btn.classList.add('active');
    document.getElementById('panel-' + id).classList.add('active');
  }

  document.querySelectorAll('.menu-item').forEach(item => {
    item.addEventListener('click', function() {
      document.querySelectorAll('.menu-item').forEach(i => i.classList.remove('active'));
      this.classList.add('active');
    });
  });

  document.querySelectorAll('.swatch').forEach(sw => {
    sw.addEventListener('click', function() {
      document.querySelectorAll('.swatch').forEach(s => s.classList.remove('active'));
      this.classList.add('active');
    });
  });
</script>
</body>
</html>
