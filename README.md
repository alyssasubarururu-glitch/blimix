<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
  <title>Ultra Boost • Equalizador Flutuante</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- Google Fonts: Inter -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet" />

  <style>
    * {
      box-sizing: border-box;
      -webkit-tap-highlight-color: transparent;
      user-select: none;
    }

    body {
      font-family: 'Inter', sans-serif;
      margin: 0;
      padding: 0;
      min-height: 100dvh;
      overflow-x: hidden;
      background: #070514;
      color: #f8fafc;
    }

    /* Fundo gradiente animado */
    .bg-animated {
      position: fixed;
      inset: 0;
      z-index: -2;
      background: linear-gradient(135deg, #070514 0%, #140a33 35%, #071936 70%, #05050d 100%);
      background-size: 300% 300%;
      animation: gradientShift 14s ease infinite;
    }

    @keyframes gradientShift {
      0% { background-position: 0% 50%; }
      50% { background-position: 100% 50%; }
      100% { background-position: 0% 50%; }
    }

    /* Orbes neon de fundo */
    .orb {
      position: fixed;
      border-radius: 50%;
      filter: blur(80px);
      opacity: 0.35;
      z-index: -1;
      pointer-events: none;
      animation: floatOrb 10s ease-in-out infinite alternate;
    }
    .orb-1 {
      width: 260px;
      height: 260px;
      background: #7c3aed;
      top: -60px;
      left: -60px;
    }
    .orb-2 {
      width: 300px;
      height: 300px;
      background: #06b6d4;
      bottom: -80px;
      right: -80px;
      animation-delay: -5s;
    }
    .orb-3 {
      width: 200px;
      height: 200px;
      background: #ec4899;
      top: 40%;
      left: 50%;
      transform: translate(-50%, -50%);
      opacity: 0.18;
      animation-duration: 14s;
    }

    @keyframes floatOrb {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(25px, 35px) scale(1.12); }
    }

    /* Glassmorphism */
    .glass {
      background: rgba(15, 23, 42, 0.62);
      backdrop-filter: blur(18px);
      -webkit-backdrop-filter: blur(18px);
      border: 1px solid rgba(255, 255, 255, 0.12);
      box-shadow: 0 20px 50px rgba(0, 0, 0, 0.55);
    }

    .glass-strong {
      background: rgba(10, 14, 30, 0.88);
      backdrop-filter: blur(22px);
      -webkit-backdrop-filter: blur(22px);
      border: 1px solid rgba(168, 85, 247, 0.35);
      box-shadow: 0 18px 45px rgba(0, 0, 0, 0.7), 0 0 24px rgba(139, 92, 246, 0.25);
    }

    /* Animação de erro (shake) no login */
    @keyframes shake {
      0%, 100% { transform: translateX(0); }
      20%, 60% { transform: translateX(-10px); }
      40%, 80% { transform: translateX(10px); }
    }
    .animate-shake {
      animation: shake 0.42s cubic-bezier(.36,.07,.19,.97) both;
    }

    /* Transição suave das telas */
    .screen {
      transition: opacity 0.45s ease, transform 0.45s cubic-bezier(0.22, 1, 0.36, 1);
    }
    .screen-hidden {
      opacity: 0;
      transform: scale(0.95);
      pointer-events: none;
      position: fixed;
      inset: 0;
    }

    /* Pulso neon vermelho/laranja para o botão MAX TURBO */
    @keyframes turboPulse {
      0%, 100% {
        box-shadow: 0 0 14px rgba(249, 115, 22, 0.7), 0 0 28px rgba(239, 68, 68, 0.45);
      }
      50% {
        box-shadow: 0 0 24px rgba(249, 115, 22, 0.95), 0 0 42px rgba(239, 68, 68, 0.8);
      }
    }
    .turbo-active {
      animation: turboPulse 1.2s infinite ease-in-out;
    }

    /* Pulso para a bolha flutuante minimizada */
    @keyframes bubblePulse {
      0%, 100% {
        box-shadow: 0 0 15px rgba(139, 92, 246, 0.65), 0 0 0 0 rgba(6, 182, 212, 0.5);
      }
      50% {
        box-shadow: 0 0 25px rgba(6, 182, 212, 0.85), 0 0 0 12px rgba(6, 182, 212, 0);
      }
    }
    .bubble-pulse {
      animation: bubblePulse 2s infinite;
    }

    /* Estilização customizada de sliders touch-friendly */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      background: transparent;
      cursor: pointer;
      touch-action: none;
    }

    /* Slider horizontal (Volume Boost e Progresso) */
    input[type="range"].slider-h {
      width: 100%;
      height: 10px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.14);
      outline: none;
    }
    input[type="range"].slider-h::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 24px;
      height: 24px;
      border-radius: 50%;
      background: linear-gradient(135deg, #22d3ee, #a855f7);
      border: 2px solid #ffffff;
      box-shadow: 0 0 12px rgba(34, 211, 238, 0.85);
      transition: transform 0.15s ease;
    }
    input[type="range"].slider-h:active::-webkit-slider-thumb {
      transform: scale(1.18);
    }

    /* Slider Boost Turbo (vermelho/laranja) */
    input[type="range"].slider-boost {
      background: linear-gradient(90deg, rgba(6, 182, 212, 0.35), rgba(168, 85, 247, 0.5), rgba(249, 115, 22, 0.7), rgba(239, 68, 68, 0.9));
    }
    input[type="range"].slider-boost::-webkit-slider-thumb {
      background: linear-gradient(135deg, #f97316, #ef4444);
      box-shadow: 0 0 14px rgba(249, 115, 22, 0.95);
    }

    /* Container dos sliders verticais do Equalizador */
    .eq-slider-wrap {
      position: relative;
      height: 120px;
      width: 40px;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    input[type="range"].slider-v {
      width: 112px;
      height: 8px;
      border-radius: 999px;
      background: rgba(255, 255, 255, 0.16);
      transform: rotate(-90deg);
      transform-origin: center;
    }
    input[type="range"].slider-v::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 22px;
      height: 22px;
      border-radius: 50%;
      background: linear-gradient(135deg, #c084fc, #22d3ee);
      border: 2px solid #ffffff;
      box-shadow: 0 0 10px rgba(192, 132, 252, 0.9);
    }

    /* Permitir seleção apenas no input de token */
    input[type="password"], input[type="text"] {
      user-select: text;
      -webkit-user-select: text;
      font-size: 16px; /* Evita zoom automático no iOS */
    }
  </style>
</head>
<body class="flex flex-col min-h-[100dvh]">
  <!-- Fundo animado -->
  <div class="bg-animated"></div>
  <div class="orb orb-1"></div>
  <div class="orb orb-2"></div>
  <div class="orb orb-3"></div>

  <!-- Toast / Notificação rápida -->
  <div id="toast" class="fixed top-4 left-1/2 -translate-x-1/2 z-[100] pointer-events-none opacity-0 transition-all duration-300 translate-y-[-10px]">
    <div class="px-4 py-2.5 rounded-full glass-strong text-xs font-semibold tracking-wide text-cyan-300 flex items-center gap-2 whitespace-nowrap">
      <span class="w-2 h-2 rounded-full bg-cyan-400 animate-ping"></span>
      <span id="toastText">Notificação</span>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- 1. TELA DE LOGIN / TOKEN                                  -->
  <!-- ========================================================= -->
  <main id="loginScreen" class="screen flex-1 flex items-center justify-center p-5 min-h-[100dvh]">
    <div id="loginCard" class="glass w-full max-w-sm rounded-3xl p-7 text-center relative overflow-hidden">
      <!-- Borda de brilho superior -->
      <div class="absolute top-0 left-0 right-0 h-1 bg-gradient-to-r from-cyan-400 via-purple-500 to-pink-500"></div>

      <!-- Ícone animado -->
      <div class="mx-auto w-20 h-20 rounded-2xl bg-gradient-to-br from-purple-600/30 to-cyan-500/30 border border-white/15 flex items-center justify-center mb-5 shadow-lg shadow-purple-900/40">
        <svg class="w-10 h-10 text-cyan-300 drop-shadow-[0_0_8px_rgba(34,211,238,0.8)]" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M9 18V5l12-2v13"></path>
          <circle cx="6" cy="18" r="3"></circle>
          <circle cx="18" cy="16" r="3"></circle>
        </svg>
      </div>

      <h1 class="text-2xl font-extrabold tracking-tight bg-gradient-to-r from-white via-cyan-200 to-purple-300 bg-clip-text text-transparent">
        ULTRA BOOST
      </h1>
      <p class="text-xs uppercase tracking-[0.22em] text-purple-300/90 font-semibold mt-1 mb-6">
        Equalizador Flutuante
      </p>

      <form id="loginForm" class="space-y-4">
        <div class="text-left">
          <label for="tokenInput" class="block text-xs font-semibold uppercase tracking-wider text-slate-300 mb-2 pl-1">
            Token de Acesso
          </label>
          <div class="relative">
            <input
              id="tokenInput"
              type="text"
              inputmode="numeric"
              autocomplete="off"
              placeholder="Digite o token (ex: 123)"
              class="w-full rounded-2xl bg-slate-900/80 border border-white/15 focus:border-cyan-400 focus:ring-2 focus:ring-cyan-400/30 px-4 py-3.5 text-center text-lg font-bold tracking-[0.25em] text-white placeholder:tracking-normal placeholder:text-sm placeholder:font-normal placeholder:text-slate-500 outline-none transition"
            />
          </div>
          <p id="loginError" class="text-xs text-rose-400 font-medium mt-2 text-center h-4 opacity-0 transition-opacity">
            Token inválido! Tente novamente.
          </p>
        </div>

        <button
          type="submit"
          class="w-full py-3.5 rounded-2xl font-bold text-sm uppercase tracking-widest text-white bg-gradient-to-r from-purple-600 via-fuchsia-500 to-cyan-500 hover:brightness-110 active:scale-[0.97] transition shadow-lg shadow-purple-700/40"
        >
          Entrar
        </button>
      </form>

      <p class="text-[11px] text-slate-400 mt-5">
        Acesso protegido • Dica: <span class="text-cyan-300 font-semibold">123</span>
      </p>
    </div>
  </main>

  <!-- ========================================================= -->
  <!-- 2. TELA PRINCIPAL APÓS LOGIN                              -->
  <!-- ========================================================= -->
  <div id="mainScreen" class="screen screen-hidden flex-1 flex flex-col w-full max-w-md mx-auto p-4 pb-24 min-h-[100dvh]">
    <!-- Cabeçalho -->
    <header class="glass rounded-2xl p-4 mb-4 flex items-center justify-between">
      <div>
        <div class="flex items-center gap-2">
          <span class="w-2.5 h-2.5 rounded-full bg-emerald-400 shadow-[0_0_10px_#34d399] animate-pulse"></span>
          <span class="text-[11px] font-semibold text-emerald-300 uppercase tracking-wider">
            Conectado • Áudio Ultra Boost
          </span>
        </div>
        <h2 class="text-lg font-extrabold text-white mt-0.5 tracking-tight">
          Painel de Som Pro
        </h2>
      </div>
      <button id="logoutBtn" title="Sair" class="p-2.5 rounded-xl bg-white/5 hover:bg-white/10 active:scale-95 border border-white/10 text-slate-300 transition">
        <svg class="w-5 h-5" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
          <path d="M9 21H5a2 2 0 0 1-2-2V5a2 2 0 0 1 2-2h4"></path>
          <polyline points="16 17 21 12 16 7"></polyline>
          <line x1="21" y1="12" x2="9" y2="12"></line>
        </svg>
      </button>
    </header>

    <!-- Botão Principal: Ativar Equalizador Flutuante -->
    <button
      id="toggleFloatBtn"
      class="w-full py-4 px-5 rounded-2xl mb-4 font-extrabold text-sm sm:text-base uppercase tracking-wider text-white bg-gradient-to-r from-violet-600 via-fuchsia-500 to-cyan-500 shadow-[0_0_25px_rgba(139,92,246,0.45)] hover:brightness-110 active:scale-[0.98] transition flex items-center justify-center gap-3 border border-white/20"
    >
      <svg class="w-6 h-6 animate-pulse" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
        <line x1="4" y1="21" x2="4" y2="14"></line>
        <line x1="4" y1="10" x2="4" y2="3"></line>
        <line x1="12" y1="21" x2="12" y2="12"></line>
        <line x1="12" y1="8" x2="12" y2="3"></line>
        <line x1="20" y1="21" x2="20" y2="16"></line>
        <line x1="20" y1="12" x2="20" y2="3"></line>
        <line x1="1" y1="14" x2="7" y2="14"></line>
        <line x1="9" y1="8" x2="15" y2="8"></line>
        <line x1="17" y1="16" x2="23" y2="16"></line>
      </svg>
      <span id="toggleFloatText">Ativar Equalizador Flutuante</span>
    </button>

    <!-- Card do Visualizador de Espectro & Nível de Boost -->
    <section class="glass rounded-3xl p-4 mb-4">
      <div class="flex items-center justify-between mb-3">
        <div>
          <p class="text-[11px] uppercase tracking-widest text-slate-400 font-semibold">Potência Atual</p>
          <div class="flex items-baseline gap-1.5">
            <span id="mainBoostValue" class="text-3xl font-black bg-gradient-to-r from-cyan-300 via-purple-300 to-pink-400 bg-clip-text text-transparent">100%</span>
            <span id="boostBadge" class="text-[10px] font-bold px-2 py-0.5 rounded-full bg-cyan-500/20 text-cyan-300 border border-cyan-400/30">NORMAL</span>
          </div>
        </div>
        <div class="text-right">
          <p class="text-[11px] uppercase tracking-widest text-slate-400 font-semibold">Compressor</p>
          <p class="text-xs font-bold text-emerald-300">ANTI-DISTORÇÃO ON</p>
        </div>
      </div>

      <!-- Canvas do Visualizador de Áudio -->
      <div class="w-full h-36 rounded-2xl bg-slate-950/70 border border-white/10 overflow-hidden relative">
        <canvas id="visualizer" class="w-full h-full block"></canvas>
        <div id="visPlaceholder" class="absolute inset-0 flex items-center justify-center pointer-events-none text-xs text-slate-400 font-medium">
          Toque uma música ou o áudio de teste
        </div>
      </div>
    </section>

    <!-- Card do Player / Fonte de Áudio -->
    <section class="glass rounded-3xl p-4 space-y-4">
      <div class="flex items-center justify-between">
        <div class="truncate pr-2">
          <p class="text-[11px] uppercase tracking-wider text-purple-300 font-semibold">Reproduzindo</p>
          <p id="trackName" class="text-sm font-bold text-white truncate">Nenhum áudio carregado</p>
        </div>
        <span id="audioModeBadge" class="shrink-0 text-[10px] font-bold px-2.5 py-1 rounded-full bg-white/10 text-slate-300">AGUARDANDO</span>
      </div>

      <!-- Botões de Carregar Música ou Áudio de Teste -->
      <div class="grid grid-cols-2 gap-3">
        <label class="cursor-pointer py-3 px-3 rounded-2xl bg-white/5 hover:bg-white/10 active:scale-95 border border-white/15 flex items-center justify-center gap-2 text-xs font-bold text-cyan-200 transition text-center">
          <svg class="w-4 h-4 shrink-0" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <path d="M21 15v4a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2v-4"></path>
            <polyline points="17 8 12 3 7 8"></polyline>
            <line x1="12" y1="3" x2="12" y2="15"></line>
          </svg>
          <span>Abrir Música</span>
          <input id="audioFileInput" type="file" accept="audio/*" class="hidden" />
        </label>

        <button id="testAudioBtn" class="py-3 px-3 rounded-2xl bg-gradient-to-r from-cyan-500/20 to-purple-500/20 hover:from-cyan-500/30 hover:to-purple-500/30 active:scale-95 border border-cyan-400/30 flex items-center justify-center gap-2 text-xs font-bold text-white transition">
          <svg class="w-4 h-4 shrink-0 text-cyan-300" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
            <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
            <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
            <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
          </svg>
          <span id="testAudioText">Áudio de Teste</span>
        </button>
      </div>

      <!-- Barra de Progresso -->
      <div>
        <input id="progressSlider" type="range" min="0" max="100" value="0" step="0.1" class="slider-h" />
        <div class="flex justify-between text-[11px] font-mono text-slate-400 mt-1.5">
          <span id="currentTime">0:00</span>
          <span id="durationTime">0:00</span>
        </div>
      </div>

      <!-- Botão Play/Pause Central -->
      <div class="flex items-center justify-center gap-4 pt-1">
        <button id="playPauseBtn" class="w-16 h-16 rounded-full bg-gradient-to-br from-cyan-400 to-purple-600 text-white flex items-center justify-center shadow-[0_0_25px_rgba(34,211,238,0.45)] hover:brightness-110 active:scale-95 transition border-2 border-white/25">
          <svg id="playIcon" class="w-7 h-7 translate-x-0.5" viewBox="0 0 24 24" fill="currentColor">
            <polygon points="5 3 19 12 5 21 5 3"></polygon>
          </svg>
          <svg id="pauseIcon" class="w-7 h-7 hidden" viewBox="0 0 24 24" fill="currentColor">
            <rect x="6" y="4" width="4" height="16" rx="1"></rect>
            <rect x="14" y="4" width="4" height="16" rx="1"></rect>
          </svg>
        </button>
      </div>
    </section>

    <audio id="audioElement" crossorigin="anonymous" class="hidden"></audio>
  </div>

  <!-- ========================================================= -->
  <!-- 3. EQUALIZADOR FLUTUANTE (ARRASTÁVEL)                     -->
  <!-- ========================================================= -->
  <!-- Bolha Minimizada -->
  <button
    id="floatBubble"
    class="fixed bottom-6 right-5 z-50 w-16 h-16 rounded-full bg-gradient-to-br from-purple-600 via-fuchsia-500 to-cyan-400 border-2 border-white/40 text-white hidden items-center justify-center flex-col bubble-pulse active:scale-90 transition-transform"
    aria-label="Abrir Equalizador Flutuante"
  >
    <svg class="w-6 h-6" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.4" stroke-linecap="round">
      <line x1="6" y1="18" x2="6" y2="10"></line>
      <line x1="12" y1="18" x2="12" y2="6"></line>
      <line x1="18" y1="18" x2="18" y2="12"></line>
    </svg>
    <span id="bubblePercent" class="text-[9px] font-black leading-none mt-0.5">100%</span>
  </button>

  <!-- Painel Flutuante Completo -->
  <div
    id="floatPanel"
    class="fixed z-50 w-[92vw] max-w-[340px] rounded-3xl glass-strong hidden flex-col overflow-hidden"
    style="top: 90px; left: 50%; transform: translateX(-50%);"
  >
    <!-- Barra de Título (Alça para arrastar com o dedo/mouse) -->
    <div id="dragHandle" class="cursor-grab active:cursor-grabbing px-4 py-3 bg-white/5 border-b border-white/10 flex items-center justify-between touch-none">
      <div class="flex items-center gap-2">
        <span class="w-2.5 h-2.5 rounded-full bg-cyan-400 shadow-[0_0_8px_#22d3ee]"></span>
        <span class="text-xs font-extrabold uppercase tracking-wider text-white">Equalizador Ultra</span>
      </div>
      <div class="flex items-center gap-1.5">
        <button id="minimizeFloatBtn" title="Minimizar" class="p-1.5 rounded-lg bg-white/10 hover:bg-white/20 text-slate-200 transition">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
            <line x1="5" y1="12" x2="19" y2="12"></line>
          </svg>
        </button>
        <button id="closeFloatBtn" title="Fechar" class="p-1.5 rounded-lg bg-rose-500/20 hover:bg-rose-500/35 text-rose-300 transition">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round">
            <line x1="18" y1="6" x2="6" y2="18"></line>
            <line x1="6" y1="6" x2="18" y2="18"></line>
          </svg>
        </button>
      </div>
    </div>

    <!-- Conteúdo do Equalizador -->
    <div class="p-4 space-y-4">
      <!-- Volume Boost Principal (100% a 500%) -->
      <div class="bg-slate-950/60 rounded-2xl p-3 border border-white/10">
        <div class="flex items-center justify-between mb-2">
          <span class="text-[11px] font-bold uppercase tracking-wider text-orange-300">Volume Boost</span>
          <span id="floatBoostValue" class="text-lg font-black text-white">100%</span>
        </div>
        <input id="boostSlider" type="range" min="100" max="500" value="100" step="5" class="slider-h slider-boost" />
        <button
          id="maxTurboBtn"
          class="w-full mt-3 py-2.5 rounded-xl text-xs font-black uppercase tracking-widest text-white bg-gradient-to-r from-orange-500 via-red-500 to-pink-600 active:scale-95 transition border border-orange-300/40"
        >
          ⚡ MAX TURBO 500%
        </button>
      </div>

      <!-- 5 Bandas de Equalizador -->
      <div class="bg-slate-950/50 rounded-2xl px-2 py-3 border border-white/10">
        <div class="grid grid-cols-5 gap-1 text-center">
          <div class="flex flex-col items-center">
            <span id="val-0" class="text-[10px] font-bold text-cyan-300 mb-1">0dB</span>
            <div class="eq-slider-wrap"><input data-band="0" type="range" min="-12" max="12" value="0" step="1" class="slider-v eq-slider" /></div>
            <span class="text-[10px] font-semibold text-slate-300 mt-1">60Hz</span>
          </div>
          <div class="flex flex-col items-center">
            <span id="val-1" class="text-[10px] font-bold text-cyan-300 mb-1">0dB</span>
            <div class="eq-slider-wrap"><input data-band="1" type="range" min="-12" max="12" value="0" step="1" class="slider-v eq-slider" /></div>
            <span class="text-[10px] font-semibold text-slate-300 mt-1">230Hz</span>
          </div>
          <div class="flex flex-col items-center">
            <span id="val-2" class="text-[10px] font-bold text-cyan-300 mb-1">0dB</span>
            <div class="eq-slider-wrap"><input data-band="2" type="range" min="-12" max="12" value="0" step="1" class="slider-v eq-slider" /></div>
            <span class="text-[10px] font-semibold text-slate-300 mt-1">910Hz</span>
          </div>
          <div class="flex flex-col items-center">
            <span id="val-3" class="text-[10px] font-bold text-cyan-300 mb-1">0dB</span>
            <div class="eq-slider-wrap"><input data-band="3" type="range" min="-12" max="12" value="0" step="1" class="slider-v eq-slider" /></div>
            <span class="text-[10px] font-semibold text-slate-300 mt-1">3.6k</span>
          </div>
          <div class="flex flex-col items-center">
            <span id="val-4" class="text-[10px] font-bold text-cyan-300 mb-1">0dB</span>
            <div class="eq-slider-wrap"><input data-band="4" type="range" min="-12" max="12" value="0" step="1" class="slider-v eq-slider" /></div>
            <span class="text-[10px] font-semibold text-slate-300 mt-1">14k</span>
          </div>
        </div>
      </div>

      <!-- Presets Rápidos -->
      <div class="grid grid-cols-3 gap-2">
        <button data-preset="bass" class="preset-btn py-2 rounded-xl text-[11px] font-bold bg-purple-500/20 hover:bg-purple-500/35 border border-purple-400/30 text-purple-200 active:scale-95 transition">
          Bass Extremo
        </button>
        <button data-preset="loud" class="preset-btn py-2 rounded-xl text-[11px] font-bold bg-orange-500/20 hover:bg-orange-500/35 border border-orange-400/30 text-orange-200 active:scale-95 transition">
          Som Alto
        </button>
        <button data-preset="normal" class="preset-btn py-2 rounded-xl text-[11px] font-bold bg-white/10 hover:bg-white/20 border border-white/15 text-slate-200 active:scale-95 transition">
          Normal
        </button>
      </div>
    </div>
  </div>

  <!-- ========================================================= -->
  <!-- JAVASCRIPT: LOGIN, WEB AUDIO API, EQUALIZADOR & DRAG      -->
  <!-- ========================================================= -->
  <script>
    // Elementos de Tela & Login
    const loginScreen = document.getElementById('loginScreen');
    const mainScreen = document.getElementById('mainScreen');
    const loginCard = document.getElementById('loginCard');
    const loginForm = document.getElementById('loginForm');
    const tokenInput = document.getElementById('tokenInput');
    const loginError = document.getElementById('loginError');
    const logoutBtn = document.getElementById('logoutBtn');

    // Toast
    const toast = document.getElementById('toast');
    const toastText = document.getElementById('toastText');
    let toastTimer = null;

    function showToast(msg) {
      toastText.textContent = msg;
      toast.classList.remove('opacity-0', 'translate-y-[-10px]');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.remove('opacity-100', 'translate-y-0');
        toast.classList.add('opacity-0', 'translate-y-[-10px]');
      }, 2200);
    }

    // Validação do Token "123"
    loginForm.addEventListener('submit', (e) => {
      e.preventDefault();
      const token = tokenInput.value.trim();

      if (token === '123') {
        loginError.classList.add('opacity-0');
        tokenInput.blur();
        loginScreen.classList.add('screen-hidden');
        mainScreen.classList.remove('screen-hidden');
        showToast('Acesso liberado! Bem-vindo.');
        resizeCanvas();
      } else {
        loginError.classList.remove('opacity-0');
        loginCard.classList.remove('animate-shake');
        void loginCard.offsetWidth; // Reinicia animação
        loginCard.classList.add('animate-shake');
        if (navigator.vibrate) navigator.vibrate([60, 40, 60]);
      }
    });

    logoutBtn.addEventListener('click', () => {
      stopTestBeat();
      audioEl.pause();
      updatePlayUI(false);
      closeFloatingEQ();
      mainScreen.classList.add('screen-hidden');
      loginScreen.classList.remove('screen-hidden');
      tokenInput.value = '';
    });

    // =========================================================
    // WEB AUDIO API: EQUALIZADOR 5 BANDAS + BOOST 500%
    // =========================================================
    const audioEl = document.getElementById('audioElement');
    const audioFileInput = document.getElementById('audioFileInput');
    const testAudioBtn = document.getElementById('testAudioBtn');
    const testAudioText = document.getElementById('testAudioText');
    const playPauseBtn = document.getElementById('playPauseBtn');
    const playIcon = document.getElementById('playIcon');
    const pauseIcon = document.getElementById('pauseIcon');
    const trackName = document.getElementById('trackName');
    const audioModeBadge = document.getElementById('audioModeBadge');
    const progressSlider = document.getElementById('progressSlider');
    const currentTimeEl = document.getElementById('currentTime');
    const durationTimeEl = document.getElementById('durationTime');
    const visPlaceholder = document.getElementById('visPlaceholder');

    let audioCtx = null;
    let sourceNode = null;
    let filters = [];
    let gainNode = null;
    let compressor = null;
    let analyser = null;
    let isTestPlaying = false;
    let testInterval = null;
    let beatStep = 0;

    const eqFreqs = [60, 230, 910, 3600, 14000];

    function initAudioEngine() {
      if (audioCtx) {
        if (audioCtx.state === 'suspended') audioCtx.resume();
        return;
      }
      const AudioContextClass = window.AudioContext || window.webkitAudioContext;
      audioCtx = new AudioContextClass();

      // 5 Bandas BiquadFilter
      filters = eqFreqs.map((freq, index) => {
        const filter = audioCtx.createBiquadFilter();
        if (index === 0) filter.type = 'lowshelf';
        else if (index === eqFreqs.length - 1) filter.type = 'highshelf';
        else filter.type = 'peaking';
        filter.frequency.value = freq;
        filter.Q.value = 1.1;
        filter.gain.value = 0;
        return filter;
      });

      // Ganho principal (Volume Boost até 500% = 5.0)
      gainNode = audioCtx.createGain();
      gainNode.gain.value = parseFloat(boostSlider.value) / 100;

      // Compressor para deixar bem alto sem estourar/distorcer demais
      compressor = audioCtx.createDynamicsCompressor();
      compressor.threshold.setValueAtTime(-10, audioCtx.currentTime);
      compressor.knee.setValueAtTime(18, audioCtx.currentTime);
      compressor.ratio.setValueAtTime(6, audioCtx.currentTime);
      compressor.attack.setValueAtTime(0.003, audioCtx.currentTime);
      compressor.release.setValueAtTime(0.2, audioCtx.currentTime);

      // Analisador para o visualizador de espectro
      analyser = audioCtx.createAnalyser();
      analyser.fftSize = 128;

      // Cadeia de áudio: filters -> gainNode -> compressor -> analyser -> destino
      for (let i = 0; i < filters.length - 1; i++) {
        filters[i].connect(filters[i + 1]);
      }
      filters[filters.length - 1].connect(gainNode);
      gainNode.connect(compressor);
      compressor.connect(analyser);
      analyser.connect(audioCtx.destination);

      // Conecta o elemento <audio> apenas uma vez
      sourceNode = audioCtx.createMediaElementSource(audioEl);
      sourceNode.connect(filters[0]);

      drawVisualizer();
    }

    // Carregar música do celular
    audioFileInput.addEventListener('change', (e) => {
      const file = e.target.files[0];
      if (!file) return;
      stopTestBeat();
      initAudioEngine();

      const url = URL.createObjectURL(file);
      audioEl.src = url;
      trackName.textContent = file.name.replace(/\.[^/.]+$/, '');
      audioModeBadge.textContent = 'ARQUIVO';
      audioModeBadge.className = 'shrink-0 text-[10px] font-bold px-2.5 py-1 rounded-full bg-purple-500/25 text-purple-200 border border-purple-400/30';
      visPlaceholder.classList.add('hidden');

      audioEl.play().then(() => {
        updatePlayUI(true);
        showToast('Música carregada! Aumente o Boost.');
      }).catch(() => {});
    });

    // Gerador de Áudio de Teste (Batida eletrônica limpa)
    function triggerKick(time) {
      const osc = audioCtx.createOscillator();
      const env = audioCtx.createGain();
      osc.type = 'sine';
      osc.frequency.setValueAtTime(145, time);
      osc.frequency.exponentialRampToValueAtTime(42, time + 0.14);
      env.gain.setValueAtTime(0.95, time);
      env.gain.exponentialRampToValueAtTime(0.001, time + 0.28);
      osc.connect(env);
      env.connect(filters[0]);
      osc.start(time);
      osc.stop(time + 0.29);
    }

    function triggerSynth(time, freq) {
      const osc = audioCtx.createOscillator();
      const env = audioCtx.createGain();
      osc.type = 'triangle';
      osc.frequency.setValueAtTime(freq, time);
      env.gain.setValueAtTime(0.28, time);
      env.gain.exponentialRampToValueAtTime(0.001, time + 0.22);
      osc.connect(env);
      env.connect(filters[0]);
      osc.start(time);
      osc.stop(time + 0.23);
    }

    function startTestBeat() {
      initAudioEngine();
      audioEl.pause();
      isTestPlaying = true;
      beatStep = 0;
      const notes = [110, 110, 130.81, 146.83, 110, 164.81, 146.83, 130.81];

      trackName.textContent = 'Batida Ultra Bass (Teste)';
      audioModeBadge.textContent = 'TESTE AO VIVO';
      audioModeBadge.className = 'shrink-0 text-[10px] font-bold px-2.5 py-1 rounded-full bg-cyan-500/25 text-cyan-200 border border-cyan-400/30';
      testAudioText.textContent = 'Parar Teste';
      visPlaceholder.classList.add('hidden');
      updatePlayUI(true);

      const playStep = () => {
        if (!isTestPlaying) return;
        const now = audioCtx.currentTime;
        if (beatStep % 2 === 0) triggerKick(now);
        triggerSynth(now, notes[beatStep % notes.length]);
        beatStep++;
      };

      playStep();
      testInterval = setInterval(playStep, 260);
      showToast('Áudio de teste ativo! Teste o MAX TURBO.');
    }

    function stopTestBeat() {
      isTestPlaying = false;
      clearInterval(testInterval);
      testInterval = null;
      testAudioText.textContent = 'Áudio de Teste';
    }

    testAudioBtn.addEventListener('click', () => {
      if (isTestPlaying) {
        stopTestBeat();
        updatePlayUI(false);
        audioModeBadge.textContent = 'PAUSADO';
      } else {
        startTestBeat();
      }
    });

    // Botão Play / Pause
    playPauseBtn.addEventListener('click', () => {
      initAudioEngine();
      if (isTestPlaying) {
        stopTestBeat();
        updatePlayUI(false);
        return;
      }
      if (!audioEl.src) {
        startTestBeat();
        return;
      }
      if (audioEl.paused) {
        audioEl.play();
        updatePlayUI(true);
        visPlaceholder.classList.add('hidden');
      } else {
        audioEl.pause();
        updatePlayUI(false);
      }
    });

    function updatePlayUI(playing) {
      if (playing) {
        playIcon.classList.add('hidden');
        pauseIcon.classList.remove('hidden');
      } else {
        playIcon.classList.remove('hidden');
        pauseIcon.classList.add('hidden');
      }
    }

    // Progresso da música
    function formatTime(sec) {
      if (!isFinite(sec)) return '0:00';
      const m = Math.floor(sec / 60);
      const s = Math.floor(sec % 60);
      return `${m}:${s < 10 ? '0' : ''}${s}`;
    }

    audioEl.addEventListener('timeupdate', () => {
      if (audioEl.duration) {
        progressSlider.value = (audioEl.currentTime / audioEl.duration) * 100;
        currentTimeEl.textContent = formatTime(audioEl.currentTime);
        durationTimeEl.textContent = formatTime(audioEl.duration);
      }
    });

    progressSlider.addEventListener('input', () => {
      if (audioEl.duration) {
        audioEl.currentTime = (progressSlider.value / 100) * audioEl.duration;
      }
    });

    audioEl.addEventListener('ended', () => updatePlayUI(false));

    // =========================================================
    // VISUALIZADOR DE ESPECTRO (CANVAS)
    // =========================================================
    const canvas = document.getElementById('visualizer');
    const ctx = canvas.getContext('2d');

    function resizeCanvas() {
      const rect = canvas.parentElement.getBoundingClientRect();
      canvas.width = rect.width || 320;
      canvas.height = rect.height || 140;
    }
    window.addEventListener('resize', resizeCanvas);

    function drawVisualizer() {
      requestAnimationFrame(drawVisualizer);
      if (!analyser) return;

      const bufferLength = analyser.frequencyBinCount;
      const dataArray = new Uint8Array(bufferLength);
      analyser.getByteFrequencyData(dataArray);

      ctx.clearRect(0, 0, canvas.width, canvas.height);

      const barCount = 32;
      const barWidth = (canvas.width / barCount) * 0.72;
      const gap = (canvas.width / barCount) * 0.28;

      for (let i = 0; i < barCount; i++) {
        const value = dataArray[i] || 0;
        const percent = value / 255;
        const barHeight = Math.max(4, percent * (canvas.height - 14));
        const x = i * (barWidth + gap) + gap / 2;
        const y = canvas.height - barHeight;

        const grad = ctx.createLinearGradient(0, y, 0, canvas.height);
        if (percent > 0.78) {
          grad.addColorStop(0, '#f97316');
          grad.addColorStop(0.5, '#ec4899');
          grad.addColorStop(1, '#7c3aed');
        } else {
          grad.addColorStop(0, '#22d3ee');
          grad.addColorStop(1, '#7c3aed');
        }

        ctx.fillStyle = grad;
        ctx.beginPath();
        ctx.roundRect(x, y, barWidth, barHeight, [6, 6, 0, 0]);
        ctx.fill();
      }
    }

    // =========================================================
    // CONTROLES DO EQUALIZADOR FLUTUANTE
    // =========================================================
    const toggleFloatBtn = document.getElementById('toggleFloatBtn');
    const toggleFloatText = document.getElementById('toggleFloatText');
    const floatPanel = document.getElementById('floatPanel');
    const floatBubble = document.getElementById('floatBubble');
    const minimizeFloatBtn = document.getElementById('minimizeFloatBtn');
    const closeFloatBtn = document.getElementById('closeFloatBtn');

    const boostSlider = document.getElementById('boostSlider');
    const floatBoostValue = document.getElementById('floatBoostValue');
    const mainBoostValue = document.getElementById('mainBoostValue');
    const bubblePercent = document.getElementById('bubblePercent');
    const boostBadge = document.getElementById('boostBadge');
    const maxTurboBtn = document.getElementById('maxTurboBtn');
    const eqSliders = document.querySelectorAll('.eq-slider');
    const presetBtns = document.querySelectorAll('.preset-btn');

    let isFloatOpen = false;

    function openFloatingEQ() {
      isFloatOpen = true;
      floatPanel.classList.remove('hidden');
      floatPanel.classList.add('flex');
      floatBubble.classList.add('hidden');
      floatBubble.classList.remove('flex');
      toggleFloatText.textContent = 'Ocultar Equalizador Flutuante';
    }

    function minimizeFloatingEQ() {
      floatPanel.classList.add('hidden');
      floatPanel.classList.remove('flex');
      floatBubble.classList.remove('hidden');
      floatBubble.classList.add('flex');
    }

    function closeFloatingEQ() {
      isFloatOpen = false;
      floatPanel.classList.add('hidden');
      floatPanel.classList.remove('flex');
      floatBubble.classList.add('hidden');
      floatBubble.classList.remove('flex');
      toggleFloatText.textContent = 'Ativar Equalizador Flutuante';
    }

    toggleFloatBtn.addEventListener('click', () => {
      initAudioEngine();
      if (isFloatOpen) closeFloatingEQ();
      else openFloatingEQ();
    });

    minimizeFloatBtn.addEventListener('click', minimizeFloatingEQ);
    closeFloatBtn.addEventListener('click', closeFloatingEQ);
    floatBubble.addEventListener('click', openFloatingEQ);

    // Atualizar Volume Boost (100% a 500%)
    function setBoost(percent) {
      const val = Math.min(500, Math.max(100, Number(percent)));
      boostSlider.value = val;
      floatBoostValue.textContent = `${val}%`;
      mainBoostValue.textContent = `${val}%`;
      bubblePercent.textContent = `${val}%`;

      if (gainNode && audioCtx) {
        gainNode.gain.setTargetAtTime(val / 100, audioCtx.currentTime, 0.03);
      }

      if (val >= 450) {
        boostBadge.textContent = 'ULTRA TURBO';
        boostBadge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-red-500/25 text-orange-300 border border-red-400/40';
        maxTurboBtn.classList.add('turbo-active');
      } else if (val >= 250) {
        boostBadge.textContent = 'SOM ALTO';
        boostBadge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-purple-500/25 text-purple-200 border border-purple-400/40';
        maxTurboBtn.classList.remove('turbo-active');
      } else {
        boostBadge.textContent = 'NORMAL';
        boostBadge.className = 'text-[10px] font-bold px-2 py-0.5 rounded-full bg-cyan-500/20 text-cyan-300 border border-cyan-400/30';
        maxTurboBtn.classList.remove('turbo-active');
      }
    }

    boostSlider.addEventListener('input', (e) => {
      initAudioEngine();
      setBoost(e.target.value);
    });

    maxTurboBtn.addEventListener('click', () => {
      initAudioEngine();
      setBoost(500);
      if (navigator.vibrate) navigator.vibrate(40);
      showToast('⚡ MAX TURBO 500% ATIVADO!');
    });

    // Atualizar bandas do Equalizador
    function setEQBand(index, dbVal) {
      const db = Number(dbVal);
      const label = document.getElementById(`val-${index}`);
      if (label) label.textContent = `${db > 0 ? '+' : ''}${db}dB`;
      if (filters[index] && audioCtx) {
        filters[index].gain.setTargetAtTime(db, audioCtx.currentTime, 0.03);
      }
    }

    eqSliders.forEach((slider) => {
      slider.addEventListener('input', (e) => {
        initAudioEngine();
        setEQBand(e.target.dataset.band, e.target.value);
      });
    });

    // Presets Rápidos
    const presets = {
      bass: { bands: [10, 6, 0, 2, 4], boost: 260, label: 'Bass Extremo ativado!' },
      loud: { bands: [6, 5, 6, 7, 6], boost: 400, label: 'Som Alto ativado!' },
      normal: { bands: [0, 0, 0, 0, 0], boost: 100, label: 'Equalizador em modo Normal.' }
    };

    presetBtns.forEach((btn) => {
      btn.addEventListener('click', () => {
        initAudioEngine();
        const p = presets[btn.dataset.preset];
        if (!p) return;
        p.bands.forEach((db, idx) => {
          eqSliders[idx].value = db;
          setEQBand(idx, db);
        });
        setBoost(p.boost);
        showToast(p.label);
      });
    });

    // =========================================================
    // ARRASTAR O PAINEL FLUTUANTE (TOUCH & MOUSE)
    // =========================================================
    const dragHandle = document.getElementById('dragHandle');
    let isDragging = false;
    let offsetX = 0;
    let offsetY = 0;

    function startDrag(clientX, clientY) {
      const rect = floatPanel.getBoundingClientRect();
      isDragging = true;
      // Remove centralização via transform na primeira arrastada
      floatPanel.style.transform = 'none';
      floatPanel.style.left = `${rect.left}px`;
      floatPanel.style.top = `${rect.top}px`;
      offsetX = clientX - rect.left;
      offsetY = clientY - rect.top;
    }

    function moveDrag(clientX, clientY) {
      if (!isDragging) return;
      const maxX = window.innerWidth - floatPanel.offsetWidth;
      const maxY = window.innerHeight - floatPanel.offsetHeight;
      let newX = clientX - offsetX;
      let newY = clientY - offsetY;

      newX = Math.max(4, Math.min(maxX - 4, newX));
      newY = Math.max(4, Math.min(maxY - 4, newY));

      floatPanel.style.left = `${newX}px`;
      floatPanel.style.top = `${newY}px`;
    }

    function endDrag() {
      isDragging = false;
    }

    // Eventos Mouse
    dragHandle.addEventListener('mousedown', (e) => {
      if (e.target.closest('button')) return;
      startDrag(e.clientX, e.clientY);
    });
    window.addEventListener('mousemove', (e) => moveDrag(e.clientX, e.clientY));
    window.addEventListener('mouseup', endDrag);

    // Eventos Touch (Celular)
    dragHandle.addEventListener('touchstart', (e) => {
      if (e.target.closest('button')) return;
      const t = e.touches[0];
      startDrag(t.clientX, t.clientY);
    }, { passive: true });
    window.addEventListener('touchmove', (e) => {
      if (!isDragging) return;
      const t = e.touches[0];
      moveDrag(t.clientX, t.clientY);
    }, { passive: true });
    window.addEventListener('touchend', endDrag);

    // Inicializar tamanho do canvas
    window.addEventListener('load', resizeCanvas);
  </script>
</body>
</html>
