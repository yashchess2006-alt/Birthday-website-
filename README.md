
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
<meta name="theme-color" content="#ffd9e6">
<title>For Shrii 💖</title>
<link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>💖</text></svg>">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Dancing+Script:wght@600;700&family=Quicksand:wght@400;500;600;700&family=Caveat:wght@600;700&display=swap" rel="stylesheet">
<style>
:root{
  --pink:#ff8fb8; --pink2:#ffc2d6; --pink3:#ffe3ee; --rose:#e75a86; --deep:#c2406d;
  --cream:#fff7f2; --ink:#7a4457; --ink2:#a06a7d; --gold:#e8b04b;
  --shadow:0 14px 40px rgba(194,64,109,.18);
}
*{margin:0;padding:0;box-sizing:border-box;-webkit-tap-highlight-color:transparent}
html,body{height:100%}
body{
  font-family:'Quicksand',system-ui,sans-serif; color:var(--ink);
  background:
    radial-gradient(1200px 700px at 85% -10%, #ffd9e6 0%, transparent 60%),
    radial-gradient(900px 600px at -10% 100%, #ffe8d9 0%, transparent 55%),
    radial-gradient(700px 500px at 50% 50%, #fff1f6 0%, transparent 70%),
    linear-gradient(160deg,#ffeef5,#ffe4ec 45%,#ffdce4);
  overflow:hidden; user-select:none; -webkit-user-select:none;
}
h1,h2,h3,.script{font-family:'Dancing Script',cursive}
button{font-family:inherit;border:none;cursor:pointer;background:none;color:inherit}

/* ---------- floating petals ---------- */
#petals{position:fixed;inset:0;pointer-events:none;z-index:1;overflow:hidden}
.petal{position:absolute;top:-6vh;border-radius:62% 38% 58% 42%/55% 60% 40% 45%;
  background:linear-gradient(135deg,#ffc9db,#ff9dbd 70%,#f786ad);opacity:.85;
  animation:fall linear forwards; filter:drop-shadow(0 2px 3px rgba(194,64,109,.25));}
@keyframes fall{
  0%{transform:translate3d(0,-6vh,0) rotate(0deg)}
  100%{transform:translate3d(var(--sway),112vh,0) rotate(var(--spin))}
}

/* ---------- book / pages ---------- */
#book{position:fixed;inset:0;perspective:1400px;z-index:2}
.page{
  position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;
  padding:24px 18px 96px;text-align:center;overflow-y:auto;overflow-x:hidden;
  opacity:0;visibility:hidden;transform:translateX(14%) rotateY(-24deg) scale(.96);
  transition:transform .85s cubic-bezier(.22,1,.36,1),opacity .6s ease,visibility 0s linear .85s;
  will-change:transform,opacity;
}
.page.passed{transform:translateX(-14%) rotateY(24deg) scale(.96)}
.page.active{opacity:1;visibility:visible;transform:none;transition:transform .85s cubic-bezier(.22,1,.36,1),opacity .6s ease,visibility 0s}
.page h2{font-size:clamp(28px,6vw,46px);color:var(--deep);text-shadow:0 2px 0 #fff,0 6px 18px rgba(194,64,109,.25)}
.page .sub{font-family:'Caveat',cursive;font-size:clamp(18px,3.6vw,26px);color:var(--ink2);margin-top:6px}
.card-panel{
  background:linear-gradient(180deg,rgba(255,255,255,.86),rgba(255,244,248,.86));
  border:1px solid #ffd3e2;border-radius:26px;box-shadow:var(--shadow);
  backdrop-filter:blur(6px);padding:26px 22px;max-width:560px;width:min(94vw,560px);
}

/* ---------- controls ---------- */
#controls{position:fixed;right:14px;bottom:14px;display:flex;gap:10px;z-index:40}
#controls button{
  width:54px;height:54px;border-radius:50%;font-size:22px;color:#fff;
  background:linear-gradient(145deg,#ff9dbd,#f2679a);
  box-shadow:0 8px 20px rgba(226,85,138,.45), inset 0 2px 4px rgba(255,255,255,.6);
  display:grid;place-items:center;transition:transform .15s, opacity .3s;
}
#controls button:active{transform:scale(.88)}
#controls button:disabled{opacity:.35;pointer-events:none}

/* ---------- bubbles ---------- */
.bubble{
  position:fixed;z-index:45;background:#fff;color:var(--deep);font-weight:600;font-size:14px;
  padding:8px 14px;border-radius:16px 16px 16px 4px;box-shadow:0 8px 22px rgba(194,64,109,.25);
  animation:bubbleIn .28s cubic-bezier(.34,1.56,.64,1);pointer-events:none;white-space:nowrap;
}
@keyframes bubbleIn{from{transform:scale(.4);opacity:0}to{transform:scale(1);opacity:1}}

/* ---------- polaroids ---------- */
.polaroid{
  background:#fff;padding:10px 10px 14px;border-radius:6px;position:relative;
  box-shadow:0 18px 44px rgba(122,68,87,.35);transform:rotate(var(--rot,-2deg));
}
.polaroid img{display:block;width:100%;height:auto;border-radius:4px}
.polaroid .cap{font-family:'Caveat',cursive;font-size:20px;color:var(--ink);text-align:center;margin-top:8px}
.polaroid .tape{
  position:absolute;width:86px;height:26px;top:-13px;left:50%;transform:translateX(-50%) rotate(-3deg);
  background:repeating-linear-gradient(45deg,rgba(255,182,201,.85) 0 6px,rgba(255,214,228,.85) 6px 12px);
  box-shadow:0 2px 5px rgba(0,0,0,.12);
}
.reveal{opacity:0;transform:translateY(70px) rotateX(55deg) scale(.7);transition:all .9s cubic-bezier(.34,1.4,.64,1)}
.reveal.show{opacity:1;transform:translateY(0) rotateX(0) scale(1) rotate(var(--rot,0deg))}

/* ---------- page 1 : gift ---------- */
#giftWrap{perspective:900px;margin:26px 0 8px}
.gift{width:190px;height:170px;position:relative;transform-style:preserve-3d;animation:bob 3.2s ease-in-out infinite;cursor:pointer}
@keyframes bob{0%,100%{transform:translateY(0) rotateX(6deg)}50%{transform:translateY(-12px) rotateX(2deg)}}
.gift .box{position:absolute;bottom:0;left:8px;right:8px;height:112px;border-radius:10px;
  background:linear-gradient(160deg,#ffa8c6,#f76d99 70%,#ef5c90);
  box-shadow:inset 0 -14px 24px rgba(160,30,80,.28), 0 20px 34px rgba(194,64,109,.35);}
.gift .box::before{content:"";position:absolute;left:50%;top:0;bottom:0;width:26px;transform:translateX(-50%);
  background:linear-gradient(90deg,#ffdbe8,#fff0f6,#ffdbe8);}
.gift .lid{position:absolute;top:44px;left:-4px;right:-4px;height:36px;border-radius:8px;
  background:linear-gradient(160deg,#ffb9d0,#f879a5);
  box-shadow:0 8px 16px rgba(160,30,80,.25), inset 0 3px 6px rgba(255,255,255,.5);
  transform-origin:50% 100%;transition:transform .9s cubic-bezier(.34,1.3,.64,1), opacity .9s;}
.gift .lid::before{content:"";position:absolute;left:50%;top:0;bottom:0;width:30px;transform:translateX(-50%);
  background:linear-gradient(90deg,#ffdbe8,#fff0f6,#ffdbe8);}
.bow{position:absolute;top:-26px;left:50%;transform:translateX(-50%);width:70px;height:32px}
.bow::before,.bow::after{content:"";position:absolute;top:2px;width:32px;height:28px;border-radius:50% 50% 50% 50%/60% 60% 40% 40%;
  background:linear-gradient(145deg,#fff0f6,#ffc9db);box-shadow:inset 0 -4px 8px rgba(194,64,109,.3)}
.bow::before{left:0;transform:rotate(-24deg)} .bow::after{right:0;transform:rotate(24deg)}
.gift.opened .lid{transform:translateY(-70px) rotateX(-118deg);opacity:.9}
.gift .hint{position:absolute;bottom:-34px;width:100%;font-family:'Caveat',cursive;font-size:20px;color:var(--ink2)}
.p1-title{font-size:clamp(34px,7vw,58px);color:var(--deep);text-shadow:0 2px 0 #fff,0 8px 22px rgba(194,64,109,.3);animation:fadeUp 1s .2s both}
.p1-sub{font-family:'Caveat',cursive;font-size:clamp(20px,4vw,28px);color:var(--ink2);animation:fadeUp 1s .55s both}
@keyframes fadeUp{from{opacity:0;transform:translateY(26px)}to{opacity:1;transform:none}}

/* ---------- page 2 ---------- */
#p2 .bg{position:absolute;inset:0;background:url('assets/portrait.jpg') center 22%/cover no-repeat;filter:blur(14px) saturate(1.1);transform:scale(1.15);opacity:.55}
#p2 .veil{position:absolute;inset:0;background:linear-gradient(180deg,rgba(255,238,246,.55),rgba(255,224,236,.85))}
#p2 .inner{position:relative;z-index:2;display:flex;flex-direction:column;align-items:center;gap:18px}
#p2 .pol{width:min(58vw,250px)}
.yn-row{display:flex;gap:22px;align-items:center;justify-content:center;position:relative}
.big-btn{
  font-weight:700;font-size:18px;padding:14px 34px;border-radius:999px;color:#fff;
  background:linear-gradient(145deg,#ff9dbd,#ef5c90);box-shadow:0 10px 26px rgba(226,85,138,.45), inset 0 2px 4px rgba(255,255,255,.55);
  transition:transform .18s;
}
.big-btn:active{transform:scale(.92)}
#yesBtn{animation:pulseYes 1.6s ease-in-out infinite}
@keyframes pulseYes{0%,100%{transform:scale(1)}50%{transform:scale(1.07)}}
#noBtn{background:linear-gradient(145deg,#cbb6c0,#a992a0);box-shadow:0 8px 20px rgba(120,90,105,.35);transition:transform .25s,left .3s,top .3s;position:relative}

/* ---------- page 3 : cake ---------- */
.cake-scene{perspective:1000px;margin:10px 0 4px;position:relative}
.cake-tilt{transform-style:preserve-3d;transition:transform .2s ease-out}
.cake{position:relative;width:min(320px,74vw);height:250px;margin:0 auto;animation:cakeSway 6s ease-in-out infinite;transform-style:preserve-3d}
@keyframes cakeSway{0%,100%{transform:rotateX(8deg) rotateY(-7deg)}50%{transform:rotateX(10deg) rotateY(7deg)}}
.plate{position:absolute;bottom:-14px;left:50%;transform:translateX(-50%);width:118%;height:34px;border-radius:50%;
  background:radial-gradient(ellipse at 50% 35%,#ffffff,#ffdcea 60%,#f6bcd2);box-shadow:0 16px 30px rgba(160,30,80,.3)}
.tier{position:absolute;left:50%;transform:translateX(-50%);border-radius:16px;box-shadow:inset 0 -16px 26px rgba(160,30,80,.22), inset 0 8px 12px rgba(255,255,255,.5)}
.tier.t1{bottom:0;width:100%;height:96px;background:linear-gradient(180deg,#ffb1c9,#f983ab 55%,#f26d9c)}
.tier.t2{bottom:88px;width:76%;height:82px;background:linear-gradient(180deg,#ffc4d7,#fb93b6 60%,#f57ba6)}
.icing{position:absolute;left:0;right:0;top:-12px;height:26px;
  background:radial-gradient(circle at 12px 4px,#fff 11px,transparent 12px) repeat-x;background-size:26px 26px;
  filter:drop-shadow(0 3px 3px rgba(160,30,80,.18));}
.sprk{position:absolute;width:7px;height:7px;border-radius:50%;background:var(--c);box-shadow:0 0 6px var(--c)}
.candles{position:absolute;bottom:168px;left:50%;transform:translateX(-50%);display:flex;gap:26px;align-items:flex-end}
.ncandle{position:relative;width:44px;height:64px;display:grid;place-items:center;
  font-family:'Dancing Script',cursive;font-size:44px;font-weight:700;color:#fff;
  background:linear-gradient(160deg,#f7c56b,#e8a53c);border-radius:8px;
  text-shadow:0 2px 3px rgba(140,80,10,.5);box-shadow:inset 0 -8px 12px rgba(140,80,10,.35), 0 6px 12px rgba(160,30,80,.25)}
.flame{position:absolute;top:-24px;left:50%;transform:translateX(-50%);width:16px;height:24px;
  background:radial-gradient(circle at 50% 70%,#fff8c9 0%,#ffd36b 40%,#ff9d3c 75%,transparent 78%);
  border-radius:50% 50% 50% 50%/62% 62% 38% 38%;
  box-shadow:0 0 22px 8px rgba(255,170,80,.55);animation:flick .16s infinite alternate;transform-origin:50% 100%;}
@keyframes flick{from{transform:translateX(-50%) scale(1) rotate(-2deg)}to{transform:translateX(-52%) scale(1.12,1.22) rotate(3deg)}}
.flame.out{animation:none;transition:transform .3s,opacity .3s;transform:translateX(-50%) scale(0);opacity:0}
.smoke{position:absolute;top:-30px;left:50%;width:10px;height:10px;border-radius:50%;background:rgba(190,190,200,.6);filter:blur(3px);animation:smokeUp 1.4s ease-out forwards}
@keyframes smokeUp{to{transform:translate(-40%,-70px) scale(3);opacity:0}}
.wind{position:absolute;height:3px;border-radius:3px;background:linear-gradient(90deg,transparent,rgba(255,255,255,.9),transparent);animation:windAcross .7s linear forwards}
@keyframes windAcross{from{transform:translateX(-140px);opacity:0}20%{opacity:1}to{transform:translateX(360px);opacity:0}}
#blowBtn{margin-top:26px}
#wishMsg{margin-top:14px;font-family:'Caveat',cursive;font-size:26px;color:var(--deep);opacity:0;transform:scale(.6);transition:all .6s cubic-bezier(.34,1.56,.64,1)}
#wishMsg.show{opacity:1;transform:scale(1)}

/* ---------- page 5 : hammer ---------- */
.hammer-zone{display:flex;gap:26px;align-items:flex-end;justify-content:center;margin-top:16px}
.meter-wrap{display:flex;flex-direction:column;align-items:center;gap:6px}
.meter{width:52px;height:min(42vh,300px);border-radius:30px;background:#fff;border:3px solid #ffd3e2;position:relative;overflow:hidden;box-shadow:inset 0 4px 10px rgba(194,64,109,.15)}
.meter .fill{position:absolute;bottom:0;left:0;right:0;height:0%;background:linear-gradient(180deg,#ffd1e0,#ff7fae 40%,#ff5c93 70%,#e0356f);transition:height .25s cubic-bezier(.34,1.3,.64,1)}
.meter .goal{position:absolute;top:0;left:0;right:0;height:14%;background:repeating-linear-gradient(45deg,rgba(224,53,111,.25) 0 8px,transparent 8px 16px)}
.mval{font-weight:700;font-size:20px;color:var(--deep)}
.bonk-col{display:flex;flex-direction:column;align-items:center;gap:14px}
#bonkTarget{font-size:74px;line-height:1;filter:drop-shadow(0 8px 14px rgba(194,64,109,.35));transition:transform .12s}
#bonkTarget.squish{transform:scale(1.25,.75)}
#hammerBtn{font-size:70px;line-height:1;transform-origin:80% 90%;transition:transform .1s;filter:drop-shadow(0 8px 12px rgba(90,50,60,.35))}
#hammerBtn.swing{animation:swing .28s ease-out}
@keyframes swing{0%{transform:rotate(0)}40%{transform:rotate(-70deg)}100%{transform:rotate(0)}}
#hammerMsg{position:fixed;inset:0;display:grid;place-items:center;z-index:30;pointer-events:none;opacity:0;transition:opacity .6s}
#hammerMsg.show{opacity:1}
#hammerMsg .txt{
  font-family:'Dancing Script',cursive;font-size:clamp(30px,7vw,60px);color:#fff;padding:22px 34px;border-radius:26px;
  background:linear-gradient(145deg,#ff7fae,#e0356f);box-shadow:0 24px 60px rgba(194,20,90,.5);
  transform:scale(.2) rotateZ(-14deg);text-shadow:0 3px 6px rgba(120,0,50,.4);
}
#hammerMsg.show .txt{animation:blastIn .7s cubic-bezier(.34,1.56,.64,1) forwards}
@keyframes blastIn{0%{transform:scale(.2) rotate(-14deg)}60%{transform:scale(1.15) rotate(3deg)}100%{transform:scale(1) rotate(0)}}
.shake{animation:shake .5s}
@keyframes shake{0%,100%{transform:translate(0)}20%{transform:translate(-8px,4px)}40%{transform:translate(8px,-6px)}60%{transform:translate(-6px,-4px)}80%{transform:translate(6px,4px)}}
#hammerPhoto{width:min(60vw,240px);margin-top:18px}

/* ---------- page 6 : balloons ---------- */
#balloonField{position:relative;width:min(94vw,640px);height:min(52vh,420px);margin-top:10px}
.balloon{position:absolute;width:88px;height:108px;cursor:pointer;animation:floaty 3.6s ease-in-out infinite;animation-delay:var(--d)}
@keyframes floaty{0%,100%{transform:translateY(0) rotate(-2deg)}50%{transform:translateY(-18px) rotate(2deg)}}
.balloon .bbody{width:100%;height:100%;border-radius:50% 50% 50% 50%/56% 56% 44% 44%;position:relative;
  background:radial-gradient(circle at 34% 28%,rgba(255,255,255,.95),rgba(255,255,255,0) 42%),var(--c);
  box-shadow:inset -10px -12px 22px rgba(0,0,0,.14), 0 10px 24px rgba(122,68,87,.25);}
.balloon .bbody::after{content:"";position:absolute;bottom:-9px;left:50%;transform:translateX(-50%);
  border-left:8px solid transparent;border-right:8px solid transparent;border-bottom:11px solid var(--c);}
.balloon .bbody::before{content:"";position:absolute;top:100%;left:50%;width:2px;height:64px;margin-top:9px;
  background:linear-gradient(rgba(122,68,87,.5),rgba(122,68,87,.15));}
.balloon .num{position:absolute;inset:0;display:grid;place-items:center;font-weight:700;color:rgba(255,255,255,.9);font-size:26px;text-shadow:0 2px 4px rgba(0,0,0,.25)}
.balloon.popped{animation:none;pointer-events:none}
.balloon.popped .num{opacity:0}
.balloon.popped .bbody{animation:popB .3s ease-out forwards}
@keyframes popB{40%{transform:scale(1.25);opacity:1}100%{transform:scale(1.7);opacity:0}}
.balloon.popped::after{content:""}
#sentence{display:flex;gap:8px;flex-wrap:wrap;justify-content:center;margin-top:14px;min-height:44px}
#sentence span{
  font-family:'Caveat',cursive;font-size:26px;color:var(--deep);background:#fff;border:2px dashed #ffb9d0;border-radius:12px;
  padding:2px 12px;opacity:.25;transform:scale(.9);transition:all .4s cubic-bezier(.34,1.56,.64,1);
}
#sentence span.show{opacity:1;transform:scale(1);border-style:solid;background:linear-gradient(145deg,#fff,#ffe3ee)}
#balloonPhoto{width:min(60vw,240px);margin-top:16px}

/* ---------- page 7 : puzzle ---------- */
#puzzle{display:grid;grid-template-columns:repeat(3,1fr);gap:5px;width:min(80vw,330px);aspect-ratio:1;
  background:#fff;padding:8px;border-radius:14px;box-shadow:var(--shadow);margin-top:14px}
.tile{border-radius:8px;background-image:url('assets/cake.jpg');background-size:300% 300%;cursor:pointer;
  box-shadow:inset 0 0 0 1px rgba(255,255,255,.6), 0 2px 6px rgba(122,68,87,.2);transition:transform .15s}
.tile:active{transform:scale(.94)}
.tile.blank{background:none;box-shadow:inset 0 0 0 2px dashed #ffd3e2;cursor:default}
.tile.blast{animation:tileBlast .95s cubic-bezier(.2,.7,.3,1) forwards}
@keyframes tileBlast{to{transform:translate(var(--tx),var(--ty)) rotate(var(--rz)) scale(.4);opacity:0}}
#puzzlePhoto{width:min(64vw,260px);margin-top:14px}
.pz-hint{font-family:'Caveat',cursive;font-size:20px;color:var(--ink2);margin-top:10px}

/* ---------- page 8 : gallery ---------- */
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:12px;width:min(94vw,560px);margin-top:16px}
.gcard{aspect-ratio:3/4;perspective:700px;cursor:pointer;opacity:0;transform:translateY(60px) rotateX(50deg)}
.gcard.in{opacity:1;transform:none;transition:all .8s cubic-bezier(.34,1.3,.64,1)}
.gcard .ginner{position:relative;width:100%;height:100%;transform-style:preserve-3d;transition:transform .8s cubic-bezier(.4,1.4,.6,1)}
.gcard.flip .ginner{transform:rotateY(180deg)}
.gface{position:absolute;inset:0;backface-visibility:hidden;-webkit-backface-visibility:hidden;border-radius:12px;overflow:hidden;box-shadow:0 10px 24px rgba(122,68,87,.28)}
.gface.back{background:
  radial-gradient(circle at 30% 30%,#ffd1e0 12%,transparent 13%),radial-gradient(circle at 70% 65%,#ffc2d6 10%,transparent 11%),
  linear-gradient(145deg,#ffe3ee,#ffc9db);display:grid;place-items:center;font-size:30px;color:var(--rose)}
.gface.front{transform:rotateY(180deg)}
.gface.front img{width:100%;height:100%;object-fit:cover;display:block}
.gcard .songbadge{position:absolute;right:6px;bottom:6px;z-index:2;background:rgba(255,255,255,.9);border-radius:999px;padding:3px 9px;font-size:14px;box-shadow:0 4px 10px rgba(0,0,0,.2)}

/* ---------- page 9 ---------- */
.q-block{margin:14px 0}
.hearts-row{display:flex;gap:6px;flex-wrap:wrap;justify-content:center;margin-top:10px}
.hearts-row button{font-size:30px;line-height:1;transition:transform .15s;filter:grayscale(1) opacity(.45)}
.hearts-row button.on{filter:none;transform:scale(1.15);text-shadow:0 0 14px rgba(255,90,140,.7)}
.hearts-row button:active{transform:scale(.85)}
#rateMsg{font-family:'Caveat',cursive;font-size:26px;color:var(--deep);margin-top:10px;min-height:32px}
#finale{margin-top:18px;opacity:0;transform:scale(.5);transition:all 1s cubic-bezier(.34,1.56,.64,1)}
#finale.show{opacity:1;transform:scale(1)}
#finale .big{font-family:'Dancing Script',cursive;font-size:clamp(36px,8vw,64px);
  background:linear-gradient(145deg,#ff7fae,#e0356f,#e8a53c);-webkit-background-clip:text;background-clip:text;color:transparent;
  filter:drop-shadow(0 4px 10px rgba(194,64,109,.35));}
#finale .made{font-family:'Caveat',cursive;font-size:22px;color:var(--ink2);margin-top:6px}

/* ---------- fx canvas ---------- */
#fx{position:fixed;inset:0;z-index:60;pointer-events:none}

@media (max-width:560px){
  .gallery{grid-template-columns:repeat(3,1fr);gap:8px}
  .balloon{width:70px;height:88px}
  .hammer-zone{gap:16px}
  #hammerBtn{font-size:56px}
  #bonkTarget{font-size:58px}
  .card-panel{padding:20px 14px}
}
</style>
</head>
<body>

<div id="petals"></div>

<main id="book">

  <!-- ============ PAGE 1 ============ -->
  <section class="page active" id="p1">
    <h1 class="p1-title">Hey special ✨</h1>
    <p class="p1-sub">there is something for you inside of this…</p>
    <div id="giftWrap">
      <div class="gift" id="gift">
        <div class="box"></div>
        <div class="lid"><div class="bow"></div></div>
        <div class="hint">tap the gift 🎀</div>
      </div>
    </div>
    <p class="sub">a little world, made only for you 💗</p>
  </section>

  <!-- ============ PAGE 2 ============ -->
  <section class="page" id="p2">
    <div class="bg"></div><div class="veil"></div>
    <div class="inner">
      <div class="polaroid pol" style="--rot:2deg"><div class="tape"></div>
        <img src="assets/portrait.jpg" alt="you 💖">
        <div class="cap">main character energy 🥰</div>
      </div>
      <h2>Are you ready for this? 🥺👉👈</h2>
      <div class="yn-row">
        <button class="big-btn" id="yesBtn">Yes 💖</button>
        <button class="big-btn" id="noBtn">No 🙈</button>
      </div>
    </div>
  </section>

  <!-- ============ PAGE 3 ============ -->
  <section class="page" id="p3">
    <h2>Make a wish, birthday girl 🎂</h2>
    <p class="sub">close your eyes… and blow the candles 🌬️</p>
    <div class="cake-scene">
      <div class="cake-tilt" id="cakeTilt">
        <div class="cake" id="cake">
          <div class="plate"></div>
          <div class="tier t1"><div class="icing"></div></div>
          <div class="tier t2"><div class="icing"></div></div>
          <div class="candles">
            <div class="ncandle">2<div class="flame"></div></div>
            <div class="ncandle">0<div class="flame"></div></div>
          </div>
        </div>
      </div>
    </div>
    <button class="big-btn" id="blowBtn">Blow the candles 🌬️</button>
    <div id="wishMsg">Wish sealed ✨ it's already coming true 💖</div>
  </section>

  <!-- ============ PAGE 4 ============ -->
  <section class="page" id="p4">
    <div class="card-panel">
      <h2>Hey beautiful lady 💖</h2>
      <p class="sub" style="font-size:clamp(20px,4vw,28px);margin-top:12px">do you want to explore more?</p>
      <p class="sub" style="font-size:clamp(20px,4vw,28px)">next… we will play some games 🎮</p>
      <p class="sub" style="font-size:clamp(22px,4.4vw,30px);color:var(--deep);margin-top:14px">are you ready for this? 😏</p>
      <div style="font-size:40px;margin-top:14px;animation:bob 2s ease-in-out infinite">👇🎀👇</div>
    </div>
  </section>

  <!-- ============ PAGE 5 ============ -->
  <section class="page" id="p5">
    <h2>🔨 HAMMER GAME</h2>
    <p class="sub">Cuteness Meter — tap the hammer again & again!</p>
    <div class="hammer-zone">
      <div class="meter-wrap">
        <div class="mval"><span id="mval">0</span>/120</div>
        <div class="meter"><div class="goal"></div><div class="fill" id="mfill"></div></div>
      </div>
      <div class="bonk-col">
        <div id="bonkTarget">💖</div>
        <button id="hammerBtn">🔨</button>
      </div>
    </div>
    <p class="sub" id="hammerHint">bonk the cuteness into the meter 😌</p>
    <div class="polaroid reveal" id="hammerPhoto" style="--rot:-3deg"><div class="tape"></div>
      <img src="assets/beige.jpg" alt="birthday girl">
      <div class="cap">happy birthday Shrii ♡</div>
    </div>
    <div id="hammerMsg"><div class="txt">💥 Now I can not handle<br>your cuteness, Miss! 💥</div></div>
  </section>

  <!-- ============ PAGE 6 ============ -->
  <section class="page" id="p6">
    <h2>🎈 THE BALLOON GAME</h2>
    <p class="sub">pop all 6 balloons… each one hides a word</p>
    <div id="balloonField"></div>
    <div id="sentence"></div>
    <div class="polaroid reveal" id="balloonPhoto" style="--rot:2.5deg"><div class="tape"></div>
      <img src="assets/forest.jpg" alt="misty vibes">
      <div class="cap">misty & magical, just like you 🌫️</div>
    </div>
  </section>

  <!-- ============ PAGE 7 ============ -->
  <section class="page" id="p7">
    <h2>🧩 PUZZLE GAME</h2>
    <p class="sub">solve the simple puzzle… something cute hides inside</p>
    <div id="puzzle"></div>
    <p class="pz-hint" id="pzHint">tap a tile next to the empty spot to slide it</p>
    <div class="polaroid reveal" id="puzzlePhoto" style="--rot:-2deg"><div class="tape"></div>
      <img src="assets/cake.jpg" alt="20 & glowing">
      <div class="cap">20 & glowing ✨</div>
    </div>
  </section>

  <!-- ============ PAGE 8 ============ -->
  <section class="page" id="p8">
    <h2>💝 a little gallery, just for you</h2>
    <p class="sub">tap every card to unlock the memories… one of them sings 🎵</p>
    <div class="gallery" id="gallery"></div>
  </section>

  <!-- ============ PAGE 9 ============ -->
  <section class="page" id="p9">
    <div class="card-panel">
      <h2>two tiny questions 🥺</h2>
      <div class="q-block">
        <p class="sub" style="font-size:24px;color:var(--deep)">1 — do you like it? 🎀</p>
        <div class="yn-row" style="margin-top:10px">
          <button class="big-btn" id="likeYes">Yes 💖</button>
          <button class="big-btn" id="likeNo" style="background:linear-gradient(145deg,#cbb6c0,#a992a0)">No 🙈</button>
        </div>
        <div id="likeMsg" class="sub" style="font-size:24px;min-height:30px;margin-top:8px"></div>
      </div>
      <div class="q-block">
        <p class="sub" style="font-size:24px;color:var(--deep)">2 — rate this surprise from 1 to 10 💯</p>
        <div class="hearts-row" id="rateRow"></div>
        <div id="rateMsg"></div>
      </div>
      <div id="finale">
        <div class="big">HAPPY BIRTHDAY<br>SHRII 🎂💖</div>
        <div class="made">made with all my heart, just for you ♡</div>
      </div>
    </div>
  </section>

</main>

<nav id="controls">
  <button id="prevBtn" aria-label="previous">←</button>
  <button id="nextBtn" aria-label="next">→</button>
</nav>

<canvas id="fx"></canvas>

<script>
"use strict";
/* ================= helpers ================= */
const $=s=>document.querySelector(s), $$=s=>[...document.querySelectorAll(s)];
const rand=(a,b)=>a+Math.random()*(b-a);
const ri=(a,b)=>Math.round(rand(a,b));

/* ================= audio engine (all synthesized) ================= */
let AC=null;
function ac(){ if(!AC){AC=new (window.AudioContext||window.webkitAudioContext)();} if(AC.state==='suspended')AC.resume(); return AC; }
function tone(f,dur,{type='sine',vol=.2,when=0,glide}={}){
  const c=ac(),t=c.currentTime+when,o=c.createOscillator(),g=c.createGain();
  o.type=type;o.frequency.setValueAtTime(f,t);
  if(glide)o.frequency.exponentialRampToValueAtTime(glide,t+dur);
  g.gain.setValueAtTime(0,t);g.gain.linearRampToValueAtTime(vol,t+.015);
  g.gain.exponentialRampToValueAtTime(.0001,t+dur);
  o.connect(g).connect(c.destination);o.start(t);o.stop(t+dur+.05);
}
function noise(dur,{vol=.25,when=0,from=800,to=200}={}){
  const c=ac(),t=c.currentTime+when,len=Math.max(1,(dur*c.sampleRate)|0),
  buf=c.createBuffer(1,len,c.sampleRate),d=buf.getChannelData(0);
  for(let i=0;i<len;i++)d[i]=Math.random()*2-1;
  const src=c.createBufferSource();src.buffer=buf;
  const f=c.createBiquadFilter();f.type='bandpass';
  f.frequency.setValueAtTime(from,t);f.frequency.exponentialRampToValueAtTime(Math.max(40,to),t+dur);
  const g=c.createGain();g.gain.setValueAtTime(vol,t);g.gain.exponentialRampToValueAtTime(.0001,t+dur);
  src.connect(f).connect(g).connect(c.destination);src.start(t);
}
const sfx={
  tick(){tone(700,.08,{type:'triangle',vol:.08});},
  pop(){noise(.16,{vol:.3,from:1600,to:300});tone(300,.12,{type:'triangle',vol:.15,glide:90});},
  bonk(){tone(170,.14,{type:'square',vol:.12,glide:60});noise(.09,{vol:.14,from:500,to:120});},
  whoosh(){noise(.8,{vol:.3,from:300,to:2400});},
  slide(){tone(420,.09,{type:'triangle',vol:.1,glide:560});},
  tada(){[523,659,784,1047].forEach((f,i)=>tone(f,.5,{type:'triangle',vol:.16,when:i*.09}));},
  giggle(){[600,750,900].forEach((f,i)=>tone(f,.12,{type:'sine',vol:.12,when:i*.08}));},
};
function melody(){ /* music-box happy birthday */
  const B=.42,seq=[[392,.75],[392,.25],[440,1],[392,1],[523.25,1],[493.88,1.8],
  [392,.75],[392,.25],[440,1],[392,1],[587.33,1],[523.25,1.8],
  [392,.75],[392,.25],[783.99,1],[659.25,1],[523.25,1],[493.88,1],[440,1.8],
  [698.46,.75],[698.46,.25],[659.25,1],[523.25,1],[587.33,1],[523.25,2]];
  let t=0;
  for(const [f,b] of seq){
    tone(f,b*B*1.05,{type:'sine',vol:.16,when:t});
    tone(f*2,b*B*.8,{type:'sine',vol:.05,when:t});
    tone(f*4,.1,{type:'sine',vol:.03,when:t});
    t+=b*B;
  }
  return t;
}

/* ================= fx canvas : confetti / sparks / notes / fireworks ================= */
const fx=$('#fx'),fctx=fx.getContext('2d');let P=[];
function sizeFx(){fx.width=innerWidth*devicePixelRatio;fx.height=innerHeight*devicePixelRatio;fctx.setTransform(devicePixelRatio,0,0,devicePixelRatio,0,0);}
sizeFx();addEventListener('resize',sizeFx);
const COLORS=['#ff7fae','#ffb9d0','#e0356f','#ffd36b','#fff0f6','#f786ad','#e8a53c'];
function burst(x,y,n=26,{speed=7,types=['rect','dot'],grav=.18}={}){
  for(let i=0;i<n;i++){
    const a=rand(0,Math.PI*2),s=rand(speed*.3,speed);
    P.push({x,y,vx:Math.cos(a)*s,vy:Math.sin(a)*s-s*0.4,g:grav,life:1,dec:rand(.012,.028),
      type:types[ri(0,types.length-1)],c:COLORS[ri(0,COLORS.length-1)],r:rand(3,7),rot:rand(0,6),vr:rand(-.25,.25)});
  }
}
function confettiRain(n=80){
  for(let i=0;i<n;i++)P.push({x:rand(0,innerWidth),y:rand(-80,-10),vx:rand(-1,1),vy:rand(1.5,4),g:.05,life:1,dec:rand(.004,.009),type:'rect',c:COLORS[ri(0,COLORS.length-1)],r:rand(3,7),rot:rand(0,6),vr:rand(-.2,.2)});
}
function noteAt(x,y){P.push({x,y,vx:rand(-.6,.6),vy:rand(-2.2,-1.2),g:-.005,life:1,dec:.008,type:'note',c:COLORS[ri(0,3)],r:rand(14,24),rot:rand(-.4,.4),vr:.01});}
let fwTimer=null;
function fireworks(sec=5){
  const end=Date.now()+sec*1000;
  clearInterval(fwTimer);
  fwTimer=setInterval(()=>{
    if(Date.now()>end){clearInterval(fwTimer);return;}
    const x=rand(innerWidth*.15,innerWidth*.85),y=rand(innerHeight*.12,innerHeight*.5);
    burst(x,y,42,{speed:8,types:['dot','spark'],grav:.12});
    tone(rand(300,700),.2,{type:'triangle',vol:.05});
  },420);
}
(function loop(){
  requestAnimationFrame(loop);
  fctx.clearRect(0,0,innerWidth,innerHeight);
  if(!P.length)return;
  P=P.filter(p=>p.life>0&&p.y<innerHeight+60);
  for(const p of P){
    p.x+=p.vx;p.y+=p.vy;p.vy+=p.g;p.life-=p.dec;p.rot+=p.vr;
    fctx.save();fctx.globalAlpha=Math.max(0,p.life);fctx.translate(p.x,p.y);fctx.rotate(p.rot);fctx.fillStyle=p.c;
    if(p.type==='rect'){fctx.fillRect(-p.r,-p.r*.6,p.r*2,p.r*1.2);}
    else if(p.type==='dot'){fctx.beginPath();fctx.arc(0,0,p.r*.7,0,7);fctx.fill();}
    else if(p.type==='spark'){fctx.beginPath();fctx.arc(0,0,p.r*.5,0,7);fctx.shadowColor=p.c;fctx.shadowBlur=10;fctx.fill();}
    else if(p.type==='note'){fctx.font=p.r+'px serif';fctx.fillText('♪',0,0);}
    fctx.restore();
  }
})();

/* ================= petals ================= */
setInterval(()=>{
  const box=$('#petals');
  if(box.childElementCount>26)return;
  const p=document.createElement('div');p.className='petal';
  const s=rand(10,22);
  p.style.cssText=`left:${rand(0,100)}vw;width:${s}px;height:${s*.9}px;--sway:${rand(-18,18)}vw;--spin:${rand(200,700)}deg;animation-duration:${rand(7,13)}s;opacity:${rand(.5,.9)}`;
  p.addEventListener('animationend',()=>p.remove());
  box.appendChild(p);
},650);

/* ================= navigation ================= */
const pages=$$('.page');let cur=0;
const prevBtn=$('#prevBtn'),nextBtn=$('#nextBtn');
const enterHooks={};
function show(i){
  i=Math.max(0,Math.min(pages.length-1,i));
  if(i===cur)return;
  pages.forEach((p,idx)=>{p.classList.toggle('active',idx===i);p.classList.toggle('passed',idx<i);});
  cur=i;prevBtn.disabled=cur===0;nextBtn.disabled=cur===pages.length-1;
  sfx.tick();
  (enterHooks[i]||(()=>{}))();
}
prevBtn.onclick=()=>show(cur-1);
nextBtn.onclick=()=>show(cur+1);
nextBtn.disabled=false;prevBtn.disabled=true;

/* ================= page 1 : gift ================= */
$('#gift').addEventListener('pointerdown',e=>{
  const g=$('#gift');
  if(g.classList.contains('opened'))return;
  g.classList.add('opened');sfx.tada();
  const r=g.getBoundingClientRect();
  burst(r.left+r.width/2,r.top+r.height/2,60,{speed:9,types:['dot','spark','rect']});
  g.querySelector('.hint').textContent='it was always you 💖';
});

/* ================= page 2 : yes / runaway no ================= */
const noBtn=$('#noBtn');let noCount=0;
const teases=['nope 😜','try again!','the button is shy 🙈','just press yes 💖','hehe no escaping 😌'];
function bubble(text,el){
  const r=el.getBoundingClientRect(),b=document.createElement('div');
  b.className='bubble';b.textContent=text;
  b.style.left=Math.max(8,Math.min(innerWidth-150,r.left))+'px';
  b.style.top=Math.max(8,r.top-46)+'px';
  document.body.appendChild(b);setTimeout(()=>b.remove(),1400);
}
function dodge(){
  noCount++;sfx.giggle();
  bubble(teases[Math.min(noCount-1,teases.length-1)],noBtn);
  if(noCount>=5){
    noBtn.style.transform='scale(.5)';noBtn.disabled=true;noBtn.style.opacity=.4;
    return;
  }
  const x=rand(4,70),y=rand(10,75);
  noBtn.style.position='fixed';noBtn.style.left=x+'vw';noBtn.style.top=y+'vh';noBtn.style.zIndex=44;
}
noBtn.addEventListener('pointerenter',e=>{if(e.pointerType==='mouse')dodge();});
noBtn.addEventListener('pointerdown',e=>{e.preventDefault();dodge();});
$('#yesBtn').addEventListener('click',()=>{
  sfx.tada();confettiRain(70);
  const r=$('#yesBtn').getBoundingClientRect();
  burst(r.left+r.width/2,r.top,50,{speed:8});
  setTimeout(()=>show(2),650);
});

/* ================= page 3 : cake ================= */
const tilt=$('#cakeTilt');
$('#p3').addEventListener('pointermove',e=>{
  const r=tilt.getBoundingClientRect(),dx=(e.clientX-(r.left+r.width/2))/r.width,dy=(e.clientY-(r.top+r.height/2))/r.height;
  tilt.style.transform=`rotateY(${dx*14}deg) rotateX(${-dy*10}deg)`;
});
$('#blowBtn').addEventListener('click',()=>{
  const btn=$('#blowBtn');if(btn.disabled)return;btn.disabled=true;btn.style.opacity=.5;
  sfx.whoosh();
  const scene=$('.cake-scene');
  for(let i=0;i<5;i++){
    const w=document.createElement('div');w.className='wind';
    w.style.cssText=`top:${rand(30,70)}%;left:-40px;animation-delay:${i*.12}s;width:${rand(70,140)}px`;
    scene.appendChild(w);setTimeout(()=>w.remove(),1600);
  }
  $$('#cake .flame').forEach((f,i)=>{
    setTimeout(()=>{
      f.classList.add('out');noise(.35,{vol:.12,from:2000,to:300});
      const s=document.createElement('div');s.className='smoke';f.parentElement.appendChild(s);
      setTimeout(()=>s.remove(),1500);
    },500+i*380);
  });
  setTimeout(()=>{
    $('#wishMsg').classList.add('show');sfx.tada();confettiRain(90);
    const r=$('#cake').getBoundingClientRect();
    burst(r.left+r.width/2,r.top+40,70,{speed:9});
  },500+2*380+500);
});

/* ================= page 5 : hammer game ================= */
let mval=0,hammerDone=false;
const mfill=$('#mfill'),mvalEl=$('#mval');
$('#hammerBtn').addEventListener('pointerdown',()=>{
  if(hammerDone)return;
  ac();
  const h=$('#hammerBtn'),t=$('#bonkTarget');
  h.classList.remove('swing');void h.offsetWidth;h.classList.add('swing');
  t.classList.add('squish');setTimeout(()=>t.classList.remove('squish'),130);
  sfx.bonk();
  mval=Math.min(120,mval+ri(8,15));
  mvalEl.textContent=mval;mfill.style.height=(mval/120*100)+'%';
  const r=t.getBoundingClientRect();
  burst(r.left+r.width/2,r.top+r.height/2,8,{speed:4,types:['spark']});
  if(mval>=120){
    hammerDone=true;
    setTimeout(()=>{
      $('#hammerMsg').classList.add('show');
      document.body.classList.add('shake');setTimeout(()=>document.body.classList.remove('shake'),600);
      sfx.pop();tone(90,.7,{type:'sawtooth',vol:.2,glide:40});
      confettiRain(120);
      burst(innerWidth/2,innerHeight/2,90,{speed:11});
      $('#hammerHint').textContent='💥💥💥';
      setTimeout(()=>{ $('#hammerMsg').classList.remove('show'); $('#hammerPhoto').classList.add('show');sfx.tada(); },4600);
    },250);
  }
});

/* ================= page 6 : balloons ================= */
const WORDS=['Hey','Miss','this','is','for','you'];
const BPOS=[{l:4,t:6},{l:36,t:2},{l:68,t:8},{l:12,t:46},{l:44,t:42},{l:74,t:48}];
const BCOL=['#ff7fae','#ffb9d0','#e0356f','#f7a8c4','#ff9d76','#d98cb8'];
let balloonsDone=false;
function buildBalloons(){
  const field=$('#balloonField'),sen=$('#sentence');
  if(field.childElementCount)return;
  WORDS.forEach((w,i)=>{
    const b=document.createElement('div');b.className='balloon';
    b.style.cssText=`left:${BPOS[i].l}%;top:${BPOS[i].t}%;--c:${BCOL[i]};--d:${i*.4}s`;
    b.innerHTML=`<div class="bbody"></div><div class="num">${i+1}</div>`;
    b.addEventListener('pointerdown',()=>popBalloon(b,i));
    field.appendChild(b);
    const s=document.createElement('span');s.textContent=w;sen.appendChild(s);
  });
}
function popBalloon(b,i){
  if(b.classList.contains('popped'))return;
  b.classList.add('popped');sfx.pop();
  const r=b.getBoundingClientRect();
  burst(r.left+r.width/2,r.top+r.height/2,26,{speed:6});
  $$('#sentence span')[i].classList.add('show');
  const popped=$$('#balloonField .balloon.popped').length;
  if(popped===6&&!balloonsDone){
    balloonsDone=true;
    setTimeout(()=>{sfx.tada();confettiRain(60);$('#balloonPhoto').classList.add('show');},700);
  }
}
enterHooks[5]=buildBalloons;

/* ================= page 7 : puzzle ================= */
let tiles=[],blank=8,puzzleDone=false,puzzleLive=false;
function buildPuzzle(){
  if(puzzleLive||puzzleDone)return;puzzleLive=true;
  tiles=[0,1,2,3,4,5,6,7,8];blank=8;
  let last=-1;
  for(let k=0;k<16;k++){
    const nbrs=neighbors(blank),pick=nbrs.filter(n=>n!==last);
    const m=pick[ri(0,pick.length-1)];
    last=blank;tiles[blank]=tiles[m];tiles[m]=8;blank=m;
  }
  renderPuzzle();
}
function neighbors(i){
  const r=Math.floor(i/3),c=i%3,out=[];
  if(r>0)out.push(i-3);if(r<2)out.push(i+3);if(c>0)out.push(i-1);if(c<2)out.push(i+1);
  return out;
}
function renderPuzzle(){
  const g=$('#puzzle');g.innerHTML='';
  tiles.forEach((v,i)=>{
    const d=document.createElement('div');
    if(v===8){d.className='tile blank';}
    else{
      d.className='tile';
      const r=Math.floor(v/3),c=v%3;
      d.style.backgroundPosition=`${c*50}% ${r*50}%`;
      d.addEventListener('pointerdown',()=>tryMove(i));
    }
    g.appendChild(d);
  });
}
function tryMove(i){
  if(puzzleDone)return;
  if(!neighbors(blank).includes(i))return;
  tiles[blank]=tiles[i];tiles[i]=8;blank=i;sfx.slide();
  renderPuzzle();
  if(tiles.every((v,idx)=>v===idx))winPuzzle();
}
function winPuzzle(){
  puzzleDone=true;sfx.tada();
  $('#pzHint').textContent='💥 solved!!';
  $$('#puzzle .tile').forEach(t=>{
    t.style.setProperty('--tx',rand(-260,260)+'px');
    t.style.setProperty('--ty',rand(-300,160)+'px');
    t.style.setProperty('--rz',rand(-340,340)+'deg');
    t.classList.add('blast');
  });
  const r=$('#puzzle').getBoundingClientRect();
  burst(r.left+r.width/2,r.top+r.height/2,70,{speed:9});
  confettiRain(70);
  setTimeout(()=>{ $('#puzzle').style.display='none'; $('#puzzlePhoto').classList.add('show'); },950);
}
enterHooks[6]=buildPuzzle;

/* ================= page 8 : gallery ================= */
const GALLERY=[
  {src:'assets/portrait.jpg',cap:'🥰'},
  {src:'assets/face.jpg',cap:'💘'},
  {src:'assets/beige.jpg',cap:'🎂'},
  {src:'assets/forest.jpg',cap:'🌫️'},
  {src:'assets/cake.jpg',cap:'✨'},
  {src:'assets/collage.jpg',cap:'🎵',song:true},
];
let galleryBuilt=false,songPlayed=false;
function buildGallery(){
  if(galleryBuilt)return;galleryBuilt=true;
  const g=$('#gallery');
  GALLERY.forEach((it,i)=>{
    const c=document.createElement('div');c.className='gcard';
    c.innerHTML=`<div class="ginner">
      <div class="gface back">${it.song?'🎵':'💗'}</div>
      <div class="gface front"><img src="${it.src}" alt=""></div>
      ${it.song?'<div class="songbadge">🎵 tap for a song</div>':''}
    </div>`;
    c.addEventListener('click',()=>{
      c.classList.toggle('flip');sfx.pop();
      if(it.song&&c.classList.contains('flip')&&!songPlayed){
        songPlayed=true;
        const notes=()=>setInterval(()=>{const q=c.getBoundingClientRect();noteAt(q.left+rand(0,q.width),q.top+rand(0,q.height));},300);
        let iv=notes();
        const a=new Audio('assets/song.mp3'); /* optional real song; melody fallback */
        a.addEventListener('ended',()=>clearInterval(iv));
        a.addEventListener('error',()=>{
          clearInterval(iv);const d=melody();iv=notes();setTimeout(()=>clearInterval(iv),d*1000);
        });
        a.play().catch(()=>{});
      }
    });
    g.appendChild(c);
    setTimeout(()=>c.classList.add('in'),200+i*260);
  });
}
enterHooks[7]=buildGallery;

/* ================= page 9 : questions ================= */
$('#likeYes').addEventListener('click',()=>{
  sfx.tada();confettiRain(80);
  const r=$('#likeYes').getBoundingClientRect();
  burst(r.left+r.width/2,r.top,60,{speed:8});
  $('#likeMsg').textContent='I knew it 🥰💖';
});
let likeNoN=0;
$('#likeNo').addEventListener('pointerdown',e=>{
  e.preventDefault();likeNoN++;sfx.giggle();
  bubble(['hmm? 😏','are you sure?? 🥺','okay I will take that as a yes 😌'][Math.min(likeNoN-1,2)],$('#likeNo'));
  if(likeNoN>=3){$('#likeNo').style.opacity=.35;$('#likeNo').disabled=true;$('#likeMsg').textContent='the No button quit its job 😌💖';}
});
const rateRow=$('#rateRow');let rated=false;
for(let i=1;i<=10;i++){
  const b=document.createElement('button');b.textContent='💖';b.dataset.n=i;
  b.addEventListener('click',()=>{
    rated=true;
    $$('#rateRow button').forEach(x=>x.classList.toggle('on',+x.dataset.n<=i));
    sfx.tada();confettiRain(i*14);
    burst(innerWidth/2,innerHeight*.6,i*6,{speed:8});
    const msg=i<=5?'aww… next time I will do even better 🥺':i<=8?'yayyy glad you liked it 💖':'10/10!! you just made my whole year 🎆';
    $('#rateMsg').textContent=msg;
    setTimeout(()=>{ $('#finale').classList.add('show'); fireworks(6); confettiRain(120); },900);
  });
  rateRow.appendChild(b);
}
</script>
</body>
</html>
