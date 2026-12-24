import * as THREE from "three";
import { OceanSim, defaultOceanParams } from "https://cdn.jsdelivr.net/gh/robhawkes/ultra-water@master/src/water/OceanSim.js";

// WATERY uses a spectral FFT ocean as its base surface.
// Interaction waves are moving packets integrated into the same surface mesh,
// normal field, sunlight response and foam calculation.

const MAX_WAVES = 8;
const root = document.getElementById("scene");
const menu = document.getElementById("menu");
const content = document.getElementById("content");
const contentBody = document.getElementById("contentBody");
const touchHint = document.getElementById("touchHint");
const brand = document.getElementById("brand");
const isMobile = matchMedia("(pointer: coarse)").matches;

const renderer = new THREE.WebGLRenderer({
  antialias: false,
  alpha: false,
  powerPreference: "high-performance"
});
renderer.setPixelRatio(Math.min(devicePixelRatio || 1, isMobile ? 1.2 : 1.5));
renderer.setSize(innerWidth, innerHeight);
renderer.outputColorSpace = THREE.SRGBColorSpace;
renderer.toneMapping = THREE.ACESFilmicToneMapping;
renderer.toneMappingExposure = 1.0;
renderer.setClearColor(0x020a14, 1);
document.getElementById("waterCanvas").appendChild(renderer.domElement);

if (!renderer.capabilities.isWebGL2 || !renderer.extensions.has("EXT_color_buffer_float")) {
  document.getElementById("fallback").hidden = false;
  throw new Error("WATERY requires WebGL2 and floating-point render targets.");
}

// Tessendorf/JONSWAP spectrum: four wavelength bands, from long swell to capillary detail.
const params = defaultOceanParams();
Object.assign(params, {
  windSpeed: 8.2,
  windDirection: 28,
  fetchKm: 150,
  spreadBlend: 0.82,
  windSwell: 0.32,
  gamma: 3.3,
  shortWavesFade: 0.035,
  capillaryFade: 0.085,
  waveScale: 0.92,
  swellScale: 0.78,
  swellWindSpeed: 5.4,
  swellDirection: -12,
  swellFetchKm: 650,
  swellSwell: 0.9,
  choppiness: 1.12,
  foamRecovery: 0.64,
  timeScale: 1
});
const ocean = new OceanSim(renderer, params);

const scene = new THREE.Scene();
scene.background = new THREE.Color(0x020a14);
const camera = new THREE.PerspectiveCamera(43, innerWidth / innerHeight, 0.1, 1500);
camera.position.set(0, 82, 0);
camera.up.set(0, 0, -1);
camera.lookAt(0, 0, 0);

// The surface extends beyond the entire viewport. No sky, horizon or plane edge is drawn.
const waterGeometry = new THREE.PlaneGeometry(220, 220, 512, 512);
const waterUniforms = {
  uDisp0: { value: null }, uDisp1: { value: null }, uDisp2: { value: null },
  uSlope0: { value: null }, uSlope1: { value: null }, uSlope2: { value: null }, uSlope3: { value: null },
  uLength: { value: new THREE.Vector4(600, 85, 12, 2.1) },
  uCameraPosition: { value: camera.position.clone() },
  uSunDirection: { value: new THREE.Vector3(-0.55, 0.70, 0.45).normalize() },
  uNow: { value: 0 }, uReveal: { value: 0.025 }, uWaveCount: { value: 0 },
  uWaveOriginDir: { value: Array.from({length: MAX_WAVES}, () => new THREE.Vector4()) },
  uWaveShape: { value: Array.from({length: MAX_WAVES}, () => new THREE.Vector4()) },
  uWaveMotion: { value: Array.from({length: MAX_WAVES}, () => new THREE.Vector4()) }
};

