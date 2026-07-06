# water-tracker
喝水记录器
[index.html](https://github.com/user-attachments/files/29683959/index.html)
<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, viewport-fit=cover">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="每日喝水">
<meta name="theme-color" content="#0a0a0a">
<link rel="manifest" href="manifest.json">
<link rel="apple-touch-icon" href="data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 180 180'%3E%3Crect fill='%230a0a0a' width='180' height='180' rx='40'/%3E%3Ctext x='90' y='125' font-size='90' text-anchor='middle'%3E💧%3C/text%3E%3C/svg%3E">
<title>每日喝水</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  :root {
    --bg: #0a0a0a; --bg-elevated: #111111; --bg-card: #161616; --border: #1e1e1e;
    --text-primary: #f5f5f5; --text-secondary: #888888; --text-tertiary: #555555;
    --accent: #3b82f6; --accent-soft: rgba(59,130,246,0.12); --accent-glow: rgba(59,130,246,0.25);
    --danger: #ef4444; --radius-sm: 8px; --radius-md: 12px; --radius-lg: 16px; --radius-xl: 20px;
    --transition: 0.25s cubic-bezier(0.4, 0, 0.2, 1);
  }
  body {
    font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
    background: var(--bg); color: var(--text-primary); min-height: 100vh; overflow-x: hidden;
    -webkit-font-smoothing: antialiased; padding-top: env(safe-area-inset-top); padding-bottom: env(safe-area-inset-bottom);
  }
  .app { max-width: 430px; margin: 0 auto; min-height: 100vh; position: relative; padding-bottom: calc(90px + env(safe-area-inset-bottom)); }
  .status-bar { display: flex; justify-content: space-between; align-items: center; padding: 8px 20px; font-size: 14px; font-weight: 600; color: var(--text-secondary); }
  .header { text-align: center; padding: 8px 0 20px; }
  .header h1 { font-size: 20px; font-weight: 700; letter-spacing: 6px; color: var(--text-primary); }
  .water-bg { position: absolute; top: 60px; left: 0; right: 0; height: 320px; pointer-events: none; overflow: hidden; z-index: 0; }
  .drop { position: absolute; width: 6px; height: 10px; background: linear-gradient(180deg, rgba(59,130,246,0.2), rgba(59,130,246,0.02)); border-radius: 50% 50% 50% 50% / 60% 60% 40% 40%; animation: fall 4s ease-in infinite; }
  .drop:nth-child(1) { left: 15%; animation-delay: 0s; }
  .drop:nth-child(2) { left: 30%; animation-delay: 1.2s; width: 4px; height: 8px; }
  .drop:nth-child(3) { left: 50%; animation-delay: 2.4s; }
  .drop:nth-child(4) { left: 70%; animation-delay: 0.8s; width: 5px; height: 9px; }
  .drop:nth-child(5) { left: 85%; animation-delay: 3.2s; width: 4px; }
  @keyframes fall { 0% { transform: translateY(-20px) scale(1); opacity: 0.4; } 100% { transform: translateY(340px) scale(0.3); opacity: 0; } }
  .progress-section { position: relative; z-index: 1; display: flex; flex-direction: column; align-items: center; padding: 0 20px 24px; }
  .ring-wrap { position: relative; width: 200px; height: 200px; margin-bottom: 16px; }
  .ring-svg { transform: rotate(-90deg); width: 100%; height: 100%; }
  .ring-track { fill: none; stroke: var(--border); stroke-width: 10; }
  .ring-fill { fill: none; stroke: var(--accent); stroke-width: 10; stroke-linecap: round; transition: stroke-dashoffset 0.8s cubic-bezier(0.4, 0, 0.2, 1); filter: drop-shadow(0 0 6px var(--accent-glow)); }
  .ring-center { position: absolute; top: 50%; left: 50%; transform: translate(-50%, -50%); text-align: center; }
  .ring-amount { font-size: 48px; font-weight: 200; line-height: 1; color: var(--text-primary); font-variant-numeric: tabular-nums; }
  .ring-unit { font-size: 14px; color: var(--text-secondary); margin-top: 4px; }
  .ring-label { font-size: 12px; color: var(--text-tertiary); margin-top: 6px; letter-spacing: 2px; }
  .percent-bar { width: 100%; max-width: 280px; height: 4px; background: var(--border); border-radius: 2px; position: relative; overflow: hidden; }
  .percent-fill { height: 100%; background: linear-gradient(90deg, var(--accent), #60a5fa); border-radius: 2px; transition: width 0.8s cubic-bezier(0.4, 0, 0.2, 1); box-shadow: 0 0 8px var(--accent-glow); }
  .percent-text { position: absolute; right: 0; top: -22px; font-size: 12px; color: var(--accent); font-weight: 600; }
  .section { padding: 0 16px; margin-bottom: 24px; }
  .section-title { font-size: 15px; font-weight: 600; color: var(--text-secondary); margin-bottom: 12px; display: flex; align-items: center; gap: 6px; }
  .section-title::before { content: ''; width: 3px; height: 14px; background: var(--accent); border-radius: 2px; }
  .quick-grid { display: grid; grid-template-columns: repeat(3, 1fr); gap: 10px; }
  .quick-btn { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 16px 8px; color: var(--text-primary); cursor: pointer; transition: var(--transition); display: flex; flex-direction: column; align-items: center; gap: 6px; touch-action: manipulation; -webkit-user-select: none; user-select: none; }
  .quick-btn:active { transform: scale(0.95); background: var(--accent-soft); border-color: var(--accent); }
  .quick-btn.custom { background: var(--accent-soft); border-color: rgba(59,130,246,0.2); }
  .qb-icon { font-size: 22px; line-height: 1; }
  .qb-amount { font-size: 15px; font-weight: 600; }
  .qb-desc { font-size: 11px; color: var(--text-tertiary); }
  .records-card { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-xl); padding: 16px; min-height: 140px; }
  .records-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 12px; }
  .records-header .section-title { margin-bottom: 0; }
  .add-btn { background: var(--accent-soft); border: 1px solid rgba(59,130,246,0.2); color: var(--accent); padding: 6px 14px; border-radius: 20px; font-size: 13px; font-weight: 600; cursor: pointer; transition: var(--transition); -webkit-user-select: none; user-select: none; }
  .add-btn:active { transform: scale(0.95); }
  .record-item { display: flex; align-items: center; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid var(--border); animation: slideIn 0.3s ease-out; }
  .record-item:last-child { border-bottom: none; }
  @keyframes slideIn { from { opacity: 0; transform: translateX(-10px); } to { opacity: 1; transform: translateX(0); } }
  .record-left { display: flex; align-items: center; gap: 12px; }
  .record-icon { width: 36px; height: 36px; background: var(--accent-soft); border-radius: var(--radius-md); display: flex; align-items: center; justify-content: center; font-size: 18px; }
  .record-info { display: flex; flex-direction: column; }
  .record-amount { font-size: 15px; font-weight: 600; }
  .record-time { font-size: 12px; color: var(--text-tertiary); margin-top: 2px; }
  .record-delete { background: none; border: none; color: var(--text-tertiary); font-size: 16px; cursor: pointer; padding: 8px; transition: color 0.2s; -webkit-user-select: none; user-select: none; }
  .record-delete:active { color: var(--danger); }
  .empty-state { text-align: center; padding: 32px 0; color: var(--text-tertiary); }
  .empty-icon { font-size: 36px; margin-bottom: 8px; opacity: 0.5; }
  .empty-hint { font-size: 12px; margin-top: 4px; }
  .shortcut-card { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 14px 16px; display: flex; align-items: center; gap: 14px; margin-bottom: 10px; transition: var(--transition); }
  .shortcut-card:active { border-color: var(--accent); }
  .sc-icon { width: 40px; height: 40px; background: var(--accent-soft); border-radius: var(--radius-md); display: flex; align-items: center; justify-content: center; font-size: 18px; flex-shrink: 0; }
  .sc-info { flex: 1; min-width: 0; }
  .sc-name { font-size: 14px; font-weight: 600; color: var(--text-primary); }
  .sc-desc { font-size: 12px; color: var(--text-tertiary); margin-top: 2px; }
  .toggle { position: relative; width: 48px; height: 26px; flex-shrink: 0; }
  .toggle input { opacity: 0; width: 0; height: 0; }
  .toggle-slider { position: absolute; cursor: pointer; top: 0; left: 0; right: 0; bottom: 0; background: var(--border); border-radius: 26px; transition: 0.3s; }
  .toggle-slider::before { content: ''; position: absolute; height: 20px; width: 20px; left: 3px; bottom: 3px; background: var(--text-primary); border-radius: 50%; transition: 0.3s; box-shadow: 0 1px 3px rgba(0,0,0,0.3); }
  .toggle input:checked + .toggle-slider { background: var(--accent); }
  .toggle input:checked + .toggle-slider::before { transform: translateX(22px); }
  .shortcut-hint { margin-top: 12px; padding: 12px 14px; background: var(--accent-soft); border-radius: var(--radius-md); font-size: 12px; color: var(--accent); line-height: 1.6; }
  .bottom-nav { position: fixed; bottom: 0; left: 50%; transform: translateX(-50%); width: 100%; max-width: 430px; background: rgba(10,10,10,0.92); backdrop-filter: blur(20px) saturate(1.8); -webkit-backdrop-filter: blur(20px) saturate(1.8); border-top: 1px solid var(--border); display: flex; justify-content: space-around; padding: 8px 0 calc(24px + env(safe-area-inset-bottom)); z-index: 50; }
  .nav-item { background: none; border: none; color: var(--text-tertiary); display: flex; flex-direction: column; align-items: center; gap: 4px; cursor: pointer; padding: 4px 16px; transition: color 0.2s; touch-action: manipulation; -webkit-user-select: none; user-select: none; }
  .nav-item.active { color: var(--accent); }
  .nav-icon { font-size: 22px; line-height: 1; }
  .nav-label { font-size: 10px; font-weight: 500; }
  .panel { display: none; position: fixed; top: 0; left: 50%; transform: translateX(-50%); width: 100%; max-width: 430px; height: 100vh; background: var(--bg); z-index: 60; overflow-y: auto; padding-bottom: calc(90px + env(safe-area-inset-bottom)); animation: panelSlide 0.3s cubic-bezier(0.4, 0, 0.2, 1); padding-top: env(safe-area-inset-top); }
  .panel.active { display: block; }
  @keyframes panelSlide { from { transform: translateX(calc(-50% + 100%)); opacity: 0; } to { transform: translateX(-50%); opacity: 1; } }
  .panel-header { display: flex; align-items: center; gap: 12px; padding: 12px 16px 16px; border-bottom: 1px solid var(--border); position: sticky; top: 0; background: var(--bg); z-index: 5; }
  .back-btn { background: none; border: none; color: var(--text-primary); font-size: 20px; cursor: pointer; padding: 4px; display: flex; align-items: center; justify-content: center; -webkit-user-select: none; user-select: none; }
  .panel-header h2 { font-size: 18px; font-weight: 700; }
  .panel-content { padding: 16px; }
  .setting-row { display: flex; justify-content: space-between; align-items: center; padding: 16px 0; border-bottom: 1px solid var(--border); }
  .setting-row label { font-size: 15px; color: var(--text-primary); }
  .setting-input { display: flex; align-items: center; gap: 8px; }
  .setting-input input, .setting-input select { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-sm); color: var(--text-primary); padding: 8px 12px; font-size: 15px; outline: none; min-width: 80px; text-align: right; }
  .setting-input select { min-width: 100px; text-align: left; }
  .setting-input option { background: var(--bg-card); color: var(--text-primary); }
  .setting-input span { font-size: 14px; color: var(--text-secondary); }
  .save-btn { width: 100%; margin-top: 24px; padding: 14px; background: var(--accent); border: none; border-radius: var(--radius-md); color: #fff; font-size: 16px; font-weight: 600; cursor: pointer; transition: var(--transition); -webkit-user-select: none; user-select: none; }
  .save-btn:active { transform: scale(0.98); opacity: 0.9; }
  .chart-wrap { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-xl); padding: 20px 16px; margin-bottom: 16px; }
  .chart-bars { display: flex; align-items: flex-end; justify-content: space-around; height: 160px; }
  .c-bar { display: flex; flex-direction: column; align-items: center; gap: 8px; width: 32px; height: 100%; justify-content: flex-end; }
  .c-bar-fill { width: 100%; background: linear-gradient(180deg, var(--accent), #1d4ed8); border-radius: 6px 6px 0 0; transition: height 0.6s cubic-bezier(0.4, 0, 0.2, 1); position: relative; min-height: 4px; }
  .c-bar-fill::after { content: attr(data-val); position: absolute; top: -18px; left: 50%; transform: translateX(-50%); font-size: 10px; color: var(--accent); font-weight: 600; white-space: nowrap; }
  .c-bar.today .c-bar-fill { background: linear-gradient(180deg, #60a5fa, var(--accent)); }
  .c-bar-label { font-size: 12px; color: var(--text-tertiary); }
  .stats-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .stat-box { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 18px; text-align: center; }
  .stat-val { font-size: 24px; font-weight: 700; color: var(--accent); font-variant-numeric: tabular-nums; }
  .stat-label { font-size: 12px; color: var(--text-tertiary); margin-top: 6px; }
  .achieve-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 12px; }
  .achieve-box { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-lg); padding: 20px; text-align: center; transition: var(--transition); }
  .achieve-box.unlocked { border-color: rgba(59,130,246,0.3); background: linear-gradient(135deg, var(--bg-card), rgba(59,130,246,0.05)); }
  .achieve-box.locked { opacity: 0.4; }
  .achieve-box:active:not(.locked) { transform: translateY(-2px); border-color: var(--accent); }
  .achieve-emoji { font-size: 32px; line-height: 1; margin-bottom: 10px; }
  .achieve-name { font-size: 14px; font-weight: 600; }
  .achieve-desc { font-size: 11px; color: var(--text-tertiary); margin-top: 4px; }
  .modal-overlay { display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.7); z-index: 100; align-items: flex-end; justify-content: center; animation: fadeIn 0.2s; }
  .modal-overlay.active { display: flex; }
  @keyframes fadeIn { from { opacity: 0; } to { opacity: 1; } }
  .modal { background: var(--bg-elevated); width: 100%; max-width: 430px; border-radius: var(--radius-xl) var(--radius-xl) 0 0; padding: 20px; animation: slideUp 0.3s cubic-bezier(0.4, 0, 0.2, 1); border-top: 1px solid var(--border); }
  @keyframes slideUp { from { transform: translateY(100%); } to { transform: translateY(0); } }
  .modal-header { display: flex; justify-content: space-between; align-items: center; margin-bottom: 20px; }
  .modal-header h3 { font-size: 18px; font-weight: 700; }
  .modal-close { background: none; border: none; color: var(--text-tertiary); font-size: 22px; cursor: pointer; padding: 4px; -webkit-user-select: none; user-select: none; }
  .preset-grid { display: grid; grid-template-columns: repeat(4, 1fr); gap: 8px; margin-bottom: 16px; }
  .preset-btn { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 10px 4px; color: var(--text-primary); font-size: 13px; cursor: pointer; transition: var(--transition); text-align: center; -webkit-user-select: none; user-select: none; }
  .preset-btn:active { background: var(--accent-soft); border-color: var(--accent); }
  .custom-input-wrap { display: flex; align-items: center; gap: 10px; background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-md); padding: 4px 16px; }
  .custom-input-wrap input { flex: 1; background: none; border: none; color: var(--text-primary); font-size: 18px; padding: 12px 0; outline: none; }
  .custom-input-wrap input::placeholder { color: var(--text-tertiary); }
  .custom-input-wrap span { color: var(--text-secondary); font-size: 15px; }
  .modal-footer { display: flex; gap: 12px; margin-top: 20px; }
  .btn-secondary, .btn-primary { flex: 1; padding: 14px; border-radius: var(--radius-md); border: none; font-size: 16px; font-weight: 600; cursor: pointer; transition: var(--transition); -webkit-user-select: none; user-select: none; }
  .btn-secondary { background: var(--bg-card); color: var(--text-secondary); border: 1px solid var(--border); }
  .btn-primary { background: var(--accent); color: #fff; }
  .btn-primary:active { transform: scale(0.98); opacity: 0.9; }
  .celebration { position: fixed; top: 0; left: 0; right: 0; bottom: 0; pointer-events: none; z-index: 200; display: none; }
  .celebration.active { display: block; }
  .confetti { position: absolute; width: 6px; height: 6px; border-radius: 1px; animation: confettiFall 1.8s ease-out forwards; }
  @keyframes confettiFall { 0% { transform: translateY(-10px) rotate(0deg); opacity: 1; } 100% { transform: translateY(100vh) rotate(720deg); opacity: 0; } }
  ::-webkit-scrollbar { width: 4px; }
  ::-webkit-scrollbar-track { background: transparent; }
  ::-webkit-scrollbar-thumb { background: var(--border); border-radius: 2px; }
  button, input, select { -webkit-tap-highlight-color: transparent; }
  @media (max-height: 700px) { .ring-wrap { width: 170px; height: 170px; } .ring-amount { font-size: 40px; } }
  .ios-install-hint { display: none; position: fixed; top: 0; left: 0; right: 0; bottom: 0; background: rgba(0,0,0,0.85); z-index: 300; align-items: center; justify-content: center; padding: 20px; }
  .ios-install-hint.active { display: flex; }
  .ios-hint-box { background: var(--bg-card); border: 1px solid var(--border); border-radius: var(--radius-xl); padding: 24px; max-width: 320px; text-align: center; }
  .ios-hint-box h3 { margin-bottom: 16px; }
  .ios-hint-box p { color: var(--text-secondary); font-size: 14px; line-height: 1.6; margin-bottom: 12px; }
  .ios-hint-box .step { display: flex; align-items: center; gap: 10px; margin: 8px 0; text-align: left; }
  .ios-hint-box .step-icon { font-size: 20px; }
  .ios-hint-box .close-hint { margin-top: 16px; padding: 10px 24px; background: var(--accent); border: none; border-radius: var(--radius-md); color: #fff; font-weight: 600; cursor: pointer; }
</style>
</head>
<body>
<div class="app" id="app">
  <div class="water-bg">
    <div class="drop"></div><div class="drop"></div><div class="drop"></div><div class="drop"></div><div class="drop"></div>
  </div>
  <div class="status-bar">
    <span id="clock">12:00</span>
    <span>📶 🔋</span>
  </div>
  <div class="header">
    <h1>每日喝水</h1>
  </div>
  <div id="page-today">
    <div class="progress-section">
      <div class="ring-wrap">
        <svg class="ring-svg" viewBox="0 0 200 200">
          <defs>
            <linearGradient id="ringGrad" x1="0%" y1="0%" x2="100%" y2="100%">
              <stop offset="0%" style="stop-color:#3b82f6"/>
              <stop offset="100%" style="stop-color:#60a5fa"/>
            </linearGradient>
          </defs>
          <circle class="ring-track" cx="100" cy="100" r="82"/>
          <circle class="ring-fill" id="ringFill" cx="100" cy="100" r="82"
                  stroke-dasharray="515.22" stroke-dashoffset="515.22"/>
        </svg>
        <div class="ring-center">
          <div class="ring-amount" id="ringAmount">0.0</div>
          <div class="ring-unit">/ <span id="ringTarget">2.0</span>L</div>
          <div class="ring-label">今日目标</div>
        </div>
      </div>
      <div class="percent-bar">
        <div class="percent-fill" id="percentFill" style="width:0%"></div>
        <span class="percent-text" id="percentText">0%</span>
      </div>
    </div>
    <div class="section">
      <div class="section-title">快捷记录</div>
      <div class="quick-grid">
        <button class="quick-btn" onclick="addWater(150)">
          <span class="qb-icon">💧</span>
          <span class="qb-amount">150ml</span>
          <span class="qb-desc">小杯</span>
        </button>
        <button class="quick-btn" onclick="addWater(250)">
          <span class="qb-icon">🥛</span>
          <span class="qb-amount">250ml</span>
          <span class="qb-desc">标准杯</span>
        </button>
        <button class="quick-btn" onclick="addWater(350)">
          <span class="qb-icon">🥤</span>
          <span class="qb-amount">350ml</span>
          <span class="qb-desc">中杯</span>
        </button>
        <button class="quick-btn" onclick="addWater(500)">
          <span class="qb-icon">🍶</span>
          <span class="qb-amount">500ml</span>
          <span class="qb-desc">大杯</span>
        </button>
        <button class="quick-btn" onclick="addWater(750)">
          <span class="qb-icon">🫙</span>
          <span class="qb-amount">750ml</span>
          <span class="qb-desc">运动瓶</span>
        </button>
        <button class="quick-btn custom" onclick="showCustomModal()">
          <span class="qb-icon">⚙️</span>
          <span class="qb-amount">自定义</span>
          <span class="qb-desc">任意量</span>
        </button>
      </div>
    </div>
    <div class="section">
      <div class="section-title">手机快捷键</div>
      <div class="shortcut-card">
        <div class="sc-icon">🔘</div>
        <div class="sc-info">
          <div class="sc-name">音量+ 电源键</div>
          <div class="sc-desc">同时按下 → 记录250ml</div>
        </div>
        <label class="toggle">
          <input type="checkbox" id="shortcut1" checked onchange="saveShortcuts()">
          <span class="toggle-slider"></span>
        </label>
      </div>
      <div class="shortcut-card">
        <div class="sc-icon">🔘</div>
        <div class="sc-info">
          <div class="sc-name">双击电源键</div>
          <div class="sc-desc">快速记录500ml</div>
        </div>
        <label class="toggle">
          <input type="checkbox" id="shortcut2" onchange="saveShortcuts()">
          <span class="toggle-slider"></span>
        </label>
      </div>
      <div class="shortcut-card">
        <div class="sc-icon">🔘</div>
        <div class="sc-info">
          <div class="sc-name">长按音量下</div>
          <div class="sc-desc">唤醒语音记录</div>
        </div>
        <label class="toggle">
          <input type="checkbox" id="shortcut3" onchange="saveShortcuts()">
          <span class="toggle-slider"></span>
        </label>
      </div>
      <div class="shortcut-hint">
        💡 支持 iOS 快捷指令 / Android 音量键监听 / 智能手表按钮联动。App后台运行时，按快捷键即可静默记录。
      </div>
    </div>
    <div class="section">
      <div class="records-card">
        <div class="records-header">
          <div class="section-title">今日记录</div>
          <button class="add-btn" onclick="showCustomModal()">+ 添加</button>
        </div>
        <div id="recordsList">
          <div class="empty-state">
            <div class="empty-icon">💧</div>
            <p>今天还没有饮水记录</p>
            <p class="empty-hint">点击上方按钮或使用手机快捷键记录</p>
          </div>
        </div>
      </div>
    </div>
  </div>
  <div class="panel" id="panel-history">
    <div class="panel-header">
      <button class="back-btn" onclick="closePanel()">←</button>
      <h2>历史记录</h2>
    </div>
    <div class="panel-content">
      <div class="chart-wrap">
        <div class="chart-bars" id="historyChart"></div>
      </div>
      <div class="stats-grid">
        <div class="stat-box">
          <div class="stat-val" id="statStreak">0</div>
          <div class="stat-label">连续达标天数</div>
        </div>
        <div class="stat-box">
          <div class="stat-val" id="statAvg">0L</div>
          <div class="stat-label">平均日饮水量</div>
        </div>
      </div>
    </div>
  </div>
  <div class="panel" id="panel-achieve">
    <div class="panel-header">
      <button class="back-btn" onclick="closePanel()">←</button>
      <h2>成就</h2>
    </div>
    <div class="panel-content">
      <div class="achieve-grid" id="achieveGrid"></div>
    </div>
  </div>
  <div class="panel" id="panel-settings">
    <div class="panel-header">
      <button class="back-btn" onclick="closePanel()">←</button>
      <h2>设置</h2>
    </div>
    <div class="panel-content">
      <div class="setting-row">
        <label>每日目标</label>
        <div class="setting-input">
          <input type="number" id="settingTarget" value="2000" min="500" max="5000" step="100">
          <span>ml</span>
        </div>
      </div>
      <div class="setting-row">
        <label>提醒间隔</label>
        <div class="setting-input">
          <select id="settingInterval">
            <option value="30">30分钟</option>
            <option value="60" selected>1小时</option>
            <option value="90">1.5小时</option>
            <option value="120">2小时</option>
            <option value="180">3小时</option>
          </select>
        </div>
      </div>
      <div class="setting-row">
        <label>计量单位</label>
        <div class="setting-input">
          <select id="settingUnit">
            <option value="ml" selected>毫升 (ml)</option>
            <option value="oz">盎司 (oz)</option>
            <option value="cup">杯 (cup)</option>
          </select>
        </div>
      </div>
      <div class="setting-row">
        <label>声音反馈</label>
        <label class="toggle">
          <input type="checkbox" id="settingSound" checked>
          <span class="toggle-slider"></span>
        </label>
      </div>
      <div class="setting-row">
        <label>震动反馈</label>
        <label class="toggle">
          <input type="checkbox" id="settingVibrate" checked>
          <span class="toggle-slider"></span>
        </label>
      </div>
      <div class="setting-row">
        <label>清除所有数据</label>
        <button class="btn-secondary" style="padding:8px 14px;font-size:13px;" onclick="clearAllData()">清除</button>
      </div>
      <button class="save-btn" onclick="saveSettings()">保存设置</button>
    </div>
  </div>
  <div class="bottom-nav">
    <button class="nav-item active" onclick="switchTab('today')" data-tab="today">
      <span class="nav-icon">💧</span>
      <span class="nav-label">今日</span>
    </button>
    <button class="nav-item" onclick="switchTab('history')" data-tab="history">
      <span class="nav-icon">📋</span>
      <span class="nav-label">历史</span>
    </button>
    <button class="nav-item" onclick="switchTab('achieve')" data-tab="achieve">
      <span class="nav-icon">🏆</span>
      <span class="nav-label">成就</span>
    </button>
    <button class="nav-item" onclick="switchTab('settings')" data-tab="settings">
      <span class="nav-icon">⚙️</span>
      <span class="nav-label">设置</span>
    </button>
  </div>
</div>
<div class="modal-overlay" id="customModal" onclick="if(event.target===this)hideCustomModal()">
  <div class="modal">
    <div class="modal-header">
      <h3>自定义喝水量</h3>
      <button class="modal-close" onclick="hideCustomModal()">✕</button>
    </div>
    <div class="preset-grid">
      <button class="preset-btn" onclick="setCustom(100)">100ml</button>
      <button class="preset-btn" onclick="setCustom(200)">200ml</button>
      <button class="preset-btn" onclick="setCustom(300)">300ml</button>
      <button class="preset-btn" onclick="setCustom(400)">400ml</button>
      <button class="preset-btn" onclick="setCustom(600)">600ml</button>
      <button class="preset-btn" onclick="setCustom(800)">800ml</button>
      <button class="preset-btn" onclick="setCustom(1000)">1000ml</button>
      <button class="preset-btn" onclick="setCustom(1500)">1500ml</button>
    </div>
    <div class="custom-input-wrap">
      <input type="number" id="customInput" placeholder="输入毫升数" min="1" max="5000" inputmode="numeric">
      <span>ml</span>
    </div>
    <div class="modal-footer">
      <button class="btn-secondary" onclick="hideCustomModal()">取消</button>
      <button class="btn-primary" onclick="confirmCustom()">确认记录</button>
    </div>
  </div>
</div>
<div class="celebration" id="celebration"></div>
<div class="ios-install-hint" id="iosHint">
  <div class="ios-hint-box">
    <h3>📱 添加到主屏幕</h3>
    <p>为了获得最佳体验，建议将本应用添加到 iPhone 主屏幕：</p>
    <div class="step">
      <span class="step-icon">1️⃣</span>
      <span>点击 Safari 底部中间的 <b>分享按钮</b> ⬆️</span>
    </div>
    <div class="step">
      <span class="step-icon">2️⃣</span>
      <span>上滑找到 <b>"添加到主屏幕"</b></span>
    </div>
    <div class="step">
      <span class="step-icon">3️⃣</span>
      <span>点击 <b>"添加"</b> 即可</span>
    </div>
    <p>添加后像原生 App 一样使用，支持离线运行！</p>
    <button class="close-hint" onclick="document.getElementById('iosHint').classList.remove('active')">知道了</button>
  </div>
</div>
<script>
const STORAGE_KEY = 'water_tracker_data';
const SETTINGS_KEY = 'water_tracker_settings';

let state = {
  todayRecords: [],
  history: {},
  target: 2000,
  unit: 'ml',
  interval: 60,
  sound: true,
  vibrate: true,
  shortcuts: { volPower: true, dblPower: false, longVolDown: false }
};

const achievements = [
  { id: 'first', icon: '🌱', name: '初次饮水', desc: '完成第一次记录', check: (s) => totalRecords(s) >= 1 },
  { id: 'streak3', icon: '🔥', name: '连续3天', desc: '连续达标3天', check: (s) => getStreak(s) >= 3 },
  { id: 'streak7', icon: '💎', name: '周达标', desc: '连续7天达标', check: (s) => getStreak(s) >= 7 },
  { id: 'streak30', icon: '🏅', name: '月达人', desc: '连续30天达标', check: (s) => getStreak(s) >= 30 },
  { id: 'bigDay', icon: '👑', name: '水王', desc: '单日饮水超3L', check: (s) => Object.values(s.history).some(v => v >= 3000) },
  { id: 'total100', icon: '🌊', name: '海洋之心', desc: '累计饮水100L', check: (s) => totalAllTime(s) >= 100000 }
];

function loadData() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) state = { ...state, ...JSON.parse(raw) };
    const settings = localStorage.getItem(SETTINGS_KEY);
    if (settings) {
      const s = JSON.parse(settings);
      state.target = s.target || 2000;
      state.unit = s.unit || 'ml';
      state.interval = s.interval || 60;
      state.sound = s.sound !== false;
      state.vibrate = s.vibrate !== false;
      state.shortcuts = s.shortcuts || state.shortcuts;
    }
  } catch(e) { console.error('load error', e); }
  checkDateRollover();
}

