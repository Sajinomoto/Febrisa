<script setup lang="ts">
import { ref, onMounted, onBeforeUnmount } from 'vue';
import * as THREE from 'three';
import { EffectComposer } from 'three/examples/jsm/postprocessing/EffectComposer.js';
import { RenderPass } from 'three/examples/jsm/postprocessing/RenderPass.js';
import { UnrealBloomPass } from 'three/examples/jsm/postprocessing/UnrealBloomPass.js';
import { OutputPass } from 'three/examples/jsm/postprocessing/OutputPass.js';

const canvasRef = ref<HTMLCanvasElement | null>(null);

// Emit saat scene mulai tampil (fade-in dimulai) agar parent bisa memulai
// teks mengetik setelah scene terlihat.
const emit = defineEmits<{ (e: 'reveal'): void }>();

// ============================================================
// KONFIGURASI FADE-IN SCENE (ubah di sini kapan saja)
// ------------------------------------------------------------
// REVEAL_DURATION = lama fade-in scene dari hitam (detik).
// REVEAL_DELAY    = jeda sebelum fade-in mulai (detik), supaya browser
//                   sempat pewarnaan awal (overlay tetap hitam penuh).
// ============================================================
const REVEAL_DURATION = 2.5;
const REVEAL_DELAY = 0.15;
const revealed = ref(false);

let renderer: THREE.WebGLRenderer | null = null;
let scene: THREE.Scene | null = null;
let camera: THREE.PerspectiveCamera | null = null;
let composer: EffectComposer | null = null;
let bloomPass: UnrealBloomPass | null = null;
let animationId: number | null = null;
let startTime = 0;

const clock = { value: 0 };

let onResizeHandler: (() => void) | null = null;
let contextCleanup: (() => void) | null = null;

function dispose() {
  if (animationId !== null) cancelAnimationFrame(animationId);
  animationId = null;

  if (onResizeHandler) {
    window.removeEventListener('resize', onResizeHandler);
    onResizeHandler = null;
  }

  if (composer) {
    composer.dispose();
    composer = null;
  }
  bloomPass = null;

  if (renderer) {
    renderer.dispose();
    renderer = null;
  }

  if (scene) {
    scene.traverse((obj) => {
      const mesh = obj as THREE.Mesh & { geometry?: THREE.BufferGeometry; material?: THREE.Material | THREE.Material[] };
      mesh.geometry?.dispose?.();
      const mats = Array.isArray(mesh.material) ? mesh.material : mesh.material ? [mesh.material] : [];
      mats.forEach((m) => m.dispose());
    });
    scene = null;
  }

  camera = null;
}

