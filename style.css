<!DOCTYPE html>
<html lang="es" class="dark">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Observatorio de la Singularidad Tecnológica</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;600&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      darkMode: 'class',
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            obsidian: '#090d16',
            panel: '#111827',
            borderDark: '#1f2937',
            cyanGlow: '#06b6d4',
            indigoGlow: '#6366f1'
          }
        }
      }
    }
  </script>
  <style>
    body {
      background-color: #090d16;
      color: #f3f4f6;
      overflow-x: hidden;
    }
    .glass-card {
      background: rgba(17, 24, 39, 0.78);
      backdrop-filter: blur(12px);
      border: 1px solid rgba(55, 65, 81, 0.5);
    }
    .gradient-text {
      background: linear-gradient(135deg, #38bdf8 0%, #818cf8 50%, #c084fc 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }
    .pulse-ring {
      animation: pulseRing 3s cubic-bezier(0.4, 0, 0.6, 1) infinite;
    }
    @keyframes pulseRing {
      0%, 100% { opacity: 0.9; transform: scale(1); }
      50% { opacity: 0.4; transform: scale(1.03); }
    }
  </style>
</head>
<body class="min-h-screen font-sans antialiased selection:bg-cyan-500/30 selection:text-cyan-200">

  <!-- Barra de Navegación Superior -->
  <header class="sticky top-0 z-50 glass-card border-b border-gray-800/80">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
      <div class="flex items-center gap-3">
        <div class="w-9 h-9 rounded-xl bg-gradient-to-br from-cyan-500 to-indigo-600 flex items-center justify-center shadow-lg shadow-cyan-500/20">
          <svg class="w-5 h-5 text-white" fill="none" stroke="currentColor" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M13 10V3L4 14h7v7l9-11h-7z"/>
          </svg>
        </div>
        <div>
          <span class="font-bold tracking-tight text-white text-base sm:text-lg">SINGULARIDAD<span class="text-cyan-400">.AI</span></span>
          <span class="hidden md:inline-block ml-2 text-xs px-2 py-0.5 rounded-full bg-cyan-500/10 text-cyan-300 border border-cyan-500/20">Investigación 2026</span>
        </div>
      </div>

      <nav class="flex items-center gap-1 sm:gap-2">
        <button onclick="switchTab('simulador')" id="tab-simulador" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium bg-cyan-500/15 text-cyan-300 border border-cyan-500/30 transition">
          Simulador
        </button>
        <button onclick="switchTab('debate')" id="tab-debate" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-gray-400 hover:text-white hover:bg-gray-800/60 transition">
          Debate 2026
        </button>
        <button onclick="switchTab('herramientas')" id="tab-herramientas" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-gray-400 hover:text-white hover:bg-gray-800/60 transition">
          ChatGPT & Claude Code
        </button>
        <button onclick="switchTab('fuentes')" id="tab-fuentes" class="tab-btn px-3 py-1.5 rounded-lg text-xs sm:text-sm font-medium text-gray-400 hover:text-white hover:bg-gray-800/60 transition">
          Fuentes
        </button>
      </nav>
    </div>
  </header>

  <!-- Hero Principal -->
  <section class="relative pt-10 pb-8 px-4 sm:px-6 lg:px-8 max-w-7xl mx-auto">
    <div class="text-center max-w-3xl mx-auto">
      <div class="inline-flex items-center gap-2 px-3 py-1 rounded-full bg-indigo-500/10 border border-indigo-500/25 text-indigo-300 text-xs font-medium mb-4">
        <span class="w-2 h-2 rounded-full bg-cyan-400 animate-ping"></span>
        Horizonte de Sucesos Cognitivo • Análisis Documental
      </div>
      <h1 class="text-3xl sm:text-5xl font-extrabold tracking-tight text-white mb-4 leading-tight">
        La <span class="gradient-text">Singularidad Tecnológica</span> y el Nacimiento de la Superinteligencia
      </h1>
      <p class="text-gray-400 text-sm sm:text-base leading-relaxed">
        Explora el instante exacto en que la Inteligencia Artificial inicia su automejora recursiva sin intervención humana, contrasta las declaraciones de Elon Musk y la comunidad científica en 2026, y configura tus propias herramientas de desarrollo autónomo.
      </p>
    </div>
  </section>

  <!-- Contenedor Dinámico de Pestañas -->
  <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 pb-20">

    <!-- PESTAÑA 1: SIMULADOR DE EXPLOSIÓN DE INTELIGENCIA -->
    <div id="view-simulador" class="tab-view space-y-6">
      <div class="grid grid-cols-1 lg:grid-cols-3 gap-6">
        
        <!-- Panel de Control -->
        <div class="glass-card rounded-2xl p-6 flex flex-col justify-between space-y-6">
          <div>
            <h2 class="text-lg font-bold text-white flex items-center gap-2 mb-1">
              <span class="text-cyan-400">01.</span> Parámetros de Automejora
            </h2>
            <p class="text-xs text-gray-400 mb-5">Ajusta las variables que gobiernan el ciclo recursivo descrito por I. J. Good y Vernor Vinge.</p>

            <div class="space-y-4">
              <div>
                <div class="flex justify-between text-xs mb-1.5">
                  <span class="text-gray-300 font-medium">Capacidad de Cómputo (ExaFLOPS)</span>
                  <span id="val-compute" class="font-mono text-cyan-400 font-semibold">500</span>
                </div>
                <input type="range" id="slider-compute" min="100" max="2000" value="500" class="w-full accent-cyan-400 cursor-pointer" oninput="updateSimulation()">
              </div>

              <div>
                <div class="flex justify-between text-xs mb-1.5">
                  <span class="text-gray-300 font-medium">Eficiencia Algorítmica Recursiva</span>
                  <span id="val-algo" class="font-mono text-indigo-400 font-semibold">1.35x</span>
                </div>
                <input type="range" id="slider-algo" min="105" max="200" value="135" class="w-full accent-indigo-400 cursor-pointer" oninput="updateSimulation()">
              </div>

              <div>
                <div class="flex justify-between text-xs mb-1.5">
                  <span class="text-gray-300 font-medium">Autonomía de Investigación (Sin Humanos)</span>
                  <span id="val-autonomy" class="font-mono text-purple-400 font-semibold">65%</span>
                </div>
                <input type="range" id="slider-autonomy" min="10" max="100" value="65" class="w-full accent-purple-400 cursor-pointer" oninput="updateSimulation()">
              </div>
            </div>
          </div>

          <div class="pt-4 border-t border-gray-800 space-y-3">
            <button onclick="triggerSingularityBoost()" class="w-full py-2.5 px-4 rounded-xl bg-gradient-to-r from-cyan-500 to-indigo-600 hover:from-cyan-400 hover:to-indigo-500 text-white font-semibold text-sm shadow-lg shadow-cyan-500/20 transition transform active:scale-95">
              Simular Salto Recursivo (Escenario Musk 2026)
            </button>
            <button onclick="resetSimulation()" class="w-full py-2 px-4 rounded-xl bg-gray-800/80 hover:bg-gray-800 text-gray-300 text-xs font-medium transition">
              Restablecer Parámetros Base
            </button>
          </div>
        </div>

        <!-- Visualizador Gráfico Canvas -->
        <div class="lg:col-span-2 glass-card rounded-2xl p-6 flex flex-col justify-between">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-4">
            <div>
              <h3 class="text-base font-bold text-white">Curva de Explosión Cognitiva (2024 – 2032)</h3>
              <p class="text-xs text-gray-400">Comparación entre inteligencia biológica humana y crecimiento exponencial de IA</p>
            </div>
            <span id="singularity-badge" class="px-3 py-1 rounded-full text-xs font-mono font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/30">
              ESTADO: PRE-SINGULARIDAD
            </span>
          </div>

          <div class="relative w-full h-64 bg-gray-950/80 rounded-xl border border-gray-800/80 p-3">
            <canvas id="singularityChart" class="w-full h-full"></canvas>
          </div>

          <!-- Métricas en Tiempo Real -->
          <div class="grid grid-cols-3 gap-3 mt-4">
            <div class="bg-gray-900/90 border border-gray-800 rounded-xl p-3">
              <div class="text-[11px] text-gray-400 uppercase tracking-wider">Año de Cruce (ASI)</div>
              <div id="metric-year" class="text-lg sm:text-xl font-bold font-mono text-cyan-400 mt-0.5">2028</div>
            </div>
            <div class="bg-gray-900/90 border border-gray-800 rounded-xl p-3">
              <div class="text-[11px] text-gray-400 uppercase tracking-wider">Factor vs. Humanidad</div>
              <div id="metric-multiplier" class="text-lg sm:text-xl font-bold font-mono text-indigo-400 mt-0.5">14,200x</div>
            </div>
            <div class="bg-gray-900/90 border border-gray-800 rounded-xl p-3">
              <div class="text-[11px] text-gray-400 uppercase tracking-wider">Control Humano</div>
              <div id="metric-control" class="text-lg sm:text-xl font-bold font-mono text-emerald-400 mt-0.5">Supervisado</div>
            </div>
          </div>
        </div>
      </div>

      <!-- Línea de Tiempo Histórica -->
      <div class="glass-card rounded-2xl p-6">
        <h3 class="text-base font-bold text-white mb-4">Evolución Histórica del Concepto</h3>
        <div class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-4">
          <div class="p-4 rounded-xl bg-gray-900/70 border border-gray-800">
            <span class="text-xs font-mono text-cyan-400 font-bold">1965 • I. J. GOOD</span>
            <h4 class="text-sm font-semibold text-white mt-1">Explosión de Inteligencia</h4>
            <p class="text-xs text-gray-400 mt-1.5 leading-relaxed">Postula que la primera máquina ultrainteligente diseñará máquinas mejores, dejando atrás al intelecto humano.</p>
          </div>
          <div class="p-4 rounded-xl bg-gray-900/70 border border-gray-800">
            <span class="text-xs font-mono text-indigo-400 font-bold">1993 • VERNOR VINGE</span>
            <h4 class="text-sm font-semibold text-white mt-1">Horizonte de Sucesos</h4>
            <p class="text-xs text-gray-400 mt-1.5 leading-relaxed">Acuña la «Singularidad Tecnológica» como el fin de la era humana predecible tras la creación de mentes sobrehumanas.</p>
          </div>
          <div class="p-4 rounded-xl bg-gray-900/70 border border-gray-800">
            <span class="text-xs font-mono text-purple-400 font-bold">2005 • RAY KURZWEIL</span>
            <h4 class="text-sm font-semibold text-white mt-1">Rendimientos Acelerados</h4>
            <p class="text-xs text-gray-400 mt-1.5 leading-relaxed">Modela el crecimiento exponencial de la computación y predice la fusión entre inteligencia biológica y digital.</p>
          </div>
          <div class="p-4 rounded-xl bg-cyan-950/30 border border-cyan-500/30">
            <span class="text-xs font-mono text-cyan-300 font-bold">2026 • DEBATE ACTUAL</span>
            <h4 class="text-sm font-semibold text-white mt-1">«Bienvenidos a la Singularidad»</h4>
            <p class="text-xs text-gray-300 mt-1.5 leading-relaxed">Elon Musk y Sam Altman declaran el inicio del despegue mientras Yann LeCun advierte sobre límites físicos y robóticos.</p>
          </div>
        </div>
      </div>
    </div>

    <!-- PESTAÑA 2: EL DEBATE DE 2026 -->
    <div id="view-debate" class="tab-view hidden space-y-6">
      <div class="grid grid-cols-1 md:grid-cols-2 gap-6">
        
        <!-- Postura 1: Aceleracionistas / Líderes Tech -->
        <div class="glass-card rounded-2xl p-6 border-l-4 border-l-cyan-500">
          <div class="flex items-center justify-between mb-3">
            <span class="px-2.5 py-1 rounded-md bg-cyan-500/10 text-cyan-300 text-xs font-semibold">POSTURA A: EL UMBRAL HA LLEGADO</span>
            <span class="text-xs text-gray-400 font-mono">2026</span>
          </div>
          <h3 class="text-xl font-bold text-white mb-2">Elon Musk (xAI) y Sam Altman (OpenAI)</h3>
          <p class="text-sm text-gray-300 leading-relaxed mb-4">
            En declaraciones a lo largo de 2026, Elon Musk afirmó en X que <em class="text-cyan-300">«hemos entrado en la Singularidad»</em> y que <em class="text-cyan-300">«la superinteligencia inequívoca ha llegado»</em>, señalando que los modelos avanzados ya resuelven problemas matemáticos abiertos y multiplican la velocidad de programación. Proyecta que hacia 2030–2031 la IA superará la inteligencia combinada de toda la humanidad.
          </p>
          <div class="bg-gray-900/90 rounded-xl p-4 border border-gray-800 space-y-2">
            <div class="text-xs font-semibold text-cyan-400">Argumentos Clave:</div>
            <ul class="text-xs text-gray-400 space-y-1.5 list-disc pl-4">
              <li>Agentes de código y razonamiento que aceleran la propia investigación de IA.</li>
              <li>«Singularidad Suave» (Altman): el despegue ya comenzó de forma gradual e integrada en la economía.</li>
              <li>Abundancia material futura impulsada por robótica autónoma (Optimus) e IA.</li>
            </ul>
          </div>
        </div>

        <!-- Postura 2: Escepticismo Científico -->
        <div class="glass-card rounded-2xl p-6 border-l-4 border-l-purple-500">
          <div class="flex items-center justify-between mb-3">
            <span class="px-2.5 py-1 rounded-md bg-purple-500/10 text-purple-300 text-xs font-semibold">POSTURA B: ESCEPTICISMO CIENTÍFICO</span>
            <span class="text-xs text-gray-400 font-mono">2026</span>
          </div>
          <h3 class="text-xl font-bold text-white mb-2">Yann LeCun (Meta AI) e Investigadores</h3>
          <p class="text-sm text-gray-300 leading-relaxed mb-4">
            Yann LeCun, pionero del aprendizaje profundo, refutó directamente las declaraciones de Musk en noviembre de 2026. Argumenta que confundir el procesamiento estadístico de texto o matemáticas con verdadera inteligencia general es un error conceptual grave.
          </p>
          <div class="bg-gray-900/90 rounded-xl p-4 border border-gray-800 space-y-2">
            <div class="text-xs font-semibold text-purple-400">Argumentos Clave:</div>
            <ul class="text-xs text-gray-400 space-y-1.5 list-disc pl-4">
              <li>Los sistemas actuales carecen de sentido común físico y comprensión del mundo real.</li>
              <li>Un niño de 8 años o un animal aprende tareas físicas adaptativas que ningún robot actual iguala.</li>
              <li>Cuellos de botella reales en energía eléctrica, centros de datos y disponibilidad de chips.</li>
            </ul>
          </div>
        </div>
      </div>

      <!-- Quiz Interactivo de Comprensión -->
      <div class="glass-card rounded-2xl p-6">
        <h3 class="text-base font-bold text-white mb-1">Verificación Rápida de Conceptos</h3>
        <p class="text-xs text-gray-400 mb-4">Pon a prueba tu comprensión sobre la investigación realizada:</p>
        <div id="quiz-container" class="space-y-4">
          <p id="quiz-question" class="text-sm font-medium text-gray-200"></p>
          <div id="quiz-options" class="grid grid-cols-1 sm:grid-cols-2 gap-3"></div>
          <div id="quiz-feedback" class="text-xs font-medium hidden p-3 rounded-lg"></div>
        </div>
      </div>
    </div>

    <!-- PESTAÑA 3: INSTALACIÓN DE CHATGPT Y CLAUDE CODE -->
    <div id="view-herramientas" class="tab-view hidden space-y-6">
      <div class="glass-card rounded-2xl p-6">
        <div class="max-w-3xl">
          <h2 class="text-xl font-bold text-white mb-2">Centro de Despliegue: ChatGPT Desktop y Claude Code</h2>
          <p class="text-sm text-gray-400 leading-relaxed">
            Como entorno web en navegador, esta aplicación no puede modificar directamente los archivos de tu sistema operativo por seguridad, pero aquí tienes la guía interactiva exacta y los comandos listos para copiar e instalar ambas herramientas en tu computador.
          </p>
        </div>

        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6 mt-6">
          
          <!-- Tarjeta ChatGPT Desktop -->
          <div class="bg-gray-900/90 border border-gray-800 rounded-2xl p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-emerald-500/15 border border-emerald-500/30 flex items-center justify-center text-emerald-400 font-bold">
                    GPT
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-white">ChatGPT (App de Escritorio)</h3>
                    <span class="text-xs text-gray-400">OpenAI • macOS y Windows</span>
                  </div>
                </div>
                <span class="text-xs px-2.5 py-1 rounded-full bg-emerald-500/10 text-emerald-300 border border-emerald-500/20">GUI Nativa</span>
              </div>

              <div class="space-y-3 text-xs text-gray-300">
                <div class="p-3 rounded-xl bg-gray-950 border border-gray-800">
                  <div class="font-semibold text-white mb-1">Paso 1: Descarga Oficial</div>
                  <p class="text-gray-400">Visita <span class="text-cyan-400 font-mono">openai.com/chatgpt/desktop</span> y selecciona el instalador para Windows (.exe / Microsoft Store) o macOS (Apple Silicon .dmg).</p>
                </div>
                <div class="p-3 rounded-xl bg-gray-950 border border-gray-800">
                  <div class="font-semibold text-white mb-1">Paso 2: Atajo Global de Productividad</div>
                  <p class="text-gray-400">Usa <kbd class="px-1.5 py-0.5 bg-gray-800 rounded text-gray-200">Alt + Espacio</kbd> (Windows) u <kbd class="px-1.5 py-0.5 bg-gray-800 rounded text-gray-200">Option + Espacio</kbd> (macOS) para abrir el asistente sobre cualquier ventana o compartir pantalla.</p>
                </div>
              </div>
            </div>

            <div class="mt-5 pt-4 border-t border-gray-800 flex items-center justify-between">
              <span class="text-xs text-gray-400">Instalación vía Terminal (Windows Winget):</span>
              <button onclick="copyCommand('winget install OpenAI.ChatGPT', this)" class="px-3 py-1.5 rounded-lg bg-emerald-500/15 hover:bg-emerald-500/25 text-emerald-300 border border-emerald-500/30 text-xs font-mono transition">
                Copiar Comando
              </button>
            </div>
          </div>

          <!-- Tarjeta Claude Code -->
          <div class="bg-gray-900/90 border border-gray-800 rounded-2xl p-6 flex flex-col justify-between">
            <div>
              <div class="flex items-center justify-between mb-4">
                <div class="flex items-center gap-3">
                  <div class="w-10 h-10 rounded-xl bg-amber-500/15 border border-amber-500/30 flex items-center justify-center text-amber-400 font-bold">
                    CC
                  </div>
                  <div>
                    <h3 class="text-base font-bold text-white">Claude Code (Agente CLI)</h3>
                    <span class="text-xs text-gray-400">Anthropic • Terminal Autónoma</span>
                  </div>
                </div>
                <span class="text-xs px-2.5 py-1 rounded-full bg-amber-500/10 text-amber-300 border border-amber-500/20">Node.js 18+</span>
              </div>

              <div class="space-y-3 text-xs text-gray-300">
                <div class="p-3 rounded-xl bg-gray-950 border border-gray-800">
                  <div class="font-semibold text-white mb-1">Paso 1: Instalar paquete global vía NPM</div>
                  <div class="flex items-center justify-between bg-black/60 p-2 rounded-lg font-mono text-cyan-300 mt-1.5">
                    <span>npm install -g @anthropic-ai/claude-code</span>
                    <button onclick="copyCommand('npm install -g @anthropic-ai/claude-code', this)" class="ml-2 px-2 py-1 bg-gray-800 hover:bg-gray-700 text-gray-200 rounded text-[11px]">Copiar</button>
                  </div>
                </div>
                <div class="p-3 rounded-xl bg-gray-950 border border-gray-800">
                  <div class="font-semibold text-white mb-1">Paso 2: Iniciar sesión y programar en tu carpeta</div>
                  <div class="flex items-center justify-between bg-black/60 p-2 rounded-lg font-mono text-amber-300 mt-1.5">
                    <span>claude</span>
                    <button onclick="copyCommand('claude', this)" class="ml-2 px-2 py-1 bg-gray-800 hover:bg-gray-700 text-gray-200 rounded text-[11px]">Copiar</button>
                  </div>
                </div>
              </div>
            </div>

            <div class="mt-5 pt-4 border-t border-gray-800">
              <p class="text-[11px] text-gray-400">
                <strong class="text-gray-200">Nota técnica:</strong> Al ejecutar <code class="text-amber-300">claude</code> dentro de la carpeta de tu proyecto, el agente puede crear archivos, ejecutar pruebas y refactorizar código automáticamente.
              </p>
            </div>
          </div>

        </div>
      </div>
    </div>

    <!-- PESTAÑA 4: FUENTES DE INFORMACIÓN -->
    <div id="view-fuentes" class="tab-view hidden space-y-6">
      <div class="glass-card rounded-2xl p-6">
        <div class="flex flex-wrap items-center justify-between gap-4 mb-6">
          <div>
            <h2 class="text-xl font-bold text-white">Fuentes Bibliográficas y Periodísticas Verificadas</h2>
            <p class="text-xs text-gray-400 mt-1">Referencias utilizadas para la elaboración de este estudio y el documento PDF adjunto.</p>
          </div>
          <input type="text" id="source-search" onkeyup="filterSources()" placeholder="Filtrar fuentes (ej. Musk, Good, 2026)..." class="px-3.5 py-2 rounded-xl bg-gray-950 border border-gray-800 text-xs text-white placeholder-gray-500 focus:outline-none focus:border-cyan-500 w-full sm:w-64">
        </div>

        <div id="sources-list" class="space-y-3">
          <!-- Renderizado dinámico por JS -->
        </div>
      </div>
    </div>

  </main>

  <script>
    // --- GESTIÓN DE PESTAÑAS ---
    function switchTab(tabId) {
      document.querySelectorAll('.tab-view').forEach(el => el.classList.add('hidden'));
      document.querySelectorAll('.tab-btn').forEach(btn => {
        btn.classList.remove('bg-cyan-500/15', 'text-cyan-300', 'border', 'border-cyan-500/30');
        btn.classList.add('text-gray-400');
      });

      document.getElementById('view-' + tabId).classList.remove('hidden');
      const activeBtn = document.getElementById('tab-' + tabId);
      activeBtn.classList.remove('text-gray-400');
      activeBtn.classList.add('bg-cyan-500/15', 'text-cyan-300', 'border', 'border-cyan-500/30');

      if (tabId === 'simulador') {
        drawChart();
      }
    }

    // --- SIMULADOR DE EXPLOSIÓN DE INTELIGENCIA ---
    function updateSimulation() {
      const compute = parseInt(document.getElementById('slider-compute').value);
      const algo = parseInt(document.getElementById('slider-algo').value) / 100;
      const autonomy = parseInt(document.getElementById('slider-autonomy').value);

      document.getElementById('val-compute').textContent = compute;
      document.getElementById('val-algo').textContent = algo.toFixed(2) + 'x';
      document.getElementById('val-autonomy').textContent = autonomy + '%';

      // Cálculo heurístico del cruce de singularidad
      const intensity = (compute / 500) * Math.pow(algo, 2.2) * (autonomy / 50);
      const crossingYear = Math.max(2026, Math.min(2035, Math.round(2032 - intensity * 1.4)));
      const multiplier = Math.round(Math.pow(intensity, 3.1) * 1250);

      document.getElementById('metric-year').textContent = crossingYear;
      document.getElementById('metric-multiplier').textContent = multiplier.toLocaleString('es-ES') + 'x';

      const badge = document.getElementById('singularity-badge');
      const controlEl = document.getElementById('metric-control');

      if (autonomy >= 85 && algo >= 1.65) {
        badge.textContent = 'ESTADO: SINGULARIDAD DURA ACTIVA';
        badge.className = 'px-3 py-1 rounded-full text-xs font-mono font-semibold bg-rose-500/20 text-rose-300 border border-rose-500/40';
        controlEl.textContent = 'Autónomo (ASI)';
        controlEl.className = 'text-lg sm:text-xl font-bold font-mono text-rose-400 mt-0.5';
      } else if (intensity >= 2.2) {
        badge.textContent = 'ESTADO: SINGULARIDAD SUAVE (2026)';
        badge.className = 'px-3 py-1 rounded-full text-xs font-mono font-semibold bg-cyan-500/20 text-cyan-300 border border-cyan-500/40';
        controlEl.textContent = 'Híbrido Acelerado';
        controlEl.className = 'text-lg sm:text-xl font-bold font-mono text-cyan-400 mt-0.5';
      } else {
        badge.textContent = 'ESTADO: PRE-SINGULARIDAD';
        badge.className = 'px-3 py-1 rounded-full text-xs font-mono font-semibold bg-amber-500/15 text-amber-300 border border-amber-500/30';
        controlEl.textContent = 'Supervisado';
        controlEl.className = 'text-lg sm:text-xl font-bold font-mono text-emerald-400 mt-0.5';
      }

      drawChart(intensity);
    }

    function triggerSingularityBoost() {
      document.getElementById('slider-compute').value = 1850;
      document.getElementById('slider-algo').value = 185;
      document.getElementById('slider-autonomy').value = 95;
      updateSimulation();
    }

    function resetSimulation() {
      document.getElementById('slider-compute').value = 500;
      document.getElementById('slider-algo').value = 135;
      document.getElementById('slider-autonomy').value = 65;
      updateSimulation();
    }

    function drawChart(intensity = 2.1) {
      const canvas = document.getElementById('singularityChart');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');
      const dpr = window.devicePixelRatio || 1;
      const rect = canvas.getBoundingClientRect();
      canvas.width = rect.width * dpr;
      canvas.height = rect.height * dpr;
      ctx.scale(dpr, dpr);

      const w = rect.width;
      const h = rect.height;
      ctx.clearRect(0, 0, w, h);

      // Cuadrícula sutil
      ctx.strokeStyle = 'rgba(55, 65, 81, 0.35)';
      ctx.lineWidth = 1;
      for (let i = 1; i <= 4; i++) {
        const y = (h / 5) * i;
        ctx.beginPath();
        ctx.moveTo(0, y);
        ctx.lineTo(w, y);
        ctx.stroke();
      }

      // Línea base Inteligencia Humana (crecimiento lineal lento)
      ctx.beginPath();
      ctx.strokeStyle = '#9ca3af';
      ctx.setLineDash([5, 5]);
      ctx.lineWidth = 2;
      ctx.moveTo(20, h - 35);
      ctx.lineTo(w - 20, h - 55);
      ctx.stroke();
      ctx.setLineDash([]);

      ctx.fillStyle = '#9ca3af';
      ctx.font = '11px Inter, sans-serif';
      ctx.fillText('Capacidad Cognitiva Humana (Lineal)', 24, h - 62);

      // Curva Exponencial de IA
      ctx.beginPath();
      const grad = ctx.createLinearGradient(0, h, w, 0);
      grad.addColorStop(0, '#06b6d4');
      grad.addColorStop(0.6, '#818cf8');
      grad.addColorStop(1, '#f43f5e');
      ctx.strokeStyle = grad;
      ctx.lineWidth = 3.5;

      const steps = 60;
      for (let i = 0; i <= steps; i++) {
        const t = i / steps;
        const x = 20 + t * (w - 40);
        const expFactor = Math.pow(t, 2.8) * (intensity * 0.45);
        const y = Math.max(18, (h - 35) - expFactor * (h - 55));
        if (i === 0) ctx.moveTo(x, y);
        else ctx.lineTo(x, y);
      }
      ctx.stroke();

      ctx.fillStyle = '#38bdf8';
      ctx.font = 'bold 11px Inter, sans-serif';
      ctx.fillText('Curva Recursiva IA (Superinteligencia)', w - 230, 26);
    }

    // --- QUIZ INTERACTIVO ---
    const quizData = {
      question: "¿Cuál es la característica central que define la 'Explosión de Inteligencia' descrita por I. J. Good y la Singularidad?",
      options: [
        { text: "Que los robots reemplacen únicamente trabajos manuales en fábricas.", correct: false },
        { text: "Que la IA pueda rediseñarse y mejorarse a sí misma sin intervención humana.", correct: true },
        { text: "Que los ordenadores reduzcan su consumo eléctrico a cero.", correct: false },
        { text: "Que la IA alcance exactamente el mismo coeficiente intelectual que un humano promedio.", correct: false }
      ]
    };

    function renderQuiz() {
      document.getElementById('quiz-question').textContent = quizData.question;
      const optContainer = document.getElementById('quiz-options');
      optContainer.innerHTML = '';
      quizData.options.forEach((opt) => {
        const btn = document.createElement('button');
        btn.className = 'text-left p-3.5 rounded-xl bg-gray-900/90 hover:bg-gray-800 border border-gray-800 text-xs text-gray-200 transition';
        btn.textContent = opt.text;
        btn.onclick = () => {
          const fb = document.getElementById('quiz-feedback');
          fb.classList.remove('hidden', 'bg-emerald-500/15', 'text-emerald-300', 'bg-rose-500/15', 'text-rose-300');
          if (opt.correct) {
            fb.classList.add('bg-emerald-500/15', 'text-emerald-300');
            fb.textContent = '¡Correcto! La automejora recursiva sin cuello de botella humano es el motor de la Singularidad.';
          } else {
            fb.classList.add('bg-rose-500/15', 'text-rose-300');
            fb.textContent = 'Incorrecto. La clave de la Singularidad es la capacidad de la máquina para mejorar su propia arquitectura de forma autónoma.';
          }
        };
        optContainer.appendChild(btn);
      });
    }

    // --- FUENTES BIBLIOGRÁFICAS ---
    const sources = [
      {
        title: "Speculations Concerning the First Ultraintelligent Machine",
        author: "Irving John Good (1965) • Advances in Computers, Vol. 6",
        tag: "Fundamento Teórico",
        url: "https://doi.org/10.1016/S0065-2458(08)60418-0"
      },
      {
        title: "The Coming Technological Singularity: How to Survive in the Post-Human Era",
        author: "Vernor Vinge (1993) • NASA Lewis Research Center",
        tag: "Fundamento Teórico",
        url: "https://edoras.sdsu.edu/~vinge/misc/singularity.html"
      },
      {
        title: "From Musk to Altman, tech leaders debate whether AI singularity has begun",
        author: "Anadolu Agency (8 de diciembre de 2026)",
        tag: "Actualidad 2026",
        url: "https://www.aa.com.tr/en/world/explainer-from-musk-to-altman-tech-leaders-debate-whether-ai-singularity-has-begun/4151554"
      },
      {
        title: "Musk Says Humanity Has Entered the AI Singularity",
        author: "StratNews Global (9 de diciembre de 2026)",
        tag: "Actualidad 2026",
        url: "https://stratnewsglobal.com/technology/elon-musk-ai-singularity-universal-epic-income/"
      },
      {
        title: "Elon Musk sobre la IA: 'La superinteligencia inequívoca ha llegado. Bienvenidos a la singularidad'",
        author: "El Cronista (25 de noviembre de 2026) • Incluye respuesta de Yann LeCun",
        tag: "Debate Científico",
        url: "https://www.cronista.com/mexico/actualidad-mx/elon-musk-director-de-tesla-y-spacex-sobre-la-ia-la-superinteligencia-inequivoca-ha-llegado-bienvenidos-a-la-singularidad/"
      },
      {
        title: "Claude Code CLI & ChatGPT Desktop Official Documentation",
        author: "Anthropic & OpenAI (2026)",
        tag: "Documentación Técnica",
        url: "https://docs.anthropic.com"
      }
    ];

    function renderSources(list = sources) {
      const container = document.getElementById('sources-list');
      container.innerHTML = '';
      list.forEach(src => {
        const card = document.createElement('div');
        card.className = 'p-4 rounded-xl bg-gray-900/90 border border-gray-800 flex flex-col sm:flex-row sm:items-center justify-between gap-3';
        card.innerHTML = `
          <div>
            <span class="text-[11px] font-mono px-2 py-0.5 rounded bg-cyan-500/10 text-cyan-300 border border-cyan-500/20">${src.tag}</span>
            <h4 class="text-sm font-semibold text-white mt-1.5">${src.title}</h4>
            <p class="text-xs text-gray-400 mt-0.5">${src.author}</p>
          </div>
          <a href="${src.url}" target="_blank" rel="noopener noreferrer" class="shrink-0 px-3 py-1.5 rounded-lg bg-gray-800 hover:bg-gray-700 text-xs text-cyan-300 font-medium transition text-center">
            Consultar Fuente ↗
          </a>
        `;
        container.appendChild(card);
      });
    }

    function filterSources() {
      const q = document.getElementById('source-search').value.toLowerCase();
      const filtered = sources.filter(s =>
        s.title.toLowerCase().includes(q) ||
        s.author.toLowerCase().includes(q) ||
        s.tag.toLowerCase().includes(q)
      );
      renderSources(filtered);
    }

    // --- UTILIDAD COPIAR COMANDOS ---
    function copyCommand(cmd, btn) {
      navigator.clipboard.writeText(cmd).then(() => {
        const original = btn.textContent;
        btn.textContent = '¡Copiado!';
        btn.classList.add('text-emerald-300');
        setTimeout(() => {
          btn.textContent = original;
          btn.classList.remove('text-emerald-300');
        }, 1800);
      });
    }

    // Inicialización al cargar
    window.addEventListener('resize', () => drawChart());
    window.addEventListener('DOMContentLoaded', () => {
      updateSimulation();
      renderQuiz();
      renderSources();
    });
  </script>
</body>
</html>