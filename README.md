<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>غرفة نوم مودرن فاخرة</title>
<style>
  html,body{margin:0;height:100%;overflow:hidden;background:#000;font-family:Tahoma,sans-serif}
  #ui{position:absolute;top:12px;left:12px;display:flex;gap:8px;z-index:2;flex-wrap:wrap}
  #ui span,#ui button{background:rgba(10,12,16,.7);color:#e8e4da;border:1px solid rgba(185,138,60,.5);
    padding:8px 14px;border-radius:10px;font-size:13px;font-family:inherit}
  #ui button{cursor:pointer}
  #ui button:hover{background:rgba(185,138,60,.3)}
  #hint{position:absolute;left:50%;bottom:70px;transform:translateX(-50%);z-index:2;max-width:90%;
    background:rgba(10,12,16,.8);color:#e8e4da;border:1px solid rgba(185,138,60,.5);
    padding:8px 14px;border-radius:10px;font-size:13px;text-align:center;display:none}
  #exitBtn{position:absolute;top:12px;right:12px;z-index:5;display:none;background:rgba(10,12,16,.8);
    color:#fff;border:1px solid rgba(185,138,60,.7);padding:10px 16px;border-radius:10px;font-size:15px;font-family:inherit}
</style>
<script type="importmap">
{ "imports": {
  "three": "https://cdn.jsdelivr.net/npm/three@0.160.0/build/three.module.js",
  "three/addons/": "https://cdn.jsdelivr.net/npm/three@0.160.0/examples/jsm/"
} }
</script>
</head>
<body>
<div id="ui">
  <span>🖱️ اسحب للدوران • العجلة للتكبير</span>
  <button id="ledBtn">🌈 LED ملون</button>
  <button id="tvBtn">📺 اقفل التلفزيون</button>
  <button id="btnCardboard">📱 VR موبايل</button>
</div>
<div id="hint"></div>
<button id="exitBtn">✖ خروج</button>

<script type="module">
import * as THREE from 'three';
import { OrbitControls } from 'three/addons/controls/OrbitControls.js';
import { VRButton } from 'three/addons/webxr/VRButton.js';
import { XRControllerModelFactory } from 'three/addons/webxr/XRControllerModelFactory.js';
import { StereoEffect } from 'three/addons/effects/StereoEffect.js';

// نفس مظهر النسخة القديمة (r128)
THREE.ColorManagement.enabled = false;

// ===== الرندر والكاميرا =====
const renderer = new THREE.WebGLRenderer({ antialias: true });
renderer.useLegacyLights = true;
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.xr.enabled = true;
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x07080c);
scene.fog = new THREE.Fog(0x07080c, 14, 36);

const camera = new THREE.PerspectiveCamera(50, innerWidth / innerHeight, 0.1, 100);
camera.position.set(5.0, 2.4, 5.8);
// الكاميرا جوه rig عشان نقدر نحرك اللاعب في الـ VR
const rig = new THREE.Group();
rig.add(camera);
scene.add(rig);

const controls = new OrbitControls(camera, renderer.domElement);
controls.target.set(-0.6, 1.15, -1.3);
controls.enableDamping = true;
controls.minDistance = 2.5;
controls.maxDistance = 14;
controls.maxPolarAngle = Math.PI / 2 - 0.05;
controls.update();

// ===== بيئة الانعكاسات =====
const envScene = new THREE.Scene();
const envCanvas = document.createElement('canvas');
envCanvas.width = 4; envCanvas.height = 256;
const eg = envCanvas.getContext('2d');
const eGrad = eg.createLinearGradient(0, 0, 0, 256);
eGrad.addColorStop(0, '#31405f');
eGrad.addColorStop(0.5, '#151a26');
eGrad.addColorStop(1, '#05060a');
eg.fillStyle = eGrad;
eg.fillRect(0, 0, 4, 256);
const envTex = new THREE.CanvasTexture(envCanvas);
envTex.colorSpace = THREE.SRGBColorSpace;
envScene.add(new THREE.Mesh(
  new THREE.SphereGeometry(20, 32, 16),
  new THREE.MeshBasicMaterial({ map: envTex, side: THREE.BackSide })
));
const envWin = new THREE.Mesh(
  new THREE.PlaneGeometry(8, 6),
  new THREE.MeshBasicMaterial({ color: new THREE.Color(1.4, 1.7, 2.4) })
);
envWin.position.set(-8, 3, 0);
envWin.rotation.y = Math.PI / 2;
envScene.add(envWin);
const pmrem = new THREE.PMREMGenerator(renderer);
scene.environment = pmrem.fromScene(envScene, 0.04).texture;

