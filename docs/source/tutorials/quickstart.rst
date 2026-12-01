<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<title>Knight — 30s Cinematic</title>
<style>
  html,body{margin:0;height:100%;background:#000;overflow:hidden;font-family:Georgia,serif}
  canvas{display:block}
  #quote{
    position:fixed;left:50%;bottom:10%;transform:translateX(-50%);
    color:#e8d9b5;font-size:clamp(18px,2.4vw,34px);letter-spacing:.08em;
    text-shadow:0 0 24px rgba(255,170,80,.65),0 0 60px rgba(255,120,40,.35);
    opacity:0;transition:opacity 1.4s;text-align:center;white-space:nowrap;
    pointer-events:none;
  }
  #quote span{opacity:0}
  #hint{position:fixed;top:10px;left:50%;transform:translateX(-50%);
    color:#555;font:11px monospace;opacity:.6}
</style>
</head>
<body>
<div id="hint">30s loop · Three.js + PBR + Bloom</div>
<div id="quote"></div>

<script type="importmap">
{ "imports": {
  "three": "https://unpkg.com/three@0.160.0/build/three.module.js",
  "three/addons/": "https://unpkg.com/three@0.160.0/examples/jsm/"
}}
</script>

<script type="module">
import * as THREE from 'three';
import { EffectComposer } from 'three/addons/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/addons/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/addons/postprocessing/UnrealBloomPass.js';
import { ShaderPass } from 'three/addons/postprocessing/ShaderPass.js';
import { FilmPass } from 'three/addons/postprocessing/FilmPass.js';

/* ============================================================
   1. РЕНДЕРЕР, СЦЕНА, КАМЕРА
   ============================================================ */
const renderer = new THREE.WebGLRenderer({ antialias:true, powerPreference:'high-performance' });
renderer.setPixelRatio(Math.min(devicePixelRatio, 2));
renderer.setSize(innerWidth, innerHeight);
renderer.shadowMap.enabled = true;
renderer.shadowMap.type = THREE.PCFSoftShadowMap;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.1;
renderer.outputColorSpace = THREE.SRGBColorSpace;
document.body.appendChild(renderer.domElement);

const scene = new THREE.Scene();
scene.fog = new THREE.FogExp2(0x000000, 0.06);

const camera = new THREE.PerspectiveCamera(40, innerWidth/innerHeight, 0.1, 100);
camera.position.set(0, 1.15, 4.2);
camera.lookAt(0, 1.0, 0);

/* ============================================================
   2. ПРОЦЕДУРНЫЕ PBR-ТЕКСТУРЫ (генерируются на Canvas 2048²)
   ============================================================ */
const TEX_SIZE = 2048;

// -------- утилиты шума --------
function makeNoise(seed=1){
  let s = seed;
  return ()=>{ s=(s*16807)%2147483647; return (s-1)/2147483646; };
}
function valueNoise2D(w,h,scale,seed=1){
  const rnd = makeNoise(seed);
  const g = new Float32Array((scale+1)*(scale+1));
  for(let i=0;i<g.length;i++) g[i]=rnd();
  const data = new Float32Array(w*h);
  for(let y=0;y<h;y++)for(let x=0;x<w;x++){
    const fx=x/w*scale, fy=y/h*scale;
    const x0=Math.floor(fx), y0=Math.floor(fy);
    const x1=Math.min(x0+1,scale), y1=Math.min(y0+1,scale);
    const tx=fx-x0, ty=fy-y0;
    const sx=tx*tx*(3-2*tx), sy=ty*ty*(3-2*ty);
    const a=g[y0*(scale+1)+x0], b=g[y0*(scale+1)+x1];
    const c=g[y1*(scale+1)+x0], d=g[y1*(scale+1)+x1];
    data[y*w+x] = (a*(1-sx)+b*sx)*(1-sy) + (c*(1-sx)+d*sx)*sy;
  }
  return data;
}
function fbm2D(w,h,baseScale,octaves,seed=1){
  const out = new Float32Array(w*h);
  let amp=0.5, sc=baseScale;
  for(let o=0;o<octaves;o++){
    const n = valueNoise2D(w,h,sc,seed+o*13);
    for(let i=0;i<out.length;i++) out[i]+=n[i]*amp;
    amp*=0.5; sc*=2;
  }
  return out;
}