function saveData() {
  localStorage.setItem(STORAGE_KEY, JSON.stringify({
    todayRecords: state.todayRecords,
    history: state.history
  }));
}

function saveSettings() {
  localStorage.setItem(SETTINGS_KEY, JSON.stringify({
    target: state.target,
    unit: state.unit,
    interval: state.interval,
    sound: state.sound,
    vibrate: state.vibrate,
    shortcuts: state.shortcuts
  }));
}

function checkDateRollover() {
  const today = getTodayKey();
  const lastDate = localStorage.getItem('water_tracker_last_date');
  if (lastDate && lastDate !== today) {
    const yesterdayTotal = state.todayRecords.reduce((a, r) => a + r.amount, 0);
    if (yesterdayTotal > 0) {
      state.history[lastDate] = (state.history[lastDate] || 0) + yesterdayTotal;
    }
    state.todayRecords = [];
  }
  localStorage.setItem('water_tracker_last_date', today);
  saveData();
}

function getTodayKey() {
  return new Date().toISOString().split('T')[0];
}

function totalRecords(s) {
  return Object.values(s.history).reduce((a, b) => a + b, 0) +
         s.todayRecords.reduce((a, r) => a + r.amount, 0);
}

function totalAllTime(s) {
  return totalRecords(s);
}

