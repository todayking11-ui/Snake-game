# Snake-game```html
<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>เกมงูกินแอปเปิ้ล - Snake Game</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Kanit:wght@400;600;700&display=swap" rel="stylesheet" />
  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      font-family: 'Kanit', sans-serif;
      background: radial-gradient(circle at top, #182234 0%, #0b0f19 100%);
      color: #f8fafc;
      margin: 0;
      padding: 0;
      min-height: 100dvh;
      overflow: hidden;
      touch-action: none;
    }

    .glass-panel {
      background: rgba(30, 41, 59, 0.72);
      backdrop-filter: blur(10px);
      border: 1px solid rgba(148, 163, 184, 0.16);
      box-shadow: 0 10px 25px -5px rgba(0, 0, 0, 0.45);
    }

    .dpad-btn {
      background: linear-gradient(145deg, #273549, #1a2433);
      border: 1px solid rgba(148, 163, 184, 0.22);
      box-shadow: 0 6px 0 #0f172a, 0 8px 16px rgba(0, 0, 0, 0.4);
      transition: transform 0.08s ease, box-shadow 0.08s ease, background 0.12s ease;
    }

    .dpad-btn:active,
    .dpad-btn.pressed {
      transform: translateY(4px);
      box-shadow: 0 2px 0 #0f172a, 0 4px 8px rgba(0, 0, 0, 0.4);
      background: linear-gradient(145deg, #10b981, #059669);
      color: #ffffff;
    }

    .action-btn {
      transition: transform 0.12s ease, filter 0.12s ease;
    }

    .action-btn:active {
      transform: scale(0.95);
    }

    #gameCanvas {
      display: block;
      width: 100%;
      height: 100%;
      border-radius: 1rem;
    }
  </style>
</head>
<body class="flex flex-col items-center justify-between px-3 py-3 sm:py-5">

  <!-- ส่วนหัว: คะแนน และปุ่มควบคุมเสียง/หยุดเกม -->
  <header class="w-full max-w-md flex flex-col gap-2.5">
    <div class="flex items-center justify-between">
      <div class="flex items-center gap-2">
        <span class="text-2xl">🐍</span>
        <h1 class="text-lg sm:text-xl font-bold tracking-wide text-emerald-400">งูกินแอปเปิ้ล</h1>
      </div>

      <div class="flex items-center gap-2">
        <!-- ปุ่มเปิด/ปิดเสียง -->
        <button id="muteBtn" aria-label="เปิดหรือปิดเสียง"
          class="action-btn glass-panel px-3 py-2 rounded-xl text-sm font-semibold text-slate-200 flex items-center gap-1.5">
          <span id="muteIcon">🔊</span>
          <span id="muteText" class="hidden sm:inline">เสียง</span>
        </button>

        <!-- ปุ่มหยุดชั่วคราว -->
        <button id="pauseBtn" aria-label="หยุดชั่วคราว"
          class="action-btn glass-panel px-3 py-2 rounded-xl text-sm font-semibold text-amber-300 flex items-center gap-1.5">
          <span id="pauseIcon">⏸️</span>
          <span id="pauseText">หยุด</span>
        </button>
      </div>
    </div>

    <!-- กล่องแสดงคะแนน -->
    <div class="grid grid-cols-2 gap-2.5">
      <div class="glass-panel rounded-2xl px-4 py-2 flex items-center justify-between">
        <span class="text-xs sm:text-sm text-slate-400">คะแนน (Score)</span>
        <span id="scoreVal" class="text-xl sm:text-2xl font-bold text-emerald-400">0</span>
      </div>
      <div class="glass-panel rounded-2xl px-4 py-2 flex items-center justify-between">
        <span class="text-xs sm:text-sm text-slate-400">สูงสุด (Best)</span>
        <span id="highScoreVal" class="text-xl sm:text-2xl font-bold text-amber-400">0</span>
      </div>
    </div>
  </header>

  <!-- พื้นที่กระดานเกม (Responsive Square Canvas) -->
  <main class="w-full max-w-md flex-1 flex items-center justify-center my-2 min-h-0">
    <div id="boardWrapper" class="relative w-full aspect-square max-h-[52dvh] sm:max-h-[56dvh] glass-panel rounded-2xl p-1.5">
      <canvas id="gameCanvas"></canvas>

      <!-- หน้าต่างแสดงสถานะ: เริ่มเกม / หยุดชั่วคราว / จบเกม -->
      <div id="overlay"
        class="absolute inset-1.5 rounded-xl bg-slate-950/85 backdrop-blur-sm flex flex-col items-center justify-center text-center p-5 transition-opacity duration-200">
        <div id="overlayEmoji" class="text-5xl mb-2">🍎</div>
        <h2 id="overlayTitle" class="text-2xl sm:text-3xl font-bold text-white mb-1">พร้อมลุยไหม?</h2>
        <p id="overlaySubtitle" class="text-sm text-slate-300 mb-5 max-w-xs">
          ปัดนิ้วบนจอหรือกดปุ่มลูกศรเพื่อบังคับงู กินแอปเปิ้ลให้ได้เยอะที่สุด!
        </p>

        <div id="finalScoreBox" class="hidden mb-5 px-5 py-2.5 rounded-2xl bg-slate-900/90 border border-slate-700">
          <div class="text-xs text-slate-400">คะแนนรอบนี้</div>
          <div id="finalScoreVal" class="text-3xl font-bold text-emerald-400">0</div>
        </div>

        <button id="startRestartBtn"
          class="action-btn px-7 py-3.5 rounded-2xl bg-gradient-to-r from-emerald-500 to-teal-500 hover:from-emerald-400 hover:to-teal-400 text-slate-950 font-bold text-base sm:text-lg shadow-lg shadow-emerald-500/30">
          เริ่มเล่นเกม
        </button>
      </div>
    </div>
  </main>

  <!-- ปุ่มควบคุมทิศทางบนมือถือ (D-Pad) -->
  <footer class="w-full max-w-md flex flex-col items-center pb-1">
    <div class="grid grid-cols-3 gap-2.5 w-48 sm:w-52">
      <div></div>
      <button data-dir="UP" aria-label="ขึ้น"
        class="dpad-btn h-14 sm:h-15 rounded-2xl flex items-center justify-center text-2xl font-bold text-slate-100">
        ▲
      </button>
      <div></div>

      <button data-dir="LEFT" aria-label="ซ้าย"
        class="dpad-btn h-14 sm:h-15 rounded-2xl flex items-center justify-center text-2xl font-bold text-slate-100">
        ◀
      </button>
      <button data-dir="DOWN" aria-label="ลง"
        class="dpad-btn h-14 sm:h-15 rounded-2xl flex items-center justify-center text-2xl font-bold text-slate-100">
        ▼
      </button>
      <button data-dir="RIGHT" aria-label="ขวา"
        class="dpad-btn h-14 sm:h-15 rounded-2xl flex items-center justify-center text-2xl font-bold text-slate-100">
        ▶
      </button>
    </div>
    <p class="text-[11px] text-slate-400 mt-2">รองรับปัดนิ้วบนกระดาน • ปุ่มกดด้านล่าง • คีย์บอร์ด WASD / ลูกศร</p>
  </footer>

  <script>
    // ==========================================
    // 1. ตั้งค่าระบบเสียง Web Audio API (ไม่ต้องใช้ไฟล์เสียงภายนอก)
    // ==========================================
    const SoundFX = (() => {
      let audioCtx = null;
      let isMuted = false;

      function initContext() {
        if (!audioCtx) {
          const AudioContextClass = window.AudioContext || window.webkitAudioContext;
          if (AudioContextClass) {
            audioCtx = new AudioContextClass();
          }
        }
        if (audioCtx && audioCtx.state === 'suspended') {
          audioCtx.resume();
        }
      }

      function playTone(freq, type, duration, volume = 0.12, slideFreq = null) {
        if (isMuted) return;
        initContext();
        if (!audioCtx) return;

        const now = audioCtx.currentTime;
        const osc = audioCtx.createOscillator();
        const gain = audioCtx.createGain();

        osc.type = type;
        osc.frequency.setValueAtTime(freq, now);
        if (slideFreq) {
          osc.frequency.exponentialRampToValueAtTime(slideFreq, now + duration);
        }

        gain.gain.setValueAtTime(volume, now);
        gain.gain.exponentialRampToValueAtTime(0.001, now + duration);

        osc.connect(gain);
        gain.connect(audioCtx.destination);

        osc.start(now);
        osc.stop(now + duration);
      }

      return {
        eat() {
          playTone(520, 'sine', 0.11, 0.16, 880);
        },
        turn() {
          playTone(220, 'triangle', 0.04, 0.05);
        },
        gameOver() {
          playTone(300, 'sawtooth', 0.35, 0.15, 95);
        },
        toggleMute() {
          isMuted = !isMuted;
          return isMuted;
        },
        getMuted() {
          return isMuted;
        }
      };
    })();

    // ==========================================
    // 2. ตัวแปรหลักของกระดานและสถานะเกม
    // ==========================================
    const canvas = document.getElementById('gameCanvas');
    const ctx = canvas.getContext('2d');
    const boardWrapper = document.getElementById('boardWrapper');

    const scoreEl = document.getElementById('scoreVal');
    const highScoreEl = document.getElementById('highScoreVal');
    const overlay = document.getElementById('overlay');
    const overlayEmoji = document.getElementById('overlayEmoji');
    const overlayTitle = document.getElementById('overlayTitle');
    const overlaySubtitle = document.getElementById('overlaySubtitle');
    const finalScoreBox = document.getElementById('finalScoreBox');
    const finalScoreVal = document.getElementById('finalScoreVal');
    const startRestartBtn = document.getElementById('startRestartBtn');
    const pauseBtn = document.getElementById('pauseBtn');
    const pauseIcon = document.getElementById('pauseIcon');
    const pauseText = document.getElementById('pauseText');
    const muteBtn = document.getElementById('muteBtn');
    const muteIcon = document.getElementById('muteIcon');

    const GRID_SIZE = 20; // ตาราง 20x20 ช่อง
    const BASE_STEP_MS = 145; // ความเร็วเริ่มต้น (มิลลิวินาทีต่อช่อง)
    const MIN_STEP_MS = 75; // ความเร็วสูงสุดเมื่อคะแนนเยอะ

    let snake = [];
    let prevSnake = [];
    let direction = { x: 1, y: 0 };
    let directionQueue = [];
    let apple = { x: 14, y: 10 };

    let score = 0;
    let highScore = Number(localStorage.getItem('snake_high_score_th') || 0);
    highScoreEl.textContent = highScore;

    let gameState = 'IDLE'; // 'IDLE' | 'PLAYING' | 'PAUSED' | 'GAMEOVER'
    let lastFrameTime = 0;
    let stepAccumulator = 0;
    let applePulse = 0;

    // ==========================================
    // 3. ปรับขนาด Canvas ให้คมชัดระดับ Retina และรองรับทุกหน้าจอ
    // ==========================================
    function resizeCanvas() {
      const rect = boardWrapper.getBoundingClientRect();
      const dpr = Math.min(window.devicePixelRatio || 1, 2);
      const size = Math.floor(rect.width - 12);
      if (size <= 0) return;

      canvas.width = size * dpr;
      canvas.height = size * dpr;
      ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    }

    window.addEventListener('resize', resizeCanvas);

    // ==========================================
    // 4. ตรรกะการเริ่มเกม สุ่มแอปเปิ้ล และอัปเดตการเคลื่อนที่
    // ==========================================
    function resetGame() {
      const startX = Math.floor(GRID_SIZE / 2) - 2;
      const startY = Math.floor(GRID_SIZE / 2);

      snake = [
        { x: startX, y: startY },
        { x: startX - 1, y: startY },
        { x: startX - 2, y: startY }
      ];
      prevSnake = snake.map(seg => ({ ...seg }));
      direction = { x: 1, y: 0 };
      directionQueue = [];

      score = 0;
      scoreEl.textContent = '0';
      stepAccumulator = 0;

      spawnApple();
      gameState = 'PLAYING';
      hideOverlay();
      updatePauseButtonUI();
    }

    function spawnApple() {
      const emptyCells = [];
      for (let y = 0; y < GRID_SIZE; y++) {
        for (let x = 0; x < GRID_SIZE; x++) {
          const occupied = snake.some(seg => seg.x === x && seg.y === y);
          if (!occupied) {
            emptyCells.push({ x, y });
          }
        }
      }
      if (emptyCells.length > 0) {
        const idx = Math.floor(Math.random() * emptyCells.length);
        apple = emptyCells[idx];
      }
    }

    function queueDirection(newDirName) {
      if (gameState !== 'PLAYING') return;

      const dirMap = {
        UP: { x: 0, y: -1 },
        DOWN: { x: 0, y: 1 },
        LEFT: { x: -1, y: 0 },
        RIGHT: { x: 1, y: 0 }
      };

      const nextDir = dirMap[newDirName];
      if (!nextDir) return;

      const lastPlannedDir = directionQueue.length > 0
        ? directionQueue[directionQueue.length - 1]
        : direction;

      // ป้องกันการกลับหลังหัน 180 องศาทันที
      if (nextDir.x + lastPlannedDir.x === 0 && nextDir.y + lastPlannedDir.y === 0) {
        return;
      }
      // ป้องกันการกดทิศเดิมซ้ำ
      if (nextDir.x === lastPlannedDir.x && nextDir.y === lastPlannedDir.y) {
        return;
      }

      if (directionQueue.length < 2) {
        directionQueue.push(nextDir);
        SoundFX.turn();
      }
    }

    function getCurrentStepInterval() {
      const speedUp = Math.floor(score / 30) * 6;
      return Math.max(MIN_STEP_MS, BASE_STEP_MS - speedUp);
    }

    function stepLogic() {
      prevSnake = snake.map(seg => ({ ...seg }));

      if (directionQueue.length > 0) {
        direction = directionQueue.shift();
      }

      const head = snake[0];
      const newHead = {
        x: head.x + direction.x,
        y: head.y + direction.y
      };

      // ตรวจสอบชนกำแพง
      if (
        newHead.x < 0 ||
        newHead.x >= GRID_SIZE ||
        newHead.y < 0 ||
        newHead.y >= GRID_SIZE
      ) {
        triggerGameOver();
        return;
      }

      // ตรวจสอบชนลำตัวตัวเอง (ไม่นับปลายหางที่จะขยับออกหากไม่ได้กินแอปเปิ้ล)
      const willEat = newHead.x === apple.x && newHead.y === apple.y;
      const bodyToCheck = willEat ? snake : snake.slice(0, -1);

      if (bodyToCheck.some(seg => seg.x === newHead.x && seg.y === newHead.y)) {
        triggerGameOver();
        return;
      }

      snake.unshift(newHead);

      if (willEat) {
        score += 10;
        scoreEl.textContent = score;
        SoundFX.eat();

        if (score > highScore) {
          highScore = score;
          highScoreEl.textContent = highScore;
          localStorage.setItem('snake_high_score_th', String(highScore));
        }

        // เพิ่มจุดเริ่มต้นสำหรับแอนิเมชันส่วนหางใหม่ให้เนียน
        prevSnake.push({ ...prevSnake[prevSnake.length - 1] });
        spawnApple();
      } else {
        snake.pop();
      }
    }

    function triggerGameOver() {
      gameState = 'GAMEOVER';
      SoundFX.gameOver();
      showOverlay(
        '💀',
        'จบเกมแล้ว!',
        'ชนกำแพงหรือหางตัวเองเข้าแล้ว ลองใหม่อีกรอบนะ',
        true,
        'เริ่มเล่นใหม่'
      );
    }

    // ==========================================
    // 5. ระบบวาดกราฟิก 60fps บน Canvas
    // ==========================================
    function drawBoard(interpolation) {
      const displaySize = canvas.clientWidth;
      if (!displaySize) return;
      const cellSize = displaySize / GRID_SIZE;

      // พื้นหลังตารางสลับสีอ่อน-เข้มแบบ Modern Dark
      for (let y = 0; y < GRID_SIZE; y++) {
        for (let x = 0; x < GRID_SIZE; x++) {
          ctx.fillStyle = (x + y) % 2 === 0 ? '#0f172a' : '#131d33';
          ctx.fillRect(x * cellSize, y * cellSize, cellSize + 0.5, cellSize + 0.5);
        }
      }

      // วาดแอปเปิ้ลพร้อมเอฟเฟกต์เต้นเบาๆ
      const pulseScale = 1 + Math.sin(applePulse) * 0.08;
      const appleCenterX = (apple.x + 0.5) * cellSize;
      const appleCenterY = (apple.y + 0.5) * cellSize;
      const appleRadius = (cellSize * 0.38) * pulseScale;

      // เงาเรืองแสงใต้แอปเปิ้ล
      ctx.save();
      ctx.shadowColor = 'rgba(244, 63, 94, 0.55)';
      ctx.shadowBlur = 12;

      // ตัวผลแอปเปิ้ล
      const appleGrad = ctx.createRadialGradient(
        appleCenterX - appleRadius * 0.3,
        appleCenterY - appleRadius * 0.3,
        appleRadius * 0.15,
        appleCenterX,
        appleCenterY,
        appleRadius
      );
      appleGrad.addColorStop(0, '#ff758f');
      appleGrad.addColorStop(0.6, '#f43f5e');
      appleGrad.addColorStop(1, '#be123c');

      ctx.fillStyle = appleGrad;
      ctx.beginPath();
      ctx.arc(appleCenterX, appleCenterY + cellSize * 0.03, appleRadius, 0, Math.PI * 2);
      ctx.fill();
      ctx.restore();

      // ใบไม้เล็กๆ บนแอปเปิ้ล
      ctx.fillStyle = '#34d399';
      ctx.beginPath();
      ctx.ellipse(
        appleCenterX + cellSize * 0.08,
        appleCenterY - appleRadius * 0.85,
        cellSize * 0.13,
        cellSize * 0.07,
        -Math.PI / 5,
        0,
        Math.PI * 2
      );
      ctx.fill();

      // วาดลำตัวงูแบบ Smooth Interpolation
      const t = gameState === 'PLAYING' ? Math.min(interpolation, 1) : 1;

      for (let i = snake.length - 1; i >= 0; i--) {
        const curr = snake[i];
        const prev = prevSnake[i] || curr;

        const interpX = prev.x + (curr.x - prev.x) * t;
        const interpY = prev.y + (curr.y - prev.y) * t;

        const px = interpX * cellSize;
        const py = interpY * cellSize;
        const padding = i === 0 ? cellSize * 0.06 : cellSize * 0.11;
        const segSize = cellSize - padding * 2;
        const radius = i === 0 ? cellSize * 0.34 : cellSize * 0.28;

        if (i === 0) {
          // หัวงูสีเขียวมรกตสว่าง
          ctx.fillStyle = '#34d399';
        } else {
          // ลำตัวไล่เฉดสีเขียวเข้ม
          const ratio = i / Math.max(snake.length, 1);
          ctx.fillStyle = ratio < 0.5 ? '#10b981' : '#059669';
        }

        drawRoundedRect(ctx, px + padding, py + padding, segSize, segSize, radius);
        ctx.fill();

        // วาดดวงตาบนหัวงู
        if (i === 0) {
          drawSnakeEyes(px, py, cellSize);
        }
      }
    }

    function drawRoundedRect(context, x, y, width, height, radius) {
      context.beginPath();
      context.moveTo(x + radius, y);
      context.arcTo(x + width, y, x + width, y + height, radius);
      context.arcTo(x + width, y + height, x, y + height, radius);
      context.arcTo(x, y + height, x, y, radius);
      context.arcTo(x, y, x + width, y, radius);
      context.closePath();
    }

    function drawSnakeEyes(headX, headY, cellSize) {
      const eyeRadius = cellSize * 0.11;
      const pupilRadius = cellSize * 0.055;
      let eye1 = { x: 0.7, y: 0.3 };
      let eye2 = { x: 0.7, y: 0.7 };

      if (direction.x === -1) {
        eye1 = { x: 0.3, y: 0.3 };
        eye2 = { x: 0.3, y: 0.7 };
      } else if (direction.y === -1) {
        eye1 = { x: 0.3, y: 0.3 };
        eye2 = { x: 0.7, y: 0.3 };
      } else if (direction.y === 1) {
        eye1 = { x: 0.3, y: 0.7 };
        eye2 = { x: 0.7, y: 0.7 };
      }

      [eye1, eye2].forEach(eye => {
        const ex = headX + eye.x * cellSize;
        const ey = headY + eye.y * cellSize;

        ctx.fillStyle = '#ffffff';
        ctx.beginPath();
        ctx.arc(ex, ey, eyeRadius, 0, Math.PI * 2);
        ctx.fill();

        ctx.fillStyle = '#0f172a';
        ctx.beginPath();
        ctx.arc(ex + direction.x * 1.2, ey + direction.y * 1.2, pupilRadius, 0, Math.PI * 2);
        ctx.fill();
      });
    }

    // ==========================================
    // 6. ลูปแอนิเมชันหลัก (60fps Game Loop)
    // ==========================================
    function gameLoop(timestamp) {
      if (!lastFrameTime) lastFrameTime = timestamp;
      const deltaTime = Math.min(timestamp - lastFrameTime, 100);
      lastFrameTime = timestamp;

      applePulse += deltaTime * 0.006;

      if (gameState === 'PLAYING') {
        stepAccumulator += deltaTime;
        const stepInterval = getCurrentStepInterval();

        while (stepAccumulator >= stepInterval && gameState === 'PLAYING') {
          stepLogic();
          stepAccumulator -= stepInterval;
        }
      }

      const interpolation = gameState === 'PLAYING'
        ? stepAccumulator / getCurrentStepInterval()
        : 1;

      drawBoard(interpolation);
      requestAnimationFrame(gameLoop);
    }

    // ==========================================
    // 7. การควบคุม Overlay, ปุ่มกด, ปัดนิ้ว และคีย์บอร์ด
    // ==========================================
    function showOverlay(emoji, title, subtitle, showFinalScore, btnLabel) {
      overlayEmoji.textContent = emoji;
      overlayTitle.textContent = title;
      overlaySubtitle.textContent = subtitle;
      startRestartBtn.textContent = btnLabel;

      if (showFinalScore) {
        finalScoreVal.textContent = score;