// ===== أدوات مساعدة =====
function M(color, o = {}) {
  return new THREE.MeshStandardMaterial({
    color, roughness: o.r ?? 0.6, metalness: o.m ?? 0,
    map: o.map ?? null, emissive: o.e ?? 0x000000,
    emissiveIntensity: o.ei ?? 1, side: o.side ?? THREE.FrontSide,
    envMapIntensity: o.env ?? 0.7, transparent: o.tr ?? false, opacity: o.op ?? 1
  });
}
function add(geo, mat, x, y, z, parent = scene, o = {}) {
  const m = new THREE.Mesh(geo, mat);
  m.position.set(x, y, z);
  m.castShadow = !o.noCast;
  m.receiveShadow = true;
  parent.add(m);
  return m;
}
const box = (w, h, d, c, x, y, z, p = scene, o = {}) => add(new THREE.BoxGeometry(w, h, d), M(c, o), x, y, z, p, o);
const cyl = (rt, rb, h, c, x, y, z, p = scene, o = {}) => add(new THREE.CylinderGeometry(rt, rb, h, 40), M(c, o), x, y, z, p, o);
const sph = (r, c, x, y, z, p = scene, o = {}) => add(new THREE.SphereGeometry(r, 24, 16), M(c, o), x, y, z, p, o);
const glow = (w, h, c, x, y, z) => {
  const m = new THREE.Mesh(new THREE.PlaneGeometry(w, h), new THREE.MeshBasicMaterial({ color: c }));
  m.position.set(x, y, z); scene.add(m); return m;
};
function warmLight(color, base, dist, x, y, z) {
  const l = new THREE.PointLight(color, base, dist, 2);
  l.position.set(x, y, z); scene.add(l); return l;
}
function lampShade(rt, rb, h, x, y, z, parent = scene, color = 0xfff1d6, ei = 0.9) {
  const m = new THREE.Mesh(
    new THREE.CylinderGeometry(rt, rb, h, 40, 1, true),
    new THREE.MeshStandardMaterial({ color, emissive: 0xffd08a, emissiveIntensity: ei, side: THREE.DoubleSide, roughness: 1 })
  );
  m.position.set(x, y, z); parent.add(m); return m;
}
function canvasTex(w, h, draw, rx = 1, ry = 1) {
  const c = document.createElement('canvas'); c.width = w; c.height = h;
  draw(c.getContext('2d'), w, h);
  const t = new THREE.CanvasTexture(c);
  t.wrapS = t.wrapT = THREE.RepeatWrapping; t.repeat.set(rx, ry);
  t.colorSpace = THREE.SRGBColorSpace; t.anisotropy = 8;
  return t;
}

// ===== خامات =====
const floorTex = canvasTex(512, 512, (g, w, h) => {
  g.fillStyle = '#14161b'; g.fillRect(0, 0, w, h);
  for (let i = 0; i < 24; i++) {
    g.strokeStyle = `rgba(90,110,150,${0.04 + Math.random() * 0.05})`;
    g.lineWidth = 1 + Math.random() * 2;
    g.beginPath();
    g.moveTo(Math.random() * w, Math.random() * h);
    g.bezierCurveTo(Math.random() * w, Math.random() * h, Math.random() * w, Math.random() * h, Math.random() * w, Math.random() * h);
    g.stroke();
  }
  g.strokeStyle = '#1f232b'; g.lineWidth = 3;
  for (let i = 0; i <= 2; i++) {
    g.beginPath(); g.moveTo(i * w / 2, 0); g.lineTo(i * w / 2, h); g.stroke();
    g.beginPath(); g.moveTo(0, i * h / 2); g.lineTo(w, i * h / 2); g.stroke();
  }
}, 3, 3);

const rugTex = canvasTex(1024, 768, (g, w, h) => {
  g.fillStyle = '#22252b'; g.fillRect(0, 0, w, h);
  g.strokeStyle = '#b98a3c'; g.lineWidth = 10; g.strokeRect(28, 28, w - 56, h - 56);
  g.strokeStyle = '#3a4048'; g.lineWidth = 5; g.strokeRect(64, 64, w - 128, h - 128);
  g.strokeStyle = 'rgba(185,138,60,0.35)'; g.lineWidth = 3;
  g.beginPath(); g.moveTo(w / 2, 100); g.lineTo(w - 100, h / 2); g.lineTo(w / 2, h - 100); g.lineTo(100, h / 2); g.closePath(); g.stroke();
  g.beginPath(); g.moveTo(w / 2, 180); g.lineTo(w - 180, h / 2); g.lineTo(w / 2, h - 180); g.lineTo(180, h / 2); g.closePath(); g.stroke();
});

// ===== الأرضية والحيطان والسقف =====
const floor = add(new THREE.PlaneGeometry(7, 7), M(0xffffff, { map: floorTex, r: 0.18, env: 1.3 }), 0, 0, 0, scene, { noCast: true });
floor.rotation.x = -Math.PI / 2;
const ceiling = add(new THREE.PlaneGeometry(7, 7), M(0x14161a, { r: 1 }), 0, 3.6, 0, scene, { noCast: true });
ceiling.rotation.x = Math.PI / 2;
add(new THREE.PlaneGeometry(7, 3.6), M(0x1d2026, { r: 0.95 }), 0, 1.8, -3.5, scene, { noCast: true });

// حيطة خشب سليت (خلف السرير)
for (let x = -1.9; x <= 1.9; x += 0.115) {
  const s = 0.8 + Math.random() * 0.25;
  box(0.065, 3.3, 0.045, new THREE.Color(0.16 * s, 0.115 * s, 0.08 * s).getHex(),
      x, 1.65, -3.44, scene, { r: 0.6, env: 0.5 });
}

