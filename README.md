<!doctype html>
<html lang="zh-CN">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>神秘复苏 · 整合包</title>
<style>
:root{
  --bg:#07070a; --panel:rgba(18,18,24,.86); --line:rgba(190,32,44,.38);
  --red:#c31b2b; --red2:#ff4a5e; --ink:#d9d5cd; --dim:#8a8680; --gold:#c9a227;
  --cyan:#5fd3c8;
}
*{box-sizing:border-box}
html,body{height:100%}
body{
  margin:0; background:
    radial-gradient(900px 600px at 15% -10%, rgba(195,27,43,.18), transparent 60%),
    radial-gradient(800px 500px at 110% 110%, rgba(95,211,200,.10), transparent 60%),
    var(--bg);
  color:var(--ink);
  font-family:"PingFang SC","Microsoft YaHei","Noto Sans SC",system-ui,sans-serif;
  overflow:hidden;
}
body::after{
  content:""; position:fixed; inset:0; pointer-events:none; z-index:99;
  background:repeating-linear-gradient(to bottom,rgba(255,255,255,.022) 0 1px,transparent 1px 3px);
  mix-blend-mode:overlay;
}
.app{
  display:grid; grid-template-columns:250px 1fr 240px;
  gap:14px; padding:14px; height:100vh;
}
.panel{
  background:var(--panel); border:1px solid var(--line); border-radius:14px;
  padding:14px; backdrop-filter:blur(10px);
  box-shadow:0 0 0 1px rgba(0,0,0,.6), 0 18px 40px rgba(0,0,0,.55), inset 0 0 40px rgba(195,27,43,.05);
  overflow:auto;
}
.panel::-webkit-scrollbar,.stage::-webkit-scrollbar,#log::-webkit-scrollbar{width:6px}
.panel::-webkit-scrollbar-thumb,.stage::-webkit-scrollbar-thumb,#log::-webkit-scrollbar-thumb{background:rgba(195,27,43,.5);border-radius:3px}
h1,h2{margin:0;font-weight:600}
.brand{
  font-size:15px; letter-spacing:.32em; color:var(--red2);
  text-shadow:0 0 14px rgba(255,74,94,.55); margin-bottom:2px;
}
.sub{font-size:11px; color:var(--dim); letter-spacing:.22em; margin-bottom:16px}
.label{font-size:10px; letter-spacing:.2em; color:var(--dim); margin:14px 0 6px}
.big{font-size:30px; font-weight:700; color:var(--red2); text-shadow:0 0 18px rgba(255,74,94,.5); line-height:1}
.unit{font-size:11px;color:var(--dim);margin-left:4px}
.bar{height:6px;border-radius:3px;background:rgba(255,255,255,.07);overflow:hidden;margin-top:8px}
.bar > i{
  display:block;height:100%;width:0%;
  background:linear-gradient(90deg,var(--red),var(--red2));
  box-shadow:0 0 12px rgba(255,74,94,.75); transition:width .5s ease;
}
.row{display:flex;justify-content:space-between;font-size:13px;padding:5px 0;border-bottom:1px dashed rgba(255,255,255,.06)}
.row span:last-child{color:var(--gold);font-variant-numeric:tabular-nums}
.stage{
  background:var(--panel); border:1px solid var(--line); border-radius:14px;
  display:flex; flex-direction:column; overflow:hidden; min-height:0;
  box-shadow:0 0 0 1px rgba(0,0,0,.6), 0 18px 40px rgba(0,0,0,.55);
}
.top{
  padding:12px 18px; border-bottom:1px solid var(--line);
  display:flex; justify-content:space-between; align-items:center; flex-shrink:0;
}
.top .loc{font-size:12px;color:var(--dim);letter-spacing:.14em}
.top .cd{font-size:13px;color:var(--red2);font-variant-numeric:tabular-nums;letter-spacing:.1em}
#log{flex:1;overflow:auto;padding:20px 22px;display:flex;flex-direction:column;gap:14px}
.msg{max-width:82%;animation:in .35s ease both}
@keyframes in{from{opacity:0;transform:translateY(10px)}to{opacity:1;transform:none}}
.msg .who{font-size:11px;letter-spacing:.18em;color:var(--cyan);margin-bottom:5px}
.msg .body{
  font-size:14.5px;line-height:1.85;white-space:pre-wrap;
  padding:11px 15px;border-radius:12px;
  background:rgba(255,255,255,.045); border:1px solid rgba(255,255,255,.07);
}
.msg.me{align-self:flex-end}
.msg.me .who{color:var(--red2);text-align:right}
.msg.me .body{background:rgba(195,27,43,.14);border-color:rgba(195,27,43,.42)}
.msg.sys{max-width:100%;align-self:center}
.msg.sys .body{
  background:transparent;border:1px dashed rgba(201,162,39,.4);
  color:var(--gold);font-size:12.5px;letter-spacing:.1em;text-align:center;
}
.bottom{padding:12px 18px 16px;border-top:1px solid var(--line);flex-shrink:0}
#opts{display:flex;flex-direction:column;gap:8px}
.opt{
  text-align:left;padding:11px 15px;font-size:14px;cursor:pointer;
  background:rgba(255,255,255,.035);color:var(--ink);
  border:1px solid rgba(255,255,255,.1);border-radius:10px;
  transition:.18s;font-family:inherit;width:100%;
}
.opt:hover{background:rgba(195,27,43,.2);border-color:var(--red2);transform:translateX(4px)}
.opt b{color:var(--red2);margin-right:8px}
.opt:disabled{opacity:.4;cursor:not-allowed;transform:none}
.inputbar{display:flex;gap:8px;margin-top:10px}
.inputbar input{
  flex:1;padding:11px 14px;border-radius:10px;font-size:14px;font-family:inherit;
  background:rgba(255,255,255,.04);border:1px solid rgba(255,255,255,.1);color:var(--ink);outline:none;
}
.inputbar input:focus{border-color:var(--red2);box-shadow:0 0 0 3px rgba(195,27,43,.16)}
.inputbar button{
  padding:0 20px;border-radius:10px;cursor:pointer;font-family:inherit;font-size:14px;
  background:linear-gradient(180deg,var(--red),#8d0f1e);color:#fff;border:0;
  box-shadow:0 6px 18px rgba(195,27,43,.4);
}
.card{
  border:1px solid rgba(255,255,255,.08);border-radius:10px;padding:9px 11px;
  margin-bottom:8px;cursor:pointer;font-size:13px;transition:.18s;
}
.card:hover{border-color:var(--red2);background:rgba(195,27,43,.1)}
.card small{display:block;color:var(--dim);font-size:11px;margin-top:3px}
.tag{
  display:inline-block;font-size:10px;padding:2px 7px;border-radius:20px;
  border:1px solid rgba(95,211,200,.4);color:var(--cyan);margin:3px 4px 0 0;
}
.tag.red{border-color:rgba(255,74,94,.45);color:var(--red2)}
#aiBtn{width:100%;text-align:left;padding:10px 12px}
#aiBtn.on{border-color:rgba(95,211,200,.6);color:var(--cyan);background:rgba(95,211,200,.08)}
.typing .body::after{
  content:"…"; animation:blink 1s infinite;
}
@keyframes blink{50%{opacity:.2}}
@media(max-width:900px){
  .app{grid-template-columns:1fr;grid-template-rows:auto 1fr auto;padding:8px;gap:8px;height:100dvh}
  .panel.left{order:2;max-height:180px}
  .panel.right{order:3;display:block;max-height:150px}
  .stage{order:1;min-height:0}
  .msg{max-width:92%}
}
</style>
</head>
<body>
<div class="app">

  <aside class="panel left">
    <div class="brand">神秘复苏</div>
    <div class="sub">驭鬼者档案 · 001</div>

    <div class="label">代号</div>
    <div style="font-size:17px;color:var(--gold);letter-spacing:.1em">鬼绳</div>

    <div class="label">熵值</div>
    <div class="big"><span id="s-ent">3</span><span class="unit">/10</span></div>

    <div class="label">复苏度</div>
    <div class="bar"><i id="s-rev-bar"></i></div>
    <div style="font-size:12px;color:var(--dim);margin-top:6px"><span id="s-rev">0</span>%</div>

    <div class="label">装备</div>
    <div class="row"><span>诡钱</span><span id="s-money">0</span></div>
    <div class="row"><span>鬼烛</span><span id="s-candle">1</span></div>
    <div class="row"><span>替死娃娃</span><span id="s-doll">0</span></div>

    <div class="label">状态</div>
    <div class="row"><span>位置</span><span id="s-loc" style="color:var(--ink);font-size:12px">七中·三楼</span></div>
    <div class="row"><span>登记</span><span style="color:var(--dim)">未登记</span></div>

    <div class="label">对话模式</div>
    <button id="aiBtn" class="opt">预设台词 · 点击开启 AI</button>
  </aside>

  <main class="stage">
    <div class="top">
      <div class="loc" id="t-loc">大昌市第七中学 · 晚自习前</div>
      <div class="cd" id="t-cd">倒计时 --</div>
    </div>
    <div id="log"></div>
    <div class="bottom">
      <div id="opts"></div>
      <div class="inputbar">
        <input id="free" placeholder="自由行动：输入你要做的事…" autocomplete="off">
        <button id="send">执行</button>
      </div>
    </div>
  </main>

  <aside class="panel right">
    <div class="label" style="margin-top:0">在场角色</div>
    <div class="card" data-k="zhou">周正<small>鬼婴 · 大昌市前负责人</small></div>
    <div class="card" data-k="yang">杨间<small>鬼眼 · 现任负责人</small></div>
    <div class="card" data-k="liu">刘小雨<small>接线员 · 国际刑警</small></div>

    <div class="label">世界档案</div>
    <div class="card" data-k="law">三条铁律<small>灵异世界底层规则</small></div>
    <div class="card" data-k="grade">危害等级<small>C / B / A / S / X</small></div>
    <div class="card" data-k="ent">熵值体系<small>驭鬼者分级与复苏</small></div>
    <div class="card" data-k="knock">敲门鬼<small>A级档案 · 七中</small></div>
  </aside>

</div>

<script>
/* ================= 状态 ================= */
const S = {
  ent:3, rev:0, money:0, candle:1, doll:0,
  loc:'七中·三楼教室', cd:0,
  lock:false, busy:false, dead:false,
  entBoosted:false, breakinPlayed:false, afterPlayed:false,
  currentNode:'start',
  aiMode:false,
  aiEndpoint:'/api/chat'
};

/* 供 AI 使用的对话上下文，最多保留 30 条 */
const messages = [];

const el = id => document.getElementById(id);
const log = el('log'), opts = el('opts');
const sleep = ms => new Promise(r => setTimeout(r, ms));

/* ================= 存档 ================= */
function save(){
  try{
    localStorage.setItem('ms_save', JSON.stringify({
      ent:S.ent, rev:S.rev, money:S.money, candle:S.candle, doll:S.doll,
      loc:S.loc, dead:S.dead, entBoosted:S.entBoosted,
      breakinPlayed:S.breakinPlayed, afterPlayed:S.afterPlayed,
      currentNode:S.currentNode, aiMode:S.aiMode
    }));
  }catch(e){}
}
function load(){
  try{
    const raw = localStorage.getItem('ms_save');
    return raw ? JSON.parse(raw) : null;
  }catch(e){ return null; }
}

/* ================= 渲染 ================= */
function render(){
  el('s-ent').textContent = S.ent.toFixed(1).replace('.0','');
  el('s-rev').textContent = S.rev;
  el('s-rev-bar').style.width = Math.min(100, S.rev) + '%';
  el('s-money').textContent = S.money;
  el('s-candle').textContent = S.candle;
  el('s-doll').textContent = S.doll;
  el('s-loc').textContent = S.loc;
  el('t-loc').textContent = S.loc;
  el('t-cd').textContent = S.cd > 0 ? '倒计时 ' + S.cd + 's' : '倒计时 --';
}

/* ================= 打字机队列 ================= */
let sayQueue = Promise.resolve();
function say(who, text, cls){
  // 记录对话上下文（排除旁白/系统）
  if (cls !== 'sys' && who !== '旁白' && who !== '系统' && who !== '档案'){
    messages.push({ name: who, text, self: who === '你' });
    if (messages.length > 30) messages.shift();
  }

  sayQueue = sayQueue.then(() => new Promise(async (resolve) => {
    const box = document.createElement('div');
    box.className = 'msg ' + (cls || (who === '你' ? 'me' : 'npc'));
    box.innerHTML = '<div class="who"></div><div class="body"></div>';
    log.appendChild(box);
    box.querySelector('.who').textContent = who;
    const body = box.querySelector('.body');
    const step = text.length > 200 ? 6 : 10;
    for (let i = 0; i < text.length; i++){
      body.textContent += text[i];
      log.scrollTop = log.scrollHeight;
      await sleep(step);
    }
    log.scrollTop = log.scrollHeight;
    resolve();
  }));
  return sayQueue;
}

/* ================= 选项 ================= */
function setOpts(list){
  opts.innerHTML = '';
  if (S.dead || !list || !list.length){
    const b = document.createElement('button');
    b.className = 'opt';
    b.innerHTML = '<b>↻</b>重新开始';
    b.onclick = () => { localStorage.removeItem('ms_save'); location.reload(); };
    opts.appendChild(b);
    return;
  }
  list.forEach((o, i) => {
    const b = document.createElement('button');
    b.className = 'opt';
    b.innerHTML = '<b>' + (i + 1) + '</b>' + o.t;
    b.onclick = () => pick(o);
    opts.appendChild(b);
  });
}

/* ================= 倒计时 ================= */
let timer = null;
function startCd(sec, onEnd){
  clearInterval(timer);
  S.cd = sec; render();
  timer = setInterval(() => {
    if (S.dead || S.busy) return;
    S.cd--; render();
    if (S.cd <= 0){
      clearInterval(timer); S.cd = 0; render();
      if (onEnd) onEnd();
    }
  }, 1000);
}
function stopCd(){ clearInterval(timer); S.cd = 0; render(); }

/* ================= 效果 ================= */
function applyEff(eff){
  if (!eff || S.dead) return;
  if (eff.rev){
    S.rev = Math.min(100, S.rev + eff.rev);
    if (S.rev >= 60 && !S.entBoosted){
      S.entBoosted = true;
      S.ent = Math.min(10, +(S.ent + 0.5).toFixed(1));
    }
  }
  if (eff.ent) S.ent = Math.min(10, +(S.ent + eff.ent).toFixed(1));
  if (eff.money) S.money += eff.money;
  if (eff.candle) S.candle += eff.candle;
  if (eff.doll) S.doll += eff.doll;
  if (S.rev >= 100 && !S.dead){
    S.dead = true;
    stopCd();
    say('旁白', '复苏到了临界点。你右手整条手臂都变成了青色。黑绳从手腕里钻出来，缠住你的脖子。', 'sys');
    say('旁白', '——驭鬼者鬼绳，死亡。体内厉鬼脱出。', 'sys');
    setTimeout(() => setOpts([]), 1800);
  }
  render();
  save();
}

/* ================= 剧情节点 ================= */
const NODES = {
  start: {
    lines: [
      ['旁白','2018年上旬，大昌市第七中学。晚自习前的灵异宣传课，讲台上站着国际刑警周正。走廊的灯一盏一盏灭过来。','sys'],
      ['周正','今天只讲一件事。鬼杀人是按规律的。'],
      ['周正','找到规律，你就能活。找不到，你就是下一间。'],
      ['旁白','咚。咚咚。走廊尽头传来敲击声，三长两短。','sys'],
      ['旁白','墙皮以肉眼可见的速度剥落，白灰簌簌往下掉。教室里的灯开始闪。','sys'],
      ['周正','*把一台卫星定位手机按在你桌上，没有看你。*\n鬼绳。三秒。'],
      ['周正','*回头看了你左手腕一眼。*\n……你已经有了。那你比我当年强。']
    ],
    cd: 40, cdEnd: 'breakin',
    opts: [
      { t:'抓起卫星手机，蹲到课桌底下，先不出声。', to:'hide', eff:{ rev:2 } },
      { t:'冲上去拉住那个朝门口走的同学，把他按在地上。', to:'pull', eff:{ rev:4 } },
      { t:'跟着周正走向门口，问他规律到底是什么。', to:'follow', eff:{ rev:1 } },
      { t:'从后门跑出去，往楼梯方向走，离开这层楼。', to:'run', eff:{ rev:0 } },
      { t:'抬起左手腕，让黑绳先出来。', to:'gear', eff:{ rev:6 } }
    ]
  },
  hide: {
    lines: [
      ['旁白','你滑到课桌底下，手机贴着胸口。敲击声停在门外。','sys'],
      ['同学','*站在门边，脸朝着门，一动不动。*\n……有人吗。'],
      ['旁白','敲门鬼的规律：敲第一道门，死一个人。它已经敲过三间。','sys'],
      ['周正','*没有回头。*\n第四间是这间。它敲第二下之前，谁出声谁先死。']
    ],
    cd: 20, cdEnd: 'breakin',
    opts: [
      { t:'屏住呼吸，一动不动，等它敲第二下。', to:'breakin', eff:{ rev:2 } },
      { t:'用黑绳把门口那个同学拽回来。', to:'rope', eff:{ rev:8 } },
      { t:'把手机举起来，接通里面的接线员。', to:'call', eff:{ rev:1 } }
    ]
  },
  pull: {
    lines: [
      ['旁白','你一把把那个同学按在地上。他挣扎，眼睛是空的。','sys'],
      ['同学','*喉咙里发出不属于他的声音。*\n放开。它在叫我。'],
      ['周正','*已经站在门口。*\n你救了一个。剩下三个呢。'],
      ['旁白','敲门声第二次响起。三长两短。这次更近。','sys']
    ],
    cd: 18, cdEnd: 'breakin',
    opts: [
      { t:'松手，退到墙角，让周正去开门。', to:'follow', eff:{ rev:2 } },
      { t:'把他按死在地上，用黑绳捆住他的手腕。', to:'rope', eff:{ rev:9 } },
      { t:'把剩下三个同学往教室后面赶。', to:'run', eff:{ rev:3 } }
    ]
  },
  follow: {
    lines: [
      ['周正','*手按在门把上，没有回头。*\n规律你记着了。'],
      ['周正','*推开门。*\n我拖它三秒。三秒之后你没捆住它，就别管我了，往楼上跑。'],
      ['旁白','门开了。走廊里站着一个穿黑色长衫的老人，满脸尸斑，青黑色的鬼域贴着地面漫过来。','sys']
    ],
    cd: 10, cdEnd: 'breakin',
    opts: [
      { t:'黑绳出手，捆住它的手腕。', to:'rope', eff:{ rev:12 } },
      { t:'拉住周正的衣角，把他往回拖。', to:'zheng', eff:{ rev:5 } },
      { t:'转身就跑，往楼上冲。', to:'run', eff:{ rev:0 } }
    ]
  },
  run: {
    lines: [
      ['旁白','你从后门冲出去，走廊的灯在身后一格一格灭掉。','sys'],
      ['旁白','楼梯口站着一个人，左眼在暗处泛着一点不属于活人的光。','sys'],
      ['杨间','*把手机递过来。*\n没对接人吧。这个给你，里面有刘小雨。'],
      ['杨间','*收回手，看了你一眼。*\n熵值多少。']
    ],
    cd: 30, cdEnd: 'breakin',
    opts: [
      { t:'“三。”接过手机。', to:'yang', eff:{ rev:2 } },
      { t:'“楼上还有人。”掉头往回走。', to:'back', eff:{ rev:5 } },
      { t:'“你先告诉我，周正会不会死。”', to:'askzheng', eff:{ rev:1 } }
    ]
  },
  gear: {
    lines: [
      ['旁白','你抬起左手腕。黑绳从皮肤下钻出来，在半空里绷直，像一条活着的蛇。','sys'],
      ['周正','*眼睛亮了一下。*\n三秒。你比我当年准。'],
      ['旁白','门外的敲击声停了。整层楼安静下来。它在等回应。','sys']
    ],
    cd: 15, cdEnd: 'breakin',
    opts: [
      { t:'推开门，把黑绳甩出去。', to:'rope', eff:{ rev:14 } },
      { t:'先不出手，等它敲门，记下规律。', to:'wait', eff:{ rev:4 } },
      { t:'把绳头缠在门把上，封死这扇门。', to:'seal', eff:{ rev:7 } }
    ]
  },
  rope: {
    lines: [
      ['旁白','黑绳抽出去，缠住那只青灰色的手腕。它停住了。','sys'],
      ['周正','*冲上去，腹中传来一阵闷响。*\n三秒。够不够看你。'],
      ['旁白','绳在收紧，右手指尖的青色顺着血管往上爬了一寸。','sys'],
      ['刘小雨','*耳机里一阵电流声。*\n这里是接线员刘小雨。代号鬼绳，档案刚建好。']
    ],
    cd: 12, cdEnd: 'after',
    opts: [
      { t:'“七中，三楼走廊，敲门鬼。快。”', to:'after', eff:{ rev:6 } },
      { t:'再收紧一寸，把它往鬼域外面拖。', to:'after', eff:{ rev:11 } }
    ]
  },
  call: {
    lines: [
      ['刘小雨','*耳机里先是一阵电流，然后是键盘声。*\n这里是接线员刘小雨。'],
      ['刘小雨','代号鬼绳，档案刚建好。熵值三，未登记。'],
      ['刘小雨','*键盘声停了。*\n你说位置，我给情报。别报真名。']
    ],
    cd: 25, cdEnd: 'breakin',
    opts: [
      { t:'“七中，三楼。它在敲第四间。”', to:'after', eff:{ rev:1 } },
      { t:'“先告诉我，敲第几下会死人。”', to:'after', eff:{ rev:2 } }
    ]
  },
  zheng: {
    lines: [
      ['旁白','你拽住周正的衣角。他没动。','sys'],
      ['周正','*很平静。*\n放手。'],
      ['周正','我死之后，我肚子里的东西会出来。到时候别管我，跑。'],
      ['旁白','鬼域漫过门槛，青黑色贴着地面，把灯一寸一寸吃掉。','sys']
    ],
    cd: 8, cdEnd: 'breakin',
    opts: [
      { t:'松手，退后两步。', to:'after', eff:{ rev:3 } },
      { t:'把黑绳缠在他手腕上，拖他回来。', to:'after', eff:{ rev:10 } }
    ]
  },
  yang: {
    lines: [
      ['杨间','*点头，不意外。*\n三，还有一年半。'],
      ['杨间','*往前走了一步。*\n记住，用得越狠，死得越快。但不用，现在就死。'],
      ['刘小雨','*耳机接通。*\n鬼绳，听到回话。你在几楼。']
    ],
    cd: 20, cdEnd: 'after',
    opts: [
      { t:'“三楼。周正还在里面。”', to:'after', eff:{ rev:2 } },
      { t:'“楼下还有人吗。”', to:'after', eff:{ rev:1 } }
    ]
  },
  back: {
    lines: [
      ['杨间','*没有拦你。*\n楼上那个，救不回来。'],
      ['杨间','*看着你的背影。*\n但你去，我就去。'],
      ['旁白','三楼走廊的灯已经全灭了。只剩鬼域里那一点青黑色的光。','sys']
    ],
    cd: 10, cdEnd: 'after',
    opts: [
      { t:'冲进教室。', to:'after', eff:{ rev:8 } },
      { t:'停在门口，先看规律。', to:'after', eff:{ rev:3 } }
    ]
  },
  askzheng: {
    lines: [
      ['杨间','*沉默了几秒。*\n会。'],
      ['杨间','他把手机给过我一次。现在我给你。'],
      ['旁白','楼上传来一声闷响，像有什么东西从里面裂开了。','sys']
    ],
    cd: 15, cdEnd: 'after',
    opts: [
      { t:'转身往上跑。', to:'after', eff:{ rev:6 } },
      { t:'“那你呢，你死过几次。”', to:'after', eff:{ rev:1 } }
    ]
  },
  wait: {
    lines: [
      ['旁白','你没出手。敲击声第三次响起，三长两短。这次你数清了间隔。','sys'],
      ['周正','*低声。*\n它每敲一间，停七秒。七秒里谁都应声，谁先死。'],
      ['旁白','第七秒过去，门外的青黑色退了一寸。','sys']
    ],
    cd: 14, cdEnd: 'after',
    opts: [
      { t:'趁这一寸，把门封死。', to:'seal', eff:{ rev:5 } },
      { t:'记下七秒，往下一个教室推。', to:'after', eff:{ rev:4 } }
    ]
  },
  seal: {
    lines: [
      ['旁白','黑绳在门框上绕了三圈，勒进木头里。门外的东西撞了一下，门没开。','sys'],
      ['周正','*靠着墙慢慢滑下去。*\n聪明。'],
      ['周正','*腹中的闷响越来越密。*\n剩下的事，交给楼上那个人。']
    ],
    cd: 20, cdEnd: 'after',
    opts: [
      { t:'蹲下去扶他。', to:'after', eff:{ rev:6 } },
      { t:'守在门口，不回头。', to:'after', eff:{ rev:4 } }
    ]
  },
  breakin: {
    lines: [
      ['旁白','门被从外面推开。没有声音，只有风。','sys'],
      ['旁白','穿黑色长衫的老人站在门口，满脸尸斑，青黑色的鬼域铺满整条走廊。','sys'],
      ['周正','*挡在前面。*\n跑。'],
      ['旁白','他的后背裂开一道口子，里面有什么东西在动。','sys']
    ],
    cd: 0,
    opts: [
      { t:'黑绳出手。', to:'after', eff:{ rev:15 } },
      { t:'转身往楼上跑。', to:'after', eff:{ rev:0 } },
      { t:'点燃鬼烛。', to:'after', eff:{ rev:2 }, use:'candle' }
    ]
  },
  after: {
    lines: [
      ['旁白','走廊尽头的青黑色散尽了。灯重新亮起来，一盏，两盏。','sys'],
      ['杨间','*站在楼梯口，手里捏着一张死亡名单。*\n醒了。'],
      ['杨间','*把名单对折收进兜里。*\n能走就跟我来。'],
      ['旁白','这段开局到这里。你的熵值、复苏度、装备都在左上角，接下来怎么走，你说。','sys']
    ],
    cd: 0, opts: []
  }
};

/* ================= 推进 ================= */
async function go(key){
  if (S.lock || S.dead) return;

  if (key === 'breakin' && S.breakinPlayed){ go('after'); return; }
  if (key === 'after' && S.afterPlayed){ setOpts([]); return; }

  S.lock = true;
  stopCd();
  S.currentNode = key;
  const n = NODES[key];
  if (!n){ S.lock = false; return; }

  if (key === 'breakin') S.breakinPlayed = true;
  if (key === 'after') S.afterPlayed = true;

  setOpts([]);
  for (const [who, text, cls] of n.lines){
    await say(who, text, cls);
    await sleep(120);
    if (S.dead) break;
  }

  if (S.dead){ S.lock = false; setOpts([]); return; }

  if (n.cd > 0 && n.cdEnd){
    startCd(n.cd, () => {
      if (!S.lock && !S.dead && !S.busy) go(n.cdEnd);
    });
  }
  S.lock = false;
  setOpts(n.opts);
  save();
}

function pick(o){
  if (S.lock || S.busy || S.dead) return;
  if (o.use === 'candle'){
    if (S.candle <= 0){ say('旁白','鬼烛用完了。', 'sys'); return; }
    S.candle--;
  }
  S.busy = true;
  stopCd();
  applyEff(o.eff);
  say('你', o.t);
  setTimeout(() => {
    S.busy = false;
    go(o.to);
  }, 260);
}

/* ================= 预设台词 ================= */
function presetReply(){
  const names = ['杨间', '刘小雨', '周正'];
  const name = names[Math.floor(Math.random() * names.length)];
  const pool = {
    杨间: [
      '先别急着进去。把规则确认清楚，再谈行动。',
      '找规律。找不到，你就是下一间。',
      '用得越狠，死得越快。但不用，现在就死。'
    ],
    刘小雨: [
      '鬼绳，它在走廊中段。倒计时十二秒。',
      '档案里有记录，但被污染过。别全信。',
      '你说位置，我给情报。别报真名。'
    ],
    周正: [
      '鬼杀人是按规律的。记住这一点。',
      '我拖它三秒。三秒之后看你。',
      '别回应敲门声。谁应声，谁先死。'
    ]
  };
  const text = pool[name][Math.floor(Math.random() * pool[name].length)];
  setTimeout(() => say(name, text), 450);
}

/* ================= AI 请求 ================= */
async function askAI(userText){
  if (S.dead || S.lock) return;

  S.busy = true;
  setOpts([]);

  const typing = document.createElement('div');
  typing.className = 'msg npc typing';
  typing.id = 'typing';
  typing.innerHTML = '<div class="who">…</div><div class="body">正在输入</div>';
  log.appendChild(typing);
  log.scrollTop = log.scrollHeight;

  try{
    const res = await fetch(S.aiEndpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        userText,
        history: messages.slice(-10),
        state: { ent: S.ent, rev: S.rev, loc: S.loc, cd: S.cd }
      })
    });

    const data = await res.json();
    if (!res.ok) throw new Error(data.error || ('HTTP ' + res.status));

    document.getElementById('typing')?.remove();

    await say(data.speaker || '杨间', data.text || '（没有回应）');
    applyEff({ rev: 1 });

  }catch(err){
    document.getElementById('typing')?.remove();
    await say('系统', 'AI 请求失败：' + err.message + '。已切回预设模式。', 'sys');
    S.aiMode = false;
    updateAIBtn();
    presetReply();
  }finally{
    S.busy = false;
    save();
  }
}

