<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Kelly Slater's Endless Wave</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body {
      background: #0a1628;
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      min-height: 100vh;
      font-family: 'Segoe UI', Arial, sans-serif;
      overflow: hidden;
    }
    #gameContainer {
      position: relative;
      border: 3px solid #1e90ff;
      border-radius: 12px;
      box-shadow: 0 0 40px rgba(30,144,255,0.4);
      overflow: hidden;
    }
    canvas { display: block; }
    #ui {
      position: absolute;
      top: 0; left: 0; right: 0;
      padding: 14px 20px;
      display: flex;
      justify-content: space-between;
      align-items: flex-start;
      pointer-events: none;
      color: #fff;
      text-shadow: 0 2px 6px rgba(0,0,0,0.8);
    }
    #score-panel { text-align: left; }
    #score-panel .label { font-size: 11px; letter-spacing: 2px; text-transform: uppercase; opacity: 0.8; }
    #score-panel .value { font-size: 28px; font-weight: 700; line-height: 1; }
    #combo-panel { text-align: center; }
    #combo-text { font-size: 22px; font-weight: 800; color: #ffd700; text-shadow: 0 0 12px #ffa500; opacity: 0; transition: opacity 0.3s; }
    #lives-panel { text-align: right; }
    #lives-panel .label { font-size: 11px; letter-spacing: 2px; text-transform: uppercase; opacity: 0.8; }
    #hearts { font-size: 20px; }
    #overlay {
      position: absolute;
      top: 0; left: 0; right: 0; bottom: 0;
      background: rgba(5, 15, 35, 0.85);
      display: flex;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      color: #fff;
      text-align: center;
      gap: 16px;
    }
    #overlay h1 {
      font-size: 42px;
      font-weight: 900;
      color: #1e90ff;
      text-shadow: 0 0 20px rgba(30,144,255,0.7);
      letter-spacing: -1px;
    }
    #overlay .subtitle { font-size: 16px; opacity: 0.75; max-width: 360px; line-height: 1.5; }
    #overlay .controls-grid {
      display: grid;
      grid-template-columns: auto auto;
      gap: 6px 16px;
      font-size: 14px;
      background: rgba(255,255,255,0.06);
      padding: 14px 20px;
      border-radius: 10px;
      text-align: left;
    }
    #overlay .controls-grid .key {
      background: rgba(30,144,255,0.3);
      border: 1px solid #1e90ff;
      border-radius: 5px;
      padding: 2px 8px;
      font-weight: 700;
      font-size: 12px;
      text-align: center;
    }
    #overlay .controls-grid .desc { opacity: 0.8; align-self: center; }
    #startBtn, #restartBtn {
      margin-top: 8px;
      padding: 14px 40px;
      font-size: 18px;
      font-weight: 800;
      background: linear-gradient(135deg, #1e90ff, #0066cc);
      color: #fff;
      border: none;
      border-radius: 50px;
      cursor: pointer;
      box-shadow: 0 4px 20px rgba(30,144,255,0.5);
      letter-spacing: 1px;
      transition: transform 0.1s, box-shadow 0.1s;
      pointer-events: all;
    }
    #startBtn:hover, #restartBtn:hover {
      transform: scale(1.05);
      box-shadow: 0 6px 28px rgba(30,144,255,0.7);
    }
    #final-score { font-size: 20px; color: #ffd700; font-weight: 700; }
    #trick-flash {
      position: absolute;
      bottom: 80px;
      left: 50%;
      transform: translateX(-50%);
      font-size: 26px;
      font-weight: 900;
      color: #ffd700;
      text-shadow: 0 0 16px #ff8c00;
      pointer-events: none;
      opacity: 0;
      transition: opacity 0.2s;
      white-space: nowrap;
    }
    #speed-indicator {
      position: absolute;
      bottom: 14px;
      right: 16px;
      font-size: 12px;
      color: rgba(255,255,255,0.5);
      letter-spacing: 1px;
      pointer-events: none;
    }
  </style>
</head>
<body>
<div id="gameContainer">
  <canvas id="gameCanvas"></canvas>

  <!-- HUD -->
  <div id="ui">
    <div id="score-panel">
      <div class="label">Score</div>
      <div class="value" id="scoreDisplay">0</div>
    </div>
    <div id="combo-panel">
      <div id="combo-text"></div>
    </div>
    <div id="lives-panel">
      <div class="label">Lives</div>
      <div id="hearts">❤️❤️❤️</div>
    </div>
  </div>

  <div id="trick-flash"></div>
  <div id="speed-indicator">SPEED ×1.0</div>

  <!-- Start / Game Over overlay -->
  <div id="overlay">
    <h1>🏄 Kelly Slater</h1>
    <div class="subtitle">Ride the endless wave. Dodge obstacles. Pull off tricks to score big!</div>
    <div class="controls-grid">
      <span class="key">↑ / W / Space</span><span class="desc">Jump</span>
      <span class="key">↓ / S</span><span class="desc">Duck</span>
      <span class="key">Z</span><span class="desc">Cutback (while riding)</span>
      <span class="key">X</span><span class="desc">Aerial (while jumping)</span>
      <span class="key">C</span><span class="desc">Tube Ride (duck + C)</span>
    </div>
    <button id="startBtn">PADDLE OUT!</button>
  </div>
