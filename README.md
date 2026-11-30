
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
background:#071421;
color:white;
text-align:center;
min-height:100vh;
}
header{
padding:25px;
background:#0b2035;
border-bottom:1px solid #38bdf8;
color:#7ddcff;
font-size:25px;
font-weight:bold;
letter-spacing:3px;
}
.hero{
padding:120px 15px 70px;
}
h1{
font-size:clamp(38px,7vw,75px);
}
h1 span{color:#38bdf8}
.hero p{
margin:25px 0 35px;
color:#a9cce0;
font-size:18px;
}
.buttons{
display:flex;
flex-direction:column;
gap:15px;
max-width:330px;
margin:auto;
}
button{
padding:18px;
border:1px solid #38bdf8;
border-radius:12px;
background:#102c45;
color:white;
font-size:18px;
font-weight:bold;
cursor:pointer;
transition:.3s;
}
button:hover{
background:#38bdf8;
color:#071421;
box-shadow:0 0 25px #38bdf8;
transform:translateY(-3px);
}
.play{
background:#38bdf8;
color:#071421;
}
footer{
margin-top:60px;
padding:25px;
color:#7196ae;
border-top:1px solid #19364c;
}
</style>
</head>
<body>

<header>🐺 BOZKURT NETWORK</header>

<section class="hero">
<h1>BOZKURT NETWORK'E<br><span>HOŞ GELDİNİZ!</span></h1>
<p>En iyi Minecraft macerasına hazır mısın?</p>

<div class="buttons">
<button class="play" onclick="copyIP()">⚔ OYNA</button>
<button onclick="copyIP()">📋 bozkurtnw.falix.gg</button>
<button onclick="alert('Destek yakında!')">DESTEK</button>
<button onclick="alert('Başvurular yakında!')">YETKİLİ BAŞVURULAR</button>
<button onclick="window.open('https://discord.com','_blank')">DISCORD</button>
<button onclick="alert('Mağaza yakında!')">MAĞAZA</button>
</div>
</section>

<footer>
© 2026 BOZKURT NETWORK
<br><br>
Tüm hakları saklıdır.
</footer>

<script>
function copyIP(){
navigator.clipboard.writeText("bozkurtnw.falix.gg")
.then(()=>alert("IP başarıyla kopyalandı!"))
.catch(()=>alert("Sunucu IP: bozkurtnw.falix.gg"));
}
</script>

</body>
</html>

