<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0, user-scalable=no, maximum-scale=1.0">
<title>Game</title>
<style>
  * { margin: 0; padding: 0; box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
  html, body { width: 100%; height: 100%; overflow: hidden; background: #000; touch-action: none; user-select: none; }
  #game { width: 100%; height: 100%; display: block; image-rendering: pixelated; }
  .crt-overlay {
    position: fixed; inset: 0; pointer-events: none; z-index: 10;
    background:
      radial-gradient(circle, rgba(0,0,0,0) 55%, rgba(0,0,0,0.85) 100%),
      repeating-linear-gradient(0deg, rgba(0,0,0,0.25) 0px, rgba(0,0,0,0.25) 1px, transparent 1px, transparent 3px);
  }
  .noise {
    position: fixed; inset: 0; pointer-events: none; opacity: 0.06; z-index: 11;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 200 200'%3E%3Cfilter id='n'%3E%3CfeTurbulence type='fractalNoise' baseFrequency='0.85' numOctaves='3' stitchTiles='stitch'/%3E%3C/filter%3E%3Crect width='100%25' height='100%25' filter='url(%23n)'/%3E%3C/svg%3E");
  }
  #timer { position: fixed; top: 10px; left: 50%; transform: translateX(-50%); color: #fff; font-family: monospace; font-size: 32px; text-shadow: 0 0 8px #000; z-index: 12; pointer-events: none; }
  #rooms { position: fixed; bottom: 10px; right: 10px; color: #fff; font-family: monospace; font-size: 32px; text-shadow: 0 0 8px #000; z-index: 12; pointer-events: none; }
  #inv { position: fixed; bottom: 10px; left: 50%; transform: translateX(-50%); display: flex; gap: 6px; z-index: 12; }
  #inv div { width: 48px; height: 48px; border: 2px solid #888; background: #222; background-size: cover; background-position: center; color: #fff; font: bold 16px monospace; text-align: right; padding: 2px 4px; text-shadow: 0 0 4px #000; }
  #map { position: fixed; top: 10px; right: 10px; width: 180px; height: 180px; border: 2px solid #888; background: rgba(0,0,0,0.6); z-index: 12; display: none; pointer-events: none; image-rendering: pixelated; }
  #msg { position: fixed; bottom: 80px; left: 50%; transform: translateX(-50%); color: #fff; font-family: monospace; font-size: 24px; text-shadow: 0 0 8px #000; z-index: 12; pointer-events: none; opacity: 0; transition: opacity 0.3s; text-align: center; }
  #hp { position: fixed; top: 10px; left: 10px; width: 200px; height: 16px; border: 2px solid #888; background: #300; z-index: 12; }
  #hpbar { height: 100%; width: 100%; background: #c00; transition: width 0.2s; }
  #eye { position: fixed; top: 50%; left: 50%; transform: translate(-50%,-50%); width: 400px; height: 400px; max-width: 80vw; max-height: 80vw; background-size: cover; background-position: center; z-index: 20; display: none; pointer-events: none; }
  #crosshair { position: fixed; top: 50%; left: 50%; transform: translate(-50%,-50%); width: 6px; height: 6px; background: #fff; border-radius: 50%; z-index: 12; pointer-events: none; opacity: 0.7; }
  #dead { position: fixed; inset: 0; background: #f00; opacity: 0; z-index: 100; pointer-events: none; transition: opacity 0.3s; }
  #glitch { position: fixed; inset: 0; pointer-events: none; z-index: 99; opacity: 0; background: repeating-linear-gradient(0deg, rgba(255,0,0,0.2) 0px, rgba(255,0,0,0.2) 2px, transparent 2px, transparent 4px); }
  #crash { position: fixed; inset: 0; background: #000; z-index: 200; display: none; color: #f00; font-family: monospace; font-size: 24px; align-items: center; justify-content: center; text-align: center; padding: 20px; }
  #joy { position: fixed; bottom: 30px; left: 30px; width: 140px; height: 140px; border-radius: 50%; background: rgba(255,255,255,0.08); border: 2px solid rgba(255,255,255,0.25); z-index: 15; display: none; touch-action: none; }
  #joyKnob { position: absolute; top: 50%; left: 50%; transform: translate(-50%,-50%); width: 60px; height: 60px; border-radius: 50%; background: rgba(255,255,255,0.3); border: 2px solid rgba(255,255,255,0.5); }
  #btnE { position: fixed; bottom: 60px; right: 40px; width: 90px; height: 90px; border-radius: 50%; background: rgba(255,255,255,0.12); border: 2px solid rgba(255,255,255,0.35); color: #fff; font-family: monospace; font-size: 34px; display: none; align-items: center; justify-content: center; z-index: 15; touch-action: none; }
  #btnE:active { background: rgba(255,255,255,0.3); }
  @media (pointer: coarse) { #joy { display: block; } #btnE { display: flex; } }
  @media (pointer: fine) { #joy, #btnE { display: none !important; } }
</style>
</head>
<body>
<canvas id="game"></canvas>
<div class="crt-overlay"></div>
<div class="noise"></div>
<div id="timer">120</div>
<div id="rooms">0</div>
<div id="hp"><div id="hpbar"></div></div>
<div id="inv"><div></div><div></div><div></div><div></div><div></div><div></div></div>
<canvas id="map" width="180" height="180"></canvas>
<div id="msg"></div>
<div id="eye"></div>
<div id="crosshair"></div>
<div id="dead"></div>
<div id="glitch"></div>
<div id="joy"><div id="joyKnob"></div></div>
<div id="btnE">E</div>
<div id="crash">САЙТ НЕ ОТВЕЧАЕТ<br><br>ERR_CONNECTION_REFUSED</div>
<script type="importmap">
{
  "imports": {
    "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
    "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
  }
}
</script>
<script type="module">
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';

const TEX = {
  floor: 'metal.jpeg',
  wall: 'wood.jpeg',
  ceil: 'metal2.jpeg',
  door: 'door.jpeg',
  key: 'key.jpeg',
  eye: 'eye.jpeg',
  flashlight: 'Flashlight.jpeg',
  box: 'box.jpeg',          
  button: 'button.jpeg',    
  crowbar: 'Lom.png',       
  bandage: 'bint.png',      
  paper: 'paper.png'        
};

const PAINT_DIR = 'image/';
const PAINTINGS = [
  '1.jpeg', '2.jpeg', '3.jpeg'.
].map(f => PAINT_DIR + f);

const SFX = {
  nope: 'nope.mp3', open: 'open.mp3', close: 'close.mp3', it: 'it.mp3', void: 'vod.mp3',
  pickup: 'oen.mp3',      
  button: 'open.mp3',       
  crate: 'close.mp3'        
};

const RENDER_SCALE = 0.35;
const MOUSE_SENS = 0.0025;
const TOUCH_SENS = 0.007;
const MUSIC_VOL = 0.9;

const START_TIME = 120;
const TIME_BONUS_MIN = 20, TIME_BONUS_MAX = 120;   
const BUTTON_EVERY_MIN = 5, BUTTON_EVERY_MAX = 10; 

const LONG_ROOM_CHANCE = 0.25;                     
const LONG_ROOM_MIN = 16, LONG_ROOM_MAX = 28;      

const MAZE_EVERY_MIN = 8, MAZE_EVERY_MAX = 12;     
const MAZE_COLS = 6, MAZE_ROWS_MIN = 5, MAZE_ROWS_MAX = 8, MAZE_CELL = 3, MAZE_LOOPS = 5;

const CUBICLE_CHANCE = 0.4;                        
const CROWBAR_CHANCE = 0.25;                       
const CROWBAR_USES = 1;                            
const BANDAGE_HEAL = 30;

const ROOM_H = 3.5;
const DOOR_W = 2;
const DOOR_H = 3;
const EYE_H = 2;
const PLAYER_R = 0.35;
const SPEED = 3.5;
const ROOMS_AHEAD = 3;
const KEY_REACH = 2.5;
const DOOR_REACH = 3;
const BUTTON_REACH = 2.8;
const CRATE_REACH = 2.6;
const EYE_GRACE = 0.5;
const TILE = 3.5;

const canvas = document.getElementById('game');
const renderer = new THREE.WebGLRenderer({ canvas, antialias: false });
renderer.setPixelRatio(1);
renderer.setSize(window.innerWidth * RENDER_SCALE, window.innerHeight * RENDER_SCALE, false);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.15;

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x050605);
scene.fog = new THREE.FogExp2(0x050605, 0.09);

const camera = new THREE.PerspectiveCamera(75, window.innerWidth / window.innerHeight, 0.1, 60);
camera.position.set(0, EYE_H, -1.2);
camera.rotation.order = 'YXZ';
scene.add(camera);

const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene, camera));
composer.addPass(new UnrealBloomPass(
  new THREE.Vector2(window.innerWidth * RENDER_SCALE, window.innerHeight * RENDER_SCALE),
  0.55, 0.4, 0.75
));

const loader = new THREE.TextureLoader();
function loadTex(url, repeat = true, fallback = null) {
  const t = loader.load(url, undefined, undefined, () => {
    if (fallback) { t.image = fallback(); t.needsUpdate = true; }
  });
  t.magFilter = THREE.NearestFilter;
  t.minFilter = THREE.NearestFilter;
  if (repeat) { t.wrapS = THREE.RepeatWrapping; t.wrapT = THREE.RepeatWrapping; }
  t.colorSpace = THREE.SRGBColorSpace;
  return t;
}
const texFloor = loadTex(TEX.floor);
const texWall = loadTex(TEX.wall);
const texCeil = loadTex(TEX.ceil);
const texDoor = loadTex(TEX.door, false);
const texKey = loadTex(TEX.key, false);
const texFlashlight = loadTex(TEX.flashlight, false);
const texBox = loadTex(TEX.box, false);
const texButton = loadTex(TEX.button, false);
const texCrowbar = loadTex(TEX.crowbar, false);
const texBandage = loadTex(TEX.bandage, false);

function makePaperCanvas() {
  const c = document.createElement('canvas');
  c.width = 64; c.height = 64;
  const g = c.getContext('2d');
  g.translate(32, 32); g.rotate(-0.15); g.translate(-32, -32);
  g.fillStyle = '#d8c9a0'; g.fillRect(10, 6, 44, 52);
  g.strokeStyle = '#5a4a30'; g.lineWidth = 2;
  g.beginPath();
  g.moveTo(16, 14); g.lineTo(48, 14); g.lineTo(48, 26); g.lineTo(24, 26); g.lineTo(24, 38);
  g.lineTo(44, 38); g.lineTo(44, 50); g.lineTo(16, 50);
  g.stroke();
  return c;
}
const texPaper = loadTex(TEX.paper, false, makePaperCanvas);
document.getElementById('eye').style.backgroundImage = `url(${TEX.eye})`;

const std = (map, roughness, metalness, color = 0xffffff) =>
  new THREE.MeshStandardMaterial({ map, roughness, metalness, color });

const MATS = {
  dark:  { floor: std(texFloor, 0.85, 0.15), wall: std(texWall, 0.9, 0.05), ceil: std(texCeil, 0.85, 0.15) },
  light: { floor: std(texFloor, 0.7, 0.05, 0xbfbfbf), wall: std(texWall, 0.75, 0.05, 0xbfbfbf), ceil: std(texCeil, 0.7, 0.05, 0xbfbfbf) }
};
const matDoor = std(texDoor, 0.7, 0.2);
const matDoorLocked = std(texDoor, 0.7, 0.2, 0x555555);
const matFakeDoor = std(texDoor, 0.6, 0.1, 0x7a5a5a);
const matKey = new THREE.SpriteMaterial({ map: texKey, transparent: true });
const matCrowbar = new THREE.SpriteMaterial({ map: texCrowbar, transparent: true });
const matBandage = new THREE.SpriteMaterial({ map: texBandage, transparent: true });
const matPaper = new THREE.SpriteMaterial({ map: texPaper, transparent: true });
const matCrate = std(texBox, 0.85, 0.05);
const matFrame = new THREE.MeshStandardMaterial({ color: 0x2a1c10, roughness: 0.9 });
const matPaintWait = new THREE.MeshStandardMaterial({ color: 0x111111 });
const unitBox = new THREE.BoxGeometry(1, 1, 1);
const unitPlane = new THREE.PlaneGeometry(1, 1);
const crateGeo = new THREE.BoxGeometry(0.9, 0.9, 0.9);

const ITEM_DEFS = {
  key:     { mat: matKey,     size: 0.6,  y: 1.0 },
  crowbar: { mat: matCrowbar, size: 0.9,  y: 0.5 },
  paper:   { mat: matPaper,   size: 0.6,  y: 0.5 },
  bandage: { mat: matBandage, size: 0.55, y: 0.5 }
};

const doorGeo = new THREE.BoxGeometry(DOOR_W, DOOR_H, 0.08);
doorGeo.translate(DOOR_W / 2, 0, 0);
const fakeDoorGeo = new THREE.PlaneGeometry(2.3, 3.2);

const flashlight = new THREE.SpotLight(0xfff5e0, 22, 22, Math.PI / 5, 0.45, 1.1);
flashlight.position.set(0.2, -0.15, 0);
flashlight.target.position.set(0, 0, -1);
flashlight.castShadow = true;
flashlight.shadow.mapSize.set(512, 512);
flashlight.shadow.camera.near = 0.1;
flashlight.shadow.camera.far = 25;
flashlight.shadow.bias = -0.001;
camera.add(flashlight);
camera.add(flashlight.target);

const flashBody = new THREE.Mesh(
  new THREE.CylinderGeometry(0.04, 0.05, 0.25, 8),
  new THREE.MeshStandardMaterial({ map: texFlashlight, roughness: 0.5, metalness: 0.6 })
);
flashBody.rotation.x = Math.PI / 2;
flashBody.position.set(0.3, -0.25, -0.4);
camera.add(flashBody);

scene.add(new THREE.AmbientLight(0x151515, 1.2));
scene.add(new THREE.HemisphereLight(0x223344, 0x080604, 0.4));

const lampPool = [];
for (let i = 0; i < ROOMS_AHEAD + 2; i++) {
  const l = new THREE.PointLight(0xfff1c2, 0, 10, 1.4);
  scene.add(l);
  lampPool.push(l);
}

function createNoiseTexture(baseHex, noiseAmount = 40) {
  const size = 128;
  const c = document.createElement('canvas');
  c.width = size; c.height = size;
  const ctx = c.getContext('2d');
  const base = new THREE.Color(baseHex);
  const img = ctx.createImageData(size, size);
  for (let i = 0; i < img.data.length; i += 4) {
    const n = (Math.random() - 0.5) * noiseAmount;
    img.data[i] = Math.min(255, Math.max(0, base.r * 255 + n));
    img.data[i + 1] = Math.min(255, Math.max(0, base.g * 255 + n));
    img.data[i + 2] = Math.min(255, Math.max(0, base.b * 255 + n));
    img.data[i + 3] = 255;
  }
  ctx.putImageData(img, 0, 0);
  const tex = new THREE.CanvasTexture(c);
  tex.magFilter = THREE.NearestFilter;
  tex.minFilter = THREE.NearestFilter;
  return tex;
}
const coneGeo = new THREE.ConeGeometry(1.15, 1.6, 24, 1, true);
const coneMat = new THREE.MeshBasicMaterial({
  map: createNoiseTexture('#ffe3a8', 60), color: 0xffe3a8, transparent: true, opacity: 0.05,
  side: THREE.DoubleSide, depthWrite: false, blending: THREE.AdditiveBlending
});
const bulbGeo = new THREE.SphereGeometry(0.06, 8, 8);
const bulbMat = new THREE.MeshBasicMaterial({ color: 0xffe4a3 });

function playSound(src, loop = false, volume = 1) {
  const a = new Audio(src);
  a.loop = loop; a.volume = volume; a.play().catch(() => {});
  return a;
}
let bgMusic = null;
function startMusic() {
  if (!bgMusic) bgMusic = playSound(SFX.void, true, MUSIC_VOL);
  else if (bgMusic.paused && !gameOver) bgMusic.play().catch(() => {});
}

const rooms = [];
let currentRoomIndex = 0;
let roomsPassed = 0;
let timeLeft = START_TIME;
let crowbarUses = 0;
let mapMaze = null;
let roomCounter = 0;
const randInt = (a, b) => Math.floor(a + Math.random() * (b - a + 1));
let nextMazeId = randInt(MAZE_EVERY_MIN, MAZE_EVERY_MAX);
let nextButtonId = randInt(BUTTON_EVERY_MIN, BUTTON_EVERY_MAX);
const INV_SLOTS = 6;
let hp = 100;
let inventory = ['flashlight'];
let started = false;
let gameOver = false;
let redMode = false;
let crashed = false;
let eyeActive = false;
let eyeTimer = 0;
let eyeCooldown = 15 + Math.random() * 10;

const rand = (a, b) => a + Math.random() * (b - a);

function tiledPlane(w, h, u0 = 0, v0 = 0) {
  const geo = new THREE.PlaneGeometry(w, h);
  const uv = geo.attributes.uv;
  for (let i = 0; i < uv.count; i++) {
    uv.setXY(i, (u0 + uv.getX(i) * w) / TILE, (v0 + uv.getY(i) * h) / TILE);
  }
  return geo;
}

function addSurface(room, mat, w, h, x, y, z, rx = 0, ry = 0, u0 = 0, v0 = 0) {
  const geo = tiledPlane(w, h, u0, v0);
  const m = new THREE.Mesh(geo, mat);
  m.position.set(x, y, z);
  m.rotation.set(rx, ry, 0);
  m.receiveShadow = true;
  room.group.add(m);
  room.geometries.push(geo);
}

function addDoorWall(room, mat, doorX, z, ry) {
  const half = room.width / 2;
  const piece = (x1, x2, y1, y2) => {
    if (x2 - x1 < 0.01) return;
    addSurface(room, mat, x2 - x1, y2 - y1, (x1 + x2) / 2, (y1 + y2) / 2, z, 0, ry,
      ry === 0 ? x1 + half : half - x2, y1);
  };
  piece(-half, doorX - DOOR_W / 2, 0, ROOM_H);
  piece(doorX + DOOR_W / 2, half, 0, ROOM_H);
  piece(doorX - DOOR_W / 2, doorX + DOOR_W / 2, DOOR_H, ROOM_H);
}

function tiledBox(w, h, d) {
  const g = new THREE.BoxGeometry(w, h, d);
  const uv = g.attributes.uv;
  const sc = [[d, h], [d, h], [w, d], [w, d], [w, h], [w, h]];
  for (let f = 0; f < 6; f++) for (let i = 0; i < 4; i++) {
    const k = f * 4 + i;
    uv.setXY(k, uv.getX(k) * sc[f][0] / TILE, uv.getY(k) * sc[f][1] / TILE);
  }
  return g;
}

// стена-коробка по прямоугольнику на полу; solid = с коллизией
function addWallBox(room, mat, x1, x2, z1, z2, y1, y2, solid = true) {
  const geo = tiledBox(x2 - x1, y2 - y1, z2 - z1);
  const m = new THREE.Mesh(geo, mat);
  m.position.set((x1 + x2) / 2, (y1 + y2) / 2, (z1 + z2) / 2);
  m.castShadow = true; m.receiveShadow = true;
  room.group.add(m);
  room.geometries.push(geo);
  if (solid) room.colliders.push({ x1, x2, z1, z2 });
}

const distToBox = (x, z, c) => Math.hypot(Math.max(c.x1 - x, 0, x - c.x2), Math.max(c.z1 - z, 0, z - c.z2));

function freePoint(room, margin = 0.9) {
  const half = room.width / 2;
  for (let i = 0; i < 40; i++) {
    const x = rand(-half + 1, half - 1);
    const z = rand(room.zBack + 1.3, room.zFront - 2.2);
    if (room.colliders.every(c => distToBox(x, z, c) > margin) &&
        room.noSpawn.every(c => distToBox(x, z, c) > margin)) return { x, z };
  }
  return { x: 0, z: (room.zFront + room.zBack) / 2 };
}

function sideFree(room, side, z, r) {
  return room.occupied.every(o => o.side !== side || Math.abs(o.z - z) > o.r + r);
}

function addItem(room, type, x, z) {
  const def = ITEM_DEFS[type];
  const sprite = new THREE.Sprite(def.mat);
  sprite.scale.set(def.size, def.size, 1);
  sprite.position.set(x, def.y, z);
  room.group.add(sprite);
  const item = { type, sprite, baseY: def.y };
  room.items.push(item);
  return item;
}

function makeFakeDoor(room) {
  const mesh = new THREE.Mesh(fakeDoorGeo, matFakeDoor);
  mesh.castShadow = true;
  const half = room.width / 2;
  const leftGap = room.doorX - DOOR_W / 2 + half;
  const rightGap = half - room.doorX - DOOR_W / 2;
  const gap = Math.max(leftGap, rightGap);
  let x, z, ry, side;
  if (gap >= 3) {
    side = 0;
    x = leftGap > rightGap ? -half + leftGap / 2 : half - rightGap / 2;
    z = room.zBack + 0.12;
    ry = rand(-0.05, 0.05);
  } else {
    side = Math.random() < 0.5 ? -1 : 1;
    let ok = false;
    for (let i = 0; i < 10 && !ok; i++) {
      z = rand(room.zBack + 1.7, room.zFront - 1.7);
      ok = sideFree(room, side, z, 1.3);
      if (!ok) side = -side;
      if (!ok && sideFree(room, side, z, 1.3)) ok = true;
    }
    if (!ok) return null;
    room.occupied.push({ side, z, r: 1.3 });
    x = side * (half - 0.12);
    ry = -side * Math.PI / 2 + rand(-0.05, 0.05);
  }
  mesh.position.set(x, 1.62, z);
  mesh.rotation.set(0, ry, rand(-0.075, 0.075));
  room.group.add(mesh);
  return { x, z, side, used: false };
}
 
const paintCache = new Map();
function getPainting(url, cb) {
  let e = paintCache.get(url);
  if (!e) {
    e = { status: 'loading', aspect: 1, mat: null, waiters: [] };
    paintCache.set(url, e);
    const flush = () => { e.waiters.forEach(w => w(e.status === 'ok' ? e : null)); e.waiters = []; };
    loader.load(url, t => {
      t.wrapS = t.wrapT = THREE.ClampToEdgeWrapping;
      t.magFilter = THREE.LinearFilter; t.minFilter = THREE.LinearFilter;
      e.aspect = t.image.width / t.image.height;
      e.mat = new THREE.MeshStandardMaterial({ map: t, roughness: 0.8, emissive: 0x222222, emissiveMap: t });
      e.status = 'ok'; flush();
    }, undefined, () => { e.status = 'fail'; flush(); });
  }
  if (e.status === 'loading') e.waiters.push(cb);
  else cb(e.status === 'ok' ? e : null);
}

const PAINT_H = 1.3, PAINT_MAX_W = 2.0, PAINT_Y = 1.8;
function addPainting(room, url, side, z) {
  const g = new THREE.Group();
  const frame = new THREE.Mesh(unitBox, matFrame);
  const pic = new THREE.Mesh(unitPlane, matPaintWait);
  g.add(frame, pic);
  g.visible = false;
  g.position.set(side * (room.width / 2 - 0.03), PAINT_Y, z);
  g.rotation.y = -side * Math.PI / 2;
  room.group.add(g);
  getPainting(url, e => {
    if (!e) { room.group.remove(g); return; }
    let h = PAINT_H, w = h * e.aspect;
    if (w > PAINT_MAX_W) { w = PAINT_MAX_W; h = w / e.aspect; }
    pic.material = e.mat;
    pic.scale.set(w, h, 1);
    pic.position.z = 0.035;
    frame.scale.set(w + 0.14, h + 0.14, 0.06);
    g.visible = true;
  });
}

function addPaintings(room) {
  if (!PAINTINGS.length) return;
  const count = randInt(0, 3) + (room.depth > 16 ? 2 : 0);
  for (let i = 0; i < count; i++) {
    for (let t = 0; t < 8; t++) {
      const side = Math.random() < 0.5 ? -1 : 1;
      const z = rand(room.zBack + 1.3, room.zFront - 1.3);
      if (!sideFree(room, side, z, 1.2)) continue;
      room.occupied.push({ side, z, r: 1.2 });
      addPainting(room, PAINTINGS[randInt(0, PAINTINGS.length - 1)], side, z);
      break;
    }
  }
}


function addButton(room) {
  for (let t = 0; t < 12; t++) {
    const side = Math.random() < 0.5 ? -1 : 1;
    const z = rand(room.zBack + 1.3, room.zFront - 1.3);
    if (!sideFree(room, side, z, 0.8)) continue;
    room.occupied.push({ side, z, r: 0.8 });
    const g = new THREE.Group();
    const back = new THREE.Mesh(unitBox, matFrame);
    back.scale.set(0.85, 0.85, 0.06);
    const mat = new THREE.MeshStandardMaterial({ map: texButton, roughness: 0.6, emissive: 0x555555, emissiveMap: texButton });
    const face = new THREE.Mesh(unitPlane, mat);
    face.scale.set(0.7, 0.7, 1);
    face.position.z = 0.035;
    g.add(back, face);
    const x = side * (room.width / 2 - 0.03);
    g.position.set(x, 1.3, z);
    g.rotation.y = -side * Math.PI / 2;
    room.group.add(g);
    room.button = { x, z, mat, pressed: false };
    return;
  }
}


function addCubicle(room, mats) {
  const cs = 3.2, t = 0.12, ch = 2.6, gap = 1.4;
  const half = room.width / 2;
  const side = Math.random() < 0.5 ? -1 : 1;
  const cz = rand(room.zBack + 2.2 + cs / 2, room.zFront - 2.2 - cs / 2);
  if (!sideFree(room, side, cz, cs / 2 + 0.3)) return;
  room.occupied.push({ side, z: cz, r: cs / 2 + 0.3 });
  const xWall = side * half, xIn = side * (half - cs);
  const xMin = Math.min(xWall, xIn), xMax = Math.max(xWall, xIn);
  const zA = cz - cs / 2, zB = cz + cs / 2;
  const wm = mats.wall;
  addWallBox(room, wm, xMin, xMax, zA, zA + t, 0, ch);
  addWallBox(room, wm, xMin, xMax, zB - t, zB, 0, ch);
  const ix1 = side > 0 ? xIn : xIn - t, ix2 = ix1 + t;
  addWallBox(room, wm, ix1, ix2, zA, cz - gap / 2, 0, ch);
  addWallBox(room, wm, ix1, ix2, cz + gap / 2, zB, 0, ch);
  addWallBox(room, wm, xMin, xMax, zA, zB, ch, ch + 0.1, false);
  room.noSpawn.push({ x1: xMin, x2: xMax, z1: zA, z2: zB });

  const cx = side * (half - 0.9), cz2 = cz + rand(-0.5, 0.5);
  const mesh = new THREE.Mesh(crateGeo, matCrate);
  mesh.position.set(cx, 0.45, cz2);
  mesh.rotation.y = rand(-0.3, 0.3);
  mesh.castShadow = true; mesh.receiveShadow = true;
  room.group.add(mesh);
  const collider = { x1: cx - 0.45, x2: cx + 0.45, z1: cz2 - 0.45, z2: cz2 + 0.45 };
  room.colliders.push(collider);
  room.crate = { x: cx, z: cz2, mesh, collider };
}

function buildMaze(room, mats, entryDoorX) {
  const cols = MAZE_COLS, cell = MAZE_CELL;
  const rows = Math.round(room.depth / cell);
  const half = room.width / 2, zF = room.zFront, T = 0.2;
  const wallsH = Array.from({ length: rows + 1 }, () => Array(cols).fill(true));
  const wallsV = Array.from({ length: rows }, () => Array(cols + 1).fill(true));
  const seen = Array.from({ length: rows }, () => Array(cols).fill(false));

  const colOf = x => Math.round((x + half) / cell - 0.5);
  const entryCol = colOf(entryDoorX), exitCol = colOf(room.doorX);

  const stack = [[0, entryCol]];
  seen[0][entryCol] = true;
  while (stack.length) {
    const [r, c] = stack[stack.length - 1];
    const n = [];
    if (r > 0 && !seen[r - 1][c]) n.push([r - 1, c]);
    if (r < rows - 1 && !seen[r + 1][c]) n.push([r + 1, c]);
    if (c > 0 && !seen[r][c - 1]) n.push([r, c - 1]);
    if (c < cols - 1 && !seen[r][c + 1]) n.push([r, c + 1]);
    if (!n.length) { stack.pop(); continue; }
    const [nr, nc] = n[randInt(0, n.length - 1)];
    if (nr !== r) wallsH[Math.max(r, nr)][c] = false;
    else wallsV[r][Math.max(c, nc)] = false;
    seen[nr][nc] = true;
    stack.push([nr, nc]);
  }
  for (let i = 0; i < MAZE_LOOPS; i++) {
    if (Math.random() < 0.5) wallsH[randInt(1, rows - 1)][randInt(0, cols - 1)] = false;
    else wallsV[randInt(0, rows - 1)][randInt(1, cols - 1)] = false;
  }

  const wm = mats.wall;
  for (let r = 1; r < rows; r++) {
    let c = 0;
    while (c < cols) {
      if (!wallsH[r][c]) { c++; continue; }
      const st = c;
      while (c < cols && wallsH[r][c]) c++;
      const z = zF - r * cell;
      addWallBox(room, wm, -half + st * cell - T / 2, -half + c * cell + T / 2, z - T / 2, z + T / 2, 0, ROOM_H);
    }
  }
  for (let c = 1; c < cols; c++) {
    let r = 0;
    while (r < rows) {
      if (!wallsV[r][c]) { r++; continue; }
      const st = r;
      while (r < rows && wallsV[r][c]) r++;
      const x = -half + c * cell;
      addWallBox(room, wm, x - T / 2, x + T / 2, zF - r * cell - T / 2, zF - st * cell + T / 2, 0, ROOM_H);
    }
  }
  room.maze = { cols, rows, cell, W: room.width, D: room.depth, zFront: zF, wallsH, wallsV, entryCol, exitCol };
}

function makeRoom(zFront, entryDoorX, opts) {
  const isMaze = !!opts.maze;
  const width = isMaze ? MAZE_COLS * MAZE_CELL : rand(6, 12);
  const depth = isMaze ? randInt(MAZE_ROWS_MIN, MAZE_ROWS_MAX) * MAZE_CELL
    : (Math.random() < LONG_ROOM_CHANCE ? rand(LONG_ROOM_MIN, LONG_ROOM_MAX) : rand(6, 12));
  const zBack = zFront - depth;
  const zMid = (zFront + zBack) / 2;
  const mats = opts.light ? MATS.light : MATS.dark;

  const room = {
    group: new THREE.Group(), geometries: [],
    width, depth, zFront, zBack, light: opts.light,
    doorX: isMaze ? (Math.random() < 0.5 ? -1 : 1) * MAZE_CELL / 2 : (opts.doorX ?? rand(-1.5, 1.5)),
    locked: opts.locked, doorOpen: false, doorAngle: 0, bumped: false,
    items: [], fake: null, crate: null, button: null, maze: null,
    colliders: [], noSpawn: [], occupied: []
  };

  addSurface(room, mats.floor, width, depth, 0, 0, zMid, -Math.PI / 2);
  addSurface(room, mats.ceil, width, depth, 0, ROOM_H, zMid, Math.PI / 2);
  addSurface(room, mats.wall, depth, ROOM_H, -width / 2, ROOM_H / 2, zMid, 0, Math.PI / 2);
  addSurface(room, mats.wall, depth, ROOM_H, width / 2, ROOM_H / 2, zMid, 0, -Math.PI / 2);

  if (entryDoorX === null) addSurface(room, mats.wall, width, ROOM_H, 0, ROOM_H / 2, zFront, 0, Math.PI);
  else addDoorWall(room, mats.wall, entryDoorX, zFront, Math.PI);

  addDoorWall(room, mats.wall, room.doorX, zBack, 0);

  room.doorPivot = new THREE.Group();
  room.doorPivot.position.set(room.doorX - DOOR_W / 2, DOOR_H / 2, zBack);
  room.doorMesh = new THREE.Mesh(doorGeo, room.locked ? matDoorLocked : matDoor);
  room.doorMesh.castShadow = true;
  room.doorMesh.receiveShadow = true;
  room.doorPivot.add(room.doorMesh);
  room.group.add(room.doorPivot);

  if (isMaze) {
    buildMaze(room, mats, entryDoorX);
  } else {
    if (width >= 8 && depth >= 8 && Math.random() < CUBICLE_CHANCE) addCubicle(room, mats);
    if (opts.button) addButton(room);
    if (opts.fakeDoor) room.fake = makeFakeDoor(room);
    addPaintings(room);

    if (room.locked) { const p = freePoint(room); addItem(room, 'key', p.x, p.z); }
    if (opts.paper) { const p = freePoint(room); addItem(room, 'paper', p.x, p.z); }
    if (Math.random() < CROWBAR_CHANCE) { const p = freePoint(room); addItem(room, 'crowbar', p.x, p.z); }
  }

  room.bulb = new THREE.Mesh(bulbGeo, bulbMat);
  room.bulb.position.set(0, ROOM_H - 0.4, zMid);
  room.cone = new THREE.Mesh(coneGeo, coneMat);
  room.cone.position.set(0, ROOM_H - 1.2, zMid);
  room.group.add(room.bulb, room.cone);

  scene.add(room.group);
  return room;
}

function spawnNext() {
  const last = rooms[rooms.length - 1];
  const id = ++roomCounter;
  const opts = {
    locked: Math.random() < 0.3,
    fakeDoor: Math.random() < 0.3,
    light: Math.random() < 0.4
  };
  if (id === nextMazeId - 1) {            
    opts.paper = true;
    opts.doorX = (Math.random() < 0.5 ? -1 : 1) * MAZE_CELL / 2;
  }
  if (id === nextMazeId) {                
    opts.maze = true; opts.locked = false; opts.fakeDoor = false; opts.light = false;
    nextMazeId = id + randInt(MAZE_EVERY_MIN, MAZE_EVERY_MAX);
    if (nextButtonId <= id) nextButtonId = id + 1;
  } else if (id === nextButtonId) {       
    opts.button = true;
    nextButtonId = id + randInt(BUTTON_EVERY_MIN, BUTTON_EVERY_MAX);
  }
  rooms.push(makeRoom(last.zBack, last.doorX, opts));
}

function removeRoom(r) {
  scene.remove(r.group);
  r.geometries.forEach(g => g.dispose());
}

function updateRooms() {
  while (currentRoomIndex > 1) {
    removeRoom(rooms.shift());
    currentRoomIndex--;
  }
  while (rooms.length - 1 - currentRoomIndex < ROOMS_AHEAD) spawnNext();

  const lit = rooms.filter(r => r.light);
  lampPool.forEach((lamp, i) => {
    const r = lit[i];
    if (!r) { lamp.intensity = 0; return; }
    lamp.intensity = 6;
    lamp.distance = Math.max(r.width, r.depth) * 1.2;
    lamp.position.set(0, ROOM_H - 0.5, (r.zFront + r.zBack) / 2);
  });
}

rooms.push(makeRoom(0, null, { locked: false, fakeDoor: false, light: false }));
document.getElementById('timer').textContent = START_TIME;
updateRooms();

function updateInv() {
  const slots = document.getElementById('inv').children;
  const icons = { key: TEX.key, flashlight: TEX.flashlight, crowbar: TEX.crowbar };
  for (let i = 0; i < slots.length; i++) {
    const item = inventory[i];
    slots[i].style.backgroundImage = item ? `url(${icons[item]})` : 'none';
    slots[i].textContent = item === 'crowbar' ? crowbarUses : '';
  }
}

let msgTimer = null;
function showMsg(text) {
  const m = document.getElementById('msg');
  m.textContent = text;
  m.style.opacity = 1;
  clearTimeout(msgTimer);
  msgTimer = setTimeout(() => { m.style.opacity = 0; }, 2200);
}

function hideEye() {
  eyeActive = false;
  document.getElementById('eye').style.display = 'none';
}

function updateHP() {
  if (hp < 0) hp = 0;
  document.getElementById('hpbar').style.width = hp + '%';
  if (hp <= 0 && !gameOver) {
    gameOver = true;
    hideEye();
    document.getElementById('dead').style.opacity = 1;
    if (document.exitPointerLock) document.exitPointerLock();
    if (bgMusic) bgMusic.pause();
    playSound(SFX.close);
    allowRestart();
  }
}

function damage(amount) {
  if (gameOver) return;
  hp -= amount;
  updateHP();
}

function allowRestart() {
  setTimeout(() => {
    const restart = () => location.reload();
    window.addEventListener('pointerdown', restart);
    window.addEventListener('keydown', restart);
  }, 1500);
}

function timeOut() {
  timeLeft = 0;
  gameOver = true;
  redMode = true;
  hideEye();
  scene.background = new THREE.Color(0x330000);
  document.getElementById('glitch').style.opacity = 0.8;
  document.getElementById('dead').style.opacity = 0.4;
  if (document.exitPointerLock) document.exitPointerLock();
  if (bgMusic) bgMusic.pause();
  setTimeout(() => {
    crashed = true;
    document.getElementById('crash').style.display = 'flex';
    ['timer', 'rooms', 'hp', 'inv', 'eye', 'crosshair', 'joy', 'btnE', 'map', 'msg'].forEach(id => {
      document.getElementById(id).style.display = 'none';
    });
    allowRestart();
  }, 3000);
}

function openDoor(r) {
  if (r.doorOpen) return;
  if (r.locked) {
    const i = inventory.indexOf('key');
    if (i === -1) { playSound(SFX.nope); return; }
    inventory.splice(i, 1);
    updateInv();
    r.locked = false;
    r.doorMesh.material = matDoor;
  }
  r.doorOpen = true;
  playSound(SFX.open);
}

function useFakeDoor(r) {
  playSound(SFX.nope);
  if (r.fake.used) return;
  r.fake.used = true;
  damage(15);
}

function setMap(maze) {
  mapMaze = maze;
  document.getElementById('map').style.display = maze ? 'block' : 'none';
}

function pickUp(r, item) {
  if ((item.type === 'key' || (item.type === 'crowbar' && !inventory.includes('crowbar'))) && inventory.length >= INV_SLOTS) {
    showMsg(' ');
    return;
  }
  if (item.type === 'key') {
    inventory.push('key');
  } else if (item.type === 'crowbar') {
    if (!inventory.includes('crowbar')) inventory.push('crowbar');
    crowbarUses += CROWBAR_USES;
    showMsg('+' + crowbarUses + 'scrap');
  } else if (item.type === 'paper') {
    const next = rooms[currentRoomIndex + 1];
    if (next && next.maze) setMap(next.maze);
    showMsg('???' );
  } else if (item.type === 'bandage') {
    hp = Math.min(100, hp + BANDAGE_HEAL 'health');
    updateHP();
    showMsg('+' + BANDAGE_HEAL);
  }
  updateInv();
  r.group.remove(item.sprite);
  r.items.splice(r.items.indexOf(item), 1);
  playSound(SFX.pickup);
}

function pressButton(r) {
  const b = r.button;
  b.pressed = true;
  b.mat.emissive.set(0x000000);
  b.mat.color.set(0x555555);
  const bonus = Math.round(rand(TIME_BONUS_MIN, TIME_BONUS_MAX));
  timeLeft += bonus;
  showMsg('+' + bonus );
  playSound(SFX.button);
}

function breakCrate(r) {
  if (!inventory.includes('crowbar')) {
    showMsg(' ');
    playSound(SFX.nope);
    return;
  }
  const c = r.crate;
  crowbarUses--;
  if (crowbarUses <= 0) {
    crowbarUses = 0;
    inventory.splice(inventory.indexOf('crowbar'), 1);
    showMsg('???');
  }
  r.group.remove(c.mesh);
  r.colliders.splice(r.colliders.indexOf(c.collider), 1);
  r.crate = null;
  addItem(r, 'bandage', c.x, c.z);
  updateInv();
  playSound(SFX.crate);
}

function lookDistance(x, z) {
  const dx = x - camera.position.x, dz = z - camera.position.z;
  const dist = Math.hypot(dx, dz);
  const facing = (-Math.sin(yaw) * dx - Math.cos(yaw) * dz) / (dist || 1);
  return facing > 0.4 ? dist : Infinity;
}

function tryInteract() {
  if (gameOver || eyeActive) return;
  const r = rooms[currentRoomIndex];
  let best = null, bd = KEY_REACH;
  for (const it of r.items) {
    const d = Math.hypot(it.sprite.position.x - camera.position.x, it.sprite.position.z - camera.position.z);
    if (d < bd) { bd = d; best = it; }
  }
  if (best) { pickUp(r, best); return; }
  if (r.button && !r.button.pressed && lookDistance(r.button.x, r.button.z) < BUTTON_REACH) { pressButton(r); return; }
  if (r.crate && lookDistance(r.crate.x, r.crate.z) < CRATE_REACH) { breakCrate(r); return; }
  const dReal = lookDistance(r.doorX, r.zBack);
  const dFake = r.fake ? lookDistance(r.fake.x, r.fake.z) : Infinity;
  if (Math.min(dReal, dFake) > DOOR_REACH) return;
  if (dReal <= dFake) openDoor(r);
  else useFakeDoor(r);
}

function animateDoors(dt) {
  for (const r of rooms) {
    const target = r.doorOpen ? Math.PI / 2 : 0;
    r.doorAngle += (target - r.doorAngle) * Math.min(1, dt * 8);
    r.doorPivot.rotation.y = r.doorAngle;
  }
}

const clamp = (v, a, b) => Math.max(a, Math.min(b, v));

function resolveColliders(r, p) {
  for (let it = 0; it < 2; it++) {
    for (const c of r.colliders) {
      const cx = clamp(p.x, c.x1, c.x2), cz = clamp(p.z, c.z1, c.z2);
      const dx = p.x - cx, dz = p.z - cz;
      const d = Math.hypot(dx, dz);
      if (d >= PLAYER_R) continue;
      if (d > 1e-6) { p.x += dx / d * (PLAYER_R - d); p.z += dz / d * (PLAYER_R - d); }
      else {
        const pushes = [[p.x - c.x1 + PLAYER_R, -1, 0], [c.x2 - p.x + PLAYER_R, 1, 0], [p.z - c.z1 + PLAYER_R, 0, -1], [c.z2 - p.z + PLAYER_R, 0, 1]];
        pushes.sort((a, b) => a[0] - b[0]);
        p.x += pushes[0][1] * pushes[0][0]; p.z += pushes[0][2] * pushes[0][0];
      }
    }
  }
}

function movePlayer(dx, dz) {
  const r = rooms[currentRoomIndex];
  const p = camera.position;
  const sideLimit = r.width / 2 - PLAYER_R;
  const doorMin = r.doorX - DOOR_W / 2 + PLAYER_R;
  const doorMax = r.doorX + DOOR_W / 2 - PLAYER_R;
  const wallZ = r.zBack + PLAYER_R;

  const inDoorway = p.z < wallZ;
  p.x = inDoorway ? clamp(p.x + dx, doorMin, doorMax) : clamp(p.x + dx, -sideLimit, sideLimit);

  const canPass = r.doorOpen && r.doorAngle > 1 && p.x >= doorMin - 0.15 && p.x <= doorMax + 0.15;
  let nz = Math.min(p.z + dz, r.zFront - PLAYER_R);
  if (canPass && nz < wallZ) p.x = clamp(p.x, doorMin, doorMax);
  else nz = Math.max(nz, wallZ);
  p.z = nz;

  if (p.z >= wallZ - 0.01) {
    resolveColliders(r, p);
    p.x = clamp(p.x, -sideLimit, sideLimit);
    p.z = clamp(p.z, wallZ, r.zFront - PLAYER_R);
  }

  const atDoor = Math.abs(p.x - r.doorX) < DOOR_W / 2 && p.z <= wallZ + 0.05;
  if (atDoor && dz < 0 && !r.doorOpen && !r.bumped) { r.bumped = true; openDoor(r); }
  if (p.z > wallZ + 0.6) r.bumped = false;

  const f = r.fake;
  if (f && !f.used) {
    const touch = f.side === 0
      ? Math.abs(p.x - f.x) < 1 && p.z <= wallZ + 0.1
      : Math.abs(p.z - f.z) < 1 && p.x * f.side >= sideLimit - 0.1;
    if (touch) useFakeDoor(r);
  }

  if (p.z < r.zBack - 0.8) enterNextRoom();
}

function enterNextRoom() {
  const left = rooms[currentRoomIndex];
  if (left.maze && mapMaze === left.maze) setMap(null);
  left.doorOpen = false;
  playSound(SFX.close);
  currentRoomIndex++;
  roomsPassed++;
  document.getElementById('rooms').textContent = roomsPassed;
  updateRooms();
}

const keys = {};
let yaw = 0, pitch = 0;
const MOVE_KEYS = ['KeyW', 'KeyA', 'KeyS', 'KeyD', 'ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight'];

function begin() { started = true; startMusic(); }

function look(dx, dy, sens) {
  yaw -= dx * sens;
  pitch = clamp(pitch - dy * sens, -Math.PI / 2 + 0.01, Math.PI / 2 - 0.01);
}

window.addEventListener('keydown', e => {
  keys[e.code] = true;
  begin();
  if (e.code === 'KeyE' && !e.repeat) tryInteract();
});
window.addEventListener('keyup', e => { keys[e.code] = false; });
window.addEventListener('blur', () => { for (const k in keys) keys[k] = false; });
window.addEventListener('pointerdown', begin);
window.addEventListener('touchend', startMusic, { passive: true });

window.addEventListener('resize', () => {
  camera.aspect = window.innerWidth / window.innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(window.innerWidth * RENDER_SCALE, window.innerHeight * RENDER_SCALE, false);
  composer.setSize(window.innerWidth * RENDER_SCALE, window.innerHeight * RENDER_SCALE);
});

document.addEventListener('mousemove', e => {
  if (document.pointerLockElement === canvas) look(e.movementX, e.movementY, MOUSE_SENS);
});
canvas.addEventListener('click', () => {
  if (gameOver || !window.matchMedia('(pointer: fine)').matches) return;
  const p = canvas.requestPointerLock();
  if (p && p.catch) p.catch(() => {});
});

const joy = document.getElementById('joy');
const joyKnob = document.getElementById('joyKnob');
const btnE = document.getElementById('btnE');
const joyVec = { x: 0, y: 0 };
const joyR = 50;
let joyId = null;

const findTouch = (e, id) => Array.from(e.changedTouches).find(t => t.identifier === id);

function joyMove(e) {
  e.preventDefault();
  const t = findTouch(e, joyId);
  if (!t) return;
  const r = joy.getBoundingClientRect();
  let dx = t.clientX - (r.left + r.width / 2);
  let dy = t.clientY - (r.top + r.height / 2);
  const len = Math.hypot(dx, dy);
  if (len > joyR) { dx = dx / len * joyR; dy = dy / len * joyR; }
  joyKnob.style.transform = `translate(calc(-50% + ${dx}px), calc(-50% + ${dy}px))`;
  joyVec.x = dx / joyR; joyVec.y = dy / joyR;
}
function joyEnd(e) {
  e.preventDefault();
  if (!findTouch(e, joyId)) return;
  joyId = null;
  joyVec.x = 0; joyVec.y = 0;
  joyKnob.style.transform = 'translate(-50%, -50%)';
}
joy.addEventListener('touchstart', e => {
  e.preventDefault();
  begin();
  if (joyId !== null) return;
  joyId = e.changedTouches[0].identifier;
  joyMove(e);
}, { passive: false });
joy.addEventListener('touchmove', joyMove, { passive: false });
joy.addEventListener('touchend', joyEnd, { passive: false });
joy.addEventListener('touchcancel', joyEnd, { passive: false });

btnE.addEventListener('touchstart', e => { e.preventDefault(); begin(); tryInteract(); }, { passive: false });

let lookId = null, lookX = 0, lookY = 0;
canvas.addEventListener('touchstart', e => {
  for (const t of e.changedTouches) {
    if (t.clientX > window.innerWidth * 0.35 && lookId === null) {
      lookId = t.identifier; lookX = t.clientX; lookY = t.clientY; break;
    }
  }
}, { passive: true });
canvas.addEventListener('touchmove', e => {
  const t = findTouch(e, lookId);
  if (!t) return;
  look(t.clientX - lookX, t.clientY - lookY, TOUCH_SENS);
  lookX = t.clientX; lookY = t.clientY;
}, { passive: true });
const lookEnd = e => { if (findTouch(e, lookId)) lookId = null; };
canvas.addEventListener('touchend', lookEnd, { passive: true });
canvas.addEventListener('touchcancel', lookEnd, { passive: true });

const mapCanvas = document.getElementById('map');
const mctx = mapCanvas.getContext('2d');
function drawMap() {
  const m = mapMaze, S = mapCanvas.width;
  const sc = (S - 16) / Math.max(m.W, m.D);
  const ox = (S - m.W * sc) / 2, oy = (S - m.D * sc) / 2;
  const cs = m.cell * sc;
  mctx.clearRect(0, 0, S, S);
  mctx.strokeStyle = '#ddd'; mctx.lineWidth = 2; mctx.lineCap = 'square';
  mctx.strokeRect(ox, oy, m.W * sc, m.D * sc);
  mctx.beginPath();
  for (let r = 1; r < m.rows; r++) for (let c = 0; c < m.cols; c++) if (m.wallsH[r][c]) {
    mctx.moveTo(ox + c * cs, oy + r * cs); mctx.lineTo(ox + (c + 1) * cs, oy + r * cs);
  }
  for (let r = 0; r < m.rows; r++) for (let c = 1; c < m.cols; c++) if (m.wallsV[r][c]) {
    mctx.moveTo(ox + c * cs, oy + r * cs); mctx.lineTo(ox + c * cs, oy + (r + 1) * cs);
  }
  mctx.stroke();
  mctx.fillStyle = '#0f0'; mctx.fillRect(ox + m.entryCol * cs + 3, oy - 2, cs - 6, 4);
  mctx.fillStyle = '#f33'; mctx.fillRect(ox + m.exitCol * cs + 3, oy + m.D * sc - 2, cs - 6, 4);
  const p = camera.position;
  const px = clamp(ox + (p.x + m.W / 2) * sc, ox, ox + m.W * sc);
  const py = clamp(oy + (m.zFront - p.z) * sc, oy, oy + m.D * sc);
  mctx.fillStyle = '#ff0';
  mctx.beginPath(); mctx.arc(px, py, 4, 0, Math.PI * 2); mctx.fill();
  mctx.strokeStyle = '#ff0'; mctx.lineWidth = 2;
  mctx.beginPath(); mctx.moveTo(px, py);
  mctx.lineTo(px - Math.sin(yaw) * 10, py + Math.cos(yaw) * 10); mctx.stroke();
}

const clock = new THREE.Clock();
let elapsed = 0;

function triggerEye() {
  eyeActive = true;
  eyeTimer = 2;
  document.getElementById('eye').style.display = 'block';
  playSound(SFX.it);
}

function moveInput() {
  let x = joyVec.x, z = joyVec.y;
  if (keys['KeyW'] || keys['ArrowUp']) z -= 1;
  if (keys['KeyS'] || keys['ArrowDown']) z += 1;
  if (keys['KeyA'] || keys['ArrowLeft']) x -= 1;
  if (keys['KeyD'] || keys['ArrowRight']) x += 1;
  const len = Math.hypot(x, z);
  if (len > 1) { x /= len; z /= len; }
  return { x, z };
}

function update(dt) {
  timeLeft -= dt;
  if (timeLeft <= 0) timeOut();
  document.getElementById('timer').textContent = Math.max(0, Math.ceil(timeLeft));
  if (gameOver) return;

  if (eyeActive) {
    eyeTimer -= dt;
    const moving = MOVE_KEYS.some(k => keys[k]) || Math.hypot(joyVec.x, joyVec.y) > 0.15;
    if (eyeTimer <= 0) hideEye();
    else if (moving && eyeTimer < 2 - EYE_GRACE) { hideEye(); damage(30); }
    return;
  }

  eyeCooldown -= dt;
  if (eyeCooldown <= 0) {
    eyeCooldown = 15 + Math.random() * 10;
    triggerEye();
    return;
  }

  const m = moveInput();
  if (Math.hypot(m.x, m.z) > 0.05) {
    const step = SPEED * dt;
    movePlayer(
      (-Math.sin(yaw) * -m.z + Math.cos(yaw) * m.x) * step,
      (-Math.cos(yaw) * -m.z - Math.sin(yaw) * m.x) * step
    );
  }
}

function animate() {
  requestAnimationFrame(animate);
  const dt = Math.min(clock.getDelta(), 0.1);
  if (crashed || (gameOver && !redMode)) { composer.render(); return; }
  elapsed += dt;

  if (started && !gameOver) update(dt);
  animateDoors(dt);

  camera.position.y = EYE_H;
  camera.rotation.y = yaw;
  camera.rotation.x = pitch;

  const sway = Math.sin(elapsed * 1.4) * 0.03;
  for (const r of rooms) {
    r.bulb.position.x = sway;
    r.cone.position.x = sway;
    for (const it of r.items) it.sprite.position.y = it.baseY + Math.sin(elapsed * 3) * 0.06;
  }
  flashBody.position.x = 0.3 + Math.sin(elapsed * 2) * 0.005;

  if (mapMaze) drawMap();

  if (redMode) document.getElementById('glitch').style.opacity = 0.5 + Math.random() * 0.5;

  composer.render();
}

updateInv();
updateHP();
animate();
</script>
</body>
</html>
