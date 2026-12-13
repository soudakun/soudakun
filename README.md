<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="color-scheme" content="dark" />
<link rel="icon" href="data:," />
<title>中央線 列車運行ゲーム</title>
<style>
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; height: 100%; }
body {
  background: #050506; color: #f2f2f2;
  font-family: "Hiragino Kaku Gothic ProN", "Hiragino Sans", "Noto Sans JP", "Yu Gothic", sans-serif;
  -webkit-tap-highlight-color: transparent;
  overflow: hidden;
}
button, select { font-family: inherit; cursor: pointer; }
button:disabled { cursor: not-allowed; opacity: .38; }

/* ===== 1画面レイアウト（縦スクロールなし・配線図を最大化） ===== */
.wrap {
  height: 100dvh; display: flex; flex-direction: column; gap: 5px;
  padding: 5px 7px calc(5px + max(env(safe-area-inset-bottom, 0px), var(--bottom-padding, 0px)));
  max-width: 1800px; margin: 0 auto;
}
.topbar, .subbar, .bottombar {
  flex: 0 0 auto; display: flex; align-items: center; gap: 6px;
  background: #17181a; border: 1px solid #33353a; border-radius: 9px;
  padding: 4px 6px; white-space: nowrap; overflow: hidden;
}
.spacer { flex: 1 1 auto; min-width: 2px; }
.pill {
  display: inline-flex; align-items: center; gap: 5px; flex: 0 0 auto;
  background: #232529; border: 1px solid #3c3f46; border-radius: 7px;
  padding: 0 11px; height: 40px; font-size: 15px; font-weight: 700;
}
.pill small { font-weight: 400; color: #b9bcc4; font-size: 12px; }
.btn {
  background: #232529; color: #f2f2f2; border: 1px solid #3c3f46; border-radius: 7px;
  padding: 0 13px; height: 40px; font-size: 15px; font-weight: 700; flex: 0 0 auto;
}
.btn:active { background: #33363d; }
.btn.orange { background: #c85a00; border-color: #e07a1e; }
.btn.green { background: #1f7a3a; border-color: #35a355; }
.btn.warn-on { background: #8a5a00; border-color: #ffb020; color: #ffe9b8; }
.btn.active { background: #3d2c05; border-color: #ffd23c; color: #ffe9b8; }
.clock { font-size: 24px; font-weight: 800; letter-spacing: 1px; font-variant-numeric: tabular-nums; }
select.btn { appearance: none; -webkit-appearance: none; padding-right: 21px;
  background-image: linear-gradient(45deg, transparent 50%, #ccc 50%), linear-gradient(135deg, #ccc 50%, transparent 50%);
  background-position: calc(100% - 13px) 55%, calc(100% - 8px) 55%;
  background-size: 5px 5px; background-repeat: no-repeat; }
select.btn option { background: #232529; }
#sel-mode { max-width: 196px; }

/* ===== トラブルバナー（2段目） ===== */
.banner {
  flex: 1 1 auto; min-width: 0; display: flex; align-items: center; gap: 8px;
  border-radius: 7px; padding: 0 11px; height: 40px;
  font-size: 15.5px; font-weight: 700; border: 1px solid #2c5c38; background: #101a12; color: #bfe8c9;
  overflow: hidden;
}
.banner.incident {
  border-color: #ffb020; color: #ffe9b8; background: #1d1807;
  background-image: repeating-linear-gradient(-45deg, rgba(255,176,32,.16) 0 14px, transparent 14px 28px);
}
.banner .tag { background: #ffb020; color: #1a1200; border-radius: 4px; padding: 2px 8px; font-size: 13px; flex: 0 0 auto; }
.banner .tag.ok { background: #2e9e52; color: #fff; }
.banner .msg { overflow: hidden; text-overflow: ellipsis; }
.banner .sub { font-weight: 400; font-size: 12.5px; opacity: .85; overflow: hidden; text-overflow: ellipsis; }
.banner .btn { height: 32px; font-size: 13.5px; padding: 0 10px; }

/* ===== 配線図（横スクロール） ===== */
.board-box {
  flex: 1 1 auto; min-height: 0; background: #101112; border: 1px solid #33353a; border-radius: 9px;
  overflow-x: auto; overflow-y: hidden; position: relative;
  scrollbar-width: thin; scrollbar-color: #4a4d54 #101112;
  cursor: grab; touch-action: pan-x pan-y;
}
.board-box:active { cursor: grabbing; }
.board-box::-webkit-scrollbar { height: 8px; }
.board-box::-webkit-scrollbar-thumb { background: #4a4d54; border-radius: 4px; }
.board-box::-webkit-scrollbar-track { background: #101112; }
.board-inner { margin: 0 auto; }
svg.board { display: block; }
svg.board [data-train], svg.board [data-station] { cursor: pointer; }

/* ===== 下部バー ===== */
.bottombar { font-size: 15px; }
.sel-info { flex: 0 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; font-weight: 700; }
.sel-info .hint { font-weight: 400; color: #9a9ea8; font-size: 12.5px; }
.sel-info .late { color: #ff7b7b; }
.ticker {
  flex: 1 1 auto; min-width: 0; display: flex; align-items: center; gap: 8px;
  border: 1px solid #ffb020; border-radius: 7px; padding: 0 11px; height: 40px; overflow: hidden;
}
.ticker .tag { background: #ffb020; color: #1a1200; font-weight: 800; border-radius: 4px; padding: 1px 8px; flex: 0 0 auto; font-size: 13.5px; }
.ticker .time { color: #9a9ea8; font-variant-numeric: tabular-nums; flex: 0 0 auto; }
.ticker .text { overflow: hidden; text-overflow: ellipsis; }

/* ===== 列車×駅 指示メニュー（スクロールなしで全項目表示） ===== */
.menu {
  position: fixed; z-index: 40; width: min(384px, 96vw);
  max-height: calc(100dvh - 14px); overflow: hidden;
  background: #17181a; border: 1px solid #55585f; border-radius: 12px;
  box-shadow: 0 14px 44px rgba(0,0,0,.78); padding: 11px;
  display: none;
}
.menu.open { display: block; }
.menu-head { display: flex; align-items: center; gap: 8px; }
.menu-title { flex: 1; font-size: 18px; font-weight: 800; color: #ffd23c; line-height: 1.3; }
.menu-close { flex: 0 0 auto; width: 36px; height: 36px; border-radius: 7px; background: #232529; color: #fff; border: 1px solid #3c3f46; font-size: 16px; }
.menu-sub { font-size: 13px; color: #c9ccd4; line-height: 1.5; margin: 3px 0 9px; }
.menu-sub .late { color: #ff7b7b; font-weight: 800; }
.menu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; }
.menu-item {
  display: flex; align-items: center; gap: 6px; width: 100%; text-align: left;
  background: #101112; color: #f2f2f2; border: 1px solid #3a3d43; border-radius: 9px;
  padding: 8px 10px; font-size: 16px; font-weight: 800; min-height: 48px;
}
.menu-item:active:not(:disabled) { background: #26282c; }
.menu-item .desc { display: block; font-size: 11px; font-weight: 400; color: #9a9ea8; margin-top: 1px; line-height: 1.4; }
.menu-item .grow { flex: 1; min-width: 0; }
.menu-item .badge { flex: 0 0 auto; font-size: 11.5px; font-weight: 800; border-radius: 5px; padding: 2px 7px; background: #2c2e33; color: #b9bcc4; }
.menu-item .badge.on { background: #8a5a00; color: #ffe9b8; border: 1px solid #ffb020; }
.menu-item .badge.plan { background: #173a63; color: #a9d2ff; border: 1px solid #4da3ff; }
.menu-item.danger { border-color: #6e2a2a; color: #ffb3b3; }
.menu-item.confirm { background: #8c1d22; color: #fff; border-color: #ff5a5a; }
.menu-item.wide { grid-column: 1 / -1; }
.enpatsu { grid-column: 1 / -1; display: flex; align-items: center; gap: 8px; background: #101112; border: 1px solid #3a3d43; border-radius: 9px; padding: 5px 10px; min-height: 48px; }
.enpatsu .grow { flex: 1; font-size: 16px; font-weight: 800; }
.enpatsu .desc { display: block; font-size: 11px; font-weight: 400; color: #9a9ea8; }
.enpatsu button { width: 42px; height: 38px; border-radius: 7px; background: #232529; color: #fff; border: 1px solid #3c3f46; font-size: 19px; font-weight: 800; }
.enpatsu .val { min-width: 54px; text-align: center; font-weight: 800; font-variant-numeric: tabular-nums; }
.menu-note { font-size: 11.5px; color: #9a9ea8; line-height: 1.45; margin: 8px 2px 0; }

/* ===== モーダル ===== */
.overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,.78); z-index: 50;
  display: none; align-items: center; justify-content: center; padding: 12px;
}
.overlay.open { display: flex; }
.modal {
  background: #1a1b1e; border: 1px solid #45484f; border-radius: 14px;
  max-width: 660px; width: 100%; max-height: 94dvh; overflow-y: auto; padding: 16px 18px 14px;
}
.modal h2 { margin: 0 0 8px; font-size: 22px; }
.modal p, .modal li { font-size: 14.5px; line-height: 1.65; color: #e6e7ea; }
.modal ul { margin: 6px 0; padding-left: 1.3em; }
.modal .btnrow { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.modal .btnrow button { flex: 1 1 40%; font-size: 16px; height: 48px; background: #232529; color: #f2f2f2; border: 1px solid #3c3f46; border-radius: 8px; font-weight: 700; }
.modal .btnrow button.blue { background: #1c5fd6; border-color: #2f74e8; }
.type-tag { display: inline-block; border: 2px solid; border-radius: 6px; padding: 0 7px; font-weight: 800; font-size: 13.5px; line-height: 1.5; vertical-align: 1px; }
.legend-dot { display: inline-block; width: 11px; height: 11px; border-radius: 50%; margin-right: 5px; vertical-align: -1px; }
.chips { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 8px; }
.chip {
  background: #101112; border: 2px solid #e07a1e; color: #fff; border-radius: 8px;
  padding: 5px 11px; font-size: 16px; font-weight: 800; line-height: 1.3; text-align: left; min-height: 46px;
}
.chip small { display: block; font-size: 11px; font-weight: 400; color: #b9bcc4; }
.chip.sel { background: #3d2c05; border-color: #ffd23c !important; }
.chip .late { color: #ff7b7b; font-weight: 800; }
.chip .held { color: #ffd23c; font-weight: 800; }
.chip .failed { color: #ff7b7b; font-weight: 800; }

/* ===== 縦向きオーバーレイ ===== */
.rotate {
  position: fixed; inset: 0; z-index: 100; display: none;
  background: rgba(3,3,4,.94); color: #fff;
  flex-direction: column; align-items: center; justify-content: center;
  text-align: center; padding: 28px 24px;
}
.rotate h2 { font-size: clamp(21px, 6.2vw, 27px); margin: 22px 0 12px; line-height: 1.4; white-space: nowrap; }
.rotate p { font-size: 16px; line-height: 1.8; color: #e6e7ea; margin: 4px 0; max-width: 430px; }
.rotate button {
  margin-top: 26px; min-width: 220px; height: 54px; font-size: 17px; font-weight: 700;
  background: #232529; color: #fff; border: 1px solid #6d7078; border-radius: 10px;
}
@media (orientation: portrait) and (max-width: 900px) {
  .rotate:not(.dismissed) { display: flex; }
}
.rotate-icon { animation: tilt 2.2s ease-in-out infinite; transform-origin: 50% 50%; }
@keyframes tilt {
  0%, 18% { transform: rotate(0deg); }
  55%, 82% { transform: rotate(-90deg); }
  100% { transform: rotate(0deg); }
}
@media (prefers-reduced-motion: reduce) { .rotate-icon { animation: none; } }

/* ===== 小さい横画面での圧縮（メニューはスクロールなしで収める） ===== */
@media (max-height: 500px) {
  .wrap { gap: 4px; padding-top: 4px; }
  .pill, .btn, .banner, .ticker { height: 34px; font-size: 13.5px; }
  .banner .btn { height: 27px; font-size: 12.5px; }
  .clock { font-size: 19px; }
  .bottombar { font-size: 13.5px; }
  .menu { padding: 8px 10px; }
  .menu-title { font-size: 16px; }
  .menu-close { width: 31px; height: 31px; }
  .menu-sub { font-size: 12px; margin-bottom: 6px; line-height: 1.4; }
  .menu-grid { gap: 5px; }
  .menu-item, .enpatsu { min-height: 40px; padding: 5px 9px; font-size: 14.5px; }
  .menu-item .desc, .enpatsu .desc { font-size: 10.5px; }
  .enpatsu button { width: 36px; height: 32px; }
  .menu-note { margin-top: 5px; font-size: 10.5px; }
}
@media (max-width: 980px) {
  .topbar .pill.hide-xs { display: none !important; }
  #sel-mode { max-width: 152px; }
}
@media (max-width: 820px) {
  .hide-sm { display: none !important; }
  .pill, .btn { padding: 0 8px; }
  .banner .sub { display: none; }
}
@media (max-width: 640px) {
  .hide-xs { display: none !important; }
  #btn-trains { display: none; }
  #sel-mode { display: none; } /* 狭い画面では凡例メニューからダイヤ切替 */
  .topbar, .subbar, .bottombar { gap: 4px; padding: 4px; }
  .pill, .btn { padding: 0 7px; font-size: 12.5px; }
  select.btn { padding-right: 16px; }
  .clock { font-size: 16px; letter-spacing: 0; }
  .banner { font-size: 12.5px; padding: 0 7px; }
  .ticker { font-size: 12.5px; padding: 0 7px; gap: 5px; }
  .sel-info { font-size: 12.5px; }
}
@media (max-width: 480px) {
  .topbar { gap: 2px; }
  .pill, .btn { padding: 0 5px; font-size: 11.5px; }
  select.btn { padding-right: 15px; }
  .clock { font-size: 13.5px; }
}
</style>
</head>
<body>
<div class="wrap">

  <!-- 上部バー -->
  <div class="topbar">
    <span class="pill hide-xs">中央線 <small>東京〜三鷹</small></span>
    <select class="btn" id="sel-mode" aria-label="ダイヤ切替">
      <option value="real" selected>実ダイヤ 朝ラッシュ</option>
      <option value="fiction">架空ダイヤ</option>
    </select>
    <button class="btn" id="btn-fit" type="button">全体を見る</button>
    <button class="btn" id="btn-trains" type="button">列車一覧</button>
    <span class="spacer"></span>
    <span class="pill clock" id="clock">07:30:00</span>
    <button class="btn green" id="btn-pause" type="button">▶ 開始</button>
    <button class="btn" id="btn-step" type="button" title="1分早送り">+1分</button>
    <select class="btn" id="sel-speed" aria-label="速度切替">
      <option value="1">1x</option>
      <option value="5">5x</option>
      <option value="20" selected>20x</option>
      <option value="60">60x</option>
    </select>
    <button class="btn hide-sm" id="btn-restart" type="button">↻ 最初から</button>
    <button class="btn" id="btn-help" type="button">凡例?</button>
  </div>

  <!-- 2段目: トラブルバナー -->
  <div class="subbar">
    <div class="banner" id="banner"></div>
  </div>

  <!-- 配線図（横スクロール） -->
  <div class="board-box" id="board-box">
    <div class="board-inner" id="board-inner">
      <svg class="board" id="board" viewBox="0 0 3180 460" role="img" aria-label="中央線 東京〜三鷹 配線図"></svg>
    </div>
  </div>

  <!-- 下部バー: 選択列車 + テロップ -->
  <div class="bottombar">
    <span class="sel-info" id="sel-info"></span>
    <div class="ticker" aria-live="polite">
      <span class="tag">運行情報</span>
      <span class="time" id="ticker-time">07:30</span>
      <span class="text" id="ticker-text">平日朝ラッシュの実ダイヤで運転しています。</span>
    </div>
  </div>
</div>

<!-- 列車×駅 指示メニュー -->
<div class="menu" id="menu" role="dialog" aria-label="列車への指示メニュー"></div>

<!-- モーダル -->
<div class="overlay" id="overlay">
  <div class="modal" id="modal" role="dialog" aria-modal="true"></div>
</div>

<!-- 縦向きオーバーレイ -->
<div class="rotate" id="rotate">
  <svg class="rotate-icon" width="150" height="96" viewBox="0 0 150 96" aria-hidden="true">
    <rect x="14" y="16" width="104" height="62" rx="12" fill="none" stroke="#fff" stroke-width="6"/>
    <line x1="104" y1="36" x2="104" y2="58" stroke="#fff" stroke-width="6" stroke-linecap="round"/>
    <path d="M126 22 A 34 34 0 0 1 132 66" fill="none" stroke="#ffb020" stroke-width="7" stroke-linecap="round"/>
    <polygon points="118,58 144,58 131,82" fill="#ffb020"/>
  </svg>
  <h2>画面を横向きにしてください</h2>
  <p>このゲームは横に長い線路を見ながら遊びます。スマホは横向きで遊んでください。</p>
  <p>(画面の自動回転をオフにしているときは、オンにしてください)</p>
  <button id="btn-rotate-dismiss" type="button">このまま続ける</button>
</div>

<script>
"use strict";
/* ============================================================
   中央線 列車運行ゲーム（東京〜三鷹）
   既定は平日朝ラッシュ実ダイヤ（7:30開始）: JR東日本駅時刻表
   （2026年12月号データ）の東京駅下り・三鷹駅上り・新宿駅上りの
   平日発車時刻を参照。秒・番線・運用・三鷹通過時刻は推定で、
   駅間所要・停車時間はゲーム用に簡略化している。
   架空ダイヤモードも切替可能。
   種別: 快速 / 中央特快 / 青梅特快 / 特別快速（停車駅が異なる）
   折返し可能駅: 東京・新宿・中野・三鷹
   トラブル: 信号故障 / 非常停止ボタン押下 / 線路内人立ち入り /
             車両故障 / 踏切内車立ち往生
   ============================================================ */
var STATIONS = [
  { name: "東京",     pos: 0.0,  turnback: true },
  { name: "神田",     pos: 1.3 },
  { name: "御茶ノ水", pos: 2.6 },
  { name: "四ツ谷",   pos: 6.6 },
  { name: "新宿",     pos: 10.3, turnback: true },
  { name: "中野",     pos: 14.7, turnback: true },
  { name: "高円寺",   pos: 17.5 },
  { name: "阿佐ケ谷", pos: 19.1 },
  { name: "荻窪",     pos: 20.6 },
  { name: "西荻窪",   pos: 22.5 },
  { name: "吉祥寺",   pos: 24.1 },
  { name: "三鷹",     pos: 26.1, turnback: true }
];
var LAST = STATIONS.length - 1;
var LINE_END = STATIONS[LAST].pos;
var SEG_RUN = [2, 2, 4, 4, 4, 3, 2, 2, 2, 2, 2]; // 駅間所要（分・快速基準）
var DWELL = 0.5;
var TURNBACK_TIME = 3;
var CAPACITY = 1600;
var START_MIN = 7 * 60 + 30; // 実ダイヤ7:30開始（架空は11:00）
var ACCEL = 1.6, BRAKE = 1.4;
var MIN_GAP = 0.38;

/* 種別定義。stops は駅indexごとの停車可否（東京〜三鷹間の実態に寄せた簡略版）
   中央特快・青梅特快はこの区間では同じ停車駅で、行き先が異なる。
   特別快速は荻窪・吉祥寺も通過する。 */
function stopsExcept(skip) {
  var a = [];
  for (var i = 0; i <= LAST; i++) a.push(skip.indexOf(i) < 0);
  return a;
}
var TYPES = {
  rapid:   { key: "rapid",   name: "快速",     short: "快",   color: "#e07a1e",
             destDown: "三鷹", stops: stopsExcept([]),           runFactor: 1.0,  vmax: 1.5 },
  chuo:    { key: "chuo",    name: "中央特快", short: "中特", color: "#4da3ff",
             destDown: "高尾", stops: stopsExcept([6, 7, 9]),    runFactor: 0.88, vmax: 1.6 },
  ome:     { key: "ome",     name: "青梅特快", short: "青特", color: "#2ecc71",
             destDown: "青梅", stops: stopsExcept([6, 7, 9]),    runFactor: 0.88, vmax: 1.6 },
  special: { key: "special", name: "特別快速", short: "特快", color: "#c084fc",
             destDown: "高尾", stops: stopsExcept([6, 7, 8, 9, 10]), runFactor: 0.85, vmax: 1.7 },
  /* 平日朝上りのみ: 国分寺〜新宿ノンストップ（三鷹・中野も通過）、新宿以東は各駅停車 */
  commuter: { key: "commuter", name: "通勤特快", short: "通特", color: "#ff4081",
             destDown: "高尾", stops: stopsExcept([5, 6, 7, 8, 9, 10, 11]), runFactor: 0.8, vmax: 1.8 },
  kaiji:   { key: "kaiji",   name: "特急かいじ", short: "特か", color: "#ab7bff",
             destDown: "甲府", stops: stopsExcept([1, 2, 3, 5, 6, 7, 8, 9, 10, 11]), runFactor: 0.78, vmax: 1.9 }
};
var TYPE_ORDER = ["rapid", "chuo", "ome", "special"];       // 架空ダイヤ
var REAL_TYPE_ORDER = ["rapid", "commuter", "kaiji"];        // 平日朝ラッシュに実在する種別
function modeTypeOrder() { return S && S.mode === "real" ? REAL_TYPE_ORDER : TYPE_ORDER; }

/* 駅間オフセット（種別・方向ごと。始発駅出発からの到着/出発時刻） */
function legOffsets(dir, type) {
  var offs = [], t = 0, i, idx, order = [];
  for (i = 0; i <= LAST; i++) order.push(dir > 0 ? i : LAST - i);
  for (i = 0; i < order.length; i++) {
    idx = order[i];
    if (i === 0) { offs[idx] = { arr: 0, dep: 0 }; }
    else {
      var seg = dir > 0 ? idx - 1 : idx;
      t += SEG_RUN[seg] * type.runFactor;
      var arr = t;
      var isTerm = i === order.length - 1;
      t += (!isTerm && type.stops[idx]) ? DWELL : 0;
      offs[idx] = { arr: arr, dep: t };
    }
  }
  return offs;
}
var OFFSETS = {};
Object.keys(TYPES).forEach(function (k) {
  OFFSETS[k] = { down: legOffsets(1, TYPES[k]), up: legOffsets(-1, TYPES[k]) };
});
function offsets(tr) { return OFFSETS[tr.type][tr.dir > 0 ? "down" : "up"]; }

/* ---------- 平日朝ラッシュ実ダイヤ（公開発車時刻を参照） ----------
   下り: 東京駅発車時刻と行き先（無印は高尾行き）。
   上り快速: 三鷹駅発車時刻（全て東京行き）。
   通勤特快・特急かいじ: 新宿駅発車時刻から三鷹通過時刻を推定（新宿発の13分前／12分前）。
   列車表示の数字は発車時刻（例: 快734 = 東京7:34発）で、実在の列車番号ではない。 */
var REAL_DOWN = [ // [東京発(HMM), 行き先]
  [701,"高尾"],[704,"八王子"],[708,"高尾"],[714,"高尾"],[720,"高尾"],[723,"武蔵小金井"],
  [726,"高尾"],[729,"青梅"],[734,"高尾"],[736,"武蔵小金井"],[740,"高尾"],[743,"青梅"],
  [746,"高尾"],[750,"武蔵小金井"],[755,"高尾"],[757,"青梅"],
  [800,"高尾"],[802,"豊田"],[804,"青梅"],[807,"高尾"],[809,"武蔵小金井"],[812,"高尾"],
  [815,"豊田"],[817,"高尾"],[820,"立川"],[822,"武蔵小金井"],[824,"豊田"],[826,"高尾"],
  [828,"青梅"],[830,"豊田"],[833,"武蔵小金井"],[835,"豊田"],[837,"高尾"],[839,"豊田"],
  [841,"武蔵小金井"],[843,"青梅"],[846,"高尾"],[848,"武蔵小金井"],[850,"豊田"],
  [852,"八王子"],[854,"大月"],[857,"武蔵小金井"],[859,"豊田"]
];
var REAL_UP_RAPID = [ // 三鷹発(HMM)
  700,702,705,708,713,717,719,724,727,729,732,737,739,741,743,746,748,750,752,754,757,759,
  801,803,805,807,810,812,814,816,818,821,825,828,831,834,836,838,843,846,848,851,856,859
];
var REAL_COMMUTER_SHINJUKU = [743, 755, 902]; // 通勤特快 新宿発
var REAL_KAIJI_SHINJUKU = [844];              // 特急かいじ 新宿発
function hmToMin(hm) { return Math.floor(hm / 100) * 60 + (hm % 100); }
function hmLabel(hm) { return Math.floor(hm / 100) + ":" + pad(hm % 100); }
function buildRealSchedule() {
  var entries = [];
  REAL_DOWN.forEach(function (d) {
    entries.push({ at: hmToMin(d[0]) - START_MIN, dir: 1, type: "rapid", number: d[0],
      dest: d[1], origin: "東京" + hmLabel(d[0]) + "発", spawnRun: false });
  });
  REAL_UP_RAPID.forEach(function (hm) {
    entries.push({ at: hmToMin(hm) - START_MIN, dir: -1, type: "rapid", number: hm,
      dest: "東京", origin: "三鷹" + hmLabel(hm) + "発", spawnRun: false });
  });
  REAL_COMMUTER_SHINJUKU.forEach(function (hm) {
    var entryMin = hmToMin(hm) - 13;
    entries.push({ at: entryMin - START_MIN, dir: -1, type: "commuter",
      number: Math.floor(entryMin / 60) * 100 + (entryMin % 60),
      dest: "東京", origin: "新宿" + hmLabel(hm) + "発", spawnRun: true });
  });
  REAL_KAIJI_SHINJUKU.forEach(function (hm) {
    var entryMin = hmToMin(hm) - 12;
    entries.push({ at: entryMin - START_MIN, dir: -1, type: "kaiji",
      number: Math.floor(entryMin / 60) * 100 + (entryMin % 60),
      dest: "東京", origin: "新宿" + hmLabel(hm) + "発", spawnRun: true });
  });
  entries.sort(function (a, b) { return a.at - b.at; });
  return entries;
}

/* ---------- トラブル定義 ---------- */
var INCIDENT_TYPES = {
  signal:   { name: "信号故障",           color: "#e84393", durMin: 12, durMax: 16, singleLine: true },
  button:   { name: "非常停止ボタン押下", color: "#ff4040", durMin: 4,  durMax: 6,  singleLine: false },
  person:   { name: "線路内人立ち入り",   color: "#c084fc", durMin: 8,  durMax: 12, singleLine: false },
  failure:  { name: "車両故障",           color: "#ffb020", durMin: 10, durMax: 15, singleLine: true },
  crossing: { name: "踏切内車立ち往生",   color: "#22d3ee", durMin: 7,  durMax: 11, singleLine: false }
};
/* 通常モードの発生順（全種類を体験できる）。以降はランダム。 */
var INCIDENT_SEQ = [
  { type: "button",   station: 4, dur: 5 },              // 新宿駅
  { type: "person",   seg: 8, dur: 10 },                 // 荻窪〜西荻窪
  { type: "failure",  dur: 12 },
  { type: "crossing", seg: 6, dur: 9 },                  // 高円寺〜阿佐ケ谷
  { type: "signal",   seg: 4, dir: 1, dur: 14 }          // 新宿〜中野 下り線
];

/* ---------- 状態 ---------- */
var S = null;
function newState(mode, randomMode) {
  return {
    t: 0, paused: true, speed: 20, started: false, randomMode: !!randomMode,
    mode: mode === "fiction" ? "fiction" : "real",
    trains: [], nextId: 1, numDown: 115, numUp: 116,
    spawnQueue: [], scheduleAnnounced: false,
    incidents: [], incidentSeq: 0,
    nextIncidentAt: randomMode ? 5 + Math.random() * 3 : (mode === "fiction" ? 6 : 8),
    selectedId: null, menuStation: null, menuClientX: undefined, confirmCancelId: null,
    log: []
  };
}

function makeTrain(dir, legStart, number, typeKey, opts) {
  opts = opts || {};
  var type = TYPES[typeKey];
  var tr = {
    id: S.nextId++, number: number, dir: dir, type: typeKey, pos: 0, speed: 0,
    state: "dwell", dwellUntil: 0, nextIdx: -1, stationIdx: dir > 0 ? 0 : LAST,
    legStart: legStart, onboard: 320, hold: false, status: "",
    pendingFlipAt: null, flipIsTerminal: false, wrongLine: false, wrongSeg: null,
    inSiding: false, sidingWaitFor: null, plan: {}, delay: 0, failed: false,
    dest: opts.dest || destFor(typeKey, dir), origin: opts.origin || "", done: false
  };
  var offs = offsets(tr), elapsed = S.t - legStart, i, idx;
  var order = [];
  for (i = 0; i <= LAST; i++) order.push(dir > 0 ? i : LAST - i);
  if (opts.spawnRun && elapsed <= 0.01) {
    // 三鷹を通過して区間へ入る列車（通勤特快・特急かいじ）
    tr.state = "run";
    tr.nextIdx = order[1];
    tr.stationIdx = -1;
    tr.pos = STATIONS[order[0]].pos;
    tr.speed = 1.0;
    tr.onboard = 1100;
    tr.status = destName(tr) + "方面へ運転中";
  } else if (elapsed <= 0 || opts.forceOrigin) {
    tr.stationIdx = order[0];
    tr.pos = STATIONS[order[0]].pos;
    tr.dwellUntil = opts.forceOrigin ? S.t : legStart;
    tr.status = STATIONS[order[0]].name + "停車中";
  } else {
    for (i = 0; i < order.length; i++) {
      idx = order[i];
      if (elapsed < offs[idx].arr) {
        var prev = order[i - 1];
        var frac = (elapsed - offs[prev].dep) / (offs[idx].arr - offs[prev].dep);
        tr.state = "run";
        tr.nextIdx = idx;
        tr.stationIdx = -1;
        tr.pos = STATIONS[prev].pos + (STATIONS[idx].pos - STATIONS[prev].pos) * Math.min(1, Math.max(0, frac));
        tr.speed = 0.85;
        tr.onboard = 520 + i * 35;
        tr.status = destName(tr) + "方面へ運転中";
        break;
      }
      if (elapsed < offs[idx].dep) {
        tr.stationIdx = idx;
        tr.pos = STATIONS[idx].pos;
        tr.dwellUntil = legStart + offs[idx].dep;
        tr.onboard = 520 + i * 35;
        tr.status = STATIONS[idx].name + "停車中";
        break;
      }
    }
  }
  S.trains.push(tr);
  return tr;
}

function initFictionTrains() {
  /* 上下とも5分間隔・7本。特快系が快速の後ろから追いつく並びにしてあるので、
     中野などで快速を待避させる判断が生まれる。 */
  var pattern = [
    [-30, "rapid"], [-25, "chuo"], [-20, "rapid"], [-15, "ome"],
    [-10, "rapid"], [-5, "special"], [0, "rapid"]
  ];
  pattern.forEach(function (p, i) { makeTrain(1, p[0], 101 + i * 2, p[1]); });
  pattern.forEach(function (p, i) { makeTrain(-1, p[0], 102 + i * 2, p[1]); });
  S.numDown = 115; S.numUp = 116;
  S.trains.forEach(updateDelay);
}

function initRealTrains() {
  // 7:30時点で既に区間内を走っている列車を配置し、以降は時刻どおり順次登場させる
  buildRealSchedule().forEach(function (e) {
    if (e.at <= 0) {
      makeTrain(e.dir, e.at, e.number, e.type,
        { dest: e.dest, origin: e.origin, spawnRun: e.spawnRun });
    } else {
      S.spawnQueue.push(e);
    }
  });
  S.trains.forEach(updateDelay);
}
function reset(mode, randomMode) {
  var keepSpeed = S ? S.speed : 20;
  START_MIN = mode === "fiction" ? 11 * 60 : 7 * 60 + 30;
  S = newState(mode, randomMode);
  S.speed = keepSpeed;
  if (S.mode === "real") initRealTrains(); else initFictionTrains();
  document.getElementById("sel-mode").value = S.mode;
  addLog(S.mode === "real"
    ? "平日朝ラッシュの実ダイヤで運転しています（東京・三鷹・新宿の公開発車時刻を参照）。"
    : "中央線は平常どおり運転しています。");
  closeMenu();
  bannerKey = "";
  renderAll(true);
  scrollToStation(4, false);
}

/* ---------- ユーティリティ ---------- */
function pad(n) { return (n < 10 ? "0" : "") + n; }
function fmtClock(t) {
  var total = Math.floor(START_MIN * 60 + t * 60);
  return pad(Math.floor(total / 3600) % 24) + ":" + pad(Math.floor(total % 3600 / 60)) + ":" + pad(total % 60);
}
function fmtHM(t) {
  var total = Math.floor(START_MIN + t);
  return pad(Math.floor(total / 60) % 24) + ":" + pad(total % 60);
}
function dirName(dir) { return dir > 0 ? "下り" : "上り"; }
function destFor(typeKey, dir) { return dir > 0 ? TYPES[typeKey].destDown : "東京"; }
function destName(tr) { return tr.dest || destFor(tr.type, tr.dir); }
function flipDest(tr) { return tr.dir > 0 ? "東京" : (tr.type === "ome" ? "青梅" : "高尾"); }
function typeOf(tr) { return TYPES[tr.type]; }
function trainLabel(tr) { return typeOf(tr).short + tr.number + (tr.dir > 0 ? " →" : " ←"); }
function trainShort(tr) { return typeOf(tr).short + tr.number; }
function trainFull(tr) { return tr.origin ? typeOf(tr).name + " " + tr.origin : typeOf(tr).name + " " + tr.number + "号"; }
function addLog(msg) {
  S.log.unshift({ t: S.t, msg: msg });
  if (S.log.length > 6) S.log.pop();
}
function getPlan(tr, idx) {
  if (!tr.plan[idx]) tr.plan[idx] = { hold: false, skip: false, extra: 0, turnback: false, siding: false };
  return tr.plan[idx];
}
function peekPlan(tr, idx) { return tr.plan[idx] || null; }
function hasPlan(p) { return p && (p.hold || p.skip || p.extra > 0 || p.turnback || p.siding); }
function lineOf(tr) { return tr.wrongLine ? -tr.dir : tr.dir; }

function updateDelay(tr) {
  var offs = offsets(tr), sched;
  if (tr.state === "dwell") {
    sched = tr.legStart + offs[tr.stationIdx].dep;
    tr.delay = Math.max(0, S.t - sched);
  } else {
    var next = tr.nextIdx, prev = next - tr.dir;
    var depT = tr.legStart + offs[prev].dep;
    var arrT = tr.legStart + offs[next].arr;
    var p0 = STATIONS[prev].pos, p1 = STATIONS[next].pos;
    var frac = Math.abs(p1 - p0) < 1e-6 ? 0 : (tr.pos - p0) / (p1 - p0);
    frac = Math.max(0, Math.min(1, frac));
    sched = depT + (arrT - depT) * frac;
    tr.delay = Math.max(0, S.t - sched);
  }
  return tr.delay;
}

/* 駅と列車の関係: current / future / past */
function stationRelation(tr, idx) {
  if (tr.state === "dwell" && tr.stationIdx === idx) return "current";
  var progress = tr.state === "dwell" ? tr.stationIdx : tr.nextIdx - tr.dir;
  return (idx - progress) * tr.dir > 0 ? "future" : "past";
}
function trainWhere(tr) {
  return tr.state === "dwell"
    ? STATIONS[tr.stationIdx].name + "駅"
    : STATIONS[tr.nextIdx - tr.dir].name + " → " + STATIONS[tr.nextIdx].name + "間";
}

/* ---------- トラブル ---------- */
function segLabel(seg, dir) {
  var a = STATIONS[seg], b = STATIONS[seg + 1];
  if (dir === undefined) return a.name + "〜" + b.name + "間";
  var ab = dir > 0 ? [a, b] : [b, a];
  return ab[0].name + "〜" + ab[1].name + " " + dirName(dir) + "線";
}
function incidentPlace(inc) {
  if (inc.type === "button") return STATIONS[inc.station].name + "駅";
  if (inc.type === "failure") {
    var tr = null;
    S.trains.forEach(function (o) { if (o.id === inc.trainId) tr = o; });
    return (tr ? trainShort(tr) + "（" + segLabel(inc.seg, inc.dir) + "）" : segLabel(inc.seg, inc.dir));
  }
  if (inc.type === "signal") return segLabel(inc.seg, inc.dir);
  return segLabel(inc.seg);
}
function incidentStartMsg(inc) {
  var remain = Math.round(inc.dur);
  switch (inc.type) {
    case "signal":
      return segLabel(inc.seg, inc.dir) + "で信号故障が発生。復旧まで約" + remain +
        "分の見込みです。単線運転で対向線を使うこともできます。";
    case "button":
      return STATIONS[inc.station].name + "駅で列車非常停止ボタンが押されました。安全確認のため" +
        STATIONS[inc.station].name + "駅を発着・通過する列車は停止します（約" + remain + "分）。";
    case "person":
      return segLabel(inc.seg) + "で線路内人立ち入りが発生。上下線とも運転見合わせです（約" + remain + "分）。";
    case "failure": {
      var tr = null;
      S.trains.forEach(function (o) { if (o.id === inc.trainId) tr = o; });
      return (tr ? trainFull(tr) : "列車") + "が" + segLabel(inc.seg, inc.dir) +
        "で車両故障のため停止しました。復旧まで約" + remain + "分の見込みです。単線運転で後続を対向線へ回すこともできます。";
    }
    case "crossing":
      return segLabel(inc.seg) + "の踏切内で車が立ち往生しています。上下線とも運転見合わせです（約" + remain + "分）。";
  }
  return "";
}
function incidentEndMsg(inc) {
  switch (inc.type) {
    case "signal": return segLabel(inc.seg, inc.dir) + "の信号故障は復旧しました。運転再開です。";
    case "button": return STATIONS[inc.station].name + "駅の非常停止ボタンの安全確認が終わりました。運転再開です。";
    case "person": return segLabel(inc.seg) + "の線路内人立ち入りは解消しました。運転再開です。";
    case "failure": {
      var tr = null;
      S.trains.forEach(function (o) { if (o.id === inc.trainId) tr = o; });
      return (tr ? trainFull(tr) : "故障車両") + "の車両故障は復旧しました。運転再開です。";
    }
    case "crossing": return segLabel(inc.seg) + "の踏切内の車は移動しました。運転再開です。";
  }
  return "";
}
function pickFailureTrain() {
  var cands = S.trains.filter(function (tr) {
    if (tr.state !== "run" || tr.failed || tr.wrongLine) return false;
    var prev = STATIONS[tr.nextIdx - tr.dir].pos, next = STATIONS[tr.nextIdx].pos;
    return Math.abs(tr.pos - prev) > 0.45 && Math.abs(tr.pos - next) > 0.45;
  });
  if (!cands.length) return null;
  return cands[Math.floor(Math.random() * cands.length)];
}
function segmentOfPos(pos) {
  for (var i = 0; i < LAST; i++) if (pos <= STATIONS[i + 1].pos) return i;
  return LAST - 1;
}
function startIncident() {
  var spec;
  if (!S.randomMode && S.incidentSeq < INCIDENT_SEQ.length) {
    spec = INCIDENT_SEQ[S.incidentSeq++];
  } else {
    var keys = Object.keys(INCIDENT_TYPES);
    var type = keys[Math.floor(Math.random() * keys.length)];
    var def = INCIDENT_TYPES[type];
    spec = { type: type, dur: def.durMin + Math.random() * (def.durMax - def.durMin) };
    if (type === "button") spec.station = 1 + Math.floor(Math.random() * (LAST - 1));
    else if (type === "crossing") spec.seg = 5 + Math.floor(Math.random() * 6); // 中野以西の踏切区間
    else if (type !== "failure") spec.seg = Math.floor(Math.random() * LAST);
    if (type === "signal") spec.dir = Math.random() < 0.5 ? 1 : -1;
  }
  var inc = {
    type: spec.type, seg: spec.seg, dir: spec.dir, station: spec.station,
    trainId: null, start: S.t, dur: spec.dur, singleLine: false
  };
  if (spec.type === "failure") {
    var tr = pickFailureTrain();
    if (!tr) { S.nextIncidentAt = S.t + 0.5; return; } // 駅間に列車が出るまで少し待つ
    tr.failed = true;
    tr.status = "車両故障で停止中";
    inc.trainId = tr.id;
    inc.dir = tr.dir;
    inc.seg = segmentOfPos(tr.pos);
  }
  S.incidents.push(inc);
  addLog(incidentStartMsg(inc));
  bannerKey = "";
}
function endIncident(inc) {
  if (inc.type === "failure") {
    S.trains.forEach(function (tr) {
      if (tr.id === inc.trainId) {
        tr.failed = false;
        if (tr.state === "dwell") tr.dwellUntil = Math.max(tr.dwellUntil, S.t + 0.3);
        tr.status = tr.state === "dwell" ? STATIONS[tr.stationIdx].name + "停車中" : destName(tr) + "方面へ運転中";
      }
    });
  }
  addLog(incidentEndMsg(inc));
  S.incidents = S.incidents.filter(function (o) { return o !== inc; });
  S.nextIncidentAt = S.t + (S.randomMode ? 5 + Math.random() * 7 : 7);
  bannerKey = "";
}

/* ---------- シミュレーション ---------- */
function trainAhead(tr) {
  var best = null, bestGap = Infinity;
  S.trains.forEach(function (o) {
    if (o === tr || o.dir !== tr.dir || o.inSiding || lineOf(o) !== lineOf(tr)) return;
    var gap = (o.pos - tr.pos) * tr.dir;
    if (gap > -0.01 && gap < bestGap) { bestGap = gap; best = o; }
  });
  return best ? { train: best, gap: bestGap } : null;
}
function trainBehind(tr) {
  var best = null, bestGap = Infinity;
  S.trains.forEach(function (o) {
    if (o === tr || o.dir !== tr.dir) return;
    var gap = (tr.pos - o.pos) * tr.dir;
    if (gap > 0.01 && gap < bestGap) { bestGap = gap; best = o; }
  });
  return best;
}
function segmentOccupant(segIdx, except, lineDir) {
  var a = STATIONS[segIdx].pos, b = STATIONS[segIdx + 1].pos;
  for (var i = 0; i < S.trains.length; i++) {
    var o = S.trains[i];
    if (o === except || lineOf(o) !== lineDir) continue;
    if (o.pos > a + 0.03 && o.pos < b - 0.03) return o;
  }
  return null;
}
function nextSegmentInfo(tr) {
  var from = tr.stationIdx, to = from + tr.dir;
  if (to < 0 || to > LAST) return null;
  return { seg: Math.min(from, to), from: from, to: to };
}
/* 駅 fromIdx から dir 方向の次区間へ進入できるか。進入不可なら理由を返す */
function segmentEntryBlocked(fromIdx, dir, self) {
  var to = fromIdx + dir;
  if (to < 0 || to > LAST) return "終端";
  var seg = Math.min(fromIdx, to);
  for (var i = 0; i < S.incidents.length; i++) {
    var inc = S.incidents[i];
    if (inc.type === "button") {
      if (fromIdx === inc.station || to === inc.station)
        return "非常停止ボタン押下のため発車見合わせ";
      continue;
    }
    if (seg !== inc.seg) continue;
    if (inc.type === "person") return "線路内人立ち入りのため発車見合わせ";
    if (inc.type === "crossing") return "踏切内車立ち往生のため発車見合わせ";
    /* signal / failure: 故障方向の線路が塞がれている */
    if (dir === inc.dir) {
      if (!inc.singleLine)
        return inc.type === "signal" ? "信号故障のため発車見合わせ" : "車両故障のため発車見合わせ";
      if (segmentOccupant(seg, self, -dir)) return "単線区間・対向列車待ち";
    } else {
      /* 対向列車は自線に単線運転の列車がいれば待つ */
      if (segmentOccupant(seg, self, dir)) return "単線区間・対向列車待ち";
    }
  }
  return null;
}
function canDepart(tr) {
  if (tr.failed) return { ok: false, reason: "車両故障のため発車見合わせ" };
  if (tr.hold) return { ok: false, reason: "抑止中（発車見合わせ）" };
  if (tr.inSiding && tr.sidingWaitFor !== null) {
    var w = null;
    S.trains.forEach(function (o) { if (o.id === tr.sidingWaitFor) w = o; });
    if (w && (w.pos - tr.pos) * tr.dir < 0.7) return { ok: false, reason: "待避中（後続列車の通過待ち）" };
  }
  var info = nextSegmentInfo(tr);
  if (!info) return { ok: false, reason: "終端" };
  var blocked = segmentEntryBlocked(tr.stationIdx, tr.dir, tr);
  if (blocked) return { ok: false, reason: blocked };
  var ahead = trainAhead(tr);
  if (ahead && ahead.gap < MIN_GAP + 0.1) return { ok: false, reason: "前方列車待ち" };
  return { ok: true };
}

function depart(tr) {
  var fromIdx = tr.stationIdx;
  if (typeOf(tr).stops[fromIdx]) tr.onboard = Math.min(CAPACITY, tr.onboard + 140);
  var info = nextSegmentInfo(tr);
  tr.wrongLine = false;
  tr.wrongSeg = null;
  S.incidents.forEach(function (inc) {
    if (inc.singleLine && info && info.seg === inc.seg && tr.dir === inc.dir) {
      tr.wrongLine = true;
      tr.wrongSeg = inc.seg;
    }
  });
  delete tr.plan[fromIdx];
  tr.inSiding = false;
  tr.sidingWaitFor = null;
  tr.state = "run";
  tr.nextIdx = fromIdx + tr.dir;
  tr.stationIdx = -1;
  tr.speed = Math.max(tr.speed, 0.05);
  tr.status = destName(tr) + "方面へ運転中";
}
function startTurnback(tr) {
  // 中間駅（新宿・中野）での打ち切り折返し
  var idx = tr.stationIdx;
  tr.onboard = 0;
  tr.hold = false;
  tr.inSiding = false; tr.sidingWaitFor = null;
  tr.plan = {};
  if (tr.type === "commuter" || tr.type === "kaiji") tr.type = "rapid"; // 運用変更として快速扱い
  tr.newDir = -tr.dir;
  tr.dest = flipDest(tr);
  tr.flipIsTerminal = false;
  tr.pendingFlipAt = S.t + 1.0;
  tr.dwellUntil = S.t + 2.2;
  tr.status = STATIONS[idx].name + "で折返し中";
  addLog(trainFull(tr) + " を" + STATIONS[idx].name + "で打ち切り、" +
    dirName(tr.newDir) + "（" + tr.dest + "行き）に変更しました。乗客はホームでお待ちください。");
}
function arrive(tr) {
  var idx = tr.nextIdx;
  tr.pos = STATIONS[idx].pos;
  tr.speed = 0;
  tr.state = "dwell";
  tr.stationIdx = idx;
  tr.wrongLine = false;
  tr.wrongSeg = null;
  var offs = offsets(tr);
  var schedArr = tr.legStart + offs[idx].arr;
  var isTerminal = (idx === 0 || idx === LAST);
  if (isTerminal) tr.onboard = 0;
  else if (typeOf(tr).stops[idx]) tr.onboard = Math.round(tr.onboard * 0.72);
  var p = peekPlan(tr, idx);
  if (!isTerminal && p && p.turnback && STATIONS[idx].turnback) {
    startTurnback(tr);
    updateDelay(tr);
    return;
  }
  if (isTerminal && S.mode === "real") {
    // 区間の端: 三鷹はこの先へ直通、東京は終着。少し停車してから区間外へ出る
    tr.dwellUntil = S.t + 0.6;
    tr.status = idx === LAST ? "三鷹停車中（この先" + destName(tr) + "方面）" : "東京停車中（終着）";
  } else if (isTerminal) {
    tr.pendingFlipAt = S.t + 1.2;
    tr.flipIsTerminal = true;
    tr.dwellUntil = Math.max(S.t + 2.4, schedArr + TURNBACK_TIME);
    tr.newLegStart = schedArr + TURNBACK_TIME;
    tr.newDir = -tr.dir;
    tr.status = STATIONS[idx].name + "で折返し中";
  } else {
    var schedDep = tr.legStart + offs[idx].dep;
    tr.dwellUntil = Math.max(S.t + 0.4, schedDep);
    tr.status = STATIONS[idx].name + "停車中";
  }
  if (p) {
    if (p.extra > 0) tr.dwellUntil += p.extra;
    if (p.hold) { tr.hold = true; tr.status = STATIONS[idx].name + "停車中・抑止中"; }
    if (p.siding && !isTerminal) {
      tr.inSiding = true;
      var behind = trainBehind(tr);
      tr.sidingWaitFor = behind ? behind.id : null;
      tr.dwellUntil = Math.max(tr.dwellUntil, S.t + 2);
      tr.status = STATIONS[idx].name + "で待避中";
      addLog(trainFull(tr) + " は" + STATIONS[idx].name + "で待避し、後続列車を先に行かせます。");
    }
  }
  updateDelay(tr);
}
function doFlip(tr) {
  tr.dir = tr.newDir;
  tr.pendingFlipAt = null;
  if (tr.flipIsTerminal) {
    tr.legStart = tr.newLegStart;
  } else {
    var offs = offsets(tr);
    tr.legStart = tr.dwellUntil - offs[tr.stationIdx].dep;
  }
  tr.flipIsTerminal = false;
  if (S.mode === "fiction") {
    if (tr.dir > 0) { tr.number = S.numDown; S.numDown += 2; }
    else { tr.number = S.numUp; S.numUp += 2; }
    tr.dest = destFor(tr.type, tr.dir);
  }
  tr.onboard = 0;
  tr.status = STATIONS[tr.stationIdx].name + "停車中";
  updateDelay(tr);
}
/* この駅に停まるか（種別の停車駅、または指示による臨時停車） */
function willStop(tr, idx) {
  if (idx === 0 || idx === LAST) return true;
  var p = peekPlan(tr, idx);
  if (p && (p.hold || p.siding || p.turnback || p.extra > 0)) return true;
  if (p && p.skip) return false;
  return typeOf(tr).stops[idx];
}

function spawnDueTrains() {
  if (!S.spawnQueue.length) return;
  var remaining = [];
  S.spawnQueue.forEach(function (e) {
    if (e.at > S.t) { remaining.push(e); return; }
    var entryPos = e.dir > 0 ? STATIONS[0].pos : STATIONS[LAST].pos;
    var clearDist = e.spawnRun ? 0.45 : 0.65;
    var blocked = S.trains.some(function (o) {
      return o.dir === e.dir && lineOf(o) === e.dir && Math.abs(o.pos - entryPos) < clearDist;
    });
    if (blocked) { remaining.push(e); return; } // 入口が空くまで登場を遅らせる（遅れとして表示）
    makeTrain(e.dir, e.at, e.number, e.type,
      { dest: e.dest, origin: e.origin, spawnRun: e.spawnRun, forceOrigin: !e.spawnRun });
  });
  S.spawnQueue = remaining;
}
function step(dt) {
  S.t += dt;
  spawnDueTrains();
  if (S.mode === "real" && !S.scheduleAnnounced && S.t > 90 && S.spawnQueue.length === 0) {
    S.scheduleAnnounced = true;
    addLog("9:00までの実ダイヤ列車はすべて発車しました。残りの列車が区間を抜けたら「最初から」で再開できます。");
  }
  if (S.incidents.length === 0 && S.t >= S.nextIncidentAt) startIncident();
  S.incidents.slice().forEach(function (inc) {
    if (S.t >= inc.start + inc.dur) endIncident(inc);
  });

  S.trains.slice().forEach(function (tr) {
    updateDelay(tr);
    if (tr.state === "dwell") {
      if (S.mode === "real" &&
          ((tr.dir > 0 && tr.stationIdx === LAST) || (tr.dir < 0 && tr.stationIdx === 0)) &&
          S.t >= tr.dwellUntil && !tr.hold && !tr.failed && tr.pendingFlipAt === null) {
        tr.done = true; // 区間外へ出た
        return;
      }
      if (tr.pendingFlipAt !== null && S.t >= tr.pendingFlipAt) doFlip(tr);
      if (S.t >= tr.dwellUntil) {
        var cd = canDepart(tr);
        if (cd.ok) depart(tr);
        else tr.status = STATIONS[tr.stationIdx].name + "停車中・" + cd.reason;
      }
      return;
    }
    var targetPos = STATIONS[tr.nextIdx].pos;
    var distToStation = (targetPos - tr.pos) * tr.dir;
    var stopDist = distToStation;
    var ahead = trainAhead(tr);
    if (ahead) stopDist = Math.min(stopDist, ahead.gap - MIN_GAP);
    var type = typeOf(tr);
    var vmax = tr.wrongLine ? 0.5 : type.vmax + (tr.delay > 0.5 ? 0.25 : 0);
    var desired = tr.failed ? 0 : vmax;
    if (!tr.failed && stopDist < 1.6) desired = Math.min(desired, Math.sqrt(2 * BRAKE * Math.max(0, stopDist)));
    if (stopDist <= 0.005 && distToStation > 0.02) desired = 0;
    var dv = desired - tr.speed;
    var maxDv = (dv > 0 ? ACCEL : BRAKE) * dt;
    tr.speed += Math.max(-maxDv, Math.min(maxDv, dv));
    if (tr.speed < 0) tr.speed = 0;
    var move = tr.speed * dt;
    if (move >= distToStation && distToStation <= stopDist + 1e-9) {
      var idx = tr.nextIdx;
      if (!willStop(tr, idx) && !segmentEntryBlocked(idx, tr.dir, tr)) {
        var p = peekPlan(tr, idx);
        tr.pos = STATIONS[idx].pos;
        if (p && p.skip) addLog(trainFull(tr) + " は" + STATIONS[idx].name + "を臨時通過しました。");
        delete tr.plan[idx];
        tr.nextIdx = idx + tr.dir;
        tr.speed = Math.max(tr.speed, 0.55);
        tr.status = destName(tr) + "方面へ運転中";
      } else {
        arrive(tr);
      }
    } else {
      if (ahead) move = Math.min(move, Math.max(0, ahead.gap - MIN_GAP));
      tr.pos += tr.dir * move;
      tr.status = tr.failed ? "車両故障で停止中"
        : (tr.speed < 0.03 ? "信号待ちで停止中" : destName(tr) + "方面へ運転中");
    }
    updateDelay(tr);
  });
  if (S.trains.some(function (tr) { return tr.done; })) {
    S.trains = S.trains.filter(function (tr) { return !tr.done; });
    if (S.selectedId !== null && !selectedTrain()) { S.selectedId = null; closeMenu(); }
  }
}

/* ---------- プレイヤー指示（列車×駅メニュー） ---------- */
function selectedTrain() {
  for (var i = 0; i < S.trains.length; i++)
    if (S.trains[i].id === S.selectedId) return S.trains[i];
  return null;
}
function actSingleLine(inc) {
  inc.singleLine = !inc.singleLine;
  addLog(inc.singleLine
    ? "単線運転を開始。" + segLabel(inc.seg, inc.dir) + "の列車は対向線を使って徐行運転します。対向列車は区間手前で待ちます。"
    : "単線運転を終了しました。");
  bannerKey = "";
  renderAll(true);
}
function menuToggleHold(tr, idx) {
  var rel = stationRelation(tr, idx);
  if (rel === "current") {
    tr.hold = !tr.hold;
    if (!tr.hold && S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
    addLog(tr.hold
      ? trainFull(tr) + " を" + STATIONS[idx].name + "で抑止しました。"
      : trainFull(tr) + " の抑止を解除しました。");
  } else {
    var p = getPlan(tr, idx);
    p.hold = !p.hold;
    if (p.hold) p.skip = false;
    addLog(p.hold
      ? trainFull(tr) + " は" + STATIONS[idx].name + "到着後に抑止します。"
      : trainFull(tr) + " の" + STATIONS[idx].name + "での抑止予約を取り消しました。");
  }
  afterMenuAction();
}
function menuToggleSkip(tr, idx) {
  var p = getPlan(tr, idx);
  p.skip = !p.skip;
  if (p.skip) { p.hold = false; p.extra = 0; p.siding = false; p.turnback = false; }
  addLog(p.skip
    ? trainFull(tr) + " は" + STATIONS[idx].name + "を臨時通過します。"
    : trainFull(tr) + " の" + STATIONS[idx].name + "臨時通過を取り消しました。");
  afterMenuAction();
}
function menuAdjustExtra(tr, idx, delta) {
  var p = getPlan(tr, idx);
  var before = p.extra;
  p.extra = Math.max(0, Math.min(10, p.extra + delta));
  var diff = p.extra - before;
  if (diff !== 0 && stationRelation(tr, idx) === "current" && tr.pendingFlipAt === null) {
    tr.dwellUntil = Math.max(S.t + 0.3, tr.dwellUntil + diff);
  }
  if (p.extra > 0) p.skip = false;
  afterMenuAction();
}
function menuToggleSiding(tr, idx) {
  var rel = stationRelation(tr, idx);
  if (rel === "current") {
    if (tr.inSiding) {
      tr.inSiding = false; tr.sidingWaitFor = null;
      if (S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
      addLog(trainFull(tr) + " の待避を終了しました。");
    } else {
      tr.inSiding = true;
      var behind = trainBehind(tr);
      tr.sidingWaitFor = behind ? behind.id : null;
      tr.dwellUntil = Math.max(tr.dwellUntil, S.t + 2);
      tr.status = STATIONS[idx].name + "で待避中";
      addLog(trainFull(tr) + " は" + STATIONS[idx].name + "で待避し、後続列車を先に行かせます。");
    }
  } else {
    var p = getPlan(tr, idx);
    p.siding = !p.siding;
    if (p.siding) p.skip = false;
    addLog(p.siding
      ? trainFull(tr) + " は" + STATIONS[idx].name + "で待避し、後続列車を先に行かせます。"
      : trainFull(tr) + " の" + STATIONS[idx].name + "での待避予約を取り消しました。");
  }
  afterMenuAction();
}
function menuTurnback(tr, idx) {
  var rel = stationRelation(tr, idx);
  if (rel === "current") {
    startTurnback(tr);
    afterMenuAction();
  } else {
    var p = getPlan(tr, idx);
    p.turnback = !p.turnback;
    if (p.turnback) { p.skip = false; p.siding = false; }
    addLog(p.turnback
      ? trainFull(tr) + " は" + STATIONS[idx].name + "で打ち切り折返しします。"
      : trainFull(tr) + " の" + STATIONS[idx].name + "での折返し予約を取り消しました。");
    afterMenuAction();
  }
}
function menuCancel(tr) {
  if (S.confirmCancelId !== tr.id) {
    S.confirmCancelId = tr.id;
    renderMenu();
    return;
  }
  S.confirmCancelId = null;
  addLog(trainFull(tr) + " は運休となりました。");
  if (tr.failed) {
    S.incidents = S.incidents.filter(function (inc) { return inc.trainId !== tr.id; });
    S.nextIncidentAt = S.t + 7;
    bannerKey = "";
  }
  S.trains = S.trains.filter(function (o) { return o !== tr; });
  if (S.selectedId === tr.id) S.selectedId = null;
  closeMenu();
  renderAll(true);
}
function afterMenuAction() {
  renderAll(true);
  renderMenu();
}

/* ---------- 配線図の描画 ---------- */
var BOARD_W = 3180, BOARD_H = 460;
var ST_X0 = 160, ST_DX = 260;
var Y_UP = 210, Y_DOWN = 310;
function stationX(i) { return ST_X0 + i * ST_DX; }
function xOf(pos) {
  if (pos <= 0) return stationX(0);
  if (pos >= LINE_END) return stationX(LAST);
  for (var i = 0; i < LAST; i++) {
    if (pos <= STATIONS[i + 1].pos) {
      var frac = (pos - STATIONS[i].pos) / (STATIONS[i + 1].pos - STATIONS[i].pos);
      return stationX(i) + frac * ST_DX;
    }
  }
  return stationX(LAST);
}
function esc(s) { return String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;"); }

function trainDisplayY(tr) {
  if (tr.inSiding && tr.state === "dwell") return tr.dir > 0 ? Y_DOWN + 36 : Y_UP - 36;
  var y = tr.dir > 0 ? Y_DOWN : Y_UP;
  if (tr.wrongLine && tr.wrongSeg !== null) {
    var a = STATIONS[tr.wrongSeg].pos, b = STATIONS[tr.wrongSeg + 1].pos;
    var frac = (tr.pos - a) / (b - a);
    if (tr.dir < 0) frac = 1 - frac;
    var k = Math.max(0, Math.min(1, Math.min(frac, 1 - frac) / 0.18));
    k = k * k * (3 - 2 * k);
    var other = tr.dir > 0 ? Y_UP : Y_DOWN;
    y = y + (other - y) * k;
  }
  return y;
}

function renderBoard() {
  var out = [];
  var sel = selectedTrain();
  var buttonStations = {};
  S.incidents.forEach(function (inc) { if (inc.type === "button") buttonStations[inc.station] = inc; });

  // 駅カラム
  STATIONS.forEach(function (st, i) {
    var x = stationX(i);
    var isMenuSt = S.menuStation === i;
    var isButton = !!buttonStations[i];
    out.push('<g data-station="' + i + '" role="button" tabindex="0" aria-label="' + st.name + '駅を選択">');
    out.push('<rect x="' + (x - 92) + '" y="10" width="184" height="440" fill="' +
      (isButton ? "rgba(255,64,64,0.10)" : isMenuSt ? "rgba(255,210,60,0.07)" : "rgba(255,255,255,0.025)") +
      '" stroke="' + (isButton ? "#ff4040" : isMenuSt ? "#ffd23c" : "#2a2c30") +
      '" stroke-width="' + (isButton || isMenuSt ? 2.5 : 1) + '" rx="8"/>');
    out.push('<text x="' + x + '" y="54" text-anchor="middle" font-size="38" font-weight="800" fill="#fff">' + st.name + '</text>');
    // 停車種別チップ（通過は薄く表示）
    var chipTypes = modeTypeOrder();
    var chipW = Math.floor((176 - (chipTypes.length - 1) * 6) / chipTypes.length);
    chipTypes.forEach(function (k, ti) {
      var type = TYPES[k], stops = type.stops[i];
      var cx = x - 88 + ti * (chipW + 6);
      out.push('<rect x="' + cx + '" y="66" width="' + chipW + '" height="24" rx="5" fill="' +
        (stops ? "#141518" : "rgba(255,255,255,0.03)") + '" stroke="' +
        (stops ? type.color : "#33353a") + '" stroke-width="1.8" opacity="' + (stops ? 1 : 0.45) + '"/>');
      out.push('<text x="' + (cx + chipW / 2) + '" y="83" text-anchor="middle" font-size="14" font-weight="800" fill="' +
        (stops ? type.color : "#6d7078") + '">' + type.short + '</text>');
    });
    if (st.turnback) {
      out.push('<rect x="' + (x - 46) + '" y="98" width="92" height="24" rx="5" fill="#173a63" stroke="#4da3ff"/>');
      out.push('<text x="' + x + '" y="115" text-anchor="middle" font-size="14.5" font-weight="800" fill="#a9d2ff">折返し可</text>');
    }
    out.push('<line x1="' + x + '" y1="132" x2="' + x + '" y2="444" stroke="#26282c" stroke-width="1.5"/>');
    // ホーム
    out.push('<rect x="' + (x - 44) + '" y="' + (Y_UP - 20) + '" width="88" height="10" rx="3" fill="#3a3d43"/>');
    out.push('<rect x="' + (x - 44) + '" y="' + (Y_DOWN + 10) + '" width="88" height="10" rx="3" fill="#3a3d43"/>');
    // 待避線（折返し可能駅のみ）
    if (st.turnback) {
      out.push('<line x1="' + (x - 84) + '" y1="' + (Y_UP - 36) + '" x2="' + (x + 84) + '" y2="' + (Y_UP - 36) + '" stroke="#565a61" stroke-width="2.5"/>');
      out.push('<line x1="' + (x - 84) + '" y1="' + Y_UP + '" x2="' + (x - 44) + '" y2="' + (Y_UP - 36) + '" stroke="#565a61" stroke-width="2"/>');
      out.push('<line x1="' + (x + 44) + '" y1="' + (Y_UP - 36) + '" x2="' + (x + 84) + '" y2="' + Y_UP + '" stroke="#565a61" stroke-width="2"/>');
      out.push('<line x1="' + (x - 84) + '" y1="' + (Y_DOWN + 36) + '" x2="' + (x + 84) + '" y2="' + (Y_DOWN + 36) + '" stroke="#565a61" stroke-width="2.5"/>');
      out.push('<line x1="' + (x - 84) + '" y1="' + Y_DOWN + '" x2="' + (x - 44) + '" y2="' + (Y_DOWN + 36) + '" stroke="#565a61" stroke-width="2"/>');
      out.push('<line x1="' + (x + 44) + '" y1="' + (Y_DOWN + 36) + '" x2="' + (x + 84) + '" y2="' + Y_DOWN + '" stroke="#565a61" stroke-width="2"/>');
    }
    out.push('</g>');
  });

  // 線路（閉塞区間ごとに色分け）＋信号機
  [1, -1].forEach(function (dir) {
    var y = dir > 0 ? Y_DOWN : Y_UP;
    var blocks = [], p;
    for (p = 0; p < LINE_END - 0.01; p += 0.65) blocks.push([p, Math.min(LINE_END, p + 0.65)]);
    blocks.forEach(function (bl, bi) {
      var occupied = S.trains.some(function (tr) {
        return lineOf(tr) === dir && !tr.inSiding && tr.pos >= bl[0] - 0.05 && tr.pos < bl[1] + 0.05;
      });
      var nextIdx = dir > 0 ? bi + 1 : bi - 1;
      var nextOcc = blocks[nextIdx] && S.trains.some(function (tr) {
        return lineOf(tr) === dir && !tr.inSiding &&
          tr.pos >= blocks[nextIdx][0] - 0.05 && tr.pos < blocks[nextIdx][1] + 0.05;
      });
      var color = occupied ? "#d63a3a" : (nextOcc ? "#c9a227" : "#1f7a3a");
      out.push('<line x1="' + xOf(bl[0]) + '" y1="' + y + '" x2="' + xOf(bl[1]) + '" y2="' + y +
        '" stroke="' + color + '" stroke-width="8" opacity="0.75"/>');
    });
    out.push('<line x1="' + (stationX(0) - 96) + '" y1="' + y + '" x2="' + (stationX(LAST) + 96) + '" y2="' + y + '" stroke="#d8d8d8" stroke-width="2.2"/>');
    for (var sp = 0.32; sp < LINE_END; sp += 0.65) {
      var aheadPos = sp + dir * 0.33;
      var red = S.trains.some(function (tr) { return lineOf(tr) === dir && Math.abs(tr.pos - aheadPos) < 0.33; });
      var yellow = !red && S.trains.some(function (tr) { return lineOf(tr) === dir && Math.abs(tr.pos - (aheadPos + dir * 0.65)) < 0.33; });
      var c = red ? "#ff4040" : (yellow ? "#ffd23c" : "#35d65a");
      out.push('<circle cx="' + xOf(sp) + '" cy="' + y + '" r="6" fill="' + c + '" stroke="#0a0a0a" stroke-width="1.4"/>');
    }
  });

  // トラブル区間ハイライト
  S.incidents.forEach(function (inc) {
    var def = INCIDENT_TYPES[inc.type];
    var remain = Math.max(0, Math.ceil(inc.start + inc.dur - S.t));
    var pillText = def.name + " 残り約" + remain + "分" + (inc.singleLine ? "・単線運転中" : "");
    var pillW = pillText.length * 18 + 34;
    var midX;
    if (inc.type === "button") {
      midX = stationX(inc.station);
    } else {
      var a = STATIONS[inc.seg], b = STATIONS[inc.seg + 1];
      midX = (xOf(a.pos) + xOf(b.pos)) / 2;
      var both = inc.type === "person" || inc.type === "crossing";
      var ys = both ? [Y_UP, Y_DOWN] : [inc.dir > 0 ? Y_DOWN : Y_UP];
      ys.forEach(function (y) {
        out.push('<line x1="' + xOf(a.pos) + '" y1="' + y + '" x2="' + xOf(b.pos) + '" y2="' + y +
          '" stroke="' + def.color + '" stroke-width="15" stroke-linecap="round" opacity="0.8"/>');
      });
      if (inc.singleLine) {
        var y1 = inc.dir > 0 ? Y_DOWN : Y_UP, y2 = inc.dir > 0 ? Y_UP : Y_DOWN;
        out.push('<line x1="' + xOf(a.pos) + '" y1="' + y1 + '" x2="' + (xOf(a.pos) + 74) + '" y2="' + y2 + '" stroke="#ffd23c" stroke-width="3.5" stroke-dasharray="8 6"/>');
        out.push('<line x1="' + (xOf(b.pos) - 74) + '" y1="' + y2 + '" x2="' + xOf(b.pos) + '" y2="' + y1 + '" stroke="#ffd23c" stroke-width="3.5" stroke-dasharray="8 6"/>');
      }
    }
    out.push('<rect x="' + (midX - pillW / 2) + '" y="241" width="' + pillW + '" height="38" rx="19" fill="#141518" stroke="' + def.color + '" stroke-width="2.5"/>');
    out.push('<text x="' + midX + '" y="266" text-anchor="middle" font-size="19" font-weight="800" fill="#fff">' + pillText + '</text>');
  });

  // 選択列車の指示予約マーカー
  if (sel) {
    Object.keys(sel.plan).forEach(function (k) {
      var idx = Number(k), p = sel.plan[k];
      if (!hasPlan(p) || stationRelation(sel, idx) === "past") return;
      var x = stationX(idx);
      var labels = [];
      if (p.turnback) labels.push("折返し");
      if (p.siding) labels.push("待避");
      if (p.skip) labels.push("通過");
      if (p.hold) labels.push("抑止");
      if (p.extra > 0) labels.push("延発+" + p.extra);
      var txt = labels.join("・");
      var w = Math.max(70, txt.length * 16 + 20);
      out.push('<rect x="' + (x - w / 2) + '" y="418" width="' + w + '" height="28" rx="6" fill="#173a63" stroke="#4da3ff"/>');
      out.push('<text x="' + x + '" y="438" text-anchor="middle" font-size="15" font-weight="800" fill="#a9d2ff">' + txt + '</text>');
    });
  }

  // 列車ラベルの段割り当て（朝ラッシュで重ならないよう上下方向にずらす）
  var LABEL_W = 108, labelRow = {};
  [1, -1].forEach(function (dir) {
    var rows = [-1e9, -1e9, -1e9];
    S.trains.filter(function (tr) { return tr.dir === dir; })
      .sort(function (a, b) { return xOf(a.pos) - xOf(b.pos); })
      .forEach(function (tr) {
        var cx = xOf(tr.pos), chosen = -1;
        for (var r = 0; r < 3; r++) {
          if (cx - rows[r] > LABEL_W + 8) { chosen = r; break; }
        }
        if (chosen < 0) {
          chosen = 0;
          for (var r2 = 1; r2 < 3; r2++) if (rows[r2] < rows[chosen]) chosen = r2;
        }
        rows[chosen] = cx;
        labelRow[tr.id] = chosen;
      });
  });

  // 列車
  S.trains.forEach(function (tr) {
    var type = typeOf(tr);
    var cx = xOf(tr.pos), cy = trainDisplayY(tr);
    var isSel = tr.id === S.selectedId;
    var labelAbove = cy <= (Y_UP + Y_DOWN) / 2;
    var row = labelRow[tr.id] || 0;
    var ly = labelAbove ? cy - 52 - row * 34 : cy + 30 + row * 34;
    ly = Math.max(4, Math.min(BOARD_H - 36, ly));
    out.push('<g data-train="' + tr.id + '" role="button" tabindex="0" aria-label="' + trainFull(tr) + 'を選択">');
    out.push('<rect x="' + (cx - 66) + '" y="' + (Math.min(cy, ly) - 12) + '" width="132" height="100" fill="transparent"/>');
    out.push('<rect x="' + (cx - 35) + '" y="' + (cy - 10) + '" width="70" height="20" rx="6" fill="#e8e8e8" stroke="#111" stroke-width="1"/>');
    out.push('<rect x="' + (cx - 35) + '" y="' + (cy - 3) + '" width="70" height="6" fill="' + type.color + '"/>');
    var noseX = cx + tr.dir * 35;
    out.push('<polygon points="' + noseX + ',' + (cy - 10) + ' ' + (noseX + tr.dir * 11) + ',' + cy + ' ' + noseX + ',' + (cy + 10) + '" fill="' + type.color + '"/>');
    out.push('<line x1="' + cx + '" y1="' + (labelAbove ? cy - 12 : cy + 12) + '" x2="' + cx + '" y2="' + (labelAbove ? ly + 32 : ly) + '" stroke="#55585f" stroke-width="1.5"/>');
    var labelW = LABEL_W;
    out.push('<rect x="' + (cx - labelW / 2) + '" y="' + ly + '" width="' + labelW + '" height="32" rx="8" fill="' +
      (isSel ? "#3d2c05" : "#141518") + '" stroke="' + (isSel ? "#ffd23c" : type.color) + '" stroke-width="' + (isSel ? 4 : 3) + '"/>');
    out.push('<text x="' + cx + '" y="' + (ly + 23) + '" text-anchor="middle" font-size="20" font-weight="800" fill="#fff">' + trainLabel(tr) + '</text>');
    if (tr.delay >= 1) {
      out.push('<rect x="' + (cx + labelW / 2 - 16) + '" y="' + (ly - 13) + '" width="54" height="24" rx="6" fill="#b3232a"/>');
      out.push('<text x="' + (cx + labelW / 2 + 11) + '" y="' + (ly + 4) + '" text-anchor="middle" font-size="15" font-weight="800" fill="#fff">+' + Math.ceil(tr.delay) + '分</text>');
    }
    var badge = tr.failed ? ["故障", "#8c1d22", "#ff7b7b", "#ffd7d7"]
      : tr.hold ? ["抑止", "#8a5a00", "#ffb020", "#ffe9b8"]
      : tr.inSiding ? ["待避", "#173a63", "#4da3ff", "#a9d2ff"] : null;
    if (badge) {
      out.push('<rect x="' + (cx - labelW / 2 - 38) + '" y="' + (ly - 13) + '" width="48" height="24" rx="6" fill="' + badge[1] + '" stroke="' + badge[2] + '"/>');
      out.push('<text x="' + (cx - labelW / 2 - 14) + '" y="' + (ly + 4) + '" text-anchor="middle" font-size="14" font-weight="800" fill="' + badge[3] + '">' + badge[0] + '</text>');
    }
    out.push('</g>');
  });

  document.getElementById("board").innerHTML = out.join("");
}

/* ---------- バナー / 下部バー ---------- */
var bannerKey = "";
function renderBanner() {
  var inc = S.incidents[0] || null;
  var remain = inc ? Math.max(0, Math.ceil(inc.start + inc.dur - S.t)) : 0;
  var key = inc ? [inc.type, inc.seg, inc.station, inc.trainId, inc.singleLine, remain].join("|") : "ok";
  if (key === bannerKey) return;
  bannerKey = key;
  var el = document.getElementById("banner");
  if (inc) {
    var def = INCIDENT_TYPES[inc.type];
    el.className = "banner incident";
    var html =
      '<span class="tag">急ぎ</span>' +
      '<span class="msg">' + esc(incidentPlace(inc)) + ' ' + def.name + '　残り約' + remain + '分</span>';
    if (def.singleLine) {
      html += '<button class="btn' + (inc.singleLine ? " warn-on" : "") + '" id="btn-single" type="button">' +
        (inc.singleLine ? "単線運転中（終了）" : "単線運転を開始") + '</button>';
    }
    html += '<button class="btn hide-sm" id="btn-goto-incident" type="button">現場へ</button>';
    el.innerHTML = html;
    var singleBtn = document.getElementById("btn-single");
    if (singleBtn) singleBtn.addEventListener("click", function () { actSingleLine(inc); });
    var gotoBtn = document.getElementById("btn-goto-incident");
    if (gotoBtn) gotoBtn.addEventListener("click", function () {
      scrollToStation(inc.type === "button" ? inc.station : inc.seg, true);
    });
  } else {
    el.className = "banner";
    el.innerHTML = '<span class="tag ok">平常</span><span class="msg">中央線 東京〜三鷹は平常どおり運転しています。</span>' +
      '<span class="sub">' + (S.mode === "real"
        ? "平日朝ラッシュ実ダイヤ（7:30開始・9:00発車分まで）。列車をタップ → 駅をタップで指示。"
        : "列車をタップ → 駅をタップで指示。特快系は通過駅があります（駅名の下のチップが停車種別）。") + '</span>';
  }
}

function renderSelInfo() {
  var el = document.getElementById("sel-info");
  var tr = selectedTrain();
  if (!tr) {
    el.innerHTML = '列車情報 <span class="hint">列車をタップして選択</span>';
    return;
  }
  var delay = tr.delay >= 1 ? ' <span class="late">+' + Math.ceil(tr.delay) + '分遅れ</span>' : ' 定刻';
  el.innerHTML = '<span style="color:' + typeOf(tr).color + '">' + trainFull(tr) + '</span> ' +
    dirName(tr.dir) + '・' + destName(tr) + '行き' + delay +
    ' <span class="hint">' + esc(trainWhere(tr)) + '／駅をタップで指示</span>';
}

function renderAll(force) {
  document.getElementById("clock").textContent = fmtClock(S.t);
  var btnPause = document.getElementById("btn-pause");
  btnPause.textContent = S.paused ? (S.started ? "▶ 再開" : "▶ 開始") : "⏸ 停止";
  btnPause.className = "btn " + (S.paused ? "green" : "orange");
  renderBoard();
  renderBanner();
  renderSelInfo();
  if (S.log.length) {
    document.getElementById("ticker-time").textContent = fmtHM(S.log[0].t);
    document.getElementById("ticker-text").textContent = S.log[0].msg;
  }
}

/* ---------- 指示メニュー（画面内に収まる位置へ自動調整） ---------- */
var menuEl = document.getElementById("menu");
function closeMenu() {
  if (S) { S.menuStation = null; S.confirmCancelId = null; }
  menuEl.classList.remove("open");
  menuEl.innerHTML = "";
}
function positionMenu() {
  if (!menuEl.classList.contains("open")) return;
  var w = menuEl.offsetWidth, h = menuEl.offsetHeight;
  var vw = window.innerWidth, vh = window.innerHeight;
  var left = S.menuClientX !== undefined ? S.menuClientX - w / 2 : (vw - w) / 2;
  left = Math.max(7, Math.min(vw - w - 7, left));
  var top = Math.max(7, Math.min((vh - h) / 2, vh - h - 7));
  menuEl.style.left = left + "px";
  menuEl.style.top = top + "px";
}
function openMenu(stationIdx, clientX) {
  S.menuStation = stationIdx;
  S.menuClientX = clientX;
  if (S.started) S.paused = true; // 指令中は一時停止
  renderAll(true);
  menuEl.classList.add("open");
  renderMenu();
  positionMenu();
}
function badgeHtml(text, cls) {
  return text ? '<span class="badge ' + (cls || "") + '">' + text + '</span>' : "";
}
function renderMenu() {
  if (S.menuStation === null) return;
  var idx = S.menuStation, st = STATIONS[idx];
  var tr = selectedTrain();

  if (!tr) {
    var stopTypes = modeTypeOrder().filter(function (k) { return TYPES[k].stops[idx]; })
      .map(function (k) { return TYPES[k].name; }).join("・");
    menuEl.innerHTML =
      '<div class="menu-head"><div class="menu-title">' + st.name + '駅</div>' +
      '<button class="menu-close" id="menu-close" type="button" aria-label="閉じる">✕</button></div>' +
      '<div class="menu-sub">停車種別: ' + stopTypes +
      (st.turnback ? '<br>この駅では折返し・待避ができます。' : '<br>この駅では折返し・待避はできません（東京・新宿・中野・三鷹のみ）。') +
      '<br>先に列車をタップして選択してから駅をタップすると、その駅での指示メニューが開きます。</div>' +
      '<p class="menu-note">指示中は一時停止中。閉じたら上部の「▶ 再開」で運行を再開してください。</p>';
    document.getElementById("menu-close").addEventListener("click", function () { closeMenu(); renderAll(true); });
    positionMenu();
    return;
  }

  var type = typeOf(tr);
  var rel = stationRelation(tr, idx);
  var p = peekPlan(tr, idx) || { hold: false, skip: false, extra: 0, turnback: false, siding: false };
  var isTerminalSt = (idx === 0 || idx === LAST);
  var flipping = tr.pendingFlipAt !== null;
  var stopsHere = type.stops[idx];
  var delayTxt = tr.delay >= 1 ? '<span class="late">+' + Math.ceil(tr.delay) + '分遅れ</span>' : "定刻";
  var html =
    '<div class="menu-head"><div class="menu-title"><span style="color:' + type.color + '">' +
    trainFull(tr) + '</span> @ ' + st.name + '駅</div>' +
    '<button class="menu-close" id="menu-close" type="button" aria-label="閉じる">✕</button></div>' +
    '<div class="menu-sub">' + dirName(tr.dir) + '・' + destName(tr) + '行き　' + delayTxt +
    '　乗客 ' + Math.round(tr.onboard) + '人　' + (stopsHere ? "停車駅" : "通過駅") +
    '<br>現在: ' + esc(trainWhere(tr)) + '（' + esc(tr.status) + '）</div>';

  if (rel === "past") {
    html += '<p class="menu-sub">この列車は' + st.name + '駅を既に通過しています。これから停車・通過する駅を選んでください。</p>';
  } else if (isTerminalSt && rel === "future") {
    html += '<p class="menu-sub">' + (S.mode === "real"
      ? st.name + 'はこのゲーム区間の端です。到着後は' +
        (idx === LAST ? destName(tr) + '方面へ直通して区間外へ出ます。' : '終着として区間外へ出ます。')
      : st.name + 'は終着駅です。到着後に自動で折返します。') + '</p>';
  } else {
    html += '<div class="menu-grid">';
    var holdOn = rel === "current" ? tr.hold : p.hold;
    html += '<button class="menu-item" id="m-hold" type="button"><span class="grow">抑止' +
      '<span class="desc">' + (rel === "current" ? "この駅で発車を見合わせる"
        : stopsHere ? "着いたら発車を見合わせる" : "臨時停車して発車を見合わせる") + '</span></span>' +
      badgeHtml(holdOn ? (rel === "current" ? "抑止中" : "予約中") : "", holdOn ? (rel === "current" ? "on" : "plan") : "") + '</button>';

    var skipDisabled = rel === "current" || flipping || !stopsHere;
    html += '<button class="menu-item" id="m-skip" type="button"' + (skipDisabled ? " disabled" : "") + '><span class="grow">臨時通過' +
      '<span class="desc">' + (!stopsHere ? type.name + "の通過駅です"
        : rel === "current" ? "停車中のため通過できません" : "停まらず通過して遅れを取り戻す") + '</span></span>' +
      badgeHtml(p.skip ? "予約中" : "", "plan") + '</button>';

    var sidingOn = rel === "current" ? tr.inSiding : p.siding;
    var sidingDisabled = !st.turnback || flipping;
    html += '<button class="menu-item" id="m-siding" type="button"' + (sidingDisabled ? " disabled" : "") + '><span class="grow">待避させる…' +
      '<span class="desc">' + (st.turnback ? "待避線に入り後続を先に行かせる" : "待避線なし（東京・新宿・中野・三鷹のみ）") + '</span></span>' +
      badgeHtml(sidingOn ? (rel === "current" ? "待避中" : "予約中") : "", sidingOn ? (rel === "current" ? "on" : "plan") : "") + '</button>';

    var turnDisabled = !st.turnback || isTerminalSt || flipping || tr.failed;
    html += '<button class="menu-item" id="m-turn" type="button"' + (turnDisabled ? " disabled" : "") + '><span class="grow">打ち切り（折返し）' +
      '<span class="desc">' + (tr.failed ? "車両故障中は折返しできません"
        : st.turnback && !isTerminalSt
          ? dirName(-tr.dir) + "（" + flipDest(tr) + "行き）に変更。乗客は降車"
          : "折返し不可（東京・新宿・中野・三鷹のみ）") + '</span></span>' +
      badgeHtml(p.turnback ? "予約中" : "", "plan") + '</button>';

    html += '<div class="enpatsu"><span class="grow">延発<span class="desc">発車時刻を遅らせる</span></span>' +
      '<button id="m-extra-minus" type="button" aria-label="延発を減らす">−</button>' +
      '<span class="val">' + (p.extra > 0 ? p.extra + "分" : "なし") + '</span>' +
      '<button id="m-extra-plus" type="button" aria-label="延発を増やす">＋</button></div>';

    if (rel === "current" && !flipping) {
      var confirming = S.confirmCancelId === tr.id;
      html += '<button class="menu-item danger wide' + (confirming ? " confirm" : "") + '" id="m-cancel" type="button"><span class="grow">' +
        (confirming ? "本当に運休する" : "運休") +
        '<span class="desc">列車を消して線路を空ける</span></span></button>';
    }
    html += '</div>';
  }
  html += '<p class="menu-note">指示中は一時停止中。閉じたら上部の「▶ 再開」で運行を再開してください。</p>';
  menuEl.innerHTML = html;

  document.getElementById("menu-close").addEventListener("click", function () { closeMenu(); renderAll(true); });
  var bind = function (id, fn) {
    var el = document.getElementById(id);
    if (el) el.addEventListener("click", fn);
  };
  bind("m-hold", function () { menuToggleHold(tr, idx); });
  bind("m-skip", function () { menuToggleSkip(tr, idx); });
  bind("m-extra-minus", function () { menuAdjustExtra(tr, idx, -1); });
  bind("m-extra-plus", function () { menuAdjustExtra(tr, idx, 1); });
  bind("m-siding", function () { menuToggleSiding(tr, idx); });
  bind("m-turn", function () { menuTurnback(tr, idx); });
  bind("m-cancel", function () { menuCancel(tr); });
  positionMenu();
}

/* ---------- 配線図の表示サイズ・スクロール ---------- */
var boardBox = document.getElementById("board-box");
var boardInner = document.getElementById("board-inner");
var boardSvg = document.getElementById("board");
var fitMode = false;
var boardScale = 1;
function fitBoard(preserveCenter) {
  var W = boardBox.clientWidth, H = boardBox.clientHeight;
  if (W === 0 || H === 0) return;
  var centerRatio = preserveCenter && boardInner.offsetWidth > 0
    ? (boardBox.scrollLeft + W / 2) / boardInner.offsetWidth : null;
  boardScale = fitMode ? Math.min(W / BOARD_W, H / BOARD_H) : H / BOARD_H;
  var innerW = Math.round(BOARD_W * boardScale);
  var innerH = Math.round(BOARD_H * boardScale);
  boardInner.style.width = innerW + "px";
  boardInner.style.height = innerH + "px";
  boardInner.style.marginTop = Math.max(0, Math.round((H - innerH) / 2)) + "px";
  boardSvg.style.width = innerW + "px";
  boardSvg.style.height = innerH + "px";
  if (fitMode) boardBox.scrollLeft = 0;
  else if (centerRatio !== null) boardBox.scrollLeft = centerRatio * innerW - W / 2;
}
function scrollToStation(idx, smooth) {
  if (fitMode) return;
  var target = stationX(idx) * boardScale - boardBox.clientWidth * 0.38;
  boardBox.scrollTo({ left: Math.max(0, target), behavior: smooth ? "smooth" : "auto" });
}
function scrollToTrain(tr) {
  if (fitMode) return;
  var target = xOf(tr.pos) * boardScale - boardBox.clientWidth / 2;
  boardBox.scrollTo({ left: Math.max(0, target), behavior: "smooth" });
}
window.addEventListener("resize", function () { fitBoard(true); positionMenu(); });

/* ドラッグ / スワイプで横スクロール、タップで選択 */
var pointerState = null;
boardBox.addEventListener("pointerdown", function (e) {
  pointerState = { x: e.clientX, y: e.clientY, scrollLeft: boardBox.scrollLeft, moved: false, type: e.pointerType };
  if (e.pointerType === "mouse") {
    try { boardBox.setPointerCapture(e.pointerId); } catch (err) {}
  }
});
boardBox.addEventListener("pointermove", function (e) {
  if (!pointerState) return;
  var dx = e.clientX - pointerState.x;
  if (Math.abs(dx) > 7 || Math.abs(e.clientY - pointerState.y) > 7) pointerState.moved = true;
  if (pointerState.moved && pointerState.type === "mouse") {
    boardBox.scrollLeft = pointerState.scrollLeft - dx;
  }
});
boardBox.addEventListener("pointerup", function (e) {
  if (!pointerState) return;
  var wasMoved = pointerState.moved;
  pointerState = null;
  if (wasMoved) return;
  var el = document.elementFromPoint(e.clientX, e.clientY);
  if (!el || !el.closest) return;
  var trainG = el.closest("[data-train]");
  if (trainG) {
    S.selectedId = Number(trainG.getAttribute("data-train"));
    S.confirmCancelId = null;
    closeMenu();
    renderAll(true);
    return;
  }
  var stationG = el.closest("[data-station]");
  if (stationG) {
    openMenu(Number(stationG.getAttribute("data-station")), e.clientX);
    return;
  }
  closeMenu();
  renderAll(true);
});
boardBox.addEventListener("pointercancel", function () { pointerState = null; });
boardBox.addEventListener("wheel", function (e) {
  if (fitMode) return;
  if (Math.abs(e.deltaY) > Math.abs(e.deltaX)) {
    boardBox.scrollLeft += e.deltaY;
    e.preventDefault();
  }
}, { passive: false });

/* ---------- モーダル ---------- */
var overlay = document.getElementById("overlay");
var modal = document.getElementById("modal");
function openModal(html) { modal.innerHTML = html; overlay.classList.add("open"); }
function closeModal() { overlay.classList.remove("open"); }

function helpHtml(isStart) {
  function tag(k) {
    var t = TYPES[k];
    return '<span class="type-tag" style="border-color:' + t.color + ';color:' + t.color + '">' + t.short + '</span> ' + t.name;
  }
  var real = S.mode === "real";
  var typeList = real
    ? '<li>' + tag("rapid") + ': 全駅停車。下りは高尾・青梅・豊田・武蔵小金井行きなど行き先が列車ごとに違います</li>' +
      '<li>' + tag("commuter") + ': 平日朝の上りのみ。国分寺〜新宿ノンストップで三鷹・中野も通過、新宿以東は各駅停車（新宿7:43発・7:55発・9:02発）</li>' +
      '<li>' + tag("kaiji") + ': 新宿8:44発の1本だけ登場します（停車は新宿・東京のみ）</li>' +
      '<li>この時間帯は中央特快・青梅特快・通勤快速は走っていません（中央特快は9時台後半から、通勤快速は夕方下りのみ）</li>'
    : '<li>' + tag("rapid") + ': 全駅停車（三鷹行き／東京行き）</li>' +
      '<li>' + tag("chuo") + '・' + tag("ome") + ': 高円寺・阿佐ケ谷・西荻窪を通過（高尾行き／青梅行き）</li>' +
      '<li>' + tag("special") + ': 高円寺〜吉祥寺を通過して中野の次は三鷹（高尾行き）</li>';
  var intro = real
    ? '<p>あなたは中央線の運行指令員です。<b>平日朝ラッシュの実ダイヤ</b>で、7:30から9:00発車分までの列車が' +
      '実際の発車時刻どおりに東京〜三鷹間へ入ってきます（下りは東京発、上りは三鷹発、通勤特快・かいじは三鷹を通過）。' +
      '上りは最短2分間隔で詰まっているので、トラブルが起きると一気に遅れが広がります。配線図は<b>横にスクロール</b>でき、' +
      '「全体を見る」で全区間表示に切り替わります。列車の数字は発車時刻です（例: 快734＝東京7:34発）。</p>'
    : '<p>あなたは中央線の運行指令員です。東京〜三鷹間を走る列車に指示を出し、' +
      '次々に起こるトラブルに対応してダイヤを守ってください。配線図は<b>横にスクロール</b>（ドラッグ／スワイプ）でき、' +
      '「全体を見る」で全区間表示に切り替わります。</p>';
  var sourceNote = real
    ? '<p style="color:#9a9ea8;font-size:13px">出典: JR東日本 駅時刻表（2026年12月号データ）の平日発車時刻を参照しました' +
      '（<a href="https://timetables.jreast.co.jp/2612/timetable/tt1039/1039090.html" target="_blank" rel="noopener" style="color:#a9d2ff">東京駅 下り</a>・' +
      '<a href="https://timetables.jreast.co.jp/2612/timetable/tt1463/1463030.html" target="_blank" rel="noopener" style="color:#a9d2ff">三鷹駅 上り</a>・新宿駅 上り）。' +
      '種別・行き先・発車時刻は実物に合わせていますが、秒単位の時刻・番線・折返し運用は公開情報にないため推定です。' +
      '通勤特快・特急かいじの三鷹通過時刻も新宿発車時刻からの推定で、駅間所要・停車時間はゲーム用に簡略化しています。' +
      'ダイヤ改正で時刻は変わります。スマホは横向きがおすすめです。</p>'
    : '<p style="color:#9a9ea8;font-size:13px">ゲーム用の簡略ダイヤです（上下とも5分間隔・14本、東京〜三鷹間で折返し）。' +
      '実在の時刻表ではありません。上部の切替で平日朝ラッシュの実ダイヤにもできます。スマホは横向きがおすすめです。</p>';
  return '<h2>' + (isStart ? "中央線 列車運行ゲーム" : "凡例・遊び方") + '</h2>' +
    intro +
    '<ul>' + typeList + '</ul>' +
    '<p>' + (real
      ? '通勤特快・かいじは快速に追いつきます。快速を<b>中野で待避</b>させて先に行かせるか、そのまま詰まらせるかは指令次第です。'
      : '特快系は快速より速く、後ろから追いつきます。快速を<b>中野などで待避</b>させて先に行かせるか、そのまま詰まらせるかは指令次第です。') +
    '駅名の下のチップが、その駅に停まる種別です。</p>' +
    '<ul>' +
    '<li><b>指示の出し方</b>: 列車をタップして選択 → 駅をタップすると、その駅での指示メニューが開きます</li>' +
    '<li><b>抑止</b>: 駅で発車を見合わせ、間隔を調整する</li>' +
    '<li><b>臨時通過</b>: 停車駅に停まらず通過して遅れを取り戻す</li>' +
    '<li><b>延発</b>: 発車時刻を1分単位で遅らせる</li>' +
    '<li><b>待避</b>: 待避線に入って後続列車を先に行かせる（東京・新宿・中野・三鷹のみ）</li>' +
    '<li><b>打ち切り（折返し）</b>: 方向を変えて対向方面の列車として使う（新宿・中野のみ）</li>' +
    '<li><b>単線運転</b>: 信号故障・車両故障の区間を対向線で徐行させる。対向列車は待たされます</li>' +
    '</ul>' +
    '<p><b>トラブル</b>は5種類。' +
    '<span style="color:#e84393;font-weight:800">信号故障</span>（片方向が不通）、' +
    '<span style="color:#ff4040;font-weight:800">非常停止ボタン押下</span>（その駅の発着・通過が停止、短時間）、' +
    '<span style="color:#c084fc;font-weight:800">線路内人立ち入り</span>と' +
    '<span style="color:#22d3ee;font-weight:800">踏切内車立ち往生</span>（上下線とも不通）、' +
    '<span style="color:#ffb020;font-weight:800">車両故障</span>（列車がその場で停止）。' +
    '復旧までの時間もそれぞれ違います。</p>' +
    '<p>' +
    '<span class="legend-dot" style="background:#35d65a"></span>進行' +
    '　<span class="legend-dot" style="background:#ffd23c"></span>注意' +
    '　<span class="legend-dot" style="background:#ff4040"></span>停止' +
    '　<span style="color:#ff7b7b;font-weight:800">+○分</span> 遅延</p>' +
    sourceNote +
    '<div class="btnrow">' +
    (isStart
      ? '<button class="blue" id="m-start-real" type="button">実ダイヤ 朝ラッシュで開始</button>' +
        '<button id="m-start-fiction" type="button">架空ダイヤで開始</button>' +
        '<button id="m-start-random" type="button">実ダイヤ＋ランダムトラブル</button>'
      : '<button class="blue" id="m-close" type="button">閉じる</button>' +
        '<button id="m-mode-real" type="button">実ダイヤ 朝ラッシュに切替</button>' +
        '<button id="m-mode-fiction" type="button">架空ダイヤに切替</button>') +
    '</div>';
}
function showHelp(isStart) {
  openModal(helpHtml(isStart));
  function startWith(mode, random) {
    reset(mode, random);
    closeModal(); S.started = true; S.paused = false; renderAll(true);
  }
  var bind = function (id, fn) {
    var el = document.getElementById(id);
    if (el) el.addEventListener("click", fn);
  };
  if (isStart) {
    bind("m-start-real", function () { startWith("real", false); });
    bind("m-start-fiction", function () { startWith("fiction", false); });
    bind("m-start-random", function () { startWith("real", true); });
  } else {
    bind("m-close", closeModal);
    bind("m-mode-real", function () { startWith("real", S.randomMode); });
    bind("m-mode-fiction", function () { startWith("fiction", S.randomMode); });
  }
}
function showTrainList() {
  var sorted = S.trains.slice().sort(function (a, b) {
    return a.dir !== b.dir ? b.dir - a.dir : a.number - b.number;
  });
  var chips = sorted.map(function (tr) {
    var where = tr.state === "dwell" ? STATIONS[tr.stationIdx].name + "停車" : STATIONS[tr.nextIdx].name + "へ走行中";
    var extra = "";
    if (tr.delay >= 1) extra += ' <span class="late">+' + Math.ceil(tr.delay) + '分</span>';
    if (tr.failed) extra += ' <span class="failed">車両故障</span>';
    if (tr.hold) extra += ' <span class="held">抑止</span>';
    if (tr.inSiding) extra += ' <span class="held">待避</span>';
    return '<button type="button" class="chip' + (tr.id === S.selectedId ? " sel" : "") +
      '" style="border-color:' + typeOf(tr).color + '" data-chip="' + tr.id + '">' +
      trainShort(tr) + (tr.dir > 0 ? " →" : " ←") +
      '<small>' + typeOf(tr).name + (tr.origin ? " " + tr.origin : "") + "・" + destName(tr) + "行き・" + where + extra + '</small></button>';
  }).join("") || '<p>運転中の列車はありません</p>';
  openModal(
    '<h2>列車一覧</h2>' +
    '<p>列車を選ぶと、その列車の位置まで配線図がスクロールします。あとは駅をタップして指示を出してください。</p>' +
    '<div class="chips">' + chips + '</div>' +
    '<div class="btnrow">' +
    '<button id="m-hold-all" type="button">全列車 発車見合わせ</button>' +
    '<button id="m-release-all" type="button">全列車 抑止解除</button>' +
    '<button class="blue" id="m-close" type="button">閉じる</button>' +
    '</div>'
  );
  Array.prototype.forEach.call(modal.querySelectorAll("[data-chip]"), function (b) {
    b.addEventListener("click", function () {
      S.selectedId = Number(b.getAttribute("data-chip"));
      S.confirmCancelId = null;
      closeMenu();
      closeModal();
      renderAll(true);
      var tr = selectedTrain();
      if (tr) scrollToTrain(tr);
    });
  });
  document.getElementById("m-hold-all").addEventListener("click", function () {
    S.trains.forEach(function (tr) {
      if (tr.state === "dwell") tr.hold = true;
      else getPlan(tr, tr.nextIdx).hold = true;
    });
    addLog("全列車に発車見合わせを指示しました。");
    closeModal(); renderAll(true);
  });
  document.getElementById("m-release-all").addEventListener("click", function () {
    S.trains.forEach(function (tr) {
      tr.hold = false;
      Object.keys(tr.plan).forEach(function (k) { tr.plan[k].hold = false; });
      if (tr.state === "dwell" && S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
    });
    addLog("全列車の抑止を解除しました。");
    closeModal(); renderAll(true);
  });
  document.getElementById("m-close").addEventListener("click", closeModal);
}

/* ---------- 操作系 ---------- */
document.getElementById("btn-pause").addEventListener("click", function () {
  if (!S.started) { S.started = true; S.paused = false; }
  else S.paused = !S.paused;
  renderAll(true);
});
document.getElementById("btn-step").addEventListener("click", function () {
  if (!S.started) return;
  for (var i = 0; i < 20; i++) step(0.05);
  renderAll(true);
});
document.getElementById("sel-speed").addEventListener("change", function (e) {
  S.speed = Number(e.target.value);
});
document.getElementById("btn-restart").addEventListener("click", function () {
  reset(S.mode, S.randomMode);
  S.started = true; S.paused = false;
  closeModal();
  renderAll(true);
});
document.getElementById("btn-help").addEventListener("click", function () { showHelp(false); });
document.getElementById("sel-mode").addEventListener("change", function (e) {
  reset(e.target.value, S.randomMode);
  S.started = true; S.paused = false;
  closeModal();
  renderAll(true);
});
document.getElementById("btn-trains").addEventListener("click", showTrainList);
document.getElementById("btn-fit").addEventListener("click", function () {
  fitMode = !fitMode;
  this.textContent = fitMode ? "通常表示" : "全体を見る";
  this.className = "btn" + (fitMode ? " active" : "");
  fitBoard(false);
  if (!fitMode) scrollToStation(4, false);
});
document.getElementById("btn-rotate-dismiss").addEventListener("click", function () {
  document.getElementById("rotate").classList.add("dismissed");
  fitBoard(true);
});
overlay.addEventListener("click", function (e) {
  if (e.target === overlay && S.started) closeModal();
});
document.addEventListener("keydown", function (e) {
  if ((e.code === "Enter" || e.code === "Space") && e.target && e.target.closest) {
    var trainG = e.target.closest("[data-train]");
    var stationG = e.target.closest("[data-station]");
    if (trainG) {
      e.preventDefault();
      S.selectedId = Number(trainG.getAttribute("data-train"));
      S.confirmCancelId = null;
      closeMenu();
      renderAll(true);
      return;
    }
    if (stationG) {
      e.preventDefault();
      openMenu(Number(stationG.getAttribute("data-station")), undefined);
      return;
    }
  }
  if (e.code === "Space" && S.started && !overlay.classList.contains("open")) {
    e.preventDefault();
    S.paused = !S.paused;
    renderAll(true);
  }
  if (e.code === "Escape") { closeMenu(); renderAll(true); }
});

/* ---------- メインループ ---------- */
var lastTs = null, renderAcc = 0;
function loop(ts) {
  requestAnimationFrame(loop);
  if (lastTs === null) { lastTs = ts; return; }
  var dtReal = Math.min(0.1, (ts - lastTs) / 1000);
  lastTs = ts;
  if (!S.paused && S.started) {
    var dtGame = dtReal * S.speed / 60;
    var steps = Math.max(1, Math.ceil(dtGame / 0.02));
    for (var i = 0; i < steps; i++) step(dtGame / steps);
  }
  renderAcc += dtReal;
  if (renderAcc > 0.12 && !S.paused) { renderAcc = 0; renderAll(false); }
}

reset("real", false);
fitBoard(false);
scrollToStation(4, false);
showHelp(true);
requestAnimationFrame(loop);
</script>
</body>
</html>
