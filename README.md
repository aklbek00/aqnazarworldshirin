
<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AKNAZAR ❤️ SHIRIN</title>
<style>
*{box-sizing:border-box;margin:0;padding:0}
body{
font-family:Arial,sans-serif;
background:linear-gradient(135deg,#ff4d8d,#ff9a9e,#fad0c4);
color:white;text-align:center;overflow-x:hidden;
}
header{padding:100px 15px 60px}
h1{font-size:clamp(35px,8vw,70px);text-shadow:0 0 25px #a00040}
h2{font-size:30px;margin-bottom:20px}
p{font-size:19px;line-height:1.8}
section{
width:90%;max-width:850px;margin:25px auto;padding:35px 20px;
background:#ffffff30;border:1px solid #ffffff70;
border-radius:25px;backdrop-filter:blur(10px);
box-shadow:0 10px 30px #a52a5533;
}
button{
padding:15px 25px;border:0;border-radius:30px;
background:white;color:#ff477e;font-size:17px;
font-weight:bold;cursor:pointer;margin:12px;
}
button:hover{transform:scale(1.08)}
.heart{font-size:60px;animation:beat 1s infinite}
@keyframes beat{50%{transform:scale(1.25)}}
.food{font-size:45px;margin:20px}
footer{padding:40px;font-weight:bold}
.floating{position:fixed;bottom:-40px;pointer-events:none;animation:up 7s linear forwards}
@keyframes up{to{transform:translateY(-110vh) rotate(360deg);opacity:0}}
</style>
</head>
<body>

<header>
<div class="heart">❤️</div>
<h1>AKNAZAR ❤️ SHIRIN</h1>
<p>Два имени — одна история!</p>
<button onclick="toggleMusic()">🎵 Включить музыку</button>
</header>

<audio id="music" loop>
<source src="malvina.mp3" type="audio/mpeg">
</audio>

<section>
<h2>❤️ AKNAZAR</h2>
<p>AKNAZAR — главный герой этой истории. Здесь начинается мир улыбок, дружбы и незабываемых воспоминаний!</p>
</section>

<section>
<h2>🌸 SHIRIN</h2>
<p>SHIRIN — особенная часть этой истории. У неё есть одна суперспособность: она ВСЕГДА ХОЧЕТ ЕСТЬ! 😂</p>
<div class="food">🍕 🍔 🍟 🍰 🍫 🍦</div>
<button onclick="food()">Что хочет SHIRIN?</button>
<p id="foodResult"></p>
</section>

<section>
<h2>💌 НАША ИСТОРИЯ</h2>
<p>Пусть каждый день будет наполнен смехом, радостью и яркими моментами. AKNAZAR ❤️ SHIRIN навсегда останется красивой историей!</p>
<div class="heart">💕</div>
</section>

<section>
<h2>🎁 СЮРПРИЗ</h2>
<button onclick="surprise()">Нажми сюда!</button>
<p id="surpriseText"></p>
</section>

<footer>
AKNAZAR ❤️ SHIRIN
<p>СОЗДАНО АКНАЗАРОМ 👑</p>
</footer>

<script>
const music=document.getElementById("music");

function toggleMusic(){
if(music.paused){
music.play().catch(()=>alert("Добавь файл malvina.mp3 рядом с index.html"));
}else{
music.pause();
}
}

window.addEventListener("load",()=>{
music.play().catch(()=>{});
});

function food(){
const foods=["ПИЦЦУ 🍕","БУРГЕР 🍔","ШОКОЛАД 🍫","МОРОЖЕНОЕ 🍦","КАРТОШКУ ФРИ 🍟","ТОРТ 🎂"];
document.getElementById("foodResult").innerText="SHIRIN ХОЧЕТ: "+foods[Math.floor(Math.random()*foods.length)]+" 😂";
}

function surprise(){
document.getElementById("surpriseText").innerText="AKNAZAR ❤️ SHIRIN — вы лучшие! 💗";
}

function createHeart(){
const h=document.createElement("div");
h.className="floating";
h.innerText="❤️";
h.style.left=Math.random()*100+"vw";
h.style.fontSize=(15+Math.random()*30)+"px";
document.body.appendChild(h);
setTimeout(()=>h.remove(),7000);
}
setInterval(createHeart,500);
</script>

</body>
</html>