const waterMaterial = new THREE.ShaderMaterial({
  uniforms: waterUniforms,
  side: THREE.DoubleSide,
  vertexShader: `
    uniform sampler2D uDisp0, uDisp1, uDisp2;
    uniform vec4 uLength;
    uniform float uNow, uReveal;
    uniform int uWaveCount;
    uniform vec4 uWaveOriginDir[8], uWaveShape[8], uWaveMotion[8];
    varying vec3 vWorld;
    varying vec2 vWaterXZ, vEventSlope;
    varying float vEventFoam, vSurfaceHeight;
    const float TAU = 6.28318530718;

    void main() {
      vec3 baseWorld = (modelMatrix * vec4(position, 1.0)).xyz;
      vec2 xz = baseWorld.xz;
      vec3 d0 = texture2D(uDisp0, xz / uLength.x).xyz;
      vec3 d1 = texture2D(uDisp1, xz / uLength.y).xyz;
      vec3 d2 = texture2D(uDisp2, xz / uLength.z).xyz;
      vec3 displacement = (d0 + d1 + d2) * uReveal;
      vec2 eventSlope = vec2(0.0);
      float eventFoam = 0.0;

      // Independent wave packets share the FFT sea's geometry.
      for (int i = 0; i < 8; i++) {
        if (i < uWaveCount) {
          vec4 od = uWaveOriginDir[i];
          vec4 sh = uWaveShape[i];
          vec4 mo = uWaveMotion[i];
          float age = uNow - mo.y;
          if (age >= 0.0 && age < 42.0) {
            vec2 dir = normalize(od.zw);
            vec2 perp = vec2(-dir.y, dir.x);
            vec2 offset = xz - od.xy;
            float along = dot(offset, dir) - mo.x * age;
            float across = dot(offset, perp);
            // Bending makes each crest meander, break and rejoin naturally.
            across += 2.6 * sin((xz.x + xz.y * 0.31) * 0.038 + age * 0.095 + mo.z);
            along += 1.8 * sin(across * 0.026 + mo.z * 1.3 + age * 0.035);
            float len = max(sh.w, 1.0);
            float width = max(sh.z, 1.0);
            float envelope = exp(-0.5 * (along * along / (len * len) + across * across / (width * width)));
            float k = TAU / max(sh.y, 0.1);
            float phase = k * along + mo.z;
            float sn = sin(phase), cs = cos(phase);
            float height = sh.x * envelope * sn;
            float dhAlong = sh.x * envelope * (k * cs - along / (len * len) * sn);
            float dhAcross = -sh.x * envelope * across / (width * width) * sn;
            eventSlope += dir * dhAlong + perp * dhAcross;
            // Choppy horizontal displacement pinches the crest into the water surface.
            displacement.xz += -dir * (mo.w * sh.x * envelope * cs);
            displacement.y += height;
            float crest = smoothstep(0.66, 0.96, sn) * envelope;
            eventFoam = max(eventFoam, crest * 0.72);
          }
        }
      }

      vec3 finalWorld = baseWorld + displacement;
      vWorld = finalWorld;
      vWaterXZ = xz;
      vEventSlope = eventSlope;
      vEventFoam = eventFoam;
      vSurfaceHeight = displacement.y;
      gl_Position = projectionMatrix * viewMatrix * vec4(finalWorld, 1.0);
    }
  `,
  fragmentShader: `
    uniform sampler2D uDisp0, uDisp1, uDisp2;
    uniform sampler2D uSlope0, uSlope1, uSlope2, uSlope3;
    uniform vec4 uLength;
    uniform vec3 uCameraPosition, uSunDirection;
    uniform float uNow, uReveal;
    varying vec3 vWorld;
    varying vec2 vWaterXZ, vEventSlope;
    varying float vEventFoam, vSurfaceHeight;
    const float PI = 3.14159265359;

    float hash21(vec2 p) {
      p = fract(p * vec2(123.34, 456.21));
      p += dot(p, p + 45.32);
      return fract(p.x * p.y);
    }
    float noise(vec2 p) {
      vec2 i = floor(p), f = fract(p);
      f = f * f * (3.0 - 2.0 * f);
      return mix(mix(hash21(i), hash21(i + vec2(1.0,0.0)), f.x),
                 mix(hash21(i + vec2(0.0,1.0)), hash21(i + vec2(1.0,1.0)), f.x), f.y);
    }
    float fbm(vec2 p) {
      float sum = 0.0, amp = 0.5;
      for (int i = 0; i < 4; i++) { sum += noise(p) * amp; p *= 2.03; amp *= 0.5; }
      return sum;
    }

    void main() {
      // FFT slope textures supply the actual surface normals and slope variance.
      vec4 s0 = texture2D(uSlope0, vWaterXZ / uLength.x);
      vec4 s1 = texture2D(uSlope1, vWaterXZ / uLength.y);
      vec4 s2 = texture2D(uSlope2, vWaterXZ / uLength.z);
      vec4 s3 = texture2D(uSlope3, vWaterXZ / uLength.w);
      vec2 slope = (s0.xy + s1.xy + s2.xy + s3.xy) * uReveal + vEventSlope;
      vec2 variance = max(s0.zw - s0.xy * s0.xy, 0.0)
                    + max(s1.zw - s1.xy * s1.xy, 0.0)
                    + max(s2.zw - s2.xy * s2.xy, 0.0)
                    + max(s3.zw - s3.xy * s3.xy, 0.0);
      vec3 N = normalize(vec3(-slope.x, 1.0, -slope.y));
      vec3 V = normalize(uCameraPosition - vWorld);
      vec3 L = normalize(uSunDirection);
      vec3 H = normalize(V + L);
      float NoV = max(dot(N,V),0.001), NoL = max(dot(N,L),0.0);
      float NoH = max(dot(N,H),0.0), VoH = max(dot(V,H),0.0);

      // GGX reflection is tied to the continuously changing surface normal.
      float roughness = clamp(0.105 + sqrt(variance.x + variance.y) * 0.23, 0.085, 0.34);
      float a = roughness * roughness, a2 = a * a;
      float denom = NoH * NoH * (a2 - 1.0) + 1.0;
      float D = a2 / max(PI * denom * denom, 0.00001);
      float Gv = 2.0 * NoV / max(NoV + sqrt(a2 + (1.0-a2)*NoV*NoV), 0.0001);
      float Gl = 2.0 * NoL / max(NoL + sqrt(a2 + (1.0-a2)*NoL*NoL), 0.0001);
      float F = 0.02 + 0.98 * pow(1.0-VoH,5.0);
      float specular = D * Gv * Gl * F / max(4.0*NoV*max(NoL,0.001),0.0001);

      // Dark blue water, with teal appearing on tilted wave faces rather than as sky-like clouds.
      vec3 deep = vec3(0.004,0.020,0.055);
      vec3 navy = vec3(0.008,0.050,0.115);
      vec3 cobalt = vec3(0.018,0.115,0.245);
      vec3 blue = vec3(0.020,0.235,0.335);
      vec3 teal = vec3(0.025,0.355,0.365);
      float slopeAmount = clamp(length(slope)*0.62,0.0,1.0);
      float heightTone = smoothstep(-2.4,2.8,vSurfaceHeight);
      vec3 color = mix(deep,navy,0.35+0.45*heightTone);
      color = mix(color,cobalt,smoothstep(0.10,0.65,slopeAmount)*0.60);
      color = mix(color,blue,smoothstep(0.34,0.85,slopeAmount)*0.24);
      color = mix(color,teal,smoothstep(0.62,0.98,slopeAmount)*0.15);

      // Small stochastic sun facets break into irregular silver glints.
      vec2 cell = floor(vWaterXZ*1.05);
      float epoch = floor(uNow*1.35), phase = fract(uNow*1.35);
      float r0 = hash21(cell+vec2(epoch*17.0,epoch*7.0));
      float r1 = hash21(cell+vec2((epoch+1.0)*17.0,(epoch+1.0)*7.0));
      float facet = mix(r0,r1,smoothstep(0.25,0.75,phase));
      float glintMask = smoothstep(0.965,0.998,facet);
      float sharpLobe = pow(NoH,34.0), mediumLobe = pow(NoH,13.0);
      vec3 silver = vec3(0.83,0.93,0.98);
      color += silver*specular*0.34;
      color += silver*sharpLobe*glintMask*1.7;
      color += silver*mediumLobe*glintMask*0.11;
      float streak = fbm(vWaterXZ*vec2(0.24,0.095)+vec2(uNow*0.018,-uNow*0.026));
      color += vec3(0.39,0.62,0.70)*mediumLobe*smoothstep(0.68,0.91,streak)*0.14;

      // Whitewater follows compressed FFT crests and each packet's own crest.
      float j0 = texture2D(uDisp0,vWaterXZ/uLength.x).w;
      float j1 = texture2D(uDisp1,vWaterXZ/uLength.y).w;
      float j2 = texture2D(uDisp2,vWaterXZ/uLength.z).w;
      float compression = max(0.0,1.0-j0)+max(0.0,1.0-j1)+max(0.0,1.0-j2);
      float baseFoam = smoothstep(0.16,0.62,compression);
      float foamFlow = fbm(vWaterXZ*vec2(0.22,0.095)+vec2(uNow*0.016,-uNow*0.022));
      float brokenFoam = smoothstep(0.43,0.76,foamFlow);
      float foam = clamp(baseFoam*brokenFoam*0.68 + vEventFoam*smoothstep(0.35,0.78,foamFlow)*0.78,0.0,0.92);
      vec3 foamColor = mix(vec3(0.35,0.63,0.72),vec3(0.94,0.985,1.0),smoothstep(0.18,0.70,foam));
      color = mix(color,foamColor,foam);

      // The opening is the same ocean underexposed, not a different underwater scene.
      color = mix(vec3(0.0015,0.006,0.016),color,uReveal);
      gl_FragColor = vec4(color,1.0);
    }
  `
});