/* ================= 自由行动 ================= */
const FREE = [
  { k:['绳','捆','绑'], r:'黑绳从手腕里钻出来，绷直。右手指尖又青了一寸。', eff:{ rev:5 } },
  { k:['规律','看','观察','等'], r:'你蹲下来，把耳朵贴在地面上，数敲击的间隔。七秒。', eff:{ rev:2 } },
  { k:['跑','逃','楼梯'], r:'你往楼梯方向退，灯在身后一格一格灭。', eff:{ rev:1 } },
  { k:['周正','救','扶'], r:'周正抬起手挡了一下，没让你靠近。他的后背在渗东西。', eff:{ rev:3 } },
  { k:['手机','接线','刘小雨'], r:'耳机里先是一阵电流，然后是键盘声：“鬼绳，说位置。”', eff:{ rev:1 } },
  { k:['烛','点火'], r:'烛火亮起来，光圈里一寸青黑色退了出去。', eff:{ rev:2 }, use:'candle' }
];

el('send').onclick = doFree;
el('free').addEventListener('keydown', e => { if (e.key === 'Enter') doFree(); });

function doFree(){
  const v = el('free').value.trim();
  if (!v || S.lock || S.busy || S.dead) return;
  el('free').value = '';

  say('你', v);

  if (S.aiMode){
    askAI(v);
    return;
  }

  S.busy = true;
  const hit = FREE.find(f => f.k.some(k => v.includes(k)));
  setTimeout(() => {
    if (hit){
      if (hit.use === 'candle' && S.candle <= 0){
        say('旁白','鬼烛用完了。', 'sys');
        S.busy = false;
        return;
      }
      if (hit.use === 'candle') S.candle--;
      say('旁白', hit.r, 'sys');
      applyEff(hit.eff);
    } else {
      say('旁白', '你做了这件事。周围安静了两秒，走廊尽头的青黑色又近了一寸。', 'sys');
      applyEff({ rev:2 });
    }
    S.busy = false;
  }, 240);
}