function init() {
  const canvas = canvasRef.value;
  if (!canvas) return;

  const width = window.innerWidth;
  const height = window.innerHeight;

  renderer = new THREE.WebGLRenderer({ canvas, antialias: true, alpha: false });
  renderer.setPixelRatio(Math.min(window.devicePixelRatio, 2));
  renderer.setSize(width, height, false);

  scene = new THREE.Scene();
  // Latar gelap seperti warna laut (biru malam sangat gelap).
  scene.background = new THREE.Color(0x02040c);
  scene.fog = new THREE.FogExp2(0x02040c, 0.05);

  camera = new THREE.PerspectiveCamera(55, width / height, 0.5, 400);
  camera.position.set(0, 1.6, 7);
  camera.lookAt(0, 1.2, 0);

  // ===== Bintang =====
  const starCount = 4000;
  const starPositions = new Float32Array(starCount * 3);
  const starPhases = new Float32Array(starCount);
  const starSizes = new Float32Array(starCount); // magnitudo (0..1)
  const starColors = new Float32Array(starCount * 3);
  const starSpeeds = new Float32Array(starCount);
  // Palet temperatur bintang: dominan HANGAT (emas, kuning, oranye lembut),
  // sedikit putih untuk variasi.
  const palette = [
    [1.0, 0.95, 0.78],  // krem hangat
    [1.0, 0.90, 0.68],  // kuning emas
    [1.0, 0.83, 0.58],  // oranye hangat
    [1.0, 0.78, 0.55],  // amber
    [1.0, 0.97, 0.88],  // putih hangat
  ];
  for (let i = 0; i < starCount; i++) {
    const r = 120 + Math.random() * 40;
    const theta = Math.random() * Math.PI * 2;
    const phi = Math.random() * Math.PI * 0.5; // setengah bola atas
    starPositions[i * 3] = Math.cos(theta) * Math.sin(phi) * r;
    starPositions[i * 3 + 1] = Math.cos(phi) * r + 2;
    starPositions[i * 3 + 2] = Math.sin(theta) * Math.sin(phi) * r;
    starPhases[i] = Math.random() * Math.PI * 2;
    // Magnitudo: mayoritas redup, sedikit yang terang (distribusi miring).
    starSizes[i] = Math.pow(Math.random(), 3.2);
    const c = palette[Math.floor(Math.random() * palette.length)];
    starColors[i * 3] = c[0];
    starColors[i * 3 + 1] = c[1];
    starColors[i * 3 + 2] = c[2];
    starSpeeds[i] = 7.15 + Math.random() * 2.5; // animasi pelan
  }

  const starGeo = new THREE.BufferGeometry();
  starGeo.setAttribute('position', new THREE.BufferAttribute(starPositions, 3));
  starGeo.setAttribute('phase', new THREE.BufferAttribute(starPhases, 1));
  starGeo.setAttribute('aSize', new THREE.BufferAttribute(starSizes, 1));
  starGeo.setAttribute('aColor', new THREE.BufferAttribute(starColors, 3));
  starGeo.setAttribute('aSpeed', new THREE.BufferAttribute(starSpeeds, 1));

  const starMat = new THREE.ShaderMaterial({
    transparent: true,
    depthWrite: false,
    blending: THREE.AdditiveBlending,
    uniforms: {
      uTime: { value: 0 },
      uPixelRatio: { value: Math.min(window.devicePixelRatio, 2) },
    },
    vertexShader: /* glsl */ `
      attribute float phase;
      attribute float aSize;
      attribute vec3 aColor;
      attribute float aSpeed;
      uniform float uTime;
      uniform float uPixelRatio;
      varying float vTwinkle;
      varying vec3 vColor;
      varying float vBright;
      void main() {
        vColor = aColor;
        vBright = aSize;
        // Kedip halus & PELAN per-bintang.
        float tw = 0.8 + 0.2 * sin(uTime * aSpeed + phase);
        vTwinkle = mix(1.0, tw, 0.25 + 0.5 * aSize);
        vec4 mv = modelViewMatrix * vec4(position, 1.0);
        gl_Position = projectionMatrix * mv;
        // Ukuran: redup ~1.2px, terang hingga ~5px, dengan flare twinkle.
        float base = 1.2 + aSize * 3.8;
        gl_PointSize = (base + vTwinkle * aSize * 1.5) * uPixelRatio;
      }
    `,
    fragmentShader: /* glsl */ `
      varying float vTwinkle;
      varying vec3 vColor;
      varying float vBright;
      void main() {
        vec2 uv = gl_PointCoord - 0.5;
        float d = length(uv);
        if (d > 0.5) discard;
        // Inti terang (Gaussian tajam) + halo lembut.
        float core = smoothstep(0.5, 0.0, d * 2.0);
        core = pow(core, 1.8);
        float halo = smoothstep(0.5, 0.0, d) * 0.35;
        float a = (core + halo) * vTwinkle;
        // Bintang sangat terang punya spid/kilau silang lembut (diffraction).
        float spike = 0.0;
        if (vBright > 0.8) {
          float ax = abs(uv.x), ay = abs(uv.y);
          spike = max(smoothstep(0.06, 0.0, ax), smoothstep(0.06, 0.0, ay)) * 0.25;
        }
        a += spike * vTwinkle * (vBright - 0.8) * 5.0;
        gl_FragColor = vec4(vColor * (0.55 + 0.35 * vBright), clamp(a * 0.8, 0.0, 1.0));
      }
    `,
  });

  const stars = new THREE.Points(starGeo, starMat);
  scene.add(stars);

  // ===== Bulan (foto asli, background transparan) =====
  // Tanpa sprite glow terpisah — halo dihasilkan oleh BLOOM dari cahaya bulan
  // sendiri (lebih natural). Bulan pakai additive agar piksel terangnya
  // memicu bloom.
  const moonTex = new THREE.TextureLoader().load('/moon.png');
  moonTex.colorSpace = THREE.SRGBColorSpace;
  const moonMat = new THREE.SpriteMaterial({ map: moonTex, transparent: false, depthWrite: false, depthTest: false, opacity: 1.5, blending: THREE.AdditiveBlending });
  const moon = new THREE.Sprite(moonMat);
  moon.position.set(2.0, 4, -10);
  // Lebih besar lagi.
  moon.scale.set(5.4, 5.4, 1);
  moon.renderOrder = 11;
  scene.add(moon);

  // ===== Laut (plane dengan shader gelombang) =====
  // Segmen sangat rapat agar 24 lapisan riak frekuensi tinggi tertangkap
  // geometri (tidak alias).
  const oceanGeo = new THREE.PlaneGeometry(120, 120, 460, 460);
  oceanGeo.rotateX(-Math.PI / 2);

  const oceanMat = new THREE.ShaderMaterial({
    transparent: false,
    fog: false,
    uniforms: {
      uTime: { value: 0 },
      // Warna laut diselaraskan dengan latar gelap.
      uDeep: { value: new THREE.Color(0x02040c) },
      uHorizon: { value: new THREE.Color(0x050a1a) },
      uMoonPosXZ: { value: new THREE.Vector2(5.7, -40) },
      uMoonColor: { value: new THREE.Color(0xffe08a) },
      uFogColor: { value: new THREE.Color(0x02040c) },
      uFogDensity: { value: 0.05 },
    },
    vertexShader: /* glsl */ `
      uniform float uTime;
      varying float vWaveHeight;
      varying vec3 vWorldPos;
      varying vec3 vNormal;

      float wave(vec2 p, float t) {
        // Pola gelombang: SWELL besar berarah (memanjang cc z / ke horizon)
        // + riak halus superposisi. Frekuensi temporal kelipatan 2π/LOOP (40s).
        float w = 0.0;
        // Swell besar bergerak ke arah kamera (z).
        w += sin(p.y * 0.28 + t * 1.2566) * 0.26;
        w += sin(p.y * 0.52 - t * 1.8850) * 0.16;
        w += sin(p.y * 0.85 + p.x * 0.10 + t * 2.5133) * 0.10;
        // Swell manjang diagonal lembut.
        w += sin((p.y * 0.6 + p.x * 0.18) + t * 2.1991) * 0.09;
        w += sin((p.y * 1.1 - p.x * 0.14) - t * 2.8274) * 0.06;
        // Riak halus (banyak arah) di atas swell.
        w += sin(p.x * 0.9 + p.y * 0.25 + t * 2.5133) * 0.05;
        w += sin(p.y * 1.10 - p.x * 0.20 - t * 2.8274) * 0.045;
        w += sin((p.x + p.y) * 0.70 + t * 3.1416) * 0.04;
        w += sin((p.x * 1.4 - p.y * 0.6) - t * 2.5133) * 0.035;
        w += sin((p.x * 2.1 + p.y * 0.9) + t * 3.4558) * 0.028;
        w += sin(p.x * 1.70 + p.y * 1.20 - t * 3.1416) * 0.03;
        w += sin(p.y * 2.30 - p.x * 0.80 + t * 3.4558) * 0.026;
        w += sin((p.x - p.y) * 1.90 + t * 3.7699) * 0.022;
        w += sin((p.x * 2.7 + p.y * 1.5) - t * 4.0841) * 0.018;
        w += sin((p.x * 1.1 - p.y * 2.6) + t * 3.6128) * 0.016;
        w += sin(p.x * 3.40 + p.y * 2.20 + t * 4.3982) * 0.013;
        w += sin((p.x + p.y) * 2.90 - t * 4.7124) * 0.011;
        w += sin((p.x * 3.9 - p.y * 1.9) + t * 4.0841) * 0.009;
        w += sin(p.x * 4.30 + p.y * 2.70 - t * 4.7124) * 0.008;
        w += sin(p.y * 4.60 - p.x * 1.30 + t * 5.0265) * 0.007;
        w += sin((p.x - p.y) * 3.40 + t * 5.3407) * 0.006;
        w += sin((p.x * 5.1 + p.y * 2.3) - t * 5.0265) * 0.005;
        w += sin((p.x * 2.2 - p.y * 4.8) + t * 5.3407) * 0.004;
        w += sin(p.x * 5.60 + p.y * 3.40 + t * 5.6549) * 0.003;
        w += sin((p.x + p.y) * 4.60 - t * 5.9690) * 0.0025;
        // Riak detail ekstra (frekuensi tinggi) untuk tekstur realistis.
        w += sin(p.x * 6.20 + p.y * 4.10 - t * 6.2832) * 0.0022;
        w += sin(p.y * 7.30 - p.x * 2.40 + t * 6.2832) * 0.0020;
        w += sin((p.x - p.y) * 5.80 + t * 6.5973) * 0.0018;
        w += sin((p.x * 8.1 + p.y * 3.9) - t * 6.5973) * 0.0016;
        w += sin((p.x * 2.8 - p.y * 7.6) + t * 6.9115) * 0.0014;
        w += sin(p.x * 9.40 + p.y * 5.20 - t * 6.9115) * 0.0012;
        w += sin((p.x + p.y) * 8.30 + t * 7.2257) * 0.0011;
        w += sin((p.x * 10.5 - p.y * 6.1) - t * 7.2257) * 0.0009;
        // Lebih tenang lagi: skala global diturunkan.
        return w * 0.2;
      }

      void main() {
        vec3 pos = position;
        // pos.xz karena plane sudah diputar
        float h = wave(pos.xz, uTime);
        pos.y += h;
        vWaveHeight = h;

        // normal via turunan (e lebih kecil: tangkap riak halus frekuensi tinggi)
        float e = 0.12;
        float hx = wave(pos.xz + vec2(e, 0.0), uTime) - wave(pos.xz - vec2(e, 0.0), uTime);
        float hz = wave(pos.xz + vec2(0.0, e), uTime) - wave(pos.xz - vec2(0.0, e), uTime);
        vNormal = normalize(vec3(-hx, 2.0 * e, -hz));

        vec4 world = modelMatrix * vec4(pos, 1.0);
        vWorldPos = world.xyz;
        gl_Position = projectionMatrix * viewMatrix * world;
      }
    `,
    fragmentShader: /* glsl */ `
      uniform vec3 uDeep;
      uniform vec3 uHorizon;
      uniform vec2 uMoonPosXZ;
      uniform vec3 uMoonColor;
      uniform vec3 uFogColor;
      uniform float uFogDensity;
      varying float vWaveHeight;
      varying vec3 vWorldPos;
      varying vec3 vNormal;

      void main() {
        vec3 viewDir = normalize(cameraPosition - vWorldPos);
        vec3 n = normalize(vNormal);
        float ndv = max(dot(n, viewDir), 0.0);
        // Fresnel logam (Schlick): makin miring makin memantulkan.
        float fres = pow(1.0 - ndv, 5.0);

        float horizonMix = smoothstep(0.0, 70.0, length(vWorldPos.xz));

        // ===== PERMUKAAN 100% MENGKILAP (CERMIN) =====
        // Tidak ada komponen difus/matte. Warna dasar = reflektansi cermin.
        vec3 metalBase = vec3(0.0020, 0.0035, 0.009); // logam navy nyaris hitam
        vec3 skyReflect = vec3(0.000, 0.000, 0.008); // langit biru dalam terang
        // Refleksi hampir total bahkan di sudut tegak lurus (100% mengkilap).
        float reflectivity = mix(0.85, 1.0, fres);
        vec3 col = mix(metalBase, skyReflect, reflectivity);
        col = mix(col, skyReflect * 1.0, horizonMix * 0.1);

        // ===== PANTULAN CAERMIN (refleksi vektor) =====
        vec3 lightDir = normalize(vec3(uMoonPosXZ.x, 8.0, uMoonPosXZ.y));
        vec3 halfDir = normalize(lightDir + viewDir);
        float ndh = max(dot(n, halfDir), 0.0);

        // Refleksi cermin: arah pantul view terhadap normal, cek seberapa dekat
        // dengan arah bulan → membentuk pantulan cermin bulan di permukaan air.
        vec3 reflDir = reflect(-viewDir, n);
        float reflToMoon = max(dot(reflDir, lightDir), 0.0);
        // Pantulan cermin tajam + halo lebar (cermin bergelombang).
        float mirrorSharp = pow(reflToMoon, 1400.0);
        float mirrorSoft = pow(reflToMoon, 300.0);

        // Spekular Blinn-Phong — GLOSSY: titik tajam sangat terang.
        float specCore = pow(ndh, 700.0);
        float specGlow = pow(ndh, 48.0);
        vec3 metalTint = vec3(0.90, 0.80, 0.80);

        // Mask jalur bulan.
        float lateral = abs(vWorldPos.x - uMoonPosXZ.x);
        float pathWidth = mix(2.0, 10.0, horizonMix);
        float pathMask = 1.0 - smoothstep(0.0, pathWidth, lateral);

        // Pantulan cermin (dominan) di jalur bulan.
        col += metalTint * mirrorSharp * pathMask * 14.0;
        col += metalTint * mirrorSoft * pathMask * 1.2;

        // Pantulan spekular logam tambahan (glossy) — titik kilau pekat.
        col += metalTint * specCore * pathMask * 4.0;
        col += metalTint * specGlow * pathMask * 0.6;
        // Pendar tipis di sekitar jalur.
        col += metalTint * pathMask * smoothstep(0.0, 0.3, specGlow) * 0.35;

        // Kilau cermin tepi (fresnel × pantulan) — glossy.
        col += metalTint * fres * mirrorSoft * 12.0;

        // Fog eksponensial ke warna langit.
        float dist = length(cameraPosition - vWorldPos);
        float fog = 1.0 - exp(-uFogDensity * uFogDensity * dist * dist);
        col = mix(col, uFogColor, clamp(fog, 0.0, 1.0));

        gl_FragColor = vec4(col, 1.0);
      }
    `,
  });

  const ocean = new THREE.Mesh(oceanGeo, oceanMat);
  ocean.position.y = -6;
  scene.add(ocean);

  // ===== Post-processing: BLOOM =====
  composer = new EffectComposer(renderer);
  composer.setSize(width, height);
  composer.addPass(new RenderPass(scene, camera));

  bloomPass = new UnrealBloomPass(
    new THREE.Vector2(width, height),
    0.15, // strength
    0, // radius (pendar menyebar)
    0.1 // threshold: bulan mekar, laut gelap tidak
  );
  composer.addPass(bloomPass);

  composer.addPass(new OutputPass());

  startTime = performance.now();

  const render = (now: number) => {
    animationId = requestAnimationFrame(render);
    const t = (now - startTime) / 1000;
    clock.value = t;

    // Loop gelombang: waktu dipakai memodulo periode agar fase berulang mulus
    // (semua frekuensi gelombang adalah kelipatan dari periode ini).
    const LOOP = 40.0;
    const waveTime = t % LOOP;

    starMat.uniforms.uTime.value = t;
    oceanMat.uniforms.uTime.value = waveTime;

    // Animasi opacity bulan: berdenyut halus & lambat antara 1.5 dan 1.6
    // dengan periode 8 detik (ω = 2π/8).
    if (moonMat) {
      moonMat.opacity = 1.35 + 0.15 * Math.sin(t * (Math.PI * 2 / 10));
    }

    composer!.render();
  };
  animationId = requestAnimationFrame(render);

  const onResize = () => {
    if (!renderer || !camera) return;
    const w = window.innerWidth;
    const h = window.innerHeight;
    camera.aspect = w / h;
    camera.updateProjectionMatrix();
    renderer.setSize(w, h, false);
    composer?.setSize(w, h);
    starMat.uniforms.uPixelRatio.value = Math.min(window.devicePixelRatio, 2);
  };
  window.addEventListener('resize', onResize);
  onResizeHandler = onResize;

  return render;
}

