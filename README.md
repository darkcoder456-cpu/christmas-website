<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Christmas World 3D | DarkCoder</title>

<style>

* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

html {
    scroll-behavior: smooth;
}

body {
    background: #020914;
    color: white;
    font-family: Arial, sans-serif;
    overflow-x: hidden;
}

/* BACKGROUND */

body {
    background:
    radial-gradient(circle at top, #163c43, #020914 65%);
}

/* NAVBAR */

nav {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 22px 7%;
    background: rgba(0,0,0,.65);
    border-bottom: 1px solid #00ff99;
    position: sticky;
    top: 0;
    z-index: 100;
    backdrop-filter: blur(10px);
}

.logo {
    font-size: 23px;
    color: #00ff99;
    font-weight: bold;
    text-shadow: 0 0 15px #00ff99;
}

nav a {
    color: white;
    text-decoration: none;
    margin: 10px;
}

nav a:hover {
    color: #00ff99;
}

/* HERO */

.hero {
    min-height: 90vh;
    display: flex;
    justify-content: center;
    align-items: center;
    flex-direction: column;
    text-align: center;
    position: relative;
    padding: 30px 15px;
}

.hero h1 {
    font-size: clamp(40px, 8vw, 85px);
    color: #00ff99;
    animation: neon 2s infinite alternate;
}

@keyframes neon {
    from {
        text-shadow: 0 0 10px #00ff99;
    }
    to {
        text-shadow: 0 0 35px #00ff99,
                     0 0 70px green;
    }
}

.hero p {
    margin: 20px;
    font-size: 19px;
}

/* TREE */

.tree {
    font-size: 150px;
    animation: rotateTree 4s infinite ease-in-out;
    filter: drop-shadow(0 0 25px green);
}

@keyframes rotateTree {
    0%,100% {
        transform: rotate(-5deg) scale(1);
    }

    50% {
        transform: rotate(5deg) scale(1.1);
    }
}

/* SANTA */

.santa {
    position: absolute;
    top: 15%;
    left: -150px;
    font-size: 65px;
    animation: fly 12s linear infinite;
}

@keyframes fly {
    from { left: -150px; }
    to { left: 110%; }
}

/* BUTTON */

button {
    padding: 15px 30px;
    margin: 10px;
    background: #00ff99;
    border: none;
    border-radius: 30px;
    color: #00150b;
    font-size: 16px;
    font-weight: bold;
    cursor: pointer;
    transition: .3s;
}

button:hover {
    transform: scale(1.1);
    box-shadow: 0 0 25px #00ff99;
}

/* SECTION */

section {
    padding: 75px 8%;
    text-align: center;
}

h2 {
    color: #00ff99;
    font-size: 35px;
    margin-bottom: 30px;
}

/* SNOW */

#snow {
    position: fixed;
    inset: 0;
    pointer-events: none;
    z-index: 50;
}

/* CARDS */

.cards {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 25px;
}

.card {
    background: rgba(0,255,153,.08);
    border: 1px solid #00ff99;
    border-radius: 20px;
    width: 220px;
    padding: 30px;
    transition: .4s;
}

.card:hover {
    transform: translateY(-15px);
    box-shadow: 0 0 30px #00ff99;
}

.card span {
    font-size: 65px;
    display: block;
    margin-bottom: 15px;
}

/* COUNTDOWN */

.timer {
    display: flex;
    justify-content: center;
    flex-wrap: wrap;
    gap: 15px;
}

.time {
    background: #062d27;
    border: 2px solid #00ff99;
    border-radius: 15px;
    padding: 25px;
    min-width: 100px;
}

.time h3 {
    font-size: 35px;
    color: #00ff99;
}

/* GALLERY */

.gallery {
    display: grid;
    grid-template-columns: repeat(auto-fit,minmax(130px,1fr));
    gap: 20px;
    max-width: 850px;
    margin: auto;
}

.gallery div {
    background: #073d30;
    padding: 30px 10px;
    border-radius: 15px;
    font-size: 60px;
    transition: .3s;
}

.gallery div:hover {
    transform: scale(1.1) rotate(5deg);
}

/* GREETING */

.greeting {
    max-width: 700px;
    margin: auto;
    padding: 35px;
    border: 2px solid #00ff99;
    background: #05261f;
    border-radius: 20px;
    line-height: 2;
}

/* FOOTER */

footer {
    text-align: center;
    padding: 40px;
    background: #01060d;
    color: #00ff99;
}

/* MOBILE */

@media(max-width:600px) {

    nav {
        flex-direction: column;
        gap: 15px;
    }

    nav a {
        margin: 5px;
    }

    .tree {
        font-size: 100px;
    }

}

</style>
</head>

<body>

<canvas id="snow"></canvas>

<!-- NAVIGATION -->

<nav>

<div class="logo">
🎄 DARKCODER CHRISTMAS
</div>

<div>
<a href="#home">Home</a>
<a href="#gifts">Gifts</a>
<a href="#gallery">Gallery</a>
<a href="#countdown">Countdown</a>
</div>

</nav>

<!-- HERO -->

<div class="hero" id="home">

<div class="santa">🎅🛷🦌</div>

<div class="tree">🎄</div>

<h1>MERRY CHRISTMAS</h1>

<p>
Welcome to the magical Christmas universe!
</p>

<button onclick="surprise()">
🎁 Christmas Surprise
</button>

<button onclick="bell()">
🔔 Ring Bell
</button>

<div id="surpriseText"></div>

</div>

<!-- CHRISTMAS COUNTDOWN -->

<section id="countdown">

<h2>⏳ Christmas Countdown 2026</h2>

<div class="timer">

<div class="time">
<h3 id="days">00</h3>
Days
</div>

