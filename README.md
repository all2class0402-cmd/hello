<!DOCTYPE html>
<html lang="ja">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ハロー！プロジェクト 2択ソート（70名・メンバーカラー対応）</title>
<style>
  :root {
    --primary: #e91e63;
    --primary-dark: #c2185b;
    --bg: #fdf2f8;
    --card: #ffffff;
    --text: #1f2937;
    --muted: #6b7280;
    --border: #e5e7eb;
  }
  * { box-sizing: border-box; margin: 0; padding: 0; }
  body {
    font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, "Hiragino Kaku Gothic ProN", "Noto Sans JP", sans-serif;
    background: var(--bg);
    color: var(--text);
    line-height: 1.5;
    padding: 16px;
  }
  .container {
    max-width: 720px;
    margin: 0 auto;
    background: var(--card);
    border-radius: 16px;
    padding: 24px;
    box-shadow: 0 4px 20px rgba(233, 30, 99, 0.08);
  }
  h1 {
    font-size: 1.4rem;
    text-align: center;
    color: var(--primary-dark);
    margin-bottom: 8px;
  }
  .subtitle {
    text-align: center;
    font-size: 0.9rem;
    color: var(--muted);
    margin-bottom: 20px;
  }
  .hidden { display: none !important; }

  /* Start Screen */
  .section-title {
    font-size: 0.95rem;
    font-weight: bold;
    margin: 16px 0 8px;
  }
  .topn-group {
    display: flex;
    gap: 10px;
    margin-bottom: 12px;
  }
  .topn-btn {
    flex: 1;
    padding: 12px;
    border: 2px solid var(--border);
    border-radius: 10px;
    background: #fff;
    font-size: 1rem;
    font-weight: bold;
    cursor: pointer;
    transition: all 0.15s;
  }
  .topn-btn.active {
    border-color: var(--primary);
    background: #fce4ec;
    color: var(--primary-dark);
  }
  .group-actions {
    display: flex;
    gap: 8px;
    margin-bottom: 8px;
  }
  .small-btn {
    padding: 6px 12px;
    font-size: 0.85rem;
    border: 1px solid var(--border);
    border-radius: 6px;
    background: #f9fafb;
    cursor: pointer;
  }
  .group-list {
    display: grid;
    grid-template-columns: repeat(auto-fill, minmax(200px, 1fr));
    gap: 8px;
    margin-bottom: 20px;
  }
  .group-item {
    display: flex;
    align-items: center;
    gap: 8px;
    padding: 10px;
    border: 1px solid var(--border);
    border-radius: 8px;
    cursor: pointer;
    font-size: 0.9rem;
    user-select: none;
  }
  .group-item input { width: 18px; height: 18px; accent-color: var(--primary); }
  .primary-btn {
    width: 100%;
    padding: 14px;
    background: var(--primary);
    color: #fff;
    border: none;
    border-radius: 10px;
    font-size: 1.05rem;
    font-weight: bold;
    cursor: pointer;
  }
  .primary-btn:hover { background: var(--primary-dark); }
  .primary-btn:disabled { background: #d1d5db; cursor: not-allowed; }
  .info-note {
    font-size: 0.85rem;
    color: var(--primary-dark);
    text-align: center;
    margin-top: 8px;
  }

  /* Battle Screen */
  .progress-wrap { margin-bottom: 16px; }
  .progress-text {
    display: flex;
    justify-content: space-between;
    font-size: 0.85rem;
    color: var(--muted);
    margin-bottom: 6px;
  }
  .progress-bar {
    height: 10px;
    background: #f3f4f6;
    border-radius: 999px;
    overflow: hidden;
  }
  .progress-fill {
    height: 100%;
    background: var(--primary);
    width: 0%;
    transition: width 0.2s;
  }
  .battle-grid {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 12px;
    margin-bottom: 16px;
  }
  .member-card {
    background: #fff;
    border: 2px solid var(--border);
    border-radius: 14px;
    padding: 0 12px 24px;
    text-align: center;
    cursor: pointer;
    transition: transform 0.1s, border-color 0.15s, box-shadow 0.15s;
    display: flex;
    flex-direction: column;
    justify-content: flex-start;
    min-height: 170px;
    overflow: hidden;
    position: relative;
  }
  .member-card:hover {
    border-color: var(--primary);
    box-shadow: 0 6px 16px rgba(0,0,0,0.08);
    transform: translateY(-2px);
  }
  .color-bar {
    height: 12px;
    margin: 0 -12px 18px;
    border-bottom: 1px solid rgba(0,0,0,0.08);
  }
  .member-group {
    font-size: 0.8rem;
    color: var(--muted);
    margin-bottom: 6px;
  }
  .member-name {
    font-size: 1.4rem;
    font-weight: bold;
    color: var(--text);
    margin-bottom: 12px;
  }
  .color-badge {
    display: inline-flex;
    align-items: center;
    gap: 6px;
    margin: 0 auto;
    padding: 4px 10px;
    border-radius: 999px;
    font-size: 0.78rem;
    background: #f9fafb;
    border: 1px solid #e5e7eb;
    color: #374151;
  }
  .color-dot {
    width: 11px;
    height: 11px;
    border-radius: 50%;
    border: 1px solid rgba(0,0,0,0.2);
    flex-shrink: 0;
  }
  .battle-actions {
    display: flex;
    gap: 10px;
    justify-content: center;
  }
  .secondary-btn {
    padding: 10px 18px;
    border: 1px solid var(--border);
    border-radius: 8px;
    background: #fff;
    font-size: 0.9rem;
    cursor: pointer;
  }
  .secondary-btn:disabled { opacity: 0.4; cursor: not-allowed; }
  .hint {
    text-align: center;
    font-size: 0.8rem;
    color: var(--muted);
    margin-top: 10px;
  }

  /* Result Screen */
  .result-list {
    list-style: none;
    margin: 16px 0 20px;
    border: 1px solid var(--border);
    border-radius: 12px;
    overflow: hidden;
  }
  .result-item {
    display: flex;
    align-items: center;
    gap: 10px;
    padding: 12px 16px;
    border-bottom: 1px solid var(--border);
  }
  .result-item:last-child { border-bottom: none; }
  .rank-badge {
    width: 38px;
    font-weight: bold;
    color: var(--primary-dark);
    font-size: 1.05rem;
    flex-shrink: 0;
  }
  .res-color-dot {
    width: 14px;
    height: 14px;
    border-radius: 50%;
    border: 1px solid rgba(0,0,0,0.22);
    flex-shrink: 0;
  }
  .res-info {
    display: flex;
    flex-direction: column;
    flex: 1;
  }
  .res-name { font-weight: bold; font-size: 1.05rem; line-height: 1.3; }
  .res-color-name { font-size: 0.75rem; color: var(--muted); }
  .res-group { font-size: 0.82rem; color: var(--muted); text-align: right; }
  .result-actions { display: flex; flex-direction: column; gap: 10px; }
  .copy-msg {
    text-align: center;
    font-size: 0.85rem;
    color: #059669;
    min-height: 1.2em;
  }
  @media (max-width: 480px) {
    .member-name { font-size: 1.15rem; }
    .container { padding: 16px; }
  }
</style>
</head>
<body>
<div class="container">
  <h1>ハロー！プロジェクト 2択ソート</h1>
  <p class="subtitle">全7グループ・70名・メンバーカラー対応 / TOP10・TOP20・TOP30</p>

  <!-- スタート画面 -->
  <div id="start-screen">
    <div class="section-title">1. ランキング人数を選択</div>
    <div class="topn-group">
      <button type="button" class="topn-btn active" data-n="10">TOP 10</button>
      <button type="button" class="topn-btn" data-n="20">TOP 20</button>
      <button type="button" class="topn-btn" data-n="30">TOP 30</button>
    </div>

    <div class="section-title">2. 対象グループを選択</div>
    <div class="group-actions">
      <button type="button" class="small-btn" id="select-all-btn">全選択</button>
      <button type="button" class="small-btn" id="clear-all-btn">全解除</button>
    </div>
    <div class="group-list" id="group-list"></div>

    <button type="button" class="primary-btn" id="start-btn">ソートをスタート（70名）</button>
    <p class="info-note" id="start-note"></p>
  </div>

  <!-- 比較画面 -->
  <div id="battle-screen" class="hidden">
    <div class="progress-wrap">
      <div class="progress-text">
        <span id="battle-count">第1問</span>
        <span id="progress-label">0%</span>
      </div>
      <div class="progress-bar">
        <div class="progress-fill" id="progress-fill"></div>
      </div>
    </div>

    <div class="battle-grid">
      <div class="member-card" id="card-left" role="button" tabindex="0">
        <div class="color-bar" id="left-bar"></div>
        <div class="member-group" id="left-group"></div>
        <div class="member-name" id="left-name"></div>
        <div class="color-badge">
          <span class="color-dot" id="left-dot"></span>
          <span id="left-color-name"></span>
        </div>
      </div>
      <div class="member-card" id="card-right" role="button" tabindex="0">
        <div class="color-bar" id="right-bar"></div>
        <div class="member-group" id="right-group"></div>
        <div class="member-name" id="right-name"></div>
        <div class="color-badge">
          <span class="color-dot" id="right-dot"></span>
          <span id="right-color-name"></span>
        </div>
      </div>
    </div>

    <div class="battle-actions">
      <button type="button" class="secondary-btn" id="undo-btn" disabled>← 1つ戻る (Z)</button>
      <button type="button" class="secondary-btn" id="reset-btn">最初からやり直す</button>
    </div>
    <p class="hint">キーボードの「←」「→」キーでも選べます</p>
  </div>

  <!-- 結果画面 -->
  <div id="result-screen" class="hidden">
    <h2 id="result-title" style="text-align:center; font-size:1.2rem; color:#c2185b;"></h2>
    <ul class="result-list" id="result-list"></ul>
    <div class="result-actions">
      <button type="button" class="primary-btn" id="copy-btn">結果をコピーしてシェア</button>
      <div class="copy-msg" id="copy-msg"></div>
      <button type="button" class="secondary-btn" id="retry-btn">トップ画面に戻る</button>
    </div>
  </div>
</div>

<script>
(function() {
  const COLOR_HEX = {
    "ピュアレッド": "#e60012",
    "レッド": "#e60012",
    "イタリアンレッド": "#d91e18",
    "オレンジ": "#f39800",
    "デイジー": "#ffd400",
    "イエロー": "#ffe600",
    "マスタード": "#e0b000",
    "ミントグリーン": "#73d6a4",
    "グリーン": "#009944",
    "ライトグリーン": "#90d850",
    "ブライトグリーン": "#32cd32",
    "エメラルドグリーン": "#00a98f",
    "ブルー": "#0068b7",
    "ライトブルー": "#5ec2f2",
    "シーブルー": "#00a0e9",
    "ロイヤルブルー": "#1d3fa8",
    "ミディアムブルー": "#3b76c4",
    "パープル": "#8f4fa0",
    "ライトパープル": "#c099d8",
    "ホットピンク": "#ff3399",
    "ピンク": "#f49ac1",
    "ライトピンク": "#f8c0d8",
    "ピーチ": "#f7a8b8",
    "ミルクティー": "#d8bfa0",
    "ホワイト": "#ffffff",
    "白": "#ffffff"
  };

  const GROUPS = [
    {
      name: "モーニング娘。'26",
      members: [
        { name: "野中美希", colorName: "パープル" },
        { name: "岡村ほまれ", colorName: "デイジー" },
        { name: "山﨑愛生", colorName: "ブルー" },
        { name: "櫻井梨央", colorName: "ミルクティー" },
        { name: "井上春華", colorName: "ミントグリーン" },
        { name: "弓桁朱琴", colorName: "ピュアレッド" },
        { name: "杉原明紗", colorName: "ライトブルー" },
        { name: "安田美結", colorName: "グリーン" },
        { name: "鈴木もあ", colorName: "ホットピンク" },
        { name: "石川華望", colorName: "オレンジ" }
      ]
    },
    {
      name: "アンジュルム",
      members: [
        { name: "伊勢鈴蘭", colorName: "オレンジ" },
        { name: "為永幸音", colorName: "ピンク" },
        { name: "橋迫鈴", colorName: "ピュアレッド" },
        { name: "川名凜", colorName: "グリーン" },
        { name: "松本わかな", colorName: "ホワイト" },
        { name: "平山遊季", colorName: "ライトグリーン" },
        { name: "下井谷幸穂", colorName: "ホットピンク" },
        { name: "後藤花", colorName: "シーブルー" },
        { name: "長野桃羽", colorName: "イエロー" },
        { name: "吉田光里", colorName: "ブルー" },
        { name: "坂本葵花", colorName: "パープル" }
      ]
    },
    {
      name: "Juice=Juice",
      members: [
        { name: "段原瑠々", colorName: "オレンジ" },
        { name: "井上玲音", colorName: "白" },
        { name: "工藤由愛", colorName: "ピンク" },
        { name: "松永里愛", colorName: "ロイヤルブルー" },
        { name: "有澤一華", colorName: "ライトブルー" },
        { name: "入江里咲", colorName: "ライトパープル" },
        { name: "江端妃咲", colorName: "デイジー" },
        { name: "石山咲良", colorName: "パープル" },
        { name: "遠藤彩加里", colorName: "ミントグリーン" },
        { name: "川嶋美楓", colorName: "ピュアレッド" },
        { name: "林仁愛", colorName: "ブライトグリーン" }
      ]
    },
    {
      name: "つばきファクトリー",
      members: [
        { name: "谷本安美", colorName: "ライトパープル" },
        { name: "小野瑞歩", colorName: "エメラルドグリーン" },
        { name: "小野田紗栞", colorName: "ピーチ" },
        { name: "河西結心", colorName: "パープル" },
        { name: "福田真琳", colorName: "ロイヤルブルー" },
        { name: "豫風瑠乃", colorName: "マスタード" },
        { name: "石井泉羽", colorName: "ホワイト" },
        { name: "村田結生", colorName: "ライトピンク" },
        { name: "土居楓奏", colorName: "ブライトグリーン" },
        { name: "西村乙輝", colorName: "イエロー" }
      ]
    },
    {
      name: "BEYOOOOONDS",
      members: [
        { name: "西田汐里", colorName: "ホットピンク" },
        { name: "江口紗耶", colorName: "デイジー" },
        { name: "大坪茉乃", colorName: "ライトグリーン" },
        { name: "杉山結菜", colorName: "レッド" },
        { name: "前田こころ", colorName: "シーブルー" },
        { name: "岡村美波", colorName: "ピンク" },
        { name: "清野桃々姫", colorName: "オレンジ" },
        { name: "小島はな", colorName: "ホワイト" },
        { name: "平井美葉", colorName: "パープル" },
        { name: "小林萌花", colorName: "グリーン" },
        { name: "里吉うたの", colorName: "ミディアムブルー" }
      ]
    },
    {
      name: "OCHA NORMA",
      members: [
        { name: "斉藤円香", colorName: "シーブルー" },
        { name: "広本瑠璃", colorName: "イエロー" },
        { name: "米村姫良々", colorName: "イタリアンレッド" },
        { name: "窪田七海", colorName: "ピンク" },
        { name: "中山夏月姫", colorName: "ホワイト" },
        { name: "西﨑美空", colorName: "パープル" },
        { name: "北原もも", colorName: "ライトグリーン" },
        { name: "筒井澪心", colorName: "ロイヤルブルー" }
      ]
    },
    {
      name: "ロージークロニクル",
      members: [
        { name: "橋田歩果", colorName: "ホワイト" },
        { name: "吉田姫杷", colorName: "ピュアレッド" },
        { name: "小野田華凜", colorName: "ピンク" },
        { name: "村越彩菜", colorName: "ライトパープル" },
        { name: "植村葉純", colorName: "オレンジ" },
        { name: "松原ユリヤ", colorName: "ライトブルー" },
        { name: "島川波菜", colorName: "ブライトグリーン" },
        { name: "上村麗菜", colorName: "イエロー" },
        { name: "相馬優芽", colorName: "ブルー" }
      ]
    }
  ];

  const ALL_MEMBERS = [];
  let nextId = 1;
  GROUPS.forEach(g => {
    g.members.forEach(m => {
      ALL_MEMBERS.push({
        id: nextId++,
        name: m.name,
        group: g.name,
        colorName: m.colorName,
        hex: COLOR_HEX[m.colorName] || "#e5e7eb"
      });
    });
  });

  // State
  let selectedTopN = 10;
  let state = null;
  let history = [];

  // DOM
  const startScreen = document.getElementById("start-screen");
  const battleScreen = document.getElementById("battle-screen");
  const resultScreen = document.getElementById("result-screen");
  const groupListEl = document.getElementById("group-list");
  const startBtn = document.getElementById("start-btn");
  const startNote = document.getElementById("start-note");

  const battleCountEl = document.getElementById("battle-count");
  const progressLabelEl = document.getElementById("progress-label");
  const progressFillEl = document.getElementById("progress-fill");

  const leftBarEl = document.getElementById("left-bar");
  const leftGroupEl = document.getElementById("left-group");
  const leftNameEl = document.getElementById("left-name");
  const leftDotEl = document.getElementById("left-dot");
  const leftColorNameEl = document.getElementById("left-color-name");

  const rightBarEl = document.getElementById("right-bar");
  const rightGroupEl = document.getElementById("right-group");
  const rightNameEl = document.getElementById("right-name");
  const rightDotEl = document.getElementById("right-dot");
  const rightColorNameEl = document.getElementById("right-color-name");

  const cardLeft = document.getElementById("card-left");
  const cardRight = document.getElementById("card-right");
  const undoBtn = document.getElementById("undo-btn");

  const resultTitleEl = document.getElementById("result-title");
  const resultListEl = document.getElementById("result-list");
  const copyMsgEl = document.getElementById("copy-msg");

  // Render group checkboxes
  GROUPS.forEach(g => {
    const label = document.createElement("label");
    label.className = "group-item";
    const cb = document.createElement("input");
    cb.type = "checkbox";
    cb.checked = true;
    cb.value = g.name;
    cb.addEventListener("change", updateStartInfo);
    const span = document.createElement("span");
    span.textContent = g.name + " (" + g.members.length + ")";
    label.appendChild(cb);
    label.appendChild(span);
    groupListEl.appendChild(label);
  });

  document.querySelectorAll(".topn-btn").forEach(btn => {
    btn.addEventListener("click", () => {
      document.querySelectorAll(".topn-btn").forEach(b => b.classList.remove("active"));
      btn.classList.add("active");
      selectedTopN = parseInt(btn.dataset.n, 10);
      updateStartInfo();
    });
  });

  document.getElementById("select-all-btn").addEventListener("click", () => {
    groupListEl.querySelectorAll("input").forEach(cb => cb.checked = true);
    updateStartInfo();
  });

  document.getElementById("clear-all-btn").addEventListener("click", () => {
    groupListEl.querySelectorAll("input").forEach(cb => cb.checked = false);
    updateStartInfo();
  });

  function getSelectedMembers() {
    const checked = new Set(
      Array.from(groupListEl.querySelectorAll("input:checked")).map(cb => cb.value)
    );
    return ALL_MEMBERS.filter(m => checked.has(m.group));
  }

  function updateStartInfo() {
    const members = getSelectedMembers();
    const count = members.length;
    startBtn.disabled = count < 2;
    if (count < 2) {
      startBtn.textContent = "2名以上になるようグループを選択してください";
      startNote.textContent = "";
    } else {
      const k = Math.min(selectedTopN, count);
      startBtn.textContent = "ソートをスタート（" + count + "名 / TOP " + k + "）";
      startNote.textContent = count < selectedTopN
        ? "※選択人数が" + selectedTopN + "名未満のため、TOP " + count + "として実行します。"
        : "";
    }
  }

  function shuffle(arr) {
    const a = arr.slice();
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  }

  function cloneState(s) {
    return {
      k: s.k,
      runs: s.runs.map(r => r.slice()),
      nextRuns: s.nextRuns.map(r => r.slice()),
      left: s.left ? s.left.slice() : null,
      right: s.right ? s.right.slice() : null,
      merged: s.merged.slice(),
      i: s.i,
      j: s.j,
      comparisons: s.comparisons,
      totalWork: s.totalWork,
      doneWork: s.doneWork
    };
  }

  function startSort() {
    const members = shuffle(getSelectedMembers());
    if (members.length < 2) return;
    const k = Math.min(selectedTopN, members.length);

    let simSizes = members.map(() => 1);
    let est = 0;
    while (simSizes.length > 1) {
      const next = [];
      for (let i = 0; i < simSizes.length; i += 2) {
        if (i + 1 < simSizes.length) {
          const outLen = Math.min(k, simSizes[i] + simSizes[i + 1]);
          est += Math.max(1, outLen - 1);
          next.push(outLen);
        } else {
          next.push(simSizes[i]);
        }
      }
      simSizes = next;
    }

    state = {
      k: k,
      runs: members.map(m => [m]),
      nextRuns: [],
      left: null,
      right: null,
      merged: [],
      i: 0,
      j: 0,
      comparisons: 0,
      totalWork: Math.max(1, est),
      doneWork: 0
    };
    history = [];

    showScreen("battle");
    advanceMerge();
  }

  function advanceMerge() {
    while (true) {
      if (state.left && state.right) {
        if (state.merged.length >= state.k || state.i >= state.left.length || state.j >= state.right.length) {
          while (state.merged.length < state.k && state.i < state.left.length) {
            state.merged.push(state.left[state.i++]);
          }
          while (state.merged.length < state.k && state.j < state.right.length) {
            state.merged.push(state.right[state.j++]);
          }
          state.nextRuns.push(state.merged);
          state.left = null;
          state.right = null;
          state.merged = [];
          state.i = 0;
          state.j = 0;
          continue;
        } else {
          renderBattle();
          return;
        }
      }

      if (state.runs.length >= 2) {
        state.left = state.runs.shift();
        state.right = state.runs.shift();
        state.merged = [];
        state.i = 0;
        state.j = 0;
        continue;
      }

      if (state.runs.length === 1) {
        state.nextRuns.push(state.runs.shift());
      }

      if (state.nextRuns.length <= 1) {
        renderResult(state.nextRuns[0] || []);
        return;
      }

      state.runs = state.nextRuns;
      state.nextRuns = [];
    }
  }

  function choose(side) {
    if (!state || !state.left || !state.right) return;
    history.push(cloneState(state));
    state.comparisons++;
    state.doneWork++;

    if (side === "left") {
      state.merged.push(state.left[state.i++]);
    } else {
      state.merged.push(state.right[state.j++]);
    }
    advanceMerge();
  }

  function undo() {
    if (history.length === 0) return;
    state = history.pop();
    renderBattle();
  }

  function renderBattle() {
    const L = state.left[state.i];
    const R = state.right[state.j];

    leftBarEl.style.background = L.hex;
    leftGroupEl.textContent = L.group;
    leftNameEl.textContent = L.name;
    leftDotEl.style.background = L.hex;
    leftColorNameEl.textContent = L.colorName;

    rightBarEl.style.background = R.hex;
    rightGroupEl.textContent = R.group;
    rightNameEl.textContent = R.name;
    rightDotEl.style.background = R.hex;
    rightColorNameEl.textContent = R.colorName;

    const pct = Math.min(99, Math.round((state.doneWork / state.totalWork) * 100));
    battleCountEl.textContent = "第" + (state.comparisons + 1) + "問";
    progressLabelEl.textContent = pct + "%";
    progressFillEl.style.width = pct + "%";
    undoBtn.disabled = history.length === 0;
  }

  function renderResult(ranking) {
    const top = ranking.slice(0, state.k);
    resultTitleEl.textContent = "あなたのハロプロ TOP " + top.length;
    resultListEl.innerHTML = "";
    top.forEach((m, idx) => {
      const li = document.createElement("li");
      li.className = "result-item";
      li.innerHTML =
        '<span class="rank-badge">' + (idx + 1) + '位</span>' +
        '<span class="res-color-dot"></span>' +
        '<div class="res-info">' +
          '<span class="res-name"></span>' +
          '<span class="res-color-name"></span>' +
        '</div>' +
        '<span class="res-group"></span>';
      li.querySelector(".res-color-dot").style.background = m.hex;
      li.querySelector(".res-name").textContent = m.name;
      li.querySelector(".res-color-name").textContent = m.colorName;
      li.querySelector(".res-group").textContent = m.group;
      resultListEl.appendChild(li);
    });
    copyMsgEl.textContent = "";
    showScreen("result");

    document.getElementById("copy-btn").onclick = () => {
      const lines = ["【ハロー！プロジェクト 2択ソート TOP" + top.length + "】"];
      top.forEach((m, idx) => {
        lines.push((idx + 1) + "位: " + m.name + "（" + m.group + " / " + m.colorName + "）");
      });
      const text = lines.join("\n");
      if (navigator.clipboard && navigator.clipboard.writeText) {
        navigator.clipboard.writeText(text).then(() => {
          copyMsgEl.textContent = "コピーしました！";
        }).catch(() => {
          copyMsgEl.textContent = "コピーに失敗しました。手動で選択してください。";
        });
      } else {
        const ta = document.createElement("textarea");
        ta.value = text;
        document.body.appendChild(ta);
        ta.select();
        document.execCommand("copy");
        document.body.removeChild(ta);
        copyMsgEl.textContent = "コピーしました！";
      }
    };
  }

  function showScreen(name) {
    startScreen.classList.toggle("hidden", name !== "start");
    battleScreen.classList.toggle("hidden", name !== "battle");
    resultScreen.classList.toggle("hidden", name !== "result");
  }

  startBtn.addEventListener("click", startSort);
  cardLeft.addEventListener("click", () => choose("left"));
  cardRight.addEventListener("click", () => choose("right"));
  undoBtn.addEventListener("click", undo);
  document.getElementById("reset-btn").addEventListener("click", () => showScreen("start"));
  document.getElementById("retry-btn").addEventListener("click", () => showScreen("start"));

  document.addEventListener("keydown", e => {
    if (battleScreen.classList.contains("hidden")) return;
    if (e.key === "ArrowLeft") choose("left");
    else if (e.key === "ArrowRight") choose("right");
    else if (e.key.toLowerCase() === "z") undo();
  });

  updateStartInfo();
})();
</script>
</body>
</html>
