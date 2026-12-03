<script>
  import { onMount } from 'svelte';
  import * as THREE from 'three';
  import { OrbitControls } from 'three/examples/jsm/controls/OrbitControls.js';
  import { GLTFLoader } from 'three/examples/jsm/loaders/GLTFLoader.js';
  import { DRACOLoader } from 'three/examples/jsm/loaders/DRACOLoader.js';
  import { ENV_MODELS, AGENTS, CAMERA_PRESETS, MOOD_COLORS } from './office/officeData.js';

  import Dashboard from './Dashboard.svelte';
  import Performance from './Performance.svelte';
  import Management from './Management.svelte';
  import Backtest from './Backtest.svelte';
  import History from './History.svelte';
  import Logs from './Logs.svelte';
  import Config from './Config.svelte';
  import AdminPanel from './AdminPanel.svelte';
  import SuperAdmin from './SuperAdmin.svelte';

  let {
    coins = [],
    allCoins = [],
    activeCoinIndex = $bindable(0),
    officeBriefing = null,
    onSwitchTo2D,
    onRefreshBriefing,
  } = $props();

  let canvasContainer = $state(null);
  let loadProgress = $state(0);
  let isSceneReady = $state(false);
  let loadError = $state('');

  let selectedAgentId = $state('mixa_strategist');
  let showRightPanel = $state(true);
  let showLabels = $state(true);
  let isWarRoomActive = $state(false);
  let activeCameraKey = $state('overview');
  let activeDrawer = $state(null);

  let labelCoords = $state({});
  let initialBalance = $state(0);
  let isAdmin = $state(false);

  // Ask Agent state
  let questionInput = $state('');
  let isAsking = $state(false);
  let askResult = $state(null);
  let resolvingId = $state('');
  let decisionFeedback = $state('');

  let activeCoin = $derived(coins[activeCoinIndex] || coins[0] || null);
  let totalAsset = $derived.by(() => {
    if (officeBriefing?.total_asset_idr) return officeBriefing.total_asset_idr;
    if (!coins || coins.length === 0) return 0;
    const idr = coins[0].balances?.IDR || 0;
    let crypto = 0;
    for (const c of coins) {
      const sym = c.symbol.split('/')[0];
      crypto += (c.balances?.[sym] || 0) * (c.current_price || 0);
    }
    return idr + crypto;
  });

  let globalPnlPct = $derived.by(() => {
    if (typeof officeBriefing?.global_pnl_pct === 'number') return officeBriefing.global_pnl_pct;
    return initialBalance > 0 ? ((totalAsset - initialBalance) / initialBalance) * 100 : 0;
  });

  let currentMood = $derived(officeBriefing?.mood || (globalPnlPct >= 0.5 ? 'bullish' : 'neutral'));
  let moodMeta = $derived(MOOD_COLORS[currentMood] || MOOD_COLORS.neutral);

  let selectedAgentMeta = $derived(AGENTS.find(a => a.id === selectedAgentId) || AGENTS[1]);
  let selectedAgentLive = $derived(
    officeBriefing?.agents?.find(a => a.id === selectedAgentId) || {
      id: selectedAgentMeta.id,
      name: selectedAgentMeta.name,
      role: selectedAgentMeta.roleTitle,
      state: 'monitoring',
      headline: activeCoin?.mixa_insight || 'Memantau pergerakan pasar Indodax...',
    }
  );

  let recommendations = $derived(officeBriefing?.recommendations || []);

  // Three.js mutable refs
  let cameraRef = null;
  let controlsRef = null;
  let camAnim = null;
  let moodMaterials = [];
  let pitLightRef = null;
  let marketWallCtx = null;
  let marketWallTex = null;
  let tickerCtx = null;
  let tickerTex = null;
  let tickerOffset = 0;

  function focusCamera(presetKey) {
    const preset = CAMERA_PRESETS[presetKey];
    if (!preset || !cameraRef || !controlsRef) return;
    activeCameraKey = presetKey;
    camAnim = {
      startPos: cameraRef.position.clone(),
      startTarget: controlsRef.target.clone(),
      endPos: new THREE.Vector3(...preset.pos),
      endTarget: new THREE.Vector3(...preset.target),
      progress: 0,
    };
  }

  function focusAgent(agentId) {
    selectedAgentId = agentId;
    showRightPanel = true;
    const meta = AGENTS.find(a => a.id === agentId);
    if (!meta || !cameraRef || !controlsRef) return;
    const base = isWarRoomActive ? meta.warRoomPos : meta.homePos;
    const target = new THREE.Vector3(base[0], base[1] + 1.15, base[2]);
    const pos = new THREE.Vector3(
      base[0] + meta.focusOffset[0],
      base[1] + meta.focusOffset[1],
      base[2] + meta.focusOffset[2]
    );
    camAnim = {
      startPos: cameraRef.position.clone(),
      startTarget: controlsRef.target.clone(),
      endPos: pos,
      endTarget: target,
      progress: 0,
    };
  }

  function toggleWarRoom() {
    isWarRoomActive = !isWarRoomActive;
    focusCamera(isWarRoomActive ? 'war_room' : 'overview');
  }

  function redrawMarketWall() {
    if (!marketWallCtx || !marketWallTex) return;
    const ctx = marketWallCtx;
    const w = 1024;
    const h = 768;

    ctx.fillStyle = '#07101f';
    ctx.fillRect(0, 0, w, h);

    // Subtle grid
    ctx.strokeStyle = 'rgba(78, 222, 163, 0.08)';
    ctx.lineWidth = 1;
    for (let x = 0; x < w; x += 64) {
      ctx.beginPath();
      ctx.moveTo(x, 0);
      ctx.lineTo(x, h);
      ctx.stroke();
    }
    for (let y = 0; y < h; y += 64) {
      ctx.beginPath();
      ctx.moveTo(0, y);
      ctx.lineTo(w, y);
      ctx.stroke();
    }

    const coin = activeCoin;
    const sig = coin?.signal || 'HOLD';
    const sigColor = sig === 'BUY' ? '#4edea3' : sig === 'SELL' ? '#ffb3ad' : '#adc6ff';

    ctx.fillStyle = '#4edea3';
    ctx.font = 'bold 28px monospace';
    ctx.fillText('MIXA QUANTUM TERMINAL // LIVE', 44, 62);

    ctx.fillStyle = sigColor;
    ctx.fillRect(w - 230, 28, 186, 48);
    ctx.fillStyle = '#07101f';
    ctx.font = 'bold 26px sans-serif';
    ctx.fillText(sig, w - 170, 61);

    ctx.fillStyle = '#dae2fd';
    ctx.font = 'bold 58px sans-serif';
    ctx.fillText(coin ? coin.symbol : 'BTC/IDR', 44, 150);

    ctx.fillStyle = '#4edea3';
    ctx.font = 'bold 54px monospace';
    const priceStr = coin?.current_price ? `Rp ${Number(coin.current_price).toLocaleString('id-ID')}` : 'Menunggu Data...';
    ctx.fillText(priceStr, 44, 224);

    // Portfolio summary cards
    ctx.fillStyle = 'rgba(23, 31, 51, 0.9)';
    ctx.fillRect(44, 265, 440, 120);
    ctx.fillRect(520, 265, 460, 120);

    ctx.fillStyle = '#94a3b8';
    ctx.font = 'bold 20px monospace';
    ctx.fillText('TOTAL PORTOFOLIO', 68, 304);
    ctx.fillText('GLOBAL P&L', 544, 304);

    ctx.fillStyle = '#dae2fd';
    ctx.font = 'bold 34px monospace';
    ctx.fillText(`Rp ${Math.round(totalAsset).toLocaleString('id-ID')}`, 68, 354);

    ctx.fillStyle = globalPnlPct >= 0 ? '#4edea3' : '#ffb3ad';
    ctx.fillText(`${globalPnlPct >= 0 ? '+' : ''}${globalPnlPct.toFixed(2)}%`, 544, 354);

    // Strategy & AI Insight box
    ctx.fillStyle = 'rgba(19, 27, 46, 0.95)';
    ctx.fillRect(44, 415, w - 88, 250);
    ctx.strokeStyle = sigColor;
    ctx.lineWidth = 3;
    ctx.strokeRect(44, 415, w - 88, 250);

    ctx.fillStyle = '#adc6ff';
    ctx.font = 'bold 22px monospace';
    ctx.fillText(`STRATEGI: ${coin?.strategy || 'MA Crossover'}   |   MODE: ${coin?.mode || 'AUTO'}`, 70, 460);

    ctx.fillStyle = '#dae2fd';
    ctx.font = '24px sans-serif';
    const insight = coin?.mixa_insight || 'Menunggu analisis terbaru dari MIXA AI Strategist...';
    const words = insight.split(' ');
    let line = '';
    let ly = 515;
    for (const wItem of words) {
      const test = line + wItem + ' ';
      if (ctx.measureText(test).width > w - 150) {
        ctx.fillText(line, 70, ly);
        line = wItem + ' ';
        ly += 36;
        if (ly > 640) break;
      } else {
        line = test;
      }
    }
    if (line && ly <= 640) ctx.fillText(line, 70, ly);

    ctx.fillStyle = '#64748b';
    ctx.font = 'bold 18px monospace';
    ctx.fillText('KLIK LAYAR INI UNTUK MEMBUKA CANDLESTICK CHART 2D', 44, 725);

    marketWallTex.needsUpdate = true;
  }

  function redrawTicker(delta) {
    if (!tickerCtx || !tickerTex) return;
    const ctx = tickerCtx;
    const w = 1024;
    const h = 64;
    ctx.fillStyle = '#060b16';
    ctx.fillRect(0, 0, w, h);

    const list = coins.length > 0 ? coins : [{ symbol: 'BTC/IDR', current_price: 0, signal: 'HOLD' }];
    const text = list
      .map(c => `${c.symbol} Rp ${Number(c.current_price || 0).toLocaleString('id-ID')} [${c.signal || 'HOLD'}]`)
      .join('   •   ');

    ctx.font = 'bold 26px monospace';
    const textW = Math.max(400, ctx.measureText(text).width + 120);
    tickerOffset = (tickerOffset + delta * 65) % textW;

    ctx.fillStyle = moodMeta.hex;
    ctx.fillText(text, -tickerOffset, 42);
    ctx.fillText(text, textW - tickerOffset, 42);
    tickerTex.needsUpdate = true;
  }

  $effect(() => {
    // Re-render live Market Wall whenever coin or briefing updates
    activeCoin;
    totalAsset;
    globalPnlPct;
    redrawMarketWall();
  });

  $effect(() => {
    // Update Mood LED color smoothly
    const targetCol = new THREE.Color(moodMeta.hex);
    for (const mat of moodMaterials) {
      if (mat.emissive) mat.emissive.copy(targetCol);
      if (mat.color) mat.color.copy(targetCol);
    }
    if (pitLightRef) {
      pitLightRef.color.copy(targetCol);
    }
  });

  async function askSpecialist(e) {
    e?.preventDefault();
    if (!questionInput.trim() || isAsking) return;
    isAsking = true;
    askResult = null;
    try {
      const res = await fetch('/api/office/ask', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          role: selectedAgentMeta.askRole,
          question: questionInput.trim(),
          symbol: activeCoin?.symbol || null,
        }),
      });
      if (res.ok) {
        const data = await res.json();
        askResult = data.consensus;
      } else {
        askResult = { summary: 'Gagal menghubungi AI Office di server.', sentiment: 'NEUTRAL', confidence: 0 };
      }
    } catch (err) {
      askResult = { summary: 'Koneksi ke server terputus.', sentiment: 'NEUTRAL', confidence: 0 };
    } finally {
      isAsking = false;
    }
  }

  async function resolveRecommendation(rec, approve) {
    resolvingId = rec.id;
    decisionFeedback = '';
    try {
      const res = await fetch('/api/office/decision', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          symbol: rec.symbol,
          action_type: rec.action_type,
          role: rec.role,
          summary: rec.summary,
          approve,
          params: rec.params || {},
        }),
      });
      if (res.ok) {
        const data = await res.json();
        decisionFeedback = data.message || (approve ? 'Keputusan diterapkan.' : 'Usulan diabaikan.');
        if (onRefreshBriefing) await onRefreshBriefing(data.snapshot);
      }
    } catch (err) {
      decisionFeedback = 'Gagal mengirim keputusan ke server.';
    } finally {
      resolvingId = '';
    }
  }

  onMount(() => {
    try {
      const u = JSON.parse(localStorage.getItem('mixa_user'));
      if (u && u.email === 'admin@mixa.ai') isAdmin = true;
    } catch (e) {}

    fetch('/api/config')
      .then(r => (r.ok ? r.json() : null))
      .then(d => {
        if (d?.initial_balance) initialBalance = d.initial_balance;
      })
      .catch(() => {});

    const onKeyDown = e => {
      if (e.key === 'Escape') activeDrawer = null;
    };
    window.addEventListener('keydown', onKeyDown);

    if (!canvasContainer) return () => window.removeEventListener('keydown', onKeyDown);

    // === THREE.JS SCENE INIT ===
    const scene = new THREE.Scene();
    scene.background = new THREE.Color('#091122');
    scene.fog = new THREE.FogExp2('#091122', 0.012);

    const width = canvasContainer.clientWidth || window.innerWidth;
    const height = canvasContainer.clientHeight || window.innerHeight;

    const camera = new THREE.PerspectiveCamera(42, width / height, 0.1, 140);
    camera.position.set(...CAMERA_PRESETS.overview.pos);
    cameraRef = camera;

    const renderer = new THREE.WebGLRenderer({ antialias: true, powerPreference: 'high-performance' });
    renderer.setSize(width, height);
    renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
    renderer.toneMapping = THREE.ACESFilmicToneMapping;
    renderer.toneMappingExposure = 1.15;
    canvasContainer.appendChild(renderer.domElement);

    const controls = new OrbitControls(camera, renderer.domElement);
    controls.target.set(...CAMERA_PRESETS.overview.target);
    controls.enableDamping = true;
    controls.dampingFactor = 0.06;
    controls.maxPolarAngle = Math.PI / 2.04;
    controls.minDistance = 2.5;
    controls.maxDistance = 44;
    controls.update();
    controlsRef = controls;

    // Lighting matching Blender EEVEE Dark Institutional setup
    const hemiLight = new THREE.HemisphereLight('#adc6ff', '#0b1326', 1.25);
    scene.add(hemiLight);

    const dirLight = new THREE.DirectionalLight('#f4f8ff', 1.75);
    dirLight.position.set(16, 26, 14);
    scene.add(dirLight);

    const mezzLight = new THREE.PointLight('#ffdca8', 18, 16, 1.4);
    mezzLight.position.set(0, 4.4, -7.2);
    scene.add(mezzLight);

    const pitLight = new THREE.PointLight('#4edea3', 16, 18, 1.5);
    pitLight.position.set(-2.0, 4.0, 2.0);
    scene.add(pitLight);
    pitLightRef = pitLight;

    const warLight = new THREE.PointLight('#f59e0b', 16, 12, 1.5);
    warLight.position.set(10.1, 3.0, -0.9);
    scene.add(warLight);

    const srvLight = new THREE.PointLight('#7dd3fc', 16, 12, 1.5);
    srvLight.position.set(10.8, 3.0, -7.2);
    scene.add(srvLight);

    // Dynamic Live Center Market Wall Plane (faces +X into Trading Pit)
    const wallCanvas = document.createElement('canvas');
    wallCanvas.width = 1024;
    wallCanvas.height = 768;
    marketWallCtx = wallCanvas.getContext('2d');
    marketWallTex = new THREE.CanvasTexture(wallCanvas);
    marketWallTex.colorSpace = THREE.SRGBColorSpace;
    const wallOverlay = new THREE.Mesh(
      new THREE.PlaneGeometry(3.3, 2.55),
      new THREE.MeshBasicMaterial({ map: marketWallTex })
    );
    wallOverlay.position.set(-13.38, 2.45, 1.35);
    wallOverlay.rotation.y = Math.PI / 2;
    wallOverlay.userData = { clickAction: 'open_market_wall' };
    scene.add(wallOverlay);
    redrawMarketWall();

    // Dynamic Live Ticker Ribbon Plane along Mezzanine Front Fascia (faces +Z into Trading Pit)
    const tickCanvas = document.createElement('canvas');
    tickCanvas.width = 1024;
    tickCanvas.height = 64;
    tickerCtx = tickCanvas.getContext('2d');
    tickerTex = new THREE.CanvasTexture(tickCanvas);
    tickerTex.colorSpace = THREE.SRGBColorSpace;
    const tickerOverlay = new THREE.Mesh(
      new THREE.PlaneGeometry(14.0, 0.22),
      new THREE.MeshBasicMaterial({ map: tickerTex })
    );
    tickerOverlay.position.set(0, 2.40, -4.64);
    scene.add(tickerOverlay);
    redrawTicker(0);

    // GLTF + Draco Loaders
    const dracoLoader = new DRACOLoader();
    dracoLoader.setDecoderPath('/draco/');
    const gltfLoader = new GLTFLoader();
    gltfLoader.setDRACOLoader(dracoLoader);

    const totalAssets = ENV_MODELS.length + AGENTS.length;
    let loadedAssets = 0;
    const agentInstances = {};
    const clickableMeshes = [wallOverlay];

    const markLoaded = () => {
      loadedAssets += 1;
      loadProgress = Math.round((loadedAssets / totalAssets) * 100);
      if (loadedAssets >= totalAssets) {
        isSceneReady = true;
      }
    };

    // Load 3 Environment GLBs
    for (const url of ENV_MODELS) {
      gltfLoader.load(
        url,
        gltf => {
          gltf.scene.traverse(obj => {
            if (obj.isMesh) {
              const matsArr = Array.isArray(obj.material) ? obj.material : [obj.material];
              for (const m of matsArr) {
                if (m && m.name && m.name.includes('Mood_LED_Bullish')) {
                  moodMaterials.push(m);
                }
              }
              if (obj.name.includes('MarketWall') || obj.name.includes('MarketDisplays')) {
                obj.userData.clickAction = 'open_market_wall';
                clickableMeshes.push(obj);
              }
            }
          });
          scene.add(gltf.scene);
          markLoaded();
        },
        undefined,
        err => {
          console.error('Error loading env model:', url, err);
          loadError = `Gagal memuat ${url}`;
          markLoaded();
        }
      );
    }

    // Load 7 Character GLBs
    for (const spec of AGENTS) {
      gltfLoader.load(
        spec.glb,
        gltf => {
          const root = gltf.scene;
          root.position.set(...spec.homePos);
          root.rotation.y = spec.homeRotY;

          const parts = {};
          root.traverse(obj => {
            if (obj.name.endsWith('_Torso')) parts.torso = obj;
            else if (obj.name.endsWith('_Head')) parts.head = obj;
            else if (obj.name.endsWith('_Arm_L')) parts.armL = obj;
            else if (obj.name.endsWith('_Arm_R')) parts.armR = obj;
            else if (obj.name.endsWith('_Leg_L')) parts.legL = obj;
            else if (obj.name.endsWith('_Leg_R')) parts.legR = obj;

            if (obj.isMesh) {
              obj.userData.agentId = spec.id;
              clickableMeshes.push(obj);
            }
          });

          parts.baseHipY = parts.torso ? parts.torso.position.y : 0.84;
          parts.baseLegLY = parts.legL ? parts.legL.position.y : 0.84;
          parts.baseLegRY = parts.legR ? parts.legR.position.y : 0.84;

          scene.add(root);
          agentInstances[spec.id] = { spec, root, parts };
          markLoaded();
        },
        undefined,
        err => {
          console.error('Error loading char model:', spec.glb, err);
          markLoaded();
        }
      );
    }

    // Raycaster pointer click (distinguish click vs orbit drag)
    const raycaster = new THREE.Raycaster();
    const pointer = new THREE.Vector2();
    let downPos = { x: 0, y: 0 };

    const onPointerDown = e => {
      downPos = { x: e.clientX, y: e.clientY };
    };

    const onPointerUp = e => {
      const dist = Math.hypot(e.clientX - downPos.x, e.clientY - downPos.y);
      if (dist > 6) return;
      const rect = renderer.domElement.getBoundingClientRect();
      pointer.x = ((e.clientX - rect.left) / rect.width) * 2 - 1;
      pointer.y = -((e.clientY - rect.top) / rect.height) * 2 + 1;
      raycaster.setFromCamera(pointer, camera);
      const hits = raycaster.intersectObjects(clickableMeshes, true);
      if (hits.length > 0) {
        let obj = hits[0].object;
        while (obj) {
          if (obj.userData?.agentId) {
            focusAgent(obj.userData.agentId);
            return;
          }
          if (obj.userData?.clickAction === 'open_market_wall') {
            activeDrawer = 'dashboard';
            return;
          }
          obj = obj.parent;
        }
      }
    };

    renderer.domElement.addEventListener('pointerdown', onPointerDown);
    renderer.domElement.addEventListener('pointerup', onPointerUp);

    const onResize = () => {
      if (!canvasContainer) return;
      const w = canvasContainer.clientWidth || window.innerWidth;
      const h = canvasContainer.clientHeight || window.innerHeight;
      camera.aspect = w / h;
      camera.updateProjectionMatrix();
      renderer.setSize(w, h);
    };
    window.addEventListener('resize', onResize);

    // Animation Loop
    const clock = new THREE.Clock();
    let animId = 0;
    let tickerAccum = 0;
    const tmpVec = new THREE.Vector3();

    const animate = () => {
      animId = requestAnimationFrame(animate);
      const dt = Math.min(clock.getDelta(), 0.05);
      const elapsed = clock.elapsedTime;

      // Update live ticker at ~20fps for crisp scroll & low CPU
      tickerAccum += dt;
      if (tickerAccum >= 0.05) {
        redrawTicker(tickerAccum);
        tickerAccum = 0;
      }

      // Smooth camera transition
      if (camAnim) {
        camAnim.progress = Math.min(1, camAnim.progress + dt * 1.8);
        const ease = 1 - Math.pow(1 - camAnim.progress, 3);
        camera.position.lerpVectors(camAnim.startPos, camAnim.endPos, ease);
        controls.target.lerpVectors(camAnim.startTarget, camAnim.endTarget, ease);
        if (camAnim.progress >= 1) camAnim = null;
      }

      controls.update();

      // Procedural Agent Movement & Limb Animations
      const nextLabels = {};
      const rw = renderer.domElement.clientWidth;
      const rh = renderer.domElement.clientHeight;

      for (const spec of AGENTS) {
        const inst = agentInstances[spec.id];
        if (!inst) continue;
        const { root, parts } = inst;

        const targetArr = isWarRoomActive ? spec.warRoomPos : spec.homePos;
        const targetRot = isWarRoomActive ? spec.warRoomRotY : spec.homeRotY;
        const targetVec = tmpVec.set(targetArr[0], targetArr[1], targetArr[2]);
        const dist = root.position.distanceTo(targetVec);

        if (dist > 0.06) {
          // Walk cycle toward destination
          const dx = targetVec.x - root.position.x;
          const dz = targetVec.z - root.position.z;
          const moveYaw = Math.atan2(-dx, -dz);
          root.rotation.y = moveYaw;
          root.position.lerp(targetVec, Math.min(1, dt * 2.2));

          const walkPhase = elapsed * 8.5 + spec.homePos[0];
          if (parts.torso) {
            parts.torso.position.y = parts.baseHipY + Math.abs(Math.sin(walkPhase)) * 0.02;
            parts.torso.rotation.x = -0.05;
          }
          if (parts.legL) {
            parts.legL.position.y = parts.baseLegLY;
            parts.legL.rotation.x = Math.sin(walkPhase) * 0.45;
          }
          if (parts.legR) {
            parts.legR.position.y = parts.baseLegRY;
            parts.legR.rotation.x = -Math.sin(walkPhase) * 0.45;
          }
          if (parts.armL) parts.armL.rotation.x = -Math.sin(walkPhase) * 0.35;
          if (parts.armR) parts.armR.rotation.x = Math.sin(walkPhase) * 0.35;
        } else {
          root.position.copy(targetVec);
          // Smoothly face target orientation
          let diff = targetRot - root.rotation.y;
          while (diff > Math.PI) diff -= Math.PI * 2;
          while (diff < -Math.PI) diff += Math.PI * 2;
          root.rotation.y += diff * Math.min(1, dt * 6);

          const phase = elapsed * 2.2 + spec.homePos[2];
          if (!isWarRoomActive && spec.defaultPose === 'seated_typing') {
            if (parts.torso) {
              parts.torso.position.y = parts.baseHipY - 0.34;
              parts.torso.rotation.x = -0.08;
            }
            if (parts.legL) {
              parts.legL.position.y = parts.baseLegLY - 0.34;
              parts.legL.rotation.x = 1.38;
            }
            if (parts.legR) {
              parts.legR.position.y = parts.baseLegRY - 0.34;
              parts.legR.rotation.x = 1.38;
            }
            if (parts.armL) parts.armL.rotation.x = 0.94 + Math.sin(elapsed * 9.0 + spec.homePos[0]) * 0.08;
            if (parts.armR) parts.armR.rotation.x = 0.94 + Math.cos(elapsed * 9.5 + spec.homePos[0]) * 0.08;
            if (parts.head) parts.head.rotation.y = Math.sin(phase * 0.5) * 0.14;
          } else {
            if (parts.torso) {
              parts.torso.position.y = parts.baseHipY + Math.sin(phase) * 0.008;
              parts.torso.rotation.x = 0;
            }
            if (parts.legL) {
              parts.legL.position.y = parts.baseLegLY;
              parts.legL.rotation.x = 0;
            }
            if (parts.legR) {
              parts.legR.position.y = parts.baseLegRY;
              parts.legR.rotation.x = 0;
            }
            const liveAgent = officeBriefing?.agents?.find(a => a.id === spec.id);
            const isAlert = liveAgent?.state === 'alert' || liveAgent?.state === 'executing';
            if (parts.armR) parts.armR.rotation.x = (isWarRoomActive || isAlert ? 0.96 : 0.72) + Math.sin(phase) * 0.05;
            if (parts.armL) parts.armL.rotation.x = (isWarRoomActive ? 0.45 : 0.14) + Math.cos(phase) * 0.04;
            if (parts.head) parts.head.rotation.y = Math.sin(phase * 0.4) * 0.12;
          }
        }

        // Project 2D screen label above head
        if (showLabels) {
          const headY = !isWarRoomActive && spec.defaultPose === 'seated_typing' ? 1.55 : 1.95;
          const proj = new THREE.Vector3(root.position.x, root.position.y + headY, root.position.z);
          proj.project(camera);
          const visible = proj.z < 1 && proj.x >= -0.95 && proj.x <= 0.95 && proj.y >= -0.92 && proj.y <= 0.92;
          nextLabels[spec.id] = {
            x: (proj.x * 0.5 + 0.5) * rw,
            y: (-proj.y * 0.5 + 0.5) * rh,
            visible,
          };
        }
      }

      if (showLabels) labelCoords = nextLabels;

      renderer.render(scene, camera);
    };
    animate();

    return () => {
      cancelAnimationFrame(animId);
      window.removeEventListener('keydown', onKeyDown);
      window.removeEventListener('resize', onResize);
      renderer.domElement.removeEventListener('pointerdown', onPointerDown);
      renderer.domElement.removeEventListener('pointerup', onPointerUp);
      controls.dispose();
      dracoLoader.dispose();
      marketWallTex?.dispose();
      tickerTex?.dispose();
      renderer.dispose();
      if (renderer.domElement.parentNode) {
        renderer.domElement.parentNode.removeChild(renderer.domElement);
      }
    };
  });