// -------- Canvas-хелпер --------
function makeCanvas(size=TEX_SIZE){
  const c=document.createElement('canvas'); c.width=c.height=size;
  return [c, c.getContext('2d')];
}

// ============================================================
//  ТЕКСТУРА 1: СТАЛЬ (albedo + normal + roughness)
// ============================================================
function buildSteelTextures(){
  const S = TEX_SIZE;
  // --- Albedo ---
  const [ca,ax] = makeCanvas(S);
  const base = ax.createImageData(S,S);
  const large = fbm2D(S,S,6,5,7);
  const mid   = fbm2D(S,S,40,4,21);
  const fine  = fbm2D(S,S,220,3,42);
  for(let y=0;y<S;y++)for(let x=0;x<S;x++){
    const i=(y*S+x), k=i*4;
    // базовый серо-стальной
    let r=0.30, g=0.32, b=0.36;
    // патина / потёртости
    const patina = Math.max(0, large[i]-0.55)*1.6;
    r += patina*0.06; g += patina*0.05; b += patina*0.03;
    // микро-царапины
    const scr = Math.max(0, mid[i]-0.62)*1.8;
    r += scr*0.12; g += scr*0.12; b += scr*0.13;
    // зерно
    const gr = fine[i]*0.06;
    r+=gr; g+=gr; b+=gr;
    // затемнение в "углублениях"
    const cav = Math.max(0, 0.45-large[i])*0.9;
    r-=cav*0.15; g-=cav*0.15; b-=cav*0.14;
    base.data[k]  =Math.max(0,Math.min(255,r*255));
    base.data[k+1]=Math.max(0,Math.min(255,g*255));
    base.data[k+2]=Math.max(0,Math.min(255,b*255));
    base.data[k+3]=255;
  }
  ax.putImageData(base,0,0);
  // --- Гравировка (клёпки и линии) ---
  ax.globalAlpha=0.55;
  ax.strokeStyle='#1a1c20';
  for(let i=0;i<60;i++){
    const y=Math.random()*S;
    ax.beginPath(); ax.moveTo(0,y);
    ax.lineTo(S,y+(Math.random()-0.5)*8);
    ax.lineWidth=1+Math.random()*1.5;
    ax.stroke();
  }
  ax.globalAlpha=1;
  // клёпки
  for(let i=0;i<400;i++){
    const x=Math.random()*S, y=Math.random()*S, r=3+Math.random()*4;
    const g=ax.createRadialGradient(x-r*0.3,y-r*0.3,0,x,y,r);
    g.addColorStop(0,'#9aa0a8'); g.addColorStop(0.6,'#4a4e54');
    g.addColorStop(1,'#101214');
    ax.fillStyle=g; ax.beginPath(); ax.arc(x,y,r,0,Math.PI*2); ax.fill();
  }

  // --- Normal map из высот (fbm) ---
  const h = fbm2D(S,S,60,5,99);
  const [cn,nx] = makeCanvas(S);
  const norm = nx.createImageData(S,S);
  const strength = 8.0;
  for(let y=0;y<S;y++)for(let x=0;x<S;x++){
    const i=y*S+x, k=i*4;
    const L=h[y*S+((x-1+S)%S)], R=h[y*S+((x+1)%S)];
    const U=h[((y-1+S)%S)*S+x], D=h[((y+1)%S)*S+x];
    let nxv=(L-R)*strength, nyv=(U-D)*strength, nzv=1.0;
    const len=Math.hypot(nxv,nyv,nzv);
    norm.data[k]  =(nxv/len*0.5+0.5)*255;
    norm.data[k+1]=(nyv/len*0.5+0.5)*255;
    norm.data[k+2]=(nzv/len*0.5+0.5)*255;
    norm.data[k+3]=255;
  }
  nx.putImageData(norm,0,0);

  // --- Roughness ---
  const [cr,rx] = makeCanvas(S);
  const rough = rx.createImageData(S,S);
  for(let y=0;y<S;y++)for(let x=0;x<S;x++){
    const i=y*S+x, k=i*4;
    // базово гладкий, пятна патины повышают roughness
    let r=0.28 + Math.max(0,large[i]-0.55)*0.9 + mid[i]*0.15;
    r = Math.min(1,Math.max(0.1,r));
    const v=r*255;
    rough.data[k]=rough.data[k+1]=rough.data[k+2]=v;
    rough.data[k+3]=255;
  }
  rx.putImageData(rough,0,0);

  const toTex = (canvas, srgb=false)=>{
    const t=new THREE.CanvasTexture(canvas);
    t.wrapS=t.wrapT=THREE.RepeatWrapping;
    t.anisotropy=16;
    if(srgb) t.colorSpace=THREE.SRGBColorSpace;
    return t;
  };
  return {
    albedo: toTex(ca,true),
    normal: toTex(cn,false),
    rough : toTex(cr,false)
  };
}