</div>

<script>
// ─── Constants ────────────────────────────────────────────────────────────────
const W = 800, H = 420;
const GROUND_Y = H - 90;       // top of the wave surface
const GRAVITY = 0.55;
const JUMP_VEL = -13;
const SURFER_X = 160;

// ─── Setup ───────────────────────────────────────────────────────────────────
const container = document.getElementById('gameContainer');
const canvas    = document.getElementById('gameCanvas');
const ctx       = canvas.getContext('2d');
canvas.width  = W;
canvas.height = H;
container.style.width  = W + 'px';
container.style.height = H + 'px';

// ─── State ───────────────────────────────────────────────────────────────────
let state, score, lives, combo, speed, frameCount;
let surfer, obstacles, waveParticles, splashes, birds;
let keys = {};

function resetGame() {
  score      = 0;
  lives      = 3;
  combo      = 0;
  speed      = 3.5;
  frameCount = 0;

  surfer = {
    x: SURFER_X,
    y: GROUND_Y,
    vy: 0,
    width: 36,
    height: 56,
    grounded: true,
    ducking: false,
    jumping: false,
    invincible: 0,       // frames of invincibility after hit
    trickCooldown: 0,
    lastTrick: '',
    animFrame: 0,
    animTimer: 0,
    wipeout: 0,          // wipeout animation frames
    trailParticles: [],
  };

  obstacles     = [];
  waveParticles = initWaveParticles();
  splashes      = [];
  birds         = [];

  updateHUD();
}

// ─── Wave Particles (foam / spray) ───────────────────────────────────────────
function initWaveParticles() {
  const pts = [];
  for (let i = 0; i <= 30; i++) {
    pts.push({
      x: (W / 30) * i,
      y: GROUND_Y,
      phase: Math.random() * Math.PI * 2,
      amp: 4 + Math.random() * 6,
      freq: 0.04 + Math.random() * 0.02,
    });
  }
  return pts;
}

// ─── Obstacle spawning ───────────────────────────────────────────────────────
const OBSTACLE_TYPES = ['rock', 'seagull', 'surfer', 'tube'];

function spawnObstacle() {
  const type = OBSTACLE_TYPES[Math.floor(Math.random() * OBSTACLE_TYPES.length)];
  let ob = { type, x: W + 40, scored: false };

  switch (type) {
    case 'rock':
      ob.y = GROUND_Y - 10;
      ob.w = 34 + Math.random() * 20;
      ob.h = 28 + Math.random() * 16;
      ob.color = `hsl(${200 + Math.random()*30},20%,${35 + Math.random()*15}%)`;
      break;
    case 'seagull':
      ob.y = GROUND_Y - 100 - Math.random() * 80;
      ob.w = 44; ob.h = 22;
      ob.wingUp = true;
      ob.wingTimer = 0;
      break;
    case 'surfer':
      ob.y = GROUND_Y - 4;
      ob.w = 30; ob.h = 52;
      ob.animFrame = 0; ob.animTimer = 0;
      ob.color = `hsl(${Math.random()*360},60%,50%)`;
      break;
    case 'tube':
      ob.y = GROUND_Y - 60;
      ob.w = 70; ob.h = 80;
      ob.open = true;     // player should duck through it
      break;
  }
  obstacles.push(ob);
}