// ===== الشباك: زجاج من أرض للسقف + منظر مدينة =====
const cityC = document.createElement('canvas');
cityC.width = 1024; cityC.height = 512;
const cg = cityC.getContext('2d');
const builds = [], wins = [], stars = [];
for (let i = 0; i < 150; i++) stars.push({ x: Math.random() * 1024, y: Math.random() * 220 });
{
  let bx = -10;
  while (bx < 1034) {
    const bw = 40 + Math.random() * 70;
    const bh = 90 + Math.pow(Math.random(), 1.5) * 330;
    builds.push({ x: bx, w: bw, h: bh });
    for (let wx = bx + 7; wx < bx + bw - 8; wx += 12)
      for (let wy = 512 - bh + 10; wy < 495; wy += 16)
        wins.push({ x: wx, y: wy, lit: Math.random() < 0.38,
          c: Math.random() < 0.72 ? '#ffcf7d' : '#9fc8ff', a: 0.4 + Math.random() * 0.6 });
    bx += bw + 4 + Math.random() * 8;
  }
}
function drawCity(t) {
  const lg = cg.createLinearGradient(0, 0, 0, 512);
  lg.addColorStop(0, '#04060e'); lg.addColorStop(0.45, '#0a1130');
  lg.addColorStop(0.8, '#14224d'); lg.addColorStop(1, '#1b2f63');
  cg.fillStyle = lg; cg.fillRect(0, 0, 1024, 512);
  stars.forEach(s => { cg.fillStyle = `rgba(255,255,255,${0.25 + Math.random() * 0.6})`; cg.fillRect(s.x, s.y, 1.5, 1.5); });
  const mg = cg.createRadialGradient(780, 95, 5, 780, 95, 70);
  mg.addColorStop(0, 'rgba(210,230,255,0.9)'); mg.addColorStop(1, 'rgba(210,230,255,0)');
  cg.fillStyle = mg; cg.beginPath(); cg.arc(780, 95, 70, 0, 7); cg.fill();
  cg.fillStyle = '#e6efff'; cg.beginPath(); cg.arc(780, 95, 22, 0, 7); cg.fill();
  builds.forEach(b => {
    cg.fillStyle = '#070a12'; cg.fillRect(b.x, 512 - b.h, b.w, b.h);
    cg.fillStyle = 'rgba(120,150,200,0.18)'; cg.fillRect(b.x, 512 - b.h, b.w, 1.5);
  });
  wins.forEach(w => {
    cg.fillStyle = w.lit ? w.c : '#0a0f18';
    cg.globalAlpha = w.lit ? w.a : 0.85;
    cg.fillRect(w.x, w.y, 6, 9);
    cg.globalAlpha = 1;
  });
  for (let i = 0; i < 25; i++) {
    const w = wins[(Math.random() * wins.length) | 0];
    w.lit = Math.random() < 0.55;
  }
  cg.fillStyle = '#05070c'; cg.fillRect(0, 500, 1024, 12);
  builds.filter(b => b.h > 330).forEach((b, i) => {
    cg.fillStyle = `rgba(255,60,60,${0.4 + 0.6 * Math.abs(Math.sin(t * 2 + i))})`;
    cg.beginPath(); cg.arc(b.x + b.w / 2, 512 - b.h - 4, 2.5, 0, 7); cg.fill();
  });
}
drawCity(0);
const cityTex = new THREE.CanvasTexture(cityC);
cityTex.colorSpace = THREE.SRGBColorSpace;
const backdrop = new THREE.Mesh(new THREE.PlaneGeometry(18, 9), new THREE.MeshBasicMaterial({ map: cityTex }));
backdrop.rotation.y = Math.PI / 2;
backdrop.position.set(-6.5, 2.3, 0);
scene.add(backdrop);

// زجاج وبرواز الشباك
const glass = add(new THREE.PlaneGeometry(6.8, 3.4),
  M(0x99b7d8, { r: 0.05, m: 0.6, env: 1.6, tr: true, op: 0.1, side: THREE.DoubleSide }),
  -3.47, 1.7, 0, scene, { noCast: true });
glass.rotation.y = Math.PI / 2;
const fOpt = { noCast: true, r: 0.4 };
box(0.09, 3.4, 0.1, 0x16181c, -3.45, 1.7, -3.42, scene, fOpt);
box(0.09, 3.4, 0.1, 0x16181c, -3.45, 1.7, 3.42, scene, fOpt);
box(0.09, 0.1, 6.9, 0x16181c, -3.45, 0.05, 0, scene, fOpt);
box(0.09, 0.1, 6.9, 0x16181c, -3.45, 3.55, 0, scene, fOpt);
box(0.07, 3.3, 0.07, 0x16181c, -3.46, 1.7, -1.15, scene, fOpt);
box(0.07, 3.3, 0.07, 0x16181c, -3.46, 1.7, 1.15, scene, fOpt);
box(0.07, 0.07, 6.8, 0x16181c, -3.46, 2.6, 0, scene, fOpt);

// ستاير جانبية
function drape(z) {
  const g = new THREE.Group(); g.position.set(-3.35, 0, z); scene.add(g);
  for (let i = 0; i < 5; i++)
    cyl(0.07, 0.07, 3.35, 0x343941, 0, 1.72, (i - 2) * 0.13, g, { r: 0.6, env: 0.5 });
}
drape(-3.0);
drape(3.0);
const rodL = cyl(0.02, 0.02, 6.6, 0x101114, -3.35, 3.48, 0, scene, { m: 0.8, r: 0.3 });
rodL.rotation.x = Math.PI / 2;

// ===== الإضاءة العامة =====
const hemi = new THREE.HemisphereLight(0x39445e, 0x141018, 0.35);
scene.add(hemi);
const moon = new THREE.DirectionalLight(0xa8c6ff, 0.6);
moon.position.set(-8, 5, -1);
moon.target.position.set(0, 0.5, -1);
scene.add(moon, moon.target);
moon.castShadow = true;
moon.shadow.mapSize.set(2048, 2048);
Object.assign(moon.shadow.camera, { left: -5, right: 5, top: 5, bottom: -5, near: 1, far: 25 });
moon.shadow.camera.updateProjectionMatrix();
moon.shadow.bias = -0.0008;

function makeSpot(px, py, pz, tx, ty, tz, int, color) {
  const s = new THREE.SpotLight(color, int, 12, 0.55, 0.6, 1.5);
  s.position.set(px, py, pz); s.target.position.set(tx, ty, tz);
  s.userData.vrOff = true;           // بنطفيه في الـ VR عشان الأداء
  scene.add(s, s.target); return s;
}
makeSpot(0, 3.5, 0.8, 0, 0.5, -2.2, 0.9, 0xffe2c0);
makeSpot(2.2, 3.5, 1.0, 2.5, 0.5, 0.6, 0.7, 0xffe2c0);
makeSpot(-2.5, 3.5, 0.2, -2.5, 1.6, -3.4, 0.6, 0xffe2c0);

