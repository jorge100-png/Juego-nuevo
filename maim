<!DOCTYPE html>
<html>
<head>
<title>Esquiva o Muere 😈</title>
<style>
body { margin:0; overflow:hidden; background:#111; }
#player {
  width:50px;
  height:50px;
  background:#00ffcc;
  position:absolute;
  bottom:20px;
  left:50%;
  transform:translateX(-50%);
}
.enemy {
  width:40px;
  height:40px;
  background:red;
  position:absolute;
  top:0;
}
</style>
</head>

<body>

<div id="player"></div>

<script>
const player = document.getElementById("player");

window.addEventListener("mousemove", e => {
  player.style.left = e.clientX + "px";
});

function createEnemy() {
  const enemy = document.createElement("div");
  enemy.classList.add("enemy");
  enemy.style.left = Math.random()*window.innerWidth + "px";
  document.body.appendChild(enemy);

  let y = 0;
  const fall = setInterval(() => {
    y += 5;
    enemy.style.top = y + "px";

    const pRect = player.getBoundingClientRect();
    const eRect = enemy.getBoundingClientRect();

    if (
      pRect.left < eRect.right &&
      pRect.right > eRect.left &&
      pRect.top < eRect.bottom &&
      pRect.bottom > eRect.top
    ) {
      alert("Perdiste 💀");
      location.reload();
    }

    if (y > window.innerHeight) {
      clearInterval(fall);
      enemy.remove();
    }
  }, 20);
}

setInterval(createEnemy, 1000);
</script>

</body>
</html>