// ============================================================
//  ТЕКСТУРА 2: ТКАНЬ ПЛАЩА (бордовый бархат с вышивкой)
// ============================================================
function buildClothTextures(){
  const S=TEX_SIZE;
  const [ca,ax]=makeCanvas(S);
  const large=fbm2D(S,S,8,5,3);
  const weave=fbm2D(S,S,300,3,7);
  const img=ax.createImageData(S,S);
  for(let y=0;y<S;y++)for(let x=0;x<S;x++){
    const i=y*S+x,k=i*4;
    // бордовый бархат
    let r=0.30, g=0.06, b=0.07;
    r += large[i]*0.10; g += large[i]*0.03;
    const w = weave[i]*0.06;
    r+=w; g+=w; b+=w;
    img.data[k]  =Math.min(255,r*255);
    img.data[k+1]=Math.min(255,g*255);
    img.data[k+2]=Math.min(255,b*255);
    img.data[k+3]=255;
  }
  ax.putImageData(img,0,0);
  // золотая вышивка по краю
  ax.strokeStyle='#b8902e'; ax.lineWidth=6; ax.globalAlpha=.85;
  ax.strokeRect(S*0.04,S*0.04,S*0.92,S*0.92);
  ax.lineWidth=2;
  for(let i=0;i<80;i++){
    const x=S*0.05+Math.random()*S*0.9;
    const y=S*0.05+Math.random()*S*0.9;
    ax.beginPath(); ax.arc(x,y,3,0,Math.PI*2); ax.stroke();
  }
  ax.globalAlpha=1;

  const toTex=(c,s=false)=>{const t=new THREE.CanvasTexture(c);
    t.wrapS=t.wrapT=THREE.RepeatWrapping; t.anisotropy=16;
    if(s)t.colorSpace=THREE.SRGBColorSpace; return t;};
  return { albedo: toTex(ca,true) };
}

/* ============================================================
   3. РЫЦАРЬ (собираем из примитивов, со сглаживанием)
   ============================================================ */
const steelTex = buildSteelTextures();
const clothTex = buildClothTextures();

const knight = new THREE.Group();

// --- Материалы ---
const matSteel = new THREE.MeshStandardMaterial({
  map: steelTex.albedo,
  normalMap: steelTex.normal,
  normalScale: new THREE.Vector2(1.4,1.4),
  roughnessMap: steelTex.rough,
  metalness: 1.0,
  roughness: 1.0,
  color: 0xb8bcc4,
  envMapIntensity: 1.5
});

const matDarkSteel = matSteel.clone();
matDarkSteel.color = new THREE.Color(0x4a4e56);

const matCloth = new THREE.MeshStandardMaterial({
  map: clothTex.albedo,
  color: 0x8a1c20,
  roughness: 0.95,
  metalness: 0.0,
  side: THREE.DoubleSide
});

// --- Хелпер: сфера ---
function sphere(r, seg=48){ return new THREE.SphereGeometry(r,seg,seg); }

// --- Шлем ---
const helmet = new THREE.Mesh(sphere(0.34, 64), matSteel);
helmet.scale.set(1,1.15,1.05);
helmet.position.y=1.72; helmet.castShadow=true; helmet.receiveShadow=true;
knight.add(helmet);

// гребень шлема
const crest = new THREE.Mesh(new THREE.TorusGeometry(0.20,0.035,24,64,Math.PI), matDarkSteel);
crest.rotation.z=Math.PI/2; crest.rotation.y=Math.PI/2;
crest.position.set(0,1.88,0); crest.castShadow=true;
knight.add(crest);

// визор (светящаяся щель)
const visorMat = new THREE.MeshBasicMaterial({ color:0xff7a1a });
const visor = new THREE.Mesh(new THREE.BoxGeometry(0.36,0.03,0.05), visorMat);
visor.position.set(0,1.74,0.31); knight.add(visor);