const water = new THREE.Mesh(waterGeometry, waterMaterial);
water.rotation.x = -Math.PI / 2;
water.frustumCulled = false;
scene.add(water);

// Content is separate from the renderer so future writing and audio can be replaced without editing shaders.
let CONTENT = { waveWords: [], songs: [] };
async function loadContent() {
  try {
    const response = await fetch("./content.json", { cache: "no-store" });
    if (!response.ok) return;
    const data = await response.json();
    CONTENT.waveWords = Array.isArray(data.waveWords) ? data.waveWords : [];
    CONTENT.songs = Array.isArray(data.songs) ? data.songs : [];
  } catch (error) {
    console.info("WATERY content.json has not been added yet.");
  }
}
loadContent();
const audioPlayer = new Audio();
audioPlayer.preload = "none";

// Moving wave packets: different origins, directions, speeds and wavelengths.
let simTime = 0;
let waveEvents = [];
let touched = false;
let revealStart = null;
let revealFinished = false;
let menuShown = false;
let interactionBusy = false;
let activeMode = null;
let pendingMode = null;
let interactionStart = 0;
let oldContentCleared = false;
let newContentAdded = false;
let menuReturned = false;
let revealValue = 0.025;

function addWavePacket(w) {
  waveEvents.push({ ...w, startTime: simTime + (w.delay || 0), life: w.life || 42 });
  if (waveEvents.length > MAX_WAVES) {
    waveEvents.sort((a,b) => a.startTime-b.startTime);
    waveEvents.shift();
  }
}

