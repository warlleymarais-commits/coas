<!DOCTYPE html>
<html lang="pt-BR">
<head>
<meta charset="utf-8">
<title>CAOS</title>
<meta name="claude:search" content="CAOS é um jogo difícil de desviar de tiros, no estilo bullet hell, para celular e computador. Uma nave minúscula precisa sobreviver o máximo de tempo a anéis, espirais e chuvas de projéteis cada vez mais rápidos. Um único toque e acabou. Visual escuro em vermelho e amarelo.">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<style>
:root{color-scheme:dark;--bg:#120a0a;--ink:#f6ece6;--hot:#ff4d3d;--sun:#ffd23f;--dim:#a39088;box-sizing:border-box;padding-top:env(safe-area-inset-top,0px);padding-bottom:env(safe-area-inset-bottom,0px)}
html{scroll-padding-top:env(safe-area-inset-top,0px)}
html,body{height:100%;margin:0;background:var(--bg);color:var(--ink);font-family:'Sora',system-ui,-apple-system,'Segoe UI',sans-serif;overflow:hidden;touch-action:none;user-select:none;-webkit-user-select:none}
canvas{display:block;width:100%;height:100%}
#hud{position:fixed;top:env(safe-area-inset-top,0px);left:0;right:0;display:flex;justify-content:space-between;padding:14px 18px;font-size:18px;pointer-events:none}
#hud span{color:var(--dim)}#hud b{color:var(--sun);font-weight:600}
#menu{position:fixed;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;gap:14px;text-align:center;padding:24px;background:rgba(18,10,10,.86)}
h1{font-size:clamp(52px,14vw,110px);margin:0;font-weight:800;letter-spacing:-.04em;color:var(--hot)}
p{margin:0;max-width:36ch;line-height:1.5;color:var(--dim)}
button{margin-top:8px;font:inherit;font-weight:700;font-size:18px;padding:14px 36px;border-radius:999px;border:0;background:var(--sun);color:#241800;cursor:pointer}
button:focus-visible{outline:3px solid var(--ink);outline-offset:3px}
#res{color:var(--ink);font-size:22px}
.hide{display:none!important}
</style>
</head>
<body>
<canvas id="c"></canvas>
<div id="hud"><span>Tempo <b id="sc">0.0</b>s</span><span>Recorde <b id="bs">0.0</b>s</span></div>
<div id="menu">
<h1>CAOS</h1>
<div id="res" class="hide"></div>
<p>Sua nave é minúscula e morre com um único toque. Aguente o máximo que conseguir.</p>
<p>Celular: arraste o dedo. PC: mouse, setas ou WASD. Segure Shift ou espaço para se mover devagar e com precisão.</p>
<button id="go">Encarar</button>
</div>
<script>
const cv=document.getElementById('c'),ctx=cv.getContext('2d'),$=id=>document.getElementById(id);
let W,H,dpr;
function size(){dpr=Math.min(devicePixelRatio||1,2);W=innerWidth;H=innerHeight;cv.width=W*dpr;cv.height=H*dpr;ctx.setTransform(dpr,0,0,dpr,0,0)}
addEventListener('resize',size);size();
let best=0;try{best=+localStorage.getItem('caos_best')||0}catch(e){}
$('bs').textContent=best.toFixed(1);
const keys={};let target=null,state='idle',p,B,E,t,next,deadT=0;
const rnd=(a,b)=>a+Math.random()*(b-a);
addEventListener('keydown',e=>{keys[e.key.toLowerCase()]=true;if(state!=='play'&&(e.key==='Enter')&&performance.now()-deadT>500)start()});
addEventListener('keyup',e=>{keys[e.key.toLowerCase()]=false});
function pt(e){target={x:e.clientX,y:e.clientY-(e.pointerType==='touch'?55:0)}}
cv.addEventListener('pointerdown',pt);cv.addEventListener('pointermove',pt);
function start(){p={x:W/2,y:H*.75};B=[];E=[];t=0;next=1;target=null;$('menu').classList.add('hide');state='play'}
function over(){state='over';deadT=performance.now();if(t>best){best=t;try{localStorage.setItem('caos_best',best)}catch(e){}}
$('bs').textContent=best.toFixed(1);$('res').textContent='Você durou '+t.toFixed(1)+' s';$('res').classList.remove('hide');$('go').textContent='Tentar de novo';$('menu').classList.remove('hide')}
$('go').addEventListener('click',()=>{if(performance.now()-deadT>500)start()});
const spd=()=>Math.min(1+t*.012,2);
function fire(x,y,a,s,r,c){B.push({x,y,vx:Math.cos(a)*s*spd(),vy:Math.sin(a)*s*spd(),r:r||5,c:c||0})}
function ring(){const x=rnd(W*.2,W*.8),y=rnd(H*.15,H*.4),n=14+Math.floor(t/8),o=rnd(0,6.3);for(let i=0;i<n;i++)fire(x,y,o+i*6.283/n,130,5)}
function aimed(){const x=rnd(0,W),y=-10,a=Math.atan2(p.y-y,p.x-x),n=3+Math.floor(t/15);for(let i=0;i<n;i++)fire(x,y,a+(i-(n-1)/2)*.16,230,4,1)}
function rain(){const gap=rnd(.1,.9)*W,w=Math.max(70,130-t),s=Math.max(26,W/16);for(let x=0;x<W;x+=s)if(Math.abs(x-gap)>w/2)fire(x,-10,1.5708,150,5)}
function spiral(){E.push({x:W/2,y:H*.2,left:4.5,a:rnd(0,6),acc:0})}
function update(dt){
t+=dt;$('sc').textContent=t.toFixed(1);
const slow=keys.shift||keys[' '],sp=slow?130:300;
let dx=0,dy=0;
if(keys.arrowleft||keys.a)dx--;if(keys.arrowright||keys.d)dx++;if(keys.arrowup||keys.w)dy--;if(keys.arrowdown||keys.s)dy++;
if(dx||dy){const n=Math.hypot(dx,dy);p.x+=dx/n*sp*dt;p.y+=dy/n*sp*dt;target=null}
else if(target){const d=Math.hypot(target.x-p.x,target.y-p.y);if(d>3){const k=Math.min(1,d/(sp*dt));p.x+=(target.x-p.x)/d*sp*dt*k;p.y+=(target.y-p.y)/d*sp*dt*k}}
p.x=Math.max(8,Math.min(W-8,p.x));p.y=Math.max(8,Math.min(H-8,p.y));
next-=dt;
if(next<=0){const pool=[ring,aimed];if(t>10)pool.push(rain);if(t>20)pool.push(spiral);pool[Math.floor(Math.random()*pool.length)]();next=Math.max(.7,2.2-t*.02)}
for(let i=E.length-1;i>=0;i--){const e=E[i];e.left-=dt;e.acc-=dt;
while(e.acc<=0){e.a+=.5;fire(e.x,e.y,e.a,170,4,1);fire(e.x,e.y,e.a+3.14,170,4,1);e.acc+=.07}
if(e.left<=0)E.splice(i,1)}
for(let i=B.length-1;i>=0;i--){const b=B[i];b.x+=b.vx*dt;b.y+=b.vy*dt;
if(b.x<-30||b.x>W+30||b.y<-30||b.y>H+30){B.splice(i,1);continue}
if(Math.hypot(b.x-p.x,b.y-p.y)<b.r+3)return over()}
}
function draw(){
ctx.fillStyle='#120a0a';ctx.fillRect(0,0,W,H);
if(!p)return;
for(const e of E){ctx.strokeStyle='#ffd23f';ctx.lineWidth=2;ctx.beginPath();ctx.arc(e.x,e.y,12,0,7);ctx.stroke()}
for(const b of B){ctx.fillStyle=b.c?'#ffd23f':'#ff4d3d';ctx.beginPath();ctx.arc(b.x,b.y,b.r,0,7);ctx.fill()}
ctx.fillStyle='rgba(126,240,255,.25)';ctx.beginPath();ctx.arc(p.x,p.y,10,0,7);ctx.fill();
ctx.fillStyle='#7ef0ff';ctx.beginPath();ctx.arc(p.x,p.y,3,0,7);ctx.fill();
}
let last=performance.now();
function loop(n){const dt=Math.min(.05,(n-last)/1000);last=n;if(state==='play')update(dt);draw();requestAnimationFrame(loop)}
requestAnimationFrame(loop);
</script>
</body>
</html>    

