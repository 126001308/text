<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Antigravity Space — Không Gian Phản Trọng Lực</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      user-select: none;
    }

    body {
      background: radial-gradient(circle at center, #0f172a 0%, #020617 100%);
      color: #f8fafc;
      font-family: 'Segoe UI', system-ui, -apple-system, sans-serif;
      overflow: hidden;
      width: 100vw;
      height: 100vh;
    }

    /* Nền sao lấp lánh */
    canvas#stars {
      position: fixed;
      top: 0;
      left: 0;
      z-index: 0;
      pointer-events: none;
    }

    /* Thanh điều khiển cố định phía trên */
    .hud {
      position: fixed;
      top: 20px;
      left: 50%;
      transform: translateX(-50%);
      z-index: 100;
      display: flex;
      gap: 12px;
      background: rgba(15, 23, 42, 0.75);
      backdrop-filter: blur(12px);
      padding: 10px 20px;
      border-radius: 999px;
      border: 1px solid rgba(56, 189, 248, 0.3);
      box-shadow: 0 0 25px rgba(56, 189, 248, 0.15);
    }

    button {
      background: rgba(56, 189, 248, 0.15);
      color: #38bdf8;
      border: 1px solid rgba(56, 189, 248, 0.4);
      padding: 8px 16px;
      border-radius: 999px;
      font-weight: 600;
      cursor: pointer;
      transition: all 0.2s ease;
    }

    button:hover {
      background: #38bdf8;
      color: #020617;
      box-shadow: 0 0 15px #38bdf8;
    }

    button.active {
      background: #f43f5e;
      border-color: #f43f5e;
      color: white;
      box-shadow: 0 0 15px #f43f5e;
    }

    /* Các vật thể chịu tác động trọng lực */
    .gravity-item {
      position: absolute;
      cursor: grab;
      z-index: 10;
      transition: box-shadow 0.2s;
    }

    .gravity-item:active {
      cursor: grabbing;
    }

    .hero-title {
      font-size: 3.2rem;
      font-weight: 800;
      letter-spacing: 2px;
      background: linear-gradient(90deg, #38bdf8, #a855f7, #ec4899);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
      padding: 15px 30px;
      background-color: rgba(15, 23, 42, 0.6);
      border: 1px solid rgba(168, 85, 247, 0.4);
      border-radius: 16px;
      backdrop-filter: blur(8px);
    }

    .card {
      width: 260px;
      padding: 20px;
      background: rgba(30, 41, 59, 0.7);
      border: 1px solid rgba(148, 163, 184, 0.25);
      border-radius: 16px;
      backdrop-filter: blur(10px);
      box-shadow: 0 10px 30px rgba(0, 0, 0, 0.4);
    }

    .card h3 {
      color: #38bdf8;
      margin-bottom: 8px;
      font-size: 1.1rem;
    }

    .card p {
      color: #cbd5e1;
      font-size: 0.9rem;
      line-height: 1.4;
    }

    .orb {
      width: 70px;
      height: 70px;
      border-radius: 50%;
      background: radial-gradient(circle at 30% 30%, #38bdf8, #1d4ed8);
      box-shadow: 0 0 25px rgba(56, 189, 248, 0.6);
      display: flex;
      align-items: center;
      justify-content: center;
      font-weight: bold;
      font-size: 0.8rem;
    }

    .orb.purple {
      background: radial-gradient(circle at 30% 30%, #e879f9, #7e22ce);
      box-shadow: 0 0 25px rgba(232, 121, 249, 0.6);
    }
  </style>
</head>
<body>

  <canvas id="stars"></canvas>

  <!-- Bảng điều khiển -->
  <div class="hud">
    <button id="toggleGravityBtn">🚀 Bật Phản Trọng Lực (Zero-G)</button>
    <button id="explodeBtn">💥 Tạo Sóng Đẩy</button>
    <button id="resetBtn">🔄 Đặt Lại Vị Trí</button>
  </div>

  <!-- Các phần tử tương tác -->
  <div class="gravity-item hero-title" data-x="320" data-y="140">ANTIGRAVITY</div>

  <div class="gravity-item card" data-x="150" data-y="320">
    <h3>🌌 Không Trọng Lực</h3>
    <p>Kéo thả hoặc ném bất kỳ khối nào trên màn hình để cảm nhận vật lý không gian.</p>
  </div>

  <div class="gravity-item card" data-x="460" data-y="340">
    <h3>⚡ GitHub Pages Ready</h3>
    <p>Mã nguồn thuần HTML/CSS/JS, chạy siêu mượt mà không cần cài đặt thư viện ngoài.</p>
  </div>

  <div class="gravity-item card" data-x="770" data-y="310">
    <h3>🛸 Tương Tác Trực Tiếp</h3>
    <p>Thử nhấn nút "Bật Phản Trọng Lực" ở thanh công cụ phía trên để mọi thứ bay lơ lửng!</p>
  </div>

  <div class="gravity-item orb" data-x="250" data-y="200">0G</div>
  <div class="gravity-item orb purple" data-x="850" data-y="180">9.8m/s²</div>

  <script>
    // 1. Hiệu ứng nền sao
    const canvas = document.getElementById('stars');
    const ctx = canvas.getContext('2d');
    let stars = [];

    function initStars() {
      canvas.width = window.innerWidth;
      canvas.height = window.innerHeight;
      stars = Array.from({ length: 120 }, () => ({
        x: Math.random() * canvas.width,
        y: Math.random() * canvas.height,
        r: Math.random() * 1.5 + 0.5,
        alpha: Math.random()
      }));
    }

    function drawStars() {
      ctx.clearRect(0, 0, canvas.width, canvas.height);
      stars.forEach(s => {
        ctx.fillStyle = `rgba(255, 255, 255, ${s.alpha})`;
        ctx.beginPath();
        ctx.arc(s.x, s.y, s.r, 0, Math.PI * 2);
        ctx.fill();
      });
      requestAnimationFrame(drawStars);
    }
    initStars();
    drawStars();
    window.addEventListener('resize', initStars);

    // 2. Engine vật lý Antigravity
    const items = Array.from(document.querySelectorAll('.gravity-item'));
    let zeroGravity = false;
    const bodies = [];

    items.forEach(el => {
      const startX = parseFloat(el.dataset.x) || 100;
      const startY = parseFloat(el.dataset.y) || 100;
      bodies.push({
        el,
        x: startX,
        y: startY,
        vx: (Math.random() - 0.5) * 4,
        vy: 0,
        rotation: 0,
        vRot: 0,
        isDragging: false,
        lastMouseX: 0,
        lastMouseY: 0
      });
    });

    // Sự kiện kéo thả bằng chuột
    bodies.forEach(b => {
      b.el.addEventListener('mousedown', e => {
        b.isDragging = true;
        b.vx = 0;
        b.vy = 0;
        b.lastMouseX = e.clientX;
        b.lastMouseY = e.clientY;
      });

      window.addEventListener('mousemove', e => {
        if (!b.isDragging) return;
        const dx = e.clientX - b.lastMouseX;
        const dy = e.clientY - b.lastMouseY;
        b.x += dx;
        b.y += dy;
        b.vx = dx * 0.8;
        b.vy = dy * 0.8;
        b.lastMouseX = e.clientX;
        b.lastMouseY = e.clientY;
      });

      window.addEventListener('mouseup', () => {
        if (b.isDragging) {
          b.isDragging = false;
          b.vRot = b.vx * 0.15;
        }
      });
    });

    // Vòng lặp cập nhật vật lý
    function updatePhysics() {
      const W = window.innerWidth;
      const H = window.innerHeight;

      bodies.forEach(b => {
        const rect = b.el.getBoundingClientRect();
        if (!b.isDragging) {
          if (zeroGravity) {
            // Môi trường không trọng lực: trôi nổi nhẹ nhàng
            b.vy -= 0.015;
            b.vx *= 0.995;
            b.vy *= 0.995;
          } else {
            // Trọng lực bình thường hướng xuống
            b.vy += 0.45;
            b.vx *= 0.99;
          }

          b.x += b.vx;
          b.y += b.vy;
          b.rotation += b.vRot;
          b.vRot *= 0.98;

          // Va chạm cạnh màn hình
          if (b.y + rect.height > H) {
            b.y = H - rect.height;
            b.vy *= -0.65;
            b.vx *= 0.9;
            b.vRot *= 0.8;
          }
          if (b.y < 0) {
            b.y = 0;
            b.vy *= -0.65;
          }
          if (b.x + rect.width > W) {
            b.x = W - rect.width;
            b.vx *= -0.7;
          }
          if (b.x < 0) {
            b.x = 0;
            b.vx *= -0.7;
          }
        }

        b.el.style.transform = `translate(${b.x}px, ${b.y}px) rotate(${b.rotation}deg)`;
      });

      requestAnimationFrame(updatePhysics);
    }
    updatePhysics();

    // 3. Các nút điều khiển
    const toggleBtn = document.getElementById('toggleGravityBtn');
    toggleBtn.addEventListener('click', () => {
      zeroGravity = !zeroGravity;
      toggleBtn.classList.toggle('active', zeroGravity);
      toggleBtn.textContent = zeroGravity
        ? '🌍 Tắt Phản Trọng Lực (Rơi Xuống)'
        : '🚀 Bật Phản Trọng Lực (Zero-G)';
      if (zeroGravity) {
        bodies.forEach(b => {
          b.vy = -(Math.random() * 5 + 2);
          b.vx = (Math.random() - 0.5) * 6;
          b.vRot = (Math.random() - 0.5) * 2;
        });
      }
    });

    document.getElementById('explodeBtn').addEventListener('click', () => {
      bodies.forEach(b => {
        b.vx = (Math.random() - 0.5) * 28;
        b.vy = -(Math.random() * 18 + 8);
        b.vRot = (Math.random() - 0.5) * 8;
      });
    });

    document.getElementById('resetBtn').addEventListener('click', () => {
      zeroGravity = false;
      toggleBtn.classList.remove('active');
      toggleBtn.textContent = '🚀 Bật Phản Trọng Lực (Zero-G)';
      bodies.forEach(b => {
        b.x = parseFloat(b.el.dataset.x);
        b.y = parseFloat(b.el.dataset.y);
        b.vx = 0;
        b.vy = 0;
        b.rotation = 0;
        b.vRot = 0;
      });
    });
  </script>
</body>
</html>
