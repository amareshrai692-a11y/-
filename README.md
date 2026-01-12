<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Happy Birthday Navya ❤️ | Amaresh</title>

<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:wght@500;700&family=Poppins:wght@300;400;500;600&display=swap" rel="stylesheet">
<link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.5.0/css/all.min.css"/>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
  font-family:'Poppins',sans-serif;
  background:linear-gradient(135deg,#ff4f8b,#ff9a9e,#fad0c4);
  color:#fff;
  overflow-x:hidden;
}

/* ================= BACKGROUND MAGIC ================= */
.stars{
  position:fixed;inset:0;z-index:-2;
  background:
    radial-gradient(1px 1px at 20% 30%,#fff,transparent),
    radial-gradient(1px 1px at 70% 80%,#fff,transparent),
    radial-gradient(1px 1px at 40% 60%,#fff,transparent);
  animation:twinkle 6s infinite alternate;
}
@keyframes twinkle{from{opacity:.4}to{opacity:1}}

.heart{
  position:fixed;
  bottom:-20px;
  font-size:20px;
  animation:floatUp linear infinite;
  opacity:.85;
  pointer-events:none;
}
@keyframes floatUp{
  from{transform:translateY(0) scale(.7);opacity:1}
  to{transform:translateY(-120vh) scale(1.6);opacity:0}
}

/* ================= LOCK SCREEN ================= */
.lock{
  position:fixed;inset:0;
  display:flex;align-items:center;justify-content:center;
  background:linear-gradient(135deg,#ff5f9e,#ff7eb3);
  z-index:9999;
}
.lock-box{
  background:rgba(255,255,255,.2);
  backdrop-filter:blur(18px);
  padding:45px;
  border-radius:28px;
  text-align:center;
  max-width:380px;
}
.lock-box h2{
  font-family:'Playfair Display',serif;
  font-size:2.2rem;
  margin-bottom:10px;
}
.lock-box input{
  width:100%;
  padding:14px;
  border-radius:30px;
  border:none;
  text-align:center;
  margin-top:20px;
}
.lock-box button{
  margin-top:22px;
  padding:14px 40px;
  border-radius:30px;
  border:none;
  background:#fff;
  color:#ff4f81;
  font-weight:600;
  cursor:pointer;
}

/* ================= HERO ================= */
.hero{
  min-height:100vh;
  display:flex;
  flex-direction:column;
  justify-content:center;
  align-items:center;
  text-align:center;
  padding:20px;
  backdrop-filter:blur(8px);
}

.portrait{
  width:220px;
  height:220px;
  border-radius:50%;
  object-fit:cover;
  border:6px solid rgba(255,255,255,.65);
  box-shadow:0 0 60px rgba(255,182,193,.9),0 35px 80px rgba(0,0,0,.5);
  animation:halo 4s ease-in-out infinite;
  margin-bottom:30px;
}
@keyframes halo{
  0%,100%{box-shadow:0 0 50px rgba(255,255,255,.6),0 35px 80px rgba(0,0,0,.45)}
  50%{box-shadow:0 0 90px rgba(255,182,193,1),0 45px 100px rgba(0,0,0,.6)}
}

.hero h1{
  font-family:'Playfair Display',serif;
  font-size:clamp(2.5rem,6vw,5rem);
  margin-bottom:18px;
  animation:fadeDown 1.6s ease;
}
.hero p{
  max-width:720px;
  font-size:1.25rem;
  line-height:1.9;
  animation:fadeUp 2s ease;
}

@keyframes fadeDown{from{opacity:0;transform:translateY(-40px)}to{opacity:1}}
@keyframes fadeUp{from{opacity:0;transform:translateY(40px)}to{opacity:1}}

.btn{
  margin-top:40px;
  padding:16px 55px;
  border-radius:40px;
  background:#fff;
  color:#ff4f81;
  text-decoration:none;
  font-weight:600;
  transition:.35s;
}
.btn:hover{transform:translateY(-6px);box-shadow:0 25px 45px rgba(0,0,0,.35)}

/* ================= SECTIONS ================= */
section{padding:110px 10%}
.section-title{text-align:center;margin-bottom:80px}
.section-title h2{
  font-family:'Playfair Display',serif;
  font-size:3.2rem;
}

/* Cards */
.cards{
  display:grid;
  grid-template-columns:repeat(auto-fit,minmax(260px,1fr));
  gap:30px;
}
.card{
  background:rgba(255,255,255,.22);
  backdrop-filter:blur(14px);
  padding:45px 35px;
  border-radius:28px;
  text-align:center;
  transition:.45s;
}
.card:hover{
  transform:translateY(-14px) scale(1.03);
  box-shadow:0 30px 55px rgba(0,0,0,.35);
}
.card i{font-size:2.8rem;margin-bottom:22px}

/* ================= PROPOSAL ================= */
.proposal{
  text-align:center;
  background:rgba(0,0,0,.25);
}
.proposal h2{
  font-family:'Playfair Display',serif;
  font-size:3.5rem;
  animation:heartbeat 2s infinite;
}
@keyframes heartbeat{
  0%,100%{transform:scale(1)}
  50%{transform:scale(1.08)}
}

.proposal-btns button{
  padding:14px 32px;
  border-radius:30px;
  border:none;
  font-size:1.1rem;
  margin:12px;
  cursor:pointer;
}
.yes{background:#fff;color:#ff4f81}
.no{background:#000;color:#fff}

.secret{
  display:none;
  font-size:1.5rem;
  margin-top:40px;
  animation:fadeUp 1.6s ease;
}

/* ================= FOOTER ================= */
footer{
  text-align:center;
  padding:40px;
  background:rgba(0,0,0,.3);
}
</style>
</head>

<body>

<div class="stars"></div>

<!-- HEARTS -->
<script>
['❤','💖','💗','💘','💕'].forEach(()=>{});
for(let i=0;i<40;i++){
  const h=document.createElement('div');
  h.className='heart';
  h.innerHTML='❤';
  h.style.left=Math.random()*100+'vw';
  h.style.animationDuration=(6+Math.random()*7)+'s';
  document.body.appendChild(h);
}
</script>

<!-- LOCK -->
<div class="lock" id="lock">
  <div class="lock-box">
    <h2>Only For Navya 💖</h2>
    <p>Enter the magic word</p>
    <input id="pass" type="password" placeholder="Our Love ❤️">
    <button onclick="unlock()">Unlock</button>
  </div>
</div>

<audio id="bgMusic" loop>
  <source src="https://assets.mixkit.co/music/preview/mixkit-romantic-piano-644.mp3">
</audio>

<script>
function unlock(){
  if(pass.value.toLowerCase()==='navya'){
    lock.style.display='none';
    bgMusic.play();
  }
}
</script>

<!-- HERO -->
<div class="hero">
  <img src="navya.jpg" class="portrait">
  <h1>Happy Birthday Navya ❤️</h1>
  <p>You are my today, my tomorrow, my forever. This website is my heart — lovingly created by Amaresh only for you.</p>
  <a href="#love" class="btn">Open My Heart</a>
</div>

<!-- LOVE -->
<section id="love">
  <div class="section-title"><h2>Why You Mean Everything</h2></div>
  <div class="cards">
    <div class="card"><i class="fas fa-heart"></i><h3>My Safe Place</h3><p>With you, life feels peaceful.</p></div>
    <div class="card"><i class="fas fa-star"></i><h3>My Inspiration</h3><p>Your smile makes me better.</p></div>
    <div class="card"><i class="fas fa-infinity"></i><h3>My Forever</h3><p>I choose you — always.</p></div>
  </div>
</section>

<!-- PROPOSAL -->
<section class="proposal">
  <h2>Will You Always Be Mine? 💍</h2>
  <p>No matter where life takes us, my heart finds you.</p>
  <div class="proposal-btns">
    <button class="yes" onclick="accept()">YES 💖</button>
    <button class="no" onclick="reject()">NO 🙈</button>
  </div>
  <div class="secret" id="secret">
    You chose YES… which means FOREVER with me 💞 — Amaresh
  </div>
</section>

<footer>Made with ❤ by <strong>Amaresh</strong> for <strong>Navya</strong></footer>

<script>
function accept(){
  secret.style.display='block';
  alert('You just made me the happiest person alive ❤️');
}
function reject(){
  alert('Nice try 😌❤️');
}
</script>

</body>
</html>
