# handschriftki2[handschrift.html](https://github.com/user-attachments/files/36333328/handschrift.html)
<!doctype html>
<html lang="de"><head><meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>Meine Handschrift</title>
<meta name="claude:search" content="Handschrift-Generator: Man zeichnet jeden Buchstaben einmal mit Finger oder Apple Pencil nach und kann danach beliebige Texte in der eigenen Handschrift auf liniertem, kariertem oder leerem Papier erzeugen und als Bild speichern. Ähnlich wie ein Handschrift-Font-Maker.">
<style>
:root{--bg:#eef1f7;--card:#fff;--tx:#17203a;--mut:#5d6786;--ac:#1f3fa8;--ok:#1e9a57;--bd:#cfd6e6;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
@media (prefers-color-scheme:dark){:root:not([data-theme="light"]){--bg:#12162a;--card:#1c2240;--tx:#eef1fb;--mut:#9aa5c7;--ac:#7b9bff;--ok:#4cc88a;--bd:#34406b}}
:root[data-theme="dark"]{--bg:#12162a;--card:#1c2240;--tx:#eef1fb;--mut:#9aa5c7;--ac:#7b9bff;--ok:#4cc88a;--bd:#34406b}
*{box-sizing:border-box}
body{margin:0;background:var(--bg);color:var(--tx);font:16px/1.45 "Avenir Next",system-ui,-apple-system,sans-serif}
main{max-width:760px;margin:0 auto;padding:16px}
h1{font-size:26px;margin:4px 0 12px}
h3{font-size:14px;margin:14px 0 6px;color:var(--mut);font-weight:600}
p{margin:6px 0;color:var(--mut)}
.tabs{display:flex;gap:8px;margin-bottom:14px}
.btn{min-height:44px;padding:10px 16px;border-radius:12px;border:1px solid var(--bd);background:var(--card);color:var(--tx);font:inherit;font-weight:600}
.pri,.btn.on{background:var(--ac);border-color:var(--ac);color:#fff}
html[data-theme] .pri,.pri{color:#fff}
.tabs .btn{flex:1}
.card{background:var(--card);border:1px solid var(--bd);border-radius:16px;padding:14px;margin-bottom:14px}
#pad{display:block;width:100%;max-width:420px;aspect-ratio:1;margin:8px auto;border-radius:12px;border:1px solid var(--bd);touch-action:none;-webkit-user-select:none;user-select:none;background:#fff}
.row{display:flex;flex-wrap:wrap;gap:6px}
.chip{width:44px;height:44px;border-radius:10px;border:1.5px solid var(--bd);background:var(--card);color:var(--tx);font:20px "Avenir Next",system-ui,sans-serif}
.chip.done{border-color:var(--ok);color:var(--ok)}
.chip.sel{background:var(--ac);border-color:var(--ac);color:#fff}
.acts{display:flex;gap:8px;justify-content:center;flex-wrap:wrap}
textarea{width:100%;min-height:110px;border-radius:12px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);font:17px/1.4 inherit;padding:10px}
.ctl{display:grid;grid-template-columns:repeat(auto-fit,minmax(200px,1fr));gap:10px;margin:12px 0}
label{display:flex;flex-direction:column;gap:4px;font-size:14px;color:var(--mut)}
select{min-height:44px;border-radius:10px;border:1px solid var(--bd);background:var(--bg);color:var(--tx);font:inherit;padding:0 8px}
input[type=range]{width:100%;min-height:32px}
#cv,#out{display:block;width:100%;height:auto;border-radius:8px;border:1px solid var(--bd);background:#fff}
#miss{color:#c2410c;font-weight:600}
[hidden]{display:none!important}
</style></head><body><main>
<h1>Meine Handschrift</h1>
<div class="tabs"><button class="btn on" id="tA">1 · Schrift zeichnen</button><button class="btn" id="tB">2 · Text schreiben</button></div>

<section id="A">
<div class="card">
<p>Tippe unten ein Zeichen an und zeichne es auf der Linie nach, mit Finger oder Apple Pencil. „Speichern“ springt zum nächsten Zeichen. Ä, Ö, Ü, ä, ö, ü sind optional: Ohne eigene Version setze ich sie aus a/o/u plus zwei Punkten zusammen. Tipp: Zeichne ein Zeichen gern mehrmals (Version 1 bis 3), dann sieht später kein Buchstabe gleich aus. Mit dem Radierer wischst du Fehler weg.</p>
<canvas id="pad" width="600" height="600"></canvas>
<div class="acts" id="vs"></div><div class="acts"><button class="btn" id="er">Radierer: aus</button><button class="btn" id="undo">Rückgängig</button><button class="btn" id="clr">Leeren</button><button class="btn pri" id="sv">Speichern &amp; weiter</button></div>
<p id="prog" style="text-align:center"></p>
</div>
<div class="card" id="chips"></div>
</section>

<section id="B" hidden>
<div class="card">
<textarea id="txt" placeholder="Hier Text eingeben …">Hallo Welt! Das ist meine eigene Handschrift.</textarea>
<div class="ctl">
<label>Papier<select id="paper"><option value="lined">Liniert</option><option value="grid">Kariert</option><option value="blank">Blanko</option><option value="none">Ohne Papier (transparent, für GoodNotes)</option></select></label>
<label>Stift<select id="ink"><option value="#1a3fbf">Kugelschreiber blau</option><option value="#1b1b1f">Schwarz</option><option value="#55565e">Bleistift</option></select></label>
<label>Schriftgröße<input type="range" id="size" min="22" max="60" value="34"></label>
<label>Zeilenabstand<input type="range" id="lh" min="40" max="90" value="60"></label>
<label>Strichstärke<input type="range" id="pen" min="4" max="14" value="7"></label>
<label>Natürliche Unruhe<input type="range" id="jit" min="0" max="100" value="40"></label>
</div>
<div class="acts"><button class="btn" id="dice">Neu würfeln</button><button class="btn pri" id="mk">Bild erstellen</button></div>
<p id="miss"></p>
</div>
<div class="card"><canvas id="cv"></canvas></div>
<div class="card" id="outBox" hidden><p>Tippe auf „Teilen“ und wähle GoodNotes. Klappt das nicht, halte das Bild gedrückt und wähle „Kopieren“ oder „Zu Fotos hinzufügen“, und füge es dann in GoodNotes ein.</p><button class="btn pri" id="sh">Teilen / an GoodNotes senden</button><p id="shm"></p><img id="out" alt="Text in meiner Handschrift"></div>
</section>

<script>
const $=id=>document.getElementById(id);
const SETS=[["Kleinbuchstaben","abcdefghijklmnopqrstuvwxyzäöüß"],["Großbuchstaben","ABCDEFGHIJKLMNOPQRSTUVWXYZÄÖÜ"],["Zahlen","0123456789"],["Zeichen",".,!?:;-()+=/%&\"'"]];
const ALL=[...SETS.map(s=>s[1]).join('')];
const ADD={ä:'a',ö:'o',ü:'u',Ä:'A',Ö:'O',Ü:'U'};
let G={};try{G=JSON.parse(localStorage.getItem('hs-glyphs')||'{}')}catch(e){}
const store=()=>{try{localStorage.setItem('hs-glyphs',JSON.stringify(G))}catch(e){}};
let cur='a',strokes=[],seed=7,vi=0,er=false;const key=(c=cur,v=vi)=>v?c+'#'+(v+1):c;

// Zeichnen eines Strichsatzes: tx/ty wandeln Koordinaten um
function line(x,ss,tx,ty,lw){
  x.lineWidth=lw;x.lineCap=x.lineJoin='round';
  for(const st of ss){
    const p=st.map(q=>[tx(q[0]),ty(q[1])]);
    x.beginPath();x.moveTo(p[0][0],p[0][1]);
    if(p.length==1)x.lineTo(p[0][0]+.1,p[0][1]);
    else{for(let i=1;i<p.length-1;i++){x.quadraticCurveTo(p[i][0],p[i][1],(p[i][0]+p[i+1][0])/2,(p[i][1]+p[i+1][1])/2)}
      x.lineTo(p[p.length-1][0],p[p.length-1][1])}
    x.stroke();
  }
}

/* ---------- Tab 1: Zeichenfläche ---------- */
const pad=$('pad'),pc=pad.getContext('2d'),W=600;
function drawPad(){
  pc.clearRect(0,0,W,W);pc.setLineDash([8,8]);pc.lineWidth=1.5;
  [[.2,'#e3b9b9'],[.34,'#c9d3ea'],[.72,'#6f86c8']].forEach(([y,c])=>{pc.strokeStyle=c;pc.beginPath();pc.moveTo(0,y*W);pc.lineTo(W,y*W);pc.stroke()});
  pc.setLineDash([]);
  pc.font=(.52*W/.72)+'px "Avenir Next",system-ui,sans-serif';pc.textAlign='center';pc.fillStyle='#dcdfe8';pc.fillText(cur,W/2,.72*W);
  pc.strokeStyle='#1a2350';line(pc,strokes,a=>a*W,b=>b*W,7);
}
function pt(e){const r=pad.getBoundingClientRect();return[+((e.clientX-r.left)/r.width).toFixed(3),+((e.clientY-r.top)/r.height).toFixed(3)]}
let down=false;
pad.addEventListener('pointerdown',e=>{e.preventDefault();pad.setPointerCapture(e.pointerId);down=true;if(er||e.buttons&32)erase(pt(e));else{strokes.push([pt(e)]);drawPad()}});
pad.addEventListener('pointermove',e=>{if(!down)return;if(er||e.buttons&32){erase(pt(e));return}const s=strokes[strokes.length-1],p=pt(e),l=s[s.length-1];if(Math.hypot(p[0]-l[0],p[1]-l[1])>.004){s.push(p);drawPad()}});
['pointerup','pointercancel'].forEach(t=>pad.addEventListener(t,()=>{down=false}));
function erase(p){const o=[];strokes.forEach(st=>{let seg=[];st.forEach(q=>{if(Math.hypot(q[0]-p[0],q[1]-p[1])<.05){if(seg.length)o.push(seg);seg=[]}else seg.push(q)});if(seg.length)o.push(seg)});strokes=o;drawPad()}
$('er').onclick=()=>{er=!er;$('er').textContent='Radierer: '+(er?'an':'aus');$('er').classList.toggle('on',er)};
function pick(c,v=vi){cur=c;vi=v;const g=G[key()];strokes=g?JSON.parse(JSON.stringify(g)):[];chips();drawPad()}
function chips(){
  const box=$('chips');box.innerHTML='';
  SETS.forEach(([n,s])=>{const h=document.createElement('h3');h.textContent=n;box.append(h);
    const d=document.createElement('div');d.className='row';
    [...s].forEach(c=>{const b=document.createElement('button');b.textContent=c;b.className='chip'+(G[c]?' done':'')+(c===cur?' sel':'');b.onclick=()=>pick(c);d.append(b)});box.append(d)});
  $('prog').textContent=ALL.filter(c=>G[c]).length+' von '+ALL.length+' Zeichen gespeichert · aktuell: „'+cur+'“';
  $('vs').innerHTML='';[0,1,2].forEach(v=>{const b=document.createElement('button');b.className='btn'+(v==vi?' on':'');b.textContent='Version '+(v+1)+(G[key(cur,v)]?' ✓':'');b.onclick=()=>pick(cur,v);$('vs').append(b)});
}
$('undo').onclick=()=>{strokes.pop();drawPad()};
$('clr').onclick=()=>{strokes=[];drawPad()};
$('sv').onclick=()=>{
  if(strokes.length)G[key()]=strokes;else delete G[key()];store();
  const i=ALL.indexOf(cur);let n=cur;
  for(let k=1;k<=ALL.length;k++){const c=ALL[(i+k)%ALL.length];if(!G[key(c)]){n=c;break}}
  pick(n);
};

/* ---------- Tab 2: Text schreiben ---------- */
const cv=$('cv'),cx=cv.getContext('2d');
const mb=a=>()=>{a|=0;a=a+0x6D2B79F5|0;let t=Math.imul(a^a>>>15,1|a);t=t+Math.imul(t^t>>>7,61|t)^t;return((t^t>>>14)>>>0)/4294967296};
function glyph(c,r){
  const vs=[0,1,2].map(v=>G[key(c,v)]).filter(Boolean);let s=vs.length?vs[Math.floor(r()*vs.length)]:null;
  if(!s&&ADD[c]&&G[ADD[c]]){
    const b=G[ADD[c]],pts=b.flat(),xs=pts.map(p=>p[0]),ys=pts.map(p=>p[1]);
    const t=Math.min(...ys)-.07,m=(Math.min(...xs)+Math.max(...xs))/2;
    s=[...b,[[m-.045,t]],[[m+.045,t]]];
  }
  return s;
}
function render(){
  const txt=$('txt').value.replace(/[’‘]/g,"'").replace(/[„“”«»]/g,'"').replace(/[–—]/g,'-');
  const PW=794,cap=+$('size').value,L=+$('lh').value,lw=cap*(+$('pen').value)/100,jit=+$('jit').value/100;
  const paper=$('paper').value,mL=70,mR=40,top=90,S=cap/.52,rnd=mb(seed),miss=new Set();
  const lines=[[]];let x=mL;
  const mk=c=>{
    const s0=glyph(c,rnd);if(!s0){if(c.trim())miss.add(c);return null}
    const A=jit*.012,p1=rnd()*6,p2=rnd()*6,f=.3+rnd()*.3,sl=(rnd()-.5)*jit*.3,sx=1+(rnd()-.5)*jit*.25,sy=1+(rnd()-.5)*jit*.2;
    const s=s0.map(st=>st.map((q,i)=>[q[0]+(.72-q[1])*sl+A*Math.sin(i*f+p1),q[1]+A*Math.sin(i*f*.8+p2)]));
    const xs=s.flat().map(p=>p[0]),mn=Math.min(...xs);
    return{s,mn,sx,sy,lw:lw*(1+(rnd()-.5)*jit*.4),rot:(rnd()-.5)*jit*.1,dy:(rnd()-.5)*jit*cap*.12,w:(Math.max(...xs)-mn)*S*sx,gap:cap*.07*(1+(rnd()-.5)*jit*1.2)};
  };
  txt.split('\n').forEach((para,pi)=>{
    if(pi>0){lines.push([]);x=mL}
    para.split(' ').forEach(word=>{
      const gs=[...word].map(mk).filter(Boolean);
      const ww=gs.reduce((a,g)=>a+g.w+g.gap,0);
      if(x+ww>PW-mR&&x>mL){lines.push([]);x=mL}
      gs.forEach(g=>{g.x=x;lines[lines.length-1].push(g);x+=g.w+g.gap});
      x+=cap*.5*(1+(rnd()-.5)*jit*.8);
    });
  });
  const H=Math.max(1123,top+L*(lines.length+1)+60);
  cv.width=PW*2;cv.height=H*2;cx.scale(2,2);
  if(paper!='none'){cx.fillStyle='#fff';cx.fillRect(0,0,PW,H)}cx.lineWidth=1;
  if(paper=='lined'){cx.strokeStyle='#b9cbec';for(let y=top;y<H;y+=L){cx.beginPath();cx.moveTo(0,y);cx.lineTo(PW,y);cx.stroke()}
    cx.strokeStyle='#eab0b0';cx.beginPath();cx.moveTo(mL-14,0);cx.lineTo(mL-14,H);cx.stroke()}
  if(paper=='grid'){const c=L/2;cx.strokeStyle='#c4d3ee';for(let y=top%c;y<H;y+=c){cx.beginPath();cx.moveTo(0,y);cx.lineTo(PW,y);cx.stroke()}
    for(let xx=0;xx<PW;xx+=c){cx.beginPath();cx.moveTo(xx,0);cx.lineTo(xx,H);cx.stroke()}}
  cx.strokeStyle=$('ink').value;
  lines.forEach((ln,n)=>{
    const by=top+n*L-(paper=='lined'?4:0),sl0=(mb(seed+n*977)()-.5)*jit*.04;
    ln.forEach(g=>{cx.save();cx.translate(g.x,by+g.dy+(g.x-mL)*sl0);cx.rotate(g.rot);
      line(cx,g.s,a=>(a-g.mn)*S*g.sx,b=>(b-.72)*S*g.sy,g.lw);cx.restore()});
  });
  $('miss').textContent=miss.size?'Noch nicht gezeichnet: '+[...miss].join(' ')+' (siehe Tab 1)':'';
}
['txt','paper','ink','size','lh','pen','jit'].forEach(i=>$(i).addEventListener('input',render));
$('dice').onclick=()=>{seed=Math.random()*1e9|0;render()};
$('mk').onclick=()=>{render();$('out').src=cv.toDataURL('image/png');$('outBox').hidden=false;$('outBox').scrollIntoView({behavior:'smooth'})};

$('sh').onclick=async()=>{try{const b=await new Promise(r=>cv.toBlob(r,'image/png'));await navigator.share({files:[new File([b],'handschrift.png',{type:'image/png'})],title:'Handschrift'})}catch(e){if(e.name!='AbortError')$('shm').textContent='Teilen geht hier nicht. Halte stattdessen das Bild gedrückt und wähle „Kopieren“ oder „Zu Fotos hinzufügen“.'}};
/* ---------- Tabs ---------- */
function tab(t){$('A').hidden=t!='A';$('B').hidden=t!='B';$('tA').classList.toggle('on',t=='A');$('tB').classList.toggle('on',t=='B');if(t=='B')render()}
$('tA').onclick=()=>tab('A');$('tB').onclick=()=>tab('B');
pick('a');
</script></main></body></html>