// --- Торс / кираса ---
const torso = new THREE.Mesh(new THREE.CylinderGeometry(0.32,0.40,0.75,48,4), matSteel);
torso.position.y=1.10; torso.castShadow=true; torso.receiveShadow=true;
knight.add(torso);

// грудная пластина
const chest = new THREE.Mesh(new THREE.SphereGeometry(0.36,64,32,0,Math.PI*2,0,Math.PI*0.6), matSteel);
chest.scale.set(1,0.9,0.65);
chest.position.set(0,1.30,0.08);
chest.castShadow=true; knight.add(chest);

// --- Наплечники ---
for(const s of [-1,1]){
  const pad=new THREE.Mesh(sphere(0.20,48),matSteel);
  pad.scale.set(1,0.8,1);
  pad.position.set(s*0.42,1.38,0);
  pad.castShadow=true; knight.add(pad);
}

// --- Руки ---
for(const s of [-1,1]){
  const arm=new THREE.Mesh(new THREE.CylinderGeometry(0.10,0.12,0.62,32),matSteel);
  arm.position.set(s*0.46,1.02,0);
  arm.rotation.z=s*0.10;
  arm.castShadow=true; knight.add(arm);
  const fore=new THREE.Mesh(new THREE.CylinderGeometry(0.09,0.11,0.40,32),matSteel);
  fore.position.set(s*0.52,0.62,0.02);
  fore.rotation.z=s*0.05;
  fore.castShadow=true; knight.add(fore);
  const fist=new THREE.Mesh(sphere(0.12,32),matDarkSteel);
  fist.position.set(s*0.55,0.38,0.02);
  fist.castShadow=true; knight.add(fist);
}

// --- Ноги ---
for(const s of [-1,1]){
  const thigh=new THREE.Mesh(new THREE.CylinderGeometry(0.14,0.16,0.55,32),matSteel);
  thigh.position.set(s*0.15,0.42,0); thigh.castShadow=true; knight.add(thigh);
  const shin=new THREE.Mesh(new THREE.CylinderGeometry(0.12,0.14,0.50,32),matDarkSteel);
  shin.position.set(s*0.15,-0.05,0); shin.castShadow=true; knight.add(shin);
  const boot=new THREE.Mesh(new THREE.BoxGeometry(0.20,0.14,0.30),matDarkSteel);
  boot.position.set(s*0.15,-0.32,0.06); boot.castShadow=true; knight.add(boot);
}

// --- Плащ (плоскость с волнистым краем через шейдер) ---
const cloakGeo = new THREE.PlaneGeometry(1.0,1.6,32,48);
const cloakMat = matCloth.clone();
cloakMat.onBeforeCompile = (sh)=>{
  sh.uniforms.time = { value: 0 };
  cloakMat.userData.sh = sh;
  sh.vertexShader = 'uniform float time;\n'+sh.vertexShader.replace(
    '#include <begin_vertex>',
    `#include <begin_vertex>
     float w = sin(position.x*5.0 + time*2.2)*0.04
             + sin(position.y*4.0 + time*1.7)*0.03;
     transformed.z += w * (1.0-position.y*0.4);`
  );
};
const cloak = new THREE.Mesh(cloakGeo, cloakMat);
cloak.position.set(0,0.95,-0.30);
cloak.rotation.x=-0.10;
cloak.castShadow=true; knight.add(cloak);

// --- Меч (в правой руке) ---
const swordGrp = new THREE.Group();
const blade = new THREE.Mesh(new THREE.BoxGeometry(0.05,1.0,0.012), matSteel);
blade.position.y=0.5; blade.castShadow=true; swordGrp.add(blade);
const guard = new THREE.Mesh(new THREE.BoxGeometry(0.22,0.04,0.05), matDarkSteel);
guard.castShadow=true; swordGrp.add(guard);
const hilt = new THREE.Mesh(new THREE.CylinderGeometry(0.025,0.025,0.18,16), matDarkSteel);
hilt.position.y=-0.10; swordGrp.add(hilt);
const pommel = new THREE.Mesh(sphere(0.045,24), matDarkSteel);
pommel.position.y=-0.20; swordGrp.add(pommel);
swordGrp.position.set(0.55,0.38,0.02);
swordGrp.rotation.z = -0.06;
knight.add(swordGrp);

