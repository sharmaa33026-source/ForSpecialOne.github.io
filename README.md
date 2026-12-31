<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#170d2c">
<title>A Little New Year Magic for Muski ✨</title>
<style>
:root{--pink:#ff9fca;--cream:#fff3e8;--gold:#ffd98a;--violet:#bda7ff}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:#120b24;color:var(--cream);font-family:Georgia,'Times New Roman',serif;overflow-x:hidden}
button,input{font:inherit}
button{cursor:pointer}
#stars{position:fixed;inset:0;pointer-events:none;z-index:0;overflow:hidden}
.star{position:absolute;width:3px;height:3px;border-radius:50%;background:#fff;opacity:.7;animation:twinkle 2.8s infinite ease-in-out}
@keyframes twinkle{50%{opacity:.15;transform:scale(.5)}}
main{position:relative;z-index:1}
.hero{min-height:100svh;display:grid;place-items:center;text-align:center;padding:36px 20px;position:relative;background:radial-gradient(ellipse at 50% 35%,#54305f 0%,#241538 45%,#120b24 78%)}
.hero:before,.hero:after{content:"";position:absolute;width:260px;height:260px;border:1px solid #ffb8d433;border-radius:50%;animation:orbit 18s linear infinite}
.hero:after{width:360px;height:360px;animation-direction:reverse}
@keyframes orbit{to{transform:rotate(360deg)}}
.hero-inner{max-width:760px;position:relative;z-index:2}
.eyebrow{letter-spacing:.28em;text-transform:uppercase;color:var(--gold);font:12px Arial,sans-serif}
h1{font-size:clamp(3.3rem,10vw,7.4rem);line-height:.95;margin:20px 0;color:#fff0f5;text-shadow:0 0 35px #ff8fc877}
h1 span{display:block;color:var(--pink);font-style:italic;font-size:.72em;margin-top:12px}
.subtitle{font-size:clamp(1rem,2.5vw,1.3rem);line-height:1.7;color:#f5ddeb;max-width:580px;margin:24px auto}
.primary{border:0;border-radius:999px;padding:15px 28px;background:linear-gradient(100deg,#ff9fc8,#ffd48d);color:#38182f;font: bold 14px Arial,sans-serif;letter-spacing:.04em;box-shadow:0 10px 35px #ff9fc844;transition:.2s}
.primary:hover{transform:translateY(-3px);box-shadow:0 14px 40px #ff9fc866}
.moon{font-size:34px;margin-bottom:18px;filter:drop-shadow(0 0 18px #ffe4a7)}
.scrollhint{position:absolute;bottom:22px;color:#d9c5e4;font:11px Arial,sans-serif;letter-spacing:.2em}
section.content{max-width:1000px;margin:auto;padding:90px 22px}
.section-tag{text-align:center;color:var(--gold);font:11px Arial,sans-serif;letter-spacing:.25em;text-transform:uppercase}
h2{text-align:center;font-size:clamp(2.2rem,6vw,4rem);font-weight:normal;margin:15px 0 18px;color:#ffeaf3}
.lead{text-align:center;color:#e5cfe1;line-height:1.8;max-width:650px;margin:0 auto 38px}
.message-card{max-width:760px;margin:0 auto;background:linear-gradient(145deg,#ffffff12,#ffffff07);border:1px solid #ffd5e633;border-radius:28px;padding:clamp(25px,5vw,48px);box-shadow:0 25px 80px #05020d66;position:relative}
.message-card:before{content:"✦";position:absolute;top:16px;right:22px;color:var(--gold);font-size:25px}
.message-card p{font-size:clamp(1.08rem,2.5vw,1.28rem);line-height:1.95;color:#f8e8ef;margin:0 0 18px}
.signature{color:var(--pink);font-style:italic;text-align:right;font-size:1.3rem;margin-top:24px}
.gallery{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}
.photo{min-height:260px;border-radius:22px;overflow:hidden;position:relative;background:#3b2448;box-shadow:0 18px 40px #0004}
.photo img{width:100%;height:100%;position:absolute;inset:0;object-fit:cover;transition:transform .7s}
.photo:hover img{transform:scale(1.07)}
.photo span{position:absolute;bottom:0;left:0;right:0;padding:35px 18px 18px;background:linear-gradient(transparent,#170d2cdd);font-style:italic;font-size:1.15rem}
.wish-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:14px}
.wish{padding:25px 18px;border-radius:20px;background:#ffffff0c;border:1px solid #ffffff18;text-align:center}
.wish b{display:block;font-size:28px;margin-bottom:12px}
.wish p{margin:0;color:#ead8e7;line-height:1.6}
.countdown{display:flex;justify-content:center;gap:12px;margin:34px 0}
.timebox{min-width:75px;padding:16px 12px;border:1px solid #ffd5e644;border-radius:16px;background:#ffffff0b}
.timebox strong{display:block;font-size:clamp(1.8rem,5vw,2.7rem);color:var(--gold);font-weight:normal}
.timebox small{font:10px Arial,sans-serif;letter-spacing:.16em;color:#e8cfe0}
.music{position:fixed;z-index:5;right:16px;bottom:16px;display:flex;align-items:center;gap:9px;background:#241538ed;border:1px solid #ffb8d455;border-radius:999px;padding:8px 13px;box-shadow:0 8px 28px #0006;backdrop-filter:blur(10px)}
.music button{border:0;border-radius:50%;width:38px;height:38px;background:linear-gradient(135deg,#ff9fc8,#ffd48d);color:#32182f;font-size:16px}
.music span{font:11px Arial,sans-serif;color:#ffe9f2}
.music input{display:none}
.music label{font:11px Arial,sans-serif;color:#ffd6e7;cursor:pointer}
.final{padding:90px 20px 120px;text-align:center;background:radial-gradient(ellipse at center,#46244e,#120b24 70%)}
.final .big{font-size:clamp(3rem,9vw,6rem);color:var(--pink);text-shadow:0 0 35px #ff9fc866;line-height:1.05;margin:15px 0}
.final p{color:#f3dce9;line-height:1.8}
footer{text-align:center;color:#a88da9;font:11px Arial,sans-serif;padding:24px;letter-spacing:.08em}
.heart{position:fixed;bottom:-30px;z-index:3;pointer-events:none;animation:floatup 7s linear forwards;opacity:.8}
@keyframes floatup{to{transform:translateY(-110vh) rotate(35deg);opacity:0}}
.confetti{position:fixed;top:-15px;z-index:8;width:7px;height:12px;pointer-events:none;animation:fall 4s linear forwards}
@keyframes fall{to{transform:translateY(110vh) rotate(720deg);opacity:.1}}
@media(max-width:700px){.gallery{grid-template-columns:1fr 1fr}.photo{min-height:190px}.photo:last-child{grid-column:span 2;min-height:220px}.wish-grid{grid-template-columns:1fr}.music span{display:none}.hero:after{width:290px;height:290px}}
@media(max-width:390px){.gallery{grid-template-columns:1fr}.photo:last-child{grid-column:auto}.countdown{gap:6px}.timebox{min-width:65px;padding:12px 7px}}
</style>
</head>
<body>
<div id="stars"></div>
<main>
<header class="hero" id="top">
  <div class="hero-inner">
    <div class="moon">☾ ✦</div>
    <div class="eyebrow">A little midnight magic · 2027</div>
    <h1>Happy New Year<span>Muski ♡</span></h1>
    <p class="subtitle">A new year, a thousand little hopes, and one special person I’m wishing the very best for.</p>
    <button class="primary" onclick="document.querySelector('#letter').scrollIntoView({behavior:'smooth'})">Open your little surprise ✨</button>
  </div>
  <div class="scrollhint">SCROLL DOWN · THERE'S A LITTLE MAGIC FOR YOU</div>
</header>

<section class="content" id="letter">
  <div class="section-tag">A note from the heart</div>
  <h2>Dear Muski,</h2>
  <p class="lead">Before the year begins, there's something I want you to know…</p>
  <div class="message-card">
    <p>May this New Year bring you the kind of happiness that stays, the kind of peace that feels like home, and countless reasons to smile.</p>
    <p>May your dreams find their way to you, may every difficult day make you stronger, and may life surprise you with beautiful moments when you least expect them.</p>
    <p>Keep shining, keep smiling, and never forget how special you are. I hope 2027 becomes a chapter filled with love, laughter, little adventures and unforgettable memories.</p>
    <p>Here's to new beginnings, beautiful possibilities, and a year that's as lovely as your smile. ❤️</p>
    <div class="signature">With lots of good wishes ♡</div>
  </div>
</section>

<section class="content">
  <div class="section-tag">Little moments, big smiles</div>
  <h2>A year full of sparkle</h2>
  <p class="lead">May your days be colourful, your heart be light, and your camera roll fill up with memories worth keeping.</p>
  <div class="gallery">
    <div class="photo"><img src="https://images.unsplash.com/photo-1513151233558-d860c5398176?auto=format&fit=crop&w=900&q=85" alt="Golden celebration lights"><span>More reasons to celebrate ✨</span></div>
    <div class="photo"><img src="https://images.unsplash.com/photo-1519682337058-a94d519337bc?auto=format&fit=crop&w=900&q=85" alt="Dreamy starry night"><span>Dream a little bigger 🌙</span></div>
    <div class="photo"><img src="https://images.unsplash.com/photo-1492684223066-81342ee5ff30?auto=format&fit=crop&w=900&q=85" alt="Colourful celebration"><span>Make every moment count 🎉</span></div>
  </div>
</section>

<section class="content">
  <div class="section-tag">Wishes for your 2027</div>
  <h2>May the year bring you…</h2>
  <div class="wish-grid">
    <div class="wish"><b>🌷</b><p>Endless happiness and a heart that always finds a reason to smile.</p></div>
    <div class="wish"><b>🌟</b><p>Beautiful opportunities, brave beginnings and dreams coming true.</p></div>
    <div class="wish"><b>💗</b><p>Love, laughter, good health and people who make life brighter.</p></div>
  </div>
</section>

<section class="content" style="text-align:center">
  <div class="section-tag">Counting down to new beginnings</div>
  <h2>2027 is here to shine</h2>
  <p class="lead" id="countText">A fresh chapter is almost here…</p>
  <div class="countdown" aria-label="Countdown to New Year">
    <div class="timebox"><strong id="days">00</strong><small>DAYS</small></div>
    <div class="timebox"><strong id="hours">00</strong><small>HOURS</small></div>
    <div class="timebox"><strong id="mins">00</strong><small>MINUTES</small></div>
    <div class="timebox"><strong id="secs">00</strong><small>SECONDS</small></div>
  </div>
  <button class="primary" onclick="celebrate()">Send a little sparkle 🎆</button>
</section>

<section class="final">
  <div style="font-size:38px">🥂 ✨ 🎇</div>
  <div class="eyebrow">365 new chances to shine</div>
  <div class="big">Happy New Year<br>2027, Muski!</div>
  <p>May your year be magical, peaceful and full of beautiful surprises.<br>Keep smiling — the world is brighter with you in it. 💖</p>
  <button class="primary" onclick="window.scrollTo({top:0,behavior:'smooth'})">Read it again ♡</button>
</section>
<footer>MADE WITH ♡ AND A LITTLE NEW YEAR MAGIC · 2027</footer>
</main>

<div class="music">
  <button id="play" aria-label="Play or pause music" onclick="toggleMusic()">▶</button>
  <span id="musicLabel">Add your song</span>
  <label for="songFile">＋ song</label>
  <input id="songFile" type="file" accept="audio/*">
</div>
<audio id="audio" loop></audio>

<script>
const stars=document.getElementById('stars');
for(let i=0;i<95;i++){let s=document.createElement('i');s.className='star';s.style.left=Math.random()*100+'%';s.style.top=Math.random()*100+'%';s.style.animationDelay=Math.random()*3+'s';s.style.opacity=.2+Math.random()*.7;stars.appendChild(s)}
function updateCountdown(){
 const target=new Date('2027-01-01T00:00:00');
 let diff=Math.max(0,target-new Date());
 const d=Math.floor(diff/86400000),h=Math.floor(diff%86400000/3600000),m=Math.floor(diff%3600000/60000),s=Math.floor(diff%60000/1000);
 document.getElementById('days').textContent=String(d).padStart(2,'0');
 document.getElementById('hours').textContent=String(h).padStart(2,'0');
 document.getElementById('mins').textContent=String(m).padStart(2,'0');
 document.getElementById('secs').textContent=String(s).padStart(2,'0');
 if(diff===0)document.getElementById('countText').textContent='A beautiful new chapter has begun. Happy New Year! ✨';
}
updateCountdown();setInterval(updateCountdown,1000);
const audio=document.getElementById('audio'),play=document.getElementById('play');
function toggleMusic(){if(!audio.src){document.getElementById('musicLabel').textContent='Choose a song first';document.getElementById('songFile').click();return}if(audio.paused){audio.play().then(()=>play.textContent='Ⅱ').catch(()=>{});}else{audio.pause();play.textContent='▶'}}
document.getElementById('songFile').addEventListener('change',e=>{const f=e.target.files[0];if(!f)return;audio.src=URL.createObjectURL(f);document.getElementById('musicLabel').textContent=f.name.length>18?f.name.slice(0,16)+'…':f.name;audio.play().then(()=>play.textContent='Ⅱ').catch(()=>play.textContent='▶')});
function floatHeart(){const h=document.createElement('div');h.className='heart';h.textContent=['♡','✦','💗','✨'][Math.floor(Math.random()*4)];h.style.left=Math.random()*100+'%';h.style.fontSize=(16+Math.random()*20)+'px';h.style.color=['#ff9fca','#ffd98a','#e6c8ff'][Math.floor(Math.random()*3)];document.body.appendChild(h);setTimeout(()=>h.remove(),7000)}
setInterval(floatHeart,900);
function celebrate(){for(let i=0;i<100;i++){setTimeout(()=>{let c=document.createElement('i');c.className='confetti';c.style.left=Math.random()*100+'%';c.style.background=['#ff9fc8','#ffd98a','#c8b5ff','#fff1d6'][Math.floor(Math.random()*4)];c.style.animationDuration=(2+Math.random()*3)+'s';document.body.appendChild(c);setTimeout(()=>c.remove(),5000)},i*12)}}
</script>
</body>
</html>