// ===== شريط LED حوالين السقف =====
const coveMat = new THREE.MeshBasicMaterial({ color: 0xffd9a0 });
const coveB = new THREE.Mesh(new THREE.BoxGeometry(7, 0.05, 0.1), coveMat);
coveB.position.set(0, 3.55, -3.42); scene.add(coveB);
const coveL = new THREE.Mesh(new THREE.BoxGeometry(0.1, 0.05, 7), coveMat);
coveL.position.set(-3.42, 3.55, 0); scene.add(coveL);
const coveLight = warmLight(0xffd9a0, 1.0, 10, 0, 3.3, -1);

// ===== السرير =====
const bed = new THREE.Group();
bed.position.set(0, 0, -2.15);
scene.add(bed);
box(2.3, 0.1, 2.5, 0x060607, 0, 0.05, 0, bed);
box(2.4, 0.25, 2.55, 0x2b2f36, 0, 0.22, 0, bed, { r: 0.85 });
box(2.2, 0.25, 2.35, 0xf2f0ea, 0, 0.45, 0.02, bed, { r: 0.9 });
box(2.24, 0.12, 1.6, 0xe7e4df, 0, 0.55, 0.35, bed, { r: 0.95 });
box(2.26, 0.1, 0.3, 0xfbfaf7, 0, 0.62, -0.35, bed, { r: 0.95 });
box(2.1, 0.06, 0.5, 0x23262c, 0, 0.62, 0.95, bed, { r: 0.9 });
box(2.1, 0.02, 0.06, 0xb98a3c, 0, 0.66, 0.72, bed, { m: 0.7, r: 0.3 });
const pillow = (x, z, c, sx = 1.6, sy = 0.5, sz = 1.0, y = 0.85) => {
  const p = sph(0.25, c, x, y, z, bed, { r: 0.95 });
  p.scale.set(sx, sy, sz); return p;
};
pillow(-0.55, -0.9, 0xf7f6f2);
pillow(0.55, -0.9, 0xf7f6f2);
pillow(-0.35, -0.62, 0x2f343c, 1.2, 0.8, 0.7, 0.88);
pillow(0.35, -0.62, 0x2f343c, 1.2, 0.8, 0.7, 0.88);
pillow(0, -0.45, 0xb98a3c, 1.0, 0.75, 0.5, 0.9);

// ظهر السرير بإضاءة خلفية
glow(3.0, 1.35, 0xffd9a0, 0, 0.95, -3.43);
box(2.9, 1.3, 0.12, 0x262b33, 0, 0.95, -3.36, bed, { r: 0.9 });
for (let x = -1.26; x <= 1.26; x += 0.36)
  box(0.025, 1.26, 0.13, 0x12161b, x, 0.95, -3.36, bed);

// إضاءة تحت السرير
const uMat = new THREE.MeshBasicMaterial({ color: 0xffc98a });
[[0, -3.42, 2.4, 0.06], [0, -0.88, 2.4, 0.06]].forEach(([x, z, w, d]) => {
  const m = new THREE.Mesh(new THREE.BoxGeometry(w, 0.02, d), uMat);
  m.position.set(x, 0.03, z); bed.add(m);
});
[[-1.21, 0], [1.21, 0]].forEach(([x]) => {
  const m = new THREE.Mesh(new THREE.BoxGeometry(0.06, 0.02, 2.5), uMat);
  m.position.set(x, 0.03, -2.15); scene.add(m);
});
warmLight(0xffc98a, 0.5, 2.5, 0, 0.12, -2.15);

// ===== كومودينات عائمة =====
function nightstand(x) {
  box(0.55, 0.1, 0.4, 0x17191d, x, 0.55, -3.22, scene, { r: 0.4, env: 0.9 });
  cyl(0.03, 0.04, 0.16, 0x0d0e10, x - 0.12, 0.68, -3.22, scene);
  cyl(0.05, 0.07, 0.1, 0xffe6c0, x - 0.12, 0.8, -3.22, scene, { e: 0xffd9a0, ei: 1.2 });
  warmLight(0xffd9a0, 0.55, 2.2, x - 0.12, 0.82, -3.1);
  box(0.16, 0.03, 0.22, 0x31404f, x + 0.12, 0.62, -3.22, scene, { r: 0.8 });
  box(0.14, 0.03, 0.2, 0x6b3a2f, x + 0.12, 0.65, -3.22, scene, { r: 0.8 });
}
nightstand(-1.5);
nightstand(1.5);

// ===== لمبات معلقة =====
const pends = [];
function pendant(x, z) {
  const g = new THREE.Group(); g.position.set(x, 3.6, z); scene.add(g);
  cyl(0.008, 0.008, 1.05, 0x101114, 0, -0.52, 0, g, { noCast: true });
  sph(0.1, 0xffe2b8, 0, -1.15, 0, g, { e: 0xffd9a0, ei: 1.5 });
  warmLight(0xffd9a0, 0.75, 3, x, 2.4, z).userData.vrOff = true;
  g.userData.phase = Math.random() * 6;
  pends.push(g);
}
pendant(-1.5, -3.0);
pendant(1.5, -3.0);