/* ================= 档案 ================= */
const ARCHIVE = {
  zhou:{ t:'周正 · 代号鬼婴', d:'国际刑警，大昌市前负责人。体内驾驭鬼婴，腹中之物一直在动。他知道自己活不过今晚，把时间全花在讲规律上。他怕的不是死，是自己死后鬼婴脱出。' },
  yang:{ t:'杨间 · 代号鬼眼', d:'大昌市负责人，左眼鬼眼，鬼域初期五层。死过一次，对死亡很钝。判断人只看两件事：能不能用，会不会害人。' },
  liu:{ t:'刘小雨 · 接线员', d:'国际刑警接线员，能力是入侵电子设备。只叫代号，不叫真名。她记得每个经手驭鬼者的死亡日期。' },
  law:{ t:'三条铁律', d:'一、厉鬼杀不死，物理手段无效。\n二、只有鬼能对抗鬼。\n三、每只鬼有固定的触发条件与杀人逻辑。' },
  grade:{ t:'危害等级', d:'C级 限制级 · 危害<100人\nB级 危险级 · 危害<1万人\nA级 灾难级 · 可杀一座城\nS级 毁灭级 · 可毁一国\nX级 档案 · 无法定义却重要' },
  ent:{ t:'熵值体系', d:'C级 0-3 · 存活约1年\nB级 4-6 · 存活2-3年\nA级 7-9 · 存活3年以上\nS级 10+ · 核心难题转为精神侵蚀' },
  knock:{ t:'敲门鬼 · A级', d:'形态：黑衫老人，青黑鬼域。\n触发：听到敲门声。\n规律：敲第一道门死一个人。\n规避：不应声，不以鬼域之外的方式回应。' }
};