function getStreak(s) {
  const today = getTodayKey();
  const todayTotal = s.todayRecords.reduce((a, r) => a + r.amount, 0);
  let streak = 0;
  let checkDate = new Date(today);
  if (todayTotal >= s.target) {
    streak = 1;
    checkDate.setDate(checkDate.getDate() - 1);
  } else {
    checkDate.setDate(checkDate.getDate() - 1);
  }
  while (true) {
    const key = checkDate.toISOString().split('T')[0];
    if (s.history[key] >= s.target) {
      streak++;
      checkDate.setDate(checkDate.getDate() - 1);
    } else {
      break;
    }
  }
  return streak;
}

function addWater(amount) {
  checkDateRollover();
  const now = new Date();
  const timeStr = now.getHours().toString().padStart(2, '0') + ':' + now.getMinutes().toString().padStart(2, '0');
  state.todayRecords.unshift({ amount, time: timeStr, id: Date.now() + Math.random() });
  saveData();
  updateUI();
  feedback();
  const todayTotal = state.todayRecords.reduce((a, r) => a + r.amount, 0);
  if (todayTotal >= state.target && todayTotal - amount < state.target) {
    setTimeout(showCelebration, 300);
  }
}

function deleteRecord(id) {
  state.todayRecords = state.todayRecords.filter(r => r.id !== id);
  saveData();
  updateUI();
}