function launchFirstWaves() {
  [
    {x:-39,z:-47,dx:0.13,dz:0.99,amplitude:1.65,wavelength:23,width:42,length:58,speed:3.7,delay:0,phase:0.3,steepness:0.20},
    {x:8,z:-55,dx:-0.18,dz:0.98,amplitude:1.85,wavelength:18,width:34,length:46,speed:4.3,delay:1.35,phase:1.2,steepness:0.24},
    {x:43,z:-50,dx:0.24,dz:0.97,amplitude:1.40,wavelength:27,width:52,length:64,speed:3.4,delay:2.75,phase:2.1,steepness:0.19},
    {x:-8,z:-63,dx:0.04,dz:1.0,amplitude:1.55,wavelength:15,width:31,length:43,speed:4.6,delay:4.0,phase:3.0,steepness:0.23}
  ].forEach(addWavePacket);
}

function launchInteractionWaves() {
  [
    {x:-43,z:-53,dx:0.16,dz:0.987,amplitude:3.25,wavelength:23,width:45,length:62,speed:4.15,delay:0,phase:0.65,steepness:0.37},
    {x:-9,z:-61,dx:-0.14,dz:0.990,amplitude:3.75,wavelength:29,width:57,length:70,speed:4.65,delay:1.25,phase:2.05,steepness:0.40},
    {x:34,z:-56,dx:0.25,dz:0.968,amplitude:2.95,wavelength:18,width:38,length:54,speed:5.05,delay:2.65,phase:3.15,steepness:0.34},
    {x:16,z:-70,dx:-0.20,dz:0.980,amplitude:3.10,wavelength:25,width:50,length:66,speed:3.95,delay:4.0,phase:4.35,steepness:0.36}
  ].forEach(addWavePacket);
}

