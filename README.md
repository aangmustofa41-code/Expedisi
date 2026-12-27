# Expedisi<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Ekspedisi Harta Karun 3D</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/three.js/r128/three.min.js"></script>
    <style>
        html, body {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background: #0f172a;
            font-family: Inter, system-ui, -apple-system, sans-serif;
            touch-action: none;
        }
        #game-canvas {
            position: fixed;
            inset: 0;
            width: 100%;
            height: 100%;
            display: block;
        }
        .game-btn {
            background: linear-gradient(135deg, #f59e0b, #d97706);
            border: 2px solid rgba(255, 255, 255, 0.35);
            box-shadow: 0 10px 25px rgba(245, 158, 11, 0.35);
            transition: transform 0.15s ease, filter 0.15s ease;
        }
        .game-btn:hover { filter: brightness(1.08); transform: translateY(-1px); }
        .game-btn:active { transform: scale(0.97); }
    </style>
</head>
<body>
    <canvas id="game-canvas"></canvas>

    <!-- HUD Atas -->
    <div id="hud" class="hidden fixed top-3 left-3 right-3 z-20 flex flex-wrap items-center justify-between gap-2 pointer-events-none">
        <div class="flex flex-wrap items-center gap-2 pointer-events-auto">
            <div class="px-3.5 py-2 rounded-xl bg-slate-900/85 border border-white/15 text-white text-xs sm:text-sm font-bold backdrop-blur">
                Level <span id="hud-level" class="text-amber-300">1</span>/10 • <span id="hud-theme" class="text-sky-300">Hutan</span>
            </div>
            <div class="px-3.5 py-2 rounded-xl bg-slate-900/85 border border-white/15 text-white text-xs sm:text-sm font-bold backdrop-blur">
                Poin: <span id="hud-score" class="text-emerald-300">0</span>/100
            </div>
            <div class="px-3.5 py-2 rounded-xl bg-slate-900/85 border border-white/15 text-white text-xs sm:text-sm font-bold backdrop-blur">
                Nyawa: <span id="hud-lives" class="text-rose-400">3</span>
            </div>
        </div>
        <div class="flex items-center gap-2 pointer-events-auto">
            <button id="btn-sound" type="button" onclick="toggleSound()" class="px-3 py-2 rounded-xl bg-slate-900/85 border border-white/15 text-white text-xs sm:text-sm font-bold">
                Suara: ON
            </button>
            <button type="button" onclick="openMenu()" class="px-3 py-2 rounded-xl bg-slate-900/85 border border-white/15 text-white text-xs sm:text-sm font-bold">
                Menu
            </button>
        </div>
    </div>

    <!-- Menu Awal -->
    <div id="overlay-start" class="fixed inset-0 z-30 flex items-center justify-center p-4 bg-slate-950/70 backdrop-blur-sm">
        <div class="w-full max-w-md max-h-[92vh] overflow-y-auto rounded-3xl bg-slate-900/95 border border-white/15 p-6 text-center text-white shadow-2xl">
            <div class="inline-block px-3 py-1 rounded-full bg-amber-500/20 border border-amber-400/40 text-amber-300 text-xs font-bold mb-3">
                Petualangan 3D • 10 Level
            </div>
            <h1 class="text-2xl sm:text-3xl font-extrabold tracking-tight mb-2">Ekspedisi Harta Karun</h1>
            <p class="text-xs sm:text-sm text-slate-300 mb-4">
                Kumpulkan peti emas &amp; uang (+10 poin/peti). Capai <strong>100 poin</strong> untuk naik level, dan hindari <strong>Harimau, Singa, Badak, &amp; Dinosaurus</strong>!
            </p>

            <div class="mb-4 text-left">
                <label for="select-level" class="block text-xs font-bold uppercase tracking-wider text-amber-300 mb-1.5">
                    Pilih Level Awal
                </label>
                <select id="select-level" class="w-full rounded-xl bg-slate-800 border border-white/15 text-white text-sm font-semibold px-3.5 py-2.5 outline-none">
                    <option value="1">Level 1 — Hutan</option>
                    <option value="2">Level 2 — Halaman Perkantoran</option>
                    <option value="3">Level 3 — Ruangan Kantor</option>
                    <option value="4">Level 4 — Hutan Rimba</option>
                    <option value="5">Level 5 — Pantai</option>
                    <option value="6">Level 6 — Rumah</option>
                    <option value="7">Level 7 — Gudang</option>
                    <option value="8">Level 8 — Jalan Raya</option>
                    <option value="9">Level 9 — Perkebunan</option>
                    <option value="10">Level 10 — Lingkungan Rumah</option>
                </select>
            </div>

            <button type="button" onclick="startGame()" class="game-btn w-full py-3.5 rounded-2xl text-slate-950 font-extrabold text-base">
                Mulai Ekspedisi
            </button>

            <div class="mt-4 text-[11px] text-slate-400">
                Kontrol: <strong>WASD / Panah</strong> gerak • <strong>Spasi / Enter</strong> lompat • <strong>Drag mouse</strong> putar kamera
            </div>
        </div>
    </div>

    <!-- Layar Menang / Kalah -->
    <div id="overlay-end" class="hidden fixed inset-0 z-30 flex items-center justify-center p-4 bg-slate-950/75 backdrop-blur-sm">
        <div class="w-full max-w-md rounded-3xl bg-slate-900 border border-white/15 p-6 text-center text-white shadow-2xl">
            <h2 id="end-title" class="text-2xl font-extrabold mb-2">Level Selesai!</h2>
            <p id="end-desc" class="text-sm text-slate-300 mb-5"></p>
            <div class="flex flex-col sm:flex-row gap-2.5 justify-center">
                <button id="btn-next-level" type="button" onclick="nextLevel()" class="game-btn px-5 py-3 rounded-xl text-slate-950 font-extrabold text-sm">
                    Lanjut Level Berikutnya
                </button>
                <button type="button" onclick="restartLevel()" class="px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/15 font-bold text-sm">
                    Ulangi Level
                </button>
                <button type="button" onclick="openMenu()" class="px-5 py-3 rounded-xl bg-slate-800 hover:bg-slate-700 border border-white/15 font-bold text-sm">
                    Menu
                </button>
            </div>
        </div>
    </div>

    <!-- Kontrol Sentuh HP -->
    <div id="mobile-controls" class="hidden fixed bottom-4 left-4 right-4 z-20 flex items-end justify-between pointer-events-none">
        <div class="grid grid-cols-3 gap-1.5 pointer-events-auto">
            <div></div>
            <button type="button" data-key="KeyW" class="touch-key w-12 h-12 rounded-xl bg-slate-900/80 border border-white/20 text-white font-bold">▲</button>
            <div></div>
            <button type="button" data-key="KeyA" class="touch-key w-12 h-12 rounded-xl bg-slate-900/80 border border-white/20 text-white font-bold">◀</button>
            <button type="button" data-key="KeyS" class="touch-key w-12 h-12 rounded-xl bg-slate-900/80 border border-white/20 text-white font-bold">▼</button>
            <button type="button" data-key="KeyD" class="touch-key w-12 h-12 rounded-xl bg-slate-900/80 border border-white/20 text-white font-bold">▶</button>
        </div>
        <button type="button" data-key="Space" class="touch-key pointer-events-auto px-5 h-12 rounded-2xl bg-amber-500/90 border border-white/30 text-slate-950 font-extrabold text-sm">
            LOMPAT
        </button>
    </div>

    <!-- Toast Notifikasi -->
    <div id="game-toast" class="fixed top-20 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-xl bg-slate-900/95 border border-white/15 text-amber-300 text-xs sm:text-sm font-bold opacity-0 pointer-events-none transition-opacity duration-300"></div>

    <script>
        const MAX_LEVEL = 10;
        const ARENA_SIZE = 72;
        const TARGET_SCORE = 100;

        const LEVEL_THEMES = {
            1:  { name: 'Hutan', bg: 0x7dd3fc, fog: 0x93c5fd, ground: 0x3f8f46, path: 0xc8a96e, water: 0x0ea5e9, waterVisible: true,  prop: 'forest' },
            2:  { name: 'Halaman Perkantoran', bg: 0xdbeafe, fog: 0xe2e8f0, ground: 0xcbd5e1, path: 0x475569, water: 0x38bdf8, waterVisible: false, prop: 'office_yard' },
            3:  { name: 'Ruangan Kantor', bg: 0x1e293b, fog: 0x334155, ground: 0xe2e8f0, path: 0x2563eb, water: 0x0f172a, waterVisible: false, prop: 'office_room' },
            4:  { name: 'Hutan Rimba', bg: 0x134e4a, fog: 0x0f766e, ground: 0x1f5c2e, path: 0x5c4028, water: 0x0f766e, waterVisible: true,  prop: 'deep_jungle' },
            5:  { name: 'Pantai', bg: 0x38bdf8, fog: 0xbae6fd, ground: 0xf3d59b, path: 0xe2c082, water: 0x0284c7, waterVisible: true,  prop: 'beach' },
            6:  { name: 'Rumah', bg: 0xfef3c7, fog: 0xfde68a, ground: 0xf1f5f9, path: 0xb45309, water: 0x334155, waterVisible: false, prop: 'house' },
            7:  { name: 'Gudang', bg: 0x27272a, fog: 0x3f3f46, ground: 0x52525b, path: 0xeab308, water: 0x18181b, waterVisible: false, prop: 'warehouse' },
            8:  { name: 'Jalan Raya', bg: 0x60a5fa, fog: 0x93c5fd, ground: 0x1e293b, path: 0xf8fafc, water: 0x334155, waterVisible: false, prop: 'highway' },
            9:  { name: 'Perkebunan', bg: 0xa3e635, fog: 0xd9f99d, ground: 0x4d7c0f, path: 0xa16207, water: 0x0ea5e9, waterVisible: true,  prop: 'plantation' },
            10: { name: 'Lingkungan Rumah', bg: 0xfdba74, fog: 0xfed7aa, ground: 0x4ade80, path: 0xe2e8f0, water: 0x38bdf8, waterVisible: false, prop: 'neighborhood' }
        };

        let scene, camera, renderer, hemiLight, dirLight, envGroup, groundMat, pathMat, water, waterMat;
        let player, playerVelY = 0, isGrounded = true, cameraYaw = 0;
        let chests = [], enemies = [];
        let keys = {};
        let gameState = 'menu';
        let currentLevel = 1;
        let score = 0;
        let lives = 3;
        let invulnTimer = 0;
        let soundEnabled = true;
        let audioCtx = null;

        function showToast(msg, color = 'text-amber-300') {
            const el = document.getElementById('game-toast');
            if (!el) return;
            el.className = `fixed top-20 left-1/2 -translate-x-1/2 z-50 px-4 py-2 rounded-xl bg-slate-900/95 border border-white/15 text-xs sm:text-sm font-bold pointer-events-none transition-opacity duration-300 ${color}`;
            el.textContent = msg;
            el.style.opacity = '1';
            clearTimeout(showToast._t);
            showToast._t = setTimeout(() => { el.style.opacity = '0'; }, 2400);
        }

        function playTone(freq, duration = 0.12, type = 'sine') {
            if (!soundEnabled) return;
            try {
                const Ctx = window.AudioContext || window.webkitAudioContext;
                if (!Ctx) return;
                if (!audioCtx) audioCtx = new Ctx();
                if (audioCtx.state === 'suspended') audioCtx.resume();
                const osc = audioCtx.createOscillator();
                const gain = audioCtx.createGain();
                osc.type = type;
                osc.frequency.value = freq;
                gain.gain.value = 0.08;
                osc.connect(gain);
                gain.connect(audioCtx.destination);
                osc.start();
                osc.stop(audioCtx.currentTime + duration);
            } catch (_) {}
        }

        function toggleSound() {
            soundEnabled = !soundEnabled;
            document.getElementById('btn-sound').textContent = soundEnabled ? 'Suara: ON' : 'Suara: OFF';
        }

        function initThree() {
            if (scene && renderer) return true;
            if (typeof THREE === 'undefined') {
                showToast('Three.js gagal dimuat. Cek koneksi internet.', 'text-rose-300');
                return false;
            }

            scene = new THREE.Scene();
            scene.background = new THREE.Color(0x7dd3fc);
            scene.fog = new THREE.FogExp2(0x93c5fd, 0.01);

            camera = new THREE.PerspectiveCamera(60, window.innerWidth / window.innerHeight, 0.1, 400);
            camera.position.set(0, 12, 18);

            const canvas = document.getElementById('game-canvas');
            renderer = new THREE.WebGLRenderer({ canvas, antialias: true });
            renderer.setSize(window.innerWidth, window.innerHeight);
            renderer.setPixelRatio(Math.min(window.devicePixelRatio || 1, 2));
            renderer.shadowMap.enabled = true;

            hemiLight = new THREE.HemisphereLight(0xffffff, 0x334155, 0.85);
            scene.add(hemiLight);

            dirLight = new THREE.DirectionalLight(0xfff3d1, 1.1);
            dirLight.position.set(25, 40, 20);
            dirLight.castShadow = true;
            scene.add(dirLight);

            envGroup = new THREE.Group();
            scene.add(envGroup);

            groundMat = new THREE.MeshStandardMaterial({ color: 0x3f8f46, roughness: 0.85 });
            const ground = new THREE.Mesh(new THREE.BoxGeometry(ARENA_SIZE + 14, 2, ARENA_SIZE + 14), groundMat);
            ground.position.y = -1;
            ground.receiveShadow = true;
            scene.add(ground);

            waterMat = new THREE.MeshStandardMaterial({ color: 0x0ea5e9, roughness: 0.25 });
            water = new THREE.Mesh(new THREE.PlaneGeometry(360, 360), waterMat);
            water.rotation.x = -Math.PI / 2;
            water.position.y = -1.6;
            scene.add(water);

            pathMat = new THREE.MeshStandardMaterial({ color: 0xc8a96e, roughness: 0.8 });
            const p1 = new THREE.Mesh(new THREE.PlaneGeometry(6, ARENA_SIZE), pathMat);
            p1.rotation.x = -Math.PI / 2;
            p1.position.y = 0.02;
            scene.add(p1);

            const p2 = new THREE.Mesh(new THREE.PlaneGeometry(ARENA_SIZE, 6), pathMat);
            p2.rotation.x = -Math.PI / 2;
            p2.position.y = 0.03;
            scene.add(p2);

            // Pemain
            player = new THREE.Group();
            const body = new THREE.Mesh(
                new THREE.BoxGeometry(1.1, 1.8, 0.8),
                new THREE.MeshStandardMaterial({ color: 0x2563eb, roughness: 0.5 })
            );
            body.position.y = 0.9;
            body.castShadow = true;
            player.add(body);

            const head = new THREE.Mesh(
                new THREE.BoxGeometry(0.85, 0.85, 0.85),
                new THREE.MeshStandardMaterial({ color: 0xfbbf24, roughness: 0.6 })
            );
            head.position.y = 2.25;
            head.castShadow = true;
            player.add(head);
            scene.add(player);

            window.addEventListener('resize', () => {
                if (!camera || !renderer) return;
                camera.aspect = window.innerWidth / window.innerHeight;
                camera.updateProjectionMatrix();
                renderer.setSize(window.innerWidth, window.innerHeight);
            });

            return true;
        }

        function applyTheme(level) {
            const theme = LEVEL_THEMES[level] || LEVEL_THEMES[1];
            scene.background = new THREE.Color(theme.bg);
            scene.fog = new THREE.FogExp2(theme.fog, 0.01 + level * 0.0005);
            groundMat.color.setHex(theme.ground);
            pathMat.color.setHex(theme.path);
            water.visible = theme.waterVisible;
            waterMat.color.setHex(theme.water);

            while (envGroup.children.length > 0) envGroup.remove(envGroup.children[0]);
            const r = ARENA_SIZE / 2 + 4;
            for (let i = 0; i < 20; i++) {
                const a = (i / 20) * Math.PI * 2;
                const prop = new THREE.Mesh(
                    new THREE.BoxGeometry(2.4, 4 + (i % 3) * 2, 2.4),
                    new THREE.MeshStandardMaterial({ color: i % 2 === 0 ? 0x166534 : 0x475569, roughness: 0.7 })
                );
                prop.position.set(Math.cos(a) * r, (4 + (i % 3) * 2) / 2, Math.sin(a) * r);
                envGroup.add(prop);
            }
        }

        function clearEntities() {
            chests.forEach(c => scene.remove(c.mesh));
            enemies.forEach(e => scene.remove(e.mesh));
            chests = [];
            enemies = [];
        }

        function spawnChests(count) {
            const beaconOpacity = Math.max(0.05, 0.28 - (currentLevel - 1) * 0.022);
            for (let i = 0; i < count; i++) {
                const g = new THREE.Group();
                const box = new THREE.Mesh(
                    new THREE.BoxGeometry(1.3, 0.95, 1.0),
                    new THREE.MeshStandardMaterial({ color: 0xf59e0b, metalness: 0.5, roughness: 0.3 })
                );
                box.position.y = 0.5;
                box.castShadow = true;
                g.add(box);

                const beacon = new THREE.Mesh(
                    new THREE.CylinderGeometry(0.18, 0.18, 7, 8),
                    new THREE.MeshBasicMaterial({ color: 0xfde047, transparent: true, opacity: beaconOpacity })
                );
                beacon.position.y = 4;
                g.add(beacon);

                let x = 0, z = 0;
                do {
                    x = (Math.random() - 0.5) * (ARENA_SIZE - 10);
                    z = (Math.random() - 0.5) * (ARENA_SIZE - 10);
                } while (Math.hypot(x, z) < 7);

                g.position.set(x, 0, z);
                scene.add(g);
                chests.push({ mesh: g, collected: false });
            }
        }

        function spawnEnemies(count) {
            const specs = [
                { name: 'Harimau', color: 0xea580c, scale: 1.0 },
                { name: 'Singa',   color: 0xd97706, scale: 1.05 },
                { name: 'Badak',   color: 0x64748b, scale: 1.2 },
                { name: 'Dino',    color: 0x16a34a, scale: 1.45 }
            ];
            for (let i = 0; i < count; i++) {
                const spec = specs[i % specs.length];
                const mesh = new THREE.Mesh(
                    new THREE.BoxGeometry(1.4 * spec.scale, 1.2 * spec.scale, 2.2 * spec.scale),
                    new THREE.MeshStandardMaterial({ color: spec.color, roughness: 0.6 })
                );
                let x = 0, z = 0;
                do {
                    x = (Math.random() - 0.5) * (ARENA_SIZE - 12);
                    z = (Math.random() - 0.5) * (ARENA_SIZE - 12);
                } while (Math.hypot(x, z) < 12);

                mesh.position.set(x, (1.2 * spec.scale) / 2, z);
                mesh.castShadow = true;
                scene.add(mesh);
                enemies.push({
                    mesh,
                    speed: 3.4 + currentLevel * 0.35 + (i % 2) * 0.5,
                    detectRange: 10 + currentLevel * 1.2,
                    dirAngle: Math.random() * Math.PI * 2,
                    turnTimer: 1 + Math.random() * 2
                });
            }
        }

        function updateHUD() {
            const theme = LEVEL_THEMES[currentLevel] || LEVEL_THEMES[1];
            document.getElementById('hud-level').textContent = currentLevel;
            document.getElementById('hud-theme').textContent = theme.name;
            document.getElementById('hud-score').textContent = score;
            document.getElementById('hud-lives').textContent = lives;
        }

        function setupLevel(level) {
            currentLevel = Math.max(1, Math.min(MAX_LEVEL, level));
            score = 0;
            lives = 3;
            invulnTimer = 0;
            player.position.set(0, 0, 0);
            playerVelY = 0;
            isGrounded = true;

            applyTheme(currentLevel);
            clearEntities();
            spawnChests(12 + currentLevel);
            spawnEnemies(3 + Math.floor(currentLevel * 0.8));
            updateHUD();
        }

        function startGame() {
            if (!initThree()) return;
            const selected = parseInt(document.getElementById('select-level').value, 10) || 1;
            setupLevel(selected);
            gameState = 'playing';
            document.getElementById('overlay-start').classList.add('hidden');
            document.getElementById('overlay-end').classList.add('hidden');
            document.getElementById('hud').classList.remove('hidden');
            document.getElementById('mobile-controls').classList.remove('hidden');
            showToast(`Level ${currentLevel}: ${LEVEL_THEMES[currentLevel].name}`);
        }

        function nextLevel() {
            if (currentLevel < MAX_LEVEL) {
                setupLevel(currentLevel + 1);
                gameState = 'playing';
                document.getElementById('overlay-end').classList.add('hidden');
                showToast(`Masuk Level ${currentLevel}!`);
            } else {
                openMenu();
            }
        }

        function restartLevel() {
            setupLevel(currentLevel);
            gameState = 'playing';
            document.getElementById('overlay-end').classList.add('hidden');
        }

        function openMenu() {
            gameState = 'menu';
            document.getElementById('hud').classList.add('hidden');
            document.getElementById('mobile-controls').classList.add('hidden');
            document.getElementById('overlay-end').classList.add('hidden');
            document.getElementById('overlay-start').classList.remove('hidden');
        }

        function showEnd(win) {
            gameState = win ? 'win' : 'lose';
            const title = document.getElementById('end-title');
            const desc = document.getElementById('end-desc');
            const btnNext = document.getElementById('btn-next-level');

            if (win && currentLevel >= MAX_LEVEL) {
                title.textContent = 'Selamat! Tamat Semua Level!';
                desc.textContent = 'Anda berhasil menaklukkan Level 1 sampai 10 di Ekspedisi Harta Karun 3D!';
                btnNext.classList.add('hidden');
            } else if (win) {
                title.textContent = `Level ${currentLevel} Selesai!`;
                desc.textContent = `Poin Anda mencapai ${score}/100. Siap lanjut ke Level ${currentLevel + 1}?`;
                btnNext.classList.remove('hidden');
            } else {
                title.textContent = 'Ekspedisi Gagal';
                desc.textContent = `Nyawa habis di Level ${currentLevel}. Coba lagi!`;
                btnNext.classList.add('hidden');
            }
            document.getElementById('overlay-end').classList.remove('hidden');
        }

        // Input Keyboard
        window.addEventListener('keydown', (e) => {
            if (['ArrowUp', 'ArrowDown', 'ArrowLeft', 'ArrowRight', 'Space', 'Enter'].includes(e.code)) {
                e.preventDefault();
            }
            keys[e.code] = true;
            if ((e.code === 'Space' || e.code === 'Enter') && isGrounded && gameState === 'playing') {
                const nearEnemy = enemies.some(enemy => {
                    const dist = Math.hypot(
                        player.position.x - enemy.mesh.position.x,
                        player.position.z - enemy.mesh.position.z
                    );
                    return dist < 7.5;
                });
                const isEmergency = e.code === 'Enter' && nearEnemy;
                playerVelY = isEmergency ? 13.5 : 10.5;
                isGrounded = false;
                playTone(isEmergency ? 680 : 520, 0.1, 'triangle');
                if (isEmergency) {
                    showToast('Lompatan darurat!', 'text-sky-300');
                }
            }
        });
        window.addEventListener('keyup', (e) => { keys[e.code] = false; });

        // Input Mouse Drag Kamera
        let isDragging = false, lastX = 0;
        window.addEventListener('mousedown', (e) => { isDragging = true; lastX = e.clientX; });
        window.addEventListener('mouseup', () => { isDragging = false; });
        window.addEventListener('mousemove', (e) => {
            if (!isDragging || gameState !== 'playing') return;
            cameraYaw -= (e.clientX - lastX) * 0.006;
            lastX = e.clientX;
        });

        // Input Sentuh HP
        document.querySelectorAll('.touch-key').forEach(btn => {
            const code = btn.dataset.key;
            const press = (e) => {
                e.preventDefault();
                keys[code] = true;
                if (code === 'Space' && isGrounded && gameState === 'playing') {
                    playerVelY = 10.5;
                    isGrounded = false;
                }
            };
            const release = (e) => { e.preventDefault(); keys[code] = false; };
            btn.addEventListener('touchstart', press, { passive: false });
            btn.addEventListener('touchend', release, { passive: false });
            btn.addEventListener('mousedown', press);
            btn.addEventListener('mouseup', release);
        });

        let lastTime = performance.now();
        function animate(now = performance.now()) {
            requestAnimationFrame(animate);
            const dt = Math.min((now - lastTime) / 1000, 0.05);
            lastTime = now;

            if (!scene || !renderer || !camera) return;

            if (gameState === 'playing') {
                // Gerak pemain
                let moveX = 0, moveZ = 0;
                if (keys['KeyW'] || keys['ArrowUp']) moveZ -= 1;
                if (keys['KeyS'] || keys['ArrowDown']) moveZ += 1;
                if (keys['KeyA'] || keys['ArrowLeft']) moveX -= 1;
                if (keys['KeyD'] || keys['ArrowRight']) moveX += 1;

                if (moveX !== 0 || moveZ !== 0) {
                    const len = Math.hypot(moveX, moveZ);
                    moveX /= len;
                    moveZ /= len;
                    const cos = Math.cos(cameraYaw);
                    const sin = Math.sin(cameraYaw);
                    const wx = moveX * cos + moveZ * sin;
                    const wz = -moveX * sin + moveZ * cos;
                    const speed = 10.5;
                    player.position.x += wx * speed * dt;
                    player.position.z += wz * speed * dt;
                    player.rotation.y = Math.atan2(wx, wz);
                }

                const limit = ARENA_SIZE / 2 - 1.5;
                player.position.x = Math.max(-limit, Math.min(limit, player.position.x));
                player.position.z = Math.max(-limit, Math.min(limit, player.position.z));

                // Gravitasi
                playerVelY -= 26 * dt;
                player.position.y += playerVelY * dt;
                if (player.position.y <= 0) {
                    player.position.y = 0;
                    playerVelY = 0;
                    isGrounded = true;
                }

                // Cek peti
                for (const c of chests) {
                    if (c.collected) continue;
                    c.mesh.rotation.y += 1.6 * dt;
                    const dist = Math.hypot(player.position.x - c.mesh.position.x, player.position.z - c.mesh.position.z);
                    if (dist < 2.2) {
                        c.collected = true;
                        scene.remove(c.mesh);
                        score += 10;
                        playTone(780, 0.14, 'sine');
                        updateHUD();
                        if (score >= TARGET_SCORE) {
                            showEnd(true);
                            break;
                        }
                    }
                }

                // Cek hewan
                if (invulnTimer > 0) invulnTimer -= dt;
                for (const e of enemies) {
                    const dx = player.position.x - e.mesh.position.x;
                    const dz = player.position.z - e.mesh.position.z;
                    const dist = Math.hypot(dx, dz);

                    if (dist < e.detectRange) {
                        e.dirAngle = Math.atan2(dx, dz);
                    } else {
                        e.turnTimer -= dt;
                        if (e.turnTimer <= 0) {
                            e.dirAngle = Math.random() * Math.PI * 2;
                            e.turnTimer = 1.2 + Math.random() * 2;
                        }
                    }

                    e.mesh.position.x += Math.sin(e.dirAngle) * e.speed * dt;
                    e.mesh.position.z += Math.cos(e.dirAngle) * e.speed * dt;
                    e.mesh.position.x = Math.max(-limit, Math.min(limit, e.mesh.position.x));
                    e.mesh.position.z = Math.max(-limit, Math.min(limit, e.mesh.position.z));
                    e.mesh.rotation.y = e.dirAngle;

                    if (dist < 2.0 && player.position.y < 1.2 && invulnTimer <= 0) {
                        lives -= 1;
                        invulnTimer = 1.5;
                        playTone(190, 0.22, 'sawtooth');
                        updateHUD();
                        showToast('Terserang hewan! -1 Nyawa', 'text-rose-300');
                        if (lives <= 0) {
                            showEnd(false);
                            break;
                        }
                    }
                }
            }

            // Kamera mengikuti pemain
            const camDist = 15;
            const targetX = player.position.x + Math.sin(cameraYaw) * camDist;
            const targetZ = player.position.z + Math.cos(cameraYaw) * camDist;
            camera.position.lerp(new THREE.Vector3(targetX, player.position.y + 9.5, targetZ), 0.12);
            camera.lookAt(player.position.x, player.position.y + 1.5, player.position.z);

            renderer.render(scene, camera);
        }

        window.onload = function () {
            if (!initThree()) return;
            applyTheme(1);
            animate();
        };
    </script>
</body>
</html>