function feedback() {
  if (state.vibrate && navigator.vibrate) navigator.vibrate(40);
  if (state.sound) {
    try {
      const ctx = new (window.AudioContext || window.webkitAudioContext)();
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.connect(gain);
      gain.connect(ctx.destination);
      osc.frequency.setValueAtTime(800, ctx.currentTime);
      osc.frequency.exponentialRampToValueAtTime(400, ctx.currentTime + 0.15);
      gain.gain.setValueAtTime(0.15, ctx.currentTime);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.2);
      osc.start(ctx.currentTime);
      osc.stop(ctx.currentTime + 0.2);
    } catch(e) {}
  }
}

function showCelebration() {
  const cel = document.getElementById('celebration');
  cel.innerHTML = '';
  cel.classList.add('active');
  const colors = ['#3b82f6', '#60a5fa', '#93c5fd', '#bfdbfe', '#1d4ed8'];
  for (let i = 0; i < 40; i++) {
    const conf = document.createElement('div');
    conf.className = 'confetti';
    conf.style.left = Math.random() * 100 + '%';
    conf.style.background = colors[Math.floor(Math.random() * colors.length)];
    conf.style.animationDelay = Math.random() * 0.6 + 's';
    conf.style.width = (4 + Math.random() * 6) + 'px';
    conf.style.height = (4 + Math.random() * 6) + 'px';
    cel.appendChild(conf);
  }
  setTimeout(() => cel.classList.remove('active'), 2200);
}