// ─── Drawing helpers ──────────────────────────────────────────────────────────
function drawSky(t) {
  // Sky gradient
  const sky = ctx.createLinearGradient(0, 0, 0, GROUND_Y);
  sky.addColorStop(0,   '#051a3a');
  sky.addColorStop(0.4, '#0d3875');
  sky.addColorStop(1,   '#1a6fa8');
  ctx.fillStyle = sky;
  ctx.fillRect(0, 0, W, GROUND_Y + 10);

  // Sun
  const sunX = W * 0.75, sunY = 60;
  const sunG = ctx.createRadialGradient(sunX, sunY, 0, sunX, sunY, 70);
  sunG.addColorStop(0, 'rgba(255,240,180,0.95)');
  sunG.addColorStop(0.3, 'rgba(255,200,80,0.6)');
  sunG.addColorStop(1, 'rgba(255,150,0,0)');
  ctx.fillStyle = sunG;
  ctx.beginPath(); ctx.arc(sunX, sunY, 70, 0, Math.PI * 2); ctx.fill();

  // Sun disc
  ctx.fillStyle = 'rgba(255,248,200,0.95)';
  ctx.beginPath(); ctx.arc(sunX, sunY, 22, 0, Math.PI * 2); ctx.fill();

  // Sun glare line on water
  const glareGrad = ctx.createLinearGradient(sunX - 80, GROUND_Y - 10, sunX + 80, GROUND_Y);
  glareGrad.addColorStop(0, 'rgba(255,220,80,0)');
  glareGrad.addColorStop(0.5, 'rgba(255,220,80,0.25)');
  glareGrad.addColorStop(1, 'rgba(255,220,80,0)');
  ctx.fillStyle = glareGrad;
  ctx.fillRect(sunX - 80, GROUND_Y - 20, 160, 30);
}

function drawWave(t) {
  // Deep ocean
  const oceanGrad = ctx.createLinearGradient(0, GROUND_Y, 0, H);
  oceanGrad.addColorStop(0,   '#1565c0');
  oceanGrad.addColorStop(0.3, '#0d47a1');
  oceanGrad.addColorStop(1,   '#082a6e');
  ctx.fillStyle = oceanGrad;
  ctx.fillRect(0, GROUND_Y, W, H - GROUND_Y);

  // Wave lip (moving crest)
  ctx.save();
  ctx.beginPath();
  ctx.moveTo(0, GROUND_Y);
  for (let x = 0; x <= W; x += 4) {
    const y = GROUND_Y + Math.sin(x * 0.025 + t * 0.06) * 7
                       + Math.sin(x * 0.012 + t * 0.04) * 4;
    ctx.lineTo(x, y);
  }
  ctx.lineTo(W, H); ctx.lineTo(0, H); ctx.closePath();
  const waveG = ctx.createLinearGradient(0, GROUND_Y, 0, GROUND_Y + 50);
  waveG.addColorStop(0,   '#42a5f5');
  waveG.addColorStop(0.15,'#1565c0');
  waveG.addColorStop(1,   '#0d47a1');
  ctx.fillStyle = waveG;
  ctx.fill();

  // Foam streaks on crest
  for (let i = 0; i < 6; i++) {
    const foamX = ((t * speed * 0.4 + i * 130) % (W + 60)) - 30;
    const foamY = GROUND_Y + Math.sin(foamX * 0.025 + t * 0.06) * 7;
    ctx.beginPath();
    ctx.ellipse(foamX, foamY - 2, 28 + i * 4, 5, 0, 0, Math.PI * 2);
    ctx.fillStyle = 'rgba(255,255,255,0.35)';
    ctx.fill();
  }
  ctx.restore();

  // Inner wave (tubular) behind surfer
  ctx.save();
  ctx.beginPath();
  ctx.moveTo(0, GROUND_Y - 10);
  for (let x = 0; x <= W; x += 4) {
    const y = GROUND_Y - 14 + Math.sin(x * 0.018 + t * 0.05 + 1) * 6;
    ctx.lineTo(x, y);
  }
  ctx.lineTo(W, GROUND_Y + 20); ctx.lineTo(0, GROUND_Y + 20); ctx.closePath();
  ctx.fillStyle = 'rgba(100,180,255,0.18)';
  ctx.fill();
  ctx.restore();
}

function drawKellySlater(s, t) {
  const x = s.x, y = s.y;
  const duck = s.ducking;
  const jump = s.jumping || !s.grounded;

  ctx.save();

  if (s.invincible > 0 && Math.floor(t / 4) % 2 === 0) {
    ctx.globalAlpha = 0.4;
  }

  if (s.wipeout > 0) {
    // Tumbling animation
    ctx.translate(x + 18, y - 20);
    ctx.rotate((s.wipeout / 30) * Math.PI * 2);
    ctx.translate(-18, 20);
    ctx.globalAlpha = Math.max(0, s.wipeout / 30);
  }

  if (duck) {
    drawSurferDucking(x, y, t);
  } else {
    drawSurferStanding(x, y, t, jump);
  }

  ctx.restore();

  // Spray trail
  s.trailParticles.forEach(p => {
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = `rgba(180,230,255,${p.life})`;
    ctx.fill();
  });
}

