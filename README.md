
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Bozkurt Network</title>
<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
font-family:Arial,sans-serif;
color:white;
background:
linear-gradient(rgba(3,13,28,.82),rgba(3,13,28,.95)),
url('https://images.unsplash.com/photo-1607513746994-51f730a44832?w=1600');
background-size:cover;
background-position:center;
background-attachment:fixed;
min-height:100vh;
}
header{
height:75px;
display:flex;
align-items:center;
justify-content:center;
background:#071a2dcc;
border-bottom:1px solid #38bdf8;
color:#7ddcff;
font-size:23px;
font-weight:900;
letter-spacing:3px;
}
.hero{
min-height:75vh;
display:flex;
flex-direction:column;
align-items:center;
justify-content:center;
text-align:center;
padding:40px 20px;
}
.logo{
font-size:65px;
margin-bottom:15px;
}
h1{
font-size:clamp(38px,7vw,76px);
font-weight:900;
text-shadow:0 4px 20px #000;
}
h1 span{color:#55cfff}
.desc{
color:#c6e8fa;
font-size:18px;
margin:22px 0 35px;
}
.buttons{
width:100%;
max-width:330px;
display:flex;
flex-direction:column;
gap:13px;
}
button{
padding:17px;
border:1px solid #55cfff;
border-radius:8px;
background:#102e4c;
color:white;
font-size:17px;
font-weight:bold;
cursor:pointer;
transition:.25s;
}
button:hover{
background:#55cfff;
color:#071525;
transform:scale(1.04);
box-shadow:0 0 20px #38bdf8;
}
.play{
background:#38bdf8;
color:#071525;
font-size:20px;
}
.ip{
color:#80dcff;
}
footer{
text-align:center;
padding:25px;
background:#061525;
color:#80a9c5;
border-top:1px solid #38bdf8;
}
</style>
</head>
<body>

<header>🐺 BOZKURT NETWORK</header>

<section class="hero">
<div class="logo">🐺</div>

<h1>BOZKURT NETWORK'E<br>
<span>HOŞ GELDİNİZ!</span></h1>

<p class="desc">
Gücünü Göster! Macera Seni Bekliyor.
</p>

<div class="buttons">
<button class="play" onclick="copyIP()">⚔ OYNA</button>

<button class="ip" onclick="copyIP()">
📋 bozkurtnw.falix.gg
</button>

<button onclick="alert('Destek sayfası yakında!')">
✉ DESTEK
</button>

<button onclick="alert('Yetkili başvuruları yakında!')">
🛡 YETKİLİ BAŞVURULAR
</button>

<button onclick="window.open('https://discord.com','_blank')">
💬 DISCORD
</button>

<button onclick="alert('Mağaza yakında!')">
🛒 MAĞAZA
</button>
</div>
</section>

<footer>
🐺 BOZKURT NETWORK
<br><br>
© 2026 Tüm Hakları Saklıdır.
</footer>

<script>
function copyIP(){
navigator.clipboard.writeText("bozkurtnw.falix.gg")
.then(()=>alert("BozkurtNW IP adresi kopyalandı!"))
.catch(()=>alert("IP: bozkurtnw.falix.gg"));
}
</script>

</body>
</html>

