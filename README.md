# chemistry-reaction-simulator
carbon footprint calculator is a calculator which shows the range of carbon emission and specific number of trees to be planted.
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ChemLab — Interactive Chemical Reaction Simulator & Validator</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;600;700&display=swap" rel="stylesheet" />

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
            obsidian: {
              950: '#060913',
              900: '#0B1120',
              850: '#0F172A',
              800: '#131C31',
              700: '#1E293B',
            }
          }
        }
      }
    };
  </script>

  <style>
    /* Custom animations and dark laboratory styling */
    @keyframes fadeSlideUp {
      from {
        opacity: 0;
        transform: translateY(12px);
      }
      to {
        opacity: 1;
        transform: translateY(0);
      }
    }

    @keyframes bubbleRise {
      0% {
        transform: translateY(0) scale(0.7);
        opacity: 0;
      }
      25% {
        opacity: 0.9;
      }
      100% {
        transform: translateY(-68px) scale(1.15);
        opacity: 0;
      }
    }

    @keyframes precipitateSettle {
      0% {
        transform: translateY(-28px);
        opacity: 0.2;
      }
      40% {
        opacity: 0.95;
      }
      100% {
        transform: translateY(16px);
        opacity: 1;
      }
    }

    @keyframes liquidWave {
      0%, 100% {
        transform: translateX(0);
      }
      50% {
        transform: translateX(-6px);
      }
    }

    @keyframes exothermicPulse {
      0%, 100% {
        filter: drop-shadow(0 0 8px rgba(245, 158, 11, 0.35));
      }
      50% {
        filter: drop-shadow(0 0 18px rgba(249, 115, 22, 0.7));
      }
    }

    .animate-result {
      animation: fadeSlideUp 0.4s cubic-bezier(0.16, 1, 0.3, 1) forwards;
    }

    .bubble-1 { animation: bubbleRise 1.8s infinite ease-in; }
    .bubble-2 { animation: bubbleRise 2.2s infinite ease-in 0.4s; }
    .bubble-3 { animation: bubbleRise 1.5s infinite ease-in 0.8s; }
    .bubble-4 { animation: bubbleRise 2.0s infinite ease-in 1.1s; }
    .bubble-5 { animation: bubbleRise 1.7s infinite ease-in 0.2s; }

    .precip-1 { animation: precipitateSettle 2.4s infinite ease-out; }
    .precip-2 { animation: precipitateSettle 2.8s infinite ease-out 0.5s; }
    .precip-3 { animation: precipitateSettle 2.2s infinite ease-out 1.0s; }
    .precip-4 { animation: precipitateSettle 2.6s infinite ease-out 1.4s; }

    .exo-glow {
      animation: exothermicPulse 2.2s infinite ease-in-out;
    }

    .formula-sub {
      font-size: 0.72em;
      line-height: 0;
      position: relative;
      vertical-align: baseline;
      bottom: -0.25em;
    }

    /* Dark obsidian molecular hex & dot grid background */
    .dark-lab-bg {
      background-color: #070B14;
      background-image:
        radial-gradient(circle at 18% 12%, rgba(6, 182, 212, 0.08), transparent 36%),
        radial-gradient(circle at 84% 22%, rgba(139, 92, 246, 0.08), transparent 38%),
        radial-gradient(rgba(148, 163, 184, 0.14) 1px, transparent 1px);
      background-size: 100% 100%, 100% 100%, 24px 24px;
    }

    .glass-panel {
      background: rgba(15, 23, 42, 0.78);
      backdrop-filter: blur(14px);
      -webkit-backdrop-filter: blur(14px);
    }

    /* Custom dark scrollbar */
    ::-webkit-scrollbar {
      width: 7px;
      height: 7px;
    }
    ::-webkit-scrollbar-track {
      background: #0B1120;
    }
    ::-webkit-scrollbar-thumb {
      background: #1E293B;
      border-radius: 9999px;
    }
    ::-webkit-scrollbar-thumb:hover {
      background: #334155;
    }
  </style>