// ===== التلفزيون + الرف =====
const tvC = document.createElement('canvas');
tvC.width = 320; tvC.height = 180;
const tg = tvC.getContext('2d');
const tvTex = new THREE.CanvasTexture(tvC);
tvTex.colorSpace = THREE.SRGBColorSpace;
let tvOn = true;
box(1.56, 0.9, 0.05, 0x0a0a0c, -2.5, 1.8, -3.44, scene, { r: 0.3 });
add(new THREE.PlaneGeometry(1.44, 0.78),
  new THREE.MeshBasicMaterial({ map: tvTex }), -2.5, 1.8, -3.405, scene, { noCast: true });
box(1.7, 0.07, 0.4, 0x3a2c22, -2.5, 1.02, -3.24, scene, { r: 0.5, env: 0.7 });
box(1.2, 0.09, 0.12, 0x111318, -2.5, 1.1, -3.28, scene, { r: 0.5 });
cyl(0.06, 0.08, 0.14, 0x1a1c1f, -3.0, 1.13, -3.24, scene);
for (let i = 0; i < 6; i++)
  sph(0.05, 0x2e5d3a, -3.0 + (Math.random() - 0.5) * 0.12, 1.24 + Math.random() * 0.1, -3.24 + (Math.random() - 0.5) * 0.12, scene, { r: 0.6 });

// خطوط ذهبية على الحيطة
glow(0.06, 1.1, 0xffd9a0, 2.55, 2.1, -3.42);
glow(0.06, 1.1, 0xffd9a0, 2.95, 2.1, -3.42);
warmLight(0xffd9a0, 0.4, 2.5, 2.75, 2.1, -3.1).userData.vrOff = true;

// ===== كرسي جلد + ترابيزة قهوة =====
const chair = new THREE.Group();
chair.position.set(2.5, 0, 0.6);
chair.rotation.y = -1.15;
scene.add(chair);
[[-0.38, -0.35], [0.38, -0.35], [-0.38, 0.35], [0.38, 0.35]].forEach(([x, z]) =>
  cyl(0.025, 0.02, 0.3, 0x0d0e10, x, 0.15, z, chair, { m: 0.6, r: 0.35 }));
box(0.95, 0.22, 0.9, 0xb06a38, 0, 0.4, 0, chair, { r: 0.5, env: 0.8 });
box(0.95, 0.8, 0.18, 0xb06a38, 0, 0.85, -0.38, chair, { r: 0.5, env: 0.8 });
const chBack = box(0.95, 0.8, 0.18, 0xb06a38, 0, 0.85, -0.38, chair, { r: 0.5, env: 0.8 });
chBack.rotation.x = 0.12;
box(0.18, 0.4, 0.9, 0xb06a38, -0.4, 0.65, 0, chair, { r: 0.5, env: 0.8 });
box(0.18, 0.4, 0.9, 0xb06a38, 0.4, 0.65, 0, chair, { r: 0.5, env: 0.8 });
box(0.6, 0.05, 0.5, 0xd8cfc2, 0.05, 0.95, -0.3, chair, { r: 0.9 }).rotation.z = 0.3;

const tbl = new THREE.Group();
tbl.position.set(2.0, 0, 1.6);
scene.add(tbl);
cyl(0.24, 0.28, 0.4, 0x101114, 0, 0.2, 0, tbl, { r: 0.35, env: 0.9 });
cyl(0.34, 0.34, 0.045, 0x5a4632, 0, 0.42, 0, tbl, { r: 0.4, env: 0.8 });
box(0.22, 0.03, 0.16, 0x8a3324, -0.05, 0.46, 0.03, tbl, { r: 0.8 });
box(0.2, 0.03, 0.14, 0x2c4a5e, -0.04, 0.49, 0.03, tbl, { r: 0.8 });
cyl(0.04, 0.035, 0.08, 0xd9d3c8, 0.16, 0.48, -0.08, tbl, { r: 0.4 });

// ===== لمبة أرضية =====
const fl = new THREE.Group();
fl.position.set(3.05, 0, -0.6);
scene.add(fl);
cyl(0.16, 0.18, 0.03, 0x0d0e10, 0, 0.015, 0, fl, { m: 0.6, r: 0.35 });
cyl(0.02, 0.02, 1.5, 0x0d0e10, 0, 0.77, 0, fl, { m: 0.6, r: 0.35 });
lampShade(0.18, 0.24, 0.3, 0, 1.62, 0, fl, 0x2a2622, 0.5);
warmLight(0xffcf8f, 0.9, 4, 3.05, 1.5, -0.6);

// ===== النبتة =====
const plant = new THREE.Group();
plant.position.set(-2.9, 0, 2.3);
scene.add(plant);
cyl(0.26, 0.2, 0.5, 0x1a1c1f, 0, 0.25, 0, plant, { r: 0.35 });
cyl(0.03, 0.045, 1.5, 0x4a3a28, 0, 1.2, 0, plant, { r: 0.8 });
for (let i = 0; i < 26; i++) {
  const lf = sph(0.17, 0x2e5d3a,
    (Math.random() - 0.5) * 0.8, 1.0 + Math.random() * 1.3, (Math.random() - 0.5) * 0.8,
    plant, { r: 0.55, env: 0.8 });
  lf.scale.set(1, 0.45, 0.7);
  lf.rotation.set(Math.random() * 3, Math.random() * 3, Math.random() * 3);
}

// ===== السجادة =====
const rug = add(new THREE.PlaneGeometry(3.8, 2.8), M(0xffffff, { map: rugTex, r: 0.95, env: 0.25 }), 0, 0.01, -1.35, scene, { noCast: true });
rug.rotation.x = -Math.PI / 2;