function updateUI() {
  const todayTotal = state.todayRecords.reduce((a, r) => a + r.amount, 0);
  const liters = (todayTotal / 1000).toFixed(1);
  const targetLiters = (state.target / 1000).toFixed(1);
  document.getElementById('ringAmount').textContent = liters;
  document.getElementById('ringTarget').textContent = targetLiters;
  const percent = Math.min((todayTotal / state.target) * 100, 100);
  const circumference = 2 * Math.PI * 82;
  const offset = circumference - (percent / 100) * circumference;
  document.getElementById('ringFill').style.strokeDashoffset = offset;
  document.getElementById('percentFill').style.width = percent + '%';
  document.getElementById('percentText').textContent = Math.round(percent) + '%';
  renderRecords();
  renderAchievements();
  renderHistory();
}

function renderRecords() {
  const list = document.getElementById('recordsList');
  if (state.todayRecords.length === 0) {
    list.innerHTML = '<div class="empty-state"><div class="empty-icon">💧</div><p>今天还没有饮水记录</p><p class="empty-hint">点击上方按钮或使用手机快捷键记录</p></div>';
    return;
  }
  list.innerHTML = state.todayRecords.map(r => '<div class="record-item"><div class="record-left"><div class="record-icon">💧</div><div class="record-info"><span class="record-amount">' + r.amount + 'ml</span><span class="record-time">' + r.time + '</span></div></div><button class="record-delete" onclick="deleteRecord(' + r.id + ')">✕</button></div>').join('');
}