<div class="time">
<h3 id="hours">00</h3>
Hours
</div>

<div class="time">
<h3 id="minutes">00</h3>
Minutes
</div>

<div class="time">
<h3 id="seconds">00</h3>
Seconds
</div>

</div>

</section>

<!-- GIFTS -->

<section id="gifts">

<h2>🎁 Magical Gift Center</h2>

<div class="cards">

<div class="card" onclick="openGift(1)">
<span>🎁</span>
<h3>Golden Gift</h3>
<p>Open your surprise</p>
</div>

<div class="card" onclick="openGift(2)">
<span>🎄</span>
<h3>Christmas Gift</h3>
<p>Discover magic</p>
</div>

<div class="card" onclick="openGift(3)">
<span>⭐</span>
<h3>Star Gift</h3>
<p>Discover happiness</p>
</div>

</div>

</section>

<!-- GALLERY -->

<section id="gallery">

<h2>🌟 Christmas Gallery</h2>

<div class="gallery">

<div>🎅</div>
<div>🎄</div>
<div>❄️</div>
<div>🔔</div>
<div>🎁</div>
<div>⭐</div>
<div>🦌</div>
<div>🕯️</div>

</div>

</section>

<!-- GREETING -->

<section>

<h2>💌 Christmas Greetings</h2>

<div class="greeting">

<h2>Merry Christmas 2026!</h2>

<p>
May this beautiful Christmas bring happiness,
love, peace and success into your life.

May every snowflake bring a smile,
every star bring hope,
and every gift bring joy.

Have a wonderful Christmas!
</p>

<br>

<h2>🎅 HO HO HO! 🎄</h2>

</div>

</section>

<!-- FOOTER -->

<footer>

<h2>🎄 DARKCODER 🎄</h2>

<p>Christmas World 3D Edition</p>

<p>Made with ❤️ using HTML, CSS & JavaScript</p>

<p>© 2026 DarkCoder</p>

</footer>

<script>

/* SNOW ENGINE */

const canvas = document.getElementById("snow");
const ctx = canvas.getContext("2d");

let snowflakes = [];

function resize() {
    canvas.width = innerWidth;
    canvas.height = innerHeight;
}

window.addEventListener("resize",resize);
resize();

for(let i=0;i<180;i++) {

    snowflakes.push({
        x:Math.random()*canvas.width,
        y:Math.random()*canvas.height,
        r:Math.random()*4+1,
        s:Math.random()*2+0.5
    });

}

function animateSnow() {

    ctx.clearRect(0,0,canvas.width,canvas.height);
    ctx.fillStyle="white";
    ctx.beginPath();

    snowflakes.forEach(f=>{

        ctx.moveTo(f.x,f.y);
        ctx.arc(f.x,f.y,f.r,0,Math.PI*2);

        f.y+=f.s;
        f.x+=Math.sin(f.y/30)*0.5;

        if(f.y>canvas.height) {
            f.y=-10;
            f.x=Math.random()*canvas.width;
        }

    });

    ctx.fill();
    requestAnimationFrame(animateSnow);

}

animateSnow();

/* CHRISTMAS COUNTDOWN */

function updateCountdown() {

    const target =
    new Date("December 25, 2026 00:00:00").getTime();

    const diff = target-Date.now();

    if(diff<=0) return;

    document.getElementById("days").textContent =
    Math.floor(diff/86400000);

    document.getElementById("hours").textContent =
    Math.floor(diff%86400000/3600000);

    document.getElementById("minutes").textContent =
    Math.floor(diff%3600000/60000);

    document.getElementById("seconds").textContent =
    Math.floor(diff%60000/1000);

}

setInterval(updateCountdown,1000);
updateCountdown();

/* SURPRISE */

function surprise() {

    document.getElementById("surpriseText").innerHTML =
    "<h2>🎅 HO HO HO!</h2>" +
    "<h3>Merry Christmas! ❤️</h3>";

    confetti();

}

/* GIFTS */

function openGift(n) {

    const gifts = {
        1:"🎁 Golden happiness!",
        2:"🎄 Christmas magic!",
        3:"⭐ Unlimited wishes!"
    };

    alert(gifts[n]);

}

/* CONFETTI */

function confetti() {

    const emojis=["🎄","⭐","🎁","❄️","🎅"];

    for(let i=0;i<40;i++) {

        const el=document.createElement("div");

        el.textContent =
        emojis[Math.floor(Math.random()*emojis.length)];

        el.style.position="fixed";
        el.style.left=Math.random()*100+"vw";
        el.style.top="-40px";
        el.style.fontSize="25px";
        el.style.zIndex="200";

        document.body.appendChild(el);

        el.animate([
            {transform:"translateY(0) rotate(0deg)"},
            {transform:`translateY(${innerHeight+100}px) rotate(720deg)`}
        ],{
            duration:2500+Math.random()*1500
        }).onfinish=()=>el.remove();

    }

}

/* BELL SOUND */

function bell() {

    const AudioCtx =
    window.AudioContext || window.webkitAudioContext;

    const audio = new AudioCtx();

    [880,1174,880].forEach((freq,i)=>{

        const osc=audio.createOscillator();
        const gain=audio.createGain();

        osc.frequency.value=freq;
        osc.type="sine";

        gain.gain.setValueAtTime(
            0.15,audio.currentTime+i*.3
        );

        gain.gain.exponentialRampToValueAtTime(
            0.001,audio.currentTime+i*.3+.5
        );

        osc.connect(gain);
        gain.connect(audio.destination);

        osc.start(audio.currentTime+i*.3);
        osc.stop(audio.currentTime+i*.3+.5);

    });

}

</script>

</body>
</html>
