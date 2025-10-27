<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Flappy Bird (Laptop + Mobile)</title>
<style>
  body {
    margin: 0;
    background: linear-gradient(to bottom, #70c5ce, #ffffff);
    overflow: hidden;
    font-family: "Arial", sans-serif;
    touch-action: manipulation;
  }

  canvas {
    display: block;
    margin: 0 auto;
    background: #70c5ce;
    border: 2px solid #000;
    max-width: 100vw;
    height: 90vh;
  }

  #score {
    position: absolute;
    top: 10px;
    left: 50%;
    transform: translateX(-50%);
    font-size: 28px;
    color: black;
    font-weight: bold;
  }
</style>
</head>
<body>
<div id="score">Score: 0</div>
<canvas id="gameCanvas" width="400" height="600"></canvas>

<script>
const canvas = document.getElementById("gameCanvas");
const ctx = canvas.getContext("2d");
const scoreDisplay = document.getElementById("score");

// Adjust canvas for mobile screen
function resizeCanvas() {
  canvas.width = Math.min(window.innerWidth, 400);
  canvas.height = window.innerHeight * 0.9;
}
resizeCanvas();
window.addEventListener("resize", resizeCanvas);

// Bird physics (smooth)
let birdX = 80;
let birdY = canvas.height / 2;
let birdVelocity = 0;
let gravity = 0.18; // gentle gravity
let jump = -5;      // soft jump

// Pipes
let pipes = [];
let frameCount = 0;
let score = 0;
let gameOver = false;
let pipeSpeed = 1.8;
let pipeSpawnRate = 140; // fewer pipes

function resetGame() {
  birdY = canvas.height / 2;
  birdVelocity = 0;
  pipes = [];
  frameCount = 0;
  score = 0;
  gameOver = false;
}

function drawBird() {
  ctx.fillStyle = "#FFD700";
  ctx.beginPath();
  ctx.arc(birdX, birdY, 15, 0, Math.PI * 2);
  ctx.fill();
}

function drawPipes() {
  ctx.fillStyle = "green";
  pipes.forEach(pipe => {
    ctx.fillRect(pipe.x, 0, pipe.width, pipe.top);
    ctx.fillRect(pipe.x, pipe.top + pipe.gap, pipe.width, canvas.height - pipe.top - pipe.gap);
  });
}

function updatePipes() {
  if (frameCount % pipeSpawnRate === 0) {
    let top = Math.random() * (canvas.height / 2) + 80;
    let gap = 170; // easier gap
    pipes.push({ x: canvas.width, top: top, width: 60, gap: gap, scored: false });
  }

  pipes.forEach(pipe => {
    pipe.x -= pipeSpeed;
  });

  pipes = pipes.filter(pipe => pipe.x + pipe.width > 0);
}

function checkCollision() {
  if (birdY + 15 >= canvas.height || birdY - 15 <= 0) {
    gameOver = true;
  }

  pipes.forEach(pipe => {
    if (
      birdX + 15 > pipe.x &&
      birdX - 15 < pipe.x + pipe.width &&
      (birdY - 15 < pipe.top || birdY + 15 > pipe.top + pipe.gap)
    ) {
      gameOver = true;
    }

    if (!pipe.scored && pipe.x + pipe.width < birdX) {
      score++;
      pipe.scored = true;
    }
  });
}

function draw() {
  ctx.clearRect(0, 0, canvas.width, canvas.height);

  drawBird();
  drawPipes();

  if (gameOver) {
    ctx.fillStyle = "black";
    ctx.font = "32px Arial";
    ctx.fillText("Game Over!", canvas.width / 2 - 100, canvas.height / 2 - 20);
    ctx.font = "20px Arial";
    ctx.fillText("Press SPACE or TAP to restart", canvas.width / 2 - 140, canvas.height / 2 + 20);
  }

  scoreDisplay.textContent = "Score: " + score;
}

function update() {
  if (!gameOver) {
    birdVelocity += gravity;
    birdY += birdVelocity;
    updatePipes();
    checkCollision();
  }
}

function gameLoop() {
  update();
  draw();
  frameCount++;
  requestAnimationFrame(gameLoop);
}

// Controls: Space for desktop, Tap for mobile
function flap() {
  if (gameOver) {
    resetGame();
  } else {
    birdVelocity = jump;
  }
}

document.addEventListener("keydown", e => {
  if (e.code === "Space") flap();
});

canvas.addEventListener("touchstart", flap);

gameLoop();
</script>
</body>
</html>

