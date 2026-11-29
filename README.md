## ChangeLens status page

Save the block below as `changelens-status.html` (any folder), fill in the two VM names and
addresses at the top of the `<script>` section, then open it in Chrome or Edge. Click
**Sound** and **Desktop alerts** once, and pin the tab.

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>ChangeLens status</title>
<link id="fav" rel="icon" href="data:,">
<style>
  :root{
    --bg:#f4f6fb; --panel:#ffffff; --line:#e3e8f2; --text:#1b2540; --muted:#66728f; --soft:#f6f8fc;
    --navy:#1d2c5e; --accent:#0f8f86;
    --up:#16a34a; --up-bg:#e9f8ef; --up-line:#b6e5c6;
    --down:#dc2626; --down-bg:#fdecec; --down-line:#f5b5b5;
    --wait:#d48806; --wait-bg:#fff6e5;
  }
  *{box-sizing:border-box}
  body{margin:0;min-height:100vh;background:var(--bg);color:var(--text);
       font:15px/1.5 "Segoe UI",-apple-system,BlinkMacSystemFont,Roboto,Helvetica,Arial,sans-serif}
  .top{background:var(--navy);color:#fff}
  .top .in{max-width:1040px;margin:0 auto;padding:18px 24px;display:flex;align-items:center;justify-content:space-between;gap:16px;flex-wrap:wrap}
  .brand{display:flex;align-items:center;gap:12px}
  .logo{width:34px;height:34px;border-radius:10px;background:#5eead4;display:grid;place-items:center}
  .logo svg{width:20px;height:20px}
  h1{font-size:19px;margin:0;font-weight:600}
  .sub{color:#b9c3e0;font-size:13px}
  .controls{display:flex;gap:8px;flex-wrap:wrap}
  button{background:rgba(255,255,255,.1);color:#fff;border:1px solid rgba(255,255,255,.25);border-radius:10px;
         padding:8px 14px;font:inherit;font-size:13px;cursor:pointer}
  button:hover{background:rgba(255,255,255,.18)}
  button.on{background:#5eead4;color:var(--navy);border-color:#5eead4;font-weight:600}
  .wrap{max-width:1040px;margin:0 auto;padding:24px 24px 40px}

  .banner{border-radius:16px;padding:18px 22px;display:flex;align-items:center;gap:16px;
          border:1px solid var(--line);background:var(--panel);margin-bottom:20px;transition:background .4s,border-color .4s}
  .banner .big{font-size:21px;font-weight:600}
  .banner .hint{color:var(--muted);font-size:14px}
  .banner.ok{background:var(--up-bg);border-color:var(--up-line)}
  .banner.bad{background:var(--down-bg);border-color:var(--down-line);animation:pulse 1.6s ease-in-out infinite}
  .banner.bad .big{color:var(--down)}
  @keyframes pulse{0%,100%{box-shadow:0 0 0 0 rgba(220,38,38,0)}50%{box-shadow:0 0 0 8px rgba(220,38,38,.10)}}
  .orb{width:16px;height:16px;border-radius:50%;flex:none;background:var(--wait);box-shadow:0 0 0 5px var(--wait-bg)}
  .ok .orb{background:var(--up);box-shadow:0 0 0 5px #cdeedb}
  .bad .orb{background:var(--down);box-shadow:0 0 0 5px #f8cccc}

  .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(320px,1fr));gap:18px}
  .card{background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:20px 22px;position:relative;overflow:hidden;
        box-shadow:0 1px 2px rgba(27,37,64,.04)}
  .card::before{content:"";position:absolute;inset:0 0 auto 0;height:4px;background:var(--wait)}
  .card.up::before{background:var(--up)} .card.down::before{background:var(--down)}
  .card.down{border-color:var(--down-line)}
  .row{display:flex;align-items:center;justify-content:space-between;gap:10px}
  .name{font-size:17px;font-weight:600}
  .url{color:var(--muted);font-size:12px;word-break:break-all}
  .pill{font-size:12px;font-weight:600;padding:4px 12px;border-radius:999px;background:var(--wait-bg);color:var(--wait);white-space:nowrap}
  .up .pill{background:var(--up-bg);color:var(--up)} .down .pill{background:var(--down-bg);color:var(--down)}
  .stats{display:grid;grid-template-columns:repeat(3,1fr);gap:10px;margin:18px 0 14px}
  .stat{background:var(--soft);border-radius:12px;padding:10px 12px}
  .stat b{display:block;font-size:20px;font-weight:600}
  .stat span{color:var(--muted);font-size:12px}
  .spark{display:flex;align-items:flex-end;gap:2px;height:38px;background:var(--soft);border-radius:8px;padding:4px}
  .spark i{flex:0 0 calc(100% / 60 - 2px);border-radius:2px;background:#d8deea}
  .spark i.u{background:var(--up)} .spark i.d{background:var(--down);height:100%!important}
  .foot{display:flex;justify-content:space-between;align-items:center;margin-top:12px;color:var(--muted);font-size:12px}
  .foot a{color:var(--accent);text-decoration:none;font-weight:600}
  .action{margin-top:12px;padding:10px 12px;border-radius:10px;background:var(--down-bg);color:#8f1d1d;font-size:13px;display:none}
  .down .action{display:block}

  .log{margin-top:22px;background:var(--panel);border:1px solid var(--line);border-radius:18px;padding:16px 22px}
  .log h2{font-size:12px;margin:0 0 8px;color:var(--muted);font-weight:600;text-transform:uppercase;letter-spacing:.8px}
  .log ul{list-style:none;margin:0;padding:0;max-height:220px;overflow:auto}
  .log li{padding:7px 0;border-top:1px solid var(--line);font-size:13px;display:flex;gap:12px}
  .log li:first-child{border-top:0}
  .log time{color:var(--muted);min-width:160px}
  .dot{width:8px;height:8px;border-radius:50%;margin-top:6px;flex:none}
  .empty{color:var(--muted);font-size:13px}
  .note{color:var(--muted);font-size:12px;margin-top:18px;text-align:center}

  .overlay{position:fixed;inset:0;background:rgba(27,37,64,.45);display:none;align-items:center;justify-content:center;z-index:10;padding:20px}
  .overlay.show{display:flex}
  .modal{background:#fff;border-radius:18px;max-width:460px;width:100%;padding:26px 28px;border-top:6px solid var(--down);
         box-shadow:0 20px 50px rgba(27,37,64,.25)}
  .modal h3{margin:0 0 6px;font-size:20px;color:var(--down)}
  .modal p{margin:0 0 18px;color:var(--text)}
  .modal button{background:var(--navy);border-color:var(--navy);color:#fff;padding:10px 18px;font-size:14px}
</style>
</head>
<body>
<div class="top"><div class="in">
  <div class="brand">
    <div class="logo"><svg viewBox="0 0 24 24" fill="none" stroke="#1d2c5e" stroke-width="2.6" stroke-linecap="round"><circle cx="10.5" cy="10.5" r="6"/><path d="M15 15l5 5"/></svg></div>
    <div><h1>ChangeLens status</h1><div class="sub" id="sub">Checking every 60 s</div></div>
  </div>
  <div class="controls">
    <button id="btnCheck">Check now</button>
    <button id="btnSound">Sound: off</button>
    <button id="btnNotify">Desktop alerts: off</button>
  </div>
</div></div>

<div class="wrap">
  <div class="banner" id="banner" role="status" aria-live="polite">
    <div class="orb"></div>
    <div><div class="big" id="bannerBig">Checking both instances…</div><div class="hint" id="bannerHint">First results in a few seconds.</div></div>
  </div>

  <div class="grid" id="grid"></div>

  <div class="log">
    <h2>Status changes</h2>
    <ul id="log"><li class="empty">No changes yet.</li></ul>
  </div>
  <div class="note" id="note">Keep this tab open (pin it). An instance is marked down after two failed checks in a row.</div>
</div>

<div class="overlay" id="overlay" role="alertdialog" aria-modal="true" aria-labelledby="mTitle">
  <div class="modal">
    <h3 id="mTitle">Instance down</h3>
    <p id="mText"></p>
    <button id="btnAck">Got it</button>
  </div>
</div>

<script>
/* ===== Fill in the two VM names and addresses ===== */
const INSTANCES = [
  { name: "Name1", url: "http://<vm1-host>:8765/" },
  { name: "Name2", url: "http://<vm2-host>:8765/" }
];
const CHECK_EVERY_SECONDS = 60;   /* how often to check */
const TIMEOUT_SECONDS     = 10;   /* no answer within this time = failed check */
const FAILS_BEFORE_DOWN   = 2;    /* failed checks in a row before "down" */
const REPEAT_ALARM_MIN    = 5;    /* repeat the alarm every N minutes until "Got it" (0 = never) */
const HISTORY             = 60;   /* checks shown in the bar strip */
/* ================================================== */

const label = (i) => `Instance - ${i + 1} (${INSTANCES[i].name})`;
const state = INSTANCES.map(() => ({ status: "wait", fails: 0, ms: null, checks: 0, ups: 0,
                                     since: Date.now(), last: null, hist: [] }));
let soundOn = false, notifyOn = false, audio = null, acked = true, lastAlarm = 0, blink = null;
const isMac = /Mac/i.test(navigator.platform || navigator.userAgent);

/* ---------- cards ---------- */
const grid = document.getElementById("grid");
INSTANCES.forEach((inst, i) => {
  grid.insertAdjacentHTML("beforeend", `
  <section class="card" id="c${i}" aria-label="${label(i)}">
    <div class="row"><div class="name">${label(i)}</div><div class="pill" id="p${i}">Checking</div></div>
    <div class="url">${inst.url}</div>
    <div class="stats">
      <div class="stat"><b id="ms${i}">–</b><span>Response</span></div>
      <div class="stat"><b id="up${i}">–</b><span>Up since page opened</span></div>
      <div class="stat"><b id="for${i}">–</b><span id="forL${i}">In this state</span></div>
    </div>
    <div class="spark" id="s${i}" title="Last ${HISTORY} checks"></div>
    <div class="action">Not responding: anyone using this address can't reach ChangeLens. Sign in to this VM and start the ChangeLens application.</div>
    <div class="foot"><span id="t${i}">Not checked yet</span><a href="${inst.url}" target="_blank" rel="noopener">Open ↗</a></div>
  </section>`);
});

/* ---------- checking ---------- */
async function probe(url) {
  const ctrl = new AbortController();
  const timer = setTimeout(() => ctrl.abort(), TIMEOUT_SECONDS * 1000);
  const t0 = performance.now();
  try {
    const sep = url.includes("?") ? "&" : "?";
    await fetch(url + sep + "_=" + Date.now(), { mode: "no-cors", cache: "no-store", signal: ctrl.signal });
    return { ok: true, ms: Math.round(performance.now() - t0) };
  } catch (e) {
    return { ok: false, ms: null };
  } finally { clearTimeout(timer); }
}

async function checkAll() {
  const results = await Promise.all(INSTANCES.map((x) => probe(x.url)));
  results.forEach((r, i) => apply(i, r));
  render();
  repeatAlarm();
}

function apply(i, r) {
  const s = state[i];
  s.checks++; s.last = Date.now(); s.ms = r.ms;
  s.hist.push(r.ok ? { ok: true, ms: r.ms } : { ok: false });
  if (s.hist.length > HISTORY) s.hist.shift();
  let next = s.status;
  if (r.ok) { s.ups++; s.fails = 0; next = "up"; }
  else { s.fails++; if (s.fails >= FAILS_BEFORE_DOWN) next = "down"; }
  if (next !== s.status) {
    const prev = s.status; s.status = next; s.since = Date.now();
    if (prev !== "wait" || next === "down") announce(i, next);
  }
}

/* ---------- rendering ---------- */
function fmtDur(ms) {
  const m = Math.floor(ms / 60000);
  if (m < 1) return "<1 min";
  if (m < 60) return m + " min";
  const h = Math.floor(m / 60); return h + " h " + (m % 60) + " m";
}
function downNames() { return state.map((s, i) => s.status === "down" ? label(i) : null).filter(Boolean); }

function render() {
  let up = 0, down = 0;
  state.forEach((s, i) => {
    document.getElementById("c" + i).className = "card " + (s.status === "up" ? "up" : s.status === "down" ? "down" : "");
    document.getElementById("p" + i).textContent =
      s.status === "up" ? "Running" : s.status === "down" ? "Down" : (s.fails ? "Retrying" : "Checking");
    document.getElementById("ms" + i).textContent = s.ms != null ? s.ms + " ms" : "–";
    document.getElementById("up" + i).textContent = s.checks ? Math.round((s.ups / s.checks) * 100) + "%" : "–";
    document.getElementById("for" + i).textContent = s.status === "wait" ? "–" : fmtDur(Date.now() - s.since);
    document.getElementById("forL" + i).textContent = s.status === "down" ? "Down for" : "Running for";
    document.getElementById("t" + i).textContent = s.last ? "Last checked " + new Date(s.last).toLocaleTimeString() : "Not checked yet";
    const maxMs = Math.max(200, ...s.hist.filter(h => h.ok).map(h => h.ms));
    document.getElementById("s" + i).innerHTML = s.hist.map(h =>
      h.ok ? `<i class="u" style="height:${Math.max(45, Math.round((h.ms / maxMs) * 100))}%"></i>` : `<i class="d"></i>`).join("");
    if (s.status === "up") up++; if (s.status === "down") down++;
  });

  const banner = document.getElementById("banner"), big = document.getElementById("bannerBig"), hint = document.getElementById("bannerHint");
  const n = INSTANCES.length;
  if (down) {
    banner.className = "banner bad";
    big.textContent = down === n ? "Both instances are down" : downNames()[0] + " is down";
    hint.textContent = down === n ? "Nobody can reach ChangeLens on either instance. Sign in to each VM and start the ChangeLens application."
                                  : "Anyone using this instance can't reach ChangeLens. Sign in to this VM and start the ChangeLens application.";
  } else if (up === n) {
    banner.className = "banner ok"; big.textContent = "All instances running"; hint.textContent = `${n} of ${n} responding`;
  } else { banner.className = "banner"; big.textContent = "Checking both instances…"; hint.textContent = "First results in a few seconds."; }

  setTitle(down ? `⚠ ${down} down` : up === n ? `● ${up}/${n} up` : "…");
  setFavicon(down ? "#dc2626" : up === n ? "#16a34a" : "#d48806");
  if (!down) { stopBlink(); hideOverlay(); acked = true; }
}

let baseTitle = "";
function setTitle(t) { baseTitle = t + " · ChangeLens status"; if (!blink) document.title = baseTitle; }
function startBlink() {
  if (blink) return; let on = false;
  blink = setInterval(() => { on = !on; document.title = on ? "🔴 ChangeLens DOWN" : baseTitle; }, 1000);
}
function stopBlink() { if (blink) { clearInterval(blink); blink = null; document.title = baseTitle; } }

function setFavicon(color) {
  const c = document.createElement("canvas"); c.width = c.height = 64;
  const g = c.getContext("2d"); g.fillStyle = color; g.beginPath(); g.arc(32, 32, 26, 0, Math.PI * 2); g.fill();
  document.getElementById("fav").href = c.toDataURL();
}

/* ---------- alerts: in-page, sound, desktop ---------- */
function announce(i, next) {
  const text = next === "down" ? `${label(i)} is down` : `${label(i)} is running again`;
  addLog(text, next === "down" ? "var(--down)" : "var(--up)");
  if (next === "down") {
    acked = false; lastAlarm = Date.now();
    showOverlay(); startBlink();
    if (soundOn) beep(true);
    desktop(text + ". Sign in to that VM and start the ChangeLens application.", true);
  } else {
    if (soundOn) beep(false);
    desktop(text + ".", false);
  }
}
function repeatAlarm() {
  if (acked || !REPEAT_ALARM_MIN || !downNames().length) return;
  if (Date.now() - lastAlarm >= REPEAT_ALARM_MIN * 60000) {
    lastAlarm = Date.now();
    if (soundOn) beep(true);
    desktop("Still down: " + downNames().join(", ") + ".", true);
  }
}
function showOverlay() {
  const names = downNames();
  document.getElementById("mTitle").textContent = names.length > 1 ? "Both instances are down" : names[0] + " is down";
  document.getElementById("mText").textContent =
    "Sign in to " + (names.length > 1 ? "each VM" : "that VM") + " and start the ChangeLens application.";
  document.getElementById("overlay").classList.add("show");
}
function hideOverlay() { document.getElementById("overlay").classList.remove("show"); }
function desktop(body, sticky) {
  if (!notifyOn || !("Notification" in window) || Notification.permission !== "granted") return;
  try {
    const n = new Notification("ChangeLens status", { body, requireInteraction: sticky, tag: "changelens-" + Date.now() });
    n.onclick = () => { window.focus(); n.close(); };
  } catch (e) {}
}
function addLog(text, color) {
  const ul = document.getElementById("log");
  const empty = ul.querySelector(".empty"); if (empty) empty.remove();
  ul.insertAdjacentHTML("afterbegin", `<li><span class="dot" style="background:${color}"></span><time>${new Date().toLocaleString()}</time><span>${text}</span></li>`);
  while (ul.children.length > 30) ul.lastElementChild.remove();
}
function beep(alarm) {
  try {
    audio = audio || new (window.AudioContext || window.webkitAudioContext)();
    if (audio.state === "suspended") audio.resume();
    const notes = alarm ? [880, 660, 880, 660, 880, 660] : [523, 784];
    notes.forEach((f, k) => {
      const o = audio.createOscillator(), v = audio.createGain();
      o.frequency.value = f; o.type = "sine"; o.connect(v); v.connect(audio.destination);
      const t = audio.currentTime + k * 0.22;
      v.gain.setValueAtTime(0.0001, t); v.gain.exponentialRampToValueAtTime(0.3, t + 0.02);
      v.gain.exponentialRampToValueAtTime(0.0001, t + 0.2); o.start(t); o.stop(t + 0.21);
    });
  } catch (e) {}
}

/* ---------- controls ---------- */
const btnNotify = document.getElementById("btnNotify"), note = document.getElementById("note");
document.getElementById("btnCheck").onclick = checkAll;
document.getElementById("btnAck").onclick = () => { acked = true; hideOverlay(); stopBlink(); };
document.getElementById("btnSound").onclick = (e) => {
  soundOn = !soundOn; e.target.textContent = "Sound: " + (soundOn ? "on" : "off"); e.target.classList.toggle("on", soundOn);
  if (soundOn) beep(false);
};
btnNotify.onclick = async () => {
  if (!("Notification" in window)) { btnNotify.textContent = "Desktop alerts: not supported"; return; }
  if (!notifyOn) {
    let p = Notification.permission;
    if (p === "default") p = await Notification.requestPermission();
    if (p !== "granted") {
      btnNotify.textContent = "Desktop alerts: blocked";
      note.textContent = "Desktop alerts are blocked by the browser. The red pop-up, tab title and sound still work. " +
        (isMac ? "To allow them: System Settings → Notifications → your browser → Allow, and allow notifications for this page in the browser."
               : "To allow them: Settings → System → Notifications → your browser → On, and allow notifications for this page in the browser.");
      return;
    }
  }
  notifyOn = !notifyOn; btnNotify.textContent = "Desktop alerts: " + (notifyOn ? "on" : "off"); btnNotify.classList.toggle("on", notifyOn);
  if (notifyOn) desktop("Desktop alerts are on. You'll be told here if an instance goes down.", false);
};
document.addEventListener("visibilitychange", () => { if (!document.hidden) checkAll(); });

document.getElementById("sub").textContent = `Checking every ${CHECK_EVERY_SECONDS} s`;
setFavicon("#d48806");
checkAll();
setInterval(checkAll, CHECK_EVERY_SECONDS * 1000);
setInterval(render, 30000);
</script>
</body>
</html>
```