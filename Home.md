<!doctype html>
<html lang="fr"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Brevet Hero</title>
<style>
:root{--bg:#fbf8f1;--card:#fff;--tx:#14213d;--mut:#586178;--g:#1f8a34;--gd:#166a27;--b:#1d3a8a;--y:#ffc933;--r:#c92a2a;--line:#e6e1d4;color-scheme:light;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#0e1626;--card:#16233b;--tx:#f3f1ea;--mut:#a9b3c7;--line:#27375a;--b:#8fb0ff;--r:#ff8787;color-scheme:dark}}
:root[data-theme="dark"]{--bg:#0e1626;--card:#16233b;--tx:#f3f1ea;--mut:#a9b3c7;--line:#27375a;--b:#8fb0ff;--r:#ff8787;color-scheme:dark}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.5 Inter,system-ui,-apple-system,"Segoe UI",sans-serif}
#app{display:flex;min-height:100vh}
nav{position:fixed;left:0;right:0;bottom:0;display:flex;background:var(--card);border-top:2px solid var(--line);padding-bottom:env(safe-area-inset-bottom,0px);z-index:5}
nav .logo{display:none}
nav button{flex:1;border:0;background:none;color:var(--mut);padding:8px 2px;font:600 .72rem/1.2 inherit;display:flex;flex-direction:column;align-items:center;gap:2px;min-height:56px;cursor:pointer}
nav button.on{color:var(--b)}
main{flex:1;width:100%;max-width:760px;margin:0 auto;padding:16px 16px 100px}
@media(min-width:800px){nav{position:sticky;top:0;height:100vh;width:220px;flex-direction:column;border-top:0;border-right:2px solid var(--line);padding:20px 12px;gap:6px}
nav .logo{display:block;font-size:1.3rem;color:var(--g);margin-bottom:12px}
nav button{flex:none;flex-direction:row;gap:10px;font-size:1rem;padding:12px;border-radius:12px;justify-content:flex-start}
nav button.on{background:var(--bg)}main{padding-bottom:40px}}
h1{font-size:1.6rem;margin:.2em 0 .3em}h2{font-size:1.15rem;margin:1.2em 0 .5em}
.card{background:var(--card);border:2px solid var(--line);border-radius:18px;padding:16px;margin:12px 0;box-shadow:0 2px 0 var(--line)}
.row{display:flex;gap:10px;flex-wrap:wrap}.row>*{flex:1;min-width:130px}
.stat{text-align:center}.stat b{display:block;font-size:1.5rem}.stat span{color:var(--mut);font-size:.85rem}
.btn{display:block;width:100%;padding:14px;border:2px solid var(--line);border-radius:14px;font:700 1rem inherit;cursor:pointer;min-height:48px;background:var(--card);color:var(--tx);text-align:center}
.btn.p{background:var(--g);border-color:var(--g);color:#fff;box-shadow:0 4px 0 var(--gd)}
.btn.y{background:var(--y);border-color:var(--y);color:#14213d}
.btn.opt{text-align:left;margin:8px 0}.btn:focus-visible,input:focus-visible,nav button:focus-visible{outline:3px solid var(--b);outline-offset:2px}
.btn.good{border-color:var(--g);background:rgba(31,138,52,.12)}.btn.bad{border-color:var(--r);background:rgba(201,42,42,.1)}
.bar{height:12px;background:var(--line);border-radius:8px;overflow:hidden}.bar i{display:block;height:100%;border-radius:8px}
.tag{display:inline-block;font-size:.75rem;font-weight:700;padding:2px 10px;border-radius:20px;color:#fff}
.mut{color:var(--mut);font-size:.88rem}
input[type=text]{width:100%;padding:14px;font:1.05rem inherit;border:2px solid var(--line);border-radius:14px;background:var(--bg);color:var(--tx)}
.fb{border-radius:14px;padding:14px;margin-top:12px;animation:pop .25s ease-out}
.fb.good{background:rgba(31,138,52,.14);border:2px solid var(--g)}.fb.bad{background:rgba(201,42,42,.1);border:2px solid var(--r)}
@keyframes pop{from{transform:scale(.96);opacity:.5}to{transform:none;opacity:1}}
@media(prefers-reduced-motion:reduce){*{animation:none!important;transition:none!important}}
/* Couche design inspirée d’Apple */
:root{--success:#4ADE80;--error:#FF6B70;--warning:#F2B84B;--info:#7CB8FF;--bg:#F5F5F7;--bg2:#FFFFFF;--card:rgba(255,255,255,.82);--surface:#FFFFFF;--line:rgba(0,0,0,.10);--tx:#1D1D1F;--mut:#6E6E73;--dis:#AEAEB2;--gold:#A88746;--gold-t:#806020;--gold-h:#806020;--title:#806020;--gold-bd:rgba(128,96,32,.65);--gold-bd-h:#806020;--p-bg:rgba(128,96,32,.06);--p-hov:rgba(128,96,32,.12);--btn-bd:rgba(0,0,0,.16);--hov:rgba(0,0,0,.05);--nav-bg:rgba(255,255,255,.8);--isl-bg:rgba(255,255,255,.88);--isl-tx:#1D1D1F;--red-t:#D70015;--blue:var(--gold);--blue-h:var(--gold-h);--b:var(--gold-t);--green:var(--success);--red:var(--error);--orange:var(--warning);--g:var(--success);--y:var(--gold-h);--yellow:var(--gold-h);--r:var(--error);--radius-card:18px;--radius-button:14px;--sh:0 1px 2px rgba(0,0,0,.04),0 8px 24px rgba(0,0,0,.07);--ease:cubic-bezier(.22,.8,.24,1)}
@media(prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#08090C;--bg2:#101218;--card:rgba(255,255,255,.045);--surface:#191C23;--line:rgba(255,255,255,.12);--tx:#F5F5F7;--mut:#A1A5AE;--dis:#6F7480;--gold:#D6B66E;--gold-t:#D6B66E;--gold-h:#F0D99A;--title:#F0D99A;--gold-bd:rgba(214,182,110,.65);--gold-bd-h:#D6B66E;--p-bg:rgba(214,182,110,.06);--p-hov:rgba(214,182,110,.14);--btn-bd:rgba(255,255,255,.16);--hov:rgba(255,255,255,.06);--nav-bg:rgba(16,18,24,.72);--isl-bg:rgba(8,9,12,.78);--isl-tx:#F5F5F7;--red-t:#FF6B70;--sh:0 8px 24px rgba(0,0,0,.5)}}
:root[data-theme="dark"]{--bg:#08090C;--bg2:#101218;--card:rgba(255,255,255,.045);--surface:#191C23;--line:rgba(255,255,255,.12);--tx:#F5F5F7;--mut:#A1A5AE;--dis:#6F7480;--gold:#D6B66E;--gold-t:#D6B66E;--gold-h:#F0D99A;--title:#F0D99A;--gold-bd:rgba(214,182,110,.65);--gold-bd-h:#D6B66E;--p-bg:rgba(214,182,110,.06);--p-hov:rgba(214,182,110,.14);--btn-bd:rgba(255,255,255,.16);--hov:rgba(255,255,255,.06);--nav-bg:rgba(16,18,24,.72);--isl-bg:rgba(8,9,12,.78);--isl-tx:#F5F5F7;--red-t:#FF6B70;--sh:0 8px 24px rgba(0,0,0,.5)}
body{font-family:-apple-system,BlinkMacSystemFont,"SF Pro Display","SF Pro Text",Inter,system-ui,"Segoe UI",sans-serif;letter-spacing:-.011em;-webkit-font-smoothing:antialiased}
h1{font-size:2rem;font-weight:700;letter-spacing:-.03em;line-height:1.15}h2{letter-spacing:-.02em}
main{padding:20px 18px 120px}
.card{border:0;border-radius:24px;box-shadow:var(--sh);padding:20px;margin:14px 0}
.btn{border:0;border-radius:16px;box-shadow:var(--sh);font-weight:600;transition:transform .15s var(--ease),filter .2s}
.btn:hover{filter:brightness(.97)}.btn:active{transform:scale(.97)}
.btn.p{box-shadow:0 6px 16px rgba(31,138,52,.3)}.btn.y{box-shadow:0 6px 16px rgba(255,204,0,.3)}
.btn.opt{padding:16px 18px;font-weight:500}
.btn.good{background:rgba(31,138,52,.14);box-shadow:inset 0 0 0 2px var(--g)}.btn.bad{background:rgba(215,0,21,.08);box-shadow:inset 0 0 0 2px var(--r)}
.bar{height:8px}.bar i{transform-origin:left;animation:grow .8s var(--ease)}
@keyframes grow{from{transform:scaleX(0)}}
.tag{font-weight:600;padding:3px 11px}
nav{left:12px;right:12px;bottom:calc(10px + env(safe-area-inset-bottom,0px));padding-bottom:0;border:0;border-radius:26px;background:color-mix(in srgb,var(--card) 80%,transparent);-webkit-backdrop-filter:saturate(180%) blur(20px);backdrop-filter:saturate(180%) blur(20px);box-shadow:var(--sh)}
nav button{min-height:58px;font-weight:600}nav button svg{transition:transform .2s var(--ease)}nav button.on svg{transform:scale(1.1)}
@media(min-width:800px){nav{left:auto;right:auto;bottom:auto;border-radius:0;background:var(--bg);-webkit-backdrop-filter:none;backdrop-filter:none;box-shadow:none;border-right:1px solid var(--line)}nav button.on{background:var(--card);box-shadow:var(--sh)}main{padding:32px 24px 48px}}
main.in>*{animation:up .4s var(--ease) both}
main.in>:nth-child(2){animation-delay:.04s}main.in>:nth-child(3){animation-delay:.08s}main.in>:nth-child(4){animation-delay:.12s}main.in>:nth-child(5){animation-delay:.16s}main.in>:nth-child(n+6){animation-delay:.2s}
@keyframes up{from{opacity:0;transform:translateY(10px)}}
main.play{padding-top:64px}main.play h2{font-size:1.45rem;line-height:1.3;margin:.7em 0 .8em}
.rw{position:relative;width:104px;height:104px;margin:6px auto}.rw svg{position:absolute;inset:0;transform:rotate(-90deg)}.rw circle{fill:none;stroke-width:9;stroke-linecap:round}.rw .bg{stroke:var(--line)}.rw .fg{stroke-dasharray:264;animation:draw 1s var(--ease)}.rw b{position:absolute;inset:0;display:grid;place-items:center;font-size:1.1rem}
@keyframes draw{from{stroke-dashoffset:264}}
.path{list-style:none;margin:10px 0 14px;padding:0 0 0 14px;border-left:2px solid var(--line)}.path li{position:relative;display:flex;justify-content:space-between;gap:8px;padding:8px 0 8px 18px}.path em{font-style:normal;color:var(--mut);font-size:.8rem}.path .dot{position:absolute;left:-9px;top:14px;width:14px;height:14px;border-radius:50%;background:var(--line);box-shadow:0 0 0 3px var(--card)}.path .s1 .dot{background:var(--y)}.path .s3 .dot{background:var(--g)}.path .s4 .dot{background:var(--r)}
#isl{position:fixed;top:calc(env(safe-area-inset-top,0px) + 8px);left:50%;transform:translateX(-50%);z-index:30;width:190px;background:#000;color:#fff;border-radius:22px;box-shadow:0 8px 24px rgba(0,0,0,.25);overflow:hidden;transition:width .4s var(--ease),border-radius .4s var(--ease),background .3s}
#isl[hidden]{display:none}#isl.e{width:min(92vw,320px);border-radius:28px}#isl.n,#isl.s{width:min(92vw,300px)}#isl.s{background:#0b5d1e}
#ib{all:unset;box-sizing:border-box;display:flex;align-items:center;justify-content:center;width:100%;min-height:36px;padding:6px 14px;cursor:pointer;font:600 .82rem/1.2 inherit;font-variant-numeric:tabular-nums;white-space:nowrap}#ib:focus-visible{outline:3px solid #fff;outline-offset:-3px}
.ex{display:grid;grid-template-rows:0fr;transition:grid-template-rows .35s var(--ease)}#isl.e .ex{grid-template-rows:1fr}.ex>div{overflow:hidden;min-height:0}#ie{padding:0 16px 14px;font-size:.8rem;line-height:1.6}#ie .bar{background:rgba(255,255,255,.25);margin:4px 0 8px}#ie .bar i{background:#fff}
.bgs{display:grid;grid-template-columns:repeat(auto-fill,minmax(140px,1fr));gap:10px;margin-top:12px}.bd{padding:14px;border-radius:18px;background:var(--bg);opacity:.65;display:flex;flex-direction:column;gap:2px;font-size:.9rem}.bd.on{opacity:1;background:rgba(255,204,0,.16)}.bd span{font-size:1.4rem}.bd em{font-style:normal;color:var(--mut);font-size:.78rem}.bd.new{animation:reveal .7s var(--ease) both}@keyframes reveal{from{opacity:0;transform:scale(.85)}60%{transform:scale(1.04)}}
.sj{box-shadow:var(--sh),inset 0 4px 0 var(--c)}
/* Application de la palette : tout passe par les variables de :root */
.btn.p{background:var(--grad-b);color:#fff;font-weight:700;box-shadow:0 6px 16px rgba(0,122,255,.3)}.btn.p:hover{background:var(--blue-h);filter:none}
.btn.y{background:var(--grad-y);color:#1D1D1F;box-shadow:0 6px 16px rgba(255,149,0,.28)}
.btn:focus-visible,input:focus-visible,nav button:focus-visible{outline-color:var(--b)}
.btn.good{background:color-mix(in srgb,var(--green) 16%,var(--card));box-shadow:inset 0 0 0 1.5px var(--green)}.btn.good::after{content:" ✓";font-weight:700}
.btn.bad{background:color-mix(in srgb,var(--red) 12%,var(--card));box-shadow:inset 0 0 0 1.5px var(--red)}.btn.bad::after{content:" ✕";font-weight:700}
.fb.good{background:color-mix(in srgb,var(--green) 16%,var(--card));border:1.5px solid var(--green)}.fb.bad{background:color-mix(in srgb,var(--red) 12%,var(--card));border:1.5px solid var(--red)}
input[type=text]{border:1.5px solid var(--line)}
nav .logo{color:var(--b)}
.tag{display:inline-flex;align-items:center;gap:6px;background:color-mix(in srgb,var(--c) 16%,var(--card));color:var(--tx)}.tag i{width:8px;height:8px;border-radius:50%;background:var(--c)}
.gb{background:var(--grad-b);color:#fff}.gb span{color:#fff}
.path .s1 .dot{background:var(--blue)}.path .s3 .dot{background:var(--green)}.path .s4 .dot{background:var(--orange)}
.bd:not(.on) span{color:var(--dis)}.bd.on{background:color-mix(in srgb,var(--yellow) 20%,var(--card))}
#isl{background:var(--isl-bg);color:var(--isl-tx);box-shadow:var(--sh),0 0 0 1px var(--line)}#isl.s{background:var(--grad-g);color:#1D1D1F}
#isl.n #ic::before{content:"●";color:var(--blue);margin-right:8px}#isl.s #ic::before{content:"✓";margin-right:8px;font-weight:700}
#ib:focus-visible{outline-color:var(--b)}#ie .bar{background:var(--line)}#ie .bar i{background:var(--blue)}#it{color:var(--b)}
/* === Black & Gold Glass === */
body{background:var(--bg);color:var(--tx)}
h1{color:var(--title)}h2,.stat b{color:var(--gold-t)}.cu{color:var(--gold-h)}
.card{background:var(--card);border:1px solid var(--line);border-radius:var(--radius-card);box-shadow:none;-webkit-backdrop-filter:blur(18px) saturate(140%);backdrop-filter:blur(18px) saturate(140%)}
@supports not ((backdrop-filter:blur(1px)) or (-webkit-backdrop-filter:blur(1px))){.card,nav,#isl{background:var(--surface)}}
.btn{background:transparent;color:var(--tx);border:1px solid var(--btn-bd);border-radius:var(--radius-button);box-shadow:none;transition:background .2s,border-color .2s,color .2s,transform .18s var(--ease),filter .2s}
.btn:hover{background:var(--hov);filter:none}.btn:active{transform:scale(.98)}.btn.opt:hover:not(:disabled){border-color:var(--gold)}
.btn.p,.btn.y{position:relative;overflow:hidden;background:var(--p-bg);color:var(--gold-t);border-color:var(--gold-bd);font-weight:700}
.btn.p:hover,.btn.y:hover{background:var(--p-hov);color:var(--gold-h);border-color:var(--gold-bd-h);filter:brightness(1.08)}
.btn.p::before,.btn.y::before{content:"";position:absolute;inset:0;background:linear-gradient(110deg,transparent 30%,rgba(240,217,154,.2) 50%,transparent 70%);transform:translateX(-100%);transition:transform .6s;pointer-events:none}
.btn.p:hover::before,.btn.y:hover::before{transform:translateX(100%)}
.btn:disabled{background:transparent;color:var(--dis);border-color:var(--line);cursor:not-allowed;filter:none}
.btn.good{background:color-mix(in srgb,var(--success) 12%,transparent);border-color:var(--success);color:var(--tx);box-shadow:none}
.btn.bad{background:color-mix(in srgb,var(--error) 12%,transparent);border-color:var(--error);color:var(--tx);box-shadow:none}
.fb.good{background:color-mix(in srgb,var(--success) 12%,transparent);border:1.5px solid var(--success);animation:pop .25s ease-out,halo .9s ease-out}
.fb.bad{background:color-mix(in srgb,var(--error) 12%,transparent);border:1.5px solid var(--error)}
@keyframes halo{from{box-shadow:0 0 0 0 rgba(214,182,110,.4)}to{box-shadow:0 0 0 16px rgba(214,182,110,0)}}
input[type=text]{background:var(--bg2);color:var(--tx);border:1px solid var(--btn-bd)}
nav{background:var(--nav-bg);border:1px solid var(--line)}nav button.on{color:var(--gold-t)}nav .logo{color:var(--title)}
@media(min-width:800px){nav{background:var(--bg2);border:0;border-right:1px solid var(--line)}nav button.on{background:var(--p-bg);box-shadow:none}}
.gb{background:var(--card);color:var(--tx)}.gb span{color:var(--mut)}
.path .dot{background:var(--line);box-shadow:0 0 0 3px var(--bg2)}.path .s1 .dot{background:var(--gold)}.path .s3 .dot{background:var(--success)}.path .s4 .dot{background:var(--warning)}
.bd{background:transparent;border:1px solid var(--line)}.bd.on{background:color-mix(in srgb,var(--gold) 10%,transparent);border-color:var(--gold-bd)}.bd.on span{color:var(--gold-t)}
#isl{background:var(--isl-bg);color:var(--isl-tx);-webkit-backdrop-filter:blur(18px) saturate(140%);backdrop-filter:blur(18px) saturate(140%);box-shadow:0 8px 24px rgba(0,0,0,.3),0 0 0 1px var(--line)}
#isl.s{background:var(--isl-bg);color:var(--isl-tx);box-shadow:0 8px 24px rgba(0,0,0,.3),0 0 0 1px var(--gold-bd)}
#isl.n #ic::before{color:var(--gold-t)}#isl.s #ic::before{color:var(--success)}#it{color:var(--gold-t)}
.seg{display:flex;gap:4px;padding:4px;border:1px solid var(--line);border-radius:14px;background:var(--card);margin:10px 0}.seg button{flex:1;min-height:44px;border:0;border-radius:11px;background:transparent;color:var(--mut);font:600 .85rem/1.2 inherit;cursor:pointer;transition:background .2s,color .2s}.seg button.on{background:var(--p-bg);color:var(--gold-t);box-shadow:inset 0 0 0 1px var(--gold-bd)}.seg button:focus-visible{outline:3px solid var(--b)}
.sws{display:grid;grid-template-columns:repeat(auto-fill,minmax(96px,1fr));gap:10px;margin-top:12px}.sw{display:flex;flex-direction:column;align-items:center;gap:6px;padding:10px;min-height:44px;border:1px solid var(--line);border-radius:14px;background:transparent;color:var(--tx);font:600 .8rem/1.2 inherit;cursor:pointer;transition:border-color .2s,transform .15s}.sw:active{transform:scale(.97)}.sw i{display:block;width:40px;height:40px;border-radius:50%;border:1px solid var(--btn-bd)}.sw.on{border-color:var(--gold);box-shadow:inset 0 0 0 1px var(--gold)}.sw:focus-visible{outline:3px solid var(--b)}
textarea{width:100%;margin:8px 0;padding:12px;font:.8rem/1.4 ui-monospace,Menlo,monospace;border:1px solid var(--btn-bd);border-radius:12px;background:var(--bg2);color:var(--tx)}
select{width:100%;margin:6px 0 10px;padding:12px;border:1px solid var(--btn-bd);border-radius:12px;background:var(--bg2);color:var(--tx);font:inherit}.qg{display:flex;flex-wrap:wrap;gap:8px;margin:10px 0}.qg button{min-width:44px;min-height:44px;border:1px solid var(--btn-bd);border-radius:10px;background:transparent;color:var(--tx);font:600 .9rem inherit;cursor:pointer}.qg .on{border-color:var(--gold);color:var(--gold-t)}.qg .dn{background:var(--p-bg)}
.rt{display:flex;align-items:center;gap:8px;flex-wrap:wrap;justify-content:flex-end}.fbtn{border:1px solid var(--gold-bd);background:var(--p-bg);color:var(--gold-t);border-radius:10px;padding:6px 12px;min-height:44px;font:600 .8rem inherit;cursor:pointer;transition:background .2s,transform .15s}.fbtn:hover{background:var(--p-hov)}.fbtn:active{transform:scale(.97)}.fbtn:focus-visible{outline:3px solid var(--b)}
ol li{margin:.3em 0}
.wk{display:flex;justify-content:space-between;gap:6px;margin:12px 0}.wd{flex:1;text-align:center;font-size:.75rem;color:var(--mut);display:flex;flex-direction:column;align-items:center;gap:4px}.wd i{display:grid;place-items:center;width:34px;height:34px;border-radius:50%;border:1px solid var(--line);font-style:normal;color:var(--gold-t)}.wd.td i{border-color:var(--gold)}
.fl{display:block;margin:0 auto}.fl .fo{fill:var(--warning)}.fl .fi{fill:var(--gold-h)}.fl.risk .fo,.fl.risk .fi{fill:none;stroke:var(--warning);stroke-width:1.2}.fl.out .fo{fill:var(--dis)}.fl.out .fi{fill:var(--line)}.fl.lit{animation:ignite .7s var(--ease)}@keyframes ignite{from{transform:scale(.6);opacity:.2}}.fc b{font-size:2rem}
.sr{position:absolute;width:1px;height:1px;overflow:hidden;clip:rect(0 0 0 0);white-space:nowrap}
</style></head>
<body><div id="app"></div><div id="isl" class="c" hidden><button id="ib" type="button" aria-expanded="false" aria-label="Détails de la session" onclick="islT()"><span id="ic"></span></button><div class="ex"><div id="ie"></div></div></div><div id="ia" class="sr" aria-live="polite"></div>
<script>
const D=864e5,KEY='brevethero1',EXAM='2027-06-24T08:00:00';
const SU={fr:['Français','#D6B66E'],ma:['Mathématiques','#7CB8FF'],hi:['Histoire','#F0D99A'],ge:['Géographie','#A88746'],pc:['Physique-chimie','#7CB8FF'],te:['Technologie','#7CB8FF'],em:['EMC','#F0D99A'],sc:['SVT','#A88746'],an:['Anglais','#D6B66E']};
const NAMES=['À découvrir','En apprentissage','À consolider','Maîtrisée','À revoir en priorité'];
// [id, matière, notion, type, énoncé, options, réponse, explication]
const Q=[
['m1','ma','Théorème de Pythagore','qcm','Un triangle rectangle a deux côtés de l’angle droit mesurant 3 cm et 4 cm. Quelle est la longueur de l’hypoténuse ?',['5 cm','7 cm','6 cm','12 cm'],0,'L’hypoténuse est le côté opposé à l’angle droit. 3² + 4² = 9 + 16 = 25, donc l’hypoténuse mesure √25 = 5 cm. Erreur fréquente : additionner 3 + 4.'],
['m2','ma','Théorème de Pythagore','vf','Le théorème de Pythagore s’applique à tous les triangles.',null,false,'Il ne s’applique qu’aux triangles rectangles. Dans un triangle quelconque, a² + b² n’est pas égal à c².'],
['m3','ma','Fractions','trou','Calcule 2/3 + 1/6 et donne le résultat sous forme de fraction (écris 5/6, par exemple).',null,['5/6'],'On met au même dénominateur : 2/3 = 4/6, donc 4/6 + 1/6 = 5/6. On n’additionne jamais les dénominateurs.'],
['m4','ma','Calcul littéral','qcm','Quel est le développement de (x + 3)² ?',['x² + 9','x² + 6x + 9','x² + 3x + 9','2x + 6'],1,'Identité remarquable : (a + b)² = a² + 2ab + b². Ici 2 × x × 3 = 6x. Erreur fréquente : oublier le double produit.'],
['m5','ma','Trigonométrie','trou','Dans un triangle rectangle, cos(angle) = côté ___ / hypoténuse.',null,['adjacent','côté adjacent'],'Moyen mnémotechnique : SOH-CAH-TOA. Cosinus = Adjacent / Hypoténuse.'],
['f1','fr','Conjugaison','qcm','Complète : « Il faut que tu ___ ta leçon. » (verbe savoir)',['sais','saches','sache','saiches'],1,'Après « il faut que », on emploie le subjonctif présent : que tu saches.'],
['f2','fr','Figures de style','qcm','Quelle figure de style est employée dans : « Il est fort comme un lion » ?',['Métaphore','Comparaison','Hyperbole','Antithèse'],1,'Il y a un outil de comparaison (« comme ») : c’est une comparaison. Sans outil, ce serait une métaphore.'],
['f3','fr','Accords','vf','Le participe passé employé avec l’auxiliaire avoir s’accorde toujours avec le sujet.',null,false,'Avec avoir, il s’accorde avec le COD seulement si celui-ci est placé avant le verbe (« les fleurs que j’ai cueillies »).'],
['f4','fr','Accords','trou','Complète : « Les fleurs que j’ai ___ (cueillir) sont belles. »',null,['cueillies'],'Le COD « que » (= les fleurs) est placé avant le verbe, féminin pluriel : cueillies.'],
['h1','hi','Première Guerre mondiale','qcm','En quelle année commence la Première Guerre mondiale ?',['1905','1914','1918','1939'],1,'Elle débute en 1914 et se termine en 1918 (armistice du 11 novembre).'],
['h2','hi','Seconde Guerre mondiale','qcm','En quelle année la Seconde Guerre mondiale se termine-t-elle en Europe ?',['1942','1944','1945','1950'],2,'La capitulation de l’Allemagne a lieu en mai 1945 (8 mai en France).'],
['h3','hi','France depuis 1945','vf','La Ve République a été instaurée en 1958.',null,true,'La Constitution de la Ve République date de 1958, à l’époque du général de Gaulle.'],
['h4','hi','Seconde Guerre mondiale','trou','Le génocide des Juifs d’Europe par les nazis est aussi appelé la ___.',null,['shoah'],'Le terme « Shoah » désigne ce génocide. Le génocide des Tsiganes est lui aussi reconnu par les historiens.'],
['g1','ge','Territoires ultramarins','vf','La Réunion est un département et région d’outre-mer situé dans l’océan Indien.',null,true,'La Réunion fait partie de la France et de l’Union européenne ; elle se trouve dans l’océan Indien.'],
['e1','em','Valeurs de la République','qcm','Quelle est la devise de la République française ?',['Liberté, Égalité, Fraternité','Travail, Famille, Patrie','Unité, Justice, Progrès','Paix, Liberté, Droit'],0,'« Liberté, Égalité, Fraternité » figure dans la Constitution de 1958.'],
['e2','em','Laïcité','vf','La laïcité garantit la liberté de conscience.',null,true,'La laïcité garantit la liberté de croire ou de ne pas croire, et l’égalité de tous, quelles que soient leurs convictions.'],
['e3','em','Laïcité','qcm','Quelle loi a séparé les Églises et l’État ?',['1789','1882','1905','1958'],2,'La loi du 9 décembre 1905 organise la séparation des Églises et de l’État.'],
['s1','pc','Électricité','qcm','Quelle est l’unité de la tension électrique ?',['Ampère','Volt','Ohm','Watt'],1,'La tension se mesure en volts (V) avec un voltmètre branché en dérivation.'],
['s2','pc','Électricité','trou','Loi d’Ohm : U = R × ___ (donne le symbole de la grandeur).',null,['i'],'U = R × I : tension (V) = résistance (Ω) × intensité (A).'],
['s3','sc','Génétique','vf','L’ADN est le support de l’information génétique.',null,true,'L’ADN, présent dans les chromosomes du noyau, porte l’information génétique.'],
['a1','an','Past simple','qcm','What is the past simple of “go”?',['goed','gone','went','going'],2,'“Go” est un verbe irrégulier : go – went – gone.'],
['a2','an','Verbes irréguliers','trou','Past simple of “buy” : ___',null,['bought'],'Verbe irrégulier : buy – bought – bought.']
,
['m6','ma','Pourcentages','qcm','Combien font 15 % de 200 ?',['30','15','20','35'],0,'15 % de 200 = 200 × 15 / 100 = 30.'],
['m7','ma','Équations','trou','Résous x + 7 = 12. Que vaut x ?',null,['5'],'On soustrait 7 des deux côtés : x = 12 − 7 = 5.'],
['m8','ma','Théorème de Pythagore','trou','ABC est rectangle en A, avec AB = 6 et BC = 10. Calcule AC.',null,['8','8cm'],'BC est l’hypoténuse : AB² + AC² = BC², donc 36 + AC² = 100, AC² = 64 et AC = 8.'],
['m9','ma','Équations','qcm','Résous 3x − 5 = 2x + 4.',['x = 1','x = 9','x = −9','x = 4,5'],1,'On regroupe les x : 3x − 2x = 4 + 5, donc x = 9.'],
['f5','fr','Classes grammaticales','qcm','Quelle est la nature du mot « rapidement » dans « Il court rapidement » ?',['Adjectif','Adverbe','Nom','Verbe'],1,'« Rapidement » précise le verbe et ne varie pas : c’est un adverbe.'],
['f7','fr','Fonctions grammaticales','qcm','Dans « Les enfants jouent dans le jardin. », quelle est la fonction de « dans le jardin » ?',['Sujet','COD','Complément circonstanciel de lieu','Attribut du sujet'],2,'Il indique où se passe l’action et on peut le déplacer ou le supprimer : complément circonstanciel de lieu.'],
['f8','fr','Conjugaison','qcm','Quel temps est employé dans « Quand il eut fini, il partit » ?',['Passé simple','Passé antérieur','Plus-que-parfait','Imparfait'],1,'« Eut fini » = auxiliaire au passé simple + participe passé : c’est le passé antérieur.'],
['f9','fr','Figures de style','qcm','Quelle figure de style est employée dans « Cet homme est un lion » ?',['Comparaison','Métaphore','Personnification','Litote'],1,'Il n’y a pas d’outil de comparaison : c’est une métaphore.'],
['h5','hi','Seconde Guerre mondiale','vf','Le 8 mai 1945 marque la capitulation de l’Allemagne nazie.',null,true,'Cette date marque la fin des combats en Europe.'],
['h6','hi','Régimes totalitaires','qcm','Quel régime Hitler instaure-t-il en Allemagne après 1933 ?',['Un régime nazi (totalitaire)','Une monarchie','Une démocratie parlementaire','Un régime communiste'],0,'Hitler devient chancelier en janvier 1933 et met en place une dictature nazie.'],
['h7','hi','Première Guerre mondiale','qcm','Quel traité de 1919 est signé avec l’Allemagne après la Première Guerre mondiale ?',['Traité de Versailles','Traité de Rome','Traité de Maastricht','Traité de Vienne'],0,'Le traité de Versailles est signé le 28 juin 1919.'],
['h9','hi','Construction européenne','qcm','En quelle année est signé le traité de Rome, qui crée la CEE ?',['1945','1951','1957','1992'],2,'Le traité de Rome date de 1957. Ne pas confondre avec 1951 (CECA) et 1992 (Maastricht).'],
['h10','hi','Décolonisation','qcm','Quels accords de 1962 mènent à la fin de la guerre d’Algérie ?',['Accords d’Évian','Accords de Munich','Accords de Matignon','Traité de Rome'],0,'Les accords d’Évian (mars 1962) prévoient le cessez-le-feu ; l’indépendance est proclamée en juillet 1962.'],
['g2','ge','Repères','qcm','Quel océan borde la côte ouest de la France métropolitaine ?',['Atlantique','Pacifique','Indien','Arctique'],0,'La façade ouest donne sur l’océan Atlantique.'],
['g4','ge','Territoires ultramarins','qcm','Lequel de ces territoires est un DROM ?',['La Guadeloupe','La Polynésie française','La Nouvelle-Calédonie','Wallis-et-Futuna'],0,'Les DROM sont la Guadeloupe, la Martinique, la Guyane, La Réunion et Mayotte. Les autres sont des collectivités d’outre-mer ou à statut particulier.'],
['g5','ge','Aménagement','qcm','Que désigne l’aménagement du territoire ?',['Les actions qui organisent et équilibrent le développement d’un territoire','La mesure de la population','Le tracé des frontières','La construction d’une seule maison'],0,'C’est l’ensemble des choix et actions publics visant à organiser l’espace (transports, services, activités).'],
['g6','ge','Urbanisation','qcm','Qu’est-ce que la métropolisation ?',['La concentration des hommes, des activités et des fonctions de commandement dans les grandes villes','Le départ des habitants vers les campagnes','La création d’un parc naturel','La construction d’autoroutes'],0,'Les métropoles concentrent population, richesses et pouvoirs de décision.'],
['g7','ge','Aménagement','qcm','Un regroupement d’entreprises, de centres de recherche et de formation d’une même filière s’appelle :',['Un pôle de compétitivité','Une zone rurale','Un parc national','Un port franc'],0,'Les pôles de compétitivité favorisent l’innovation par la proximité des acteurs.'],
['p1','pc','Électricité','qcm','Quelle est l’unité de l’intensité du courant électrique ?',['Ampère','Volt','Watt','Joule'],0,'L’intensité se mesure en ampères (A) avec un ampèremètre branché en série.'],
['p2','pc','Électricité','qcm','Avec R = 10 Ω et I = 0,5 A, quelle est la tension U ?',['5 V','20 V','0,05 V','10,5 V'],0,'U = R × I = 10 × 0,5 = 5 V.'],
['p3','pc','Énergie','trou','Un appareil de 100 W fonctionne 2 h. Quelle énergie consomme-t-il, en Wh ?',null,['200','200wh'],'E = P × t = 100 × 2 = 200 Wh.'],
['p4','pc','Chimie','qcm','Quelle est la formule chimique de l’eau ?',['H₂O','CO₂','O₂','NaCl'],0,'Une molécule d’eau contient 2 atomes d’hydrogène et 1 atome d’oxygène.'],
['p6','pc','Mouvement','trou','Un véhicule parcourt 90 km en 1 h 30 min. Quelle est sa vitesse moyenne en km/h ?',null,['60','60km/h'],'v = d / t = 90 / 1,5 = 60 km/h. Attention : 1 h 30 min = 1,5 h, pas 1,30 h.'],
['t1','te','Chaîne d’information','qcm','Quel composant mesure une grandeur physique (température, lumière…) ?',['Un capteur','Un actionneur','Un afficheur','Une batterie'],0,'Le capteur acquiert l’information du milieu.'],
['t2','te','Chaîne d’énergie','qcm','Quel composant transforme une énergie en mouvement, lumière ou chaleur ?',['Un capteur','Un actionneur','Un programme','Un câble'],1,'Un moteur ou une lampe sont des actionneurs.'],
['t3','te','Démarche de projet','vf','Un cahier des charges liste les fonctions et les contraintes qu’un objet technique doit respecter.',null,true,'Il formalise le besoin avant la conception.'],
['t4','te','Programmation','qcm','Dans « si la température est supérieure à 25 °C alors allumer le ventilateur », quelle structure est utilisée ?',['Une condition (si… alors)','Une boucle','Une variable','Une fonction'],0,'C’est une structure conditionnelle.'],
['t5','te','Chaîne d’information','qcm','Dans une chaîne d’information, la fonction « traiter » est assurée par :',['Une carte programmable','Un capteur','Un moteur','Une pile'],0,'Une carte programmable reçoit les données des capteurs et commande les actionneurs.'],
['t6','te','Chaîne d’énergie','qcm','Quel est l’ordre des fonctions d’une chaîne d’énergie ?',['Alimenter, distribuer, convertir, transmettre','Convertir, alimenter, transmettre, distribuer','Transmettre, convertir, distribuer, alimenter','Distribuer, transmettre, alimenter, convertir'],0,'On alimente, on distribue, on convertit, puis on transmet l’énergie.'],
['t7','te','Programmation','qcm','On exécute : x ← 4 ; x ← x + 3 ; afficher x. Qu’affiche-t-on ?',['7','4','3','12'],0,'x vaut d’abord 4, puis 4 + 3 = 7.'],
['v1','sc','Santé','vf','Un vaccin stimule le système immunitaire.',null,true,'Il prépare l’organisme à reconnaître un microbe.'],
['v4','sc','Génétique','qcm','Les différentes versions d’un même gène s’appellent :',['Des allèles','Des protéines','Des chromosomes','Des membranes'],0,'Un caractère héréditaire dépend de la combinaison des allèles reçus des deux parents.']
];
const LN=['Adaptatif','Débutant','Intermédiaire','Niveau brevet'],CORE=['fr','ma','hi','ge'];
const LV={m1:1,m2:1,m3:2,m4:2,m5:2,m6:1,m7:1,m8:3,m9:3,f1:2,f2:1,f3:2,f4:3,f5:1,f7:2,f8:3,f9:2,h1:1,h2:1,h3:2,h4:2,h5:1,h6:2,h7:2,h9:3,h10:3,g1:1,g2:1,g4:2,g5:2,g6:3,g7:3,s1:1,s2:2,p1:1,p2:2,p3:3,p4:1,p6:3,t1:1,t2:1,t3:2,t4:2,t5:2,t6:3,t7:3,s3:1,v1:1,v4:3,e1:1,e2:2,e3:2,a1:1,a2:2};
const lvq=q=>LV[q[0]]||q[8]||1,C=(id,s,n,d,q,o,a,e)=>[id,s,n,'qcm',q,o,a,e,d],V=(id,s,n,d,q,a,e)=>[id,s,n,'vf',q,null,a,e,d],T=(id,s,n,d,q,a,e)=>[id,s,n,'trou',q,null,a,e,d];
Q.push(
C('m20','ma','Nombres et calculs',1,'Combien font 3 × (4 + 2) ?',['18','14','12','10'],0,'On calcule d’abord la parenthèse : 4 + 2 = 6, puis 3 × 6 = 18.'),
T('m21','ma','Proportionnalité',1,'3 stylos coûtent 6 €. Combien coûtent 5 stylos (en euros) ?',['10'],'Un stylo coûte 6 ÷ 3 = 2 €, donc 5 × 2 = 10 €.'),
V('m22','ma','Géométrie',1,'La somme des angles d’un triangle est égale à 180°.',true,'C’est vrai pour tous les triangles.'),
C('m23','ma','Fractions',1,'Quelle fraction est égale à 1/2 ?',['2/4','2/3','1/3','3/5'],0,'On simplifie 2/4 par 2 : on obtient 1/2.'),
C('m24','ma','Puissances',2,'Combien vaut 2⁵ ?',['32','10','25','16'],0,'2⁵ = 2 × 2 × 2 × 2 × 2 = 32. Erreur fréquente : calculer 2 × 5.'),
C('m25','ma','Équations',2,'Résous 2x + 3 = 11.',['x = 4','x = 7','x = 5','x = 14'],0,'2x = 11 − 3 = 8, donc x = 4.'),
C('m26','ma','Statistiques',2,'Quelle est la moyenne de 8, 10 et 12 ?',['10','12','9','30'],0,'(8 + 10 + 12) ÷ 3 = 30 ÷ 3 = 10.'),
C('m27','ma','Probabilités',2,'Un sac contient 3 billes rouges et 7 bleues. Quelle est la probabilité de tirer une bille rouge ?',['3/10','3/7','7/10','1/3'],0,'Cas favorables : 3 ; cas possibles : 10. Probabilité = 3/10.'),
C('m28','ma','Théorème de Thalès',3,'Dans ABC, M est sur [AB] et N sur [AC], avec (MN) parallèle à (BC). AM = 3, AB = 9, AN = 2. Que vaut AC ?',['6','4,5','18','3'],0,'AM/AB = AN/AC, donc 3/9 = 2/AC et AC = 2 × 9 ÷ 3 = 6.'),
C('m29','ma','Fonctions',3,'Soit f(x) = 2x − 3. Que vaut f(4) ?',['5','11','8','−5'],0,'f(4) = 2 × 4 − 3 = 5.'),
T('m30','ma','Trigonométrie',3,'Dans un triangle rectangle, l’hypoténuse mesure 10 cm et un angle aigu mesure 30° (sin 30° = 0,5). Quelle est la longueur du côté opposé à cet angle, en cm ?',['5'],'sin = opposé ÷ hypoténuse, donc opposé = 10 × 0,5 = 5 cm.'),
C('m31','ma','Calcul littéral',3,'Factorise x² − 9.',['(x − 3)(x + 3)','(x − 3)²','(x + 3)²','x(x − 9)'],0,'a² − b² = (a − b)(a + b), avec a = x et b = 3.'),
T('m32','ma','Pourcentages',3,'Un prix de 50 € augmente de 20 %, puis baisse de 20 %. Quel est le prix final, en € ?',['48'],'50 × 1,2 = 60, puis 60 × 0,8 = 48. Une hausse et une baisse de même pourcentage ne s’annulent pas.'),
C('f20','fr','Classes grammaticales',1,'Quelle est la nature du mot « belle » dans « une belle maison » ?',['Adjectif qualificatif','Nom','Verbe','Adverbe'],0,'« Belle » qualifie le nom « maison » : c’est un adjectif qualificatif.'),
V('f21','fr','Accords',1,'Dans « les chats noirs », « noirs » s’accorde avec « chats ».',true,'L’adjectif s’accorde en genre et en nombre avec le nom.'),
T('f22','fr','Conjugaison',1,'Complète au présent : « Nous ___ (finir) nos devoirs. »',['finissons'],'Finir est un verbe du 2e groupe : nous finissons.'),
C('f23','fr','Vocabulaire',1,'Quel est le contraire de « courageux » ?',['Lâche','Brave','Fort','Rapide'],0,'Le contraire (antonyme) de « courageux » est « lâche ».'),
C('f24','fr','Fonctions grammaticales',2,'Dans « Marie lit un livre », quelle est la fonction de « un livre » ?',['COD','Sujet','Attribut','Complément circonstanciel'],0,'On répond à « Marie lit quoi ? » : « un livre » est COD.'),
C('f25','fr','Orthographe',2,'Quelle phrase est correcte ?',['Ils ont mangé des pommes.','Ils on mangé des pommes.','Ils ont manger des pommes.','Ils ont mangées des pommes.'],0,'« Ont » est l’auxiliaire avoir. Le participe passé « mangé » reste invariable car le COD est placé après.'),
C('f26','fr','Figures de style',2,'Quelle figure de style est employée dans « Je meurs de faim » ?',['Hyperbole','Litote','Antithèse','Comparaison'],0,'C’est une exagération : une hyperbole.'),
T('f27','fr','Orthographe',2,'Complète : « Il est tombé ___ terre. » (a ou à ?)',['à'],'« À » est une préposition. On ne peut pas le remplacer par « avait ».'),
C('f28','fr','Fonctions grammaticales',3,'Dans « Elle semble fatiguée », quelle est la fonction de « fatiguée » ?',['Attribut du sujet','COD','Épithète','Complément circonstanciel'],0,'« Sembler » est un verbe d’état : l’adjectif est attribut du sujet.'),
C('f29','fr','Propositions',3,'Dans « Je pense qu’il viendra », « qu’il viendra » est une proposition :',['Subordonnée complétive','Subordonnée relative','Indépendante','Coordonnée'],0,'Elle complète le verbe « penser » et commence par « que » : c’est une subordonnée complétive.'),
C('f30','fr','Procédés d’écriture',3,'Quel est l’effet d’une anaphore (répétition d’un mot en début de phrases) ?',['Un effet d’insistance','Une atténuation','Une opposition','Une comparaison'],0,'Répéter un mot en début de phrases insiste sur une idée.'),
T('f31','fr','Accords',3,'Complète : « Les efforts qu’elle a ___ (fournir) ont payé. »',['fournis'],'Le COD « que » (= les efforts, masculin pluriel) est placé avant le verbe : fournis.'),
C('h20','hi','Seconde Guerre mondiale',1,'Qui lance l’appel du 18 juin 1940 depuis Londres ?',['Charles de Gaulle','Philippe Pétain','Georges Clemenceau','Napoléon Bonaparte'],0,'De Gaulle appelle les Français à poursuivre le combat.'),
V('h21','hi','Première Guerre mondiale',1,'La bataille de Verdun a eu lieu pendant la Première Guerre mondiale.',true,'Verdun (1916) est l’une des batailles les plus longues et les plus meurtrières.'),
C('h22','hi','France depuis 1945',2,'En quelle année les Françaises votent-elles pour la première fois à une élection ?',['1945','1789','1914','1968'],0,'Le droit de vote est accordé en 1944 et exercé pour la première fois en 1945.'),
C('h23','hi','Seconde Guerre mondiale',1,'Quel pays l’Allemagne attaque-t-elle en septembre 1939, ce qui déclenche la guerre ?',['La Pologne','La Belgique','L’Italie','La Suisse'],0,'L’invasion de la Pologne amène la France et le Royaume-Uni à déclarer la guerre à l’Allemagne.'),
C('h24','hi','Régimes totalitaires',2,'Quel dictateur dirige l’URSS de la fin des années 1920 à 1953 ?',['Staline','Lénine','Trotski','Gorbatchev'],0,'Staline exerce un pouvoir totalitaire jusqu’à sa mort en 1953.'),
C('h25','hi','Guerre froide',2,'Quel mur est construit en 1961 pour séparer deux parties d’une même ville ?',['Le mur de Berlin','Le mur d’Hadrien','Le mur de l’Atlantique','La Grande Muraille'],0,'Le mur de Berlin sépare Berlin-Est et Berlin-Ouest de 1961 à 1989.'),
V('h26','hi','Décolonisation',2,'L’Inde devient indépendante en 1947.',true,'L’Inde obtient son indépendance du Royaume-Uni en 1947.'),
C('h27','hi','Seconde Guerre mondiale',3,'Quel nom de code désigne l’opération du débarquement allié en Normandie en 1944 ?',['Overlord','Barbarossa','Torch','Dragoon'],0,'Overlord désigne la bataille de Normandie. Barbarossa est l’invasion de l’URSS par l’Allemagne en 1941.'),
C('h28','hi','Régimes totalitaires',3,'Quelles lois de 1935 retirent leurs droits aux Juifs allemands ?',['Les lois de Nuremberg','Le traité de Versailles','La Constitution de Weimar','Le pacte germano-soviétique'],0,'Les lois de Nuremberg (1935) instaurent une discrimination légale.'),
C('h29','hi','France depuis 1945',3,'Quel mouvement marque la société française en mai 1968 ?',['Une grève générale et un mouvement étudiant','Une guerre civile','Un coup d’État','L’abolition de la monarchie'],0,'Mai 1968 : mouvement étudiant et grève générale, avec de profonds changements de société.'),
C('h30','hi','Construction européenne',3,'Quel traité signé en 1992 crée l’Union européenne ?',['Maastricht','Rome','Versailles','Lisbonne'],0,'Le traité de Maastricht fonde l’Union européenne.'),
C('g20','ge','Repères',1,'Quelle est la capitale de la France ?',['Paris','Lyon','Marseille','Bordeaux'],0,'Paris est la capitale et la plus grande ville du pays.'),
V('g21','ge','Repères',1,'La mer Méditerranée borde le sud de la France métropolitaine.',true,'La côte méditerranéenne s’étend du Languedoc à la frontière italienne.'),
C('g22','ge','Territoires ultramarins',1,'Quelle île est un département d’outre-mer dans les Caraïbes ?',['La Martinique','La Corse','La Réunion','Tahiti'],0,'La Martinique est aux Antilles ; La Réunion est dans l’océan Indien ; Tahiti est en Polynésie.'),
C('g23','ge','Urbanisation',1,'Comment appelle-t-on une très grande ville qui concentre population, emplois et pouvoirs ?',['Une métropole','Un hameau','Un village','Un bourg'],0,'Une métropole concentre habitants, activités et fonctions de décision.'),
C('g24','ge','Mobilités',2,'Quel mode de transport rapide relie Paris à de nombreuses grandes villes ?',['Le TGV','Le tramway','Le RER','Le métro'],0,'Le réseau TGV est organisé en étoile autour de Paris.'),
C('g25','ge','Union européenne',2,'Quelle monnaie est commune à de nombreux pays de l’Union européenne ?',['L’euro','Le franc','Le dollar','La livre'],0,'L’euro est utilisé par les États de la zone euro.'),
C('g26','ge','Développement durable',2,'Quelle source d’énergie est renouvelable ?',['L’énergie solaire','Le charbon','Le pétrole','Le gaz naturel'],0,'Le solaire se renouvelle naturellement, contrairement aux énergies fossiles.'),
C('g27','ge','Population',2,'Quel mot désigne la répartition des habitants sur un territoire ?',['Le peuplement','Le relief','Le climat','Le commerce'],0,'Le peuplement décrit où et comment la population se répartit.'),
C('g28','ge','Mondialisation',3,'Comment appelle-t-on les lieux (ports, aéroports) par lesquels passent les échanges mondiaux ?',['Des interfaces','Des hameaux','Des terroirs','Des bocages'],0,'Les interfaces relient les territoires aux flux mondiaux.'),
C('g29','ge','Développement durable',3,'Que cherche le développement durable ?',['Répondre aux besoins actuels sans compromettre ceux des générations futures','Augmenter la production sans limite','Supprimer les villes','Arrêter tout commerce'],0,'Il concilie les dimensions économique, sociale et environnementale.'),
C('g30','ge','Outre-mer',3,'Qu’apportent surtout les territoires ultramarins à la France ?',['Une très vaste zone maritime (ZEE)','Un climat identique à la métropole','L’absence de frontières','Un relief uniforme'],0,'Les Outre-mer donnent à la France l’une des plus grandes zones économiques exclusives du monde.'),
C('g31','ge','Aménagement',3,'Quel espace regroupe un pôle urbain et les communes dont les habitants y travaillent ?',['Une aire urbaine','Un département','Un massif','Une région administrative'],0,'L’aire urbaine est définie par les déplacements domicile-travail.'),
C('p20','pc','États de la matière',1,'Comment s’appelle le passage de l’état liquide à l’état gazeux ?',['La vaporisation','La fusion','La solidification','La condensation'],0,'Liquide vers gaz : vaporisation.'),
V('p21','pc','Électricité',1,'Dans un circuit en série, le courant n’a qu’un seul chemin possible.',true,'En série, les dipôles sont placés les uns à la suite des autres.'),
C('p22','pc','Chimie',1,'Quel gaz est le plus présent dans l’air ?',['Le diazote','Le dioxygène','Le dioxyde de carbone','L’hydrogène'],0,'L’air contient environ 78 % de diazote et 21 % de dioxygène.'),
C('p23','pc','Énergie',2,'Quelle est l’unité de l’énergie dans le Système international ?',['Le joule','Le watt','Le newton','Le volt'],0,'L’énergie se mesure en joules (J).'),
C('p24','pc','Chimie',2,'Une solution acide a un pH :',['Inférieur à 7','Égal à 7','Supérieur à 7','Égal à 14'],0,'Acide : pH < 7 ; neutre : pH = 7 ; basique : pH > 7.'),
T('p25','pc','Mouvement',2,'Une voiture roule à 50 km/h pendant 2 h. Quelle distance parcourt-elle, en km ?',['100'],'d = v × t = 50 × 2 = 100 km.'),
T('p26','pc','Électricité',3,'Dans un circuit, U = 12 V et I = 0,4 A. Calcule la puissance P en watts.',['4,8','4.8'],'P = U × I = 12 × 0,4 = 4,8 W.'),
C('p27','pc','Chimie',3,'Dans 2 H₂ + O₂ → 2 H₂O, que représente le nombre 2 devant H₂O ?',['Le nombre de molécules d’eau formées','Le nombre d’atomes d’oxygène','La charge de la molécule','La masse de l’eau'],0,'Les nombres devant les formules équilibrent l’équation en conservant les atomes.'),
C('p28','pc','Électricité',3,'Dans un circuit en dérivation, comment est la tension aux bornes de chaque branche ?',['La même','Elle s’additionne','Nulle','Elle double'],0,'En dérivation, la tension est la même aux bornes de chaque branche.'),
C('t20','te','Matériaux',1,'À quelle famille appartiennent les plastiques ?',['Les matériaux organiques (polymères)','Les métaux','Les céramiques','Les verres'],0,'Les plastiques sont des polymères, des matériaux organiques.'),
V('t21','te','Objets techniques',1,'Un objet technique répond à un besoin.',true,'Un objet technique est conçu pour satisfaire un besoin.'),
C('t22','te','Programmation',1,'Que fait un programme ?',['Il exécute des instructions dans un ordre précis','Il fabrique des composants','Il mesure la tension','Il remplace le capteur'],0,'Un programme est une suite d’instructions exécutées par une machine.'),
C('t23','te','Programmation',2,'Quelle structure répète des instructions tant qu’une condition est vraie ?',['Une boucle','Une variable','Une constante','Un commentaire'],0,'La boucle « tant que » répète un bloc d’instructions.'),
C('t24','te','Chaîne d’information',2,'Quel composant mesure la luminosité ?',['Une photorésistance (capteur)','Un moteur','Une LED','Un buzzer'],0,'Un capteur de lumière convertit la lumière en signal électrique.'),
C('t25','te','Démarche de projet',2,'Quelle étape vient avant la réalisation d’un prototype ?',['La conception','La livraison','Le recyclage','La publicité'],0,'On conçoit l’objet (idées, schémas, choix) avant de le réaliser.'),
C('t26','te','Programmation',3,'On exécute : s ← 0 ; répéter 3 fois : s ← s + 2. Que vaut s à la fin ?',['6','3','2','8'],0,'On ajoute 2 trois fois : 2 + 2 + 2 = 6.'),
C('t27','te','Chaîne d’énergie',3,'Dans une chaîne d’énergie, quel composant convertit l’énergie électrique en mouvement ?',['Un moteur','Une batterie','Un interrupteur','Un câble'],0,'Le moteur convertit l’énergie électrique en énergie mécanique.'),
C('t28','te','Objets connectés',3,'Quelle technologie sans fil de courte portée est courante dans les objets connectés ?',['Bluetooth','HDMI','USB-C','VGA'],0,'Bluetooth et Wi-Fi permettent d’échanger des données sans câble.'),
C('v20','sc','Génétique',1,'Où se trouve l’ADN dans une cellule animale ?',['Dans le noyau','Dans la membrane','Dans la paroi','Hors de la cellule'],0,'L’ADN est dans le noyau, organisé en chromosomes.'),
V('v21','sc','Santé',1,'Les antibiotiques sont efficaces contre les virus.',false,'Les antibiotiques agissent sur les bactéries, pas sur les virus.'),
C('v22','sc','Planète Terre',1,'Quel gaz émis par les activités humaines renforce l’effet de serre ?',['Le dioxyde de carbone','Le diazote','Le dioxygène','L’hélium'],0,'Le CO₂ contribue au réchauffement climatique.'),
C('v23','sc','Génétique',2,'Combien de chromosomes contient une cellule humaine ordinaire ?',['46','23','44','48'],0,'23 paires, soit 46 chromosomes.'),
C('v24','sc','Système immunitaire',2,'Quelles cellules produisent des anticorps ?',['Des lymphocytes','Des globules rouges','Des neurones','Des cellules musculaires'],0,'Les lymphocytes B produisent les anticorps.'),
C('v25','sc','Évolution',2,'Quel scientifique a proposé la théorie de la sélection naturelle ?',['Charles Darwin','Louis Pasteur','Isaac Newton','Albert Einstein'],0,'Darwin décrit la sélection naturelle au XIXe siècle.'),
C('v28','sc','Système nerveux',2,'Quelle cellule transmet le message nerveux ?',['Le neurone','L’hématie','Le lymphocyte','L’ostéocyte'],0,'Le neurone transmet l’influx nerveux.'),
C('v26','sc','Planète Terre',3,'Qu’est-ce qui explique que les séismes se concentrent aux limites des plaques ?',['Les mouvements des plaques lithosphériques','Les marées','Les vents','Les saisons'],0,'Les plaques se déplacent, se frottent ou s’enfoncent : cela provoque séismes et volcans.'),
C('v27','sc','Génétique',3,'Un individu possède deux allèles différents d’un gène. Il est :',['Hétérozygote','Homozygote','Mutant','Clone'],0,'Hétérozygote : deux allèles différents ; homozygote : deux allèles identiques.'),
C('e20','em','Citoyenneté',1,'Quel âge faut-il avoir pour voter en France ?',['18 ans','16 ans','21 ans','25 ans'],0,'Il faut être majeur, de nationalité française et inscrit sur les listes électorales.'),
V('e21','em','Droits et devoirs',1,'Tout citoyen a des droits et aussi des devoirs.',true,'Droits et devoirs vont ensemble dans une démocratie.'),
C('e22','em','Institutions',2,'Qui est le chef de l’État en France ?',['Le Président de la République','Le Premier ministre','Le maire','Le préfet'],0,'Le Président est élu au suffrage universel direct.'),
C('e23','em','Libertés',2,'Quelle liberté permet de s’exprimer dans le respect de la loi ?',['La liberté d’expression','La liberté de circulation','Le droit au logement','Le droit de vote'],0,'La liberté d’expression est protégée, avec des limites fixées par la loi.'),
C('e24','em','Institutions',3,'Quelles assemblées forment le Parlement français ?',['L’Assemblée nationale et le Sénat','Le Conseil constitutionnel et le Sénat','Le gouvernement et le Président','Le conseil municipal et le conseil régional'],0,'Le Parlement vote les lois : Assemblée nationale et Sénat.'),
C('e25','em','Laïcité',3,'Que garantit la laïcité à l’école publique ?',['La neutralité de l’État et le respect de toutes les convictions','L’interdiction de croire','Un enseignement religieux obligatoire','La priorité d’une religion'],0,'L’école publique est neutre et protège la liberté de conscience des élèves.'),
C('a20','an','Vocabulaire',1,'Que veut dire “house” ?',['Maison','Cheval','Chaise','Maire'],0,'“House” signifie maison.'),
T('a21','an','Verbes',1,'Complète : “She ___ a student.”',['is'],'Avec “she”, le verbe be devient “is”.'),
C('a22','an','Grammaire',1,'Complète : “I ___ tea every morning.”',['drink','drinks','drinking','drank'],0,'Présent simple avec “I” : drink.'),
T('a23','an','Verbes irréguliers',2,'Past simple of “see” : ___',['saw'],'See – saw – seen.'),
C('a24','an','Grammaire',2,'Complète : “He ___ to school yesterday.”',['went','goes','go','gone'],0,'“Yesterday” appelle le prétérit : went.'),
C('a25','an','Grammaire',2,'Quelle phrase est correcte ?',['She has lived here for five years.','She live here for five years.','She is living here since five years.','She have lived here five years.'],0,'On utilise le present perfect avec “for” + durée.'),
C('a26','an','Grammaire',3,'Complète : “If it rains tomorrow, we ___ at home.”',['will stay','would stay','stayed','stay'],0,'Condition réelle : if + présent, will + verbe.'),
T('a27','an','Grammaire',3,'Complète : “This book is ___ interesting than that one.”',['more'],'Les adjectifs longs forment le comparatif avec “more”.'),
C('a28','an','Grammaire',3,'Choisis la forme passive : “The letter ___ by Tom yesterday.”',['was written','wrote','is writing','has write'],0,'Passif au prétérit : was/were + participe passé.')
);
function shq(q){if(q[3]!=='qcm')return q;const o=q[5].map((t,i)=>[t,i===q[6]]).sort(()=>Math.random()-.5);return Object.assign([...q],{5:o.map(x=>x[0]),6:o.findIndex(x=>x[1])})}
const td=()=>new Date().toLocaleDateString('sv');
const fresh=()=>({xp:0,streak:0,best:0,last:'',day:{d:'',xp:0},st:{},lvl:{},rec:{},pd:[],gel:0,fz:[]});
function mig(o){const b=fresh();if(!o||typeof o!=='object')return b;const n=x=>Number.isFinite(x)?x:0;
 b.xp=Math.max(0,n(o.xp));b.streak=Math.max(0,n(o.streak));b.best=Math.max(0,n(o.best));b.last=typeof o.last==='string'?o.last:'';
 if(o.day&&typeof o.day.d==='string')b.day={d:o.day.d,xp:Math.max(0,n(o.day.xp))};
 const st=o.st&&typeof o.st==='object'?o.st:{};for(const id in st){const s=st[id];if(!s||!(Q.some(q=>q[0]===id)||/^gen:[a-z]{2}:[1-3]:\d+$/.test(id)&&SU[id.split(':')[1]]))continue;const c=Math.max(0,n(s.n));b.st[id]={b:Math.min(5,Math.max(0,n(s.b))),due:n(s.due),n:c,ok:Math.min(Math.max(0,n(s.ok)),c),w:s.w?1:0}}
 const lv=o.lvl&&typeof o.lvl==='object'?o.lvl:{};for(const k in lv)if(SU[k]&&[1,2,3].includes(lv[k]))b.lvl[k]=lv[k];
 const rc=o.rec&&typeof o.rec==='object'?o.rec:{};for(const k in rc)if(SU[k]&&Array.isArray(rc[k]))b.rec[k]=rc[k].filter(x=>typeof x==='boolean').slice(-5);
 b.theme=['auto','light','dark'].includes(o.theme)?o.theme:'dark';b.pl=[0,1,2,3].includes(o.pl)?o.pl:1;b.bg=typeof o.bg==='string'?o.bg:'noir';
 b.seen=Array.isArray(o.seen)?o.seen.filter(x=>typeof x==='string'):[];b.bn=Array.isArray(o.bn)?o.bn.filter(x=>typeof x==='string'):[];b.gn=Math.max(0,n(o.gn));b.go=Math.min(b.gn,Math.max(0,n(o.go)));b.prio=o.prio==='eq'||SU[o.prio]?o.prio:'eq';b.hx=Array.isArray(o.hx)?o.hx.filter(h=>h&&typeof h.id==='string'&&Number.isFinite(h.ok)&&Number.isFinite(h.t)&&Number.isFinite(h.d)).slice(-20).map(h=>({id:h.id,ok:h.ok,t:h.t,d:h.d,at:typeof h.at==='string'?h.at:''})):[];const dr=/^\d{4}-\d\d-\d\d$/;b.pd=Array.isArray(o.pd)?o.pd.filter(x=>typeof x==='string'&&dr.test(x)).slice(-120):[];b.fz=Array.isArray(o.fz)?o.fz.filter(x=>typeof x==='string'&&dr.test(x)).slice(-30):[];b.gel=Math.min(2,Math.max(0,Math.floor(n(o.gel))));
 if(!b.pd.length&&dr.test(b.last)&&b.streak>0){const L0=new Date(b.last+'T12:00:00');for(let i=0;i<Math.min(b.streak,14);i++)b.pd.unshift(new Date(L0-i*D).toLocaleDateString('sv'))}
 b.v=2;return b}
function ld(){try{return mig(JSON.parse(localStorage.getItem(KEY)))}catch(e){return fresh()}}
let S=ld();S.lvl=S.lvl||{};S.rec=S.rec||{};S.theme=S.theme||'dark';let view='home',cur=null,conf=false,warn=false;
function save(){try{localStorage.setItem(KEY,JSON.stringify(S))}catch(e){warn=true}}
const stat=id=>S.st[id]||{b:0,due:0,n:0,ok:0,w:0};
function stt(id){const s=stat(id);if(!s.n)return 0;if(s.w)return 4;if(s.b<=1)return 1;if(s.b<4)return 2;return 3}
const norm=s=>String(s).toLowerCase().replace(/[\s\u00a0]+/g,'').replace(/[’‘`]/g,"'").replace(/,/g,'.').replace(/\u2212/g,'-').replace(/[.!]+$/,'');
const bar=(p,c)=>`<div class="bar" role="progressbar" aria-valuenow="${Math.round(p)}" aria-valuemin="0" aria-valuemax="100"><i style="width:${p}%;background:${c||'var(--blue)'}"></i></div>`;
const tag=k=>`<span class="tag" style="--c:${SU[k][1]}"><i></i>${SU[k][0]}</span>`;
const dd=(a,b)=>Math.round((new Date(b+'T12:00:00')-new Date(a+'T12:00:00'))/D),dago=n=>{const d=new Date();d.setHours(12,0,0,0);return new Date(d-n*D).toLocaleDateString('sv')};
function touch(){const t=td();if(S.day.d!==t)S.day={d:t,xp:0};if(S.last===t)return false;
 const g=S.last?dd(S.last,t):99;
 if(g===1)S.streak++;
 else if(g===2&&(S.gel||0)>0){S.gel--;S.streak++;S.fz=(S.fz||[]).concat(dago(1)).slice(-30)}
 else if(g>=2||!S.last)S.streak=1;
 S.best=Math.max(S.best,S.streak);S.last=t;S.pd=(S.pd||[]).filter(x=>x!==t).concat(t).slice(-120);
 if(S.streak%7===0)S.gel=Math.min(2,(S.gel||0)+1);
 return true}
function pick(n,sub){const now=Date.now(),r=q=>{const s=stat(q[0]);return !s.n?2:s.w?0:s.due<=now?1:3};
 const all=Q.filter(q=>!sub||q[1]===sub).concat(sub?genDue(sub):genAll(null,n>=20?2:1)).map(q=>[Math.abs(lvq(q)-(S.pl||S.lvl[q[1]]||1))*10+r(q)+Math.random()*.9,q]).sort((a,b)=>a[0]-b[0]).map(x=>x[1]).filter((q,i,a)=>a.findIndex(x=>x[4]===q[4])===i);
 if(sub)return all.slice(0,n);
 const urg=all.filter(q=>{const s=stat(q[0]);return s.n&&(s.w||s.due<=now)}).slice(0,Math.ceil(n*.6)),ids=new Set(urg.map(q=>q[0])),by={};
 all.filter(q=>!ids.has(q[0])).forEach(q=>(by[q[1]]=by[q[1]]||[]).push(q));
 const keys=Object.keys(by),out=urg.slice();let g=0;
 while(out.length<n&&g++<400){let mv=0;for(const k of keys)for(let t=0;t<(k===S.prio?2:1);t++)if(by[k].length&&out.length<n){out.push(by[k].shift());mv=1}if(!mv)break}
 return out.sort(()=>Math.random()-.5)}
function go(v){view=v;cur=null;conf=false;draw();window.scrollTo(0,0)}
function start(n,sub,errs,min){if(sub&&!errs&&!min){const c={qs:[],i:0,res:[],tr:[],xp:0,fb:null,t0:Date.now(),sk:0,el:0,dl:0,dyn:true,ad:!S.pl,sub,L:S.pl||S.lvl[sub]||1,nt:20,from:view};cur=c;const q=nextQ();if(!q){cur=null;isMsg('Aucune question disponible pour cette matière','n');return}c.qs.push(q);view='play';draw();return}
 const qs=(errs?Q.filter(q=>stat(q[0]).w).concat(genWrong()):pick(n,sub)).map(shq);if(!qs.length){isMsg('Aucune question disponible pour cette séance','n');return}cur={qs,i:0,res:[],tr:[],xp:0,fb:null,t0:Date.now(),sk:0,el:0,from:view,dl:min?Date.now()+min*60000:0};view='play';draw()}
function startT(m,sub){start(Math.min(60,m*3),sub,false,m)}
function check(a){const c=cur,q=c.qs[c.i];if(c.fb)return;let ok;
 if(q[3]==='qcm')ok=a===q[6];else if(q[3]==='vf')ok=(a===0)===q[6];
 else{const v=norm(document.getElementById('ti').value);if(!v){isMsg('Écris une réponse avant de valider','n');return}ok=q[6].map(norm).includes(v)}
 const first=!c.tr[c.i];c.tr[c.i]=(c.tr[c.i]||0)+1;c.el=Math.round((Date.now()-c.t0)/1000);
 if(!first){c.fb={ok,a,g:0,lu:0,rt:true};draw();return}
 const s={...stat(q[0])},nwd=touch();const was=s.w;s.n++;
 if(ok){s.ok++;s.b=Math.min(5,s.b+1);s.w=0}else{s.b=0;s.w=1}
 s.due=Date.now()+(ok?[0,1,3,7,14,30][s.b]*D:6e5);
 let lu=0;const k=q[1];
 if(c.ad){const L0=c.L;c.rw=(c.rw||[]).concat(ok).slice(-3);const w=c.rw.filter(x=>!x).length;if(c.rw.length>=2&&c.rw.slice(-2).every(Boolean)&&L0<3){c.L=L0+1;c.rw=[];lu=1}else if(w>=2&&L0>1){c.L=L0-1;c.rw=[];lu=-1}if(lu)S.lvl[k]=c.L}
 else if(!S.pl){const L0=S.lvl[k]||1,r=(S.rec[k]||[]).concat(ok).slice(-5);S.rec[k]=r;if(r.length>=4){const p=r.filter(Boolean).length/r.length;if(p>=.8&&L0<3){S.lvl[k]=L0+1;S.rec[k]=[];lu=1}else if(p<=.4&&L0>1){S.lvl[k]=L0-1;S.rec[k]=[];lu=-1}}}
 const g=ok?(was?15:10):3,dx=S.day.xp;S.xp+=g;S.day.xp+=g;c.xp+=g;c.res[c.i]=ok;S.st[q[0]]=s;save();
 c.sk=ok?c.sk+1:0;c.fb={ok,a,g,lu};
 if(lu)isMsg((lu>0?'Niveau supérieur : ':'Niveau ajusté : ')+SU[k][0]+' · '+LN[S.lvl[k]],'n');
 else if(nwd)isMsg('Flamme allumée : '+S.streak+' jour'+(S.streak>1?'s':'')+' de suite','s');
 else if(ok&&(c.sk===3||c.sk===5))isMsg('Série de '+c.sk+' bonnes réponses','s');
 else if(dx<50&&S.day.xp>=50)isMsg('Objectif du jour atteint','s');
 const nb=BG.filter(b=>b[3]()&&!(S.bn||[]).includes(b[0]));if(nb.length){S.bn=(S.bn||[]).concat(nb.map(b=>b[0]));save();if(!isM)isMsg('Badge débloqué : '+nb[0][1],'s')}
 draw()}
function next(){cur.i++;cur.fb=null;cur.t0=Date.now();if(cur.dyn&&cur.i<cur.nt&&cur.qs.length<=cur.i){const q=nextQ();if(q)cur.qs.push(q)}
if(cur.i>=cur.qs.length)isMsg('Session terminée · +'+cur.xp+' XP','s');draw()}
function retry(){cur.fb=null;cur.t0=Date.now();draw()}
function good(q){return q[3]==='qcm'?q[5][q[6]]:q[3]==='vf'?(q[6]?'Vrai':'Faux'):q[6][0]}
function play(){const c=cur;if(c.i>=c.qs.length){const tt=c.res.filter(x=>x!==undefined).length,n=c.res.filter(Boolean).length,er=Q.some(q=>stat(q[0]).w)||genIds().some(id=>stat(id).w),wr=[...new Set(c.qs.filter((q,i)=>c.res[i]===false).map(q=>q[2]))];
 return `<div class="card stat"><h1>Session terminée</h1>${ring(tt?n/tt*100:0,'var(--g)',n+'/'+tt)}<p>Tu as gagné <b class="cu" data-v="${c.xp}">0</b> XP</p><p class="mut">Ta flamme : ${flame().n} jour${flame().n>1?'s':''} de suite.</p><p class="mut">Les XP récompensent aussi l’effort : une erreur rapporte quand même des points, et corriger une erreur en rapporte davantage.</p></div>
 ${wr.length?`<div class="card"><b>À consolider</b><br>${wr.join(', ')}</div>`:''}<button class="btn p" onclick="go(c.from||'home')">${c.from==='subj'?'Retour aux matières':'Retour à l’accueil'}</button><br>${er?'<button class="btn y" onclick="start(0,null,true)">Réviser mes erreurs</button>':''}`}
 const q=c.qs[c.i],f=c.fb;
 let inp='';
 if(q[3]==='qcm')inp=q[5].map((o,i)=>`<button class="btn opt ${f?(i===q[6]?'good':i===f.a?'bad':''):''}" ${f?'disabled':''} onclick="check(${i})">${o}</button>`).join('');
 else if(q[3]==='vf')inp=['Vrai','Faux'].map((o,i)=>`<button class="btn opt ${f?((i===0)===q[6]?'good':(i===f.a?'bad':'')):''}" ${f?'disabled':''} onclick="check(${i})">${o}</button>`).join('');
 else inp=`<label class="mut" for="ti">Ta réponse</label><input type="text" id="ti" autocomplete="off" ${f?'disabled':''} onkeydown="if(event.key==='Enter')check()"><br><br>${f?'':'<button class="btn p" onclick="check()">Valider</button>'}`;
 const fb=f?`<div class="fb ${f.ok?'good':'bad'}" role="status" aria-live="polite"><b>${f.rt?(f.ok?'Bien joué ! Ce réessai n’est pas comptabilisé.':'Pas encore. Ce réessai n’est pas comptabilisé.'):f.ok?'Bien joué ! +'+f.g+' XP':'Pas tout à fait. +'+f.g+' XP pour l’effort'}</b><p>Bonne réponse : <b>${good(q)}</b></p><p>${q[7]}</p>${f.lu?`<p><b>${f.lu>0?'Bravo, tu passes au niveau supérieur dans cette matière !':'On revient à un niveau plus accessible pour consolider.'}</b></p>`:''}</div>
 ${f.ok?'':'<br><button class="btn" onclick="retry()">Réessayer</button>'}<br><button class="btn p" onclick="next()">${c.i+1<c.qs.length?'Suivant':'Terminer'}</button>`:'';
 return `<p class="mut">Question ${c.i+1} / ${c.nt||c.qs.length}${c.dl?` · Temps restant : <b id="cd">${fmt(Math.max(0,Math.ceil((c.dl-Date.now())/1000)))}</b>`:''}</p>${c.dyn?`<p class="mut">${SU[c.sub][0]} · ${c.ad?'mode adaptatif · niveau actuel : ':'niveau fixe : '}${LN[c.L]}</p>`:''}${bar(c.i/(c.nt||c.qs.length)*100)}
 <div class="card">${tag(q[1])} <span class="mut">${q[2]} · ${LN[lvq(q)]}</span><h2>${q[4]}</h2>${inp}${fb}</div>
 <p class="mut">Exercice original, statut : à valider sur Éduscol.</p><button class="btn" onclick="go(cur.from||'home')">Quitter la séance</button>`}
function home(){const g=S.day.d===td()?S.day.xp:0,days=Math.ceil((new Date(EXAM)-Date.now())/D),lv=Math.floor(S.xp/100)+1;
 const rows=Object.keys(SU).map(k=>{const[a,o]=agg(id=>sof(id)===k);return[k,a?o/a:0,a]}).filter(r=>r[2]).sort((a,b)=>b[1]-a[1]);
 const nx=pick(1)[0],nm=q=>`${SU[q[1]][0]} : ${q[2]}`;
 const prio=Q.filter(q=>stt(q[0])===4);
 return `<h1>Bienvenue sur Brevet Hero</h1>
 <p>${days>0?`<b>J-${days}</b> avant la 1re épreuve écrite <span class="mut">(écrits les 24, 25 et 28 juin 2027, Éduscol)</span>`:'Les épreuves écrites 2027 sont passées ou en cours.'}</p>
 ${flameCard(lv)}
 <div class="card"><div class="row" style="align-items:center"><div>${ring(g*2,'var(--y)',Math.min(g,50)+'/50')}</div><div><b>Objectif du jour</b><p class="mut">50 XP pour valider ta journée. Les erreurs rapportent aussi des points.</p></div></div></div>
 <h2>Mon niveau</h2>${lvlBar()}${prioBar()}<br><button class="btn p" onclick="start(10)">Continuer mes révisions</button><br>
 <button class="btn y" onclick="startT(5)">Réviser pendant 5 minutes</button>
 <h2>J’ai du temps</h2><div class="row">${[10,15,30].map(m=>`<button class="btn" onclick="startT(${m})">${m} min</button>`).join('')}</div>
 <p class="mut">Séances chronométrées : un compte à rebours s’affiche et la séance s’arrête à 0 (ou quand il n’y a plus de questions).</p>
 ${recoCard()}
 <div class="card"><b>À revoir en priorité</b><br>${prio.length?prio.slice(0,4).map(nm).join('<br>'):'<span class="mut">Rien pour l’instant : tes erreurs apparaîtront ici.</span>'}<br><br><button class="btn" onclick="go('err')">Voir mes erreurs</button></div>
 <div class="card"><b>Points forts / à améliorer</b><br>${rows.length>1?`Plus fort : ${SU[rows[0][0]][0]} (${Math.round(rows[0][1]*100)} %)<br>À améliorer : ${SU[rows[rows.length-1][0]][0]} (${Math.round(rows[rows.length-1][1]*100)} %)`:'<span class="mut">Fais quelques exercices dans au moins deux matières pour les voir.</span>'}</div>`}
function subj(){return `<h1>Mes matières</h1><p class="mut">Une séance de matière compte environ 20 exercices : questions fixes et exercices générés (calculs, dates, conjugaison…) quand la matière s’y prête. Le mode choisi ci-dessous s’applique.</p>${lvlBar()}${prioBar()}`+Object.keys(SU).map(k=>{const qs=Q.filter(q=>q[1]===k),m=qs.filter(q=>stt(q[0])===3).length;
 return `<div class="card sj" style="--c:${SU[k][1]}">${tag(k)} <span class="mut">${qs.length} exercice${qs.length>1?'s':''} · ${m} maîtrisé${m>1?'s':''} · ${Q.filter(q=>q[1]===k&&lvq(q)===(S.pl||S.lvl[k]||1)).length} à ce niveau${S.prio===k?' · matière prioritaire':''}</span>${bar(m/qs.length*100,SU[k][1])}<br><button class="btn" onclick="start(10,'${k}')">Réviser ${SU[k][0]}</button></div>`}).join('')+
 `<p class="mut">Les langues vivantes sont un entraînement complémentaire, pas une épreuve écrite nationale du DNB.</p>`}

function prof(){const ea=BG.filter(b=>b[3]()).map(b=>b[0]),nw=ea.filter(i=>!(S.seen||[]).includes(i));S.seen=ea;if(nw.length)save();return `<h1>Profil</h1><div class="card stat">${ring(S.xp%100,'var(--b)','Niv. '+(Math.floor(S.xp/100)+1))}<p>${S.xp} XP · encore ${100-S.xp%100} XP pour le niveau suivant<br><span class="mut">Meilleure série : ${S.best} jour${S.best>1?'s':''}</span></p></div>
 <div class="card"><b>Badges</b><div class="bgs">${BG.map(b=>{const o=ea.includes(b[0]);return `<div class="bd${o?' on':''}${nw.includes(b[0])?' new':''}"><span aria-hidden="true">${o?'★':'○'}</span><b>${b[1]}</b><em>${o?b[2]:'À débloquer : '+b[2]}</em></div>`}).join('')}</div></div>
 <div class="card"><b>Couleur d’arrière-plan</b><div class="sws">${BGS.map(b=>{const on=(S.bg||'noir')===b[0];return `<button class="sw${on?' on':''}" aria-pressed="${on}" onclick="setBg('${b[0]}')"><i style="background:${isDk()?b[2][0]:b[3][0]}"></i><span>${on?'✓ ':''}${b[1]}</span></button>`}).join('')}</div></div>
 <div class="card"><b>Apparence</b><div class="row" style="margin-top:10px">${[['auto','Auto'],['light','Clair'],['dark','Sombre']].map(t=>`<button class="btn${(S.theme||'auto')===t[0]?' p':''}" aria-pressed="${(S.theme||'auto')===t[0]}" onclick="setTheme('${t[0]}')">${t[1]}</button>`).join('')}</div><p class="mut">Auto suit les réglages de ton appareil.</p></div>
 <div class="card"><b>Exporter / importer mes progrès</b><p class="mut">Exporte ta progression pour la conserver ou la transférer, puis colle-la ici pour la restaurer.</p>
 <button class="btn" onclick="ex=!ex;draw()">${ex?'Masquer l’export':'Exporter mes progrès'}</button>${ex?`<textarea readonly rows="6" aria-label="Sauvegarde à copier" onfocus="this.select()">${exj()}</textarea>`:''}
 <textarea id="imt" rows="4" aria-label="Sauvegarde à importer" placeholder="Colle ici une sauvegarde"></textarea><button class="btn" onclick="vImp()">Vérifier la sauvegarde</button>
 ${imErr?`<p role="alert">${imErr}</p>`:''}${imp?`<p>Aperçu : ${imp.data.xp} XP · série ${imp.data.streak} jour(s) · ${Object.values(imp.data.st).reduce((x,s)=>x+s.n,0)} réponses.<br><span class="mut">Cette action remplacera ta progression actuelle.</span></p><button class="btn p" onclick="cImp()">Remplacer ma progression</button>`:''}</div>
 <div class="card"><b>Sauvegarde</b><p class="mut">Tes progrès sont enregistrés dans ce navigateur, sur cet appareil uniquement. Il n’y a pas de compte ni de synchronisation, et vider les données du navigateur efface ta progression.${warn?' <b>Attention : l’enregistrement a échoué dans ce navigateur.</b>':''}</p></div>
 <div class="card"><b>Réinitialiser</b><br><br>${conf?`<p>Cette action efface tous tes XP, séries et résultats.</p><button class="btn" onclick="conf=false;draw()">Annuler</button><br><button class="btn" style="box-shadow:inset 0 0 0 1.5px var(--red);color:var(--red-t)" onclick="const th=S.theme,pl=S.pl,bg=S.bg;S=fresh();S.theme=th;S.pl=pl;S.bg=bg;save();go('home')">Oui, tout effacer</button>`:`<button class="btn" onclick="conf=true;draw()">Réinitialiser ma progression</button>`}</div>`}
function draw(){const nav=[['home','Accueil',ic('<path d="M3 11l9-8 9 8v9a1 1 0 0 1-1 1h-5v-6H9v6H4a1 1 0 0 1-1-1z"/>')],['parc','Parcours',ic('<circle cx="6" cy="18" r="2.5"/><circle cx="18" cy="6" r="2.5"/><path d="M8.5 18H14a3 3 0 0 0 0-6h-4a3 3 0 0 1 0-6h5.5"/>')],['subj','Matières',ic('<path d="M4 4h12a3 3 0 0 1 3 3v13H7a3 3 0 0 1-3-3z"/><path d="M4 17a3 3 0 0 1 3-3h12"/>')],['prog','Progression',ic('<path d="M4 20V10M10 20V4M16 20v-7M22 20H2"/>')],['prof','Profil',ic('<circle cx="12" cy="8" r="4"/><path d="M4 21a8 8 0 0 1 16 0"/>')]];
 const body={home,parc,subj,err,prog,prof,play,exam,fiche}[view](),key=view+(cur?cur.i:'');
 document.getElementById('app').innerHTML=`<nav aria-label="Navigation principale"><b class="logo">Brevet Hero</b>${nav.map(n=>`<button class="${view===n[0]||(view==='play'&&cur&&cur.from===n[0])||(view==='fiche'&&n[0]==='parc')?'on':''}" ${view===n[0]?'aria-current="page"':''} onclick="go('${n[0]}')"><span aria-hidden="true">${n[2]}</span><span>${n[1]}</span></button>`).join('')}</nav><main class="${view}${key!==lastK?' in':''}">${body}</main>`;
 lastK=key;document.querySelectorAll('.cu').forEach(cuAnim);islDraw();const t=document.getElementById('ti');if(t&&cur&&!cur.fb)t.focus()}
const tot=()=>Object.values(S.st).reduce((x,s)=>x+s.n,0);
const BG=[['b1','Premier pas','1 réponse donnée',()=>tot()>=1],['b2','Échauffement','10 réponses données',()=>tot()>=10],['b3','Régulier','3 jours de série',()=>S.best>=3],['b4','Centurion','100 XP gagnés',()=>S.xp>=100],['b5','Notion consolidée','1 notion réussie plusieurs fois de suite',()=>Object.values(S.st).some(s=>s.b>=2)],['b6','Niveau brevet','5 questions réussies au niveau brevet',()=>Object.keys(S.st).reduce((x,id)=>x+(lvOf(id)===3?S.st[id].ok:0),0)>=5],['b7','Flamme de 7 jours','7 jours de suite',()=>S.best>=7],['b8','Flamme de 30 jours','30 jours de suite',()=>S.best>=30]];
const ic=p=>`<svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round" stroke-linejoin="round">${p}</svg>`;
const ring=(p,c,l)=>`<div class="rw"><svg viewBox="0 0 100 100" width="104" height="104" role="img" aria-label="${l}"><circle class="bg" cx="50" cy="50" r="42"/><circle class="fg" cx="50" cy="50" r="42" style="stroke:${c};stroke-dashoffset:${264-264*Math.min(100,p)/100}"/></svg><b>${l}</b></div>`;
let lastK='',isE=false,isM=null,isTm=0;
function cuAnim(el){const v=+el.dataset.v;if(!v||matchMedia('(prefers-reduced-motion:reduce)').matches){el.textContent=v;return}const t0=performance.now();(function f(t){const p=Math.min(1,(t-t0)/700);el.textContent=Math.round(v*(1-Math.pow(1-p,3)));if(p<1)requestAnimationFrame(f)})(t0)}
const fmt=s=>Math.floor(s/60)+':'+String(s%60).padStart(2,'0');
function islT(){isE=!isE;islDraw()}
function isMsg(t,k){isM={t,k};document.getElementById('ia').textContent=t;clearTimeout(isTm);isTm=setTimeout(()=>{isM=null;islDraw()},2800);islDraw()}
function islDraw(){const e=document.getElementById('isl'),pl=view==='play'&&cur&&cur.i<cur.qs.length;
 if(!pl&&!isM){e.hidden=true;return}
 e.hidden=false;e.className=isM?isM.k:(isE?'e':'c');
 const ic2=document.getElementById('ic'),ie=document.getElementById('ie'),ib=document.getElementById('ib');
 if(isM){ic2.textContent=isM.t;ie.innerHTML='';ib.setAttribute('aria-expanded','false');return}
 const el=cur.fb?cur.el:Math.round((Date.now()-cur.t0)/1000),left=(cur.nt||cur.qs.length)-cur.i-1,g=S.day.d===td()?S.day.xp:0;
 ib.setAttribute('aria-expanded',String(isE));
 ic2.innerHTML=`${cur.i+1}/${cur.nt||cur.qs.length} · +${cur.xp} XP · <span id="it">${fmt(cur.dl?Math.max(0,Math.ceil((cur.dl-Date.now())/1000)):el)}</span>`;
 ie.innerHTML=isE?`<div class="bar"><i style="width:${(cur.i+(cur.fb?1:0))/(cur.nt||cur.qs.length)*100}%"></i></div>${left} question${left>1?'s':''} restante${left>1?'s':''}<br>Série : ${cur.sk} bonne${cur.sk>1?'s':''} réponse${cur.sk>1?'s':''}<br>Objectif du jour : ${Math.min(g,50)} / 50 XP`:''}
function tick(){xtick();if(!cur||view!=='play'||cur.i>=cur.qs.length)return;
 if(cur.dl){const r=Math.max(0,Math.ceil((cur.dl-Date.now())/1000)),c=document.getElementById('cd'),t=document.getElementById('it');if(c)c.textContent=fmt(r);if(t)t.textContent=fmt(r);if(r<=0){cur.i=cur.qs.length;cur.fb=null;cur.te=true;isMsg('Temps écoulé','n');draw()}return}
 const t=document.getElementById('it');if(t&&!cur.fb)t.textContent=fmt(Math.round((Date.now()-cur.t0)/1000))}
setInterval(tick,1000);
const FI=[
{n:'Conjugaison',s:[['Les temps en un coup d’œil',['Présent : action actuelle / vérité générale — Il lit.','Imparfait : description, habitude, durée — Il marchait.','Passé simple : action de premier plan — Il entra.','Passé composé : être/avoir au présent + participe passé — Elle a compris.','Plus-que-parfait : être/avoir à l’imparfait + participe passé — Il avait oublié.']],['Futur, conditionnel, subjonctif',['Futur simple : radical + -ai, -as, -a, -ons, -ez, -ont.','Radicaux à retenir : ser-, aur-, ir-, fer-, viendr-.','Conditionnel présent : radical du futur + terminaisons de l’imparfait — je voudrais.','Subjonctif : souvent après « il faut que », « bien que », « pour que » — il faut qu’il vienne.']],['Le réflexe brevet',['1. Repère le sujet.','2. Identifie le temps demandé.','3. Vérifie le radical et la terminaison.','Dans un récit au passé : imparfait = décor / durée ; passé simple = actions.']],['Piège à éviter',['Participe passé : avec être, accord avec le sujet. Avec avoir, accord avec le COD seulement s’il est placé avant : Les lettres que j’ai écrites.']]],d:'Transforme « Les enfants jouent » à l’imparfait. Puis complète : « Elles sont ___ tôt » (partir).'},
{n:'Figures de style',s:[['Les images',['Comparaison : outil comparatif (fort comme un lion).','Métaphore : comparaison sans outil (Cette femme est un soleil).','Personnification : l’objet agit comme un humain (Le vent gémit).','Périphrase : expression qui remplace un mot (la Ville Lumière).']],['Les effets',['Hyperbole : exagération (Je meurs de faim).','Antithèse : opposition de deux idées (Je vis, je meurs).','Oxymore : deux mots opposés réunis (une obscure clarté).','Euphémisme : adoucit une réalité (il nous a quittés).','Litote : dit moins pour suggérer plus (Ce n’est pas mauvais).']],['Répétitions & listes',['Anaphore : même mot au début de plusieurs phrases ou vers.','Énumération : succession de termes.','Gradation : succession d’intensité croissante ou décroissante.']],['La formule qui marque des points',['Nomme la figure + cite précisément les mots + explique l’effet : insistance, image, opposition, exagération, émotion… Ne t’arrête pas au nom de la figure.']]],d:'« Le soleil souriait » : quelle figure ? — « Je t’ai appelé mille fois » : quel effet est créé ?'},
{n:'Accords',s:[['Dans le groupe nominal',['Déterminant + nom + adjectif s’accordent en genre et en nombre : des petites maisons blanches.','Astuce : trouve le nom que l’adjectif précise avant d’accorder.']],['Accord sujet–verbe',['Le verbe s’accorde avec son sujet, même éloigné : Les élèves de la classe arrivent.','Sujet inversé : Au loin apparaissent les montagnes.','Avec qui, accorde avec l’antécédent : C’est moi qui ai raison.']],['Participe passé : le duo à connaître',['Avec ÊTRE → accord avec le sujet : Elles sont parties.','Avec AVOIR → pas d’accord avec le sujet ; accord avec le COD placé avant : Les lettres que j’ai écrites.']],['Attention aux verbes pronominaux',['La règle dépend de la fonction du pronom. Au brevet, cherche notamment le COD et demande-toi s’il est placé avant le participe passé.']]],d:'Complète : « Les histoires qu’elles ont (raconter) sont drôles. » — « des fleurs (jaune) et (parfumé) »'},
{n:'Classes grammaticales',s:[['Les variables',['Nom : personne, lieu, chose, idée.','Déterminant : accompagne le nom (le, une, mes, plusieurs).','Adjectif : précise un nom (bruyant).','Pronom : remplace ou désigne (il, celui-ci, qui).','Verbe : action ou état ; il se conjugue.']],['Les invariables',['Adverbe : précise un verbe/adjectif/adverbe (très, vite, demain).','Préposition : introduit un complément (à, de, par, pour, sans, chez).','Coordination : mais, ou, et, donc, or, ni, car.','Subordination : que, quand, lorsque, parce que, bien que…','Interjection : émotion ou bruit (Ah ! Hélas !).']],['Le test rapide',['La classe grammaticale, c’est la nature du mot. Elle ne change pas simplement parce que le mot change de place ou de rôle dans la phrase.']]],d:'Dans « Les jeunes lecteurs dévorent ce roman », quelle est la classe grammaticale de « jeunes » ?'},
{n:'Fonctions grammaticales',s:[['Les fonctions essentielles',['Sujet : commande l’accord — « Qui est-ce qui ? »','COD : après le verbe, sans préposition — verbe + qui/quoi ?','COI : souvent avec à/de — à qui ? à quoi ? de qui ? de quoi ?','Attribut du sujet : après être, sembler, devenir, rester… — Elle semble fatiguée.']],['Les autres fonctions',['CC : lieu, temps, manière, cause, but… souvent déplaçable/supprimable.','Complément du nom : complète un nom — une boîte en carton.','Épithète : adjectif lié au nom — une robe rouge.','Apposition : groupe détaché — Victor Hugo, écrivain célèbre,…','Attribut du COD : caractérise le COD — Je trouve ce film passionnant.']],['Nature ≠ fonction',['Nature = ce qu’est le mot. Fonction = le rôle qu’il joue dans la phrase.','Exemple : un adjectif peut être épithète ou attribut.']]],d:'Dans « Il parle à son frère », quelle est la fonction de « à son frère » ?'},
{n:'Vocabulaire',s:[['Relations de sens',['Synonyme : sens proche.','Antonyme : sens contraire.','Homonyme : même forme ou prononciation, sens différents.','Paronyme : forme proche, sens différent — collision / collusion.','Polysémie : un mot possède plusieurs sens.']],['Champs & familles',['Champ lexical : mots liés au même thème.','Champ sémantique : différents sens d’un même mot.','Famille de mots : même radical — terre, terrain, terrestre.']],['Fabrique un mot',['Préfixe avant le radical : im-possible.','Suffixe après le radical : rapid-ement.','Composition : plusieurs mots assemblés — porte-monnaie.']],['Sens propre ou figuré ?',['Propre : sens concret habituel.','Figuré : sens imagé — une pluie de critiques.','Pour comprendre un mot inconnu : contexte + famille de mots + préfixe/suffixe.']]],d:'Dans « une mer de lumière », le mot « mer » est-il employé au sens propre ou figuré ?'},
{n:'Orthographe',s:[['Les homophones : tests express',['a / à : remplace « a » par avait.','et / est : « est » → était ; « et » → et puis.','son / sont : « son » → mon ; « sont » → étaient.','on / ont : « ont » → avaient.','ou / où : « ou » → ou bien.']],['Ceux qui piègent',['ce / se : « ce » accompagne/désigne ; « se » devant un verbe pronominal.','ces / ses : ces = ceux-là ; ses = les siens.','la / là / l’a : la = déterminant/pronom ; là = ici ; l’a = l’avait.','leur / leurs : déterminant accordé au nom ; pronom « leur » invariable.','quel / quelle / qu’elle : accord avec le nom ; qu’elle = que + elle.']],['Relecture en 5 passages',['1. Verbes et sujets.','2. Accords dans les groupes nominaux.','3. Participes passés.','4. Homophones.','5. Ponctuation et accents.']]],d:'Complète : « Il ___ arrivé ___ huit heures. » Choisis entre est / et, puis a / à.'},
{n:'Propositions',s:[['Simple ou complexe ?',['Une proposition contient généralement un verbe conjugué.','Phrase simple : un seul verbe conjugué.','Phrase complexe : plusieurs verbes conjugués.']],['3 liens à repérer',['Juxtaposition : virgule, point-virgule ou deux-points.','Coordination : mais, ou, et, donc, or, ni, car.','Subordination : une proposition dépend d’une autre ; elle est introduite par un subordonnant ou un pronom relatif.']],['Les subordonnées',['Relative : qui, que, dont, où, lequel… complète un nom — Le livre que tu lis…','Complétive : souvent « que », complète un verbe — Je pense qu’il viendra.','Circonstancielle : temps, cause, condition, but… — Je pars parce qu’il est tard.','Interrogative indirecte : rapporte une question — Je me demande s’il viendra.']],['La méthode',['Souligne les verbes conjugués → délimite les propositions → repère le mot de liaison → nomme le lien ou le type de subordonnée.']]],d:'Combien de propositions dans « Je sais qu’il viendra quand il pourra » ?'},
{n:'Procédés d’écriture',s:[['Qu’est-ce qu’un procédé ?',['C’est un choix de l’auteur pour produire un effet sur le lecteur. Il faut expliquer pourquoi il est utilisé dans ce passage.']],['Les indices à observer',['Champ lexical : atmosphère ou thème.','Temps verbaux : imparfait = description/durée ; passé simple = actions ; présent = scène vivante ou vérité.','Point de vue : interne (à travers un personnage), externe (observateur), omniscient (le narrateur sait tout).','Dialogue : rend la scène vivante, révèle relations et émotions.']],['Rythme, ponctuation, sons',['Ponctuation expressive : émotion, doute, suspense.','Phrases courtes : rapidité ou tension ; phrases longues : lenteur, abondance ou réflexion selon le contexte.','Allitération : répétition de consonnes ; assonance : répétition de voyelles.','Repère aussi les images et figures de style.']],['La méthode en 4 temps',['1. J’affirme une idée sur le texte.','2. Je cite un passage bref.','3. Je nomme le procédé.','4. J’explique l’effet précis : peur, suspense, tension, opposition, émotion…']]],d:'Pourquoi un auteur peut-il employer des phrases très courtes dans une scène d’action ?'}];
const FG={intro:[['Le mode d’emploi',['Lis une fiche, cache les réponses, puis tente le mini-défi.']],['La méthode qui marche',['1. Je repère les indices dans la phrase ou le texte.','2. J’applique la règle ou je nomme le procédé.','3. Je justifie avec un mot ou un passage précis.','4. J’explique clairement ma réponse.']],['Au programme',['Conjugaison • Figures de style • Accords • Classes grammaticales • Fonctions grammaticales • Vocabulaire • Orthographe • Propositions • Procédés d’écriture • Fiche-bilan.','Astuce : révise par petites sessions de 10 à 15 minutes. Le plus important n’est pas de relire : c’est de retrouver la règle sans regarder.']]],
bil:['Mets à l’imparfait : « Les enfants jouent dans le jardin. »','Mets au plus-que-parfait : « Elle comprend la consigne. »','Identifie la figure : « Cette nouvelle est une bombe. »','Identifie la figure : « Le soleil souriait aux voyageurs. »','Accorde : « Les histoires qu’elles ont (raconter) sont drôles. »','Complète : « Elles sont (partir) tôt. »','Dans « Les jeunes lecteurs dévorent ce roman », donne la classe de « jeunes » et la fonction de « ce roman ».','Dans « Elle semble inquiète », quelle est la fonction de « inquiète » ?','Dans « Il parle à son frère », quelle est la fonction de « à son frère » ?','Donne un antonyme de « courageux ».','Dans « une mer de lumière », sens propre ou figuré ?','Complète : « Il ___ arrivé ___ huit heures. »'],
cor:['Les enfants jouaient dans le jardin.','Elle avait compris la consigne.','Métaphore.','Personnification.','racontées.','parties.','« jeunes » = adjectif qualificatif ; « ce roman » = COD.','Attribut du sujet.','COI.','Peureux / lâche (selon le contexte).','Sens figuré.','Il est arrivé à huit heures.'],
fin:'Au brevet, une réponse solide = une règle ou un procédé + un indice précis + une explication. Ne te contente pas de donner un mot : justifie !'};
const FIM=[
{n:'Théorème de Pythagore',s:[['Quand l’utiliser ?',['Dans un triangle rectangle, le carré de l’hypoténuse est égal à la somme des carrés des deux autres côtés.']],['La formule à retenir',['Si ABC est rectangle en A : BC² = AB² + AC². BC est l’hypoténuse : le côté opposé à l’angle droit, donc le plus long.']],['Exemple guidé',['AB = 3 cm, AC = 4 cm et le triangle est rectangle en A.','BC² = 3² + 4² = 9 + 16 = 25, donc BC = 5 cm. On prend la racine carrée à la fin.']],['Réciproque',['Pour prouver qu’un triangle est rectangle, compare le carré du plus grand côté à la somme des carrés des deux autres. S’ils sont égaux, le triangle est rectangle.']],['Piège',['Ne confonds pas l’hypoténuse et un autre côté.']]],d:'Côtés de l’angle droit 6 cm et 8 cm. Quelle est l’hypoténuse ?'},
{n:'Fractions',s:[['Simplifier',['Divise le numérateur et le dénominateur par un même nombre non nul. Exemple : 18/24 = 3/4 (on divise par 6).']],['Addition / soustraction',['Même dénominateur : on additionne/soustrait les numérateurs. Dénominateurs différents : trouve un dénominateur commun.','Ex. : 1/3 + 1/6 = 2/6 + 1/6 = 3/6 = 1/2.']],['Multiplication / division',['Multiplication : numérateur × numérateur, dénominateur × dénominateur.','Division : multiplie par l’inverse de la deuxième fraction.','Ex. : 2/3 ÷ 4/5 = 2/3 × 5/4 = 10/12 = 5/6.']],['Astuce',['Simplifie avant de multiplier quand c’est possible. Le dénominateur ne peut jamais être égal à zéro.']]],d:'Calcule et simplifie : 3/4 + 1/8. Puis : 2/5 × 15/4.'},
{n:'Calcul littéral',s:[['Réduire',['On regroupe les termes semblables : 3x + 5x = 8x, mais 3x + 5 ne se réduit pas.']],['Développer',['Distribue le facteur à chaque terme : a(b + c) = ab + ac.','Ex. : 3(x + 4) = 3x + 12.']],['Factoriser',['Repère le facteur commun : ab + ac = a(b + c).','Ex. : 5x + 15 = 5(x + 3).']],['Substituer',['Remplace la lettre par sa valeur en mettant des parenthèses si nécessaire. Pour x = −2, x² = (−2)² = 4.']]],d:'Développe 4(2x − 3). Factorise 7x + 21.'},
{n:'Trigonométrie',s:[['Dans un triangle rectangle',['Pour un angle aigu :','sinus = opposé / hypoténuse','cosinus = adjacent / hypoténuse','tangente = opposé / adjacent']],['Le mémo SOH–CAH–TOA',['SOH : Sinus = Opposé / Hypoténuse.','CAH : Cosinus = Adjacent / Hypoténuse.','TOA : Tangente = Opposé / Adjacent.']],['Exemple guidé',['Si l’hypoténuse mesure 10 cm et le côté opposé à l’angle A mesure 6 cm : sin(A) = 6/10 = 0,6, donc A ≈ 36,9° avec la calculatrice.']],['Calculatrice',['Pour trouver un angle, utilise sin⁻¹, cos⁻¹ ou tan⁻¹ (souvent via SHIFT/2nd). Vérifie que la calculatrice est en degrés (DEG).']]],d:'Dans un triangle rectangle, côté opposé = 5 et hypoténuse = 13. Quel rapport trigonométrique utiliser pour trouver l’angle ?'},
{n:'Pourcentages',s:[['Calculer p %',['p % d’une quantité = quantité × p/100.','Ex. : 20 % de 80 = 80 × 0,20 = 16.']],['Augmentation / réduction',['Augmenter de p % : multiplier par 1 + p/100.','Réduire de p % : multiplier par 1 − p/100.','Ex. : −15 % → coefficient 0,85.']],['Coefficient multiplicateur',['+12 % → 1,12 ; −12 % → 0,88. Pour retrouver le pourcentage d’évolution : (valeur finale − valeur initiale) / valeur initiale × 100.']],['Attention',['Une hausse de 20 % puis une baisse de 20 % ne ramènent pas au départ : 100 → 120 → 96.']]],d:'Un pull coûte 60 €. Il est soldé à −25 %. Quel est son nouveau prix ?'},
{n:'Équations',s:[['Le but',['Trouver la valeur de l’inconnue en gardant l’égalité équilibrée : ce que tu fais d’un côté, tu le fais de l’autre.']],['Méthode',['1. Développe si nécessaire.','2. Regroupe les x d’un côté et les nombres de l’autre.','3. Divise par le coefficient de x.','4. Vérifie en remplaçant x dans l’équation.']],['Exemple guidé',['3x + 5 = 20','3x = 20 − 5 = 15','x = 15/3 = 5. Vérification : 3 × 5 + 5 = 20.']],['Pièges',['Attention aux signes : −(x − 4) = −x + 4. Pour supprimer un +5, on soustrait 5 des deux côtés.']]],d:'Résous : 4x − 7 = 13.'},
{n:'Nombres et calculs',s:[['Priorités opératoires',['1. Parenthèses.','2. Puissances.','3. Multiplications et divisions (de gauche à droite).','4. Additions et soustractions (de gauche à droite).']],['Nombres relatifs',['Même signe : additionne les distances à zéro et garde le signe commun. Signes différents : soustrais les distances et garde le signe du nombre le plus éloigné de zéro.','Produit/quotient : mêmes signes → + ; signes différents → −.']],['Fractions, décimaux, arrondis',['Une fraction peut représenter un quotient. Pour arrondir au dixième, regarde le chiffre des centièmes. Un résultat exact n’est pas toujours un décimal fini.']],['Calcul mental',['Multiplier par 0,1 = diviser par 10 ; par 0,01 = diviser par 100. Diviser par 0,5 revient à multiplier par 2.']]],d:'Calcule : 7 − 3 × (2 − 5).'},
{n:'Proportionnalité',s:[['Reconnaître',['Deux grandeurs sont proportionnelles si l’on passe de l’une à l’autre en multipliant toujours par le même nombre : le coefficient de proportionnalité.']],['Produit en croix',['Si a/b = c/d, alors a × d = b × c (avec des dénominateurs non nuls). Utilise-le pour trouver une valeur manquante dans un tableau proportionnel.']],['Pourcentages & échelles',['Une échelle 1/100 signifie que 1 cm sur le plan représente 100 cm en réalité. Vérifie les unités avant de calculer.']],['Vitesse',['Distance = vitesse × temps ; vitesse = distance / temps ; temps = distance / vitesse. Les unités doivent être cohérentes.']]],d:'4 cahiers coûtent 10 €. Combien coûtent 7 cahiers au même prix unitaire ?'},
{n:'Géométrie',s:[['Périmètres & aires',['Rectangle : P = 2(L + l), A = L × l.','Triangle : A = base × hauteur / 2.','Parallélogramme : A = base × hauteur.','Disque : A = πr² ; cercle : longueur = 2πr.']],['Volumes',['Prisme droit / cylindre : aire de base × hauteur.','Pavé droit : L × l × h.','Cube : c³. Cylindre : V = πr²h.']],['Unités',['Longueurs : ×10 à chaque rang. Aires : ×100. Volumes : ×1000. Pour les conversions, écris les unités et vérifie que le résultat est plausible.']],['Repérage',['Dans un repère, un point s’écrit (abscisse ; ordonnée). Le milieu de [AB] a pour coordonnées ((xA+xB)/2 ; (yA+yB)/2).']]],d:'Un rectangle mesure 8 cm sur 3 cm. Calcule son aire et son périmètre.'},
{n:'Puissances',s:[['Règles à connaître',['a^m × a^n = a^(m+n) ; a^m / a^n = a^(m−n) (a ≠ 0) ; (a^m)^n = a^(mn).','(ab)^n = a^n b^n. Pour a ≠ 0 : a⁰ = 1.']],['Puissances de 10',['10³ = 1 000 ; 10⁻² = 0,01. Multiplier par 10^n décale la virgule de n rangs vers la droite ; par 10^(−n), vers la gauche.']],['Notation scientifique',['Écris un nombre sous la forme a × 10^n avec 1 ≤ a < 10.','Ex. : 45 000 = 4,5 × 10⁴ ; 0,0032 = 3,2 × 10⁻³.']],['Attention aux parenthèses',['(−3)² = 9, mais −3² = −9 : la puissance est prioritaire sur le signe moins.']]],d:'Écris 0,00072 en notation scientifique.'},
{n:'Statistiques',s:[['Moyenne',['Moyenne = somme des valeurs / effectif total.','Avec des effectifs : somme (valeur × effectif) / effectif total.']],['Médiane',['Range les données dans l’ordre croissant. La médiane partage la série en deux groupes de même effectif. Si l’effectif est pair, prends la moyenne des deux valeurs centrales.']],['Étendue',['Étendue = valeur maximale − valeur minimale. Elle mesure l’écart total entre les extrêmes.']],['Graphiques',['Lis le titre, les axes, les unités et l’échelle. Attention aux diagrammes qui ne commencent pas à zéro.']]],d:'Série : 4 ; 6 ; 6 ; 8 ; 11. Calcule la moyenne, la médiane et l’étendue.'},
{n:'Probabilités',s:[['Une probabilité',['Dans une situation équiprobable : P(événement) = nombre d’issues favorables / nombre d’issues possibles.']],['Entre 0 et 1',['0 = impossible ; 1 = certain. Pour l’événement contraire : P(non A) = 1 − P(A).']],['Exemple',['Dans un sac, il y a 3 boules rouges et 2 bleues. P(rouge) = 3/5 ; P(bleue) = 2/5.']],['Fréquence ≠ probabilité',['La fréquence observée vient d’une expérience. La probabilité est théorique ; avec beaucoup d’essais, la fréquence peut s’en rapprocher.']]],d:'On lance un dé équilibré à 6 faces. Quelle est la probabilité d’obtenir un nombre pair ?'},
{n:'Théorème de Thalès',s:[['Quand l’utiliser ?',['Quand deux droites sécantes sont coupées par deux droites parallèles : les longueurs correspondantes sont proportionnelles.']],['La formule',['Dans le triangle AMN, si B appartient à [AM], C appartient à [AN] et BC est parallèle à MN : AB/AM = AC/AN = BC/MN.']],['Exemple guidé',['Si AB = 3, AM = 6 et AC = 4, alors AB/AM = AC/AN, donc 3/6 = 4/AN. Ainsi AN = 8.']],['Réciproque',['Pour prouver que deux droites sont parallèles, vérifie que les rapports de longueurs correspondants sont égaux, en respectant la configuration et l’ordre des points.']]],d:'AB = 4, AM = 10, AC = 6 et BC ∥ MN. Calcule AN.'},
{n:'Fonctions',s:[['Image et antécédent',['L’image de x est le résultat f(x). Un antécédent de y est une valeur x telle que f(x) = y.']],['Fonction linéaire',['f(x) = ax. Sa représentation est une droite passant par l’origine. Le coefficient a est le coefficient de proportionnalité.']],['Fonction affine',['f(x) = ax + b. Sa représentation est une droite ; b est l’ordonnée à l’origine. Si a > 0, la fonction est croissante ; si a < 0, décroissante.']],['Lire un graphique',['Pour lire l’image : pars de x sur l’axe horizontal, monte jusqu’à la courbe puis lis y. Pour chercher un antécédent, pars de y et rejoins l’axe horizontal.']]],d:'Soit f(x) = 2x − 3. Calcule f(4). Résous f(x) = 7.'}];
const MB=['Théorème de Pythagore','Fractions','Calcul littéral','Équations','Pourcentages','Proportionnalité','Géométrie','Puissances','Probabilités','Fonctions','Statistiques','Théorème de Thalès'];
const FGM={intro:[['Comment réviser ?',['Lis la règle, regarde l’exemple, cache la fiche et refais le mini-défi sans aide. Puis vérifie le résultat.']],['Le réflexe qui rapporte des points',['1. Je fais un schéma ou je repère les données.','2. J’écris la formule ou la méthode.','3. Je remplace par les valeurs avec les unités.','4. Je calcule et je vérifie si le résultat est logique.']],['Au programme',['Pythagore • Fractions • Calcul littéral • Trigonométrie • Pourcentages • Équations • Nombres et calculs • Proportionnalité • Géométrie • Puissances • Statistiques • Probabilités • Thalès • Fonctions • Fiche globale.','À retenir : au brevet, la méthode compte aussi. Même si tu bloques sur un calcul, écris la formule, les données utiles et les étapes que tu sais faire.']]],
bil:MB.map(n=>FIM.find(f=>f.n===n).d),
cor:['Pythagore : côtés 6 et 8 → hypoténuse 10.','Fractions : 3/4 + 1/8 = 7/8 ; 2/5 × 15/4 = 3/2.','Littéral : 4(2x − 3) = 8x − 12 ; 7x + 21 = 7(x + 3).','Équation : 4x − 7 = 13 → x = 5.','Pourcentage : 60 € avec −25 % → 45 €.','Proportionnalité : 7 cahiers = 17,50 €.','Géométrie : rectangle 8 × 3 → aire 24 cm², périmètre 22 cm.','Puissance : 0,00072 = 7,2 × 10⁻⁴.','Probabilité : nombre pair au dé = 3/6 = 1/2.','Fonctions : f(4) = 5 ; f(x) = 7 → x = 5.','Stats (4, 6, 6, 8, 11) : moyenne 7 ; médiane 6 ; étendue 7.','Thalès : AN = 15.'],fin:''};
const FD={fr:{t:'Français',m:'Lis, cache, récite, vérifie.',L:FI,G:FG,bt:'Fiche-bilan : à toi de jouer',bs:'Sans regarder les autres fiches.',ex:[]},
ma:{t:'Mathématiques',m:'Comprends, applique, vérifie.',L:FIM,G:FGM,bt:'Grand défi',bs:'Refais les mini-défis sans regarder les fiches.',ex:[['Les formules à savoir retrouver',['Pythagore : hypoténuse² = côté² + côté².','Trigonométrie : sin = opposé/hypoténuse ; cos = adjacent/hypoténuse ; tan = opposé/adjacent.','Pourcentage : quantité × taux/100.','Vitesse : v = d/t.','Aire triangle : b × h / 2 ; disque : πr².','Volume cylindre : πr²h.','Moyenne : somme/effectif.','Probabilité équiprobable : favorables/possibles.']],['Les méthodes à automatiser',['Équation : isoler x puis vérifier.','Thalès : faire un schéma, repérer les parallèles, écrire les rapports dans le même ordre.','Pythagore : vérifier le triangle rectangle et identifier l’hypoténuse.','Fonction : distinguer image et antécédent.','Statistiques : ranger les données avant la médiane.']],['Contrôle anti-erreurs',['☐ Ai-je écrit la formule avant de remplacer les valeurs ?','☐ Ai-je gardé les unités ?','☐ Ai-je respecté les priorités et les signes ?','☐ Ma réponse est-elle plausible ?','☐ Ai-je arrondi seulement à la fin si nécessaire ?']]]}};
const FIH=[
{n:'Première Guerre mondiale',t:'Première Guerre mondiale (1914-1918)',sub:'Une guerre totale et des violences de masse',s:[['Repères en 1 ligne',['1914 : début du conflit','1916 : Verdun','1917 : États-Unis en guerre','1918-19 : armistice / paix']],['Les repères',['28 juin 1914 : assassinat de François-Ferdinand à Sarajevo. Le jeu des alliances transforme la crise en guerre européenne.','Août 1914 : mobilisation générale ; la guerre de mouvement laisse place à la guerre de position sur le front Ouest.','1916 : Verdun devient le symbole des combats longs et meurtriers.','1917 : les États-Unis entrent en guerre ; les révolutions russes conduisent la Russie à sortir du conflit.']],['Une guerre totale',['Les États mobilisent soldats, économie, industries, sciences, colonies et propagande. Toute la société participe à l’effort de guerre.','Dans les tranchées : artillerie, mitrailleuses, gaz, boue, faim, peur et bombardements. Les soldats subissent une violence industrielle.','À l’arrière, des femmes travaillent dans les usines et les champs ; les civils connaissent pénuries, deuils, censure et occupation.','La production est organisée pour l’armée : armes, munitions, uniformes et transports.']],['Violences de masse',['Les batailles font des millions de morts et de blessés ; beaucoup de survivants restent traumatisés.','Génocide des Arméniens dans l’Empire ottoman : déportations et massacres, surtout en 1915-1916.','Les civils sont aussi touchés : déplacements forcés, famine, répression et destructions.','Verdun (1916) illustre l’usure des hommes : l’objectif est de tenir et d’épuiser l’adversaire.']],['Bilan & mots-clés',['11 novembre 1918 : armistice. Le traité de Versailles est signé le 28 juin 1919.','L’Europe est dévastée. Les empires allemand, austro-hongrois, russe et ottoman disparaissent ou se transforment.','La SDN, créée en 1919, cherche à préserver la paix mais ne parvient pas à empêcher une nouvelle guerre.','À savoir définir : front, tranchée, guerre totale, violence de masse, génocide, armistice.']],['L’idée à retenir',['La Première Guerre mondiale mobilise toute la société et fait entrer la guerre dans une violence de masse, touchant soldats comme civils.']]],d:'Pourquoi parle-t-on de « guerre totale » ?',dh:'Question flash',r:'Parce que les États mobilisent les hommes, l’économie, les sciences et les civils pour gagner la guerre.'},
{n:'Seconde Guerre mondiale',t:'Seconde Guerre mondiale (1939-1945)',sub:'Une guerre mondiale d’anéantissement',s:[['Repères en 1 ligne',['1939 : invasion de la Pologne','1940 : défaite française','1944 : débarquement','1945 : fin de la guerre']],['Conquêtes & tournants',['1er septembre 1939 : l’Allemagne nazie envahit la Pologne. La France et le Royaume-Uni déclarent la guerre.','1941 : l’Allemagne attaque l’URSS ; le Japon attaque Pearl Harbor. Les États-Unis entrent en guerre.','1942-1943 : Stalingrad et Midway marquent des tournants en faveur des Alliés.','6 juin 1944 : débarquement allié en Normandie. L’Allemagne capitule le 8 mai 1945.']],['La France en guerre',['Juin 1940 : la France est battue et occupée. Le régime de Vichy, dirigé par Pétain, collabore avec l’Allemagne nazie.','18 juin 1940 : depuis Londres, de Gaulle appelle à poursuivre le combat.','La Résistance agit depuis l’intérieur et l’extérieur : renseignement, sabotages, presse clandestine et combats.','16-17 juillet 1942 : rafle du Vél’ d’Hiv ; la police française arrête des milliers de Juifs et les remet aux autorités nazies.']],['Une guerre d’anéantissement',['Les belligérants cherchent à détruire les capacités militaires et économiques de l’ennemi. Les civils sont massivement bombardés.','Massacres, sièges, famines et déplacements forcés frappent les populations, notamment sur le front de l’Est et en Asie.','L’idéologie nazie classe les êtres humains selon une hiérarchie raciale et désigne les Juifs comme ennemis à éliminer.','La guerre mobilise les économies et les sociétés ; les territoires occupés sont exploités au profit des puissances de l’Axe.']],['Shoah & bilan',['La Shoah est le génocide des Juifs d’Europe par l’Allemagne nazie et ses collaborateurs : environ 6 millions de Juifs sont assassinés.','Les Roms sont eux aussi victimes d’un génocide ; d’autres groupes sont persécutés par le régime nazi.','6 et 9 août 1945 : bombes atomiques sur Hiroshima et Nagasaki. Le Japon capitule le 2 septembre.','La guerre fait des dizaines de millions de morts. L’ONU est créée en 1945 pour favoriser la paix.']],['L’idée à retenir',['La Seconde Guerre mondiale est une guerre mondiale et idéologique, qui vise aussi des populations civiles et conduit au génocide des Juifs d’Europe.']]],d:'Quelle différence entre Résistance et collaboration ?',dh:'Question flash',r:'La Résistance lutte contre l’occupant et Vichy ; les collaborateurs aident l’Allemagne nazie.'},
{n:'France depuis 1945',t:'La France depuis 1945',sub:'Reconstruire, changer de République et transformer la société',s:[['Repères en 1 ligne',['1944-45 : droits & reconstruction','1946 : IVe République','1958 : Ve République','1981 : alternance politique']],['Reconstruire',['1944-1945 : la France est libérée et se reconstruit sous l’autorité du Gouvernement provisoire, dirigé par de Gaulle.','Les femmes obtiennent le droit de vote par l’ordonnance du 21 avril 1944 ; elles votent pour la première fois en 1945.','1945 : création de la Sécurité sociale pour protéger les assurés face aux risques de la vie.','Nationalisations, reconstruction et planification accompagnent la modernisation du pays.']],['IVe puis Ve République',['1946 : la Constitution fonde la IVe République, avec un Parlement puissant et des gouvernements souvent instables.','La guerre d’Algérie provoque une crise politique majeure. De Gaulle revient au pouvoir en 1958.','1958 : naissance de la Ve République ; le président dispose de pouvoirs renforcés.','1962 : la réforme instaure l’élection du président au suffrage universel direct (première élection en 1965).']],['Une société qui change',['Les Trente Glorieuses (environ 1945-1973) sont marquées par la croissance, l’urbanisation, la consommation de masse et le baby-boom.','L’immigration contribue à la croissance, notamment dans l’industrie et le bâtiment ; la société devient plus urbaine.','Mai 1968 : manifestations étudiantes et grèves ouvrières contestent l’autorité et les conditions de travail.','1975 : la loi Veil dépénalise l’interruption volontaire de grossesse, sous conditions légales.']],['Décolonisation & défis',['La France perd progressivement son empire colonial : indépendance de l’Indochine en 1954, de l’Algérie en 1962.','1954-1962 : guerre d’Algérie ; les accords d’Évian sont signés le 18 mars 1962 et l’indépendance est proclamée en juillet.','1981 : François Mitterrand devient le premier président socialiste de la Ve République ; la peine de mort est abolie.','Depuis 1945, la France évolue dans la construction européenne et doit répondre au chômage, aux inégalités et aux transformations économiques.']],['L’idée à retenir',['Depuis 1945, la France se reconstruit, change d’institutions en 1958, se décolonise et connaît de profondes transformations sociales.']]],d:'Pourquoi la Ve République est-elle créée en 1958 ?',dh:'Question flash',r:'La crise de la IVe République, aggravée par la guerre d’Algérie, entraîne le retour de de Gaulle et une nouvelle Constitution.'},
{n:'Régimes totalitaires',t:'Les régimes totalitaires',sub:'URSS stalinienne, Italie fasciste et Allemagne nazie (années 1920-1930)',s:[['Repères en 1 ligne',['1917 : révolution russe','1922 : Mussolini au pouvoir','1933 : Hitler chancelier','1936-38 : Grande Terreur']],['Comment les reconnaître ?',['Un régime totalitaire cherche à contrôler toute la société : politique, économie, culture, information et vie privée.','Un chef présenté comme infaillible domine un parti unique et impose une idéologie officielle.','La propagande, la censure, les organisations de jeunesse et les grands rassemblements encadrent la population.','La police politique, les arrestations, les procès truqués et les camps font régner la terreur.']],['L’URSS de Staline',['Après la mort de Lénine, Staline concentre le pouvoir à la fin des années 1920.','La collectivisation forcée des terres et les plans quinquennaux imposent une économie dirigée par l’État.','Les opposants réels ou supposés sont arrêtés, déportés au Goulag ou exécutés.','1936-1938 : la Grande Terreur entraîne purges, procès et exécutions ; les famines du début des années 1930 tuent des millions de personnes.']],['L’Italie & l’Allemagne',['1922 : Mussolini arrive au pouvoir en Italie ; le fascisme exalte la nation, le chef et l’obéissance.','30 janvier 1933 : Hitler devient chancelier. Les nazis détruisent rapidement la démocratie et interdisent les autres partis.','1935 : les lois de Nuremberg excluent les Juifs de la citoyenneté allemande et organisent leur discrimination.','Novembre 1938 : la Nuit de cristal marque une vague de violences antisémites organisée par les nazis.']],['Points communs… et différences',['Points communs : chef tout-puissant, parti dominant ou unique, propagande, encadrement des jeunes, terreur et répression.','Le nazisme repose explicitement sur le racisme biologique, l’antisémitisme et la conquête d’un « espace vital ».','Le stalinisme justifie la répression par la lutte des classes et transforme l’économie par la collectivisation.','Ne confonds pas ces régimes : ils partagent des méthodes de contrôle mais n’ont pas la même idéologie ni les mêmes objectifs.']],['L’idée à retenir',['Les régimes totalitaires veulent façonner la société entière par l’idéologie, la propagande et la terreur, mais leurs projets diffèrent.']]],d:'Donne deux outils utilisés par les régimes totalitaires.',dh:'Question flash',r:'Par exemple : propagande et censure ; police politique et camps ; parti unique et encadrement des jeunes.'},
{n:'Construction européenne',t:'La construction européenne',sub:'De la réconciliation après 1945 à l’Union européenne',s:[['Repères en 1 ligne',['1951 : CECA','1957 : traités de Rome','1992 : traité de Maastricht','2002 : billets et pièces en euros']],['Pourquoi construire l’Europe ?',['Après deux guerres mondiales, l’objectif est de rendre une nouvelle guerre entre pays européens moins probable.','La coopération économique doit soutenir la reconstruction et rapprocher les économies, d’abord autour du charbon et de l’acier.','9 mai 1950 : Robert Schuman propose une mise en commun de la production de charbon et d’acier, préparée avec Jean Monnet.','La construction européenne avance par étapes, grâce à des traités négociés entre États.']],['Les grandes étapes',['1951 : création de la CECA par six pays : France, RFA, Italie, Belgique, Pays-Bas et Luxembourg.','1957 : les traités de Rome créent la CEE et Euratom ; le marché commun se développe.','1992 : le traité de Maastricht crée l’Union européenne et renforce la citoyenneté européenne.','2002 : les billets et pièces en euros entrent en circulation. Le Royaume-Uni quitte l’UE en 2020.']],['Comment ça fonctionne ?',['La Commission européenne propose la plupart des textes législatifs européens et veille à l’application des traités.','Le Parlement européen, élu par les citoyens, et le Conseil de l’UE, composé de ministres nationaux, votent de nombreuses lois ensemble.','Le Conseil européen, formé des dirigeants des États membres, fixe les grandes orientations politiques.','Les États membres conservent des compétences nationales : l’UE n’est pas un État unique.']],['Réussites & limites',['Le marché unique facilite la circulation des biens, services, capitaux et personnes.','La paix, les échanges, Erasmus et certaines politiques communes sont des réalisations importantes.','Tous les pays de l’UE n’utilisent pas l’euro ; l’espace Schengen et l’UE ne sont pas exactement la même chose.','Les États débattent encore des budgets, de l’immigration, de la défense, de l’environnement et du partage des compétences.']],['L’idée à retenir',['La construction européenne est un projet de paix et de coopération économique, construit progressivement par des traités entre États.']]],d:'Quelle différence entre l’UE et la zone euro ?',dh:'Question flash',r:'L’UE rassemble des États membres ; la zone euro ne regroupe que ceux qui utilisent l’euro comme monnaie.'},
{n:'Décolonisation',t:'La décolonisation',sub:'Après 1945, les peuples colonisés accèdent progressivement à l’indépendance',s:[['Repères en 1 ligne',['1947 : indépendance de l’Inde','1954 : Dien Bien Phu','1960 : « année de l’Afrique »','1962 : indépendance algérienne']],['Pourquoi les empires reculent ?',['Les puissances coloniales européennes sortent affaiblies de la Seconde Guerre mondiale.','Des mouvements nationalistes réclament la liberté, l’égalité et le droit des peuples à disposer d’eux-mêmes.','L’ONU affirme le principe d’autodétermination ; les États-Unis et l’URSS critiquent, pour des raisons différentes, les empires coloniaux.','Les décolonisations se font par négociation dans certains territoires, par guerre dans d’autres.']],['Des indépendances en Asie',['1947 : l’Inde britannique devient indépendante ; la partition crée l’Inde et le Pakistan et provoque des déplacements et violences massifs.','L’Indonésie obtient la reconnaissance de son indépendance des Pays-Bas en 1949 après un conflit.','1954 : la défaite française de Diên Biên Phu accélère la fin de la guerre d’Indochine ; les accords de Genève organisent la sortie du conflit.','1955 : la conférence de Bandung rassemble des États d’Asie et d’Afrique qui veulent peser dans les relations internationales.']],['L’Afrique & l’Algérie',['1960 : « année de l’Afrique » : 17 États africains deviennent indépendants.','La plupart des colonies françaises d’Afrique subsaharienne accèdent à l’indépendance autour de 1960.','1954-1962 : la guerre d’Algérie oppose le FLN à la France et divise profondément les sociétés des deux côtés de la Méditerranée.','Les accords d’Évian sont signés le 18 mars 1962 ; l’indépendance algérienne est proclamée en juillet.']],['Après l’indépendance',['Les nouveaux États construisent leurs institutions, choisissent leurs alliances et cherchent à développer leurs économies.','Les frontières héritées de la colonisation, les inégalités et la dépendance économique créent des tensions durables.','La décolonisation change la carte du monde et accroît le nombre d’États membres de l’ONU.','Mot-clé : décolonisation = processus par lequel une colonie devient indépendante.']],['L’idée à retenir',['Après 1945, les empires coloniaux se démantèlent sous l’effet des mouvements nationalistes, du contexte international et de conflits parfois très violents.']]],d:'Donne un exemple d’indépendance négociée et un exemple de guerre.',dh:'Question flash',r:'Exemples : indépendance de l’Inde en 1947 ; guerre d’Algérie de 1954 à 1962.'},
{n:'Guerre froide',t:'La guerre froide',sub:'1947-1991 • Deux blocs rivaux, sans guerre directe entre les deux superpuissances',s:[['Repères en 1 ligne',['1947 : début traditionnel','1949 : OTAN / Allemagne divisée','1962 : crise de Cuba','1989-91 : fin du bloc soviétique']],['Un monde bipolaire',['Après 1945, deux superpuissances dominent : les États-Unis (capitalisme et démocratie libérale) et l’URSS (communisme et parti unique).','Mars 1947 : la doctrine Truman annonce la volonté américaine de contenir l’expansion du communisme.','Juin 1947 : le plan Marshall aide à reconstruire l’Europe occidentale ; l’URSS le refuse et le fait refuser à ses alliés.','Les deux camps rivalisent sur les plans idéologique, économique, militaire, scientifique et spatial.']],['Deux blocs',['1949 : création de l’OTAN, alliance militaire menée par les États-Unis. La RFA et la RDA sont fondées la même année.','1955 : l’URSS et ses alliés créent le pacte de Varsovie.','1948-1949 : blocus soviétique de Berlin-Ouest ; les Occidentaux ravitaillent la ville par un pont aérien.','1961 : construction du mur de Berlin, symbole de la division de l’Europe.']],['Crises & guerres indirectes',['Les États-Unis et l’URSS évitent de s’affronter directement, car la guerre nucléaire pourrait détruire les deux camps.','1950-1953 : guerre de Corée, qui se termine sans réunification de la péninsule.','Octobre 1962 : crise des missiles de Cuba ; le monde frôle une guerre nucléaire.','Des conflits locaux sont soutenus par l’un ou l’autre bloc, notamment au Vietnam et en Afghanistan.']],['Détente & fin',['La détente des années 1960-1970 permet des négociations, sans faire disparaître la rivalité.','À partir de 1985, Mikhaïl Gorbatchev engage des réformes en URSS et cherche à réduire les tensions.','9 novembre 1989 : ouverture du mur de Berlin ; l’Allemagne est réunifiée en octobre 1990.','Décembre 1991 : disparition de l’URSS. La guerre froide prend fin.']],['L’idée à retenir',['La guerre froide oppose deux modèles idéologiques et militaires ; la dissuasion nucléaire limite l’affrontement direct mais pas les crises et guerres indirectes.']]],d:'Pourquoi le conflit est-il dit « froid » ?',dh:'Question flash',r:'Parce que les États-Unis et l’URSS ne se déclarent pas de guerre directe, malgré une rivalité intense.'}];
const FGH={intro:[['Repères en 1 ligne',['1914-18 : Première Guerre mondiale','1939-45 : Seconde Guerre mondiale','1945-91 : guerre froide','1989-91 : fin du bloc soviétique']],['4 grandes périodes',['1914-1918 : Première Guerre mondiale, guerre totale et violences de masse.','1919-1939 : paix fragile, crises et montée des régimes totalitaires en Europe.','1939-1945 : Seconde Guerre mondiale, guerre d’anéantissement et génocide des Juifs d’Europe.','1945-1991 : reconstruction, décolonisation, construction européenne et rivalité Est-Ouest.']],['Dates à savoir sans hésiter',['1916 : bataille de Verdun. 1918 : armistice du 11 novembre.','1933 : Hitler devient chancelier. 1939 : début de la Seconde Guerre mondiale.','1940 : défaite française et régime de Vichy. 1944 : débarquement en Normandie.','1945 : fin de la guerre et création de l’ONU. 1947 : début traditionnel de la guerre froide.']]],
bil:['Mini-défi : que se passe-t-il en 1945, 1958, 1962 et 1989 ?'],cor:['1945 : fin de la guerre / ONU ; 1958 : Ve République ; 1962 : indépendance algérienne ; 1989 : chute du mur de Berlin.'],fin:''};
FD.hi={t:'Histoire',gt:'Fiche globale : 1914-1991',m:'Je peux expliquer, pas seulement réciter.',L:FIH,G:FGH,bt:'Question flash',bs:'Réponds sans regarder, puis vérifie.',cb:'la réponse attendue',tip:'Astuce : date + acteur + action + conséquence = une réponse solide.',fh:'L’idée à retenir',
ex:[['Liens à expliquer',['La Première Guerre mondiale déstabilise les sociétés et contribue aux crises de l’entre-deux-guerres.','La Seconde Guerre mondiale et la Shoah poussent les États à chercher de nouvelles garanties de paix et de droits humains.','Les guerres mondiales affaiblissent les puissances coloniales ; les peuples colonisés réclament l’indépendance.','La rivalité États-Unis / URSS influence les crises internationales ; la construction européenne vise notamment à rendre la paix durable.']],['Méthode pour le brevet',['1. Je date : je place l’événement dans la bonne période et je cite une date précise si elle est utile.','2. J’explique : je donne une cause, un fait précis et une conséquence ; je ne me contente pas d’énumérer.','3. J’utilise le document : je présente sa nature, son auteur ou sa source, sa date et son contexte.','4. Je définis : guerre totale, génocide, totalitarisme, décolonisation, bloc, dissuasion, construction européenne.']],['L’idée à retenir',['Pour réussir, relie les événements : une date est plus facile à retenir quand tu sais ce qu’elle provoque et ce qui la précède.']]]};
function pf(t){const o={s:[]};let c=null,m=null;for(const raw of t.trim().split('\n')){const l=raw.trim();if(!l)continue;
 if(l[0]==='#'){c=[l.slice(1).trim(),[]];o.s.push(c);m=null}
 else if(l==='@bil'||l==='@cor'){m=l.slice(1);c=null;o[m]=[]}
 else if(m&&l[0]==='-')o[m].push(l.slice(1).trim());
 else if(/^(n|t|sub|dh|d|r|src)=/.test(l)){const i=l.indexOf('=');o[l.slice(0,i)]=l.slice(i+1).trim();c=null}
 else if(c)c[1].push(l)}return o}
const pfs=t=>t.trim().split(/\n---\n/).map(pf);
const mkD=(t,gt,m,L,g,o={})=>({t,gt,m,L,G:{intro:g.s,bil:g.bil||[g.d],cor:g.cor||(g.r?[g.r]:[]),fin:''},bt:o.bt||g.dh||'Question flash',bs:o.bs||'Réponds sans regarder, puis vérifie.',cb:g.cor?'le corrigé express':'la réponse attendue',ex:[],tip:o.tip});
const FIT=pfs(`
n=Chaîne d’information
sub=Acquérir • Traiter • Communiquer
#En bref
L’info entre, le système décide, puis il envoie.
#1 • Acquérir
Un capteur ou une interface détecte une information.
Exemples : luminosité, température, présence, bouton.
Entrée : le système reçoit une donnée.
#2 • Traiter
Une carte programmable ou un ordinateur analyse la donnée.
Le programme applique des règles : SI… ALORS…
Exemple : si la pièce est sombre, allumer la lampe.
#3 • Communiquer
Le système envoie un ordre ou une information.
Exemples : signal lumineux, écran, notification, moteur commandé.
La sortie informe l’utilisateur ou commande une autre partie.
#À ne pas confondre
Information = donnée utile au système.
Capteur = mesure ou détecte ; actionneur = agit.
Chaîne d’information : données et décisions, pas l’énergie du moteur.
#Le schéma à retenir
ACQUÉRIR → TRAITER → COMMUNIQUER
dh=Question flash
d=Dans une lampe automatique, qui détecte l’obscurité ?
r=Un capteur de luminosité ; le programme traite sa donnée.
---
n=Chaîne d’énergie
sub=Alimenter • Distribuer • Convertir • Transmettre
#En bref
L’énergie arrive, est contrôlée, transformée et transmise.
#Alimenter
Fournit l’énergie au système.
Exemples : pile, batterie, prise, panneau solaire.
Sans source d’énergie, le système ne peut pas fonctionner.
#Distribuer
Autorise, coupe ou dirige l’énergie.
Exemples : interrupteur, relais, carte de puissance.
Le système commande quand et où l’énergie circule.
#Convertir / Transmettre
Convertir : changer la forme d’énergie (moteur : électrique → mécanique).
Transmettre : faire passer le mouvement (engrenages, courroie, axe).
Un mécanisme peut aussi transformer le mouvement.
#Exemple : portail
Réseau électrique → alimentation/distribution.
Moteur électrique → rotation.
Engrenages et bras → déplacement du portail.
L’énergie alimente l’action ; l’information déclenche la commande.
#Le schéma à retenir
ALIMENTER → DISTRIBUER → CONVERTIR → TRANSMETTRE
dh=Question flash
d=Quel composant convertit l’énergie électrique en mouvement ?
r=Le moteur électrique.
---
n=Démarche de projet
sub=Du besoin à la solution testée
#En bref
On ne fabrique pas au hasard : on suit des étapes.
#1 • Identifier
Décrire le besoin : à qui sert l’objet et pourquoi ?
Repérer les contraintes : coût, dimensions, sécurité, environnement.
Le cahier des charges précise les fonctions et critères attendus.
#2 • Imaginer
Chercher plusieurs solutions possibles.
Faire croquis, schémas ou maquette numérique.
Comparer les idées selon les critères du cahier des charges.
#3 • Réaliser
Choisir matériaux, composants et outils adaptés.
Construire ou programmer un prototype.
Respecter les règles d’hygiène et de sécurité.
#4 • Tester / améliorer
Vérifier si la solution répond au besoin.
Mesurer, noter les défauts et corriger.
Valider la solution et présenter les choix.
#Le schéma à retenir
BESOIN → CAHIER DES CHARGES → CONCEVOIR → RÉALISER / TESTER
dh=Question flash
d=À quoi sert le cahier des charges ?
r=À décrire le besoin, les fonctions attendues et les contraintes.
---
n=Programmation
sub=Algorithme • Variables • Conditions • Boucles
#En bref
Un programme, c’est une suite d’instructions ordonnées.
#Algorithme
Une suite d’étapes pour résoudre un problème.
Lire le programme dans l’ordre et repérer entrée / sortie.
Un organigramme peut représenter le déroulement.
#Variables
Une variable stocke une valeur : nombre, texte, état.
Exemple : temperature = 18.
Une valeur peut être lue, utilisée puis modifiée.
#Conditions & boucles
SI condition ALORS action, SINON autre action.
Répéter : refaire des instructions plusieurs fois.
Une boucle « tant que » continue tant que la condition est vraie.
#Déboguer
Prévoir ce qui doit se passer avant d’exécuter.
Tester plusieurs situations, dont les limites.
Repérer l’erreur, corriger, tester à nouveau.
#Le schéma à retenir
ENTRÉE → INSTRUCTIONS → TEST / BOUCLE → SORTIE
dh=Question flash
d=Que signifie « SI présence ALORS allumer » ?
r=Si le capteur détecte une présence, le programme commande l’allumage.
---
n=Matériaux
sub=Propriétés • Choix • Cycle de vie
#En bref
Le bon matériau dépend de l’usage et des contraintes.
#Grandes familles
Métaux : souvent résistants et conducteurs.
Plastiques : légers, faciles à mettre en forme, parfois isolants.
Céramiques / verres : durs, souvent fragiles ; verres parfois transparents.
Composites : associent plusieurs matériaux pour combiner des propriétés.
#Propriétés
Masse volumique : matériau plus ou moins lourd à volume égal.
Résistance mécanique : supporte des efforts.
Conductivité : laisse passer chaleur ou électricité.
Résistance à la corrosion, transparence, élasticité, recyclabilité…
#Comment choisir ?
Relier propriété et fonction de la pièce.
Tenir compte du coût, de la masse, de la durée de vie et de la sécurité.
Exemple : cadre de vélo = résistance + masse maîtrisée.
Un matériau parfait dans tous les critères n’existe pas.
#Cycle de vie
Extraction → fabrication → transport → usage → fin de vie.
Réduire l’impact : réparer, réemployer, recycler, limiter les déchets.
Le choix dépend aussi de l’énergie et des ressources nécessaires.
#Le schéma à retenir
BESOIN → PROPRIÉTÉS → CHOIX → FIN DE VIE
dh=Question flash
d=Pour une pièce conductrice d’électricité, quelle famille peut convenir ?
r=Un métal, par exemple le cuivre, selon les autres contraintes.
---
n=Objets techniques
sub=Besoin • Fonction d’usage • Contraintes • Solutions
#En bref
Un objet technique est conçu pour répondre à un besoin.
#Objet / système
Objet technique : créé ou transformé par l’être humain.
Système technique : éléments qui coopèrent pour un service.
Exemples : vélo, portail automatique, réseau de transport.
#Fonctions
Fonction d’usage : service rendu à l’utilisateur.
Fonctions techniques : actions nécessaires pour assurer ce service.
Exemple vélo : se déplacer ; transmettre l’effort, freiner, guider.
#Contraintes
Sécurité, ergonomie, dimensions, coût, esthétique.
Environnement : consommation, réparabilité, durée de vie.
Une solution est un compromis entre plusieurs critères.
#Analyser un objet
Identifier utilisateur, besoin et environnement.
Repérer les composants et leur rôle.
Relier chaque composant à une fonction technique.
Vérifier le fonctionnement et chercher la cause d’une panne.
#Le schéma à retenir
BESOIN → FONCTION → SOLUTIONS → VALIDATION
dh=Question flash
d=Quelle différence entre fonction d’usage et fonction technique ?
r=La fonction d’usage est le service rendu ; la fonction technique contribue à le réaliser.
---
n=Objets connectés
sub=Capteurs • Réseau • Données • Cybersécurité
#En bref
Un objet connecté mesure, traite et échange des données.
#Comment ça marche ?
Un capteur collecte une donnée : température, position, mouvement.
Le programme traite la donnée localement ou à distance.
Wi-Fi, Bluetooth ou réseau mobile transmettent les données.
#Exemples
Montre connectée : activité et notifications.
Thermostat : mesure la température et ajuste le chauffage.
Balise GPS : position et transmission vers une application.
Tous les objets connectés n’utilisent pas le même réseau.
#Données & risques
Une donnée peut révéler des habitudes ou une localisation.
Vérifier les autorisations et partager le minimum nécessaire.
Mot de passe unique et solide ; mises à jour activées.
Attention aux liens suspects et aux réseaux non sécurisés.
#Bonnes pratiques
Désactiver les fonctions inutiles.
Vérifier qui accède aux données et combien de temps elles sont gardées.
Protéger le compte avec une authentification renforcée si possible.
Penser à l’énergie consommée et à la durée de vie de l’objet.
#Le schéma à retenir
CAPTER → TRAITER → CONNECTER → UTILISER
dh=Question flash
d=Quel est le rôle d’un capteur dans un objet connecté ?
r=Collecter une information que le système pourra traiter ou transmettre.
`);
const FGT=pf(`
#En bref
Décrire • Expliquer • Justifier : le trio gagnant.
Les schémas et réflexes à connaître au brevet.
#Chaînes
Information : acquérir → traiter → communiquer.
Énergie : alimenter → distribuer → convertir → transmettre.
Un capteur détecte ; un actionneur réalise une action.
Savoir relier les composants à leur rôle.
#Projet / objet
Besoin → cahier des charges → conception → réalisation → tests.
Fonction d’usage = service rendu.
Contraintes : coût, sécurité, ergonomie, environnement.
Un prototype se teste puis s’améliore.
#Programmer
Algorithme : étapes ordonnées.
Variable : stocke une valeur.
Condition : SI… ALORS… SINON.
Boucle : répète des instructions ; tester et corriger les erreurs.
#Matériaux / numérique
Choisir un matériau selon ses propriétés et contraintes.
Cycle de vie : extraction → fabrication → usage → fin de vie.
Objet connecté : capteur + traitement + réseau + données.
Protéger ses données et réfléchir à l’impact environnemental.
#Le schéma à retenir
BESOIN → INFORMATION → ÉNERGIE → TESTER
dh=Question flash
d=Quelle méthode suivre pour expliquer le fonctionnement d’un objet ?
r=Partir du besoin, identifier composants et chaînes, puis expliquer les échanges et vérifier le résultat.
`);
const FIG=pfs(`
n=Territoires ultramarins
sub=Des territoires français dispersés dans le monde
#Repère express
Loin de l’Hexagone, mais dans la République française
#Où les trouver ?
Océan Atlantique : Antilles, Guyane, Saint-Pierre-et-Miquelon.
Océan Indien : Mayotte et La Réunion.
Pacifique : Polynésie française, Nouvelle-Calédonie, Wallis-et-Futuna.
#Des atouts
Vaste zone économique maritime et biodiversité remarquable.
Tourisme, agriculture tropicale, pêche et activités spatiales en Guyane.
Exemple : Kourou accueille le Centre spatial guyanais.
#Des contraintes
Éloignement, insularité et coût des transports.
Emplois et services inégalement répartis ; dépendance à certaines importations.
Cyclones, séismes, volcanisme ou montée des eaux selon les territoires.
#Aménager avec les risques
Protéger les habitants, prévoir les alertes et adapter les bâtiments.
Préserver les récifs, les forêts et les littoraux.
Exemple : surveiller la Soufrière en Guadeloupe.
#À retenir
Ces territoires sont français, mais leurs milieux, leurs distances et leurs difficultés sont très différents. Il faut toujours raisonner à partir d’un exemple précis.
dh=Question flash
d=Pourquoi l’éloignement peut-il rendre la vie quotidienne plus coûteuse ?
r=Parce que transports, importations et liaisons avec l’Hexagone sont plus longs et plus chers.
src=Repères scolaires : Éduscol, géographie de 3e - territoires ultramarins.
---
n=Repères
t=Repères géographiques
sub=Les points cardinaux, la France, l’Europe et le monde
#À savoir placer
Continents, océans, grands ensembles et villes
#Les 6 continents
Afrique, Amérique, Asie, Europe, Océanie, Antarctique.
L’Amérique peut se diviser en Amérique du Nord et du Sud selon les cartes.
Attention : un continent n’est pas un pays.
#Les 5 océans
Pacifique, Atlantique, Indien, Arctique, Austral.
L’équateur sépare les hémisphères Nord et Sud.
Les tropiques encadrent la zone intertropicale.
#France : à placer
Océan Atlantique à l’ouest ; Manche au nord ; Méditerranée au sud.
Alpes et Pyrénées : grands massifs montagneux.
Seine, Loire, Garonne, Rhône et Rhin : grands fleuves.
#Europe : à placer
Paris, Londres, Bruxelles, Berlin, Madrid, Rome et Varsovie.
Méditerranée au sud ; Atlantique à l’ouest ; Alpes au centre-sud.
Repère de méthode : titre, légende, échelle et orientation sur une carte.
#À retenir
Astuce carte : commence par les océans et les limites, puis place les grands reliefs, les fleuves et les villes. Utilise les points cardinaux pour décrire une localisation.
dh=Question flash
d=Quel océan borde la France métropolitaine à l’ouest ?
r=L’océan Atlantique. Au nord, la France est aussi bordée par la Manche.
src=Repères spatiaux usuels du programme de géographie au collège.
---
n=Aménagement
t=Aménager le territoire
sub=Organiser les espaces pour mieux vivre ensemble
#Objectif
Réduire les inégalités et rendre les territoires accessibles
#Pourquoi aménager ?
Relier les lieux, créer des emplois et faciliter l’accès aux services.
Réduire les écarts entre métropoles, campagnes et espaces isolés.
Préserver les ressources et anticiper les risques.
#Qui décide ?
État, régions, départements, communes et intercommunalités.
Union européenne, entreprises et habitants peuvent aussi participer.
Le projet dépend du territoire, du budget et des besoins.
#Quels équipements ?
Transports : tramway, train, routes, pistes cyclables.
Services : écoles, hôpitaux, réseau internet et équipements sportifs.
Exemple : le Grand Paris Express améliore les liaisons autour de Paris.
#Des choix à discuter
Un projet peut créer des emplois mais consommer des terres.
Il faut comparer coût, utilité, environnement et accessibilité.
Un aménagement durable anticipe les effets à long terme.
#À retenir
Mots-clés : acteur = celui qui agit ; aménagement = transformation organisée d’un espace ; inégalités territoriales = accès différent aux emplois, transports et services.
dh=Question flash
d=Cite deux acteurs qui peuvent financer ou décider un aménagement.
r=Par exemple : l’État et une région ; une commune, l’Union européenne ou une entreprise peuvent aussi intervenir.
src=Éduscol, programme de géographie de 3e : aménager le territoire.
---
n=Urbanisation
sub=Des villes toujours plus importantes et étendues
#Mécanisme
Croissance urbaine → extension → nouveaux besoins
#Définitions
Urbanisation : augmentation de la part de la population vivant en ville.
Métropole : grande ville qui concentre habitants, emplois et pouvoirs.
Métropolisation : concentration des activités et fonctions de commandement dans les métropoles.
#Organisation urbaine
Centre-ville : commerces, services et emplois nombreux.
Banlieue : espaces urbanisés autour de la ville-centre.
Périurbanisation : extension de la ville dans les espaces voisins, parfois avec des trajets longs.
#Pourquoi les villes grandissent ?
Emplois, études, soins, transports et équipements.
Les villes attirent des habitants et des entreprises.
Les métropoles sont reliées entre elles par des réseaux.
#Défis des villes
Logement, embouteillages, pollution et inégalités entre quartiers.
Limiter l’étalement urbain et rénover les quartiers.
Développer transports collectifs, marche, vélo et espaces verts.
#À retenir
Exemple français : Paris est la principale métropole de France ; Lyon, Lille, Toulouse, Bordeaux et Marseille sont aussi des métropoles importantes.
dh=Question flash
d=Quelle différence entre urbanisation et métropolisation ?
r=L’urbanisation concerne la croissance des villes ; la métropolisation concentre surtout les fonctions importantes dans les grandes villes.
src=Notions clés de géographie urbaine au collège.
---
n=Mobilités
sub=Se déplacer : des flux qui organisent les territoires
#Mot clé
Un flux = déplacement de personnes, de biens ou d’informations
#Les motifs
Mobilités quotidiennes : domicile-travail, école, achats.
Mobilités occasionnelles : tourisme, visites, études.
Migrations : changement durable de lieu de résidence.
#Les réseaux
Routes, voies ferrées, ports, aéroports et réseaux numériques.
Les nœuds de transport relient plusieurs lignes et destinations.
Exemple : Roissy-Charles-de-Gaulle est un grand hub aérien.
#Des flux inégaux
Les grandes villes et les axes majeurs sont bien connectés.
Les espaces ruraux ou isolés peuvent manquer de transports.
Le coût, la distance et l’accessibilité influencent les déplacements.
#Mobilités durables
Train, transports collectifs, vélo, marche et covoiturage.
Réduire les émissions et la congestion ; rapprocher logements et emplois.
Toutes les solutions ne conviennent pas à tous les territoires.
#À retenir
Pour décrire un flux, précise : qui ou quoi se déplace, d’où, vers où, pourquoi, par quel moyen et avec quelles conséquences.
dh=Question flash
d=Comment appelle-t-on un aéroport qui concentre puis redistribue des correspondances ?
r=Un hub (plateforme de correspondance).
src=Notions de flux, réseaux et mobilités du programme de géographie.
---
n=Union européenne
sub=Un espace de coopération entre des États européens
#Repère express
27 États membres - le Royaume-Uni est sorti de l’UE en 2020
#Les grandes étapes
1957 : traité de Rome, création de la CEE.
1992 : traité de Maastricht, naissance de l’Union européenne.
2002 : les pièces et billets en euros circulent.
#Que fait l’UE ?
Coopérer sur le marché, les échanges et certaines politiques communes.
Financer des projets et soutenir des régions moins favorisées.
Les États gardent aussi des compétences nationales.
#Institutions à connaître
Parlement européen : députés élus par les citoyens.
Commission européenne : propose et veille à appliquer les règles européennes.
Conseil de l’UE : ministres des États membres selon le sujet.
#Ne pas confondre
Europe : continent / ensemble géographique et culturel.
UE : union politique et économique de 27 pays.
Euro et espace Schengen : des ensembles qui ne coïncident pas exactement avec l’UE.
#À retenir
L’Union européenne cherche notamment à favoriser la paix, la coopération et les échanges. Tous les pays d’Europe ne sont pas membres de l’UE.
dh=Question flash
d=Combien l’Union européenne compte-t-elle d’États membres en 2026 ?
r=27 États membres.
src=Union européenne, « Pays de l’UE » (consulté en octobre 2026) ; traité de Rome et traité de Maastricht.
---
n=Développement durable
sub=Répondre aux besoins présents sans compromettre l’avenir
#3 piliers
Environnemental + social + économique
#Environnement
Protéger la biodiversité, l’eau, les sols et le climat.
Réduire les déchets, les pollutions et les émissions de gaz à effet de serre.
Préserver les ressources pour le long terme.
#Social
Accès au logement, à la santé, à l’éducation et aux transports.
Réduire les inégalités et protéger les populations vulnérables.
Associer les habitants aux décisions.
#Économie
Créer des activités et des emplois dans la durée.
Économiser l’énergie et les matières premières.
Trouver un équilibre entre coût, emploi et protection de l’environnement.
#Agir à plusieurs échelles
Au quotidien : réparer, réutiliser, économiser l’eau et l’énergie.
Dans une ville : transports collectifs, pistes cyclables, végétalisation.
À l’échelle mondiale : coopération climatique, dont l’accord de Paris de 2015.
#À retenir
Un projet n’est pas durable seulement parce qu’il est « vert » : il doit aussi être socialement juste et économiquement viable.
dh=Question flash
d=Quels sont les trois piliers du développement durable ?
r=Environnemental, social et économique.
src=Repères de développement durable ; accord de Paris adopté en 2015.
---
n=Population
sub=Où vivent les humains et comment la population évolue
#Repère express
France : environ 69,1 millions d’habitants au 1er janvier 2026 (estimation)
#Une répartition inégale
Foyers de peuplement : Asie du Sud et de l’Est, Europe, grandes vallées.
Faibles densités dans les déserts, hautes montagnes et régions très froides.
Relief, climat, eau, histoire et emplois expliquent la répartition.
#Dynamique démographique
Natalité : naissances ; mortalité : décès.
Accroissement naturel = naissances moins décès.
Solde migratoire = arrivées moins départs.
#Transition démographique
Au début, natalité et mortalité sont élevées.
La mortalité baisse d’abord : la population augmente rapidement.
Puis la natalité baisse ; le rythme de croissance ralentit.
#Défis à relever
Selon les pays : jeunesse, vieillissement ou croissance rapide.
Besoin de logements, écoles, soins, emplois et eau.
Les migrations modifient la population et peuvent répondre à des besoins.
#À retenir
Pour expliquer une densité, observe les conditions naturelles mais aussi les activités, les transports, l’histoire et les politiques publiques.
dh=Question flash
d=Comment calcule-t-on l’accroissement naturel ?
r=Nombre de naissances moins nombre de décès sur une période donnée.
src=INSEE, estimation de population au 1er janvier 2026 (donnée provisoire).
---
n=Mondialisation
sub=Les territoires sont reliés par des échanges mondiaux
#Flux
Marchandises • capitaux • informations • personnes
#Les acteurs
Firmes transnationales : organisent la production dans plusieurs pays.
États, organisations internationales et consommateurs.
Ports, plateformes logistiques et grandes métropoles organisent les flux.
#Un produit, plusieurs pays
Matières premières, conception, fabrication, assemblage et vente peuvent être dispersés.
Les chaînes de production relient des territoires spécialisés.
Exemple : un smartphone rassemble des composants venant de plusieurs pays.
#Les grands pôles
Amérique du Nord, Europe et Asie orientale jouent un rôle majeur.
Les grandes métropoles concentrent sièges, services et décisions.
Les ports et détroits stratégiques canalisent une partie du commerce.
#Effets contrastés
Échanges, emplois et accès à de nouveaux produits.
Concurrence, dépendances, inégalités et conditions de travail variables.
Transport de marchandises : coûts énergétiques et émissions.
#À retenir
La mondialisation connecte les territoires, mais les bénéfices et les contraintes sont inégalement répartis. Tous les territoires ne sont pas intégrés de la même façon.
dh=Question flash
d=Donne deux exemples de flux de la mondialisation.
r=Par exemple : un porte-conteneurs transporte des marchandises ; des données circulent par câbles et réseaux numériques.
src=Notions de mondialisation, acteurs et flux du programme de géographie.
---
n=Outre-mer
t=Outre-mer : repères
sub=Les territoires français au-delà de l’Europe
#À distinguer
DROM, COM et statut particulier de la Nouvelle-Calédonie
#Les 5 DROM
Guadeloupe et Martinique : Antilles (Atlantique/Caraïbes).
Guyane : nord de l’Amérique du Sud.
La Réunion et Mayotte : océan Indien.
#Autres statuts
COM : par exemple Polynésie française, Saint-Pierre-et-Miquelon, Wallis-et-Futuna, Saint-Martin et Saint-Barthélemy.
La Nouvelle-Calédonie possède un statut particulier.
Les statuts et compétences ne sont pas tous identiques.
#Des milieux variés
Îles tropicales, grands espaces forestiers et archipels du Pacifique.
Biodiversité et ressources maritimes importantes.
Risques : cyclones, séismes, volcanisme, submersion selon les lieux.
#Des repères sur la carte
Antilles : à l’est de l’Amérique centrale, dans les Caraïbes.
Guyane : entre le Suriname et le Brésil.
Réunion et Mayotte : à l’ouest/sud-ouest de l’océan Indien ; Polynésie dans le Pacifique.
#À retenir
Outre-mer n’est pas un seul territoire homogène : localise chaque espace et associe-lui une caractéristique précise plutôt que de généraliser.
dh=Question flash
d=Quels sont les cinq DROM français ?
r=Guadeloupe, Martinique, Guyane, La Réunion et Mayotte.
src=Éduscol, géographie de 3e ; présentation institutionnelle des territoires ultramarins français.
`);
const FGG=pf(`
#Repère express
Les 10 thèmes en 10 idées à relier
#Territoires & aménagement
Un territoire est organisé par des acteurs qui construisent des équipements.
Objectif : réduire les inégalités d’accès et prendre en compte l’environnement.
Ultramarins : éloignement, ressources, biodiversité et risques spécifiques.
#Villes & mobilités
Urbanisation = croissance des espaces urbains ; métropolisation = concentration des fonctions.
Les mobilités relient logements, emplois, services et lieux de loisirs.
Réseaux, hubs et axes majeurs organisent les flux.
#Population & développement
La population est répartie de façon inégale et évolue selon natalité, mortalité et migrations.
Le développement durable croise les piliers environnemental, social et économique.
Les besoins et les enjeux varient selon les territoires.
#Monde & Europe
La mondialisation multiplie les flux, mais les territoires sont inégalement intégrés.
L’UE compte 27 États et organise des coopérations communes.
Repères : Paris, principales métropoles, océans, continents et grands reliefs.
#À retenir
Méthode : je localise → je décris → j’explique avec une cause → je donne un exemple précis → je montre un effet ou un enjeu.
#Source
Synthèse originale à partir des notions de géographie du cycle 4 / classe de 3e.
dh=Question flash
d=Pour analyser un document de géographie, quelles sont les 4 étapes utiles ?
r=Identifier le document, le localiser, relever les informations utiles, puis les expliquer avec le cours et un exemple.
`);
const FIP=pfs(`
n=Électricité
sub=Circuits • Intensité • Tension • Résistance
#En bref
Le circuit, c’est un chemin pour le courant
#Grandeurs
Intensité I : ampère (A)
Tension U : volt (V)
Résistance R : ohm (Ω)
Ampèremètre en série ; voltmètre en dérivation.
#Série / dérivation
Série : une seule boucle ; si un dipôle lâche, tout s’arrête.
Dérivation : plusieurs branches indépendantes.
En série : intensité identique partout.
En dérivation : tension identique aux bornes des branches.
#Loi d’Ohm
U = R × I
I = U ÷ R ; R = U ÷ I
Exemple : R = 10 Ω et I = 0,2 A → U = 2 V.
Vérifie toujours les unités.
#Sécurité
Ne jamais manipuler une prise secteur.
Un court-circuit peut provoquer un échauffement.
Fusible et disjoncteur protègent le circuit.
dh=Question flash
d=Réponse flash : un voltmètre se branche en dérivation. À retenir : Voltmètre en dérivation, aux bornes du dipôle.
---
n=Énergie
sub=Formes • Transferts • Puissance • Consommation
#En bref
L’énergie se transfère et se convertit
#Formes
Électrique, chimique, thermique, lumineuse, cinétique, potentielle.
Une pile : chimique → électrique.
Une lampe : électrique → lumière + chaleur.
#Chaîne énergétique
Source → convertisseur → énergie utile + pertes.
Exemple : pile → lampe → lumière + chaleur.
L’énergie se transforme : elle n’est pas créée.
#Puissance / énergie
E = P × Δt
P en W, temps en s → énergie en J.
1 kWh = 1 kW utilisé pendant 1 h.
2 kW pendant 3 h = 6 kWh.
#Économiser
Éteindre les appareils inutilisés.
L’isolation limite les pertes thermiques.
Comparer la consommation sur une durée donnée.
dh=Question flash
d=Réponse flash : 1 000 W pendant 2 h = 2 kWh. À retenir : 1 kW × 2 h = 2 kWh.
---
n=Chimie
sub=Atomes • Molécules • Réactions • pH
#En bref
Une réaction réorganise les atomes
#Atome / molécule
Atome : noyau et électrons.
Molécule : assemblage d’atomes.
H₂O = 2 atomes d’hydrogène + 1 d’oxygène.
La formule indique la nature et le nombre d’atomes.
#Réaction
Réactifs → produits.
Les atomes se conservent et se réorganisent.
Une équation équilibrée conserve chaque type d’atome.
Indice (H₂O) ≠ coefficient (2 H₂O).
#Acides / bases
pH < 7 : acide ; pH = 7 : neutre ; pH > 7 : basique.
Plus le pH s’éloigne de 7, plus la solution est acide ou basique.
Porter les protections indiquées au protocole.
#Identifier des gaz
CO₂ : trouble l’eau de chaux.
Dihydrogène : petit « pop » à la flamme, selon protocole.
Dioxygène : ravive une bûchette incandescente.
Respecter les consignes de sécurité.
dh=Question flash
d=Réponse flash : H₂O contient 3 atomes au total. À retenir : 2 hydrogènes + 1 oxygène = 3 atomes.
---
n=Mouvement
sub=Trajectoire • Vitesse • Référentiel
#En bref
Un mouvement se décrit dans un référentiel
#Trajectoire
Rectiligne : ligne droite.
Circulaire : cercle ou arc de cercle.
Curviligne : courbe quelconque.
#Vitesse
v = d ÷ t
d en m, t en s → v en m/s.
m/s → km/h : multiplier par 3,6.
100 m en 20 s = 5 m/s.
#Évolution
Vitesse constante : mouvement uniforme.
Vitesse augmente : accéléré.
Vitesse diminue : ralenti.
Trajectoire et évolution de la vitesse sont deux choses différentes.
#Référentiel
Le mouvement dépend de l’observateur choisi.
Assis dans un train : immobile par rapport au train.
Mais en mouvement par rapport au quai.
dh=Question flash
d=Réponse flash : 60 m en 10 s = 6 m/s. À retenir : v = 60 ÷ 10 = 6 m/s.
---
n=États de la matière
sub=Solide • Liquide • Gaz • Changements d’état
#En bref
Les particules expliquent les états
#Les 3 états
Solide : forme et volume propres.
Liquide : volume propre, prend la forme du récipient.
Gaz : ni forme ni volume propres ; occupe l’espace disponible.
Les particules sont en mouvement.
#Particules
Solide : rapprochées et ordonnées.
Liquide : rapprochées et mobiles.
Gaz : très espacées et désordonnées.
Un gaz est compressible ; un liquide l’est très peu.
#Changements
Fusion : solide → liquide.
Solidification : liquide → solide.
Vaporisation : liquide → gaz.
Liquéfaction : gaz → liquide ; sublimation : solide → gaz.
#Masse / volume
Dans un système fermé, la masse se conserve.
Le volume peut varier lors d’un changement d’état.
La température de changement dépend de la substance et de la pression.
dh=Question flash
d=Réponse flash : liquide → gaz = vaporisation. À retenir : La vaporisation.
`);
const FGP=pf(`
#En bref
La méthode qui fait gagner des points. Formules • Unités • Réflexes du brevet.
#Formules
Électricité : U = R × I
Vitesse : v = d ÷ t
Énergie : E = P × Δt
Isoler la grandeur recherchée avant de remplacer.
#Unités
Distance : m ; durée : s ; vitesse : m/s.
Tension : V ; intensité : A ; résistance : Ω.
Puissance : W ; énergie : J ou kWh.
Convertir avant de calculer.
#Méthode
1. Relever les données utiles.
2. Faire un schéma si nécessaire.
3. Choisir formule ou modèle.
4. Calculer, mettre l’unité et conclure.
#Mots-clés
Réactifs → produits : réaction chimique.
Source → convertisseur : chaîne énergétique.
Trajectoire + vitesse : décrire un mouvement.
Solide / liquide / gaz : modèle particulaire.
dh=Question flash
d=Réponse flash : ne jamais oublier unités et conversions. À retenir : Toujours indiquer unités et conversions.
`);
const FIA=pfs(`
n=Past simple
t=Past simple
#Quand l’utiliser ?
Le past simple sert à parler d’une action terminée dans le passé.
Repères fréquents : yesterday, last week, two days ago, in 2020.
Exemple : We visited London last year. (Nous avons visité Londres l’an dernier.)
#Forme affirmative
Verbes réguliers : base verbale + -ed : work → worked, play → played.
Verbes irréguliers : forme à apprendre : go → went, see → saw.
Avec be : was avec I/he/she/it; were avec you/we/they.
#Négation et question
Négation : did not / didn’t + base verbale : She didn’t go.
Question : Did + sujet + base verbale ? : Did they arrive?
Avec be, pas de did : Was he tired? They weren’t ready.
#Pièges à éviter
Après did ou didn’t, le verbe revient à la base : Did you see? et non Did you saw?
Les verbes réguliers terminés par -e prennent généralement seulement -d : live → lived.
Pour raconter, repère les mots de temps et vérifie si l’action est terminée.
d=Mets au past simple : 1. I (watch) a film yesterday. 2. She (go) home. 3. They didn’t (play) football. 4. ___ you see him?
---
n=Verbes irréguliers
#Les 3 formes
Base verbale - prétérit (past simple) - participe passé (past participle).
Pour raconter au past simple, on utilise la 2e forme : go - went - gone → Yesterday I went home.
La 3e forme sert notamment avec have/has au present perfect : I have gone.
#Les verbes à apprendre
be - was / were - been ; become - became - become ; begin - began - begun
break - broke - broken ; bring - brought - brought ; buy - bought - bought
come - came - come ; do - did - done ; drink - drank - drunk
eat - ate - eaten ; find - found - found ; get - got - got / gotten
give - gave - given ; go - went - gone ; have - had - had
know - knew - known ; make - made - made ; meet - met - met
read - read - read ; say - said - said ; see - saw - seen
take - took - taken ; think - thought - thought ; write - wrote - written
#Comment les mémoriser ?
Apprends 5 à 8 verbes à la fois, puis cache les formes et teste-toi dans les deux sens.
Regroupe les formes identiques : buy/bought/bought, make/made/made, cut/cut/cut (ce dernier n’est pas dans le tableau).
Attention : read s’écrit pareil aux trois formes, mais le prétérit se prononce comme « red ».
d=Écris les trois formes de : go, see, have, write et take. Puis fais une phrase au past simple avec deux de ces verbes.
---
n=Vocabulaire
#Les thèmes qui reviennent
People: appearance, personality, feelings, family, relationships.
School and daily life: subjects, timetable, hobbies, chores, routine.
Travel and places: transport, directions, accommodation, town, countryside.
World today: environment, technology, media, health, society.
#Connecteurs utiles
First, then, finally : organiser les étapes.
Because, so, although, however : exprimer cause, conséquence, opposition.
For example, in my opinion, on the one hand : illustrer et donner son avis.
#Dire son avis
I think that… / In my opinion… / I agree because…
I prefer… to… / I would like to… / I am interested in…
It is important because… permet d’ajouter une justification.
#Faux amis à connaître
Actually = en réalité (pas « actuellement »).
Library = bibliothèque; bookshop = librairie.
Eventually = finalement; attend = assister à / être présent à.
d=Traduis en anglais : 1. À mon avis… 2. parce que 3. cependant 4. bibliothèque 5. finalement. Puis écris une phrase avec because.
---
n=Verbes
#Les auxiliaires essentiels
Be : être; sert aussi à construire le présent en -ing (She is working).
Have : avoir; auxiliaire du present perfect (They have finished).
Do : sert à former les questions et négations au présent simple et au past simple (Do you know? / I didn’t go).
Au présent simple, he/she/it prend généralement -s : He likes music.
#Les structures à retenir
can / must / should + base verbale : You should rest. (pas de « to »).
like / love / enjoy + verbe en -ing : I enjoy reading.
want / need / decide + to + base verbale : She wants to leave.
#Trois formes utiles
Present simple : habitude ou vérité générale - He plays tennis.
Present continuous : action en cours - He is playing now.
Past simple : action terminée dans le passé - He played yesterday.
#Les verbes qui piègent
Make et do se traduisent souvent par « faire », mais leurs usages diffèrent : make a cake, do homework.
Say = dire; tell someone = dire à quelqu’un / raconter.
Après un modal (can, must, should), le verbe n’est pas conjugué.
d=Corrige : 1. She like music. 2. I can to swim. 3. He enjoys to read. 4. Did you went out?
---
n=Grammaire
#L’ordre des mots
Ordre courant : sujet + verbe + complément : Tom reads a book.
L’adjectif se place généralement avant le nom et ne prend pas de -s : two interesting books.
Dans une question, place l’auxiliaire avant le sujet : Do you like it?
#Pronoms et déterminants
Sujets : I, you, he, she, it, we, they. Compléments : me, you, him, her, it, us, them.
Possessifs adjectifs : my, your, his, her, its, our, their.
a/an = un/une; the = le/la/les quand c’est identifié; parfois pas d’article pour parler en général.
#Quantités et comparaisons
many + dénombrable pluriel; much + indénombrable; some surtout en phrase affirmative; any souvent en question/négation.
Comparatif court : tall - taller than; superlatif : the tallest.
Irréguliers : good - better - the best; bad - worse - the worst.
#Prépositions de temps
At + heure : at 7 o’clock. On + jour/date : on Monday.
In + mois/année/saison ou période : in July, in 2026, in winter.
Apprends aussi les expressions complètes : at night, in the morning, on Friday evening.
d=Complète : 1. She ___ (not like) coffee. 2. ___ you play tennis? 3. This book is ___ (good) than that one. 4. I wake up ___ 7 o’clock.
`);
const FGA=pf(`
#Checklist avant de rendre
Ai-je choisi le bon temps ? Après did/didn’t, ai-je remis le verbe à la base ?
Ai-je vérifié le sujet, l’auxiliaire et l’ordre des mots ?
Ai-je ajouté des connecteurs et justifié mon avis avec une phrase complète ?
@bil
- Mets au past simple : They visit their cousins.
- Complète : She didn’t ___ (go) to school.
- Donne les trois formes de write et de see.
- Traduis : « À mon avis, c’est important parce que… »
- Corrige : He can to swim.
- Complète : ___ you like pizza? (question au présent simple)
- Complète : My birthday is ___ May, ___ Monday, ___ 8 o’clock.
@cor
- They visited their cousins.
- go (après didn’t, base verbale).
- write - wrote - written; see - saw - seen.
- In my opinion, it is important because…
- He can swim.
- Do you like pizza?
- in May, on Monday, at 8 o’clock.
`);
const FIS=pfs(`
n=Génétique
#De la cellule au gène
Dans beaucoup de cellules, le noyau contient les chromosomes.
Les chromosomes sont constitués d’ADN. Un gène est une portion d’ADN qui participe à la réalisation d’un caractère.
Un même gène peut exister sous différentes versions appelées allèles.
#Transmission des caractères
Chez l’être humain, une cellule du corps possède généralement 46 chromosomes organisés en 23 paires.
Les gamètes possèdent 23 chromosomes; la fécondation réunit les chromosomes des deux parents.
Chaque individu reçoit une combinaison d’allèles qui contribue à ses caractères.
#Génotype et phénotype
Génotype : les versions de gènes (allèles) portées par un individu.
Phénotype : les caractères observables; ils dépendent des gènes et peuvent aussi être influencés par l’environnement.
Une mutation est une modification de l’ADN pouvant créer une nouvelle version d’un gène.
#Pièges à éviter
Un gène n’est pas la même chose qu’un chromosome : un chromosome contient de nombreux gènes.
Un caractère n’est pas toujours déterminé par un seul gène; plusieurs gènes et l’environnement peuvent intervenir.
Les frères et sœurs peuvent être différents car ils n’héritent pas de la même combinaison d’allèles.
d=1. Remets dans l’ordre du plus grand au plus petit : cellule, noyau, chromosome, ADN. 2. Combien de chromosomes a généralement un gamète humain ? 3. Définis un allèle.
---
n=Santé
#La santé se construit
La santé concerne le bien-être physique, mental et social, pas seulement l’absence de maladie.
Elle est influencée par le sommeil, l’alimentation, l’activité physique, l’environnement, les relations sociales et les facteurs génétiques.
Une bonne habitude réduit certains risques, sans garantir à elle seule l’absence de maladie.
#Maladies infectieuses ou non
Une maladie infectieuse est due à un agent pathogène, par exemple un virus ou une bactérie.
La transmission peut se faire par l’air, le contact, le sang, certains aliments ou des vecteurs, selon l’agent.
Une maladie non infectieuse n’est pas transmise d’une personne à une autre comme une infection.
#Prévention et soins
Hygiène, vaccination, dépistage et protection adaptée peuvent limiter des risques.
Un vaccin prépare le système immunitaire à reconnaître un agent pathogène.
Les antibiotiques agissent contre certaines bactéries, pas contre les virus; ils doivent être utilisés correctement.
#Le réflexe scientifique
Distingue toujours un facteur de risque, une cause et un moyen de prévention.
Une corrélation ne prouve pas automatiquement qu’un facteur est la cause directe d’un problème.
d=1. Les antibiotiques soignent-ils les infections virales ? 2. Donne deux moyens de prévention. 3. Cite trois dimensions de la santé.
---
n=Planète Terre
#Une planète active
La Terre est organisée en couches internes; sa surface rigide est découpée en plaques lithosphériques.
Ces plaques se déplacent lentement les unes par rapport aux autres.
Leurs mouvements expliquent une grande partie de la répartition des séismes et des volcans.
#Séismes et volcans
Un séisme est provoqué par une rupture brutale de roches en profondeur; les ondes sismiques se propagent.
Le foyer est le lieu de la rupture; l’épicentre est le point de la surface situé à la verticale du foyer.
Un volcan peut produire des coulées de lave et/ou des phénomènes explosifs selon le magma et les gaz.
#Plaques et limites
Les plaques peuvent s’écarter, se rapprocher ou coulisser l’une contre l’autre.
Les limites de plaques sont des zones fréquentes de séismes et de volcanisme.
Les mouvements des plaques sont liés à la chaleur interne de la Terre et aux mouvements du manteau.
#Aléa et risque
Un aléa est un phénomène potentiellement dangereux (séisme, éruption).
Le risque dépend aussi des personnes et des biens exposés et de leur vulnérabilité.
La surveillance, l’information et les constructions adaptées peuvent réduire les conséquences, sans supprimer l’aléa.
d=1. Où se trouve l’épicentre par rapport au foyer ? 2. Pourquoi les limites de plaques sont-elles surveillées ? 3. Donne un exemple de mesure qui réduit le risque.
---
n=Système immunitaire
#Les premières barrières
La peau et les muqueuses limitent l’entrée de nombreux microbes.
Si un agent pathogène entre dans l’organisme, une réponse immunitaire peut se déclencher.
La réponse innée est rapide et non spécifique; la phagocytose permet à certaines cellules d’englober et de digérer des microbes.
#Une réponse spécifique
Les lymphocytes B peuvent produire des anticorps qui reconnaissent une cible précise.
Les lymphocytes T peuvent notamment détruire des cellules infectées.
La réponse spécifique prend du temps lors d’un premier contact; elle cible un antigène précis.
#Mémoire immunitaire et vaccins
Après un contact, certaines cellules immunitaires persistent et facilitent une réponse plus rapide lors d’un nouveau contact.
La vaccination entraîne le système immunitaire à reconnaître un agent ou un antigène sans subir les risques de la maladie de la même manière.
Des rappels peuvent être nécessaires selon le vaccin et la maladie.
#Ne pas confondre
Les anticorps ne sont pas des antibiotiques : ce sont des molécules produites par le système immunitaire.
Les antibiotiques traitent certaines infections bactériennes et ne détruisent pas les virus.
La vaccination est une prévention; elle ne remplace pas tous les gestes d’hygiène.
d=Associe : peau / phagocytose / anticorps / mémoire immunitaire. Lesquels sont une barrière, une action de défense, une molécule ou un mécanisme de réponse plus rapide ?
---
n=Évolution
#Des variations dans les populations
Les individus d’une même espèce présentent des variations de caractères.
Une partie de ces variations est héréditaire et peut venir de différences génétiques; des mutations créent de nouvelles variations.
Les populations changent au fil des générations : c’est à ce niveau que l’on décrit l’évolution.
#La sélection naturelle
Dans un environnement donné, certaines caractéristiques héréditaires peuvent favoriser survie et reproduction.
Les individus qui les portent peuvent alors laisser davantage de descendants; les variantes correspondantes deviennent plus fréquentes au fil des générations.
L’avantage dépend de l’environnement : un caractère n’est pas « meilleur » dans toutes les situations.
#Des indices de parenté
Les fossiles renseignent sur les êtres vivants passés et les changements au cours du temps.
Les ressemblances anatomiques et moléculaires peuvent indiquer une parenté évolutive.
Les espèces actuelles partagent des ancêtres communs à différents moments de l’histoire du vivant.
#Piège à éviter
Un individu ne modifie pas volontairement ses gènes pour s’adapter à un besoin.
L’évolution correspond à des changements héréditaires dans les populations sur plusieurs générations.
L’évolution n’est pas une marche vers la perfection : elle dépend des conditions du milieu.
d=Une population de bactéries contient quelques bactéries résistantes à un antibiotique. Après traitement, les résistantes deviennent plus fréquentes. Explique pourquoi sans dire que chaque bactérie s’est adaptée volontairement.
---
n=Système nerveux
#Du stimulus à la réponse
Un stimulus (lumière, son, chaleur…) est détecté par un récepteur sensoriel.
Un message nerveux sensitif circule vers un centre nerveux : cerveau ou moelle épinière.
Un message nerveux moteur peut ensuite commander un effecteur, comme un muscle.
#Neurones et synapses
Les neurones sont des cellules spécialisées dans la transmission des messages nerveux.
Au niveau d’une synapse, des molécules appelées neurotransmetteurs permettent la transmission vers une autre cellule.
La communication nerveuse permet une réponse coordonnée et adaptée à la situation.
#Action volontaire et réflexe
Une action volontaire mobilise notamment le cerveau.
Un réflexe est une réponse rapide et automatique; la moelle épinière peut participer à certains réflexes.
Dans les deux cas, les messages circulent dans des circuits nerveux organisés.
#Protéger son système nerveux
Le sommeil, l’activité physique et une bonne hygiène de vie contribuent au fonctionnement du cerveau.
L’alcool, certaines drogues, la fatigue et les distractions peuvent altérer les réflexes, l’attention ou la perception.
Le temps de réaction est le délai entre un stimulus et la réponse.
d=Remets dans l’ordre : muscle / récepteur sensoriel / centre nerveux / message sensitif / message moteur. Quelle différence entre une action volontaire et un réflexe ?
`);
const FGS=pf(`
#La méthode scientifique
Décrire les observations avant de conclure.
Expliquer le mécanisme avec les mots précis : ADN, allèle, anticorps, plaque, population, neurone…
Relier chaque conclusion à une information du document ou à une connaissance du cours.
@bil
- Quelle différence entre un gène et un allèle ?
- Combien de chromosomes possède généralement un gamète humain ?
- Pourquoi un vaccin protège-t-il lors d’un futur contact ?
- Quel lien existe entre mouvements des plaques et séismes ?
- Explique la sélection naturelle en une ou deux phrases.
- Décris le trajet d’un message nerveux qui conduit à un mouvement.
@cor
- Un gène est une portion d’ADN; un allèle est une version de ce gène.
- 23 chromosomes.
- Il prépare le système immunitaire et favorise une réponse plus rapide grâce à la mémoire immunitaire.
- Les mouvements aux limites de plaques peuvent provoquer des ruptures de roches et des séismes.
- Des variantes héréditaires favorisant la reproduction deviennent plus fréquentes au fil des générations.
- Récepteur sensoriel → message sensitif → centre nerveux → message moteur → muscle.
`);
const FIE=pfs(`
n=Valeurs de la République
#Les 3 valeurs
Liberté : pouvoir choisir et agir dans le respect de la loi et des autres.
Égalité : mêmes droits pour toutes et tous; la loi s’applique à chacun.
Fraternité : solidarité, entraide et attention portée aux autres.
#Les principes de la République
La République française est indivisible, laïque, démocratique et sociale.
Démocratique : le peuple exerce sa souveraineté, notamment par le vote.
Sociale : elle cherche à réduire les inégalités et à protéger les personnes.
#Les symboles à connaître
Drapeau tricolore bleu, blanc, rouge; Marseillaise; Marianne.
Devise : « Liberté, Égalité, Fraternité »; 14 juillet : fête nationale.
La Constitution organise les pouvoirs et fixe les règles fondamentales de la République.
#Le réflexe EMC
Associe chaque valeur à un exemple concret. Ne confonds pas une valeur, un principe et un symbole.
Dans une réponse, cite la notion puis explique en quoi l’exemple correspond.
d=1. Associe : entraide / égalité devant la loi / liberté d’expression aux trois valeurs. 2. Cite deux symboles de la République française.
---
n=Laïcité
#Ce que garantit la laïcité
Elle garantit la liberté de conscience : croire, ne pas croire ou changer de conviction.
L’État et les services publics sont neutres à l’égard des religions.
Chacun est traité de la même façon, quelles que soient ses convictions.
#À l’école publique
Les agents publics doivent respecter la neutralité dans leurs fonctions.
Dans les écoles, collèges et lycées publics, la loi interdit aux élèves les signes ou tenues qui manifestent ostensiblement une appartenance religieuse.
Les élèves restent libres d’avoir des convictions et doivent respecter celles des autres.
#Ce que la laïcité n’est pas
Elle n’interdit pas toutes les religions dans la société.
Elle n’oblige pas chacun à être croyant ou non-croyant.
La liberté de manifester ses convictions s’exerce dans le respect de la loi et des droits d’autrui.
#Repère historique
La loi du 9 décembre 1905 établit la séparation des Églises et de l’État en France.
Le bon réflexe : protéger à la fois la liberté de conscience et la neutralité de l’État.
d=Vrai ou faux ? 1. La laïcité interdit de croire. 2. L’État doit être neutre envers les religions. 3. La liberté de conscience protège aussi le droit de ne pas croire.
---
n=Citoyenneté
#Qui est citoyen ?
La citoyenneté donne des droits politiques et implique une participation à la vie collective.
En France, un citoyen français peut voter à partir de 18 ans, s’il est inscrit sur les listes électorales et dispose de ses droits civiques.
Être citoyen, ce n’est pas seulement voter : c’est aussi contribuer à la société.
#Comment participer ?
Voter, se présenter à une élection, s’informer et débattre.
Participer à une association, aider dans un projet collectif, signer une pétition ou s’engager localement.
Vérifier les informations avant de les partager et écouter des avis différents.
#Droits et responsabilités
Les citoyens disposent de droits et de libertés protégés par la loi.
Ils doivent respecter la loi, les droits des autres et les règles de la vie commune.
La démocratie fonctionne mieux lorsque les citoyens participent de façon informée et respectueuse.
#Mots-clés
Démocratie : régime dans lequel le pouvoir vient du peuple.
Engagement : action volontaire au service d’une cause ou d’un collectif.
Débat : échange d’arguments; il ne doit pas devenir une attaque personnelle.
d=Donne deux façons de participer à la vie démocratique en dehors du vote. Puis complète : en France, on peut voter à partir de ___ ans.
---
n=Droits et devoirs
#Des droits protégés
Droits fondamentaux : liberté d’expression, égalité devant la loi, sûreté, liberté de conscience.
Droits sociaux : accès à l’éducation, protection sociale et accès aux soins selon les règles en vigueur.
Les droits sont protégés par la Constitution, les lois et les textes relatifs aux droits humains.
#Des devoirs et des règles
Respecter la loi et les droits d’autrui.
Contribuer au financement des services publics en payant les impôts dus.
Respecter les règles de l’école, les biens communs et les personnes; faire preuve de solidarité.
#Droit ≠ absence de limite
La liberté d’expression ne donne pas le droit de diffamer, menacer ou appeler à la haine.
Des limites légales peuvent protéger les personnes, leurs droits et la sécurité publique.
Une règle commune est légitime si elle respecte le cadre juridique et les libertés fondamentales.
#Pour répondre au brevet
Identifie le droit ou le devoir concerné.
Appuie ta réponse sur un fait précis et explique pourquoi il s’agit d’un droit ou d’un devoir.
d=Classe chaque exemple : droit ou devoir ? 1. Être scolarisé. 2. Respecter la loi. 3. Exprimer une opinion sans menacer autrui. 4. Payer les impôts dus.
---
n=Institutions
#Le pouvoir exécutif
Le président de la République est le chef de l’État; il exerce les compétences prévues par la Constitution.
Le gouvernement, dirigé par le Premier ministre, conduit la politique de la Nation et met en œuvre les lois.
Le gouvernement s’appuie sur les administrations pour agir.
#Le pouvoir législatif
Le Parlement est composé de l’Assemblée nationale et du Sénat.
Il discute et vote les lois, vote le budget et contrôle l’action du gouvernement.
Les parlementaires sont les députés et les sénateurs.
#La justice et les territoires
Les juridictions tranchent les litiges et appliquent le droit; l’indépendance de la justice est un principe essentiel.
Les communes, départements et régions disposent de compétences locales.
Les institutions sont encadrées par la Constitution de la Ve République (1958).
#Le mémo des pouvoirs
Exécutif : gouverner et appliquer les lois.
Législatif : débattre et voter les lois.
Judiciaire : juger les litiges et sanctionner les infractions selon le droit.
d=Qui vote les lois ? Quel est le rôle principal du gouvernement ? Nomme les deux chambres du Parlement.
---
n=Libertés
#Les libertés individuelles
Conscience et religion : avoir des convictions, croire ou ne pas croire.
Expression et opinion : exprimer une idée dans les limites prévues par la loi.
Circulation : se déplacer librement dans le cadre légal.
#Les libertés collectives
Réunion : se rassembler pacifiquement.
Association : créer ou rejoindre une association.
Presse : informer et enquêter; elle joue un rôle important dans la démocratie.
#Des libertés, mais pas sans règles
Aucune liberté ne permet de supprimer les droits des autres.
La loi peut fixer des limites nécessaires, par exemple contre les menaces, la diffamation ou les violences.
Une restriction doit respecter le cadre légal; elle ne doit pas être arbitraire.
#Le réflexe
Distingue la liberté exercée, la règle qui l’encadre et le droit éventuellement protégé.
Exemple : chacun peut exprimer son opinion, mais pas menacer une personne.
d=Associe chaque liberté à un exemple : presse, association, réunion. Pourquoi la liberté d’expression a-t-elle des limites ?
`);
const FGE=pf(`
#Les 3 réflexes qui font gagner des points
Définir : commence par expliquer la notion avec tes mots.
Illustrer : donne un exemple exact (institution, droit, règle ou symbole).
Justifier : relie clairement l’exemple à la notion. Évite les réponses vagues.
@bil
- Cite les trois valeurs de la devise républicaine.
- Que garantit la laïcité ? Donne un exemple de neutralité de l’État.
- À partir de quel âge peut-on voter en France, sous conditions ?
- Nomme les deux chambres du Parlement.
- Donne un droit et un devoir d’un citoyen.
- Cite une liberté individuelle et une liberté collective.
@cor
- Liberté, Égalité, Fraternité.
- Liberté de conscience et neutralité de l’État; par exemple, un service public ne favorise aucune religion.
- À 18 ans, si les conditions légales sont remplies.
- Assemblée nationale et Sénat.
- Exemples : droit à l’éducation; devoir de respecter la loi.
- Exemples : liberté de conscience; liberté de réunion ou d’association.
`);
FD.te=mkD('Technologie','Technologie : fiche globale','Décrire • Expliquer • Justifier',FIT,FGT);
FD.ge=mkD('Géographie','Géographie : fiche globale','Je localise • je décris • j’explique',FIG,FGG);
FD.pc=mkD('Physique-chimie','Physique-chimie : fiche globale','Formules • Unités • Réflexes du brevet',FIP,FGP,{tip:'Le bon réflexe : je relève les données · je choisis la formule · je calcule avec unités · je vérifie le résultat.'});
FD.an=mkD('Anglais','Anglais : fiche-bilan','Lis, cache, récite, vérifie.',FIA,FGA,{bt:'Fiche-bilan : à toi de jouer',bs:'Sans regarder.'});
FD.sc=mkD('SVT','SVT : fiche-bilan','Lis, cache, récite, vérifie.',FIS,FGS,{bt:'Fiche-bilan : à toi de jouer',bs:'Sans regarder.'});
FD.em=mkD('EMC','EMC : fiche-bilan','Lis, cache, récite, vérifie.',FIE,FGE,{bt:'Fiche-bilan : à toi de jouer',bs:'Sans regarder.'});
let fx=null,fk='fr',fxc=false;
const fbtn=(k,n)=>{const D=FD[k],i=D?D.L.findIndex(f=>f.n===n):-1;return i<0?'':`<button class="fbtn" onclick="openFiche('${k}',${i})" aria-label="Fiche de révision : ${n}">Fiche</button>`};
function openFiche(k,i){fk=k;fx=i;fxc=false;cur=null;view='fiche';draw();window.scrollTo(0,0)}
const fsec=x=>`<div class="card"><h2>${x[0]}</h2>${x[1].map(l=>`<p>${esc(l)}</p>`).join('')}</div>`;
function fiche(){const D=FD[fk],G=D.G,back=`<button class="btn" onclick="go('parc')">← Retour au parcours</button>`;
 if(fx==='all')return `${back}<p class="mut">FICHE GLOBALE • ${D.t.toUpperCase()} • ${D.m}</p><h1>${D.gt||D.t+' : fiche globale'}</h1>${G.intro.map(fsec).join('')}
 <div class="card"><h2>Les fiches de notions</h2><div class="qg">${D.L.map((f,i)=>`<button class="fbtn" onclick="openFiche('${fk}',${i})">${f.n}</button>`).join('')}</div></div>${D.ex.map(fsec).join('')}
 <div class="card"><h2>${D.bt}</h2><p class="mut">${D.bs}</p><ol>${G.bil.map(t=>`<li>${esc(t)}</li>`).join('')}</ol>${G.cor.length?`<button class="btn" aria-expanded="${fxc}" onclick="fxc=!fxc;draw()">${fxc?'Masquer ':'Voir '}${D.cb||'le corrigé express'}</button>`:''}${fxc&&G.cor.length?`<ol>${G.cor.map(t=>`<li>${esc(t)}</li>`).join('')}</ol>`:''}</div>
 ${G.fin?`<div class="card"><h2>${D.fh||'Le conseil final'}</h2><p>${esc(G.fin)}</p></div>`:''}<button class="btn p" onclick="start(10,'${fk}')">Réviser ${D.t.toLowerCase()}</button>`;
 const f=D.L[fx];if(!f){go('parc');return ''}
 return `${back}<p class="mut">FICHE ${fx+1} / ${D.L.length} • ${D.t.toUpperCase()} • ${D.m}</p><h1>${f.t||f.n}</h1>${f.sub?`<p class="mut">${esc(f.sub)}</p>`:''}${f.s.map(fsec).join('')}<div class="card"><h2>${f.dh||'Mini-défi'}</h2><p>${esc(f.d)}</p>${f.r?`<button class="btn" aria-expanded="${fxc}" onclick="fxc=!fxc;draw()">${fxc?'Masquer':'Voir'} la réponse attendue</button>${fxc?`<p><b>Réponse attendue :</b> ${esc(f.r)}</p>`:''}`:''}</div>${f.src?`<p class="mut">${esc(f.src)}</p>`:''}${D.tip?`<p class="mut">${esc(D.tip)}</p>`:''}
 <div class="row"><button class="btn" onclick="openFiche('${fk}',${fx-1})" ${fx?'':'disabled'}>Fiche précédente</button><button class="btn" onclick="openFiche('${fk}',${fx+1})" ${fx<D.L.length-1?'':'disabled'}>Fiche suivante</button></div><br><div class="row"><button class="btn" onclick="openFiche('${fk}','all')">Fiche globale</button><button class="btn p" onclick="start(10,'${fk}')">Réviser ${D.t.toLowerCase()}</button></div>`}
function parc(){return `<h1>Parcours</h1><p class="mut">Ta route vers le brevet, notion par notion.</p>`+Object.keys(SU).map(k=>{const ns=[...new Set(Q.filter(q=>q[1]===k).map(q=>q[2]))];
 return `<div class="card sj" style="--c:${SU[k][1]}">${tag(k)}<ol class="path">${ns.map(n=>{const qs=Q.filter(q=>q[1]===k&&q[2]===n),st=qs.some(q=>stt(q[0])===4)?4:qs.every(q=>stt(q[0])===3)?3:qs.some(q=>stat(q[0]).n)?1:0;return `<li class="s${st}"><span class="dot" aria-hidden="true"></span><span>${n}</span><span class="rt"><em>${NAMES[st]}</em>${fbtn(k,n)}</span></li>`}).join('')}</ol>${FD[k]?`<div class="row"><button class="btn" onclick="start(10,'${k}')">Continuer ${SU[k][0]}</button><button class="btn y" onclick="openFiche('${k}','all')">Fiche globale</button></div>`:`<button class="btn" onclick="start(10,'${k}')">Continuer ${SU[k][0]}</button>`}</div>`}).join('')}
function applyTheme(){const t=S.theme||'auto',d=document.documentElement;if(t==='auto')d.removeAttribute('data-theme');else d.setAttribute('data-theme',t);applyBg()}
function setTheme(t){S.theme=t;save();applyTheme();draw()}
const BGS=[['noir','Classique',['#08090C','#101218','#191C23'],['#F5F5F7','#FFFFFF','#FFFFFF']],['nuit','Bleu nuit',['#0A1020','#111A2E','#172338'],['#D6E4F7','#EAF1FB','#FFFFFF']],['foret','Vert forêt',['#07120D','#0E1B14','#14251B'],['#D5E9D8','#E9F4EB','#FFFFFF']],['bordeaux','Bordeaux',['#130A0D','#1E1115','#27161C'],['#F2D6DC','#FAEBEE','#FFFFFF']],['violet','Violet nuit',['#0E0A18','#161126','#1E1832'],['#E2D9F2','#F1ECF9','#FFFFFF']],['graphite','Graphite',['#121316','#1B1D22','#24272E'],['#D9DADF','#ECECEF','#FFFFFF']]];
const isDk=()=>{const t=S.theme||'dark';return t==='dark'||(t==='auto'&&matchMedia('(prefers-color-scheme:dark)').matches)};
function applyBg(){const d=document.documentElement.style,b=BGS.find(x=>x[0]===(S.bg||'noir'))||BGS[0];['--bg','--bg2','--surface','--nav-bg','--isl-bg'].forEach(p=>d.removeProperty(p));if(b[0]==='noir')return;const c=isDk()?b[2]:b[3];d.setProperty('--bg',c[0]);d.setProperty('--bg2',c[1]);d.setProperty('--surface',c[2]);d.setProperty('--nav-bg','color-mix(in srgb,'+c[1]+' 78%,transparent)');d.setProperty('--isl-bg','color-mix(in srgb,'+c[1]+' 85%,transparent)')}
function setBg(id){S.bg=id;save();applyBg();draw()}
matchMedia('(prefers-color-scheme:dark)').addEventListener('change',applyBg);
let gid=0;const ri=(a,b)=>a+Math.floor(Math.random()*(b-a+1)),pk=a=>a[ri(0,a.length-1)],sg=n=>n<0?'−':'+';
const GT=(s,n,d,q,a,e)=>{const x=T('g'+(++gid),s,n,d,q,Array.isArray(a)?a.map(String):[String(a)],e);x[9]=1;return x};
const GV=(s,n,d,q,a,e)=>{const x=V('g'+(++gid),s,n,d,q,a,e);x[9]=1;return x};
const gcd=(a,b)=>b?gcd(b,a%b):a,fr=(n,d)=>{const g=gcd(n,d);return d/g===1?String(n/g):`${n/g}/${d/g}`},shuf=a=>a.slice().sort(()=>Math.random()-.5),op=(c,pool,k=4)=>[c,...shuf(pool.filter(x=>x!==c)).slice(0,k-1)],cm=v=>String(v).replace('.',','),ng=n=>n<0?'−'+(-n):String(n),cap=t=>t[0].toUpperCase()+t.slice(1),sup=n=>String(n).replace('-','⁻').replace(/\d/g,d=>'⁰¹²³⁴⁵⁶⁷⁸⁹'[d]);
const dec=(d,e)=>{if(e>=0)return String(d)+'0'.repeat(e);const t=String(d).padStart(-e+1,'0');return t.slice(0,t.length+e)+','+t.slice(t.length+e)};
const GC=(s,n,d,q,o,a,e)=>{const x=C('g'+(++gid),s,n,d,q,o,a,e);x[9]=1;return x};
const TRI=[[3,4,5],[5,12,13],[8,15,17],[6,8,10],[9,12,15],[7,24,25]];
const EV=[['le début de la Première Guerre mondiale',1914,1],['le début de la Seconde Guerre mondiale',1939,1],['la fin de la Seconde Guerre mondiale en Europe',1945,1],['la création de la Ve République',1958,1],['l’armistice de la Première Guerre mondiale',1918,2],['l’appel du 18 juin du général de Gaulle',1940,2],['le débarquement allié en Normandie',1944,2],['la construction du mur de Berlin',1961,2],['la chute du mur de Berlin',1989,2],['le traité de Versailles',1919,2],['l’arrivée d’Hitler à la chancellerie en Allemagne',1933,3],['l’indépendance de l’Inde',1947,3],['la signature du traité de Rome',1957,3],['les accords d’Évian',1962,3],['le mouvement de mai 1968',1968,3],['la signature du traité de Maastricht',1992,3]];
const hist=L=>{const e=pk(EV.filter(x=>x[2]===L)),o=[e[1]];while(o.length<4){const y=pk(EV)[1];if(!o.includes(y))o.push(y)}return GC('hi','Repères chronologiques',L,`En quelle année a lieu ${e[0]} ?`,o.map(String),0,`Repère à retenir : ${e[1]}, ${e[0]}.`)};
const OM=[['la Guadeloupe',0],['la Martinique',0],['la Guyane',0],['La Réunion',0],['Mayotte',0],['la Polynésie française',1],['Wallis-et-Futuna',1],['Saint-Pierre-et-Miquelon',1],['Saint-Barthélemy',1],['Saint-Martin',1]];
const VE=['chanter','danser','parler','jouer','regarder','aimer','écouter','travailler'],VI=['finir','choisir','grandir','réussir','remplir'],PRO=[['je','e','is'],['tu','es','is'],['il','e','it'],['nous','ons','issons'],['vous','ez','issez'],['ils','ent','issent']];
const conj=(L,V,ix)=>{const v=pk(V),p=pk(PRO),r=v.slice(0,-2),el=p[0]==='je'&&/^[aeiouhéè]/.test(v)?'j’':p[0]+' ';return GT('fr','Conjugaison',L,`Conjugue « ${v} » au présent : ${el}___`,r+p[ix],`Verbe du ${L===1?'1er':'2e'} groupe : ${el}${r+p[ix]}.`)};
const PE=[['arriver','arrivé'],['partir','parti'],['tomber','tombé'],['sortir','sorti'],['rester','resté'],['monter','monté']],SJ=[['Elle','est','e'],['Elles','sont','es'],['Ils','sont','s'],['Il','est','']];
const AV=[['chat','cat'],['chien','dog'],['maison','house'],['livre','book'],['pomme','apple'],['école','school'],['eau','water'],['ami','friend'],['voiture','car'],['porte','door'],['fenêtre','window'],['soleil','sun'],['pain','bread'],['lait','milk'],['rouge','red'],['bleu','blue']],IR=[['go','went','gone'],['see','saw','seen'],['buy','bought','bought'],['eat','ate','eaten'],['take','took','taken'],['make','made','made'],['write','wrote','written'],['drink','drank','drunk'],['give','gave','given'],['come','came','come'],['speak','spoke','spoken'],['drive','drove','driven']];
const GEN={
ma:[[1,()=>{const a=ri(2,9),b=ri(2,9),c=ri(1,9);return GT('ma','Nombres et calculs',1,`Calcule ${a} × ${b} + ${c}.`,a*b+c,`${a} × ${b} = ${a*b}, puis on ajoute ${c} : ${a*b+c}.`)}],
[1,()=>{const p=pk([10,20,25,50]),N=pk([40,80,120,200,300]);return GT('ma','Pourcentages',1,`Calcule ${p} % de ${N}.`,N*p/100,`${N} × ${p} / 100 = ${N*p/100}.`)}],
[1,()=>{const k=ri(2,6),u=ri(2,9),n=ri(k+1,k+6);return GT('ma','Proportionnalité',1,`${k} objets coûtent ${k*u} €. Combien coûtent ${n} objets, en € ?`,n*u,`Un objet coûte ${u} €, donc ${n} × ${u} = ${n*u} €.`)}],
[2,()=>{const a=ri(2,6),x=ri(-5,9),b=ri(1,9)*pk([1,-1]),c=a*x+b;return GT('ma','Équations',2,`Résous ${a}x ${sg(b)} ${Math.abs(b)} = ${c}. Que vaut x ?`,x,`${a}x = ${c} ${b<0?'+':'−'} ${Math.abs(b)} = ${a*x}, donc x = ${x}.`)}],
[2,()=>{const t=pk(TRI);return GT('ma','Théorème de Pythagore',2,`Dans un triangle rectangle, les côtés de l’angle droit mesurent ${t[0]} cm et ${t[1]} cm. Quelle est la longueur de l’hypoténuse, en cm ?`,t[2],`${t[0]}² + ${t[1]}² = ${t[0]**2+t[1]**2}, donc l’hypoténuse mesure ${t[2]} cm.`)}],
[2,()=>{const m=ri(10,20),d=[ri(-3,3),ri(-3,3),ri(-3,3)];d.push(-(d[0]+d[1]+d[2]));const v=d.map(x=>m+x);return GT('ma','Statistiques',2,`Quelle est la moyenne de ${v.join(' ; ')} ?`,m,`(${v.join(' + ')}) ÷ 4 = ${m*4} ÷ 4 = ${m}.`)}],
[2,()=>{const N=pk([40,60,80,120]),p=pk([10,20,25]);return GT('ma','Pourcentages',2,`Un article coûte ${N} €. Après une réduction de ${p} %, quel est son prix, en € ?`,N*(100-p)/100,`${N} × ${(100-p)/100} = ${N*(100-p)/100} €.`)}],
[2,()=>{const a=ri(2,6);return GT('ma','Calcul littéral',2,`Dans le développement de (x + ${a})², quel est le coefficient de x ?`,2*a,`(x + ${a})² = x² + 2 × ${a} × x + ${a*a} : le coefficient de x est ${2*a}.`)}],
[3,()=>{const t=pk(TRI),i=ri(0,1);return GT('ma','Théorème de Pythagore',3,`Triangle rectangle : l’hypoténuse mesure ${t[2]} cm et un côté de l’angle droit ${t[i]} cm. Quelle est la longueur de l’autre côté, en cm ?`,t[1-i],`${t[2]}² − ${t[i]}² = ${t[2]**2-t[i]**2}, donc l’autre côté mesure ${t[1-i]} cm.`)}],
[3,()=>{let x,a,b,c,d;do{x=ri(-4,8);a=ri(3,7);c=ri(1,a-1);b=ri(1,8)*pk([1,-1]);d=(a-c)*x+b}while(!d);return GT('ma','Équations',3,`Résous ${a}x ${sg(b)} ${Math.abs(b)} = ${c}x ${sg(d)} ${Math.abs(d)}.`,x,`On regroupe : ${a-c}x = ${d} ${b<0?'+':'−'} ${Math.abs(b)} = ${d-b}, donc x = ${x}.`)}]],
pc:[[1,()=>{const v=ri(2,9)*10,t=ri(2,5);return GT('pc','Mouvement',1,`Un véhicule parcourt ${v*t} km en ${t} h à vitesse constante. Quelle est sa vitesse, en km/h ?`,v,`v = d / t = ${v*t} / ${t} = ${v} km/h.`)}],
[2,()=>{const R=ri(2,9)*10,I=ri(2,5);return GT('pc','Électricité',2,`Une résistance de ${R} Ω est traversée par un courant de ${I} A. Quelle est la tension à ses bornes, en V ?`,R*I,`U = R × I = ${R} × ${I} = ${R*I} V.`)}],
[2,()=>{const U=pk([6,12,24]),I=ri(2,5);return GT('pc','Électricité',2,`Un appareil fonctionne sous ${U} V avec un courant de ${I} A. Quelle est sa puissance, en W ?`,U*I,`P = U × I = ${U} × ${I} = ${U*I} W.`)}],
[3,()=>{const P=pk([50,100,200]),t=ri(2,6);return GT('pc','Énergie',3,`Un appareil de ${P} W fonctionne ${t} h. Quelle énergie consomme-t-il, en Wh ?`,P*t,`E = P × t = ${P} × ${t} = ${P*t} Wh.`)}],
[3,()=>{const R=pk([10,20,40]),I=ri(2,5);return GT('pc','Électricité',3,`Aux bornes d’une résistance de ${R} Ω, la tension est de ${R*I} V. Quelle est l’intensité, en A ?`,I,`I = U / R = ${R*I} / ${R} = ${I} A.`)}]],
te:[[1,()=>{const a=ri(2,9),b=ri(2,9);return GT('te','Programmation',1,`On exécute : x ← ${a} ; x ← x + ${b} ; afficher x. Qu’affiche-t-on ?`,a+b,`x vaut ${a}, puis ${a} + ${b} = ${a+b}.`)}],
[2,()=>{const a=ri(2,6),b=ri(2,6);return GT('te','Programmation',2,`On exécute : x ← ${a} ; x ← x × ${b} ; afficher x. Qu’affiche-t-on ?`,a*b,`x vaut ${a}, puis ${a} × ${b} = ${a*b}.`)}],
[3,()=>{const n=ri(3,6),k=ri(2,5);return GT('te','Programmation',3,`On exécute : s ← 0 ; répéter ${n} fois : s ← s + ${k}. Que vaut s à la fin ?`,n*k,`On ajoute ${k} à chaque tour, ${n} fois : ${n} × ${k} = ${n*k}.`)}]],
fr:[[1,()=>conj(1,VE,1)],[2,()=>conj(2,VI,2)],
[3,()=>{const v=pk(PE),j=pk(SJ);return GT('fr','Accords',3,`Complète : « ${j[0]} ${j[1]} ___ (${v[0]}). »`,v[1]+j[2],`Avec l’auxiliaire être, le participe passé s’accorde avec le sujet : ${v[1]+j[2]}.`)}]],
hi:[[1,()=>hist(1)],[2,()=>hist(2)],[3,()=>hist(3)]],
ge:[[2,()=>{const o=pk(OM);return GC('ge','Territoires ultramarins',2,`Quel est le statut de ${o[0]} ?`,['DROM (département et région d’outre-mer)','COM (collectivité d’outre-mer)','Région de métropole','État indépendant'],o[1],o[1]?'Les collectivités d’outre-mer (COM) ont un statut particulier.':'Les DROM sont la Guadeloupe, la Martinique, la Guyane, La Réunion et Mayotte.')}]],
an:[[1,()=>{const w=pk(AV);return GT('an','Vocabulaire',1,`Comment dit-on « ${w[0]} » en anglais ?`,w[1],`« ${w[0]} » se dit “${w[1]}”.`)}],
[2,()=>{const v=pk(IR);return GT('an','Verbes irréguliers',2,`Past simple of “${v[0]}” : ___`,v[1],`${v[0]} – ${v[1]} – ${v[2]}.`)}],
[3,()=>{const v=pk(IR);return GT('an','Verbes irréguliers',3,`Past participle of “${v[0]}” : ___`,v[2],`${v[0]} – ${v[1]} – ${v[2]}.`)}]]};

GEN.ma.push(
[1,()=>{const u=pk([['m','cm',100],['km','m',1000],['kg','g',1000],['L','mL',1000]]),v=pk([2,3.5,4.5,6,0.5]);return GT('ma','Nombres et calculs',1,`Convertis ${cm(v)} ${u[0]} en ${u[1]}.`,v*u[2],`1 ${u[0]} = ${u[2]} ${u[1]}, donc ${cm(v)} × ${u[2]} = ${v*u[2]} ${u[1]}.`)}],
[1,()=>{const L=ri(3,12),l=ri(2,L-1);return GT('ma','Géométrie',1,`Un rectangle mesure ${L} cm sur ${l} cm. Quel est son périmètre, en cm ?`,2*(L+l),`P = 2 × (L + l) = 2 × (${L} + ${l}) = ${2*(L+l)} cm.`)}],
[1,()=>{const L=ri(3,12),l=ri(2,L-1);return GT('ma','Géométrie',1,`Un rectangle mesure ${L} cm sur ${l} cm. Quelle est son aire, en cm² ?`,L*l,`A = L × l = ${L} × ${l} = ${L*l} cm².`)}],
[2,()=>{const a=ri(2,9),b=ri(2,9),c=ri(2,9);return GT('ma','Nombres et calculs',2,`Calcule ${a} + ${b} × ${c}.`,a+b*c,`La multiplication est prioritaire : ${b} × ${c} = ${b*c}, puis ${a} + ${b*c} = ${a+b*c}.`)}],
[2,()=>{const b=2*ri(2,8),h=ri(2,9);return GT('ma','Géométrie',2,`Un triangle a une base de ${b} cm et une hauteur de ${h} cm. Quelle est son aire, en cm² ?`,b*h/2,`A = base × hauteur / 2 = ${b} × ${h} / 2 = ${b*h/2} cm².`)}],
[2,()=>{const L=ri(2,6),l=ri(2,5),h=ri(2,5);return GT('ma','Géométrie',2,`Un pavé droit mesure ${L} cm, ${l} cm et ${h} cm. Quel est son volume, en cm³ ?`,L*l*h,`V = L × l × h = ${L} × ${l} × ${h} = ${L*l*h} cm³.`)}],
[2,()=>{const a=ri(2,9),b=ri(2,9);return ri(0,1)?GT('ma','Nombres et calculs',2,`Calcule : ${a} − (−${b}).`,a+b,`Soustraire un nombre négatif revient à additionner son opposé : ${a} + ${b} = ${a+b}.`):GT('ma','Nombres et calculs',2,`Calcule : (−${a}) + ${b}.`,b-a,`Signes différents : on soustrait les distances à zéro (${b} − ${a}) et on garde le signe du plus éloigné : ${ng(b-a)}.`)}],
[2,()=>{const b=pk([2,3,4,5,10]),n=pk([2,3,4]);return GT('ma','Puissances',2,`Calcule ${b}${sup(n)}.`,b**n,`${b}${sup(n)} = ${Array(n).fill(b).join(' × ')} = ${b**n}.`)}],
[2,()=>{const a=ri(2,6),b=ri(1,9)*pk([1,-1]),x0=ri(-3,6),t=ri(0,1),c=a*x0+b+(t?0:pk([-2,-1,1,2]));return GV('ma','Équations',2,`x = ${ng(x0)} est solution de l’équation ${a}x ${sg(b)} ${Math.abs(b)} = ${ng(c)}.`,!!t,`On remplace x : ${a} × ${ng(x0)} ${sg(b)} ${Math.abs(b)} = ${ng(a*x0+b)}, ${t?'ce qui est bien égal à '+ng(c):'et non '+ng(c)}.`)}],
[2,()=>{const v=shuf([...Array(20).keys()].map(i=>i+1)).slice(0,5),r=v.slice().sort((a,b)=>a-b);return GT('ma','Statistiques',2,`Quelle est la médiane de la série ${v.join(' ; ')} ?`,r[2],`On range les valeurs : ${r.join(' ; ')}. La valeur centrale est ${r[2]}.`)}],
[2,()=>{const c=pk([['un nombre pair',[2,4,6]],['un nombre supérieur à 4',[5,6]],['un multiple de 3',[3,6]],['un nombre inférieur à 3',[1,2]],['le nombre 6',[6]]]),n=c[1].length;return GT('ma','Probabilités',2,`On lance un dé équilibré à 6 faces. Quelle est la probabilité d’obtenir ${c[0]} ? (réponse sous forme de fraction)`,[fr(n,6),n+'/6'],`${n} issue${n>1?'s':''} favorable${n>1?'s':''} sur 6 possibles : ${n}/6 = ${fr(n,6)}.`)}],
[2,()=>{const r=ri(2,7),b=ri(2,7),n=r+b;return GT('ma','Probabilités',2,`Un sac contient ${r} boules rouges et ${b} boules bleues. Quelle est la probabilité de tirer une boule bleue ? (fraction)`,[fr(b,n),b+'/'+n],`${b} issues favorables sur ${n} possibles : ${b}/${n}${fr(b,n)!==b+'/'+n?' = '+fr(b,n):''}.`)}],
[2,()=>{const t=pk([[1,2,1,3],[1,2,1,4],[1,3,1,6],[2,3,1,6],[3,4,1,2],[1,4,1,6],[1,2,2,3],[3,4,1,6]]),n=t[0]*t[3]+t[2]*t[1],m=t[1]*t[3];return GT('ma','Fractions',2,`Calcule ${t[0]}/${t[1]} + ${t[2]}/${t[3]} et donne la fraction simplifiée.`,fr(n,m),`Dénominateur commun ${m} : ${t[0]*t[3]}/${m} + ${t[2]*t[1]}/${m} = ${n}/${m} = ${fr(n,m)}.`)}],
[2,()=>{const t=pk([[2,3,3,4],[3,5,5,6],[1,2,4,5],[2,5,5,8],[3,4,2,9]]);return GT('ma','Fractions',2,`Calcule ${t[0]}/${t[1]} × ${t[2]}/${t[3]} et donne la fraction simplifiée.`,fr(t[0]*t[2],t[1]*t[3]),`On multiplie : ${t[0]*t[2]}/${t[1]*t[3]} = ${fr(t[0]*t[2],t[1]*t[3])}.`)}],
[2,()=>{const a=ri(2,5)*pk([1,-1]),b=ri(1,9)*pk([1,-1]),k=ri(-3,6);return GT('ma','Fonctions',2,`Soit f(x) = ${ng(a)}x ${sg(b)} ${Math.abs(b)}. Calcule f(${ng(k)}).`,a*k+b,`f(${ng(k)}) = ${ng(a)} × ${ng(k)} ${sg(b)} ${Math.abs(b)} = ${ng(a*k+b)}.`)}],
[3,()=>{const a=ri(2,5),b=ri(1,9)*pk([1,-1]),x0=ri(-3,6),y=a*x0+b;return GT('ma','Fonctions',3,`Soit f(x) = ${a}x ${sg(b)} ${Math.abs(b)}. Quel est l’antécédent de ${ng(y)} par f ?`,x0,`On résout ${a}x ${sg(b)} ${Math.abs(b)} = ${ng(y)} : ${a}x = ${ng(y-b)}, donc x = ${ng(x0)}.`)}],
[3,()=>{const t=pk(TRI),k=pk([1,2]),u=t.map(x=>x*k),ok=ri(0,1),c=u[2]+(ok?0:pk([-1,1]));return GV('ma','Théorème de Pythagore',3,`Un triangle a pour côtés ${u[0]} cm, ${u[1]} cm et ${c} cm : il est rectangle.`,!!ok,`On compare ${c}² = ${c*c} et ${u[0]}² + ${u[1]}² = ${u[0]**2+u[1]**2}. ${ok?'Ils sont égaux : d’après la réciproque, le triangle est rectangle.':'Ils sont différents : le triangle n’est pas rectangle.'}`)}],
[3,()=>{const t=pk([[3,4,5],[6,8,10],[9,12,15]]),r=pk([['sin','opposé','hypoténuse',0,2],['cos','adjacent','hypoténuse',1,2],['tan','opposé','adjacent',0,1]]),n=t[r[3]],d=t[r[4]],v=n/d;return GT('ma','Trigonométrie',3,`Dans un triangle rectangle, le côté ${r[1]} à l’angle A mesure ${n} cm et le côté ${r[2]} mesure ${d} cm. Que vaut ${r[0]}(A) ? (décimal)`,[String(v),fr(n,d)],`${r[0]}(A) = ${r[1]} / ${r[2]} = ${n}/${d} = ${cm(v)}.`)}],
[3,()=>{const am=ri(2,5),ab=am*ri(2,4),an=ri(2,6),ac=an*ab/am;return GT('ma','Théorème de Thalès',3,`Dans le triangle ABC, M est sur [AB], N est sur [AC] et (MN) est parallèle à (BC). AM = ${am}, AB = ${ab}, AN = ${an}. Que vaut AC ?`,ac,`AM/AB = AN/AC donc ${am}/${ab} = ${an}/AC et AC = ${an} × ${ab} ÷ ${am} = ${ac}.`)}],
[3,()=>{const i=pk([40,80,120,200]),p=pk([10,25,50]),f=i*(100+p)/100;return GT('ma','Pourcentages',3,`Un prix passe de ${i} € à ${f} €. Quel est le pourcentage d’augmentation ? (nombre, sans le signe %)`,p,`(${f} − ${i}) ÷ ${i} × 100 = ${f-i} ÷ ${i} × 100 = ${p} %.`)}],
[3,()=>{const m=pk([1.2,2.5,3.6,4.8,7.5]),k=pk([-4,-3,-2,3,4,5]),good=`${cm(m)} × 10${sup(k)}`,w=[`${cm(m*10)} × 10${sup(k-1)}`,`${cm(m)} × 10${sup(k+1)}`,`${cm(m)} × 10${sup(-k)}`];return GC('ma','Puissances',3,`Quelle est l’écriture scientifique de ${dec(m*10,k-1)} ?`,[good,...w],0,`On écrit a × 10^n avec 1 ≤ a < 10 : ${dec(m*10,k-1)} = ${good}.`)}]);
GEN.pc.push(
[2,()=>{const t=pk([[18,5],[36,10],[54,15],[72,20],[90,25],[108,30]]);return ri(0,1)?GT('pc','Mouvement',2,`Convertis ${t[0]} km/h en m/s.`,t[1],`On divise par 3,6 : ${t[0]} ÷ 3,6 = ${t[1]} m/s.`):GT('pc','Mouvement',2,`Convertis ${t[1]} m/s en km/h.`,t[0],`On multiplie par 3,6 : ${t[1]} × 3,6 = ${t[0]} km/h.`)}],
[2,()=>{const R=ri(2,9)*10,I=ri(2,5);return GT('pc','Électricité',2,`Aux bornes d’un conducteur ohmique, la tension est de ${R*I} V et l’intensité de ${I} A. Quelle est sa résistance, en Ω ?`,R,`R = U ÷ I = ${R*I} ÷ ${I} = ${R} Ω.`)}],
[2,()=>{const r=pk([2,3,5,7,8]),V=pk([10,20,30,40]);return GT('pc','États de la matière',2,`Un objet de ${r*V} g occupe un volume de ${V} cm³. Quelle est sa masse volumique, en g/cm³ ?`,r,`ρ = m ÷ V = ${r*V} ÷ ${V} = ${r} g/cm³.`)}],
[2,()=>{const P=ri(1,4),t=ri(2,6);return GT('pc','Énergie',2,`Un appareil de ${P} kW fonctionne ${t} h. Quelle énergie consomme-t-il, en kWh ?`,P*t,`E = P × t = ${P} × ${t} = ${P*t} kWh.`)}],
[3,()=>{const P=ri(1,3),t=pk([2,5,10]),c=P*t*2/10;return GT('pc','Énergie',3,`Un appareil de ${P} kW fonctionne ${t} h. Le kWh coûte 0,20 €. Quel est le coût, en € ?`,[String(c),cm(c)],`E = ${P} × ${t} = ${P*t} kWh ; coût = ${P*t} × 0,20 = ${cm(c)} €.`)}],
[2,()=>{const m=pk([['H₂O',3],['CO₂',3],['O₂',2],['N₂',2],['CH₄',5],['NH₃',4]]);return GT('pc','Chimie',2,`Combien d’atomes contient une molécule de ${m[0]} ?`,m[1],`On additionne les indices de la formule ${m[0]} : ${m[1]} atomes.`)}],
[1,()=>{const p=ri(1,14);return GC('pc','Chimie',1,`Une solution a un pH de ${p}. Elle est :`,['acide','neutre','basique','impossible à dire'],p<7?0:p===7?1:2,'pH < 7 : acide ; pH = 7 : neutre ; pH > 7 : basique.')}],
[1,()=>{const c=pk([['fusion','solide','liquide'],['solidification','liquide','solide'],['vaporisation','liquide','gaz'],['liquéfaction','gaz','liquide'],['sublimation','solide','gaz']]);return GC('pc','États de la matière',1,`Comment s’appelle le passage de l’état ${c[1]} à l’état ${c[2]} ?`,op(c[0],['fusion','solidification','vaporisation','liquéfaction','sublimation']),0,`${c[1]} → ${c[2]} : ${c[0]}.`)}],
[3,()=>{const e=pk([['H₂ + O₂ → H₂O','2 H₂ + O₂ → 2 H₂O','H₂O',2],['CH₄ + O₂ → CO₂ + H₂O','CH₄ + 2 O₂ → CO₂ + 2 H₂O','O₂',2],['Mg + O₂ → MgO','2 Mg + O₂ → 2 MgO','MgO',2],['Fe + O₂ → Fe₂O₃','4 Fe + 3 O₂ → 2 Fe₂O₃','O₂',3]]);return GT('pc','Chimie',3,`On équilibre l’équation ${e[0]}. Quel est le coefficient devant ${e[2]} ?`,e[3],`Équation équilibrée : ${e[1]}. Le coefficient devant ${e[2]} est ${e[3]}.`)}]);
GEN.te.push(
[1,()=>{const c=pk([['une photorésistance',0],['un capteur de température',0],['un capteur de présence',0],['un moteur',1],['une LED',1],['une électrovanne',1]]);return GC('te','Chaîne d’information',1,`Dans un système automatisé, ${c[0]} est plutôt :`,['un capteur','un actionneur','une source d’énergie','un programme'],c[1],c[1]?'Un actionneur réalise une action.':'Un capteur détecte une information.')}],
[2,()=>{const c=pk([['une pile','Alimenter'],['un interrupteur','Distribuer'],['un moteur électrique','Convertir'],['un engrenage','Transmettre'],['un panneau solaire','Alimenter'],['un relais','Distribuer']]);return GC('te','Chaîne d’énergie',2,`Dans une chaîne d’énergie, ${c[0]} assure la fonction :`,op(c[1],['Alimenter','Distribuer','Convertir','Transmettre']),0,`${cap(c[0])} : ${c[1].toLowerCase()} (alimenter → distribuer → convertir → transmettre).`)}],
[2,()=>{const c=pk([['un capteur','Acquérir'],['une photorésistance','Acquérir'],['une carte programmable','Traiter'],['une LED','Communiquer'],['un écran','Communiquer']]);return GC('te','Chaîne d’information',2,`Dans une chaîne d’information, ${c[0]} assure la fonction :`,op(c[1],['Acquérir','Traiter','Communiquer','Alimenter']),0,`${cap(c[0])} : ${c[1].toLowerCase()} (acquérir → traiter → communiquer).`)}],
[2,()=>{const th=pk([20,25,30]),T=th+pk([-6,-4,-2,-1,1,2,4,6]);return GV('te','Programmation',2,`Programme : SI température > ${th} °C ALORS allumer le ventilateur. La température mesurée est ${T} °C : le ventilateur est allumé.`,T>th,`${T} ${T>th?'>':'≤'} ${th} : la condition est ${T>th?'vraie':'fausse'}, donc le ventilateur ${T>th?'s’allume':'reste éteint'}.`)}],
[2,()=>{const a=ri(8,20),b=ri(2,7);return GT('te','Programmation',2,`On exécute : x ← ${a} ; x ← x − ${b} ; afficher x. Qu’affiche-t-on ?`,a-b,`x vaut ${a}, puis ${a} − ${b} = ${a-b}.`)}],
[3,()=>{const n=ri(3,6);return GT('te','Programmation',3,`On exécute : s ← 0 ; i ← 1 ; tant que i ≤ ${n} : s ← s + i ; i ← i + 1. Que vaut s à la fin ?`,n*(n+1)/2,`On additionne 1 + 2 + … + ${n} = ${n*(n+1)/2}.`)}],
[1,()=>{const c=pk([['l’acier','un métal'],['le polyéthylène','un plastique'],['le verre','une céramique ou un verre'],['le béton armé','un composite']]);return GC('te','Matériaux',1,`${cap(c[0])} appartient à la famille des matériaux suivante :`,op(c[1],['un métal','un plastique','une céramique ou un verre','un composite']),0,`${cap(c[0])} est ${c[1]}.`)}]);
const HOM=[['Il ___ un chien.','a','à'],['Nous allons ___ l’école.','à','a'],['Elle ___ mangé une pomme.','a','à'],['Je pense ___ toi.','à','a'],['Il est arrivé ___ huit heures.','à','a'],['Il ___ arrivé hier.','est','et'],['Elle chante ___ elle danse.','et','est'],['Le ciel ___ bleu.','est','et'],['Paul ___ Marie sont amis.','et','est'],['Ils ___ en retard.','sont','son'],['Il range ___ cartable.','son','sont'],['Ses amis ___ gentils.','sont','son'],['Elle prend ___ manteau.','son','sont'],['Ils ___ gagné le match.','ont','on'],['Elles ___ de la chance.','ont','on'],['Demain, ___ ira au cinéma.','on','ont'],['Veux-tu du thé ___ du café ?','ou','où'],['___ habites-tu ?','où','ou']],HR={'a/à':'Test : on peut remplacer « a » par « avait ».','est/et':'Test : « est » peut devenir « était » ; « et » peut devenir « et puis ».','son/sont':'Test : « son » peut devenir « mon » ; « sont » peut devenir « étaient ».','on/ont':'Test : « ont » peut devenir « avaient ».','où/ou':'Test : « ou » peut devenir « ou bien ».'};
const NAT=[['Le chat dort sur le canapé.','le','déterminant'],['Le chat dort sur le canapé.','chat','nom'],['Le chat dort sur le canapé.','dort','verbe'],['Le chat dort sur le canapé.','sur','préposition'],['Elle chante très bien.','très','adverbe'],['Il est rapide.','rapide','adjectif'],['Il le regarde.','le','pronom'],['Il pleut mais il sort.','mais','conjonction de coordination'],['Il lit des livres passionnants.','passionnants','adjectif'],['Nous partons demain.','demain','adverbe']];
const FON=[['Il lit un roman.','un roman','COD'],['Elle parle à Paul.','à Paul','COI'],['Le chat dort dans le salon.','dans le salon','complément circonstanciel de lieu'],['Il semble heureux.','heureux','attribut du sujet'],['La porte de la maison est ouverte.','de la maison','complément du nom'],['Elle porte une robe rouge.','rouge','épithète'],['Les enfants jouent.','Les enfants','sujet']];
const FIGU=[['Fort comme un lion','comparaison'],['Cette femme est un soleil','métaphore'],['Le vent gémit','personnification'],['Je meurs de faim','hyperbole'],['Je vis, je meurs','antithèse'],['Une obscure clarté','oxymore'],['Il nous a quittés','euphémisme'],['Ce n’est pas mauvais','litote']];
const AJ=[['petit','petit'],['grand','grand'],['joli','joli'],['vert','vert'],['noir','noir']],NF=[['fleurs','f'],['maisons','f'],['rues','f'],['livres','m'],['jardins','m'],['arbres','m']];
const elis=(p,v)=>p==='je'&&/^[aeiouhéè]/.test(v)?'j’':p+' ';
GEN.fr.push(
[1,()=>{const h=pk(HOM);return GC('fr','Orthographe',1,`Choisis le bon mot : « ${h[0]} »`,[h[1],h[2]],0,HR[[h[1],h[2]].sort().join('/')]||'')}],
[1,()=>{const n=pk(NAT);return GC('fr','Classes grammaticales',1,`Dans « ${n[0]} », quelle est la nature du mot « ${n[1]} » ?`,op(n[2],['nom','verbe','adjectif','adverbe','préposition','déterminant','pronom','conjonction de coordination']),0,`« ${n[1]} » est ${/^[aeiouéè]/.test(n[2])?'un ':'un '}${n[2]}.`)}],
[1,()=>{const n=pk(NF),a=pk(AJ);return GT('fr','Accords',1,`Accorde l’adjectif : « des ${n[0]} ___ (${a[0]}) »`,a[1]+(n[1]==='f'?'es':'s'),`L’adjectif s’accorde en genre et en nombre avec le nom « ${n[0]} » (${n[1]==='f'?'féminin':'masculin'} pluriel) : ${a[1]+(n[1]==='f'?'es':'s')}.`)}],
[2,()=>{const f=pk(FON);return GC('fr','Fonctions grammaticales',2,`Dans « ${f[0]} », quelle est la fonction de « ${f[1]} » ?`,op(f[2],['sujet','COD','COI','attribut du sujet','épithète','complément du nom','complément circonstanciel de lieu']),0,`« ${f[1]} » est ${f[2]}.`)}],
[2,()=>{const v=pk(VE),p=pk([['je','ais'],['tu','ais'],['il','ait'],['nous','ions'],['vous','iez'],['ils','aient']]);return GT('fr','Conjugaison',2,`Conjugue « ${v} » à l’imparfait : ${elis(p[0],v)}___`,v.slice(0,-2)+p[1],`Imparfait : radical + ${p[1]} → ${elis(p[0],v)}${v.slice(0,-2)+p[1]}.`)}],
[2,()=>{const v=pk(VE.concat(VI)),p=pk([['je','ai'],['tu','as'],['il','a'],['nous','ons'],['vous','ez'],['ils','ont']]);return GT('fr','Conjugaison',2,`Conjugue « ${v} » au futur simple : ${elis(p[0],v)}___`,v+p[1],`Futur simple : infinitif + ${p[1]} → ${elis(p[0],v)}${v+p[1]}.`)}],
[2,()=>{const e=ri(0,1),v=pk(e?VI:VE),a=pk(['j’ai','tu as','il a','nous avons','vous avez','ils ont']);return GT('fr','Conjugaison',2,`Complète au passé composé : « ${a} ___ (${v}) »`,v.slice(0,-2)+(e?'i':'é'),`Passé composé : auxiliaire avoir + participe passé : ${v.slice(0,-2)+(e?'i':'é')}.`)}],
[3,()=>{const f=pk(FIGU);return GC('fr','Figures de style',3,`Quelle figure de style est employée dans « ${f[0]} » ?`,op(f[1],FIGU.map(x=>x[1])),0,`« ${f[0]} » : ${f[1]}.`)}]);
const PERS=[['Philippe Pétain','le régime de Vichy'],['Charles de Gaulle','l’appel du 18 juin 1940'],['Staline','la collectivisation forcée et la Grande Terreur en URSS'],['Hitler','l’arrivée au pouvoir des nazis en 1933'],['Mussolini','le fascisme en Italie'],['Robert Schuman','la proposition du 9 mai 1950 sur le charbon et l’acier'],['Mikhaïl Gorbatchev','les réformes engagées en URSS à partir de 1985']];
const DHI=[['la décolonisation','le processus par lequel une colonie devient indépendante'],['la Shoah','le génocide des Juifs d’Europe par l’Allemagne nazie et ses collaborateurs'],['un régime totalitaire','un régime qui cherche à contrôler toute la société'],['une guerre totale','une guerre où les États mobilisent les hommes, l’économie, les sciences et les civils'],['la SDN','la Société des Nations, créée en 1919 pour préserver la paix']];
const evL=L=>EV.filter(x=>x[2]<=L);
GEN.hi.push(
[1,()=>{const e=pk(EV.filter(x=>x[2]===1)),o=shuf(EV.filter(x=>x[1]!==e[1])).slice(0,3).map(x=>x[0]);return GC('hi','Repères chronologiques',1,`Quel événement a lieu en ${e[1]} ?`,[e[0],...o].map(cap),0,`${cap(e[0])} : ${e[1]}.`)}],
[2,()=>{const e=pk(EV.filter(x=>x[2]===2)),o=shuf(EV.filter(x=>x[1]!==e[1])).slice(0,3).map(x=>x[0]);return GC('hi','Repères chronologiques',2,`Quel événement a lieu en ${e[1]} ?`,[e[0],...o].map(cap),0,`${cap(e[0])} : ${e[1]}.`)}],
[2,()=>{const e=pk(evL(2)),t=ri(0,1),y=t?e[1]:pk(EV.filter(x=>x[1]!==e[1]))[1];return GV('hi','Repères chronologiques',2,`Repère proposé : ${e[0]} → ${y}.`,!!t,`${cap(e[0])} : ${e[1]}.`)}],
[3,()=>{const e=pk(EV),t=ri(0,1),y=t?e[1]:pk(EV.filter(x=>x[1]!==e[1]))[1];return GV('hi','Repères chronologiques',3,`Repère proposé : ${e[0]} → ${y}.`,!!t,`${cap(e[0])} : ${e[1]}.`)}],
[2,()=>{const a=shuf(evL(2)).slice(0,3),old=ri(0,1),b=a.slice().sort((x,y)=>old?x[1]-y[1]:y[1]-x[1])[0];return GC('hi','Repères chronologiques',2,`Parmi ces événements, lequel est le ${old?'plus ancien':'plus récent'} ?`,a.map(x=>cap(x[0])),a.indexOf(b),`${a.map(x=>cap(x[0])+' ('+x[1]+')').join(' ; ')}.`)}],
[3,()=>{const p=pk(PERS);return GC('hi','Repères chronologiques',3,`Quel personnage est associé à : ${p[1]} ?`,op(p[0],PERS.map(x=>x[0])),0,`${p[0]} : ${p[1]}.`)}],
[3,()=>{const d=pk(DHI);return GC('hi','Repères chronologiques',3,`Que désigne l’expression « ${d[0]} » ?`,op(d[1],DHI.map(x=>x[1])),0,`${cap(d[0])} = ${d[1]}.`)}]);
const OC=[['la Guadeloupe','Atlantique'],['la Martinique','Atlantique'],['la Guyane','Atlantique'],['Saint-Pierre-et-Miquelon','Atlantique'],['La Réunion','Indien'],['Mayotte','Indien'],['la Polynésie française','Pacifique'],['la Nouvelle-Calédonie','Pacifique'],['Wallis-et-Futuna','Pacifique']],CAP=[['la France','Paris'],['le Royaume-Uni','Londres'],['la Belgique','Bruxelles'],['l’Allemagne','Berlin'],['l’Espagne','Madrid'],['l’Italie','Rome'],['la Pologne','Varsovie']];
const DGE=[['l’urbanisation','l’augmentation de la part de la population vivant en ville'],['une métropole','une grande ville qui concentre habitants, emplois et pouvoirs'],['la métropolisation','la concentration des activités et des fonctions de commandement dans les métropoles'],['la périurbanisation','l’extension de la ville dans les espaces voisins, parfois avec des trajets longs'],['un flux','un déplacement de personnes, de biens ou d’informations'],['un hub','un lieu qui concentre puis redistribue des correspondances'],['l’accroissement naturel','la différence entre les naissances et les décès'],['le solde migratoire','la différence entre les arrivées et les départs'],['une firme transnationale','une entreprise qui organise sa production dans plusieurs pays']];
const UEI=[['Le Parlement européen','des députés élus par les citoyens'],['La Commission européenne','elle propose les textes et veille à appliquer les règles européennes'],['Le Conseil de l’UE','des ministres des États membres selon le sujet']];
GEN.ge.push(
[1,()=>{const o=pk(OC);return GC('ge','Territoires ultramarins',1,`Dans quel océan se situe ${o[0]} ?`,['l’océan Atlantique','l’océan Indien','l’océan Pacifique','l’océan Arctique'],['Atlantique','Indien','Pacifique'].indexOf(o[1]),`${cap(o[0])} se situe dans l’océan ${o[1]}.`)}],
[1,()=>{const c=pk(CAP);return GC('ge','Repères',1,`Quelle est la capitale de ${c[0]} ?`,op(c[1],CAP.map(x=>x[1])),0,`La capitale de ${c[0]} est ${c[1]}.`)}],
[2,()=>{const n=ri(600,900)*1000,d=ri(400,590)*1000;return GT('ge','Population',2,`Dans un pays, il y a eu ${n} naissances et ${d} décès en un an. Quel est l’accroissement naturel ?`,n-d,`Accroissement naturel = naissances − décès = ${n} − ${d} = ${n-d}.`)}],
[2,()=>{const a=ri(200,500)*1000,d=ri(100,190)*1000;return GT('ge','Population',2,`Un pays reçoit ${a} arrivants et voit partir ${d} habitants en un an. Quel est le solde migratoire ?`,a-d,`Solde migratoire = arrivées − départs = ${a} − ${d} = ${a-d}.`)}],
[2,()=>{const S=pk([100,200,500,1000]),d=pk([10,20,50,120]);return GT('ge','Population',2,`Un territoire de ${S} km² compte ${S*d} habitants. Quelle est sa densité, en hab./km² ?`,d,`Densité = population ÷ superficie = ${S*d} ÷ ${S} = ${d} hab./km².`)}],
[2,()=>{const u=pk(UEI);return GC('ge','Union européenne',2,`Quelle institution européenne correspond à : « ${u[1]} » ?`,UEI.map(x=>x[0]).concat(['La Banque centrale']),UEI.findIndex(x=>x===u),`${u[0]} : ${u[1]}.`)}],
[3,()=>{const d=pk(DGE);return GC('ge','Urbanisation',3,`Que désigne l’expression « ${d[0]} » ?`,op(d[1],DGE.map(x=>x[1])),0,`${cap(d[0])} : ${d[1]}.`)}]);
GEN.an.push(
[1,()=>{const x=pk([['I','am'],['You','are'],['He','is'],['She','is'],['It','is'],['We','are'],['They','are']]);return GT('an','Verbes',1,`Complète avec le verbe be au présent : “${x[0]} ___ happy.”`,x[1],`Avec “${x[0]}”, on utilise “${x[1]}”.`)}],
[2,()=>{const v=pk([['work','worked'],['play','played'],['watch','watched'],['live','lived'],['visit','visited'],['walk','walked']]);return GT('an','Past simple',2,`Past simple of “${v[0]}” : ___`,v[1],`Verbe régulier : base + -ed (seulement -d après un -e) : ${v[1]}.`)}],
[2,()=>{const x=pk([['___ May','in'],['___ Monday','on'],['___ 8 o’clock','at'],['___ 2026','in'],['___ winter','in'],['___ Friday evening','on'],['___ night','at']]);return GC('an','Grammaire',2,`Choisis la bonne préposition : “${x[0]}”`,['in','on','at','by'],['in','on','at'].indexOf(x[1]),`On dit “${x[0].replace('___',x[1])}”.`)}],
[3,()=>{const v=pk([['go','went','to school'],['see','saw','a film'],['buy','bought','a book'],['eat','ate','an apple'],['take','took','a photo']]);return GT('an','Past simple',3,`Mets à la forme négative : “She ${v[1]} ${v[2]}.”`,[`she didn’t ${v[0]} ${v[2]}`,`she did not ${v[0]} ${v[2]}`],`Négation : did not / didn’t + base verbale : She didn’t ${v[0]} ${v[2]}.`)}],
[3,()=>{const c=pk([['tall','taller'],['small','smaller'],['fast','faster'],['good','better'],['bad','worse'],['interesting','more interesting'],['expensive','more expensive']]);return GT('an','Grammaire',3,`Comparative of “${c[0]}” : ___`,c[1],`Comparatif de “${c[0]}” : ${c[1]}.`)}]);
const SCF=[['Les antibiotiques agissent contre les virus.',false,'Les antibiotiques agissent contre certaines bactéries, pas contre les virus.','Santé',1],['Un vaccin prépare le système immunitaire à reconnaître un agent pathogène.',true,'C’est le principe de la vaccination.','Santé',1],['Un chromosome contient de nombreux gènes.',true,'Un gène est une portion d’ADN ; un chromosome en contient beaucoup.','Génétique',1],['Un gène est la même chose qu’un chromosome.',false,'Un chromosome contient de nombreux gènes.','Génétique',1],['Les gamètes humains possèdent 46 chromosomes.',false,'Ils en possèdent 23.','Génétique',1],['Un séisme est provoqué par une rupture brutale de roches en profondeur.',true,'Les ondes sismiques se propagent ensuite.','Planète Terre',1],['L’épicentre est situé à la verticale du foyer.',true,'Le foyer est le lieu de la rupture ; l’épicentre est au-dessus, en surface.','Planète Terre',2],['Les mouvements des plaques lithosphériques expliquent une grande partie de la répartition des séismes et des volcans.',true,'Les limites de plaques sont des zones fréquentes de séismes et de volcanisme.','Planète Terre',2],['Les anticorps sont des antibiotiques.',false,'Les anticorps sont produits par le système immunitaire ; les antibiotiques traitent certaines bactéries.','Système immunitaire',2],['La peau et les muqueuses limitent l’entrée de nombreux microbes.',true,'Ce sont les premières barrières de l’organisme.','Système immunitaire',1],['Les lymphocytes B peuvent produire des anticorps.',true,'Les anticorps reconnaissent une cible précise.','Système immunitaire',2],['Un individu modifie volontairement ses gènes pour s’adapter à son environnement.',false,'L’évolution concerne les populations, sur plusieurs générations.','Évolution',2],['La sélection naturelle favorise le même caractère dans tous les milieux.',false,'L’avantage dépend de l’environnement.','Évolution',2],['Un réflexe est une réponse rapide et automatique.',true,'La moelle épinière peut participer à certains réflexes.','Système nerveux',1],['Les neurones sont spécialisés dans la transmission des messages nerveux.',true,'Au niveau d’une synapse, des neurotransmetteurs transmettent le message.','Système nerveux',1]];
const SCD=[['un allèle','une version d’un gène'],['un gène','une portion d’ADN qui participe à la réalisation d’un caractère'],['le phénotype','l’ensemble des caractères observables'],['le génotype','les versions de gènes (allèles) portées par un individu'],['une mutation','une modification de l’ADN'],['l’épicentre','le point de la surface situé à la verticale du foyer'],['un aléa','un phénomène potentiellement dangereux'],['la phagocytose','le fait que certaines cellules englobent et digèrent des microbes'],['un neurotransmetteur','une molécule qui permet la transmission du message nerveux au niveau d’une synapse']];
const vfq=(s,F,L)=>{const f=pk(F.filter(x=>x[4]===L));return GV(s,f[3],L,f[0],f[1],f[2])};
GEN.sc=[[1,()=>{const c=pk([['une cellule du corps humain',46],['un gamète humain',23]]);return GT('sc','Génétique',1,`Combien de chromosomes possède généralement ${c[0]} ?`,c[1],`${cap(c[0])} : ${c[1]} chromosomes (23 paires dans les cellules du corps, 23 chromosomes dans un gamète).`)}],
[1,()=>vfq('sc',SCF,1)],[2,()=>vfq('sc',SCF,2)],
[2,()=>{const d=pk(SCD),n=Q.filter(q=>q[1]==='sc')?d[0]:d[0];return GC('sc','Génétique',2,`Que désigne l’expression « ${d[0]} » ?`,op(d[1],SCD.map(x=>x[1])),0,`${cap(d[0])} : ${d[1]}.`)}]];
const EMF=[['La laïcité interdit de croire.',false,'La laïcité garantit la liberté de conscience : croire, ne pas croire ou changer de conviction.','Laïcité',1],['L’État est neutre à l’égard des religions.',true,'Les services publics sont neutres.','Laïcité',1],['On peut voter en France à partir de 16 ans.',false,'On peut voter à 18 ans, sous conditions.','Citoyenneté',1],['Le Parlement est composé de l’Assemblée nationale et du Sénat.',true,'Il discute et vote les lois.','Institutions',1],['Le président de la République est le chef de l’État.',true,'Il exerce les compétences prévues par la Constitution.','Institutions',1],['Payer les impôts dus est un devoir du citoyen.',true,'Les impôts financent les services publics.','Droits et devoirs',1],['La devise de la République est « Liberté, Égalité, Fraternité ».',true,'C’est la devise républicaine.','Valeurs de la République',1],['Une association peut être créée dans le cadre de la loi.',true,'La liberté d’association est une liberté collective.','Libertés',1],['La liberté d’expression autorise à menacer ou à diffamer.',false,'Elle s’exerce dans les limites fixées par la loi.','Libertés',2],['Le gouvernement est dirigé par le Premier ministre.',true,'Il conduit la politique de la Nation.','Institutions',2],['La loi du 9 décembre 1905 établit la séparation des Églises et de l’État.',true,'C’est un repère historique de la laïcité.','Laïcité',2],['Dans les écoles publiques, la loi interdit aux élèves les signes qui manifestent ostensiblement une appartenance religieuse.',true,'Les élèves restent libres d’avoir des convictions.','Laïcité',2],['La justice n’a pas besoin d’être indépendante du gouvernement.',false,'L’indépendance de la justice est un principe essentiel.','Institutions',2]];
const EMD=[['la liberté','pouvoir choisir et agir dans le respect de la loi et des autres'],['l’égalité','avoir les mêmes droits ; la loi s’applique à chacun'],['la fraternité','la solidarité, l’entraide et l’attention portée aux autres'],['la démocratie','un régime dans lequel le pouvoir vient du peuple'],['l’engagement','une action volontaire au service d’une cause ou d’un collectif'],['le pouvoir exécutif','gouverner et appliquer les lois'],['le pouvoir législatif','débattre et voter les lois'],['le pouvoir judiciaire','juger les litiges et sanctionner les infractions selon le droit']],EMP=[['Qui vote les lois ?','Le Parlement'],['Qui conduit la politique de la Nation ?','Le gouvernement'],['Qui est le chef de l’État ?','Le président de la République'],['Qui tranche les litiges ?','Les juridictions']],EDD=[['Être scolarisé','un droit'],['Respecter la loi','un devoir'],['Payer les impôts dus','un devoir'],['Exprimer une opinion sans menacer autrui','un droit'],['Respecter les règles de l’école','un devoir']];
GEN.em=[[1,()=>{const x=pk(EDD);return GC('em','Droits et devoirs',1,`« ${x[0]} » est :`,['un droit','un devoir','une valeur','un symbole'],['un droit','un devoir'].indexOf(x[1]),`${x[0]} : ${x[1]}.`)}],
[1,()=>vfq('em',EMF,1)],[2,()=>vfq('em',EMF,2)],
[2,()=>{const d=pk(EMD);return GC('em','Valeurs de la République',2,`Que désigne l’expression « ${d[0]} » ?`,op(d[1],EMD.map(x=>x[1])),0,`${cap(d[0])} : ${d[1]}.`)}],
[2,()=>{const x=pk(EMP);return GC('em','Institutions',2,x[0],op(x[1],EMP.map(y=>y[1])),0,`${x[0]} ${x[1]}.`)}]];
function genQ(k,L,i){const f=(GEN[k]||[]).map((e,j)=>[e,j]).filter(x=>x[0][0]===L);if(!f.length)return null;const e=i==null?pk(f):f.find(x=>x[1]===i);if(!e)return null;const q=e[0][1]();q[0]=`gen:${k}:${L}:${e[1]}`;return q}
const genIds=()=>Object.keys(GEN).flatMap(k=>GEN[k].map((e,j)=>`gen:${k}:${e[0]}:${j}`)),allIds=()=>Q.map(q=>q[0]).concat(genIds());
const isG=id=>id.startsWith('gen:'),sof=id=>isG(id)?id.split(':')[1]:(Q.find(q=>q[0]===id)||[])[1],lvOf=id=>isG(id)?+id.split(':')[2]:lvq(Q.find(q=>q[0]===id)||[id]);
const mkG=id=>{const[,k,L,j]=id.split(':');return genQ(k,+L,+j)};
const genAll=(sub,k)=>{const o=[],seen=new Set();for(let i=0;i<k;i++)genIds().filter(id=>!sub||sof(id)===sub).forEach(id=>{const q=mkG(id);if(q&&!seen.has(q[4])){seen.add(q[4]);o.push(q)}});return o};
const genWrong=()=>genIds().filter(id=>stat(id).w).map(mkG),genDue=sub=>genIds().filter(id=>{const s=stat(id);return s.n&&(s.w||s.due<=Date.now())&&(!sub||sof(id)===sub)}).map(mkG);
function agg(f){let n=0,o=0;for(const id in S.st)if(f(id)){n+=S.st[id].n;o+=S.st[id].ok}return[n,o]}
function nextQ(){const c=cur,k=c.sub,u=new Set(c.qs.map(q=>q[0])),tx=new Set(c.qs.map(q=>q[4])),last=c.qs.length?c.qs[c.qs.length-1][0]:'',now=Date.now(),r=id=>{const s=stat(id);return !s.n?2:s.w?0:s.due<=now?1:3},cap=id=>c.qs.filter(q=>q[0]===id).length<4;
 const cand=l=>Q.filter(q=>q[1]===k&&!u.has(q[0])&&lvq(q)===l).map(q=>[r(q[0])+Math.random()*.9,()=>q]).concat((GEN[k]||[]).map((e,j)=>{const id=`gen:${k}:${l}:${j}`;return e[0]===l&&id!==last&&cap(id)?[r(id)+Math.random()*.9,()=>genQ(k,l,j)]:null}).filter(Boolean)).sort((a,b)=>a[0]-b[0]);
 const lv=c.ad?[1,2,3].sort((a,b)=>Math.abs(a-c.L)-Math.abs(b-c.L)):[c.L];
 for(const l of lv){for(const c0 of cand(l)){const q=c0[1]();if(q&&!tx.has(q[4]))return shq(q)}}return null}
function reco(){const now=Date.now(),ids=allIds(),w=ids.filter(id=>stat(id).w),du=ids.filter(id=>{const s=stat(id);return s.n&&!s.w&&s.due<=now});
 if(w.length)return{t:`Corriger ${w.length} erreur${w.length>1?'s':''}`,why:'Ces notions n’ont pas encore été réussies : les reprendre tôt évite qu’elles s’installent.',a:'start(0,null,true)',l:'Réviser mes erreurs'};
 if(du.length)return{t:`${du.length} révision${du.length>1?'s':''} planifiée${du.length>1?'s':''}`,why:'L’intervalle prévu est écoulé : c’est le bon moment pour vérifier que tu t’en souviens.',a:'start(10)',l:'Lancer la séance'};
 const rows=Object.keys(SU).map(k=>{const[a,o]=agg(id=>sof(id)===k);return[k,a,a?o/a:0]}).filter(r=>r[1]>=5).sort((a,b)=>a[2]-b[2]);
 if(rows.length)return{t:`Travailler ${SU[rows[0][0]][0]}`,why:`Réussite à la première tentative : ${Math.round(rows[0][2]*100)} % sur ${rows[0][1]} réponses, la plus basse de tes matières.`,a:`start(10,'${rows[0][0]}')`,l:'Réviser cette matière'};
 return{t:'Commencer par une séance courte',why:'Pas encore assez de réponses (moins de 5 par matière) pour repérer tes lacunes.',a:'start(10)',l:'Faire 10 questions'}}
function recoCard(){const r=reco();return `<div class="card"><b>Recommandation</b><h2>${r.t}</h2><p class="mut">Pourquoi : ${r.why}</p><button class="btn p" onclick="${r.a}">${r.l}</button></div>
 <div class="card"><b>Examen blanc</b><p class="mut">Mathématiques, partie 1 (20 min, sans calculatrice) est disponible. Les autres épreuves ne sont pas encore proposées.</p><button class="btn" onclick="go('exam')">Ouvrir l’espace examen</button></div>`}
function err(){const L=Q.filter(q=>stat(q[0]).w),G=genWrong();return `<h1>Mes erreurs</h1>`+(L.length||G.length?`<button class="btn y" onclick="start(0,null,true)">Réviser mes erreurs</button>`+L.map(q=>`<div class="card">${tag(q[1])} <span class="mut">${q[2]}</span><p>${q[4]}</p><b>Réponse : ${good(q)}</b><p class="mut">${q[7]}</p></div>`).join('')+G.map(q=>`<div class="card">${tag(q[1])} <span class="mut">${q[2]} · exercice généré</span><p>Compétence à retravailler : de nouveaux chiffres te seront proposés.</p></div>`).join(''):`<div class="card">Aucune erreur à revoir pour le moment.</div>`)}
function prog(){const A=agg(()=>true),F=agg(id=>!isG(id)),G=agg(isG),er=allIds().filter(id=>stat(id).w).length,cnt=[0,0,0,0,0],pc=a=>a[0]?Math.round(a[1]/a[0]*100)+' %':'—';allIds().forEach(id=>cnt[stt(id)]++);
 return `<h1>Ma progression</h1><div class="row"><div class="card stat"><b>${A[0]}</b><span>réponses (1re tentative)</span></div><div class="card stat"><b>${pc(A)}</b><span>réussite à la 1re tentative</span></div></div>
 <div class="row"><div class="card stat"><b>${F[0]}</b><span>questions fixes · ${pc(F)}</span></div><div class="card stat"><b>${G[0]}</b><span>exercices générés · ${pc(G)}</span></div></div>
 <div class="card stat"><b>${er}</b><span>erreurs non corrigées</span></div>
 <p class="mut">Seule la première tentative compte. Ce taux concerne les exercices de l’application, pas une note du brevet.</p><h2>Par matière</h2>`+Object.keys(SU).map(k=>{const a=agg(id=>sof(id)===k);return `<div class="card sj" style="--c:${SU[k][1]}">${tag(k)} <span class="mut">${a[0]?pc(a)+' sur '+a[0]+' réponse'+(a[0]>1?'s':''):'pas encore de données'}</span>${bar(a[0]?a[1]/a[0]*100:0,SU[k][1])}</div>`}).join('')+
 `<h2>Statut des notions</h2><div class="card">${NAMES.map((n,i)=>`${n} : <b>${cnt[i]}</b>`).join('<br>')}<p class="mut">Un type d’exercice généré compte comme une compétence.</p></div>`}
function flame(){const l=S.last,gl=S.gel||0;if(!l)return{n:0,st:'out',gel:gl};const g=dd(l,td());
 if(g<=0)return{n:S.streak,st:'lit',gel:gl};if(g===1)return{n:S.streak,st:'risk',gel:gl};
 if(g===2&&gl>0)return{n:S.streak,st:'risk',gel:gl,frz:true};return{n:0,st:'out',gel:gl}}
const flameSvg=(st,z)=>`<svg class="fl ${st}" width="${z}" height="${z}" viewBox="0 0 24 24" aria-hidden="true"><path class="fo" d="M12 2c.6 3.2 3.9 4.9 3.9 9.3 0 .9-.2 1.6-.5 2.2 1.2-.7 2-2 2.2-3.3 1.6 1.6 2.4 3.6 2.4 5.6A8 8 0 0 1 12 22a8 8 0 0 1-8-8c0-3.4 2-5.2 3.5-7 .3 1.6 1 2.6 2 3.2C9.1 7.6 9.7 4.6 12 2z"/><path class="fi" d="M12 22a4.5 4.5 0 0 1-4.5-4.5c0-1.9 1.3-3 2.3-4.2.3 1 .8 1.5 1.5 1.9-.1-1.6.4-3 1.3-4.1.3 1.6 1.9 2.7 1.9 4.9A4.5 4.5 0 0 1 12 22z"/></svg>`;
function flameCard(lv){const f=flame(),pd=S.pd||[],fz=S.fz||[],JN=['dimanche','lundi','mardi','mercredi','jeudi','vendredi','samedi'],
 msg=f.st==='lit'?'Flamme du jour validée : bravo !':f.st==='risk'?(f.frz?'Un gel te protège hier : joue aujourd’hui pour continuer ta série.':'Joue aujourd’hui pour garder ta flamme.'):'Joue aujourd’hui pour allumer ta flamme.',
 cells=[...Array(7)].map((_,i)=>{const d=dago(6-i),jn=JN[new Date(d+'T12:00:00').getDay()],pl=pd.includes(d),fr=fz.includes(d);return `<div class="wd${d===td()?' td':''}" role="img" aria-label="${jn} : ${pl?'joué':fr?'protégé par un gel':'non joué'}"><span aria-hidden="true">${jn[0].toUpperCase()}</span><i>${pl?flameSvg('on',20):fr?'❄':''}</i></div>`}).join('');
 return `<div class="row"><div class="card stat gb"><b>Niv. ${lv}</b><span>${S.xp} XP</span></div><div class="card stat fc">${flameSvg(f.st,48)}<b>${f.n}</b><span>${f.n>1?'jours':'jour'} de flamme</span></div></div>
 <div class="card"><b>Ta flamme</b><p class="mut">${msg}</p><div class="wk">${cells}</div><p class="mut">Record : ${S.best} jour${S.best>1?'s':''} · Gels : ${f.gel} / 2. Un gel protège ta série si tu manques un seul jour ; tu en gagnes un tous les 7 jours de flamme.</p></div>`}
function recStat(q,ok){const s={...stat(q[0])};touch();s.n++;if(ok){s.ok++;s.b=Math.min(5,s.b+1);s.w=0}else{s.b=0;s.w=1}s.due=Date.now()+(ok?[0,1,3,7,14,30][s.b]*D:6e5);S.st[q[0]]=s}
const esc=t=>String(t).replace(/&/g,'&amp;').replace(/"/g,'&quot;').replace(/</g,'&lt;');
const XM={ma1:{t:'Mathématiques — partie 1',min:20,pts:6}};let xm=null;
function exQs(){const sp=Q.filter(q=>q[1]==='ma'&&q[3]==='trou'&&lvq(q)<=2).sort(()=>Math.random()-.5).slice(0,4),gs=[];(GEN.ma||[]).forEach((e,j)=>{if(e[0]<=2)gs.push([e[0],j])});gs.sort(()=>Math.random()-.5);const out=sp.slice();
 for(let i=0,g=0;out.length<12&&g++<80;i++){const[l,j]=gs[i%gs.length],q=genQ('ma',l,j);if(!out.some(o=>o[4]===q[4]))out.push(q)}return out.sort(()=>Math.random()-.5)}
function startExam(id){xm={id,qs:exQs(),ans:[],i:0,t0:Date.now(),dl:Date.now()+XM[id].min*60000,st:'run'};view='exam';draw();xf()}
const xf=()=>{const e=document.getElementById('xi');if(e)e.focus()};
function xSave(){if(xm&&xm.st==='run'){const e=document.getElementById('xi');if(e)xm.ans[xm.i]=e.value}}
function xGo(j){xSave();xm.i=Math.max(0,Math.min(xm.qs.length-1,j));draw();xf()}
function xAsk(){xSave();xm.st='conf';draw()}
function xSubmit(auto){if(!xm||xm.st==='done')return;xSave();const m=XM[xm.id];xm.sec=Math.min(m.min*60,Math.round((Date.now()-xm.t0)/1000));
 xm.res=xm.qs.map((q,i)=>{const v=norm(xm.ans[i]||'');return v?q[6].map(norm).includes(v):false});
 xm.qs.forEach((q,i)=>{if(norm(xm.ans[i]||''))recStat(q,xm.res[i])});
 xm.st='done';xm.auto=!!auto;S.hx=(S.hx||[]).concat({id:xm.id,ok:xm.res.filter(Boolean).length,t:xm.qs.length,d:xm.sec,at:td()}).slice(-20);save();draw()}
function xtick(){if(view==='exam'&&xm&&(xm.st==='run'||xm.st==='conf')){const r=Math.max(0,Math.ceil((xm.dl-Date.now())/1000)),e=document.getElementById('xc');if(e)e.textContent=fmt(r);if(r<=0)xSubmit(true)}}
function exam(){
 if(!xm){const h=(S.hx||[]).slice(-3).reverse();return `<h1>Examen blanc</h1><p class="mut">Épreuves terminales du DNB 2027 (note de service du 11 septembre 2026). Les durées officielles sont rappelées ; l’application indique ce qu’elle sait réellement simuler.</p>
 <div class="card"><b>Mathématiques — partie 1</b><p class="mut">Officiel : 20 minutes, sans calculatrice, questions à réponses courtes (6 points sur 20, pour une épreuve de 2 h).</p><p>Entraînement : 12 questions à réponse courte, minuterie de 20 minutes, navigation libre, remise confirmée. Barème d’entraînement : 0,5 point par question (non officiel).</p><button class="btn p" onclick="startExam('ma1')">Commencer</button></div>
 <div class="card"><b>Pas encore disponibles</b><p class="mut">Mathématiques partie 2 (1 h 40, calculatrice, problèmes rédigés) · Français (3 h : texte, grammaire, réécriture, dictée, rédaction) · Histoire-géographie-EMC (2 h, réponses rédigées à partir de documents) · Sciences (1 h, deux disciplines sur trois). Ces formats demandent des documents, des réponses rédigées ou une dictée : l’application ne les simule pas avec des QCM.</p></div>
 <div class="card"><b>Langue vivante</b><p class="mut">L’épreuve écrite de langue vivante concerne les candidats individuels (1 h 30). L’anglais reste ici un entraînement complémentaire.</p></div>
 ${h.length?`<div class="card"><b>Derniers entraînements</b>${h.map(x=>`<p>${x.at} · ${x.ok}/${x.t} · ${fmt(x.d)}</p>`).join('')}</div>`:''}`}
 const m=XM[xm.id],r=Math.max(0,Math.ceil((xm.dl-Date.now())/1000)),na=xm.qs.filter((q,i)=>norm(xm.ans[i]||'')).length;
 if(xm.st==='done'){const ok=xm.res.filter(Boolean).length,t=xm.qs.length,pts=(ok*m.pts/t).toFixed(1).replace('.',','),by={};xm.qs.forEach((q,i)=>{(by[q[2]]=by[q[2]]||[0,0])[1]++;if(xm.res[i])by[q[2]][0]++});const fr=Object.keys(by).filter(n=>by[n][0]<by[n][1]);
  return `<h1>Bilan de l’entraînement</h1><div class="card stat">${ring(ok/t*100,'var(--g)',ok+'/'+t)}<p>Score d’entraînement : <b>${pts} / ${m.pts}</b></p><p class="mut">Barème d’entraînement non officiel : ce n’est pas une note du brevet. Temps utilisé : ${fmt(xm.sec)} sur ${m.min}:00${xm.auto?' · remise automatique à la fin du temps':''}.</p></div>
  <div class="card"><b>Domaines</b>${Object.keys(by).map(n=>`<p>${n} : ${by[n][0]} / ${by[n][1]} ${by[n][0]===by[n][1]?'(réussi sur cet essai)':'(à retravailler)'}</p>`).join('')}</div>
  <div class="card"><b>Corrections</b>${xm.qs.map((q,i)=>`<p><b>${i+1}. ${xm.res[i]?'✓ Juste':(norm(xm.ans[i]||'')?'✕ Faux':'– Sans réponse')}</b> — ${q[4]}<br>Réponse attendue : <b>${q[6][0]}</b>${norm(xm.ans[i]||'')?` · ta réponse : ${esc(xm.ans[i])}`:''}<br><span class="mut">${q[7]}</span></p>`).join('')}</div>
  <div class="card"><b>Prochaine étape</b><p>${fr.length?`À retravailler : ${fr.join(', ')}.`:'Aucune faiblesse sur cet essai : refais un entraînement dans quelques jours.'}</p>${fr.length?`<button class="btn p" onclick="xm=null;start(10,'ma')">Réviser les mathématiques</button>`:''}</div><button class="btn" onclick="xm=null;go('exam')">Terminer</button>`}
 if(xm.st==='conf')return `<h1>Remettre ma copie ?</h1><div class="card"><p>Tu as répondu à <b>${na}</b> question(s) sur ${xm.qs.length}. Temps restant : <b id="xc">${fmt(r)}</b>.</p><p class="mut">Après la remise, tu ne pourras plus modifier tes réponses.</p></div><button class="btn p" onclick="xSubmit()">Oui, remettre ma copie</button><br><button class="btn" onclick="xm.st='run';draw();xf()">Revenir au sujet</button>`;
 const q=xm.qs[xm.i];
 return `<p class="mut">${m.t} · question ${xm.i+1} / ${xm.qs.length} · temps restant : <b id="xc">${fmt(r)}</b></p>${bar(na/xm.qs.length*100)}
 <div class="card"><span class="mut">Sans calculatrice · réponse courte</span><h2>${q[4]}</h2><label class="mut" for="xi">Ta réponse</label><input type="text" id="xi" autocomplete="off" value="${esc(xm.ans[xm.i]||'')}" onkeydown="if(event.key==='Enter')xGo(xm.i+1)"></div>
 <div class="row"><button class="btn" onclick="xGo(xm.i-1)" ${xm.i?'':'disabled'}>Précédente</button><button class="btn" onclick="xGo(xm.i+1)" ${xm.i<xm.qs.length-1?'':'disabled'}>Suivante</button></div>
 <div class="qg" role="group" aria-label="Aller à une question">${xm.qs.map((_,i)=>`<button class="${i===xm.i?'on':''}${norm(xm.ans[i]||'')?' dn':''}" aria-label="Question ${i+1}${norm(xm.ans[i]||'')?', répondue':''}" onclick="xGo(${i})">${i+1}${norm(xm.ans[i]||'')?'✓':''}</button>`).join('')}</div>
 <button class="btn p" onclick="xAsk()">Remettre ma copie</button><br><button class="btn" onclick="if(!xm.ab){xm.ab=1;draw();return}xm=null;go('exam')">${xm.ab?'Confirmer l’abandon (non enregistré)':'Abandonner'}</button>`}
let ex=false,imp=null,imErr='';
const exj=()=>JSON.stringify({app:'brevet-hero',version:2,exportedAt:new Date().toISOString(),data:S},null,1).replace(/&/g,'&amp;').replace(/</g,'&lt;');
function vImp(){imp=null;imErr='';try{const o=JSON.parse(document.getElementById('imt').value);if(!o||o.app!=='brevet-hero'||!o.data||typeof o.data!=='object')throw 0;imp={data:mig(o.data),at:o.exportedAt||''}}catch(e){imErr='Ce texte n’est pas une sauvegarde Brevet Hero valide.'}draw()}
function pruneGen(){const ok=new Set(genIds());for(const id of Object.keys(S.st))if(isG(id)&&!ok.has(id))delete S.st[id]}
function cImp(){if(!imp)return;S=imp.data;pruneGen();save();applyTheme();imp=null;go('home')}
function setLvl(n){S.pl=n;save();draw()}
function lvlBar(){const p=S.pl||0;return `<div class="seg" role="group" aria-label="Niveau des exercices">${[0,1,2,3].map(i=>`<button class="${p===i?'on':''}" aria-pressed="${p===i}" onclick="setLvl(${i})">${LN[i]}</button>`).join('')}</div><p class="mut">${p?'Niveau fixe : il ne change que si tu le modifies.':'Mode adaptatif : le niveau de chaque matière s’ajuste à tes résultats.'}</p>`}
function setPrio(v){S.prio=v;save();draw()}
const prioBar=()=>`<label class="mut" for="pr">Entraînement général (accueil)</label><select id="pr" onchange="setPrio(this.value)"><option value="eq"${(S.prio||'eq')==='eq'?' selected':''}>Équilibré entre les matières</option>${Object.keys(SU).map(k=>`<option value="${k}"${S.prio===k?' selected':''}>Priorité : ${SU[k][0]}</option>`).join('')}</select>`
pruneGen();applyTheme();
draw();
</script></body></html>