document.querySelectorAll('.card').forEach(c => {
  c.onclick = () => {
    const a = ARCHIVE[c.dataset.k];
    if (a) say('档案', a.t + '\n' + a.d, 'sys');
  };
});

/* ================= AI 模式开关 ================= */
function updateAIBtn(){
  const btn = el('aiBtn');
  if (!btn) return;
  btn.classList.toggle('on', S.aiMode);
  btn.textContent = S.aiMode ? 'AI 模式 · 开（点击关闭）' : '预设台词 · 点击开启 AI';
}

el('aiBtn').onclick = async () => {
  if (S.aiMode){
    S.aiMode = false;
    updateAIBtn();
    save();
    say('系统', '已切回预设台词模式。', 'sys');
    return;
  }

  say('系统', '正在检测 AI 代理…', 'sys');

  try{
    const res = await fetch(S.aiEndpoint, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({
        userText: '【测试】只返回 JSON：{"speaker":"杨间","text":"能听见。"}',
        history: [],
        state: { ent: S.ent, rev: S.rev, loc: S.loc, cd: S.cd }
      })
    });

    const data = await res.json();
    if (!res.ok) throw new Error(data.error || ('HTTP ' + res.status));
    if (!data.text) throw new Error('返回格式不正确');

    S.aiMode = true;
    updateAIBtn();
    save();
    say('系统', 'AI 模式已开启。自由输入会由 DeepSeek 按角色人设回复。选项按钮仍走预设剧情。', 'sys');

  }catch(err){
    S.aiMode = false;
    updateAIBtn();
    say('系统', 'AI 代理不可用：' + err.message + '\n请确认 api/chat.js 已部署，并设置 DEEPSEEK_API_KEY。', 'sys');
  }
};

/* ================= 启动 ================= */
render();

const saved = load();
if (saved && saved.currentNode){
  Object.assign(S, saved);
  S.cd = 0; S.lock = false; S.busy = false;
  render();
  updateAIBtn();
  say('旁白', '检测到上次进度：' + saved.currentNode + '。已恢复数值和节点。', 'sys');
  setTimeout(() => {
    if (NODES[S.currentNode]){
      setOpts(NODES[S.currentNode].opts);
    } else {
      go('start');
    }
  }, 1000);
}else{
  updateAIBtn();
  go('start');
}
</script>
</body>
</html>
