<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ГОД ОГНЕННОЙ КОЗЫ 2027 — Новогодняя коктейльная карта</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,500;0,600;0,700;1,400&family=Inter:wght@400;500;600;700&family=Playfair+Display:ital,wght@0,500;0,600;0,700;1,400&display=swap" rel="stylesheet" />
  <style>
    :root {
      --espresso-bg: #1a0a0d;
      --wine-deep: #3d111a;
      --ember-glow: rgba(194, 65, 36, 0.24);
      --obsidian-pine: #0e1412;
      --flame-gold: #e5a94c;
      --molten-copper: #d46a3e;
      --champagne: #f3e2be;
      --ivory: #faf3e6;
      --ink: #1c1210;
      --silver-warm: #cbbeb5;
      --border: rgba(229, 169, 76, 0.42);
      --crimson: #b82e46;
      --garnet: #9c2b43;
      --emerald-accent: #1d5b48;
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      -webkit-tap-highlight-color: transparent;
    }

    html, body {
      min-height: 100%;
      background-color: var(--espresso-bg);
      color: var(--ivory);
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      overflow-x: hidden;
    }

    body {
      padding: 20px 16px 180px;
      background-image:
        radial-gradient(circle at 20% 10%, rgba(194, 65, 36, 0.24), transparent 44%),
        radial-gradient(circle at 80% 15%, rgba(229, 169, 76, 0.14), transparent 42%),
        radial-gradient(circle at 50% 52%, rgba(61, 17, 26, 0.68), transparent 62%),
        linear-gradient(155deg, var(--obsidian-pine) 0%, var(--espresso-bg) 42%, #240b11 78%, var(--obsidian-pine) 100%);
      position: relative;
    }

    /* Тонкие золотые угли / искорки */
    .ambient-sky {
      position: fixed;
      inset: 0;
      pointer-events: none;
      z-index: 0;
      overflow: hidden;
    }
    .speck {
      position: absolute;
      border-radius: 50%;
      background: radial-gradient(circle, var(--champagne) 0%, var(--molten-copper) 100%);
      opacity: 0.22;
      animation: ember var(--dur, 6s) ease-in-out infinite alternate;
    }
    @keyframes ember {
      0% { opacity: 0.08; transform: translateY(0) scale(0.8); }
      100% { opacity: 0.48; transform: translateY(-6px) scale(1.25); }
    }

    /* Главный лист дела */
    .sheet {
      position: relative;
      z-index: 2;
      max-width: 1500px;
      margin: 0 auto;
      border: 1px solid var(--border);
      background: linear-gradient(180deg, rgba(28, 12, 16, 0.92), rgba(18, 14, 14, 0.94));
      box-shadow:
        0 30px 95px rgba(0, 0, 0, 0.68),
        inset 0 0 0 1px rgba(243, 226, 190, 0.12);
      padding: 28px 22px 46px;
      border-radius: 18px 6px 22px 8px;
    }

    /* Геометрические медно-золотые уголки */
    .corner-accent {
      position: absolute;
      width: 26px;
      height: 26px;
      border-color: var(--flame-gold);
      border-style: solid;
      pointer-events: none;
      opacity: 0.72;
    }
    .corner-accent.tl { top: 10px; left: 10px; border-width: 2px 0 0 2px; border-radius: 6px 0 0 0; }
    .corner-accent.tr { top: 10px; right: 10px; border-width: 2px 2px 0 0; border-radius: 0 6px 0 0; }
    .corner-accent.bl { bottom: 10px; left: 10px; border-width: 0 0 2px 2px; border-radius: 0 0 0 6px; }
    .corner-accent.br { bottom: 10px; right: 10px; border-width: 0 2px 2px 0; border-radius: 0 0 6px 0; }

    /* Шапка */
    header {
      text-align: center;
      padding-bottom: 18px;
      margin-bottom: 16px;
      border-bottom: 1px solid rgba(229, 169, 76, 0.28);
      position: relative;
    }
    .date-tag {
      font-size: 11px;
      letter-spacing: 0.28em;
      text-transform: uppercase;
      color: var(--champagne);
      margin-bottom: 8px;
      font-weight: 600;
    }
    .year-emblem {
      display: inline-block;
      margin: 0 8px;
      color: var(--molten-copper);
    }
    h1 {
      font-family: 'Playfair Display', 'Cormorant Garamond', Georgia, serif;
      font-size: clamp(28px, 4.4vw, 50px);
      font-weight: 700;
      letter-spacing: 0.14em;
      color: var(--ivory);
      text-shadow: 0 0 32px rgba(212, 106, 62, 0.35), 0 0 12px rgba(229, 169, 76, 0.22);
      line-height: 1.12;
    }
    .sub {
      font-size: 12px;
      letter-spacing: 0.22em;
      color: var(--flame-gold);
      margin-top: 8px;
      text-transform: uppercase;
      font-weight: 500;
    }
    .tagline {
      font-family: 'Cormorant Garamond', Georgia, serif;
      font-style: italic;
      font-size: clamp(16px, 1.5vw, 19px);
      color: var(--silver-warm);
      margin-top: 6px;
      letter-spacing: 0.03em;
    }

    /* Панель управления */
    .toolbar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      justify-content: center;
      align-items: center;
      margin-bottom: 12px;
    }
    .btn {
      background: rgba(61, 17, 26, 0.56);
      border: 1px solid var(--border);
      color: var(--champagne);
      padding: 8px 14px;
      border-radius: 999px;
      font-family: 'Inter', sans-serif;
      font-size: 11px;
      letter-spacing: 0.06em;
      text-transform: uppercase;
      cursor: pointer;
      transition: all 0.2s ease;
    }
    .btn:hover {
      border-color: var(--champagne);
      box-shadow: 0 0 14px rgba(229, 169, 76, 0.28);
    }
    .btn.active {
      background: linear-gradient(135deg, var(--flame-gold), var(--molten-copper));
      color: #1c100d;
      border-color: var(--champagne);
      font-weight: 700;
    }
    .btn.wine {
      border-color: rgba(212, 106, 62, 0.72);
      color: #f8d4c4;
      background: rgba(94, 24, 34, 0.72);
    }
    .btn.wine.active {
      background: linear-gradient(135deg, #c24124, #9c2b43);
      color: var(--ivory);
      border-color: var(--champagne);
    }

    /* Панель сравнения */
    .compare-bar {
      display: none;
      justify-content: center;
      align-items: center;
      gap: 12px;
      flex-wrap: wrap;
      padding: 10px 16px;
      margin-bottom: 12px;
      border-radius: 12px;
      background: rgba(61, 17, 26, 0.78);
      border: 1px solid rgba(229, 169, 76, 0.45);
      font-size: 12px;
      color: var(--champagne);
    }
    .compare-bar.open { display: flex; }

    /* Легенда */
    .legend {
      display: flex;
      flex-wrap: wrap;
      justify-content: center;
      gap: 18px;
      margin-bottom: 14px;
      font-size: 11px;
      letter-spacing: 0.04em;
      color: var(--silver-warm);
    }
    .legend-item {
      display: inline-flex;
      align-items: center;
      gap: 7px;
    }
    .legend-swatch {
      width: 12px;
      height: 12px;
      border-radius: 3px;
      display: inline-block;
    }
    .legend-swatch.cocktail { background: var(--ivory); border: 1.5px solid var(--flame-gold); }
    .legend-swatch.spirit   { background: var(--wine-deep); border: 1.5px solid var(--flame-gold); }
    .legend-swatch.extra    { background: rgba(74, 22, 32, 0.85); border: 1px solid rgba(243, 226, 190, 0.35); border-radius: 999px; }

    /* Интерактивная доска */
    .board-wrap {
      position: relative;
      width: 100%;
      height: 1160px;
      border-radius: 14px;
      border: 1px solid rgba(229, 169, 76, 0.25);
      background:
        radial-gradient(ellipse at 50% 52%, rgba(212, 106, 62, 0.2) 0%, rgba(61, 17, 26, 0.45) 36%, rgba(14, 20, 18, 0.88) 78%);
      overflow: hidden;
      touch-action: pan-y;
    }

    /* Тонкие SVG-нити Безье */
    svg#wires {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      z-index: 1;
      pointer-events: none;
    }
    .wire {
      fill: none;
      stroke: rgba(229, 169, 76, 0.1);
      stroke-linecap: round;
      transition: stroke-opacity 0.2s ease, stroke 0.2s ease, filter 0.2s ease;
    }
    .wire.aux {
      stroke: rgba(212, 106, 62, 0.08);
      stroke-dasharray: 4 4;
    }
    .wire.dim { stroke-opacity: 0.025; }
    .wire.hi {
      stroke: var(--flame-gold);
      stroke-opacity: 0.96;
      stroke-dasharray: none;
      filter: drop-shadow(0 0 6px rgba(229, 169, 76, 0.78));
    }
    .wire.hi.aux {
      stroke: #e87a5e;
      filter: drop-shadow(0 0 6px rgba(194, 65, 36, 0.7));
    }
    .wire.cmp-a { stroke: #e5a94c; stroke-opacity: 0.95; stroke-dasharray: none; }
    .wire.cmp-b { stroke: #d84b65; stroke-opacity: 0.95; stroke-dasharray: none; }
    .wire.cmp-both { stroke: #fff4d6; stroke-opacity: 1; stroke-dasharray: none; filter: drop-shadow(0 0 8px rgba(255, 244, 214, 0.92)); }

    /* Общие стили узлов */
    .node {
      position: absolute;
      cursor: grab;
      user-select: none;
      transition: box-shadow 0.2s ease, border-color 0.2s ease, opacity 0.2s ease, transform 0.2s ease;
      transform: translate(-50%, -50%) rotate(var(--rot, 0deg));
    }
    .node:active { cursor: grabbing; }

    /* ЗОНА 2: Центральный якорь — 9 основных бутылок */
    .node.spirit {
      min-width: 152px;
      padding: 10px 13px;
      border-radius: 10px 4px 10px 4px;
      background: linear-gradient(145deg, rgba(61, 17, 26, 0.96), rgba(22, 10, 13, 0.98));
      border: 1.5px solid var(--flame-gold);
      box-shadow: 0 8px 24px rgba(0, 0, 0, 0.52), 0 0 18px rgba(212, 106, 62, 0.14);
      text-align: center;
      z-index: 4;
    }
    .node.spirit .title {
      font-family: 'Playfair Display', 'Cormorant Garamond', Georgia, serif;
      font-size: 13.5px;
      color: var(--champagne);
      font-weight: 600;
      line-height: 1.15;
    }
    .node.spirit .tag {
      font-size: 8.5px;
      letter-spacing: 0.11em;
      text-transform: uppercase;
      color: var(--silver-warm);
      margin-top: 3px;
      opacity: 0.9;
    }

    /* ЗОНА 3: Тихий внутренний пояс — 15 дополнительных ингредиентов */
    .node.extra {
      min-width: 96px;
      padding: 4px 10px;
      border-radius: 999px;
      background: rgba(68, 22, 30, 0.72);
      border: 1px solid rgba(243, 226, 190, 0.28);
      font-family: 'Inter', sans-serif;
      font-size: 10.5px;
      font-weight: 400;
      color: rgba(250, 243, 230, 0.85);
      text-align: center;
      white-space: nowrap;
      box-shadow: 0 4px 12px rgba(0, 0, 0, 0.28);
      z-index: 3;
    }

    /* ЗОНА 1: Внешний периметр — 26 светлых кремовых карточек коктейлей */
    .node.cocktail {
      min-width: 146px;
      max-width: 196px;
      padding: 8px 12px 8px 13px;
      border-radius: 4px 12px 6px 10px;
      background: linear-gradient(165deg, #fffaf0 0%, var(--ivory) 100%);
      border: 2px solid var(--flame-gold);
      box-shadow: 0 10px 26px rgba(0, 0, 0, 0.48), inset 0 0 0 1px rgba(229, 169, 76, 0.32);
      text-align: left;
      z-index: 6;
    }
    .node.cocktail[data-cat="sour"]      { border-left: 5px solid var(--flame-gold); }
    .node.cocktail[data-cat="fizz"]      { border-left: 5px solid var(--molten-copper); }
    .node.cocktail[data-cat="neo"]       { border-left: 5px solid var(--garnet); }
    .node.cocktail[data-cat="classic"]   { border-left: 5px solid var(--emerald-accent); }
    .node.cocktail[data-cat="cranberry"] { border-left: 5px solid var(--crimson); }

    .node.cocktail .case-num {
      font-size: 8.5px;
      font-weight: 700;
      letter-spacing: 0.14em;
      text-transform: uppercase;
      color: #824426;
      margin-bottom: 2px;
    }
    .node.cocktail .name {
      font-family: 'Playfair Display', 'Cormorant Garamond', Georgia, serif;
      font-size: 13.5px;
      font-weight: 700;
      color: var(--ink);
      line-height: 1.15;
    }
    .node.cocktail .meta-row {
      display: flex;
      justify-content: space-between;
      gap: 6px;
      margin-top: 3px;
      font-size: 8.5px;
      font-weight: 600;
      color: #54423c;
      letter-spacing: 0.05em;
      text-transform: uppercase;
    }

    /* Интерактивные состояния */
    .node.dim { opacity: 0.14; }
    .node.hi {
      z-index: 25;
      border-color: var(--champagne) !important;
      box-shadow: 0 0 28px rgba(229, 169, 76, 0.65), 0 12px 28px rgba(0, 0, 0, 0.58) !important;
      transform: translate(-50%, -50%) rotate(var(--rot, 0deg)) scale(1.06);
    }
    .node.cmp-a { border-color: #e5a94c !important; box-shadow: 0 0 22px rgba(229, 169, 76, 0.65) !important; z-index: 22; }
    .node.cmp-b { border-color: #d84b65 !important; box-shadow: 0 0 22px rgba(216, 75, 101, 0.65) !important; z-index: 22; }
    .node.cmp-both { border-color: #fff4d6 !important; box-shadow: 0 0 28px rgba(255, 244, 214, 0.92) !important; z-index: 24; }

    /* Режим бармена */
    body.bartender-mode .node { --rot: 0deg !important; }
    body.bartender-mode .ambient-sky,
    body.bartender-mode .corner-accent { display: none; }
    body.bartender-mode .node.extra { opacity: 0.92; }

    /* Модальное окно рецепта */
    .modal-bg {
      position: fixed;
      inset: 0;
      background: rgba(14, 7, 9, 0.82);
      backdrop-filter: blur(5px);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 80;
      padding: 18px;
    }
    .modal-bg.open { display: flex; }

    .modal {
      width: 100%;
      max-width: 480px;
      background: linear-gradient(165deg, #2d1118, #180c0f);
      border: 1.5px solid var(--flame-gold);
      border-radius: 18px 6px 18px 6px;
      padding: 26px 26px 24px;
      position: relative;
      box-shadow: 0 26px 75px rgba(0, 0, 0, 0.82);
    }
    .modal-x {
      position: absolute;
      top: 12px;
      right: 16px;
      background: none;
      border: none;
      color: var(--champagne);
      font-size: 26px;
      line-height: 1;
      cursor: pointer;
    }
    .modal-kicker {
      font-size: 10px;
      letter-spacing: 0.22em;
      text-transform: uppercase;
      color: var(--flame-gold);
      font-weight: 600;
    }
    .modal h2 {
      font-family: 'Playfair Display', 'Cormorant Garamond', Georgia, serif;
      font-size: 28px;
      font-weight: 600;
      margin: 4px 0 12px;
      color: var(--ivory);
    }
    .batch-row {
      display: flex;
      gap: 8px;
      align-items: center;
      margin-bottom: 14px;
      font-size: 11px;
      color: var(--silver-warm);
    }
    .batch-btn {
      padding: 5px 12px;
      border-radius: 999px;
      border: 1px solid var(--border);
      background: transparent;
      color: var(--champagne);
      cursor: pointer;
      font-size: 11px;
      font-weight: 600;
    }
    .batch-btn.active {
      background: linear-gradient(135deg, var(--flame-gold), var(--molten-copper));
      color: #1c100d;
      border-color: var(--champagne);
    }
    .ing-list {
      list-style: none;
      border-top: 1px solid rgba(229, 169, 76, 0.3);
      border-bottom: 1px solid rgba(229, 169, 76, 0.3);
      padding: 10px 0;
      margin-bottom: 14px;
    }
    .ing-list li {
      display: flex;
      justify-content: space-between;
      padding: 5px 0;
      font-size: 13.5px;
      color: var(--ivory);
    }
    .ing-list li strong {
      color: var(--champagne);
      font-weight: 600;
      font-variant-numeric: tabular-nums;
    }
    .modal-meta {
      font-size: 13px;
      line-height: 1.55;
      color: var(--silver-warm);
    }
    .modal-meta .garnish {
      margin-top: 8px;
      color: var(--champagne);
    }

    .hint {
      text-align: center;
      margin-top: 14px;
      font-size: 11px;
      letter-spacing: 0.1em;
      text-transform: uppercase;
      color: var(--silver-warm);
      opacity: 0.86;
    }

    /* Печатная шпаргалка для гостей */
    .cheat-sheet {
      display: none;
      margin-top: 24px;
      border-top: 1px solid var(--border);
      padding-top: 18px;
    }

    @media (max-width: 900px) {
      .board-wrap { height: 1060px; }
      .node.spirit { min-width: 112px; padding: 7px 9px; }
      .node.spirit .title { font-size: 11px; }
      .node.extra { font-size: 9px; padding: 3px 7px; min-width: 74px; }
      .node.cocktail { min-width: 104px; padding: 6px 8px; }
      .node.cocktail .name { font-size: 11px; }
    }

    @media print {
      body { background: #fff; color: #161616; padding: 0; }
      .ambient-sky, .corner-accent, .toolbar, .compare-bar, .legend, .board-wrap, .hint { display: none !important; }
      .sheet { border: none; box-shadow: none; background: #fff; color: #161616; padding: 0; }
      h1, .sub, .date-tag, .tagline { color: #161616; text-shadow: none; }
      .cheat-sheet { display: block; }
      .cheat-grid {
        display: grid;
        grid-template-columns: repeat(2, 1fr);
        gap: 10px;
        font-family: 'Inter', sans-serif;
        font-size: 11px;
      }
      .cheat-item { border: 1px solid #bbb; padding: 8px 10px; break-inside: avoid; border-radius: 4px; }
    }
  </style>
</head>
<body>
  <div class="ambient-sky" id="ambientSky"></div>

  <div class="sheet">
    <span class="corner-accent tl"></span>
    <span class="corner-accent tr"></span>
    <span class="corner-accent bl"></span>
    <span class="corner-accent br"></span>

    <header>
      <div class="date-tag">
        <span class="year-emblem">✦</span>31 ДЕКАБРЯ 2026 · ВСТРЕЧАЕМ 2027<span class="year-emblem">✦</span>
      </div>
      <h1>ГОД ОГНЕННОЙ КОЗЫ 2027</h1>
      <div class="sub">26 коктейлей · 24 ингредиента · 31 декабря</div>
      <div class="tagline">Пусть 2027 год будет тёплым, щедрым на хорошие встречи, смелые идеи и идеальный баланс в каждом бокале.</div>
    </header>

    <div class="toolbar">
      <button class="btn active" data-vibe="all">Все 26 напитков</button>
      <button class="btn" data-vibe="sour">Сауэры</button>
      <button class="btn" data-vibe="fizz">Физы и игристое</button>
      <button class="btn" data-vibe="neo">Твисты</button>
      <button class="btn" data-vibe="classic">Классика</button>
      <button class="btn" data-vibe="cranberry">Клюква</button>
      <button class="btn" data-vibe="pairs">Пары</button>
      <button class="btn wine" id="compareBtn">Сравнить 2 напитка</button>
      <button class="btn" id="bartenderBtn">Режим бармена</button>
      <button class="btn" id="resetLayoutBtn">Сбросить раскладку</button>
      <button class="btn" onclick="window.print()">Шпаргалка / Печать</button>
    </div>

    <div class="compare-bar" id="compareBar">
      <span id="compareStatus">Выберите два коктейля или ингредиента на карте для сравнения состава.</span>
      <button class="batch-btn" id="clearCompareBtn">Сбросить</button>
    </div>

    <div class="legend" aria-label="Легенда карты">
      <span class="legend-item"><span class="legend-swatch cocktail"></span><strong>Коктейли (26)</strong> — внешний периметр</span>
      <span class="legend-item"><span class="legend-swatch spirit"></span>База алкоголя (9) — центр карты</span>
      <span class="legend-item"><span class="legend-swatch extra"></span>Доп. ингредиенты (15) — внутренний пояс</span>
    </div>

    <div class="board-wrap" id="board">
      <svg id="wires"></svg>
    </div>

    <div class="hint">Наведите или нажмите на любой узел, чтобы подсветить связи · Перетаскивайте карточки · Нажмите на коктейль, чтобы открыть рецепт</div>

    <section class="cheat-sheet" id="cheatSheet">
      <h2 style="margin-bottom:10px; font-weight:normal;">Шпаргалка для гостей — 26 коктейлей</h2>
      <div class="cheat-grid" id="cheatGrid"></div>
    </section>
  </div>

  <!-- Модальное окно рецепта -->
  <div class="modal-bg" id="modalBg">
    <div class="modal">
      <button class="modal-x" id="modalX" aria-label="Закрыть">&times;</button>
      <div class="modal-kicker" id="mCat"></div>
      <h2 id="mTitle"></h2>
      <div class="batch-row">
        <span>Порций:</span>
        <button class="batch-btn active" data-mult="1">1×</button>
        <button class="batch-btn" data-mult="4">4×</button>
        <button class="batch-btn" data-mult="8">8×</button>
      </div>
      <ul class="ing-list" id="mList"></ul>
      <div class="modal-meta">
        <div id="mMethod"></div>
        <div class="garnish" id="mGarnish"></div>
      </div>
    </div>
  </div>

  <script>
    // Тонкие золотые угли / искорки на фоне
    const sky = document.getElementById("ambientSky");
    for (let i = 0; i < 44; i++) {
      const s = document.createElement("div");
      s.className = "speck";
      const size = Math.random() * 2.5 + 1;
      s.style.width = `${size}px`;
      s.style.height = `${size}px`;
      s.style.left = `${Math.random() * 100}%`;
      s.style.top = `${Math.random() * 100}%`;
      s.style.setProperty("--dur", `${4 + Math.random() * 6}s`);
      s.style.animationDelay = `${Math.random() * 5}s`;
      sky.appendChild(s);
    }

    // ЗОНА 2: 9 основных бутылок в центре
    const SPIRITS = [
      { id: "espolon",   name: "Espolòn Blanco",   tag: "Текила · База",    x: 34, y: 42, rot: -0.6 },
      { id: "turkey",    name: "Wild Turkey 101",  tag: "Бурбон · 50.5%",   x: 50, y: 42, rot: 0.4 },
      { id: "hendricks", name: "Hendrick's",       tag: "Джин · База",      x: 66, y: 42, rot: -0.5 },
      { id: "kosken",    name: "Koskenkorva",      tag: "Водка · База",     x: 34, y: 52, rot: 0.6 },
      { id: "campari",   name: "Campari",          tag: "Биттер · Узел",    x: 50, y: 52, rot: 0 },
      { id: "cointreau", name: "Cointreau",        tag: "Трипл-сек",        x: 66, y: 52, rot: -0.4 },
      { id: "amaretto",  name: "Luxardo Amaretto", tag: "Ликёр · Миндаль",  x: 34, y: 62, rot: -0.5 },
      { id: "dolin_r",   name: "Dolin Rouge",      tag: "Вермут · Красный", x: 50, y: 62, rot: 0.5 },
      { id: "dolin_d",   name: "Dolin Dry",        tag: "Вермут · Сухой",   x: 66, y: 62, rot: -0.6 }
    ];

    // ЗОНА 3: 15 дополнительных ингредиентов — тихий бордовый пояс
    const EXTRAS = [
      { id: "lemon",      name: "Лимонный сок",              x: 24, y: 31, rot: 0 },
      { id: "lime",       name: "Лаймовый сок",              x: 37, y: 31, rot: 0 },
      { id: "syrup",      name: "Сахарный сироп",            x: 50, y: 31, rot: 0 },
      { id: "pineapple",  name: "Ананасовый сок",            x: 63, y: 31, rot: 0 },
      { id: "grapefruit", name: "Грейпфрутовый сок",         x: 76, y: 31, rot: 0 },
      { id: "salt",       name: "Соль",                      x: 20, y: 42, rot: 0 },
      { id: "egg",        name: "Яичный белок / аквафаба",   x: 20, y: 52, rot: 0 },
      { id: "cranberry",  name: "Клюквенный сок",            x: 20, y: 62, rot: 0 },
      { id: "tonic",      name: "Сухой тоник",               x: 80, y: 45, rot: 0 },
      { id: "soda",       name: "Содовая",                   x: 80, y: 58, rot: 0 },
      { id: "prosecco",   name: "Prosecco Brut",             x: 26, y: 72, rot: 0 },
      { id: "cucumber",   name: "Огурец",                    x: 38, y: 72, rot: 0 },
      { id: "orange_p",   name: "Цедра апельсина",           x: 50, y: 72, rot: 0 },
      { id: "lemon_p",    name: "Цедра лимона",              x: 62, y: 72, rot: 0 },
      { id: "ice",        name: "Крупный лёд",               x: 74, y: 72, rot: 0 }
    ];

    // ЗОНА 1: 26 коктейлей (оригинальные английские названия, всё остальное на русском)
    const COCKTAILS = [
      { id: "amaretto_sour", name: "Amaretto Sour", cat: "sour", vibes: ["sour", "pairs"], x: 10, y: 8, rot: -1.0,
        ings: [["amaretto", 45, "Luxardo Amaretto"], ["turkey", 22.5, "Wild Turkey 101"], ["lemon", 30, "Лимонный сок"], ["syrup", 5, "Сахарный сироп"], ["egg", 0, "Яичный белок / аквафаба (по желанию)"]],
        method: "Сухой и влажный шейк со льдом (по Моргенталеру), двойной стрейн в рокс.", garnish: "Цедра апельсина или коктейльная вишня" },
      { id: "whiskey_sour", name: "Whiskey Sour", cat: "sour", vibes: ["sour", "pairs"], x: 26, y: 8, rot: 0.9,
        ings: [["turkey", 50, "Wild Turkey 101"], ["lemon", 25, "Лимонный сок"], ["syrup", 15, "Сахарный сироп"]],
        method: "Интенсивный шейк со льдом, стрейн в рокс.", garnish: "Цедра лимона" },
      { id: "margarita", name: "Margarita", cat: "sour", vibes: ["sour", "pairs"], x: 42, y: 8, rot: -0.8,
        ings: [["espolon", 50, "Espolòn Blanco"], ["cointreau", 25, "Cointreau"], ["lime", 25, "Лаймовый сок"], ["salt", 0, "Соль (каёмка на полбокала)"]],
        method: "Энергичный шейк со льдом, стрейн в охлаждённый бокал.", garnish: "Солевая каёмка и долька лайма" },
      { id: "white_lady", name: "White Lady", cat: "sour", vibes: ["sour", "pairs"], x: 58, y: 8, rot: 0.9,
        ings: [["hendricks", 45, "Hendrick’s"], ["cointreau", 20, "Cointreau"], ["lemon", 20, "Лимонный сок"], ["syrup", 7.5, "Сахарный сироп"]],
        method: "Шейк со льдом до инея, двойной стрейн в купе.", garnish: "Цедра лимона" },
      { id: "lemon_drop", name: "Lemon Drop", cat: "sour", vibes: ["sour", "pairs"], x: 74, y: 8, rot: -0.9,
        ings: [["kosken", 45, "Koskenkorva"], ["cointreau", 20, "Cointreau"], ["lemon", 20, "Лимонный сок"], ["syrup", 10, "Сахарный сироп"]],
        method: "Шейк со льдом, стрейн в охлаждённое купе.", garnish: "Спираль из цедры лимона" },
      { id: "tequila_sour", name: "Tequila Sour", cat: "sour", vibes: ["sour", "pairs"], x: 90, y: 8, rot: 1.0,
        ings: [["espolon", 50, "Espolòn Blanco"], ["lemon", 25, "Лимонный сок"], ["syrup", 15, "Сахарный сироп"], ["salt", 0, "Щепотка соли"]],
        method: "Шейк со льдом, стрейн в рокс.", garnish: "Долька лайма" },

      { id: "sbagliato", name: "Negroni Sbagliato", cat: "fizz", vibes: ["fizz"], x: 10, y: 19, rot: 0.7,
        ings: [["campari", 30, "Campari"], ["dolin_r", 30, "Dolin Rouge"], ["prosecco", 75, "Prosecco Brut"], ["orange_p", 0, "Цедра апельсина"]],
        method: "Сборка прямо в бокале со льдом, аккуратно долить Prosecco.", garnish: "Долька или цедра апельсина" },
      { id: "bourbon_bird", name: "Bourbon Jungle Bird", cat: "neo", vibes: ["neo", "pairs"], x: 30, y: 19, rot: -0.8,
        ings: [["turkey", 45, "Wild Turkey 101"], ["campari", 22.5, "Campari"], ["pineapple", 45, "Ананасовый сок"], ["lime", 15, "Лаймовый сок"], ["syrup", 10, "Сахарный сироп"]],
        method: "Плотный шейк со льдом, стрейн на свежий лёд в рокс.", garnish: "Ананас или цедра апельсина" },
      { id: "tequila_bird", name: "Tequila Jungle Bird", cat: "neo", vibes: ["neo", "pairs"], x: 50, y: 19, rot: 0.7,
        ings: [["espolon", 45, "Espolòn Blanco"], ["campari", 22.5, "Campari"], ["pineapple", 45, "Ананасовый сок"], ["lime", 15, "Лаймовый сок"], ["syrup", 10, "Сахарный сироп"]],
        method: "Шейк со льдом, двойной стрейн в рокс.", garnish: "Долька лайма" },
      { id: "americano", name: "Americano", cat: "fizz", vibes: ["fizz"], x: 70, y: 19, rot: -0.7,
        ings: [["campari", 30, "Campari"], ["dolin_r", 30, "Dolin Rouge"], ["soda", 75, "Содовая"]],
        method: "Сборка в роксе со льдом, долив содовой.", garnish: "Долька апельсина" },
      { id: "gt", name: "Hendrick’s G&T", cat: "fizz", vibes: ["fizz", "pairs"], x: 90, y: 19, rot: 0.8,
        ings: [["hendricks", 50, "Hendrick’s"], ["tonic", 135, "Сухой тоник"], ["cucumber", 0, "Слайс огурца"]],
        method: "Билд в хайболле на большом количестве крупного льда.", garnish: "Лента огурца" },

      { id: "paloma", name: "Paloma", cat: "fizz", vibes: ["fizz", "pairs"], x: 9, y: 40, rot: -1.0,
        ings: [["espolon", 50, "Espolòn Blanco"], ["grapefruit", 60, "Грейпфрутовый сок"], ["lime", 15, "Лаймовый сок"], ["salt", 0, "Щепотка соли"], ["soda", 60, "Содовая"]],
        method: "Шейк текилы, соков и соли; перелить в хайболл и долить содовую.", garnish: "Долька грейпфрута и соль" },
      { id: "siesta", name: "Siesta", cat: "neo", vibes: ["neo", "pairs"], x: 9, y: 60, rot: 0.9,
        ings: [["espolon", 45, "Espolòn Blanco"], ["campari", 15, "Campari"], ["grapefruit", 15, "Грейпфрутовый сок"], ["lime", 22.5, "Лаймовый сок"], ["syrup", 15, "Сахарный сироп"]],
        method: "Шейк со льдом, двойной стрейн в купе или рокс.", garnish: "Цедра грейпфрута" },

      { id: "cranberry_gin_fizz", name: "Cranberry Gin Fizz", cat: "cranberry", vibes: ["cranberry", "fizz"], x: 91, y: 31, rot: -0.7,
        ings: [["hendricks", 45, "Hendrick’s"], ["cranberry", 45, "Клюквенный сок"], ["lemon", 15, "Лимонный сок"], ["syrup", 10, "Сахарный сироп"], ["soda", 50, "Содовая"]],
        method: "Шейк джина, соков и сиропа со льдом; стрейн и долив содовой.", garnish: "Цедра лимона" },
      { id: "gin_fizz", name: "Gin Fizz", cat: "fizz", vibes: ["fizz", "pairs"], x: 91, y: 45, rot: 1.0,
        ings: [["hendricks", 45, "Hendrick’s"], ["lemon", 25, "Лимонный сок"], ["syrup", 15, "Сахарный сироп"], ["soda", 60, "Содовая"]],
        method: "Шейк джина, лимона и сиропа; стрейн в хайболл и долив содовой.", garnish: "Цедра лимона" },
      { id: "vodka_soda", name: "Vodka Soda", cat: "fizz", vibes: ["fizz", "pairs"], x: 91, y: 60, rot: -0.8,
        ings: [["kosken", 50, "Koskenkorva"], ["soda", 135, "Содовая"], ["lime", 0, "Долька лайма"], ["salt", 0, "Щепотка соли"]],
        method: "Билд поверх льда, один мягкий оборот ложкой.", garnish: "Долька лайма" },

      { id: "golden_flip", name: "Golden Flip", cat: "sour", vibes: ["sour", "fizz", "neo"], x: 10, y: 81, rot: -0.8,
        ings: [["amaretto", 30, "Luxardo Amaretto"], ["dolin_r", 20, "Dolin Rouge"], ["prosecco", 60, "Prosecco Brut"], ["lemon", 15, "Лимонный сок"]],
        method: "Шейк первых трёх ингредиентов, стрейн и долив Prosecco.", garnish: "Спираль лимона" },
      { id: "godfather", name: "Godfather", cat: "neo", vibes: ["neo", "pairs"], x: 30, y: 81, rot: 0.8,
        ings: [["turkey", 45, "Wild Turkey 101"], ["amaretto", 20, "Luxardo Amaretto"], ["orange_p", 0, "Цедра апельсина"]],
        method: "Короткий стир в роксе на одном крупном кубе льда.", garnish: "Цедра апельсина" },
      { id: "campari_spritz", name: "Campari Spritz", cat: "fizz", vibes: ["fizz"], x: 50, y: 81, rot: -0.7,
        ings: [["campari", 50, "Campari"], ["prosecco", 90, "Prosecco Brut"], ["soda", 30, "Содовая"], ["ice", 0, "Крупный лёд"]],
        method: "Билд в винном бокале поверх крупного льда.", garnish: "Долька апельсина" },
      { id: "boulevardier", name: "Boulevardier", cat: "classic", vibes: ["classic", "pairs"], x: 70, y: 81, rot: 0.8,
        ings: [["turkey", 30, "Wild Turkey 101"], ["campari", 30, "Campari"], ["dolin_r", 30, "Dolin Rouge"]],
        method: "Стир 20–25 секунд со льдом, подача на крупном кубе.", garnish: "Цедра апельсина" },
      { id: "negroni", name: "Negroni", cat: "classic", vibes: ["classic", "pairs"], x: 90, y: 81, rot: -0.9,
        ings: [["hendricks", 30, "Hendrick’s"], ["campari", 30, "Campari"], ["dolin_r", 30, "Dolin Rouge"]],
        method: "Стир со льдом, подача в рокс.", garnish: "Цедра апельсина" },

      { id: "cosmopolitan", name: "Cosmopolitan", cat: "cranberry", vibes: ["cranberry", "neo"], x: 10, y: 92, rot: -0.9,
        ings: [["kosken", 45, "Koskenkorva"], ["cointreau", 15, "Cointreau"], ["cranberry", 30, "Клюквенный сок"], ["lime", 15, "Лаймовый сок"]],
        method: "Шейк со льдом, двойной стрейн в охлаждённое купе.", garnish: "Цедра апельсина или лайма" },
      { id: "dry_martini", name: "Dry Martini", cat: "classic", vibes: ["classic", "pairs"], x: 30, y: 92, rot: 0.7,
        ings: [["hendricks", 60, "Hendrick’s"], ["dolin_d", 15, "Dolin Dry"], ["lemon_p", 0, "Цедра лимона"]],
        method: "Долгий стир до ледяной текстуры, стрейн в купе / никель-нора.", garnish: "Цедра лимона" },
      { id: "vesper", name: "Vesper-ish Dry", cat: "classic", vibes: ["classic", "pairs"], x: 50, y: 92, rot: -0.6,
        ings: [["hendricks", 45, "Hendrick’s"], ["kosken", 15, "Koskenkorva"], ["dolin_d", 10, "Dolin Dry"], ["lemon_p", 0, "Цедра лимона"]],
        method: "Очень холодный стир, подача в охлаждённый бокал.", garnish: "Цедра лимона" },
      { id: "sea_breeze", name: "Sea Breeze", cat: "cranberry", vibes: ["cranberry", "fizz"], x: 70, y: 92, rot: 0.8,
        ings: [["kosken", 45, "Koskenkorva"], ["cranberry", 90, "Клюквенный сок"], ["grapefruit", 30, "Грейпфрутовый сок"], ["lime", 0, "Долька лайма"]],
        method: "Билд в хайболле поверх льда.", garnish: "Долька лайма" },
      { id: "cape_codder", name: "Cape Codder", cat: "cranberry", vibes: ["cranberry", "fizz"], x: 90, y: 92, rot: -0.8,
        ings: [["kosken", 50, "Koskenkorva"], ["cranberry", 100, "Клюквенный сок"], ["lime", 10, "Лаймовый сок"]],
        method: "Билд поверх льда в высоком бокале.", garnish: "Долька лайма" }
    ];

    const CAT_NAMES = {
      sour: "Сауэр",
      fizz: "Физ / Игристое",
      neo: "Твист",
      classic: "Классика",
      cranberry: "Клюква"
    };

    const board = document.getElementById("board");
    const wiresSvg = document.getElementById("wires");
    const nodeEls = new Map();
    const positions = new Map();

    let currentVibe = "all";
    let compareMode = false;
    let compareSelection = [];
    let activeCocktail = null;
    let currentMult = 1;
    let draggedId = null;
    let dragMoved = false;

    function initPositions() {
      positions.clear();
      SPIRITS.forEach(s => positions.set(s.id, { x: s.x, y: s.y }));
      EXTRAS.forEach(e => positions.set(e.id, { x: e.x, y: e.y }));
      COCKTAILS.forEach(c => positions.set(c.id, { x: c.x, y: c.y }));
    }

    function createNode(item, kind, index = 0) {
      const el = document.createElement("div");
      el.className = `node ${kind}`;
      el.dataset.id = item.id;
      el.dataset.kind = kind;
      el.style.setProperty("--rot", `${item.rot || 0}deg`);

      if (kind === "spirit") {
        el.innerHTML = `<div class="title">${item.name}</div><div class="tag">${item.tag}</div>`;
      } else if (kind === "extra") {
        el.textContent = item.name;
      } else {
        el.dataset.cat = item.cat;
        const mlCount = item.ings.filter(i => i[1] > 0).length;
        const num = String(index + 1).padStart(2, "0");
        el.innerHTML = `<div class="case-num">${num}</div><div class="name">${item.name}</div><div class="meta-row"><span>${CAT_NAMES[item.cat]}</span><span>${mlCount} комп.</span></div>`;
      }

      el.addEventListener("pointerdown", e => {
        draggedId = item.id;
        dragMoved = false;
        el.setPointerCapture(e.pointerId);
      });

      el.addEventListener("pointermove", e => {
        if (draggedId !== item.id) return;
        dragMoved = true;
        const r = board.getBoundingClientRect();
        const x = Math.min(95, Math.max(5, ((e.clientX - r.left) / r.width) * 100));
        const y = Math.min(95, Math.max(4, ((e.clientY - r.top) / r.height) * 100));
        positions.set(item.id, { x, y });
        placeNode(item.id);
        drawWires();
      });

      el.addEventListener("pointerup", () => {
        if (draggedId !== item.id) return;
        const wasClick = !dragMoved;
        draggedId = null;
        if (!wasClick) return;

        if (compareMode) {
          toggleCompare(item.id);
          return;
        }
        if (kind === "cocktail") {
          openModal(item);
        } else {
          highlightFromIngredient(item.id);
        }
      });

      el.addEventListener("pointerenter", () => {
        if (compareMode || draggedId) return;
        if (kind === "cocktail") highlightFromCocktail(item.id);
        else highlightFromIngredient(item.id);
      });

      el.addEventListener("pointerleave", () => {
        if (compareMode || draggedId) return;
        clearHighlights();
      });

      board.appendChild(el);
      nodeEls.set(item.id, el);
      placeNode(item.id);
    }

    function placeNode(id) {
      const pos = positions.get(id);
      const el = nodeEls.get(id);
      if (!pos || !el) return;
      el.style.left = `${pos.x}%`;
      el.style.top = `${pos.y}%`;
    }

    function buildBoard() {
      board.querySelectorAll(".node").forEach(n => n.remove());
      nodeEls.clear();
      SPIRITS.forEach(s => createNode(s, "spirit"));
      EXTRAS.forEach(e => createNode(e, "extra"));
      COCKTAILS.forEach((c, idx) => createNode(c, "cocktail", idx));
      applyVibeFilter();
      drawWires();
    }

    function drawWires() {
      const r = board.getBoundingClientRect();
      wiresSvg.setAttribute("viewBox", `0 0 ${r.width} ${r.height}`);
      wiresSvg.innerHTML = "";
      const spiritIds = new Set(SPIRITS.map(s => s.id));

      COCKTAILS.forEach(c => {
        const p2 = positions.get(c.id);
        if (!p2) return;
        const x2 = (p2.x / 100) * r.width;
        const y2 = (p2.y / 100) * r.height;

        c.ings.forEach(([ingId, ml]) => {
          const p1 = positions.get(ingId);
          if (!p1) return;
          const x1 = (p1.x / 100) * r.width;
          const y1 = (p1.y / 100) * r.height;
          const cx = (x1 + x2) / 2;
          const curve = (y1 - y2) * 0.24;

          const path = document.createElementNS("http://www.w3.org/2000/svg", "path");
          path.setAttribute("d", `M ${x1} ${y1} Q ${cx} ${y1 - curve}, ${x2} ${y2}`);
          const isSpirit = spiritIds.has(ingId);
          const width = ml >= 45 ? 2.8 : ml >= 25 ? 2.0 : 1.3;
          path.setAttribute("class", `wire ${isSpirit ? "" : "aux"}`);
          path.dataset.baseWidth = width;
          path.style.strokeWidth = "1px";
          path.dataset.c = c.id;
          path.dataset.ing = ingId;
          wiresSvg.appendChild(path);
        });
      });

      if (compareMode && compareSelection.length > 0) applyCompareHighlight();
    }

    function clearHighlights() {
      nodeEls.forEach(el => el.classList.remove("hi", "dim", "cmp-a", "cmp-b", "cmp-both"));
      wiresSvg.querySelectorAll(".wire").forEach(w => {
        w.classList.remove("hi", "dim", "cmp-a", "cmp-b", "cmp-both");
        w.style.strokeWidth = "1px";
      });
      applyVibeFilter(true);
    }

    function highlightFromIngredient(ingId) {
      const linked = new Set(COCKTAILS.filter(c => c.ings.some(i => i[0] === ingId)).map(c => c.id));
      nodeEls.forEach((el, id) => {
        const on = id === ingId || linked.has(id);
        el.classList.toggle("hi", on);
        el.classList.toggle("dim", !on);
      });
      wiresSvg.querySelectorAll(".wire").forEach(w => {
        const on = w.dataset.ing === ingId;
        w.classList.toggle("hi", on);
        w.classList.toggle("dim", !on);
        w.style.strokeWidth = on ? `${w.dataset.baseWidth}px` : "1px";
      });
    }

    function highlightFromCocktail(cId) {
      const c = COCKTAILS.find(x => x.id === cId);
      if (!c) return;
      const linked = new Set(c.ings.map(i => i[0]));
      nodeEls.forEach((el, id) => {
        const on = id === cId || linked.has(id);
        el.classList.toggle("hi", on);
        el.classList.toggle("dim", !on);
      });
      wiresSvg.querySelectorAll(".wire").forEach(w => {
        const on = w.dataset.c === cId;
        w.classList.toggle("hi", on);
        w.classList.toggle("dim", !on);
        w.style.strokeWidth = on ? `${w.dataset.baseWidth}px` : "1px";
      });
    }

    function applyVibeFilter(softOnly = false) {
      if (compareMode && compareSelection.length > 0) return;
      if (currentVibe === "all") {
        if (!softOnly) {
          nodeEls.forEach(el => el.classList.remove("dim", "hi"));
          wiresSvg.querySelectorAll(".wire").forEach(w => w.classList.remove("dim", "hi"));
        }
        return;
      }
      const matchingIds = new Set(
        COCKTAILS.filter(c => c.cat === currentVibe || c.vibes.includes(currentVibe)).map(c => c.id)
      );
      const matchingIngs = new Set();
      COCKTAILS.forEach(c => {
        if (matchingIds.has(c.id)) c.ings.forEach(i => matchingIngs.add(i[0]));
      });
      nodeEls.forEach((el, id) => {
        const on = matchingIds.has(id) || matchingIngs.has(id);
        el.classList.toggle("dim", !on);
        el.classList.remove("hi");
      });
      wiresSvg.querySelectorAll(".wire").forEach(w => {
        const on = matchingIds.has(w.dataset.c);
        w.classList.toggle("dim", !on);
        w.classList.remove("hi");
      });
    }

    function toggleCompare(id) {
      if (compareSelection.includes(id)) {
        compareSelection = compareSelection.filter(x => x !== id);
      } else {
        if (compareSelection.length >= 2) compareSelection.shift();
        compareSelection.push(id);
      }
      updateCompareBar();
      applyCompareHighlight();
    }

    function updateCompareBar() {
      const names = compareSelection.map(id => {
        const found = [...SPIRITS, ...EXTRAS, ...COCKTAILS].find(x => x.id === id);
        return found ? found.name : id;
      });
      document.getElementById("compareStatus").textContent =
        names.length === 0
          ? "Выберите два коктейля или ингредиента на карте для сравнения состава."
          : names.length === 1
          ? `Выбрано: ${names[0]} — выберите второй узел.`
          : `Сравнение: ${names[0]} (золото) ↔ ${names[1]} (кармин) · общие узлы сияют шампанским.`;
    }

    function getSetForNode(id) {
      const c = COCKTAILS.find(x => x.id === id);
      if (c) return new Set([id, ...c.ings.map(i => i[0])]);
      const linked = COCKTAILS.filter(x => x.ings.some(i => i[0] === id)).map(x => x.id);
      return new Set([id, ...linked]);
    }

    function applyCompareHighlight() {
      nodeEls.forEach(el => el.classList.remove("cmp-a", "cmp-b", "cmp-both", "dim", "hi"));
      wiresSvg.querySelectorAll(".wire").forEach(w => w.classList.remove("cmp-a", "cmp-b", "cmp-both", "dim", "hi"));
      if (compareSelection.length === 0) return;
      const [a, b] = compareSelection;
      const setA = getSetForNode(a);
      const setB = b ? getSetForNode(b) : new Set();

      nodeEls.forEach((el, id) => {
        const inA = setA.has(id);
        const inB = setB.has(id);
        if (inA && inB) el.classList.add("cmp-both");
        else if (inA) el.classList.add("cmp-a");
        else if (inB) el.classList.add("cmp-b");
        else el.classList.add("dim");
      });

      wiresSvg.querySelectorAll(".wire").forEach(w => {
        const matchA = w.dataset.c === a || w.dataset.ing === a;
        const matchB = b && (w.dataset.c === b || w.dataset.ing === b);
        if (matchA && matchB) {
          w.classList.add("cmp-both");
          w.style.strokeWidth = `${w.dataset.baseWidth}px`;
        } else if (matchA) {
          w.classList.add("cmp-a");
          w.style.strokeWidth = `${w.dataset.baseWidth}px`;
        } else if (matchB) {
          w.classList.add("cmp-b");
          w.style.strokeWidth = `${w.dataset.baseWidth}px`;
        } else {
          w.classList.add("dim");
          w.style.strokeWidth = "1px";
        }
      });
    }

    // Фильтры
    document.querySelectorAll("[data-vibe]").forEach(btn => {
      btn.addEventListener("click", () => {
        document.querySelectorAll("[data-vibe]").forEach(b => b.classList.remove("active"));
        btn.classList.add("active");
        currentVibe = btn.dataset.vibe;
        compareMode = false;
        compareSelection = [];
        document.getElementById("compareBtn").classList.remove("active");
        document.getElementById("compareBar").classList.remove("open");
        clearHighlights();
      });
    });

    // Сравнение 2 дел
    document.getElementById("compareBtn").addEventListener("click", () => {
      compareMode = !compareMode;
      compareSelection = [];
      document.getElementById("compareBtn").classList.toggle("active", compareMode);
      document.getElementById("compareBar").classList.toggle("open", compareMode);
      updateCompareBar();
      clearHighlights();
    });

    document.getElementById("clearCompareBtn").addEventListener("click", () => {
      compareSelection = [];
      updateCompareBar();
      clearHighlights();
    });

    // Режим бармена
    document.getElementById("bartenderBtn").addEventListener("click", e => {
      document.body.classList.toggle("bartender-mode");
      e.target.classList.toggle("active", document.body.classList.contains("bartender-mode"));
      drawWires();
    });

    // Сброс раскладки
    document.getElementById("resetLayoutBtn").addEventListener("click", () => {
      initPositions();
      buildBoard();
    });

    // Модальное окно и калькулятор батчей (1×, 4×, 8×)
    const modalBg = document.getElementById("modalBg");
    function openModal(c) {
      activeCocktail = c;
      currentMult = 1;
      document.querySelectorAll(".batch-btn[data-mult]").forEach(b => {
        b.classList.toggle("active", Number(b.dataset.mult) === 1);
      });
      renderModal();
      modalBg.classList.add("open");
    }

    function renderModal() {
      if (!activeCocktail) return;
      document.getElementById("mCat").textContent = CAT_NAMES[activeCocktail.cat];
      document.getElementById("mTitle").textContent = activeCocktail.name;
      document.getElementById("mList").innerHTML = activeCocktail.ings.map(([, ml, label]) => {
        const val = ml > 0 ? `${(ml * currentMult).toFixed(ml % 1 === 0 ? 0 : 1)} мл` : "по вкусу";
        return `<li><span>${label}</span><strong>${val}</strong></li>`;
      }).join("");
      document.getElementById("mMethod").textContent = `Приготовление: ${activeCocktail.method}`;
      document.getElementById("mGarnish").textContent = `Украшение: ${activeCocktail.garnish}`;
    }

    document.querySelectorAll(".batch-btn[data-mult]").forEach(btn => {
      btn.addEventListener("click", () => {
        currentMult = Number(btn.dataset.mult);
        document.querySelectorAll(".batch-btn[data-mult]").forEach(b => {
          b.classList.toggle("active", Number(b.dataset.mult) === currentMult);
        });
        renderModal();
      });
    });

    document.getElementById("modalX").addEventListener("click", () => modalBg.classList.remove("open"));
    modalBg.addEventListener("click", e => { if (e.target === modalBg) modalBg.classList.remove("open"); });
    document.addEventListener("keydown", e => { if (e.key === "Escape") modalBg.classList.remove("open"); });

    // Шпаргалка для печати
    document.getElementById("cheatGrid").innerHTML = COCKTAILS.map(c => {
      const line = c.ings.map(([, ml, l]) => ml > 0 ? `${l} ${ml} мл` : l).join(" · ");
      return `<div class="cheat-item"><strong>${c.name}</strong> — ${line}<br><small>Украшение: ${c.garnish}</small></div>`;
    }).join("");

    window.addEventListener("resize", drawWires);
    initPositions();
    buildBoard();
  </script>
</body>
</html>
