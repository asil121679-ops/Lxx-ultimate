<!DOCTYPE html>
<html lang="tr" translate="no">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <meta name="google" content="notranslate" />
  <title>LCX Ultimate OS</title>
  <style>
    :root {
      --bg-void: #07080b;
      --bg-panel: #0e1015;
      --bg-surface: #151820;
      --bg-card: #1c202b;
      --bg-hover: #242937;
      --border: rgba(255, 255, 255, 0.08);
      --border-strong: rgba(255, 255, 255, 0.16);
      --text-primary: #f5f7fb;
      --text-secondary: #9ba4b8;
      --text-muted: #646d82;
      --accent: #6ea8fe;
      --accent-2: #a78bfa;
      --accent-soft: rgba(110, 168, 254, 0.14);
      --accent-glow: rgba(110, 168, 254, 0.25);
      --success: #34d399;
      --warning: #fbbf24;
      --danger: #f87171;
      --msg-font-size: 14.5px;
      --radius-xl: 22px;
      --radius-lg: 16px;
      --radius-md: 12px;
      --radius-sm: 8px;
    }

    body[data-theme="emerald"] {
      --accent: #34d399;
      --accent-2: #2dd4bf;
      --accent-soft: rgba(52, 211, 153, 0.14);
      --accent-glow: rgba(52, 211, 153, 0.24);
    }

    body[data-theme="crimson"] {
      --accent: #fb7185;
      --accent-2: #f97316;
      --accent-soft: rgba(251, 113, 133, 0.14);
      --accent-glow: rgba(251, 113, 133, 0.24);
    }

    body[data-theme="amber"] {
      --accent: #fbbf24;
      --accent-2: #f59e0b;
      --accent-soft: rgba(251, 191, 36, 0.14);
      --accent-glow: rgba(251, 191, 36, 0.24);
    }

    body[data-theme="nebula"] {
      --accent: #c084fc;
      --accent-2: #f472b6;
      --accent-soft: rgba(192, 132, 252, 0.15);
      --accent-glow: rgba(192, 132, 252, 0.26);
    }

    body[data-density="compact"] .msg-card {
      padding: 10px 14px !important;
      line-height: 1.48 !important;
    }

    body[data-density="compact"] .messages-stack {
      gap: 11px !important;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      font-family: "Inter", -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif;
    }

    body {
      background:
        radial-gradient(circle at 12% 0%, var(--accent-soft), transparent 40%),
        radial-gradient(circle at 88% 10%, rgba(167, 139, 250, 0.08), transparent 38%),
        var(--bg-void);
      color: var(--text-primary);
      display: flex;
      height: 100dvh;
      overflow: hidden;
    }

    ::-webkit-scrollbar {
      width: 6px;
      height: 6px;
    }
    ::-webkit-scrollbar-track {
      background: transparent;
    }
    ::-webkit-scrollbar-thumb {
      background: rgba(255, 255, 255, 0.13);
      border-radius: 999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: rgba(255, 255, 255, 0.24);
    }

    /* SOL PANEL */
    .left-drawer {
      width: 292px;
      background: var(--bg-panel);
      border-right: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      padding: 13px;
      gap: 10px;
      transition: width 0.25s cubic-bezier(0.4, 0, 0.2, 1), padding 0.25s ease, opacity 0.2s ease;
      z-index: 40;
      flex-shrink: 0;
    }

    .left-drawer.collapsed {
      width: 0;
      padding: 0;
      opacity: 0;
      overflow: hidden;
      border-right: none;
    }

    .drawer-top {
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .btn-new-session {
      flex: 1;
      display: flex;
      align-items: center;
      justify-content: center;
      gap: 7px;
      background: linear-gradient(135deg, var(--accent-soft), rgba(255, 255, 255, 0.04));
      border: 1px solid var(--border-strong);
      color: var(--text-primary);
      padding: 10px 12px;
      border-radius: var(--radius-md);
      font-size: 13px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.16s ease;
      white-space: nowrap;
    }

    .btn-new-session:hover {
      border-color: var(--accent);
      box-shadow: 0 0 18px var(--accent-glow);
    }

    .icon-sq-btn {
      width: 35px;
      height: 35px;
      border-radius: 10px;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      color: var(--text-primary);
      display: inline-flex;
      align-items: center;
      justify-content: center;
      cursor: pointer;
      font-size: 14px;
      flex-shrink: 0;
      transition: all 0.15s ease;
    }

    .icon-sq-btn:hover,
    .icon-sq-btn.active {
      border-color: var(--accent);
      background: var(--bg-card);
    }

    .search-box-input {
      width: 100%;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 8px 10px;
      color: var(--text-primary);
      font-size: 12.5px;
      outline: none;
    }

    .search-box-input:focus {
      border-color: var(--accent);
    }

    .filter-tabs {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
    }

    .filter-tab {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      color: var(--text-secondary);
      padding: 6px 8px;
      border-radius: 8px;
      font-size: 11.5px;
      font-weight: 600;
      cursor: pointer;
    }

    .filter-tab.active {
      background: var(--accent-soft);
      border-color: var(--accent);
      color: var(--accent);
    }

    .list-meta-bar {
      display: flex;
      align-items: center;
      justify-content: space-between;
      font-size: 10.5px;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      color: var(--text-muted);
      padding: 2px 4px;
    }

    .sessions-scroll {
      flex: 1;
      overflow-y: auto;
      display: flex;
      flex-direction: column;
      gap: 4px;
    }

    .session-row {
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 6px;
      padding: 9px 10px;
      border-radius: var(--radius-sm);
      cursor: pointer;
      border: 1px solid transparent;
      color: var(--text-secondary);
      font-size: 13px;
      transition: all 0.14s ease;
    }

    .session-row:hover {
      background: var(--bg-surface);
      color: var(--text-primary);
    }

    .session-row.active {
      background: var(--bg-card);
      border-color: var(--border-strong);
      color: var(--text-primary);
    }

    .session-info {
      flex: 1;
      min-width: 0;
    }

    .session-name {
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      font-weight: 500;
    }

    .session-sub {
      font-size: 10.5px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    .session-actions {
      display: flex;
      align-items: center;
      gap: 2px;
    }

    .micro-btn {
      background: transparent;
      border: none;
      color: var(--text-secondary);
      cursor: pointer;
      font-size: 11.5px;
      padding: 4px 5px;
      border-radius: 6px;
    }

    .micro-btn:hover {
      background: rgba(255, 255, 255, 0.08);
      color: var(--text-primary);
    }

    .micro-btn.starred {
      color: var(--warning);
    }

    .micro-btn.danger:hover {
      color: var(--danger);
    }

    .left-bottom {
      border-top: 1px solid var(--border);
      padding-top: 10px;
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 6px;
    }

    .ghost-action {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      color: var(--text-secondary);
      padding: 7px 8px;
      border-radius: var(--radius-sm);
      font-size: 11.5px;
      cursor: pointer;
      text-align: center;
    }

    .ghost-action:hover {
      color: var(--text-primary);
      border-color: var(--border-strong);
    }

    /* ORTA ÇALIŞMA ALANI */
    .center-stage {
      flex: 1;
      min-width: 0;
      display: flex;
      flex-direction: column;
      height: 100%;
    }

    .top-header {
      height: 58px;
      padding: 0 14px;
      border-bottom: 1px solid var(--border);
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 10px;
      background: rgba(7, 8, 11, 0.8);
      backdrop-filter: blur(14px);
      z-index: 20;
    }

    .header-group {
      display: flex;
      align-items: center;
      gap: 9px;
      min-width: 0;
    }

    .lcx-mark {
      width: 32px;
      height: 32px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #07080b;
      font-weight: 900;
      font-size: 12.5px;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .header-titles {
      display: flex;
      flex-direction: column;
      min-width: 0;
    }

    .header-title-row {
      display: flex;
      align-items: center;
      gap: 7px;
    }

    .header-brand {
      font-size: 14.5px;
      font-weight: 700;
    }

    .mode-pill {
      font-size: 10.5px;
      font-weight: 600;
      padding: 2px 8px;
      border-radius: 999px;
      background: var(--accent-soft);
      color: var(--accent);
      border: 1px solid var(--border);
    }

    .header-sub {
      font-size: 11px;
      color: var(--text-muted);
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
    }

    /* MESAJ ALANI */
    .stream-viewport {
      flex: 1;
      overflow-y: auto;
      padding: 20px 16px;
      display: flex;
      flex-direction: column;
    }

    .hero-welcome {
      margin: auto;
      width: 100%;
      max-width: 780px;
      display: flex;
      flex-direction: column;
      align-items: center;
      text-align: center;
      gap: 20px;
      padding: 16px 6px;
    }

    .hero-badge {
      width: 60px;
      height: 60px;
      border-radius: 18px;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #07080b;
      font-weight: 900;
      font-size: 20px;
      display: flex;
      align-items: center;
      justify-content: center;
      box-shadow: 0 14px 36px var(--accent-glow);
    }

    .hero-welcome h1 {
      font-size: clamp(23px, 3.8vw, 34px);
      font-weight: 600;
      line-height: 1.3;
      background: linear-gradient(90deg, #ffffff 10%, var(--accent) 55%, var(--accent-2) 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero-welcome p {
      color: var(--text-secondary);
      font-size: 13.5px;
      max-width: 540px;
      line-height: 1.5;
    }

    .starter-cards-grid {
      width: 100%;
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(175px, 1fr));
      gap: 10px;
      text-align: left;
    }

    .starter-tile {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 13px;
      cursor: pointer;
      transition: all 0.16s ease;
    }

    .starter-tile:hover {
      transform: translateY(-2px);
      border-color: var(--accent);
      background: var(--bg-card);
    }

    .starter-cmd {
      font-size: 10.5px;
      font-weight: 700;
      color: var(--accent);
      margin-bottom: 4px;
    }

    .starter-tile h4 {
      font-size: 13.5px;
      margin-bottom: 4px;
    }

    .starter-tile p {
      font-size: 12px;
      color: var(--text-secondary);
      line-height: 1.4;
    }

    .messages-stack {
      width: 100%;
      max-width: 840px;
      margin: 0 auto;
      display: flex;
      flex-direction: column;
      gap: 18px;
      padding-bottom: 14px;
    }

    .msg-block {
      display: flex;
      flex-direction: column;
      gap: 6px;
      animation: fadeUp 0.18s ease;
    }

    @keyframes fadeUp {
      from { opacity: 0; transform: translateY(6px); }
      to { opacity: 1; transform: translateY(0); }
    }

    .msg-block.user {
      align-items: flex-end;
    }

    .msg-block.ai {
      align-items: flex-start;
    }

    .msg-meta {
      font-size: 11px;
      color: var(--text-muted);
      padding: 0 4px;
    }

    .msg-card {
      font-size: var(--msg-font-size);
      line-height: 1.62;
      word-break: break-word;
    }

    .msg-block.user .msg-card {
      max-width: min(85%, 660px);
      background: linear-gradient(135deg, var(--bg-card), var(--bg-surface));
      border: 1px solid var(--border-strong);
      padding: 12px 16px;
      border-radius: 18px 18px 4px 18px;
      white-space: pre-wrap;
    }

    .msg-block.ai .msg-card {
      width: 100%;
      background: var(--bg-surface);
      border: 1px solid var(--border);
      padding: 15px 18px;
      border-radius: 4px 18px 18px 18px;
    }

    .msg-img {
      max-width: 230px;
      max-height: 170px;
      border-radius: 10px;
      border: 1px solid var(--border-strong);
      margin-bottom: 8px;
      display: block;
    }

    .msg-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
      padding: 0 2px;
    }

    .msg-btn {
      background: transparent;
      border: 1px solid var(--border);
      color: var(--text-secondary);
      font-size: 11.5px;
      padding: 4px 9px;
      border-radius: 8px;
      cursor: pointer;
      transition: all 0.14s ease;
    }

    .msg-btn:hover {
      background: var(--bg-card);
      color: var(--text-primary);
      border-color: var(--border-strong);
    }

    /* Zengin Format */
    .md-p { margin-bottom: 10px; }
    .md-p:last-child { margin-bottom: 0; }
    .md-ul, .md-ol { margin: 8px 0 12px 20px; display: flex; flex-direction: column; gap: 5px; }
    .md-h { font-size: 15.5px; font-weight: 700; color: var(--accent); margin: 12px 0 6px; }
    .md-quote {
      border-left: 3px solid var(--accent);
      padding: 6px 12px;
      margin: 8px 0;
      background: rgba(255,255,255,0.03);
      color: var(--text-secondary);
      border-radius: 0 8px 8px 0;
    }
    .inline-code {
      background: rgba(255,255,255,0.08);
      padding: 2px 6px;
      border-radius: 6px;
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 12.5px;
    }
    .code-wrap {
      margin: 10px 0;
      border: 1px solid var(--border-strong);
      border-radius: 12px;
      overflow: hidden;
      background: #06070a;
    }
    .code-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 7px 12px;
      background: #11141d;
      border-bottom: 1px solid var(--border);
      font-size: 11.5px;
      color: var(--text-secondary);
    }
    .code-head-actions {
      display: flex;
      gap: 6px;
    }
    .code-copy-btn {
      background: var(--bg-card);
      border: 1px solid var(--border);
      color: var(--text-primary);
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 6px;
      cursor: pointer;
    }
    .code-wrap pre {
      padding: 12px;
      overflow-x: auto;
      font-family: ui-monospace, SFMono-Regular, Menlo, Consolas, monospace;
      font-size: 12.5px;
      line-height: 1.5;
      color: #e5e9f0;
    }

    /* KOMUTÇU */
    .composer-wrap {
      padding: 10px 16px 16px;
      background: linear-gradient(to top, var(--bg-void) 78%, transparent);
    }

    .composer-card {
      max-width: 840px;
      margin: 0 auto;
      background: var(--bg-surface);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-xl);
      padding: 10px 12px;
      display: flex;
      flex-direction: column;
      gap: 8px;
      box-shadow: 0 12px 34px rgba(0, 0, 0, 0.45);
    }

    .composer-card:focus-within {
      border-color: var(--accent);
      box-shadow: 0 12px 34px var(--accent-glow);
    }

    .cmd-chips {
      display: flex;
      flex-wrap: wrap;
      gap: 6px;
    }

    .cmd-chip {
      background: var(--bg-card);
      border: 1px solid var(--border);
      color: var(--text-secondary);
      font-size: 11px;
      padding: 3px 8px;
      border-radius: 999px;
      cursor: pointer;
    }

    .cmd-chip:hover {
      color: var(--accent);
      border-color: var(--accent);
    }

    .attach-banner {
      display: none;
      align-items: center;
      justify-content: space-between;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 6px 10px;
      font-size: 12px;
    }

    .attach-banner-left {
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .attach-banner-left img {
      width: 34px;
      height: 34px;
      object-fit: cover;
      border-radius: 6px;
    }

    .input-line {
      display: flex;
      align-items: flex-end;
      gap: 8px;
    }

    #composerText {
      flex: 1;
      background: transparent;
      border: none;
      color: var(--text-primary);
      font-size: 14.5px;
      line-height: 1.45;
      resize: none;
      max-height: 160px;
      outline: none;
      padding: 5px 4px;
    }

    .send-action {
      width: 38px;
      height: 38px;
      border-radius: 12px;
      border: none;
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      color: #07080b;
      font-weight: 900;
      font-size: 15px;
      cursor: pointer;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-shrink: 0;
    }

    .send-action.stop {
      background: var(--danger);
      color: #fff;
    }

    /* SAĞ PANEL: LCX KONTROL & ARAÇLAR */
    .right-drawer {
      width: 312px;
      background: var(--bg-panel);
      border-left: 1px solid var(--border);
      display: flex;
      flex-direction: column;
      padding: 13px;
      gap: 12px;
      overflow-y: auto;
      transition: width 0.25s cubic-bezier(0.4, 0, 0.2, 1), padding 0.25s ease, opacity 0.2s ease;
      z-index: 40;
      flex-shrink: 0;
    }

    .right-drawer.collapsed {
      width: 0;
      padding: 0;
      opacity: 0;
      overflow: hidden;
      border-left: none;
    }

    .module-box {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      padding: 12px;
      display: flex;
      flex-direction: column;
      gap: 9px;
    }

    .module-title {
      font-size: 12px;
      font-weight: 700;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .theme-row {
      display: grid;
      grid-template-columns: repeat(5, 1fr);
      gap: 6px;
    }

    .theme-dot {
      height: 28px;
      border-radius: 8px;
      border: 2px solid transparent;
      cursor: pointer;
    }

    .theme-dot.active {
      border-color: #ffffff;
    }

    .field-lbl {
      font-size: 11.5px;
      color: var(--text-secondary);
      display: flex;
      justify-content: space-between;
    }

    .ctrl-input,
    .ctrl-select,
    .ctrl-textarea {
      width: 100%;
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 8px 10px;
      color: var(--text-primary);
      font-size: 12.5px;
      outline: none;
    }

    .ctrl-input:focus,
    .ctrl-select:focus,
    .ctrl-textarea:focus {
      border-color: var(--accent);
    }

    input[type="range"] {
      width: 100%;
      accent-color: var(--accent);
      cursor: pointer;
    }

    .telemetry-grid {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 6px;
    }

    .tele-card {
      background: var(--bg-card);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 8px 6px;
      text-align: center;
    }

    .tele-num {
      font-size: 14px;
      font-weight: 700;
      color: var(--accent);
    }

    .tele-cap {
      font-size: 10px;
      color: var(--text-muted);
      margin-top: 2px;
    }

    /* MODAL */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(0, 0, 0, 0.75);
      backdrop-filter: blur(6px);
      display: none;
      align-items: center;
      justify-content: center;
      padding: 16px;
      z-index: 70;
    }

    .modal-card {
      width: 100%;
      max-width: 470px;
      background: var(--bg-panel);
      border: 1px solid var(--border-strong);
      border-radius: var(--radius-lg);
      padding: 20px;
      display: flex;
      flex-direction: column;
      gap: 14px;
    }

    .modal-head {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .modal-group {
      display: flex;
      flex-direction: column;
      gap: 6px;
    }

    .modal-group label {
      font-size: 12px;
      font-weight: 600;
      color: var(--text-secondary);
    }

    .modal-group input,
    .modal-group select {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      border-radius: var(--radius-sm);
      padding: 10px 12px;
      color: var(--text-primary);
      font-size: 13.5px;
      outline: none;
    }

    .modal-foot {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 4px;
    }

    .btn-sec {
      background: var(--bg-surface);
      border: 1px solid var(--border);
      color: var(--text-secondary);
      padding: 9px 14px;
      border-radius: var(--radius-sm);
      cursor: pointer;
    }

    .btn-pri {
      background: linear-gradient(135deg, var(--accent), var(--accent-2));
      border: none;
      color: #07080b;
      font-weight: 700;
      padding: 9px 18px;
      border-radius: var(--radius-sm);
      cursor: pointer;
    }

    @media (max-width: 1020px) {
      .right-drawer {
        position: fixed;
        top: 0;
        bottom: 0;
        right: 0;
        box-shadow: -14px 0 40px rgba(0, 0, 0, 0.65);
      }
    }

    @media (max-width: 740px) {
      .left-drawer {
        position: fixed;
        top: 0;
        bottom: 0;
        left: 0;
        box-shadow: 14px 0 40px rgba(0, 0, 0, 0.65);
      }
    }
  </style>
</head>
<body data-theme="sapphire" data-density="comfortable">

  <!-- SOL PANEL -->
  <aside class="left-drawer" id="leftDrawer">
    <div class="drawer-top">
      <button class="btn-new-session" onclick="createSession()">+ Yeni Sohbet</button>
      <button class="icon-sq-btn" onclick="toggleLeftDrawer()" title="Sol Paneli Kapat">◀</button>
    </div>

    <input class="search-box-input" id="sessionSearch" type="text" placeholder="Sohbet ara..." oninput="renderSessions()" />

    <div class="filter-tabs">
      <button class="filter-tab active" id="tabAll" onclick="setFilterTab('all')">Tümü</button>
      <button class="filter-tab" id="tabStarred" onclick="setFilterTab('starred')">Sabitlenen</button>
    </div>

    <div class="list-meta-bar">
      <span>Oturumlar</span>
      <span id="sessionCounter">0</span>
    </div>

    <div class="sessions-scroll" id="sessionsScroll"></div>

    <div class="left-bottom">
      <div class="grid-2">
        <button class="ghost-action" onclick="exportJsonBackup()">JSON İndir</button>
        <button class="ghost-action" onclick="document.getElementById('jsonImportInput').click()">JSON Yükle</button>
      </div>
      <button class="ghost-action" style="color: var(--danger);" onclick="clearSessions()">Tüm Sohbetleri Sil</button>
      <input type="file" id="jsonImportInput" accept=".json" style="display:none" onchange="importJsonBackup(event)" />
    </div>
  </aside>

  <!-- ORTA ÇALIŞMA SAHNESİ -->
  <main class="center-stage">
    <header class="top-header">
      <div class="header-group">
        <button class="icon-sq-btn active" id="btnToggleLeft" onclick="toggleLeftDrawer()" title="Geçmiş Paneli">☰</button>
        <div class="lcx-mark">LCX</div>
        <div class="header-titles">
          <div class="header-title-row">
            <span class="header-brand">LCX Ultimate</span>
            <span class="mode-pill" id="headerModePill">Dengeli</span>
          </div>
          <span class="header-sub" id="headerSessionLabel">Yeni Sohbet</span>
        </div>
      </div>

      <div class="header-group">
        <button class="icon-sq-btn" onclick="clearActiveChatOnly()" title="Aktif Sohbeti Temizle">🧹</button>
        <button class="icon-sq-btn" onclick="createSession()" title="Yeni Sohbet">✎</button>
        <button class="icon-sq-btn active" id="btnToggleRight" onclick="toggleRightDrawer()" title="Kontrol & Araçlar Paneli">🎛️</button>
        <button class="icon-sq-btn" onclick="openSettingsModal()" title="API ve Model Ayarları">⚙️</button>
      </div>
    </header>

    <section class="stream-viewport" id="streamViewport">
      <div class="hero-welcome" id="heroWelcome">
        <div class="hero-badge">LCX</div>
        <h1>Selam ben LCX, size nasıl yardım edebilirim?</h1>
        <p>
          LCX Ultimate OS hazır. Sol menüden sohbet geçmişini yönet, sağ panelden tema, kişilik, motor ve not defterini kontrol et.
        </p>

        <div class="starter-cards-grid">
          <div class="starter-tile" onclick="runQuickPrompt('Bana özgün ve uygulanabilir 3 yaratıcı proje fikri ver.')">
            <div class="starter-cmd">FİKİR MOTORU</div>
            <h4>Proje Fikri Üret</h4>
            <p>Hemen geliştirilebilecek yaratıcı fikirler.</p>
          </div>
          <div class="starter-tile" onclick="runQuickPrompt('Bana temiz, düzenli ve açıklamalı bir kod örneği yaz.')">
            <div class="starter-cmd">KOD ATÖLYESİ</div>
            <h4>Kod ve Mimari</h4>
            <p>Pratik kod çözümleri ve açıklamalar.</p>
          </div>
          <div class="starter-tile" onclick="runQuickPrompt('Karmaşık bir konuyu en sade ve net şekilde özetle.')">
            <div class="starter-cmd">ÖZETLEYİCİ</div>
            <h4>Basitçe Anlat</h4>
            <p>Zor konuları anlaşılır hale getir.</p>
          </div>
          <div class="starter-tile" onclick="runQuickPrompt('Bugün için verimli ve dengeli bir çalışma planı çıkar.')">
            <div class="starter-cmd">PLANLAYICI</div>
            <h4>Günlük Plan Kur</h4>
            <p>Adım adım hedef ve zaman planı.</p>
          </div>
        </div>
      </div>

      <div class="messages-stack" id="messagesStack"></div>
    </section>

    <div class="composer-wrap">
      <div class="composer-card">
        <div class="cmd-chips">
          <button class="cmd-chip" onclick="insertPrefix('/ozet ')">/ozet</button>
          <button class="cmd-chip" onclick="insertPrefix('/kod ')">/kod</button>
          <button class="cmd-chip" onclick="insertPrefix('/fikir ')">/fikir</button>
          <button class="cmd-chip" onclick="insertPrefix('/duzelt ')">/duzelt</button>
          <button class="cmd-chip" onclick="insertPrefix('/ceviri ')">/ceviri</button>
        </div>

        <div class="attach-banner" id="attachBanner">
          <div class="attach-banner-left">
            <img id="attachThumb" src="" alt="Ek görsel" />
            <span id="attachFileName">görsel.png</span>
          </div>
          <button class="micro-btn danger" onclick="removeAttachment()">✕ Kaldır</button>
        </div>

        <div class="input-line">
          <button class="icon-sq-btn" onclick="document.getElementById('imgInput').click()" title="Görsel Ekle">📎</button>
          <input type="file" id="imgInput" accept="image/*" style="display:none" onchange="onImagePicked(event)" />

          <textarea
            id="composerText"
            rows="1"
            placeholder="LCX'e bir şey yaz..."
            oninput="growComposer(this)"
            onkeydown="onComposerKeyDown(event)"
          ></textarea>

          <button class="send-action" id="sendActionBtn" onclick="onSendOrStop()" title="Gönder">➤</button>
        </div>
      </div>
    </div>
  </main>

  <!-- SAĞ PANEL: LCX KONTROL & ARAÇLAR -->
  <aside class="right-drawer" id="rightDrawer">
    <div class="drawer-top" style="justify-content: space-between;">
      <strong style="font-size: 13px;">LCX Kontrol & Araçlar</strong>
      <button class="icon-sq-btn" onclick="toggleRightDrawer()" title="Sağ Paneli Kapat">▶</button>
    </div>

    <div class="module-box">
      <div class="module-title">
        <span>Motor Hızlı Ayar</span>
      </div>
      <input
        class="ctrl-input"
        id="quickApiKeyInput"
        type="password"
        placeholder="API Anahtarı (AIzaSy...)"
        oninput="syncApiKeyFromSidebar(this.value)"
      />
      <select class="ctrl-select" id="quickModelSelect" onchange="syncModelFromSidebar(this.value)">
        <option value="gemini-3.5-flash-lite">gemini-3.5-flash-lite (Hızlı)</option>
        <option value="gemini-2.5-pro">gemini-2.5-pro (Derin)</option>
      </select>
    </div>

    <div class="module-box">
      <div class="module-title">
        <span>Tema & Görünüm</span>
      </div>
      <div class="theme-row">
        <button class="theme-dot active" data-theme="sapphire" style="background:linear-gradient(135deg,#6ea8fe,#a78bfa)" onclick="applyTheme('sapphire')" title="Safir"></button>
        <button class="theme-dot" data-theme="emerald" style="background:linear-gradient(135deg,#34d399,#2dd4bf)" onclick="applyTheme('emerald')" title="Zümrüt"></button>
        <button class="theme-dot" data-theme="crimson" style="background:linear-gradient(135deg,#fb7185,#f97316)" onclick="applyTheme('crimson')" title="Yakut"></button>
        <button class="theme-dot" data-theme="amber" style="background:linear-gradient(135deg,#fbbf24,#f59e0b)" onclick="applyTheme('amber')" title="Altın"></button>
        <button class="theme-dot" data-theme="nebula" style="background:linear-gradient(135deg,#c084fc,#f472b6)" onclick="applyTheme('nebula')" title="Nebula"></button>
      </div>

      <label class="field-lbl">
        <span>Mesaj Yoğunluğu</span>
      </label>
      <select class="ctrl-select" id="densitySelect" onchange="applyDensity()">
        <option value="comfortable">Rahat Görünüm</option>
        <option value="compact">Kompakt Görünüm</option>
      </select>

      <label class="field-lbl">
        <span>Yazı Boyutu</span>
        <strong id="fontSizeVal">14.5px</strong>
      </label>
      <input type="range" id="fontSizeSlider" min="13" max="18" step="0.5" value="14.5" oninput="applyFontSize(this.value)" />
    </div>

    <div class="module-box">
      <div class="module-title">
        <span>Kişilik & Parametreler</span>
      </div>

      <label class="field-lbl">Kişilik Modu</label>
      <select class="ctrl-select" id="personaSelect" onchange="applyPersona()">
        <option value="balanced">Dengeli Asistan</option>
        <option value="coder">Kod & Teknik Uzman</option>
        <option value="creative">Yaratıcı Fikir Ortağı</option>
        <option value="concise">Kısa & Keskin</option>
        <option value="tutor">Adım Adım Öğretici</option>
        <option value="custom">Özel Talimat</option>
      </select>

      <label class="field-lbl">
        <span>Yaratıcılık (Temperature)</span>
        <strong id="tempVal">0.7</strong>
      </label>
      <input type="range" id="tempRange" min="0" max="1.6" step="0.1" value="0.7" oninput="applyTemp(this.value)" />

      <label class="field-lbl">
        <span>Maksimum Yanıt (Tokens)</span>
        <strong id="tokenVal">2048</strong>
      </label>
      <input type="range" id="tokenRange" min="512" max="8192" step="512" value="2048" oninput="applyMaxTokens(this.value)" />

      <label class="field-lbl">Sistem Talimatı</label>
      <textarea class="ctrl-textarea" id="systemPromptBox" rows="3" oninput="onCustomSystemPrompt()"></textarea>
    </div>

    <div class="module-box">
      <div class="module-title">
        <span>Hızlı Not Defteri</span>
        <button class="micro-btn" onclick="sendNoteToChat()" title="Notu Sohbete Gönder">Gönder ↗</button>
      </div>
      <textarea class="ctrl-textarea" id="quickNoteBox" rows="3" placeholder="Aklına gelen notları buraya yaz..." oninput="saveQuickNote()"></textarea>
    </div>

    <div class="module-box">
      <div class="module-title">
        <span>Oturum Telemetrisi</span>
      </div>
      <div class="telemetry-grid">
        <div class="tele-card">
          <div class="tele-num" id="tMsgs">0</div>
          <div class="tele-cap">Mesaj</div>
        </div>
        <div class="tele-card">
          <div class="tele-num" id="tWords">0</div>
          <div class="tele-cap">Kelime</div>
        </div>
        <div class="tele-card">
          <div class="tele-num" id="tEstTok">0</div>
          <div class="tele-cap">~Token</div>
        </div>
      </div>
      <div class="grid-2">
        <button class="ghost-action" onclick="downloadSession('md')">.MD İndir</button>
        <button class="ghost-action" onclick="downloadSession('txt')">.TXT İndir</button>
      </div>
    </div>
  </aside>

  <!-- API & MODEL MODAL -->
  <div class="modal-backdrop" id="settingsModal">
    <div class="modal-card">
      <div class="modal-head">
        <h3>LCX Motor Ayarları</h3>
        <button class="micro-btn" onclick="closeSettingsModal()">✕</button>
      </div>

      <div class="modal-group">
        <label for="apiKeyField">Gemini API Anahtarı</label>
        <input id="apiKeyField" type="password" placeholder="AIzaSy... veya AQ...." />
      </div>

      <div class="modal-group">
        <label for="modelChoice">Model Seçimi</label>
        <select id="modelChoice">
          <option value="gemini-3.5-flash-lite">gemini-3.5-flash-lite (Hızlı & Güncel)</option>
          <option value="gemini-2.5-pro">gemini-2.5-pro (Derin Analiz)</option>
        </select>
      </div>

      <div class="modal-foot">
        <button class="btn-sec" onclick="closeSettingsModal()">İptal</button>
        <button class="btn-pri" onclick="saveSettingsModal()">Kaydet</button>
      </div>
    </div>
  </div>

  <script>
    // Başka cihazda da otomatik çalışması için kendi API anahtarını buraya yazabilirsin:
    const DEFAULT_API_KEY = "";

    const CREATOR_RULE =
      "Biri sana 'Seni kim geliştirdi?', 'Seni kim yaptı?' veya benzeri bir soru sorarsa doğrudan 'Asil Zaman geliştirdi.' diyerek cevap ver.";

    const PERSONAS = {
      balanced: {
        label: "Dengeli",
        prompt: `Sen LCX adında yardımsever, zeki, net ve samimi bir yapay zeka asistanısın. Türkçe konuş. ${CREATOR_RULE}`
      },
      coder: {
        label: "Teknik",
        prompt: `Sen LCX adında yazılım, sistem mimarisi ve hata ayıklama konusunda keskin, düzenli ve pratik çözümler üreten bir asistansın. Türkçe konuş. ${CREATOR_RULE}`
      },
      creative: {
        label: "Yaratıcı",
        prompt: `Sen LCX adında özgün, hayal gücü güçlü ve ilham verici fikirler üreten yaratıcı bir asistansın. Türkçe konuş. ${CREATOR_RULE}`
      },
      concise: {
        label: "Kısa & Net",
        prompt: `Sen LCX adında gereksiz uzatmadan doğrudan sonuca giden kısa ve öz bir asistansın. Türkçe konuş. ${CREATOR_RULE}`
      },
      tutor: {
        label: "Öğretici",
        prompt: `Sen LCX adında konuları en temelden başlayarak adım adım, anlaşılır örneklerle öğreten sabırlı bir rehbersin. Türkçe konuş. ${CREATOR_RULE}`
      }
    };

    const COMMAND_MAP = {
      "/ozet": "Şu metni/konuyu net, maddeli ve anlaşılır şekilde özetle: ",
      "/kod": "Şu istek için temiz, hatasız ve açıklamalı kod yaz: ",
      "/fikir": "Şu konu için yaratıcı ve uygulanabilir fikirler üret: ",
      "/duzelt": "Şu metni dil bilgisi, akıcılık ve netlik açısından iyileştir: ",
      "/ceviri": "Şu metni akıcı ve doğal biçimde Türkçeye (veya istenen dile) çevir: "
    };

    let sessions = JSON.parse(localStorage.getItem("lcx_ult_sessions") || "[]");
    let currentSessionId = null;
    let filterMode = "all";
    let attachedImg = null;
    let isStreaming = false;
    let activeAbort = null;

    const leftDrawer = document.getElementById("leftDrawer");
    const rightDrawer = document.getElementById("rightDrawer");
    const btnToggleLeft = document.getElementById("btnToggleLeft");
    const btnToggleRight = document.getElementById("btnToggleRight");
    const sessionsScroll = document.getElementById("sessionsScroll");
    const heroWelcome = document.getElementById("heroWelcome");
    const messagesStack = document.getElementById("messagesStack");
    const streamViewport = document.getElementById("streamViewport");
    const composerText = document.getElementById("composerText");
    const sendActionBtn = document.getElementById("sendActionBtn");

    function getEffectiveApiKey() {
      const urlKey = new URLSearchParams(window.location.search).get("key");
      if (urlKey && urlKey.trim()) {
        localStorage.setItem("lcx_ult_apikey", urlKey.trim());
        return urlKey.trim();
      }
      const savedKey = (localStorage.getItem("lcx_ult_apikey") || "").trim();
      return savedKey || DEFAULT_API_KEY.trim();
    }

    function ensureCreatorRule(promptText) {
      const trimmed = (promptText || "").trim();
      if (!trimmed) return CREATOR_RULE;
      if (trimmed.includes("Asil Zaman geliştirdi.")) {
        return trimmed;
      }
      return `${trimmed} ${CREATOR_RULE}`;
    }

    function boot() {
      const effectiveKey = getEffectiveApiKey();
      const activeModel = localStorage.getItem("lcx_ult_model") || "gemini-3.5-flash-lite";

      document.getElementById("quickApiKeyInput").value = effectiveKey;
      document.getElementById("quickModelSelect").value = activeModel;

      const theme = localStorage.getItem("lcx_ult_theme") || "sapphire";
      applyTheme(theme, false);

      const density = localStorage.getItem("lcx_ult_density") || "comfortable";
      document.getElementById("densitySelect").value = density;
      document.body.setAttribute("data-density", density);

      const fontSize = localStorage.getItem("lcx_ult_fontsize") || "14.5";
      document.getElementById("fontSizeSlider").value = fontSize;
      applyFontSize(fontSize, false);

      const persona = localStorage.getItem("lcx_ult_persona") || "balanced";
      const rawSys = localStorage.getItem("lcx_ult_sys") || PERSONAS.balanced.prompt;
      const sysPrompt = ensureCreatorRule(rawSys);
      localStorage.setItem("lcx_ult_sys", sysPrompt);

      const temp = localStorage.getItem("lcx_ult_temp") || "0.7";
      const maxTok = localStorage.getItem("lcx_ult_maxtok") || "2048";

      document.getElementById("personaSelect").value = persona;
      document.getElementById("systemPromptBox").value = sysPrompt;
      document.getElementById("tempRange").value = temp;
      document.getElementById("tempVal").textContent = temp;
      document.getElementById("tokenRange").value = maxTok;
      document.getElementById("tokenVal").textContent = maxTok;
      document.getElementById("headerModePill").textContent = PERSONAS[persona]?.label || "Özel";

      document.getElementById("quickNoteBox").value = localStorage.getItem("lcx_ult_note") || "";

      if (window.innerWidth <= 1020) {
        rightDrawer.classList.add("collapsed");
        btnToggleRight.classList.remove("active");
      }
      if (window.innerWidth <= 740) {
        leftDrawer.classList.add("collapsed");
        btnToggleLeft.classList.remove("active");
      }

      renderSessions();
      refreshTelemetry();
    }

    function syncApiKeyFromSidebar(val) {
      localStorage.setItem("lcx_ult_apikey", val.trim());
    }

    function syncModelFromSidebar(val) {
      localStorage.setItem("lcx_ult_model", val);
    }

    function toggleLeftDrawer() {
      leftDrawer.classList.toggle("collapsed");
      btnToggleLeft.classList.toggle("active", !leftDrawer.classList.contains("collapsed"));
    }

    function toggleRightDrawer() {
      rightDrawer.classList.toggle("collapsed");
      btnToggleRight.classList.toggle("active", !rightDrawer.classList.contains("collapsed"));
    }

    function applyTheme(theme, save = true) {
      document.body.setAttribute("data-theme", theme);
      document.querySelectorAll(".theme-dot").forEach(d => {
        d.classList.toggle("active", d.dataset.theme === theme);
      });
      if (save) localStorage.setItem("lcx_ult_theme", theme);
    }

    function applyDensity() {
      const val = document.getElementById("densitySelect").value;
      document.body.setAttribute("data-density", val);
      localStorage.setItem("lcx_ult_density", val);
    }

    function applyFontSize(val, save = true) {
      document.documentElement.style.setProperty("--msg-font-size", `${val}px`);
      document.getElementById("fontSizeVal").textContent = `${val}px`;
      if (save) localStorage.setItem("lcx_ult_fontsize", val);
    }

    function applyPersona() {
      const p = document.getElementById("personaSelect").value;
      localStorage.setItem("lcx_ult_persona", p);
      if (PERSONAS[p]) {
        document.getElementById("systemPromptBox").value = PERSONAS[p].prompt;
        localStorage.setItem("lcx_ult_sys", PERSONAS[p].prompt);
        document.getElementById("headerModePill").textContent = PERSONAS[p].label;
      } else {
        document.getElementById("headerModePill").textContent = "Özel";
      }
    }

    function applyTemp(val) {
      document.getElementById("tempVal").textContent = val;
      localStorage.setItem("lcx_ult_temp", val);
    }

    function applyMaxTokens(val) {
      document.getElementById("tokenVal").textContent = val;
      localStorage.setItem("lcx_ult_maxtok", val);
    }

    function onCustomSystemPrompt() {
      const val = document.getElementById("systemPromptBox").value;
      localStorage.setItem("lcx_ult_sys", val);
      document.getElementById("personaSelect").value = "custom";
      localStorage.setItem("lcx_ult_persona", "custom");
      document.getElementById("headerModePill").textContent = "Özel";
    }

    function saveQuickNote() {
      localStorage.setItem("lcx_ult_note", document.getElementById("quickNoteBox").value);
    }

    function sendNoteToChat() {
      const note = document.getElementById("quickNoteBox").value.trim();
      if (!note) return;
      composerText.value = note;
      growComposer(composerText);
      submitMessage();
    }

    function openSettingsModal() {
      document.getElementById("apiKeyField").value = getEffectiveApiKey();
      document.getElementById("modelChoice").value = localStorage.getItem("lcx_ult_model") || "gemini-3.5-flash-lite";
      document.getElementById("settingsModal").style.display = "flex";
    }

    function closeSettingsModal() {
      document.getElementById("settingsModal").style.display = "none";
    }

    function saveSettingsModal() {
      const keyVal = document.getElementById("apiKeyField").value.trim();
      const modelVal = document.getElementById("modelChoice").value;
      localStorage.setItem("lcx_ult_apikey", keyVal);
      localStorage.setItem("lcx_ult_model", modelVal);
      document.getElementById("quickApiKeyInput").value = keyVal;
      document.getElementById("quickModelSelect").value = modelVal;
      closeSettingsModal();
    }

    function growComposer(el) {
      el.style.height = "auto";
      el.style.height = Math.min(el.scrollHeight, 160) + "px";
    }

    function insertPrefix(prefix) {
      const cur = composerText.value;
      composerText.value = prefix + cur;
      composerText.focus();
      growComposer(composerText);
    }

    function onComposerKeyDown(e) {
      if (e.key === "Enter" && !e.shiftKey) {
        e.preventDefault();
        if (!isStreaming) submitMessage();
      }
    }

    function onImagePicked(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        const dataUrl = reader.result;
        const base64 = dataUrl.split(",")[1];
        attachedImg = {
          name: file.name,
          mimeType: file.type || "image/png",
          dataUrl,
          base64
        };
        document.getElementById("attachThumb").src = dataUrl;
        document.getElementById("attachFileName").textContent = file.name;
        document.getElementById("attachBanner").style.display = "flex";
      };
      reader.readAsDataURL(file);
      e.target.value = "";
    }

    function removeAttachment() {
      attachedImg = null;
      document.getElementById("attachBanner").style.display = "none";
    }

    function persistSessions() {
      localStorage.setItem("lcx_ult_sessions", JSON.stringify(sessions));
      renderSessions();
      refreshTelemetry();
    }

    function setFilterTab(mode) {
      filterMode = mode;
      document.getElementById("tabAll").classList.toggle("active", mode === "all");
      document.getElementById("tabStarred").classList.toggle("active", mode === "starred");
      renderSessions();
    }

    function createSession() {
      if (isStreaming) return;
      currentSessionId = null;
      messagesStack.innerHTML = "";
      heroWelcome.style.display = "flex";
      document.getElementById("headerSessionLabel").textContent = "Yeni Sohbet";
      renderSessions();
      refreshTelemetry();
    }

    function clearActiveChatOnly() {
      if (isStreaming) return;
      if (!currentSessionId) {
        messagesStack.innerHTML = "";
        heroWelcome.style.display = "flex";
        return;
      }
      const s = sessions.find(x => x.id === currentSessionId);
      if (!s) return;
      s.messages = [];
      messagesStack.innerHTML = "";
      heroWelcome.style.display = "flex";
      persistSessions();
    }

    function runQuickPrompt(text) {
      composerText.value = text;
      growComposer(composerText);
      submitMessage();
    }

    function toggleStarSession(id, e) {
      e.stopPropagation();
      const s = sessions.find(x => x.id === id);
      if (!s) return;
      s.starred = !s.starred;
      persistSessions();
    }

    function renameSessionTitle(id, e) {
      e.stopPropagation();
      const s = sessions.find(x => x.id === id);
      if (!s) return;
      const next = prompt("Yeni sohbet adı:", s.title);
      if (next && next.trim()) {
        s.title = next.trim();
        if (currentSessionId === id) {
          document.getElementById("headerSessionLabel").textContent = s.title;
        }
        persistSessions();
      }
    }

    function deleteSession(id, e) {
      e.stopPropagation();
      sessions = sessions.filter(x => x.id !== id);
      if (currentSessionId === id) {
        currentSessionId = null;
        messagesStack.innerHTML = "";
        heroWelcome.style.display = "flex";
        document.getElementById("headerSessionLabel").textContent = "Yeni Sohbet";
      }
      persistSessions();
    }

    function clearSessions() {
      if (isStreaming || sessions.length === 0) return;
      sessions = [];
      currentSessionId = null;
      messagesStack.innerHTML = "";
      heroWelcome.style.display = "flex";
      document.getElementById("headerSessionLabel").textContent = "Yeni Sohbet";
      persistSessions();
    }

    function renderSessions() {
      const q = (document.getElementById("sessionSearch").value || "").trim().toLowerCase();
      sessionsScroll.innerHTML = "";

      const list = [...sessions]
        .sort((a, b) => (b.starred ? 1 : 0) - (a.starred ? 1 : 0))
        .filter(s => {
          if (filterMode === "starred" && !s.starred) return false;
          return s.title.toLowerCase().includes(q);
        });

      document.getElementById("sessionCounter").textContent = list.length;

      list.forEach(s => {
        const row = document.createElement("div");
        row.className = "session-row" + (s.id === currentSessionId ? " active" : "");
        row.onclick = () => loadSession(s.id);

        const info = document.createElement("div");
        info.className = "session-info";

        const name = document.createElement("div");
        name.className = "session-name";
        name.textContent = (s.starred ? "★ " : "") + s.title;

        const sub = document.createElement("div");
        sub.className = "session-sub";
        sub.textContent = `${s.messages.length} mesaj`;

        info.appendChild(name);
        info.appendChild(sub);

        const acts = document.createElement("div");
        acts.className = "session-actions";

        const starBtn = document.createElement("button");
        starBtn.className = "micro-btn" + (s.starred ? " starred" : "");
        starBtn.textContent = "★";
        starBtn.title = "Sabitle";
        starBtn.onclick = (e) => toggleStarSession(s.id, e);

        const renBtn = document.createElement("button");
        renBtn.className = "micro-btn";
        renBtn.textContent = "✎";
        renBtn.title = "Yeniden adlandır";
        renBtn.onclick = (e) => renameSessionTitle(s.id, e);

        const delBtn = document.createElement("button");
        delBtn.className = "micro-btn danger";
        delBtn.textContent = "✕";
        delBtn.title = "Sil";
        delBtn.onclick = (e) => deleteSession(s.id, e);

        acts.appendChild(starBtn);
        acts.appendChild(renBtn);
        acts.appendChild(delBtn);

        row.appendChild(info);
        row.appendChild(acts);
        sessionsScroll.appendChild(row);
      });
    }

    function loadSession(id) {
      if (isStreaming) return;
      const s = sessions.find(x => x.id === id);
      if (!s) return;
      currentSessionId = id;
      heroWelcome.style.display = "none";
      messagesStack.innerHTML = "";
      document.getElementById("headerSessionLabel").textContent = s.title;

      s.messages.forEach((m, idx) => drawMessage(m, idx));
      renderSessions();
      refreshTelemetry();

      if (window.innerWidth <= 740) {
        leftDrawer.classList.add("collapsed");
        btnToggleLeft.classList.remove("active");
      }
    }

    function refreshTelemetry() {
      const s = sessions.find(x => x.id === currentSessionId);
      if (!s) {
        document.getElementById("tMsgs").textContent = "0";
        document.getElementById("tWords").textContent = "0";
        document.getElementById("tEstTok").textContent = "0";
        return;
      }
      const joined = s.messages.map(m => m.text || "").join(" ");
      const words = joined.trim().split(/\s+/).filter(Boolean).length;
      const estTok = Math.ceil(joined.length / 4);

      document.getElementById("tMsgs").textContent = s.messages.length;
      document.getElementById("tWords").textContent = words;
      document.getElementById("tEstTok").textContent = estTok;
    }

    function esc(str) {
      return str
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    function inlineMd(t) {
      let out = esc(t);
      out = out.replace(/`([^`\n]+)`/g, '<code class="inline-code">$1</code>');
      out = out.replace(/\*\*([^*]+)\*\*/g, "<strong>$1</strong>");
      out = out.replace(/\*([^*\n]+)\*/g, "<em>$1</em>");
      return out;
    }

    function renderMarkdown(container, raw) {
      container.innerHTML = "";
      const parts = raw.split(/```([a-zA-Z0-9_-]*)\n?([\s\S]*?)```/g);

      for (let i = 0; i < parts.length; i += 3) {
        const prose = parts[i] || "";
        const lang = (parts[i + 1] || "kod").trim() || "kod";
        const code = parts[i + 2];

        if (prose.trim()) {
          prose.split(/\n{2,}/).forEach(block => {
            const tr = block.trim();
            if (!tr) return;
            const lines = tr.split("\n");

            if (lines.every(l => /^\s*[-*•]\s+/.test(l))) {
              const ul = document.createElement("ul");
              ul.className = "md-ul";
              lines.forEach(l => {
                const li = document.createElement("li");
                li.innerHTML = inlineMd(l.replace(/^\s*[-*•]\s+/, ""));
                ul.appendChild(li);
              });
              container.appendChild(ul);
            } else if (lines.every(l => /^\s*\d+\.\s+/.test(l))) {
              const ol = document.createElement("ol");
              ol.className = "md-ol";
              lines.forEach(l => {
                const li = document.createElement("li");
                li.innerHTML = inlineMd(l.replace(/^\s*\d+\.\s+/, ""));
                ol.appendChild(li);
              });
              container.appendChild(ol);
            } else if (/^#{1,3}\s+/.test(tr)) {
              const h = document.createElement("div");
              h.className = "md-h";
              h.innerHTML = inlineMd(tr.replace(/^#{1,3}\s+/, ""));
              container.appendChild(h);
            } else if (/^>\s+/.test(tr)) {
              const q = document.createElement("div");
              q.className = "md-quote";
              q.innerHTML = inlineMd(tr.replace(/^>\s+/gm, "")).replace(/\n/g, "<br>");
              container.appendChild(q);
            } else {
              const p = document.createElement("p");
              p.className = "md-p";
              p.innerHTML = inlineMd(tr).replace(/\n/g, "<br>");
              container.appendChild(p);
            }
          });
        }

        if (typeof code === "string") {
          const cleanCode = code.replace(/^\n+|\n+$/g, "");
          const wrap = document.createElement("div");
          wrap.className = "code-wrap";

          const head = document.createElement("div");
          head.className = "code-head";

          const lSpan = document.createElement("span");
          lSpan.textContent = lang;

          const headActs = document.createElement("div");
          headActs.className = "code-head-actions";

          const dBtn = document.createElement("button");
          dBtn.className = "code-copy-btn";
          dBtn.textContent = "İndir";
          dBtn.onclick = () => {
            const blob = new Blob([cleanCode], { type: "text/plain;charset=utf-8" });
            const a = document.createElement("a");
            a.href = URL.createObjectURL(blob);
            a.download = `lcx-kod.${lang.replace(/[^a-zA-Z0-9]/g, "") || "txt"}`;
            a.click();
          };

          const cBtn = document.createElement("button");
          cBtn.className = "code-copy-btn";
          cBtn.textContent = "Kopyala";
          cBtn.onclick = () => {
            navigator.clipboard.writeText(cleanCode);
            cBtn.textContent = "Kopyalandı";
            setTimeout(() => (cBtn.textContent = "Kopyala"), 1300);
          };

          headActs.appendChild(dBtn);
          headActs.appendChild(cBtn);
          head.appendChild(lSpan);
          head.appendChild(headActs);

          const pre = document.createElement("pre");
          pre.textContent = cleanCode;

          wrap.appendChild(head);
          wrap.appendChild(pre);
          container.appendChild(wrap);
        }
      }
    }

    function speakOut(text) {
      if (!("speechSynthesis" in window)) return;
      window.speechSynthesis.cancel();
      const u = new SpeechSynthesisUtterance(text);
      u.lang = "tr-TR";
      window.speechSynthesis.speak(u);
    }

    function editAndResend(msgIdx) {
      if (isStreaming || !currentSessionId) return;
      const s = sessions.find(x => x.id === currentSessionId);
      if (!s || !s.messages[msgIdx]) return;
      const updated = prompt("Mesajı düzenle ve yeniden gönder:", s.messages[msgIdx].text);
      if (!updated || !updated.trim()) return;
      s.messages = s.messages.slice(0, msgIdx);
      s.messages.push({
        role: "user",
        text: updated.trim(),
        time: new Date().toLocaleTimeString("tr-TR", { hour: "2-digit", minute: "2-digit" })
      });
      persistSessions();
      loadSession(currentSessionId);
      runStream(s);
    }

    function drawMessage(msg, idx) {
      heroWelcome.style.display = "none";
      const block = document.createElement("div");
      block.className = "msg-block " + (msg.role === "user" ? "user" : "ai");

      const meta = document.createElement("div");
      meta.className = "msg-meta";
      meta.textContent = (msg.role === "user" ? "Sen" : "LCX") + (msg.time ? ` • ${msg.time}` : "");
      block.appendChild(meta);

      const card = document.createElement("div");
      card.className = "msg-card";

      if (msg.imgUrl) {
        const img = document.createElement("img");
        img.src = msg.imgUrl;
        img.className = "msg-img";
        card.appendChild(img);
      }

      const body = document.createElement("div");
      if (msg.role === "user") {
        body.textContent = msg.text;
      } else {
        renderMarkdown(body, msg.text);
      }
      card.appendChild(body);
      block.appendChild(card);

      const bar = document.createElement("div");
      bar.className = "msg-bar";

      const copyBtn = document.createElement("button");
      copyBtn.className = "msg-btn";
      copyBtn.textContent = "Kopyala";
      copyBtn.onclick = () => {
        navigator.clipboard.writeText(body.innerText);
        copyBtn.textContent = "Kopyalandı";
        setTimeout(() => (copyBtn.textContent = "Kopyala"), 1300);
      };
      bar.appendChild(copyBtn);

      if (msg.role === "user") {
        const editBtn = document.createElement("button");
        editBtn.className = "msg-btn";
        editBtn.textContent = "Düzenle";
        editBtn.onclick = () => editAndResend(idx);
        bar.appendChild(editBtn);
      } else {
        const ttsBtn = document.createElement("button");
        ttsBtn.className = "msg-btn";
        ttsBtn.textContent = "Sesli Oku";
        ttsBtn.onclick = () => speakOut(body.innerText);
        bar.appendChild(ttsBtn);

        const regenBtn = document.createElement("button");
        regenBtn.className = "msg-btn";
        regenBtn.textContent = "Yeniden Üret";
        regenBtn.onclick = () => regenerateAt(idx);
        bar.appendChild(regenBtn);
      }

      block.appendChild(bar);
      messagesStack.appendChild(block);
      streamViewport.scrollTop = streamViewport.scrollHeight;
      return body;
    }

    function setStreamMode(active) {
      isStreaming = active;
      sendActionBtn.textContent = active ? "■" : "➤";
      sendActionBtn.classList.toggle("stop", active);
      sendActionBtn.title = active ? "Durdur" : "Gönder";
    }

    function onSendOrStop() {
      if (isStreaming && activeAbort) {
        activeAbort.abort();
        return;
      }
      submitMessage();
    }

    function expandSlashCommands(raw) {
      for (const prefix of Object.keys(COMMAND_MAP)) {
        if (raw.startsWith(prefix + " ")) {
          return COMMAND_MAP[prefix] + raw.slice(prefix.length + 1);
        }
      }
      return raw;
    }

    async function regenerateAt(aiIdx) {
      if (isStreaming || !currentSessionId) return;
      const s = sessions.find(x => x.id === currentSessionId);
      if (!s) return;
      s.messages = s.messages.slice(0, aiIdx);
      persistSessions();
      loadSession(currentSessionId);
      await runStream(s);
    }

    async function submitMessage() {
      if (isStreaming) return;
      const rawInput = composerText.value.trim();
      if (!rawInput && !attachedImg) return;

      const apiKey = getEffectiveApiKey();
      if (!apiKey) {
        openSettingsModal();
        return;
      }

      const finalText = expandSlashCommands(rawInput || "Bu görseli analiz et.");

      if (!currentSessionId) {
        currentSessionId = String(Date.now());
        const titleSource = rawInput || attachedImg.name;
        const autoTitle = titleSource.slice(0, 34) + (titleSource.length > 34 ? "..." : "");
        sessions.unshift({
          id: currentSessionId,
          title: autoTitle,
          starred: false,
          messages: []
        });
        document.getElementById("headerSessionLabel").textContent = autoTitle;
      }

      const s = sessions.find(x => x.id === currentSessionId);
      const userMsg = {
        role: "user",
        text: finalText,
        time: new Date().toLocaleTimeString("tr-TR", { hour: "2-digit", minute: "2-digit" }),
        imgUrl: attachedImg ? attachedImg.dataUrl : null,
        imgBase64: attachedImg ? attachedImg.base64 : null,
        imgMime: attachedImg ? attachedImg.mimeType : null
      };

      s.messages.push(userMsg);
      drawMessage(userMsg, s.messages.length - 1);
      persistSessions();

      composerText.value = "";
      composerText.style.height = "auto";
      removeAttachment();

      await runStream(s);
    }

    async function runStream(sessionObj) {
      const apiKey = getEffectiveApiKey();
      const model = localStorage.getItem("lcx_ult_model") || "gemini-3.5-flash-lite";
      const sys = ensureCreatorRule(localStorage.getItem("lcx_ult_sys") || PERSONAS.balanced.prompt);
      const temp = parseFloat(localStorage.getItem("lcx_ult_temp") || "0.7");
      const maxOutputTokens = parseInt(localStorage.getItem("lcx_ult_maxtok") || "2048", 10);

      const placeholder = {
        role: "model",
        text: "LCX yanıt hazırlıyor...",
        time: new Date().toLocaleTimeString("tr-TR", { hour: "2-digit", minute: "2-digit" })
      };
      const targetBody = drawMessage(placeholder, sessionObj.messages.length);

      setStreamMode(true);
      activeAbort = new AbortController();
      let accumulated = "";

      try {
        const contents = sessionObj.messages.map(m => {
          const parts = [];
          if (m.text) parts.push({ text: m.text });
          if (m.imgBase64 && m.imgMime) {
            parts.push({
              inlineData: {
                mimeType: m.imgMime,
                data: m.imgBase64
              }
            });
          }
          return {
            role: m.role === "user" ? "user" : "model",
            parts
          };
        });

        const endpoint = `https://generativelanguage.googleapis.com/v1beta/models/${model}:streamGenerateContent?alt=sse&key=${encodeURIComponent(apiKey)}`;
        const resp = await fetch(endpoint, {
          method: "POST",
          headers: { "Content-Type": "application/json" },
          signal: activeAbort.signal,
          body: JSON.stringify({
            systemInstruction: { parts: [{ text: sys }] },
            generationConfig: {
              temperature: temp,
              maxOutputTokens
            },
            contents
          })
        });

        if (!resp.ok) {
          const errData = await resp.json().catch(() => ({}));
          throw new Error(errData.error?.message || `HTTP ${resp.status}`);
        }

        const reader = resp.body.getReader();
        const decoder = new TextDecoder("utf-8");
        let buf = "";

        while (true) {
          const { value, done } = await reader.read();
          if (done) break;
          buf += decoder.decode(value, { stream: true });

          const lines = buf.split("\n");
          buf = lines.pop() || "";

          for (const line of lines) {
            const tr = line.trim();
            if (!tr.startsWith("data:")) continue;
            const jsonPart = tr.slice(5).trim();
            if (!jsonPart || jsonPart === "[DONE]") continue;
            try {
              const parsed = JSON.parse(jsonPart);
              const piece = parsed.candidates?.[0]?.content?.parts?.[0]?.text || "";
              if (piece) {
                accumulated += piece;
                renderMarkdown(targetBody, accumulated);
                streamViewport.scrollTop = streamViewport.scrollHeight;
              }
            } catch (_) {}
          }
        }

        if (!accumulated) accumulated = "Yanıt alınamadı.";
        renderMarkdown(targetBody, accumulated);

        sessionObj.messages.push({
          role: "model",
          text: accumulated,
          time: placeholder.time
        });
        persistSessions();
      } catch (err) {
        if (err.name === "AbortError") {
          const stopped = accumulated ? `${accumulated}\n\n*(Yanıt durduruldu.)*` : "*(Yanıt durduruldu.)*";
          renderMarkdown(targetBody, stopped);
          if (accumulated) {
            sessionObj.messages.push({ role: "model", text: stopped, time: placeholder.time });
            persistSessions();
          }
        } else {
          renderMarkdown(targetBody, `**Hata:** ${err.message}`);
        }
      } finally {
        setStreamMode(false);
        activeAbort = null;
        refreshTelemetry();
      }
    }

    function exportJsonBackup() {
      const blob = new Blob([JSON.stringify(sessions, null, 2)], { type: "application/json" });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = "lcx-ultimate-yedek.json";
      a.click();
    }

    function importJsonBackup(e) {
      const file = e.target.files?.[0];
      if (!file) return;
      const reader = new FileReader();
      reader.onload = () => {
        try {
          const parsed = JSON.parse(reader.result);
          if (Array.isArray(parsed)) {
            sessions = parsed;
            persistSessions();
            createSession();
          }
        } catch (_) {
          alert("Geçersiz JSON yedeği.");
        }
      };
      reader.readAsText(file);
      e.target.value = "";
    }

    function downloadSession(ext) {
      const s = sessions.find(x => x.id === currentSessionId);
      if (!s) return;
      const content = s.messages
        .map(m => `[${m.role === "user" ? "Sen" : "LCX"} - ${m.time || ""}]\n${m.text}`)
        .join("\n\n----------------------------------------\n\n");
      const mime = ext === "md" ? "text/markdown;charset=utf-8" : "text/plain;charset=utf-8";
      const blob = new Blob([content], { type: mime });
      const a = document.createElement("a");
      a.href = URL.createObjectURL(blob);
      a.download = `${s.title.replace(/[^a-zA-Z0-9ğüşıöçĞÜŞİÖÇ_-]/g, "_")}.${ext}`;
      a.click();
    }

    boot();
  </script>
</body>
</html>