scene.add(knight);

/* ============================================================
   4. СВЕТ
   ============================================================ */
// Rim-light сзади (холодный)
const rim = new THREE.DirectionalLight(0x6b8cff, 3.0);
rim.position.set(2.5, 4.0, -3.0);
rim.castShadow = true;
rim.shadow.mapSize.set(2048,2048);
rim.shadow.camera.near=0.5; rim.shadow.camera.far=15;
rim.shadow.bias = -0.0004;
scene.add(rim);

// Key (тёплый, спереди-слева)
const key = new THREE.SpotLight(0xffb066, 18, 12, Math.PI/6, 0.5, 1.5);
key.position.set(-2.2, 3.0, 2.5);
key.castShadow=true;
key.shadow.mapSize.set(2048,2048);
key.shadow.bias=-0.0003;
scene.add(key);

// Fill (слабый, снизу-сзади)
const fill = new THREE.PointLight(0x445577, 1.2, 8);
fill.position.set(0, 0.5, -2.0);
scene.add(fill);

// Свечение визора
const visorLight = new THREE.PointLight(0xff7a1a, 0.8, 2.5, 2);
visorLight.position.set(0, 1.74, 0.45);
scene.add(visorLight);

// Ambient-hemi для металла
const hemi = new THREE.HemisphereLight(0x223344, 0x0a0805, 0.25);
scene.add(hemi);

/* ============================================================
   5. ЧАСТИЦЫ ПЫЛИ
   ============================================================ */
const DUST = 1200;
const dustGeo = new THREE.BufferGeometry();
const dustPos = new Float32Array(DUST*3);
const dustSpd = new Float32Array(DUST);
for(let i=0;i<DUST;i++){
  dustPos[i*3]   = (Math.random()-0.5)*6;
  dustPos[i*3+1] = Math.random()*4;
  dustPos[i*3+2] = (Math.random()-0.5)*4 - 1;
  dustSpd[i]     = 0.02+Math.random()*0.06;
}
dustGeo.setAttribute('position', new THREE.BufferAttribute(dustPos,3));
const dustMat = new THREE.PointsMaterial({
  color:0xffd9a0, size:0.015, transparent:true, opacity:0.0,
  blending:THREE.AdditiveBlending, depthWrite:false, sizeAttenuation:true
});
const dust = new THREE.Points(dustGeo, dustMat);
scene.add(dust);

/* ============================================================
   6. ПОСТОБРАБОТКА (Bloom, Film, цветокор)
   ============================================================ */
const composer = new EffectComposer(renderer);
composer.addPass(new RenderPass(scene,camera));

const bloom = new UnrealBloomPass(new THREE.Vector2(innerWidth,innerHeight), 1.2, 0.5, 0.85);
composer.addPass(bloom);

const film = new FilmPass(0.35, false);
composer.addPass(film);

// Финальный грейд: виньетка + лёгкая хроматика + гамма
const grade = {
  uniforms:{
    tDiffuse:{value:null},
    time:{value:0},
    vignette:{value:0.0}
  },
  vertexShader:`varying vec2 vUv; void main(){vUv=uv;gl_Position=projectionMatrix*modelViewMatrix*vec4(position,1.0);}`,
  fragmentShader:`
    uniform sampler2D tDiffuse; uniform float time; uniform float vignette;
    varying vec2 vUv;
    void main(){
      vec2 uv=vUv;
      // хроматика
      float ch=0.0015;
      vec3 c;
      c.r=texture2D(tDiffuse,uv+vec2(ch,0)).r;
      c.g=texture2D(tDiffuse,uv).g;
      c.b=texture2D(tDiffuse,uv-vec2(ch,0)).b;
      // виньетка
      float d=distance(uv,vec2(0.5));
      c*=smoothstep(0.9,0.3,d);
      // затемнение при выходе (vignette управляется из JS)
      c*=vignette;
      gl_FragColor=vec4(c,1.0);
    }`
};
const gradePass = new ShaderPass(grade);
composer.addPass(gradePass);

/* ============================================================
   7. АНИМАЦИЯ (30-секундный цикл)
   ============================================================ */
const start = performance.now();
const DURATION = 30.0;
const clock = new THREE.Clock();
const quoteEl = document.getElementById('quote');
const QUOTE = '«Свет не изгоняет тьму — он лишь показывает, где она была»';
let quoteState = 0; // 0=скрыто, 1=печатается, 2=видно

