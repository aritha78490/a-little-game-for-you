<title>Catch the Hearts</title>
<meta name="claude:viewport-fit-sides" content="cover">
<link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Figtree:wght@400;500;600&family=Young+Serif&display=swap">
<style>
/* Layout: one centered column. Title, then a portrait play field with HUD on top and overlay screens for start, win and lose. */
:root {
  --night: #140f24;
  --night-2: #211a3a;
  --ink: #f6eef7;
  --muted: #b9a9c9;
  --rose: #ff8fab;
  --glow: #ffd29a;
  --lilac: #b8a1ff;
  --cloud: #6d5f8f;
  --line: rgba(246, 238, 247, 0.14);
  --font-display: "Young Serif", Georgia, "Times New Roman", serif;
  --font-body: "Figtree", system-ui, -apple-system, "Segoe UI", sans-serif;
  color-scheme: dark;
}
* { box-sizing: border-box; }
body {
  margin: 0;
  background: radial-gradient(120% 80% at 50% 0%, var(--night-2) 0%, var(--night) 62%) fixed, var(--night);
  color: var(--ink);
  font-family: var(--font-body);
  font-size: 1.0625rem;
  line-height: 1.55;
  padding-block: 0;
  padding-left: max(16px, env(safe-area-inset-left, 0px));
  padding-right: max(16px, env(safe-area-inset-right, 0px));
}
main { max-width: 26rem; margin: 0 auto; padding-block: 2rem 3rem; display: flex; flex-direction: column; gap: 1.1rem; }
h1 { font-family: var(--font-display); font-weight: 400; font-size: clamp(2rem, 9vw, 2.6rem); line-height: 1.1; margin: 0; text-wrap: balance; }
p { margin: 0; }
.eyebrow { font-size: 0.78rem; letter-spacing: 0.16em; text-transform: uppercase; color: var(--muted); font-weight: 600; }
.hint { color: var(--muted); font-size: 0.95rem; }