</head>
<body class="dark dark-lab-bg text-slate-200 min-h-screen flex flex-col antialiased selection:bg-cyan-500/30 selection:text-cyan-200">

  <!-- Top Navigation Header -->
  <header class="bg-obsidian-900/90 backdrop-blur-md border-b border-slate-800/90 sticky top-0 z-30">
    <div class="max-w-7xl mx-auto px-4 sm:px-6 py-3.5 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3.5">
        <div class="w-10 h-10 rounded-xl bg-gradient-to-br from-cyan-500 via-blue-600 to-violet-600 flex items-center justify-center text-white shadow-lg shadow-cyan-500/20 ring-1 ring-white/15">
          <!-- Erlenmeyer Flask SVG Icon -->
          <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M9 3h6m-5 0v5.172a2 2 0 01-.586 1.414l-4.828 4.828A2 2 0 004 15.828V18a3 3 0 003 3h10a3 3 0 003-3v-2.172a2 2 0 00-.586-1.414l-4.828-4.828A2 2 0 0114 8.172V3M7 15h10" />
          </svg>
        </div>
        <div>
          <h1 class="text-lg sm:text-xl font-extrabold tracking-tight text-white flex items-center gap-2">
            ChemLab <span class="bg-gradient-to-r from-cyan-400 to-emerald-400 bg-clip-text text-transparent">Reactor</span>
            <span class="hidden sm:inline-block text-[10px] font-mono font-bold uppercase tracking-wider px-2 py-0.5 rounded-full bg-cyan-950/90 text-cyan-300 border border-cyan-500/30">DARK LAB v3.0</span>
          </h1>
          <p class="text-xs text-slate-400">Interactive Reaction Simulator, Formula Validator & Reactivity Workbench</p>
        </div>
      </div>

      <div class="flex flex-wrap items-center gap-2">
        <button id="togglePeriodicDrawerBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 text-xs font-semibold rounded-xl bg-cyan-950/70 hover:bg-cyan-900/80 text-cyan-300 transition border border-cyan-500/30 shadow-sm">
          <svg class="w-4 h-4 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M4 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2V6zM14 6a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2V6zM4 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2H6a2 2 0 01-2-2v-2zM14 16a2 2 0 012-2h2a2 2 0 012 2v2a2 2 0 01-2 2h-2a2 2 0 01-2-2v-2z" />
          </svg>
          <span>Periodic & Ion Pad</span>
        </button>

        <button id="openReferenceBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 text-xs font-semibold rounded-xl bg-slate-800/90 hover:bg-slate-700/90 text-slate-200 transition border border-slate-700">
          <svg class="w-4 h-4 text-violet-400" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M12 6.253v13m0-13C10.832 5.477 9.246 5 7.5 5S4.168 5.477 3 6.253v13C4.168 18.477 5.754 18 7.5 18s3.332.477 4.5 1.253m0-13C13.168 5.477 14.754 5 16.5 5c1.747 0 3.332.477 4.5 1.253v13C19.832 18.477 18.247 18 16.5 18c-1.746 0-3.332.477-4.5 1.253" />
          </svg>
          <span>Valency & Rules Guide</span>
        </button>
      </div>
    </div>
  </header>

  <!-- Main Workspace -->
  <main class="flex-1 max-w-7xl w-full mx-auto px-4 sm:px-6 py-6 space-y-5">

    <!-- Docked Metal & Halogen Reactivity Series Bar -->
    <section class="glass-panel rounded-2xl border border-slate-800/90 px-4 py-3 shadow-lg">
      <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-3">
        <div class="flex items-center gap-2 shrink-0">
          <span class="w-2 h-2 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24]"></span>
          <span class="text-[11px] font-bold uppercase tracking-wider text-slate-300">Reactivity Series</span>
          <span class="text-[11px] text-slate-500 hidden sm:inline">(Left displaces Right)</span>
        </div>

        <div class="flex flex-wrap items-center gap-1 font-mono text-[11px] overflow-x-auto">
          <span class="px-1.5 py-0.5 rounded bg-rose-500/15 text-rose-300 border border-rose-500/30 font-bold" title="Potassium (Most Reactive)">K</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-rose-500/15 text-rose-300 border border-rose-500/30 font-bold" title="Sodium">Na</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-300 border border-amber-500/30 font-bold" title="Calcium">Ca</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-300 border border-amber-500/30 font-bold" title="Magnesium">Mg</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-amber-500/15 text-amber-300 border border-amber-500/30 font-bold" title="Aluminum">Al</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 font-bold" title="Zinc">Zn</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 font-bold" title="Iron">Fe</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 font-bold" title="Lead">Pb</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-2 py-0.5 rounded bg-cyan-500/25 text-cyan-200 border border-cyan-400/50 font-extrabold shadow-[0_0_10px_rgba(6,182,212,0.25)]" title="Hydrogen Reference">[H]</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-slate-800 text-slate-400 border border-slate-700 font-bold" title="Copper">Cu</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-slate-800 text-slate-400 border border-slate-700 font-bold" title="Silver">Ag</span>
          <span class="text-slate-600">&gt;</span>
          <span class="px-1.5 py-0.5 rounded bg-slate-800 text-slate-400 border border-slate-700 font-bold" title="Gold (Least Reactive)">Au</span>

          <span class="mx-2 text-slate-700 hidden md:inline">|</span>

          <div class="hidden md:flex items-center gap-1">
            <span class="text-[10px] font-sans uppercase text-slate-500 mr-1">Halogens:</span>
            <span class="px-1.5 py-0.5 rounded bg-violet-500/15 text-violet-300 border border-violet-500/30 font-bold">F₂</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-1.5 py-0.5 rounded bg-violet-500/15 text-violet-300 border border-violet-500/30 font-bold">Cl₂</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-1.5 py-0.5 rounded bg-violet-500/15 text-violet-300 border border-violet-500/30 font-bold">Br₂</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-1.5 py-0.5 rounded bg-violet-500/15 text-violet-300 border border-violet-500/30 font-bold">I₂</span>
          </div>
        </div>
      </div>
    </section>

    <!-- Categorized Lab Experiment Presets (Sample Vials) -->
    <section class="glass-panel rounded-2xl border border-slate-800/90 p-4 sm:p-5 shadow-lg">
      <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-2 mb-3">
        <div class="flex items-center gap-2">
          <span class="w-2 h-2 rounded-full bg-cyan-400 shadow-[0_0_8px_#22d3ee]"></span>
          <h2 class="text-xs font-bold uppercase tracking-wider text-slate-300">Laboratory Sample Rack & Diagnostic Scenarios</h2>
        </div>
        <div id="presetCategoryTabs" class="flex flex-wrap gap-1.5">
          <!-- Category filter pills injected via JS -->
        </div>
      </div>

      <div id="presetsContainer" class="flex flex-wrap gap-2">
        <!-- Populated dynamically via JS -->
      </div>
    </section>

    <!-- Interactive Mini Periodic Table & Polyatomic Ion Builder Drawer -->
    <section id="periodicBuilderDrawer" class="glass-panel rounded-2xl border border-cyan-500/30 shadow-xl overflow-hidden transition-all">
      <div class="bg-slate-900/90 px-4 py-2.5 border-b border-slate-800 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2">
          <span class="px-2 py-0.5 rounded text-[10px] font-mono font-bold uppercase bg-cyan-500/20 text-cyan-300 border border-cyan-500/30">Formula Builder</span>
          <span class="text-xs font-semibold text-slate-300">Click elements, polyatomic ions, or subscripts to insert into <span id="activeTargetLabel" class="font-mono text-cyan-400 font-bold">Reactant 1</span></span>
        </div>
        <button id="closePeriodicDrawerBtn" type="button" class="text-xs text-slate-400 hover:text-white px-2 py-1 rounded-lg hover:bg-slate-800 transition">
          Hide Pad ▲
        </button>
      </div>

      <div class="p-4 grid grid-cols-1 lg:grid-cols-12 gap-4">
        <!-- Common Elements Grid -->
        <div class="lg:col-span-7">
          <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2">Periodic Elements (Click to Append)</div>
          <div id="elementPadGrid" class="grid grid-cols-6 sm:grid-cols-9 gap-1.5">
            <!-- Populated via JS -->
          </div>
        </div>

        <!-- Polyatomic Ions & Subscript Keypad -->
        <div class="lg:col-span-5 flex flex-col justify-between space-y-3 border-t lg:border-t-0 lg:border-l border-slate-800 pt-3 lg:pt-0 lg:pl-4">
          <div>
            <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2">Polyatomic Groups & Parentheses</div>
            <div id="polyatomicPadGrid" class="flex flex-wrap gap-1.5">
              <!-- Populated via JS -->
            </div>
          </div>

          <div>
            <div class="text-[11px] font-bold uppercase tracking-wider text-slate-400 mb-2">Subscript Digits & Controls</div>
            <div class="flex flex-wrap items-center gap-1.5">
              <button type="button" data-insert="2" class="pad-digit-btn px-3 py-1.5 rounded-lg font-mono text-xs font-bold bg-slate-800 hover:bg-cyan-900/60 text-cyan-300 border border-slate-700 hover:border-cyan-500/40 transition">₂ (2)</button>
              <button type="button" data-insert="3" class="pad-digit-btn px-3 py-1.5 rounded-lg font-mono text-xs font-bold bg-slate-800 hover:bg-cyan-900/60 text-cyan-300 border border-slate-700 hover:border-cyan-500/40 transition">₃ (3)</button>
              <button type="button" data-insert="4" class="pad-digit-btn px-3 py-1.5 rounded-lg font-mono text-xs font-bold bg-slate-800 hover:bg-cyan-900/60 text-cyan-300 border border-slate-700 hover:border-cyan-500/40 transition">₄ (4)</button>
              <button type="button" data-insert="5" class="pad-digit-btn px-3 py-1.5 rounded-lg font-mono text-xs font-bold bg-slate-800 hover:bg-cyan-900/60 text-cyan-300 border border-slate-700 hover:border-cyan-500/40 transition">₅ (5)</button>
              <button type="button" data-insert="6" class="pad-digit-btn px-3 py-1.5 rounded-lg font-mono text-xs font-bold bg-slate-800 hover:bg-cyan-900/60 text-cyan-300 border border-slate-700 hover:border-cyan-500/40 transition">₆ (6)</button>
              <button type="button" id="padBackspaceBtn" class="px-3 py-1.5 rounded-lg font-mono text-xs font-bold bg-rose-950/60 hover:bg-rose-900/70 text-rose-300 border border-rose-500/30 transition">⌫ Del</button>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Reaction Vessel (Input Card) -->
    <section class="glass-panel rounded-2xl border border-slate-800 shadow-xl overflow-hidden">
      <div class="bg-gradient-to-r from-slate-900 via-obsidian-800 to-slate-900 text-white px-5 py-3.5 border-b border-slate-800 flex flex-wrap items-center justify-between gap-2">
        <div class="flex items-center gap-2.5">
          <span class="flex h-2.5 w-2.5 relative">
            <span class="animate-ping absolute inline-flex h-full w-full rounded-full bg-cyan-400 opacity-75"></span>
            <span class="relative inline-flex rounded-full h-2.5 w-2.5 bg-cyan-400"></span>
          </span>
          <h2 class="text-sm font-bold tracking-wide text-slate-100">Reaction Chamber — Input Reactants</h2>
        </div>
        <div class="flex items-center gap-4 text-xs text-slate-300">
          <label class="inline-flex items-center gap-2 cursor-pointer select-none px-2.5 py-1 rounded-lg bg-slate-800/80 border border-slate-700 hover:border-amber-500/40 transition">
            <input type="checkbox" id="heatCatalystToggle" class="rounded text-amber-500 focus:ring-amber-500 bg-slate-900 border-slate-600" />
            <span>Bunsen Heat / Catalyst (<span class="font-mono text-amber-400 font-bold">Δ</span>)</span>
          </label>
        </div>
      </div>

      <div class="p-5 sm:p-6 space-y-5">
        <!-- Dynamic Reactant Boxes Row -->
        <div>
          <div class="flex items-center justify-between mb-2.5">
            <label class="text-xs font-semibold text-slate-400 uppercase tracking-wider">
              Reactant Species (<span id="reactantCountLabel" class="text-cyan-400 font-mono">2</span> / 5)
            </label>
            <button id="clearAllBtn" type="button" class="text-xs font-semibold text-slate-400 hover:text-rose-400 transition">
              Reset Lab
            </button>
          </div>

          <div id="reactantsList" class="flex flex-wrap items-stretch gap-3">
            <!-- Dynamic Reactant Boxes injected here -->
          </div>
        </div>

        <!-- Quick-Insert Chemical Formula Chips -->
        <div class="pt-3 border-t border-slate-800/80">
          <div class="flex items-center justify-between mb-2">
            <span class="text-xs font-semibold text-slate-400">Quick-Insert Stock Reagents <span class="font-normal text-slate-500">(fills focused or next empty slot)</span>:</span>
          </div>
          <div id="quickChipsContainer" class="flex flex-wrap gap-1.5">
            <!-- Quick insert chips injected here -->
          </div>
        </div>

        <!-- Primary Action Bar -->
        <div class="pt-4 border-t border-slate-800/80 flex flex-col sm:flex-row items-stretch sm:items-center justify-between gap-3">
          <div class="flex items-center gap-2">
            <button id="addReactantBtn" type="button" class="inline-flex items-center justify-center gap-1.5 px-4 py-2.5 rounded-xl text-sm font-semibold text-slate-200 bg-slate-800 hover:bg-slate-700 disabled:opacity-40 disabled:cursor-not-allowed transition border border-slate-700">
              <svg class="w-4 h-4 text-cyan-400" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M12 4v16m8-8H4" />
              </svg>
              Add Reactant
            </button>
          </div>

          <button id="runReactionBtn" type="button" class="inline-flex items-center justify-center gap-2 px-7 py-3 rounded-xl text-sm sm:text-base font-bold text-slate-950 bg-gradient-to-r from-cyan-400 via-teal-400 to-emerald-400 hover:from-cyan-300 hover:to-emerald-300 shadow-lg shadow-cyan-500/20 active:scale-[0.99] transition">
            <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.4" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M13 10V3L4 14h7v7l9-11h-7z" />
            </svg>
            Run Chemical Reaction
          </button>
        </div>
      </div>
    </section>

    <!-- Output / Results Stage -->
    <section id="outputSection" aria-live="polite" class="space-y-4">
      <!-- Populated dynamically on load and simulation -->
    </section>

  </main>

  <!-- Reference Modal: Reactivity Series & Common Ions -->
  <div id="referenceModal" class="fixed inset-0 z-50 hidden items-center justify-center bg-black/75 backdrop-blur-sm p-4">
    <div class="bg-obsidian-900 rounded-2xl max-w-3xl w-full max-h-[88vh] flex flex-col shadow-2xl border border-slate-700 overflow-hidden animate-result">
      <div class="px-6 py-4 bg-slate-950 text-white border-b border-slate-800 flex items-center justify-between">
        <div>
          <h3 class="text-base font-bold text-cyan-300">Chemistry Reference & Valency Rules</h3>
          <p class="text-xs text-slate-400">Metal Reactivity Series, Halogen Activity & Common Polyatomic Ions</p>
        </div>
        <button id="closeReferenceBtn" type="button" class="p-1.5 rounded-lg text-slate-400 hover:text-white hover:bg-slate-800 transition">
          <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
            <path stroke-linecap="round" stroke-linejoin="round" d="M6 18L18 6M6 6l12 12" />
          </svg>
        </button>
      </div>

      <div class="p-6 overflow-y-auto space-y-6 text-sm text-slate-300">
        <!-- Metal Reactivity Series -->
        <div>
          <h4 class="font-bold text-white mb-2 flex items-center gap-2">
            <span class="px-2 py-0.5 text-xs rounded bg-cyan-500/20 text-cyan-300 border border-cyan-500/30">Single Displacement Rule</span>
            Metal Reactivity Series (Most to Least Reactive)
          </h4>
          <p class="text-xs text-slate-400 mb-3">A more reactive metal displaces a less reactive metal (or Hydrogen from acids/water) from its compound.</p>
          <div class="flex flex-wrap items-center gap-1.5 bg-slate-950 p-3 rounded-xl border border-slate-800 font-mono text-xs">
            <span class="px-2 py-1 rounded bg-rose-500/20 text-rose-300 font-bold">K</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-rose-500/20 text-rose-300 font-bold">Na</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-amber-500/20 text-amber-300 font-bold">Ca</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-amber-500/20 text-amber-300 font-bold">Mg</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-amber-500/20 text-amber-300 font-bold">Al</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-emerald-500/20 text-emerald-300 font-bold">Zn</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-emerald-500/20 text-emerald-300 font-bold">Fe</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-emerald-500/20 text-emerald-300 font-bold">Pb</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2.5 py-1 rounded bg-cyan-500/25 text-cyan-200 border border-cyan-400/40 font-bold">[H]</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-slate-800 text-slate-400 font-bold">Cu</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-slate-800 text-slate-400 font-bold">Ag</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2 py-1 rounded bg-slate-800 text-slate-400 font-bold">Au</span>
          </div>
          <p class="text-[11px] text-slate-400 mt-1.5">* Metals to the right of <strong class="text-cyan-300">[H]</strong> (Cu, Ag, Au) cannot displace hydrogen from non-oxidizing acids like HCl or dilute H₂SO₄.</p>
        </div>

        <!-- Halogen Series -->
        <div>
          <h4 class="font-bold text-white mb-2">Halogen Reactivity Series</h4>
          <div class="flex items-center gap-2 bg-slate-950 p-3 rounded-xl border border-slate-800 font-mono text-xs">
            <span class="px-2.5 py-1 rounded bg-violet-500/20 text-violet-300 font-bold">F₂</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2.5 py-1 rounded bg-violet-500/20 text-violet-300 font-bold">Cl₂</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2.5 py-1 rounded bg-violet-500/20 text-violet-300 font-bold">Br₂</span>
            <span class="text-slate-600">&gt;</span>
            <span class="px-2.5 py-1 rounded bg-violet-500/20 text-violet-300 font-bold">I₂</span>
          </div>
        </div>

        <!-- Common Valencies & Polyatomic Ions -->
        <div>
          <h4 class="font-bold text-white mb-2">Common Oxidation States & Polyatomic Ions</h4>
          <div class="grid grid-cols-1 sm:grid-cols-2 gap-3 text-xs">
            <div class="p-3.5 rounded-xl bg-slate-950 border border-slate-800">
              <div class="font-bold text-cyan-300 mb-1.5">Common Cations (+)</div>
              <ul class="space-y-1 text-slate-300 font-mono">
                <li>Group 1 (+1): H⁺, Li⁺, Na⁺, K⁺, Ag⁺, NH₄⁺</li>
                <li>Group 2 (+2): Mg²⁺, Ca²⁺, Ba²⁺, Zn²⁺, Cu²⁺, Fe²⁺, Pb²⁺</li>
                <li>Group 3 (+3): Al³⁺, Fe³⁺</li>
              </ul>
            </div>
            <div class="p-3.5 rounded-xl bg-slate-950 border border-slate-800">
              <div class="font-bold text-emerald-300 mb-1.5">Common Anions (-)</div>
              <ul class="space-y-1 text-slate-300 font-mono">
                <li>-1 Charge: F⁻, Cl⁻, Br⁻, I⁻, OH⁻, NO₃⁻, HCO₃⁻, CH₃COO⁻</li>
                <li>-2 Charge: O²⁻, S²⁻, SO₄²⁻, CO₃²⁻</li>
                <li>-3 Charge: N³⁻, PO₄³⁻</li>
              </ul>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <!-- Footer -->
  <footer class="border-t border-slate-800/80 bg-obsidian-950/80 py-4 px-4 text-center text-xs text-slate-500">
    ChemLab Reactor &bull; Dark Laboratory Edition &bull; IUPAC Naming, Stoichiometric Balancing & Valency Verification
  </footer>

  <!-- Comprehensive Chemistry Engine & UI Logic -->
  <script>
    /**
     * ============================================================================
     * 1. PERIODIC TABLE & CHEMICAL KNOWLEDGE BASE
     * ============================================================================
     */
    const PERIODIC_TABLE = {
      H:  { name: "Hydrogen", number: 1, category: "nonmetal", valences: [1, -1] },
      He: { name: "Helium", number: 2, category: "noble", valences: [0] },
      Li: { name: "Lithium", number: 3, category: "alkali", valences: [1] },
      Be: { name: "Beryllium", number: 4, category: "alkaline", valences: [2] },
      B:  { name: "Boron", number: 5, category: "metalloid", valences: [3] },
      C:  { name: "Carbon", number: 6, category: "nonmetal", valences: [4, -4, 2] },
      N:  { name: "Nitrogen", number: 7, category: "nonmetal", valences: [-3, 3, 5, 4, 2] },
      O:  { name: "Oxygen", number: 8, category: "nonmetal", valences: [-2, -1] },
      F:  { name: "Fluorine", number: 9, category: "halogen", valences: [-1] },
      Ne: { name: "Neon", number: 10, category: "noble", valences: [0] },
      Na: { name: "Sodium", number: 11, category: "alkali", valences: [1] },
      Mg: { name: "Magnesium", number: 12, category: "alkaline", valences: [2] },
      Al: { name: "Aluminum", number: 13, category: "metal", valences: [3] },
      Si: { name: "Silicon", number: 14, category: "metalloid", valences: [4, -4] },
      P:  { name: "Phosphorus", number: 15, category: "nonmetal", valences: [-3, 3, 5] },
      S:  { name: "Sulfur", number: 16, category: "nonmetal", valences: [-2, 4, 6] },
      Cl: { name: "Chlorine", number: 17, category: "halogen", valences: [-1, 1, 3, 5, 7] },
      Ar: { name: "Argon", number: 18, category: "noble", valences: [0] },
      K:  { name: "Potassium", number: 19, category: "alkali", valences: [1] },
      Ca: { name: "Calcium", number: 20, category: "alkaline", valences: [2] },
      Sc: { name: "Scandium", number: 21, category: "transition", valences: [3] },
      Ti: { name: "Titanium", number: 22, category: "transition", valences: [4, 3] },
      V:  { name: "Vanadium", number: 23, category: "transition", valences: [5, 4, 3, 2] },
      Cr: { name: "Chromium", number: 24, category: "transition", valences: [3, 6, 2] },
      Mn: { name: "Manganese", number: 25, category: "transition", valences: [2, 4, 7] },
      Fe: { name: "Iron", number: 26, category: "transition", valences: [2, 3] },
      Co: { name: "Cobalt", number: 27, category: "transition", valences: [2, 3] },
      Ni: { name: "Nickel", number: 28, category: "transition", valences: [2, 3] },
      Cu: { name: "Copper", number: 29, category: "transition", valences: [2, 1] },
      Zn: { name: "Zinc", number: 30, category: "transition", valences: [2] },
      Ga: { name: "Gallium", number: 31, category: "metal", valences: [3] },
      Ge: { name: "Germanium", number: 32, category: "metalloid", valences: [4] },
      As: { name: "Arsenic", number: 33, category: "metalloid", valences: [-3, 3, 5] },
      Se: { name: "Selenium", number: 34, category: "nonmetal", valences: [-2, 4, 6] },
      Br: { name: "Bromine", number: 35, category: "halogen", valences: [-1, 1, 5] },
      Kr: { name: "Krypton", number: 36, category: "noble", valences: [0] },
      Rb: { name: "Rubidium", number: 37, category: "alkali", valences: [1] },
      Sr: { name: "Strontium", number: 38, category: "alkaline", valences: [2] },
      Ag: { name: "Silver", number: 47, category: "transition", valences: [1] },
      Cd: { name: "Cadmium", number: 48, category: "transition", valences: [2] },
      Sn: { name: "Tin", number: 50, category: "metal", valences: [2, 4] },
      I:  { name: "Iodine", number: 53, category: "halogen", valences: [-1, 1, 5, 7] },
      Xe: { name: "Xenon", number: 54, category: "noble", valences: [0] },
      Cs: { name: "Cesium", number: 55, category: "alkali", valences: [1] },
      Ba: { name: "Barium", number: 56, category: "alkaline", valences: [2] },
      Pt: { name: "Platinum", number: 78, category: "transition", valences: [2, 4] },
      Au: { name: "Gold", number: 79, category: "transition", valences: [1, 3] },
      Hg: { name: "Mercury", number: 80, category: "transition", valences: [1, 2] },
      Pb: { name: "Lead", number: 82, category: "metal", valences: [2, 4] }
    };

    // Known Chemically Invalid / Impossible Formulas with Detailed Educational Diagnostics
    const INVALID_VALENCY_RULES = {
      "H3O2": "Hydronium (H₃O⁺) carries a +1 charge and cannot pair with an extra oxygen atom as neutral 'H₃O₂'. Neutral water is H₂O and hydrogen peroxide is H₂O₂.",
      "H2O3": "Trioxidane (H₂O₃) is extremely unstable and decomposes instantaneously; standard stable oxides of hydrogen are Water (H₂O) and Hydrogen Peroxide (H₂O₂).",
      "HO": "A neutral 'HO' molecule is an unstable hydroxyl radical (•OH), not a stable compound. In compounds, hydroxide is an anion (OH⁻) paired with a cation like NaOH.",
      "H3O": "H₃O⁺ is the hydronium cation (+1 charge), not a neutral isolable compound without a counter-anion.",
      "NaCl2": "Sodium (Na) is an alkali metal with a fixed +1 oxidation state, and Chlorine (Cl) forms a -1 chloride ion. They combine in a 1:1 ratio as NaCl (Sodium Chloride), never NaCl₂.",
      "Na2Cl": "Sodium (Na⁺) and Chloride (Cl⁻) combine in a 1:1 ratio to balance charges (+1 and -1), forming NaCl, not Na₂Cl.",
      "KCl2": "Potassium (K) has a +1 charge and Chloride (Cl) has a -1 charge. The valid neutral formula is KCl.",
      "LiCl2": "Lithium (Li) has a +1 charge and Chloride (Cl) has a -1 charge. The valid neutral formula is LiCl.",
      "CaCl": "Calcium (Ca) is an alkaline earth metal with a +2 charge, while Chloride (Cl) has a -1 charge. Two Cl⁻ ions are required to balance Ca²⁺, forming CaCl₂ (Calcium Chloride).",
      "MgCl": "Magnesium (Mg) forms a +2 cation (Mg²⁺) and Chlorine forms a -1 anion (Cl⁻). Neutral magnesium chloride must be MgCl₂.",
      "BaCl": "Barium (Ba²⁺) requires two Chloride (Cl⁻) ions for charge neutrality, forming BaCl₂.",
      "ZnCl": "Zinc (Zn²⁺) has a +2 oxidation state and requires two Cl⁻ ions to form neutral ZnCl₂.",
      "AlCl2": "Aluminum (Al) has a stable +3 oxidation state (Al³⁺), requiring three Chloride (Cl⁻) ions to form AlCl₃.",
      "AlCl": "Aluminum (Al³⁺) requires three Cl⁻ ions to balance its +3 charge, forming AlCl₃.",
      "AlO": "Aluminum has a +3 charge (Al³⁺) and Oxygen has a -2 charge (O²⁻). Criss-crossing valencies gives Al₂O₃ (Aluminum Oxide), not AlO.",
      "Al2O": "Aluminum (+3) and Oxygen (-2) balance charges in a 2:3 ratio as Al₂O₃.",
      "NaO": "Sodium (+1) and Oxide (-2) combine in a 2:1 ratio as Na₂O (Sodium Oxide), or as sodium peroxide Na₂O₂.",
      "CaO2": "Calcium (+2) and Oxide (-2) balance in a 1:1 ratio as CaO (Calcium Oxide).",
      "Mg2O": "Magnesium (+2) and Oxygen (-2) combine in a 1:1 ratio as MgO (Magnesium Oxide).",
      "CO3": "Carbonate (CO₃²⁻) is a polyatomic anion with a -2 charge, not a neutral compound. It must bond with cations (e.g., CaCO₃ or Na₂CO₃). Neutral carbon oxides are CO and CO₂.",
      "SO4": "Sulfate (SO₄²⁻) is a polyatomic ion with a -2 charge, not a neutral compound. Pair it with cations like H₂SO₄ or CuSO₄ (or use sulfur trioxide, SO₃).",
      "NO3": "Nitrate (NO₃⁻) is a polyatomic ion carrying a -1 charge. Neutral nitrogen oxides include NO, NO₂, and N₂O₅.",
      "OH": "Hydroxide (OH⁻) is a negatively charged polyatomic ion (-1) and cannot exist alone as a neutral compound without a cation (e.g., NaOH).",
      "NH4": "Ammonium (NH₄⁺) is a positively charged polyatomic cation (+1). The neutral molecule is Ammonia (NH₃), or an ammonium salt like NH₄Cl.",
      "C2H8": "Carbon can form a maximum of 4 covalent bonds (tetravalency). For 2 carbons, the maximum saturated hydrogen count is C₂H₆ (Ethane, CₙH₂ₙ₊₂).",
      "CH5": "Carbon has only 4 valence electrons and cannot form 5 stable covalent bonds in a neutral molecule. Saturated methane is CH₄.",
      "CH6": "Exceeds carbon's tetravalency (maximum 4 bonds per carbon atom). Methane is CH₄.",
      "H2": null, // valid
      "H3": "Triatomic hydrogen (H₃) is unstable and does not exist as a normal neutral gas; elemental hydrogen exists as diatomic H₂.",
      "O4": "Elemental oxygen exists as diatomic O₂ or triatomic Ozone (O₃), not O₄.",
      "Cl3": "Elemental chlorine is diatomic (Cl₂) because each chlorine atom shares one electron to complete its octet.",
      "Na2": "Sodium is a metallic solid represented simply by its atomic symbol Na, not as a diatomic molecule Na₂.",
      "Fe2": "Elemental iron is a metallic solid written as Fe, not Fe₂.",
      "Cu2": "Elemental copper is a metallic solid written as Cu, not Cu₂.",
      "H2Cl": "Hydrogen (+1) and Chlorine (-1) combine in a 1:1 ratio to form HCl (Hydrochloric Acid).",
      "HSO4": "Hydrogen sulfate (HSO₄⁻) carries a -1 charge. Neutral sulfuric acid requires two H⁺ ions: H₂SO₄.",
      "NaSO4": "Sodium (+1) and Sulfate (SO₄²⁻) require two Na⁺ ions for neutrality: Na₂SO₄ (Sodium Sulfate).",
      "CaNO3": "Calcium (+2) and Nitrate (NO₃⁻) require two nitrate ions: Ca(NO₃)₂.",
      "MgOH": "Magnesium (+2) requires two hydroxide ions (OH⁻) to form a neutral compound: Mg(OH)₂.",
      "MgOH2": "Without parentheses, 'MgOH2' means 1 Mg, 1 O, and 2 H atoms. Hydroxide (OH⁻) is a polyatomic group, so write Mg(OH)₂.",
      "CaOH2": "Without parentheses, 'CaOH2' implies 1 Oxygen and 2 Hydrogens. Use parentheses around the hydroxide polyatomic ion: Ca(OH)₂."
    };

    // Rich Chemical Dictionary (Formula -> IUPAC/Common Name, Default State, Category)
    const CHEMICAL_NAMES = {
      // Elements & Diatomics
      "H2": { name: "Hydrogen Gas", state: "g" },
      "O2": { name: "Oxygen Gas", state: "g" },
      "O3": { name: "Ozone", state: "g" },
      "N2": { name: "Nitrogen Gas", state: "g" },
      "F2": { name: "Fluorine Gas", state: "g" },
      "Cl2": { name: "Chlorine Gas", state: "g" },
      "Br2": { name: "Bromine", state: "l" },
      "I2": { name: "Iodine", state: "s" },
      "Na": { name: "Sodium", state: "s" },
      "K": { name: "Potassium", state: "s" },
      "Li": { name: "Lithium", state: "s" },
      "Ca": { name: "Calcium", state: "s" },
      "Mg": { name: "Magnesium", state: "s" },
      "Al": { name: "Aluminum", state: "s" },
      "Zn": { name: "Zinc", state: "s" },
      "Fe": { name: "Iron", state: "s" },
      "Pb": { name: "Lead", state: "s" },
      "Cu": { name: "Copper", state: "s" },
      "Ag": { name: "Silver", state: "s" },
      "Au": { name: "Gold", state: "s" },
      "Pt": { name: "Platinum", state: "s" },
      "Hg": { name: "Mercury", state: "l" },
      "C": { name: "Carbon (Graphite)", state: "s" },
      "S": { name: "Sulfur", state: "s" },
      "P": { name: "Phosphorus", state: "s" },
      "He": { name: "Helium", state: "g" },
      "Ne": { name: "Neon", state: "g" },
      "Ar": { name: "Argon", state: "g" },
      "Kr": { name: "Krypton", state: "g" },
      "Xe": { name: "Xenon", state: "g" },

      // Acids
      "HCl": { name: "Hydrochloric Acid", state: "aq" },
      "H2SO4": { name: "Sulfuric Acid", state: "aq" },
      "HNO3": { name: "Nitric Acid", state: "aq" },
      "H2CO3": { name: "Carbonic Acid", state: "aq" },
      "H3PO4": { name: "Phosphoric Acid", state: "aq" },
      "CH3COOH": { name: "Acetic Acid (Ethanoic Acid)", state: "aq" },
      "HBr": { name: "Hydrobromic Acid", state: "aq" },
      "HI": { name: "Hydroiodic Acid", state: "aq" },
      "HF": { name: "Hydrofluoric Acid", state: "aq" },
      "H2S": { name: "Hydrogen Sulfide", state: "g" },

      // Bases & Hydroxides
      "NaOH": { name: "Sodium Hydroxide", state: "aq" },
      "KOH": { name: "Potassium Hydroxide", state: "aq" },
      "LiOH": { name: "Lithium Hydroxide", state: "aq" },
      "Ca(OH)2": { name: "Calcium Hydroxide (Slaked Lime)", state: "aq" },
      "Mg(OH)2": { name: "Magnesium Hydroxide", state: "s" },
      "Ba(OH)2": { name: "Barium Hydroxide", state: "aq" },
      "Al(OH)3": { name: "Aluminum Hydroxide", state: "s" },
      "Fe(OH)3": { name: "Iron(III) Hydroxide", state: "s" },
      "Fe(OH)2": { name: "Iron(II) Hydroxide", state: "s" },
      "Cu(OH)2": { name: "Copper(II) Hydroxide", state: "s" },
      "NH3": { name: "Ammonia", state: "g" },
      "NH4OH": { name: "Ammonium Hydroxide", state: "aq" },

      // Oxides & Water
      "H2O": { name: "Water", state: "l" },
      "H2O2": { name: "Hydrogen Peroxide", state: "aq" },
      "CO2": { name: "Carbon Dioxide", state: "g" },
      "CO": { name: "Carbon Monoxide", state: "g" },
      "SO2": { name: "Sulfur Dioxide", state: "g" },
      "SO3": { name: "Sulfur Trioxide", state: "g" },
      "NO": { name: "Nitric Oxide", state: "g" },
      "NO2": { name: "Nitrogen Dioxide", state: "g" },
      "CaO": { name: "Calcium Oxide (Quicklime)", state: "s" },
      "MgO": { name: "Magnesium Oxide", state: "s" },
      "Al2O3": { name: "Aluminum Oxide", state: "s" },
      "Fe2O3": { name: "Iron(III) Oxide (Rust)", state: "s" },
      "Fe3O4": { name: "Iron(II,III) Oxide (Magnetite)", state: "s" },
      "FeO": { name: "Iron(II) Oxide", state: "s" },
      "CuO": { name: "Copper(II) Oxide", state: "s" },
      "ZnO": { name: "Zinc Oxide", state: "s" },
      "Na2O": { name: "Sodium Oxide", state: "s" },
      "K2O": { name: "Potassium Oxide", state: "s" },
      "MnO2": { name: "Manganese(IV) Oxide", state: "s" },

      // Salts (Chlorides, Bromides, Iodides)
      "NaCl": { name: "Sodium Chloride", state: "aq" },
      "KCl": { name: "Potassium Chloride", state: "aq" },
      "LiCl": { name: "Lithium Chloride", state: "aq" },
      "NH4Cl": { name: "Ammonium Chloride", state: "s" },
      "CaCl2": { name: "Calcium Chloride", state: "aq" },
      "MgCl2": { name: "Magnesium Chloride", state: "aq" },
      "BaCl2": { name: "Barium Chloride", state: "aq" },
      "ZnCl2": { name: "Zinc Chloride", state: "aq" },
      "FeCl2": { name: "Iron(II) Chloride", state: "aq" },
      "FeCl3": { name: "Iron(III) Chloride", state: "aq" },
      "CuCl2": { name: "Copper(II) Chloride", state: "aq" },
      "AlCl3": { name: "Aluminum Chloride", state: "aq" },
      "AgCl": { name: "Silver Chloride (Precipitate ↓)", state: "s" },
      "PbCl2": { name: "Lead(II) Chloride (Precipitate ↓)", state: "s" },
      "NaBr": { name: "Sodium Bromide", state: "aq" },
      "KBr": { name: "Potassium Bromide", state: "aq" },
      "AgBr": { name: "Silver Bromide (Precipitate ↓)", state: "s" },
      "NaI": { name: "Sodium Iodide", state: "aq" },
      "KI": { name: "Potassium Iodide", state: "aq" },
      "AgI": { name: "Silver Iodide (Precipitate ↓)", state: "s" },
      "PbI2": { name: "Lead(II) Iodide (Yellow Precipitate ↓)", state: "s" },

      // Sulfates, Nitrates, Carbonates, Sulfides, Acetates, Chlorates
      "Na2SO4": { name: "Sodium Sulfate", state: "aq" },
      "K2SO4": { name: "Potassium Sulfate", state: "aq" },
      "CuSO4": { name: "Copper(II) Sulfate", state: "aq" },
      "ZnSO4": { name: "Zinc Sulfate", state: "aq" },
      "FeSO4": { name: "Iron(II) Sulfate", state: "aq" },
      "MgSO4": { name: "Magnesium Sulfate", state: "aq" },
      "CaSO4": { name: "Calcium Sulfate", state: "s" },
      "BaSO4": { name: "Barium Sulfate (White Precipitate ↓)", state: "s" },
      "Ag2SO4": { name: "Silver Sulfate", state: "s" },
      "Al2(SO4)3": { name: "Aluminum Sulfate", state: "aq" },

      "AgNO3": { name: "Silver Nitrate", state: "aq" },
      "NaNO3": { name: "Sodium Nitrate", state: "aq" },
      "KNO3": { name: "Potassium Nitrate", state: "aq" },
      "Pb(NO3)2": { name: "Lead(II) Nitrate", state: "aq" },
      "Cu(NO3)2": { name: "Copper(II) Nitrate", state: "aq" },
      "Zn(NO3)2": { name: "Zinc Nitrate", state: "aq" },
      "Ca(NO3)2": { name: "Calcium Nitrate", state: "aq" },
      "Ba(NO3)2": { name: "Barium Nitrate", state: "aq" },

      "CaCO3": { name: "Calcium Carbonate (Limestone)", state: "s" },
      "Na2CO3": { name: "Sodium Carbonate (Soda Ash)", state: "aq" },
      "K2CO3": { name: "Potassium Carbonate", state: "aq" },
      "NaHCO3": { name: "Sodium Bicarbonate (Baking Soda)", state: "s" },
      "KHCO3": { name: "Potassium Bicarbonate", state: "s" },
      "CuCO3": { name: "Copper(II) Carbonate", state: "s" },
      "BaCO3": { name: "Barium Carbonate (Precipitate ↓)", state: "s" },

      "FeS": { name: "Iron(II) Sulfide", state: "s" },
      "ZnS": { name: "Zinc Sulfide", state: "s" },
      "CuS": { name: "Copper(II) Sulfide (Precipitate ↓)", state: "s" },
      "Na2S": { name: "Sodium Sulfide", state: "aq" },
      "CH3COONa": { name: "Sodium Acetate", state: "aq" },
      "KClO3": { name: "Potassium Chlorate", state: "s" },
      "Ca3(PO4)2": { name: "Calcium Phosphate (Precipitate ↓)", state: "s" },
      "Na3PO4": { name: "Sodium Phosphate", state: "aq" },

      // Hydrocarbons & Organics
      "CH4": { name: "Methane", state: "g" },
      "C2H6": { name: "Ethane", state: "g" },
      "C2H4": { name: "Ethene (Ethylene)", state: "g" },
      "C2H2": { name: "Ethyne (Acetylene)", state: "g" },
      "C3H8": { name: "Propane", state: "g" },
      "C4H10": { name: "Butane", state: "g" },
      "C6H6": { name: "Benzene", state: "l" },
      "CH3OH": { name: "Methanol", state: "l" },
      "C2H5OH": { name: "Ethanol", state: "l" },
      "C6H12O6": { name: "Glucose", state: "s" }
    };

    // Metal Reactivity Ranking (higher index = more reactive)
    const METAL_REACTIVITY = ["Au", "Pt", "Ag", "Hg", "Cu", "H", "Pb", "Sn", "Ni", "Co", "Fe", "Cr", "Zn", "Mn", "Al", "Mg", "Ca", "Ba", "Na", "K", "Li"];
    const HALOGEN_REACTIVITY = ["I", "Br", "Cl", "F"];
    const NOBLE_GASES = new Set(["He", "Ne", "Ar", "Kr", "Xe"]);
    const NOBLE_METALS = new Set(["Au", "Pt"]);

    /**
     * ============================================================================
     * 2. FORMULA PARSER & STRICT VALIDATOR
     * ============================================================================
     */

    /**
     * Validates a single user-entered chemical formula string.
     * Returns { valid: true, formula, atoms, displayName, state }
     * OR { valid: false, input, errorType, title, reason, suggestion }
     */
    function validateChemicalFormula(rawInput) {
      const trimmed = (rawInput || "").trim();

      // 1. Empty check
      if (!trimmed) {
        return {
          valid: false,
          input: "(Empty Box)",
          errorType: "Empty Input",
          title: "Missing Reactant Formula",
          reason: "One of your reactant input boxes is empty. Every active reactant box must contain a valid chemical formula or element symbol.",
          suggestion: "Enter a chemical formula (e.g., H2O, NaCl) or click the '×' button on the empty box to remove it."
        };
      }

      // 2. Spaces inside formula check
      if (/\s/.test(trimmed)) {
        return {
          valid: false,
          input: trimmed,
          errorType: "Syntax Error",
          title: "Unexpected Spaces in Formula",
          reason: `Chemical formulas cannot contain spaces ("${trimmed}"). If you meant two separate reactants, put them in separate reactant boxes.`,
          suggestion: `Remove spaces (e.g., "${trimmed.replace(/\s+/g, '')}") or split into separate reactant inputs.`
        };
      }

      // 3. Leading stoichiometric coefficient check (e.g. "2H2O" or "3O2")
      if (/^[0-9]/.test(trimmed)) {
        const stripped = trimmed.replace(/^[0-9]+/, "");
        return {
          valid: false,
          input: trimmed,
          errorType: "Coefficient in Formula",
          title: "Do Not Include Leading Coefficients",
          reason: `You entered "${trimmed}" starting with a number. Input boxes expect the pure chemical species only — the simulator automatically balances stoichiometric coefficients for you!`,
          suggestion: stripped ? `Enter "${stripped}" instead of "${trimmed}".` : "Enter a valid chemical symbol starting with an uppercase letter."
        };
      }

      // 4. Illegal / special characters check (charges, symbols like @, #, +, -, *, =)
      if (/[^A-Za-z0-9()]/.test(trimmed)) {
        const badChars = trimmed.match(/[^A-Za-z0-9()]/g).join(", ");
        return {
          valid: false,
          input: trimmed,
          errorType: "Invalid Characters",
          title: "Unsupported Characters Detected",
          reason: `The formula "${trimmed}" contains invalid character(s): (${badChars}). Only element letters, numeric subscripts, and parentheses are allowed for neutral reactants.`,
          suggestion: "Remove special symbols or ionic charge signs (enter neutral compounds like NaCl or H2SO4)."
        };
      }

      // 5. Parentheses matching & structure check
      let depth = 0;
      for (let i = 0; i < trimmed.length; i++) {
        const ch = trimmed[i];
        if (ch === "(") {
          if (trimmed[i + 1] === ")") {
            return {
              valid: false,
              input: trimmed,
              errorType: "Syntax Error",
              title: "Empty Parentheses '()'",
              reason: `The formula "${trimmed}" contains empty parentheses with no chemical group inside.`,
              suggestion: "Place a valid polyatomic group inside parentheses, such as Ca(OH)2."
            };
          }
          depth++;
        } else if (ch === ")") {
          depth--;
          if (depth < 0) {
            return {
              valid: false,
              input: trimmed,
              errorType: "Syntax Error",
              title: "Unmatched Closing Parenthesis ')'",
              reason: `In "${trimmed}", a closing parenthesis ')' appears without a matching opening parenthesis '('.`,
              suggestion: "Check and balance your parentheses, e.g., Al2(SO4)3."
            };
          }
        }
      }
      if (depth !== 0) {
        return {
          valid: false,
          input: trimmed,
          errorType: "Syntax Error",
          title: "Unclosed Parenthesis '('",
          reason: `The formula "${trimmed}" has an opening parenthesis '(' that is never closed.`,
          suggestion: "Add the missing closing parenthesis and subscript, e.g., Ca(OH)2."
        };
      }

      // 6. Zero or invalid subscripts check (e.g., H0O, H2O0)
      if (/(^|[^0-9])0+[0-9]*/.test(trimmed)) {
        return {
          valid: false,
          input: trimmed,
          errorType: "Invalid Subscript",
          title: "Zero or Leading-Zero Subscript",
          reason: `Subscripts in "${trimmed}" cannot be zero or begin with zero. If an element has 1 atom, omit the number (e.g., write H2O, not H2O1 or H2O0).`,
          suggestion: "Use positive integers (2, 3, 4...) for atom counts greater than 1."
        };
      }

      // 7. Lowercase-first element detection (e.g., "hcl", "na", "h2o")
      if (/^[a-z]/.test(trimmed)) {
        const capitalizedHint = trimmed.charAt(0).toUpperCase() + trimmed.slice(1);
        return {
          valid: false,
          input: trimmed,
          errorType: "Capitalization Error",
          title: "Element Symbols Must Start with an Uppercase Letter",
          reason: `Chemical symbols follow strict IUPAC capitalization: the first letter is always UPPERCASE and any second letter is lowercase. "${trimmed}" begins with a lowercase letter.`,
          suggestion: `Did you mean "${capitalizedHint}" (or check exact element casing like Na, Cl, HCl)?`
        };
      }

      // 8. Tokenize & Parse Elements + Parentheses Stack
      const stack = [{}];
      let i = 0;
      while (i < trimmed.length) {
        const ch = trimmed[i];

        if (ch === "(") {
          stack.push({});
          i++;
        } else if (ch === ")") {
          i++;
          let numStr = "";
          while (i < trimmed.length && /[0-9]/.test(trimmed[i])) {
            numStr += trimmed[i++];
          }
          const multiplier = numStr ? parseInt(numStr, 10) : 1;
          if (multiplier === 1 && numStr === "") {
            return {
              valid: false,
              input: trimmed,
              errorType: "Syntax Error",
              title: "Missing Subscript After Parentheses",
              reason: `In "${trimmed}", parentheses are used around a group without a multiplier subscript > 1 after ')'.`,
              suggestion: "Only use parentheses when a polyatomic ion repeats 2 or more times, e.g., Ca(OH)2."
            };
          }
          const top = stack.pop();
          const current = stack[stack.length - 1];
          for (const [el, count] of Object.entries(top)) {
            current[el] = (current[el] || 0) + count * multiplier;
          }
        } else if (/[A-Z]/.test(ch)) {
          let symbol = ch;
          i++;
          while (i < trimmed.length && /[a-z]/.test(trimmed[i])) {
            symbol += trimmed[i++];
          }

          // Check if symbol exists in Periodic Table
          if (!PERIODIC_TABLE[symbol]) {
            // Check if user concatenated two uppercase elements as lowercase, e.g., "Co" vs "CO" or "Hcl"
            let extraHint = `"${symbol}" is not a recognized element symbol on the Periodic Table.`;
            if (symbol.length >= 2) {
              const firstOnly = symbol[0];
              const restCap = symbol.slice(1).charAt(0).toUpperCase() + symbol.slice(2);
              if (PERIODIC_TABLE[firstOnly] && PERIODIC_TABLE[restCap]) {
                extraHint += ` Did you mean two separate elements "${firstOnly}" (${PERIODIC_TABLE[firstOnly].name}) and "${restCap}" (${PERIODIC_TABLE[restCap].name})? Remember each new element starts with a CAPITAL letter!`;
              }
            }
            return {
              valid: false,
              input: trimmed,
              errorType: "Unknown Element",
              title: `Invalid Element Symbol "${symbol}"`,
              reason: extraHint,
              suggestion: "Check element spelling and capitalization (e.g., HCl for Hydrochloric Acid, Na for Sodium)."
            };
          }

          let numStr = "";
          while (i < trimmed.length && /[0-9]/.test(trimmed[i])) {
            numStr += trimmed[i++];
          }
          if (numStr === "1") {
            return {
              valid: false,
              input: trimmed,
              errorType: "Notation Error",
              title: "Explicit Subscript '1' Not Used",
              reason: `In "${trimmed}", single atoms should not have a '1' written after them.`,
              suggestion: `Omit the '1' (e.g., write H2O instead of H2O1).`
            };
          }
          const count = numStr ? parseInt(numStr, 10) : 1;
          const current = stack[stack.length - 1];
          current[symbol] = (current[symbol] || 0) + count;
        } else {
          // Lowercase letter appearing right after a digit or '(' (e.g., "H2o" or "(oh)2")
          return {
            valid: false,
            input: trimmed,
            errorType: "Capitalization Error",
            title: `Unexpected Lowercase Letter '${ch}'`,
            reason: `In "${trimmed}", the lowercase letter '${ch}' appears without a preceding uppercase element letter. Every element symbol must start with an uppercase letter.`,
            suggestion: `Capitalize element symbols properly (e.g., H2O instead of H2o).`
          };
        }
      }

      const atoms = stack[0];
      const elements = Object.keys(atoms);

      // 9. Check explicit Invalid Valency / Impossible Compound Dictionary
      if (INVALID_VALENCY_RULES[trimmed]) {
        return {
          valid: false,
          input: trimmed,
          errorType: "Valency / Chemical Stability Error",
          title: `Chemically Invalid Formula: ${trimmed}`,
          reason: INVALID_VALENCY_RULES[trimmed],
          suggestion: "Adjust subscripts to satisfy ionic charge neutrality or covalent bonding rules."
        };
      }

      // 10. Algorithmic Binary Ionic Valency Check (for unknown binary metal + nonmetal combinations like "BaCl3", "Na3O", "Ca2Cl")
      if (elements.length === 2 && !CHEMICAL_NAMES[trimmed]) {
        const [el1, el2] = elements;
        const info1 = PERIODIC_TABLE[el1];
        const info2 = PERIODIC_TABLE[el2];
        const isMetal1 = ["alkali", "alkaline", "metal", "transition"].includes(info1.category);
        const isNonMetal2 = ["nonmetal", "halogen"].includes(info2.category);

        if (isMetal1 && isNonMetal2) {
          const c1 = atoms[el1];
          const c2 = atoms[el2];
          let chargeBalanced = false;
          for (const v1 of info1.valences) {
            if (v1 <= 0) continue;
            for (const v2 of info2.valences) {
              if (v2 >= 0) continue;
              if (c1 * v1 + c2 * v2 === 0) {
                chargeBalanced = true;
                break;
              }
            }
          }
          if (!chargeBalanced) {
            const posV = info1.valences.filter(v => v > 0).map(v => `+${v}`).join(" or ");
            const negV = info2.valences.filter(v => v < 0).map(v => `${v}`).join(" or ");
            return {
              valid: false,
              input: trimmed,
              errorType: "Unbalanced Oxidation States",
              title: `Impossible Ionic Ratio in ${trimmed}`,
              reason: `${info1.name} (${el1}) forms cations with charge ${posV}, while ${info2.name} (${el2}) forms anions with charge ${negV}. With ${c1} ${el1} atom(s) and ${c2} ${el2} atom(s), the net charge does not equal zero!`,
              suggestion: "Balance the positive and negative oxidation states so the net compound charge is 0."
            };
          }
        }
      }

      // 11. Noble Gas Diatomic Check (e.g., He2, Ne2)
      if (elements.length === 1 && NOBLE_GASES.has(elements[0]) && atoms[elements[0]] > 1) {
        const el = elements[0];
        return {
          valid: false,
          input: trimmed,
          errorType: "Valency Error",
          title: `Noble Gases Are Monatomic`,
          reason: `${PERIODIC_TABLE[el].name} (${el}) has a full valence electron shell and does not bond with itself to form ${trimmed}.`,
          suggestion: `Enter "${el}" as a single monatomic gas.`
        };
      }

      // Valid species! Resolve its name & default physical state
      const resolved = resolveCompoundInfo(trimmed, atoms);
      return {
        valid: true,
        formula: trimmed,
        atoms,
        name: resolved.name,
        state: resolved.state
      };
    }

    /**
     * Resolves IUPAC/Common name and default state for any valid formula
     */
    function resolveCompoundInfo(formula, atoms) {
      if (CHEMICAL_NAMES[formula]) {
        return CHEMICAL_NAMES[formula];
      }
      const elements = Object.keys(atoms);
      if (elements.length === 1 && atoms[elements[0]] === 1 && PERIODIC_TABLE[elements[0]]) {
        const el = PERIODIC_TABLE[elements[0]];
        const st = el.category === "noble" ? "g" : (formula === "Hg" || formula === "Br2" ? "l" : "s");
        return { name: el.name, state: st };
      }
      // Fallback systematic descriptive name
      const parts = elements.map(el => `${PERIODIC_TABLE[el]?.name || el}${atoms[el] > 1 ? ` (${atoms[el]})` : ""}`);
      return { name: `${parts.join("-")} Compound`, state: "aq" };
    }

    /**
     * Formats plain formula string (e.g. "Ca(OH)2") into HTML with proper subscripts ("Ca(OH)₂")
     */
    function formatFormulaHTML(formula) {
      return formula.replace(/([A-Za-z\)])([0-9]+)/g, '$1<span class="formula-sub">$2</span>');
    }

    /**
     * ============================================================================
     * 3. REACTION DATABASE & ALGORITHMIC CHEMICAL ENGINE
     * ============================================================================
     */

    // Curated & Verified Balanced Reactions Database
    // Each entry: { reactants: [sorted formulas], requiresHeat?: bool, type, equation: { lhs: [{coeff, formula, state}], rhs: [{coeff, formula, state}] }, explanation }
    const REACTION_DATABASE = [
      // --- SYNTHESIS / COMBINATION ---
      {
        reactants: ["H2", "O2"],
        type: "Synthesis / Combustion",
        lhs: [{ c: 2, f: "H2", s: "g" }, { c: 1, f: "O2", s: "g" }],
        rhs: [{ c: 2, f: "H2O", s: "l" }],
        explanation: "Hydrogen gas combines exothermically with oxygen gas, forming covalent O–H bonds to produce liquid water."
      },
      {
        reactants: ["Na", "Cl2"],
        type: "Synthesis (Redox)",
        lhs: [{ c: 2, f: "Na", s: "s" }, { c: 1, f: "Cl2", s: "g" }],
        rhs: [{ c: 2, f: "NaCl", s: "s" }],
        explanation: "Sodium atoms each donate one valence electron to chlorine atoms, forming Na⁺ and Cl⁻ ions arranged in a crystalline ionic lattice."
      },
      {
        reactants: ["N2", "H2"],
        type: "Synthesis (Haber Process)",
        lhs: [{ c: 1, f: "N2", s: "g" }, { c: 3, f: "H2", s: "g" }],
        rhs: [{ c: 2, f: "NH3", s: "g" }],
        explanation: "Nitrogen and hydrogen gases combine under high pressure and catalyst to synthesize ammonia gas."
      },
      {
        reactants: ["Mg", "O2"],
        type: "Synthesis / Combustion",
        lhs: [{ c: 2, f: "Mg", s: "s" }, { c: 1, f: "O2", s: "g" }],
        rhs: [{ c: 2, f: "MgO", s: "s" }],
        explanation: "Magnesium burns with a bright white flame in oxygen, transferring two electrons per atom to form solid magnesium oxide."
      },
      {
        reactants: ["Fe", "S"],
        type: "Synthesis",
        lhs: [{ c: 1, f: "Fe", s: "s" }, { c: 1, f: "S", s: "s" }],
        rhs: [{ c: 1, f: "FeS", s: "s" }],
        explanation: "Iron and sulfur combine directly upon heating to form solid iron(II) sulfide."
      },
      {
        reactants: ["C", "O2"],
        type: "Synthesis / Combustion",
        lhs: [{ c: 1, f: "C", s: "s" }, { c: 1, f: "O2", s: "g" }],
        rhs: [{ c: 1, f: "CO2", s: "g" }],
        explanation: "Complete oxidation of carbon in excess oxygen yields carbon dioxide gas."
      },
      {
        reactants: ["CaO", "H2O"],
        type: "Synthesis (Hydration)",
        lhs: [{ c: 1, f: "CaO", s: "s" }, { c: 1, f: "H2O", s: "l" }],
        rhs: [{ c: 1, f: "Ca(OH)2", s: "aq" }],
        explanation: "Quicklime (calcium oxide) reacts vigorously with water in an exothermic slaking reaction to form calcium hydroxide."
      },
      {
        reactants: ["CO2", "H2O"],
        type: "Synthesis (Acid Anhydride)",
        lhs: [{ c: 1, f: "CO2", s: "g" }, { c: 1, f: "H2O", s: "l" }],
        rhs: [{ c: 1, f: "H2CO3", s: "aq" }],
        explanation: "Carbon dioxide dissolves in water and partially reacts to form weak carbonic acid."
      },
      {
        reactants: ["SO3", "H2O"],
        type: "Synthesis (Acid Anhydride)",
        lhs: [{ c: 1, f: "SO3", s: "g" }, { c: 1, f: "H2O", s: "l" }],
        rhs: [{ c: 1, f: "H2SO4", s: "aq" }],
        explanation: "Sulfur trioxide reacts rapidly with water to produce concentrated sulfuric acid."
      },
      {
        reactants: ["Fe", "O2"],
        type: "Synthesis (Oxidation)",
        lhs: [{ c: 4, f: "Fe", s: "s" }, { c: 3, f: "O2", s: "g" }],
        rhs: [{ c: 2, f: "Fe2O3", s: "s" }],
        explanation: "Iron oxidizes in the presence of oxygen to form iron(III) oxide."
      },
      {
        reactants: ["Al", "O2"],
        type: "Synthesis (Oxidation)",
        lhs: [{ c: 4, f: "Al", s: "s" }, { c: 3, f: "O2", s: "g" }],
        rhs: [{ c: 2, f: "Al2O3", s: "s" }],
        explanation: "Aluminum reacts with oxygen to form a protective, tightly adherent layer of aluminum oxide."
      },

      // --- DECOMPOSITION (SINGLE REACTANT) ---
      {
        reactants: ["CaCO3"],
        type: "Thermal Decomposition",
        lhs: [{ c: 1, f: "CaCO3", s: "s" }],
        rhs: [{ c: 1, f: "CaO", s: "s" }, { c: 1, f: "CO2", s: "g" }],
        explanation: "Upon strong heating (calcination), calcium carbonate breaks down into solid calcium oxide (quicklime) and carbon dioxide gas."
      },
      {
        reactants: ["H2O2"],
        type: "Decomposition",
        lhs: [{ c: 2, f: "H2O2", s: "aq" }],
        rhs: [{ c: 2, f: "H2O", s: "l" }, { c: 1, f: "O2", s: "g" }],
        explanation: "Hydrogen peroxide disproportionate/decomposes into water and oxygen gas (accelerated by MnO₂ catalyst or light)."
      },
      {
        reactants: ["KClO3"],
        type: "Thermal Decomposition",
        lhs: [{ c: 2, f: "KClO3", s: "s" }],
        rhs: [{ c: 2, f: "KCl", s: "s" }, { c: 3, f: "O2", s: "g" }],
        explanation: "Heating potassium chlorate decomposes it into potassium chloride salt and oxygen gas."
      },
      {
        reactants: ["H2O"],
        requiresHeat: true,
        type: "Electrolytic / Thermal Decomposition",
        lhs: [{ c: 2, f: "H2O", s: "l" }],
        rhs: [{ c: 2, f: "H2", s: "g" }, { c: 1, f: "O2", s: "g" }],
        explanation: "Under electrolysis or extreme thermal energy (Δ), water splits into hydrogen gas at the cathode and oxygen gas at the anode."
      },
      {
        reactants: ["NaHCO3"],
        type: "Thermal Decomposition",
        lhs: [{ c: 2, f: "NaHCO3", s: "s" }],
        rhs: [{ c: 1, f: "Na2CO3", s: "s" }, { c: 1, f: "H2O", s: "g" }, { c: 1, f: "CO2", s: "g" }],
        explanation: "Baking soda (sodium bicarbonate) decomposes when heated above 80°C, releasing CO₂ gas that makes baked goods rise."
      },

      // --- ACID-BASE NEUTRALIZATION ---
      {
        reactants: ["HCl", "NaOH"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 1, f: "HCl", s: "aq" }, { c: 1, f: "NaOH", s: "aq" }],
        rhs: [{ c: 1, f: "NaCl", s: "aq" }, { c: 1, f: "H2O", s: "l" }],
        explanation: "Strong acid H⁺ ions combine with strong base OH⁻ ions to form neutral water, leaving dissolved Na⁺ and Cl⁻ spectator ions (sodium chloride)."
      },
      {
        reactants: ["H2SO4", "NaOH"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 1, f: "H2SO4", s: "aq" }, { c: 2, f: "NaOH", s: "aq" }],
        rhs: [{ c: 1, f: "Na2SO4", s: "aq" }, { c: 2, f: "H2O", s: "l" }],
        explanation: "Diprotic sulfuric acid donates two protons (2 H⁺) to neutralize two equivalents of sodium hydroxide, yielding sodium sulfate and water."
      },
      {
        reactants: ["HNO3", "KOH"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 1, f: "HNO3", s: "aq" }, { c: 1, f: "KOH", s: "aq" }],
        rhs: [{ c: 1, f: "KNO3", s: "aq" }, { c: 1, f: "H2O", s: "l" }],
        explanation: "Nitric acid neutralizes potassium hydroxide to produce aqueous potassium nitrate and water."
      },
      {
        reactants: ["HCl", "KOH"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 1, f: "HCl", s: "aq" }, { c: 1, f: "KOH", s: "aq" }],
        rhs: [{ c: 1, f: "KCl", s: "aq" }, { c: 1, f: "H2O", s: "l" }],
        explanation: "Hydrochloric acid reacts with potassium hydroxide in a 1:1 proton transfer to form potassium chloride and water."
      },
      {
        reactants: ["HCl", "Ca(OH)2"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 2, f: "HCl", s: "aq" }, { c: 1, f: "Ca(OH)2", s: "aq" }],
        rhs: [{ c: 1, f: "CaCl2", s: "aq" }, { c: 2, f: "H2O", s: "l" }],
        explanation: "Two moles of hydrochloric acid neutralize one mole of dibasic calcium hydroxide to yield calcium chloride and water."
      },
      {
        reactants: ["CH3COOH", "NaOH"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 1, f: "CH3COOH", s: "aq" }, { c: 1, f: "NaOH", s: "aq" }],
        rhs: [{ c: 1, f: "CH3COONa", s: "aq" }, { c: 1, f: "H2O", s: "l" }],
        explanation: "Weak acetic acid donates its acidic carboxyl proton to hydroxide ions, forming sodium acetate and water."
      },
      {
        reactants: ["HCl", "NH3"],
        type: "Acid-Base Synthesis",
        lhs: [{ c: 1, f: "HCl", s: "g" }, { c: 1, f: "NH3", s: "g" }],
        rhs: [{ c: 1, f: "NH4Cl", s: "s" }],
        explanation: "Ammonia acts as a Brønsted-Lowry base, accepting a proton from HCl to form a dense white smoke of solid ammonium chloride."
      },
      {
        reactants: ["H2SO4", "Ca(OH)2"],
        type: "Acid-Base Neutralization",
        lhs: [{ c: 1, f: "H2SO4", s: "aq" }, { c: 1, f: "Ca(OH)2", s: "aq" }],
        rhs: [{ c: 1, f: "CaSO4", s: "s" }, { c: 2, f: "H2O", s: "l" }],
        explanation: "Sulfuric acid neutralizes calcium hydroxide to produce sparingly soluble calcium sulfate and water."
      },

      // --- SINGLE DISPLACEMENT (METALS & HALOGENS) ---
      {
        reactants: ["Zn", "HCl"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Zn", s: "s" }, { c: 2, f: "HCl", s: "aq" }],
        rhs: [{ c: 1, f: "ZnCl2", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Zinc is higher than Hydrogen in the reactivity series, so Zn atoms oxidize to Zn²⁺ and reduce H⁺ ions into bubbling hydrogen gas."
      },
      {
        reactants: ["Zn", "H2SO4"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Zn", s: "s" }, { c: 1, f: "H2SO4", s: "aq" }],
        rhs: [{ c: 1, f: "ZnSO4", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Zinc displaces hydrogen from dilute sulfuric acid, forming aqueous zinc sulfate and evolving H₂ gas."
      },
      {
        reactants: ["Mg", "HCl"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Mg", s: "s" }, { c: 2, f: "HCl", s: "aq" }],
        rhs: [{ c: 1, f: "MgCl2", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Magnesium reacts briskly with hydrochloric acid, displacing hydrogen gas and forming aqueous magnesium chloride."
      },
      {
        reactants: ["Fe", "HCl"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Fe", s: "s" }, { c: 2, f: "HCl", s: "aq" }],
        rhs: [{ c: 1, f: "FeCl2", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Iron is above hydrogen in the activity series and displaces H₂ gas to yield iron(II) chloride."
      },
      {
        reactants: ["Fe", "CuSO4"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Fe", s: "s" }, { c: 1, f: "CuSO4", s: "aq" }],
        rhs: [{ c: 1, f: "FeSO4", s: "aq" }, { c: 1, f: "Cu", s: "s" }],
        explanation: "Iron is more reactive than Copper; Fe reduces blue Cu²⁺ ions into reddish-brown solid copper metal while forming pale-green FeSO₄."
      },
      {
        reactants: ["Zn", "CuSO4"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Zn", s: "s" }, { c: 1, f: "CuSO4", s: "aq" }],
        rhs: [{ c: 1, f: "ZnSO4", s: "aq" }, { c: 1, f: "Cu", s: "s" }],
        explanation: "Zinc is higher than Copper in the reactivity series, displacing Cu²⁺ from solution to deposit solid copper."
      },
      {
        reactants: ["Cu", "AgNO3"],
        type: "Single Displacement (Redox)",
        lhs: [{ c: 1, f: "Cu", s: "s" }, { c: 2, f: "AgNO3", s: "aq" }],
        rhs: [{ c: 1, f: "Cu(NO3)2", s: "aq" }, { c: 2, f: "Ag", s: "s" }],
        explanation: "Copper is more reactive than Silver, displacing Ag⁺ to grow shimmering silver crystals while turning the solution blue with Cu(NO₃)₂."
      },
      {
        reactants: ["Na", "H2O"],
        type: "Single Displacement (Alkali Metal + Water)",
        lhs: [{ c: 2, f: "Na", s: "s" }, { c: 2, f: "H2O", s: "l" }],
        rhs: [{ c: 2, f: "NaOH", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Highly reactive sodium vigorously displaces hydrogen from cold water, forming alkaline sodium hydroxide and flammable H₂ gas."
      },
      {
        reactants: ["K", "H2O"],
        type: "Single Displacement (Alkali Metal + Water)",
        lhs: [{ c: 2, f: "K", s: "s" }, { c: 2, f: "H2O", s: "l" }],
        rhs: [{ c: 2, f: "KOH", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Potassium reacts violently with water to produce potassium hydroxide and hydrogen gas."
      },
      {
        reactants: ["Ca", "H2O"],
        type: "Single Displacement",
        lhs: [{ c: 1, f: "Ca", s: "s" }, { c: 2, f: "H2O", s: "l" }],
        rhs: [{ c: 1, f: "Ca(OH)2", s: "aq" }, { c: 1, f: "H2", s: "g" }],
        explanation: "Calcium reacts steadily with water to form calcium hydroxide and hydrogen gas bubbles."
      },
      {
        reactants: ["Cl2", "NaBr"],
        type: "Single Displacement (Halogen)",
        lhs: [{ c: 1, f: "Cl2", s: "g" }, { c: 2, f: "NaBr", s: "aq" }],
        rhs: [{ c: 2, f: "NaCl", s: "aq" }, { c: 1, f: "Br2", s: "l" }],
        explanation: "Chlorine is a stronger oxidizing agent than Bromine (Cl₂ > Br₂), displacing bromide ions to form orange-brown elemental bromine."
      },
      {
        reactants: ["Cl2", "KI"],
        type: "Single Displacement (Halogen)",
        lhs: [{ c: 1, f: "Cl2", s: "g" }, { c: 2, f: "KI", s: "aq" }],
        rhs: [{ c: 2, f: "KCl", s: "aq" }, { c: 1, f: "I2", s: "s" }],
        explanation: "Chlorine is more reactive than Iodine (Cl₂ > I₂), oxidizing iodide ions into dark elemental iodine."
      },
      {
        reactants: ["Br2", "KI"],
        type: "Single Displacement (Halogen)",
        lhs: [{ c: 1, f: "Br2", s: "l" }, { c: 2, f: "KI", s: "aq" }],
        rhs: [{ c: 2, f: "KBr", s: "aq" }, { c: 1, f: "I2", s: "s" }],
        explanation: "Bromine sits above Iodine in Group 17 and displaces iodide ions from potassium iodide solution."
      },

      // --- DOUBLE DISPLACEMENT (PRECIPITATION & GAS EVOLUTION) ---
      {
        reactants: ["AgNO3", "NaCl"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "AgNO3", s: "aq" }, { c: 1, f: "NaCl", s: "aq" }],
        rhs: [{ c: 1, f: "AgCl", s: "s" }, { c: 1, f: "NaNO3", s: "aq" }],
        explanation: "Ag⁺ and Cl⁻ ions combine to form insoluble silver chloride (AgCl), which immediately crashes out as a white curdy precipitate."
      },
      {
        reactants: ["AgNO3", "KCl"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "AgNO3", s: "aq" }, { c: 1, f: "KCl", s: "aq" }],
        rhs: [{ c: 1, f: "AgCl", s: "s" }, { c: 1, f: "KNO3", s: "aq" }],
        explanation: "Insoluble white silver chloride (AgCl) precipitates out of solution, leaving soluble potassium nitrate."
      },
      {
        reactants: ["BaCl2", "Na2SO4"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "BaCl2", s: "aq" }, { c: 1, f: "Na2SO4", s: "aq" }],
        rhs: [{ c: 1, f: "BaSO4", s: "s" }, { c: 2, f: "NaCl", s: "aq" }],
        explanation: "Ba²⁺ and SO₄²⁻ ions form a dense white insoluble precipitate of barium sulfate (BaSO₄)."
      },
      {
        reactants: ["BaCl2", "H2SO4"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "BaCl2", s: "aq" }, { c: 1, f: "H2SO4", s: "aq" }],
        rhs: [{ c: 1, f: "BaSO4", s: "s" }, { c: 2, f: "HCl", s: "aq" }],
        explanation: "Barium ions react with sulfate ions to form insoluble white barium sulfate precipitate and hydrochloric acid."
      },
      {
        reactants: ["Pb(NO3)2", "KI"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "Pb(NO3)2", s: "aq" }, { c: 2, f: "KI", s: "aq" }],
        rhs: [{ c: 1, f: "PbI2", s: "s" }, { c: 2, f: "KNO3", s: "aq" }],
        explanation: "Lead(II) ions and iodide ions combine to form a brilliant golden-yellow precipitate of lead(II) iodide (PbI₂)."
      },
      {
        reactants: ["CuSO4", "NaOH"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "CuSO4", s: "aq" }, { c: 2, f: "NaOH", s: "aq" }],
        rhs: [{ c: 1, f: "Cu(OH)2", s: "s" }, { c: 1, f: "Na2SO4", s: "aq" }],
        explanation: "Copper(II) ions react with hydroxide ions to form an insoluble pale-blue gelatinous precipitate of copper(II) hydroxide."
      },
      {
        reactants: ["FeCl3", "NaOH"],
        type: "Double Displacement (Precipitation)",
        lhs: [{ c: 1, f: "FeCl3", s: "aq" }, { c: 3, f: "NaOH", s: "aq" }],
        rhs: [{ c: 1, f: "Fe(OH)3", s: "s" }, { c: 3, f: "NaCl", s: "aq" }],
        explanation: "Iron(III) ions combine with hydroxide ions to form a reddish-brown precipitate of iron(III) hydroxide."
      },
      {
        reactants: ["CaCO3", "HCl"],
        type: "Double Displacement & Gas Evolution",
        lhs: [{ c: 1, f: "CaCO3", s: "s" }, { c: 2, f: "HCl", s: "aq" }],
        rhs: [{ c: 1, f: "CaCl2", s: "aq" }, { c: 1, f: "H2O", s: "l" }, { c: 1, f: "CO2", s: "g" }],
        explanation: "Acid reacts with calcium carbonate to form unstable carbonic acid (H₂CO₃), which immediately decomposes into water and effervescent CO₂ gas."
      },
      {
        reactants: ["NaHCO3", "HCl"],
        type: "Double Displacement & Gas Evolution",
        lhs: [{ c: 1, f: "NaHCO3", s: "s" }, { c: 1, f: "HCl", s: "aq" }],
        rhs: [{ c: 1, f: "NaCl", s: "aq" }, { c: 1, f: "H2O", s: "l" }, { c: 1, f: "CO2", s: "g" }],
        explanation: "Sodium bicarbonate neutralizes hydrochloric acid, releasing vigorous bubbles of carbon dioxide gas."
      },
      {
        reactants: ["Na2CO3", "HCl"],
        type: "Double Displacement & Gas Evolution",
        lhs: [{ c: 1, f: "Na2CO3", s: "aq" }, { c: 2, f: "HCl", s: "aq" }],
        rhs: [{ c: 2, f: "NaCl", s: "aq" }, { c: 1, f: "H2O", s: "l" }, { c: 1, f: "CO2", s: "g" }],
        explanation: "Carbonate ions accept two protons to form carbonic acid, which breaks down into liquid water and carbon dioxide gas."
      },
      {
        reactants: ["NaHCO3", "CH3COOH"],
        type: "Acid-Base & Gas Evolution",
        lhs: [{ c: 1, f: "NaHCO3", s: "s" }, { c: 1, f: "CH3COOH", s: "aq" }],
        rhs: [{ c: 1, f: "CH3COONa", s: "aq" }, { c: 1, f: "H2O", s: "l" }, { c: 1, f: "CO2", s: "g" }],
        explanation: "The classic baking soda and vinegar reaction: acetic acid protonates bicarbonate to produce sodium acetate, water, and CO₂ fizz."
      },
      {
        reactants: ["Ca(OH)2", "CO2"],
        type: "Precipitation (Limewater Test)",
        lhs: [{ c: 1, f: "Ca(OH)2", s: "aq" }, { c: 1, f: "CO2", s: "g" }],
        rhs: [{ c: 1, f: "CaCO3", s: "s" }, { c: 1, f: "H2O", s: "l" }],
        explanation: "Bubbling carbon dioxide through limewater turns it milky due to the formation of insoluble white calcium carbonate precipitate."
      },

      // --- COMBUSTION ---
      {
        reactants: ["CH4", "O2"],
        type: "Complete Combustion",
        lhs: [{ c: 1, f: "CH4", s: "g" }, { c: 2, f: "O2", s: "g" }],
        rhs: [{ c: 1, f: "CO2", s: "g" }, { c: 2, f: "H2O", s: "g" }],
        explanation: "Methane undergoes complete exothermic oxidation in oxygen, producing carbon dioxide and water vapor."
      },
      {
        reactants: ["C2H6", "O2"],
        type: "Complete Combustion",
        lhs: [{ c: 2, f: "C2H6", s: "g" }, { c: 7, f: "O2", s: "g" }],
        rhs: [{ c: 4, f: "CO2", s: "g" }, { c: 6, f: "H2O", s: "g" }],
        explanation: "Ethane burns completely in oxygen to form carbon dioxide and water."
      },
      {
        reactants: ["C3H8", "O2"],
        type: "Complete Combustion",
        lhs: [{ c: 1, f: "C3H8", s: "g" }, { c: 5, f: "O2", s: "g" }],
        rhs: [{ c: 3, f: "CO2", s: "g" }, { c: 4, f: "H2O", s: "g" }],
        explanation: "Propane combusts completely with five equivalents of oxygen to release heat, carbon dioxide, and water."
      },
      {
        reactants: ["C4H10", "O2"],
        type: "Complete Combustion",
        lhs: [{ c: 2, f: "C4H10", s: "g" }, { c: 13, f: "O2", s: "g" }],
        rhs: [{ c: 8, f: "CO2", s: "g" }, { c: 10, f: "H2O", s: "g" }],
        explanation: "Butane undergoes complete combustion in excess oxygen to produce carbon dioxide and water."
      },
      {
        reactants: ["C2H5OH", "O2"],
        type: "Complete Combustion",
        lhs: [{ c: 1, f: "C2H5OH", s: "l" }, { c: 3, f: "O2", s: "g" }],
        rhs: [{ c: 2, f: "CO2", s: "g" }, { c: 3, f: "H2O", s: "l" }],
        explanation: "Ethanol burns cleanly in oxygen, oxidizing completely into carbon dioxide and water."
      },
      {
        reactants: ["CH3OH", "O2"],
        type: "Complete Combustion",
        lhs: [{ c: 2, f: "CH3OH", s: "l" }, { c: 3, f: "O2", s: "g" }],
        rhs: [{ c: 2, f: "CO2", s: "g" }, { c: 4, f: "H2O", s: "l" }],
        explanation: "Methanol reacts exothermically with oxygen to yield carbon dioxide and water."
      },
      {
        reactants: ["C6H12O6", "O2"],
        type: "Cellular Respiration / Combustion",
        lhs: [{ c: 1, f: "C6H12O6", s: "s" }, { c: 6, f: "O2", s: "g" }],
        rhs: [{ c: 6, f: "CO2", s: "g" }, { c: 6, f: "H2O", s: "l" }],
        explanation: "Glucose is oxidized by oxygen into carbon dioxide and water, releasing chemical energy."
      },

      // --- REDOX / METALLURGY / MULTI-REACTANT ---
      {
        reactants: ["Fe2O3", "CO"],
        type: "Redox (Blast Furnace Smelting)",
        lhs: [{ c: 1, f: "Fe2O3", s: "s" }, { c: 3, f: "CO", s: "g" }],
        rhs: [{ c: 2, f: "Fe", s: "s" }, { c: 3, f: "CO2", s: "g" }],
        explanation: "Carbon monoxide acts as a reducing agent, stripping oxygen from iron(III) oxide to produce molten iron metal and carbon dioxide."
      },
      {
        reactants: ["Fe2O3", "Al"],
        type: "Single Displacement (Thermite Redox)",
        lhs: [{ c: 1, f: "Fe2O3", s: "s" }, { c: 2, f: "Al", s: "s" }],
        rhs: [{ c: 2, f: "Fe", s: "l" }, { c: 1, f: "Al2O3", s: "s" }],
        explanation: "Aluminum is far more reactive than Iron; in this intensely exothermic thermite reaction, Al reduces Fe₂O₃ to molten iron."
      },
      {
        reactants: ["CuO", "H2"],
        type: "Redox Reduction",
        lhs: [{ c: 1, f: "CuO", s: "s" }, { c: 1, f: "H2", s: "g" }],
        rhs: [{ c: 1, f: "Cu", s: "s" }, { c: 1, f: "H2O", s: "g" }],
        explanation: "Hydrogen gas reduces black copper(II) oxide upon heating, leaving behind reddish-brown copper metal and steam."
      },
      {
        reactants: ["Fe", "O2", "H2O"],
        type: "Redox (Rusting of Iron)",
        lhs: [{ c: 4, f: "Fe", s: "s" }, { c: 3, f: "O2", s: "g" }, { c: 2, f: "H2O", s: "l" }],
        rhs: [{ c: 2, f: "Fe2O3", s: "s" }, { c: 2, f: "H2O", s: "l" }],
        explanation: "In the presence of both oxygen and water moisture, iron undergoes electrochemical oxidation to form iron(III) oxide (rust)."
      },
      {
        reactants: ["NaCl", "H2O", "CO2", "NH3"],
        type: "Solvay Process",
        lhs: [{ c: 1, f: "NaCl", s: "aq" }, { c: 1, f: "H2O", s: "l" }, { c: 1, f: "CO2", s: "g" }, { c: 1, f: "NH3", s: "g" }],
        rhs: [{ c: 1, f: "NaHCO3", s: "s" }, { c: 1, f: "NH4Cl", s: "aq" }],
        explanation: "In the industrial Solvay process, ammoniated brine reacts with carbon dioxide to precipitate sodium bicarbonate."
      }
    ];

    /**
     * Evaluates validated reactants and returns either:
     * - { status: "REACTION", reaction }
     * - { status: "NO_REACTION", title, reason, principle }
     */
    function simulateChemicalReaction(parsedReactants, hasHeat) {
      const formulas = parsedReactants.map(r => r.formula);
      const sortedKey = [...formulas].sort().join("+");

      // 1. Check Curated Database Match (exact set of reactants)
      for (const rxn of REACTION_DATABASE) {
        const dbSortedKey = [...rxn.reactants].sort().join("+");
        if (dbSortedKey === sortedKey) {
          if (rxn.requiresHeat && !hasHeat) {
            return {
              status: "NO_REACTION",
              title: "No Reaction at Standard Room Temperature",
              principle: "Activation Energy Barrier",
              reason: `${rxn.reactants.join(" + ")} is thermodynamically stable at room temperature without an external energy source. Toggle "Apply Heat / Catalyst (Δ)" above to supply activation energy and decompose/initiate the reaction!`
            };
          }
          return { status: "REACTION", reaction: rxn };
        }
      }

      // 2. Single Reactant Check (if not in decomposition list)
      if (parsedReactants.length === 1) {
        const single = parsedReactants[0];
        if (Object.keys(single.atoms).length === 1) {
          return {
            status: "NO_REACTION",
            title: "No Reaction (Single Pure Element)",
            principle: "Conservation of Matter",
            reason: `${single.name} (${single.formula}) is a single pure element on its own. Without another reactant to bond with or transfer electrons to, no chemical change can occur.`
          };
        }
        return {
          status: "NO_REACTION",
          title: "No Reaction (Stable Single Compound)",
          principle: "Thermodynamic Stability",
          reason: `${single.name} (${single.formula}) is chemically stable on its own under standard conditions and does not spontaneously decompose. Add a second reactant (such as an acid, base, metal, or oxygen) to test reactivity.`
        };
      }

      // 3. Duplicate / Identical Reactants Check (e.g., H2O + H2O or NaCl + NaCl)
      const uniqueFormulas = new Set(formulas);
      if (uniqueFormulas.size === 1) {
        const r = parsedReactants[0];
        return {
          status: "NO_REACTION",
          title: "No Reaction (Identical Species)",
          principle: "Chemical Equilibrium",
          reason: `Mixing ${r.name} (${r.formula}) with itself produces no net chemical change because all molecules/ions are already in the same lowest-energy chemical state.`
        };
      }

      // 4. Noble Gas Inertness Check
      for (const r of parsedReactants) {
        const els = Object.keys(r.atoms);
        if (els.length === 1 && NOBLE_GASES.has(els[0])) {
          return {
            status: "NO_REACTION",
            title: "No Reaction (Chemically Inert Noble Gas)",
            principle: "Complete Valence Octet",
            reason: `${r.name} (${r.formula}) is a Group 18 noble gas with a completely filled outer valence electron shell. It has an extremely high ionization energy and zero electron affinity, making it chemically inert under normal conditions.`
          };
        }
      }

      // 5. Noble Metal (Au, Pt) Check with Acids or Salts
      for (const r of parsedReactants) {
        const els = Object.keys(r.atoms);
        if (els.length === 1 && NOBLE_METALS.has(els[0])) {
          return {
            status: "NO_REACTION",
            title: `No Reaction (${r.name} is a Noble Metal)`,
            principle: "Bottom of Reactivity Series",
            reason: `${r.name} (${r.formula}) sits at the very bottom of the metal reactivity series with a high positive reduction potential. It strongly resists oxidation and will not react with standard acids, water, or salt solutions.`
          };
        }
      }

      // 6. Two-Reactant Specific Scientific Diagnostics
      if (parsedReactants.length === 2) {
        const [r1, r2] = parsedReactants;

        // 6a. Dissolution without chemical reaction (e.g., NaCl + H2O, KNO3 + H2O)
        const water = [r1, r2].find(r => r.formula === "H2O");
        const other = [r1, r2].find(r => r.formula !== "H2O");
        if (water && other) {
          const neutralSalts = ["NaCl", "KCl", "KNO3", "NaNO3", "Na2SO4", "CuSO4", "MgSO4", "CaCl2", "C6H12O6"];
          if (neutralSalts.includes(other.formula)) {
            return {
              status: "NO_REACTION",
              title: "No Chemical Reaction (Physical Dissolution Only)",
              principle: "Physical Change vs. Chemical Change",
              reason: `${other.name} (${other.formula}) simply dissolves and dissociates physically into hydrated ions/molecules in water. Because no new covalent or ionic chemical bonds are formed and no gas or precipitate evolves, this is a physical dissolution rather than a chemical reaction.`
            };
          }
          // Less reactive metals with water (Cu, Ag, Fe, Zn, Pb in cold water)
          const els = Object.keys(other.atoms);
          if (els.length === 1 && PERIODIC_TABLE[els[0]]) {
            const sym = els[0];
            const rank = METAL_REACTIVITY.indexOf(sym);
            const hRank = METAL_REACTIVITY.indexOf("H");
            if (rank !== -1 && rank < hRank) {
              return {
                status: "NO_REACTION",
                title: `No Reaction (${other.name} Does Not React with Water)`,
                principle: "Metal Reactivity Series",
                reason: `${other.name} (${sym}) lies below Hydrogen [H] in the reactivity series, meaning it cannot displace hydrogen from water.`
              };
            }
            if (["Zn", "Fe", "Pb", "Sn", "Ni", "Cu", "Ag"].includes(sym)) {
              return {
                status: "NO_REACTION",
                title: `No Reaction in Cold Water`,
                principle: "Kinetic Activation Barrier",
                reason: `${other.name} (${sym}) does not react with liquid water at room temperature (unlike Group 1 alkali metals such as Na or K, which react vigorously with cold water).`
              };
            }
          }
        }

        // 6b. Metal + Acid Reactivity Failure (e.g., Cu + HCl, Ag + H2SO4, Cu + H2SO4)
        const acids = ["HCl", "H2SO4", "HNO3", "CH3COOH", "HBr", "HI"];
        const acidObj = [r1, r2].find(r => acids.includes(r.formula));
        const metalObj = [r1, r2].find(r => Object.keys(r.atoms).length === 1 && METAL_REACTIVITY.includes(Object.keys(r.atoms)[0]) && Object.keys(r.atoms)[0] !== "H");
        if (acidObj && metalObj) {
          const metalSym = Object.keys(metalObj.atoms)[0];
          if (METAL_REACTIVITY.indexOf(metalSym) < METAL_REACTIVITY.indexOf("H")) {
            return {
              status: "NO_REACTION",
              title: `No Reaction (${metalObj.name} Cannot Displace Hydrogen)`,
              principle: "Metal Reactivity Series",
              reason: `${metalObj.name} (${metalSym}) is located BELOW Hydrogen [H] in the metal reactivity series (${metalSym} < H). Because ${metalObj.name} is less reactive than hydrogen, it cannot reduce H⁺ ions from ${acidObj.name} (${acidObj.formula}) to form H₂ gas.`
            };
          }
        }

        // 6c. Metal + Salt Single Displacement Failure (e.g., Cu + ZnSO4, Ag + CuSO4, Fe + MgCl2)
        if (metalObj) {
          const activeMetal = Object.keys(metalObj.atoms)[0];
          const saltObj = metalObj === r1 ? r2 : r1;
          const saltElements = Object.keys(saltObj.atoms);
          const saltMetal = saltElements.find(el => METAL_REACTIVITY.includes(el) && el !== "H");
          if (saltMetal && activeMetal !== saltMetal) {
            const activeRank = METAL_REACTIVITY.indexOf(activeMetal);
            const saltMetalRank = METAL_REACTIVITY.indexOf(saltMetal);
            if (activeRank < saltMetalRank) {
              return {
                status: "NO_REACTION",
                title: `No Reaction (${metalObj.name} is Less Reactive than ${PERIODIC_TABLE[saltMetal].name})`,
                principle: "Single Displacement Reactivity Rule",
                reason: `In the reactivity series, ${PERIODIC_TABLE[saltMetal].name} (${saltMetal}) is more reactive than ${metalObj.name} (${activeMetal}). Because ${activeMetal} cannot displace ${saltMetal} from ${saltObj.name} (${saltObj.formula}), no reaction occurs.`
              };
            }
          }
          if (saltMetal && activeMetal === saltMetal) {
            return {
              status: "NO_REACTION",
              title: "No Net Reaction (Same Metal Species)",
              principle: "Identity Exchange",
              reason: `${metalObj.name} (${activeMetal}) and the cation in ${saltObj.name} (${saltObj.formula}) are the exact same metal element, resulting in no net chemical change.`
            };
          }
        }

        // 6d. Halogen + Halide Salt Reactivity Failure (e.g., I2 + NaCl, Br2 + NaCl, I2 + KBr)
        const halogenMolecules = { "F2": "F", "Cl2": "Cl", "Br2": "Br", "I2": "I" };
        const halObj = [r1, r2].find(r => halogenMolecules[r.formula]);
        if (halObj) {
          const freeHal = halogenMolecules[halObj.formula];
          const otherComp = halObj === r1 ? r2 : r1;
          const boundHal = Object.keys(otherComp.atoms).find(el => HALOGEN_REACTIVITY.includes(el));
          if (boundHal) {
            if (freeHal === boundHal) {
              return {
                status: "NO_REACTION",
                title: "No Net Reaction (Identical Halogen)",
                principle: "Halogen Activity Series",
                reason: `Both reactants contain ${PERIODIC_TABLE[freeHal].name}; no net chemical displacement occurs.`
              };
            }
            if (HALOGEN_REACTIVITY.indexOf(freeHal) < HALOGEN_REACTIVITY.indexOf(boundHal)) {
              return {
                status: "NO_REACTION",
                title: `No Reaction (${PERIODIC_TABLE[freeHal].name} Cannot Displace ${PERIODIC_TABLE[boundHal].name})`,
                principle: "Halogen Reactivity Series (F₂ > Cl₂ > Br₂ > I₂)",
                reason: `${PERIODIC_TABLE[freeHal].name} (${halObj.formula}) is a weaker oxidizing agent than ${PERIODIC_TABLE[boundHal].name} (${boundHal}). Therefore, ${halObj.formula} cannot displace ${boundHal}⁻ ions from ${otherComp.name} (${otherComp.formula}).`
              };
            }
          }
        }

        // 6e. Acid + Acid or Base + Base (No proton transfer driving force)
        const bases = ["NaOH", "KOH", "LiOH", "Ca(OH)2", "Mg(OH)2", "Ba(OH)2", "NH3", "NH4OH"];
        if (acids.includes(r1.formula) && acids.includes(r2.formula)) {
          return {
            status: "NO_REACTION",
            title: "No Reaction (Two Acids Mixed)",
            principle: "Brønsted-Lowry Acid-Base Theory",
            reason: `Both ${r1.name} (${r1.formula}) and ${r2.name} (${r2.formula}) are proton donors (acids). Without a proton acceptor (base) or reactive metal/carbonate, no neutralization or displacement occurs.`
          };
        }
        if (bases.includes(r1.formula) && bases.includes(r2.formula)) {
          return {
            status: "NO_REACTION",
            title: "No Reaction (Two Bases Mixed)",
            principle: "Brønsted-Lowry Acid-Base Theory",
            reason: `Both ${r1.name} (${r1.formula}) and ${r2.name} (${r2.formula}) are alkaline bases (OH⁻ / proton acceptors). Mixing two bases does not result in neutralization.`
          };
        }

        // 6f. Soluble Salt + Soluble Salt without Precipitate, Gas, or Weak Electrolyte Driving Force
        const solubleSalts = ["NaCl", "KCl", "NaNO3", "KNO3", "Na2SO4", "K2SO4", "NaBr", "KBr", "NaI", "KI", "NH4Cl", "MgSO4", "ZnSO4"];
        if (solubleSalts.includes(r1.formula) && solubleSalts.includes(r2.formula)) {
          return {
            status: "NO_REACTION",
            title: "No Reaction (No Driving Force — All Ions Remain Soluble)",
            principle: "Double Displacement & Solubility Rules",
            reason: `When aqueous ${r1.name} (${r1.formula}) and ${r2.name} (${r2.formula}) are mixed, all four ions remain freely dissolved as spectator ions in solution. Because all potential ion pairings are completely water-soluble (no insoluble precipitate ↓, gas ↑, or water molecule is formed), there is no thermodynamic driving force for a net ionic reaction.`
          };
        }
      }

      // 7. General Fallback for Valid Non-Reactive Combinations
      const namesList = parsedReactants.map(r => `${r.name} (${r.formula})`).join(" and ");
      return {
        status: "NO_REACTION",
        title: "No Reaction Under Standard Conditions",
        principle: "Lack of Thermodynamic Driving Force",
        reason: `Mixing ${namesList} does not produce a new chemical product under standard laboratory conditions. Either the activation energy barrier is too high, the species share identical ions, or no precipitate, gas, or stable lower-energy bond formation drives the reaction forward.`
      };
    }

    /**
     * ============================================================================
     * 4. UI STATE, PRESETS & INTERACTIVE RENDERING
     * ============================================================================
     */

    const PRESETS = [
      { label: "Acid-Base Neutralization", category: "Reactions", reactants: ["HCl", "NaOH"], heat: false, badge: "bg-emerald-500/15 text-emerald-300 border-emerald-500/30 hover:bg-emerald-500/25" },
      { label: "Single Displacement (Zn + HCl)", category: "Reactions", reactants: ["Zn", "HCl"], heat: false, badge: "bg-cyan-500/15 text-cyan-300 border-cyan-500/30 hover:bg-cyan-500/25" },
      { label: "Golden Precipitate (PbI₂ ↓)", category: "Reactions", reactants: ["Pb(NO3)2", "KI"], heat: false, badge: "bg-amber-500/15 text-amber-300 border-amber-500/30 hover:bg-amber-500/25" },
      { label: "Methane Combustion", category: "Reactions", reactants: ["CH4", "O2"], heat: false, badge: "bg-orange-500/15 text-orange-300 border-orange-500/30 hover:bg-orange-500/25" },
      { label: "Thermal Decomposition", category: "Reactions", reactants: ["CaCO3"], heat: true, badge: "bg-violet-500/15 text-violet-300 border-violet-500/30 hover:bg-violet-500/25" },
      { label: "Baking Soda + Vinegar", category: "Reactions", reactants: ["NaHCO3", "CH3COOH"], heat: false, badge: "bg-teal-500/15 text-teal-300 border-teal-500/30 hover:bg-teal-500/25" },
      { label: "No Reaction: Cu + HCl", category: "No Reaction", reactants: ["Cu", "HCl"], heat: false, badge: "bg-slate-800/90 text-amber-200 border-amber-500/30 hover:bg-slate-700" },
      { label: "No Reaction: Soluble Salts", category: "No Reaction", reactants: ["NaCl", "KNO3"], heat: false, badge: "bg-slate-800/90 text-amber-200 border-amber-500/30 hover:bg-slate-700" },
      { label: "No Reaction: Salt + Water", category: "No Reaction", reactants: ["NaCl", "H2O"], heat: false, badge: "bg-slate-800/90 text-amber-200 border-amber-500/30 hover:bg-slate-700" },
      { label: "Invalid Valency: NaCl2", category: "Invalid Tests", reactants: ["NaCl2", "H2O"], heat: false, badge: "bg-rose-500/15 text-rose-300 border-rose-500/30 hover:bg-rose-500/25" },
      { label: "Invalid Element: H2Z", category: "Invalid Tests", reactants: ["H2Z", "O2"], heat: false, badge: "bg-rose-500/15 text-rose-300 border-rose-500/30 hover:bg-rose-500/25" },
      { label: "Invalid Casing: hcl", category: "Invalid Tests", reactants: ["hcl", "NaOH"], heat: false, badge: "bg-rose-500/15 text-rose-300 border-rose-500/30 hover:bg-rose-500/25" }
    ];

    const QUICK_FORMULAS = [
      "H2", "O2", "Na", "Cl2", "HCl", "NaOH", "H2SO4", "CuSO4", "Fe", "Zn", "Cu",
      "AgNO3", "NaCl", "KNO3", "CH4", "CaCO3", "H2O", "CO2", "NH3", "BaCl2", "Na2SO4", "KI"
    ];

    const PERIODIC_PAD_ELEMENTS = [
      { sym: "H", num: 1, cat: "text-cyan-300 border-cyan-500/30 bg-cyan-950/50" },
      { sym: "C", num: 6, cat: "text-cyan-300 border-cyan-500/30 bg-cyan-950/50" },
      { sym: "N", num: 7, cat: "text-cyan-300 border-cyan-500/30 bg-cyan-950/50" },
      { sym: "O", num: 8, cat: "text-cyan-300 border-cyan-500/30 bg-cyan-950/50" },
      { sym: "Na", num: 11, cat: "text-rose-300 border-rose-500/30 bg-rose-950/40" },
      { sym: "Mg", num: 12, cat: "text-amber-300 border-amber-500/30 bg-amber-950/40" },
      { sym: "Al", num: 13, cat: "text-emerald-300 border-emerald-500/30 bg-emerald-950/40" },
      { sym: "S", num: 16, cat: "text-cyan-300 border-cyan-500/30 bg-cyan-950/50" },
      { sym: "Cl", num: 17, cat: "text-violet-300 border-violet-500/30 bg-violet-950/40" },
      { sym: "K", num: 19, cat: "text-rose-300 border-rose-500/30 bg-rose-950/40" },
      { sym: "Ca", num: 20, cat: "text-amber-300 border-amber-500/30 bg-amber-950/40" },
      { sym: "Fe", num: 26, cat: "text-emerald-300 border-emerald-500/30 bg-emerald-950/40" },
      { sym: "Cu", num: 29, cat: "text-emerald-300 border-emerald-500/30 bg-emerald-950/40" },
      { sym: "Zn", num: 30, cat: "text-emerald-300 border-emerald-500/30 bg-emerald-950/40" },
      { sym: "Br", num: 35, cat: "text-violet-300 border-violet-500/30 bg-violet-950/40" },
      { sym: "Ag", num: 47, cat: "text-emerald-300 border-emerald-500/30 bg-emerald-950/40" },
      { sym: "I", num: 53, cat: "text-violet-300 border-violet-500/30 bg-violet-950/40" },
      { sym: "Ba", num: 56, cat: "text-amber-300 border-amber-500/30 bg-amber-950/40" }
    ];

    const POLYATOMIC_PAD_GROUPS = [
      { label: "OH", desc: "Hydroxide" },
      { label: "NO3", desc: "Nitrate" },
      { label: "SO4", desc: "Sulfate" },
      { label: "CO3", desc: "Carbonate" },
      { label: "HCO3", desc: "Bicarbonate" },
      { label: "PO4", desc: "Phosphate" },
      { label: "NH4", desc: "Ammonium" },
      { label: "(", desc: "Open Group" },
      { label: ")", desc: "Close Group" }
    ];

    let reactantValues = ["HCl", "NaOH"];
    let focusedInputIndex = 0;
    let activePresetCategory = "All";

    // DOM Elements
    const reactantsListEl = document.getElementById("reactantsList");
    const reactantCountLabel = document.getElementById("reactantCountLabel");
    const addReactantBtn = document.getElementById("addReactantBtn");
    const clearAllBtn = document.getElementById("clearAllBtn");
    const runReactionBtn = document.getElementById("runReactionBtn");
    const heatCatalystToggle = document.getElementById("heatCatalystToggle");
    const outputSection = document.getElementById("outputSection");
    const presetsContainer = document.getElementById("presetsContainer");
    const presetCategoryTabs = document.getElementById("presetCategoryTabs");
    const quickChipsContainer = document.getElementById("quickChipsContainer");
    const periodicBuilderDrawer = document.getElementById("periodicBuilderDrawer");
    const activeTargetLabel = document.getElementById("activeTargetLabel");

    // Periodic Builder Drawer Toggle
    document.getElementById("togglePeriodicDrawerBtn").addEventListener("click", () => {
      periodicBuilderDrawer.classList.toggle("hidden");
    });
    document.getElementById("closePeriodicDrawerBtn").addEventListener("click", () => {
      periodicBuilderDrawer.classList.add("hidden");
    });

    // Modal Controls
    const referenceModal = document.getElementById("referenceModal");
    document.getElementById("openReferenceBtn").addEventListener("click", () => {
      referenceModal.classList.remove("hidden");
      referenceModal.classList.add("flex");
    });
    document.getElementById("closeReferenceBtn").addEventListener("click", () => {
      referenceModal.classList.add("hidden");
      referenceModal.classList.remove("flex");
    });
    referenceModal.addEventListener("click", (e) => {
      if (e.target === referenceModal) {
        referenceModal.classList.add("hidden");
        referenceModal.classList.remove("flex");
      }
    });

    /**
     * Renders Interactive Periodic Element Pad & Polyatomic Ion Builder
     */
    function renderBuilderPad() {
      const elementPadGrid = document.getElementById("elementPadGrid");
      elementPadGrid.innerHTML = "";

      PERIODIC_PAD_ELEMENTS.forEach(item => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = `flex flex-col items-center justify-center py-1.5 px-1 rounded-lg border transition hover:scale-105 active:scale-95 ${item.cat}`;
        btn.title = `${PERIODIC_TABLE[item.sym]?.name || item.sym} (Atomic #${item.num})`;
        btn.innerHTML = `
          <span class="text-[9px] font-mono opacity-70 leading-none">${item.num}</span>
          <span class="font-mono text-xs sm:text-sm font-extrabold leading-tight mt-0.5">${item.sym}</span>
        `;
        btn.addEventListener("click", () => appendTokenToFocusedInput(item.sym));
        elementPadGrid.appendChild(btn);
      });

      const polyatomicPadGrid = document.getElementById("polyatomicPadGrid");
      polyatomicPadGrid.innerHTML = "";
      POLYATOMIC_PAD_GROUPS.forEach(grp => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = "px-2.5 py-1.5 rounded-lg font-mono text-xs font-bold bg-slate-800 hover:bg-violet-950/70 text-slate-200 hover:text-violet-200 border border-slate-700 hover:border-violet-500/40 transition";
        btn.innerHTML = formatFormulaHTML(grp.label);
        btn.title = grp.desc;
        btn.addEventListener("click", () => appendTokenToFocusedInput(grp.label));
        polyatomicPadGrid.appendChild(btn);
      });

      document.querySelectorAll(".pad-digit-btn").forEach(btn => {
        btn.addEventListener("click", () => {
          appendTokenToFocusedInput(btn.getAttribute("data-insert"));
        });
      });

      document.getElementById("padBackspaceBtn").addEventListener("click", () => {
        if (reactantValues[focusedInputIndex] !== undefined) {
          reactantValues[focusedInputIndex] = reactantValues[focusedInputIndex].slice(0, -1);
          renderReactantBoxes();
        }
      });
    }

    function appendTokenToFocusedInput(token) {
      if (reactantValues[focusedInputIndex] === undefined) {
        focusedInputIndex = 0;
      }
      reactantValues[focusedInputIndex] = (reactantValues[focusedInputIndex] || "") + token;
      renderReactantBoxes();
    }

    /**
     * Renders Categorized Preset Buttons
     */
    function renderPresets() {
      const categories = ["All", "Reactions", "No Reaction", "Invalid Tests"];
      presetCategoryTabs.innerHTML = "";
      categories.forEach(cat => {
        const tab = document.createElement("button");
        tab.type = "button";
        const isActive = activePresetCategory === cat;
        tab.className = `px-2.5 py-1 rounded-lg text-[11px] font-bold transition border ${
          isActive
            ? "bg-cyan-500/20 text-cyan-300 border-cyan-500/40"
            : "bg-slate-900/70 text-slate-400 border-slate-800 hover:text-slate-200"
        }`;
        tab.textContent = cat;
        tab.addEventListener("click", () => {
          activePresetCategory = cat;
          renderPresets();
        });
        presetCategoryTabs.appendChild(tab);
      });

      presetsContainer.innerHTML = "";
      const filtered = activePresetCategory === "All"
        ? PRESETS
        : PRESETS.filter(p => p.category === activePresetCategory);

      filtered.forEach((preset) => {
        const btn = document.createElement("button");
        btn.type = "button";
        btn.className = `px-3 py-1.5 rounded-xl text-xs font-semibold border transition active:scale-95 ${preset.badge}`;
        btn.textContent = preset.label;
        btn.addEventListener("click", () => {
          reactantValues = [...preset.reactants];
          heatCatalystToggle.checked = preset.heat;
          focusedInputIndex = 0;
          renderReactantBoxes();
          executeSimulation();
        });
        presetsContainer.appendChild(btn);
      });
    }

    /**
     * Renders Quick-Insert Formula Chips
     */
    function renderQuickChips() {
      quickChipsContainer.innerHTML = "";
      QUICK_FORMULAS.forEach((formula) => {
        const chip = document.createElement("button");
        chip.type = "button";
        chip.className = "px-2.5 py-1 rounded-lg text-xs font-mono font-semibold bg-slate-900/90 hover:bg-cyan-950/80 text-slate-300 hover:text-cyan-300 border border-slate-800 hover:border-cyan-500/40 transition";
        chip.innerHTML = formatFormulaHTML(formula);
        chip.title = CHEMICAL_NAMES[formula]?.name || formula;
        chip.addEventListener("click", () => {
          const emptyIdx = reactantValues.findIndex(v => v.trim() === "");
          if (reactantValues[focusedInputIndex] !== undefined && reactantValues[focusedInputIndex].trim() === "") {
            reactantValues[focusedInputIndex] = formula;
          } else if (emptyIdx !== -1) {
            reactantValues[emptyIdx] = formula;
            focusedInputIndex = emptyIdx;
          } else {
            reactantValues[focusedInputIndex] = formula;
          }
          renderReactantBoxes();
        });
        quickChipsContainer.appendChild(chip);
      });
    }

    /**
     * Renders Dynamic Reactant Input Cards with Dark Glass Styling & Live Formula Preview
     */
    function renderReactantBoxes() {
      reactantsListEl.innerHTML = "";
      reactantCountLabel.textContent = reactantValues.length;
      addReactantBtn.disabled = reactantValues.length >= 5;
      if (activeTargetLabel) {
        activeTargetLabel.textContent = `Reactant ${focusedInputIndex + 1}`;
      }

      reactantValues.forEach((val, idx) => {
        // Plus separator between reactant boxes
        if (idx > 0) {
          const plusDiv = document.createElement("div");
          plusDiv.className = "flex items-center justify-center self-center text-cyan-500/70 font-mono font-bold text-xl px-1";
          plusDiv.textContent = "+";
          reactantsListEl.appendChild(plusDiv);
        }

        const validation = val.trim() ? validateChemicalFormula(val) : null;
        const isFocused = idx === focusedInputIndex;

        const card = document.createElement("div");
        card.className = `flex-1 min-w-[180px] max-w-full sm:max-w-[240px] rounded-xl border p-3 transition bg-slate-900/85 ${
          isFocused ? "ring-2 ring-cyan-500/35" : ""
        } ${
          validation === null
            ? "border-slate-700/90 focus-within:border-cyan-400"
            : validation.valid
              ? "border-emerald-500/50 bg-emerald-950/15 focus-within:border-cyan-400"
              : "border-rose-500/60 bg-rose-950/20 focus-within:border-rose-400"
        }`;

        // Top row: label + clear/remove buttons
        const topRow = document.createElement("div");
        topRow.className = "flex items-center justify-between mb-1.5";
        topRow.innerHTML = `
          <span class="text-[11px] font-bold uppercase tracking-wider ${isFocused ? 'text-cyan-400' : 'text-slate-400'}">
            Reactant ${idx + 1} ${isFocused ? '•' : ''}
          </span>
        `;

        const controlsGroup = document.createElement("div");
        controlsGroup.className = "flex items-center gap-1";

        if (val.length > 0) {
          const clearBoxBtn = document.createElement("button");
          clearBoxBtn.type = "button";
          clearBoxBtn.className = "px-1.5 py-0.5 rounded text-[10px] font-semibold text-slate-400 hover:text-cyan-300 hover:bg-slate-800 transition";
          clearBoxBtn.textContent = "Clear";
          clearBoxBtn.title = "Clear this input box";
          clearBoxBtn.addEventListener("click", () => {
            reactantValues[idx] = "";
            focusedInputIndex = idx;
            renderReactantBoxes();
          });
          controlsGroup.appendChild(clearBoxBtn);
        }

        if (reactantValues.length > 1) {
          const removeBtn = document.createElement("button");
          removeBtn.type = "button";
          removeBtn.className = "w-5 h-5 rounded-md flex items-center justify-center text-slate-400 hover:text-rose-400 hover:bg-rose-950/70 transition text-xs font-bold";
          removeBtn.innerHTML = "&times;";
          removeBtn.title = "Remove reactant slot";
          removeBtn.addEventListener("click", () => {
            reactantValues.splice(idx, 1);
            if (focusedInputIndex >= reactantValues.length) {
              focusedInputIndex = reactantValues.length - 1;
            }
            renderReactantBoxes();
          });
          controlsGroup.appendChild(removeBtn);
        }

        topRow.appendChild(controlsGroup);
        card.appendChild(topRow);

        // Input field
        const input = document.createElement("input");
        input.type = "text";
        input.value = val;
        input.placeholder = idx === 0 ? "e.g. HCl" : "e.g. NaOH";
        input.autocomplete = "off";
        input.spellcheck = false;
        input.className = "w-full font-mono text-base sm:text-lg font-bold text-white placeholder-slate-600 bg-obsidian-950/90 px-3 py-2 rounded-lg border border-slate-700/80 focus:outline-none focus:border-cyan-400 transition";

        input.addEventListener("focus", () => {
          focusedInputIndex = idx;
          if (activeTargetLabel) {
            activeTargetLabel.textContent = `Reactant ${idx + 1}`;
          }
        });

        input.addEventListener("input", (e) => {
          reactantValues[idx] = e.target.value;
          updateLiveHint(card, e.target.value);
        });

        input.addEventListener("keydown", (e) => {
          if (e.key === "Enter") {
            e.preventDefault();
            executeSimulation();
          }
        });

        card.appendChild(input);

        // Live preview subtitle below input
        const hintDiv = document.createElement("div");
        hintDiv.className = "live-hint mt-2 min-h-[20px] text-xs flex items-center justify-between gap-1";
        card.appendChild(hintDiv);
        updateLiveHint(card, val);

        reactantsListEl.appendChild(card);
      });
    }

    /**
     * Updates the small formatted preview & name directly inside each input card while typing
     */
    function updateLiveHint(cardEl, rawVal) {
      const hintEl = cardEl.querySelector(".live-hint");
      const trimmed = rawVal.trim();

      if (!trimmed) {
        hintEl.innerHTML = `<span class="text-slate-500 italic text-[11px]">Awaiting formula...</span>`;
        cardEl.classList.remove("border-emerald-500/50", "bg-emerald-950/15", "border-rose-500/60", "bg-rose-950/20");
        cardEl.classList.add("border-slate-700/90");
        return;
      }

      const res = validateChemicalFormula(trimmed);
      if (res.valid) {
        cardEl.classList.remove("border-slate-700/90", "border-rose-500/60", "bg-rose-950/20");
        cardEl.classList.add("border-emerald-500/50", "bg-emerald-950/15");
        hintEl.innerHTML = `
          <span class="font-semibold text-emerald-400 truncate" title="${res.name}">${res.name}</span>
          <span class="font-mono text-[11px] px-1.5 py-0.5 rounded bg-emerald-500/15 text-emerald-300 border border-emerald-500/30 shrink-0">${formatFormulaHTML(res.formula)}</span>
        `;
      } else {
        cardEl.classList.remove("border-slate-700/90", "border-emerald-500/50", "bg-emerald-950/15");
        cardEl.classList.add("border-rose-500/60", "bg-rose-950/20");
        hintEl.innerHTML = `
          <span class="font-semibold text-rose-400 flex items-center gap-1 truncate">
            <svg class="w-3.5 h-3.5 shrink-0" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M12 9v2m0 4h.01M10.29 3.86L1.82 18a2 2 0 001.71 3h16.94a2 2 0 001.71-3L13.71 3.86a2 2 0 00-3.42 0z" />
            </svg>
            ${res.errorType}
          </span>
        `;
      }
    }

    /**
     * Generates an Animated Laboratory Beaker SVG Visualization based on Reaction State
     */
    function buildBeakerVisual(mode, labelText) {
      // Modes: "gas" | "precipitate" | "exothermic" | "reaction" | "noreaction" | "error"
      let liquidColor = "#06b6d4"; // cyan
      let glowClass = "";
      let effectsSVG = "";

      if (mode === "gas") {
        liquidColor = "#14b8a6";
        effectsSVG = `
          <circle cx="42" cy="88" r="3" fill="#99f6e4" class="bubble-1" />
          <circle cx="56" cy="92" r="2.5" fill="#ccfbf1" class="bubble-2" />
          <circle cx="68" cy="86" r="3.5" fill="#5eead4" class="bubble-3" />
          <circle cx="50" cy="95" r="2" fill="#ffffff" class="bubble-4" />
          <circle cx="62" cy="90" r="2.5" fill="#99f6e4" class="bubble-5" />
        `;
      } else if (mode === "precipitate") {
        liquidColor = "#3b82f6";
        effectsSVG = `
          <rect x="28" y="88" width="64" height="10" rx="3" fill="#fbbf24" opacity="0.85" />
          <circle cx="38" cy="66" r="2.5" fill="#fde047" class="precip-1" />
          <circle cx="52" cy="62" r="3" fill="#facc15" class="precip-2" />
          <circle cx="67" cy="68" r="2.5" fill="#fde047" class="precip-3" />
          <circle cx="78" cy="64" r="2.5" fill="#eab308" class="precip-4" />
        `;
      } else if (mode === "exothermic") {
        liquidColor = "#f97316";
        glowClass = "exo-glow";
        effectsSVG = `
          <path d="M46 28 Q50 18 46 10" stroke="#fb923c" stroke-width="2" fill="none" stroke-linecap="round" opacity="0.7" />
          <path d="M60 26 Q64 16 60 8" stroke="#fbbf24" stroke-width="2" fill="none" stroke-linecap="round" opacity="0.8" />
          <path d="M74 28 Q78 18 74 10" stroke="#fb923c" stroke-width="2" fill="none" stroke-linecap="round" opacity="0.7" />
        `;
      } else if (mode === "reaction") {
        liquidColor = "#10b981";
        effectsSVG = `
          <circle cx="48" cy="84" r="2.2" fill="#a7f3d0" class="bubble-1" />
          <circle cx="66" cy="88" r="2.2" fill="#6ee7b7" class="bubble-3" />
        `;
      } else if (mode === "noreaction") {
        liquidColor = "#64748b";
      } else if (mode === "error") {
        liquidColor = "#f43f5e";
      }

      return `
        <div class="flex flex-col items-center justify-center bg-obsidian-950/90 border border-slate-800 rounded-2xl p-3.5 min-w-[140px] shrink-0">
          <svg class="w-24 h-24 ${glowClass}" viewBox="0 0 120 115" fill="none">
            <!-- Liquid Fill -->
            <path d="M27 54 L93 54 L93 93 C93 97.4 89.4 101 85 101 L35 101 C30.6 101 27 97.4 27 93 Z" fill="${liquidColor}" fill-opacity="0.32" />
            <ellipse cx="60" cy="54" rx="33" ry="4" fill="${liquidColor}" fill-opacity="0.55" />

            <!-- Dynamic Reaction Particles -->
            ${effectsSVG}

            <!-- Glass Beaker Outline -->
            <path d="M22 22 L27 28 L27 93 C27 97.4 30.6 101 35 101 L85 101 C89.4 101 93 97.4 93 93 L93 28 L98 22" stroke="#94a3b8" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round" />

            <!-- Measurement Graduation Ticks -->
            <line x1="33" y1="42" x2="43" y2="42" stroke="#64748b" stroke-width="1.5" stroke-linecap="round" />
            <line x1="33" y1="58" x2="47" y2="58" stroke="#64748b" stroke-width="1.5" stroke-linecap="round" />
            <line x1="33" y1="74" x2="43" y2="74" stroke="#64748b" stroke-width="1.5" stroke-linecap="round" />
            <line x1="33" y1="90" x2="47" y2="90" stroke="#64748b" stroke-width="1.5" stroke-linecap="round" />
          </svg>
          <span class="text-[11px] font-mono font-bold uppercase tracking-wider text-slate-300 mt-1 text-center">${escapeHTML(labelText)}</span>
        </div>
      `;
    }

    /**
     * Runs full validation & reaction engine, then renders the visual result card
     */
    function executeSimulation() {
      const validationResults = reactantValues.map((val, idx) => ({
        index: idx + 1,
        result: validateChemicalFormula(val)
      }));

      const invalidItems = validationResults.filter(item => !item.result.valid);

      if (invalidItems.length > 0) {
        renderValidationErrors(invalidItems);
        return;
      }

      const validReactants = validationResults.map(item => item.result);
      const hasHeat = heatCatalystToggle.checked;
      const outcome = simulateChemicalReaction(validReactants, hasHeat);

      if (outcome.status === "REACTION") {
        renderReactionSuccess(outcome.reaction, hasHeat);
      } else {
        renderNoReaction(validReactants, outcome, hasHeat);
      }
    }

    /**
     * Renders Detailed Validation Error Cards explaining what is wrong with invalid compounds/atoms
     */
    function renderValidationErrors(invalidItems) {
      const errorCardsHTML = invalidItems.map(({ index, result }) => `
        <div class="bg-obsidian-950/90 rounded-xl border border-rose-500/40 p-4 shadow-md">
          <div class="flex flex-wrap items-center justify-between gap-2 mb-2">
            <div class="flex items-center gap-2">
              <span class="px-2.5 py-0.5 rounded-full text-xs font-bold bg-rose-500/20 text-rose-300 border border-rose-500/30">
                Reactant #${index}
              </span>
              <code class="font-mono text-sm font-bold px-2.5 py-0.5 rounded bg-rose-950/80 text-rose-300 border border-rose-500/40">
                ${escapeHTML(result.input)}
              </code>
            </div>
            <span class="text-xs font-mono font-bold uppercase tracking-wider text-rose-400">
              ${escapeHTML(result.errorType)}
            </span>
          </div>
          <h4 class="text-sm sm:text-base font-bold text-white mb-1">${escapeHTML(result.title)}</h4>
          <p class="text-sm text-slate-300 leading-relaxed mb-3">${escapeHTML(result.reason)}</p>
          <div class="flex items-start gap-2 text-xs bg-amber-500/10 text-amber-200 border border-amber-500/30 rounded-lg px-3 py-2">
            <span class="font-bold text-amber-400 shrink-0">Fix Suggestion:</span>
            <span>${escapeHTML(result.suggestion)}</span>
          </div>
        </div>
      `).join("");

      outputSection.innerHTML = `
        <div class="glass-panel rounded-2xl border-2 border-rose-500/50 p-5 sm:p-6 shadow-xl animate-result">
          <div class="flex flex-col sm:flex-row items-start sm:items-center justify-between gap-4 mb-5">
            <div class="flex items-start gap-3.5">
              <div class="w-11 h-11 rounded-xl bg-rose-500/20 border border-rose-500/40 text-rose-400 flex items-center justify-center shrink-0">
                <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M12 8v4m0 4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono font-bold uppercase tracking-wider text-rose-400">Formula Diagnostic Alert</span>
                <h3 class="text-lg sm:text-xl font-extrabold text-white">Invalid Chemical Formula or Compound Detected</h3>
                <p class="text-xs sm:text-sm text-slate-400 mt-0.5">Simulation halted — resolve the chemical syntax or valency issue(s) below:</p>
              </div>
            </div>
            ${buildBeakerVisual("error", "Invalid Reagent")}
          </div>
          <div class="space-y-3">
            ${errorCardsHTML}
          </div>
        </div>
      `;
    }

    /**
     * Renders Successful Reaction with Visual Species Cards & Names Directly Below Every Compound/Atom
     */
    function renderReactionSuccess(reaction, hasHeat) {
      // Determine beaker visual mode
      const hasPrecip = reaction.rhs.some(item => {
        const info = CHEMICAL_NAMES[item.f] || resolveCompoundInfo(item.f, {});
        return item.s === "s" && info.name.toLowerCase().includes("precipitate");
      });
      const hasGas = reaction.rhs.some(item => item.s === "g");
      const isExo = reaction.type.toLowerCase().includes("combustion") || reaction.type.toLowerCase().includes("neutralization") || reaction.type.toLowerCase().includes("thermite");

      let beakerMode = "reaction";
      let beakerLabel = "Reaction Active";
      if (hasPrecip) {
        beakerMode = "precipitate";
        beakerLabel = "Precipitate ↓";
      } else if (hasGas) {
        beakerMode = "gas";
        beakerLabel = "Gas Evolving ↑";
      } else if (isExo) {
        beakerMode = "exothermic";
        beakerLabel = "Exothermic ΔH < 0";
      }

      const renderSpeciesCard = (item, role) => {
        const info = CHEMICAL_NAMES[item.f] || resolveCompoundInfo(item.f, {});
        const stateLabel = item.s || info.state || "aq";
        const isProduct = role === "product";
        const isPrecipitate = isProduct && stateLabel === "s" && info.name.toLowerCase().includes("precipitate");
        const isGas = isProduct && stateLabel === "g";

        const badgeColor = isPrecipitate
          ? "bg-amber-500/20 text-amber-300 border-amber-500/40"
          : isGas
            ? "bg-cyan-500/20 text-cyan-300 border-cyan-500/40"
            : isProduct
              ? "bg-emerald-500/20 text-emerald-300 border-emerald-500/40"
              : "bg-slate-800 text-slate-300 border-slate-700";

        return `
          <div class="flex flex-col items-center justify-between bg-obsidian-950/90 rounded-2xl border ${isProduct ? 'border-emerald-500/40 shadow-[0_0_20px_rgba(16,185,129,0.08)]' : 'border-slate-800'} px-4 py-3.5 min-w-[140px] sm:min-w-[160px] text-center transition hover:-translate-y-0.5">
            <!-- Top Badge: Role + State -->
            <div class="w-full flex items-center justify-between gap-2 mb-2">
              <span class="text-[10px] font-mono font-bold uppercase tracking-wider ${isProduct ? 'text-emerald-400' : 'text-slate-500'}">
                ${isProduct ? 'Product' : 'Reactant'}
              </span>
              <span class="font-mono text-[11px] font-bold px-1.5 py-0.5 rounded border ${badgeColor}" title="Physical State">
                (${stateLabel})
              </span>
            </div>

            <!-- Stoichiometric Coefficient + Chemical Formula -->
            <div class="my-1.5 flex items-baseline justify-center gap-1">
              ${item.c > 1 ? `<span class="font-mono text-xl sm:text-2xl font-extrabold text-cyan-400">${item.c}</span>` : ""}
              <span class="font-mono text-2xl sm:text-3xl font-extrabold text-white tracking-tight">
                ${formatFormulaHTML(item.f)}
              </span>
            </div>

            <!-- Compound / Atom Name Directly Below -->
            <div class="w-full mt-2 pt-2 border-t border-slate-800/90">
              <div class="text-xs sm:text-sm font-bold text-slate-200 leading-snug">
                ${escapeHTML(info.name)}
              </div>
            </div>
          </div>
        `;
      };

      const lhsHTML = reaction.lhs.map((item, idx) => `
        ${idx > 0 ? `<div class="flex items-center justify-center text-2xl font-mono font-bold text-slate-600 px-1">+</div>` : ""}
        ${renderSpeciesCard(item, "reactant")}
      `).join("");

      const rhsHTML = reaction.rhs.map((item, idx) => `
        ${idx > 0 ? `<div class="flex items-center justify-center text-2xl font-mono font-bold text-emerald-500/70 px-1">+</div>` : ""}
        ${renderSpeciesCard(item, "product")}
      `).join("");

      const plainEquation = `${reaction.lhs.map(i => `${i.c > 1 ? i.c : ""}${i.f}(${i.s})`).join(" + ")} → ${reaction.rhs.map(i => `${i.c > 1 ? i.c : ""}${i.f}(${i.s})`).join(" + ")}`;

      outputSection.innerHTML = `
        <div class="glass-panel rounded-2xl border border-emerald-500/40 shadow-2xl overflow-hidden animate-result">
          <!-- Top Banner -->
          <div class="bg-gradient-to-r from-emerald-950 via-teal-950 to-slate-900 border-b border-emerald-500/30 text-white px-5 py-4 flex flex-wrap items-center justify-between gap-3">
            <div class="flex items-center gap-3">
              <div class="w-9 h-9 rounded-xl bg-emerald-500/20 border border-emerald-400/40 text-emerald-300 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                </svg>
              </div>
              <div>
                <div class="flex flex-wrap items-center gap-2">
                  <span class="text-xs font-mono font-bold uppercase tracking-wider text-emerald-400">Reaction Confirmed</span>
                  <span class="px-2.5 py-0.5 rounded-full text-xs font-semibold bg-emerald-500/15 text-emerald-200 border border-emerald-500/30">
                    ${escapeHTML(reaction.type)}
                  </span>
                </div>
                <h3 class="text-base sm:text-lg font-extrabold tracking-tight text-white mt-0.5">Balanced Chemical Equation & Identified Products</h3>
              </div>
            </div>

            <button id="copyEquationBtn" type="button" class="inline-flex items-center gap-1.5 px-3.5 py-2 rounded-xl text-xs font-bold bg-slate-900/90 hover:bg-slate-800 text-cyan-300 transition border border-slate-700">
              <svg class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" d="M8 16H6a2 2 0 01-2-2V6a2 2 0 012-2h8a2 2 0 012 2v2m-6 12h8a2 2 0 002-2v-8a2 2 0 00-2-2h-8a2 2 0 00-2 2v8a2 2 0 002 2z" />
              </svg>
              <span id="copyBtnText">Copy Equation</span>
            </button>
          </div>

          <!-- Visual Species Flow + Animated Beaker -->
          <div class="p-5 sm:p-7">
            <div class="flex flex-col xl:flex-row items-center justify-between gap-6">
              <div class="flex-1 flex flex-wrap items-stretch justify-center gap-3 sm:gap-4">
                <!-- Reactants -->
                <div class="flex flex-wrap items-stretch justify-center gap-2.5">
                  ${lhsHTML}
                </div>

                <!-- Reaction Arrow -->
                <div class="flex flex-col items-center justify-center px-3 py-2">
                  ${hasHeat || reaction.requiresHeat ? `<span class="font-mono text-sm font-extrabold text-amber-400 mb-0.5" title="Heat / Catalyst Applied">Δ</span>` : ""}
                  <div class="flex items-center text-cyan-400">
                    <div class="w-8 sm:w-12 h-0.5 bg-gradient-to-r from-cyan-500 to-emerald-400 rounded-l"></div>
                    <svg class="w-5 h-5 -ml-1 text-emerald-400" fill="currentColor" viewBox="0 0 20 20">
                      <path fill-rule="evenodd" d="M10.293 3.293a1 1 0 011.414 0l6 6a1 1 0 010 1.414l-6 6a1 1 0 01-1.414-1.414L14.586 11H3a1 1 0 110-2h11.586l-4.293-4.293a1 1 0 010-1.414z" clip-rule="evenodd" />
                    </svg>
                  </div>
                  <span class="text-[10px] font-mono font-bold uppercase tracking-wider text-slate-500 mt-1">Yields</span>
                </div>

                <!-- Products -->
                <div class="flex flex-wrap items-stretch justify-center gap-2.5">
                  ${rhsHTML}
                </div>
              </div>

              <!-- Animated Beaker Preview -->
              ${buildBeakerVisual(beakerMode, beakerLabel)}
            </div>

            <!-- Mechanism / Molecular Explanation Card -->
            <div class="mt-6 bg-obsidian-950/85 rounded-xl border border-slate-800 p-4 flex items-start gap-3">
              <div class="w-8 h-8 rounded-lg bg-cyan-500/15 border border-cyan-500/30 text-cyan-400 flex items-center justify-center shrink-0 mt-0.5">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M13 16h-1v-4h-1m1-4h.01M21 12a9 9 0 11-18 0 9 9 0 0118 0z" />
                </svg>
              </div>
              <div>
                <h4 class="text-xs font-mono font-bold uppercase tracking-wider text-cyan-400">Chemical Mechanism & Observation</h4>
                <p class="text-sm text-slate-300 leading-relaxed mt-1">${escapeHTML(reaction.explanation)}</p>
              </div>
            </div>
          </div>
        </div>
      `;

      // Attach Copy Handler (using document.execCommand for iframe compatibility)
      const copyBtn = document.getElementById("copyEquationBtn");
      copyBtn.addEventListener("click", () => {
        const tempInput = document.createElement("textarea");
        tempInput.value = plainEquation;
        document.body.appendChild(tempInput);
        tempInput.select();
        document.execCommand("copy");
        document.body.removeChild(tempInput);

        const copyBtnText = document.getElementById("copyBtnText");
        copyBtnText.textContent = "Copied!";
        setTimeout(() => {
          copyBtnText.textContent = "Copy Equation";
        }, 2000);
      });
    }

    /**
     * Renders "No Reaction" Output Card with Detailed Scientific Reason
     */
    function renderNoReaction(validReactants, outcome, hasHeat) {
      const reactantsCardsHTML = validReactants.map((r, idx) => `
        ${idx > 0 ? `<div class="flex items-center justify-center text-xl font-mono font-bold text-slate-600 px-1">+</div>` : ""}
        <div class="flex flex-col items-center bg-obsidian-950/90 rounded-xl border border-slate-800 px-4 py-3 min-w-[135px] text-center">
          <span class="font-mono text-xl sm:text-2xl font-extrabold text-white">${formatFormulaHTML(r.formula)}</span>
          <span class="text-xs font-semibold text-slate-400 mt-1 pt-1 border-t border-slate-800 w-full">${escapeHTML(r.name)}</span>
        </div>
      `).join("");

      outputSection.innerHTML = `
        <div class="glass-panel rounded-2xl border border-amber-500/40 shadow-2xl overflow-hidden animate-result">
          <div class="bg-gradient-to-r from-amber-950/90 via-orange-950/80 to-slate-900 border-b border-amber-500/30 text-white px-5 py-4 flex flex-wrap items-center justify-between gap-2">
            <div class="flex items-center gap-3">
              <div class="w-9 h-9 rounded-xl bg-amber-500/20 border border-amber-400/40 text-amber-300 flex items-center justify-center">
                <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M18.364 18.364A9 9 0 005.636 5.636m12.728 12.728A9 9 0 015.636 5.636m12.728 12.728L5.636 5.636" />
                </svg>
              </div>
              <div>
                <span class="text-xs font-mono font-bold uppercase tracking-wider text-amber-400">Reaction Outcome</span>
                <h3 class="text-lg sm:text-xl font-extrabold tracking-tight text-white">NO REACTION (N.R.)</h3>
              </div>
            </div>
            <span class="px-3 py-1 rounded-full text-xs font-mono font-bold bg-amber-500/15 text-amber-300 border border-amber-500/30">
              ${escapeHTML(outcome.principle)}
            </span>
          </div>

          <div class="p-5 sm:p-6 space-y-5">
            <div class="flex flex-col lg:flex-row items-center justify-between gap-6">
              <!-- Visual Equation Showing -> No Reaction -->
              <div class="flex-1 flex flex-wrap items-center justify-center gap-3">
                ${reactantsCardsHTML}

                <div class="flex flex-col items-center justify-center px-3">
                  ${hasHeat ? `<span class="font-mono text-xs font-bold text-amber-400">Δ</span>` : ""}
                  <span class="font-mono text-xl font-bold text-slate-600">⟶</span>
                </div>

                <div class="bg-obsidian-950/90 border-2 border-dashed border-amber-500/40 rounded-xl px-5 py-3.5 text-center">
                  <span class="font-mono text-base sm:text-lg font-extrabold text-amber-300">No Reaction</span>
                  <div class="text-[11px] font-semibold text-slate-500 mt-0.5">No New Products Formed</div>
                </div>
              </div>

              ${buildBeakerVisual("noreaction", "Idle Solution")}
            </div>

            <!-- Scientific Reason Box -->
            <div class="bg-obsidian-950/90 rounded-xl border border-amber-500/30 p-4 sm:p-5 shadow-inner">
              <h4 class="text-sm sm:text-base font-bold text-amber-300 mb-1.5 flex items-center gap-2">
                <span class="w-2 h-2 rounded-full bg-amber-400 shadow-[0_0_8px_#fbbf24]"></span>
                ${escapeHTML(outcome.title)}
              </h4>
              <p class="text-sm text-slate-300 leading-relaxed">
                ${escapeHTML(outcome.reason)}
              </p>
            </div>
          </div>
        </div>
      `;
    }

    /**
     * HTML Escaping Helper
     */
    function escapeHTML(str) {
      return String(str)
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;");
    }

    // Add Reactant Button Event
    addReactantBtn.addEventListener("click", () => {
      if (reactantValues.length < 5) {
        reactantValues.push("");
        focusedInputIndex = reactantValues.length - 1;
        renderReactantBoxes();
        const inputs = reactantsListEl.querySelectorAll("input");
        if (inputs[focusedInputIndex]) inputs[focusedInputIndex].focus();
      }
    });

    // Clear All Button Event
    clearAllBtn.addEventListener("click", () => {
      reactantValues = ["", ""];
      focusedInputIndex = 0;
      heatCatalystToggle.checked = false;
      renderReactantBoxes();
      outputSection.innerHTML = `
        <div class="glass-panel rounded-2xl border border-dashed border-slate-700 p-8 text-center">
          <h3 class="text-base font-bold text-slate-200">Reaction Chamber Cleared</h3>
          <p class="text-sm text-slate-400 mt-1">Enter chemical reactants above or select a lab sample preset to begin.</p>
        </div>
      `;
    });

    // Run Reaction Button Event
    runReactionBtn.addEventListener("click", executeSimulation);

    // Initialize Application on Load
    window.addEventListener("DOMContentLoaded", () => {
      renderBuilderPad();
      renderPresets();
      renderQuickChips();
      renderReactantBoxes();
      executeSimulation();
    });
  </script>
</body>
</html>
