<!DOCTYPE html>
<html lang="cs">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Pro tebe ❤</title>
<link href="https://fonts.googleapis.com/css2?family=VT323&display=swap" rel="stylesheet">
<style>
  html, body { margin:0; height:100%; overflow:hidden; background:#000; color:#ffd6e6; font-family:'VT323', monospace; }
  canvas { position:fixed; inset:0; width:100%; height:100%; }
  #tlacitko { position:fixed; left:50%; bottom:8%; transform:translateX(-50%); font:1.6rem 'VT323', monospace;
    color:#fff; background:#000; border:2px solid #ff2e74; border-radius:4px; padding:.5em 1.4em; cursor:pointer; white-space:nowrap;
    box-shadow:0 0 20px #ff2e74; opacity:0; pointer-events:none; transition:opacity 1s; }
  #tlacitko.videt { opacity:1; pointer-events:auto; }
  #basen { position:fixed; inset:0; overflow-y:auto; text-align:center; padding:12vh 20px 30vh; box-sizing:border-box;
    font-size:clamp(1.4rem, 5vw, 2.2rem); line-height:1.6; display:none; }
  #basen p { margin:0; min-height:1em; opacity:0; filter:blur(5px); transform:translateY(12px);
    transition:opacity 1.1s ease, filter 1.1s ease, transform 1.1s cubic-bezier(.2,.7,.2,1);
    text-shadow:0 0 10px #ff2e74, 0 0 4px #000; will-change:opacity, transform, filter; }
  #basen p.videt { opacity:1; filter:blur(0); transform:translateY(0); }
</style>
</head>
<body>

<!-- ✏️ SEM VLOŽ SVOU BÁSNIČKU. Prázdný řádek = mezera mezi slokami. -->
<script type="text/plain" id="text">
Můj malý kaštánek

Venku tiše padá sníh,
já mám pořád úsměv na tvářích svých.
Vánoce jsou plné kouzel a přání,
já mám však jedno, co se nikdy nezmění.

Můj malý kaštánku, ty moje štěstí,
s tebou mě baví úplně všechno na světě.
I když mě občas dosti šikanuješ,
stejně mě každý den rozesměješ.

Vzpomínáš na stromeček v hasičárně,
jak jsme tam spolu stáli krásně?
A potom v klubovně, to byla jízda,
když Avatar byl jen naše záminka.

A Hugo, ten je tvoje velká láska,
skoro jako já, jen trochu jiná sázka.
Když ho máš u sebe, jsi spokojená,
a já jsem rád, že jsi moje milovaná.

Na lyžích jsem se pěkně rozštípal,
a málem jsem tam vlastní život vzdal.
A sněhuláka z malého dítěte jsem udělal,
na takové Vánoce bych nikdy nezapomínal.

I když se někdy smějeme až moc,
jsi moje slunečnice i v nejtemnější noc.
Jsi moje radost, můj nejhezčí sen,
a já tě chci milovat každý den.

Nechci pod stromečkem žádné velké dary,
stačí mi tvůj úsměv a ty krásné oči.
Protože ze všeho, co mi život mohl dát,
jsem nejšťastnější, že tě můžu milovat.

Tak krásné Vánoce, můj kaštánku malý,
doufám, že spolu budeme ještě dlouhou chvíli.
A jestli mám jedno přání pod stromeček mít,
tak je to jediné – s tebou dál šťastně žít. ❤️
</script>

<canvas id="c"></canvas>
<div id="basen"></div>
<button id="tlacitko">Klikni 🌰</button>

<script>
const c = document.getElementById('c'), x = c.getContext('2d');
const btn = document.getElementById('tlacitko'), basen = document.getElementById('basen');
const znaky = 'ABCDEFGHIJKLMNOPQRSTUVWXYZ0123456789';
const barvy = ['#ff0033','#ff1f5a','#ff4d88','#ff7ab0','#ffb3c9','#c77dff','#ff9e5e'];
const nahodne = a => a[Math.random() * a.length | 0];
let W, H, S, castice = [], jiskry = [], cteme = false, alfa = 1;
const start = performance.now();

function velikost() {
  const d = window.devicePixelRatio || 1;
  W = innerWidth; H = innerHeight;
  c.width = W * d; c.height = H * d;
  x.setTransform(d, 0, 0, d, 0, 0);
  S = Math.min(W, H) / 38;
}
velikost(); addEventListener('resize', velikost);

