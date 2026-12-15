<!DOCTYPE html>
<html lang="ja">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>ネオン・アステロイド・ドッジャー | NEON ASTEROID DODGER</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://fonts.googleapis.com/css2?family=Orbitron:wght@500;700;900&family=Noto+Sans+JP:wght@400;700;900&display=swap" rel="stylesheet">
    <style>
        /* カスタムスタイル＆ネオンエフェクト */
        :root {
            --neon-cyan: #00f3ff;
            --neon-magenta: #ff007f;
            --neon-yellow: #ffe600;
            --neon-green: #00ff66;
            --bg-dark: #050814;
        }

        * {
            box-sizing: border-box;
            user-select: none;
            -webkit-user-select: none;
            touch-action: none;
        }

        body, html {
            margin: 0;
            padding: 0;
            width: 100%;
            height: 100%;
            overflow: hidden;
            background-color: var(--bg-dark);
            font-family: 'Noto Sans JP', sans-serif;
            color: #ffffff;
        }

        .font-orbitron {
            font-family: 'Orbitron', sans-serif;
        }

        /* キャンバス設定 */
        #gameCanvas {
            display: block;
            width: 100%;
            height: 100%;
            position: absolute;
            top: 0;
            left: 0;
            z-index: 1;
        }

        /* UIレイヤー */
        .ui-layer {
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 100%;
            z-index: 10;
            pointer-events: none;
        }

        .pointer-events-auto {
            pointer-events: auto;
        }

        /* ネオンテキストグロー */
        .text-glow-cyan {
            text-shadow: 0 0 10px rgba(0, 243, 255, 0.8), 0 0 20px rgba(0, 243, 255, 0.5);
        }
        .text-glow-magenta {
            text-shadow: 0 0 10px rgba(255, 0, 127, 0.8), 0 0 20px rgba(255, 0, 127, 0.5);
        }
        .text-glow-yellow {
            text-shadow: 0 0 10px rgba(255, 230, 0, 0.8), 0 0 20px rgba(255, 230, 0, 0.5);
        }

        /* ネオンボタン */
        .neon-btn {
            background: rgba(0, 243, 255, 0.1);
            border: 2px solid var(--neon-cyan);
            box-shadow: 0 0 15px rgba(0, 243, 255, 0.4), inset 0 0 15px rgba(0, 243, 255, 0.2);
            color: #fff;
            transition: all 0.2s cubic-bezier(0.25, 0.8, 0.25, 1);
            position: relative;
            overflow: hidden;
        }

        .neon-btn:hover {
            background: rgba(0, 243, 255, 0.25);
            box-shadow: 0 0 25px rgba(0, 243, 255, 0.8), inset 0 0 20px rgba(0, 243, 255, 0.4);
            transform: translateY(-2px) scale(1.02);
        }

        .neon-btn:active {
            transform: translateY(1px) scale(0.98);
        }

        .neon-btn-magenta {
            background: rgba(255, 0, 127, 0.1);
            border: 2px solid var(--neon-magenta);
            box-shadow: 0 0 15px rgba(255, 0, 127, 0.4), inset 0 0 15px rgba(255, 0, 127, 0.2);
        }

        .neon-btn-magenta:hover {
            background: rgba(255, 0, 127, 0.25);
            box-shadow: 0 0 25px rgba(255, 0, 127, 0.8), inset 0 0 20px rgba(255, 0, 127, 0.4);
        }

        /* グラスモーフィズムパネル */
        .cyber-panel {
            background: rgba(10, 15, 35, 0.82);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border: 1px solid rgba(0, 243, 255, 0.3);
            box-shadow: 0 0 30px rgba(0, 0, 0, 0.8), inset 0 0 20px rgba(0, 243, 255, 0.05);
        }

        /* スキャンライン背景演出 */
        .scanlines {
            background: linear-gradient(
                to bottom,
                rgba(255,255,255,0),
                rgba(255,255,255,0) 50%,
                rgba(0,0,0,0.2) 50%,
                rgba(0,0,0,0.2)
            );
            background-size: 100% 4px;
            position: absolute;
            inset: 0;
            z-index: 2;
            pointer-events: none;
            opacity: 0.4;
        }

        /* アニメーション */
        @keyframes pulseGlow {
            0%, 100% { opacity: 1; transform: scale(1); }
            50% { opacity: 0.85; transform: scale(1.03); }
        }
        .animate-pulse-glow {
            animation: pulseGlow 2s infinite ease-in-out;
        }

        @keyframes float {
            0%, 100% { transform: translateY(0px); }
            50% { transform: translateY(-6px); }
        }
        .animate-float {
            animation: float 3s infinite ease-in-out;
        }
    </style>