// ===== جزيئات غبار =====
const pCount = 140;
const pGeo = new THREE.BufferGeometry();
const pPos = new Float32Array(pCount * 3);
const pBaseY = new Float32Array(pCount);
for (let i = 0; i < pCount; i++) {
  pPos[i * 3] = (Math.random() - 0.5) * 6;
  pBaseY[i] = 0.3 + Math.random() * 3;
  pPos[i * 3 + 1] = pBaseY[i];
  pPos[i * 3 + 2] = (Math.random() - 0.5) * 6;
}
pGeo.setAttribute('position', new THREE.BufferAttribute(pPos, 3));
scene.add(new THREE.Points(pGeo, new THREE.PointsMaterial({
  color: 0xffd9a8, size: 0.025, transparent: true, opacity: 0.35, depthWrite: false
})));

// ===== الأزرار =====
let rgbMode = false;
const ledBtn = document.getElementById('ledBtn');
function toggleLED() {
  rgbMode = !rgbMode;
  ledBtn.textContent = rgbMode ? '💡 LED دافي' : '🌈 LED ملون';
  if (!rgbMode) { coveMat.color.setHex(0xffd9a0); coveLight.color.setHex(0xffd9a0); coveLight.intensity = 1.0; }
}
ledBtn.onclick = toggleLED;

const tvBtn = document.getElementById('tvBtn');
function toggleTV() {
  tvOn = !tvOn;
  tvBtn.textContent = tvOn ? '📺 اقفل التلفزيون' : '▶️ شغل التلفزيون';
}
tvBtn.onclick = toggleTV;

// =====================================================================
// ===================== VR =============================================
// =====================================================================
const ui = document.getElementById('ui');
const hint = document.getElementById('hint');
const exitBtn = document.getElementById('exitBtn');
function setHint(msg) { hint.textContent = msg; hint.style.display = 'block'; }

const VR_START = new THREE.Vector3(0.8, 0, 2.6);
const ROOM_LIMIT = 3.2;
let inVR = false;
let cardboard = false;

// زرار الـ VR بتاع النظارة (Quest وغيره)
document.body.appendChild(VRButton.createButton(renderer));

// تشخيص: ليه الـ VR مش شغال؟
if (!window.isSecureContext) {
  setHint('⚠️ الصفحة مش https — الـ VR بتاع النظارة مش هيشتغل. ارفع الملف على Netlify أو GitHub Pages. ولو معاك موبايل استخدم 📱 VR موبايل');
} else if (!navigator.xr) {
  setHint('ℹ️ المتصفح ده مفيهوش WebXR — استخدم زرار 📱 VR موبايل');
} else {
  navigator.xr.isSessionSupported('immersive-vr').then(ok => {
    setHint(ok ? '✅ الـ VR متاح — دوس Enter VR تحت'
               : '⚠️ مفيش نظارة VR متوصلة بالجهاز ده — استخدم 📱 VR موبايل');
    setTimeout(() => { if (!inVR && !cardboard) hint.style.display = 'none'; }, 9000);
  }).catch(() => setHint('⚠️ مقدرتش أتأكد من دعم الـ VR — جرب 📱 VR موبايل'));
}

// ---- الكنترولرز ----
const controllerFactory = new XRControllerModelFactory();
const tmpV = new THREE.Vector3();
const tmpQ = new THREE.Quaternion();
const tmpDir = new THREE.Vector3();
const UP = new THREE.Vector3(0, 1, 0);

const marker = new THREE.Mesh(
  new THREE.RingGeometry(0.15, 0.22, 32).rotateX(-Math.PI / 2),
  new THREE.MeshBasicMaterial({ color: 0xffc860 })
);
marker.visible = false;
scene.add(marker);

function teleportTo(p) {
  const head = renderer.xr.getCamera().getWorldPosition(tmpV);
  rig.position.x += p.x - head.x;
  rig.position.z += p.z - head.z;
  clampToRoom();
}

for (let i = 0; i < 2; i++) {
  const c = renderer.xr.getController(i);
  c.userData.aiming = false;
  c.userData.target = null;
  const line = new THREE.Line(
    new THREE.BufferGeometry().setFromPoints([new THREE.Vector3(), new THREE.Vector3(0, 0, -1)]),
    new THREE.LineBasicMaterial({ color: 0xffc860 })
  );
  line.visible = false;
  c.add(line);
  c.userData.line = line;
  c.addEventListener('selectstart', () => { c.userData.aiming = true; line.visible = true; });
  c.addEventListener('selectend', () => {
    c.userData.aiming = false; line.visible = false; marker.visible = false;
    if (c.userData.target) { teleportTo(c.userData.target); c.userData.target = null; }
  });
  rig.add(c);

  const grip = renderer.xr.getControllerGrip(i);
  grip.add(controllerFactory.createControllerModel(grip));
  rig.add(grip);
}

function clampToRoom() {
  const head = renderer.xr.getCamera().getWorldPosition(tmpV);
  rig.position.x += THREE.MathUtils.clamp(head.x, -ROOM_LIMIT, ROOM_LIMIT) - head.x;
  rig.position.z += THREE.MathUtils.clamp(head.z, -ROOM_LIMIT, ROOM_LIMIT) - head.z;
}

function snapTurn(angle) {
  const head = renderer.xr.getCamera().getWorldPosition(tmpV).clone();
  const ox = rig.position.x - head.x, oz = rig.position.z - head.z;
  const c = Math.cos(angle), s = Math.sin(angle);
  rig.position.x = head.x + ox * c + oz * s;
  rig.position.z = head.z - ox * s + oz * c;
  rig.rotation.y += angle;
}

const btnPrev = {};
let snapReady = true;
const groundPoint = new THREE.Vector3();