// částice srdce: část tvoří obrys, zbytek výplň
for (let i = 0; i < 3500; i++) {
  const t = Math.random() * Math.PI * 2;
  const r = i < 1100 ? 1 : Math.sqrt(Math.random());
  const u = Math.random() * Math.PI * 2, uh = Math.random() * Math.PI * 2, ds = Math.sqrt(Math.random()) * 2.2;
  castice.push({
    t, r, u, nx: Math.cos(uh) * ds, ny: Math.sin(uh) * ds,
    hx: 16 * Math.sin(t) ** 3 * r,
    hy: -(13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t)) * r,
    ox: (Math.random() - .5) * 90, oy: (Math.random() - .5) * 90,
    z: nahodne(znaky), b: nahodne(barvy), zpozdeni: Math.random() * 2
  });
}
// tvar písmen H+E: nakreslí se do skrytého plátna a z jeho bodů vzniknou znaky
const sablona = document.createElement('canvas'); sablona.width = sablona.height = 340;
const sx2 = sablona.getContext('2d', {willReadFrequently: true});
sx2.font = 'bold 110px Arial, sans-serif'; sx2.textAlign = 'center'; sx2.textBaseline = 'middle';
sx2.fillText('H+E', 170, 170);
const body = sx2.getImageData(0, 0, 340, 340).data;
const napis = [];
for (let py = 0; py < 340; py += 5)
  for (let px = 0; px < 340; px += 5)
    if (body[(py * 340 + px) * 4 + 3] > 128)
      napis.push({hx: (px - 170) / 10, hy: (py - 170) / 10, ox: (Math.random() - .5) * 90, oy: (Math.random() - .5) * 90,
        z: nahodne(znaky), zpozdeni: Math.random() * 2});
// okolí písmen, kde se srdce ztlumí, aby byl nápis čitelný
sx2.lineWidth = 16; sx2.lineJoin = 'round'; sx2.strokeText('H+E', 170, 170);
const okoli = sx2.getImageData(0, 0, 340, 340).data;
const jeUNapisu = (hx, hy) => {
  const px = Math.round(hx * 10 + 170), py = Math.round(hy * 10 + 170);
  return px >= 0 && px < 340 && py >= 0 && py < 340 && okoli[(py * 340 + px) * 4 + 3] > 100;
};

napis.forEach((n, i) => castice[1100 + i].cil = n);
const plynule = v => { v = Math.min(1, Math.max(0, v)); return v * v * (3 - 2 * v); };

const dest = Array.from({length: 220}, () => ({x: Math.random(), y: Math.random(), v: .1 + Math.random() * .3}));

