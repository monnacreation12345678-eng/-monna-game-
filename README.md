# -monna-game-
<!DOCTYPE html>
<html>
<head>
  <title>Monna Game</title>
  <style>
    body {
      margin: 0;
      overflow: hidden;
      background: black;
      color: white;
    }
    #player {
      position: absolute;
      bottom: 20px;
      left: 50%;
      transform: translateX(-50%);
      width: 60px;
      height: 60px;
      background: white;
      border-radius: 50%;
    }
    .item {
      position: absolute;
      font-size: 30px;
    }
  </style>
</head>
<body>

<div id="player"></div>

<script>
let player = document.getElementById("player");

document.addEventListener("mousemove", (e) => {
  player.style.left = e.clientX + "px";
});

function createItem() {
  let item = document.createElement("div");
  item.className = "item";
  item.innerText = "🌷";
  item.style.left = Math.random() * window.innerWidth + "px";
  item.style.top = "0px";
  document.body.appendChild(item);

  let fall = setInterval(() => {
    let top = parseInt(item.style.top);
    item.style.top = top + 5 + "px";

    if (top > window.innerHeight) {
      item.remove();
      clearInterval(fall);
    }
  }, 30);
}

setInterval(createItem, 1000);
</script>

</body>
</html>