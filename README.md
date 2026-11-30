<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Mis 18 años | Christian Fabián</title>
<style>
@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500;600&family=Montserrat:wght@300;400;500;600&display=swap');
*{margin:0;padding:0;box-sizing:border-box}
:root{--gold:#e7c77d;--light-gold:#fff0c4}
body{min-height:100vh;background:#050912;color:#fff;font-family:Montserrat,sans-serif;overflow-x:hidden}
.background{position:fixed;inset:0;background:radial-gradient(ellipse at 50% 0%,#1c3556 0%,transparent 60%),radial-gradient(ellipse at 10% 90%,#15213a 0%,transparent 45%),#050912;z-index:-3}
canvas{position:fixed;inset:0;pointer-events:none;z-index:5}
.stars{position:fixed;inset:0;pointer-events:none;z-index:-1}
.star{position:absolute;color:var(--gold);animation:twinkle 3s infinite ease-in-out}
@keyframes twinkle{0%,100%{opacity:.15;transform:scale(.7)}50%{opacity:1;transform:scale(1.3)}}
.wrapper{min-height:100vh;display:flex;align-items:center;justify-content:center;padding:45px 20px}
.card{position:relative;width:100%;max-width:470px;padding:42px 30px;text-align:center;background:linear-gradient(145deg,#15243aee,#080f1cee 75%);border:1px solid #c7a45d;outline:1px solid #c7a45d55;outline-offset:7px;box-shadow:0 0 0 7px #c7a45d0b,0 0 0 8px #c7a45d40,0 25px 100px #000a,inset 0 0 50px #c7a45d08;animation:cardEntrance 1.6s cubic-bezier(.2,.8,.2,1) both}
.card:before,.card:after{content:"✦";position:absolute;color:var(--gold);font-size:25px}
.card:before{top:12px;left:15px}.card:after{bottom:12px;right:15px}
@keyframes cardEntrance{from{opacity:0;transform:translateY(60px) scale(.92);filter:blur(8px)}to{opacity:1;transform:translateY(0) scale(1);filter:blur(0)}}
.top-line{width:75px;height:1px;margin:0 auto 24px;background:linear-gradient(90deg,transparent,var(--gold),transparent)}
.eyebrow{color:var(--gold);font-size:10px;letter-spacing:5px;text-transform:uppercase}
h1{font-family:'Cormorant Garamond',serif;font-weight:300;font-size:clamp(34px,9vw,52px);line-height:1.05;margin:25px 0 10px;color:#fff7e8}
h1 span{display:block;font-style:italic;color:var(--gold)}
.age-wrap{position:relative;width:230px;height:190px;margin:5px auto;display:flex;justify-content:center;align-items:center}
.age{font-family:'Cormorant Garamond',serif;font-size:150px;font-weight:300;line-height:1;letter-spacing:-8px;color:var(--light-gold);text-shadow:0 0 35px #e7c77d55;animation:glow 4s infinite ease-in-out}
.age-ring{position:absolute;width:170px;height:170px;border:1px solid #e7c77d55;border-radius:50%;animation:rotate 18s linear infinite}
.age-ring:before{content:"✦";position:absolute;top:-10px;left:50%;color:var(--gold);font-size:20px}
.age-ring:after{content:"✧";position:absolute;bottom:-10px;left:50%;color:var(--gold);font-size:20px}
@keyframes rotate{to{transform:rotate(360deg)}}
@keyframes glow{0%,100%{text-shadow:0 0 20px #e7c77d33}50%{text-shadow:0 0 50px #e7c77daa}}
.name{font-family:'Cormorant Garamond',serif;font-size:30px;font-style:italic;color:var(--gold);line-height:1.2}
.divider{display:flex;align-items:center;gap:12px;margin:22px auto;max-width:220px;color:var(--gold)}
.divider:before,.divider:after{content:"";flex:1;height:1px;background:linear-gradient(90deg,transparent,#c7a45d)}
.divider:after{background:linear-gradient(90deg,#c7a45d,transparent)}
.message{max-width:340px;margin:auto;font-size:12px;line-height:2;font-weight:300;color:#d5dce7}
.details{margin:28px 0;padding:20px 12px;border-top:1px solid #c7a45d55;border-bottom:1px solid #c7a45d55}
.details p{font-size:11px;letter-spacing:2px;line-height:2.2;color:var(--gold)}
.details .date{font-family:'Cormorant Garamond',serif;font-size:27px;letter-spacing:1px;color:#fff0c4}
.details .time{font-size:15px;color:#fff0c4}
.details .place{font-size:13px;letter-spacing:1px;color:#fff0c4}
button{padding:15px 25px;background:transparent;border:1px solid var(--gold);color:var(--gold);font-family:Montserrat,sans-serif;font-size:10px;letter-spacing:2px;cursor:pointer;transition:.4s}
button:hover{background:var(--gold);color:#101827;box-shadow:0 0 25px #e7c77d55;transform:translateY(-3px)}
#surprise{display:none;margin-top:25px;padding:20px 15px;border:1px solid #c7a45d55;background:#c7a45d08;font-size:12px;line-height:2;color:#fff0c4}
#surprise.show{display:block;animation:fadeIn 1s ease both}
#surprise strong{display:block;font-family:'Cormorant Garamond',serif;font-size:28px;font-weight:400;color:var(--gold);margin-top:10px}
.footer{margin-top:35px;font-size:9px;letter-spacing:4px;color:#9c8b68}
@keyframes fadeIn{from{opacity:0;transform:translateY(15px)}to{opacity:1;transform:translateY(0)}}
@media(max-width:380px){.card{padding:35px 20px}.age{font-size:125px}.age-wrap{height:160px}.age-ring{width:145px;height:145px}.name{font-size:26px}}
</style>
</head>
<body>
<div class="background"></div><div class="stars" id="stars"></div><canvas id="confetti"></canvas>
<main class="wrapper"><section class="card">
<div class="top-line"></div><p class="eyebrow">Una noche para recordar</p>
<h1>Mis primeros <span>18 años</span></h1>
<div class="age-wrap"><div class="age-ring"></div><div class="age">18</div></div>
<p class="name">Christian Fabián<br>Canchari Huasasquiche</p>
<div class="divider">✦</div>
<p class="message">Una nueva etapa comienza, llena de sueños, aventuras y grandes oportunidades. Hoy quiero celebrar contigo este momento tan especial de mi vida.</p>
<div class="details"><p>ESTÁS INVITADO A CELEBRAR</p><p class="date">19 de diciembre</p><p class="time">9:00 P. M.</p><p class="place">SUDUNICA</p><p>C. HUÁNUCO 480</p></div>
<button onclick="openSurprise()">✦ &nbsp; ABRIR MENSAJE ESPECIAL &nbsp; ✦</button>
<div id="surprise">Que esta nueva etapa esté llena de éxitos, felicidad y momentos inolvidables. Que nunca te falten motivos para soñar ni personas con quienes compartir tus logros.<strong>¡Te espero para celebrar mis 18!</strong></div>
<div class="footer">UNA NOCHE · MIL RECUERDOS</div><div class="top-line" style="margin-top:25px"></div>
</section></main>
<script>
const stars=document.getElementById("stars");
for(let i=0;i<65;i++){const star=document.createElement("span");star.className="star";star.textContent=Math.random()>.5?"✦":"·";star.style.left=Math.random()*100+"%";star.style.top=Math.random()*100+"%";star.style.fontSize=(Math.random()*12+5)+"px";star.style.animationDelay=Math.random()*5+"s";star.style.animationDuration=(Math.random()*3+2)+"s";stars.appendChild(star)}
function openSurprise(){const surprise=document.getElementById("surprise");surprise.classList.toggle("show");if(surprise.classList.contains("show"))celebrate()}
const canvas=document.getElementById("confetti"),ctx=canvas.getContext("2d");let pieces=[],animationFrame;
function resizeCanvas(){canvas.width=window.innerWidth;canvas.height=window.innerHeight}
window.addEventListener("resize",resizeCanvas);resizeCanvas();
function celebrate(){cancelAnimationFrame(animationFrame);pieces=[];for(let i=0;i<130;i++)pieces.push({x:Math.random()*canvas.width,y:-Math.random()*canvas.height,size:Math.random()*5+2,speed:Math.random()*3+2,drift:Math.random()*2-1,rotation:Math.random()*360,color:Math.random()>.5?"#e7c77d":"#fff0c4"});animateConfetti()}
function animateConfetti(){ctx.clearRect(0,0,canvas.width,canvas.height);pieces.forEach(p=>{p.y+=p.speed;p.x+=p.drift;p.rotation+=3;ctx.save();ctx.translate(p.x,p.y);ctx.rotate(p.rotation*Math.PI/180);ctx.fillStyle=p.color;ctx.fillRect(-p.size/2,-p.size/2,p.size,p.size);ctx.restore()});pieces=pieces.filter(p=>p.y<canvas.height+20);if(pieces.length)animationFrame=requestAnimationFrame(animateConfetti);else ctx.clearRect(0,0,canvas.width,canvas.height)}
</script>
</body>
</html>