function updateVR(dt) {
  const session = renderer.xr.getSession();
  if (!session) return;
  const xrCam = renderer.xr.getCamera();

  for (const src of session.inputSources) {
    const gp = src.gamepad;
    if (!gp) continue;
    const h = src.handedness;
    const ax = gp.axes;
    const sx = ax.length >= 4 ? ax[2] : ax[0];
    const sy = ax.length >= 4 ? ax[3] : ax[1];

    if (h === 'left') {
      // مشي بالعصا الشمال
      if (Math.abs(sx) > 0.15 || Math.abs(sy) > 0.15) {
        xrCam.getWorldDirection(tmpDir);
        tmpDir.y = 0; tmpDir.normalize();
        const right = new THREE.Vector3().crossVectors(tmpDir, UP);
        rig.position.addScaledVector(tmpDir, -sy * 1.6 * dt);
        rig.position.addScaledVector(right, sx * 1.6 * dt);
        clampToRoom();
      }
    } else if (h === 'right') {
      // لف 45° بالعصا اليمين
      if (Math.abs(sx) > 0.7 && snapReady) {
        snapTurn(sx > 0 ? -Math.PI / 4 : Math.PI / 4);
        snapReady = false;
      } else if (Math.abs(sx) < 0.3) snapReady = true;
    }

    // الأزرار: X = LED ، Y = تلفزيون ، A = رجوع للمكان الأول
    for (const idx of [4, 5]) {
      const key = h + idx;
      const down = !!(gp.buttons[idx] && gp.buttons[idx].pressed);
      if (down && !btnPrev[key]) {
        if (h === 'left' && idx === 4) toggleLED();
        else if (h === 'left' && idx === 5) toggleTV();
        else if (h === 'right' && idx === 4) {
          rig.position.set(VR_START.x, 0, VR_START.z); rig.rotation.set(0, 0, 0);
        }
      }
      btnPrev[key] = down;
    }
  }

  // التصويب للأرض (الزناد = انتقال فوري)
  for (let i = 0; i < 2; i++) {
    const c = renderer.xr.getController(i);
    if (!c.userData.aiming) continue;
    const origin = c.getWorldPosition(tmpV).clone();
    const dir = tmpDir.set(0, 0, -1).applyQuaternion(c.getWorldQuaternion(tmpQ));
    if (dir.y < -0.01) {
      const s = -origin.y / dir.y;
      if (s > 0 && s < 15) {
        groundPoint.copy(origin).addScaledVector(dir, s);
        groundPoint.x = THREE.MathUtils.clamp(groundPoint.x, -ROOM_LIMIT, ROOM_LIMIT);
        groundPoint.z = THREE.MathUtils.clamp(groundPoint.z, -ROOM_LIMIT, ROOM_LIMIT);
        marker.position.set(groundPoint.x, 0.02, groundPoint.z);
        marker.visible = true;
        c.userData.target = groundPoint.clone();
        c.userData.line.scale.z = s;
        continue;
      }
    }
    marker.visible = false;
    c.userData.target = null;
    c.userData.line.scale.z = 4;
  }
}

// ---- بدء/إنهاء جلسة الـ VR ----
const savedCam = { pos: new THREE.Vector3(), quat: new THREE.Quaternion() };
const savedPR = renderer.getPixelRatio();

function setVRLights(on) {
  scene.traverse(o => { if (o.isLight && o.userData.vrOff) o.visible = !on; });
  hemi.intensity = on ? 0.6 : 0.35;
  moon.castShadow = !on;
}

renderer.xr.addEventListener('sessionstart', () => {
  inVR = true;
  savedCam.pos.copy(camera.position); savedCam.quat.copy(camera.quaternion);
  controls.enabled = false;
  renderer.setPixelRatio(1);
  setVRLights(true);
  rig.position.set(VR_START.x, 0, VR_START.z); rig.rotation.set(0, 0, 0);
  ui.style.display = 'none';
  hint.style.display = 'none';
});
renderer.xr.addEventListener('sessionend', () => {
  inVR = false;
  rig.position.set(0, 0, 0); rig.rotation.set(0, 0, 0);
  camera.position.copy(savedCam.pos); camera.quaternion.copy(savedCam.quat);
  controls.enabled = true; controls.update();
  renderer.setPixelRatio(savedPR);
  setVRLights(false);
  marker.visible = false;
  ui.style.display = 'flex';
});

// ---- وضع الموبايل (Cardboard) ----
class GyroControls {
  constructor(cam) {
    this.cam = cam;
    this.alpha = 0; this.beta = 0; this.gamma = 0; this.orient = 0;
    this.alpha0 = null; this.has = false;
    this.euler = new THREE.Euler();
    this.q1 = new THREE.Quaternion(-Math.sqrt(0.5), 0, 0, Math.sqrt(0.5));
    this.q0 = new THREE.Quaternion();
    this.zee = new THREE.Vector3(0, 0, 1);
    this.onOrient = e => {
      if (e.alpha == null) return;
      this.alpha = e.alpha; this.beta = e.beta; this.gamma = e.gamma;
      if (this.alpha0 === null) this.alpha0 = e.alpha;
      this.has = true;
    };
    this.onScreen = () => {
      this.orient = (screen.orientation && screen.orientation.angle != null)
        ? screen.orientation.angle : (window.orientation || 0);
    };
  }
  connect() {
    this.alpha0 = null; this.has = false; this.onScreen();
    window.addEventListener('deviceorientation', this.onOrient);
    window.addEventListener('orientationchange', this.onScreen);
  }
  disconnect() {
    window.removeEventListener('deviceorientation', this.onOrient);
    window.removeEventListener('orientationchange', this.onScreen);
  }
  recenter() { this.alpha0 = this.alpha; }
  update() {
    if (!this.has) return;
    const D = THREE.MathUtils.degToRad;
    this.euler.set(D(this.beta), D(this.alpha - this.alpha0), -D(this.gamma), 'YXZ');
    this.cam.quaternion.setFromEuler(this.euler);
    this.cam.quaternion.multiply(this.q1);
    this.cam.quaternion.multiply(this.q0.setFromAxisAngle(this.zee, -D(this.orient)));
  }
}
const gyro = new GyroControls(camera);
const stereo = new StereoEffect(renderer);
stereo.setSize(innerWidth, innerHeight);