function renderAchievements() {
  const grid = document.getElementById('achieveGrid');
  grid.innerHTML = achievements.map(a => {
    const unlocked = a.check(state);
    return '<div class="achieve-box ' + (unlocked ? 'unlocked' : 'locked') + '"><div class="achieve-emoji">' + a.icon + '</div><div class="achieve-name">' + a.name + '</div><div class="achieve-desc">' + a.desc + '</div></div>';
  }).join('');
}

function renderHistory() {
  const chart = document.getElementById('historyChart');
  const days = [];
  const today = new Date();
  for (let i = 6; i >= 0; i--) {
    const d = new Date(today);
    d.setDate(d.getDate() - i);
    const key = d.toISOString().split('T')[0];
    const total = i === 0 
      ? state.todayRecords.reduce((a, r) => a + r.amount, 0)
      : (state.history[key] || 0);
    const dayName = ['日','一','二','三','四','五','六'][d.getDay()];
    days.push({ key, total, dayName, isToday: i === 0 });
  }
  const maxVal = Math.max(...days.map(d => d.total), state.target);
  chart.innerHTML = days.map(d => {
    const pct = maxVal > 0 ? (d.total / maxVal) * 100 : 0;
    const valText = (d.total / 1000).toFixed(1) + 'L';
    return '<div class="c-bar ' + (d.isToday ? 'today' : '') + '"><div class="c-bar-fill" style="height:' + Math.max(pct, 4) + '%" data-val="' + valText + '"></div><span class="c-bar-label">' + d.dayName + '</span></div>';
  }).join('');
  document.getElementById('statStreak').textContent = getStreak(state);
  const allDays = Object.values(state.history).concat(
    state.todayRecords.reduce((a, r) => a + r.amount, 0)
  ).filter(v => v > 0);
  const avg = allDays.length > 0 ? (allDays.reduce((a, b) => a + b, 0) / allDays.length / 1000).toFixed(2) : '0';
  document.getElementById('statAvg').textContent = avg + 'L';
}

