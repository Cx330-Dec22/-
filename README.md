<!DOCTYPE html>
<html lang="zh-CN">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1,viewport-fit=cover">
<meta name="theme-color" content="#F0EBE1">
<meta name="apple-mobile-web-app-capable" content="yes">
<title>人生六维 · 国风熏染</title>
<style>
:root{
  --china-red:#C32121;
  --china-red-rgb:195,33,33;
  --porcelain:#4484AC;
  --porcelain-dark:#2C5B7A;
  --porcelain-light:#E3EEF6;
  --paper:#F0EBE1;
  --paper-light:#F8F5EE;
  --paper-dark:#E4DAC8;
  --ink:#2B2622;
  --ink-soft:#6E655C;
  --line:#D3C7B3;
  --good:#3F7A5E;
  --shadow:0 6px 20px rgba(70,50,30,.09);
}
*{box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{background:var(--paper)}
body{
  margin:0 auto;max-width:560px;
  font-family:-apple-system,BlinkMacSystemFont,"PingFang SC","Microsoft YaHei",sans-serif;
  color:var(--ink);padding-bottom:98px;
  background:
    radial-gradient(ellipse at 12% -4%, rgba(195,33,33,.12), transparent 42%),
    radial-gradient(ellipse at 98% 18%, rgba(68,132,172,.13), transparent 46%),
    radial-gradient(ellipse at 20% 82%, rgba(68,132,172,.08), transparent 40%),
    radial-gradient(ellipse at 86% 96%, rgba(195,33,33,.06), transparent 38%),
    linear-gradient(180deg, #F3EEE5 0%, #F0EBE1 45%, #EDE6D9 100%);
}
.muted{color:var(--ink-soft)}
.small{font-size:12px;line-height:1.55}

.hero{
  position:relative;overflow:hidden;
  padding:22px 18px 16px;
  border-bottom:1px solid rgba(43,38,34,.12);
  background:
    radial-gradient(ellipse at 78% 8%, rgba(195,33,33,.18), transparent 48%),
    radial-gradient(ellipse at 18% 82%, rgba(68,132,172,.16), transparent 52%),
    linear-gradient(180deg, rgba(248,245,238,.86), rgba(240,235,225,.72));
}
.hero-svg{position:absolute;inset:0;width:100%;height:100%;pointer-events:none;opacity:.92}
.topbar{position:relative;z-index:2;display:flex;justify-content:space-between;align-items:flex-end}
.label{font-size:12px;color:var(--ink-soft);margin-bottom:6px;letter-spacing:.5px}
.big{
  font-size:46px;font-weight:800;line-height:1;letter-spacing:-1px;
  color:var(--ink);font-family:"Songti SC","STSong",serif;
  text-shadow:0 1px 0 rgba(255,255,255,.5);
}
.big small{font-size:13px;color:var(--ink-soft);font-weight:500;margin-left:5px;font-family:inherit;text-shadow:none}
.badge{
  font-size:12px;padding:5px 11px;border-radius:999px;
  background:linear-gradient(135deg, rgba(var(--china-red-rgb),.16), rgba(var(--china-red-rgb),.06));
  color:var(--china-red);border:1px solid rgba(var(--china-red-rgb),.32);font-weight:600;
  box-shadow:inset 0 1px 0 rgba(255,255,255,.4);
}
.seal{
  display:inline-block;margin-left:6px;padding:1px 5px;
  border:1.5px solid var(--china-red);color:var(--china-red);
  background:linear-gradient(135deg, rgba(var(--china-red-rgb),.08), transparent);
  font-size:10px;border-radius:3px;vertical-align:middle;
  font-family:"Songti SC",serif;transform:rotate(-3deg);
}

.scroll-card{
  background:
    radial-gradient(circle at 88% 8%, rgba(68,132,172,.09), transparent 42%),
    radial-gradient(circle at 8% 92%, rgba(195,33,33,.06), transparent 46%),
    linear-gradient(150deg, #FAF7F1 0%, #F4EFE5 55%, #F8F5EE 100%);
  border:1px solid var(--line);border-radius:14px;
  margin:0 16px 12px;padding:12px 12px 10px;
  box-shadow:var(--shadow);position:relative;
}
.scroll-card::before,.scroll-card::after{
  content:"";position:absolute;top:8px;bottom:8px;width:5px;
  background:linear-gradient(180deg,#D5C5A8,#9A876B,#D5C5A8);
  border-radius:3px;box-shadow:inset 0 0 2px rgba(0,0,0,.18);
}
.scroll-card::before{left:-3px}
.scroll-card::after{right:-3px}
.summary-text{
  font-size:13px;color:var(--ink);line-height:1.6;
  padding:4px 10px 2px;text-align:center;
  font-family:"Songti SC","STSong",serif;letter-spacing:.3px;
}
.radar-wrap{padding:2px 4px 0}
.radar-svg{width:100%;height:auto;display:block}

.dims{padding:0 16px;display:flex;flex-direction:column;gap:10px}
.dim-card{
  background:
    radial-gradient(circle at 100% 0%, rgba(68,132,172,.08), transparent 45%),
    radial-gradient(circle at 0% 100%, rgba(195,33,33,.05), transparent 45%),
    linear-gradient(145deg, #FAF7F1, #F3EDE2);
  border:1px solid var(--line);border-radius:14px;padding:13px 14px;
  box-shadow:var(--shadow);
}
.dim-head{display:flex;justify-content:space-between;align-items:center;margin-bottom:9px}
.dim-left{display:flex;align-items:center;gap:9px}
.dim-glyph{
  width:30px;height:30px;border-radius:6px;
  display:flex;align-items:center;justify-content:center;
  font-family:"Songti SC","STSong",serif;font-weight:700;font-size:16px;
  border:1.5px solid currentColor;
  background:linear-gradient(135deg, rgba(255,255,255,.65), rgba(255,255,255,.15));
  box-shadow:inset 0 0 6px currentColor;
}
.dim-name{font-size:15px;font-weight:600;font-family:"Songti SC","STSong",serif}
.dim-score{font-size:24px;font-weight:800;font-family:"Songti SC",serif}

.ink-bar{
  position:relative;height:11px;border-radius:999px;
  background:
    repeating-linear-gradient(90deg, rgba(43,38,34,.05) 0 6px, rgba(43,38,34,.015) 6px 12px),
    linear-gradient(180deg, #E8DFD0, #DFD4C2);
  border:1px solid rgba(43,38,34,.16);overflow:visible;
  box-shadow:inset 0 1px 3px rgba(43,38,34,.10);
}
.ink-fill{
  height:100%;border-radius:999px;position:relative;transition:width .45s ease;
  box-shadow:inset 0 1px 2px rgba(255,255,255,.4), 0 1px 4px rgba(43,38,34,.18);
}
.ink-fill::before{
  content:"";position:absolute;inset:1px 3px auto 3px;height:35%;
  background:linear-gradient(90deg, rgba(255,255,255,.38), rgba(255,255,255,.05));
  border-radius:999px;
}
.ink-fill::after{
  content:"";position:absolute;right:-4px;top:50%;
  width:11px;height:11px;border-radius:50%;
  transform:translateY(-50%);background:currentColor;
  border:2px solid var(--paper-light);
  box-shadow:0 0 0 1px rgba(43,38,34,.16), 0 0 8px currentColor;
}
.dim-meta{font-size:12px;color:var(--ink-soft);margin-top:9px;line-height:1.5}
.up{color:var(--porcelain-dark);font-weight:700}
.down{color:var(--china-red);font-weight:700}
.danger{color:var(--china-red);font-weight:700}

.hint{font-size:12px;color:var(--ink-soft);padding:0 18px 10px;line-height:1.6}
.task-group{
  background:
    radial-gradient(circle at 100% 0%, rgba(68,132,172,.07), transparent 42%),
    linear-gradient(150deg, #FAF7F1, #F3EDE2);
  border:1px solid var(--line);border-radius:14px;
  padding:13px 14px;margin:0 16px 10px;box-shadow:var(--shadow);
}
.group-head{
  display:flex;justify-content:space-between;align-items:center;
  font-size:14px;margin-bottom:8px;font-weight:600;
  font-family:"Songti SC","STSong",serif;
}
.group-left{display:flex;align-items:center;gap:7px}
.group-glyph{
  width:22px;height:22px;border-radius:5px;border:1.4px solid currentColor;
  display:inline-flex;align-items:center;justify-content:center;font-size:13px;
  background:linear-gradient(135deg, rgba(255,255,255,.5), transparent);
}
.task{
  display:flex;align-items:flex-start;gap:10px;
  padding:10px 0;border-top:1px dashed rgba(43,38,34,.16);
}
.task:first-of-type{border-top:none}
.task.done .task-title{text-decoration:line-through;color:var(--ink-soft)}
.check{
  width:26px;height:26px;border-radius:6px;
  border:2px solid var(--ink-soft);background:rgba(255,255,255,.35);
  color:#fff;font-size:12px;flex-shrink:0;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  font-family:"Songti SC",serif;font-weight:700;transform:rotate(-2deg);
  transition:all .18s;
}
.task.done .check{
  background:linear-gradient(135deg, #D23535, var(--china-red));
  border-color:var(--china-red);
  box-shadow:0 0 0 2px rgba(var(--china-red-rgb),.15);
}
.task-body{flex:1;min-width:0}
.task-title{font-size:14px;word-break:break-word;line-height:1.45;font-weight:500}
.task-meta{font-size:12px;color:var(--ink-soft);margin-top:3px;word-break:break-word}
.chip{
  display:inline-block;padding:1px 6px;border-radius:4px;font-size:11px;
  margin-right:4px;border:1px solid currentColor;vertical-align:middle;
}
.chip-small{color:var(--porcelain-dark);background:linear-gradient(135deg, rgba(68,132,172,.14), rgba(68,132,172,.04))}
.chip-medium{color:#9A632B;background:linear-gradient(135deg, rgba(181,120,58,.16), rgba(181,120,58,.04))}
.chip-large{color:var(--china-red);background:linear-gradient(135deg, rgba(195,33,33,.14), rgba(195,33,33,.04))}
.chip-split{color:var(--porcelain-dark);background:linear-gradient(135deg, rgba(68,132,172,.12), transparent)}
.del{background:none;border:none;color:var(--ink-soft);font-size:21px;cursor:pointer;padding:0 4px;line-height:1}
.add-btn{
  width:100%;margin-top:10px;padding:9px;
  background:linear-gradient(135deg, rgba(68,132,172,.10), rgba(68,132,172,.03));
  border:1px dashed var(--porcelain);border-radius:10px;
  color:var(--porcelain-dark);font-size:13px;cursor:pointer;
  font-family:"Songti SC",serif;
}
.empty{font-size:13px;color:var(--ink-soft);padding:8px 0}
.empty.big{text-align:center;padding:60px 20px;line-height:1.9;font-size:14px}

.sub-wrap{
  margin-top:4px;padding:8px 10px 6px 10px;
  border-left:2px solid rgba(68,132,172,.35);
  background:linear-gradient(90deg, rgba(68,132,172,.06), transparent 82%);
  border-radius:0 8px 8px 0;
}
.sub-progress{display:flex;align-items:center;gap:8px;font-size:11px;color:var(--ink-soft);margin-bottom:6px}
.sub-progress .bar-track{flex:1;height:4px;border-radius:999px;background:var(--paper-dark);overflow:hidden}
.sub-progress .bar-now{height:100%;border-radius:999px;transition:width .3s ease}
.sub-item{display:flex;align-items:center;gap:8px;padding:5px 0}
.sub-item + .sub-item{border-top:1px dotted rgba(43,38,34,.12)}
.sub-check{
  width:20px;height:20px;border-radius:5px;
  border:1.6px solid var(--ink-soft);background:rgba(255,255,255,.4);
  color:#fff;font-size:10px;flex-shrink:0;cursor:pointer;
  display:flex;align-items:center;justify-content:center;
  font-family:"Songti SC",serif;font-weight:700;
}
.sub-item.done .sub-check{
  background:linear-gradient(135deg, #D23535, var(--china-red));
  border-color:var(--china-red);
}
.sub-item.done .sub-title{text-decoration:line-through;color:var(--ink-soft)}
.sub-title{flex:1;font-size:13px;line-height:1.4;word-break:break-word}
.sub-pts{font-size:11px;color:var(--ink-soft);flex-shrink:0}

.history-list{padding-bottom:10px}
.history-card{
  background:
    radial-gradient(circle at 92% 0%, rgba(68,132,172,.08), transparent 42%),
    linear-gradient(150deg, #FAF7F1, #F3EDE2);
  border:1px solid var(--line);border-radius:14px;padding:14px;margin:0 16px 11px;
  box-shadow:var(--shadow);position:relative;
}
.h-head{
  display:flex;justify-content:space-between;align-items:center;
  font-weight:700;margin-bottom:10px;font-size:15px;font-family:"Songti SC",serif;
}
.h-total{
  font-size:22px;color:var(--porcelain-dark);
  border:1.5px solid var(--porcelain);padding:1px 8px;border-radius:5px;
  background:linear-gradient(135deg, rgba(68,132,172,.12), transparent);
}
.h-dim{display:flex;align-items:center;gap:8px;font-size:12px;margin-top:8px}
.h-dim-name{width:34px;color:var(--ink-soft);flex-shrink:0;font-family:"Songti SC",serif}
.bamboo-bar{
  flex:1;height:7px;border-radius:3px;overflow:hidden;
  background:
    repeating-linear-gradient(90deg, rgba(43,38,34,.08) 0 10px, transparent 10px 13px),
    linear-gradient(180deg, #E8DFD0, #DFD4C2);
  border:1px solid rgba(43,38,34,.14);
}
.bamboo-fill{height:100%;border-radius:2px;transition:width .35s ease}
.h-dim-v{width:28px;text-align:right;flex-shrink:0;font-weight:700}

.card{
  background:
    radial-gradient(circle at 100% 0%, rgba(68,132,172,.07), transparent 42%),
    linear-gradient(150deg, #FAF7F1, #F3EDE2);
  border:1px solid var(--line);border-radius:14px;padding:16px;margin:0 16px 11px;box-shadow:var(--shadow);
}
.card h3{margin:0 0 12px;font-size:15px;font-family:"Songti SC",serif;padding-left:9px;border-left:3px solid var(--china-red)}
.row{display:flex;justify-content:space-between;align-items:center;padding:7px 0;font-size:14px;gap:10px}
.row input{
  width:72px;background:var(--paper);border:1px solid var(--line);
  color:var(--ink);border-radius:8px;padding:6px 8px;font-size:14px;text-align:center;outline:none;
}
.row input:focus{border-color:var(--porcelain)}
.btn{
  width:100%;padding:10px;border-radius:10px;
  background:linear-gradient(135deg, #FAF7F1, #EEE7DA);
  border:1px solid var(--line);color:var(--ink);font-size:14px;margin-top:9px;cursor:pointer;
  font-family:"Songti SC",serif;
}
.btn.primary{
  background:linear-gradient(135deg, #5A9AC2 0%, #4484AC 55%, #2C5B7A 100%);
  color:#fff;border-color:var(--porcelain);font-weight:600;
  box-shadow:0 3px 10px rgba(68,132,172,.28);
}
.btn.danger{color:var(--china-red);border-color:rgba(var(--china-red-rgb),.4)}

.tabbar{
  position:fixed;bottom:0;left:0;right:0;display:flex;
  background:linear-gradient(180deg, rgba(250,247,241,.95), rgba(240,235,225,.98));
  backdrop-filter:blur(12px);border-top:1px solid var(--line);
  padding:6px 0 calc(6px + env(safe-area-inset-bottom));
  max-width:560px;margin:0 auto;box-shadow:0 -4px 18px rgba(70,50,30,.08);
}
.tabbar button{
  flex:1;background:none;border:none;color:var(--ink-soft);
  padding:4px 0;cursor:pointer;display:flex;flex-direction:column;gap:2px;align-items:center;
}
.tab-glyph{
  width:28px;height:28px;border-radius:6px;border:1.5px solid currentColor;
  display:flex;align-items:center;justify-content:center;
  font-family:"Songti SC","STSong",serif;font-size:15px;font-weight:700;
}
.tabbar button span{font-size:10px}
.tabbar button.active{color:var(--china-red)}
.tabbar button.active .tab-glyph{
  background:linear-gradient(135deg, rgba(var(--china-red-rgb),.16), rgba(var(--china-red-rgb),.04));
}

.modal{
  position:fixed;inset:0;background:rgba(43,38,34,.48);
  display:flex;align-items:center;justify-content:center;padding:16px;z-index:100;
}
.modal.hidden{display:none}
.modal-box{
  background:
    radial-gradient(circle at 100% 0%, rgba(68,132,172,.10), transparent 42%),
    linear-gradient(155deg, #FAF7F1, #F3EDE2);
  border:1px solid var(--line);border-radius:16px;padding:18px;width:100%;max-width:440px;
  max-height:88vh;overflow-y:auto;box-shadow:0 18px 50px rgba(30,20,10,.26);
}
.modal-box h3{
  margin:0 0 6px;font-size:17px;font-family:"Songti SC",serif;
  color:var(--ink);padding-left:9px;border-left:3px solid var(--china-red);
}
.modal-box input{
  width:100%;margin-top:10px;padding:10px 11px;border-radius:10px;
  background:rgba(240,235,225,.85);border:1px solid var(--line);
  color:var(--ink);font-size:14px;outline:none;
}
.modal-box input:focus{border-color:var(--porcelain)}
.diff-row{display:flex;gap:8px;margin-top:10px}
.diff-btn{
  flex:1;padding:9px;border-radius:10px;
  background:linear-gradient(135deg, rgba(250,247,241,.9), rgba(238,231,218,.9));
  border:1px solid var(--line);color:var(--ink-soft);font-size:13px;cursor:pointer;
  font-family:"Songti SC",serif;
}
.diff-btn.active{
  background:linear-gradient(135deg, #5A9AC2, #4484AC 60%, #2C5B7A);
  color:#fff;border-color:var(--porcelain);font-weight:600;
}
.sub-head{
  display:flex;justify-content:space-between;align-items:center;
  margin-top:12px;font-size:13px;color:var(--ink);font-family:"Songti SC",serif;
}
.mini-btn{
  padding:4px 10px;border-radius:999px;font-size:12px;
  border:1px solid var(--porcelain);color:var(--porcelain-dark);
  background:linear-gradient(135deg, rgba(68,132,172,.14), rgba(68,132,172,.04));
  cursor:pointer;
}
.sub-list{margin-top:8px;display:flex;flex-direction:column;gap:7px}
.sub-row{
  display:flex;align-items:center;gap:6px;
  background:rgba(240,235,225,.65);
  border:1px solid rgba(43,38,34,.12);border-radius:9px;padding:6px 7px;
}
.sub-row input{
  margin-top:0;padding:7px 8px;font-size:13px;flex:1;min-width:0;
  background:rgba(255,255,255,.45);
}
.sub-pt-btn{
  width:38px;padding:6px 0;border-radius:7px;font-size:12px;
  border:1px solid var(--line);background:rgba(255,255,255,.5);
  color:var(--ink-soft);cursor:pointer;flex-shrink:0;
}
.sub-pt-btn.two{
  border-color:#9A632B;color:#9A632B;
  background:linear-gradient(135deg, rgba(181,120,58,.18), rgba(181,120,58,.05));
  font-weight:700;
}
.sub-rm{
  width:24px;height:24px;border:none;background:none;
  color:var(--ink-soft);font-size:17px;cursor:pointer;flex-shrink:0;
}
.sub-hint{margin-top:6px;color:var(--ink-soft)}
.modal-actions{display:flex;gap:8px;margin-top:15px}
.modal-actions .btn{margin-top:0}

.toast{
  position:fixed;left:50%;top:22px;bottom:auto;
  transform:translateX(-50%) translateY(-10px);
  background:linear-gradient(135deg, #3A332E, var(--ink));
  color:var(--paper-light);
  padding:10px 16px;border-radius:999px;font-size:13px;
  opacity:0;transition:all .25s;pointer-events:none;z-index:300;
  white-space:nowrap;box-shadow:0 8px 22px rgba(0,0,0,.24);
}
.toast.show{opacity:1;transform:translateX(-50%) translateY(0)}
</style>
</head>
<body>

<header class="hero">
  <svg class="hero-svg" viewBox="0 0 560 180" preserveAspectRatio="none" aria-hidden="true">
    <defs>
      <radialGradient id="redCloud" cx="78%" cy="10%" r="75%">
        <stop offset="0%" stop-color="#C32121" stop-opacity=".34"/>
        <stop offset="55%" stop-color="#C32121" stop-opacity=".14"/>
        <stop offset="100%" stop-color="#C32121" stop-opacity="0"/>
      </radialGradient>
      <linearGradient id="blueMtn" x1="0" y1="0" x2="0" y2="1">
        <stop offset="0%" stop-color="#4484AC" stop-opacity=".34"/>
        <stop offset="100%" stop-color="#4484AC" stop-opacity=".03"/>
      </linearGradient>
      <linearGradient id="mist" x1="0" y1="0" x2="1" y2="0">
        <stop offset="0%" stop-color="#F8F5EE" stop-opacity="0"/>
        <stop offset="45%" stop-color="#F8F5EE" stop-opacity=".55"/>
        <stop offset="100%" stop-color="#F8F5EE" stop-opacity="0"/>
      </linearGradient>
    </defs>
    <rect x="0" y="0" width="560" height="180" fill="url(#redCloud)"/>
    <path d="M0,150 C60,106 118,118 178,136 C238,88 308,86 372,124 C430,92 500,104 560,138 L560,180 L0,180 Z" fill="url(#blueMtn)"/>
    <ellipse cx="280" cy="142" rx="280" ry="20" fill="url(#mist)"/>
    <path d="M0,165 C90,142 170,150 260,160 C360,146 460,143 560,160 L560,180 L0,180 Z" fill="#4484AC" opacity=".12"/>
    <g fill="none" stroke="#2B2622" stroke-width="1.4" opacity=".58" stroke-linecap="round">
      <path d="M92,46 Q100,37 106,45 Q112,35 123,42"/>
      <path d="M126,34 Q133,26 138,33 Q144,25 152,31"/>
    </g>
    <circle cx="86" cy="86" r="14" fill="none" stroke="#C32121" stroke-width="1.2" opacity=".26"/>
  </svg>
  <div class="topbar">
    <div>
      <div class="label">人生六维<span class="seal">修己</span> · <span id="monthLabel"></span></div>
      <div class="big"><span id="totalScore">--</span><small>/ 100</small></div>
    </div>
    <div class="badge" id="shrinkBadge">本月缩水 -3</div>
  </div>
</header>

<main id="view"></main>

<nav class="tabbar">
  <button type="button" data-tab="home" class="active"><span class="tab-glyph">览</span><span>概览</span></button>
  <button type="button" data-tab="tasks"><span class="tab-glyph">办</span><span>待办</span></button>
  <button type="button" data-tab="history"><span class="tab-glyph">史</span><span>历史</span></button>
  <button type="button" data-tab="settings"><span class="tab-glyph">设</span><span>设置</span></button>
</nav>

<div id="modal" class="modal hidden">
  <div class="modal-box">
    <h3>添置月课</h3>
    <div id="modalDim" class="muted small"></div>
    <input id="taskTitle" placeholder="事项名称，例如：每周快走 2 次">

    <div class="diff-row">
      <button type="button" class="diff-btn active" data-diff="small">小 +1</button>
      <button type="button" class="diff-btn" data-diff="medium">中 +2</button>
      <button type="button" class="diff-btn" data-diff="large">大 +3</button>
    </div>

    <div class="sub-head">
      <span>拆分为小事件（可选）</span>
      <button id="splitBtn" class="mini-btn" type="button">按分值拆分</button>
    </div>
    <div id="subList" class="sub-list"></div>
    <div id="subHint" class="muted small sub-hint">不拆分则整件事一次计分；拆分后按小事件逐项计分，单件上限仍为 3 分。</div>

    <input id="taskEvidence" placeholder="完成证据（可选）">
    <div class="modal-actions">
      <button type="button" id="cancelAdd" class="btn">取消</button>
      <button type="button" id="confirmAdd" class="btn primary">落印添加</button>
    </div>
  </div>
</div>

<script>
(function(){
'use strict';

const DIMS = [
  {id:'health',   name:'身体健康', glyph:'体', color:'#C32121'},
  {id:'mind',     name:'心理情绪', glyph:'心', color:'#6B5B95'},
  {id:'career',   name:'事业成长', glyph:'业', color:'#4484AC'},
  {id:'money',    name:'财务安全', glyph:'财', color:'#4F7A5B'},
  {id:'relation', name:'关系联结', glyph:'缘', color:'#B5783A'},
  {id:'meaning',  name:'意义休闲', glyph:'志', color:'#C77B5A'}
];

const DIFF = {
  small:  {label:'小', points:1},
  medium: {label:'中', points:2},
  large:  {label:'大', points:3}
};

const LS_KEY = 'life6d.v1';
const MAX_PER_DIM = 3;
const MAX_POINTS_PER_TASK = 3;
const MAX_EARN_PER_DIM = 9;

let state = loadState();
let tab = 'home';

let pendingDim = null;
let pendingDiff = 'small';
let pendingSubtasks = [];

const $ = id => document.getElementById(id);

function closestEl(el, sel){
  while(el && el !== document){
    if(el.matches && el.matches(sel)) return el;
    el = el.parentElement;
  }
  return null;
}

function ym(d){ return d.getFullYear() + '-' + String(d.getMonth() + 1).padStart(2, '0'); }
function addMonths(m, n){
  const p = m.split('-').map(Number);
  return ym(new Date(p[0], p[1] - 1 + n, 1));
}
function nextMonth(m){ return addMonths(m, 1); }
function clamp(n, lo, hi){
  if(lo === undefined) lo = 0;
  if(hi === undefined) hi = 100;
  return Math.max(lo, Math.min(hi, n));
}
function uid(){ return Math.random().toString(36).slice(2, 10) + Date.now().toString(36).slice(-4); }
function esc(s){
  return String(s == null ? '' : s).replace(/[&<>"']/g, function(c){
    return {'&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;'}[c];
  });
}

function createState(){
  return {
    v: 2,
    currentMonth: ym(new Date()),
    shrink: 3,
    dims: DIMS.map(function(d){ return {id: d.id, base: 70}; }),
    tasks: [],
    history: []
  };
}
function normalizeTask(t){
  if(!t) return t;
  if(!Array.isArray(t.subtasks)) t.subtasks = [];
  if(typeof t.points !== 'number') t.points = 1;
  if(typeof t.done !== 'boolean') t.done = false;
  t.subtasks = t.subtasks.map(function(s){
    if(!s.id) s.id = uid();
    if(typeof s.points !== 'number') s.points = 1;
    if(typeof s.done !== 'boolean') s.done = false;
    return s;
  });
  return t;
}
function loadState(){
  try{
    const raw = localStorage.getItem(LS_KEY);
    if(raw){
      const s = JSON.parse(raw);
      if(s && s.dims && s.currentMonth){
        s.tasks = (s.tasks || []).map(normalizeTask);
        return s;
      }
    }
  }catch(e){}
  return createState();
}
function saveState(){
  try{ localStorage.setItem(LS_KEY, JSON.stringify(state)); }catch(e){}
}

function taskEarned(t){
  if(t.subtasks && t.subtasks.length > 0){
    return t.subtasks.reduce(function(s, x){ return s + (x.done ? x.points : 0); }, 0);
  }
  return t.done ? t.points : 0;
}
function taskMax(t){
  if(t.subtasks && t.subtasks.length > 0){
    return t.subtasks.reduce(function(s, x){ return s + x.points; }, 0);
  }
  return t.points;
}
function isTaskDone(t){
  if(t.subtasks && t.subtasks.length > 0){
    return t.subtasks.every(function(x){ return x.done; });
  }
  return !!t.done;
}
function earned(dimId, month){
  return state.tasks
    .filter(function(t){ return t.dimId === dimId && t.month === month; })
    .reduce(function(s, t){ return s + taskEarned(t); }, 0);
}
function scoreOf(dimId){
  const d = state.dims.find(function(x){ return x.id === dimId; });
  if(!d) return 0;
  const e = Math.min(MAX_EARN_PER_DIM, earned(dimId, state.currentMonth));
  return clamp(d.base - state.shrink + e);
}
function totalScore(){
  const sum = DIMS.reduce(function(s, d){ return s + scoreOf(d.id); }, 0);
  return Math.round(sum / DIMS.length);
}

function rollMonth(){
  const now = ym(new Date());
  let changed = false, guard = 0;
  while(state.currentMonth !== now && guard++ < 240){
    const scores = {};
    DIMS.forEach(function(d){ scores[d.id] = scoreOf(d.id); });
    const total = Math.round(DIMS.reduce(function(s, d){ return s + scores[d.id]; }, 0) / DIMS.length);
    const doneCount = state.tasks.filter(function(t){ return t.month === state.currentMonth && isTaskDone(t); }).length;
    state.history.push({month: state.currentMonth, scores: scores, total: total, doneCount: doneCount});
    state.dims.forEach(function(d){ d.base = scores[d.id]; });
    state.currentMonth = nextMonth(state.currentMonth);
    changed = true;
  }
  if(changed){
    const cutoff = addMonths(state.currentMonth, -12);
    state.tasks = state.tasks.filter(function(t){ return t.month >= cutoff; });
    saveState();
  }
}

function toggleTask(id){
  const t = state.tasks.find(function(x){ return x.id === id; });
  if(!t || (t.subtasks && t.subtasks.length > 0)) return;
  t.done = !t.done;
  saveState();
  render();
  if(t.done){
    const e = earned(t.dimId, state.currentMonth);
    if(e >= MAX_EARN_PER_DIM) toast('该维度本月加分已封顶 +' + MAX_EARN_PER_DIM);
  }
}

function toggleSubtask(taskId, subId){
  const t = state.tasks.find(function(x){ return x.id === taskId; });
  if(!t) return;
  const s = t.subtasks.find(function(x){ return x.id === subId; });
  if(!s) return;
  s.done = !s.done;
  t.done = isTaskDone(t);
  saveState();
  render();
  if(s.done){
    const e = earned(t.dimId, state.currentMonth);
    if(e >= MAX_EARN_PER_DIM) toast('该维度本月加分已封顶 +' + MAX_EARN_PER_DIM);
  }
}

function deleteTask(id){
  if(!confirm('删除这件事（连同小事件）？')) return;
  state.tasks = state.tasks.filter(function(t){ return t.id !== id; });
  saveState();
  render();
}

function targetPoints(){
  return DIFF[pendingDiff] ? DIFF[pendingDiff].points : 1;
}

function openAddModal(dimId){
  pendingDim = dimId;
  pendingDiff = 'small';
  pendingSubtasks = [];

  $('modal').dataset.dim = dimId || '';

  const d = DIMS.find(function(x){ return x.id === dimId; });
  $('modalDim').textContent = d ? ('「' + d.glyph + '」' + d.name + ' · 每维最多 3 件事，每件上限 3 分') : '';
  $('taskTitle').value = '';
  $('taskEvidence').value = '';
  document.querySelectorAll('.diff-btn').forEach(function(b){
    b.classList.toggle('active', b.dataset.diff === 'small');
  });
  renderSubList();
  $('modal').classList.remove('hidden');
  setTimeout(function(){ $('taskTitle').focus(); }, 50);
}

function closeModal(){
  $('modal').classList.add('hidden');
  $('modal').dataset.dim = '';
  pendingDim = null;
  pendingSubtasks = [];
}

function renderSubList(){
  const list = $('subList');
  const target = targetPoints();
  const allocated = pendingSubtasks.reduce(function(s, x){ return s + x.points; }, 0);

  if(pendingSubtasks.length === 0){
    list.innerHTML = '';
  }else{
    list.innerHTML = pendingSubtasks.map(function(x, idx){
      return '<div class="sub-row">'
        + '<input type="text" data-sub-title="' + x.id + '" value="' + esc(x.title) + '" placeholder="步骤 ' + (idx + 1) + '">'
        + '<button type="button" class="sub-pt-btn ' + (x.points === 2 ? 'two' : '') + '" data-sub-pt="' + x.id + '">' + x.points + '分</button>'
        + '<button type="button" class="sub-rm" data-sub-rm="' + x.id + '">×</button>'
        + '</div>';
    }).join('');
  }

  if(pendingSubtasks.length > 0){
    if(allocated === target){
      $('subHint').textContent = '已分配 ' + allocated + '/' + target + ' 分，正好覆盖本事项总分。';
    }else if(allocated < target){
      $('subHint').textContent = '已分配 ' + allocated + '/' + target + ' 分，还剩 ' + (target - allocated) + ' 分未分配。';
    }else{
      $('subHint').textContent = '已分配 ' + allocated + ' 分，超出上限，请调整。';
    }
  }else{
    $('subHint').textContent = '不拆分则整件事一次计分；拆分后按小事件逐项计分，单件上限仍为 3 分。';
  }
}

function splitByPoints(){
  const target = targetPoints();
  pendingSubtasks = [];
  for(let i = 0; i < target; i++){
    pendingSubtasks.push({
      id: uid(),
      title: '步骤' + (i + 1),
      points: 1
    });
  }
  renderSubList();
}

function syncSubInputs(){
  const inputs = document.querySelectorAll('[data-sub-title]');
  for(let i = 0; i < inputs.length; i++){
    const inp = inputs[i];
    const id = inp.getAttribute('data-sub-title');
    const item = pendingSubtasks.find(function(x){ return x.id === id; });
    if(item) item.title = inp.value;
  }
}

function onSubListClick(e){
  const ptBtn = closestEl(e.target, '[data-sub-pt]');
  if(ptBtn){
    const id = ptBtn.getAttribute('data-sub-pt');
    const item = pendingSubtasks.find(function(x){ return x.id === id; });
    if(!item) return;
    const target = targetPoints();
    const allocated = pendingSubtasks.reduce(function(s, x){ return s + x.points; }, 0);
    if(item.points === 1){
      if(allocated + 1 > target){
        toast('小事件合计不能超过总分 ' + target + ' 分');
        return;
      }
      item.points = 2;
    }else{
      item.points = 1;
    }
    syncSubInputs();
    renderSubList();
    return;
  }

  const rmBtn = closestEl(e.target, '[data-sub-rm]');
  if(rmBtn){
    const id = rmBtn.getAttribute('data-sub-rm');
    syncSubInputs();
    pendingSubtasks = pendingSubtasks.filter(function(x){ return x.id !== id; });
    renderSubList();
  }
}

function onSubListInput(e){
  const input = closestEl(e.target, '[data-sub-title]');
  if(!input) return;
  const id = input.getAttribute('data-sub-title');
  const item = pendingSubtasks.find(function(x){ return x.id === id; });
  if(item) item.title = input.value;
}

function confirmAdd(){
  try{
    if(!pendingDim){
      pendingDim = $('modal').dataset.dim || null;
    }
    if(!pendingDim){
      toast('请重新打开添加窗口');
      return;
    }

    syncSubInputs();

    const title = $('taskTitle').value.trim();
    if(!title){
      toast('请输入事项名称');
      $('taskTitle').focus();
      return;
    }

    const dimTasks = state.tasks.filter(function(t){
      return t.dimId === pendingDim && t.month === state.currentMonth;
    });
    if(dimTasks.length >= MAX_PER_DIM){
      toast('每维每月最多 ' + MAX_PER_DIM + ' 件事');
      return;
    }

    const target = targetPoints();
    let subtasks = [];
    let finalPoints = target;

    if(pendingSubtasks.length > 0){
      const clean = pendingSubtasks.map(function(x, i){
        return {
          id: x.id || uid(),
          title: (x.title || '').trim() || ('步骤' + (i + 1)),
          points: x.points,
          done: false
        };
      });

      const sum = clean.reduce(function(s, x){ return s + x.points; }, 0);

      if(sum <= 0){
        subtasks = [];
        finalPoints = target;
      }else if(sum > MAX_POINTS_PER_TASK){
        toast('单件事上限 ' + MAX_POINTS_PER_TASK + ' 分，请调整小事件分值');
        return;
      }else{
        subtasks = clean;
        finalPoints = sum;
      }
    }

    const diffKey = finalPoints === 1 ? 'small' : (finalPoints === 2 ? 'medium' : 'large');

    state.tasks.push({
      id: uid(),
      dimId: pendingDim,
      title: title,
      diff: diffKey,
      points: finalPoints,
      subtasks: subtasks,
      evidence: $('taskEvidence').value.trim(),
      done: false,
      month: state.currentMonth
    });

    saveState();
    closeModal();
    render();
    toast('已落印 +' + finalPoints + '分');
  }catch(err){
    toast('添加失败：' + (err && err.message ? err.message : '未知错误'));
  }
}

function summaryText(t){
  if(t >= 85) return '气定神闲，六合俱佳，且守此心。';
  if(t >= 70) return '整体安稳，宜盯住最低一维，徐徐补之。';
  if(t >= 55) return '尚有短板，本月每维取 1–3 件小事落印。';
  return '先不贪多，把最低一维拉回及格线。';
}

function radarSVG(){
  const W = 340, H = 305;
  const cx = 170, cy = 152, R = 94;
  const n = 6;
  const angle = function(i){ return -Math.PI / 2 + i * (Math.PI * 2 / n); };
  const pt = function(i, ratio){
    const a = angle(i), r = R * ratio;
    return [cx + Math.cos(a) * r, cy + Math.sin(a) * r];
  };

  const rings = [0.25, 0.5, 0.75, 1].map(function(ratio){
    const pts = [];
    for(let i = 0; i < n; i++){
      const p = pt(i, ratio);
      pts.push(p[0].toFixed(1) + ',' + p[1].toFixed(1));
    }
    return '<polygon points="' + pts.join(' ') + '" fill="none" stroke="#6E655C" stroke-opacity="' + (ratio === 1 ? 0.5 : 0.22) + '" stroke-width="' + (ratio === 1 ? 1.2 : 0.8) + '" stroke-dasharray="' + (ratio === 1 ? '' : '3 4') + '"/>';
  }).join('');

  const rays = [];
  for(let i = 0; i < n; i++){
    const p = pt(i, 1);
    rays.push('<line x1="' + cx + '" y1="' + cy + '" x2="' + p[0].toFixed(1) + '" y2="' + p[1].toFixed(1) + '" stroke="#6E655C" stroke-opacity=".28" stroke-width=".9"/>');
  }

  const vals = DIMS.map(function(d){ return clamp(scoreOf(d.id)); });
  const dataPtsArr = DIMS.map(function(d, i){ return pt(i, vals[i] / 100); });
  const dataPts = dataPtsArr.map(function(p){ return p[0].toFixed(1) + ',' + p[1].toFixed(1); }).join(' ');

  const dots = DIMS.map(function(d, i){
    const p = dataPtsArr[i];
    return '<circle cx="' + p[0].toFixed(1) + '" cy="' + p[1].toFixed(1) + '" r="4" fill="' + d.color + '" stroke="#F8F5EE" stroke-width="1.8"/>';
  }).join('');

  const labels = DIMS.map(function(d, i){
    const p = pt(i, 1.23);
    let anchor = 'middle';
    if(i === 1 || i === 2) anchor = 'start';
    if(i === 4 || i === 5) anchor = 'end';
    const dx = (i === 1 || i === 2) ? 4 : ((i === 4 || i === 5) ? -4 : 0);
    const dy = i === 0 ? -2 : (i === 3 ? 12 : 4);
    return '<text x="' + (p[0] + dx).toFixed(1) + '" y="' + (p[1] + dy).toFixed(1) + '" text-anchor="' + anchor + '" font-size="12" font-weight="700" fill="' + d.color + '" font-family="Songti SC, STSong, serif">' + d.glyph + ' ' + vals[i] + '</text>'
      + '<text x="' + (p[0] + dx).toFixed(1) + '" y="' + (p[1] + dy + 13).toFixed(1) + '" text-anchor="' + anchor + '" font-size="9.5" fill="#6E655C">' + d.name + '</text>';
  }).join('');

  return '<svg class="radar-svg" viewBox="0 0 ' + W + ' ' + H + '" role="img" aria-label="人生六维水墨雷达图">'
    + '<defs>'
    + '<radialGradient id="inkWash" cx="46%" cy="48%" r="62%">'
    + '<stop offset="0%" stop-color="#4484AC" stop-opacity=".46"/>'
    + '<stop offset="56%" stop-color="#4484AC" stop-opacity=".22"/>'
    + '<stop offset="100%" stop-color="#C32121" stop-opacity=".18"/>'
    + '</radialGradient>'
    + '<linearGradient id="inkLine" x1="0" y1="0" x2="1" y2="1">'
    + '<stop offset="0%" stop-color="#4484AC"/><stop offset="100%" stop-color="#2C5B7A"/>'
    + '</linearGradient>'
    + '<filter id="waterBlur" x="-25%" y="-25%" width="150%" height="150%"><feGaussianBlur stdDeviation="3.8"/></filter>'
    + '<filter id="waterBlur2" x="-25%" y="-25%" width="150%" height="150%"><feGaussianBlur stdDeviation="1.6"/></filter>'
    + '</defs>'
    + '<circle cx="' + cx + '" cy="' + cy + '" r="' + (R * 0.94) + '" fill="url(#inkWash)" opacity=".42" filter="url(#waterBlur)"/>'
    + '<polygon points="' + dataPts + '" fill="url(#inkWash)" opacity=".45" filter="url(#waterBlur)"/>'
    + rings + rays.join('')
    + '<polygon points="' + dataPts + '" fill="url(#inkWash)" opacity=".82" filter="url(#waterBlur2)"/>'
    + '<polygon points="' + dataPts + '" fill="none" stroke="url(#inkLine)" stroke-width="2" stroke-linejoin="round" opacity=".92"/>'
    + dots
    + '<circle cx="' + cx + '" cy="' + cy + '" r="3.2" fill="#C32121" stroke="#F8F5EE" stroke-width="1.5"/>'
    + labels
    + '</svg>';
}

function viewHome(){
  const total = totalScore();
  let h = '<div class="scroll-card">'
    + '<div class="summary-text">' + summaryText(total) + '</div>'
    + '<div class="radar-wrap">' + radarSVG() + '</div>'
    + '</div>';

  h += '<div class="dims">';
  DIMS.forEach(function(d){
    const s = scoreOf(d.id);
    const e = Math.min(MAX_EARN_PER_DIM, earned(d.id, state.currentMonth));
    const net = e - state.shrink;
    h += '<div class="dim-card">'
      + '<div class="dim-head">'
      + '<div class="dim-left">'
      + '<span class="dim-glyph" style="color:' + d.color + '">' + d.glyph + '</span>'
      + '<span class="dim-name">' + d.name + '</span>'
      + '</div>'
      + '<span class="dim-score" style="color:' + d.color + '">' + s + '</span>'
      + '</div>'
      + '<div class="ink-bar"><div class="ink-fill" style="width:' + s + '%;background:linear-gradient(90deg, ' + d.color + '99, ' + d.color + ');color:' + d.color + '"></div></div>'
      + '<div class="dim-meta">缩水 -' + state.shrink + ' · 已赚 +' + e + '/' + MAX_EARN_PER_DIM + ' · '
      + '<span class="' + (net >= 0 ? 'up' : 'down') + '">净 ' + (net >= 0 ? '+' : '') + net + '</span>'
      + (s < 40 ? ' · <span class="danger">⚠ 需优先补</span>' : '')
      + '</div>'
      + '</div>';
  });
  return h + '</div>';
}

function renderTaskItem(t){
  const hasSubs = t.subtasks && t.subtasks.length > 0;
  const earnedPts = taskEarned(t);
  const maxPts = taskMax(t);
  const done = isTaskDone(t);

  if(!hasSubs){
    const diffClass = 'chip-' + (t.diff || 'small');
    const diffLabel = DIFF[t.diff] ? DIFF[t.diff].label : '事';
    return '<div class="task ' + (t.done ? 'done' : '') + '">'
      + '<button type="button" class="check" data-act="toggle" data-id="' + t.id + '">' + (t.done ? '成' : '') + '</button>'
      + '<div class="task-body">'
      + '<div class="task-title">' + esc(t.title) + '</div>'
      + '<div class="task-meta"><span class="chip ' + diffClass + '">' + diffLabel + ' +' + t.points + '</span>'
      + (t.evidence ? '证据：' + esc(t.evidence) : '') + '</div>'
      + '</div>'
      + '<button type="button" class="del" data-act="del" data-id="' + t.id + '">×</button>'
      + '</div>';
  }

  const pct = maxPts > 0 ? Math.round(earnedPts / maxPts * 100) : 0;
  const d = DIMS.find(function(x){ return x.id === t.dimId; });
  const subHtml = t.subtasks.map(function(s){
    return '<div class="sub-item ' + (s.done ? 'done' : '') + '">'
      + '<button type="button" class="sub-check" data-act="toggle-sub" data-task="' + t.id + '" data-sub="' + s.id + '">' + (s.done ? '成' : '') + '</button>'
      + '<span class="sub-title">' + esc(s.title) + '</span>'
      + '<span class="sub-pts">+' + s.points + '分</span>'
      + '</div>';
  }).join('');

  return '<div class="task ' + (done ? 'done' : '') + '" style="display:block;padding:10px 0">'
    + '<div style="display:flex;align-items:flex-start;gap:10px">'
    + '<div class="check" style="cursor:default;background:' + (done ? 'var(--china-red)' : 'transparent') + ';border-color:' + (done ? 'var(--china-red)' : 'var(--ink-soft)') + ';color:#fff">' + (done ? '成' : '拆') + '</div>'
    + '<div class="task-body">'
    + '<div class="task-title">' + esc(t.title) + '</div>'
    + '<div class="task-meta"><span class="chip chip-split">拆分 · ' + t.subtasks.length + ' 件</span>'
    + '<span class="chip chip-small">总分 ' + maxPts + '</span>'
    + (t.evidence ? '证据：' + esc(t.evidence) : '') + '</div>'
    + '</div>'
    + '<button type="button" class="del" data-act="del" data-id="' + t.id + '">×</button>'
    + '</div>'
    + '<div class="sub-wrap">'
    + '<div class="sub-progress"><span>已得 ' + earnedPts + '/' + maxPts + ' 分</span>'
    + '<div class="bar-track"><div class="bar-now" style="width:' + pct + '%;background:' + (d ? d.color : 'var(--porcelain)') + '"></div></div></div>'
    + subHtml
    + '</div>'
    + '</div>';
}

function viewTasks(){
  let h = '<div class="hint">每维每月最多 ' + MAX_PER_DIM + ' 件事，每件上限 ' + MAX_POINTS_PER_TASK + ' 分；可拆成多个小事件逐项落印，加分封顶 +' + MAX_EARN_PER_DIM + '。</div>';
  DIMS.forEach(function(d){
    const tasks = state.tasks
      .filter(function(t){ return t.dimId === d.id && t.month === state.currentMonth; })
      .sort(function(a, b){ return Number(isTaskDone(a)) - Number(isTaskDone(b)); });
    const e = Math.min(MAX_EARN_PER_DIM, tasks.reduce(function(s, t){ return s + taskEarned(t); }, 0));

    h += '<div class="task-group">'
      + '<div class="group-head">'
      + '<span class="group-left">'
      + '<span class="group-glyph" style="color:' + d.color + '">' + d.glyph + '</span>'
      + '<span>' + d.name + '</span>'
      + '<span class="dim-score-mini" style="color:' + d.color + '">' + scoreOf(d.id) + '</span>'
      + '</span>'
      + '<span class="muted">+' + e + '/' + MAX_EARN_PER_DIM + ' · ' + tasks.length + '/' + MAX_PER_DIM + '</span>'
      + '</div>';

    if(tasks.length === 0) h += '<div class="empty">暂无月课</div>';
    tasks.forEach(function(t){ h += renderTaskItem(t); });

    if(tasks.length < MAX_PER_DIM){
      h += '<button type="button" class="add-btn" data-act="add" data-dim="' + d.id + '">＋ 添置月课</button>';
    }
    h += '</div>';
  });
  return h;
}

function viewHistory(){
  if(state.history.length === 0){
    return '<div class="empty big">尚无竹简记录<br><span class="muted">下月初一自动结算本月</span></div>';
  }
  let h = '<div class="history-list">';
  state.history.slice().reverse().forEach(function(rec){
    h += '<div class="history-card">'
      + '<div class="h-head"><span>' + rec.month + ' 月卷</span><span class="h-total">' + rec.total + '</span></div>'
      + '<div class="h-dims">';
    DIMS.forEach(function(d){
      const v = rec.scores[d.id] == null ? 0 : rec.scores[d.id];
      h += '<div class="h-dim">'
        + '<span class="h-dim-name">' + d.glyph + ' ' + d.name.slice(0, 2) + '</span>'
        + '<div class="bamboo-bar"><div class="bamboo-fill" style="width:' + v + '%;background:linear-gradient(90deg, ' + d.color + '88, ' + d.color + ')"></div></div>'
        + '<span class="h-dim-v">' + v + '</span>'
        + '</div>';
    });
    h += '</div></div>';
  });
  return h + '</div>';
}

function viewSettings(){
  let h = '<div class="card">'
    + '<h3>每月缩水</h3>'
    + '<div class="row"><span>每维每月扣</span>'
    + '<input type="number" id="shrinkInput" value="' + state.shrink + '" min="0" max="50">'
    + '<span>分</span></div>'
    + '<p class="muted small">缩水 = 维持成本，不维护则自然回落。</p>'
    + '</div>';

  h += '<div class="card"><h3>本月初分（未扣缩水）</h3>';
  DIMS.forEach(function(d){
    const dm = state.dims.find(function(x){ return x.id === d.id; });
    h += '<div class="row"><span>' + d.glyph + ' ' + d.name + '</span>'
      + '<input type="number" data-base="' + d.id + '" value="' + dm.base + '" min="0" max="100"></div>';
  });
  h += '<p class="muted small">改完立即重算当前分。</p></div>';

  h += '<div class="card"><h3>卷宗数据</h3>'
    + '<button type="button" class="btn" id="exportBtn">导出 JSON</button>'
    + '<button type="button" class="btn" id="importBtn">导入 JSON</button>'
    + '<input type="file" id="importFile" accept=".json,application/json" hidden>'
    + '<button type="button" class="btn danger" id="resetBtn">重置全部数据</button>'
    + '</div>';
  return h;
}

function render(){
  $('monthLabel').textContent = state.currentMonth;
  $('totalScore').textContent = totalScore();
  $('shrinkBadge').textContent = '本月缩水 -' + state.shrink;
  const view = $('view');
  if(tab === 'home') view.innerHTML = viewHome();
  else if(tab === 'tasks') view.innerHTML = viewTasks();
  else if(tab === 'history') view.innerHTML = viewHistory();
  else view.innerHTML = viewSettings();
  document.querySelectorAll('.tabbar button').forEach(function(b){
    b.classList.toggle('active', b.dataset.tab === tab);
  });
}

function exportData(){
  const blob = new Blob([JSON.stringify(state, null, 2)], {type: 'application/json'});
  const url = URL.createObjectURL(blob);
  const a = document.createElement('a');
  a.href = url;
  a.download = 'life6d-' + state.currentMonth + '.json';
  document.body.appendChild(a);
  a.click();
  a.remove();
  URL.revokeObjectURL(url);
  toast('已导出');
}
function handleImport(e){
  const f = e.target.files && e.target.files[0];
  if(!f) return;
  const reader = new FileReader();
  reader.onload = function(){
    try{
      const data = JSON.parse(reader.result);
      if(!data || !data.dims || !data.currentMonth) throw new Error('格式不正确');
      data.tasks = (data.tasks || []).map(normalizeTask);
      state = data;
      rollMonth();
      saveState();
      render();
      toast('导入成功');
    }catch(err){
      toast('导入失败：' + err.message);
    }
  };
  reader.readAsText(f);
  e.target.value = '';
}
function resetAll(){
  if(!confirm('确定清空所有数据？此操作不可恢复。')) return;
  localStorage.removeItem(LS_KEY);
  state = createState();
  saveState();
  render();
  toast('已重置');
}

let toastTimer = null;
function toast(msg){
  let el = $('toast');
  if(!el){
    el = document.createElement('div');
    el.id = 'toast';
    el.className = 'toast';
    document.body.appendChild(el);
  }
  el.textContent = msg;
  el.classList.add('show');
  clearTimeout(toastTimer);
  toastTimer = setTimeout(function(){ el.classList.remove('show'); }, 2000);
}

function bindEvents(){
  document.querySelectorAll('.tabbar button').forEach(function(b){
    b.addEventListener('click', function(){
      tab = b.dataset.tab;
      render();
      window.scrollTo({top: 0, behavior: 'smooth'});
    });
  });

  $('view').addEventListener('click', function(e){
    const actEl = closestEl(e.target, '[data-act]');
    if(actEl){
      const act = actEl.getAttribute('data-act');
      if(act === 'toggle') toggleTask(actEl.getAttribute('data-id'));
      else if(act === 'toggle-sub') toggleSubtask(actEl.getAttribute('data-task'), actEl.getAttribute('data-sub'));
      else if(act === 'del') deleteTask(actEl.getAttribute('data-id'));
      else if(act === 'add') openAddModal(actEl.getAttribute('data-dim'));
      return;
    }
    const id = e.target.id;
    if(id === 'exportBtn') exportData();
    if(id === 'importBtn') $('importFile').click();
    if(id === 'resetBtn') resetAll();
  });

  $('view').addEventListener('change', function(e){
    const el = e.target;
    if(el.id === 'shrinkInput'){
      const v = parseInt(el.value, 10);
      if(!isNaN(v) && v >= 0 && v <= 50){
        state.shrink = v;
        saveState();
        render();
      }else{
        toast('缩水需在 0–50 之间');
        render();
      }
    }else if(el.dataset && el.dataset.base){
      const v = parseInt(el.value, 10);
      if(!isNaN(v)){
        const d = state.dims.find(function(x){ return x.id === el.dataset.base; });
        d.base = clamp(v);
        saveState();
        render();
      }
    }
  });

  $('importFile').addEventListener('change', handleImport);

  $('cancelAdd').addEventListener('click', closeModal);
  $('confirmAdd').addEventListener('click', confirmAdd);
  $('modal').addEventListener('click', function(e){
    if(e.target.id === 'modal') closeModal();
  });

  document.querySelectorAll('.diff-btn').forEach(function(b){
    b.addEventListener('click', function(){
      pendingDiff = b.dataset.diff;
      document.querySelectorAll('.diff-btn').forEach(function(x){
        x.classList.toggle('active', x === b);
      });
      syncSubInputs();
      if(pendingSubtasks.length > 0) splitByPoints();
      else renderSubList();
    });
  });

  $('splitBtn').addEventListener('click', splitByPoints);
  $('subList').addEventListener('click', onSubListClick);
  $('subList').addEventListener('input', onSubListInput);
}

rollMonth();
bindEvents();
render();
})();
</script>
</body>
</html>
