<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no">
<title>QUORIDOR</title>
<style>
  @import url('https://fonts.googleapis.com/css2?family=Playfair+Display:wght@400;700;900&family=DM+Sans:wght@300;400;500;600&display=swap');

  :root {
    --bg: #f5f0e8;
    --bg2: #ede7d9;
    --board-bg: #c8a97e;
    --board-dark: #a07850;
    --board-light: #d4b896;
    --cell-bg: #e8d5bc;
    --cell-hover: #dfc9a8;
    --wood-dark: #6b4c2a;
    --wood-mid: #8b6340;
    --wood-light: #b8865a;
    --p1-color: #2c1810;
    --p1-accent: #8b2020;
    --p2-color: #1a1a2e;
    --p2-accent: #1a4a6b;
    --wall-color: #3d2410;
    --wall-preview-valid: rgba(61,36,16,0.6);
    --wall-preview-invalid: rgba(180,30,30,0.6);
    --text-dark: #2a1a0a;
    --text-mid: #5a3e28;
    --text-light: #8b7355;
    --cream: #faf6ef;
    --shadow: rgba(0,0,0,0.15);
    --panel-bg: #faf6ef;
    --border-color: #c8a97e;
    --gold: #b8933a;
    --valid-move: rgba(100,160,80,0.35);
  }

  * { box-sizing: border-box; margin: 0; padding: 0; -webkit-tap-highlight-color: transparent; }

  body {
    font-family: 'DM Sans', sans-serif;
    background: var(--bg);
    color: var(--text-dark);
    min-height: 100vh;
    overflow-x: hidden;
    user-select: none;
  }

  /* =================== MENU =================== */
  #menu-screen {
    position: fixed; inset: 0;
    background: linear-gradient(145deg, #2c1a0a 0%, #4a2e15 40%, #6b4020 70%, #3a2010 100%);
    display: flex; flex-direction: column; align-items: center; justify-content: center;
    z-index: 100; gap: 0;
  }

  .menu-bg-pattern {
    position: absolute; inset: 0; opacity: 0.05;
    background-image: repeating-linear-gradient(45deg, #fff 0, #fff 1px, transparent 0, transparent 50%);
    background-size: 20px 20px;
    pointer-events: none;
  }

  .menu-logo {
    font-family: 'Playfair Display', serif;
    font-size: clamp(52px, 14vw, 96px);
    font-weight: 900;
    color: #faf0dc;
    letter-spacing: 0.12em;
    text-shadow: 0 4px 24px rgba(0,0,0,0.4), 0 1px 0 #a0723a;
    animation: logoIn 0.8s cubic-bezier(0.2,0.8,0.3,1) both;
    position: relative; z-index: 1;
  }

  .menu-sub {
    font-family: 'DM Sans', sans-serif;
    font-size: clamp(11px, 3vw, 14px);
    color: #c8a96e;
    letter-spacing: 0.4em;
    text-transform: uppercase;
    margin-top: -8px;
    margin-bottom: 48px;
    animation: fadeUp 0.8s 0.2s both;
    position: relative; z-index: 1;
  }

  .menu-divider {
    width: 60px; height: 1px;
    background: linear-gradient(90deg, transparent, #c8a96e, transparent);
    margin: 0 auto 40px;
    position: relative; z-index: 1;
    animation: fadeUp 0.8s 0.3s both;
  }

  .menu-buttons {
    display: flex; flex-direction: column; gap: 14px;
    width: min(280px, 80vw);
    position: relative; z-index: 1;
    animation: fadeUp 0.8s 0.4s both;
  }

  .menu-btn {
    padding: 16px 24px;
    border: 1.5px solid rgba(200,169,110,0.4);
    border-radius: 8px;
    background: rgba(255,255,255,0.06);
    color: #faf0dc;
    font-family: 'DM Sans', sans-serif;
    font-size: 15px;
    font-weight: 500;
    letter-spacing: 0.08em;
    cursor: pointer;
    transition: all 0.25s;
    text-align: center;
    position: relative; overflow: hidden;
  }
  .menu-btn::before {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(200,169,110,0.15), transparent);
    opacity: 0; transition: opacity 0.25s;
  }
  .menu-btn:hover::before, .menu-btn:active::before { opacity: 1; }
  .menu-btn:active { transform: scale(0.97); }
  .menu-btn.primary {
    background: linear-gradient(135deg, #b8933a, #8b6b20);
    border-color: #d4af60;
    font-weight: 600;
    letter-spacing: 0.1em;
    box-shadow: 0 4px 20px rgba(184,147,58,0.3);
  }

  .menu-credit {
    position: absolute; bottom: 20px;
    font-size: 11px; color: rgba(200,169,110,0.5);
    letter-spacing: 0.2em;
    animation: fadeUp 0.8s 0.6s both;
    z-index: 1;
  }

  /* =================== GAME SCREEN =================== */
  #game-screen {
    display: none;
    flex-direction: column;
    align-items: center;
    min-height: 100vh;
    padding: 12px;
    gap: 10px;
  }

  .game-top-bar {
    width: 100%;
    max-width: 520px;
    display: flex;
    align-items: center;
    justify-content: space-between;
    padding: 8px 4px;
  }

  .game-title-small {
    font-family: 'Playfair Display', serif;
    font-size: 18px;
    font-weight: 700;
    color: var(--wood-dark);
    letter-spacing: 0.1em;
  }

  .top-controls {
    display: flex; gap: 8px;
  }

  .icon-btn {
    width: 36px; height: 36px;
    border-radius: 50%;
    border: 1.5px solid var(--border-color);
    background: var(--panel-bg);
    color: var(--text-mid);
    font-size: 14px;
    cursor: pointer;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.2s;
    box-shadow: 0 2px 8px var(--shadow);
  }
  .icon-btn:active { transform: scale(0.93); }

  /* =================== PLAYER PANELS =================== */
  .player-panels-wrapper {
    width: 100%;
    max-width: 520px;
    display: flex;
    flex-direction: column;
    gap: 8px;
  }

  .player-panel {
    background: var(--panel-bg);
    border-radius: 12px;
    padding: 10px 14px;
    border: 1.5px solid var(--border-color);
    box-shadow: 0 2px 12px var(--shadow);
    display: flex;
    align-items: center;
    gap: 10px;
    position: relative;
    overflow: hidden;
    transition: all 0.3s;
  }

  .player-panel.active {
    border-color: var(--gold);
    box-shadow: 0 2px 16px rgba(184,147,58,0.25);
  }

  /* p2-panel rotation — only in 2P mode, applied via JS */
  .player-panel.p2-rotated {
    transform: rotate(180deg);
  }

  .panel-active-indicator {
    position: absolute; left: 0; top: 0; bottom: 0;
    width: 4px; border-radius: 12px 0 0 12px;
    background: transparent;
    transition: background 0.3s;
  }
  .player-panel.active .panel-active-indicator {
    background: var(--gold);
  }
  .player-panel.p1.active .panel-active-indicator { background: var(--p1-accent); }
  .player-panel.p2.active .panel-active-indicator { background: var(--p2-accent); }

  .panel-avatar {
    width: 38px; height: 38px;
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 18px;
    flex-shrink: 0;
    transition: all 0.3s;
  }
  .p1 .panel-avatar { background: linear-gradient(135deg, #8b2020, #5a1010); color: #faf0dc; }
  .p2 .panel-avatar { background: linear-gradient(135deg, #1a4a6b, #0d2840); color: #faf0dc; }

  .panel-content { flex: 1; min-width: 0; }

  .panel-name {
    font-weight: 600; font-size: 13px;
    color: var(--text-dark);
    white-space: nowrap; overflow: hidden; text-overflow: ellipsis;
  }

  .panel-walls {
    font-size: 11px; color: var(--text-light);
    margin-top: 2px;
  }

  .wall-pips {
    display: inline-flex; gap: 2px; flex-wrap: wrap; margin-top: 4px;
  }

  .wall-pip {
    width: 10px; height: 4px;
    border-radius: 2px;
    background: var(--wall-color);
    opacity: 0.8;
    transition: opacity 0.3s;
  }
  .wall-pip.used { opacity: 0.15; }

  .panel-progress {
    display: flex; align-items: center; gap: 6px;
    margin-top: 4px;
  }

  .progress-bar {
    flex: 1; height: 4px;
    background: var(--bg2);
    border-radius: 4px;
    overflow: hidden;
  }

  .progress-fill {
    height: 100%; border-radius: 4px;
    transition: width 0.4s cubic-bezier(0.4,0,0.2,1);
  }
  .p1 .progress-fill { background: linear-gradient(90deg, #8b2020, #c43030); }
  .p2 .progress-fill { background: linear-gradient(90deg, #1a4a6b, #2a7ab0); }

  .progress-text {
    font-size: 10px; color: var(--text-light);
    min-width: 20px; text-align: right;
  }

  .panel-status {
    font-size: 10px;
    padding: 3px 8px;
    border-radius: 20px;
    font-weight: 600;
    letter-spacing: 0.05em;
    white-space: nowrap;
    flex-shrink: 0;
  }
  .status-active { background: rgba(184,147,58,0.15); color: var(--gold); }
  .status-wait { background: var(--bg2); color: var(--text-light); }

  /* =================== BOARD AREA =================== */
  #board-container {
    position: relative;
    touch-action: none;
    border-radius: 14px;
    overflow: visible;
  }

  #board-canvas {
    display: block;
    border-radius: 12px;
    box-shadow: 0 8px 40px rgba(0,0,0,0.25), 0 2px 8px rgba(0,0,0,0.1);
    cursor: pointer;
  }

  /* =================== ACTION BAR =================== */
  .action-bar {
    width: 100%;
    max-width: 520px;
    display: flex;
    gap: 10px;
    align-items: center;
  }

  .action-btn {
    flex: 1;
    padding: 13px 10px;
    border-radius: 10px;
    border: 1.5px solid var(--border-color);
    background: var(--panel-bg);
    font-family: 'DM Sans', sans-serif;
    font-size: 13px;
    font-weight: 600;
    color: var(--text-dark);
    cursor: pointer;
    transition: all 0.2s;
    display: flex; align-items: center; justify-content: center;
    gap: 6px;
    box-shadow: 0 2px 8px var(--shadow);
    letter-spacing: 0.03em;
  }
  .action-btn.active {
    background: var(--wood-dark);
    color: var(--cream);
    border-color: var(--wood-dark);
    box-shadow: 0 4px 16px rgba(61,36,16,0.3);
  }
  .action-btn:active { transform: scale(0.96); }
  .action-btn:disabled {
    opacity: 0.45; cursor: not-allowed;
  }

  /* =================== SIDE INFO =================== */
  .bottom-panel {
    width: 100%;
    max-width: 520px;
    background: var(--panel-bg);
    border-radius: 12px;
    border: 1.5px solid var(--border-color);
    box-shadow: 0 2px 12px var(--shadow);
    padding: 12px 14px;
    display: flex;
    gap: 10px;
    align-items: center;
    justify-content: space-between;
  }

  .score-section {
    display: flex; gap: 16px;
  }

  .score-item {
    text-align: center;
  }

  .score-num {
    font-family: 'Playfair Display', serif;
    font-size: 22px;
    font-weight: 700;
    color: var(--wood-dark);
    line-height: 1;
  }

  .score-label {
    font-size: 9px;
    color: var(--text-light);
    letter-spacing: 0.1em;
    text-transform: uppercase;
    margin-top: 2px;
  }

  .score-divider {
    width: 1px; background: var(--border-color);
    align-self: stretch;
  }

  .bottom-actions {
    display: flex; gap: 6px;
  }

  .small-btn {
    padding: 7px 10px;
    border-radius: 8px;
    border: 1.5px solid var(--border-color);
    background: var(--bg2);
    font-family: 'DM Sans', sans-serif;
    font-size: 11px;
    font-weight: 600;
    color: var(--text-mid);
    cursor: pointer;
    transition: all 0.2s;
    letter-spacing: 0.05em;
    white-space: nowrap;
  }
  .small-btn:active { transform: scale(0.95); }

  /* =================== MOVE LOG =================== */
  .move-log-section {
    width: 100%;
    max-width: 520px;
  }

  .move-log-title {
    font-size: 10px;
    font-weight: 600;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--text-light);
    margin-bottom: 6px;
    padding-left: 2px;
  }

  .move-log {
    background: var(--panel-bg);
    border: 1.5px solid var(--border-color);
    border-radius: 10px;
    padding: 8px 10px;
    max-height: 72px;
    overflow-y: auto;
    display: flex;
    flex-direction: column;
    gap: 3px;
  }

  .move-entry {
    font-size: 11px;
    color: var(--text-mid);
    display: flex; gap: 6px;
  }
  .move-entry .move-num { color: var(--text-light); min-width: 20px; }

  /* =================== OVERLAYS =================== */
  .overlay {
    position: fixed; inset: 0;
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(4px);
    display: flex; align-items: center; justify-content: center;
    z-index: 200;
    padding: 20px;
    opacity: 0; pointer-events: none;
    transition: opacity 0.3s;
  }
  .overlay.visible { opacity: 1; pointer-events: all; }

  .modal {
    background: var(--cream);
    border-radius: 18px;
    padding: 28px 24px;
    max-width: 360px;
    width: 100%;
    box-shadow: 0 20px 60px rgba(0,0,0,0.3);
    transform: scale(0.92) translateY(20px);
    transition: transform 0.3s cubic-bezier(0.2,0.8,0.3,1);
  }
  .overlay.visible .modal { transform: scale(1) translateY(0); }

  .modal-title {
    font-family: 'Playfair Display', serif;
    font-size: 24px;
    font-weight: 700;
    color: var(--wood-dark);
    margin-bottom: 8px;
  }

  .modal-sub {
    font-size: 13px;
    color: var(--text-light);
    margin-bottom: 20px;
    line-height: 1.5;
  }

  .modal-section-title {
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--gold);
    margin: 16px 0 8px;
  }

  .modal-text {
    font-size: 13px;
    color: var(--text-mid);
    line-height: 1.6;
    margin-bottom: 8px;
  }

  .modal-actions {
    display: flex; flex-direction: column; gap: 8px;
    margin-top: 20px;
  }

  .modal-btn {
    padding: 14px;
    border-radius: 10px;
    border: none;
    font-family: 'DM Sans', sans-serif;
    font-size: 14px;
    font-weight: 600;
    cursor: pointer;
    transition: all 0.2s;
    letter-spacing: 0.05em;
  }
  .modal-btn.primary {
    background: linear-gradient(135deg, var(--wood-dark), var(--wood-mid));
    color: var(--cream);
    box-shadow: 0 4px 16px rgba(61,36,16,0.25);
  }
  .modal-btn.secondary {
    background: var(--bg2);
    color: var(--text-mid);
    border: 1.5px solid var(--border-color);
  }
  .modal-btn:active { transform: scale(0.97); }

  /* WIN SCREEN */
  .win-celebration {
    text-align: center;
    padding: 10px 0;
  }
  .win-trophy { font-size: 56px; margin-bottom: 12px; animation: bounce 0.6s ease infinite alternate; }
  .win-player-name { font-family: 'Playfair Display', serif; font-size: 28px; font-weight: 700; color: var(--wood-dark); }
  .win-text { font-size: 14px; color: var(--text-light); margin-top: 6px; }

  /* SETTINGS */
  .settings-group {
    margin-bottom: 14px;
  }
  .settings-label {
    font-size: 11px; font-weight: 600; letter-spacing: 0.1em;
    text-transform: uppercase; color: var(--text-light); margin-bottom: 6px;
  }
  .settings-options {
    display: flex; gap: 6px; flex-wrap: wrap;
  }
  .settings-opt {
    padding: 7px 12px;
    border-radius: 20px;
    border: 1.5px solid var(--border-color);
    background: var(--bg2);
    font-size: 12px; font-weight: 500;
    color: var(--text-mid);
    cursor: pointer;
    transition: all 0.2s;
  }
  .settings-opt.selected {
    background: var(--wood-dark);
    color: var(--cream);
    border-color: var(--wood-dark);
  }

  /* TUTORIAL */
  .tutorial-step {
    background: var(--bg2);
    border-radius: 10px;
    padding: 12px;
    margin-bottom: 8px;
  }
  .tutorial-step-title {
    font-weight: 600; font-size: 13px;
    color: var(--wood-dark); margin-bottom: 4px;
    display: flex; align-items: center; gap: 6px;
  }
  .tutorial-step-text {
    font-size: 12px; color: var(--text-mid); line-height: 1.5;
  }

  /* =================== ANIMATIONS =================== */
  @keyframes logoIn {
    from { opacity: 0; transform: translateY(-30px) scale(0.9); }
    to { opacity: 1; transform: none; }
  }
  @keyframes fadeUp {
    from { opacity: 0; transform: translateY(20px); }
    to { opacity: 1; transform: none; }
  }
  @keyframes bounce {
    from { transform: translateY(0); }
    to { transform: translateY(-8px); }
  }
  @keyframes piecePop {
    0% { transform: scale(1); }
    50% { transform: scale(1.15); }
    100% { transform: scale(1); }
  }

  .scroll-thin::-webkit-scrollbar { width: 3px; }
  .scroll-thin::-webkit-scrollbar-track { background: transparent; }
  .scroll-thin::-webkit-scrollbar-thumb { background: var(--border-color); border-radius: 3px; }

  /* Action bar for P2 in 2P mode (top, rotated 180deg) */
  .action-bar-p2 {
    width: 100%;
    max-width: 520px;
    display: none;
    gap: 10px;
    align-items: center;
    transform: rotate(180deg);
  }
  .two-player-mode .action-bar-p2 {
    display: flex;
  }
  /* Hide default action bar in 2P mode when it's P2's turn - handled via JS */

  /* Mode indicator */
  .mode-badge {
    font-size: 10px;
    padding: 3px 8px;
    border-radius: 20px;
    background: rgba(107,76,42,0.1);
    color: var(--text-mid);
    letter-spacing: 0.08em;
    font-weight: 500;
  }
</style>
</head>
<body>

<!-- ============ MENU ============ -->
<div id="menu-screen">
  <div class="menu-bg-pattern"></div>
  <div class="menu-logo">QUORIDOR</div>
  <div class="menu-sub" data-i18n="menu_sub">The Classic Strategy Game</div>
  <div class="menu-divider"></div>
  <div class="menu-buttons">
    <button class="menu-btn primary" id="menu-btn-ai" onclick="showModeSelect('ai')">⚔ <span data-i18n="menu_play_ai">Play vs AI</span></button>
    <button class="menu-btn" id="menu-btn-friend" onclick="showModeSelect('friend')">👥 <span data-i18n="menu_play_friend">Play vs Friend</span></button>
    <button class="menu-btn" id="menu-btn-settings" onclick="openSettingsOverlay()">⚙ <span data-i18n="menu_settings">Settings</span></button>
  </div>
  <div class="menu-credit">Developed by NdraelDev</div>
</div>

<!-- ============ GAME SCREEN ============ -->
<div id="game-screen">
  <div class="game-top-bar">
    <div style="display:flex;align-items:center;gap:8px;">
      <span class="game-title-small">QUORIDOR</span>
      <span class="mode-badge" id="mode-badge">VS AI</span>
    </div>
    <div class="top-controls">
      <button class="icon-btn" onclick="toggleMute()" id="mute-btn" title="Mute">🔊</button>
      <button class="icon-btn" onclick="showMenu()" title="Menu">☰</button>
    </div>
  </div>

  <!-- P2 Panel (top) -->
  <div class="player-panels-wrapper" style="margin-bottom:4px;">
    <div class="player-panel p2" id="panel-p2">
      <div class="panel-active-indicator"></div>
      <div class="panel-avatar" id="avatar-p2">♟</div>
      <div class="panel-content" style="">
        <div style="display:flex;align-items:center;justify-content:space-between;">
          <div class="panel-name" id="name-p2">Player 2</div>
          <div class="panel-status" id="status-p2"></div>
        </div>
        <div class="wall-pips" id="walls-p2"></div>
        <div class="panel-progress">
          <div class="progress-bar"><div class="progress-fill p2" id="progress-p2" style="width:0%"></div></div>
          <div class="progress-text" id="prog-text-p2">0%</div>
        </div>
      </div>
    </div>
  </div>

  <!-- P2 Action Bar (top, only visible in 2P mode, rotated) -->
  <div class="action-bar-p2" id="action-bar-p2">
    <button class="action-btn" id="btn-move-p2" onclick="setMode('move')">
      ♟ <span data-i18n="btn_move">Move</span>
    </button>
    <button class="action-btn" id="btn-wall-p2" onclick="setMode('wall')">
      ▬ <span data-i18n="btn_wall">Place Wall</span>
    </button>
  </div>

  <!-- Board -->
  <div id="board-container">
    <canvas id="board-canvas"></canvas>
  </div>

  <!-- P1 Action Bar (bottom) -->
  <div class="action-bar" id="action-bar-p1">
    <button class="action-btn" id="btn-move" onclick="setMode('move')">
      ♟ <span data-i18n="btn_move">Move</span>
    </button>
    <button class="action-btn" id="btn-wall" onclick="setMode('wall')">
      ▬ <span data-i18n="btn_wall">Place Wall</span>
    </button>
  </div>

  <!-- P1 Panel (bottom, normal) -->
  <div class="player-panels-wrapper" style="margin-top:4px;">
    <div class="player-panel p1" id="panel-p1">
      <div class="panel-active-indicator"></div>
      <div class="panel-avatar" id="avatar-p1">♙</div>
      <div class="panel-content">
        <div style="display:flex;align-items:center;justify-content:space-between;">
          <div class="panel-name" id="name-p1">Player 1</div>
          <div class="panel-status" id="status-p1"></div>
        </div>
        <div class="wall-pips" id="walls-p1"></div>
        <div class="panel-progress">
          <div class="progress-bar"><div class="progress-fill p1"