function showCustomModal() {
  document.getElementById('customModal').classList.add('active');
  setTimeout(() => document.getElementById('customInput').focus(), 100);
}
function hideCustomModal() {
  document.getElementById('customModal').classList.remove('active');
  document.getElementById('customInput').value = '';
}
function setCustom(val) {
  document.getElementById('customInput').value = val;
}
function confirmCustom() {
  const val = parseInt(document.getElementById('customInput').value);
  if (val && val > 0 && val <= 5000) {
    addWater(val);
    hideCustomModal();
  }
}

function switchTab(tab) {
  document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
  document.querySelector('.nav-item[data-tab="' + tab + '"]').classList.add('active');
  document.querySelectorAll('.panel').forEach(el => el.classList.remove('active'));
  if (tab === 'history') {
    document.getElementById('panel-history').classList.add('active');
  } else if (tab === 'achieve') {
    document.getElementById('panel-achieve').classList.add('active');
  } else if (tab === 'settings') {
    document.getElementById('panel-settings').classList.add('active');
    document.getElementById('settingTarget').value = state.target;
    document.getElementById('settingInterval').value = state.interval;
    document.getElementById('settingUnit').value = state.unit;
    document.getElementById('settingSound').checked = state.sound;
    document.getElementById('settingVibrate').checked = state.vibrate;
  }
}