let pred = start;
function kresli(ted) {
  const cas = (ted - start) / 1000, dt = Math.min((ted - pred) / 1000, .05); pred = ted;
  x.clearRect(0, 0, W, H);

  x.font = '15px monospace'; x.textAlign = 'center';
  for (const d of dest) {
    d.y += d.v * dt;
    if (d.y * H > H + 300) { d.y = -Math.random() * .5; d.x = Math.random(); }
    for (let i = 0; i < 16; i++) {
      x.fillStyle = i ? `rgba(255,46,140,${(1 - i / 16) * (cteme ? .25 : .5)})` : '#ffe3ef';
      const n = (Math.floor(d.y * H / 18) - i) * 7 + Math.floor(d.x * 999) + Math.floor(cas * 3 + i) % 3;
      x.fillText(znaky[Math.abs(n) % znaky.length], d.x * W, d.y * H - i * 18);
    }
  }

  alfa += ((cteme ? .18 : 1) - alfa) * .03;
  // 0 = srdce, 1 = nekonečno; chvíli drží tvar a pak se plynule přelije
  // cyklus 18 s: H+E se složí a rozloží, pak nekonečno a zpět
  const faze = cas % 18;
  const m = plynule((faze - 11) / 2) - plynule((faze - 16) / 2);
  const q = plynule((faze - 3) / 2) - plynule((faze - 8.5) / 2);
  const tluk = 1 + .07 * Math.pow(Math.max(0, Math.sin(cas * 4)), 6);
  x.globalAlpha = alfa;
  x.font = `bold ${S * .6}px monospace`;
  x.textAlign = 'center'; x.textBaseline = 'middle';
  for (const p of castice) {
    let k = Math.min(1, Math.max(0, (cas - p.zpozdeni) / 2.5));
    k = 1 - Math.pow(1 - k, 3);
    if (Math.random() < .004) p.z = nahodne(znaky);
    const t = p.t + cas * .12, u = p.u + cas * .25;   // znaky tečou po tvaru
    const sx = 16 * Math.sin(t) ** 3 * p.r;
    const sy = -(13 * Math.cos(t) - 5 * Math.cos(2*t) - 2 * Math.cos(3*t) - Math.cos(4*t)) * p.r;
    const jm = 1 + Math.sin(u) ** 2;
    const ix = 18 * Math.cos(u) / jm + p.nx, iy = 22 * Math.sin(u) * Math.cos(u) / jm + p.ny;
    const hx = sx + (ix - sx) * m, hy = sy + (iy - sy) * m;
    const px = p.ox + (hx - p.ox) * k, py = p.oy + (hy - p.oy) * k;
    // přelévání barev
    const vlna = Math.floor((px + py) * .15 - cas * 2.5);
    x.fillStyle = barvy[((vlna % barvy.length) + barvy.length) % barvy.length];
    // vlnění, pohupování do stran a občasné "3D" natočení
    const vlnaX = Math.sin(cas * 2.2 + py * .35) * .9 * k;
    const vlnaY = Math.sin(cas * 1.7 + px * .3) * .7 * k;
    const natoceni = 1 - .25 * k * Math.max(0, Math.sin(cas * .5)) ** 2;
    const uhel = Math.sin(cas * .8) * .08 * k;
    const dx = (px + vlnaX) * natoceni, dy = py + vlnaY;
    let cx = dx, cy = dy;
    x.globalAlpha = alfa;
    if (p.cil) {   // tento znak cestuje ze srdce do nápisu a zpět
      cx += (p.cil.hx - dx) * q;
      cy += (p.cil.hy - dy) * q;
      if (q > .5) x.fillStyle = '#fff';
    } else if (jeUNapisu(dx, dy)) x.globalAlpha = alfa * (1 - .92 * q);
    x.fillText(p.z,
      W/2 + (cx * Math.cos(uhel) - cy * Math.sin(uhel)) * S * tluk,
      H*.45 + (cx * Math.sin(uhel) + cy * Math.cos(uhel)) * S * tluk);
  }

  for (const j of jiskry) {
    j.x += j.vx * dt; j.y += j.vy * dt; j.vy += 60 * dt; j.zivot -= dt * .7;
    x.globalAlpha = Math.max(0, j.zivot);
    x.fillStyle = j.b; x.fillText('❤', j.x, j.y);
  }
  jiskry = jiskry.filter(j => j.zivot > 0);
  x.globalAlpha = 1;
  requestAnimationFrame(kresli);
}
requestAnimationFrame(kresli);

// po kliknutí kamkoliv vyletí srdíčka
function vybuch(px, py, n) {
  for (let i = 0; i < n; i++)
    jiskry.push({x: px, y: py, vx: (Math.random() - .5) * 300, vy: (Math.random() - .7) * 300, zivot: 1, b: nahodne(barvy)});
}
addEventListener('pointerdown', e => vybuch(e.clientX, e.clientY, 12));

setTimeout(() => btn.classList.add('videt'), 5000);

btn.onclick = () => {
  cteme = true;
  btn.classList.remove('videt');
  vybuch(W/2, H*.45, 80);
  basen.style.display = 'block';
  const radky = document.getElementById('text').textContent.trim().split('\n');
  radky.forEach((radek, i) => {
    const p = document.createElement('p');
    basen.appendChild(p);
    setTimeout(() => {
      p.classList.add('videt');
      const cil = [...radek.trim()];
      let krok = 0;
      p.textContent = '';
      const casovac = setInterval(() => {
        krok = Math.min(krok + 1, cil.length);
        p.textContent = cil.slice(0, krok).join('');
        if (krok >= cil.length) clearInterval(casovac);
      }, 42);
      if (p.offsetTop > basen.scrollTop + H * .7)
        basen.scrollTo({top: p.offsetTop - H * .6, behavior: 'smooth'});
      vybuch(Math.random() * W, p.getBoundingClientRect().top, 3);
    }, 1200 + i * 1800);
  });
};
</script>
</body>
</html>
