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
      background: rgba(201,168,76,0.18);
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
    