function drawSurferStanding(x, y, t, jumping) {
  const bob = Math.sin(t * 0.12) * 2;  // subtle body bob
  const py  = y + bob;

  // Board
  ctx.save();
  if (jumping) ctx.rotate(-0.15);
  ctx.beginPath();
  ctx.ellipse(x + 2, py + 4, 32, 7, 0.1, 0, Math.PI * 2);
  const boardG = ctx.createLinearGradient(x - 28, py, x + 32, py);
  boardG.addColorStop(0,   '#e0f0ff');
  boardG.addColorStop(0.5, '#ffffff');
  boardG.addColorStop(1,   '#a8d4f5');
  ctx.fillStyle = boardG;
  ctx.fill();
  // Board stripe
  ctx.beginPath();
  ctx.moveTo(x - 10, py + 3);
  ctx.lineTo(x + 20, py + 3);
  ctx.strokeStyle = '#1e90ff';
  ctx.lineWidth = 2;
  ctx.stroke();
  ctx.restore();

  // Legs
  ctx.fillStyle = '#1a237e';
  // Back leg
  ctx.beginPath();
  ctx.moveTo(x + 4, py - 4);
  ctx.quadraticCurveTo(x + 6, py + 4, x + 8, py);
  ctx.lineWidth = 7; ctx.strokeStyle = '#1a237e';
  ctx.stroke();
  // Front leg
  ctx.beginPath();
  ctx.moveTo(x, py - 4);
  ctx.quadraticCurveTo(x - 4, py + 2, x - 6, py - 2);
  ctx.stroke();

  // Wetsuit body (torso)
  ctx.fillStyle = '#0d1b4b';
  ctx.beginPath();
  ctx.roundRect(x - 10, py - 32, 22, 30, 6);
  ctx.fill();
  // Wetsuit stripes
  ctx.fillStyle = '#1e90ff';
  ctx.fillRect(x - 10, py - 24, 22, 3);
  ctx.fillRect(x - 10, py - 16, 22, 3);

  // Arms (riding pose)
  ctx.strokeStyle = '#0d1b4b'; ctx.lineWidth = 6;
  // Back arm
  ctx.beginPath();
  ctx.moveTo(x + 10, py - 26);
  ctx.quadraticCurveTo(x + 18, py - 22, x + 14, py - 14);
  ctx.stroke();
  // Front arm (extended for balance)
  ctx.beginPath();
  ctx.moveTo(x - 8, py - 28);
  ctx.quadraticCurveTo(x - 20, py - 30, x - 18, py - 38);
  ctx.stroke();

  // Head
  ctx.fillStyle = '#f5cba7';
  ctx.beginPath();
  ctx.ellipse(x + 2, py - 38, 11, 12, -0.1, 0, Math.PI * 2);
  ctx.fill();

  // Hair (short sun-bleached)
  ctx.fillStyle = '#b8860b';
  ctx.beginPath();
  ctx.ellipse(x + 2, py - 46, 10, 6, 0, 0, Math.PI);
  ctx.fill();

  // Eyes
  ctx.fillStyle = '#222';
  ctx.beginPath(); ctx.arc(x - 2, py - 39, 2, 0, Math.PI * 2); ctx.fill();
  ctx.beginPath(); ctx.arc(x + 6, py - 39, 2, 0, Math.PI * 2); ctx.fill();

  // Smile
  ctx.strokeStyle = '#a0522d'; ctx.lineWidth = 1.5;
  ctx.beginPath();
  ctx.arc(x + 2, py - 37, 4, 0.2, Math.PI - 0.2);
  ctx.stroke();

  // Water spray under board while riding
  if (!jumping) {
    for (let i = 0; i < 4; i++) {
      const sx = x - 20 + Math.sin(t * 0.3 + i) * 8;
      const sy = py + 5;
      ctx.fillStyle = `rgba(180,230,255,${0.4 - i * 0.08})`;
      ctx.beginPath();
      ctx.ellipse(sx, sy, 4 + i * 2, 3, 0, 0, Math.PI * 2);
      ctx.fill();
    }
  }
}

