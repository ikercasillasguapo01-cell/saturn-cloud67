
<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Saturn Cloud Gaming</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#100c0a;color:white;font-family:Arial,sans-serif;padding-bottom:85px}
header{padding:20px;display:flex;justify-content:space-between;align-items:center}
.logo{font-size:24px;font-weight:bold;color:#ffc66c}
h2{padding:0 18px}
.hero{margin:12px;padding:25px 20px;border-radius:22px;background:linear-gradient(140deg,#28205e,#693a91,#151020);min-height:190px}
.hero h1{font-size:30px}
.hero p{color:#ddd}
button{cursor:pointer;border:0;border-radius:12px;padding:12px;background:#ffc66c;color:#24160a;font-weight:bold}
.search{margin:15px;padding:13px;width:calc(100% - 30px);border:1px solid #65513c;border-radius:12px;background:#211a16;color:white;font-size:16px}
.games{display:grid;grid-template-columns:1fr 1fr;gap:12px;padding:12px}
.game{background:#211a18;border:1px solid #493626;border-radius:15px;overflow:hidden}
.cover{height:115px;display:grid;place-items:center;font-size:48px;background:linear-gradient(135deg,#37265e,#a05b42)}
.game h3{font-size:15px;margin:10px}
.game p{font-size:12px;color:#c5b9ac;margin:10px}
.game button{margin:0 10px 12px}
nav{position:fixed;bottom:0;left:0;right:0;background:#1c1511;border-top:1px solid #61472d;display:flex;justify-content:space-around;padding:13px 3px}
nav button{background:none;color:#eacb9d;padding:8px 5px}
nav button.active{color:#ffc66c}
.hidden{display:none}
</style>
</head>
<body>
<header>
  <div class="logo">🪐 SATURN CLOUD</div>
  <span>🎮</span>
</header>

<section class="hero">
  <small>⭐ BIENVENIDO A SATURN</small>
  <h1>Tu mundo de juegos</h1>
  <p>Descubre tu próxima aventura.</p>
  <button onclick="show('catalogo')">Ver catálogo</button>
</section>

<h2 id="heading">🔥 Juegos destacados</h2>
<input class="search" id="search" placeholder="🔍 Buscar videojuegos..." oninput="render()">

<div class="games" id="games"></div>

<nav>
<button class="active" onclick="show('inicio',this)">🏠<br>Inicio</button>
<button onclick="show('catalogo',this)">📁<br>Catálogo</button>
<button onclick="show('favoritos',this)">❤️<br>Favoritos</button>
</nav>

<script>
const games=[
 {name:"GTA V",genre:"Acción",emoji:"🚗"},
 {name:"Minecraft",genre:"Aventura",emoji:"⛏️"},
 {name:"Fortnite",genre:"Batalla",emoji:"🎯"},
 {name:"Palworld",genre:"Aventura",emoji:"🐉"},
 {name:"Forza Horizon",genre:"Carreras",emoji:"🏎️"},
 {name:"Ori",genre:"Plataforma",emoji:"🌳"}
];
let favorites=[];
let page="inicio";

function render(){
 const term=document.getElementById("search").value.toLowerCase();
 let list=games.filter(g=>g.name.toLowerCase().includes(term));
 if(page==="favoritos")list=list.filter(g=>favorites.includes(g.name));
 document.getElementById("games").innerHTML=list.map(g=>`
 <article class="game">
 <div class="cover">${g.emoji}</div>
 <h3>${g.name}</h3>
 <p>${g.genre}</p>
 <button onclick="alert('Próximamente: conexión de juego en la nube')">🎮 Jugar</button>
 <button onclick="favorite('${g.name}')"> ${favorites.includes(g.name)?"❤️":"🤍"} </button>
 </article>`).join("");
}
function favorite(name){
 favorites=favorites.includes(name)?favorites.filter(x=>x!==name):[...favorites,name];
 render();
}
function show(section,btn){
 page=section;
 document.getElementById("heading").textContent=
 section==="favoritos"?"❤️ Mis favoritos":
 section==="catalogo"?"🎮 Catálogo de juegos":"🔥 Juegos destacados";
 document.querySelectorAll("nav button").forEach(b=>b.classList.remove("active"));
 if(btn)btn.classList.add("active");
 render();
}
render();
</script>
</body>
</html>