function smoothstep(a,b,x){ x=Math.max(0,Math.min(1,(x-a)/(b-a))); return x*x*(3-2*x); }

function animate(){
  requestAnimationFrame(animate);
  const t = ((performance.now()-start)/1000) % DURATION;
  clock.getDelta();

  // --- фазы ---
  const reveal    = smoothstep(2.0, 9.0, t);           // 2-9с: выход из тьмы
  const breath    = 0.5+0.5*Math.sin(t*1.1);           // дыхание
  const visorOn   = smoothstep(9.5, 13.0, t);          // визор загорается
  const endFade   = 1.0 - smoothstep(27.0, 30.0, t);    // затухание

  // --- камера-долли ---
  const camZ = 4.6 - 0.6*smoothstep(0,10,t) - 0.15*smoothstep(10,25,t);
  camera.position.z = camZ;
  camera.position.y = 1.10 + 0.03*Math.sin(t*0.5);
  camera.position.x = 0.10*Math.sin(t*0.3);
  camera.lookAt(0, 1.15 + 0.02*breath, 0);

  // --- выход рыцаря из тьмы ---
  const baseY = -2.0 + 2.0*reveal;   // снизу вверх
  knight.position.y = baseY;
  knight.rotation.y = 0.15*Math.sin(t*0.6) + 0.05;
  // наклон торса при "дыхании"
  chest.scale.z = 0.65 + 0.02*breath;
  torso.scale.x = 1.0 + 0.015*breath;

  // голова поворачивается к камере
  helmet.rotation.y = 0.10*Math.sin(t*0.7);
  visor.position.y = 1.74 + 0.004*breath;

  // плащ колышется (передаём время в шейдер)
  if(cloakMat.userData.sh) cloakMat.userData.sh.uniforms.time.value = t;
  cloak.rotation.x = -0.10 + 0.04*Math.sin(t*0.9);

  // меч слегка покачивается
  swordGrp.rotation.z = -0.06 + 0.02*Math.sin(t*1.3);

  // --- визор загорается ---
  visorMat.color.setRGB(1.0, 0.48+0.1*breath, 0.10).multiplyScalar(0.5+visorOn*(1.0+0.4*breath));
  visorLight.intensity = visorOn*(1.2+0.5*breath);
  visor.scale.x = 0.9 + 0.15*visorOn;

  // --- туман / атмосфера ---
  scene.fog.density = 0.06 + 0.10*(1.0-reveal) + 0.04*(1.0-visorOn);

  // --- пыль ---
  dustMat.opacity = 0.5*reveal*endFade;
  const pos = dustGeo.attributes.position.array;
  for(let i=0;i<DUST;i++){
    pos[i*3+1] += dustSpd[i]*0.01;
    pos[i*3]   += Math.sin(t*0.5+i)*0.0006;
    if(pos[i*3+1]>4) pos[i*3+1]=0;
  }
  dustGeo.attributes.position.needsUpdate = true;

  // --- грейд / затухание ---
  gradePass.uniforms.time.value = t;
  gradePass.uniforms.vignette.value = smoothstep(0.0,2.0,t) * endFade;

  // --- цитата ---
  handleQuote(t);

  composer.render();
}

function handleQuote(t){
  // печатаем на 14-24 сек
  if(t>14 && t<24){
    if(quoteState===0){ quoteState=1; typeText(QUOTE); }
    quoteEl.style.opacity = 1;
  } else if(t>=24 && t<27){
    quoteEl.style.opacity = 1;
  } else {
    quoteEl.style.opacity = 0;
    if(t<13) quoteState=0;
  }
}

let typingTimer=null;
function typeText(text){
  clearInterval(typingTimer);
  quoteEl.textContent = '';
  let i=0;
  typingTimer = setInterval(()=>{
    if(i>=text.length){ clearInterval(typingTimer); return; }
    quoteEl.textContent = text.slice(0,++i);
  }, 55);
}

/* ============================================================
   8. РЕСАЙЗ + СТАРТ
   ============================================================ */
addEventListener('resize', ()=>{
  camera.aspect = innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth, innerHeight);
  composer.setSize(innerWidth, innerHeight);
});

animate();
</script>
</body>
</html>
