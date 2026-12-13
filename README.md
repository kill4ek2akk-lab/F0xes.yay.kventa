<!DOCTYPE html>
<html lang="ru">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>System Access</title>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Press+Start+2P&family=Share+Tech+Mono&display=swap');

    :root {
      --bg: #050505;
      --panel: #0a0a0a;
      --text: #dcdcdc;
      --muted: #888;
      --line: #383838;
      --white: #fff;
      --red: #ff3333;
      --green: #33ff33;
      --yellow: #ffd400;
    }

    * { box-sizing: border-box; }

    body {
      margin: 0;
      min-height: 100vh;
      overflow: hidden;
      display: grid;
      place-items: center;
      background: var(--bg);
      color: var(--text);
      font-family: "Share Tech Mono", monospace;
    }

    #noise-canvas {
      position: fixed;
      inset: 0;
      z-index: 10;
      width: 100%;
      height: 100%;
      opacity: 0;
      pointer-events: none;
      image-rendering: pixelated;
      mix-blend-mode: screen;
      transition: opacity 60ms linear;
    }

    #start-btn {
      position: relative;
      z-index: 20;
      padding: 20px 28px;
      border: 2px solid var(--white);
      background: transparent;
      color: var(--white);
      box-shadow: 0 0 15px #ffffff4d;
      font: 12px "Press Start 2P", monospace;
      line-height: 1.8;
      cursor: pointer;
    }

    #start-btn:hover {
      background: var(--white);
      color: #000;
      box-shadow: 0 0 30px #fff;
    }

    #start-btn:disabled {
      cursor: wait;
      opacity: 0.7;
    }

    #loading-stage {
      display: none;
      position: fixed;
      inset: 0;
      z-index: 5;
      flex-direction: column;
      align-items: center;
      justify-content: center;
      padding: 24px;
      background: #000;
    }

    .module-block {
      width: min(600px, 100%);
      margin-bottom: 26px;
      opacity: 0;
      transform: translateY(14px);
      transition: opacity 350ms ease, transform 350ms ease;
    }

    .module-block.visible {
      opacity: 1;
      transform: translateY(0);
    }

    .module-header {
      margin-bottom: 10px;
      padding-bottom: 7px;
      border-bottom: 1px solid var(--line);
      color: var(--white);
      font: 11px "Press Start 2P", monospace;
      line-height: 1.8;
    }

    .progress-container {
      height: 10px;
      border: 1px solid #555;
      background: #222;
    }

    .progress-fill {
      width: 0;
      height: 100%;
      background: var(--white);
      transition: width 70ms linear;
    }

    .status-text {
      margin-top: 6px;
      color: #aaa;
      font-size: 18px;
    }

    .status-ok { color: var(--green); }

    .status-err {
      color: var(--red);
      animation: glitch-text 180ms infinite;
    }

    @keyframes glitch-text {
      0%, 100% { transform: translate(0); }
      25% { transform: translate(-2px, 1px); }
      50% { transform: translate(2px, -1px); }
      75% { transform: translate(-1px, -2px); }
    }

    #main-menu {
      display: none;
      position: fixed;
      z-index: 2;
      width: min(1200px, 94vw);
      height: 90vh;
      overflow-y: auto;
      padding: clamp(20px, 4vw, 40px);
      border: 1px solid #444;
      background: var(--panel);
      box-shadow: 0 0 20px #000;
    }

    #main-menu::-webkit-scrollbar { width: 8px; }
    #main-menu::-webkit-scrollbar-track { background: #111; }
    #main-menu::-webkit-scrollbar-thumb { background: #444; }

    .wiki-header {
      display: flex;
      justify-content: space-between;
      align-items: baseline;
      gap: 20px;
      margin-bottom: 20px;
      padding-bottom: 12px;
      border-bottom: 1px solid var(--line);
    }

    .wiki-title {
      color: var(--white);
      font: clamp(16px, 3vw, 28px) "Press Start 2P", monospace;
    }

    .wiki-tabs {
      display: flex;
      gap: 18px;
      color: #777;
      white-space: nowrap;
    }

    .wiki-tabs .active {
      padding-bottom: 4px;
      border-bottom: 2px solid var(--white);
      color: var(--white);
    }

    .wiki-layout {
      display: grid;
      grid-template-columns: minmax(0, 2fr) minmax(260px, 1fr);
      gap: 36px;
    }

    .wiki-content h2 {
      margin-top: 30px;
      padding-bottom: 6px;
      border-bottom: 1px solid var(--line);
      color: #ccc;
      font-size: 22px;
    }

    .wiki-content p {
      margin-bottom: 15px;
      font-size: 18px;
      line-height: 1.65;
    }

    .wiki-sidebar {
      padding-left: 20px;
      border-left: 1px solid var(--line);
    }

    .object-card {
      overflow: hidden;
      margin-bottom: 22px;
      border: 1px solid #555;
      background: #111;
      text-align: center;
    }

    .object-card-title {
      padding: 10px;
      background: #292929;
      color: var(--white);
      font-weight: bold;
      font-size: 18px;
    }

    .object-photo {
      display: block;
      width: 100%;
      height: 390px;
      background: #050505;
      object-fit: contain;
    }

    .object-card-caption {
      padding: 8px;
      border-top: 1px solid #555;
      color: #ccc;
      font-size: 14px;
    }

    .sidebar-title {
      margin: 20px 0 15px;
      color: #888;
      font: 10px "Press Start 2P", monospace;
      line-height: 1.8;
      text-transform: uppercase;
    }

    .info-row {
      display: flex;
      justify-content: space-between;
      gap: 12px;
      margin-bottom: 10px;
      padding-bottom: 5px;
      border-bottom: 1px dotted var(--line);
      font-size: 17px;
    }

    .info-label { color: var(--muted); }
    .info-value { color: var(--white); text-align: right; }

    .memory-error {
      margin: 22px 0;
      padding: 14px;
      border: 1px solid var(--red);
      background: #290707;
      color: #ff7777;
      font-size: 16px;
      line-height: 1.6;
      animation: error-flicker 1.8s infinite;
    }

    .memory-error strong {
      display: block;
      margin-bottom: 6px;
      color: var(--red);
      font-family: "Press Start 2P", monospace;
      font-size: 10px;
      line-height: 1.8;
    }

    @keyframes error-flicker {
      0%, 90%, 100% { opacity: 1; }
      92%, 96% { opacity: 0.55; }
    }

    @media (max-width: 700px) {
      .wiki-header {
        align-items: flex-start;
        flex-direction: column;
      }

      .wiki-layout {
        grid-template-columns: 1fr;
        gap: 24px;
      }

      .wiki-sidebar {
        padding: 20px 0 0;
        border-top: 1px solid var(--line);
        border-left: 0;
      }

      .object-photo { height: 340px; }
    }

    @media (prefers-reduced-motion: reduce) {
      *, *::before, *::after { animation-duration: 0.01ms !important; }
    }
  </style>
