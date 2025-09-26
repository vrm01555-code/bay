<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Air Strike</title>
  <style>
    body { margin: 0; background: black; overflow: hidden; }
    canvas { display: block; margin: auto; background: #111; }
    #menu {
      position: absolute; top: 20%; left: 50%;
      transform: translateX(-50%);
      text-align: center; color: white; font-family: sans-serif;
    }
    button {
      margin: 10px; padding: 10px 20px;
      font-size: 18px; border: none; border-radius: 8px;
      background: cyan; cursor: pointer;
    }
  </style>
</head>
<body>
  <div id="menu">
    <h1 style="font-size:40px;color:cyan;">AIR STRIKE</h1>
    <p>Game Bắn Máy Bay</p>
    <button onclick="startGame('easy')">Easy</button>
    <button onclick="startGame('normal')">Normal</button>
    <button onclick="startGame('hard')">Hard</button>
  </div>
  <canvas id="gameCanvas" width="480" height="640"></canvas>

  <script>
  const canvas = document.getElementById("gameCanvas");
  const ctx = canvas.getContext("2d");

  let player, bullets = [], enemies = [], keys = {};
  let lastShot = 0, autoFire = true;
  let gameRunning = false;

  // --- Vẽ máy bay ---
  function drawPlayer() {
    ctx.fillStyle = "cyan"; 
    ctx.beginPath();
    ctx.moveTo(player.x, player.y - 20);   // mũi
    ctx.lineTo(player.x - 15, player.y + 20); // cánh trái
    ctx.lineTo(player.x + 15, player.y + 20); // cánh phải
    ctx.closePath();
    ctx.fill();

    // Ô kính
    ctx.fillStyle = "white";
    ctx.fillRect(player.x - 5, player.y - 15, 10, 10);
  }

  // --- Vẽ đạn ---
  function drawBullets() {
    ctx.fillStyle = "yellow";
    for (let b of bullets) {
      ctx.fillRect(b.x - 2, b.y - 10, 4, 10);
    }
  }

  // --- Vẽ địch ---
  function drawEnemies() {
    ctx.fillStyle = "red";
    for (let e of enemies) {
      ctx.fillRect(e.x - 15, e.y - 15, 30, 30);
    }
  }

  function updateBullets() {
    bullets.forEach(b => b.y -= 8);
    bullets = bullets.filter(b => b.y > 0);
  }

  function updateEnemies() {
    enemies.forEach(e => e.y += 2);
    enemies = enemies.filter(e => e.y < canvas.height + 20);
  }

  function spawnEnemy() {
    enemies.push({x: Math.random() * canvas.width, y: -20});
  }

  // --- Input PC ---
  window.addEventListener("keydown", e => keys[e.code] = true);
  window.addEventListener("keyup", e => keys[e.code] = false);

  // --- Input Mobile (kéo máy bay) ---
  let touchId = null;
  canvas.addEventListener("touchstart", e => {
    touchId = e.changedTouches[0].identifier;
  });
  canvas.addEventListener("touchmove", e => {
    for (let t of e.changedTouches) {
      if (t.identifier === touchId) {
        player.x = t.clientX - canvas.getBoundingClientRect().left;
        player.y = t.clientY - canvas.getBoundingClientRect().top;
      }
    }
  });
  canvas.addEventListener("touchend", e => {
    touchId = null;
  });

  // --- Game loop ---
  function gameLoop() {
    if (!gameRunning) return;
    ctx.clearRect(0, 0, canvas.width, canvas.height);

    // Di chuyển PC
    if (keys["ArrowLeft"] || keys["KeyA"]) player.x -= player.speed;
    if (keys["ArrowRight"] || keys["KeyD"]) player.x += player.speed;
    if (keys["ArrowUp"] || keys["KeyW"]) player.y -= player.speed;
    if (keys["ArrowDown"] || keys["KeyS"]) player.y += pla