function updateWaveUniforms() {
  waveEvents = waveEvents.filter(w => simTime - w.startTime < w.life);
  const count = Math.min(waveEvents.length,MAX_WAVES);
  waterUniforms.uWaveCount.value = count;
  for (let i=0;i<MAX_WAVES;i++) {
    const o=waterUniforms.uWaveOriginDir.value[i];
    const s=waterUniforms.uWaveShape.value[i];
    const m=waterUniforms.uWaveMotion.value[i];
    if (i<count) {
      const w=waveEvents[i];
      const len=Math.hypot(w.dx,w.dz)||1;
      o.set(w.x,w.z,w.dx/len,w.dz/len);
      s.set(w.amplitude,w.wavelength,w.width,w.length);
      m.set(w.speed,w.startTime,w.phase,w.steepness);
    } else {
      o.set(0,0,0,1); s.set(0,1,1,1); m.set(0,-1000,0,0);
    }
  }
}

function appendContent(title,detail,audioPath) {
  const entry=document.createElement("div"); entry.className="entry";
  const titleNode=document.createElement("div"); titleNode.className="entry-title"; titleNode.textContent=title; entry.appendChild(titleNode);
  if(detail) { const detailNode=document.createElement("div"); detailNode.className="entry-detail"; detailNode.textContent=detail; entry.appendChild(detailNode); }
  if(audioPath) {
    const play=document.createElement("button"); play.className="play-track"; play.textContent="PLAY";
    play.addEventListener("click",async()=>{
      try {
        const url=new URL(audioPath,document.baseURI).href;
        if(audioPlayer.src!==url) { audioPlayer.pause(); audioPlayer.src=url; }
        if(audioPlayer.paused) { await audioPlayer.play(); play.textContent="PAUSE"; }
        else { audioPlayer.pause(); play.textContent="PLAY"; }
      } catch(error) { console.warn("Audio could not be played.",error); }
    });
    entry.appendChild(play);
  }
  contentBody.appendChild(entry);
}

