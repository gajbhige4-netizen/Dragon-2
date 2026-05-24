# Dragon-2
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Dragon Flying</title>
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    body, html {
      height: 100%;
      overflow: hidden;
      background: black;
    }

    video {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      height: 100%;
      object-fit: cover;
      animation: videoFadeIn 2s ease-in-out;
    }

    @keyframes videoFadeIn {
      from {
        opacity: 0;
      }
      to {
        opacity: 1;
      }
    }

    .overlay {
      position: absolute;
      top: 50%;
      left: 50%;
      transform: translate(-50%, -50%);
      color: white;
      text-align: center;
      font-family: 'Arial', sans-serif;
      text-shadow: 0 0 20px rgba(255, 100, 0, 0.8);
      pointer-events: none;
      z-index: 10;
    }

    h1 {
      font-size: 4rem;
      margin-bottom: 20px;
      animation: slideInDown 1s ease-out, glow 2s ease-in-out infinite;
      letter-spacing: 3px;
    }

    @keyframes slideInDown {
      from {
        opacity: 0;
        transform: translateY(-50px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes glow {
      0%, 100% {
        text-shadow: 0 0 10px rgba(255, 100, 0, 0.5),
                     0 0 20px rgba(255, 100, 0, 0.3);
      }
      50% {
        text-shadow: 0 0 20px rgba(255, 100, 0, 1),
                     0 0 40px rgba(255, 100, 0, 0.6);
      }
    }

    p {
      font-size: 1.5rem;
      animation: slideInUp 1.2s ease-out 0.3s backwards, pulse 2s ease-in-out 1.5s infinite;
      letter-spacing: 1px;
    }

    @keyframes slideInUp {
      from {
        opacity: 0;
        transform: translateY(50px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes pulse {
      0%, 100% {
        opacity: 1;
        transform: scale(1);
      }
      50% {
        opacity: 0.8;
        transform: scale(1.05);
      }
    }

    .dragon-icon {
      font-size: 3rem;
      display: inline-block;
      animation: float 3s ease-in-out infinite;
      margin: 20px 0;
    }

    @keyframes float {
      0%, 100% {
        transform: translateY(0px);
      }
      50% {
        transform: translateY(-20px);
      }
    }

    .next-button {
      position: fixed;
      bottom: 30px;
      right: 30px;
      padding: 15px 30px;
      background: linear-gradient(135deg, #ff6400, #ff8800);
      color: white;
      border: 2px solid #ffaa00;
      border-radius: 50px;
      font-size: 1rem;
      cursor: pointer;
      z-index: 20;
      transition: all 0.3s ease;
      animation: slideInRight 1s ease-out 0.5s backwards;
      box-shadow: 0 0 20px rgba(255, 100, 0, 0.5);
    }

    @keyframes slideInRight {
      from {
        opacity: 0;
        transform: translateX(100px);
      }
      to {
        opacity: 1;
        transform: translateX(0);
      }
    }

    .next-button:hover {
      background: linear-gradient(135deg, #ff8800, #ffaa00);
      box-shadow: 0 0 30px rgba(255, 100, 0, 1);
      transform: scale(1.1);
    }

    .next-button:active {
      transform: scale(0.95);
    }

    .particles {
      position: fixed;
      width: 100%;
      height: 100%;
      pointer-events: none;
      z-index: 5;
    }

    .particle {
      position: absolute;
      opacity: 0.7;
      pointer-events: none;
    }

    .particle.fire {
      width: 20px;
      height: 20px;
      background: radial-gradient(circle, #ffaa00, #ff6600);
      border-radius: 50%;
      animation: particleFloat 3s ease-out forwards;
    }

    @keyframes particleFloat {
      0% {
        opacity: 1;
        transform: translateY(0) translateX(0);
      }
      100% {
        opacity: 0;
        transform: translateY(-100px) translateX(var(--tx));
      }
    }
  </style>
</head>
<body>
  <div class="particles" id="particlesContainer"></div>

  <!-- Video background -->
  <video autoplay muted loop>
    <source src="dragon_flying.mp4" type="video/mp4" />
    <source src="dragon_flying.webm" type="video/webm" />
    Your browser does not support the video tag.
  </video>

  <!-- Overlay content -->
  <div class="overlay">
    <div class="dragon-icon">🐉</div>
    <h1>Dragon Flying</h1>
    <p>Next: Dragon + Cake</p>
  </div>

  <!-- Next button -->
  <button class="next-button" id="nextBtn">Next →</button>

  <script>
    // Particle effect on click
    function createParticles(x, y) {
      const container = document.getElementById('particlesContainer');
      
      for (let i = 0; i < 6; i++) {
        const particle = document.createElement('div');
        particle.className = 'particle fire';
        particle.style.left = x + 'px';
        particle.style.top = y + 'px';
        
        const angle = (Math.PI * 2 * i) / 6;
        const tx = Math.cos(angle) * 50;
        particle.style.setProperty('--tx', tx + 'px');
        
        container.appendChild(particle);
        
        setTimeout(() => particle.remove(), 3000);
      }
    }

    // Click anywhere to create particles
    document.addEventListener('click', (e) => {
      createParticles(e.clientX, e.clientY);
    });

    // Next button click handler
    document.getElementById('nextBtn').addEventListener('click', () => {
      console.log('Moving to Dragon + Cake...');
      // Add your navigation logic here
      // window.location.href = 'next-page.html';
    });

    // Auto-create particles periodically
    setInterval(() => {
      const randomX = Math.random() * window.innerWidth;
      const randomY = Math.random() * window.innerHeight * 0.3 + window.innerHeight * 0.35;
      createParticles(randomX, randomY);
    }, 800);
  </script>
</body>
</html>