</head>
<body>

    <!-- ゲームキャンバス -->
    <canvas id="gameCanvas"></canvas>
    <!-- サイバー風スキャンライン -->
    <div class="scanlines"></div>

    <!-- HUD (プレイ中UI) -->
    <div id="hud" class="ui-layer flex flex-col justify-between p-4 sm:p-6 hidden">
        <!-- 上部ステータスバー -->
        <div class="flex justify-between items-start w-full max-w-5xl mx-auto">
            <!-- スコア＆ハイスコア -->
            <div class="flex flex-col gap-1">
                <div class="flex items-baseline gap-2">
                    <span class="text-xs sm:text-sm text-cyan-400 font-bold tracking-wider">SCORE</span>
                    <span id="hudScore" class="font-orbitron text-2xl sm:text-4xl font-black text-white text-glow-cyan">0</span>
                </div>
                <div class="flex items-center gap-2 text-xs sm:text-sm text-gray-400">
                    <span>BEST:</span>
                    <span id="hudHighScore" class="font-orbitron text-yellow-300 font-bold">0</span>
                </div>
            </div>

            <!-- コンボ表示 (中央) -->
            <div id="comboContainer" class="flex flex-col items-center transition-all duration-150 opacity-0 transform scale-90">
                <div class="font-orbitron text-xl sm:text-3xl font-black text-yellow-300 text-glow-yellow">
                    <span id="hudCombo">1</span><span class="text-sm sm:text-lg ml-1">COMBO</span>
                </div>
                <div class="w-24 sm:w-32 h-1.5 bg-gray-800 rounded-full overflow-hidden mt-1 border border-yellow-500/30">
                    <div id="comboTimerBar" class="h-full bg-gradient-to-r from-yellow-400 to-pink-500 w-full"></div>
                </div>
                <span id="hudMultiplier" class="text-[10px] sm:text-xs font-orbitron text-pink-400 font-bold mt-0.5">x1.0 SCORE</span>
            </div>

            <!-- 右側：パワーアップ状態＆サウンドボタン -->
            <div class="flex items-center gap-3">
                <!-- パワーアップインジケーター -->
                <div id="activeEffects" class="flex flex-col items-end gap-1 text-xs font-bold">
                    <div id="shieldBadge" class="hidden px-2.5 py-1 rounded-full bg-cyan-950/80 border border-cyan-400 text-cyan-300 shadow-[0_0_10px_rgba(0,243,255,0.5)] flex items-center gap-1">
                        <span>🛡️ シールド展開中</span>
                    </div>
                    <div id="slowBadge" class="hidden px-2.5 py-1 rounded-full bg-purple-950/80 border border-purple-400 text-purple-300 shadow-[0_0_10px_rgba(192,132,252,0.5)] flex items-center gap-1">
                        <span>⏳ スローモーション</span>
                    </div>
                </div>

                <!-- サウンド切り替えボタン -->
                <button id="soundToggleBtn" class="pointer-events-auto p-2.5 sm:p-3 rounded-xl cyber-panel text-cyan-400 hover:text-white hover:border-cyan-300 transition active:scale-95" aria-label="サウンド切り替え">
                    <!-- 音量ONアイコン -->
                    <svg id="iconSoundOn" class="w-5 h-5 sm:w-6 sm:h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M15.536 8.464a5 5 0 010 7.072m2.828-9.9a9 9 0 010 12.728M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"></path>
                    </svg>
                    <!-- 音量OFFアイコン -->
                    <svg id="iconSoundOff" class="w-5 h-5 sm:w-6 sm:h-6 hidden text-gray-500" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M5.586 15H4a1 1 0 01-1-1v-4a1 1 0 011-1h1.586l4.707-4.707C10.923 3.663 12 4.109 12 5v14c0 .891-1.077 1.337-1.707.707L5.586 15z"></path>
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M17 14l2-2m0 0l2-2m-2 2l-2-2m2 2l2 2"></path>
                    </svg>
                </button>
            </div>
        </div>
    </div>

    <!-- スタート画面 -->
    <div id="startScreen" class="ui-layer flex items-center justify-center p-4">
        <div class="cyber-panel rounded-3xl p-6 sm:p-10 max-w-md w-full text-center pointer-events-auto relative overflow-hidden">
            <!-- 装飾用コーナーライン -->
            <div class="absolute top-0 left-0 w-8 h-8 border-t-2 border-l-2 border-cyan-400 rounded-tl-3xl"></div>
            <div class="absolute top-0 right-0 w-8 h-8 border-t-2 border-r-2 border-pink-500 rounded-tr-3xl"></div>
            <div class="absolute bottom-0 left-0 w-8 h-8 border-b-2 border-l-2 border-pink-500 rounded-bl-3xl"></div>
            <div class="absolute bottom-0 right-0 w-8 h-8 border-b-2 border-r-2 border-cyan-400 rounded-br-3xl"></div>

            <div class="mb-2">
                <span class="inline-block px-3 py-1 rounded-full text-xs font-orbitron tracking-widest bg-cyan-500/10 border border-cyan-400/40 text-cyan-300">
                    CYBER ARCADE ACTION
                </span>
            </div>

            <h1 class="font-orbitron text-3xl sm:text-4xl font-black tracking-tight mb-1 text-transparent bg-clip-text bg-gradient-to-r from-cyan-300 via-white to-pink-400 text-glow-cyan animate-float">
                NEON ASTEROID<br>DODGER
            </h1>
            <p class="text-sm sm:text-base font-bold text-cyan-200/80 mb-6 tracking-wider">
                ネオン・アステロイド・ドッジャー
            </p>

            <!-- ハイスコア表示 -->
            <div class="bg-black/40 rounded-2xl p-3 mb-6 border border-white/10 flex justify-center items-center gap-3">
                <span class="text-xs sm:text-sm text-gray-400 font-bold">HIGH SCORE</span>
                <span id="startHighScore" class="font-orbitron text-xl sm:text-2xl font-black text-yellow-300 text-glow-yellow">0</span>
            </div>

            <!-- 遊び方ガイド -->
            <div class="text-left bg-white/5 rounded-2xl p-4 mb-7 space-y-2.5 text-xs sm:text-sm border border-white/5">
                <div class="flex items-center gap-3">
                    <span class="w-6 h-6 rounded-lg bg-cyan-500/20 border border-cyan-400 flex items-center justify-center text-cyan-300 font-bold shrink-0">🚀</span>
                    <p class="text-gray-200"><strong class="text-cyan-300">マウス移動 / ドラッグ</strong> で自機を操作して障害物を回避！</p>
                </div>
                <div class="flex items-center gap-3">
                    <span class="w-6 h-6 rounded-lg bg-yellow-500/20 border border-yellow-400 flex items-center justify-center text-yellow-300 font-bold shrink-0">⚡</span>
                    <p class="text-gray-200"><strong class="text-yellow-300">エネルギーオーブ</strong> を連続で集めてコンボ倍率UP！</p>
                </div>
                <div class="flex items-center gap-3">
                    <span class="w-6 h-6 rounded-lg bg-pink-500/20 border border-pink-400 flex items-center justify-center text-pink-300 font-bold shrink-0">🛡️</span>
                    <p class="text-gray-200"><strong class="text-pink-300">シールド</strong> や <strong class="text-purple-300">スロー</strong> アイテムでピンチを突破！</p>
                </div>
            </div>

            <!-- スタートボタン -->
            <button id="startBtn" class="neon-btn w-full py-4 rounded-2xl font-orbitron text-lg sm:text-xl font-black tracking-widest uppercase animate-pulse-glow cursor-pointer">
                GAME START
            </button>
        </div>
    </div>

    <!-- ゲームオーバー画面 -->
    <div id="gameOverScreen" class="ui-layer flex items-center justify-center p-4 hidden">
        <div class="cyber-panel rounded-3xl p-6 sm:p-10 max-w-md w-full text-center pointer-events-auto relative border-pink-500/40">
            <h2 class="font-orbitron text-3xl sm:text-4xl font-black text-pink-500 text-glow-magenta mb-1 tracking-wider">
                SYSTEM CRASH
            </h2>
            <p class="text-xs sm:text-sm text-gray-400 mb-6 font-bold">機体が大破しました</p>

            <!-- ハイスコア更新バッジ -->
            <div id="newRecordBadge" class="hidden mb-4">
                <span class="inline-block px-4 py-1.5 rounded-full bg-gradient-to-r from-yellow-500/20 to-pink-500/20 border border-yellow-400 text-yellow-300 font-orbitron text-xs sm:text-sm font-black tracking-widest text-glow-yellow animate-bounce">
                    ★ NEW HIGH SCORE! ★
                </span>
            </div>

            <!-- スコア結果 -->
            <div class="bg-black/50 rounded-2xl p-5 mb-6 border border-white/10 space-y-3">
                <div>
                    <div class="text-xs text-gray-400 font-bold mb-1">FINAL SCORE</div>
                    <div id="finalScore" class="font-orbitron text-4xl sm:text-5xl font-black text-white text-glow-cyan">0</div>
                </div>
                <div class="h-px bg-white/10 w-full"></div>
                <div class="flex justify-around text-xs sm:text-sm">
                    <div>
                        <span class="text-gray-400 block">BEST SCORE</span>
                        <span id="gameOverHighScore" class="font-orbitron font-bold text-yellow-300 text-base sm:text-lg">0</span>
                    </div>
                    <div>
                        <span class="text-gray-400 block">MAX COMBO</span>
                        <span id="finalMaxCombo" class="font-orbitron font-bold text-pink-400 text-base sm:text-lg">0</span>
                    </div>
                </div>
            </div>

            <!-- リトライボタン -->
            <button id="retryBtn" class="neon-btn-magenta w-full py-4 rounded-2xl font-orbitron text-lg sm:text-xl font-black tracking-widest uppercase text-white cursor-pointer">
                RETRY MISSION
            </button>
        </div>
    </div>

    <script>
        /**
         * ネオン・アステロイド・ドッジャー (Neon Asteroid Dodger)
         * Web Audio API によるプロシージャル効果音 & HTML5 Canvas 2D によるネオン描画エンジン
         */

        // ==========================================
        // 1. サウンドエンジン (Web Audio API)
        // ==========================================
        class SoundEngine {
            constructor() {
                this.ctx = null;
                this.enabled = true;
            }

            init() {
                if (!this.ctx) {
                    const AudioContext = window.AudioContext || window.webkitAudioContext;
                    this.ctx = new AudioContext();
                }
                if (this.ctx.state === 'suspended') {
                    this.ctx.resume();
                }
            }

            toggle() {
                this.enabled = !this.enabled;
                return this.enabled;
            }

            // オーブ取得音 (コンボに応じて音階が上がる)
            playOrb(combo) {
                if (!this.enabled || !this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();

                // ペンタトニックスケール風の周波数上昇
                const baseFreq = 523.25; // C5
                const pitchMultiplier = Math.pow(1.059463, Math.min(combo, 24)); // 半音ずつ上昇(最大2オクターブ)
                const freq = baseFreq * pitchMultiplier;

                osc.type = 'sine';
                osc.frequency.setValueAtTime(freq, now);
                osc.frequency.exponentialRampToValueAtTime(freq * 1.5, now + 0.12);

                gain.gain.setValueAtTime(0.18, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.15);

                osc.connect(gain);
                gain.connect(this.ctx.destination);

                osc.start(now);
                osc.stop(now + 0.15);
            }

            // パワーアップ取得音
            playPowerup(type) {
                if (!this.enabled || !this.ctx) return;
                const now = this.ctx.currentTime;
                const notes = type === 'shield' ? [440, 554.37, 659.25, 880] : [880, 659.25, 554.37, 440];

                notes.forEach((freq, i) => {
                    const osc = this.ctx.createOscillator();
                    const gain = this.ctx.createGain();
                    osc.type = 'triangle';
                    osc.frequency.setValueAtTime(freq, now + i * 0.05);

                    gain.gain.setValueAtTime(0.15, now + i * 0.05);
                    gain.gain.exponentialRampToValueAtTime(0.001, now + i * 0.05 + 0.2);

                    osc.connect(gain);
                    gain.connect(this.ctx.destination);

                    osc.start(now + i * 0.05);
                    osc.stop(now + i * 0.05 + 0.2);
                });
            }

            // シールド防御音
            playShieldBreak() {
                if (!this.enabled || !this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();

                osc.type = 'sawtooth';
                osc.frequency.setValueAtTime(300, now);
                osc.frequency.exponentialRampToValueAtTime(80, now + 0.25);

                gain.gain.setValueAtTime(0.25, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.25);

                osc.connect(gain);
                gain.connect(this.ctx.destination);

                osc.start(now);
                osc.stop(now + 0.25);
            }

            // 爆発音 (ホワイトノイズ + 低音サブベース)
            playExplosion() {
                if (!this.enabled || !this.ctx) return;
                const now = this.ctx.currentTime;

                // ノイズ生成
                const bufferSize = this.ctx.sampleRate * 0.6;
                const buffer = this.ctx.createBuffer(1, bufferSize, this.ctx.sampleRate);
                const data = buffer.getChannelData(0);
                for (let i = 0; i < bufferSize; i++) {
                    data[i] = Math.random() * 2 - 1;
                }

                const noise = this.ctx.createBufferSource();
                noise.buffer = buffer;

                const filter = this.ctx.createBiquadFilter();
                filter.type = 'lowpass';
                filter.frequency.setValueAtTime(1000, now);
                filter.frequency.exponentialRampToValueAtTime(60, now + 0.55);

                const noiseGain = this.ctx.createGain();
                noiseGain.gain.setValueAtTime(0.4, now);
                noiseGain.gain.exponentialRampToValueAtTime(0.001, now + 0.6);

                noise.connect(filter);
                filter.connect(noiseGain);
                noiseGain.connect(this.ctx.destination);
                noise.start(now);

                // 低音インパクト
                const osc = this.ctx.createOscillator();
                const oscGain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(120, now);
                osc.frequency.exponentialRampToValueAtTime(20, now + 0.5);

                oscGain.gain.setValueAtTime(0.5, now);
                oscGain.gain.exponentialRampToValueAtTime(0.001, now + 0.5);

                osc.connect(oscGain);
                oscGain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.5);
            }

            // ボタンクリック音
            playClick() {
                if (!this.enabled || !this.ctx) return;
                const now = this.ctx.currentTime;
                const osc = this.ctx.createOscillator();
                const gain = this.ctx.createGain();
                osc.type = 'sine';
                osc.frequency.setValueAtTime(800, now);
                osc.frequency.exponentialRampToValueAtTime(1200, now + 0.06);
                gain.gain.setValueAtTime(0.15, now);
                gain.gain.exponentialRampToValueAtTime(0.001, now + 0.06);
                osc.connect(gain);
                gain.connect(this.ctx.destination);
                osc.start(now);
                osc.stop(now + 0.06);
            }
        }

        // ==========================================
        // 2. ゲーム状態＆定数管理
        // ==========================================
        const canvas = document.getElementById('gameCanvas');
        const ctx = canvas.getContext('2d');
        const sound = new SoundEngine();

        // UI要素の取得
        const hud = document.getElementById('hud');
        const hudScore = document.getElementById('hudScore');
        const hudHighScore = document.getElementById('hudHighScore');
        const comboContainer = document.getElementById('comboContainer');
        const hudCombo = document.getElementById('hudCombo');
        const hudMultiplier = document.getElementById('hudMultiplier');
        const comboTimerBar = document.getElementById('comboTimerBar');
        const shieldBadge = document.getElementById('shieldBadge');
        const slowBadge = document.getElementById('slowBadge');

        const startScreen = document.getElementById('startScreen');
        const startHighScore = document.getElementById('startHighScore');
        const startBtn = document.getElementById('startBtn');

        const gameOverScreen = document.getElementById('gameOverScreen');
        const finalScore = document.getElementById('finalScore');
        const gameOverHighScore = document.getElementById('gameOverHighScore');
        const finalMaxCombo = document.getElementById('finalMaxCombo');
        const newRecordBadge = document.getElementById('newRecordBadge');
        const retryBtn = document.getElementById('retryBtn');
        const soundToggleBtn = document.getElementById('soundToggleBtn');
        const iconSoundOn = document.getElementById('iconSoundOn');
        const iconSoundOff = document.getElementById('iconSoundOff');

        // ゲーム状態変数
        let gameState = 'START'; // 'START', 'PLAYING', 'GAMEOVER'
        let width = window.innerWidth;
        let height = window.innerHeight;
        let lastTime = 0;

        let score = 0;
        let highScore = parseInt(localStorage.getItem('neonDodgerHighScore') || '0', 10);
        let combo = 0;
        let maxCombo = 0;
        let comboTimer = 0;
        const COMBO_MAX_TIME = 3.2; // コンボ維持時間(秒)

        let gameTime = 0;
        let difficultyMultiplier = 1;
        let screenShake = 0;
        let slowMotionTimer = 0;

        // プレイヤーオブジェクト
        const player = {
            x: width / 2,
            y: height * 0.75,
            targetX: width / 2,
            targetY: height * 0.75,
            radius: 14,
            trail: [],
            hasShield: false,
            angle: 0
        };

        // エンティティ配列
        let asteroids = [];
        let orbs = [];
        let powerups = [];
        let particles = [];
        let floatingTexts = [];
        let bgStars = [];
        let gridOffset = 0;

        // スポーンタイマー
        let asteroidSpawnTimer = 0;
        let orbSpawnTimer = 0;
        let powerupSpawnTimer = 0;

        // 初期ハイスコア反映
        startHighScore.textContent = highScore.toLocaleString();
        hudHighScore.textContent = highScore.toLocaleString();

        // ==========================================
        // 3. リサイズ＆背景スター初期化
        // ==========================================
        function resize() {
            width = window.innerWidth;
            height = window.innerHeight;
            canvas.width = width;
            canvas.height = height;

            if (gameState === 'START') {
                player.x = width / 2;
                player.y = height * 0.75;
                player.targetX = player.x;
                player.targetY = player.y;
            }
        }
        window.addEventListener('resize', resize);
        resize();

        // 背景の星・パーティクル初期化
        function initBgStars() {
            bgStars = [];
            const starCount = Math.floor((width * height) / 12000);
            for (let i = 0; i < starCount; i++) {
                bgStars.push({
                    x: Math.random() * width,
                    y: Math.random() * height,
                    size: Math.random() * 2 + 0.5,
                    speed: Math.random() * 60 + 20,
                    alpha: Math.random() * 0.6 + 0.2
                });
            }
        }
        initBgStars();

        // ==========================================
        // 4. 入力ハンドリング (マウス & タッチ)
        // ==========================================
        let isTouching = false;
        let touchOffsetX = 0;
        let touchOffsetY = 0;

        // マウス移動
        window.addEventListener('mousemove', (e) => {
            if (gameState !== 'PLAYING') return;
            player.targetX = e.clientX;
            player.targetY = e.clientY;
        });

        // タッチ開始 (指で自機が隠れないよう相対移動にも対応)
        window.addEventListener('touchstart', (e) => {
            if (gameState !== 'PLAYING') return;
            if (e.target.closest('button')) return;
            isTouching = true;
            const touch = e.touches[0];
            touchOffsetX = player.x - touch.clientX;
            touchOffsetY = player.y - touch.clientY;
        }, { passive: false });

        // タッチ移動
        window.addEventListener('touchmove', (e) => {
            if (gameState !== 'PLAYING' || !isTouching) return;
            e.preventDefault();
            const touch = e.touches[0];
            player.targetX = touch.clientX + touchOffsetX;
            player.targetY = touch.clientY + touchOffsetY;
        }, { passive: false });

        window.addEventListener('touchend', () => {
            isTouching = false;
        });

        // ==========================================
        // 5. ゲーム制御関数
        // ==========================================
        function startGame() {
            sound.init();
            sound.playClick();

            gameState = 'PLAYING';
            score = 0;
            combo = 0;
            maxCombo = 0;
            comboTimer = 0;
            gameTime = 0;
            difficultyMultiplier = 1;
            screenShake = 0;
            slowMotionTimer = 0;

            player.x = width / 2;
            player.y = height * 0.78;
            player.targetX = player.x;
            player.targetY = player.y;
            player.trail = [];
            player.hasShield = false;

            asteroids = [];
            orbs = [];
            powerups = [];
            particles = [];
            floatingTexts = [];

            asteroidSpawnTimer = 0;
            orbSpawnTimer = 0.5;
            powerupSpawnTimer = 8.0;

            // UI切り替え
            startScreen.classList.add('hidden');
            gameOverScreen.classList.add('hidden');
            hud.classList.remove('hidden');
            updateHUD();
        }

        function triggerGameOver() {
            gameState = 'GAMEOVER';
            sound.playExplosion();
            screenShake = 25;

            // 大爆発パーティクル
            createExplosion(player.x, player.y, '#00f3ff', 45);
            createExplosion(player.x, player.y, '#ff007f', 45);
            createExplosion(player.x, player.y, '#ffffff', 25);

            // ハイスコア判定
            const isNewRecord = score > highScore;
            if (isNewRecord) {
                highScore = Math.floor(score);
                localStorage.setItem('neonDodgerHighScore', highScore.toString());
            }

            // 少し遅延させてリザルト表示（爆発余韻）
            setTimeout(() => {
                hud.classList.add('hidden');
                gameOverScreen.classList.remove('hidden');
                finalScore.textContent = Math.floor(score).toLocaleString();
                gameOverHighScore.textContent = highScore.toLocaleString();
                finalMaxCombo.textContent = maxCombo;
                hudHighScore.textContent = highScore.toLocaleString();
                startHighScore.textContent = highScore.toLocaleString();

                if (isNewRecord && score > 0) {
                    newRecordBadge.classList.remove('hidden');
                } else {
                    newRecordBadge.classList.add('hidden');
                }
            }, 650);
        }

        // ==========================================
        // 6. エンティティ生成＆エフェクト関数
        // ==========================================
        function spawnAsteroid() {
            const minRadius = 16;
            const maxRadius = Math.min(46, 28 + difficultyMultiplier * 4);
            const radius = Math.random() * (maxRadius - minRadius) + minRadius;
            const x = Math.random() * (width - radius * 2) + radius;
            const y = -radius - 20;

            // 速度（難易度に応じて上昇）
            const baseSpeed = 180 + Math.random() * 140;
            const speedY = baseSpeed * (0.85 + difficultyMultiplier * 0.25);
            // 少し斜めに飛んでくるアステロイドも混ぜる
            const speedX = (Math.random() - 0.5) * 90 * Math.min(difficultyMultiplier, 2.2);

            // 多角形の頂点生成（ネオン小惑星形状）
            const vertices = [];
            const sides = Math.floor(Math.random() * 4) + 5; // 5〜8角形
            for (let i = 0; i < sides; i++) {
                const angle = (i / sides) * Math.PI * 2;
                const dist = radius * (0.78 + Math.random() * 0.35);
                vertices.push({
                    x: Math.cos(angle) * dist,
                    y: Math.sin(angle) * dist
                });
            }

            // カラーバリエーション（マゼンタ〜レッドオレンジ系）
            const colors = ['#ff007f', '#ff2a55', '#ff5500', '#d900ff'];
            const color = colors[Math.floor(Math.random() * colors.length)];

            asteroids.push({
                x, y, radius, speedX, speedY,
                rotation: Math.random() * Math.PI * 2,
                rotSpeed: (Math.random() - 0.5) * 4,
                vertices,
                color
            });
        }

        function spawnOrb() {
            const radius = 11;
            const x = Math.random() * (width - 80) + 40;
            const y = -30;
            const speedY = (160 + Math.random() * 60) * (0.9 + difficultyMultiplier * 0.15);

            orbs.push({
                x, y, radius, speedY,
                pulse: Math.random() * Math.PI * 2
            });
        }

        function spawnPowerup() {
            const types = ['shield', 'slow'];
            const type = types[Math.floor(Math.random() * types.length)];
            const radius = 15;
            const x = Math.random() * (width - 100) + 50;
            const y = -30;
            const speedY = 150;

            powerups.push({
                x, y, radius, speedY, type,
                angle: 0
            });
        }

        function createExplosion(x, y, color, count = 20) {
            for (let i = 0; i < count; i++) {
                const angle = Math.random() * Math.PI * 2;
                const speed = Math.random() * 260 + 40;
                particles.push({
                    x, y,
                    vx: Math.cos(angle) * speed,
                    vy: Math.sin(angle) * speed,
                    size: Math.random() * 3.5 + 1.5,
                    color,
                    alpha: 1,
                    decay: Math.random() * 1.5 + 1.2
                });
            }
        }

        function addFloatingText(x, y, text, color) {
            floatingTexts.push({
                x, y, text, color,
                alpha: 1,
                vy: -55
            });
        }

        // ==========================================
        // 7. 更新処理 (Update Loop)
        // ==========================================
        function update(dt) {
            // スクリーンシェイク減衰
            if (screenShake > 0) {
                screenShake = Math.max(0, screenShake - dt * 60);
            }

            // スローモーション倍率計算
            let timeScale = 1.0;
            if (slowMotionTimer > 0) {
                slowMotionTimer -= dt;
                timeScale = 0.45;
                if (slowMotionTimer <= 0) {
                    slowBadge.classList.add('hidden');
                }
            }

            // 背景グリッド＆スターのスクロール
            const bgSpeedMult = gameState === 'PLAYING' ? (1 + difficultyMultiplier * 0.2) * timeScale : 0.5;
            gridOffset = (gridOffset + 120 * dt * bgSpeedMult) % 50;

            bgStars.forEach(star => {
                star.y += star.speed * dt * bgSpeedMult;
                if (star.y > height) {
                    star.y = 0;
                    star.x = Math.random() * width;
                }
            });

            // パーティクル更新
            for (let i = particles.length - 1; i >= 0; i--) {
                const p = particles[i];
                p.x += p.vx * dt;
                p.y += p.vy * dt;
                p.vx *= 0.96;
                p.vy *= 0.96;
                p.alpha -= p.decay * dt;
                if (p.alpha <= 0) particles.splice(i, 1);
            }

            // フローティングテキスト更新
            for (let i = floatingTexts.length - 1; i >= 0; i--) {
                const ft = floatingTexts[i];
                ft.y += ft.vy * dt;
                ft.alpha -= dt * 1.2;
                if (ft.alpha <= 0) floatingTexts.splice(i, 1);
            }

            if (gameState !== 'PLAYING') return;

            // 時間経過と難易度上昇
            gameTime += dt;
            difficultyMultiplier = 1 + (gameTime / 25); // 25秒ごとに難易度+1

            // サバイバルボーナススコア（時間経過で少しずつ加算）
            score += dt * 15 * difficultyMultiplier;

            // コンボタイマー更新
            if (combo > 0) {
                comboTimer -= dt;
                if (comboTimer <= 0) {
                    combo = 0;
                }
            }

            // プレイヤーのスムーズ追従（線形補間）
            const lerpFactor = 1 - Math.pow(0.0005, dt);
            const prevX = player.x;
            player.x += (player.targetX - player.x) * lerpFactor;
            player.y += (player.targetY - player.y) * lerpFactor;

            // 画面端クランプ
            player.x = Math.max(player.radius + 8, Math.min(width - player.radius - 8, player.x));
            player.y = Math.max(player.radius + 8, Math.min(height - player.radius - 8, player.y));

            // 移動方向に応じた機体の傾き（ロール演出）
            const vx = player.x - prevX;
            player.angle = Math.max(-0.45, Math.min(0.45, vx * 0.03));

            // プレイヤー軌跡（トレイル）追加
            player.trail.push({ x: player.x, y: player.y + 8, alpha: 0.8 });
            if (player.trail.length > 18) {
                player.trail.shift();
            }
            player.trail.forEach(t => t.alpha -= dt * 2.5);

            // スポーン処理
            asteroidSpawnTimer -= dt * timeScale;
            if (asteroidSpawnTimer <= 0) {
                spawnAsteroid();
                // 画面幅と難易度に応じてスポーン間隔を調整
                const widthFactor = Math.max(0.6, Math.min(1.5, 800 / width));
                asteroidSpawnTimer = Math.max(0.16, (0.58 / difficultyMultiplier) * widthFactor);
            }

            orbSpawnTimer -= dt * timeScale;
            if (orbSpawnTimer <= 0) {
                spawnOrb();
                orbSpawnTimer = Math.max(0.65, 1.3 - difficultyMultiplier * 0.08);
            }

            powerupSpawnTimer -= dt;
            if (powerupSpawnTimer <= 0) {
                spawnPowerup();
                powerupSpawnTimer = 11 + Math.random() * 6;
            }

            // アステロイド（障害物）の更新と当たり判定
            for (let i = asteroids.length - 1; i >= 0; i--) {
                const a = asteroids[i];
                a.x += a.speedX * dt * timeScale;
                a.y += a.speedY * dt * timeScale;
                a.rotation += a.rotSpeed * dt * timeScale;

                // 左右の壁でバウンド
                if (a.x < a.radius) {
                    a.x = a.radius;
                    a.speedX *= -1;
                } else if (a.x > width - a.radius) {
                    a.x = width - a.radius;
                    a.speedX *= -1;
                }

                // プレイヤーとの衝突判定（少し優しめのヒットボックス 0.82倍）
                const dist = Math.hypot(player.x - a.x, player.y - a.y);
                if (dist < (player.radius * 0.82) + (a.radius * 0.85)) {
                    if (player.hasShield) {
                        // シールドで防御＆アステロイド破壊
                        player.hasShield = false;
                        shieldBadge.classList.add('hidden');
                        sound.playShieldBreak();
                        screenShake = 14;
                        createExplosion(a.x, a.y, '#00f3ff', 25);
                        addFloatingText(player.x, player.y - 25, 'SHIELD BLOCK!', '#00f3ff');
                        asteroids.splice(i, 1);
                        continue;
                    } else {
                        triggerGameOver();
                        return;
                    }
                }

                // 画面外削除
                if (a.y - a.radius > height + 50) {
                    asteroids.splice(i, 1);
                }
            }

            // エネルギーオーブの更新と取得判定
            for (let i = orbs.length - 1; i >= 0; i--) {
                const o = orbs[i];
                o.y += o.speedY * dt * timeScale;
                o.pulse += dt * 6;

                const dist = Math.hypot(player.x - o.x, player.y - o.y);
                // 磁力吸着効果（少し近づくと吸い寄せられる爽快感）
                if (dist < player.radius + o.radius + 45) {
                    o.x += (player.x - o.x) * 10 * dt;
                    o.y += (player.y - o.y) * 10 * dt;
                }

                if (dist < player.radius + o.radius + 6) {
                    // オーブ取得！
                    combo++;
                    if (combo > maxCombo) maxCombo = combo;
                    comboTimer = COMBO_MAX_TIME;

                    const multiplier = 1 + (combo - 1) * 0.25;
                    const points = Math.round(100 * multiplier);
                    score += points;

                    sound.playOrb(combo);
                    createExplosion(o.x, o.y, '#ffe600', 14);
                    addFloatingText(o.x, o.y - 10, `+${points}`, '#ffe600');

                    orbs.splice(i, 1);
                    continue;
                }

                if (o.y - o.radius > height + 30) {
                    orbs.splice(i, 1);
                }
            }

            // パワーアップアイテムの更新と取得判定
            for (let i = powerups.length - 1; i >= 0; i--) {
                const p = powerups[i];
                p.y += p.speedY * dt * timeScale;
                p.angle += dt * 3;

                const dist = Math.hypot(player.x - p.x, player.y - p.y);
                if (dist < player.radius + p.radius + 8) {
                    sound.playPowerup(p.type);
                    if (p.type === 'shield') {
                        player.hasShield = true;
                        shieldBadge.classList.remove('hidden');
                        createExplosion(p.x, p.y, '#00f3ff', 20);
                        addFloatingText(p.x, p.y - 15, 'SHIELD ON!', '#00f3ff');
                    } else if (p.type === 'slow') {
                        slowMotionTimer = 5.0; // 5秒間スロー
                        slowBadge.classList.remove('hidden');
                        createExplosion(p.x, p.y, '#d946ef', 20);
                        addFloatingText(p.x, p.y - 15, 'SLOW MOTION!', '#e879f9');
                    }
                    powerups.splice(i, 1);
                    continue;
                }

                if (p.y - p.radius > height + 30) {
                    powerups.splice(i, 1);
                }
            }

            updateHUD();
        }

        function updateHUD() {
            hudScore.textContent = Math.floor(score).toLocaleString();
            if (score > highScore) {
                hudHighScore.textContent = Math.floor(score).toLocaleString();
            }

            if (combo > 1) {
                comboContainer.classList.remove('opacity-0', 'scale-90');
                comboContainer.classList.add('opacity-100', 'scale-100');
                hudCombo.textContent = combo;
                const mult = (1 + (combo - 1) * 0.25).toFixed(2);
                hudMultiplier.textContent = `x${mult} SCORE`;
                const pct = Math.max(0, (comboTimer / COMBO_MAX_TIME) * 100);
                comboTimerBar.style.width = `${pct}%`;
            } else {
                comboContainer.classList.add('opacity-0', 'scale-90');
                comboContainer.classList.remove('opacity-100', 'scale-100');
            }
        }

        // ==========================================
        // 8. 描画処理 (Render Loop)
        // ==========================================
        function draw() {
            ctx.save();

            // 背景クリア（深いサイバーネイビー）
            ctx.fillStyle = '#050814';
            ctx.fillRect(0, 0, width, height);

            // スクリーンシェイク適用
            if (screenShake > 0) {
                const dx = (Math.random() - 0.5) * screenShake;
                const dy = (Math.random() - 0.5) * screenShake;
                ctx.translate(dx, dy);
            }

            // サイバーグリッド背景描画
            drawCyberGrid();

            // 背景の星描画
            bgStars.forEach(star => {
                ctx.fillStyle = `rgba(180, 240, 255, ${star.alpha})`;
                ctx.beginPath();
                ctx.arc(star.x, star.y, star.size, 0, Math.PI * 2);
                ctx.fill();
            });

            // スローモーション中の画面端ビネットエフェクト
            if (slowMotionTimer > 0) {
                const grad = ctx.createRadialGradient(width/2, height/2, width*0.25, width/2, height/2, width*0.75);
                grad.addColorStop(0, 'rgba(168, 85, 247, 0)');
                grad.addColorStop(1, 'rgba(168, 85, 247, 0.22)');
                ctx.fillStyle = grad;
                ctx.fillRect(0, 0, width, height);
            }

            // エネルギーオーブ描画
            orbs.forEach(o => {
                const glowRadius = o.radius + Math.sin(o.pulse) * 3;
                ctx.save();
                ctx.translate(o.x, o.y);

                // 外側の発光
                ctx.shadowBlur = 18;
                ctx.shadowColor = '#ffe600';
                ctx.fillStyle = 'rgba(255, 230, 0, 0.25)';
                ctx.beginPath();
                ctx.arc(0, 0, glowRadius + 4, 0, Math.PI * 2);
                ctx.fill();

                // コア（ひし形）
                ctx.fillStyle = '#fff59d';
                ctx.strokeStyle = '#ffe600';
                ctx.lineWidth = 2;
                ctx.beginPath();
                ctx.moveTo(0, -o.radius);
                ctx.lineTo(o.radius * 0.75, 0);
                ctx.lineTo(0, o.radius);
                ctx.lineTo(-o.radius * 0.75, 0);
                ctx.closePath();
                ctx.fill();
                ctx.stroke();

                ctx.restore();
            });

            // パワーアップアイテム描画
            powerups.forEach(p => {
                ctx.save();
                ctx.translate(p.x, p.y);
                const color = p.type === 'shield' ? '#00f3ff' : '#d946ef';

                ctx.shadowBlur = 20;
                ctx.shadowColor = color;

                // 回転する外枠リング
                ctx.save();
                ctx.rotate(p.angle);
                ctx.strokeStyle = color;
                ctx.lineWidth = 2.5;
                ctx.setLineDash([8, 6]);
                ctx.beginPath();
                ctx.arc(0, 0, p.radius + 3, 0, Math.PI * 2);
                ctx.stroke();
                ctx.restore();

                // 背景円
                ctx.fillStyle = p.type === 'shield' ? 'rgba(0, 243, 255, 0.2)' : 'rgba(217, 70, 239, 0.2)';
                ctx.beginPath();
                ctx.arc(0, 0, p.radius, 0, Math.PI * 2);
                ctx.fill();

                // アイコン文字
                ctx.fillStyle = '#ffffff';
                ctx.font = 'bold 14px Orbitron, sans-serif';
                ctx.textAlign = 'center';
                ctx.textBaseline = 'middle';
                ctx.fillText(p.type === 'shield' ? 'S' : 'T', 0, 1);

                ctx.restore();
            });

            // アステロイド（障害物）描画
            asteroids.forEach(a => {
                ctx.save();
                ctx.translate(a.x, a.y);
                ctx.rotate(a.rotation);

                ctx.shadowBlur = 15;
                ctx.shadowColor = a.color;
                ctx.strokeStyle = a.color;
                ctx.lineWidth = 2.5;
                ctx.fillStyle = 'rgba(20, 5, 18, 0.85)';

                ctx.beginPath();
                a.vertices.forEach((v, idx) => {
                    if (idx === 0) ctx.moveTo(v.x, v.y);
                    else ctx.lineTo(v.x, v.y);
                });
                ctx.closePath();
                ctx.fill();
                ctx.stroke();

                // 内部のサイバーコアライン
                ctx.strokeStyle = 'rgba(255, 255, 255, 0.35)';
                ctx.lineWidth = 1;
                ctx.beginPath();
                ctx.arc(0, 0, a.radius * 0.35, 0, Math.PI * 2);
                ctx.stroke();

                ctx.restore();
            });

            // プレイヤー描画（GAMEOVER時は非表示）
            if (gameState !== 'GAMEOVER') {
                drawPlayer();
            }

            // パーティクル描画
            particles.forEach(p => {
                ctx.save();
                ctx.globalAlpha = Math.max(0, p.alpha);
                ctx.shadowBlur = 10;
                ctx.shadowColor = p.color;
                ctx.fillStyle = p.color;
                ctx.beginPath();
                ctx.arc(p.x, p.y, p.size, 0, Math.PI * 2);
                ctx.fill();
                ctx.restore();
            });

            // フローティングスコアテキスト描画
            floatingTexts.forEach(ft => {
                ctx.save();
                ctx.globalAlpha = Math.max(0, ft.alpha);
                ctx.font = '900 16px Orbitron, sans-serif';
                ctx.textAlign = 'center';
                ctx.shadowBlur = 10;
                ctx.shadowColor = ft.color;
                ctx.fillStyle = ft.color;
                ctx.fillText(ft.text, ft.x, ft.y);
                ctx.restore();
            });

            ctx.restore();
        }

        function drawCyberGrid() {
            ctx.save();
            ctx.strokeStyle = 'rgba(0, 243, 255, 0.06)';
            ctx.lineWidth = 1;
            const gridSize = 50;

            // 縦線
            for (let x = 0; x < width; x += gridSize) {
                ctx.beginPath();
                ctx.moveTo(x, 0);
                ctx.lineTo(x, height);
                ctx.stroke();
            }

            // 横線（スクロール）
            for (let y = gridOffset - gridSize; y < height; y += gridSize) {
                ctx.beginPath();
                ctx.moveTo(0, y);
                ctx.lineTo(width, y);
                ctx.stroke();
            }
            ctx.restore();
        }

        function drawPlayer() {
            // 軌跡トレイル描画
            if (player.trail.length > 1) {
                for (let i = 0; i < player.trail.length - 1; i++) {
                    const t = player.trail[i];
                    if (t.alpha <= 0) continue;
                    const ratio = i / player.trail.length;
                    ctx.save();
                    ctx.fillStyle = `rgba(0, 243, 255, ${t.alpha * 0.45})`;
                    ctx.beginPath();
                    ctx.arc(t.x, t.y, player.radius * ratio * 0.7, 0, Math.PI * 2);
                    ctx.fill();
                    ctx.restore();
                }
            }

            ctx.save();
            ctx.translate(player.x, player.y);
            ctx.rotate(player.angle);

            // エンジン噴射炎
            const flameHeight = 14 + Math.random() * 8;
            ctx.fillStyle = '#00f3ff';
            ctx.shadowBlur = 15;
            ctx.shadowColor = '#00f3ff';
            ctx.beginPath();
            ctx.moveTo(-6, 10);
            ctx.lineTo(0, 10 + flameHeight);
            ctx.lineTo(6, 10);
            ctx.closePath();
            ctx.fill();

            // 自機ボディ（シャープなサイバー戦闘機シルエット）
            ctx.shadowBlur = 20;
            ctx.shadowColor = '#00f3ff';
            ctx.fillStyle = '#0a192f';
            ctx.strokeStyle = '#00f3ff';
            ctx.lineWidth = 2.5;

            ctx.beginPath();
            ctx.moveTo(0, -18);        // 先端ノーズ
            ctx.lineTo(15, 12);        // 右ウイング端
            ctx.lineTo(5, 8);          // 右内側
            ctx.lineTo(0, 13);         // テール中央
            ctx.lineTo(-5, 8);         // 左内側
            ctx.lineTo(-15, 12);       // 左ウイング端
            ctx.closePath();
            ctx.fill();
            ctx.stroke();

            // コックピットコア
            ctx.fillStyle = '#ffffff';
            ctx.beginPath();
            ctx.moveTo(0, -6);
            ctx.lineTo(3, 3);
            ctx.lineTo(0, 5);
            ctx.lineTo(-3, 3);
            ctx.closePath();
            ctx.fill();

            // シールド展開時のバリア描画
            if (player.hasShield) {
                ctx.rotate(-player.angle); // バリアは回転させない
                ctx.strokeStyle = '#00f3ff';
                ctx.lineWidth = 2.5;
                ctx.fillStyle = 'rgba(0, 243, 255, 0.14)';
                ctx.shadowBlur = 20;
                ctx.shadowColor = '#00f3ff';

                ctx.beginPath();
                ctx.arc(0, 0, player.radius + 12, 0, Math.PI * 2);
                ctx.fill();
                ctx.stroke();
            }

            ctx.restore();
        }

        // ==========================================
        // 9. メインゲームループ
        // ==========================================
        function gameLoop(timestamp) {
            if (!lastTime) lastTime = timestamp;
            const dt = Math.min((timestamp - lastTime) / 1000, 0.1); // 最大0.1秒に制限
            lastTime = timestamp;

            update(dt);
            draw();

            requestAnimationFrame(gameLoop);
        }

        // イベントリスナー登録
        startBtn.addEventListener('click', startGame);
        retryBtn.addEventListener('click', startGame);

        soundToggleBtn.addEventListener('click', () => {
            sound.init();
            const isOn = sound.toggle();
            if (isOn) {
                iconSoundOn.classList.remove('hidden');
                iconSoundOff.classList.add('hidden');
                sound.playClick();
            } else {
                iconSoundOn.classList.add('hidden');
                iconSoundOff.classList.remove('hidden');
            }
        });

        // ウィンドウロード時にループ開始
        window.onload = function() {
            requestAnimationFrame(gameLoop);
        };
    </script>
</body>
</html>