function renderContent(mode) {
  contentBody.replaceChildren();
  if(mode==="words") {
    CONTENT.waveWords.forEach(item => typeof item==="string" ? appendContent(item,"",null) : appendContent(item.text||"",item.author||"",null));
  }
  if(mode==="songs") {
    CONTENT.songs.forEach(item => typeof item==="string" ? appendContent(item,"",null) : appendContent(item.title||"",item.artist||"",item.audio||null));
  }
  // No section label or placeholder: only the user's actual words and song data.
  if(contentBody.childElementCount) { content.classList.remove("departing"); content.classList.add("visible"); }
  else { content.classList.remove("visible","departing"); }
}

function beginInteraction(mode) {
  if(!revealFinished || interactionBusy) return;
  pendingMode = activeMode===mode ? null : mode;
  interactionBusy = true;
  interactionStart = simTime;
  oldContentCleared = false;
  newContentAdded = false;
  menuReturned = false;
  menu.classList.remove("returning");
  menu.classList.add("departing");
  if(activeMode) content.classList.add("departing");
  audioPlayer.pause();
  launchInteractionWaves();
}

document.getElementById("wordsButton").addEventListener("click",()=>beginInteraction("words"));
document.getElementById("songsButton").addEventListener("click",()=>beginInteraction("songs"));

function beginOcean() {
  if(touched) return;
  touched=true;
  revealStart=simTime;
  touchHint.classList.add("gone");
  brand.classList.add("gone");
  root.classList.add("awake");
  launchFirstWaves();
  window.setTimeout(()=>{ touchHint.remove(); brand.remove(); },1800);
}

root.addEventListener("pointerdown",event=>{
  if(!touched && !event.target.closest("#menu")) beginOcean();
},{passive:true});

const clock=new THREE.Clock();
function animate() {
  requestAnimationFrame(animate);
  const dt=Math.min(clock.getDelta(),0.04);
  simTime+=dt;

  // FFT ocean keeps evolving continuously, including while the opening is dark.
  ocean.update(dt);
  renderer.setRenderTarget(null);
  waterUniforms.uDisp0.value=ocean.displacement[0];
  waterUniforms.uDisp1.value=ocean.displacement[1];
  waterUniforms.uDisp2.value=ocean.displacement[2];
  waterUniforms.uSlope0.value=ocean.slope[0];
  waterUniforms.uSlope1.value=ocean.slope[1];
  waterUniforms.uSlope2.value=ocean.slope[2];
  waterUniforms.uSlope3.value=ocean.slope[3];
  waterUniforms.uNow.value=simTime;
  waterUniforms.uCameraPosition.value.copy(camera.position);

  if(touched && revealStart!==null) {
    const t=Math.min((simTime-revealStart)/7.5,1);
    const eased=t*t*(3-2*t);
    revealValue=0.025+0.975*eased;
    waterUniforms.uReveal.value=revealValue;
    if(t>=1) revealFinished=true;
    if(t>=0.88 && !menuShown) { menuShown=true; menu.classList.add("visible"); }
  }

  updateWaveUniforms();

  if(interactionBusy) {
    const progress=Math.min((simTime-interactionStart)/19.5,1);
    if(progress>=0.69 && !oldContentCleared) {
      oldContentCleared=true;
      content.classList.remove("visible","departing");
      contentBody.replaceChildren();
    }
    if(progress>=0.84 && !newContentAdded) {
      newContentAdded=true;
      if(pendingMode) renderContent(pendingMode);
    }
    if(progress>=0.91 && !menuReturned) {
      menuReturned=true;
      menu.classList.remove("departing");
      menu.classList.add("returning");
    }
    if(progress>=1) {
      interactionBusy=false;
      activeMode=pendingMode;
      menu.classList.remove("departing","returning");
      if(!activeMode) content.classList.remove("visible");
    }
  }

  renderer.render(scene,camera);
}

window.addEventListener("resize",()=>{
  camera.aspect=innerWidth/innerHeight;
  camera.updateProjectionMatrix();
  renderer.setSize(innerWidth,innerHeight);
  renderer.setPixelRatio(Math.min(devicePixelRatio||1,isMobile?1.2:1.5));
});

requestAnimationFrame(animate);