</head>

<body>
  <canvas id="noise-canvas" aria-hidden="true"></canvas>

  <button id="start-btn" type="button">ВКЛЮЧИТЬ СИСТЕМУ</button>

  <section id="loading-stage" aria-live="polite"></section>

  <main id="main-menu">
    <header class="wiki-header">
      <div class="wiki-title">ОБЪЕКТ №001</div>
      <nav class="wiki-tabs" aria-label="Разделы">
        <span class="active">ПРОФИЛЬ</span>
        <span>ЛОГИ</span>
      </nav>
    </header>

    <div class="wiki-layout">
      <article class="wiki-content">
        <h2>АНАЛИЗ ЛИЧНОСТИ</h2>
        <p>Объект демонстрирует признаки глубокой дестабилизации психики. Воспоминания о событиях до «Инцидента» отсутствуют полностью.</p>
        <p>Поведенческие паттерны указывают на агрессивную защитную реакцию при контакте с внешними стимулами.</p>

        <h2>Физиологические показатели</h2>
        <p>Пульс: 120 уд/мин (постоянно). Уровень кортизола: критический. Мышечный тонус повышен.</p>

        <h2>Воспоминания</h2>
        <p>??? проснулась, очнувшись. Она осмотрелась по сторонам. Перед ней ничего не было — только руины. ??? встала, чтобы осмотреться. Она пыталась понять, где находится, но ничего не понимала. Девушка направилась к какому-то зданию, но ей стало плохо. Её вырвало. Протерев рот, она начала ходить между зданиями, осматривая развалины.</p>

        <p>Она увидела лист и стала его изучать. Из прочитанного она поняла, что здесь был какой-то комплекс.</p>

        <div class="memory-error">
          <strong>ОШИБКА ВОССТАНОВЛЕНИЯ ПАМЯТИ</strong>
          Дальнейший фрагмент повреждён. Неизвестно, что произошло после обнаружения листа.
        </div>

        <p>Она пошла к дереву с яблоками. Попыталась достать одно, но не дотянулась. Тогда она решила проверить способности, которые помнила. Девушка вытянула руку и попыталась сорвать яблоко телекинезом. Когда это получилось, она стала есть его.</p>

        <p>Поев, она продолжила проверять способности: сняла остальные яблоки и попыталась разорвать их. Это удавалось с трудом. Она тяжело вздохнула и пошла дальше.</p>

        <p>Вдруг перед ней появилось что-то…</p>

        <div class="memory-error">
          <strong>ОШИБКА ВОССТАНОВЛЕНИЯ ПАМЯТИ</strong>
          Образ не распознан. Содержание фрагмента неизвестно.
        </div>

        <p>На следующий день она проснулась под деревом. Девушка не помнила, как там оказалась. Она легла у дерева и закрыла глаза.</p>
      </article>

      <aside class="wiki-sidebar">
        <div class="object-card">
          <div class="object-card-title">ОБЪЕКТ №001</div>
          <img
            class="object-photo"
            src="https://i.pinimg.com/736x/7b/ba/95/7bba95ea690f58e3845803c0e47544b9.jpg"
            alt="Архивное изображение объекта №001"
          >
          <div class="object-card-caption">АРХИВНОЕ ИЗОБРАЖЕНИЕ</div>
        </div>

        <div class="sidebar-title">Характеристики</div>
        <div class="info-row"><span class="info-label">Возраст:</span><span class="info-value">16</span></div>
        <div class="info-row"><span class="info-label">Рост:</span><span class="info-value">155 см</span></div>
        <div class="info-row"><span class="info-label">Вес:</span><span class="info-value">36 кг</span></div>
        <div class="info-row"><span class="info-label">Увлечения:</span><span class="info-value">Карты</span></div>
        <div class="info-row"><span class="info-label">Статус:</span><span class="info-value">ИСПОРЧЕН</span></div>
        <div class="info-row"><span class="info-label">Риск:</span><span class="info-value">КРИТИЧЕСКИЙ</span></div>
      </aside>
    </div>
  </main>

  <audio
    id="glitch-audio"
    preload="auto"
    src="https://www.myinstants.com/media/sounds/glitch-2-1.mp3"
  ></audio>

  <script>
    const canvas = document.getElementById("noise-canvas");
    const ctx = canvas.getContext("2d");
    const startBtn = document.getElementById("start-btn");
    const loadingStage = document.getElementById("loading-stage");
    const mainMenu = document.getElementById("main-menu");
    const glitchAudio = document.getElementById("glitch-audio");

    let noiseAnimationId = null;
    let noiseHideTimer = null;
    let noiseScheduleTimer = null;
    let isStarting = false;

    const wait = (ms) => new Promise(resolve => setTimeout(resolve, ms));

    function drawNoise() {
      const width = 320;
      const height = 180;

      if (canvas.width !== width || canvas.height !== height) {
        canvas.width = width;
        canvas.height = height;
      }

      const image = ctx.createImageData(width, height);
      const pixels = image.data;

      for (let i = 0; i < pixels.length; i += 4) {
        const value = Math.random() > 0.5 ? 255 : 0;
        pixels[i] = value;
        pixels[i + 1] = value;
        pixels[i + 2] = value;
        pixels[i + 3] = 255;
      }

      ctx.putImageData(image, 0, 0);
      noiseAnimationId = requestAnimationFrame(drawNoise);
    }

    function startNoise() {
      clearTimeout(noiseHideTimer);

      if (noiseAnimationId === null) {
        drawNoise();
      }

      canvas.style.opacity = "0.7";
    }

    function stopNoise() {
      clearTimeout(noiseHideTimer);

      if (noiseAnimationId !== null) {
        cancelAnimationFrame(noiseAnimationId);
        noiseAnimationId = null;
      }

      canvas.style.opacity = "0";
    }

    function triggerGlitch(duration = 180) {
      startNoise();
      noiseHideTimer = setTimeout(stopNoise, duration);
    }

    function scheduleGlitches() {
      if (loadingStage.style.display !== "flex") return;

      noiseScheduleTimer = setTimeout(() => {
        triggerGlitch(120 + Math.random() * 220);
        scheduleGlitches();
      }, 1300 + Math.random() * 2200);
    }

    function runModule(name, targetPercent, successMsg, errorMsg) {
      return new Promise(resolve => {
        const module = document.createElement("div");
        module.className = "module-block";
        module.innerHTML = `
          <div class="module-header"></div>
          <div class="progress-container">
            <div class="progress-fill"></div>
          </div>
          <div class="status-text">Загрузка...</div>
        `;

        module.querySelector(".module-header").textContent = name;
        loadingStage.appendChild(module);
        requestAnimationFrame(() => module.classList.add("visible"));

        const fill = module.querySelector(".progress-fill");
        const status = module.querySelector(".status-text");
        let progress = 0;

        const interval = setInterval(() => {
          progress = Math.min(
            targetPercent,
            progress + Math.floor(Math.random() * 5) + 1
          );

          fill.style.width = `${progress}%`;

          if (progress >= targetPercent) {
            clearInterval(interval);

            const successful = targetPercent === 100;
            status.textContent = successful ? successMsg : errorMsg;
            status.className = `status-text ${successful ? "status-ok" : "status-err"}`;
            resolve();
          }
        }, 55);
      });
    }

    function playStartupSound() {
      return new Promise(async (resolve, reject) => {
        const onEnded = () => {
          cleanup();
          resolve();
        };

        const onError = () => {
          cleanup();
          reject(new Error("Не удалось загрузить аудио."));
        };

        const cleanup = () => {
          glitchAudio.removeEventListener("ended", onEnded);
          glitchAudio.removeEventListener("error", onError);
        };

        glitchAudio.addEventListener("ended", onEnded, { once: true });
        glitchAudio.addEventListener("error", onError, { once: true });

        try {
          glitchAudio.volume = 0.35;
          glitchAudio.currentTime = 0;
          await glitchAudio.play();
        } catch (error) {
          cleanup();
          reject(error);
        }
      });
    }

    async function startSequence() {
      if (isStarting) return;

      isStarting = true;
      startBtn.disabled = true;
      startBtn.textContent = "СОЕДИНЕНИЕ...";
      startNoise();

      try {
        // Загрузка начнётся только после завершения звука.
        await playStartupSound();
      } catch (error) {
        stopNoise();
        startBtn.disabled = false;
        startBtn.textContent = "ПОВТОРИТЬ ЗАПУСК";
        isStarting = false;
        console.error("Ошибка воспроизведения звука:", error);
        return;
      }

      stopNoise();
      startBtn.style.display = "none";
      loadingStage.innerHTML = "";
      loadingStage.style.display = "flex";
      scheduleGlitches();

      await runModule("Модуль: Способности X1-X3", 100, "ЗАГРУЖЕНО", "ОШИБКА");
      await wait(450);

      await runModule("Модуль: Воспоминания", 60, "ЗАГРУЖЕНО", "ОШИБКА");
      await wait(450);

      await runModule("Модуль: Характер", 99, "ЗАГРУЖЕНО", "ОШИБКА");
      await wait(900);

      clearTimeout(noiseScheduleTimer);
      stopNoise();
      loadingStage.style.display = "none";
      mainMenu.style.display = "block";
    }

    startBtn.addEventListener("click", startSequence);
  </script>
</body>
</html>