onMounted(() => {
  const prefersReduced = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  const start = () => {
    try {
      const render = init();
      if (!render) {
        revealed.value = true;
        return;
      }
      if (prefersReduced) {
        if (animationId !== null) cancelAnimationFrame(animationId);
        animationId = null;
        composer?.render();
      }
      requestAnimationFrame(() => {
        requestAnimationFrame(() => {
          window.setTimeout(() => {
            revealed.value = true;
            emit('reveal');
          }, REVEAL_DELAY * 1000);
        });
      });
    } catch (err) {
      console.error('WebGL init failed:', err);
      revealed.value = true;
    }
  };

  start();

  // WebGL context bisa hilang (GPU reset, tab lama tak aktif, scroll jauh
  // dengan banyak layer). Tanpa penanganan, canvas jadi hitam permanen.
  const canvas = canvasRef.value;
  const onContextLost = (e: Event) => {
    e.preventDefault(); // izinkan browser memulihkan context.
    if (animationId !== null) cancelAnimationFrame(animationId);
    animationId = null;
    dispose();
  };
  const onContextRestored = () => {
    // Bangun ulang renderer & scene dari awal lalu lanjutkan render.
    start();
  };
  canvas?.addEventListener('webglcontextlost', onContextLost, false);
  canvas?.addEventListener('webglcontextrestored', onContextRestored, false);

  // Saat tab kembali aktif / halaman dipulihkan, render ulang satu frame
  // dan sesuaikan ukuran (antisipasi context di-reset di background).
  const onVisible = () => {
    if (!document.hidden && renderer) {
      onResizeHandler?.();
    }
  };
  document.addEventListener('visibilitychange', onVisible);
  window.addEventListener('pageshow', onVisible);

  // Simpan untuk dibersihkan.
  contextCleanup = () => {
    canvas?.removeEventListener('webglcontextlost', onContextLost, false);
    canvas?.removeEventListener('webglcontextrestored', onContextRestored, false);
    document.removeEventListener('visibilitychange', onVisible);
    window.removeEventListener('pageshow', onVisible);
  };
});

onBeforeUnmount(() => {
  contextCleanup?.();
  contextCleanup = null;
  dispose();
});
</script>

<template>
  <div class="fixed inset-0">
    <canvas
      ref="canvasRef"
      class="block h-full w-full transition-opacity ease-out"
      :style="{ opacity: revealed ? 1 : 0, transitionDuration: `${REVEAL_DURATION}s` }"
      aria-hidden="true"
    ></canvas>

    <!-- Overlay hitam penuh yang memudar: menutup scene sampai siap, lalu fade-out. -->
    <div
      class="pointer-events-none fixed inset-0 bg-black transition-opacity ease-out will-change-[opacity]"
      :style="{ opacity: revealed ? 0 : 1, transitionDuration: `${REVEAL_DURATION}s` }"
      aria-hidden="true"
    ></div>
  </div>
</template>