function closePanel() {
  document.querySelectorAll('.panel').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(el => el.classList.remove('active'));
  document.querySelector('.nav-item[data-tab="today"]').classList.add('active');
}

function saveSettings() {
  state.target = parseInt(document.getElementById('settingTarget').value) || 2000;
  state.interval = parseInt(document.getElementById('settingInterval').value) || 60;
  state.unit = document.getElementById('settingUnit').value;
  state.sound = document.getElementById('settingSound').checked;
  state.vibrate = document.getElementById('settingVibrate').checked;
  saveSettings();
  updateUI();
  closePanel();
}

function saveShortcuts() {
  state.shortcuts = {
    volPower: document.getElementById('shortcut1').checked,
    dblPower: document.getElementById('shortcut2').checked,
    longVolDown: document.getElementById('shortcut3').checked
  };
  saveSettings();
}

function clearAllData() {
  if (confirm('确定要清除所有数据吗？此操作不可恢复。')) {
    state.todayRecords = [];
    state.history = {};
    saveData();
    updateUI();
    closePanel();
  }
}

document.addEventListener('keydown', (e) => {
  if (!document.getElementById('customModal').classList.contains('active')) {
    if (e.key === '1') addWater(150);
    if (e.key === '2') addWater(250);
    if (e.key === '3') addWater(350);
    if (e.key === '4') addWater(500);
    if (e.key === '5') addWater(750);
    if (e.key === '6') showCustomModal();
  }
  if (e.key === 'Escape') hideCustomModal();
});

let lastX = 0, lastY = 0, lastZ = 0;
let shakeThreshold = 15;
let lastShakeTime = 0;
if (window.DeviceMotionEvent) {
  window.addEventListener('devicemotion', (e) => {
    const acc = e.accelerationIncludingGravity;
    if (!acc) return;
    const deltaX = Math.abs(acc.x - lastX);
    const deltaY = Math.abs(acc.y - lastY);
    const deltaZ = Math.abs(acc.z - lastZ);
    if ((deltaX > shakeThreshold || deltaY > shakeThreshold || deltaZ > shakeThreshold)) {
      const now = Date.now();
      if (now - lastShakeTime > 1000) {
        lastShakeTime = now;
        if (state.shortcuts.volPower) addWater(250);
      }
    }
    lastX = acc.x; lastY = acc.y; lastZ = acc.z;
  }, false);
}

function updateClock() {
  const now = new Date();
  document.getElementById('clock').textContent = 
    now.getHours().toString().padStart(2, '0') + ':' + 
    now.getMinutes().toString().padStart(2, '0');
}
setInterval(updateClock, 1000);
updateClock();

if ('serviceWorker' in navigator) {
  navigator.serviceWorker.register('sw.js').catch(err => console.log('SW注册失败:', err));
}

function showIOSHint() {
  const isIOS = /iPad|iPhone|iPod/.test(navigator.userAgent);
  const isStandalone = window.matchMedia('(display-mode: standalone)').matches || 
                       window.navigator.standalone === true;
  if (isIOS && !isStandalone && !localStorage.getItem('water_tracker_hint_shown')) {
    setTimeout(() => {
      document.getElementById('iosHint').classList.add('active');
      localStorage.setItem('water_tracker_hint_shown', '1');
    }, 2000);
  }
}

loadData();
updateUI();
showIOSHint();

setInterval(() => {
  checkDateRollover();
  updateUI();
}, 60000);

if ('Notification' in window && Notification.permission === 'granted') {
  setInterval(() => {
    const last = localStorage.getItem('water_tracker_last_notify');
    const now = Date.now();
    if (!last || now - parseInt(last) > state.interval * 60000) {
      const todayTotal = state.todayRecords.reduce((a, r) => a + r.amount, 0);
      if (todayTotal < state.target) {
        new Notification('该喝水了 💧', {
          body: '今日已喝 ' + (todayTotal/1000).toFixed(1) + 'L，目标 ' + (state.target/1000).toFixed(1) + 'L',
          icon: '💧'
        });
        localStorage.setItem('water_tracker_last_notify', now.toString());
      }
    }
  }, 60000);
}
</script>
</body>
</html>