async function startCardboard() {
  if (cardboard) return;
  try { await document.documentElement.requestFullscreen?.(); } catch (e) {}
  try { await screen.orientation?.lock?.('landscape'); } catch (e) {}
  if (typeof DeviceOrientationEvent !== 'undefined' &&
      typeof DeviceOrientationEvent.requestPermission === 'function') {
    try {
      const r = await DeviceOrientationEvent.requestPermission();
      if (r !== 'granted') { setHint('⚠️ لازم توافق على إذن حساس الحركة'); return; }
    } catch (e) { setHint('⚠️ مقدرتش أفعّل حساس الحركة'); return; }
  }
  cardboard = true;
  savedCam.pos.copy(camera.position); savedCam.quat.copy(camera.quaternion);
  controls.enabled = false;
  camera.position.set(VR_START.x, 1.6, VR_START.z);
  camera.quaternion.identity();
  gyro.connect();
  ui.style.display = 'none';
  exitBtn.style.display = 'block';
  setHint('📱 حط الموبايل في النظارة • دوس مرتين ورا بعض عشان تظبط الاتجاه');
  setTimeout(() => { if (cardboard) hint.style.display = 'none'; }, 5000);
  setTimeout(() => { if (cardboard && !gyro.has) setHint('⚠️ الجهاز ده مفيهوش حساس حركة (جايروسكوب)'); }, 2000);
  stereo.setSize(innerWidth, innerHeight);
}
function stopCardboard() {
  if (!cardboard) return;
  cardboard = false;
  gyro.disconnect();
  camera.position.copy(savedCam.pos); camera.quaternion.copy(savedCam.quat);
  controls.enabled = true; controls.update();
  ui.style.display = 'flex';
  exitBtn.style.display = 'none';
  hint.style.display = 'none';
  renderer.setScissorTest(false);
  renderer.autoClear = true;
  renderer.setSize(innerWidth, innerHeight);
  if (document.fullscreenElement) document.exitFullscreen?.();
  try { screen.orientation?.unlock?.(); } catch (e) {}
}
document.getElementById('btnCardboard').onclick = startCardboard;
exitBtn.onclick = stopCardboard;

let lastTap = 0;
window.addEventListener('touchend', () => {
  if (!cardboard) return;
  const now = performance.now();
  if (now - lastTap < 350) gyro.recenter();
  lastTap = now;
});

// =====================================================================
// ===================== الأنيميشن ======================================
// =====================================================================
const clock = new THREE.Clock();
let cityTimer = 0;
const tmpColor = new THREE.Color();

function drawTV(t) {
  tg.fillStyle = '#05070d'; tg.fillRect(0, 0, 320, 180);
  if (tvOn) {
    for (let i = 0; i < 3; i++) {
      tg.strokeStyle = `hsl(${(t * 30 + i * 60) % 360}, 85%, 60%)`;
      tg.lineWidth = 3; tg.beginPath();
      for (let x = 0; x <= 320; x += 6) {
        const y = 90 + Math.sin(x * 0.03 + t * (1.5 + i * 0.5)) * (28 - i * 7);
        x === 0 ? tg.moveTo(x, y) : tg.lineTo(x, y);
      }
      tg.stroke();
    }
    tg.fillStyle = 'rgba(255,255,255,0.05)';
    for (let y = 0; y < 180; y += 4) tg.fillRect(0, y, 320, 1);
  } else {
    tg.fillStyle = '#0d0f13'; tg.fillRect(0, 0, 320, 180);
    tg.strokeStyle = 'rgba(255,255,255,0.05)'; tg.lineWidth = 30;
    tg.beginPath(); tg.moveTo(-40, 200); tg.lineTo(200, -30); tg.stroke();
  }
  tvTex.needsUpdate = true;
}

function animate() {
  const dt = Math.min(clock.getDelta(), 0.1);
  const t = clock.elapsedTime;

  // LED بيغير ألوانه
  if (rgbMode) {
    tmpColor.setHSL((t * 0.08) % 1, 0.8, 0.55);
    coveMat.color.copy(tmpColor);
    coveLight.color.copy(tmpColor);
    coveLight.intensity = 1.6;
  }

  // المدينة بتومض
  cityTimer += dt;
  if (cityTimer > 0.45) { drawCity(t); cityTimer = 0; cityTex.needsUpdate = true; }

  // شاشة التلفزيون
  drawTV(t);

  // اللمبات المعلقة بتتمايل
  pends.forEach(g => { g.rotation.z = Math.sin(t * 0.9 + g.userData.phase) * 0.025; });

  // غبار
  const arr = pGeo.attributes.position.array;
  for (let i = 0; i < pCount; i++) arr[i * 3 + 1] = pBaseY[i] + Math.sin(t * 0.5 + i) * 0.18;
  pGeo.attributes.position.needsUpdate = true;

  if (inVR) updateVR(dt);
  else if (cardboard) gyro.update();
  else controls.update();

  if (cardboard && !renderer.xr.isPresenting) stereo.render(scene, camera);
  else renderer.render(scene, camera);
}
renderer.setAnimationLoop(animate);

window.addEventListener('resize', () => {
  camera.aspect = innerWidth / innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  if (cardboard) stereo.setSize(innerWidth, innerHeight);
});
</script>
</body>
</html>
