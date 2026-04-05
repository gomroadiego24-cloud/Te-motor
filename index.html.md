<!DOCTYPE html>  
<html lang="es">  
<head>  
<meta charset="UTF-8">  
<title>Para Brenda ❤️</title>  
  
<style>  
body {  
  margin: 0;  
  background: linear-gradient(135deg, #ff4d6d, #c9184a);  
  font-family: Arial;  
  text-align: center;  
  color: white;  
  overflow: hidden;  
}  
  
h1 {  
  margin-top: 30px;  
  font-size: 40px;  
  animation: glow 2s infinite alternate;  
}  
  
@keyframes glow {  
  from { text-shadow: 0 0 10px #fff; }  
  to { text-shadow: 0 0 40px #ffd6e0; }  
}  
  
h2 {  
  margin-top: -10px;  
}  
  
.heart {  
  position: relative;  
  width: 320px;  
  height: 300px;  
  margin: 30px auto;  
}  
  
.heart img {  
  position: absolute;  
  width: 85px;  
  height: 85px;  
  border-radius: 12px;  
  object-fit: cover;  
  animation: float 4s infinite ease-in-out;  
}  
  
@keyframes float {  
  0%,100% { transform: translateY(0); }  
  50% { transform: translateY(-12px); }  
}  
  
/* posiciones corazón */  
.img1 { top: 60px; left: 0; }  
.img2 { top: 0; left: 70px; }  
.img3 { top: 0; right: 70px; }  
.img4 { top: 60px; right: 0; }  
.img5 { top: 120px; left: 70px; }  
.img6 { top: 120px; right: 70px; }  
.img7 { top: 180px; left: 120px; }  
  
p {  
  padding: 20px;  
  font-size: 18px;  
  animation: fade 3s ease-in;  
}  
  
@keyframes fade {  
  from { opacity: 0; }  
  to { opacity: 1; }  
}  
  
/* corazones cayendo */  
.heart-fall {  
  position: fixed;  
  top: -10px;  
  color: pink;  
  animation: fall linear infinite;  
}  
  
@keyframes fall {  
  to {  
    transform: translateY(100vh);  
  }  
}  
</style>  
</head>  
  
<body>  
  
<h1>TE AMO ❤️</h1>  
<h2>Brenda Guadalupe 💖</h2>  
  
<div class="heart">  
  <img src="foto1.jpg" class="img1">  
  <img src="foto2.jpg" class="img2">  
  <img src="foto3.jpg" class="img3">  
  <img src="foto4.jpg" class="img4">  
  <img src="foto1.jpg" class="img5">  
  <img src="foto2.jpg" class="img6">  
  <img src="foto3.jpg" class="img7">  
</div>  
  
<p>  
No existe forma de medir lo que siento por ti…<br><br>  
Porque lo que tú provocas en mí<br>  
va más allá de cualquier palabra 🌌<br><br>  
Te amo hoy, mañana y en cada universo posible ❤️  
</p>  
  
<!-- música (puedes cambiar el link) -->  
<audio autoplay loop>  
  <source src="https://www.bensound.com/bensound-music/bensound-romantic.mp3" type="audio/mpeg">  
</audio>  
  
<script>  
function crearCorazon() {  
  const heart = document.createElement("div");  
  heart.classList.add("heart-fall");  
  heart.innerHTML = "❤️";  
  heart.style.left = Math.random() * 100 + "vw";  
  heart.style.animationDuration = (Math.random() * 3 + 2) + "s";  
  document.body.appendChild(heart);  
  
  setTimeout(() => {  
    heart.remove();  
  }, 5000);  
}  
  
setInterval(crearCorazon, 300);  
</script>  
  
</body>  
</html>  