function drawSurferDucking(x, y, t) {
  const py = y + 14;  // lower body

  // Board
  ctx.beginPath();
  ctx.ellipse(x + 2, py + 2, 32, 7, 0.1, 0, Math.PI * 2);
  const boardG = ctx.createLinearGradient(x - 28, py, x + 32, py);
  boardG.addColorStop(0,   '#e0f0ff');
  boardG.addColorStop(0.5, '#ffffff');
  boardG.addColorStop(1,   '#a8d4f5');
  ctx.fillStyle = boardG;
  ctx.fill();
  ctx.beginPath();
  ctx.moveTo(x - 10, py + 1);
  ctx.lineTo(x + 20, py + 1);
  ctx.strokeStyle = '#1e90ff'; ctx.lineWidth = 2; ctx.stroke();

  // Crouched body
  ctx.fillStyle = '#0d1b4b';
  ctx.beginPath();
  ctx.roundRect(x - 12, py - 22, 24, 22, 6);
  ctx.fill();
  ctx.fillStyle = '#1e90ff';
  ctx.fillRect(x - 12, py - 16, 24, 3);

  // Head tucked forward
  ctx.fillStyle = '#f5cba7';
  ctx.beginPath();
  ctx.ellipse(x - 4, py - 26, 10, 11, -0.3, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#b8860b';
  ctx.beginPath();
  ctx.ellipse(x - 4, py - 33, 9, 5, -0.3, 0, Math.PI);
  ctx.fill();

  // Crouched arms
  ctx.strokeStyle = '#0d1b4b'; ctx.lineWidth = 6;
  ctx.beginPath();
  ctx.moveTo(x + 8, py - 16);
  ctx.lineTo(x + 16, py - 8);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(x - 10, py - 16);
  ctx.lineTo(x - 18, py - 8);
  ctx.stroke();

  // Tube ride glow
  ctx.strokeStyle = 'rgba(100,200,255,0.4)';
  ctx.lineWidth = 3;
  ctx.beginPath();
  ctx.ellipse(x, py - 15, 28, 22, 0, 0, Math.PI * 2);
  ctx.stroke();
}

function drawRock(ob) {
  ctx.save();
  ctx.translate(ob.x, ob.y);
  // Shadow
  ctx.fillStyle = 'rgba(0,0,0,0.25)';
  ctx.beginPath();
  ctx.ellipse(ob.w/2 - 4, 8, ob.w * 0.55, 8, 0, 0, Math.PI * 2);
  ctx.fill();
  // Rock body
  ctx.fillStyle = ob.color;
  ctx.beginPath();
  ctx.moveTo(0, 0);
  ctx.lineTo(ob.w * 0.15, -ob.h);
  ctx.lineTo(ob.w * 0.55, -ob.h * 1.1);
  ctx.lineTo(ob.w * 0.85, -ob.h * 0.9);
  ctx.lineTo(ob.w, -ob.h * 0.3);
  ctx.lineTo(ob.w, 0);
  ctx.closePath();
  ctx.fill();
  // Highlight
  ctx.fillStyle = 'rgba(255,255,255,0.15)';
  ctx.beginPath();
  ctx.moveTo(ob.w * 0.2, -ob.h * 0.9);
  ctx.lineTo(ob.w * 0.5, -ob.h * 1.05);
  ctx.lineTo(ob.w * 0.35, -ob.h * 0.5);
  ctx.closePath();
  ctx.fill();
  ctx.restore();
}

function drawSeagull(ob, t) {
  ctx.save();
  ctx.translate(ob.x + ob.w/2, ob.y + ob.h/2);
  const wing = Math.sin(t * 0.25) * 0.5;
  // Body
  ctx.fillStyle = '#e8e8e8';
  ctx.beginPath();
  ctx.ellipse(0, 0, 16, 8, 0, 0, Math.PI * 2);
  ctx.fill();
  // Wing 1
  ctx.beginPath();
  ctx.moveTo(-4, -2);
  ctx.quadraticCurveTo(-20, wing * 30 - 12, -28, wing * 20 - 5);
  ctx.quadraticCurveTo(-16, 0, -4, 2);
  ctx.fillStyle = '#d0d0d0';
  ctx.fill();
  // Wing 2
  ctx.beginPath();
  ctx.moveTo(4, -2);
  ctx.quadraticCurveTo(20, wing * 30 - 12, 28, wing * 20 - 5);
  ctx.quadraticCurveTo(16, 0, 4, 2);
  ctx.fill();
  // Head
  ctx.fillStyle = '#fff';
  ctx.beginPath();
  ctx.arc(-10, -4, 7, 0, Math.PI * 2);
  ctx.fill();
  // Beak
  ctx.fillStyle = '#f4a460';
  ctx.beginPath();
  ctx.moveTo(-16, -4); ctx.lineTo(-22, -2); ctx.lineTo(-16, -1);
  ctx.fill();
  // Eye
  ctx.fillStyle = '#222';
  ctx.beginPath();
  ctx.arc(-12, -5, 1.5, 0, Math.PI * 2);
  ctx.fill();
  ctx.restore();
}

function drawEnemySurfer(ob, t) {
  const x = ob.x, y = ob.y;
  const bob = Math.sin(t * 0.1 + ob.x) * 2;
  const py = y + bob;

  // Board
  ctx.beginPath();
  ctx.ellipse(x + 2, py + 4, 28, 6, 0.1, 0, Math.PI * 2);
  ctx.fillStyle = ob.color;
  ctx.fill();

  // Body
  ctx.fillStyle = '#333';
  ctx.beginPath();
  ctx.roundRect(x - 8, py - 28, 18, 26, 5);
  ctx.fill();

  // Head
  ctx.fillStyle = '#c68642';
  ctx.beginPath();
  ctx.arc(x + 2, py - 34, 9, 0, Math.PI * 2);
  ctx.fill();
  ctx.fillStyle = '#222';
  ctx.beginPath();
  ctx.arc(x + 1, py - 35, 2, 0, Math.PI * 2);
  ctx.fill();

  // Arms waving
  ctx.strokeStyle = '#333'; ctx.lineWidth = 5;
  ctx.beginPath();
  ctx.moveTo(x + 8, py - 22);
  ctx.lineTo(x + 14, py - 10);
  ctx.stroke();
  ctx.beginPath();
  ctx.moveTo(x - 8, py - 22);
  ctx.lineTo(x - 14, py - 30 + Math.sin(t*0.15)*8);
  ctx.stroke();
}

function drawTubeObstacle(ob, t) {
  ctx.save();
  ctx.translate(ob.x, ob.y);
  // Tube arch
  const curve = Math.sin(t * 0.04) * 5;

  // Outer water arch
  ctx.beginPath();
  ctx.moveTo(0, ob.h);
  ctx.quadraticCurveTo(-10 + curve, ob.h / 2, 0, 0);
  ctx.quadraticCurveTo(ob.w / 2, -20 + curve, ob.w, 0);
  ctx.quadraticCurveTo(ob.w + 10 - curve, ob.h / 2, ob.w, ob.h);
  const tubeG = ctx.createLinearGradient(0, 0, ob.w, ob.h);
  tubeG.addColorStop(0,   'rgba(21,101,192,0.9)');
  tubeG.addColorStop(0.5, 'rgba(30,144,255,0.6)');
  tubeG.addColorStop(1,   'rgba(21,101,192,0.9)');
  ctx.fillStyle = tubeG;
  ctx.fill();
  ctx.strokeStyle = 'rgba(100,200,255,0.8)';
  ctx.lineWidth = 3;
  ctx.stroke();

  // Inner foam
  ctx.beginPath();
  ctx.ellipse(ob.w / 2, ob.h * 0.4, ob.w * 0.3, ob.h * 0.22, 0, 0, Math.PI * 2);
  ctx.fillStyle = 'rgba(255,255,255,0.2)';
  ctx.fill();

  // "DUCK!" label
  ctx.fillStyle = '#ffd700';
  ctx.font = 'bold 14px Arial';
  ctx.textAlign = 'center';
  ctx.fillText('DUCK!', ob.w / 2, ob.h * 0.45);
  ctx.restore();
}

function drawBackground(t) {
  // Distant mountains / cliffs
  ctx.fillStyle = '#1a3a5c';
  ctx.beginPath();
  ctx.moveTo(0, GROUND_Y - 10);
  for (let x = 0; x <= W; x += 80) {
    const h = 50 + Math.sin(x * 0.02) * 30;
    ctx.lineTo(x, GROUND_Y - h);
    ctx.lineTo(x + 40, GROUND_Y - h * 0.7);
  }
  ctx.lineTo(W, GROUND_Y - 10);
  ctx.closePath();
  ctx.fill();

  // Parallax background surf (far)
  ctx.strokeStyle = 'rgba(30,90,180,0.3)';
  ctx.lineWidth = 2;
  for (let i = 0; i < 4; i++) {
    const bx = ((t * 0.8 + i * 200) % (W + 100)) - 50;
    ctx.beginPath();
    ctx.moveTo(bx, GROUND_Y - 40);
    ctx.quadraticCurveTo(bx + 30, GROUND_Y - 60, bx + 60, GROUND_Y - 35);
    ctx.stroke();
  }
}

// ─── Splash particles ─────────────────────────────────────────────────────────
function spawnSplash(x, y, count = 10) {
  for (let i = 0; i < count; i++) {
    splashes.push({
      x, y,
      vx: (Math.random() - 0.5) * 6,
      vy: -Math.random() * 8 - 2,
      r: Math.random() * 4 + 1,
      life: 1,
    });
  }
}

// ─── Collision detection ──────────────────────────────────────────────────────
function getHitbox(s) {
  const duck = s.ducking;
  return {
    x: s.x - 14,
    y: s.y - (duck ? 30 : 54),
    w: 28,
    h: duck ? 30 : 54,
  };
}

function rectsOverlap(a, b) {
  return a.x < b.x + b.w && a.x + a.w > b.x &&
         a.y < b.y + b.h && a.y + a.h > b.y;
}

function getObstacleHitbox(ob) {
  switch (ob.type) {
    case 'rock':    return { x: ob.x + 4, y: ob.y - ob.h + 4, w: ob.w - 8, h: ob.h - 4 };
    case 'seagull': return { x: ob.x + 4, y: ob.y + 2, w: ob.w - 8, h: ob.h - 4 };
    case 'surfer':  return { x: ob.x - 6, y: ob.y - ob.h + 4, w: ob.w, h: ob.h - 4 };
    case 'tube':
      // Only collide if NOT ducking
      if (surfer.ducking) return { x: -999, y: -999, w: 0, h: 0 };
      return { x: ob.x + 8, y: ob.y + 10, w: ob.w - 16, h: ob.h - 20 };
    default: return { x: ob.x, y: ob.y, w: ob.w || 30, h: ob.h || 30 };
  }
}

// ─── Trick system ─────────────────────────────────────────────────────────────
const TRICKS = {
  cutback: { name: 'CUTBACK!', points: 150, color: '#00e5ff' },
  aerial:  { name: 'AERIAL!',  points: 300, color: '#ffd700' },
  tube:    { name: 'TUBE RIDE!', points: 500, color: '#ff6b6b' },
  combo:   { name: 'COMBO ×', points: 0, color: '#ff1493' },
};

function flashTrick(name, pts) {
  const el = document.getElementById('trick-flash');
  el.textContent = `${name} +${pts}`;
  el.style.opacity = '1';
  clearTimeout(el._timer);
  el._timer = setTimeout(() => { el.style.opacity = '0'; }, 1200);
}

// ─── HUD ─────────────────────────────────────────────────────────────────────
function updateHUD() {
  document.getElementById('scoreDisplay').textContent = Math.floor(score);
  document.getElementById('hearts').textContent = '❤️'.repeat(lives) + '🖤'.repeat(3 - lives);
  document.getElementById('speed-indicator').textContent = `SPEED ×${speed.toFixed(1)}`;
}

// ─── Game loop ────────────────────────────────────────────────────────────────
let animId;

function gameLoop(t) {
  animId = requestAnimationFrame(gameLoop);
  frameCount++;
  update(t);
  draw(t);
}

function update(t) {
  if (state !== 'playing') return;

  // Speed ramp
  if (frameCount % 300 === 0) {
    speed = Math.min(speed + 0.3, 10);
    updateHUD();
  }

  // Score trickle
  score += speed * 0.04;
  if (frameCount % 20 === 0) updateHUD();

  // Spawn obstacles
  const minGap = Math.max(55, 90 - speed * 5);
  const lastOb = obstacles[obstacles.length - 1];
  const lastX  = lastOb ? lastOb.x : 0;
  if (frameCount % Math.floor(minGap) === 0 && (W - lastX) > 200) {
    spawnObstacle();
  }

  // Surfer physics
  const s = surfer;

  // Handle input
  const wantJump  = keys['ArrowUp'] || keys['w'] || keys[' '];
  const wantDuck  = keys['ArrowDown'] || keys['s'];

  s.ducking = wantDuck && s.grounded;

  if (wantJump && s.grounded && !s.ducking) {
    s.vy      = JUMP_VEL;
    s.grounded = false;
    s.jumping  = true;
    spawnSplash(s.x - 5, GROUND_Y + 2, 8);
  }

  // Tricks
  if (s.trickCooldown > 0) s.trickCooldown--;

  if (s.trickCooldown === 0) {
    if (keys['z'] && s.grounded && !s.ducking) {
      doTrick('cutback');
    }
    if (keys['x'] && !s.grounded) {
      doTrick('aerial');
    }
    if (keys['c'] && s.ducking) {
      doTrick('tube');
    }
  }

  // Gravity
  if (!s.grounded) {
    s.vy += GRAVITY;
    s.y  += s.vy;
    if (s.y >= GROUND_Y) {
      s.y        = GROUND_Y;
      s.vy       = 0;
      s.grounded = true;
      s.jumping  = false;
      spawnSplash(s.x - 5, GROUND_Y + 2, 5);
    }
  }

  // Trail particles
  if (frameCount % 3 === 0) {
    s.trailParticles.push({
      x: s.x - 18,
      y: GROUND_Y + 4 + Math.random() * 4,
      r: 3 + Math.random() * 3,
      life: 0.6,
    });
  }
  s.trailParticles.forEach(p => { p.x -= speed * 0.3; p.life -= 0.05; });
  s.trailParticles = s.trailParticles.filter(p => p.life > 0);

  // Invincibility timer
  if (s.invincible > 0) s.invincible--;

  // Wipeout animation
  if (s.wipeout > 0) {
    s.wipeout--;
    if (s.wipeout === 0) {
      s.y = GROUND_Y;
      s.grounded = true;
    }
    return;  // don't check collisions during wipeout
  }

  // Move & update obstacles
  obstacles.forEach(ob => {
    ob.x -= speed;
    if (!ob.scored && ob.x + (ob.w || 40) < s.x) {
      ob.scored = true;
      score += 50;
      updateHUD();
    }
  });
  obstacles = obstacles.filter(ob => ob.x > -150);

  // Collision
  if (s.invincible === 0) {
    const hb = getHitbox(s);
    for (const ob of obstacles) {
      const ohb = getObstacleHitbox(ob);
      if (rectsOverlap(hb, ohb)) {
        onHit(ob);
        break;
      }
    }
  }

  // Splashes
  splashes.forEach(p => {
    p.x += p.vx;
    p.y += p.vy;
    p.vy += 0.4;
    p.life -= 0.06;
  });
  splashes = splashes.filter(p => p.life > 0);
}

function doTrick(type) {
  const trick = TRICKS[type];
  surfer.trickCooldown = 40;
  surfer.lastTrick = type;
  combo++;
  let pts = trick.points + (combo > 1 ? combo * 50 : 0);
  score += pts;
  flashTrick(trick.name + (combo > 1 ? ` COMBO ×${combo}` : ''), pts);
  spawnSplash(surfer.x, surfer.y - 20, 15);
  updateHUD();
}

function onHit(ob) {
  spawnSplash(surfer.x, surfer.y - 20, 20);
  surfer.invincible = 90;
  surfer.wipeout = 30;
  surfer.vy = -8;
  surfer.grounded = false;
  combo = 0;
  lives--;
  updateHUD();

  if (lives <= 0) {
    state = 'gameover';
    showGameOver();
  }
}

// ─── Draw ─────────────────────────────────────────────────────────────────────
function draw(t) {
  ctx.clearRect(0, 0, W, H);

  drawSky(t);
  drawBackground(t);
  drawWave(t);

  // Splashes
  splashes.forEach(p => {
    ctx.beginPath();
    ctx.arc(p.x, p.y, p.r, 0, Math.PI * 2);
    ctx.fillStyle = `rgba(180,230,255,${p.life})`;
    ctx.fill();
  });

  // Obstacles
  obstacles.forEach(ob => {
    switch (ob.type) {
      case 'rock':   drawRock(ob); break;
      case 'seagull': drawSeagull(ob, frameCount); break;
      case 'surfer': drawEnemySurfer(ob, frameCount); break;
      case 'tube':   drawTubeObstacle(ob, frameCount); break;
    }
  });

  // Kelly
  drawKellySlater(surfer, frameCount);
}

// ─── UI transitions ───────────────────────────────────────────────────────────
const overlay = document.getElementById('overlay');

function showGameOver() {
  overlay.innerHTML = `
    <h1>WIPEOUT!</h1>
    <div class="subtitle">Better luck next time, dude.</div>
    <div id="final-score">Score: ${Math.floor(score)}</div>
    <button id="restartBtn">PADDLE BACK OUT!</button>
  `;
  overlay.style.display = 'flex';
  document.getElementById('restartBtn').addEventListener('click', startGame);
}

function startGame() {
  overlay.style.display = 'none';
  resetGame();
  state = 'playing';
}

// ─── Input ────────────────────────────────────────────────────────────────────
document.addEventListener('keydown', e => {
  const k = e.key === ' ' ? ' ' : e.key.toLowerCase() === e.key ? e.key : e.key;
  keys[e.key] = true;
  keys[e.key.toLowerCase()] = true;
  if ([' ', 'ArrowUp', 'ArrowDown'].includes(e.key)) e.preventDefault();
});
document.addEventListener('keyup', e => {
  keys[e.key] = false;
  keys[e.key.toLowerCase()] = false;
});

// Mobile touch controls
let touchStartY = 0;
canvas.addEventListener('touchstart', e => {
  touchStartY = e.touches[0].clientY;
  // Tap right side = jump, tap left side = trick
  const cx = e.touches[0].clientX;
  if (cx > W * 0.5) {
    keys['ArrowUp'] = true;
    setTimeout(() => { keys['ArrowUp'] = false; }, 150);
  } else {
    keys['z'] = true;
    setTimeout(() => { keys['z'] = false; }, 150);
  }
  e.preventDefault();
}, { passive: false });

canvas.addEventListener('touchend', e => {
  keys['ArrowDown'] = false;
  e.preventDefault();
}, { passive: false });

canvas.addEventListener('touchmove', e => {
  const dy = e.touches[0].clientY - touchStartY;
  if (dy > 30) { keys['ArrowDown'] = true; }
  else { keys['ArrowDown'] = false; }
  e.preventDefault();
}, { passive: false });

// ─── Bootstrap ────────────────────────────────────────────────────────────────
state = 'start';
resetGame();
requestAnimationFrame(gameLoop);  // run draw loop for animated background
document.getElementById('startBtn').addEventListener('click', startGame);
</script>
</body>
</html>