</script>

<div class="relative w-screen h-screen overflow-hidden bg-[#091122] select-none">
  <!-- LAYER 0: FULLSCREEN THREE.JS VIEWPORT -->
  <div bind:this={canvasContainer} class="absolute inset-0 w-full h-full"></div>

  <!-- LOADING OVERLAY -->
  {#if !isSceneReady}
    <div class="absolute inset-0 z-50 bg-[#091122]/95 backdrop-blur-xl flex flex-col items-center justify-center p-6">
      <div class="w-16 h-16 rounded-2xl bg-primary/15 border border-primary/40 flex items-center justify-center mb-5 animate-pulse">
        <span class="material-symbols-outlined text-primary text-4xl">domain</span>
      </div>
      <h2 class="text-2xl font-black text-on-surface tracking-tight mb-2">Memuat MIXA 3D Trading Office...</h2>
      <p class="text-sm text-on-surface-variant mb-6">Menyiapkan lantai trading, Giant Market Wall, & 7 tim spesialis ({loadProgress}%)</p>
      <div class="w-72 h-2 bg-white/10 rounded-full overflow-hidden">
        <div class="h-full bg-primary transition-all duration-300" style="width: {loadProgress}%"></div>
      </div>
      {#if loadError}
        <p class="text-xs text-error mt-4">{loadError}</p>
      {/if}
    </div>
  {/if}

  <!-- FLOATING 2D AGENT BADGES OVER 3D HEADS -->
  {#if showLabels && isSceneReady && !activeDrawer}
    <div class="pointer-events-none fixed inset-0 z-10 overflow-hidden">
      {#each AGENTS as spec}
        {@const pos = labelCoords[spec.id]}
        {@const live = officeBriefing?.agents?.find(a => a.id === spec.id)}
        {#if pos?.visible}
          <button
            class="pointer-events-auto absolute -translate-x-1/2 -translate-y-full px-2.5 py-1 rounded-lg border backdrop-blur-md transition-transform hover:scale-105 flex items-center gap-1.5 text-[11px] font-bold shadow-lg cursor-pointer
              {selectedAgentId === spec.id
                ? 'bg-primary/25 border-primary text-white'
                : live?.state === 'alert'
                ? 'bg-amber-500/20 border-amber-400/60 text-amber-200'
                : 'bg-[#0b1326]/80 border-white/15 text-on-surface'}"
            style="left: {pos.x}px; top: {pos.y}px;"
            onclick={() => focusAgent(spec.id)}
          >
            <span
              class="w-2 h-2 rounded-full shrink-0"
              style="background-color: {live?.state === 'alert' ? '#f59e0b' : spec.color};"
            ></span>
            <span>{spec.name}</span>
          </button>
        {/if}
      {/each}
    </div>
  {/if}

  <!-- LAYER 1A: TOP COMMAND BAR -->
  <header class="fixed top-3 left-3 right-3 z-20 flex flex-wrap items-center justify-between gap-3 pointer-events-none">
    <div class="pointer-events-auto glass rounded-xl px-4 py-2.5 flex items-center gap-4 border border-white/10">
      <div class="flex items-center gap-2.5">
        <div class="w-8 h-8 rounded-lg bg-primary/20 border border-primary/40 flex items-center justify-center">
          <span class="material-symbols-outlined text-primary text-[18px]">candlestick_chart</span>
        </div>
        <div>
          <div class="text-sm font-black tracking-tight text-white leading-none">MIXA 3D OFFICE</div>
          <div class="text-[10px] font-mono text-on-surface-variant mt-0.5">Quant Trading Floor</div>
        </div>
      </div>

      <div class="h-7 w-px bg-white/10 hidden sm:block"></div>

      <div class="hidden sm:flex items-center gap-4 text-xs">
        <div>
          <span class="text-on-surface-variant block text-[10px] uppercase">Total Aset</span>
          <span class="font-mono font-bold text-white">Rp {Math.round(totalAsset).toLocaleString('id-ID')}</span>
        </div>
        <div>
          <span class="text-on-surface-variant block text-[10px] uppercase">Global P&L</span>
          <span class="font-mono font-bold {globalPnlPct >= 0 ? 'text-primary' : 'text-secondary'}">
            {globalPnlPct >= 0 ? '+' : ''}{globalPnlPct.toFixed(2)}%
          </span>
        </div>
      </div>

      <!-- Coin quick switcher -->
      {#if coins.length > 0}
        <div class="hidden md:flex items-center gap-1 ml-2">
          {#each coins.slice(0, 4) as c, idx}
            <button
              onclick={() => (activeCoinIndex = idx)}
              class="px-2.5 py-1 rounded-lg text-[11px] font-mono font-bold transition-colors cursor-pointer
                {activeCoinIndex === idx ? 'bg-primary text-on-primary' : 'bg-white/5 text-on-surface-variant hover:text-white'}"
            >
              {c.symbol.replace('/IDR', '')}
            </button>
          {/each}
        </div>
      {/if}
    </div>

    <div class="pointer-events-auto flex items-center gap-2 flex-wrap">
      <div class="glass px-3 py-2 rounded-xl border text-[11px] font-mono font-bold flex items-center gap-2 {moodMeta.badgeClass}">
        <span class="w-2 h-2 rounded-full animate-pulse" style="background-color: {moodMeta.hex};"></span>
        <span>{moodMeta.label}</span>
        {#if recommendations.length > 0}
          <span class="bg-amber-500 text-black px-1.5 py-0.5 rounded text-[10px] font-black">{recommendations.length} USULAN</span>
        {/if}
      </div>

      <button
        onclick={toggleWarRoom}
        class="px-3.5 py-2 rounded-xl text-xs font-bold flex items-center gap-1.5 transition-all cursor-pointer border
          {isWarRoomActive
            ? 'bg-amber-500 text-black border-amber-400 shadow-[0_0_20px_rgba(245,158,11,0.4)]'
            : 'glass text-amber-300 border-amber-400/30 hover:bg-amber-500/20'}"
      >
        <span class="material-symbols-outlined text-[16px]">groups</span>
        <span>{isWarRoomActive ? 'Bubarkan Rapat' : 'Rapat War Room'}</span>
      </button>

      <button
        onclick={() => (showLabels = !showLabels)}
        class="glass px-2.5 py-2 rounded-xl text-xs font-bold text-on-surface-variant hover:text-white border border-white/10 cursor-pointer"
        title="Tampilkan/Sembunyikan Label Karyawan"
      >
        <span class="material-symbols-outlined text-[16px]">{showLabels ? 'label' : 'label_off'}</span>
      </button>

      <button
        onclick={() => (showRightPanel = !showRightPanel)}
        class="glass px-3 py-2 rounded-xl text-xs font-bold text-primary border border-primary/30 hover:bg-primary/15 cursor-pointer flex items-center gap-1"
      >
        <span class="material-symbols-outlined text-[16px]">psychology</span>
        <span>Panel Tim</span>
      </button>

      <button
        onclick={onSwitchTo2D}
        class="bg-surface-container-high hover:bg-white/15 text-white px-3.5 py-2 rounded-xl text-xs font-bold border border-white/15 flex items-center gap-1.5 cursor-pointer"
      >
        <span class="material-symbols-outlined text-[16px]">dashboard</span>
        <span>2D Classic</span>
      </button>

      <button
        onclick={() => {
          localStorage.removeItem('mixa_token');
          window.location.reload();
        }}
        class="glass px-2.5 py-2 rounded-xl text-error border border-error/20 hover:bg-error/15 cursor-pointer"
        title="Logout"
      >
        <span class="material-symbols-outlined text-[16px]">logout</span>
      </button>
    </div>
  </header>

  <!-- LAYER 1B: RIGHT INTERACTIVE SPECIALIST & DECISION PANEL -->
  {#if showRightPanel && !activeDrawer}
    <aside class="fixed top-20 right-3 bottom-20 w-96 max-w-[calc(100vw-1.5rem)] z-20 glass rounded-2xl border border-white/15 flex flex-col overflow-hidden shadow-2xl">
      <!-- Selected Agent Header -->
      <div class="p-4 border-b border-white/10 bg-surface-container-lowest/70 flex items-start justify-between gap-2">
        <div>
          <div class="flex items-center gap-2">
            <span class="w-2.5 h-2.5 rounded-full" style="background-color: {selectedAgentMeta.color};"></span>
            <h3 class="text-sm font-black text-white">{selectedAgentMeta.name}</h3>
            <span class="text-[10px] font-mono uppercase px-1.5 py-0.5 rounded bg-white/10 text-primary">
              {selectedAgentLive.state || 'monitoring'}
            </span>
          </div>
          <p class="text-[11px] text-on-surface-variant mt-0.5">{selectedAgentMeta.roleTitle}</p>
        </div>
        <button onclick={() => (showRightPanel = false)} class="text-on-surface-variant hover:text-white cursor-pointer">
          <span class="material-symbols-outlined text-[18px]">close</span>
        </button>
      </div>

      <!-- Quick Specialist Switcher -->
      <div class="px-3 py-2 border-b border-white/10 flex gap-1.5 overflow-x-auto">
        {#each AGENTS as ag}
          <button
            onclick={() => focusAgent(ag.id)}
            class="px-2 py-1 rounded-md text-[10px] font-bold whitespace-nowrap cursor-pointer transition-colors
              {selectedAgentId === ag.id ? 'bg-primary text-on-primary' : 'bg-white/5 text-on-surface-variant hover:text-white'}"
          >
            {ag.name}
          </button>
        {/each}
      </div>

      <div class="flex-1 overflow-y-auto p-4 space-y-4">
        <!-- Live Specialist Report -->
        <div class="bg-surface-container/80 rounded-xl p-3.5 border border-white/10">
          <div class="flex items-center justify-between mb-1.5">
            <span class="text-[10px] font-mono uppercase tracking-wider text-primary font-bold">Laporan Langsung</span>
            <button
              onclick={() => (activeDrawer = selectedAgentMeta.drawerTarget)}
              class="text-[10px] text-tertiary hover:underline font-bold cursor-pointer"
            >
              Buka Modul 2D →
            </button>
          </div>
          <p class="text-xs text-on-surface leading-relaxed">{selectedAgentLive.headline}</p>
        </div>

        <!-- Pending Recommendations / Decisions -->
        <div>
          <div class="flex items-center justify-between mb-2">
            <h4 class="text-xs font-black uppercase tracking-wider text-amber-300 flex items-center gap-1.5">
              <span class="material-symbols-outlined text-[15px]">gavel</span>
              Usulan Keputusan ({recommendations.length})
            </h4>
          </div>

          {#if decisionFeedback}
            <div class="mb-2 p-2.5 rounded-lg bg-primary/15 border border-primary/30 text-primary text-xs">
              {decisionFeedback}
            </div>
          {/if}

          {#if recommendations.length === 0}
            <div class="p-3 rounded-xl bg-white/5 border border-white/5 text-xs text-on-surface-variant">
              Belum ada anomali atau usulan mendesak. Seluruh parameter bot dalam kondisi terkendali.
            </div>
          {:else}
            <div class="space-y-2.5">
              {#each recommendations as rec}
                <div class="p-3 rounded-xl bg-surface-container/90 border border-white/10 space-y-2">
                  <div class="flex items-center justify-between gap-2">
                    <span class="text-[10px] font-mono font-bold text-amber-300 uppercase">{rec.role} • {rec.symbol}</span>
                  </div>
                  <p class="text-xs font-bold text-white">{rec.title}</p>
                  <p class="text-[11px] text-on-surface-variant leading-snug">{rec.summary}</p>
                  <div class="flex gap-2 pt-1">
                    <button
                      disabled={resolvingId === rec.id}
                      onclick={() => resolveRecommendation(rec, true)}
                      class="flex-1 bg-primary text-on-primary text-[11px] font-bold py-1.5 rounded-lg hover:bg-primary/90 cursor-pointer disabled:opacity-50"
                    >
                      Setujui & Terapkan
                    </button>
                    <button
                      disabled={resolvingId === rec.id}
                      onclick={() => resolveRecommendation(rec, false)}
                      class="px-3 bg-white/5 text-on-surface-variant text-[11px] font-bold py-1.5 rounded-lg hover:bg-white/10 cursor-pointer disabled:opacity-50"
                    >
                      Abaikan
                    </button>
                  </div>
                </div>
              {/each}
            </div>
          {/if}
        </div>

        <!-- Ask Specialist (Interactive AI Consensus) -->
        <div class="pt-2 border-t border-white/10">
          <h4 class="text-xs font-black uppercase tracking-wider text-tertiary mb-2 flex items-center gap-1.5">
            <span class="material-symbols-outlined text-[15px]">forum</span>
            Konsultasi Keputusan ({selectedAgentMeta.name})
          </h4>
          <form onsubmit={askSpecialist} class="flex gap-2">
            <input
              type="text"
              bind:value={questionInput}
              placeholder="Tanya kondisi market / apakah layak entry?"
              class="flex-1 bg-surface-container-lowest border border-white/15 rounded-lg px-3 py-2 text-xs text-white focus:outline-none focus:border-primary"
            />
            <button
              type="submit"
              disabled={isAsking || !questionInput.trim()}
              class="bg-tertiary text-black px-3 py-2 rounded-lg text-xs font-bold hover:bg-tertiary/90 disabled:opacity-50 cursor-pointer"
            >
              {isAsking ? '...' : 'Tanya'}
            </button>
          </form>

          {#if askResult}
            <div class="mt-3 p-3 rounded-xl bg-surface-container-lowest border border-tertiary/30 space-y-2 text-xs">
              <div class="flex items-center justify-between">
                <span class="font-mono font-bold text-primary">{askResult.sentiment} ({askResult.confidence}%)</span>
                {#if askResult.agent_votes}
                  <span class="text-[10px] font-mono text-on-surface-variant">
                    T:{askResult.agent_votes.technical_trader} • N:{askResult.agent_votes.news_scout} • R:{askResult.agent_votes.risk_officer}
                  </span>
                {/if}
              </div>
              <p class="text-on-surface leading-relaxed">{askResult.summary}</p>
              {#if askResult.recommended_action}
                <p class="text-[11px] text-primary font-semibold">Aksi: {askResult.recommended_action}</p>
              {/if}
              {#if askResult.risk_note}
                <p class="text-[11px] text-amber-300">Risiko: {askResult.risk_note}</p>
              {/if}
            </div>
          {/if}
        </div>
      </div>
    </aside>
  {/if}

  <!-- LAYER 1C: BOTTOM CAMERA & MODULE DOCK -->
  <nav class="fixed bottom-3 left-3 right-3 z-20 flex flex-wrap items-center justify-between gap-2 pointer-events-none">
    <!-- Camera Presets -->
    <div class="pointer-events-auto glass rounded-xl p-1.5 flex items-center gap-1 border border-white/10 overflow-x-auto max-w-full">
      {#each Object.entries(CAMERA_PRESETS) as [key, cam]}
        <button
          onclick={() => focusCamera(key)}
          class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold whitespace-nowrap transition-colors cursor-pointer
            {activeCameraKey === key ? 'bg-primary text-on-primary' : 'text-on-surface-variant hover:text-white hover:bg-white/5'}"
        >
          {cam.label}
        </button>
      {/each}
    </div>

    <!-- 2D Module Drawers -->
    <div class="pointer-events-auto glass rounded-xl p-1.5 flex items-center gap-1 border border-white/10 overflow-x-auto max-w-full">
      {#each [
        { id: 'dashboard', label: 'Chart 2D', icon: 'candlestick_chart' },
        { id: 'performance', label: 'Portofolio', icon: 'pie_chart' },
        { id: 'management', label: 'Bot Manager', icon: 'precision_manufacturing' },
        { id: 'backtest', label: 'Backtest', icon: 'science' },
        { id: 'history', label: 'History', icon: 'receipt_long' },
        { id: 'logs', label: 'Logs', icon: 'terminal' },
        { id: 'config', label: 'Config', icon: 'settings' },
      ] as mod}
        <button
          onclick={() => (activeDrawer = activeDrawer === mod.id ? null : mod.id)}
          class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold flex items-center gap-1 whitespace-nowrap cursor-pointer transition-colors
            {activeDrawer === mod.id ? 'bg-tertiary text-black' : 'text-on-surface-variant hover:text-white hover:bg-white/5'}"
        >
          <span class="material-symbols-outlined text-[15px]">{mod.icon}</span>
          <span>{mod.label}</span>
        </button>
      {/each}
      {#if isAdmin}
        <button
          onclick={() => (activeDrawer = activeDrawer === 'superadmin' ? null : 'superadmin')}
          class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-amber-300 hover:bg-amber-500/15 cursor-pointer"
        >
          SuperAdmin
        </button>
        <button
          onclick={() => (activeDrawer = activeDrawer === 'admin' ? null : 'admin')}
          class="px-2.5 py-1.5 rounded-lg text-[11px] font-bold text-amber-300 hover:bg-amber-500/15 cursor-pointer"
        >
          Users
        </button>
      {/if}
    </div>
  </nav>

  <!-- LAYER 2: SLIDE-OVER 2D GLASS DRAWER (SHARP TRADING INSTRUMENTS) -->
  {#if activeDrawer}
    <div class="fixed inset-0 z-40 bg-black/60 backdrop-blur-sm flex items-center justify-center p-4 sm:p-6">
      <div class="w-full max-w-6xl max-h-[88vh] glass rounded-2xl border border-white/15 flex flex-col overflow-hidden shadow-2xl">
        <div class="px-5 py-3.5 border-b border-white/10 bg-surface-container-lowest/90 flex items-center justify-between">
          <div class="flex items-center gap-2">
            <span class="material-symbols-outlined text-primary">analytics</span>
            <span class="font-bold text-sm uppercase tracking-wider text-white">{activeDrawer}</span>
            {#if activeCoin}
              <span class="text-xs font-mono text-primary bg-primary/10 px-2 py-0.5 rounded">{activeCoin.symbol}</span>
            {/if}
          </div>
          <button
            onclick={() => (activeDrawer = null)}
            class="px-3 py-1 rounded-lg bg-white/10 hover:bg-white/20 text-xs font-bold text-white cursor-pointer"
          >
            Tutup (ESC)
          </button>
        </div>
        <div class="flex-1 overflow-y-auto p-5">
          {#if activeDrawer === 'dashboard' && activeCoin}
            <Dashboard coin={activeCoin} {coins} />
          {:else if activeDrawer === 'performance'}
            <Performance />
          {:else if activeDrawer === 'management'}
            <Management coins={allCoins.length > 0 ? allCoins : coins} />
          {:else if activeDrawer === 'backtest'}
            <Backtest coins={allCoins.length > 0 ? allCoins : coins} />
          {:else if activeDrawer === 'history' && activeCoin}
            <History coin={activeCoin} />
          {:else if activeDrawer === 'logs'}
            <Logs />
          {:else if activeDrawer === 'config'}
            <Config />
          {:else if activeDrawer === 'superadmin'}
            <SuperAdmin />
          {:else if activeDrawer === 'admin'}
            <AdminPanel />
          {:else}
            <div class="p-8 text-center text-on-surface-variant">
              Belum ada koin aktif. Buka menu <strong>Bot Manager</strong> untuk mengaktifkan koin.
            </div>
          {/if}
        </div>
      </div>
    </div>
  {/if}
</div>
