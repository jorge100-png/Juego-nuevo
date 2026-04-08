<!DOCTYPE html><html lang="es">
<head>
<meta charset="UTF-8">
<title>Esquiva o Muere 😈</title>
<style>
  body { margin:0; overflow:hidden; background:#111; }
  #player {
    width:50px; height:50px; background:#00ffcc;
    position:absolute; bottom:20px; left:50%; transform:translateX(-50%);
  }
  .enemy {
    width:40px; height:40px; background:red;
    position:absolute; top:0;
  }
</style>
</head>
<body>
<div id="player"></div>
<script>
const player = document.getElementById("player");
let playerX = window.innerWidth / 2;// mover jugador window.addEventListener("mousemove", e => { playerX = e.clientX; player.style.left = playerX + "px"; });

function createEnemy(){ const enemy = document.createElement("div"); enemy.classList.add("enemy"); enemy.style.left = Math.random()*window.innerWidth + "px"; document.body.appendChild(enemy);

let y = 0; const fall = setInterval(()=>{ y += 5; enemy.style.top = y + "px";

// colisión
const pRect = player.getBoundingClientRect();
const eRect = enemy.getBoundingClientRect();

if(!(pRect.right < eRect.left || 
     pRect.left > eRect.right || 
     pRect.bottom < eRect.top || 
     pRect.top > eRect.bottom)){
  clearInterval(fall);
  alert("Perdiste 😂, eres malísimo");
  location.reload();
}

if(y > window.innerHeight){
  clearInterval(fall);
  enemy.remove();
}

}, 30); }

setInterval(createEnemy, 800); </script>

</body>
</html>