.field {
  position: relative; width: 100%; max-width: 100%; aspect-ratio: 3 / 4; border-radius: 20px; overflow: hidden;
  border: 1px solid var(--line); background: rgba(10, 7, 20, 0.55); user-select: none; -webkit-user-select: none;
}
canvas { position: absolute; inset: 0; width: 100%; height: 100%; display: block; touch-action: none; }
.hud { position: absolute; inset: 0 0 auto 0; display: flex; justify-content: space-between; align-items: center; gap: 0.5rem; padding: 0.7rem 0.9rem; pointer-events: none; font-weight: 600; font-variant-numeric: tabular-nums; }
.lives { color: var(--rose); letter-spacing: 0.05em; }
#score { font-family: var(--font-display); font-size: 1.2rem; letter-spacing: 0.18em; }
.note {
  position: absolute; left: 0.9rem; right: 0.9rem; top: 3rem; text-align: center; font-family: var(--font-display); font-size: 1.15rem; line-height: 1.3;
  color: var(--glow); opacity: 0; transition: opacity .35s ease; pointer-events: none; text-wrap: balance;
}
.note.show { opacity: 1; }
.overlay {
  position: absolute; inset: 0; display: flex; flex-direction: column; justify-content: safe center; align-items: center; gap: 1rem; text-align: center; overflow-y: auto;
  padding: 1.5rem; background: rgba(20, 15, 36, 0.86);
}
.overlay[hidden] { display: none; }
.overlay h2 { font-family: var(--font-display); font-weight: 400; font-size: 1.9rem; line-height: 1.15; margin: 0; text-wrap: balance; }
.overlay p { color: var(--muted); max-width: 20rem; }
.meaning { list-style: none; margin: 0; padding: 0; display: flex; flex-direction: column; gap: 0.8rem; text-align: left; width: 100%; max-width: 20rem; }
.meaning[hidden] { display: none; }
.meaning li { opacity: 0; transform: translateY(8px); transition: opacity 1.6s ease, transform 1.6s ease; }
.meaning li.show { opacity: 1; transform: none; }
.meaning .word { margin: 0; font-family: var(--font-display); font-size: 1.3rem; line-height: 1.2; color: var(--ink); }
.meaning .big { font-size: 1.9rem; color: var(--glow); text-shadow: 0 0 14px rgba(255, 210, 154, 0.55); }
.meaning .line { margin: 0.25rem 0 0; color: var(--muted); font-size: 0.98rem; line-height: 1.45; }
.btn {
  min-height: 3rem; padding: 0.7rem 1.6rem; border-radius: 999px; border: 1px solid var(--rose); background: var(--rose); color: #2a0f1c;
  font: inherit; font-weight: 600; cursor: pointer;
}
.btn:hover { background: #ffa3bb; }
:focus-visible { outline: 3px solid var(--glow); outline-offset: 3px; }
</style>

<main>
  <div>
    <p class="eyebrow">For Senuuuu</p>
    <h1>Catch the Hearts</h1>
  </div>

  <div class="field" id="field">
    <canvas id="game" aria-label="Heart catching game"></canvas>
    <div class="hud" aria-live="polite">
      <span id="score"></span>
      <span class="lives" id="lives" aria-label="Lives left">♥♥♥</span>
    </div>
    <p class="note" id="note" aria-live="polite"></p>
    <div class="overlay" id="overlay">
      <h2 id="o-title">Catch the Hearts</h2>
      <p id="o-text">Drag to move the bowl. Catch the hearts in order to spell your name three times, and dodge the bad-day clouds.</p>
      <ul class="meaning" id="o-list" hidden></ul>
      <button class="btn" type="button" id="o-btn">Play</button>
    </div>
  </div>

  <p class="hint">On a computer, use the arrow keys or move the mouse.</p>
</main>

<script>
(function () {
  /* Edit these to make the game more personal */
  var NAME = "Senuuuu";
  var ROUNDS = 3;
  var GOAL = NAME.length * ROUNDS;
  var LIVES = 5;
  var notes = [
    "S is for Senuuuu, my favorite person.",
    "E is for every day I get to know you.",
    "N is for never taking you for granted.",
    "U is for you, making plain days feel like something.",
    "U is for understanding you better than I did.",
    "U is for ugly arguments I'll handle better.",
    "U is for you, always. Spell it again?",
    "You listen better than anyone I know.",
    "I'm proud of you more than I say.",
    "You make bad days feel smaller.",
    "Your laugh fixes my bad moods.",
    "You deserve to be heard first.",
    "Being around you feels like home.",
    "You're the best part of my day. One more round.",
    "I'm sorry for the way I hurt you.",
    "I'll check in on you without being asked.",
    "I'll say sorry for the real thing.",
    "You matter more to me than being right.",
    "Thank you for playing this with me.",
    "I'd choose you again, every time.",
    "Still sorry. Still yours."
  ];

  var field = document.getElementById("field"), cv = document.getElementById("game"), ctx = cv.getContext("2d");
  var scoreEl = document.getElementById("score"), livesEl = document.getElementById("lives"), noteEl = document.getElementById("note");
  var overlay = document.getElementById("overlay"), oTitle = document.getElementById("o-title"), oText = document.getElementById("o-text"), oBtn = document.getElementById("o-btn");

  var W = 300, H = 400, dpr = 1, stars = [];
  var state = "idle", items = [], sparks = [], caught = 0, lives = 5, spawnT = 0, noteT = 0, flash = 0, last = 0;
  var player = { x: 150, tx: 150, w: 80, h: 18, y: 340 };
  var keys = { left: false, right: false };

  function resize() {
    var r = field.getBoundingClientRect();
    dpr = Math.min(window.devicePixelRatio || 1, 2);
    W = r.width; H = r.height;
    cv.width = Math.round(W * dpr); cv.height = Math.round(H * dpr);
    ctx.setTransform(dpr, 0, 0, dpr, 0, 0);
    player.w = Math.max(70, W * 0.24); player.y = H - 54;
    player.x = player.tx = Math.min(Math.max(player.x, player.w / 2), W - player.w / 2);
    stars = [];
    for (var i = 0; i < 40; i++) stars.push({ x: Math.random() * W, y: Math.random() * H, r: Math.random() * 1.1 + 0.3 });
  }
  addEventListener("resize", resize);

  function heartPath(x, y, s) {
    ctx.beginPath();
    ctx.moveTo(x, y + s * 0.9);
    ctx.bezierCurveTo(x - s * 1.3, y - s * 0.1, x - s * 0.7, y - s * 1.0, x, y - s * 0.35);
    ctx.bezierCurveTo(x + s * 0.7, y - s * 1.0, x + s * 1.3, y - s * 0.1, x, y + s * 0.9);
    ctx.closePath();
  }
  function cloudPath(x, y, s) {
    ctx.beginPath();
    ctx.arc(x - s * 0.55, y + s * 0.1, s * 0.5, 0, 6.283);
    ctx.arc(x, y - s * 0.2, s * 0.65, 0, 6.283);
    ctx.arc(x + s * 0.6, y + s * 0.1, s * 0.5, 0, 6.283);
    ctx.rect(x - s * 0.55, y + s * 0.1, s * 1.15, s * 0.5);
  }

  function setHud() {
    var h = "", done = caught >= GOAL ? NAME.length : caught % NAME.length;
    var rnd = Math.min(ROUNDS, Math.floor(caught / NAME.length) + 1);
    for (var n = 0; n < NAME.length; n++) h += '<span style="opacity:' + (n < done ? 1 : 0.3) + ';color:' + (n < done ? "#ffd29a" : "#f6eef7") + '">' + NAME[n].toUpperCase() + "</span>";
    h += '<small style="font-family:var(--font-body);font-size:0.75rem;letter-spacing:0;opacity:0.7;margin-left:0.6rem">' + rnd + "/" + ROUNDS + "</small>";
    scoreEl.innerHTML = h;
    scoreEl.setAttribute("aria-label", "Round " + rnd + " of " + ROUNDS + ", " + done + " of " + NAME.length + " letters of " + NAME);
    var s = ""; for (var i = 0; i < LIVES; i++) s += i < lives ? "♥" : "♡";
    livesEl.textContent = s;
    livesEl.setAttribute("aria-label", lives + " lives left");
  }
  function showNote(text, ms) {
    noteEl.textContent = text; noteEl.classList.add("show"); noteT = ms / 1000;
  }
  var oList = document.getElementById("o-list"), winTimers = [];
  function clearWin() { winTimers.forEach(clearTimeout); winTimers = []; }
  function showOverlay(title, text, btn) {
    clearWin(); oList.hidden = true; oBtn.hidden = false;
    oTitle.textContent = title; oText.textContent = text; oBtn.textContent = btn;
    overlay.hidden = false; oBtn.focus({ preventScroll: true });
  }
  function showWin() {
    showOverlay("That's you, " + NAME, "Read it slowly. Every letter is true.", "Play again");
    var lines = [
      ["Soft place to land", "You're where I want to land at the end of every long day."],
      ["Every little thing", "I treasure every little thing about you, even the quiet ones."],
      ["Never taken for granted", "I'll never treat your love like something I'm owed."],
      ["Unlike anyone", "There is no one else like you, and I wouldn't want there to be."],
      ["Understanding", "I want to understand you better, and I'm listening now."],
      ["Us", "I still believe in us, and I'll take care of it, and of you."],
      ["Until the last star goes out", "I'm choosing you. Still sorry. Still yours."]
    ];
    var STEP = 3400, FIRST = 1500;
    oList.innerHTML = ""; oList.hidden = false; oBtn.hidden = true;
    lines.forEach(function (pair, i) {
      var li = document.createElement("li");
      var word = document.createElement("p"); word.className = "word";
      var big = document.createElement("span"); big.className = "big"; big.textContent = pair[0].charAt(0);
      word.appendChild(big); word.appendChild(document.createTextNode(pair[0].slice(1)));
      var line = document.createElement("p"); line.className = "line"; line.textContent = pair[1];
      li.appendChild(word); li.appendChild(line); oList.appendChild(li);
      winTimers.push(setTimeout(function () { li.classList.add("show"); li.scrollIntoView({ block: "nearest", behavior: "smooth" }); }, FIRST + i * STEP));
    });
    winTimers.push(setTimeout(function () {
      oText.textContent = "Thank you for playing with me, babe.";
      oBtn.hidden = false; oBtn.scrollIntoView({ block: "nearest", behavior: "smooth" });
    }, FIRST + lines.length * STEP));
  }

  function start() {
    caught = 0; lives = LIVES; items = []; sparks = []; spawnT = 0.4; noteT = 0; flash = 0;
    noteEl.classList.remove("show");
    player.x = player.tx = W / 2;
    clearWin(); state = "play"; overlay.hidden = true; setHud();
    last = performance.now();
  }
  oBtn.addEventListener("click", start);

  function spawn() {
    var cloudChance = Math.min(0.34, 0.2 + caught * 0.012);
    var isCloud = Math.random() < cloudChance;
    var r = isCloud ? 22 : 19 + Math.random() * 4;
    items.push({
      type: isCloud ? "cloud" : "heart", r: r,
      x: r + Math.random() * (W - r * 2), y: -r * 2,
      vy: (H * 0.07) + Math.random() * (H * 0.03) + caught * (H * 0.0015), ph: Math.random() * 6.28
    });
  }
  function burst(x, y, color) {
    for (var i = 0; i < 10; i++) sparks.push({ x: x, y: y, vx: (Math.random() - 0.5) * 220, vy: -Math.random() * 180 - 30, life: 0.6, c: color });
  }

  function update(dt) {
    var spd = 520;
    if (keys.left) player.tx -= spd * dt;
    if (keys.right) player.tx += spd * dt;
    var half = player.w / 2;
    player.tx = Math.min(Math.max(player.tx, half), W - half);
    player.x += (player.tx - player.x) * Math.min(1, dt * 16);

    spawnT -= dt;
    if (spawnT <= 0) { spawn(); spawnT = Math.max(1.2, 1.8 - caught * 0.05); }

    for (var i = items.length - 1; i >= 0; i--) {
      var it = items[i];
      it.y += it.vy * dt; it.ph += dt * 3;
      var hit = it.y + it.r * 0.5 >= player.y && it.y - it.r <= player.y + player.h && Math.abs(it.x - player.x) < half + it.r * 0.4;
      if (hit) {
        items.splice(i, 1);
        if (it.type === "heart") {
          caught++; burst(it.x, it.y, "#ff8fab");
          showNote(notes[(caught - 1) % notes.length], 2300);
        } else {
          lives--; flash = 0.35; burst(it.x, it.y, "#b8a1ff");
          showNote("Bad-day cloud. Shake it off.", 1600);
        }
        setHud();
        if (caught >= GOAL) { state = "win"; showWin(); return; }
        if (lives <= 0) { state = "lose"; showOverlay("Rough day. It happens.", "Shake it off and try again. I'll be right here.", "Try again"); return; }
      } else if (it.y > H + it.r * 2) {
        items.splice(i, 1);
      }
    }
    for (var j = sparks.length - 1; j >= 0; j--) {
      var s = sparks[j]; s.life -= dt; s.x += s.vx * dt; s.y += s.vy * dt; s.vy += 500 * dt;
      if (s.life <= 0) sparks.splice(j, 1);
    }
    if (noteT > 0) { noteT -= dt; if (noteT <= 0) noteEl.classList.remove("show"); }
    if (flash > 0) flash -= dt;
  }

  function draw() {
    ctx.clearRect(0, 0, W, H);
    ctx.fillStyle = "#f6eef7";
    for (var i = 0; i < stars.length; i++) { ctx.globalAlpha = 0.45; ctx.beginPath(); ctx.arc(stars[i].x, stars[i].y, stars[i].r, 0, 6.283); ctx.fill(); }
    ctx.globalAlpha = 1;

    for (var k = 0; k < items.length; k++) {
      var it = items[k];
      if (it.type === "heart") {
        var pulse = 1 + Math.sin(it.ph) * 0.06;
        ctx.shadowColor = "#ff8fab"; ctx.shadowBlur = 14; ctx.fillStyle = "#ff8fab";
        heartPath(it.x, it.y, it.r * pulse); ctx.fill(); ctx.shadowBlur = 0;
        ctx.fillStyle = "#2a0f1c"; ctx.font = "700 " + Math.round(it.r * 1.05) + "px Figtree, system-ui, sans-serif";
        ctx.textAlign = "center"; ctx.textBaseline = "middle";
        ctx.fillText(NAME[caught % NAME.length].toUpperCase(), it.x, it.y + it.r * 0.05);
      } else {
        ctx.fillStyle = "#6d5f8f"; cloudPath(it.x, it.y, it.r); ctx.fill();
        ctx.fillStyle = "#f6eef7"; ctx.beginPath(); ctx.arc(it.x - it.r * 0.25, it.y, 2, 0, 6.283); ctx.arc(it.x + it.r * 0.25, it.y, 2, 0, 6.283); ctx.fill();
      }
    }
    for (var m = 0; m < sparks.length; m++) {
      var sp = sparks[m]; ctx.globalAlpha = Math.max(0, sp.life / 0.6); ctx.fillStyle = sp.c;
      ctx.beginPath(); ctx.arc(sp.x, sp.y, 3, 0, 6.283); ctx.fill();
    }
    ctx.globalAlpha = 1;

    /* bowl */
    ctx.fillStyle = flash > 0 ? "#b8a1ff" : "#ffd29a";
    ctx.beginPath(); ctx.arc(player.x, player.y, player.w / 2, 0, Math.PI); ctx.closePath(); ctx.fill();
    ctx.fillStyle = "#fff3df"; ctx.fillRect(player.x - player.w / 2, player.y - 3, player.w, 4);
  }

  function frame(t) {
    var dt = Math.min(0.05, (t - last) / 1000); last = t;
    if (state === "play") update(dt);
    draw();
    requestAnimationFrame(frame);
  }

  /* Input */
  function setTarget(e) { var r = cv.getBoundingClientRect(); player.tx = e.clientX - r.left; }
  cv.addEventListener("pointerdown", function (e) { setTarget(e); try { cv.setPointerCapture(e.pointerId); } catch (x) {} });
  cv.addEventListener("pointermove", setTarget);
  addEventListener("keydown", function (e) {
    if (e.key === "ArrowLeft" || e.key === "a") { keys.left = true; e.preventDefault(); }
    if (e.key === "ArrowRight" || e.key === "d") { keys.right = true; e.preventDefault(); }
  });
  addEventListener("keyup", function (e) {
    if (e.key === "ArrowLeft" || e.key === "a") keys.left = false;
    if (e.key === "ArrowRight" || e.key === "d") keys.right = false;
  });

  resize(); setHud();
  last = performance.now(); requestAnimationFrame(frame);
})();
</script>
