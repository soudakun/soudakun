<html lang="ja">
<head>
<meta charset="utf-8" />
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
<meta name="color-scheme" content="dark" />
<link rel="icon" href="data:," />
<title>配線指令室 中央線 東京〜三鷹編</title>
<style>
* { box-sizing: border-box; }
html, body { margin: 0; padding: 0; height: 100%; }
body {
  background: #0b0b0c; color: #ececec;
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
.subbar, .bottombar {
  flex: 0 0 auto; display: flex; align-items: center; gap: 6px;
  background: #141414; border: 1px solid #333; border-radius: 3px;
  padding: 4px 6px; white-space: nowrap; overflow: hidden;
}
/* 上部UI: 中央線オレンジの帯＋指令盤（オリジナルデザイン）。
   ダイヤ選択はホーム画面のみ。ゲーム中は現在のダイヤ表示だけを置き、
   空いた幅は時計・停止/再開・倍速・凡例の拡大に使う。
   横向きスマホ幅でも右端が見切れないよう、各部品は下の
   ブレークポイントで段階的に圧縮する（横スクロールにはしない）。 */
.topbar {
  flex: 0 0 auto; display: flex; align-items: stretch; gap: 8px;
  background: #141414;
  border: 1px solid #3a3a3a; border-top: 3px solid #d35400; border-radius: 3px;
  padding: 6px 8px; white-space: nowrap; overflow: hidden;
}
.dia-plate {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  flex: 0 0 auto; padding: 2px 16px; border-radius: 3px;
  background: #241408; border: 1px solid #8a4a1c; line-height: 1.15;
}
.dia-plate b { font-size: 18px; font-weight: 900; color: #ffb37a; letter-spacing: .06em; }
.dia-plate small { font-size: 11.5px; font-weight: 700; color: #c9a184; letter-spacing: .04em; }
.clockbox {
  display: flex; flex-direction: column; align-items: center; justify-content: center;
  flex: 0 0 auto; padding: 2px 18px; border-radius: 3px;
  background: #000; border: 1px solid #3d3d3d;
}
.clock-label { font-size: 10.5px; font-weight: 700; color: #999; letter-spacing: .3em; line-height: 1.1; }
.speed-seg { display: flex; gap: 3px; flex: 0 0 auto; align-items: stretch; }
.speed-seg button {
  min-width: 52px; padding: 0 7px; border-radius: 3px;
  background: #1c1c1c; color: #d8d8d8; border: 1px solid #3d3d3d;
  font-size: 16px; font-weight: 800; font-variant-numeric: tabular-nums;
}
.speed-seg button.active { background: #e8e8e8; border-color: #fff; color: #111; }
#btn-pause {
  flex: 0 0 auto; min-width: 108px; border-radius: 3px; border: 1px solid;
  font-size: 18px; font-weight: 900; padding: 0 18px;
}
#btn-pause.green { background: #1e5c2e; border-color: #2e7d42; color: #eaffef; }
#btn-pause.orange { background: #7a3c00; border-color: #a85a10; color: #ffe9d2; }
#btn-help {
  flex: 0 0 auto; padding: 0 16px; border-radius: 3px;
  background: #1c1c1c; color: #d8d8d8; border: 1px solid #3d3d3d; font-size: 15.5px; font-weight: 700;
}
.spacer { flex: 1 1 auto; min-width: 2px; }
.btn {
  background: #222; color: #eee; border: 1px solid #444; border-radius: 3px;
  padding: 0 13px; height: 38px; font-size: 14.5px; font-weight: 700; flex: 0 0 auto;
}
.btn:active { background: #303030; }
.btn.warn-on { background: #6b4a00; border-color: #a67c00; color: #ffe1a8; }
.btn.auto-on { background: #1e5c2e; border-color: #2e7d42; color: #eaffef; }
.btn.active { background: #e8e8e8; border-color: #fff; color: #111; }
.clock {
  font-family: "SF Mono", "Roboto Mono", ui-monospace, monospace;
  font-size: 33px; font-weight: 700; letter-spacing: 1px; line-height: 1.05;
  color: #ffb000;
  font-variant-numeric: tabular-nums;
}

/* ===== トラブルバナー（2段目） ===== */
.banner {
  flex: 1 1 auto; min-width: 0; display: flex; align-items: center; gap: 8px;
  border-radius: 3px; padding: 0 11px; height: 38px;
  font-size: 15px; font-weight: 700; border: 1px solid #2e5c38; background: #101a12; color: #cfe8d4;
  overflow: hidden;
}
.banner.incident {
  border-color: #a67c00; color: #ffe1a8; background: #1c1708;
}
.banner .tag { background: #c98a00; color: #140e00; border-radius: 2px; padding: 2px 8px; font-size: 13px; flex: 0 0 auto; }
.banner .tag.ok { background: #2e7d42; color: #fff; }
.banner .msg { overflow: hidden; text-overflow: ellipsis; flex: 0 0 auto; }
.banner .sub { flex: 1 1 auto; min-width: 0; }
.banner .sub { font-weight: 400; font-size: 12.5px; opacity: .85; overflow: hidden; text-overflow: ellipsis; }
.banner .btn { height: 32px; font-size: 13.5px; padding: 0 10px; }

/* ===== 配線図（横スクロール） ===== */
.board-box {
  flex: 1 1 auto; min-height: 0; background: #0e0e0f; border: 1px solid #333; border-radius: 3px;
  overflow-x: auto; overflow-y: hidden; position: relative;
  scrollbar-width: thin; scrollbar-color: #4a4a4a #0e0e0f;
  cursor: grab; touch-action: pan-x pan-y;
}
.board-box:active { cursor: grabbing; }
.board-box::-webkit-scrollbar { height: 8px; }
.board-box::-webkit-scrollbar-thumb { background: #4a4a4a; border-radius: 2px; }
.board-box::-webkit-scrollbar-track { background: #0e0e0f; }
.board-inner { margin: 0 auto; }
svg.board { display: block; }
svg.board [data-train], svg.board [data-station] { cursor: pointer; }

/* ===== 下部バー ===== */
.bottombar { font-size: 15px; }
.sel-info { flex: 0 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; font-weight: 700; }
.sel-info .hint { font-weight: 400; color: #999; font-size: 12.5px; }
.sel-info .late { color: #ff7b7b; }
.sel-info .delay-badge {
  display: inline-block; background: #1c1c1c; border: 1px solid #a67c00; color: #ffcf5c;
  border-radius: 3px; padding: 1px 8px; font-size: 13px; font-weight: 800; vertical-align: 1px;
}
.sel-info .delay-badge.ontime { border-color: #2e7d42; color: #9fd8ae; }
.sel-info .pf { color: #cfe3ff; font-weight: 800; }
.ticker {
  flex: 1 1 auto; min-width: 0; display: flex; align-items: center; gap: 8px;
  border: 1px solid #6b5510; background: #171307; border-radius: 3px; padding: 0 13px; height: 38px; overflow: hidden;
}
.ticker .tag { background: #c98a00; color: #140e00; font-weight: 800; border-radius: 2px; padding: 1px 8px; flex: 0 0 auto; font-size: 13.5px; }
.ticker .time { color: #999; font-variant-numeric: tabular-nums; flex: 0 0 auto; }
.ticker .text { overflow: hidden; text-overflow: ellipsis; }
/* 列車選択中は下部に指令記録を出さず、その列車の情報だけを大きく表示 */
.bottombar { min-height: 48px; }
.bottombar.has-sel .ticker { display: none; }
.bottombar.has-sel .sel-info {
  flex: 1 1 auto; display: flex; align-items: center; gap: 12px; font-size: 16.5px;
}
.sel-info .train-name { font-size: 18.5px; font-weight: 900; flex: 0 0 auto; }
.sel-info .seg { flex: 0 0 auto; }
.sel-info .where { flex: 1 1 auto; min-width: 0; overflow: hidden; text-overflow: ellipsis; color: #ddd; font-weight: 600; }
.sel-info .next { color: #cfe3ff; font-weight: 800; flex: 0 0 auto; }
.sel-info .state-badge {
  flex: 0 0 auto; border-radius: 3px; padding: 2px 9px; font-size: 13.5px; font-weight: 800;
  background: #6b4a00; border: 1px solid #a67c00; color: #ffe1a8;
}
.sel-info .state-badge.bad { background: #8c1d22; border-color: #e04040; color: #ffd7d7; }
.bottombar.has-sel .sel-info .delay-badge { padding: 2px 11px; font-size: 14.5px; flex: 0 0 auto; }

/* ===== 列車×駅 指示メニュー（スクロールなしで全項目表示） ===== */
.menu {
  position: fixed; z-index: 40; width: min(384px, 96vw);
  max-height: calc(100dvh - 14px); overflow: hidden;
  background: #191919; border: 1px solid #555; border-radius: 4px;
  box-shadow: 0 8px 24px rgba(0,0,0,.65); padding: 10px;
  display: none;
}
.menu.open { display: block; }
.menu-head { display: flex; align-items: center; gap: 8px; }
.menu-title { flex: 1; font-size: 17.5px; font-weight: 800; color: #f0f0f0; line-height: 1.3; }
.menu-close { flex: 0 0 auto; width: 34px; height: 34px; border-radius: 3px; background: #222; color: #fff; border: 1px solid #444; font-size: 16px; }
.menu-sub { font-size: 13px; color: #c4c4c4; line-height: 1.5; margin: 3px 0 9px; }
.menu-sub .late { color: #ff7b7b; font-weight: 800; }
.menu-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 7px; }
.menu-item {
  display: flex; align-items: center; gap: 6px; width: 100%; text-align: left;
  background: #111; color: #f0f0f0; border: 1px solid #3d3d3d; border-radius: 3px;
  padding: 7px 10px; font-size: 15.5px; font-weight: 800; min-height: 46px;
}
.menu-item:active:not(:disabled) { background: #262626; }
.menu-item .desc { display: block; font-size: 11px; font-weight: 400; color: #999; margin-top: 1px; line-height: 1.4; }
.menu-item .grow { flex: 1; min-width: 0; }
.menu-item .badge { flex: 0 0 auto; font-size: 11.5px; font-weight: 800; border-radius: 2px; padding: 2px 7px; background: #2c2c2c; color: #bbb; }
.menu-item .badge.on { background: #6b4a00; color: #ffe1a8; border: 1px solid #a67c00; }
.menu-item .badge.plan { background: #1d3550; color: #cfe3ff; border: 1px solid #4a7ab5; }
.menu-item.danger { border-color: #6e2a2a; color: #ffb3b3; }
.menu-item.confirm { background: #8c1d22; color: #fff; border-color: #ff5a5a; }
.menu-item.wide { grid-column: 1 / -1; }
.enpatsu { grid-column: 1 / -1; display: flex; align-items: center; gap: 8px; background: #111; border: 1px solid #3d3d3d; border-radius: 3px; padding: 5px 10px; min-height: 46px; }
.enpatsu .grow { flex: 1; font-size: 16px; font-weight: 800; }
.enpatsu .desc { display: block; font-size: 11px; font-weight: 400; color: #999; }
.enpatsu button { width: 42px; height: 36px; border-radius: 3px; background: #222; color: #fff; border: 1px solid #444; font-size: 19px; font-weight: 800; }
.enpatsu .val { min-width: 54px; text-align: center; font-weight: 800; font-variant-numeric: tabular-nums; }
.platform-row {
  display: flex; align-items: stretch; gap: 7px; margin: 0 0 7px;
  background: #111; border: 1px solid #3d3d3d; border-radius: 3px; padding: 7px 10px;
}
.platform-row .pf-label { flex: 1 1 auto; min-width: 0; font-size: 15.5px; font-weight: 800; line-height: 1.25; }
.platform-row .pf-label .desc { display: block; font-size: 11px; font-weight: 400; color: #999; margin-top: 1px; line-height: 1.4; }
.pf-btn {
  flex: 0 0 auto; min-width: 76px; padding: 4px 8px; border-radius: 3px;
  background: #1c1c1c; color: #eee; border: 1px solid #555;
  font-size: 17px; font-weight: 800; line-height: 1.2; font-variant-numeric: tabular-nums;
}
.pf-btn small { display: block; font-size: 10.5px; font-weight: 600; color: #999; }
.pf-btn.sel { background: #e8e8e8; border-color: #fff; color: #111; }
.pf-btn.sel small { color: #444; }
.pf-btn.occupied:not(.sel) { border-color: #8c4a3a; color: #e8b4a4; }
.menu-note { font-size: 11.5px; color: #999; line-height: 1.45; margin: 8px 2px 0; }

/* ===== モーダル ===== */
.overlay {
  position: fixed; inset: 0; background: rgba(0,0,0,.78); z-index: 50;
  display: none; align-items: center; justify-content: center; padding: 12px;
}
.overlay.open { display: flex; }
.modal {
  background: #191919; border: 1px solid #4a4a4a; border-radius: 4px;
  max-width: 660px; width: 100%; max-height: 94dvh; overflow-y: auto; padding: 16px 18px 14px;
}
.modal h2 { margin: 0 0 8px; font-size: 22px; }
.modal p, .modal li { font-size: 14.5px; line-height: 1.65; color: #e6e7ea; }
.modal ul { margin: 6px 0; padding-left: 1.3em; }
.modal .btnrow { display: flex; flex-wrap: wrap; gap: 8px; margin-top: 12px; }
.modal .btnrow button { flex: 1 1 40%; font-size: 16px; height: 48px; background: #222; color: #f0f0f0; border: 1px solid #444; border-radius: 3px; font-weight: 700; }
.modal .btnrow button.blue { background: #2456a6; border-color: #3a6db8; }
.type-tag { display: inline-block; border: 2px solid; border-radius: 2px; padding: 0 7px; font-weight: 800; font-size: 13.5px; line-height: 1.5; vertical-align: 1px; }
.legend-dot { display: inline-block; width: 11px; height: 11px; border-radius: 50%; margin-right: 5px; vertical-align: -1px; }
.chips { display: flex; flex-wrap: wrap; gap: 7px; margin-top: 8px; }
.chip {
  background: #111; border: 2px solid #d35400; color: #fff; border-radius: 3px;
  padding: 5px 11px; font-size: 16px; font-weight: 800; line-height: 1.3; text-align: left; min-height: 46px;
}
.chip small { display: block; font-size: 11px; font-weight: 400; color: #aaa; }
.chip.sel { background: #262626; border-color: #fff !important; }
.chip .late { color: #ff7b7b; font-weight: 800; }
.chip .held { color: #ffd23c; font-weight: 800; }
.chip .failed { color: #ff7b7b; font-weight: 800; }

/* ===== 縦向きオーバーレイ ===== */
.rotate {
  position: fixed; inset: 0; z-index: 55; display: none; /* ホーム画面(z-index:60)より下: 縦向きでもホームは操作できる */
  background: rgba(3,3,4,.94); color: #fff;
  flex-direction: column; align-items: center; justify-content: center;
  text-align: center; padding: 28px 24px;
}
.rotate h2 { font-size: clamp(21px, 6.2vw, 27px); margin: 22px 0 12px; line-height: 1.4; white-space: nowrap; }
.rotate p { font-size: 16px; line-height: 1.8; color: #e6e7ea; margin: 4px 0; max-width: 430px; }
.rotate button {
  margin-top: 26px; min-width: 220px; height: 54px; font-size: 17px; font-weight: 700;
  background: #222; color: #fff; border: 1px solid #666; border-radius: 3px;
}
@media (orientation: portrait) and (max-width: 900px) {
  .rotate:not(.dismissed) { display: flex; }
}
.rotate-icon { /* 配線図モチーフは静止表示 */ }
@keyframes tilt {
  0%, 18% { transform: rotate(0deg); }
  55%, 82% { transform: rotate(-90deg); }
  100% { transform: rotate(0deg); }
}
@media (prefers-reduced-motion: reduce) { .rotate-icon { animation: none; } }

/* ===== 小さい横画面での圧縮（メニューはスクロールなしで収める） ===== */
@media (max-height: 500px) {
  .wrap { gap: 4px; padding-top: 4px; }
  .topbar { padding: 4px 6px; gap: 6px; }
  .dia-plate { padding: 1px 11px; }
  .dia-plate b { font-size: 15.5px; }
  .dia-plate small { font-size: 10px; }
  .clockbox { padding: 1px 12px; }
  .clock { font-size: 25px; }
  .clock-label { display: none; }
  .speed-seg button { min-width: 44px; font-size: 14px; }
  #btn-pause { min-width: 92px; font-size: 16px; }
  #btn-help { padding: 0 12px; font-size: 13.5px; }
  .btn, .banner, .ticker { height: 33px; font-size: 13px; }
  .banner .btn { height: 26px; font-size: 12px; }
  .bottombar { font-size: 13.5px; min-height: 41px; }
  .bottombar.has-sel .sel-info { font-size: 15px; gap: 9px; }
  .sel-info .train-name { font-size: 16.5px; }
  .menu { padding: 8px 10px; }
  .menu-title { font-size: 16px; }
  .menu-close { width: 31px; height: 31px; }
  .menu-sub { font-size: 12px; margin-bottom: 6px; line-height: 1.4; }
  .menu-grid { gap: 5px; }
  .menu-item, .enpatsu { min-height: 40px; padding: 5px 9px; font-size: 14.5px; }
  .platform-row { padding: 5px 9px; margin-bottom: 5px; }
  .platform-row .pf-label { font-size: 14.5px; }
  .pf-btn { min-width: 68px; font-size: 15.5px; padding: 3px 6px; }
  .menu-item .desc, .enpatsu .desc { font-size: 10.5px; }
  .enpatsu button { width: 36px; height: 32px; }
  .menu-note { margin-top: 5px; font-size: 10.5px; }
}
@media (max-width: 980px) {
  .topbar { gap: 6px; padding: 5px 6px; }
  .brand { padding-right: 7px; }
  .brand b { font-size: 15.5px; }
  .dia-plate { padding: 1px 10px; }
  .dia-plate b { font-size: 15px; }
  .speed-seg button { min-width: 42px; font-size: 14px; padding: 0 4px; }
  .clockbox { padding: 1px 10px; }
  .clock { font-size: 26px; }
  #btn-pause { min-width: 88px; font-size: 16px; padding: 0 10px; }
  #btn-help { padding: 0 11px; font-size: 14px; }
  .subbar .btn { padding: 0 9px; font-size: 13.5px; }
  .banner { font-size: 14px; padding: 0 8px; gap: 6px; }
  .banner .msg { flex: 0 1 auto; min-width: 0; }
  .banner .recover { font-size: 12px; padding: 2px 7px; }
  .banner .btn { font-size: 12px; padding: 0 7px; }
  #btn-goto-incident { display: none; }
}
@media (max-width: 820px) {
  .hide-sm { display: none !important; }
  .brand small { display: none; }
  .dia-plate small { display: none; }
  .speed-seg button { min-width: 38px; }
  .clock { font-size: 23px; }
  #btn-pause { min-width: 80px; }
  .pill, .btn { padding: 0 8px; }
  .banner .sub { display: none; }
}
@media (max-width: 760px) {
  .dia-plate { padding: 1px 8px; }
  .dia-plate b { font-size: 14px; }
  .speed-seg button { min-width: 36px; font-size: 13px; }
  .clockbox { padding: 1px 8px; }
  .clock { font-size: 21px; }
  #btn-pause { min-width: 74px; font-size: 15px; }
  #btn-help { padding: 0 9px; font-size: 13px; }
}
@media (max-width: 640px) {
  .hide-xs { display: none !important; }
  #btn-trains { display: none; }
  .topbar { gap: 4px; padding: 4px; }
  .topbar .spacer { display: none; }
  .subbar, .bottombar { gap: 4px; padding: 4px; }
  .dia-plate { padding: 1px 7px; }
  .dia-plate b { font-size: 13px; }
  .clockbox { padding: 1px 7px; }
  .clock-label { display: none; }
  .clock { font-size: 19px; letter-spacing: 0; }
  .speed-seg button { min-width: 32px; font-size: 12.5px; padding: 0 3px; }
  #btn-pause { min-width: 64px; font-size: 14px; padding: 0 7px; }
  #btn-help { padding: 0 8px; font-size: 12.5px; }
  .btn { padding: 0 8px; font-size: 12.5px; }
  .banner { font-size: 12.5px; padding: 0 7px; }
  .ticker { font-size: 12.5px; padding: 0 8px; gap: 5px; }
  .sel-info { font-size: 12.5px; }
  .bottombar.has-sel .sel-info { font-size: 13.5px; gap: 7px; }
  .sel-info .train-name { font-size: 15px; }
  .bottombar.has-sel .sel-info .delay-badge { font-size: 12.5px; padding: 1px 7px; }
}

/* ===== 配線指令室: ブランド / ホーム画面 ===== */
.brand { display:flex; flex-direction:column; justify-content:center; flex:0 0 auto; padding:0 10px 0 2px; border-right:1px solid #3a3a3a; line-height:1.15; }
.brand b { font-size:17px; letter-spacing:.14em; color:#fff; }
.brand small { font-size:10.5px; color:#e8915a; font-weight:800; letter-spacing:.08em; }
.home { position:fixed; inset:0; z-index:60; display:none; overflow-y:auto; background:#0d0f11; color:#f2f2f2;
  padding: max(14px, env(safe-area-inset-top,0px)) 16px calc(16px + max(env(safe-area-inset-bottom,0px), var(--bottom-padding,0px))); }
.home.open { display:block; }
.home-inner { max-width:1060px; margin:0 auto; }
.home-head { display:flex; align-items:center; gap:16px; border-bottom:3px solid #d35400; padding:6px 2px 14px; }
.home-mark { flex:0 0 auto; }
.home-kicker { font-size:12px; font-weight:800; letter-spacing:.34em; color:#e8915a; }
.home-title { font-size:clamp(34px,6vw,54px); font-weight:900; letter-spacing:.1em; line-height:1.1; margin:2px 0; }
.home-sub { font-size:clamp(14px,2.4vw,18px); font-weight:800; color:#cfd6dd; }
.home-sub .line-chip { display:inline-block; background:#d35400; color:#fff; border-radius:2px; padding:1px 9px; margin-right:8px; letter-spacing:.06em; }
.home-grid { display:grid; grid-template-columns:1.12fr .88fr; gap:18px; margin-top:16px; align-items:start; }
.home-sec-title { font-size:13px; font-weight:900; letter-spacing:.22em; color:#9fb0bd; margin:0 0 8px; }
.route-list { display:flex; flex-direction:column; gap:8px; }
.route-card { display:flex; align-items:center; gap:12px; width:100%; text-align:left; background:#15181b; color:#f2f2f2;
  border:1px solid #39424b; border-left:6px solid #4a5560; border-radius:3px; padding:11px 14px; }
.route-card .route-name { font-size:19px; font-weight:900; }
.route-card .route-desc { display:block; font-size:12.5px; color:#a7b2bc; font-weight:600; margin-top:1px; }
.route-card .route-state { margin-left:auto; flex:0 0 auto; font-size:12.5px; font-weight:900; border:1px solid #4a5560; color:#9fb0bd; border-radius:2px; padding:3px 9px; }
.route-card.playable { border-left-color:#d35400; background:#191410; }
.route-card.playable .route-state { background:#d35400; border-color:#d35400; color:#fff; }
.route-card:disabled { opacity:.55; cursor:not-allowed; }
.home-dia { display:grid; grid-template-columns:1fr 1fr; gap:8px; }
.home-dia button { background:#15181b; color:#f2f2f2; border:1px solid #39424b; border-radius:3px; padding:9px 12px; text-align:left;
  font-size:17px; font-weight:900; line-height:1.25; }
.home-dia button small { display:block; font-size:11.5px; color:#a7b2bc; font-weight:700; }
.home-dia button.sel { background:#e8e8e8; color:#111; border-color:#fff; }
.home-dia button.sel small { color:#444; }
.howto { display:flex; gap:8px; margin-top:16px; }
.howto .step { flex:1; background:#12161a; border:1px solid #2c353d; border-radius:3px; padding:9px 11px; font-size:13px; line-height:1.55; color:#d7dee5; }
.howto .step b { display:block; font-size:14.5px; color:#fff; }
.howto .step .no { display:inline-block; background:#24506e; color:#d8ecfa; font-weight:900; border-radius:2px; padding:0 7px; margin-right:6px; font-size:12px; }
.home-start { width:100%; margin-top:16px; height:58px; font-size:21px; font-weight:900; letter-spacing:.12em;
  background:#c74e12; color:#fff; border:1px solid #e06a28; border-radius:3px; }
.home-start:active { background:#a83f0d; }
.home-note { font-size:12px; color:#8d99a4; line-height:1.65; margin:12px 2px 0; }
.home-resume { font-size:13px; color:#ffd9c4; font-weight:700; margin-top:8px; min-height:1em; }

/* ===== 事象カード（上部）と指令記録（下部）: 独自表示 ===== */
.banner { border-radius:2px; }
.banner.incident { background:#171210; border:1px solid #5a4038; border-left:7px solid #ff6a3d; color:#f5e9e2; }
.banner .tag { background:transparent; color:#ffb08a; border:1px solid #8a5a44; letter-spacing:.18em; }
.banner .tag.ok { background:transparent; color:#9fd8ae; border:1px solid #2e5c38; }
.banner .recover { flex:0 0 auto; background:#241a16; border:1px solid #6b4a3a; border-radius:2px; padding:2px 9px;
  font-size:13px; font-weight:800; color:#ffd9c4; font-variant-numeric:tabular-nums; }
.ticker { background:#10161d; border:1px solid #2c4258; border-radius:2px; }
.ticker .tag { background:#1d3247; color:#bcd9f2; border:1px solid #33526e; letter-spacing:.14em; }
.ticker .time { color:#8fb4d4; font-weight:800; }

/* ===== 指示シート（下部シート型・漢字スタンプ付き2〜3列） ===== */
.menu { left:50%; right:auto; top:auto; transform:translateX(-50%);
  bottom:calc(6px + max(env(safe-area-inset-bottom,0px), var(--bottom-padding,0px)));
  width:min(780px,97vw); background:#14171a; border:1px solid #46525d; border-top:4px solid #d35400;
  border-radius:6px 6px 3px 3px; box-shadow:0 -10px 34px rgba(0,0,0,.7); padding:10px 12px; }
.menu-head { gap:10px; }
.menu-stamp { flex:0 0 auto; writing-mode:vertical-rl; background:#c74e12; color:#fff; font-weight:900;
  letter-spacing:.3em; font-size:13px; padding:7px 3px; border-radius:2px; }
.menu-title { font-size:18px; }
.menu-title .train-chip { display:inline-block; border:2px solid; border-radius:2px; padding:0 8px; margin-right:6px; background:#0e0f10; }
.menu-sub { display:flex; flex-wrap:wrap; gap:5px; margin:8px 0 9px; }
.menu-sub .info-chip { background:#1c2228; border:1px solid #333f49; border-radius:2px; padding:2px 8px; font-size:12.5px; color:#d7dee5; }
.menu-sub .info-chip.warn { border-color:#8c3a3a; color:#ffb3b3; background:#2a1414; font-weight:800; }
.menu-grid { grid-template-columns:repeat(3,1fr); }
.menu-item, .enpatsu, .platform-row { background:#101317; border-color:#333f49; border-radius:3px; }
.mi-icon { flex:0 0 auto; width:30px; height:30px; display:flex; align-items:center; justify-content:center;
  background:#1d3247; color:#bcd9f2; border:1px solid #33526e; border-radius:2px; font-size:16px; font-weight:900; }
.menu-item.danger .mi-icon { background:#3a1414; color:#ffb3b3; border-color:#6e2a2a; }
.menu-item.confirm .mi-icon { background:#fff; color:#8c1d22; border-color:#fff; }
@media (max-width:640px) { .menu-grid { grid-template-columns:1fr 1fr; } }
@media (max-height:500px) {
  .menu { padding:7px 10px; }
  .menu-stamp { padding:4px 2px; font-size:11.5px; }
  .menu-sub { margin:5px 0 6px; }
  .menu-note { display:none; }
  .mi-icon { width:26px; height:26px; font-size:14px; }
}
@media (max-width: 560px) {
  .topbar { flex-wrap: wrap; }
  .topbar .spacer { flex: 1 1 auto; display: block; }
  .speed-seg { order: 5; flex: 1 1 100%; }
  .speed-seg button { flex: 1 1 0; min-height: 34px; }
}
@media (max-width:760px) {
  .home-grid { grid-template-columns:1fr; }
  .howto { flex-direction:column; }
  .brand { display:none; }
}
</style>
</head>
<body>

<!-- ホーム画面: 配線指令室 -->
<div class="home open" id="home">
  <div class="home-inner">
    <div class="home-head">
      <svg class="home-mark" width="86" height="62" viewBox="0 0 86 62" aria-hidden="true">
        <line x1="4" y1="18" x2="82" y2="18" stroke="#d8d8d8" stroke-width="3"/>
        <line x1="4" y1="44" x2="82" y2="44" stroke="#d8d8d8" stroke-width="3"/>
        <line x1="22" y1="44" x2="48" y2="18" stroke="#d35400" stroke-width="3"/>
        <line x1="48" y1="44" x2="66" y2="18" stroke="#5a6b78" stroke-width="2.4"/>
        <circle cx="14" cy="18" r="5" fill="#0d0f11" stroke="#fff" stroke-width="2.4"/>
        <circle cx="72" cy="44" r="5" fill="#0d0f11" stroke="#fff" stroke-width="2.4"/>
        <rect x="34" y="24" width="18" height="13" fill="#d35400"/>
      </svg>
      <div>
        <div class="home-kicker">列車運行指令ゲーム</div>
        <div class="home-title">配線指令室</div>
        <div class="home-sub"><span class="line-chip">中央線</span>東京〜三鷹編</div>
      </div>
    </div>
    <div class="home-grid">
      <div>
        <p class="home-sec-title">路線を選ぶ</p>
        <div class="route-list">
          <button class="route-card playable" type="button" id="route-chuo">
            <span><span class="route-name">中央線 東京〜三鷹</span>
            <span class="route-desc">快速・中央特快・青梅特快・通勤快速／特快・特急あずさ／かいじ</span></span>
            <span class="route-state">プレイ可</span>
          </button>
          <button class="route-card" type="button" disabled>
            <span><span class="route-name">山手線</span>
            <span class="route-desc">内回り・外回り</span></span>
            <span class="route-state">準備中</span>
          </button>
          <button class="route-card" type="button" disabled>
            <span><span class="route-name">京浜東北線</span>
            <span class="route-desc">大宮〜大船</span></span>
            <span class="route-state">準備中</span>
          </button>
          <button class="route-card" type="button" disabled>
            <span><span class="route-name">総武線 各駅停車</span>
            <span class="route-desc">千葉〜三鷹</span></span>
            <span class="route-state">準備中</span>
          </button>
        </div>
      </div>
      <div>
        <p class="home-sec-title">ダイヤを選ぶ（平日）</p>
        <div class="home-dia" id="home-dia">
          <button type="button" data-home-dia="morning">朝 6:00–9:00<small>通勤特快と2分間隔の上り快速</small></button>
          <button type="button" data-home-dia="noon">昼 11:00–14:00<small>中央特快・青梅特快と特急</small></button>
          <button type="button" data-home-dia="evening">夕方 17:00–20:00<small>通勤快速と東京発の特急</small></button>
          <button type="button" data-home-dia="night">夜 21:00–24:00<small>中央特快と最終の特急かいじ</small></button>
        </div>
        <p class="home-note" style="margin-top:8px">ダイヤはこのホーム画面で選びます。ゲーム中は変更できないので、変えるときはホームに戻ってください。</p>
        <div class="howto">
          <div class="step"><b><span class="no">1</span>列車を選ぶ</b>配線図の列車をタップ。進路と各駅の予定番線が色で示されます。</div>
          <div class="step"><b><span class="no">2</span>駅を選ぶ</b>指示を出す駅をタップすると、下部に指令シートが開きます。</div>
          <div class="step"><b><span class="no">3</span>指令を出す</b>抑止・待避・折返し・番線指定で、トラブル時もダイヤを守ります。</div>
        </div>
      </div>
    </div>
    <button class="home-start" id="home-start" type="button">指令を開始する</button>
    <div class="home-resume" id="home-resume"></div>
    <p class="home-note">配線指令室は、路線ごとに編を増やしていくシリーズです。中央線編のダイヤは平日の公開時刻表（JR東日本 駅時刻表）を参照しています。秒・番線など公開情報にない部分は推定で、詳しくはゲーム内の「凡例?」に書いてあります。スマホは横向きがおすすめです。</p>
  </div>
</div>
<div class="wrap">

  <!-- 上部バー: 現在のダイヤ表示（変更はホーム画面のみ）・現在時刻・停止/再開・倍速 -->
  <div class="topbar">
    <div class="brand" aria-hidden="true"><b>配線指令室</b><small>中央線 東京〜三鷹編</small></div>
    <div class="dia-plate" aria-label="現在のダイヤ（変更はホーム画面から）">
      <b id="dia-label">朝ダイヤ</b>
      <small id="dia-range">6:00–9:00</small>
    </div>
    <span class="spacer"></span>
    <div class="clockbox">
      <span class="clock-label">現在時刻</span>
      <span class="clock" id="clock">06:00:00</span>
    </div>
    <button id="btn-pause" class="green" type="button">開始</button>
    <div class="speed-seg" role="group" aria-label="倍速選択">
      <button type="button" data-speed="1">1×</button>
      <button type="button" data-speed="2">2×</button>
      <button type="button" data-speed="5">5×</button>
      <button type="button" data-speed="10">10×</button>
      <button type="button" data-speed="20">20×</button>
    </div>
    <button id="btn-help" type="button">凡例?</button>
  </div>

  <!-- 2段目: 表示操作 + トラブルバナー -->
  <div class="subbar">
    <button class="btn" id="btn-home" type="button">⌂ ホーム</button>
    <button class="btn" id="btn-fit" type="button">全体を見る</button>
    <button class="btn" id="btn-trains" type="button">列車一覧</button>
    <button class="btn hide-sm" id="btn-restart" type="button">最初から</button>
    <button class="btn hide-sm" id="btn-step" type="button" title="1分早送り">+1分</button>
    <button class="btn auto-on" id="btn-auto" type="button" title="トラブル時に自動で抑止・折返し・番線指定を行う">オート ON</button>
    <div class="banner" id="banner"></div>
  </div>

  <!-- 配線図（横スクロール） -->
  <div class="board-box" id="board-box">
    <div class="board-inner" id="board-inner">
      <svg class="board" id="board" viewBox="0 0 3180 460" role="img" aria-label="中央線 東京〜三鷹 配線図"></svg>
    </div>
  </div>

  <!-- 下部バー: 未選択時は指令記録、列車選択中はその列車の情報だけ -->
  <div class="bottombar" id="bottombar">
    <span class="sel-info" id="sel-info"></span>
    <div class="ticker" aria-live="polite">
      <span class="tag">指令記録</span>
      <span class="time" id="ticker-time">06:00</span>
      <span class="text" id="ticker-text">朝ダイヤで運転しています。</span>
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
  <svg class="rotate-icon" width="170" height="92" viewBox="0 0 170 92" aria-hidden="true">
    <line x1="8" y1="30" x2="162" y2="30" stroke="#d8d8d8" stroke-width="3"/>
    <line x1="8" y1="62" x2="162" y2="62" stroke="#d8d8d8" stroke-width="3"/>
    <line x1="52" y1="62" x2="92" y2="30" stroke="#d35400" stroke-width="3"/>
    <circle cx="30" cy="30" r="6" fill="#0d0f11" stroke="#fff" stroke-width="2.6"/>
    <circle cx="140" cy="62" r="6" fill="#0d0f11" stroke="#fff" stroke-width="2.6"/>
    <rect x="76" y="39" width="22" height="14" fill="#d35400"/>
    <path d="M118 12 A 26 26 0 0 1 142 26" fill="none" stroke="#e8915a" stroke-width="4" stroke-linecap="round"/>
    <polygon points="134,18 150,28 133,34" fill="#e8915a"/>
  </svg>
  <h2>指令盤は横長です</h2>
  <p>配線指令室では、東京から三鷹までの配線を横に眺めながら指令を出します。端末を横向きにすると全体が見渡せます。</p>
  <p>自動回転がオフのときは、オンにしてから横向きにしてください。</p>
  <button id="btn-rotate-dismiss" type="button">縦のまま開く</button>
</div>

<script>
"use strict";
/* ============================================================
   配線指令室 中央線 東京〜三鷹編
   ダイヤは4つから選択: 朝6:00-9:00 / 昼11:00-14:00 /
   夕方17:00-20:00 / 夜21:00-24:00。いずれも平日の公開時刻表
   （JR東日本 駅時刻表 2026年12月号データ）の東京駅下り・
   三鷹駅上り・新宿駅の発車時刻と特急あずさ・かいじの時刻を参照。
   秒・番線・三鷹通過時刻は推定で、駅間所要・停車時間は
   ゲーム用に簡略化している。新宿始発の一部快速は省略。
   三鷹では折返しせず、下りは三鷹以西へ直通、上りは三鷹以西から
   時刻表どおり入ってくる。折返し指示ができるのは新宿・中野
   （東京は終着駅で待避・折返しなし、待避・折返しは新宿・中野）。
   番線はJR東日本の駅構内図に合わせ、中野は下り6番線・上り8番線で
   7番線は上下共用の中線（待避・折返し用）、三鷹は下り3・4番線・
   上り5・6番線（快速は副本線の3・5番線、特快・特急は本線の4・6番線が目安）。
   ダイヤの選択はホーム画面のみで、ゲーム中は変更できない。
   三鷹以西も線路は続いており、下りは画面外へ抜け、上りは画面外から入る。
   種別: 快速 / 中央特快 / 青梅特快 / 通勤快速（夕方下り）/
         通勤特快（朝上り）/ 特急あずさ・かいじ
   トラブル: 信号故障 / 非常停止ボタン押下 / 線路内人立ち入り /
             車両故障 / ホームドア点検 / 線路内発煙
             （東京〜三鷹間に踏切はないため踏切トラブルはない）
   トラブル発生時は付近の列車が直ちに緊急停車し、安全確認が
   終わる（復旧する）まで停車を続ける。オート機能は
   トラブル時に自動で抑止・折返し・番線指定などを行う。
   ============================================================ */
var STATIONS = [
  { name: "東京",     pos: 0.0 },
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
  { name: "三鷹",     pos: 26.1 }
];
var LAST = STATIONS.length - 1;
var LINE_END = STATIONS[LAST].pos;
var SEG_RUN = [2, 2, 4, 4, 4, 3, 2, 2, 2, 2, 2]; // 駅間所要（分・快速基準）
var DWELL = 0.5;
var TURNBACK_TIME = 3;
var CAPACITY = 1600;
var START_MIN = 6 * 60; // 選択中ダイヤの開始時刻（分）
var ACCEL = 1.6, BRAKE = 1.4;
var MIN_GAP = 0.38;

/* 種別定義。stops は駅indexごとの停車可否（東京〜三鷹間の実態）
   中央特快・青梅特快: 中野の次は三鷹（荻窪・吉祥寺も通過）。
   通勤快速（平日夕方〜夜の下り）: 荻窪・吉祥寺にも停車。
   通勤特快（平日朝の上り）: 三鷹・中野も通過し新宿までノンストップ。
   特急あずさ・かいじ: この区間では新宿・東京のみ停車。 */
function stopsExcept(skip) {
  var a = [];
  for (var i = 0; i <= LAST; i++) a.push(skip.indexOf(i) < 0);
  return a;
}
var TYPES = {
  rapid:   { key: "rapid",   name: "快速",     short: "快",   color: "#e07a1e",
             destDown: "高尾", stops: stopsExcept([]),           runFactor: 1.0,  vmax: 1.5 },
  chuo:    { key: "chuo",    name: "中央特快", short: "中特", color: "#4da3ff",
             destDown: "高尾", stops: stopsExcept([6, 7, 8, 9, 10]), runFactor: 0.88, vmax: 1.6 },
  ome:     { key: "ome",     name: "青梅特快", short: "青特", color: "#2ecc71",
             destDown: "青梅", stops: stopsExcept([6, 7, 8, 9, 10]), runFactor: 0.88, vmax: 1.6 },
  tsukin:  { key: "tsukin",  name: "通勤快速", short: "通快", color: "#c084fc",
             destDown: "高尾", stops: stopsExcept([6, 7, 9]),    runFactor: 0.9,  vmax: 1.6 },
  commuter: { key: "commuter", name: "通勤特快", short: "通特", color: "#ff4081",
             destDown: "高尾", stops: stopsExcept([5, 6, 7, 8, 9, 10, 11]), runFactor: 0.8, vmax: 1.8 },
  azusa:   { key: "azusa",   name: "特急あずさ", short: "特あ", color: "#7dd3fc",
             destDown: "松本", stops: stopsExcept([1, 2, 3, 5, 6, 7, 8, 9, 10, 11]), runFactor: 0.78, vmax: 1.9, limited: true },
  kaiji:   { key: "kaiji",   name: "特急かいじ", short: "特か", color: "#ab7bff",
             destDown: "甲府", stops: stopsExcept([1, 2, 3, 5, 6, 7, 8, 9, 10, 11]), runFactor: 0.78, vmax: 1.9, limited: true }
};
function diaTypeOrder() {
  var dia = S ? S.dia : "morning";
  if (dia === "morning") return ["rapid", "chuo", "ome", "commuter", "azusa", "kaiji"];
  if (dia === "noon") return ["rapid", "chuo", "ome", "azusa", "kaiji"];
  if (dia === "evening") return ["rapid", "chuo", "ome", "tsukin", "azusa", "kaiji"];
  return ["rapid", "chuo", "ome", "tsukin", "azusa", "kaiji"];
}
function isLimited(tr) { return !!TYPES[tr.type].limited; }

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

/* ---------- 4つのダイヤ（平日・公開発車時刻を参照） ----------
   下り: 東京駅発車時刻。無印=快速高尾行き、青=青梅、武=武蔵小金井、
   豊=豊田、八=八王子、立=立川、大=大月、河=河口湖、竜=竜王、松=松本、甲=甲府。
   上り: 三鷹駅発車時刻（全て東京行き）。三鷹以西から来たものとして入線する。
   特急下り新宿始発・特急上り（新宿着）・通勤特快（新宿発）は別表。
   列車表示の数字は発車時刻（例: 快734＝東京7:34発）で、特急は号数。 */
var DIAS = {
  morning: { key: "morning", label: "朝ダイヤ", range: "6:00–9:00", start: 360, end: 540,
    desc: "通勤特快と2分間隔の上り快速で最も混む時間帯" },
  noon: { key: "noon", label: "昼ダイヤ", range: "11:00–14:00", start: 660, end: 840,
    desc: "中央特快・青梅特快と特急あずさ／かいじが走る" },
  evening: { key: "evening", label: "夕方ダイヤ", range: "17:00–20:00", start: 1020, end: 1200,
    desc: "通勤快速と東京発の特急が次々に発車する帰宅ラッシュ" },
  night: { key: "night", label: "夜ダイヤ", range: "21:00–24:00", start: 1260, end: 1440,
    desc: "本数は減り、中央特快と最終の特急かいじが走る" }
};
var DOWN_TOKYO = {
  5:  "18,29,42,53",
  6:  "05,中特11,17,22青,中特28,31,37,45,51青,56",
  7:  "01,04八,08,14,20,23武,26,29青,34,36武,40,43青,46,50武,55,57青",
  8:  "00,02豊,04青,07,09武,12,15豊,17,20立,22武,24豊,26,28青,30豊,33武,35豊,37,39豊,41武,43青,46,48武,50豊,52八,54大,57武,59豊",
  10: "00,中特05,10,14青,青特19青,23立,27,中特32大,34立,37青,43,49豊,中特54,57",
  11: "01豊,中特06大,09青,13,19,中特26,29青,青特34青,38八,43青,50豊,中特54大,57",
  12: "中特03,05青,09,17豊,中特21,25,29豊,青特34青,38,43青,中特50大,55青,59",
  13: "03立,中特08,10青,17,中特21大,25豊,30,青特34青,40青,45豊,中特50,55,59青",
  16: "中特02,06青,09,特か15甲,17青,20,24,中特29,32八,35青,40,特あ45松,47,51,通快54大,57青",
  17: "00武,03,05八,07,12,特か15甲,17豊,通快20青,22武,25,27武,通快29,32大,34青,37,41,特あ45松,47青,49,52武,通快55大,58青",
  18: "00,03豊,通快06河,08武,13青,特か15竜,17豊,通快20,23,26,28立,通快31青,34,36武,41青,特あ45松,47,50青,通快52大,55,58青",
  19: "01,通快04河,08青,12,特か15竜,17立,20青,通快22青,27豊,30,通快32大,36青,39,43青,特あ45松,48,通快51大,54立,57",
  20: "00青,通快03,09,15,19青,通快22青,25豊,30,通快32,35立,39,特あ45松,47青,通快49青,54立,58",
  21: "通快02,06青,11,14,18豊,通快21青,25,31,通快35,38豊,43,特か45甲,49豊,通快52,55豊",
  22: "00,中特06,10,14青,青特18青,21,26青,31,中特36,38豊,43立,特か45甲,47,中特52,55豊",
  23: "01豊,08,中特14大,18豊,24豊,27青,中特32,36,40豊,45,50豊,56豊"
};
var UP_MITAKA = {
  5:  "02,12,22,32,38,44,49,52,58",
  6:  "09,16,青特24,26,中特31,32,36,中特43,45,49,52,57",
  7:  "00,02,05,08,13,17,19,24,27,29,32,37,39,41,43,46,48,50,52,54,57,59",
  8:  "01,03,05,07,10,12,14,16,18,21,25,28,31,34,36,38,43,46,48,51,56,59",
  10: "中特06,08,13,青特20,21,23,28,中特36,37,43,49,中特55,57",
  11: "中特05,06,12,18,青特25,26,30,34,43,中特49,50,中特58,59",
  12: "03,中特12,14,18,中特24,26,33,青特40,41,中特47,49,55",
  13: "中特03,05,中特13,15,18,中特26,27,33,青特41,43,45,中特51,53,58",
  16: "中特03,05,11,中特17,18,21,24,27,30,中特34,36,39,44,47,49,51,54,56,59",
  17: "中特03,05,10,13,16,19,21,24,28,30,中特35,37,42,44,46,50,53,55,58",
  18: "中特03,04,08,14,17,中特21,22,25,28,32,中特39,41,44,47,52,54,青特59",
  19: "00,04,07,10,13,16,18,22,26,33,38,中特44,46,49,54,57,59",
  20: "04,08,中特15,17,21,26,31,34,中特40,42,45,48,54,57",
  21: "03,08,中特14,16,19,22,30,35,37,中特43,45,48,55",
  22: "00,03,06,12,16,中特21,22,25,35,中特43,45,48,中特55,56",
  23: "00,06,11,17,27,38,55"
};
/* 特急下り 新宿始発 [新宿発, 種別, 行き先, 号数, 始発表示] */
var LIMITED_DOWN_SHINJUKU = [
  [700,"azusa","松本",1,"新宿7:00発"], [730,"azusa","松本",3,"千葉6:38発・新宿7:30発"],
  [800,"azusa","白馬",5,"新宿8:00発"], [830,"kaiji","甲府",7,"新宿8:30発"],
  [900,"azusa","松本",9,"新宿9:00発"], [930,"kaiji","甲府",11,"新宿9:30発"],
  [1000,"azusa","松本",13,"新宿10:00発"], [1030,"kaiji","甲府",15,"新宿10:30発"],
  [1100,"azusa","松本",17,"新宿11:00発"], [1130,"kaiji","甲府",19,"新宿11:30発"],
  [1200,"azusa","松本",21,"新宿12:00発"], [1230,"kaiji","甲府",23,"新宿12:30発"],
  [1300,"azusa","松本",25,"新宿13:00発"], [1330,"kaiji","甲府",27,"新宿13:30発"],
  [1400,"azusa","松本",29,"新宿14:00発"], [1430,"kaiji","甲府",31,"新宿14:30発"],
  [1500,"azusa","松本",33,"新宿15:00発"], [1600,"azusa","松本",37,"新宿16:00発"]
];
/* 特急上り [新宿着, 種別, 行き先, 号数]（東京行き以外は新宿終着として区間を出る） */
var LIMITED_UP = [
  [843,"kaiji","東京",2], [914,"azusa","東京",4], [930,"kaiji","東京",6],
  [945,"azusa","東京",8], [1028,"kaiji","東京",10], [1058,"azusa","東京",12],
  [1127,"kaiji","東京",14], [1155,"azusa","東京",16], [1246,"azusa","新宿",18],
  [1309,"kaiji","新宿",20], [1348,"azusa","新宿",22], [1413,"kaiji","新宿",24],
  [1443,"azusa","新宿",26], [1509,"kaiji","新宿",28], [1543,"azusa","新宿",30],
  [1608,"kaiji","新宿",32], [1625,"azusa","新宿",34], [1659,"kaiji","新宿",36],
  [1726,"azusa","新宿",38], [1758,"kaiji","新宿",40], [1807,"azusa","新宿",42],
  [1848,"azusa","新宿",44], [1908,"azusa","新宿",46], [1948,"kaiji","新宿",48],
  [2009,"azusa","千葉",50], [2042,"kaiji","新宿",52], [2117,"azusa","新宿",54],
  [2143,"kaiji","新宿",56], [2208,"kaiji","新宿",58], [2246,"azusa","新宿",60]
];
/* 東京発特急の号数（東京発時刻 → 号数） */
var LIMITED_DOWN_TOKYO_NO = { 1615:39, 1645:41, 1715:43, 1745:45, 1815:47, 1845:49,
  1915:51, 1945:53, 2045:55, 2145:57, 2245:59 };
var COMMUTER_UP_SHINJUKU = [743, 755, 902, 926]; // 通勤特快 新宿発
var DEST_SUFFIX = { "青":"青梅", "武":"武蔵小金井", "豊":"豊田", "八":"八王子",
  "立":"立川", "大":"大月", "河":"河口湖", "竜":"竜王", "松":"松本", "甲":"甲府" };
var TYPE_PREFIX = { "中特":"chuo", "青特":"ome", "通快":"tsukin", "特あ":"azusa", "特か":"kaiji" };
function hmToMin(hm) { return Math.floor(hm / 100) * 60 + (hm % 100); }
function hmLabel(hm) { return Math.floor(hm / 100) + ":" + pad(hm % 100); }
function parseTable(table, dir, dia, entries) {
  Object.keys(table).forEach(function (h) {
    table[h].split(",").forEach(function (tok) {
      var m = tok.match(/^(中特|青特|通快|特あ|特か)?(\d{2})(.)?$/);
      if (!m) return;
      var depMin = Number(h) * 60 + Number(m[2]);
      if (depMin < dia.start - 40 || depMin >= dia.end) return;
      var type = m[1] ? TYPE_PREFIX[m[1]] : "rapid";
      var hm = Number(h) * 100 + Number(m[2]);
      if (dir > 0) {
        var dest = m[3] ? DEST_SUFFIX[m[3]] : TYPES[type].destDown;
        var limited = TYPES[type].limited;
        entries.push({
          at: depMin - 0.7 - dia.start, legStart: depMin - dia.start, dir: 1, type: type,
          number: limited ? (LIMITED_DOWN_TOKYO_NO[hm] || hm) : hm,
          fullName: limited ? TYPES[type].name + (LIMITED_DOWN_TOKYO_NO[hm] || "") + "号" : null,
          dest: dest, origin: "東京" + hmLabel(hm) + "発",
          spawnStation: 0, spawnDep: depMin - dia.start, exitIdx: LAST
        });
      } else {
        entries.push({
          at: depMin - 1.7 - dia.start, legStart: depMin - dia.start, dir: -1, type: type,
          number: hm, fullName: null, dest: "東京",
          origin: "三鷹" + hmLabel(hm) + "発",
          spawnStation: LAST, spawnDep: depMin - dia.start, exitIdx: 0
        });
      }
    });
  });
}
function buildSchedule(diaKey) {
  var dia = DIAS[diaKey], entries = [];
  parseTable(DOWN_TOKYO, 1, dia, entries);
  parseTable(UP_MITAKA, -1, dia, entries);
  LIMITED_DOWN_SHINJUKU.forEach(function (d) {
    var depMin = hmToMin(d[0]);
    if (depMin < dia.start - 40 || depMin >= dia.end) return;
    var legStart = depMin - OFFSETS[d[1]].down[4].dep - dia.start;
    entries.push({
      at: depMin - 1 - dia.start, legStart: legStart, dir: 1, type: d[1], number: d[3],
      fullName: TYPES[d[1]].name + d[3] + "号", dest: d[2], origin: d[4],
      spawnStation: 4, spawnDep: depMin - dia.start, exitIdx: LAST
    });
  });
  LIMITED_UP.forEach(function (d) {
    var arrMin = hmToMin(d[0]), entryMin = arrMin - 12; // 三鷹通過は推定
    if (entryMin < dia.start - 40 || entryMin >= dia.end) return;
    entries.push({
      at: entryMin - 1.8 - dia.start, legStart: entryMin - dia.start, dir: -1, type: d[1],
      number: d[3], fullName: TYPES[d[1]].name + d[3] + "号", dest: d[2],
      origin: "新宿" + hmLabel(d[0]) + "着", spawnRun: true,
      exitIdx: d[2] === "東京" ? 0 : 4
    });
  });
  COMMUTER_UP_SHINJUKU.forEach(function (hm) {
    var entryMin = hmToMin(hm) - 13; // 三鷹通過は推定
    if (entryMin < dia.start - 40 || entryMin >= dia.end) return;
    entries.push({
      at: entryMin - 1.8 - dia.start, legStart: entryMin - dia.start, dir: -1, type: "commuter",
      number: hm, fullName: null, dest: "東京",
      origin: "新宿" + hmLabel(hm) + "発", spawnRun: true, exitIdx: 0
    });
  });
  entries.sort(function (a, b) { return a.at - b.at; });
  return entries;
}

/* ---------- トラブル定義 ---------- */
var INCIDENT_TYPES = {
  signal:   { name: "信号故障",           color: "#ff6a3d", durMin: 12, durMax: 16, singleLine: true },
  button:   { name: "非常停止ボタン押下", color: "#ff4040", durMin: 4,  durMax: 6,  singleLine: false },
  person:   { name: "線路内人立ち入り",   color: "#c084fc", durMin: 8,  durMax: 12, singleLine: false },
  failure:  { name: "車両故障",           color: "#ffb020", durMin: 10, durMax: 15, singleLine: true },
  door:     { name: "ホームドア点検",     color: "#22d3ee", durMin: 5,  durMax: 8,  singleLine: false },
  smoke:    { name: "線路内発煙",         color: "#c9c9c9", durMin: 8,  durMax: 12, singleLine: false }
};
/* 通常モードの発生順（全種類を体験できる）。以降はランダム。 */
var INCIDENT_SEQ = [
  { type: "button",   station: 4, dur: 5 },              // 新宿駅
  { type: "person",   seg: 8, dur: 10 },                 // 荻窪〜西荻窪
  { type: "failure",  dur: 12 },
  { type: "door",     station: 8, dur: 7 },              // 荻窪駅
  { type: "signal",   seg: 4, dir: 1, dur: 14 },         // 新宿〜中野 下り線
  { type: "smoke",    seg: 6, dur: 10 }                  // 高円寺〜阿佐ケ谷
];

/* ---------- 状態 ---------- */
var S = null;
var autoPref = true; // オート運転整理（初期ON。ボタンで切替、手動指示で上書き可）
function newState(dia, randomMode) {
  return {
    t: 0, paused: true, speed: 10, started: false, randomMode: !!randomMode,
    dia: DIAS[dia] ? dia : "morning",
    trains: [], nextId: 1,
    spawnQueue: [], scheduleAnnounced: false,
    incidents: [], incidentSeq: 0, nextIncidentId: 1,
    auto: autoPref, nextAutoAt: 0,
    nextIncidentAt: randomMode ? 5 + Math.random() * 3 : 8,
    selectedId: null, menuStation: null, menuClientX: undefined, confirmCancelId: null,
    log: []
  };
}

/* 番線の割当（初期割当は推定）と選択可能番線。JR東日本の駅構内図に合わせる。
   東京1・2番線（終着駅）。
   新宿の普通列車は上り7・8番線／下り11・12番線のみで、特急ホーム
   （下り9・10番線など）には入線できない。特急は上り7番線／下り9・10番線。
   中野は下り6番線・上り8番線が本線で、7番線は上下両方向に使える中線
   （待避・折返しは7番線を使う）。
   三鷹は下り3・4番線／上り5・6番線。快速は副本線（下り3・上り5番線）、
   中央特快・青梅特快・通勤快速／特快・特急は本線（下り4・上り6番線）が目安で、
   緩急接続の待ち合わせができる。 */
var PF_STATIONS = [0, 4, 5, LAST]; // 番線を列車ごとに割り当てる駅
function isPlatformStation(idx) { return PF_STATIONS.indexOf(idx) >= 0; }
function allowedPlatforms(tr, idx) {
  if (idx === 0) return [1, 2];
  if (idx === 4) {
    if (TYPES[tr.type].limited) return tr.dir > 0 ? [9, 10] : [7];
    return tr.dir > 0 ? [11, 12] : [7, 8];
  }
  if (idx === 5) return tr.dir > 0 ? [6, 7] : [8, 7]; // 7番線は上下共用
  if (idx === LAST) return tr.dir > 0 ? [4, 3] : [6, 5];
  return [];
}
function preferredPlatform(typeKey, dir, number, idx) {
  if (idx === 0) {
    if (TYPES[typeKey].limited) return dir > 0 ? 2 : 1;
    return number % 2 === 0 ? 2 : 1;
  }
  if (idx === 5) return dir > 0 ? 6 : 8;
  if (idx === LAST) {
    if (typeKey === "rapid") return dir > 0 ? 3 : 5;
    return dir > 0 ? 4 : 6;
  }
  if (TYPES[typeKey].limited) return dir > 0 ? (typeKey === "azusa" ? 9 : 10) : 7;
  if (dir > 0) {
    return (typeKey === "chuo" || typeKey === "ome" || typeKey === "tsukin")
      ? 11 : (number % 2 === 0 ? 11 : 12);
  }
  return (typeKey === "chuo" || typeKey === "ome") ? 7 : 8;
}
function platformOccupant(idx, pf, exceptId) {
  for (var i = 0; i < S.trains.length; i++) {
    var o = S.trains[i];
    if (o.id === exceptId || o.state !== "dwell" || o.stationIdx !== idx) continue;
    if (platformAt(o, idx) === pf) return o;
  }
  return null;
}
function assignPlatforms(tr, keepIdx) {
  PF_STATIONS.forEach(function (idx) {
    var allowed = allowedPlatforms(tr, idx);
    // 折返し中の駅（中野7番線など）で今いる番線が反対方向でも使えるなら、そのまま使う
    if (idx === keepIdx && allowed.indexOf(platformAt(tr, idx)) >= 0) return;
    var plan = peekPlan(tr, idx);
    var pf = plan && allowed.indexOf(plan.platform) >= 0
      ? plan.platform
      : preferredPlatform(tr.type, tr.dir, tr.number, idx);
    if (platformOccupant(idx, pf, tr.id)) {
      var free = allowed.filter(function (a) { return !platformOccupant(idx, a, tr.id); });
      if (free.length && !(plan && plan.platform === pf)) pf = free[0];
    }
    setPlatformField(tr, idx, pf);
  });
}
function setPlatformField(tr, idx, pf) {
  if (idx === 0) tr.tokyoPlatform = pf;
  else if (idx === 4) tr.shinjukuPlatform = pf;
  else if (idx === 5) tr.nakanoPlatform = pf;
  else if (idx === LAST) tr.mitakaPlatform = pf;
}
function platformAt(tr, idx) {
  if (idx === 0) return tr.tokyoPlatform;
  if (idx === 4) return tr.shinjukuPlatform;
  if (idx === 5) return tr.nakanoPlatform;
  if (idx === LAST) return tr.mitakaPlatform;
  return null;
}
/* 各駅で中央線快速系統が使う番線（実駅ののりば）。
   東京・新宿・中野・三鷹は列車ごとの割当（上のPF_STATIONS）。 */
var STATION_PLATFORM = [
  null,                    // 東京（1・2番線）
  { down: 6, up: 5 },      // 神田
  { down: 1, up: 4 },      // 御茶ノ水
  { down: 2, up: 1 },      // 四ツ谷
  null,                    // 新宿（普通 上り7・8／下り11・12、特急 上り7／下り9・10）
  null,                    // 中野（下り6・上り8、7番線は上下共用）
  { down: 3, up: 4 },      // 高円寺
  { down: 3, up: 4 },      // 阿佐ケ谷
  { down: 3, up: 4 },      // 荻窪
  { down: 3, up: 4 },      // 西荻窪
  { down: 3, up: 4 },      // 吉祥寺
  null                     // 三鷹（下り3・4／上り5・6）
];
/* 選択列車がその駅を通る予定の番線。番線を変更すれば追従する。
   中野で待避・折返しが予約されていれば、上下とも7番線を通る。 */
function plannedPlatform(tr, idx, dir) {
  if (idx === 5) {
    var p = peekPlan(tr, 5);
    if ((tr.inSiding && tr.stationIdx === 5) || (p && (p.siding || p.turnback))) return 7;
  }
  if (isPlatformStation(idx)) return platformAt(tr, idx);
  var pf = STATION_PLATFORM[idx];
  return pf ? (dir > 0 ? pf.down : pf.up) : null;
}
/* 進路（番線）を設定する。駅構内・接近中なら横移動として見せる */
function setPlatform(tr, idx, pf) {
  if (allowedPlatforms(tr, idx).indexOf(pf) < 0) return false;
  var fromY = trainDisplayY(tr);
  setPlatformField(tr, idx, pf);
  tr.laneAnim = null;
  var toY = trainDisplayY(tr);
  if (Math.abs(toY - fromY) > 2)
    tr.laneAnim = { fromY: fromY, start: performance.now(), dur: 650 };
  return true;
}
/* 待避で使う番線へ進路を引く（新宿は端の番線、中野は上下共用の7番線） */
function applySidingPlatform(tr, idx) {
  if (idx === 5) setPlatform(tr, 5, 7);
  else if (idx === 4 && !isLimited(tr)) setPlatform(tr, 4, tr.dir > 0 ? 12 : 8);
}
/* 中野の待避・折返し予約を取り消したら、本線の番線に戻す */
function clearNakanoMiddle(tr) {
  var p = peekPlan(tr, 5);
  if (p && (p.siding || p.turnback)) return;
  if (tr.inSiding && tr.stationIdx === 5) return;
  if (platformAt(tr, 5) === 7)
    setPlatform(tr, 5, preferredPlatform(tr.type, tr.dir, tr.number, 5));
  if (p && p.platform === 7) p.platform = null;
}
/* 選択した番線が使用中なら、その列車を返す（入線できず手前で待つ） */
function platformConflict(tr, idx) {
  if (!isPlatformStation(idx)) return null;
  return platformOccupant(idx, platformAt(tr, idx), tr.id);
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
    dest: opts.dest || destFor(typeKey, dir), origin: opts.origin || "",
    fullName: opts.fullName || null,
    exitIdx: opts.exitIdx !== undefined ? opts.exitIdx : (dir > 0 ? LAST : 0),
    routeStartIdx: dir > 0 ? (opts.spawnStation !== undefined && opts.spawnStation !== null ? opts.spawnStation : 0) : LAST,
    tokyoPlatform: 1, shinjukuPlatform: 11, nakanoPlatform: 6, mitakaPlatform: 4,
    done: false, exitRun: false, laneAnim: null,
    emergency: null, autoHold: false
  };
  var offs = offsets(tr), elapsed = S.t - legStart, i, idx;
  var order = [];
  for (i = 0; i <= LAST; i++) order.push(dir > 0 ? i : LAST - i);
  if (opts.spawnStation === LAST && dir < 0 &&
      S.t <= (opts.spawnDep !== undefined ? opts.spawnDep : legStart) + 0.01) {
    // 上り列車は三鷹以西から入ってきて、三鷹に停車してから発車する
    var arrT = (opts.spawnDep !== undefined ? opts.spawnDep : legStart) - DWELL;
    if (S.t < arrT - 0.01) {
      tr.state = "run";
      tr.nextIdx = LAST;
      tr.stationIdx = -1;
      tr.pos = LINE_END + Math.min(2.35, (arrT - S.t) * 1.15);
      tr.speed = 1.1;
      tr.onboard = 900;
      tr.status = destName(tr) + "方面へ運転中";
    } else {
      tr.stationIdx = LAST;
      tr.pos = STATIONS[LAST].pos;
      tr.dwellUntil = opts.spawnDep !== undefined ? opts.spawnDep : legStart;
      tr.onboard = 900;
      tr.status = "三鷹停車中";
    }
  } else if (opts.spawnStation !== undefined && opts.spawnStation !== null &&
      S.t <= (opts.spawnDep !== undefined ? opts.spawnDep : legStart) + 0.01) {
    // 始発駅（東京・新宿）で発車時刻まで停車中
    tr.stationIdx = opts.spawnStation;
    tr.pos = STATIONS[opts.spawnStation].pos;
    tr.dwellUntil = opts.spawnDep !== undefined ? opts.spawnDep : legStart;
    tr.status = STATIONS[opts.spawnStation].name + "停車中";
  } else if (opts.spawnRun && elapsed <= 0.01) {
    // 三鷹以西から入ってきて三鷹を通過する列車（通勤特快・特急上り）
    tr.state = "run";
    tr.nextIdx = LAST;
    tr.stationIdx = -1;
    tr.pos = LINE_END + Math.min(2.35, Math.max(0, -elapsed) * 1.3);
    tr.speed = 1.3;
    tr.onboard = 1100;
    tr.status = destName(tr) + "方面へ運転中";
  } else if (dir > 0 && elapsed > offs[LAST].dep) {
    // 既に三鷹を出て三鷹以西を走っている下り列車
    tr.state = "run";
    tr.exitRun = true;
    tr.nextIdx = LAST + 1;
    tr.stationIdx = -1;
    tr.pos = LINE_END + (elapsed - offs[LAST].dep) * 1.2;
    tr.speed = 1.2;
    tr.onboard = 700;
    tr.status = destName(tr) + "方面へ運転中";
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
    if (tr.state === "dwell" && tr.dwellUntil === 0) {
      if (dir > 0) {
        tr.state = "run"; tr.exitRun = true; tr.nextIdx = LAST + 1; tr.stationIdx = -1;
        tr.pos = LINE_END + 0.3; tr.speed = 1.2;
        tr.status = destName(tr) + "方面へ運転中";
      } else {
        tr.stationIdx = order[order.length - 1];
        tr.pos = STATIONS[tr.stationIdx].pos;
        tr.dwellUntil = S.t + 0.4;
        tr.status = STATIONS[tr.stationIdx].name + "停車中";
      }
    }
  }
  assignPlatforms(tr);
  S.trains.push(tr);
  return tr;
}

function initDiaTrains() {
  // 開始時刻に既に区間内を走っている列車を配置し、以降は時刻表どおり順次登場させる
  buildSchedule(S.dia).forEach(function (e) {
    var offs = OFFSETS[e.type][e.dir > 0 ? "down" : "up"];
    var exitAt = e.dir > 0
      ? e.legStart + offs[LAST].dep + 2.0
      : e.legStart + offs[e.exitIdx].arr + 0.9;
    if (exitAt <= 0) return; // 開始前に区間を抜けている
    if (e.at <= 0) {
      makeTrain(e.dir, e.legStart, e.number, e.type, e);
    } else {
      S.spawnQueue.push(e);
    }
  });
  S.trains.forEach(updateDelay);
}
function reset(dia, randomMode) {
  var keepSpeed = S ? S.speed : 10;
  S = newState(dia, randomMode);
  S.speed = keepSpeed;
  START_MIN = DIAS[S.dia].start;
  initDiaTrains();
  Array.prototype.forEach.call(document.querySelectorAll("[data-speed]"), function (b) {
    b.classList.toggle("active", Number(b.getAttribute("data-speed")) === S.speed);
  });
  document.getElementById("dia-label").textContent = DIAS[S.dia].label;
  document.getElementById("dia-range").textContent = DIAS[S.dia].range;
  addLog(DIAS[S.dia].label + "（" + DIAS[S.dia].range + "）で運転しています。" +
    "列車をタップ → 駅をタップで指示できます。");
  closeMenu();
  bannerKey = "";
  renderAll(true);
  scrollToStation(4, false);
}

/* ---------- ユーティリティ ---------- */
function pad(n) { return (n < 10 ? "0" : "") + n; }
function fmtClock(t) {
  var total = Math.floor(START_MIN * 60 + t * 60);
  var h = Math.floor(total / 3600);
  if (!(S && S.dia === "night")) h = h % 24; // 夜ダイヤは24時台で表示
  return pad(h) + ":" + pad(Math.floor(total % 3600 / 60)) + ":" + pad(total % 60);
}
function fmtHM(t) {
  var total = Math.floor(START_MIN + t);
  var h = Math.floor(total / 60);
  if (!(S && S.dia === "night")) h = h % 24;
  return pad(h) + ":" + pad(total % 60);
}
function dirName(dir) { return dir > 0 ? "下り" : "上り"; }
function destFor(typeKey, dir) { return dir > 0 ? TYPES[typeKey].destDown : "東京"; }
function destName(tr) { return tr.dest || destFor(tr.type, tr.dir); }
function flipDest(tr) {
  return tr.dir > 0 ? "東京" : (tr.type === "ome" ? "青梅" : "高尾");
}
function typeOf(tr) { return TYPES[tr.type]; }
function trainLabel(tr) { return typeOf(tr).short + tr.number + (tr.dir > 0 ? " →" : " ←"); }
function trainShort(tr) { return typeOf(tr).short + tr.number; }
function trainFull(tr) {
  if (tr.fullName) return tr.fullName;
  return tr.origin ? typeOf(tr).name + " " + tr.origin : typeOf(tr).name + " " + tr.number + "号";
}
/* 遅延表示（秒単位）。定時なら「定時」 */
function delaySeconds(tr) { return Math.max(0, Math.round(tr.delay * 60)); }
function fmtDelay(tr) {
  var sec = delaySeconds(tr);
  if (sec <= 0) return "定時";
  if (sec < 60) return sec + "秒遅れ";
  return Math.floor(sec / 60) + "分" + pad(sec % 60) + "秒遅れ";
}
function fmtDelayShort(tr) {
  var sec = delaySeconds(tr);
  if (sec <= 0) return "定時";
  if (sec < 60) return "+" + sec + "秒";
  return "+" + Math.floor(sec / 60) + "分" + pad(sec % 60) + "秒";
}
function addLog(msg) {
  S.log.unshift({ t: S.t, msg: msg });
  if (S.log.length > 6) S.log.pop();
}
function getPlan(tr, idx) {
  if (!tr.plan[idx]) tr.plan[idx] = { hold: false, skip: false, extra: 0, turnback: false, siding: false, platform: null };
  return tr.plan[idx];
}
function peekPlan(tr, idx) { return tr.plan[idx] || null; }
function hasPlan(p) { return p && (p.hold || p.skip || p.extra > 0 || p.turnback || p.siding || p.platform); }
function lineOf(tr) { return tr.wrongLine ? -tr.dir : tr.dir; }

function updateDelay(tr) {
  var offs = offsets(tr), sched;
  if (tr.exitRun || tr.nextIdx > LAST || tr.pos > LINE_END + 0.001 ||
      (tr.state === "run" && tr.nextIdx === LAST && tr.dir < 0 && tr.pos > LINE_END - 0.5)) {
    var ref = tr.dir > 0
      ? tr.legStart + offs[LAST].dep
      : tr.legStart + offs[LAST].arr - (typeOf(tr).stops[LAST] ? DWELL : 0);
    sched = ref + (tr.dir > 0 ? 1 : -1) * (tr.pos - LINE_END) / 1.2;
    tr.delay = Math.max(0, S.t - sched);
    return tr.delay;
  }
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
  if (tr.state === "dwell") return STATIONS[tr.stationIdx].name + "駅";
  if (tr.nextIdx > LAST) return "三鷹以西を運転中";
  if (tr.nextIdx === LAST && tr.dir < 0 && tr.pos > LINE_END) return "三鷹以西 → 三鷹間";
  return STATIONS[tr.nextIdx - tr.dir].name + " → " + STATIONS[tr.nextIdx].name + "間";
}

/* ---------- トラブル ---------- */
function segLabel(seg, dir) {
  var a = STATIONS[seg], b = STATIONS[seg + 1];
  if (dir === undefined) return a.name + "〜" + b.name + "間";
  var ab = dir > 0 ? [a, b] : [b, a];
  return ab[0].name + "〜" + ab[1].name + " " + dirName(dir) + "線";
}
function incidentPlace(inc) {
  if (inc.type === "button" || inc.type === "door") return STATIONS[inc.station].name + "駅";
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
  var recoverAt = fmtHM(inc.start + inc.dur);
  switch (inc.type) {
    case "signal":
      return segLabel(inc.seg, inc.dir) + "で信号故障が発生。復旧見込みは" + recoverAt +
        "頃です。単線運転で対向線を使うこともできます。";
    case "button":
      return STATIONS[inc.station].name + "駅で列車非常停止ボタンが押されました。付近の列車は直ちに緊急停車し、" +
        "安全確認が終わるまで停車を続けます（約" + remain + "分）。";
    case "person":
      return segLabel(inc.seg) + "で線路内人立ち入りが発生。上下線とも運転見合わせです（約" + remain + "分）。";
    case "failure": {
      var tr = null;
      S.trains.forEach(function (o) { if (o.id === inc.trainId) tr = o; });
      return (tr ? trainFull(tr) : "列車") + "が" + segLabel(inc.seg, inc.dir) +
        "で車両故障のため停止しました。復旧見込みは" + recoverAt + "頃です。単線運転で後続を対向線へ回すこともできます。";
    }
    case "door":
      return STATIONS[inc.station].name + "駅でホームドアの点検を行っています。付近の列車は緊急停車し、" +
        "点検が終わるまで停車を続けます（約" + remain + "分）。";
    case "smoke":
      return segLabel(inc.seg) + "で線路内発煙が確認されました。付近の列車は直ちに緊急停車し、" +
        "上下線とも運転見合わせです（約" + remain + "分）。";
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
    case "door": return STATIONS[inc.station].name + "駅のホームドア点検が終わりました。安全確認完了、運転再開です。";
    case "smoke": return segLabel(inc.seg) + "の線路内発煙は安全が確認できました。運転再開です。";
  }
  return "";
}
function pickFailureTrain() {
  var cands = S.trains.filter(function (tr) {
    if (tr.state !== "run" || tr.failed || tr.emergency || tr.wrongLine || tr.exitRun || tr.pos > LINE_END) return false;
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
    else if (type === "door") spec.station = Math.floor(Math.random() * (LAST + 1));
    else if (type !== "failure") spec.seg = Math.floor(Math.random() * LAST);
    if (type === "signal") spec.dir = Math.random() < 0.5 ? 1 : -1;
  }
  var inc = {
    id: S.nextIncidentId++,
    type: spec.type, seg: spec.seg, dir: spec.dir, station: spec.station,
    trainId: null, start: S.t, dur: spec.dur, singleLine: false, autoDone: {}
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
  markEmergencyTrains(inc, true);
  if (S.auto) autoDispatch(inc);
  bannerKey = "";
}
function endIncident(inc) {
  var released = [];
  S.trains.forEach(function (tr) {
    if (tr.emergency === inc.id) {
      tr.emergency = null;
      released.push(trainShort(tr));
      if (tr.state === "dwell" && S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.25;
      tr.status = tr.state === "dwell" ? STATIONS[tr.stationIdx].name + "停車中" : destName(tr) + "方面へ運転中";
    }
  });
  releaseAutoHolds(false);
  if (inc.type === "failure") {
    S.trains.forEach(function (tr) {
      if (tr.id === inc.trainId) {
        tr.failed = false;
        if (tr.state === "dwell") tr.dwellUntil = Math.max(tr.dwellUntil, S.t + 0.3);
        tr.status = tr.state === "dwell" ? STATIONS[tr.stationIdx].name + "停車中" : destName(tr) + "方面へ運転中";
      }
    });
  }
  if (released.length)
    addLog("安全確認が終わりました。緊急停車していた" + released.join("、") + "は運転を再開します。");
  addLog(incidentEndMsg(inc));
  S.incidents = S.incidents.filter(function (o) { return o !== inc; });
  S.nextIncidentAt = S.t + (S.randomMode ? 5 + Math.random() * 7 : 7);
  bannerKey = "";
}

/* ---------- 緊急停車（トラブル付近の列車） ---------- */
function isStationIncident(inc) { return inc.type === "button" || inc.type === "door"; }
function isBothLinesIncident(inc) {
  return isStationIncident(inc) || inc.type === "person" || inc.type === "smoke";
}
/* この列車がトラブルの「付近」にいて緊急停車すべきか。
   initial=true は発生直後（離れていく列車も含め付近の全列車）、
   false は後から付近へ入ってきた列車（向かってくる列車のみ）。 */
function isEmergencyCandidate(tr, inc, initial) {
  if (tr.failed || tr.emergency || tr.done || tr.exitRun) return false;
  if (tr.pendingFlipAt !== null) return false;
  if ((inc.type === "signal" || inc.type === "failure") &&
      (tr.dir !== inc.dir || tr.wrongLine)) return false;
  if (tr.state === "dwell") {
    if (isStationIncident(inc)) return tr.stationIdx === inc.station;
    // 区間トラブル: 区間へ入る手前の駅で発車待ちの列車
    return tr.dir > 0 ? tr.stationIdx === inc.seg : tr.stationIdx === inc.seg + 1;
  }
  // 走行中
  if (isStationIncident(inc)) {
    var stPos = STATIONS[inc.station].pos;
    if (initial) return Math.abs(tr.pos - stPos) <= 1.45;
    // 後から来た列車は、駅構内へ入ろうとしたときだけ緊急停車
    // （手前で信号待ちしている後続列車まで連鎖させない）
    return Math.abs(tr.pos - stPos) <= 0.4 && (stPos - tr.pos) * tr.dir > -0.05;
  }
  var lo = STATIONS[inc.seg].pos, hi = STATIONS[inc.seg + 1].pos;
  var inCore = tr.pos > lo + 0.02 && tr.pos < hi - 0.02;
  if (inCore) return true;
  // 区間へ接近中（単線運転が始まっていれば対向線で進めるので止めない）
  if ((inc.type === "signal" || inc.type === "failure") && inc.singleLine) return false;
  var approach = initial ? 1.5 : 0.3;
  if (tr.dir > 0) return tr.pos >= lo - approach && tr.pos <= lo + 0.02;
  return tr.pos <= hi + approach && tr.pos >= hi - 0.02;
}
function markEmergencyTrains(inc, initial) {
  var marked = [];
  S.trains.forEach(function (tr) {
    if (!isEmergencyCandidate(tr, inc, initial)) return;
    tr.emergency = inc.id;
    tr.status = "緊急停車中（安全確認中）";
    marked.push(trainShort(tr));
  });
  if (marked.length) {
    addLog(initial
      ? "付近の" + marked.join("、") + "は直ちに緊急停車しました。安全確認が終わるまで停車を続けます。"
      : marked.join("、") + "は付近のため緊急停車しました。安全確認が終わるまで停車を続けます。");
  }
  return marked;
}

/* ---------- オート運転整理 ---------- */
function releaseAutoHolds(logIt) {
  var n = 0;
  S.trains.forEach(function (tr) {
    if (tr.autoHold) {
      tr.autoHold = false;
      if (tr.hold) { tr.hold = false; n++; }
      if (tr.state === "dwell" && S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
    }
    Object.keys(tr.plan).forEach(function (k) {
      var p = tr.plan[k];
      if (p.autoHold) {
        if (p.hold) n++;
        p.hold = false; p.autoHold = false;
        if (tr.state === "dwell" && tr.stationIdx === Number(k) && tr.hold) {
          tr.hold = false;
          if (S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
        }
      }
    });
  });
  if (logIt && n > 0) addLog("【オート】自動抑止" + n + "件を解除しました。");
  return n;
}
/* トラブルの手前で止めるべき駅（抑止駅）。向かっていない列車は null */
function autoHoldStation(tr, inc, maxDist) {
  if (tr.emergency || tr.failed || tr.pendingFlipAt !== null) return null;
  if ((inc.type === "signal" || inc.type === "failure") && tr.dir !== inc.dir) return null;
  var progress = tr.state === "dwell" ? tr.stationIdx : tr.nextIdx - tr.dir;
  var holdSt;
  if (isStationIncident(inc)) holdSt = inc.station - tr.dir;
  else holdSt = tr.dir > 0 ? inc.seg : inc.seg + 1;
  if (holdSt < 0 || holdSt > LAST) return null;
  if ((holdSt - progress) * tr.dir < 0) return null; // 既に通り過ぎている
  if (Math.abs(holdSt - progress) > (maxDist || 2)) return null; // まだ遠い列車は様子見
  return holdSt;
}
function autoDispatch(inc) {
  if (!S.auto) return;
  var remain = inc.start + inc.dur - S.t;
  if (remain <= 0) return;
  var actions = [];
  function done(tr, kind) {
    var key = tr.id + ":" + kind;
    if (inc.autoDone[key]) return true;
    inc.autoDone[key] = true;
    return false;
  }
  // 信号故障・車両故障は単線運転で対向線へ回す
  if ((inc.type === "signal" || inc.type === "failure") && !inc.singleLine && remain >= 5) {
    inc.singleLine = true;
    actions.push("単線運転を開始");
    bannerKey = "";
  }
  var singleLineRunning = (inc.type === "signal" || inc.type === "failure") && inc.singleLine;

  // 番線指定: 東京・新宿・中野・三鷹へ接近中で使用中の番線を狙っている列車を空き番線へ
  // （中野なら上下共用の7番線、三鷹ならもう一方の番線へ回す）
  S.trains.forEach(function (tr) {
    if (tr.state !== "run" || !isPlatformStation(tr.nextIdx) || tr.emergency) return;
    var idx = tr.nextIdx;
    if (!platformOccupant(idx, platformAt(tr, idx), tr.id)) return;
    var free = allowedPlatforms(tr, idx).filter(function (pf) {
      return !platformOccupant(idx, pf, tr.id);
    });
    if (!free.length || done(tr, "platform")) return;
    getPlan(tr, idx).platform = free[0];
    setPlatform(tr, idx, free[0]);
    actions.push(trainShort(tr) + "は" + STATIONS[idx].name + free[0] + "番線へ変更");
  });

  var cands = S.trains.filter(function (tr) { return autoHoldStation(tr, inc) !== null; })
    .sort(function (a, b) {
      var da = Math.abs(autoHoldStation(a, inc) - (a.state === "dwell" ? a.stationIdx : a.nextIdx - a.dir));
      var db = Math.abs(autoHoldStation(b, inc) - (b.state === "dwell" ? b.stationIdx : b.nextIdx - b.dir));
      return da - db;
    });

  // 折返し: 上下線とも塞がる長めのトラブルでは、手前の折返し駅で1本折り返す
  var turnbackBudget = (isBothLinesIncident(inc) && remain >= 8) ? 1 : 0;
  if (turnbackBudget > 0) {
    var turnCands = S.trains.filter(function (tr) {
      if (tr.type !== "rapid") return false;
      if (inc.autoDone[tr.id + ":turnback"]) return false;
      var holdSt = autoHoldStation(tr, inc, 6);
      if (holdSt === null) return false;
      var progress = tr.state === "dwell" ? tr.stationIdx : tr.nextIdx - tr.dir;
      return [4, 5].some(function (tIdx) {
        return (tIdx - progress) * tr.dir >= 0 && (holdSt - tIdx) * tr.dir >= 0 &&
          Math.abs(tIdx - progress) <= 3;
      });
    }).sort(function (a, b) {
      // 折返し駅に近い列車を優先
      function distToTurn(tr) {
        var progress = tr.state === "dwell" ? tr.stationIdx : tr.nextIdx - tr.dir;
        var holdSt = autoHoldStation(tr, inc, 6);
        var ts = [4, 5].filter(function (x) {
          return (x - progress) * tr.dir >= 0 && (holdSt - x) * tr.dir >= 0;
        });
        return ts.length ? Math.min.apply(null, ts.map(function (x) {
          return Math.abs(STATIONS[x].pos - tr.pos);
        })) : 99;
      }
      return distToTurn(a) - distToTurn(b);
    });
    if (turnCands.length) {
      var ttr = turnCands[0];
      var tProgress = ttr.state === "dwell" ? ttr.stationIdx : ttr.nextIdx - ttr.dir;
      var tHoldSt = autoHoldStation(ttr, inc, 6);
      var tIdx2 = [4, 5].filter(function (x) {
        return (x - tProgress) * ttr.dir >= 0 && (tHoldSt - x) * ttr.dir >= 0;
      }).sort(function (a, b) { return Math.abs(a - tProgress) - Math.abs(b - tProgress); })[0];
      if (tIdx2 !== undefined && !done(ttr, "turnback")) {
        if (ttr.state === "dwell" && ttr.stationIdx === tIdx2) {
          startTurnback(ttr);
        } else {
          var tp = getPlan(ttr, tIdx2);
          tp.turnback = true; tp.skip = false; tp.siding = false;
          if (tIdx2 === 5) { tp.platform = 7; setPlatform(ttr, 5, 7); }
        }
        actions.push(trainShort(ttr) + "を" + STATIONS[tIdx2].name + "で折返し");
        turnbackBudget--;
      }
    }
  }

  // 抑止・待避: 手前の駅で止めて、区間内へ列車を詰まらせない
  if (!singleLineRunning) {
    var heldThisTime = {};
    cands.forEach(function (tr) {
      if (inc.autoDone[tr.id + ":turnback"]) return;
      var holdSt = autoHoldStation(tr, inc);
      if (holdSt === null) return;
      var progress = tr.state === "dwell" ? tr.stationIdx : tr.nextIdx - tr.dir;
      // 快速の手前に速い列車が迫っていれば新宿・中野で待避
      var sidingSt = [4, 5].filter(function (x) {
        return (x - progress) * tr.dir >= 0 && (holdSt - x) * tr.dir >= 0;
      })[0];
      var behind = trainBehind(tr);
      var behindFaster = behind && TYPES[behind.type].runFactor < TYPES[tr.type].runFactor &&
        Math.abs(behind.pos - tr.pos) < 4;
      if (tr.type === "rapid" && sidingSt !== undefined &&
          behindFaster && !done(tr, "siding")) {
        if (tr.state === "dwell" && tr.stationIdx === sidingSt) {
          tr.inSiding = true;
          applySidingPlatform(tr, sidingSt);
          tr.sidingWaitFor = behind.id;
          tr.dwellUntil = Math.max(tr.dwellUntil, S.t + 2);
          tr.status = STATIONS[sidingSt].name + "で待避中";
        } else {
          var sp = getPlan(tr, sidingSt);
          sp.siding = true; sp.skip = false;
          if (sidingSt === 5) { sp.platform = 7; setPlatform(tr, 5, 7); }
        }
        actions.push(trainShort(tr) + "を" + STATIONS[sidingSt].name + "で待避");
        return;
      }
      var holdKey = tr.dir + ":" + holdSt;
      if (heldThisTime[holdKey]) return;
      var alreadyHeld = S.trains.some(function (o) {
        if (o === tr || o.dir !== tr.dir) return false;
        var op = peekPlan(o, holdSt);
        return (o.autoHold && o.state === "dwell" && o.stationIdx === holdSt) ||
          (op && op.autoHold && op.hold);
      });
      if (alreadyHeld) return;
      if (done(tr, "hold")) return;
      heldThisTime[holdKey] = true;
      if (tr.state === "dwell" && tr.stationIdx === holdSt) {
        if (!tr.hold) {
          tr.hold = true; tr.autoHold = true;
          tr.status = STATIONS[holdSt].name + "停車中・抑止中";
          actions.push(trainShort(tr) + "を" + STATIONS[holdSt].name + "で抑止");
        }
      } else {
        var hp = getPlan(tr, holdSt);
        if (!hp.hold && !hp.turnback) {
          hp.hold = true; hp.autoHold = true; hp.skip = false;
          actions.push(trainShort(tr) + "は" + STATIONS[holdSt].name + "で抑止");
        }
      }
    });
  }

  if (actions.length) {
    addLog("【オート】" + actions.slice(0, 6).join("、") +
      (actions.length > 6 ? "、他" + (actions.length - 6) + "件" : "") +
      "しました。手動指示で上書きできます。");
    bannerKey = "";
  }
}

/* ---------- シミュレーション ---------- */
function trainAhead(tr) {
  var best = null, bestGap = Infinity;
  S.trains.forEach(function (o) {
    if (o === tr || o.dir !== tr.dir || o.inSiding || lineOf(o) !== lineOf(tr)) return;
    if (o.state === "dwell" && tr.state === "dwell" && o.stationIdx === tr.stationIdx) return;
    if (o.state === "dwell" && isPlatformStation(o.stationIdx) &&
        tr.state === "run" && tr.nextIdx === o.stationIdx &&
        platformAt(o, o.stationIdx) !== platformAt(tr, o.stationIdx)) return;
    var gap = (o.pos - tr.pos) * tr.dir;
    if (gap > 0.02 && gap < bestGap) { bestGap = gap; best = o; }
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
  for (var i = 0; i < S.incidents.length; i++) {
    var inc0 = S.incidents[i];
    if (isStationIncident(inc0) && (fromIdx === inc0.station || to === inc0.station))
      return inc0.type === "button"
        ? "非常停止ボタン押下のため発車見合わせ"
        : "ホームドア点検のため発車見合わせ";
  }
  if (to < 0) return "終端";
  if (to > LAST) return null; // 三鷹以西へそのまま続く
  var seg = Math.min(fromIdx, to);
  for (var i = 0; i < S.incidents.length; i++) {
    var inc = S.incidents[i];
    if (isStationIncident(inc)) continue;
    if (seg !== inc.seg) continue;
    if (inc.type === "person") return "線路内人立ち入りのため発車見合わせ";
    if (inc.type === "smoke") return "線路内発煙のため発車見合わせ";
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
  if (tr.emergency) return { ok: false, reason: "緊急停車中・安全確認が終わるまで発車できません" };
  if (tr.failed) return { ok: false, reason: "車両故障のため発車見合わせ" };
  if (tr.hold) return { ok: false, reason: "抑止中（発車見合わせ）" };
  if (tr.inSiding && tr.sidingWaitFor !== null) {
    var w = null;
    S.trains.forEach(function (o) { if (o.id === tr.sidingWaitFor) w = o; });
    if (w && (w.pos - tr.pos) * tr.dir < 0.7) return { ok: false, reason: "待避中（後続列車の通過待ち）" };
  }
  if (tr.stationIdx === LAST && tr.dir > 0) {
    var blockedBeyond = segmentEntryBlocked(LAST, 1, tr);
    if (blockedBeyond) return { ok: false, reason: blockedBeyond };
    var aheadBeyond = trainAhead(tr);
    if (aheadBeyond && aheadBeyond.gap < MIN_GAP + 0.1) return { ok: false, reason: "前方列車待ち" };
    return { ok: true };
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
  var wasSiding = tr.inSiding;
  var sidingY = wasSiding ? trainDisplayY(tr) : null;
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
  tr.exitRun = tr.nextIdx > LAST;
  tr.stationIdx = -1;
  if (wasSiding && Math.abs(trainDisplayY(tr) - sidingY) > 2)
    tr.laneAnim = { fromY: sidingY, start: performance.now(), dur: 650 };
  tr.speed = Math.max(tr.speed, 0.05);
  tr.status = destName(tr) + "方面へ運転中";
}
function startTurnback(tr) {
  // 中間駅（新宿・中野）での打ち切り折返し。中野では上下共用の7番線で折り返す
  var idx = tr.stationIdx;
  if (idx === 5) setPlatform(tr, 5, 7);
  tr.onboard = 0;
  tr.hold = false;
  tr.autoHold = false;
  tr.inSiding = false; tr.sidingWaitFor = null;
  tr.plan = {};
  if (tr.type === "commuter" || tr.type === "tsukin" || isLimited(tr)) {
    tr.type = "rapid"; // 運用変更として快速扱い
    tr.fullName = null;
    tr.origin = "";
  }
  tr.newDir = -tr.dir;
  tr.exitIdx = tr.newDir > 0 ? LAST : 0;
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
  var isExit = idx === tr.exitIdx && idx !== LAST;
  if (isExit || idx === 0) tr.onboard = 0;
  else if (typeOf(tr).stops[idx]) tr.onboard = Math.round(tr.onboard * 0.72);
  var p = peekPlan(tr, idx);
  if (p && p.turnback && STATIONS[idx].turnback && idx !== 0) {
    startTurnback(tr);
    updateDelay(tr);
    return;
  }
  if (isExit) {
    // 東京終着／新宿終着の特急。少し停車してから画面から消える
    tr.dwellUntil = S.t + 0.8;
    tr.status = idx === 0 ? "東京停車中（終着）" : STATIONS[idx].name + "停車中（終着）";
  } else {
    var schedDep = tr.legStart + offs[idx].dep;
    tr.dwellUntil = Math.max(S.t + 0.4, schedDep);
    tr.status = STATIONS[idx].name + "停車中";
  }
  if (p) {
    if (p.extra > 0) tr.dwellUntil += p.extra;
    if (p.hold) {
      tr.hold = true;
      if (p.autoHold) tr.autoHold = true;
      tr.status = STATIONS[idx].name + "停車中・抑止中";
    }
    if (p.siding && !isExit && STATIONS[idx].turnback) {
      tr.inSiding = true;
      applySidingPlatform(tr, idx);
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
  var fromY = trainDisplayY(tr);
  tr.dir = tr.newDir;
  tr.pendingFlipAt = null;
  tr.flipIsTerminal = false;
  var offs = offsets(tr);
  tr.legStart = tr.dwellUntil - offs[tr.stationIdx].dep;
  tr.exitIdx = tr.dir > 0 ? LAST : 0;
  tr.routeStartIdx = tr.stationIdx;
  assignPlatforms(tr, tr.stationIdx);
  if (Math.abs(trainDisplayY(tr) - fromY) > 2)
    tr.laneAnim = { fromY: fromY, start: performance.now(), dur: 800 };
  tr.onboard = 0;
  tr.status = STATIONS[tr.stationIdx].name + "停車中";
  updateDelay(tr);
}
/* この駅に停まるか（種別の停車駅、または指示による臨時停車） */
function willStop(tr, idx) {
  if (idx === 0) return true;
  if (idx === tr.exitIdx && idx !== LAST) return true;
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
    var blocked = false;
    if (e.dir < 0 && (e.spawnRun || e.spawnStation === LAST)) {
      // 三鷹以西の入口が空くまで入ってこない
      blocked = S.trains.some(function (o) { return o.dir < 0 && o.pos > LINE_END + 0.85; });
    } else if (e.spawnStation === 0 || e.spawnStation === 4) {
      // 使用できる番線がすべて塞がっていたら登場を遅らせる
      var allowed = allowedPlatforms(e, e.spawnStation);
      blocked = allowed.every(function (pf) { return !!platformOccupant(e.spawnStation, pf, null); });
    } else {
      var entryPos = e.spawnStation !== undefined && e.spawnStation !== null
        ? STATIONS[e.spawnStation].pos
        : (e.dir > 0 ? STATIONS[0].pos : STATIONS[LAST].pos);
      blocked = S.trains.some(function (o) {
        return o.dir === e.dir && lineOf(o) === e.dir && Math.abs(o.pos - entryPos) < 0.65;
      });
    }
    if (blocked) { remaining.push(e); return; }
    makeTrain(e.dir, e.legStart, e.number, e.type, e);
  });
  S.spawnQueue = remaining;
}
function step(dt) {
  S.t += dt;
  spawnDueTrains();
  if (!S.scheduleAnnounced && S.spawnQueue.length === 0 &&
      S.t > (DIAS[S.dia].end - DIAS[S.dia].start) - 5) {
    S.scheduleAnnounced = true;
    addLog(DIAS[S.dia].label + "（" + DIAS[S.dia].range + "）の列車はすべて区間に入りました。" +
      "残りの列車が抜けたら、「最初から」で再開するか、ホームに戻って別のダイヤを選んでください。");
  }
  if (S.incidents.length === 0 && S.t >= S.nextIncidentAt) startIncident();
  S.incidents.slice().forEach(function (inc) {
    if (S.t >= inc.start + inc.dur) endIncident(inc);
  });
  // 後から付近へ入ってきた列車も緊急停車させる
  S.incidents.forEach(function (inc) { markEmergencyTrains(inc, false); });
  // オート運転整理は状況の変化に合わせて定期的に見直す
  if (S.auto && S.incidents.length && S.t >= S.nextAutoAt) {
    S.nextAutoAt = S.t + 1;
    S.incidents.forEach(function (inc) { autoDispatch(inc); });
  }

  S.trains.slice().forEach(function (tr) {
    updateDelay(tr);
    if (tr.state === "dwell") {
      if (tr.stationIdx === tr.exitIdx && tr.stationIdx !== LAST &&
          S.t >= tr.dwellUntil && !tr.hold && !tr.failed && !tr.emergency && tr.pendingFlipAt === null &&
          !(peekPlan(tr, tr.stationIdx) && peekPlan(tr, tr.stationIdx).turnback)) {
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
    var targetPos = tr.nextIdx > LAST ? LINE_END + 2.45 : STATIONS[tr.nextIdx].pos;
    var distToStation = (targetPos - tr.pos) * tr.dir;
    var stopDist = distToStation;
    var pfConflict = null;
    if (!tr.exitRun && isPlatformStation(tr.nextIdx) && willStop(tr, tr.nextIdx)) {
      pfConflict = platformConflict(tr, tr.nextIdx);
      if (pfConflict) stopDist = Math.min(stopDist, distToStation - 0.38);
    }
    var ahead = trainAhead(tr);
    if (ahead) stopDist = Math.min(stopDist, ahead.gap - MIN_GAP);
    var type = typeOf(tr);
    var vmax = tr.wrongLine ? 0.5 : type.vmax + (tr.delay > 0.5 ? 0.25 : 0);
    var desired = (tr.failed || tr.emergency) ? 0 : vmax;
    if (!tr.failed && !tr.emergency && stopDist < 1.6) desired = Math.min(desired, Math.sqrt(2 * BRAKE * Math.max(0, stopDist)));
    if (stopDist <= 0.005 && distToStation > 0.02) desired = 0;
    var dv = desired - tr.speed;
    var brakeRate = tr.emergency ? 3.4 : BRAKE; // 緊急ブレーキ
    var maxDv = (dv > 0 ? ACCEL : brakeRate) * dt;
    tr.speed += Math.max(-maxDv, Math.min(maxDv, dv));
    if (tr.speed < 0) tr.speed = 0;
    var move = tr.speed * dt;
    if (move >= distToStation - 0.01 && distToStation <= stopDist + 0.01) {
      if (tr.nextIdx > LAST) { tr.done = true; return; }
      var idx = tr.nextIdx;
      if (!tr.emergency && !willStop(tr, idx) && !segmentEntryBlocked(idx, tr.dir, tr)) {
        var p = peekPlan(tr, idx);
        tr.pos = STATIONS[idx].pos;
        if (p && p.skip) addLog(trainFull(tr) + " は" + STATIONS[idx].name + "を臨時通過しました。");
        delete tr.plan[idx];
        tr.nextIdx = idx + tr.dir;
        tr.exitRun = tr.nextIdx > LAST;
        tr.speed = Math.max(tr.speed, 0.55);
        tr.status = destName(tr) + "方面へ運転中";
      } else {
        arrive(tr);
      }
    } else {
      if (ahead) move = Math.min(move, Math.max(0, ahead.gap - MIN_GAP));
      if (stopDist < distToStation) move = Math.min(move, Math.max(0, stopDist));
      tr.pos += tr.dir * move;
      tr.status = tr.emergency ? "緊急停車中（安全確認中）"
        : tr.failed ? "車両故障で停止中"
        : (pfConflict && tr.speed < 0.03
            ? STATIONS[tr.nextIdx].name + platformAt(tr, tr.nextIdx) + "番線使用中のため信号待ち"
            : (tr.speed < 0.03 ? "信号待ちで停止中" : destName(tr) + "方面へ運転中"));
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
    tr.autoHold = false; // 手動指示がオートを上書きする
    if (!tr.hold && S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
    addLog(tr.hold
      ? trainFull(tr) + " を" + STATIONS[idx].name + "で抑止しました。"
      : trainFull(tr) + " の抑止を解除しました。");
  } else {
    var p = getPlan(tr, idx);
    p.hold = !p.hold;
    p.autoHold = false;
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
      applySidingPlatform(tr, idx);
      var behind = trainBehind(tr);
      tr.sidingWaitFor = behind ? behind.id : null;
      tr.dwellUntil = Math.max(tr.dwellUntil, S.t + 2);
      tr.status = STATIONS[idx].name + "で待避中";
      addLog(trainFull(tr) + " は" + STATIONS[idx].name + "で待避し、後続列車を先に行かせます。");
    }
  } else {
    var p = getPlan(tr, idx);
    p.siding = !p.siding;
    if (p.siding) {
      p.skip = false;
      if (idx === 5) { p.platform = 7; setPlatform(tr, 5, 7); }
    } else if (idx === 5) {
      clearNakanoMiddle(tr);
    }
    addLog(p.siding
      ? trainFull(tr) + " は" + STATIONS[idx].name + (idx === 5 ? "7番線" : "") + "で待避し、後続列車を先に行かせます。"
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
    if (p.turnback) {
      p.skip = false; p.siding = false; p.platform = null;
      if (idx === 5) { p.platform = 7; setPlatform(tr, 5, 7); }
    } else if (idx === 5) {
      clearNakanoMiddle(tr);
    }
    addLog(p.turnback
      ? trainFull(tr) + " は" + STATIONS[idx].name + (idx === 5 ? "7番線" : "") + "で打ち切り折返しします。"
      : trainFull(tr) + " の" + STATIONS[idx].name + "での折返し予約を取り消しました。");
    afterMenuAction();
  }
}
function menuSetPlatform(tr, idx, pf) {
  if (allowedPlatforms(tr, idx).indexOf(pf) < 0) return;
  getPlan(tr, idx).platform = pf;
  setPlatform(tr, idx, pf);
  var occ = platformOccupant(idx, pf, tr.id);
  addLog(trainFull(tr) + " は" + STATIONS[idx].name + pf + "番線に入線します。" +
    (occ ? "現在" + trainShort(occ) + "が使用中のため、手前で待つ場合があります。" : ""));
  afterMenuAction();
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
var Y_UP = 206, Y_DOWN = 308;
function stationX(i) { return ST_X0 + i * ST_DX; }
function xOf(pos) {
  if (pos < 0) return stationX(0) + pos * 200;
  if (pos > LINE_END) return stationX(LAST) + (pos - LINE_END) * 130;
  for (var i = 0; i < LAST; i++) {
    if (pos <= STATIONS[i + 1].pos) {
      var frac = (pos - STATIONS[i].pos) / (STATIONS[i + 1].pos - STATIONS[i].pos);
      return stationX(i) + frac * ST_DX;
    }
  }
  return stationX(LAST);
}
function esc(s) { return String(s).replace(/&/g, "&amp;").replace(/</g, "&lt;"); }

/* 番線ごとの線路の縦位置（上が北側）。
   東京は車止め付きの終端2線、新宿は7・8（上り）／9・10（特急）／11・12（下り）の6線。
   中野は上り8番線＝上り本線、7番線＝上下共用の中線、下り6番線＝下り本線の3線。
   三鷹は上り6番線＝上り本線、5番線＝上り副本線、4番線＝下り本線、3番線＝下り副本線の4線。 */
var TOKYO_LANE = { 1: 218, 2: 296 };
var SHINJUKU_LANE = { 7: 158, 8: 186, 9: 226, 10: 256, 11: 296, 12: 328 };
var NAKANO_LANE = { 8: Y_UP, 7: 257, 6: Y_DOWN };
var MITAKA_LANE = { 6: Y_UP, 5: 240, 4: Y_DOWN, 3: 342 };
function laneYFor(tr, idx) {
  if (idx === 0) return TOKYO_LANE[tr.tokyoPlatform] || Y_UP;
  if (idx === 4) return SHINJUKU_LANE[tr.shinjukuPlatform] || (tr.dir > 0 ? Y_DOWN : Y_UP);
  if (idx === 5) return NAKANO_LANE[plannedPlatform(tr, 5, tr.dir)] || (tr.dir > 0 ? Y_DOWN : Y_UP);
  if (idx === LAST) return MITAKA_LANE[tr.mitakaPlatform] || (tr.dir > 0 ? Y_DOWN : Y_UP);
  return tr.dir > 0 ? Y_DOWN : Y_UP;
}
function blendLane(cx, idx, laneY, mainY) {
  var d = Math.abs(cx - stationX(idx));
  if (d <= 72) return laneY;
  if (d >= 142) return mainY;
  var k = (d - 72) / 70;
  k = k * k * (3 - 2 * k);
  return laneY + (mainY - laneY) * k;
}
function trainDisplayY(tr) {
  var mainY = tr.dir > 0 ? Y_DOWN : Y_UP;
  var cx = xOf(tr.pos);
  var y = mainY;
  if (tr.state === "dwell" && isPlatformStation(tr.stationIdx)) {
    y = laneYFor(tr, tr.stationIdx);
  } else if (tr.state === "run") {
    // 前後の番線駅（新宿〜中野のように隣り合う場合も）近い方へ寄せる
    var bestDist = Infinity;
    [tr.nextIdx - tr.dir, tr.nextIdx].forEach(function (idx) {
      if (idx < 0 || idx > LAST || !isPlatformStation(idx)) return;
      var d = Math.abs(cx - stationX(idx));
      if (d < bestDist) {
        bestDist = d;
        y = blendLane(cx, idx, laneYFor(tr, idx), mainY);
      }
    });
  }
  if (tr.wrongLine && tr.wrongSeg !== null) {
    var a = STATIONS[tr.wrongSeg].pos, b = STATIONS[tr.wrongSeg + 1].pos;
    var frac = (tr.pos - a) / (b - a);
    if (tr.dir < 0) frac = 1 - frac;
    var k = Math.max(0, Math.min(1, Math.min(frac, 1 - frac) / 0.18));
    k = k * k * (3 - 2 * k);
    var other = tr.dir > 0 ? Y_UP : Y_DOWN;
    y = y + (other - y) * k;
  }
  if (tr.laneAnim) {
    var t = (performance.now() - tr.laneAnim.start) / tr.laneAnim.dur;
    if (t >= 1) tr.laneAnim = null;
    else {
      var s = t * t * (3 - 2 * t);
      y = tr.laneAnim.fromY + (y - tr.laneAnim.fromY) * s;
    }
  }
  return y;
}

/* 選択列車の走行経路（配線盤の線路自体に色を付ける） */
function selectedRoute(sel) {
  var effDir = sel.pendingFlipAt !== null && sel.newDir ? sel.newDir : sel.dir;
  var routeStart = sel.pendingFlipAt !== null ? sel.stationIdx
    : (sel.routeStartIdx !== undefined ? sel.routeStartIdx : (effDir > 0 ? 0 : LAST));
  var routeEnd = sel.exitIdx;
  Object.keys(sel.plan).forEach(function (k) {
    var pIdx = Number(k);
    if (sel.plan[k].turnback && (pIdx - routeStart) * effDir >= 0 &&
        (routeEnd - pIdx) * effDir > 0) routeEnd = pIdx;
  });
  return { effDir: effDir, start: routeStart, end: routeEnd };
}
function routeLaneY(sel, idx, effDir) {
  if (idx === 0) return TOKYO_LANE[sel.tokyoPlatform] || Y_UP;
  if (idx === 4) return SHINJUKU_LANE[sel.shinjukuPlatform] || (effDir > 0 ? Y_DOWN : Y_UP);
  if (idx === 5) return NAKANO_LANE[plannedPlatform(sel, 5, effDir)] || (effDir > 0 ? Y_DOWN : Y_UP);
  if (idx === LAST) return MITAKA_LANE[sel.mitakaPlatform] || (effDir > 0 ? Y_DOWN : Y_UP);
  return effDir > 0 ? Y_DOWN : Y_UP;
}
function routePoints(sel, route) {
  var effDir = route.effDir, mainY = effDir > 0 ? Y_DOWN : Y_UP;
  var otherY = effDir > 0 ? Y_UP : Y_DOWN;
  var pts = [];
  if (effDir > 0 && route.start === 0) pts.push([80, routeLaneY(sel, 0, effDir)]);
  if (effDir < 0 && route.start === LAST) pts.push([BOARD_W - 6, mainY]);
  for (var idx = route.start; ; idx += effDir) {
    var laneY = routeLaneY(sel, idx, effDir);
    pts.push([stationX(idx), laneY]);
    if (idx === route.end) break;
    var next = idx + effDir;
    var segY = (sel.wrongLine && sel.wrongSeg === Math.min(idx, next)) ? otherY : mainY;
    pts.push([stationX(idx) + effDir * 72, laneY]);
    pts.push([stationX(idx) + effDir * 142, segY]);
    pts.push([stationX(next) - effDir * 142, segY]);
    pts.push([stationX(next) - effDir * 72, routeLaneY(sel, next, effDir)]);
  }
  if (effDir > 0 && route.end === LAST) pts.push([BOARD_W - 6, mainY]);
  if (effDir < 0 && route.end === 0) pts.push([80, routeLaneY(sel, 0, effDir)]);
  return pts;
}
function renderBoard() {
  var out = [];
  out.push('<defs>' + Object.keys(INCIDENT_TYPES).map(function (k) {
    return '<pattern id="hatch-' + k + '" width="13" height="13" patternUnits="userSpaceOnUse" patternTransform="rotate(45)">' +
      '<rect width="13" height="13" fill="rgba(20,16,14,0.55)"/>' +
      '<line x1="0" y1="0" x2="0" y2="13" stroke="' + INCIDENT_TYPES[k].color + '" stroke-width="4" opacity="0.55"/></pattern>';
  }).join("") + '</defs>');
  var sel = selectedTrain();
  var buttonStations = {};
  S.incidents.forEach(function (inc) { if (isStationIncident(inc)) buttonStations[inc.station] = inc; });

  // 駅名標・停車種別・番線案内（クリック判定は駅カラム全体）
  STATIONS.forEach(function (st, i) {
    var x = stationX(i);
    var isMenuSt = S.menuStation === i;
    var isButton = !!buttonStations[i];
    out.push('<g data-station="' + i + '" role="button" tabindex="0" aria-label="' + st.name + '駅を選択">');
    out.push('<rect x="' + (x - 128) + '" y="4" width="256" height="452" fill="' +
      (isButton ? "rgba(200,50,50,0.10)" : isMenuSt ? "rgba(216,164,0,0.07)" : "transparent") +
      '" stroke="' + (isButton ? "#c83232" : isMenuSt ? "#d8a400" : "none") + '" stroke-width="2"/>');
    out.push('<line x1="' + (x - 130) + '" y1="112" x2="' + (x - 130) + '" y2="448" stroke="#1e1e1e" stroke-width="1"/>');
    out.push('<rect x="' + (x - 80) + '" y="8" width="160" height="42" fill="#181818" stroke="#4a4a4a"/>');
    out.push('<text x="' + x + '" y="39" text-anchor="middle" font-size="33" font-weight="800" fill="#f0f0f0">' + st.name + '</text>');
    var chipTypes = diaTypeOrder();
    var chipW = Math.floor((176 - (chipTypes.length - 1) * 5) / chipTypes.length);
    var chipFont = chipTypes.length >= 6 ? 11.5 : 13;
    chipTypes.forEach(function (k, ti) {
      var type = TYPES[k], stops = type.stops[i];
      var cx = x - 88 + ti * (chipW + 5);
      out.push('<rect x="' + cx + '" y="56" width="' + chipW + '" height="22" fill="' +
        (stops ? "#111" : "transparent") + '" stroke="' +
        (stops ? type.color : "#333") + '" stroke-width="1.6" opacity="' + (stops ? 1 : 0.45) + '"/>');
      out.push('<text x="' + (cx + chipW / 2) + '" y="72" text-anchor="middle" font-size="' + chipFont + '" font-weight="800" fill="' +
        (stops ? type.color : "#666") + '">' + type.short + '</text>');
    });
    if (i === 0) {
      out.push('<text x="' + x + '" y="98" text-anchor="middle" font-size="14" font-weight="800" fill="#cfe3ff">1・2番線　終着駅</text>');
    } else if (i === 4) {
      out.push('<text x="' + x + '" y="94" text-anchor="middle" font-size="13" font-weight="800" fill="#ddd">普通 上り7・8／下り11・12</text>');
      out.push('<text x="' + x + '" y="112" text-anchor="middle" font-size="13" font-weight="800" fill="#b9a8e8">特急 上り7／下り9・10</text>');
    } else if (i === 5) {
      out.push('<text x="' + x + '" y="94" text-anchor="middle" font-size="13" font-weight="800" fill="#ddd">下り6番線・上り8番線</text>');
      out.push('<text x="' + x + '" y="112" text-anchor="middle" font-size="12.5" font-weight="800" fill="#cfe3ff">7番線は上下共用（待避・折返し）</text>');
    } else if (i === LAST) {
      out.push('<text x="' + x + '" y="94" text-anchor="middle" font-size="13" font-weight="800" fill="#ddd">下り3・4番線／上り5・6番線</text>');
      out.push('<text x="' + x + '" y="112" text-anchor="middle" font-size="12.5" font-weight="700" fill="#9fd8ae">三鷹以西へ続く</text>');
    } else if (st.turnback) {
      out.push('<text x="' + x + '" y="98" text-anchor="middle" font-size="13.5" font-weight="700" fill="#cfe3ff">折返し・待避可</text>');
    }
    out.push('<line x1="' + x + '" y1="120" x2="' + x + '" y2="448" stroke="#222" stroke-width="1"/>');
    out.push('</g>');
  });

  out.push('<g pointer-events="none">');

  // ホーム
  STATIONS.forEach(function (st, i) {
    var x = stationX(i);
    if (i === 0) {
      // 東京: 1・2番線の間の島式ホーム
      out.push('<rect x="92" y="238" width="146" height="38" fill="#242424" stroke="#4a4a4a"/>');
    } else if (i === 4) {
      [169, 238, 309].forEach(function (py) {
        out.push('<rect x="' + (x - 62) + '" y="' + py + '" width="124" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
      });
    } else if (i === 5) {
      // 中野: 7・8番線の島式ホームと、6番線南側の5・6番線ホーム（5番線は各駅停車用で表示外）
      out.push('<rect x="' + (x - 62) + '" y="228" width="124" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
      out.push('<rect x="' + (x - 62) + '" y="319" width="124" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
    } else if (i === LAST) {
      // 三鷹: 5・6番線と3・4番線の島式ホーム
      out.push('<rect x="' + (x - 62) + '" y="220" width="124" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
      out.push('<rect x="' + (x - 62) + '" y="322" width="124" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
    } else {
      out.push('<rect x="' + (x - 52) + '" y="' + (Y_UP - 18) + '" width="104" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
      out.push('<rect x="' + (x - 52) + '" y="' + (Y_DOWN + 11) + '" width="104" height="7" fill="#2b2b2b" stroke="#4a4a4a"/>');
    }
  });

  // 閉塞区間の占有表示（本線のみ）
  [1, -1].forEach(function (dir) {
    var y = dir > 0 ? Y_DOWN : Y_UP;
    var blocks = [], p;
    for (p = 0; p < LINE_END - 0.01; p += 0.65) blocks.push([p, Math.min(LINE_END, p + 0.65)]);
    blocks.forEach(function (bl, bi) {
      var x1 = Math.max(340, xOf(bl[0])), x2 = xOf(bl[1]);
      if (x2 <= 340) return;
      var occupied = S.trains.some(function (tr) {
        return lineOf(tr) === dir && !tr.inSiding && tr.pos >= bl[0] - 0.05 && tr.pos < bl[1] + 0.05;
      });
      var nextIdx = dir > 0 ? bi + 1 : bi - 1;
      var nextOcc = blocks[nextIdx] && S.trains.some(function (tr) {
        return lineOf(tr) === dir && !tr.inSiding &&
          tr.pos >= blocks[nextIdx][0] - 0.05 && tr.pos < blocks[nextIdx][1] + 0.05;
      });
      var color = occupied ? "#8c2b2b" : (nextOcc ? "#7a6214" : "#1e5c2e");
      out.push('<line x1="' + x1 + '" y1="' + y + '" x2="' + x2 + '" y2="' + y +
        '" stroke="' + color + '" stroke-width="7" opacity="0.65"/>');
    });
  });

  // 本線（東京の渡り線から三鷹以西の画面外まで）
  out.push('<line x1="340" y1="' + Y_UP + '" x2="' + BOARD_W + '" y2="' + Y_UP + '" stroke="#d8d8d8" stroke-width="2.4"/>');
  out.push('<line x1="340" y1="' + Y_DOWN + '" x2="' + BOARD_W + '" y2="' + Y_DOWN + '" stroke="#d8d8d8" stroke-width="2.4"/>');

  // 東京: 終端2線＋車止め＋両方向への渡り線（シーサス）
  [1, 2].forEach(function (pf) {
    var ly = TOKYO_LANE[pf];
    out.push('<line x1="80" y1="' + ly + '" x2="250" y2="' + ly + '" stroke="#d8d8d8" stroke-width="3"/>');
    out.push('<line x1="250" y1="' + ly + '" x2="340" y2="' + Y_UP + '" stroke="#9a9a9a" stroke-width="2"/>');
    out.push('<line x1="250" y1="' + ly + '" x2="340" y2="' + Y_DOWN + '" stroke="#9a9a9a" stroke-width="2"/>');
    out.push('<rect x="68" y="' + (ly - 16) + '" width="12" height="32" fill="#222" stroke="#aaa"/>');
    out.push('<line x1="80" y1="' + (ly - 14) + '" x2="106" y2="' + ly + '" stroke="#aaa" stroke-width="2.4"/>');
    out.push('<line x1="80" y1="' + (ly + 14) + '" x2="106" y2="' + ly + '" stroke="#aaa" stroke-width="2.4"/>');
    out.push('<rect x="60" y="' + (ly - 10) + '" width="8" height="20" fill="#8c2b2b" stroke="#ddd"/>');
    out.push('<rect x="28" y="' + (ly - 11) + '" width="24" height="22" fill="#111" stroke="#555"/>');
    out.push('<text x="40" y="' + (ly + 5) + '" text-anchor="middle" font-size="14" font-weight="800" fill="#eee">' + pf + '</text>');
  });

  // 新宿: 6線の扇形配線と番線表示
  var sx = stationX(4);
  [7, 8, 9, 10, 11, 12].forEach(function (pf) {
    var ly = SHINJUKU_LANE[pf];
    out.push('<line x1="' + (sx - 72) + '" y1="' + ly + '" x2="' + (sx + 72) + '" y2="' + ly + '" stroke="#d8d8d8" stroke-width="3"/>');
    var leftMain = pf <= 8 ? Y_UP : Y_DOWN;
    var rightMain = pf <= 8 ? Y_UP : Y_DOWN;
    out.push('<line x1="' + (sx - 142) + '" y1="' + leftMain + '" x2="' + (sx - 72) + '" y2="' + ly + '" stroke="#9a9a9a" stroke-width="2"/>');
    out.push('<line x1="' + (sx + 72) + '" y1="' + ly + '" x2="' + (sx + 142) + '" y2="' + rightMain + '" stroke="#9a9a9a" stroke-width="2"/>');
    // 折返し用の渡り線（上り番線から下り本線、下り番線から上り本線へ）
    if (pf <= 8) out.push('<line x1="' + (sx + 72) + '" y1="' + ly + '" x2="' + (sx + 142) + '" y2="' + Y_DOWN + '" stroke="#6a6a6a" stroke-width="1.6"/>');
    if (pf >= 11) out.push('<line x1="' + (sx - 142) + '" y1="' + Y_UP + '" x2="' + (sx - 72) + '" y2="' + ly + '" stroke="#6a6a6a" stroke-width="1.6"/>');
    [sx - 104, sx + 82].forEach(function (lx) {
      out.push('<rect x="' + lx + '" y="' + (ly - 10) + '" width="24" height="20" fill="#111" stroke="#555"/>');
      out.push('<text x="' + (lx + 12) + '" y="' + (ly + 5) + '" text-anchor="middle" font-size="13" font-weight="800" fill="#eee">' + pf + '</text>');
    });
  });

  // 中野: 下り6番線・7番線（上下共用の中線）・上り8番線。
  // 7番線は両端で上下本線のどちらへも渡れる（待避・折返し用）。
  var nx = stationX(5);
  out.push('<line x1="' + (nx - 80) + '" y1="' + NAKANO_LANE[7] + '" x2="' + (nx + 80) + '" y2="' + NAKANO_LANE[7] + '" stroke="#d8d8d8" stroke-width="3"/>');
  [Y_UP, Y_DOWN].forEach(function (mainY) {
    out.push('<line x1="' + (nx - 142) + '" y1="' + mainY + '" x2="' + (nx - 80) + '" y2="' + NAKANO_LANE[7] + '" stroke="#9a9a9a" stroke-width="2"/>');
    out.push('<line x1="' + (nx + 80) + '" y1="' + NAKANO_LANE[7] + '" x2="' + (nx + 142) + '" y2="' + mainY + '" stroke="#9a9a9a" stroke-width="2"/>');
  });
  [8, 7, 6].forEach(function (pf) {
    var ly = NAKANO_LANE[pf];
    [nx - 104, nx + 82].forEach(function (lx) {
      out.push('<rect x="' + lx + '" y="' + (ly - 10) + '" width="24" height="20" fill="#111" stroke="#555"/>');
      out.push('<text x="' + (lx + 12) + '" y="' + (ly + 5) + '" text-anchor="middle" font-size="13" font-weight="800" fill="#eee">' + pf + '</text>');
    });
  });
  out.push('<text x="' + nx + '" y="' + (NAKANO_LANE[7] + 34) + '" text-anchor="middle" font-size="12" fill="#999">7番線 上下共用</text>');

  // 三鷹: 下り3・4番線／上り5・6番線。副本線（3・5番線）は両端で本線へ合流し、
  // 本線はそのまま三鷹以西へ続く（折返しはしない）。
  var mx = stationX(LAST);
  [[5, Y_UP], [3, Y_DOWN]].forEach(function (pair) {
    var ly = MITAKA_LANE[pair[0]];
    out.push('<line x1="' + (mx - 80) + '" y1="' + ly + '" x2="' + (mx + 80) + '" y2="' + ly + '" stroke="#d8d8d8" stroke-width="3"/>');
    out.push('<line x1="' + (mx - 142) + '" y1="' + pair[1] + '" x2="' + (mx - 80) + '" y2="' + ly + '" stroke="#9a9a9a" stroke-width="2"/>');
    out.push('<line x1="' + (mx + 80) + '" y1="' + ly + '" x2="' + (mx + 142) + '" y2="' + pair[1] + '" stroke="#9a9a9a" stroke-width="2"/>');
  });
  [6, 5, 4, 3].forEach(function (pf) {
    var ly = MITAKA_LANE[pf];
    out.push('<rect x="' + (mx - 104) + '" y="' + (ly - 10) + '" width="24" height="20" fill="#111" stroke="#555"/>');
    out.push('<text x="' + (mx - 92) + '" y="' + (ly + 5) + '" text-anchor="middle" font-size="13" font-weight="800" fill="#eee">' + pf + '</text>');
  });

  // 三鷹以西への継続表示（駅名は出さない）
  [Y_UP, Y_DOWN].forEach(function (y) {
    out.push('<line x1="3112" y1="' + (y - 11) + '" x2="3128" y2="' + (y + 11) + '" stroke="#888" stroke-width="2.4"/>');
    out.push('<line x1="3134" y1="' + (y - 11) + '" x2="3150" y2="' + (y + 11) + '" stroke="#888" stroke-width="2.4"/>');
  });
  out.push('<text x="' + (BOARD_W - 10) + '" y="448" text-anchor="end" font-size="12.5" fill="#888">三鷹以西へ続く</text>');

  // 選択列車の走行経路: 配線盤の線路自体に色を付ける
  // （通過済みは薄く、これから進む進路は種別色で太く＋進行方向の矢印）
  if (sel) {
    var route = selectedRoute(sel);
    var routeColor = typeOf(sel).color;
    var pts = routePoints(sel, route);
    var ptsStr = pts.map(function (pt) { return pt[0] + "," + pt[1]; }).join(" ");
    out.push('<polyline points="' + ptsStr + '" fill="none" stroke="' + routeColor +
      '" stroke-width="9" opacity="0.30" stroke-linejoin="round" stroke-linecap="round"/>');
    var futurePts;
    if (sel.pendingFlipAt !== null) {
      futurePts = pts;
    } else {
      var trainPt = [xOf(sel.pos), trainDisplayY(sel)];
      futurePts = [trainPt].concat(pts.filter(function (pt) {
        return (pt[0] - trainPt[0]) * route.effDir > 2;
      }));
    }
    if (futurePts.length > 1) {
      out.push('<polyline points="' + futurePts.map(function (pt) { return pt[0] + "," + pt[1]; }).join(" ") +
        '" fill="none" stroke="' + routeColor +
        '" stroke-width="6" opacity="0.95" stroke-linejoin="round" stroke-linecap="round"/>');
      out.push('<polyline points="' + futurePts.map(function (pt) { return pt[0] + "," + pt[1]; }).join(" ") +
        '" fill="none" stroke="#ffffff" stroke-width="1.8" opacity="0.55" stroke-dasharray="10 8" stroke-linejoin="round"/>');
    }
    for (var rIdx = route.start; rIdx !== route.end; rIdx += route.effDir) {
      var midX = (stationX(rIdx) + stationX(rIdx + route.effDir)) / 2;
      if (sel.pendingFlipAt === null && (midX - xOf(sel.pos)) * route.effDir < 0) continue;
      var segY2 = (sel.wrongLine && sel.wrongSeg === Math.min(rIdx, rIdx + route.effDir))
        ? (route.effDir > 0 ? Y_UP : Y_DOWN) : (route.effDir > 0 ? Y_DOWN : Y_UP);
      out.push('<polygon points="' + (midX + route.effDir * 13) + ',' + segY2 + ' ' +
        (midX - route.effDir * 9) + ',' + (segY2 - 10) + ' ' +
        (midX - route.effDir * 9) + ',' + (segY2 + 10) +
        '" fill="' + routeColor + '" stroke="#fff" stroke-width="1.6"/>');
    }
  }

  // 信号機
  [1, -1].forEach(function (dir) {
    var y = dir > 0 ? Y_DOWN : Y_UP;
    for (var sp = 0.32; sp < LINE_END; sp += 0.65) {
      var sxp = xOf(sp);
      if (sxp < 360 || (sxp > stationX(4) - 150 && sxp < stationX(5) + 150) ||
          sxp > stationX(LAST) - 150) continue;
      var aheadPos = sp + dir * 0.33;
      var red = S.trains.some(function (tr) { return lineOf(tr) === dir && Math.abs(tr.pos - aheadPos) < 0.33; });
      var yellow = !red && S.trains.some(function (tr) { return lineOf(tr) === dir && Math.abs(tr.pos - (aheadPos + dir * 0.65)) < 0.33; });
      var c = red ? "#e04040" : (yellow ? "#d8a400" : "#2e9e52");
      out.push('<line x1="' + sxp + '" y1="' + (y + (dir > 0 ? 8 : -8)) + '" x2="' + sxp + '" y2="' + y + '" stroke="#666" stroke-width="1.6"/>');
      out.push('<circle cx="' + sxp + '" cy="' + y + '" r="5" fill="' + c + '" stroke="#0a0a0a" stroke-width="1.4"/>');
    }
  });

  // トラブル区間: 斜線ハッチングの帯＋切欠きプレート（復旧見込み時刻を表示）
  S.incidents.forEach(function (inc) {
    var def = INCIDENT_TYPES[inc.type];
    var recoverAt = fmtHM(inc.start + inc.dur);
    var plateText = "◆ " + def.name + "　復旧見込み " + recoverAt + "頃" +
      (inc.singleLine ? "　単線運転中" : "");
    var plateW = plateText.length * 17 + 40;
    var midX, bandX, bandW, bandY, bandH;
    if (isStationIncident(inc)) {
      midX = stationX(inc.station);
      bandX = midX - 72; bandW = 144; bandY = 178; bandH = 158;
    } else {
      var a = STATIONS[inc.seg], b = STATIONS[inc.seg + 1];
      midX = (xOf(a.pos) + xOf(b.pos)) / 2;
      bandX = xOf(a.pos) + 8; bandW = xOf(b.pos) - xOf(a.pos) - 16;
      var both = inc.type === "person" || inc.type === "smoke";
      if (both) { bandY = 178; bandH = 158; }
      else { var ly = inc.dir > 0 ? Y_DOWN : Y_UP; bandY = ly - 27; bandH = 54; }
      if (inc.singleLine) {
        var y1 = inc.dir > 0 ? Y_DOWN : Y_UP, y2 = inc.dir > 0 ? Y_UP : Y_DOWN;
        out.push('<line x1="' + xOf(a.pos) + '" y1="' + y1 + '" x2="' + (xOf(a.pos) + 74) + '" y2="' + y2 + '" stroke="#d8a400" stroke-width="3" stroke-dasharray="8 6"/>');
        out.push('<line x1="' + (xOf(b.pos) - 74) + '" y1="' + y2 + '" x2="' + xOf(b.pos) + '" y2="' + y1 + '" stroke="#d8a400" stroke-width="3" stroke-dasharray="8 6"/>');
      }
    }
    out.push('<rect x="' + bandX + '" y="' + bandY + '" width="' + bandW + '" height="' + bandH +
      '" fill="url(#hatch-' + inc.type + ')" stroke="' + def.color + '" stroke-width="2" stroke-dasharray="7 5"/>');
    // 事象マーカー（ひし形）
    var my = bandY + bandH / 2;
    out.push('<polygon points="' + midX + ',' + (my - 15) + ' ' + (midX + 15) + ',' + my + ' ' +
      midX + ',' + (my + 15) + ' ' + (midX - 15) + ',' + my + '" fill="#141414" stroke="' + def.color + '" stroke-width="2.6"/>');
    out.push('<text x="' + midX + '" y="' + (my + 6) + '" text-anchor="middle" font-size="17" font-weight="900" fill="' + def.color + '">!</text>');
    // 切欠きプレート（下部）
    var px = Math.max(plateW / 2 + 8, Math.min(BOARD_W - plateW / 2 - 8, midX));
    var py = 372, ph = 36, cut = 13;
    out.push('<polygon points="' + (px - plateW / 2 + cut) + ',' + py + ' ' + (px + plateW / 2) + ',' + py + ' ' +
      (px + plateW / 2) + ',' + (py + ph - cut) + ' ' + (px + plateW / 2 - cut) + ',' + (py + ph) + ' ' +
      (px - plateW / 2) + ',' + (py + ph) + ' ' + (px - plateW / 2) + ',' + (py + cut) +
      '" fill="#171210" stroke="' + def.color + '" stroke-width="2.2"/>');
    out.push('<text x="' + px + '" y="' + (py + 24) + '" text-anchor="middle" font-size="17.5" font-weight="800" fill="#f5e9e2">' + plateText + '</text>');
  });

  // 選択列車の指示予約
  if (sel) {
    Object.keys(sel.plan).forEach(function (k) {
      var idx = Number(k), p = sel.plan[k];
      if (!hasPlan(p) || stationRelation(sel, idx) === "past") return;
      var x = stationX(idx);
      var labels = [];
      if (p.platform) labels.push(p.platform + "番線");
      if (p.turnback) labels.push("折返し");
      if (p.siding) labels.push("待避");
      if (p.skip) labels.push("通過");
      if (p.hold) labels.push("抑止");
      if (p.extra > 0) labels.push("延発+" + p.extra);
      var txt = labels.join("・");
      var w = Math.max(70, txt.length * 16 + 20);
      out.push('<rect x="' + (x - w / 2) + '" y="426" width="' + w + '" height="26" fill="#1d3550" stroke="#4a7ab5"/>');
      out.push('<text x="' + x + '" y="444" text-anchor="middle" font-size="14.5" font-weight="800" fill="#cfe3ff">' + txt + '</text>');
    });
  }

  // 選択列車が各駅を通る予定の番線（停車・通過とも。通過済みは薄く表示）
  if (sel) {
    var routeInfo = selectedRoute(sel);
    var effDir = routeInfo.effDir;
    var routeStart = routeInfo.start;
    var routeEnd = routeInfo.end;
    for (var bi = 0; bi <= LAST; bi++) {
      if ((bi - routeStart) * effDir < 0 || (routeEnd - bi) * effDir < 0) continue;
      var rel = sel.pendingFlipAt !== null
        ? (bi === sel.stationIdx ? "current" : (bi - sel.stationIdx) * effDir > 0 ? "future" : "past")
        : stationRelation(sel, bi);
      var pfNum = plannedPlatform(sel, bi, effDir);
      if (pfNum === null) continue;
      var isNext = sel.pendingFlipAt === null && sel.state === "run" && sel.nextIdx === bi;
      var isCurrent = rel === "current";
      var stopTxt = isCurrent && sel.state === "dwell" ? "停車中"
        : willStop(sel, bi) ? "停車" : "通過";
      var bx = stationX(bi), bw = 156;
      var stroke = rel === "past" ? "#3a3a3a"
        : (isCurrent || isNext) ? "#d8a400" : typeOf(sel).color;
      var fill = rel === "past" ? "#141414" : (isCurrent || isNext) ? "#262626" : "#101418";
      var mainFill = rel === "past" ? "#777" : "#fff";
      var subFill = rel === "past" ? "#666" : (stopTxt === "通過" ? "#ffb020" : "#9fd8ae");
      out.push('<rect x="' + (bx - bw / 2) + '" y="122" width="' + bw + '" height="29" fill="' + fill +
        '" stroke="' + stroke + '" stroke-width="' + (isCurrent || isNext ? 2.6 : 1.8) + '"/>');
      out.push('<text x="' + bx + '" y="142" text-anchor="middle" font-size="16.5" font-weight="800" fill="' + mainFill + '">' +
        dirName(effDir) + pfNum + '番線<tspan fill="' + subFill + '">・' + stopTxt + '</tspan></text>');
    }
  }
  out.push('</g>');

  // 列車ラベルの段割り当て
  var LABEL_W = 116, labelRow = {};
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
    var labelAbove = cy < (Y_UP + Y_DOWN) / 2 ||
      (cy === (Y_UP + Y_DOWN) / 2 && tr.dir < 0); // 中野7番線は方向側にラベルを出す
    var row = labelRow[tr.id] || 0;
    var ly = labelAbove ? cy - 46 - row * 32 : cy + 28 + row * 32;
    ly = Math.max(4, Math.min(BOARD_H - 36, ly));
    out.push('<g data-train="' + tr.id + '" role="button" tabindex="0" aria-label="' + trainFull(tr) + 'を選択">');
    out.push('<rect x="' + (cx - 66) + '" y="' + (Math.min(cy, ly) - 12) + '" width="132" height="100" fill="transparent"/>');
    out.push('<rect x="' + (cx - 36) + '" y="' + (cy - 9) + '" width="72" height="18" fill="#e6e6e6" stroke="#111" stroke-width="1"/>');
    out.push('<rect x="' + (cx - 36) + '" y="' + (cy + 2) + '" width="72" height="5" fill="' + type.color + '"/>');
    for (var wi = 0; wi < 4; wi++)
      out.push('<rect x="' + (cx - 30 + wi * 17) + '" y="' + (cy - 6) + '" width="11" height="6" fill="#333"/>');
    var noseX = cx + tr.dir * 36;
    out.push('<polygon points="' + noseX + ',' + (cy - 9) + ' ' + (noseX + tr.dir * 11) + ',' + cy + ' ' + noseX + ',' + (cy + 9) + '" fill="' + type.color + '"/>');
    out.push('<line x1="' + cx + '" y1="' + (labelAbove ? cy - 11 : cy + 11) + '" x2="' + cx + '" y2="' + (labelAbove ? ly + 30 : ly) + '" stroke="#555" stroke-width="1.4"/>');
    var labelW = LABEL_W;
    out.push('<rect x="' + (cx - labelW / 2) + '" y="' + ly + '" width="' + labelW + '" height="30" fill="' +
      (tr.emergency ? "#3a0d0d" : isSel ? "#262626" : "#111") + '" stroke="' +
      (tr.emergency ? "#ff4040" : isSel ? "#d8a400" : type.color) + '" stroke-width="' + (isSel || tr.emergency ? 3.4 : 2.6) + '"/>');
    out.push('<text x="' + cx + '" y="' + (ly + 22) + '" text-anchor="middle" font-size="18.5" font-weight="800" fill="#fff">' + trainLabel(tr) + '</text>');
    if (isSel) {
      var dTxt = fmtDelayShort(tr);
      var dW = dTxt.length * 11 + 22;
      var dY = Math.max(2, ly - 26);
      var onTime = delaySeconds(tr) <= 0;
      out.push('<rect x="' + (cx - dW / 2) + '" y="' + dY + '" width="' + dW + '" height="22" fill="' +
        (onTime ? "#173d22" : "#4a2c04") + '" stroke="' + (onTime ? "#2e7d42" : "#a67c00") + '" stroke-width="1.6"/>');
      out.push('<text x="' + cx + '" y="' + (dY + 16) + '" text-anchor="middle" font-size="13.5" font-weight="800" fill="' +
        (onTime ? "#9fd8ae" : "#ffcf5c") + '">' + dTxt + '</text>');
    } else if (tr.delay >= 1) {
      out.push('<rect x="' + (cx + labelW / 2 - 16) + '" y="' + (ly - 12) + '" width="54" height="23" fill="#8c1d22"/>');
      out.push('<text x="' + (cx + labelW / 2 + 11) + '" y="' + (ly + 4) + '" text-anchor="middle" font-size="15" font-weight="800" fill="#fff">+' + Math.ceil(tr.delay) + '分</text>');
    }
    var pfIdx = null;
    if (tr.state === "dwell" && isPlatformStation(tr.stationIdx)) pfIdx = tr.stationIdx;
    else if (tr.state === "run" && isPlatformStation(tr.nextIdx)) pfIdx = tr.nextIdx;
    if (pfIdx !== null) {
      var pfTxt = STATIONS[pfIdx].name + " " + plannedPlatform(tr, pfIdx, tr.dir) + "番線";
      var pfW = pfTxt.length * 12 + 18;
      var pfY = Math.min(BOARD_H - 24, ly + 33);
      out.push('<rect x="' + (cx - pfW / 2) + '" y="' + pfY + '" width="' + pfW + '" height="21" fill="#111" stroke="#6b87a8" stroke-width="1.4"/>');
      out.push('<text x="' + cx + '" y="' + (pfY + 15) + '" text-anchor="middle" font-size="12.5" font-weight="800" fill="#cfe3ff">' + pfTxt + '</text>');
    }
    var badge = tr.emergency ? ["緊急停車", "#8c1d22", "#ff4040", "#ffd7d7"]
      : tr.failed ? ["故障", "#8c1d22", "#e04040", "#ffd7d7"]
      : tr.hold ? ["抑止", "#6b4a00", "#a67c00", "#ffe1a8"]
      : tr.inSiding ? ["待避", "#1d3550", "#4a7ab5", "#cfe3ff"] : null;
    if (badge) {
      var badgeW = badge[0].length * 15 + 14;
      out.push('<rect x="' + (cx - labelW / 2 - badgeW + 10) + '" y="' + (ly - 12) + '" width="' + badgeW + '" height="23" fill="' + badge[1] + '" stroke="' + badge[2] + '"/>');
      out.push('<text x="' + (cx - labelW / 2 - badgeW / 2 + 10) + '" y="' + (ly + 4) + '" text-anchor="middle" font-size="14" font-weight="800" fill="' + badge[3] + '">' + badge[0] + '</text>');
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
    el.style.borderLeftColor = def.color;
    var html =
      '<span class="tag">運転事象</span>' +
      '<span class="msg">' + esc(incidentPlace(inc)) + '　' + def.name + '</span>' +
      '<span class="recover">復旧見込み ' + fmtHM(inc.start + inc.dur) + '頃</span>';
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
      scrollToStation(isStationIncident(inc) ? inc.station : inc.seg, true);
    });
  } else {
    el.className = "banner";
    el.style.borderLeftColor = "";
    el.innerHTML = '<span class="tag ok">平常運転</span><span class="msg">中央線 東京〜三鷹は平常運転です。</span>' +
      '<span class="sub">' + DIAS[S.dia].label + "（" + DIAS[S.dia].range + "）・" +
      DIAS[S.dia].desc + "。列車をタップ → 駅をタップで指示。</span>";
  }
}

function renderSelInfo() {
  var el = document.getElementById("sel-info");
  var tr = selectedTrain();
  // 選択中は指令記録テロップを隠し、この列車の情報だけを下部いっぱいに表示
  document.getElementById("bottombar").classList.toggle("has-sel", !!tr);
  if (!tr) {
    el.innerHTML = '列車情報 <span class="hint">列車をタップして選択</span>';
    return;
  }
  var onTime = delaySeconds(tr) <= 0;
  var effDir = tr.pendingFlipAt !== null && tr.newDir ? tr.newDir : tr.dir;
  // 次駅（停車中はその次の駅）と、そこを通る予定の番線
  var nextTxt = "";
  var nextIdx = tr.state === "dwell" ? tr.stationIdx + effDir : tr.nextIdx;
  if (tr.pendingFlipAt !== null) {
    nextTxt = STATIONS[tr.stationIdx].name + "で折返し → " + dirName(effDir) + "・" + destName(tr) + "行き";
  } else if (nextIdx >= 0 && nextIdx <= LAST && (tr.exitIdx - nextIdx) * effDir >= 0) {
    var offs = offsets(tr);
    nextTxt = "次は" + STATIONS[nextIdx].name + " " + plannedPlatform(tr, nextIdx, effDir) + "番線・" +
      (willStop(tr, nextIdx) ? "停車" : "通過") +
      "（" + fmtHM(tr.legStart + offs[nextIdx].arr) + "予定）";
  } else if (tr.state === "dwell" && tr.stationIdx !== LAST) {
    nextTxt = STATIONS[tr.stationIdx].name + " " + plannedPlatform(tr, tr.stationIdx, effDir) + "番線・終着";
  } else {
    nextTxt = "三鷹以西へ運転中";
  }
  var stateBadge = tr.emergency ? '<span class="state-badge bad">緊急停車中・安全確認中</span>'
    : tr.failed ? '<span class="state-badge bad">故障中</span>'
    : tr.hold ? '<span class="state-badge">抑止中</span>'
    : tr.inSiding ? '<span class="state-badge">待避中</span>'
    : tr.wrongLine ? '<span class="state-badge">単線運転中</span>' : "";
  el.innerHTML =
    '<span class="train-name" style="color:' + typeOf(tr).color + '">' + esc(trainFull(tr)) + '</span>' +
    '<span class="seg">' + dirName(effDir) + '・' + esc(destName(tr)) + '行き</span>' +
    (tr.fullName && tr.origin ? '<span class="seg hide-sm">' + esc(tr.origin) + '</span>' : "") +
    '<span class="delay-badge' + (onTime ? " ontime" : "") + '">' + fmtDelay(tr) + '</span>' +
    stateBadge +
    '<span class="where">' + esc(trainWhere(tr)) + '</span>' +
    '<span class="next">' + esc(nextTxt) + '</span>' +
    '<span class="hint hide-sm">駅タップで指示／再タップで解除</span>';
}

function renderAll(force) {
  document.getElementById("clock").textContent = fmtClock(S.t);
  var btnAuto = document.getElementById("btn-auto");
  if (btnAuto) {
    btnAuto.textContent = S.auto ? "オート ON" : "オート OFF";
    btnAuto.className = "btn" + (S.auto ? " auto-on" : "");
  }
  var btnPause = document.getElementById("btn-pause");
  btnPause.textContent = S.paused ? (S.started ? "再開" : "開始") : "停止";
  btnPause.className = S.paused ? "green" : "orange";
  renderBoard();
  renderBanner();
  renderSelInfo();
  var menuDelay = document.getElementById("menu-delay");
  if (menuDelay) {
    var selTr = selectedTrain();
    if (selTr) menuDelay.textContent = fmtDelay(selTr);
  }
  if (S.log.length) {
    document.getElementById("ticker-time").textContent = fmtHM(S.log[0].t);
    document.getElementById("ticker-text").textContent = S.log[0].msg;
  }
}

/* ---------- 指令シート（画面下部に固定。スクロールなしで全項目表示） ---------- */
var menuEl = document.getElementById("menu");
function closeMenu() {
  if (S) { S.menuStation = null; S.confirmCancelId = null; }
  menuEl.classList.remove("open");
  menuEl.innerHTML = "";
}
function positionMenu() { /* 下部シート型のため位置はCSSで固定 */ }
function openMenu(stationIdx, clientX) {
  S.menuStation = stationIdx;
  S.menuClientX = clientX;
  // 指示メニューを開いても運行は止まらない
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
    var stopTypes = diaTypeOrder().filter(function (k) { return TYPES[k].stops[idx]; })
      .map(function (k) { return TYPES[k].name; }).join("・");
    var pfInfo = idx === 0 ? '<br>番線: 1・2番線（終着駅）'
      : idx === 4 ? '<br>番線: 普通列車は上り7・8番線／下り11・12番線、特急は上り7番線／下り9・10番線'
      : idx === 5 ? '<br>番線: 下り6番線・上り8番線。7番線は上下両方向に使える中線で、待避・折返しに使います。'
      : idx === LAST ? '<br>番線: 下り3・4番線／上り5・6番線（快速は3・5番線、特快・特急は4・6番線が目安）。' +
          '線路は三鷹以西へ続いており、下り列車はそのまま進み、上り列車は三鷹以西から入ってきます。折返しはしません。'
      : '';
    menuEl.innerHTML =
      '<div class="menu-head"><div class="menu-stamp">駅情報</div><div class="menu-title">' + st.name + '駅</div>' +
      '<button class="menu-close" id="menu-close" type="button" aria-label="閉じる">✕</button></div>' +
      '<div class="menu-sub">停車種別: ' + stopTypes + pfInfo +
      (idx === 4 || idx === 5 ? '<br>この駅では折返し・待避ができます。'
        : idx === 0 ? '<br>終着駅のため待避・折返しはありません。入線番線は列車を選んでから指定できます。'
        : '<br>この駅では折返し・待避はできません（新宿・中野のみ）。') +
      '<br>先に列車をタップして選択してから駅をタップすると、その駅での指示メニューが開きます。</div>' +
      '<p class="menu-note">メニューを開いている間も運行は続いています。</p>';
    document.getElementById("menu-close").addEventListener("click", function () { closeMenu(); renderAll(true); });
    positionMenu();
    return;
  }

  var type = typeOf(tr);
  var rel = stationRelation(tr, idx);
  var p = peekPlan(tr, idx) || { hold: false, skip: false, extra: 0, turnback: false, siding: false, platform: null };
  var isTerminalSt = (idx === 0 || idx === LAST);
  var flipping = tr.pendingFlipAt !== null;
  var stopsHere = type.stops[idx];
  var delayTxt = '<span class="late" id="menu-delay">' + fmtDelay(tr) + '</span>';
  var pfTxt = isPlatformStation(idx)
    ? '　' + st.name + plannedPlatform(tr, idx, tr.dir) + '番線' + (isLimited(tr) ? '（特急）' : '') : '';
  var html =
    '<div class="menu-head"><div class="menu-stamp">指令</div>' +
    '<div class="menu-title"><span class="train-chip" style="border-color:' + type.color + ';color:' + type.color + '">' +
    trainShort(tr) + '</span>' + st.name + '駅での指示</div>' +
    '<button class="menu-close" id="menu-close" type="button" aria-label="閉じる">✕</button></div>' +
    '<div class="menu-sub">' +
    '<span class="info-chip">' + esc(trainFull(tr)) + '</span>' +
    '<span class="info-chip">' + dirName(tr.dir) + '・' + esc(destName(tr)) + '行き</span>' +
    '<span class="info-chip">' + delayTxt + '</span>' +
    (pfTxt ? '<span class="info-chip">' + pfTxt.trim() + '</span>' : '') +
    '<span class="info-chip">乗客 ' + Math.round(tr.onboard) + '人</span>' +
    '<span class="info-chip">' + (stopsHere ? "停車駅" : "通過駅") + '</span>' +
    '<span class="info-chip">現在: ' + esc(trainWhere(tr)) + '（' + esc(tr.status) + '）</span>' +
    (tr.emergency ? '<span class="info-chip warn">緊急停車中・安全確認が終わるまで発車できません</span>' : '') +
    '</div>';

  if (rel === "past") {
    html += '<p class="menu-sub">この列車は' + st.name + '駅を既に通過しています。これから停車・通過する駅を選んでください。</p>';
  } else {
    if (isPlatformStation(idx)) {
      var allowedPf = allowedPlatforms(tr, idx);
      var pfDesc = idx === 0
        ? (tr.dir > 0 ? "始発駅。発車する番線" : "終着駅。入線する番線")
        : idx === 5
          ? (tr.dir > 0 ? "下りは6番線。7番線は上下共用（待避・折返し用）"
                        : "上りは8番線。7番線は上下共用（待避・折返し用）")
          : idx === LAST
            ? (tr.dir > 0 ? "下りは3・4番線（快速は3、特快・特急は4が目安）。折返しはせず三鷹以西へ進みます"
                          : "上りは5・6番線（快速は5、特快・特急は6が目安）")
            : isLimited(tr)
              ? (tr.dir > 0 ? "特急は9・10番線" : "特急は7番線")
              : (tr.dir > 0 ? "普通列車は11・12番線のみ（9・10番線は特急ホーム）"
                            : "普通列車は7・8番線のみ（9・10番線は特急ホーム）");
      html += '<div class="platform-row"><span class="mi-icon">番</span><span class="pf-label">入線番線' +
        '<span class="desc">' + (rel === "current" ? "入線済みのため変更できません" : pfDesc) + '</span></span>';
      allowedPf.forEach(function (pf) {
        var occ = platformOccupant(idx, pf, tr.id);
        var approaching = !occ && S.trains.some(function (o) {
          return o.id !== tr.id && o.state === "run" && o.nextIdx === idx && platformAt(o, idx) === pf;
        });
        var stateTxt = occ ? "使用中 " + trainShort(occ) : approaching ? "接近中" : "空き";
        html += '<button class="pf-btn' + (plannedPlatform(tr, idx, tr.dir) === pf ? " sel" : "") +
          (occ ? " occupied" : "") + '" type="button" data-pf="' + pf + '"' +
          (rel === "current" ? " disabled" : "") + '>' + pf + '番線<small>' + stateTxt + '</small></button>';
      });
      html += '</div>';
    }
    html += '<div class="menu-grid">';
    var holdOn = rel === "current" ? tr.hold : p.hold;
    var holdDisabled = idx === 0 && tr.dir < 0;
    html += '<button class="menu-item" id="m-hold" type="button"' + (holdDisabled ? " disabled" : "") + '><span class="mi-icon">止</span><span class="grow">抑止' +
      '<span class="desc">' + (holdDisabled ? "終着駅のため抑止なし"
        : rel === "current" ? "この駅で発車を見合わせる"
        : stopsHere ? "着いたら発車を見合わせる" : "臨時停車して発車を見合わせる") + '</span></span>' +
      badgeHtml(holdOn ? (rel === "current" ? "抑止中" : "予約中") : "", holdOn ? (rel === "current" ? "on" : "plan") : "") + '</button>';

    var skipDisabled = rel === "current" || flipping || !stopsHere || idx === 0 || !!tr.emergency;
    html += '<button class="menu-item" id="m-skip" type="button"' + (skipDisabled ? " disabled" : "") + '><span class="mi-icon">通</span><span class="grow">臨時通過' +
      '<span class="desc">' + (idx === 0 ? "終着駅のため通過できません"
        : !stopsHere ? type.name + "の通過駅です"
        : rel === "current" ? "停車中のため通過できません" : "停まらず通過して遅れを取り戻す") + '</span></span>' +
      badgeHtml(p.skip ? "予約中" : "", "plan") + '</button>';

    var sidingOn = rel === "current" ? tr.inSiding : p.siding;
    var sidingDisabled = !st.turnback || flipping || !!tr.emergency;
    html += '<button class="menu-item" id="m-siding" type="button"' + (sidingDisabled ? " disabled" : "") + '><span class="mi-icon">避</span><span class="grow">待避させる…' +
      '<span class="desc">' + (idx === 0 ? "終着駅のため待避なし"
        : idx === 5 ? "7番線（上下共用）に入り後続を先に行かせる"
        : st.turnback ? "待避線に入り後続を先に行かせる" : "待避線なし（新宿・中野のみ）") + '</span></span>' +
      badgeHtml(sidingOn ? (rel === "current" ? "待避中" : "予約中") : "", sidingOn ? (rel === "current" ? "on" : "plan") : "") + '</button>';

    var turnDisabled = !st.turnback || idx === 0 || flipping || tr.failed || !!tr.emergency;
    html += '<button class="menu-item" id="m-turn" type="button"' + (turnDisabled ? " disabled" : "") + '><span class="mi-icon">返</span><span class="grow">打ち切り（折返し）' +
      '<span class="desc">' + (tr.emergency ? "緊急停車中は折返しできません"
        : tr.failed ? "車両故障中は折返しできません"
        : st.turnback && idx !== 0
          ? (idx === 5 ? "7番線で" : "") + dirName(-tr.dir) + "（" + flipDest(tr) + "行き）に変更。乗客は降車"
          : idx === 0 ? "終着駅のため折返しなし"
          : "折返し不可（新宿・中野のみ）") + '</span></span>' +
      badgeHtml(p.turnback ? "予約中" : "", "plan") + '</button>';

    var extraDisabled = idx === 0 && tr.dir < 0;
    html += '<div class="enpatsu"><span class="mi-icon">延</span><span class="grow">延発<span class="desc">' +
      (extraDisabled ? "終着駅のため延発なし" : "発車時刻を遅らせる") + '</span></span>' +
      '<button id="m-extra-minus" type="button" aria-label="延発を減らす"' + (extraDisabled ? " disabled" : "") + '>−</button>' +
      '<span class="val">' + (p.extra > 0 ? p.extra + "分" : "なし") + '</span>' +
      '<button id="m-extra-plus" type="button" aria-label="延発を増やす"' + (extraDisabled ? " disabled" : "") + '>＋</button></div>';

    if (rel === "current" && !flipping) {
      var confirming = S.confirmCancelId === tr.id;
      html += '<button class="menu-item danger wide' + (confirming ? " confirm" : "") + '" id="m-cancel" type="button"><span class="mi-icon">休</span><span class="grow">' +
        (confirming ? "本当に運休する" : "運休") +
        '<span class="desc">列車を消して線路を空ける</span></span></button>';
    }
    html += '</div>';
  }
  html += '<p class="menu-note">メニューを開いている間も運行は続いています。列車を再タップ、または他の場所をタップすると選択を解除できます。</p>';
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
  Array.prototype.forEach.call(menuEl.querySelectorAll("[data-pf]"), function (b) {
    b.addEventListener("click", function () { menuSetPlatform(tr, idx, Number(b.getAttribute("data-pf"))); });
  });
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

function deselectTrain() {
  S.selectedId = null;
  S.confirmCancelId = null;
  closeMenu();
  renderAll(true);
}
function tapTrain(id) {
  if (S.selectedId === id) { deselectTrain(); return; } // 再タップで選択解除
  S.selectedId = id;
  S.confirmCancelId = null;
  closeMenu();
  renderAll(true);
}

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
    tapTrain(Number(trainG.getAttribute("data-train")));
    return;
  }
  var stationG = el.closest("[data-station]");
  if (stationG) {
    openMenu(Number(stationG.getAttribute("data-station")), e.clientX);
    return;
  }
  deselectTrain(); // 列車・駅以外の場所をタップで選択解除
});
/* 配線図の外（バーなどの背景）をタップしても選択解除。
   ボタンやメニュー・モーダルの操作では解除しない */
document.addEventListener("click", function (e) {
  if (!S || S.selectedId === null) return;
  var t = e.target;
  if (!t || !t.closest) return;
  if (t.closest("#menu, #overlay, #rotate, #home, button, [data-train], [data-station]")) return;
  deselectTrain();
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

var randomPref = false;
function helpHtml(isStart) {
  function tag(k) {
    var t = TYPES[k];
    return '<span class="type-tag" style="border-color:' + t.color + ';color:' + t.color + '">' + t.short + '</span> ' + t.name;
  }
  var dia = DIAS[S.dia];
  return '<h2>' + (isStart ? "配線指令室 中央線 東京〜三鷹編" : "凡例・遊び方") + '</h2>' +
    '<p>あなたは配線指令室の指令員です。東京〜三鷹間を走る列車に指示を出し、' +
    '次々に起こるトラブルに対応してダイヤを守ってください。配線図は<b>横にスクロール</b>（ドラッグ／スワイプ）でき、' +
    '「全体を見る」で全区間表示に切り替わります。スマホは横向きがおすすめです。</p>' +
    '<p>現在は<b>' + dia.label + '（' + dia.range + '）</b>で運転しています（平日の公開時刻表を参照）。' +
    '<b>ダイヤの変更はホーム画面からのみ</b>できます。変えるときは「⌂ ホーム」に戻ってください。</p>' +
    '<ul>' +
    '<li>' + tag("rapid") + ': 全駅停車。行き先は高尾・青梅・豊田・武蔵小金井など列車ごとに違います</li>' +
    '<li>' + tag("chuo") + '・' + tag("ome") + ': 中野の次は三鷹（荻窪・吉祥寺も通過）。昼と夜に走ります</li>' +
    '<li>' + tag("tsukin") + ': 夕方〜夜の下りのみ。荻窪・吉祥寺にも停車します</li>' +
    '<li>' + tag("commuter") + ': 朝の上りのみ。三鷹・中野も通過して新宿までノンストップ</li>' +
    '<li>' + tag("azusa") + '・' + tag("kaiji") + ': 新宿・東京のみ停車。朝と昼は新宿始発／新宿終着、夕方以降は東京発着が増えます</li>' +
    '</ul>' +
    '<p>速い列車は快速に追いつきます。快速を<b>中野などで待避</b>させて先に行かせるか、そのまま詰まらせるかは指令次第です。' +
    '駅名の下のチップが、その駅に停まる種別です。列車の数字は発車時刻です（例: 快734＝東京7:34発、特急は号数）。</p>' +
    '<ul>' +
    '<li><b>指示の出し方</b>: 列車をタップして選択 → 駅をタップすると、画面下部に指令シートが開きます。<b>シートを開いても運行は止まりません</b></li>' +
    '<li><b>選択解除</b>: 選択中の列車をもう一度タップ、または列車・駅・メニュー以外の場所をタップ</li>' +
    '<li><b>選択中の表示</b>: 列車を選ぶと、画面下部は指令記録の代わりにその列車の情報（種別・行き先・遅延秒数・現在位置・次駅）だけが大きく表示されます。選択を解除すると指令記録に戻ります</li>' +
    '<li><b>走行経路と予定番線</b>: 列車を選ぶと、配線盤の線路自体にその列車の進路が種別色で色付けされ（通過済みは薄く、これから進む区間は太く矢印付き）、各駅に通る予定の番線も表示されます</li>' +
    '<li><b>緊急停車</b>: トラブルが発生すると付近の列車は直ちに緊急停車し、安全確認が終わる（復旧する）まで停車を続けます。緊急停車中は発車指示を出しても動きません</li>' +
    '<li><b>オート運転整理</b>: 上部の「オート ON/OFF」で切り替えます。ONのときはトラブル発生時に状況に応じて自動で抑止・折返し・待避・番線指定・単線運転を行い、指令記録に内容を表示します。手動指示はいつでも上書きできます</li>' +
    '<li><b>抑止</b>: 駅で発車を見合わせ、間隔を調整する</li>' +
    '<li><b>臨時通過</b>: 停車駅に停まらず通過して遅れを取り戻す</li>' +
    '<li><b>延発</b>: 発車時刻を1分単位で遅らせる</li>' +
    '<li><b>待避</b>: 待避線に入って後続列車を先に行かせる（新宿・中野のみ。中野では上下共用の7番線を使います。東京は終着駅のため待避なし）</li>' +
    '<li><b>入線番線</b>: 東京・新宿・中野・三鷹では、列車→駅のメニューで入線する番線を選べます。選択した番線へ進路が引かれ、使用中なら手前で待ちます</li>' +
    '<li><b>打ち切り（折返し）</b>: 方向を変えて対向方面の列車として使う（新宿・中野のみ。中野では7番線で折り返します）</li>' +
    '<li><b>単線運転</b>: 信号故障・車両故障の区間を対向線で徐行させる。対向列車は待たされます</li>' +
    '</ul>' +
    '<p><b>三鷹では折返ししません。</b>線路は三鷹以西へ続いており、下り列車は三鷹を出てそのまま画面外へ進み、' +
    '上り列車は三鷹以西から時刻表どおり入ってきます。東京は車止めのある終着駅です。</p>' +
    '<p><b>番線</b>: 東京は1・2番線。新宿の普通列車（快速・中央特快・青梅特快・通勤快速など）は上り7・8番線、下り11・12番線のみで、' +
    '特急ホームには入線できません。特急あずさ・かいじは上り7番線、下り9・10番線です。' +
    '<b>中野は下り6番線・上り8番線で、7番線は上下両方向に使える中線</b>（待避・折返し用）です。' +
    '<b>三鷹は下り3・4番線、上り5・6番線</b>で、快速は副本線の3・5番線、特快・特急は本線の4・6番線が目安です（JR東日本の駅構内図に合わせています）。' +
    '列車を選ぶと各駅の予定番線が配線図に表示され、東京・新宿・中野・三鷹で番線を変更すると表示も変わります（初期割当は推定）。</p>' +
    '<p><b>トラブル</b>は6種類。東京〜三鷹間に踏切はないため、踏切のトラブルはありません。' +
    '<span style="color:#ff6a3d;font-weight:800">信号故障</span>（片方向が不通）、' +
    '<span style="color:#ff4040;font-weight:800">非常停止ボタン押下</span>（その駅の発着・通過が停止、短時間）、' +
    '<span style="color:#22d3ee;font-weight:800">ホームドア点検</span>（その駅が停止）、' +
    '<span style="color:#c084fc;font-weight:800">線路内人立ち入り</span>と' +
    '<span style="color:#c9c9c9;font-weight:800">線路内発煙</span>（上下線とも不通）、' +
    '<span style="color:#ffb020;font-weight:800">車両故障</span>（列車がその場で停止）。' +
    'いずれも付近の列車は緊急停車し、安全確認が終わるまで停車を続けます。トラブル区間は配線図上に斜線の帯で示され、復旧見込みの時刻が上部の事象カードと配線図のプレートに表示されます。</p>' +
    '<p>' +
    '<span class="legend-dot" style="background:#2e9e52"></span>進行' +
    '　<span class="legend-dot" style="background:#d8a400"></span>注意' +
    '　<span class="legend-dot" style="background:#e04040"></span>停止' +
    '　<span style="color:#ff7b7b;font-weight:800">+○分</span> 遅延</p>' +
    '<p style="color:#9a9ea8;font-size:13px">出典: JR東日本 駅時刻表（2026年12月号データ）の平日発車時刻を参照しました' +
    '（<a href="https://timetables.jreast.co.jp/2612/timetable/tt1039/1039090.html" target="_blank" rel="noopener" style="color:#a9d2ff">東京駅 下り</a>・' +
    '<a href="https://timetables.jreast.co.jp/2612/timetable/tt1463/1463030.html" target="_blank" rel="noopener" style="color:#a9d2ff">三鷹駅 上り</a>・' +
    '<a href="https://timetables.jreast.co.jp/2612/timetable/tt0866/0866060.html" target="_blank" rel="noopener" style="color:#a9d2ff">新宿駅 下り</a>・' +
    '<a href="https://timetables.jreast.co.jp/2612/timetable/tt0866/0866070.html" target="_blank" rel="noopener" style="color:#a9d2ff">新宿駅 上り</a>・' +
    '<a href="https://timetables.jreast.co.jp/2612/timetable/tt0866/0866050.html" target="_blank" rel="noopener" style="color:#a9d2ff">新宿駅 中央本線（特急下り）</a>）。' +
    '中野・三鷹の番線はJR東日本の駅構内図（' +
    '<a href="https://www.jreast.co.jp/estation/stations/1104.html" target="_blank" rel="noopener" style="color:#a9d2ff">中野駅</a>・' +
    '<a href="https://www.jreast.co.jp/estation/stations/1463.html" target="_blank" rel="noopener" style="color:#a9d2ff">三鷹駅</a>）に合わせています。' +
    '種別・行き先・発車時刻は実物に合わせていますが、秒単位の時刻・番線・特急と通勤特快の三鷹通過時刻は公開情報にないため推定です。' +
    '新宿始発の一部快速は省略し、駅間所要・停車時間はゲーム用に簡略化しています。ダイヤ改正で時刻は変わります。</p>' +
    '<div class="btnrow">' +
    '<button id="m-random-toggle" type="button">トラブル: ' + (randomPref ? "ランダム" : "通常の順番") + '（切替）</button>' +
    (isStart ? '' : '<button class="blue" id="m-close" type="button">閉じる</button>') +
    '</div>';
}
function showHelp(isStart) {
  openModal(helpHtml(isStart));
  var toggle = document.getElementById("m-random-toggle");
  if (toggle) toggle.addEventListener("click", function () {
    randomPref = !randomPref;
    showHelp(isStart);
  });
  var closeBtn = document.getElementById("m-close");
  if (closeBtn) closeBtn.addEventListener("click", closeModal);
}
function showTrainList() {
  var sorted = S.trains.slice().sort(function (a, b) {
    return a.dir !== b.dir ? b.dir - a.dir : a.number - b.number;
  });
  var chips = sorted.map(function (tr) {
    var where = trainWhere(tr);
    var extra = "";
    if (delaySeconds(tr) > 0) extra += ' <span class="late">' + fmtDelayShort(tr) + '</span>';
    if (tr.emergency) extra += ' <span class="failed">緊急停車中</span>';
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
      tr.autoHold = false;
      Object.keys(tr.plan).forEach(function (k) { tr.plan[k].hold = false; });
      if (tr.state === "dwell" && S.t >= tr.dwellUntil) tr.dwellUntil = S.t + 0.2;
    });
    addLog("全列車の抑止を解除しました。緊急停車中の列車は安全確認が終わるまで発車できません。");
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
Array.prototype.forEach.call(document.querySelectorAll("[data-speed]"), function (b) {
  b.addEventListener("click", function () {
    S.speed = Number(b.getAttribute("data-speed"));
    Array.prototype.forEach.call(document.querySelectorAll("[data-speed]"), function (o) {
      o.classList.toggle("active", o === b);
    });
  });
});
document.getElementById("btn-restart").addEventListener("click", function () {
  reset(S.dia, S.randomMode);
  S.started = true; S.paused = false;
  closeModal();
  renderAll(true);
});
document.getElementById("btn-help").addEventListener("click", function () { showHelp(false); });

/* ---------- ホーム画面 ---------- */
var homeEl = document.getElementById("home");
var homeDia = "morning";
function syncHome() {
  Array.prototype.forEach.call(homeEl.querySelectorAll("[data-home-dia]"), function (b) {
    b.classList.toggle("sel", b.getAttribute("data-home-dia") === homeDia);
  });
  var resume = document.getElementById("home-resume");
  var startBtn = document.getElementById("home-start");
  if (S && S.started && homeDia === S.dia) {
    startBtn.textContent = "指令を再開する";
    resume.textContent = DIAS[S.dia].label + "（" + fmtClock(S.t) + "）で一時停止中です。そのまま再開できます。";
  } else if (S && S.started) {
    startBtn.textContent = DIAS[homeDia].label + "で指令を開始する";
    resume.textContent = "ダイヤを変えると、選んだダイヤの開始時刻から最初から始まります。";
  } else {
    startBtn.textContent = "指令を開始する";
    resume.textContent = "";
  }
}
function openHome() {
  if (S && S.started) S.paused = true;
  closeMenu();
  closeModal();
  homeDia = S ? S.dia : "morning";
  homeEl.classList.add("open");
  syncHome();
  if (S) renderAll(true);
}
function startFromHome() {
  if (!S.started || homeDia !== S.dia) reset(homeDia, randomPref);
  S.started = true;
  S.paused = false;
  homeEl.classList.remove("open");
  fitBoard(false);
  renderAll(true);
}
Array.prototype.forEach.call(homeEl.querySelectorAll("[data-home-dia]"), function (b) {
  b.addEventListener("click", function () { homeDia = b.getAttribute("data-home-dia"); syncHome(); });
});
document.getElementById("home-start").addEventListener("click", startFromHome);
document.getElementById("btn-home").addEventListener("click", openHome);
document.getElementById("btn-trains").addEventListener("click", showTrainList);
document.getElementById("btn-auto").addEventListener("click", function () {
  autoPref = !autoPref;
  S.auto = autoPref;
  if (S.auto) {
    addLog("【オート】運転整理をONにしました。トラブル時に自動で抑止・折返し・番線指定などを行います。");
    S.incidents.forEach(function (inc) { autoDispatch(inc); });
  } else {
    addLog("【オート】運転整理をOFFにしました。以後は手動指示のみで運転します。");
    releaseAutoHolds(true);
  }
  renderAll(true);
});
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
      tapTrain(Number(trainG.getAttribute("data-train")));
      return;
    }
    if (stationG) {
      e.preventDefault();
      openMenu(Number(stationG.getAttribute("data-station")), undefined);
      return;
    }
  }
  if (e.code === "Space" && S.started && !overlay.classList.contains("open") && !homeEl.classList.contains("open")) {
    e.preventDefault();
    S.paused = !S.paused;
    renderAll(true);
  }
  if (e.code === "Escape") { deselectTrain(); }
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
  var animating = S.trains.some(function (tr) { return !!tr.laneAnim; });
  if (renderAcc > 0.12 && (!S.paused || animating)) { renderAcc = 0; renderAll(false); }
}

reset("morning", false);
fitBoard(false);
scrollToStation(4, false);
syncHome();
requestAnimationFrame(loop);
</script>
</body>
</html>
