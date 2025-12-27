surpriz
index.html
<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">

<title>Sana Özel 💖</title>

<style>
*{margin:0;padding:0;box-sizing:border-box}
body{
font-family:system-ui,sans-serif;
background:linear-gradient(135deg,#ff9ecb,#ffe4ec);
min-height:100vh;
}

.header{
text-align:center;
color:white;
font-size:22px;
margin:16px 0;
}

.card{
background:white;
border-radius:24px;
padding:20px;
margin:16px;
box-shadow:0 10px 25px rgba(0,0,0,.15);
}

.game{
display:grid;
grid-template-columns:repeat(4,1fr);
gap:10px;
max-width:300px;
margin:16px auto;
}

.tile{
height:60px;
border-radius:14px;
background:#ffb6d5;
font-size:26px;
display:flex;
align-items:center;
justify-content:center;
color:transparent;
}

.tile.open{background:white;color:#ff1493}

.message{
display:none;
text-align:center;
margin-top:10px;
color:#ff1493;
}

.final{
display:none;
position:fixed;
top:0;left:0;right:0;bottom:0;
background:linear-gradient(135deg,#ff5fa2,#ffc1dc);
display:flex;
align-items:center;
justify-content:center;
color:white;
font-size:28px;
text-align:center;
}
</style>
</head>

<body>

<div class="header">💖 Sana Özel</div>

<div class="card">
<p style="text-align:center">Kalpleri eşleştir 💗</p>
<div class="game" id="game"></div>
<div class="message" id="msg">
Seni tanıdığım gün her şey güzelleşti 🌸
</div>
</div>

<div class="final" id="final">
💖 Seni Çok Seviyorum 💖
</div>

<script>
const emojis=['💖','💖','😍','😍','🌸','🌸','💋','💋'].sort(()=>0.5-Math.random());
let ilk=null,kilit=false,eslesme=0;

emojis.forEach(e=>{
const kutu=document.createElement('div');
kutu.className='tile';
kutu.innerText=e;
kutu.onclick=()=>{
if(kilit||kutu.classList.contains('open'))return;
kutu.classList.add('open');
if(!ilk){ilk=kutu;}
else{
kilit=true;
if(ilk.innerText===kutu.innerText){
eslesme++;sifirla();
if(eslesme===4){
document.getElementById('msg').style.display='block';
setTimeout(()=>document.getElementById('final').style.display='flex',1000);
}
}else{
setTimeout(()=>{
ilk.classList.remove('open');
kutu.classList.remove('open');
sifirla();
},600);
}
}
};
document.getElementById('game').appendChild(kutu);
});

function sifirla(){ilk=null;kilit=false}
</script>

</body>
</html>
