<!doctype html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Ditto · Training and inference explorer</title>
<style>
:root{--navy:#182848;--ink:#1b2c47;--dim:#54667e;--rule:#d6dfea;--accent:#205eba;--tint:#e7f2ff;--mono:ui-monospace,"Cascadia Code",Consolas,monospace}
*{box-sizing:border-box}
body{margin:0;color:var(--ink);font:14px/1.45 system-ui,-apple-system,"Segoe UI",sans-serif;background:#f7f9fc}
button,select,input{font:inherit;color:inherit}
button,select{background:white;display:inline-flex;align-items:center;justify-content:center;cursor:pointer;gap:7px;border:1px solid #ccd6e3;border-radius:6px;min-height:34px;padding:5px 11px;font-weight:550;transition:background .16s}
button:not(:disabled):hover,select:hover{background:#e9f2fd;border-color:#9ab7db}
button:disabled{opacity:.42;cursor:default}
button:focus-visible,canvas:focus-visible,input:focus-visible,select:focus-visible,a:focus-visible{outline:3px solid #d68b20;outline-offset:2px}
button svg,header svg{flex-shrink:0}
a{color:#195ea7;text-underline-offset:3px}
h1,h2,h3,p{margin:0}h2,h3{line-height:1.2}
header{height:48px;background:var(--navy);color:white;display:flex;gap:12px;align-items:center;padding:0 21px;box-shadow:0 1px 5px #0e1e4833;position:relative;z-index:2}
h1{font-weight:500;font-size:17px;letter-spacing:-.35px}h1 strong{font-size:19px;margin-right:10px}
header small{margin-left:auto;color:#c0d8fb;font-size:12px}
header button,header a{border:0;background:none;color:#fff;min-height:30px;font-size:13px;display:inline-flex;align-items:center;gap:5px;text-decoration:none}
header button:not(:disabled):hover,header a:hover{background:#34496e}
main{height:calc(100dvh - 48px);min-height:660px;display:grid;grid-template-columns:clamp(344px,29vw,454px) minmax(0,1fr)}
aside{background:#fff;border-right:1px solid #c8d3e2;box-shadow:1px 0 9px #2436500a;display:flex;flex-direction:column;z-index:1;min-height:0}
.tour{padding:17px 21px 10px;overflow:auto;flex:1;scrollbar-width:thin}
.eyebrow{font:600 11px/1.3 var(--mono);letter-spacing:1.15px;color:var(--dim);text-transform:uppercase}
.row{display:flex;align-items:center;gap:8px}
.between{justify-content:space-between}
#play,.primary{background:#2256a4;border-color:#2256a4;color:white}
#play:hover,.primary:hover{background:#193f7e!important}
#play{min-width:103px}
.index{display:grid;grid-template-columns:29% 1fr;margin:12px 0 17px;gap:10px;padding:0 0 16px;border-bottom:1px solid var(--rule)}
.index svg{width:100%;height:100%;max-height:300px;align-self:center}
#stages{display:grid;gap:2px}
#stages button{position:relative;white-space:nowrap;text-align:left;justify-content:flex-start;background:transparent;border:1px solid transparent;font-weight:450;padding:4px 7px;gap:10px;font-size:13px;min-height:clamp(26px,3.85vh,38px)}
#stages button span{font:12px var(--mono);color:var(--dim)}
#stages button:hover{background:#eff4fb}
#stages button[aria-pressed=true]{font-weight:650;color:#124386;background:#e1efff;border-color:#c1daf8}
#stages button[aria-pressed=true] span{color:#124386}
#chapter{font:600 clamp(21px,1.68vw,26px)/1.14 Georgia,serif;margin:7px 0 10px;color:var(--navy);letter-spacing:-.4px}
#bodycopy{line-height:1.6;font-size:14px}
#bodycopy b{color:#143a70}
#extra{display:flex;align-items:center;gap:10px;flex-wrap:wrap;font-size:13px}
#extra:not(:empty){margin:12px 0 0}
#extra input{flex:1;min-width:85px;accent-color:#336fc2}
#example{border-left:3px solid #94bafa;padding:3px 0 3px 12px;margin-top:14px;font-size:13px;line-height:1.55;color:#304767}
#example b{display:block;font:600 12px/1.6 var(--mono);margin-bottom:2px}
#fine{font-size:12px;color:var(--dim);margin:11px 0}
.bottom{padding:13px 19px;border-top:1px solid var(--rule)}
.bottom button{min-height:38px}
#next{flex:1}
kbd{display:inline-flex;align-items:center;font:11px var(--mono);border:1px solid #ffffff65;border-radius:4px;padding:1px 5px;color:inherit}
#number{color:var(--dim);font:12px var(--mono);white-space:nowrap}
#workspace{min-width:0;min-height:0;display:flex;flex-direction:column}
#topbar{display:flex;align-items:center;justify-content:space-between;padding:10px 19px;gap:10px;flex-wrap:wrap;border-bottom:1px solid var(--rule);background:#fff}
#topbar button{font-size:13px;min-height:31px}
#topbar .eyebrow{font-size:10.5px}
.seg{display:inline-flex;align-items:stretch;isolation:isolate}
.seg button{margin-right:-1px;border-radius:0;padding:4px 11px}
.seg button:first-child{border-radius:6px 0 0 6px}
.seg button:last-child{border-radius:0 6px 6px 0}
.seg button[aria-pressed=true]{position:relative;background:#dfeeff;border-color:#96b5dc;color:#164882;z-index:1}
#scene{position:relative;min-height:260px;flex:1;overflow:hidden;background-color:#f6f8fb;background-image:radial-gradient(#cfdbe9 0.8px,transparent 0.85px);background-size:19px 19px;isolation:isolate}
#model{display:block;width:100%;height:100%;position:absolute;inset:0;cursor:grab;touch-action:none}
#model.dragging{cursor:grabbing}
#legend{display:flex;position:absolute;left:16px;top:12px;font:12px system-ui;color:#425673;align-items:center;gap:12px;pointer-events:none;flex-wrap:wrap}
#legend span{display:flex;align-items:center;gap:5px}
#legend i{width:9px;height:9px;background:var(--c);border-radius:2px}
#tools{position:absolute;right:12px;top:13px;display:grid;gap:5px}
#tools button{color:#294462;padding:5px;width:34px;background:#ffffffeb;box-shadow:0 1px 4px #1232650c}
#tools button:hover{background:#d9eaff}
#hint{position:absolute;pointer-events:none;left:12px;bottom:6px;color:#4d627f;background:#f6f8fbe6;font:12px system-ui;padding:3px 5px}
#zoom{position:absolute;right:14px;bottom:10px;pointer-events:none;font:12px var(--mono);color:#455d76}
#tip{position:absolute;background:#152643f5;box-shadow:0 6px 22px #243d5b22;color:#fff;pointer-events:none;border-radius:7px;padding:10px 12px;font-size:12px;line-height:1.5;max-width:min(300px,90%)}
#tip b{display:block;font-size:13px;margin-bottom:3px}
#tip code{display:block;color:#bde4ff;font:12px/1.6 var(--mono)}
#stageRead{background:#fff;border-top:1px solid #c8d4e5;position:relative}
.trace{display:grid;grid-template-columns:1fr 1.15fr 1fr;min-height:91px;align-items:stretch}
.trace button{border:none;background:white;border-radius:0;align-items:flex-start;flex-direction:column;justify-content:flex-start;gap:3px;position:relative;padding:12px 21px 10px;text-align:left;min-width:0}
.trace button+button{border-left:1px solid var(--rule)}
.trace button[data-active]{background:#eef5ff;box-shadow:inset 0 3px #568bcd}
.trace button span{font:600 10.5px var(--mono);text-transform:uppercase;letter-spacing:1.1px;color:#536781}
.trace button strong{font-size:14px;font-weight:650}
.trace button small{font-size:12px;color:#445d7c;font-weight:400;line-height:1.35}
#meter{position:absolute;top:0;left:0;background:#25599e;height:3px;z-index:2;pointer-events:none}
#strip{padding:12px 18px;display:grid;align-items:center;gap:14px;grid-template-columns:minmax(99px,150px) 1fr;border-top:1px solid #d7dfec}
#strip .eyebrow{margin-bottom:6px}
#strip button{font-size:12px}
#frames{display:grid;grid-template-columns:repeat(5,minmax(0,1fr));gap:5px}
#frames button{display:flex;align-items:center;flex-direction:column;gap:1px;position:relative;padding:4px 3px;min-width:0;background:#f9fbfe;overflow:hidden;font:11px var(--mono);color:#425774;border-color:#e1e7ef}
#frames button[aria-pressed=true]{box-shadow:inset 0 0 0 1px #316dbe;color:#19468c;border-color:#316dbe;background:#e7f2ff;font-weight:bold}
#frames canvas{width:100%;height:48px;max-width:200px}
#frames button:hover{background:#e9f1ff}
#inspect{position:absolute;bottom:30px;left:15px;right:15px;margin:auto;width:max-content;max-width:calc(100% - 30px);background:#fff;box-shadow:0 2px 12px #1534521a;border:1px solid var(--rule);border-radius:7px;padding:7px 13px;font-size:12px}
#inspect button{min-height:24px;padding:2px 6px;margin-left:7px}
dialog{max-width:min(580px,90vw);background:white;color:var(--ink);padding:24px 28px;border:1px solid #aebed6;border-radius:12px;box-shadow:0 12px 42px #0a1a3850}
dialog::backdrop{background:#14254668}
dialog p{margin:14px 0}
dialog a{margin-right:13px}
:fullscreen #workspace{height:100dvh}
.large{position:fixed!important;inset:0;height:100dvh!important;z-index:8!important;background:#f6f8fb}#scene:fullscreen{height:100dvh} [hidden]{display:none!important}
@media(max-height:830px) and (min-width:981px){.tour{padding:10px 17px}.index{margin:8px 0;padding-bottom:8px}#bodycopy{font-size:13px}#chapter{font-size:21px;margin:5px 0}#example{margin-top:9px}.trace{min-height:81px}.trace button{padding:9px 14px}#strip{padding:7px 14px}#frames canvas{height:41px}#fine{font-size:11px}#topbar{padding:7px 16px}.bottom{padding:10px 17px}}
@media(max-width:980px){
main{display:flex;flex-direction:column;height:auto;min-height:0}
aside,.tour{display:contents}
#workspace{display:contents}
#index-title{order:0;background:white;padding:9px 14px}
.index{order:1;display:flex;margin:0;padding:0 12px 9px;background:white}
#route{display:none}
#stages{display:grid;grid-template-columns:repeat(4,1fr);width:100%;gap:3px}
#stages button{font-size:12px;min-height:32px;padding:4px 5px;gap:4px;justify-content:center;border:1px solid #e2e7ee}
#stages button span{font-size:10px}
#topbar{order:2;padding:6px 13px}
#scene{order:3;flex:none;height:clamp(355px,55vh,640px)}
#stageRead{order:4}
.bottom{order:5;padding:9px 16px;background:white}
#lesson{order:6;background:white;padding:13px 18px;border-top:1px solid var(--rule)}
#hint{font-size:11px}
#strip{padding:10px 12px}
.trace button{padding:10px 11px}
}
@media(max-width:630px){
header{padding:0 12px;gap:6px;height:42px}
h1{font-size:13px}h1 strong{font-size:16px;margin-right:3px}
header small,header a,#more{display:none}header button{margin-left:auto}
#stages button{display:grid;gap:0;white-space:normal;text-align:center;font-size:11px;line-height:1.15;padding:3px;min-height:37px}
#stages button span{display:none}
#topbar{gap:7px;padding:7px}
#topbar .eyebrow{display:none}
#topbar button{font-size:11.5px;padding:4px 7px}
#legend{gap:9px;font-size:10px;left:8px;top:7px}
#tools{display:flex;top:auto;bottom:6px;right:6px;gap:3px}
#tools button{width:30px;min-height:30px}
#hint{left:4px;font-size:10px;max-width:43%}
#zoom{display:none}
#scene{height:clamp(340px,45vh,430px)}
#strip{grid-template-columns:1fr;gap:5px;padding:6px 9px 9px}
#strip>div:first-child{display:flex;align-items:center;justify-content:space-between;gap:5px}
#strip .eyebrow{margin-bottom:0}
#strip button{min-height:27px}
.trace{min-height:0}
.trace button{padding:9px 6px;gap:4px;overflow-wrap:anywhere;line-height:1.25}
.trace button span{font-size:9.5px;letter-spacing:.4px}
.trace button strong{font-size:11.5px}
.trace button small{font-size:10.5px}
#frames canvas{height:38px}
#frames button{font-size:10px}
#frames{gap:3px}
#inspect{bottom:42px}
}

#follow{font-size:13px;line-height:1.5;background:#f3f7fd;color:#324d70;min-height:41px;padding:10px 20px;border-top:1px solid #deebfb}
#follow b{color:#183864}
#scene:fullscreen{width:100vw;height:100dvh}
#stageRead .trace{min-height:83px}
#stageRead .trace button{padding-top:10px;padding-bottom:9px}
#legend{background:#f6f8fbea;padding:2px 5px;margin:-2px -5px}
@media(min-width:981px) and (max-height:930px){
 .tour{padding:11px 18px}.index{margin:8px 0 12px;padding-bottom:9px}
 #stages button{min-height:27px;padding-block:3px}
 #bodycopy{font-size:13px;line-height:1.48}#chapter{font-size:21px}
 #example{margin-top:10px}#fine{margin-top:7px;font-size:11.5px}
 #stageRead .trace{min-height:74px}
 #stageRead .trace button{padding:8px 15px}
 #strip{padding-block:8px}#follow{padding:7px 16px;min-height:35px}
}
@media(max-width:630px){
 #follow{font-size:12px;padding:6px 10px}
 #stageRead .trace button{padding:8px 6px}
 #stageRead .trace{min-height:0}
}
header .seg{gap:3px;background:#0e1d38;border-radius:7px;padding:3px;flex-shrink:0}
header .seg button{color:#cadaf0;margin:0;border-radius:5px!important;padding:3px 12px;min-height:27px}
header .seg button[aria-pressed=true]{color:#133e70;background:#e4f1ff}
#help{margin-left:auto}header small{margin-left:0}
#trainTools,#legend .onlyTrain,.training #speechTools,.training #route{display:none}
.training #trainTools,.training #legend .onlyTrain{display:flex}
#trainTools{gap:7px;flex-wrap:wrap}
#openLab{background:#fdecf0;color:#922c4b;border-color:#ebb9c8}
#openLab:hover{background:#ffdee8}
#topLoss{font:600 12px var(--mono)}
.training .index{grid-template-columns:1fr}
.training #stages{grid-template-columns:1fr 1fr}
.training #stages button{padding:5px;gap:7px;font-size:12.5px}
.training #example b b,#example>b~b{display:inline;font:inherit;font-weight:700}
#extra input[type=checkbox],#lab input[type=checkbox]{vertical-align:middle;width:15px;height:15px;margin:0 4px 1px 0;min-width:0;accent-color:#2359ab}
#extra label,#lab label{cursor:pointer}
#extra label{font-size:12px}
#extra:has(input[type=checkbox]){gap:7px}
#extra small{color:var(--dim)}
.training #stamp{font-size:10.5px;letter-spacing:.6px}
#lab{padding:0 24px 22px;max-width:min(735px,96vw);width:100%;max-height:92dvh;line-height:1.55;font-size:13px;scrollbar-width:thin}
.labHead{position:sticky;z-index:2;top:0;background:white;padding:17px 0 13px;border-bottom:1px solid var(--rule)}
.labHead h2{font:600 26px/1.2 Georgia,serif;letter-spacing:-.4px}
#lab p{margin:10px 0}
.labActions{display:flex;flex-wrap:wrap;align-items:center;gap:9px;padding:3px 0}
.labActions input{min-width:88px;flex:1;accent-color:var(--accent)}
#labPct{font:600 13px var(--mono);width:38px}
#summaryLoss{display:flex;margin:12px 0;gap:7px;flex-wrap:wrap}
#summaryLoss>div{flex:1;min-width:112px;background:#eef4fc;padding:10px;border-radius:6px}
#summaryLoss>div:first-child{background:#fcebf0;color:#9b2545}
#summaryLoss>div:last-child{background:#e3f7f2;color:#096d5d}
#summaryLoss b{display:block;font:600 18px/1.5 var(--mono)}
#summaryLoss span{font-size:11.5px;font-weight:550}
#lab table{border-spacing:0;border-collapse:collapse;width:100%;white-space:nowrap}
#lab th,#lab td{font-size:12px;border-bottom:1px solid #e1e7f0;text-align:left;padding:6px 9px}
#lab th{font-weight:550}
#lab td{font-family:var(--mono);text-align:right}
#lab .objective td:first-of-type{text-align:left}
#lab .objective th:nth-child(n+3),#lab #numbers thead th:not(:first-child){text-align:right}
#lab thead{background:#f1f5fc}
#lab .off{color:#727d8e;background:#fafafa}
#lab .muted{color:var(--dim);font-size:12px}
#lab .scrollTable{overflow-x:auto}
#lab h3{font-size:17px;margin-top:18px}
#numbers .selected{background:#edf5ff}
#numbers tr.target{color:#205489}
#numbers tr.prediction{color:#733eb1}
#lab details{border-top:1px solid var(--rule);padding:11px 0}
#lab summary{font-weight:620;cursor:pointer;font-size:14px;color:#214778}
#lab a{margin:0}
.equation{font:13px/1.7 var(--mono);background:#eff5fe;padding:10px}
@media(max-width:1130px){header small{display:none}}
@media(max-width:980px){.training #stages{grid-template-columns:repeat(4,1fr)}header h1 span{display:none}}
@media(max-width:630px){
 header .seg button{padding:4px 8px;font-size:12px}
 header{padding:0 8px}header #help{padding-inline:6px}
 .training #stages{grid-template-columns:repeat(3,1fr);gap:2px}
 .training #stages button{font-size:11.5px;padding:3px;min-height:30px}
 #lab{padding:0 12px 13px}
 #lab .labHead{padding:10px 0}
 #lab th,#lab td{font-size:11px;padding:6px 4px}
 #lab .objective th:nth-child(2),#lab .objective td:first-of-type{white-space:normal;min-width:70px}
 #lab #numbers{min-width:420px}
 #trainTools{gap:5px}
 #topLoss{font-size:11px}
 .training #topbar{justify-content:center}
 .labActions button{flex:1}
 #labPct{margin-right:8%}
 .labActions input{min-width:35%}
 .training #stamp{font-size:10px}
}
@media(max-width:365px){header svg{display:none}#lab .eyebrow{display:none}}
#lab .rise{color:#a22744;font-weight:650;background:#fff0f5}
#lab .fall{color:#0b6b5b}
#lab #tradeoff{padding:8px 12px;border-left:3px solid #5690d6;background:#f1f6fc}
@media(max-width:630px){
 #numbers th:first-child{position:sticky;left:0;background:#f2f6fc}
 #lab .objective td{font-size:10.5px}
 #lab .objective th{font-size:11px}
 #lab .objective th:nth-child(2),#lab .objective td:first-of-type{min-width:60px}
}
</style>
</head>
<body>
<header>
<svg width="25" height="25" viewBox="0 0 24 24" fill="none" stroke="#abd3ff" stroke-linejoin="round" stroke-width="1.5"><path d="M2 7l10-5 10 5-10 5zM2 12l10 5 10-5M2 17l10 5 10-5"/></svg>
<h1><strong>Ditto</strong><span> Inside a talking portrait</span></h1>
<div class="seg" role="group" aria-label="Pipeline"><button id="trainMode">Training</button><button id="inferMode">Inference</button></div>
<small>Interactive simulation</small>
<button id="help">Guide<span id="more"> &amp; sources</span></button><a href="https://arxiv.org/html/2411.19509v3" rel="noopener" target="_blank">Paper ↗</a></header>
<main>
<aside>
<div class="tour">
<div id="index-title" class="row between"><h2>Walkthrough</h2><button id="play" data-act="play">▶ Play flow</button></div>
<div class="index"><svg id="route" role="img" aria-label="The portrait branches into shape and appearance. The original audio travels separately to the player."></svg><nav id="stages" aria-label="Model stages"></nav></div>
<section id="lesson" data-panel>
<div class="eyebrow" id="group"></div><h2 id="chapter"></h2>
<p id="bodycopy"></p>
<div id="extra"></div><div id="example"></div><p id="fine"></p>
</section>
</div>
<div class="row bottom"><button data-act="back" id="back" aria-label="Previous chapter">←</button><span id="number"></span><button class="primary" data-act="next" id="next">Continue <kbd>Space</kbd> →</button></div>
</aside>
<section id="workspace">
<div id="topbar">
<div class="row" id="trainTools"><button id="openLab" aria-haspopup="dialog">Loss lab <span id="topLoss"></span> ↗</button><button data-update>Update weight</button><button data-restart>Reset</button></div>
<div class="row" id="speechTools"><span class="eyebrow">Speech</span><div class="seg" id="sounds"><button data-sound="ma">“ma”</button><button data-sound="oo">“oo”</button><button data-sound="quiet">Silence</button></div></div>
<div class="seg"><button id="focus">Stage view</button><button id="all">Full model</button></div>
</div>
<div id="scene">
<canvas tabindex="0" id="model" aria-label="Interactive three-dimensional model diagram. Drag to rotate, pan with Shift and drag, or use the zoom buttons."></canvas>
<div id="legend"><span><i style="--c:#5699e2"></i>Identity</span><span><i style="--c:#ec9c36"></i>Speech</span><span><i style="--c:#9b75d5"></i>Motion</span><span><i style="--c:#29a999"></i>Pixels</span></div>
<div id="tools">
<button id="plus" title="Zoom in (+)" aria-label="Zoom in"></button><button id="minus" title="Zoom out (−)" aria-label="Zoom out"></button><button id="reset" title="Reset camera (R)" aria-label="Reset camera"></button><button id="expand" title="Enlarge model view" aria-label="Enlarge model view"></button>
</div>
<div id="hint">Drag to rotate · Scroll to zoom · Click a block to inspect</div><div id="zoom"></div>
<div id="tip" hidden></div><div id="inspect" hidden><span></span><button aria-label="Close inspection">×</button></div>
</div>
<div id="stageRead">
<div id="meter"></div><div class="trace" id="trace"></div><div id="follow" aria-live="polite"></div>
<div id="strip"><div><div id="stamp" class="eyebrow">200 ms of speech</div><button id="framesPlay">▷ Play frames</button></div><div id="frames" aria-label="Follow one frame"></div></div>
</div>
</section>
</main>
<dialog id="lab" aria-labelledby="labTitle">
 <div class="row between labHead"><h2 id="labTitle">Loss lab</h2><div class="row"><span class="eyebrow">5 frames · 1 weight</span><button id="closeLab">Close</button></div></div>
 <p>Follow one jaw coordinate. The blue target comes from the clip. The purple estimate comes from a tiny predictor. The errors and gradients below are calculated in your browser.</p>
 <div class="labActions"><label for="labNoise">Noise fraction</label><input type="range" id="labNoise" min="0" max="100" value="50"><output for="labNoise" id="labPct"></output><button data-update class="primary">Update weight</button><button data-restart>Reset</button></div>
 <div id="summaryLoss" aria-live="polite"></div>
 <div class="scrollTable"><table class="objective"><thead><tr><th>Term</th><th>Error to average</th><th>Now</th><th>Next</th></tr></thead>
 <tbody>
 <tr><th>Motion</th><td>(pᵢ − yᵢ)²</td><td></td><td></td></tr>
 <tr><th><label><input type="checkbox" data-loss="velocity">Velocity</label></th><td>(Δpᵢ − Δyᵢ)²</td><td></td><td></td></tr>
 <tr><th><label><input type="checkbox" data-loss="acceleration">Acceleration</label></th><td>(Δ²pᵢ − Δ²yᵢ)²</td><td></td><td></td></tr>
 <tr><th><label><input type="checkbox" data-loss="initial">Initial</label></th><td>(p₁ − prior)²</td><td></td><td></td></tr>
 <tr><th><label><input type="checkbox" data-loss="magnitude">Magnitude</label></th><td>0.0001 × |pᵢ|</td><td></td><td></td></tr>
 </tbody></table></div>
 <p id="tradeoff"></p>
 <p class="muted">Motion stays on. Magnitude is optional in the released trainer. An unchecked term contributes no error or gradient. Changing the noise or terms restarts the weight at 0.30 for a fair comparison. Reset restores all defaults.</p>
 <h3>Follow the numbers</h3>
 <p id="toyFormula"></p>
 <div class="scrollTable"><table id="numbers"><thead><tr><th>Frame</th><th>1</th><th>2</th><th>3</th><th>4</th><th>5</th></tr></thead><tbody></tbody></table></div>
 <p class="muted">A difference appears under its final frame. Δpᵢ = pᵢ − pᵢ₋₁ and Δ²pᵢ = pᵢ − 2pᵢ₋₁ + pᵢ₋₂. The first prediction also compares with the prior pose of 0.04. The loss uses unrounded values.</p>
 <details><summary>How the gradient changes this weight</summary>
  <p>For each active term, multiply each residual by 2 and divide by the number of residuals in that term. Distribute it back to the predictions that produced it. Position sends it to one frame, velocity uses [−1, 1] and acceleration uses [1, −2, 1]. The initial term affects only frame 1. If enabled, magnitude contributes 0.0001 × sign(pᵢ) / 5 to each output gradient, with zero at pᵢ = 0.</p>
  <p id="derivation"></p>
  <p>The predictor is pᵢ = 0.5 mₜ,ᵢ + w aᵢ. The derivative of pᵢ with respect to w is the audio value aᵢ. Add the five products (∂L/∂pᵢ) × aᵢ to get ∂L/∂w. Press <b>Update weight</b> to apply one gradient descent step and run the same batch again. The demo stops after 16 updates. By then changes can be too small to see at five decimals.</p>
 </details>
 <details id="fullObjective"><summary>How Ditto calculates the full loss</summary>
  <p>Let p be predicted clean motion, y be the extracted motion and r be the preceding pose. With batch size B, each of p and y has shape B × 80 × 265. The model directly predicts clean motion. The noise sample supplies corruption during training.</p>
  <div class="equation">Lᵈ = MSE(p, y)<br>Lᵗ = MSE(Δp, Δy) + MSE(Δ²p, Δ²y)<br>Lⁱⁿⁱ = MSE(p₁, r)<br>L = Lᵈ + Lᵗ + Lⁱⁿⁱ</div>
  <p>The differences use frame steps, with 80 positions, 79 velocities, 78 accelerations and one starting comparison per example. In the <a href="https://github.com/antgroup/ditto-talkinghead/blob/train/MotionDiT/src/models/modules/diffusion.py#L255-L349" target="_blank" rel="noopener">released loss function</a> each term averages over batch, valid time positions and channels within each group. The code sums the group losses. The starting comparison is enabled by <code>use_last_frame_loss</code>.</p>
  <p><b>Six groups</b> use zero-based slices with the final index excluded. S is scale [0,1), P is pitch [1,67), Y is yaw [67,133), R is roll [133,199), T is translation [199,202) and E is expression [202,265).</p>
  <p>The released trainer supports fixed group weights and optional channel weights on squared errors before the mean. The default group weights are 1. The optional <code>use_reg_loss</code> adds 0.0001 × mean(|p|) per non-scale group. It is disabled by default. Enable Magnitude to include it for the example jaw coordinate.</p>
  <p>The <a href="https://arxiv.org/html/2411.19509v3#S3.SS2.SSS2" target="_blank" rel="noopener">paper’s loss section</a> describes adjusting group weights with a softmax of changes in loss across epochs. Chapter 9 shows example scores exp(δᵍ) / Σ exp(δʰ) from hypothetical changes [0.08, −0.10, 0.04, −0.08, 0.13, −0.03]. For instance, the scale adjustment is exp(0.08) divided by the sum of all six exponentials, about 0.179. These are adjustment coefficients. The paper leaves the exact weight update rule unspecified.</p>
 </details>
 <details><summary>What goes into the real training batch</summary>
  <p><a href="https://github.com/antgroup/ditto-talkinghead/blob/train/prepare_data/prepare_data.sh#L27-L65" target="_blank" rel="noopener">Preprocessing</a> extracts face crops, synchronized audio, HuBERT features, motion, eyes and emotion. The <a href="https://github.com/antgroup/ditto-talkinghead/blob/train/README.md#-data-preparation" target="_blank" rel="noopener">training guide</a> uses <code>data_info.json</code> to map each MP4 to its outputs. Feature extraction saves original and mirrored data in arrays, then <code>data_list.json</code> indexes the clips. A shot needs at least 81 aligned frames for an 80-frame window plus its prior.</p>
  <p>The <a href="https://github.com/antgroup/ditto-talkinghead/blob/train/MotionDiT/src/datasets/s2_dataset_v2.py#L208-L262" target="_blank" rel="noopener">loader</a> builds 1,103 values per frame from 1,024 speech features, 8 averaged emotion scores, 2 eyelid values, 6 gaze values and 63 shape coordinates. Shape comes from one frame sampled from the same video. The prior is a separate 265-value vector. The paper calls the aligned auxiliary controls enhanced conditional signals (ECS) and the repeated prior an initial conditional signal (ICS).</p>
  <p>Trim cuts before sampling. Drop clips with broken face tracks and check speech alignment. Split by speaker before augmentation if you want to measure generalization to new identities. Keep mirrors in the same split as their source.</p>
 </details>
 <details><summary>Inside the transformer, optimizer and validation loop</summary>
  <p>For each example sample t uniformly from 0 to 999 on a cosine schedule. Form mₜ = √ᾱₜ y + √(1 − ᾱₜ) ε with Gaussian ε. A single training pass learns to undo the sampled corruption. The slider controls 1 − ᾱₜ directly with fixed example noise.</p>
  <p>Concatenate a repeated prior to noisy motion, then project 530 → 512. The condition projects 1,103 → 512 and passes through two encoder layers. Condition dropout replaces conditioning with learned nulls for 20% of examples. Two timestep tokens extend the context to 82 rows. Time also modulates network activations through FiLM.</p>
  <p>Eight decoder blocks use eight attention heads, a 1,024-wide feed-forward layer and dropout of 0.1. The output projection maps 512 → 265. See the <a href="https://github.com/antgroup/ditto-talkinghead/blob/train/MotionDiT/src/models/LMDM.py#L27-L52" target="_blank" rel="noopener">model settings</a> and <a href="https://github.com/antgroup/ditto-talkinghead/blob/train/MotionDiT/src/models/modules/model.py#L265-L360" target="_blank" rel="noopener">forward pass</a>.</p>
  <p>Each optimizer step takes a batch of clips. Evaluate the loss, clear old gradients, backpropagate and use Adan to update the motion decoder. An epoch is one pass through the training set. The pretrained extractors supply targets and conditions. The renderer is used for evaluation and inference. Pixel reconstruction, perceptual, adversarial and lip-sync losses are absent from this motion objective.</p>
  <p>The <a href="https://arxiv.org/html/2411.19509v3#S4.SS1" target="_blank" rel="noopener">paper</a> reports about 50 hours from 330 identities, eight A100 GPUs, batch size 1,024, 500 epochs, learning rate 0.0001 and weight decay 0.02. It selects a model by evaluating lip sync after rendering. The <a href="https://github.com/antgroup/ditto-talkinghead/blob/train/MotionDiT/src/trainers/trainer.py#L141-L243" target="_blank" rel="noopener">released loop</a> logs epoch means and saves checkpoints. The ranking in chapter 12 uses invented scores for illustration.</p>
 </details>
 <details><summary>What changes when you switch to inference</summary>
  <p>During training, the video provides a known answer for every frame. The denoiser sees a noisy version of that answer and learns from its prediction errors. A checkpoint stores the learned weights.</p>
  <p>In a live session there is no target video. The portrait supplies identity, appearance and the initial pose. Incoming speech and control values guide repeated denoising with the saved weights. The renderer turns predicted motion into video. There is no need to compute a training loss or update the weights for your portrait.</p>
 </details>
</dialog>
<dialog id="about">
<div class="row between"><h2>Explore Ditto</h2><button id="close">Close</button></div>
<p><b>Training</b> follows a clip from face tracking through a weight update and checkpoint selection. Each frame button pairs the blue target on the left with the purple estimate on the right. Select a frame to trace it through the charts. In chapters 4 and 5, change the noise. Open <b>Loss lab</b> to inspect the calculations, the model architecture and the training sources.</p>
<p>The training lesson uses five frames, one jaw coordinate and a one-weight predictor. The software calculates its losses and gradients. The full transformer and its data are illustrated. Mouth drawings are clipped to the visible range, while the math retains all values.</p>
<p><b>Inference</b> starts with a single portrait. Pick a sound, then a frame. Its timestamp stays selected as you move from speech to motion to video. The original audio also travels straight to playback.</p>
<p><b>Play flow</b> plays the active pipeline. <b>Continue</b> or Space advances one chapter. Click Input, Change or Output to follow a shorter part of a chapter. Play frames slows the five frames down for inspection.</p>
<p>Drag to rotate the model. Shift-drag or right-drag to move it. Pinch, scroll or press + and − to zoom. R resets the view. Click a tensor to enlarge it. Hover or tap its cells for sample values. Escape returns to the chapter.</p>
<p><b>How to read the examples.</b> A tensor is a grid of numbers. The labels show model dimensions. Most grids display only a small sample of those numbers. The voice is a synthetic waveform. The inference demo computes eight frequency amplitudes from it and averages each pair of 20 ms readings. These explain the timing of HuBERT’s learned features. They are illustrative substitutes.</p>
<p>The face, feature volumes, hidden values, denoising and mouth shapes are simplified illustrations. This local lesson uses no microphone, neural weights, tracking or remote inference. The inference example assumes a warmed-up stream with a 75-frame overlap. The animation runs slowly so you can examine it.</p>
<p><a href="https://arxiv.org/html/2411.19509v3#S3" target="_blank" rel="noopener">Ditto paper</a><a href="https://github.com/antgroup/ditto-talkinghead" target="_blank" rel="noopener">Inference code</a><a href="https://github.com/antgroup/ditto-talkinghead/tree/train" target="_blank" rel="noopener">Training code</a><a href="https://bbycroft.net/llm" target="_blank" rel="noopener">Design reference</a></p>
</dialog>
<script>
'use strict';
function makeSpeechExample(syllable = 'ma') {
  // Synthetic 16 kHz mono PCM. The center 200 ms is the five-frame update.
  const samples = new Float32Array(6480);
  const audio = samples.subarray(1920, 5120);
  const quiet = syllable === 'quiet', round = syllable === 'oo';
  const hz = [150, 300, 450, 600, 750, 900, 1200, 1500];
  const hum = [0.59, 0.46, 0.16, 0.07, 0.02, 0.03, 0.02, 0.01];
  const vowel = round
    ? [0.79, 0.94, 0.29, 0.15, 0.21, 0.42, 0.06, 0.04]
    : [0.68, 0.48, 0.34, 0.53, 0.92, 0.39, 0.74, 0.27];
  const gain = 0.20;
  const radians = hz.map(f => 2 * Math.PI * f / 16000);
  const ramp = (ms, start, end) => {
    const t = Math.max(0, Math.min(1, (ms - start) / (end - start)));
    return t * t * (3 - 2 * t);
  };

  if (!quiet) {
    // Each tone repeats after 320 samples. Mix two reusable cycles under the
    // changing envelope instead of recomputing eight tones at every sample.
    const cycle = Array.from({length:320}, (_, n) => {
      let start=0, end=0;
      for(let k=0;k<hz.length;k++){
        const wave=Math.sin(n*radians[k]+0.78*k*k);
        start+=hum[k]*wave;
        end+=vowel[k]*wave;
      }
      return [start,end];
    });
    for (let n = 0; n < samples.length; n++) {
      const ms = (n - 1920) / 16;
      const blend = round ? 1 : ramp(ms, 42, 112);
      const amplitude = ramp(ms, -65, 25) * (1 - ramp(ms, 148, 272))
        * (0.46 + 0.54 * ramp(ms, 30, 125)) * (0.94 + 0.06 * Math.cos(ms / 11));
      const [start,end]=cycle[n % cycle.length];
      samples[n] = gain * amplitude * (start + blend*(end-start));
    }
  }

  // Illustrative channels, not learned HuBERT activations. Each 20 ms block
  // contains whole cycles of all eight tones. Scale Fourier magnitudes to 0–1.
  function channels(block) {
    if(quiet)return Array(hz.length).fill(0);
    return radians.map(w => {
      let re = 0, im = 0;
      for (let n = 0; n < 320; n++) {
        const x = audio[block * 320 + n];
        re += x * Math.cos(w * n);
        im += x * Math.sin(w * n);
      }
      return Math.min(1, 2 * Math.hypot(re, im) / (320 * gain));
    });
  }
  // Training only draws the waveform. Compute the spectra on first use.
  let pairs, features;

  // Authored examples in the same 40 ms slots. 1 means widest or most open.
  const opening = quiet ? [0, 0, 0, 0, 0] : round ? [0.20, 0.35, 0.46, 0.43, 0.32] : [0, 0.13, 0.68, 1, 0.76];
  const lipWidth = quiet ? Array(5).fill(0.78) : round ? [0.57, 0.44, 0.36, 0.35, 0.42] : [0.80, 0.81, 0.91, 0.98, 0.92];
  const phase = quiet ? Array(5).fill('Resting lips') : round
    ? ['Lips rounding', 'Narrow opening', 'Rounded vowel', 'Hold the vowel', 'Lips relaxing']
    : ['Closed lips', 'Lips parting', 'Jaw lowering', 'Open vowel', 'Jaw relaxing'];
  return {
    samples, audio, opening, lipWidth, phase,
    get pairs(){
      if(!pairs)pairs=Array.from({length:5},(_,i)=>[channels(2*i),channels(2*i+1)]);
      return pairs;
    },
    get features(){
      if(!features)features=this.pairs.map(([a,b])=>a.map((v,k)=>(v+b[k])/2));
      return features;
    }
  };
}
function drawPortrait(ctx,x,y,size,opts={}) {
  const c=ctx;
  c.save();
  c.translate(x,y); c.scale(size/200,size/200);
  c.beginPath(); c.rect(0,0,200,200); c.clip();
  c.lineJoin='round'; c.lineCap='round';
  const paint=(d,fill,stroke,w=1)=>{
    const path=new Path2D(d);
    if(fill){c.fillStyle=fill;c.fill(path)}
    if(stroke){c.lineWidth=w;c.strokeStyle=stroke;c.stroke(path)}
  };
  const oval=(x,y,a,b,f)=>{
    c.beginPath(); c.ellipse(x,y,a,b,0,0,Math.PI*2); c.fillStyle=f; c.fill();
  };
  const grad=(x,y,X,Y,...colors)=>{
    const g=c.createLinearGradient(x,y,X,Y);
    colors.forEach((v,i)=>g.addColorStop(i/(colors.length-1),v));
    return g;
  };
  const limit=n=>Math.min(1,Math.max(0,n));
  const a=limit(opts.opening??0), w=7+9*limit(opts.lipWidth??.78);
  const jaw=137+4*a, b=114+8*a;
  const hair=grad(34,30,161,145,'#513331','#301f24','#1b1922');
  c.fillStyle=grad(0,0,180,218,'#fff6df','#edf5f3','#c1dadc');
  c.fillRect(0,0,200,200);
  if(opts.crop){c.translate(100,100); c.scale(1.55,1.55); c.translate(-100,-84)}
  paint('M106 13C69 6 41 25 39 73C38 116 31 144 13 163Q31 159 38 150L30 178H176Q157 148 163 104C170 42 150 14 106 13',hair);
  paint('M81 119Q84 147 73 150L32 164L83 213H117L169 164L127 150Q117 146 119 119Z',grad(90,132,100,177,'#b76548','#e8a376','#f9ca98'));
  paint('M43 159L72 150L100 188L128 150L157 159L155 215H35Z','#fffbeb');
  for(const s of [1,-1]){
    c.save(); c.translate(100,0); c.scale(s,1);
    paint('M-25 144L-72 159Q-97 166 -108 206H-3Z',grad(-87,176,-30,151,'#135568','#218181','#10596b'));
    paint('M-25 144L-44 161L-32 165L-41 171L-8 205H-1Z','#33918b');
    paint('M-66 177L-57 205M-25 145L-3 200',null,'#104c5866',1.6);
    c.restore();
  }
  c.translate(100,89);c.rotate((opts.tilt||0)*Math.PI/180);c.translate(-100,-89);
  for(const t of [56,144]){
    oval(t,91,7,12,'#d78864');oval(t,91,3,7,'#ad614a');
    oval(t,103,3,3,'#f2c461');oval(t-.6,102,1.4,1.4,'#fff6c6');
  }
  const outline='M55 74Q54 28 99 28Q146 26 145 74L142 99C138 120 114 '+jaw+' 100 '+jaw+'S62 120 58 99Z';
  paint(outline,grad(52,86,148,69,'#cd7a56','#f6ba87','#ffcf9f','#f4b283','#d98460'));
  for(const s of [1,-1]){
    c.save(); c.translate(100,0); c.scale(s,1);
    const blush=c.createRadialGradient(-28,99,1,-28,99,16);
    blush.addColorStop(0,'#e477666b');blush.addColorStop(1,'#ef806500');
    oval(-28,99,15,10,blush);
    paint('M-36 75Q-29 66 -11 72Q-7 75 -12 75Q-28 71 -36 75','#50302a');
    paint('M-33 84Q-25 73 -14 83L-12 86Q-22 79 -33 84','#c97658');
    paint('M-32 84Q-23 76 -13 85Q-22 91 -32 84','#fff4df');
    oval(-22,84,4,4,'#663c2e');oval(-22,83.9,2.8,2.9,'#241923');oval(-23,82.8,1.15,1.1,'#fffbea');
    paint('M-35 81Q-32 83 -30 82Q-22 76 -12 85Q-22 78 -31 85Z','#372128');
    paint('M-30 87Q-23 91 -17 88',null,'#c1785b',.75);
    c.restore();
  }
  paint('M97 86Q96 97 93 99Q94 102 100 102L107 99Q99 101 97 98Z','#d28361');
  paint('M99 92L99 98',null,'#ffdcad',2.4);
  oval(100,b+5,9,1.6,'#bc694846');
  c.save(); c.translate(100,113); c.scale(w/14,1);
  if(opts.smile)paint('M-18 -4 Q-14 0 -10 0 M18 -4 Q14 0 10 0',null,'#a23e37',1.45);
  paint('M-14 -1Q-7 -2 -3 -3L0 -2L3 -3Q8 -2 14 -1Q0 '+(9+14*a)+' -14 -1','#b94948');
  paint('M-14 -1Q0 '+(-.6-a*5)+' 14 -1Q0 '+(3+16*a)+' -14 -1','#5e2429');
  if(a>.2)paint('M-10 -1Q0 '+(-.6-4*a)+' 10 -1Q0 '+(5*a)+' -10 -1','#fff8e7');
  paint('M-5 '+(3+7*a)+'h8',null,'#f49481',1.1);
  c.restore();
  paint('M56 90Q46 82 42 111Q30 61 51 32Q71 4 111 14Q146 11 159 56L154 107Q151 76 141 75Q130 54 111 41Q94 62 59 65Z',hair);
  paint('M42 72Q73 61 112 32M49 52Q64 25 102 23M123 26Q143 36 151 64',null,'#a373564b',2.1);
  if(opts.warp){
    c.save(); c.clip(new Path2D(outline));
    for(const vertical of [true,false]){
      c.beginPath();
      for(let u=40;u<165;u+=7){
        for(let v=30;v<165;v+=2){
          const xx=(vertical?u:v)-100, yy=(vertical?v:u)-113;
          const k=Math.exp(-xx*xx/460-yy*yy/280);
          const X=100+xx*(1+(w/14-1)*k),Y=113+yy+a*k*(3+7*Math.tanh(yy/7));
          if(v===30)c.moveTo(X,Y);else c.lineTo(X,Y);
        }
      }
      c.strokeStyle=vertical?'#175bdbad':'#7034cead'; c.lineWidth=.77; c.stroke();
    }
    c.restore();
  }
  if(opts.mesh||opts.landmarks){
    const pts=[[63,75],[80,70],[100,77],[120,70],[137,75],[71,85],[83,85],[117,85],[129,85],[65,101],[100,100],[135,101],[100-w,112],[100,111-a],[100+w,112],[100,b],[76,121],[124,121],[89,jaw-5],[100,jaw],[111,jaw-5]];
    if(opts.mesh)for(const chain of [[0,1,2,3,4,11,17,20,19,18,16,9,0],[0,5,6,2,7,8,4],[1,6,10,7,3],[5,9,12,13,14,11,8],[2,10,13],[12,15,14,17],[16,12,10,14],[18,15,20],[15,19]]){
      paint('M'+chain.map(i=>pts[i].join(' ')).join('L'),null,'#3555bbcc',.95);
    }
    pts.forEach(([u,v])=>{oval(u,v,2.4,2.4,'white');oval(u,v,1.6,1.6,'#2254cf')});
    if(opts.landmarks){c.setLineDash([5,3]);c.strokeStyle='#2277e7';c.lineWidth=1.6;c.strokeRect(40,24,120,120)}
  }
  c.restore();
}
// An educational scalar example. These values, linear noise schedule, linear
// predictor and SGD update are illustrative. They do not run the trained DiT.
function makeToyTraining({step=50,noise=1,initial=true,velocity=true,acceleration=true,magnitude=false,iteration=0}={}) {
  const limit=(v,fallback,max)=>Number.isFinite(+v)?Math.max(0,Math.min(max,+v)):fallback;
  step=limit(step,50,100);
  noise=limit(noise,1,2);
  iteration=Math.floor(limit(iteration,0,32));
  const target=[.07,.22,.63,.90,.73],previous=.04;
  const audio=[.18,.42,.83,.93,.64],epsilon=[.62,-.39,.26,-.83,.34];
  const alphaBar=1-step/100;
  const signalScale=Math.sqrt(alphaBar),noiseScale=noise*Math.sqrt(1-alphaBar);
  const noisy=target.map((m,i)=>signalScale*m+noiseScale*epsilon[i]);
  const enabled={clean:true,velocity:!!velocity,acceleration:!!acceleration,initial:!!initial,magnitude:!!magnitude};
  const delta=x=>x.slice(1).map((v,i)=>v-x[i]);
  const subtract=(x,y)=>x.map((v,i)=>v-y[i]);
  const velocityTarget=delta(target),accelerationTarget=delta(velocityTarget);
  const kernels={clean:[1],velocity:[-1,1],acceleration:[1,-2,1],initial:[1]};
  function evaluate(weight) {
    const prediction=noisy.map((v,i)=>.5*v+weight*audio[i]);
    const error=subtract(prediction,target);
    const velocityPrediction=delta(prediction),accelerationPrediction=delta(velocityPrediction);
    const residuals={clean:error,velocity:subtract(velocityPrediction,velocityTarget),
      acceleration:subtract(accelerationPrediction,accelerationTarget),initial:[prediction[0]-previous]};
    const terms={},loss={total:0},grad=target.map(()=>0);
    for(const key of Object.keys(kernels)) {
      const residual=residuals[key],n=residual.length;
      terms[key]=residual.map(r=>r*r);
      loss[key]=terms[key].reduce((s,v)=>s+v,0)/n;
      if(!enabled[key])continue;
      loss.total+=loss[key];
      // Each finite-difference residual contributes to the 1, 2 or 3
      // neighboring predictions that produced it, including endpoints.
      residual.forEach((r,i)=>kernels[key].forEach((k,j)=>{grad[i+j]+=2*k*r/n}));
    }
    // Optional magnitude prior from the released code, for a non-scale coordinate.
    terms.magnitude=prediction.map(p=>.0001*Math.abs(p));
    loss.magnitude=terms.magnitude.reduce((s,v)=>s+v,0)/prediction.length;
    if(enabled.magnitude){
      loss.total+=loss.magnitude;
      prediction.forEach((p,j)=>{grad[j]+=.0001*Math.sign(p)/prediction.length});
    }
    const weightGrad=grad.reduce((sum,g,i)=>sum+g*audio[i],0);
    return {prediction,error,velocityPrediction,accelerationPrediction,terms,loss,grad,weightGrad};
  }
  const lr=.18;
  let weight=.30;
  for(let i=0;i<iteration;i++)weight-=lr*evaluate(weight).weightGrad;
  const current=evaluate(weight),nextWeight=weight-lr*current.weightGrad;
  const next=evaluate(nextWeight);
  return {step,noise,iteration,alphaBar,signalScale,noiseScale,epsilon,target,previous,audio,noisy,
    velocityTarget,accelerationTarget,enabled,weight,lr,...current,nextWeight,
    nextPrediction:next.prediction,nextLoss:next.loss};
}
const $=s=>document.querySelector(s), $$=s=>Array.from(document.querySelectorAll(s));
const clamp=(x,a=0,b=1)=>Math.max(a,Math.min(b,x)), mix=(a,b,t)=>a+(b-a)*t;
const arr=(n,fn)=>Array.from({length:n},(_,i)=>fn(i)), fmt=x=>x.toFixed(3);
const palettes={
 I:['#eff7ff','#4182ce','#205489'], A:['#fff6dc','#f1a82d','#a1610a'],
 M:['#f2eaff','#9169d5','#6944a5'], V:['#e4faf3','#24ab96','#0a756a'], N:['#eff2f6','#92a1b2','#455a70']
};
const inferStages=[
 ['Align portrait','Portrait · Once per session','Straighten the reference face','Even a slightly tilted photo changes where the mouth sits. Face detection finds a box, then landmarks locate the eyes, nose and lips. Ditto aligns the crop and saves the inverse transform so the face will fit back into the photo.'],
 ['Encode the face','Portrait · Once per session','Split appearance from shape','The appearance encoder saves visual features such as texture. The motion extractor supplies 21 three-dimensional points, a starting expression and head pose. The blue connections carry this information to different parts of the model.'],
 ['Buffer speech','Speech · Every 200 ms','Keep the neighboring sounds','For each update, Ditto reads a wider interval than it advances. The central 200 ms supplies five new time slots. The surrounding audio helps distinguish a closing mouth from an opening one. An unmodified copy waits for playback.'],
 ['HuBERT encoder','Speech · Time alignment','Turn sound into time-aligned numbers','HuBERT produces contextual speech features. The streaming code selects ten useful vectors, then averages each adjacent pair. This gives one vector for each 40 ms frame. Inspect the grid to follow the arithmetic.'],
 ['Conditioning','Speech + identity','Give each sound a face','At each time step the model joins the sound vector with facial geometry, eye information and an emotion label. It repeats the portrait features across time. Starting motion enters the transformer separately.'],
 ['Motion diffusion','Motion · Rolling prediction','Turn noise into movement','A diffusion transformer uses the conditions to refine a noisy sequence of 265 motion values per frame. Overlapping predictions are blended before release. Move the denoising slider to see an illustrative motion estimate settle.'],
 ['Neural rendering','Video · Once per frame','Move the saved appearance','The renderer compares the reference points with their new positions. A warp field moves the saved appearance features, then a decoder creates pixels. The saved alignment places the face back in the original scene.'],
 ['Sync & playback','Video + original speech','Play the frame with its sound','The original audio bypasses motion generation. The player holds it until the matching video is available. Each 640-sample interval gets one frame. Both tracks advance on the same clock.']
];
const speechExamples=new Map();
function speechExample(key){
 if(!speechExamples.has(key))speechExamples.set(key,makeSpeechExample(key));
 return speechExamples.get(key);
}
let sound='ma',D=speechExample(sound),frame=3,stage=0,phase=0,steps=10,channel=4,happy=false;
let whole=false,pinned=null,pinHit=null,hover=null,auto=false,cycling=false,phaseTime=0,frameTime=0;
const frequencies=[150,300,450,600,750,900,1200,1500];
const speechLabel=()=>sound==='quiet'?'Silence':sound==='ma'?'“ma”':'“oo”';
const openness=(f=frame,step=steps)=>clamp(D.opening[f]+(.55*Math.sin(4.35*f+2.7)+.3*Math.cos(4*f))*((10-step)/9)**1.2);
const pose=(f=frame,more={})=>({opening:openness(f),lipWidth:clamp(D.lipWidth[f]+(happy?.16:0)),tilt:[-1.5,-.4,1,1.25,.3][f],smile:happy,...more});
const chapterReadout=()=>{
 const f=frame,t=40*f,s=640*f,[a,b]=D.pairs[f],v=D.features[f][channel],q=frequencies[channel];
 const ph=steps===10?D.phase[f]:'Intermediate estimate', pct=Math.round(100*openness());
 return [
 ['Crop and rescale','512 × 512 → 256 × 256','The face encoders read a smaller RGB copy. One red value of '+Math.round(grid(ids.pixels).get(3,7)*255)+' becomes '+fmt(grid(ids.pixels).get(3,7))+' after division by 255.','The red, green and blue values come from the illustrated portrait. Click the grid to inspect one.',
 ['Portrait','One RGB image'],['Detect & align','106 → 203 landmarks'],['Face input','3 × 256 × 256 values']],
 ['Two paths','21 points × 3 coordinates = 63','Shape and eye state guide the motion model. The renderer reuses appearance data for every frame. Changing the speech leaves this stage alone.','The drawn dots illustrate learned points. Their locations are schematic.',
 ['Face crop','Normalized RGB'],['Extract features','Appearance + geometry'],['Cache once','Shape, texture, initial pose']],
 ['Audio window',t+'–'+(t+40)+' ms · frame '+(f+1),'This frame covers samples '+s+'–'+(s+639)+' of the current update. The entire window contains 1,920 previous + 3,200 current + 1,360 following samples.','The 85 ms after the center includes 80 ms of right context and 5 ms of extra encoder input.',
 ['Mono waveform','16,000 samples / sec'],['Keep context','120 + 200 + 85 ms'],['One window','6,480 samples · hop 3,200']],
 ['Feature averaging',q+' Hz · example channel '+(channel+1),'('+fmt(a[channel])+' + '+fmt(b[channel])+') ÷ 2 ≈ '+fmt(v)+'. The pair covers '+t+'–'+(t+40)+' ms. Compare a second sound at this same timestamp.','The demo measures eight frequency bands. Real HuBERT learns 1,024 channels. Only the averaging operation is shared.',
 ['Audio window','405 ms with context'],['Pair & average','10 useful vectors → 5'],['Time-aligned features','5 × 1,024 values']],
 ['Channel packing','1,024 + 8 + 2 + 6 + 63 = 1,103','At '+t+' ms, audio channel '+(channel+1)+' keeps its value '+fmt(v)+'. Emotion is '+(happy?'happy':'neutral')+'. Eye openness, gaze and face shape fill the remaining positions.','The release orders these channels as audio, emotion, eye opening, pupil position and shape.',
 ['5 audio rows','Plus face and controls'],['Join columns','1,103 values per row'],['Rolling window','75 retained + 5 new rows']],
 ['Motion estimate','Step '+steps+' / 10 · '+pct+'% open',ph+'. Each motion row contains 1 scale, 198 rotation values, 3 translations and 63 expression values. Only 5 new rows advance after warm-up.','The opening percentage is an illustrative measurement. The real model predicts a motion vector. The first streaming window initializes history.',
 ['80 × 1,103','Conditions + initial motion'],['Denoise & blend','80 × 265 motion values'],['New movement','5 frames × 265 values']],
 ['Render the frame','Frame '+(f+1)+' · '+pct+'% open',ph+'. The jaw and lips change with the selected time. The hair, clothes and background come from the same source. Switch between “ma” and “oo” to compare lip shape.','The drawn mesh illustrates feature warping. Ditto actually warps a learned 3D feature volume.',
 ['Appearance + motion','Reference and target points'],['Warp & decode','512 × 512 face region'],['Composite','Replace region in portrait']],
 ['Playback clock','Frame '+(f+1)+' · '+t+' ms','Frame '+(f+1)+' matches samples '+s+'–'+(s+639)+'. After these five frames, the next update begins at 200 ms. Startup also includes buffering, processing and delivery.','Play frames slows down the example. The sound is visualized as a waveform. No audio is sent to your speakers.',
 ['Two tracks','5 frames + 3,200 samples'],['Match timestamps','40 ms per frame'],['Live playback','25 frames per second']]
 ][stage];
};
// Coordinates live in a single 3D scene. The camera follows the active chapter.
const blocks=[],ids={},links=[],gap=580;
function block(id,s,x,y,w,h,z,role,kind,name,shape,part=1){
 const b={id,s,x,y:s*gap+y,w,h,z,role,kind,name,shape,part};
 ids[id]=b;blocks.push(b);
}
function connect(s,t,role,via=0){links.push({s:ids[s],t:ids[t],role,via});}
const bp=(id,s,x,y,k,name,desc,p,role='I',n=158)=>block(id,s,x,y,n,n,9,role,k,name,desc,p);
const mat=(id,s,x,y,w,h,role,name,shape,part=1,z=10)=>block(id,s,x,y,w,h,z,role,'matrix',name,shape,part);
const waveBlock=(id,s,x,y,w,h,name,shape,p)=>block(id,s,x,y,w,h,7,'A','wave',name,shape,p);
bp('portrait',0,-264,-120,'raw','Portrait','one image',0);
bp('marks',0,0,-120,'land','Detect landmarks','align eyes + mouth',1);
bp('crop',0,264,-120,'crop','Aligned crop','512 × 512',1);
block('channels',0,204,130,169,126,50,'I','channels','Split RGB','3 color planes',1);
mat('pixels',0,-145,130,345,126,'I','Normalized pixels','3 × 256 × 256',2,28);
bp('input',1,-262,-118,'crop','Face input','256 × 256 RGB',0);
mat('app',1,39,-120,244,107,'I','Appearance volume','save for rendering',2,74);
bp('shape',1,-260,133,'mesh','Motion extractor','21 learned points',1);
mat('pts',1,0,132,177,118,'I','Facial geometry','x, y, z for 21 points',2,12);
mat('eyes',1,270,132,162,93,'I','Eye state','2 open + 6 gaze',2);
waveBlock('stream',2,0,-122,607,104,'Incoming samples','16,000 per second',0);
waveBlock('window',2,-129,113,432,110,'Context window','120 + 200 + 85 ms',1);
mat('samples',2,240,114,192,108,'A','PCM samples','6,480 values',2);
waveBlock('wav',3,-198,-126,265,113,'Audio window','405 ms',0);
mat('pairs',3,171,-119,324,118,'A','HuBERT features','10 × 1,024 useful values',1,20);
mat('mean',3,165,126,329,119,'A','Pairwise means','5 × 1,024',2);
block('slice',3,-199,123,253,117,8,'A','pair','One channel','two readings → one',2);
mat('features',4,-271,-109,195,118,'A','Speech vectors','5 × 1,024',0);
mat('identity',4,0,-109,175,112,'I','Geometry + eyes','5 × 71',0);
mat('mood',4,257,-109,162,95,'M','Emotion','5 × 8',0);
block('concat',4,-202,126,304,110,17,'M','concat','Join channels','5 × 1,103',1);
mat('history',4,188,126,311,121,'M','Append to history','80 × 1,103',2,30);
mat('noise',5,-258,-119,205,120,'N','Noisy motion','80 × 265',0,20);
mat('condition',5,10,-119,197,121,'M','Conditions','80 × 1,103',0,18);
mat('denoise',5,275,-119,159,122,'M','Motion DiT','10 iterations',1,50);
mat('motion',5,249,125,202,129,'M','Motion estimates','80 × 265',1,14);
block('blend',5,-8,127,192,104,8,'M','overlap','Blend overlap','75 retained · 5 new',1);
block('mouths',5,-273,127,209,114,8,'M','mouths','Released motion','5 × 265',2);
bp('ref',6,-263,-126,'mesh','Reference','cached geometry',0);
bp('target',6,2,-125,'target','Target','generated points',0,'M');
bp('warp',6,268,-125,'warp','Warp features','3D displacement',1,'M');
mat('volume',6,-265,128,167,114,'I','Appearance','from chapter 2',0,51);
bp('decode',6,268,131,'decode','Decoded face','512 × 512',1,'V');
bp('full',6,0,131,'frame','Composite','original framing',2,'V');
waveBlock('voice',7,-157,-114,390,98,'Buffered audio','3,200 original samples',0);
block('film',7,-155,120,405,101,10,'V','film','Rendered frames','5 frames · 200 ms',0);
block('clock',7,208,-112,240,111,8,'V','clock','Shared clock','0 · 40 · 80 · 120 · 160 ms',1);
bp('output',7,205,116,'frame','Playback','25 frames / sec',2,'V',176);
function route(role,...list){for(let i=1;i<list.length;i++)connect(list[i-1],list[i],role)}
route('I','portrait','marks','crop','channels','pixels');
route('I','input','shape','pts');route('I','input','app');connect('crop','eyes','I',365);
route('A','stream','window','samples');route('A','wav','pairs','mean','slice');
route('A','features','concat');route('I','identity','concat');route('M','mood','concat','history');
route('N','noise','denoise');route('M','condition','denoise','motion','blend','mouths');
route('M','ref','target','warp');route('I','volume','warp');route('V','warp','decode','full');
route('A','voice','clock','output');route('V','film','output');
connect('pixels','input','I');connect('samples','wav','A');connect('mean','features','A');
connect('history','condition','M');connect('mouths','target','M');connect('full','film','V');
connect('app','volume','I',-436);connect('pts','identity','I',-393);
connect('eyes','identity','I',400);connect('stream','voice','A',455);
// A fixed five-frame example keeps each number traceable from the training
// video through the loss and gradient. The full network shapes are labels.
const lessonSettings={step:50,iteration:0,velocity:true,acceleration:true,initial:true,magnitude:false};
let T=makeToyTraining(lessonSettings);
const precise=v=>v.toFixed(5);
const signed=v=>(v>=0?'+':'')+v.toFixed(4);
const terms=['clean','velocity','acceleration','initial','magnitude'];
const termName=['Motion','Velocity','Acceleration','Initial','Magnitude'];
const trainStages=[
 ['Video clips','01 · Dataset','Start with a speaker on video','Ditto learns from many talking videos. Each supplies a voice and the facial motion that went with it. Your single portrait comes later, during inference. Remove cuts, check lip sync and normalize to 25 fps. Crop the face, then extract the audio while keeping both tracks on the same timeline.'],
 ['Motion targets','02 · Supervision','Measure what the face did','LivePortrait extracts facial movement from every frame. Those measurements are the clean target m₀. The model will learn to recover them. Horizontal flips help balance left and right head turns. Repeat the same flip for eye features.'],
 ['Conditions','03 · Build a batch','Pair movement with its clues','HuBERT describes the speech. Additional inputs specify emotion, eyelids, gaze and face shape. The preceding frame supplies starting motion. The training loader samples an 80-frame window with that earlier frame available.'],
 ['Add noise','04 · Forward diffusion','Hide part of the answer','Sample a noise level for each clip. Mix clean motion with Gaussian noise, keeping the clean copy as the answer key. Increase the noise slider to see why the model needs the speech and starting pose.'],
 ['Motion DiT','05 · Forward pass','Recover the clean movement','The transformer combines noisy movement with the preceding pose. Self-attention connects frames. Cross-attention brings in speech and controls. A timestep embedding tells the network how much corruption to expect. One training pass predicts clean motion.'],
 ['Motion loss','06 · Denoising loss','How far off is each frame?','Subtract the target from the prediction. Squaring prevents positive and negative mistakes from canceling. The mean of these squared errors is the denoising loss. A larger miss contributes disproportionately more.'],
 ['Temporal loss','07 · Velocity and acceleration','Did the mouth move on time?','Velocity compares changes between two adjacent frames. Acceleration compares how that change evolves across three frames. Both losses match the real dynamics, so a genuinely fast movement can still be correct.'],
 ['Initial loss','08 · Boundary continuity','Check the start of the clip','The last frame before the sampled window is supplied as context. Compare that pose with the first predicted frame. This extra penalty discourages a visible jump at the beginning of the sequence.'],
 ['Group weights','09 · Motion regions','Balance large and small movements','The 265 values describe different kinds of movement. A scalar scale group and 63 expression values have different ranges. The code averages errors within each group and adds their contributions. The paper describes adaptive weighting across epochs.'],
 ['Total loss','10 · Objective','Combine the training signals','Motion, velocity, acceleration and the initial condition all send gradients to the same network. Toggle a term to exclude it from this example. A smaller total with fewer terms does not imply a better prediction.'],
 ['Weight update','11 · Backpropagation','Send the error backward','Backpropagation computes how changing a weight changes the total loss. The optimizer updates the motion generator. Run a step to compare the new prediction with the same target. The example reuses one clip to make the change easy to see.'],
 ['Validation','12 · Evaluation','Choose a checkpoint','Repeat training over batches and epochs. To assess a checkpoint, generate motion for held-out speech, render it on a face, then evaluate lip sync. A lower training loss alone cannot establish that the lips match unseen audio.']
];
const lossPhrase=()=>terms.filter(k=>T.enabled[k]).map(k=>precise(T.loss[k])).join(' + ');
function trainingLesson(){
 const i=frame,j=Math.max(0,i-1),k=Math.max(0,i-2),x=T.target[i],p=T.prediction[i],a=T.audio[i],u=T.noisy[i],L=T.loss;
 const mean=(arr)=>arr.map(v=>fmt(v)).join('  ');
 return [
  ['80 frames ÷ 25 fps = 3.2 seconds','The strip shows five consecutive frames. Frame '+(i+1)+' starts at '+(40*i)+' ms and lines up with 640 audio samples at 16 kHz.','The paper reports about 50 hours from 330 identities. The examples here are simulated.',['Synchronized MP4','One speaker per shot'],['Prepare both tracks','Face crops + mono speech'],['Aligned sequence','25 timestamps per second']],
  ['1 + 198 + 3 + 63 = 265','Each frame has scale, three rotations with 66 bins each, translation and expression. A single jaw-motion value of <b>'+fmt(x)+'</b> stands in for the vector here.','The 21 canonical 3D points describe shape and travel separately. The training targets are extracted motion estimates.',['Face sequence','Original and flipped'],['Motion extractor','265 values per frame'],['Clean target m₀','B × 80 × 265']],
  ['1,024 + 8 + 2 + 6 + 63 = 1,103','Speech and eyes vary by frame. Average the emotion scores across the window. Repeat the geometry of a random frame from the same video.','B is batch size. The training example uses the preceding frame. Inference starts from the reference image.',['Speech + video','Time-aligned features'],['Join features','80 rows per example'],['Conditions C','B × 80 × 1,103']],
  ['mₜ = √ᾱₜ m₀ + √(1 − ᾱₜ) ε',fmt(T.signalScale)+' × '+fmt(x)+' + '+fmt(T.noiseScale)+' × ('+fmt(T.epsilon[i])+') ≈ <b>'+fmt(u)+'</b> for frame '+(i+1)+'.','The release samples t from 0 to 999 with a cosine schedule. This slider directly sets the illustrative noise fraction 1 − ᾱₜ.',['Clean motion','m₀ and sampled noise ε'],['Corrupt the motion','Noise fraction '+T.step+'%'],['Noisy input mₜ','B × 80 × 265']],
  ['m̂₀ = DiT(mₜ, C, t)','The miniature predictor uses 0.5 × ('+fmt(u)+') + '+fmt(T.weight)+' × '+fmt(a)+' ≈ <b>'+fmt(p)+'</b>. Its only trainable weight is w.','Real model dimensions are on the blocks. The one-weight calculation is a teaching example. Open Loss lab for the architecture.',['Noisy + prior','530 → 512 channels'],['Attend to conditions','8 blocks · 8 heads'],['Clean estimate','B × 80 × 265']],
  ['Lᵈ = mean((m̂₀ − m₀)²)','Frame '+(i+1)+' gives ('+fmt(p)+' − '+fmt(x)+')² ≈ <b>'+precise(T.terms.clean[i])+'</b>. Average the five squared errors to get <b>'+precise(L.clean)+'</b>.','The demonstration follows one coordinate. The real objective also reduces across examples and motion dimensions.',['Estimate and target','5 example values each'],['Square each residual','Errors cannot cancel'],['Denoising MSE',precise(L.clean)]],
  ['Lᵗ = MSE(Δp, Δy) + MSE(Δ²p, Δ²y)','Here p is prediction and y is target. For the highlighted pair, predicted velocity is '+fmt(T.velocityPrediction[j])+' and target velocity is '+fmt(T.velocityTarget[j])+'. The highlighted triple has an acceleration error of '+signed(T.accelerationPrediction[k]-T.accelerationTarget[k])+'.','Frame differences use no seconds conversion. A full window yields 79 velocities and 78 accelerations. At the start we show the first available pair and triple.',['First differences','Velocity '+precise(L.velocity)],['Second differences','Acceleration '+precise(L.acceleration)],['Enabled temporal loss',precise((T.enabled.velocity?L.velocity:0)+(T.enabled.acceleration?L.acceleration:0))]],
  ['Lⁱⁿⁱ = mean((m̂₀[0] − mref)²)','('+fmt(T.prediction[0])+' − '+fmt(T.previous)+')² ≈ <b>'+precise(L.initial)+'</b>. The clean first frame '+fmt(T.target[0])+' is a different reference used by the motion loss.','The released flag is called use_last_frame_loss because the reference is the last frame before the clip. The comparison always uses prediction 1.',['Previous pose',fmt(T.previous)],['First prediction',fmt(T.prediction[0])],['Boundary loss',T.enabled.initial?precise(L.initial):'Disabled']],
  ['Six groups in the training code','Scale, pitch, yaw, roll, translation and expression each start with a weight of 1 in the released defaults. Optional per-dimension weights multiply squared errors before averaging.','S, P, Y, R, T, E follow the group order above. The illustrated epoch differences are hypothetical. The paper describes a softmax adjustment but does not specify a complete update rule.',['Motion vector','265 coordinates'],['Group reduction','6 separate means'],['Two approaches','See Loss lab for details']],
  ['L = Lᵈ'+(T.enabled.velocity||T.enabled.acceleration?' + Lᵗ':'')+(T.enabled.initial?' + Lⁱⁿⁱ':'')+(T.enabled.magnitude?' + R':''),lossPhrase()+' ≈ <b>'+precise(L.total)+'</b>. Open Loss lab to switch terms and inspect every squared error.','Displayed terms are rounded. Magnitude is an optional penalty from the released code. It starts off. Open Loss lab for its formula.',['Raw losses','4 main terms + optional R'],['Sum enabled terms',terms.filter(k=>T.enabled[k]).length+' of 5 enabled'],['Scalar loss',precise(L.total)]],
  ['w′ = w − η ∂L/∂w',fmt(T.weight)+' − '+fmt(T.lr)+' × ('+fmt(T.weightGrad)+') ≈ <b>'+fmt(T.nextWeight)+'</b>. Next loss on this clip is '+precise(T.nextLoss.total)+'.','This example uses a single gradient-descent weight. Ditto uses Adan with learning rate 0.0001 and weight decay 0.02.',['Backward pass','Gradient '+signed(T.weightGrad)],['Update preview','w′ = '+precise(T.nextWeight)],['Recompute loss',precise(L.total)+' → '+precise(T.nextLoss.total)]],
  ['Validation is separate from training','The researchers trained for 500 epochs with eight A100s and a batch size of 1,024. They selected a checkpoint using rendered lip synchronization.','The released training loop writes epoch loss logs and checkpoints. It does not automatically run that lip-sync evaluation. The example ranking is hypothetical.',['Saved checkpoints','Model parameters'],['Render held-out clips','Check speech and lips'],['Select a model','Then open Inference']]
 ][stage];
}
function trainingFollow(){
 const f=frame+1;
 return [
 ['One shot contains synchronized speech and facial motion.','The crop follows the target face. The audio keeps its original timing.','The prepared clip supplies both the labels and the clues for predicting them.'],
 ['The two versions show the same speech with mirrored visual movement.','A pretrained extractor describes each pose and expression as numbers.','The clean target is kept for the loss even after a noisy copy enters the model.'],
 ['The eye measurements stay aligned with the audio and video.','The emotion and shape vectors repeat across the 80 time steps.','The previous pose is supplied separately from the 1,103-channel condition.'],
 ['Frame '+f+' starts with clean motion <b>'+fmt(T.target[frame])+'</b>.','The noise sample for this frame is <b>'+fmt(T.epsilon[frame])+'</b>. Its contribution scales with the slider.','The model receives <b>'+fmt(T.noisy[frame])+'</b> for this noisy coordinate while the clean target remains unchanged.'],
 ['The previous motion vector repeats beside each noisy frame. The 265 noisy and 265 prior values make 530 channels.','Two extra time tokens make 82 context positions. The model can attend to the speech and the chosen noise level.','The network predicts clean motion directly. The single-weight demo predicts <b>'+fmt(T.prediction[frame])+'</b> for frame '+f+'.'],
 ['Compare target <b>'+fmt(T.target[frame])+'</b> with prediction <b>'+fmt(T.prediction[frame])+'</b>.','The signed residual is <b>'+signed(T.error[frame])+'</b>. Its square is '+precise(T.terms.clean[frame])+'.','All five frames contribute to the mean motion error.'],
 ['Five positions give four velocities. Each uses the next position minus the current one.','Four velocities give three accelerations. A sudden change in direction can make this error large.','The temporal loss rewards matching how quickly motion changes, including genuine fast movements.'],
 ['Look immediately before the clip for the starting pose.','Only the first prediction participates in this comparison.','Toggle Initial in Loss lab to see how the first gradient changes.'],
 ['Each group contains a different number of coordinates.','A mean within each group prevents size alone from determining the sum.','The numerical example follows just one coordinate with unit weight. No adaptive multiplier enters that calculation.'],
 ['The time derivatives use the same predictions as the motion term.','Each enabled error contributes to one total and one gradient.','The current total is <b>'+precise(T.loss.total)+'</b>. Select a term in Loss lab to explore its contribution.'],
 ['Each prediction receives a gradient from all the active terms that depend on it.','Multiply each output gradient by the matching audio value, then sum to obtain the example weight gradient.','Click <b>Update weight</b> to commit the preview. The target stays fixed.'],
 ['A checkpoint preserves the trained parameter values.','Generate motion on fresh examples and evaluate the rendered result.','The selected weights are reused. At inference time, one portrait and new speech are enough. Your portrait needs no training.']
 ][stage][phase];
}
function makeTrainingGraph(){
 // Each teaching surface retains its source, operation and output in one scene.
 function row(s,y,list){
   const m=list.length;
   list.forEach(([name,shape,role,type,key,part,width,height],i)=>{
    const id='tr'+s+(y<0?'a':'b')+i;
    const face=type==='face',image=face||type==='clip';
    const w=width||(face?151:m===2?312:190),h=height||(face?151:image?116:128);
    block(id,s,(i-(m-1)/2)*(m===2?394:264),y,w,h,type==='grid'?34:9,role,'teach',name,shape,part);
    Object.assign(ids[id],{type,key});
   });
 }
 function chapter(s,upper,lower,edges){
   row(s,-121,upper);row(s,128,lower);
   const chosen=blocks.filter(b=>b.s===s);
   edges.forEach(([i,j])=>connect(chosen[i].id,chosen[j].id,chosen[i].role));
 }
 chapter(0,[
 ['Talking video','25 fps · clean shot','I','clip','target',0],
 ['Detect & crop','face track','I','face','detect',1],
 ['Aligned face','one per frame','I','face','crop',2]],
 [['Speech track','16 kHz mono','A','sound','audio',1],
 ['Synchronized clip','80 frames · 3.2 s','V','clip','aligned',2]],[[0,1],[1,2],[0,3],[3,4],[2,4]]);
 chapter(1,[
 ['Source frames','aligned face','I','face','crop',0],
 ['Horizontal flip','same audio','I','face','mirror',1],
 ['LivePortrait','motion extractor','I','face','mesh',1]],
 [['Target motion m₀','80 × 265','M','line','target',2],['Packed features','265 motion + 63 shape','I','grid','packed',1]],[[0,1],[1,2],[2,4],[4,3]]);
 chapter(2,[
 ['HuBERT','1,024 channels','A','grid','audio',0],
 ['Emotion + eyes','8 + 2 + 6','I','grid','controls',0],
 ['Shape reference','21 × 3','I','face','mesh',0]],
 [['Condition C','80 × 1,103','A','grid','joined',2],['Preceding frame','265 · separate input','M','face','prior',2]],[[0,3],[1,3],[2,3]]);
 ids.tr2a1.part=1;
 chapter(3,[
 ['Clean motion','m₀','I','line','target',0],
 ['Noise draw','ε · fixed example','N','line','epsilon',0],
 ['Mix at level t','weighted sum','A','metric','mix',1]],
 [['Corrupted motion','mₜ','M','line','noisy',2],['Selected coordinate','one frame','M','metric','corrupt',1]],[[0,2],[1,2],[2,4],[4,3]]);
 chapter(4,[
 ['Motion + prior','530 → 512','M','grid','noisy',0],
 ['Attention blocks','8 × 8 heads','M','grid','network',1],
 ['Speech + time','82 × 512','A','grid','context',0]],
 [['Clean estimate','80 × 265','M','line','prediction',2],['Output projection','512 → 265','M','grid','project',1]],[[0,1],[2,1],[1,4],[4,3]]);
 chapter(5,[
 ['Target m₀','from video','I','line','target',0],
 ['Prediction','from Motion DiT','M','line','prediction',0]],
 [['Motion MSE','mean of 5','L','metric','clean',2],['Squared errors','per frame','L','bars','clean',1],['Subtract','prediction − target','M','line','error',1]],[[0,4],[1,4],[4,3],[3,2]]);
 chapter(6,[
 ['Velocities','4 adjacent pairs','M','line','velocity',0],
 ['Velocity error','4 squared differences','L','bars','velocity',1],
 ['Velocity MSE','mean of 4','L','metric','velocity',2]],
 [['Accelerations','3 adjacent triples','M','line','acceleration',0],
 ['Acceleration error','3 squared differences','L','bars','acceleration',1],
 ['Acceleration MSE','mean of 3','L','metric','acceleration',2]],[[0,1],[1,2],[0,3],[3,4],[4,5]]);
 chapter(7,[
 ['Prior pose','last observed frame','I','face','prior',0],
 ['First prediction','start of window','M','face','first',0]],
 [['Boundary loss','squared mismatch','L','metric','initial',2],['Compare once','frame 1 and prior','M','metric','boundary',1]],[[0,3],[1,3],[3,2]]);
 chapter(8,[
 ['Motion channels','1 + 198 + 3 + 63','M','grid','groups',0],
 ['Epoch changes','example differences','L','deltas','means',1]],
 [['Release','fixed defaults','I','bars','fixed',2],['Paper','softmax adjustment','A','bars','softmax',2]],[[0,1],[0,2],[1,3]]);
 chapter(9,[
 ['Denoising','clean motion','L','metric','clean',0],
 ['Temporal','velocity + acceleration','L','metric','temporal',0],
 ['Initial','boundary','L','metric','initial',0]],
 [['Total objective','one number','L','metric','total',2],['Enabled terms','sum contributions','L','bars','combined',1]],[[0,4],[1,4],[2,4],[4,3]]);
 chapter(10,[
 ['Current objective','before update','L','metric','total',0],
 ['Backpropagation','∂L / ∂prediction','M','line','grad',1],
 ['Weight gradient','∂L / ∂w','M','metric','gradW',1]],
 [['Next objective','same example','V','metric','after',2],
 ['New prediction','target and estimate','V','line','after',2],
 ['Optimizer step','preview w′','V','metric','next',1]],[[0,1],[1,2],[2,5],[5,4],[4,3]]);
 chapter(11,[
 ['Checkpoints','saved model states','I','grid','ckpt',0],
 ['Held-out speech','unseen example','A','sound','held',0],
 ['Render validation','face + motion','V','clip','held',1]],
 [['Selected checkpoint','example decision','V','metric','best',2],
 ['Ranking by lip sync','illustrative scores','A','bars','rank',1]],[[0,2],[1,2],[2,4],[4,3]]);
 const pipe=(a,b,c,via=0)=>connect('tr'+a,'tr'+b,c,via);
 pipe('0b1','1a0','V');pipe('0b0','2a0','A',-413);
 pipe('1b1','2a2','I');pipe('1b0','3a0','M',-442);
 pipe('2b0','4a2','A',414);pipe('2b1','4a0','M',388);
 pipe('3b0','4a0','M');pipe('4b0','5a1','M');pipe('1b0','5a0','I',-459);
 pipe('4b0','6a0','M',-414);pipe('4b0','7a1','M',438);pipe('2b1','7a0','M',462);
 pipe('5b0','9a0','L',-409);pipe('6a2','9a1','L',397);pipe('6b2','9a1','L',425);pipe('7b0','9a2','L',457);
 pipe('8b0','9b1','I',-445);pipe('9b0','10a0','L');pipe('10b2','4a1','V',495);pipe('10b2','11a0','V');
}
function lossTerms(){
 return terms.map(k=>T.enabled[k]?T.loss[k]:0)
}
function visualData(b){
 const k=b.key,f=frame,d=precise;
 if(b.type==='line'){
   switch(k){
    case 'velocity':return [T.velocityTarget,T.velocityPrediction];
    case 'acceleration':return [T.accelerationTarget,T.accelerationPrediction];
    case 'prediction':return [T.target,T.prediction];
    case 'after':return [T.target,T.nextPrediction];
    case 'noisy':return [T.target,T.noisy];
    default:return [T[k]];
   }
 }
 if(b.type==='deltas')return [[.08,-.10,.04,-.08,.13,-.03]];
 if(b.type==='bars'){
   const edits=[.08,-.10,.04,-.08,.13,-.03].map(v=>Math.exp(v)),sum=edits.reduce((a,b)=>a+b,0);
   return [({fixed:Array(6).fill(1),softmax:edits.map(x=>x/sum),combined:lossTerms().slice(0,T.enabled.magnitude?5:4),rank:[6.8,8.1,7.4]})[k]||T.terms[k]];
 }
 if(b.type==='clip')return [k==='held'?[.54,.29,.05,.24,.68]:T.target];
 if(b.type==='face')return [[k==='prior'?T.previous:k==='first'?T.prediction[0]:T.target[frame]]];
 if(b.type==='metric'){
   const a=lossTerms();
   return ({
    mix:['Noise fraction',T.step+'%','ᾱ = '+fmt(T.alphaBar)],
    corrupt:[fmt(T.signalScale)+' × '+fmt(T.target[f]),signed(T.noiseScale*T.epsilon[f]),'mₜ ≈ '+fmt(T.noisy[f])],
    clean:['Position',d(T.loss.clean),'mean of 5 squares'],
    velocity:['Velocity',d(T.loss.velocity),T.enabled.velocity?'Included':'Excluded'],
    acceleration:['Acceleration',d(T.loss.acceleration),T.enabled.acceleration?'Included':'Excluded'],
    temporal:['Velocity + accel.',d(a[1]+a[2]),'Enabled terms'],
    boundary:[fmt(T.prediction[0])+' − '+fmt(T.previous),signed(T.prediction[0]-T.previous),'difference'],
    initial:['Initial',d(T.loss.initial),T.enabled.initial?'Included':'Excluded'],
    total:['Loss at step '+T.iteration,d(T.loss.total),'minimize this'],
    gradW:['Σ gradient × audio',signed(T.weightGrad),'one weight'],
    next:['w = '+d(T.weight),d(T.nextWeight),'learning rate '+T.lr],
    after:['Next loss',d(T.nextLoss.total),'after one step'],
    best:['Highest sync score','Model B','example 8.1']
   })[k]
 }
 if(b.type==='grid'){
   const cols=k==='groups'?6:10;
   return arr(5,r=>arr(cols,c=>{
    if(k==='groups')return [1,66,66,66,3,63][c]/66;
    if(k==='noisy'&&c===0)return T.noisy[r];
    if(k==='project'&&c===0)return T.prediction[r];
    if(['audio','joined','context'].includes(k)&&c===0)return T.audio[r];
    if(k==='network')return clamp(.55*hash(c,r)+.20*T.noisy[r]+.25*T.audio[r]);
    return hash(c+7,r+3);
   }));
 }
 return [T.audio];
}
function shortLabels(b,n){
 if(['softmax','fixed'].includes(b.key))return ['S','P','Y','R','T','E'];
 if(b.key==='combined')return ['Pos','Vel','Acc','Init','Reg'];
 if(b.key==='rank')return ['A','B','C'];
 return arr(n,i=>String(i+1));
}
function renderTraining(c,b){
 const {w,h,type,key,role}=b,values=visualData(b),[low,col,dark]=palettes[role];
 const selected=len=>clamp(frame-(5-len),0,len-1);
 const text=(s,x,y,size=12,clr=dark,bold=600,mono=false)=>inkText(c,s,x,y,size,clr,bold,mono);
 const rect=(x,y,w,h,col)=>{c.fillStyle=col;c.fillRect(x,y,w,h)};
 const line=(pts,color,weight=1.2)=>{
  c.beginPath();pts.forEach(([x,y],i)=>i?c.lineTo(x,y):c.moveTo(x,y));c.lineWidth=weight;c.strokeStyle=color;c.stroke()
 };
 const face=(x,y,size,val,more={})=>drawPortrait(c,x,y,size,{opening:clamp(val),lipWidth:.74+.21*clamp(val),...more});
 switch(type){
 case 'face':
  if(key==='mirror'){c.translate(w,0);c.scale(-1,1)}
  face(0,0,w,values[0][0],{crop:key!=='detect',mesh:key==='mesh',tilt:key==='prior'||key==='first'?0:4,landmarks:key==='detect'});break;
 case 'clip':{
   const n=values[0].length,cell=w/n;
   values[0].forEach((v,i)=>{
    const size=Math.min(h-27,cell-3);
    rect(i*cell,0,cell-1,h,i===frame?low:'#fbfcff');
    face(i*cell+(cell-size)/2,(h-24-size)/2,size,v,{crop:key!=='target',tilt:key==='target'?-6:0});
    if(i===frame){c.lineWidth=2;c.strokeStyle=dark;c.strokeRect(i*cell+1,1,cell-2,h-2)}
    text((i*40)+'',cell*(i+.5),h-13,11,dark,600,true);
   });break;
 }
 case 'sound':{
   rect(frame*w/5,0,w/5,h,low);
   const wave=speechExample(key==='held'?'oo':'ma').audio;
   drawSamples(c,wave,0,h*.47,w,h*.86,col,0,wave.length);
   arr(5,i=>text(i*40+' ms',w*(i+.5)/5,h-14,11));break;
 }
 case 'grid':{
   const dx=w/values[0].length,dy=h/values.length;
   values.forEach((row,r)=>row.forEach((v,j)=>{
    const color=key==='joined'?(j<5?'A':j<7?'M':'I'):role;
    rect(j*dx,r*dy,dx-1,dy-1,palettes[color][0]);
    c.globalAlpha=.12+.85*clamp(Math.abs(v));rect(j*dx,r*dy,dx-1,dy-1,palettes[color][1]);c.globalAlpha=1;
    if(dx>29)text(key==='groups'?Math.round(66*v):v.toFixed(2),(j+.5)*dx,(r+.5)*dy,10,'#163453',500,true);
   }));
   if(!['groups','means','ckpt'].includes(key)){
    c.lineWidth=1.7;c.strokeStyle=dark;c.strokeRect(1,frame*dy+1,w-2,dy-2)
   }break;
 }
 case 'line':{
   const n=values[0].length,i=selected(n),dx=(w-32)/(n-1),X=j=>16+j*dx;
   const max=Math.max(...values.flat(),.1),min=Math.min(0,...values.flat()),Y=v=>h-22-(h-55)*(v-min)/(max-min);
   rect(X(i)-11,22,22,h-28,low);
   line([[9,Y(0)],[w-9,Y(0)]],'#bac5d1');
   values.forEach((a,r)=>{
     const color=values.length===1?dark:r===0?'#2669bd':dark;
     const pts=a.map((v,j)=>[X(j),Y(v)]);
     line(pts,color,2.7);
     pts.forEach(([x,y],j)=>{c.fillStyle=color;c.beginPath();c.arc(x,y,j===i?4.5:2.9,0,Math.PI*2);c.fill()});
   });
   arr(n,j=>text(String(j+1),X(j),h-10,10,'#526a84'));
   if(values.length===2){
    text('Ref '+fmt(values[0][i]),w*.25,13,11,'#215ca6',600,true);
    text((key==='noisy'?'Mix ':'Est ')+fmt(values[1][i]),w*.75,13,11,dark,600,true);
   }else text('['+(i+1)+']  '+signed(values[0][i]),w/2,13,13,dark,600,true);
   break;
 }
 case 'deltas':{
  const a=values[0],step=w/a.length,labels=['S','P','Y','R','T','E'];
  line([[0,h/2],[w,h/2]],'#79869d');
  a.forEach((v,i)=>{
   const height=v*290;
   rect(step*i+9,h/2-Math.max(height,0),step-18,Math.abs(height),v<0?'#219081':col);
   text((v>0?'+':'')+v.toFixed(2),step*(i+.5),v>0?h/2-height-10:h/2-height+8,11,dark,600,true);
   text(labels[i],step*(i+.5),h-9,11);
  });break;
 }
 case 'bars':{
  const a=values[0],labels=shortLabels(b,a.length),peak=Math.max(.00002,...a),dx=(w-8)/a.length;
  a.forEach((v,i)=>{
   const x=4+i*dx,hv=v*(h-50)/peak;
   const hi=T.terms[key]&&selected(a.length)===i;
   rect(x+3,h-24-hv,dx-6,Math.max(.8,hv),hi?dark:col);
   text(key==='fixed'?'1':key==='rank'?v.toFixed(1):key==='combined'&&i===4?v.toFixed(5):v.toFixed(3),x+dx/2,h-34-hv,dx<42?10:12,dark,550,true);
   text(labels[i],x+dx/2,h-11,12);
  });break;
 }
 case 'metric':
  rect(0,0,w,h,low);text(values[0],w/2,h*.19,14);
  text(values[1],w/2,h*.51,Math.min(31,w/(values[1].length*.72)),dark,700,true);
  text(values[2],w/2,h*.82,13);break;
 }
}
function trainingInspection(h){
 const {b,u,v}=h,values=visualData(b),n=values[0].length;
 const j=b.type==='line'?clamp(Math.round((u*b.w-16)/(b.w-32)*(n-1)),0,n-1):Math.floor(u*n),r=Math.floor(v*values.length);
 let s=b.shape;
 if(b.type==='line')s='Item '+(j+1)+' · '+values.map(row=>precise(row[j])).join(' / ');
 else if(b.key==='groups')s=['Scale','Pitch','Yaw','Roll','Translation','Expression'][j]+' · '+Math.round(values[r][j]*66)+' coordinates';
 else if(b.type==='sound')s='Audio segment '+(j+1)+' · '+j*40+'–'+(j+1)*40+' ms';
 else if(b.type==='grid')s='Illustrative ['+r+', '+j+'] = '+fmt(values[r][j]);
 else if(b.type==='metric')s=values[0]+' · '+values[1];
 else if(b.type==='deltas')s='Epoch change '+signed(values[0][j]);
 else if(b.type==='bars')s=shortLabels(b,n)[j]+' · '+precise(values[0][j]);
 else if(b.type==='face'||b.type==='clip')s='Jaw example '+fmt(values[0][j]);
 return '<b>'+b.name+'</b><code>'+s+'</code>'+b.shape;
}
const texture=new Map();
let portraitCache;
function portraitChannels(){
 if(portraitCache)return portraitCache;
 const source=document.createElement('canvas');
 source.width=source.height=256;
 const ctx=source.getContext('2d',{willReadFrequently:true});
 drawPortrait(ctx,0,0,256,{crop:true});
 // The grid samples a small area of the untinted portrait.
 const pixels=ctx.getImageData(65,105,121,31);
 // Canvas can tint the entire image in one operation per RGB layer.
 const layers=['#ff2b2b','#2bff2b','#2b2bff'].map(color=>{
   const layer=document.createElement('canvas');
   layer.width=layer.height=256;
   const brush=layer.getContext('2d');
   brush.drawImage(source,0,0);
   brush.globalCompositeOperation='multiply';
   brush.fillStyle=color;
   brush.fillRect(0,0,256,256);
   return layer;
 });
 portraitCache={layers,red:(r,c)=>pixels.data[4*(5*r*pixels.width+8*c)]/255};
 return portraitCache;
}
const hash=(x,y=0)=>{let z=Math.sin(x*45.917+y*8.92+13.55)*43432.34;return z-Math.floor(z)};
function grid(b) {
 const {id}=b;
 let [R,C]=({pixels:[7,16],app:[8,15],volume:[8,15],eyes:[2,4],pts:[3,21],samples:[5,8],pairs:[10,8],mean:[5,8],features:[5,8],identity:[5,8],mood:[5,8],history:[16,16],noise:[10,15],condition:[16,16],denoise:[10,12],motion:[10,15]})[id]||[6,9];
 const get=(r,c)=>{
   switch(id){
     case 'pixels':return portraitChannels().red(r,c);
     case 'samples':return D.audio[r*640+12*c];
     case 'pairs':return D.pairs[Math.floor(r/2)][r%2][c];
     case 'features':case 'mean':return D.features[r][c];
     case 'mood':return c===(happy?3:4)?.99765:.000335;
     case 'identity':return hash(c+922,0);
     case 'eyes':return hash(r*4+c+922,0);
     case 'app':case 'volume':return hash(c+21,r+13);
     case 'pts':return hash(c,r);
     case 'condition':case 'history':return r<11?hash(r,c)*.16:c<8?D.features[r-11][c]:c===8?(happy?.998:.000335):hash(c+922,0);
     case 'noise':case 'denoise':case 'motion':{
       const f=clamp(r-5,0,4),prior=hash(c+23,r+51);
       if(id==='noise')return prior;
       return mix(prior,(.2+.7*D.opening[f])*hash(c+2,4)+.08*pose(f).lipWidth,steps/10);
     }
   }
   return 0;
 };
 let active=({pairs:frame*2,mean:frame,features:frame,samples:frame,identity:frame,mood:frame,history:11+frame,condition:11+frame,motion:5+frame,denoise:5+frame,noise:5+frame})[id];
 return {R,C,get,active};
}
function inkText(c,str,x,y,size=12,col='#193d62',weight=600,mono=false){
 c.fillStyle=col;c.textAlign='center';c.textBaseline='middle';c.font=weight+' '+size+'px '+(mono?'monospace':'system-ui');c.fillText(str,x,y)
}
function drawGrid(c,b){
 const {w,h,id,role}=b,[low,hi,dark]=palettes[role];
 const {R,C,get,active}=grid(b),dx=w/C,dy=h/R,sel=active!==undefined;
 const gap=Math.min(1.1,dx*.1,dy*.1);
 c.fillStyle='#fff';c.fillRect(0,0,w,h);
 for(let r=0;r<R;r++){
   const choose=sel&&(r===active||id==='pairs'&&r===active+1);
   for(let j=0;j<C;j++){
     const n=get(r,j),x=j*dx,y=r*dy,col=(id==='condition'||id==='history')&&j<8?'A':role;
     const v=clamp(id==='samples'?Math.abs(n)*2:n),pal=palettes[col];
     c.fillStyle=pal[0];c.fillRect(x,y,dx-gap,dy-gap);
     c.fillStyle=pal[1];c.globalAlpha=(.07+.93*v)*(sel&&!choose?.65:1);
     if(id==='samples'&&n<0)c.fillStyle='#a6699c';
     c.fillRect(x,y,dx-gap,dy-gap);c.globalAlpha=1;
     if(dx>=20&&dy>10&&id!=='pixels'){
       const short=dx<27?n.toFixed(1):n.toFixed(2);
       inkText(c,short,x+dx/2,y+dy/2,Math.min(dy*.64,dx/(short.length*.63+1),12),dark,choose?700:500,true)
     }
     if(id==='pixels'&&r===3&&j===7){
      c.strokeStyle='#1a3057';c.lineWidth=2;c.strokeRect(x+.8,y+.8,dx-1.6,dy-1.6);
     }
     if(choose&&j===channel&&['pairs','mean','features','history','condition'].includes(id)){
       c.strokeStyle='#172c46';c.lineWidth=2;c.strokeRect(x+.8,y+.8,dx-1.6,dy-1.6)
     }
   }
   if(choose){
     c.lineWidth=1.2;c.strokeStyle=dark;c.strokeRect(.7,r*dy+.6,w-1.4,dy-1.3)
   }
 }
}
function drawSamples(c,values,x,y,w,h,col,lo,hi){
 const columns=Math.max(1,Math.round(w*1.5));
 c.fillStyle='#e4ebf2';c.fillRect(x,y,w,.9);
 for(let i=0;i<columns;i++){
  const a=Math.floor(i*values.length/columns),b=Math.max(a+1,Math.floor((i+1)*values.length/columns));
  let min=0,max=0;
  for(let k=a;k<b;k++){min=Math.min(min,values[k]);max=Math.max(max,values[k])}
  c.fillStyle=a>=lo&&a<hi?col:'#90a5b6';
  c.fillRect(x+i*w/columns,y-max*h,w/columns+.12,Math.max(1,(max-min)*h));
 }
}
function faceOptions(id){
 switch(id){
  case 'raw':return {tilt:-10};
  case 'land':return {tilt:-10,landmarks:true};
  case 'crop':return {crop:true};
  case 'mesh':return {crop:true,mesh:true};
  case 'target':return pose(frame,{mesh:true,crop:true});
  case 'warp':return pose(frame,{warp:true,crop:true});
  case 'decode':return pose(frame,{crop:true});
  default:return pose();
 }
}
function makeSurface(b){
 const {id,w,h,kind}=b;
 if(texture.has(id))return texture.get(id);
 const el=document.createElement('canvas'),scale=2.5;
 el.width=Math.ceil(w*scale);el.height=Math.ceil(h*scale);
 const c=el.getContext('2d');c.scale(scale,scale);c.fillStyle='white';c.fillRect(0,0,w,h);
 switch(kind){
 case 'teach':renderTraining(c,b);break;
 case 'matrix':drawGrid(c,b);break;
 case 'channels':
   portraitChannels().layers.forEach((layer,i)=>{
     const x=8+i*41,y=33-i*13;
     c.drawImage(layer,x,y,74,74);
     inkText(c,'RGB'[i],x+15,y+9,11,'white');
   });
   break;
 case 'wave':{
   const orig=id==='voice',data=orig?D.audio:D.samples;
   const fraction=orig?0:1920/6480,inner=orig?1:3200/6480,index=fraction+frame*inner/5;
   const left=index*w,span=w*inner/5;
   c.fillStyle='#fff3d6';c.fillRect(w*fraction,0,w*inner,h);
   c.fillStyle='#ffd484';c.fillRect(left,0,span,h);
   drawSamples(c,data,0,h/2,w,h*.78,'#a96008',fraction*data.length,(fraction+inner)*data.length);
   c.strokeStyle='#a86106';c.lineWidth=1;c.strokeRect(left,.5,span,h-1);
   if(!orig){
    const size=w>=400?12:10;
    inkText(c,'Past',w*fraction/2,12,size);inkText(c,'200 ms',w*(fraction+inner/2),12,size);
    inkText(c,'Ahead',w*.898,12,size);
    if(w>=360){inkText(c,'120 ms',w*fraction/2,h-11);inkText(c,'85 ms',w*.896,h-11)}
   }else arr(5,j=>inkText(c,(40*j)+' ms',(j+.5)*w/5,h-11,10));
   break;
 }
 case 'pair':{
   const a=D.pairs[frame][0][channel],b=D.pairs[frame][1][channel];
   inkText(c,frequencies[channel]+' Hz example',w/2,16,13,'#794b17');
   inkText(c,'('+fmt(a)+' + '+fmt(b)+') / 2',w/2,48,16,'#4f3b27',600,true);
   inkText(c,'≈ '+fmt((a+b)/2),w/2,86,25,'#94531a',700,true);break;
 }
 case 'concat':{
   let x=0;
   for(const [label,size,role] of [['Sound',.43,'A'],['Mood',.17,'M'],['Eyes',.15,'I'],['Shape',.25,'I']]){
     const span=size*w;
     inkText(c,label,x+span/2,13,11);
     const cols=Math.round(span/8);
     for(let i=0;i<5;i++)for(let j=0;j<cols;j++){
       const v=role==='A'?D.features[i][j%8]:role==='M'?(j===(happy?3:4)?1:.18):hash(2,j);
       c.globalAlpha=(.20+.80*v)*(i===frame?1:.7);c.fillStyle=palettes[role][1];c.fillRect(x+j*span/cols,25+i*16,span/cols-1,15);c.globalAlpha=1;
     }
     x+=span;
   }
   c.strokeStyle='#1a365c';c.lineWidth=1.7;c.strokeRect(1,25+frame*16,w-2,15);break;
 }
 case 'overlap':
   for(let r=0;r<2;r++)for(let n=0;n<16;n++){
     c.fillStyle=n===0&&!r?'#d1d9e2':r&&n===15?'#6435aa':'#c5aff3';c.fillRect(5+10.7*(n+r),17+r*22,9.5,19)
   }
   inkText(c,'75 reused',66,80,14);inkText(c,'5 new',153,80,13,'#6537aa');break;
 case 'mouths':
   for(let f=0;f<5;f++){
     const a=openness(f),x=(f+.5)*w/5;
     if(f===frame){c.fillStyle='#e5d8ff';c.fillRect(x-w/10,0,w/5,h)}
     c.beginPath();c.ellipse(x,44,5+10*pose(f).lipWidth,1+13*a,0,0,Math.PI*2);c.lineWidth=2;c.strokeStyle='#713eba';c.stroke();
     for(let t=0;t<8;t++){c.beginPath();c.arc(x+Math.cos(t*Math.PI/4)*(5+10*pose(f).lipWidth),44+Math.sin(t*Math.PI/4)*(1+13*a),1.9,0,Math.PI*2);c.fillStyle='#572a96';c.fill()}
     inkText(c,Math.round(a*100)+'%',x,83,11,'#603893')
   }break;
 case 'clock':case 'film':
  for(let j=0;j<5;j++){
    const width=w/5,x=j*width;
    c.fillStyle=j===frame?'#c6f4e7':'#f0f7fa';c.fillRect(x+1,0,width-2,h);
    if(kind==='film')drawPortrait(c,x+2,2,width-4,pose(j));
    else{
     drawSamples(c,D.audio.subarray(j*640,(j+1)*640),x+1,32,width-2,40,'#d48014',0,640);
     inkText(c,'↓',x+width/2,63,17,'#127361');
    }
    inkText(c,j*40+' ms',x+width/2,h-12,11);
    if(j===frame){c.lineWidth=2;c.strokeStyle='#137e71';c.strokeRect(x+1,1,width-2,h-2)}
  }break;
 default:drawPortrait(c,0,0,w,faceOptions(kind));
 }
 texture.set(id,el);return el;
}
const model=$('#model'),g=model.getContext('2d'),scene=$('#scene'),tip=$('#tip');
let W=0,H=0,pixel=1,painted=[],lastLabels=[],bounds,view,aim,turn=0;
const reduce=matchMedia('(prefers-reduced-motion:reduce)').matches;
const defaults={panX:0,panY:0,az:.39,el:.44,zoom:1,y:0,x:0};
function resize(){
 const bb=scene.getBoundingClientRect();W=bb.width;H=bb.height;pixel=Math.min(2,devicePixelRatio||1);
 model.width=Math.round(W*pixel);model.height=Math.round(H*pixel);g.setTransform(pixel,0,0,pixel,0,0);render();
}
function frameCam(b,instant=false){
 const prior=aim||defaults;
 aim={...defaults,y:stage*gap,az:whole?.27:.39,el:whole?.34:.44};
 if(whole){aim.y=(stages.length-1)/2*gap;aim.zoom=clamp((H-100)/(Math.min((W-(W<540?8:70))/810,(H-(W<540?94:110))/510)*(stages.length*gap-130)),.05,.48)}
 else if(b){aim.x=b.x;aim.y=b.y;aim.zoom=Math.min(3,610/b.w,350/b.h);aim.az=.2;aim.el=.29}
 if(!view||instant||reduce)view={...aim};
 turn=performance.now();bounds={...view};
}
function moveCamera(now){
 const t=clamp((now-turn)/580),k=t*t*(3-2*t);
 if(!view||!aim)return;
 for(const key in view)view[key]=mix(bounds[key],aim[key],k);
}
function moveNow(params){Object.assign(view,params);aim={...view};bounds={...view};turn=-5000;render()}
function graphProject(){
 const mobile=W<540;
 const fit=Math.min((W-(mobile?8:70))/810,(H-(mobile?94:110))/510);
 const scale=Math.max(.05,fit)*view.zoom;
 const a=Math.cos(view.az)*scale,b=Math.sin(view.az)*Math.sin(view.el)*scale,d=Math.cos(view.el)*scale;
 const sx=Math.sin(view.az)*scale,sy=-Math.cos(view.az)*Math.sin(view.el)*scale;
 return {scale,a,b,d,sx,sy,xy:(x,y,z=0)=>[W/2+(x-view.x)*a+z*sx+view.panX-(mobile?0:10),H/2+(y-view.y)*d+(x-view.x)*b+z*sy+view.panY-6]};
}
function polygon(pts,fill,stroke,weight=1){
 g.beginPath();pts.forEach(([x,y],i)=>i?g.lineTo(x,y):g.moveTo(x,y));g.closePath();
 if(fill){g.fillStyle=fill;g.fill()}if(stroke){g.lineWidth=weight;g.strokeStyle=stroke;g.stroke()}
}
function path(points,color,width=1.3){
 g.beginPath();points.forEach(([x,y],i)=>i?g.lineTo(x,y):g.moveTo(x,y));
 g.lineWidth=width;g.strokeStyle=color;g.stroke();
}
function connection(l,proj){
 const {s,t,role,via}=l, diff=s.s!==t.s,vis=stage===s.s||stage===t.s;
 if(!whole&&!vis&&Math.abs(s.y-view.y)>1250&&Math.abs(t.y-view.y)>1250)return;
 const other=s.s!==stage&&t.s!==stage;
 const sameRow=Math.abs(s.y-t.y)<70;
 const dx=Math.sign(t.x-s.x),dy=Math.sign(t.y-s.y);
 let A=[s.x,s.y],B=[t.x,t.y],mid=[];
 if(s.id==='app'&&via){
   A[1]-=s.h/2;B[0]-=t.w/2;
   mid=[[s.x,s.y-130],[via,s.y-130],[via,t.y]];
 }else if(s.id==='full'&&t.id==='film'){
   A[1]+=s.h/2;B[0]-=t.w/2;
   mid=[[s.x,s.y+160],[-395,s.y+160],[-395,t.y]];
 }else if(s.id==='stream'&&t.id==='voice'){
   A[0]+=s.w/2;B[1]-=t.h/2;
   mid=[[via,s.y],[via,t.y-115],[t.x,t.y-115]];
 }else if(via){
   A[0]+=Math.sign(via)*s.w/2;B[0]+=Math.sign(via)*t.w/2;
   mid=[[via,s.y],[via,t.y]];
 }else if(s.id==='noise'||(sameRow&&Math.abs(t.x-s.x)>450)){
   A[1]-=s.h/2;B[1]-=t.h/2;
   mid=[[s.x,s.y-120],[t.x,s.y-120]];
 }else if(s.id==='volume'){
   A[1]-=s.h/2;B[1]+=t.h/2;
   mid=[[s.x,s.s*gap+30],[t.x,t.s*gap+30]];
 }else if(sameRow){
   A[0]+=dx*s.w/2;B[0]-=dx*t.w/2;
 }else{
   A[1]+=dy*s.h/2;B[1]-=dy*t.h/2;
   const y=(A[1]+B[1])/2;
   if(Math.abs(A[0]-B[0])>12)mid=[[A[0],y],[B[0],y]];
 }
 const pts=[A,...mid,B].map(p=>proj.xy(...p,-3));
 const dist=pts.slice(1).map(([x,y],i)=>Math.hypot(x-pts[i][0],y-pts[i][1]));
 const total=dist.reduce((a,b)=>a+b,0);
 if(!total)return;
 const [light,color,dark]=palettes[role];
 if(l===liveRoute&&!whole&&!pinned&&W>=570&&proj.scale>.48&&!reduce){
   const [x,y]=at(.07+.86*routePhase);
   flying={x,y,dark,low:light,str:carried(s.id),angle:routePhase};
 }
 const trace=(!diff||whole)&&!other;
 g.save();g.lineJoin='round';g.lineCap='round';
 g.globalAlpha=whole?.88:other?.08:diff?.37:.78;
 const weight=whole?1.6:Math.min(4,Math.max(1.6,2.75*proj.scale));
 path(pts,color,weight);
 function at(u){
   let rem=clamp(u)*total;
   for(let i=0;i<dist.length;i++){
     if(dist[i]>.01&&rem<=dist[i]+.001)return [0,1].map(j=>mix(pts[i][j],pts[i+1][j],rem/dist[i]));
     rem-=dist[i]
   }
   return pts[pts.length-1];
 }
 const end=at(1-Math.min(.24,4/total)),prev=at(1-Math.min(.58,16/total)),theta=Math.atan2(end[1]-prev[1],end[0]-prev[0]);
 const size=whole?4:7;
 polygon([end,...[-.47,.47].map(angle=>[end[0]-size*Math.cos(theta+angle),end[1]-size*Math.sin(theta+angle)])],dark);
 if(trace){
   g.globalAlpha=.98;
   const u=(flowTime*.00058+s.part*.29+s.id.length*.17)%1;
   const [x,y]=at(u),d=whole?2.3:W<540?3.1:4.6;
   g.fillStyle=dark;g.fillRect(x-d,y-d,2*d,2*d);g.fillStyle=light;g.fillRect(x-d*.5,y-d*.5,d,d);
 }
 g.restore()
}
function renderBlock(b,P){
 const {x,y,w,h,z,role,s,id}=b;
 const x0=x-w/2,y0=y-h/2;
 const front=[[x0,y0],[x0+w,y0],[x0+w,y0+h],[x0,y0+h]].map(pt=>P.xy(...pt)),back=front.map(([u,v])=>[u+z*P.sx,v+z*P.sy]);
 const xs=front.concat(back).map(pt=>pt[0]),ys=front.concat(back).map(pt=>pt[1]);
 if(Math.max(...xs)<-50||Math.min(...xs)>W+50||Math.max(...ys)<-50||Math.min(...ys)>H+50)return;
 const active=s===stage, emphasis=active&&(!pinned?b.part===phase:pinned===b);
 const [light,color,dark]=palettes[role];
 g.save();g.globalAlpha=whole?(active?1:.86):pinned&&pinned!==b?.18:active?1:view.zoom<.78?.65:.105;
 const top=P.sy<0?0:2,side=P.sx>0?1:3;
 for(const [i,lim] of [[top,Math.max(3,Math.round(w/14))],[side,Math.max(3,Math.round(h/11))]]){
   const j=(i+1)%4;
   polygon([front[i],front[j],back[j],back[i]],i===top?light:color,dark,.65);
   if(P.scale>.26){
     const bc=(u,v)=>[0,1].map(k=>mix(front[i][k],front[j][k],u)+v*(back[i][k]-front[i][k]));
     for(let n=1;n<lim;n++)path([bc(n/lim,0),bc(n/lim,1)],i===top?color:light,.6);
     const dz=Math.max(2,Math.round(z/6));
     for(let n=1;n<dz;n++)path([bc(0,n/dz),bc(1,n/dz)],i===top?color:light,.65);
   }
 }
 const [px,py]=front[0];
 g.save();g.transform(P.a,P.b,0,P.d,px,py);
 g.drawImage(makeSurface(b),0,0,w,h);
 if(auto&&emphasis&&!reduce){
   const frac=clamp((performance.now()-phaseTime)/phaseDuration),line=frac*w;
   g.fillStyle=light+'77';g.fillRect(line,0,w-line,h);g.fillStyle=color;g.fillRect(line,0,2,h);
 }
 g.restore();
 polygon(front,null,emphasis?dark:hover===b||pinned===b?'#192b49':color,emphasis?2:1);
 painted.push({b,P,px,py});
 if(!whole&&view.zoom>.58&&(!pinned||pinned===b)&&active){
   const center=P.xy(x,y),bottom=Math.max(...ys);
   const fontSize=W<520?10.5:clamp(13*P.scale,11.6,15);
   const topText=bottom+fontSize*.9+2;
   lastLabels.push({b,cx:center[0],cy:topText,sz:fontSize,dark:emphasis?dark:'#1b314a'});
 }
 g.restore()
}
function label(b,x,y,size,color){
 const row2=W>535||pinned;
 const f=size+'px system-ui',name=b.name;
 const value=b.id==='denoise'?('step '+steps+' / 10'):b.id==='output'?40*frame+' ms':b.shape;
 g.save();g.font='600 '+f;const titleWidth=g.measureText(name).width;
 g.font=(size-1)+'px monospace';const sw=Math.max(titleWidth,row2?g.measureText(value).width:0)+9;
 x=clamp(x,sw/2+1,W-sw/2-1);
 if(y>H-16&&pinned)y=H-59;
 g.fillStyle='#f6f8fbf5';g.fillRect(x-sw/2,y-size*.78,sw,row2?size*2.42:size*1.5);
 inkText(g,name,x,y,size,color,630);
 if(row2)inkText(g,value,x,y+size+2,size-1,'#50637a',450,true);
 g.restore()
}
// A moving sample on the current connection illustrates the hand-off.
function carried(id){
 if(training){
  const b=ids[id],v=visualData(b);
  if(b.type==='metric')return v[1];
  if(b.type==='line'||b.type==='clip'||b.type==='face'){
   const a=v[v.length-1];return fmt(a[clamp(frame-(5-a.length),0,a.length-1)]);
  }
  if(b.type==='bars')return b.key==='combined'?precise(T.loss.total):b.key==='rank'?'B · 8.1':v[0].length+' values';
  if(b.type==='sound')return '640 samples';
  return b.shape.length<16?b.shape:'Features';
 }
 const a=D.pairs[frame],v=fmt(D.features[frame][channel]);
 const text={
  portrait:'RGB',marks:'landmarks',crop:'512²',channels:'÷ 255',pixels:'256²',
  input:'RGB',shape:'21 points',stream:'6,480',window:'PCM',wav:'405 ms',
  pairs:fmt(a[0][channel])+' + '+fmt(a[1][channel]),mean:v,features:v,
  identity:'71',mood:happy?'happy':'neutral',concat:'1,103',history:'80 rows',
  noise:'noise',condition:'1,103',denoise:'step '+steps,motion:'265',blend:'5 frames',
  ref:'21 × 3',target:Math.round(openness()*100)+'%',volume:'texture',warp:'warp',
  decode:'512²',voice:'PCM',film:'frame '+(frame+1),clock:40*frame+' ms'
 };
 return text[id]
}
let flying=null,liveRoute=null,routePhase=0;
function render(){
 if(!W||!view)return;
 g.clearRect(0,0,W,H);
 const P=graphProject();painted=[];lastLabels=[];
 const pathList=links.filter(l=>l.s.s===stage&&l.t.s===stage);
 const act=auto?(phase+clamp((performance.now()-phaseTime)/phaseDuration))/3*pathList.length:(flowTime/1670)%pathList.length;
 liveRoute=pathList[Math.min(pathList.length-1,Math.floor(act))];
 routePhase=act%1;flying=null;
 for(const l of links)connection(l,P);
 for(const b of blocks)renderBlock(b,P);
 if(flying&&flying.str){
   const {x,y,dark,low,str,angle}=flying;
   g.save();g.globalAlpha=clamp(Math.sin(angle*Math.PI)*2.6);
   const tw=12+str.length*7;
   g.fillStyle=dark;g.beginPath();g.roundRect(x-tw/2,y-10,tw,20,4);g.fill();
   inkText(g,str,x,y,11,'white',600,true);g.restore();
 }
 if(whole||view.zoom<=.58){
   for(let i=0;i<stages.length;i++){
     const [x,y]=P.xy(520,i*gap);
     const text=(i+1)+' · '+stages[i][0];
     const font=W<540?10.8:13;
     g.font='600 '+font+'px system-ui';const w=g.measureText(text).width+14;
     const cx=clamp(x+12+w/2,w/2+5,W-w/2-4);
     g.fillStyle=i===stage?'#dceafd':'#f6f8fbeb';g.fillRect(cx-w/2,y-11,w,22);
     inkText(g,text,cx,y,font,i===stage?'#17529a':'#465b76',600);
     lastLabels.push({tab:i,x:cx-w/2,y:y-11,w});
   }
 }else for(const l of lastLabels)label(l.b,l.cx,l.cy,l.sz,l.dark);
 $('#zoom').textContent=Math.round(view.zoom*100)+'%';
}
function hit(x,y){
 for(const {b,P,px,py} of painted.slice().reverse()){
   const a=(x-px)/P.a,c=(y-py-a*P.b)/P.d;
   if(a>=0&&a<=b.w&&c>=0&&c<=b.h)return {b,u:clamp(a/b.w,0,.999999),v:clamp(c/b.h,0,.999999)};
 }
 const l=lastLabels.find(l=>l.tab!==undefined?x>l.x&&x<l.x+l.w&&y>l.y&&y<l.y+22:Math.abs(x-l.cx)<58&&Math.abs(y-l.cy)<14);
 if(l)return l.tab!==undefined?{tab:l.tab}:{b:l.b,u:.5,v:.5,label:true};
 return null
}
function inspect(h){
 if(h?.b?.kind==='teach')return trainingInspection(h);
 if(!h||!h.b)return '';
 const {b,u,v}=h, f=frame;
 let sub=b.shape,value='';
 if(b.kind==='matrix'){
   const modelGrid=grid(b),r=Math.floor(v*modelGrid.R),c=Math.floor(u*modelGrid.C),val=modelGrid.get(r,c);
   sub='Example cell ['+r+', '+c+'] = '+fmt(val);
   if(b.id==='pixels')value='Red channel · '+Math.round(val*255)+' ÷ 255';
   else if(['pairs','mean','features'].includes(b.id)){
     const idx=b.id==='pairs'?Math.floor(r/2):r;
     value=frequencies[c]+' Hz example · '+fmt(D.pairs[idx][0][c])+' and '+fmt(D.pairs[idx][1][c])+' → '+fmt(D.features[idx][c]);
   }else if(b.id==='samples')value='Sample '+(r*640+12*c)+' of this update';
   else value='Illustrative excerpt · '+b.shape;
 }else if(b.kind==='wave'){
    const idx=Math.floor(u*(b.id==='voice'?3200:6480)),n=b.id==='voice'?idx:idx-1920;
    sub='Sample '+n+' · '+(n/16).toFixed(1)+' ms';
    value='Amplitude '+fmt(D.samples[n+1920])+' · '+(n<0?'past':n>=3200?'lookahead':'current update');
 }else if(b.kind==='film'||b.kind==='clock'||b.kind==='mouths'){
    const i=Math.floor(u*5);sub='Frame '+(i+1)+' · '+(i*40)+' ms';value=D.phase[i]+' · '+Math.round(openness(i)*100)+'% open';
 }else if(['frame','warp','target','decode'].includes(b.kind))value='Illustrated opening '+Math.round(openness()*100)+'% · '+frame*40+' ms';
 else if(b.kind==='channels')value='Red, green and blue intensities';
 else if(b.kind==='concat')value='Speech + emotion + eyes + shape';
 else if(b.kind==='pair')value='Example mean '+fmt(D.features[f][channel]);
 else if(b.kind==='overlap')value='80 frames − 75 reused = 5 new';
 else value='Reusable portrait information';
 return '<b>'+b.name+'</b><code>'+sub+'</code>'+value;
}
const inferBlocks=blocks.splice(0),inferLinks=links.splice(0);
palettes.L=['#ffedf0','#dc6584','#a22744'];
makeTrainingGraph();
const trainBlocks=blocks.splice(0),trainLinks=links.splice(0);
let training=location.hash!=='#inference',stages;
function chooseGraph(){
 blocks.splice(0,blocks.length,...(training?trainBlocks:inferBlocks));
 links.splice(0,links.length,...(training?trainLinks:inferLinks));
 stages=training?trainStages:inferStages;
 document.body.classList.toggle('training',training);
 $('#trainMode').setAttribute('aria-pressed',String(training));
 $('#inferMode').setAttribute('aria-pressed',String(!training));
 $('#stages').innerHTML=stages.map(([label],i)=>'<button data-stage="'+i+'"><span>'+String(i+1).padStart(2,'0')+'</span>'+label+'</button>').join('');
 $$('[data-stage]').forEach(b=>b.onclick=()=>enter(+b.dataset.stage));
 $('#legend').innerHTML=(training?['Reference','Condition','Motion','Result','Loss']:['Identity','Speech','Motion','Pixels']).map((s,i)=>'<span><i style="--c:'+palettes['IAMVL'[i]][1]+'"></i>'+s+'</span>').join('');
}
function setMode(next){
 if(training===next)return;
 stopTour();stopFrames();endFocus();
 stage=phase=0;whole=false;training=next;
 chooseGraph();frameCam(null,true);refresh();$('.tour').scrollTop=0;
}
chooseGraph();
$('#trainMode').onclick=()=>setMode(true);
$('#inferMode').onclick=()=>setMode(false);
function trainingControls(controls){
 const extra=$('#extra');
 if(controls){
  if(stage===3||stage===4)extra.innerHTML='<label for="noiseLevel">Noise fraction</label><input id="noiseLevel" type="range" min="0" max="100"><output id="noisePct" for="noiseLevel"></output><small>Changing noise resets the weight.</small>';
  else if(stage===8)extra.innerHTML='<button id="weightsInfo">How group weights work →</button>';
  else if(stage>=5&&stage<=9)extra.innerHTML=terms.slice(1).map((k,i)=>'<label><input type="checkbox" data-loss="'+k+'">'+termName[i+1]+'</label>').join('')+'<small>Changing terms resets the weight.</small>';
  else if(stage===10)extra.innerHTML='<button data-update class="primary">Update weight</button><button data-restart>Reset</button>';
  else if(stage===11)extra.innerHTML='<button class="primary" id="toInfer">Explore inference →</button>';
  else extra.innerHTML='';
 }
 $('#topLoss').textContent=precise(T.loss.total);
 $$('[data-update]').forEach(b=>{b.disabled=T.iteration>=16;b.textContent=b.disabled?'16 steps done':'Update weight'});
 $$('[data-loss]').forEach(e=>e.checked=T.enabled[e.dataset.loss]);
 for(const el of $$('#noiseLevel,#labNoise'))el.value=T.step;
 for(const el of $$('#noisePct,#labPct'))el.textContent=T.step+'%';
 if($('#lab').open)updateLab();
}
function changeExample(changes){
 stopTour();stopFrames();
 Object.assign(lessonSettings,{iteration:0},changes);
 T=makeToyTraining(lessonSettings);refresh(false);
}
document.addEventListener('input',e=>{
 if(e.target.matches('#noiseLevel,#labNoise'))changeExample({step:+e.target.value});
 if(e.target.matches('[data-loss]'))changeExample({[e.target.dataset.loss]:e.target.checked});
});
document.addEventListener('click',e=>{
 const b=e.target.closest('button');if(!b)return;
 if(b.hasAttribute('data-update'))changeExample({iteration:Math.min(16,T.iteration+1)});
 if(b.hasAttribute('data-restart'))changeExample({step:50,velocity:true,acceleration:true,initial:true,magnitude:false});
 if(b.id==='toInfer')setMode(false);
 if(b.id==='weightsInfo'){
  $('#openLab').click();
  const section=$('#fullObjective');section.open=true;
  $('#lab').scrollTop+=section.getBoundingClientRect().top-$('#lab').getBoundingClientRect().top-80;
 }
});
$('#openLab').onclick=()=>{
 stopTour();stopFrames();tip.hidden=true;
 $('#lab').showModal();$('#lab').scrollTop=0;updateLab();
};
$('#closeLab').onclick=()=>$('#lab').close();
function updateLab(){
 const d=precise;
 $('#summaryLoss').innerHTML=[['Loss · step '+T.iteration,T.loss.total],['Weight w',T.weight],['Gradient ∂L/∂w',T.weightGrad],['Next loss',T.nextLoss.total]].map(([label,v])=>'<div><span>'+label+'</span><b>'+d(v)+'</b></div>').join('');
 $$('.objective tbody tr').forEach((row,i)=>{
  const k=terms[i];row.classList.toggle('off',!T.enabled[k]);
  const lossText=v=>v.toFixed(k==='magnitude'?7:5);
  row.cells[2].textContent=T.enabled[k]?lossText(T.loss[k]):'off';
  row.cells[3].textContent=T.enabled[k]?lossText(T.nextLoss[k]):'off';
  row.cells[3].className=!T.enabled[k]?'':T.nextLoss[k]>T.loss[k]?'rise':'fall';
 });
 const rising=terms.filter(k=>T.enabled[k]&&+d(T.nextLoss[k])>+d(T.loss[k])).map(k=>termName[terms.indexOf(k)]);
 const gain=T.loss.total-T.nextLoss.total;
 $('#tradeoff').textContent=gain<.000005?'The next change in total loss is below 0.000005. Reset or change the noise to explore a different starting point.':('The next step lowers total loss by '+d(gain)+'. '+(rising.length===1?'The '+rising[0].toLowerCase()+' term rises, but the other terms fall by more.':rising.length>1?rising.join(' and ')+' rise. The other terms fall by more.':'Each active term decreases or stays close to its current value.'));
 $('#toyFormula').innerHTML='With noise fraction '+T.step+'%, the input is <b>mₜ = '+fmt(T.signalScale)+' y + '+fmt(T.noiseScale)+' ε</b>. The estimate is <b>p = 0.5 mₜ + '+d(T.weight)+' a</b>. One step changes w to <b>'+d(T.nextWeight)+'</b>.';
 const rows=[
  ['Target y',T.target,'target'],['Audio a',T.audio],['Noise ε',T.epsilon],['Noisy mₜ',T.noisy],['Estimate p',T.prediction,'prediction'],
  ['p − y',T.error],['Motion error²',T.terms.clean],['Δy',T.velocityTarget],['Δp',T.velocityPrediction],['Velocity error²',T.terms.velocity,T.enabled.velocity?'':'off'],
  ['Δ²y',T.accelerationTarget],['Δ²p',T.accelerationPrediction],['Accel. error²',T.terms.acceleration,T.enabled.acceleration?'':'off'],
  ['Initial error²',[T.terms.initial[0],null,null,null,null],T.enabled.initial?'':'off'],...(T.enabled.magnitude?[[ '0.0001 × |p|',T.terms.magnitude,'reg']]:[]),['∂L/∂p',T.grad],['Next estimate',T.nextPrediction,'prediction']
 ];
 $('#numbers tbody').innerHTML=rows.map(([label,v,cls])=>'<tr class="'+(cls||'')+'"><th>'+label+'</th>'+arr(5,i=>{
    const value=v[i+v.length-5];
    return '<td class="'+(frame===i?'selected':'')+'">'+(value==null?'·':value.toFixed(cls==='reg'?7:4))+'</td>'
 }).join('')+'</tr>').join('');
 const f=frame;
 $('#derivation').innerHTML='For frame '+(f+1)+', the output gradient is <b>'+d(T.grad[f])+'</b>. Multiply by '+fmt(T.audio[f])+' to get <b>'+d(T.grad[f]*T.audio[f])+'</b> toward the weight gradient. Across all frames, w′ = '+d(T.weight)+' − '+T.lr+' × ('+d(T.weightGrad)+') ≈ <b>'+d(T.nextWeight)+'</b>.';
}
function trainingFrames(btn,c,w,i){
 const a=T.target[i],b=T.prediction[i],s=Math.min(97,w/2-4),x=w/2-s-2,y=(99-s)/2;
 [a,b].forEach((v,k)=>{
  const left=x+k*(s+4);
  drawPortrait(c,left,y,s,{opening:clamp(v),lipWidth:.74+.21*clamp(v),crop:true});
  c.fillStyle=k?'#7944bf':'#2966ac';c.fillRect(left,y+s,s,4);
 });
 btn.title='Target '+precise(a)+' → estimate '+precise(b);
 btn.setAttribute('aria-label','Frame '+(i+1)+' at '+i*40+' milliseconds. '+btn.title);
}
const icons={plus:'M12 5V19 M5 12H19',minus:'M5 12H19',reset:'M4 11a8 8 0 1 1 2 6M4 4v7h7',expand:'M3 9V3h6M15 3h6v6M21 15v6h-6M9 21H3v-6'};
for(const [id,d] of Object.entries(icons))$('#'+id).innerHTML='<svg viewBox="0 0 24 24" width="17" height="17" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round" fill="none" aria-hidden="true"><path d="'+d+'"/></svg>';
$('#frames').innerHTML=arr(5,i=>'<button data-frame="'+i+'"><canvas width="320" height="104"></canvas>'+40*i+' ms</button>').join('');
$('#trace').innerHTML=['Input','What changes','Output'].map((str,i)=>'<button data-phase="'+i+'"><span>'+str+'</span><strong></strong><small></small></button>').join('');
const buttons=(kind,active)=>$$('[data-'+kind+']').forEach(b=>b.setAttribute('aria-pressed',String(b.dataset[kind]===String(active))));
function sketchMap(){
 if(training)return;
 const svg=$('#route');
 const bar=arr(8,i=>{
   const hue=palettes['IIAAMMVV'[i]],y=i*36+18;
   return '<g transform="translate(24 '+(y-9)+')"><rect x="-4" y="-4" width="60" height="26" rx="4" fill="'+(i===stage?hue[0]:'none')+'" stroke="'+(i===stage?hue[1]:'none')+'"/>'+
     arr(8,j=>'<rect x="'+(j*6.5)+'" y="1" width="5.2" height="16" rx="1" fill="'+hue[1]+'" opacity="'+(.35+hash(i,j)*.65)+'"/>').join('')+'</g>';
 }).join('');
 svg.setAttribute('viewBox','0 0 100 288');svg.setAttribute('preserveAspectRatio','none');
 svg.innerHTML='<g stroke-width="1.45" fill="none"><path d="M50 18V54H7V234H50M24 54H15V162H50" stroke="#6b9bd6"/><path d="M50 90H92V270H50M50 90V162" stroke="#dd9b36"/><path d="M50 162V234" stroke="#907ac9"/><path d="M50 234V270" stroke="#25a598"/></g>'+bar+
   arr(7,i=>i===1?'':'<path d="M46 '+(i*36+34)+'l4 5 4-5" fill="#54667e"/>').join('');
}
function filmStrip(){
 $$('[data-frame]').forEach((btn,i)=>{
  const el=btn.querySelector('canvas'),c=el.getContext('2d');
  c.clearRect(0,0,320,104);
  const compact=btn.clientWidth<97;
  el.width=compact?120:Math.max(204,btn.clientWidth*2-14);
  c.clearRect(0,0,el.width,104);
  if(training){trainingFrames(btn,c,el.width,i);return}
  btn.removeAttribute("title");
  if(compact){
    drawPortrait(c,19,0,82,pose(i));drawSamples(c,D.audio.subarray(i*640,i*640+640),3,93,114,20,'#b9710a',0,640);
  }else {
    drawPortrait(c,3,1,102,pose(i));drawSamples(c,D.audio.subarray(i*640,i*640+640),115,52,el.width-123,84,'#bc781e',0,640);
  }
  btn.setAttribute('aria-label','Frame '+(i+1)+', '+i*40+' milliseconds, '+D.phase[i]);
 });
}
function follow(){
 if(training){$('#follow').innerHTML=trainingFollow();return}
 const f=frame,t=f*40,n=640*f;
 const px=Math.round(grid(ids.pixels).get(3,7)*255);
 const pair=D.pairs[f],val=fmt(D.features[f][channel]),a=fmt(pair[0][channel]),b=fmt(pair[1][channel]);
 const open=Math.round(openness()*100)+'%';
 const events=[
   ['A single portrait enters once. Its eyes are tilted relative to the image.',
    'A crop around the landmarks rotates until the eyes are level. The larger crop is kept for compositing.',
    'The outlined red pixel changes scale from <b>'+px+' out of 255</b> to <b>'+fmt(px/255)+'</b>.'],
   ['The two face encoders read the same 256 × 256 image. The eye detector reads the larger face crop.',
    'For each of the 21 points, the extractor estimates three coordinates. Eye measurements travel separately.',
    'Follow blue to <b>chapter 5</b> for face shape and <b>chapter 7</b> for reusable appearance.'],
   ['Frame '+(f+1)+' starts at '+t+' ms. Its first sample in the update is <b>'+n+'</b>.',
    'Look for the warm band. The encoder uses <b>120 ms before</b> and <b>85 ms after</b> the 200 ms center.',
    'The next window shifts forward <b>3,200 samples</b>. The original voice continues to chapter 8.'],
   ['The highlighted window includes samples <b>'+n+'–'+(n+639)+'</b> for frame '+(f+1)+'.',
    'The highlighted rows contain <b>'+a+'</b> and <b>'+b+'</b> in the example channel. Each covers 20 ms.',
    'The two readings become one value, <b>'+val+'</b>, for the '+t+'–'+(t+40)+' ms interval.'],
   ['The selected example value <b>'+val+'</b> arrives unchanged from the speech encoder.',
    'The model appends <b>79 controls</b> per row. Switching expression changes the emotion columns.',
    'Five new rows join 75 earlier rows. The 80-row window supplies context to the motion transformer.'],
   ['A noisy movement sequence enters alongside the speech, identity and expression conditions.',
    'Denoising pass <b>'+steps+' of 10</b> gives this example a mouth opening of <b>'+open+'</b>.',
    'After overlap blending, frame '+(f+1)+' carries <b>265 values</b>. The outline shows just its lip movement.'],
   ['Reference points describe the starting face. Target points show the predicted jaw and lip positions.',
    'The purple grid shows how the saved features shift around the mouth at <b>'+t+' ms</b>.',
    'The face returns to the original image. The illustrated mouth is <b>'+open+' open</b>.'],
   ['This update pairs 3,200 original samples with five rendered frames.',
    'The player maps <b>frame '+(f+1)+'</b> to audio samples <b>'+n+'–'+(n+639)+'</b>.',
    'At <b>'+t+' ms</b> the picture and the original voice play together. Each new update adds 200 ms.']
 ];
 $('#follow').innerHTML=events[stage][phase];
}
function phaseUI(){
 follow();
 $$('[data-phase]').forEach((e,i)=>{e.toggleAttribute('data-active',i===phase);e.setAttribute('aria-pressed',String(i===phase))});
 $('#meter').style.width=auto?'0%':(phase+1)*100/3+'%';
}
function updateLesson(controls=true){
 const data=training?[null,...trainingLesson()]:chapterReadout();
 const [name,group,title,copy]=stages[stage];
 $('#group').textContent=group;$('#chapter').textContent=title;$('#bodycopy').textContent=copy;
 $('#example').innerHTML='<b>'+data[1]+'</b>'+data[2];
 $('#fine').textContent=data[3];
 if(training)trainingControls(controls);else if(controls){
   const extra=$('#extra');
   extra.innerHTML=stage===5?'<label for="den">Denoising</label><input type="range" id="den" min="1" max="10" value="'+steps+'"><output id="denValue">'+steps+'/10</output>':
   stage===3?'<label for="chan">Example channel</label><select id="chan">'+frequencies.map((hz,i)=>'<option value="'+i+'" '+(channel===i?'selected':'')+'>'+hz+' Hz</option>').join('')+'</select>':
   stage===4?'<label for="emotion">Expression</label><select id="emotion"><option value="neutral">Neutral</option><option value="happy" '+(happy?'selected':'')+'>Happy</option></select>':'';
   if($('#den'))$('#den').oninput=e=>{stopTour();steps=Number(e.target.value);$('#denValue').textContent=steps+'/10';refresh(false)};
   if($('#chan'))$('#chan').onchange=e=>{channel=Number(e.target.value);refresh(false)};
   if($('#emotion'))$('#emotion').onchange=e=>{happy=e.target.value==='happy';refresh(false)};
 }
 $$('[data-phase]').forEach((el,i)=>{
   el.querySelector('strong').textContent=data[4+i][0];el.querySelector('small').textContent=data[4+i][1];
 });
 $('#number').textContent=(stage+1)+' / '+stages.length;
 $('#back').disabled=stage===0; $('#next').innerHTML=stage===stages.length-1?'Start over ↺':'Continue <kbd>Space</kbd> →';
 $('#play').textContent=auto?'Ⅱ Pause':stage===stages.length-1&&phase===2?'↻ Replay':'▶ Play flow';
 $('#framesPlay').textContent=cycling?'Ⅱ Pause frames':'▷ Play frames';
 buttons('stage',stage);buttons('frame',frame);buttons('sound',sound);
 $('#focus').setAttribute('aria-pressed',String(!whole));$('#all').setAttribute('aria-pressed',String(whole));phaseUI();
}
function refresh(controls=true){
 texture.clear();tip.hidden=true;
 if(pinHit)$('#inspect span').textContent=pinned.name+' · '+inspect(pinHit).split('<code>')[1].split('</code>')[0];
 $('#stamp').textContent=training?'Target → estimate':'Frame '+(frame+1)+' · '+frame*40+' ms';
 updateLesson(controls);filmStrip();sketchMap();render()
}
function endFocus(){
 pinned=null;pinHit=null;hover=null;$('#inspect').hidden=true;tip.hidden=true;
}
function enter(i,fromTour=false){
 if(!fromTour)stopTour();
 stage=clamp(i,0,stages.length-1);phase=0;phaseTime=performance.now();whole=false;endFocus();
 if(!training&&stage===5&&auto)steps=1;
 if(!training&&stage>5&&fromTour)steps=10;
 frameCam();refresh();$('.tour').scrollTop=0;
}
let pausedAt=null;
function stopTour(){
 pausedAt=null;
 auto=false;$('#play').textContent=stage===stages.length-1&&phase===2?'↻ Replay':'▶ Play flow';phaseUI()
}
function stopFrames(){
 cycling=false;$('#framesPlay').textContent='▷ Play frames'
}
function toggleTour(){
 if(auto){
   const elapsed=performance.now()-phaseTime;stopTour();pausedAt=elapsed;$('#play').textContent='▶ Resume';return
 }
 stopFrames();auto=true;
 if(pausedAt!==null){
   phaseTime=performance.now()-pausedAt;pausedAt=null;updateLesson(false);return
 }
 if(stage===stages.length-1&&phase===2){enter(0,true);return}
 endFocus();whole=false;phase=0;phaseTime=performance.now();if(!training&&stage===5)steps=1;
 frameCam();refresh()
}
function showScope(all){
 stopTour();endFocus();whole=all;frameCam();updateLesson(false);
}
$('#play').onclick=toggleTour;$('#back').onclick=()=>enter(stage-1);
$('#next').onclick=()=>enter((stage+1)%stages.length);
$$('[data-sound]').forEach(b=>b.onclick=()=>{sound=b.dataset.sound;D=speechExample(sound);refresh()});
$$('[data-frame]').forEach(b=>b.onclick=()=>{stopFrames();frame=+b.dataset.frame;refresh()});
$$('[data-phase]').forEach(b=>b.onclick=()=>{
 stopTour();whole=false;endFocus();phase=+b.dataset.phase;
 const list=blocks.filter(n=>n.s===stage&&n.part===phase);
 frameCam();
 if(list.length){
  const xx=list.map(n=>n.x),yy=list.map(n=>n.y);
  const dx=Math.max(...xx)-Math.min(...xx),dy=Math.max(...yy)-Math.min(...yy);
  aim.zoom=dx>400?1.05:dy>180?1.18:list.length===1?1.36:1.21;
  aim.x=(Math.min(...xx)+Math.max(...xx))*.35;
  aim.y=.26*stage*gap+.74*(Math.min(...yy)+Math.max(...yy))/2;
 }
 updateLesson(false)
});
$('#framesPlay').onclick=()=>{
 if(cycling){stopFrames();return}
 stopTour();cycling=true;frame=0;frameTime=performance.now();refresh(false)
};
$('#all').onclick=()=>showScope(true);$('#focus').onclick=()=>showScope(false);
$('#reset').onclick=()=>{endFocus();frameCam()};
$('#expand').onclick=async()=>{
 try{if(document.fullscreenElement)await document.exitFullscreen();else await scene.requestFullscreen()}
 catch{scene.classList.toggle('large');resize()}
};
$('#help').onclick=()=>{stopTour();stopFrames();$('#about').showModal()};
$('#close').onclick=()=>$('#about').close();
$('#inspect button').onclick=()=>showScope(false);
function zoom(f,x=W/2,y=H/2){
 const z=clamp(view.zoom*f,.05,8),q=z/view.zoom;
 const cx=W/2-(W<540?0:10),cy=H/2-6;
 moveNow({zoom:z,panX:(view.panX+cx-x)*q+x-cx,panY:(view.panY+cy-y)*q+y-cy});
 tip.hidden=true
}
$('#plus').onclick=()=>zoom(1.32);$('#minus').onclick=()=>zoom(.76);
const pointers=new Map();let drag=null;
function mouse(e){const rect=model.getBoundingClientRect();return[e.clientX-rect.left,e.clientY-rect.top]}
function tooltip(event){
 const [x,y]=mouse(event),h=hit(x,y);
 hover=h?.b||null;tip.hidden=!hover;
 if(hover){
  tip.innerHTML=inspect(h);
  tip.style.left=clamp(x+14,4,W-tip.offsetWidth-5)+'px';
  tip.style.top=(y>=tip.offsetHeight+26?y-tip.offsetHeight-13:clamp(y+17,3,H-tip.offsetHeight-3))+'px';
 }
 model.style.cursor=h?'pointer':'grab'
}
function clickPoint(x,y){
 const h=hit(x,y);
 if(!h){if(pinned)showScope(false);return}
 if(h.tab!==undefined){enter(h.tab);return}
 const b=h.b;
 if(whole||b.s!==stage){enter(b.s);return}
 stopTour();stopFrames();
 if(training&&!h.label){
  if(b.type==='line'||b.type==='clip'||b.type==='sound'||(b.type==='bars'&&T.terms[b.key])){
   const count=visualData(b)[0].length;
   const idx=b.type==='line'?clamp(Math.round((h.u*b.w-16)/(b.w-32)*(count-1)),0,count-1):Math.floor(h.u*count);
   frame=5-count+idx;
  }else if(b.type==='grid'&&!['groups','means','ckpt'].includes(b.key))frame=Math.floor(h.v*5);
 }
 if(b.kind==='matrix'&&['pairs','mean','features','samples'].includes(b.id)&&!h.label){
  const {C,R}=grid(b);frame=Math.floor(h.v*R/(b.id==='pairs'?2:1));
  if(b.id!=='samples')channel=Math.floor(h.u*C)
 }
 if(['mouths','clock','film'].includes(b.kind))frame=Math.floor(h.u*5);
 if(b.kind==='wave'&&!h.label)frame=clamp(Math.floor((h.u*(b.id==='voice'?3200:6480)-(b.id==='voice'?0:1920))/640),0,4);
 phase=b.part;pinned=b;pinHit=h;frameCam(b);refresh();
 $('#inspect').hidden=false;
 $('#inspect span').textContent=b.name+'  ·  '+inspect(h).split('<code>')[1].split('</code>')[0];
}
model.onpointerdown=e=>{
 const [x,y]=mouse(e);model.setPointerCapture(e.pointerId);
 pointers.set(e.pointerId,[x,y]);
 drag={x,y,base:{...view},pan:e.shiftKey||e.button!==0,moved:false};
 if(pointers.size>1){
  const [p,q]=[...pointers.values()];drag.start=Math.hypot(p[0]-q[0],p[1]-q[1]);drag.moved=true
 }
 tip.hidden=true;model.style.cursor='grabbing'
};
model.onpointermove=e=>{
 if(!drag||!pointers.has(e.pointerId)){if(!pointers.size&&e.pointerType!=='touch')tooltip(e);return}
 const [x,y]=mouse(e);pointers.set(e.pointerId,[x,y]);
 if(pointers.size>1){
   const [p,q]=[...pointers.values()];const d=Math.hypot(p[0]-q[0],p[1]-q[1]);if(drag.start>0&&d>0)zoom(d/drag.start,(p[0]+q[0])/2,(p[1]+q[1])/2);drag.start=d;return;
 }
 const dx=x-drag.x,dy=y-drag.y,a=drag.base;
 if(!drag.moved&&Math.hypot(dx,dy)<4)return;drag.moved=true;
 if(drag.pan)moveNow({panX:a.panX+dx,panY:a.panY+dy});
 else moveNow({az:clamp(a.az+dx*.005,-1.16,1.16),el:clamp(a.el-dy*.005,-1.05,1.05)})
};
model.onpointerup=e=>{const ds=drag;drag=null;pointers.delete(e.pointerId);model.style.cursor='grab';if(ds&&!ds.moved&&e.button===0)clickPoint(...mouse(e))};
model.onpointercancel=e=>{pointers.delete(e.pointerId);drag=null};
model.onpointerleave=()=>{tip.hidden=true;hover=null};
model.oncontextmenu=e=>e.preventDefault();
model.addEventListener('wheel',e=>{e.preventDefault();zoom(Math.exp(-clamp(e.deltaY,-150,150)*.0025),...mouse(e))},{passive:false});
document.addEventListener('keydown',e=>{
 if(e.metaKey||e.ctrlKey||e.altKey||$('#about').open||$('#lab').open)return;
 if(e.key==='Escape'){scene.classList.remove('large');showScope(false);return}
 if(e.target.matches('input, select, textarea'))return;
 if(e.key===' '&&e.target.matches('button')&&e.target.matches(':focus-visible'))return;
 if(e.key===' '||e.key==='ArrowRight'){e.preventDefault();enter((stage+1)%stages.length)}
 else if(e.key==='ArrowLeft'){e.preventDefault();enter(stage-1)}
 else if(e.key==='r'||e.key==='R')$('#reset').click();
 else if(e.key==='+'||e.key==='=')zoom(1.32);
 else if(e.key==='-')zoom(.76);
});
const phaseDuration=3000;
let flowTime=0,lastDraw=-100;
function tick(now){
 requestAnimationFrame(tick);
 if(document.hidden||now-lastDraw<25)return;
 const walking=now-turn<680;
 if(auto){
   let n=clamp((now-phaseTime)/phaseDuration);
   if(!training&&stage===5&&phase===1){
    const newSteps=Math.min(10,1+Math.floor(n*10));
    if(steps!==newSteps){steps=newSteps;refresh()}
   }
   if(!training&&stage===stages.length-1){
    const next=Math.min(4,Math.floor((phase+n)*5/3));
    if(next!==frame){frame=next;refresh(false)}
   }
   $('#meter').style.width=(phase+n)*100/3+'%';
   if(n>=1){
    if(phase<2){phase++;phaseTime=now;phaseUI()}
    else if(stage===stages.length-1)stopTour();
    else enter(stage+1,true)
   }
 }
 if(cycling&&now-frameTime>640){frameTime=now;frame=(frame+1)%5;refresh(false)}
 if(!reduce&&pausedAt===null)flowTime=now;
 if(walking||auto||!reduce||lastDraw<turn){moveCamera(now);render()}
 lastDraw=now
}
frameCam(null,true);refresh();resize();
new ResizeObserver(()=>{resize();filmStrip()}).observe(scene);
document.addEventListener('visibilitychange',()=>{if(document.hidden){stopTour();stopFrames()}});
requestAnimationFrame(tick);
</script>
</body>
</html>
