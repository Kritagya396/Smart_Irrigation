[Smart_Irrigation_Team_Presentation.html](https://github.com/user-attachments/files/36592435/Smart_Irrigation_Team_Presentation.html)
# Smart_Irrigation
IOT project for automated irrigation system
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Offline Smart Irrigation System — Kritagya Prajapati</title>
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <!-- Google Fonts: Inter & JetBrains Mono -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800&family=JetBrains+Mono:wght@400;500;600&display=swap" rel="stylesheet">
  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            sans: ['Inter', 'sans-serif'],
            mono: ['JetBrains Mono', 'monospace'],
          },
          colors: {
            forest: {
              950: '#0a1f1a',
              900: '#0f2d26',
              800: '#134e4a',
              700: '#115e59',
            },
            leaf: {
              400: '#34d399',
              500: '#10b981',
              600: '#059669',
            },
            amber: {
              400: '#fbbf24',
              500: '#f59e0b',
            }
          }
        }
      }
    }
  </script>
  <style>
    * { box-sizing: border-box; }
    html, body {
      margin: 0;
      padding: 0;
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #0a1f1a;
      font-family: 'Inter', sans-serif;
    }

    /* Slide container & transitions */
    .slide {
      position: absolute;
      inset: 0;
      width: 100%;
      height: 100%;
      opacity: 0;
      visibility: hidden;
      transform: translateY(18px) scale(0.99);
      transition: opacity 0.45s cubic-bezier(0.22, 1, 0.36, 1),
                  transform 0.45s cubic-bezier(0.22, 1, 0.36, 1),
                  visibility 0.45s;
      display: flex;
      flex-direction: column;
      justify-content: center;
      padding: 3.5rem 4rem 5rem 4rem;
      overflow-y: auto;
    }
    .slide.active {
      opacity: 1;
      visibility: visible;
      transform: translateY(0) scale(1);
      z-index: 10;
    }

    /* Subtle dot grid for dark slides */
    .bg-dot-dark {
      background-color: #0f2d26;
      background-image: radial-gradient(rgba(52, 211, 153, 0.14) 1px, transparent 1px);
      background-size: 28px 28px;
    }

    /* Subtle light background */
    .bg-eco-light {
      background: linear-gradient(135deg, #f8fafc 0%, #f0fdf4 100%);
    }

    /* Animated pulse for SVG flow lines */
    @keyframes dash {
      to { stroke-dashoffset: -24; }
    }
    .flow-line {
      stroke-dasharray: 6 6;
      animation: dash 1.2s linear infinite;
    }

    /* Subtle scrollbar if viewport is very small */
    .slide::-webkit-scrollbar { width: 6px; }
    .slide::-webkit-scrollbar-thumb { background: rgba(16, 185, 129, 0.35); border-radius: 999px; }

    /* Code syntax colors */
    .tok-kw { color: #34d399; font-weight: 600; }
    .tok-fn { color: #fbbf24; }
    .tok-num { color: #60a5fa; }
    .tok-cm { color: #64748b; font-style: italic; }
    .tok-str { color: #f87171; }

    @media (max-width: 768px) {
      .slide { padding: 3rem 1.5rem 5.5rem 1.5rem; justify-content: flex-start; }
    }
  </style>
</head>
<body class="select-none text-slate-800">

  <!-- Top Progress Bar -->
  <div class="fixed top-0 left-0 w-full h-1.5 bg-forest-950/60 z-50">
    <div id="progressBar" class="h-full bg-gradient-to-r from-leaf-500 via-leaf-400 to-amber-400 transition-all duration-300" style="width: 10%;"></div>
  </div>

  <!-- Presentation Viewport (16:9 friendly full-screen deck) -->
  <main id="deck" class="relative w-full h-full">

    <!-- ==================== SLIDE 1: TITLE ==================== -->
    <section class="slide active bg-dot-dark text-white" data-slide="1">
      <div class="max-w-5xl mx-auto w-full relative z-10">
        <!-- Decorative SVG Leaf / Circuit Icon -->
        <div class="inline-flex items-center gap-3 px-4 py-2 rounded-full bg-leaf-500/15 border border-leaf-400/30 text-leaf-400 text-sm font-medium mb-8">
          <svg class="w-4 h-4" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
            <path d="M12 22c4-4 8-7.5 8-12a8 8 0 1 0-16 0c0 4.5 4 8 8 12z"/>
            <circle cx="12" cy="10" r="2.5"/>
          </svg>
          Grade 12 / STEM Engineering Project
        </div>

        <h1 class="text-4xl sm:text-6xl lg:text-7xl font-extrabold tracking-tight leading-tight mb-5">
          Offline Smart<br />
          <span class="text-transparent bg-clip-text bg-gradient-to-r from-leaf-400 to-amber-400">
            Irrigation System
          </span>
        </h1>

        <p class="text-lg sm:text-2xl text-slate-300 font-light max-w-3xl mb-10 leading-relaxed">
          Automated Soil Moisture &amp; Climate Monitoring Using Arduino Uno
        </p>

        <div class="flex flex-wrap items-center gap-4 text-sm sm:text-base">
          <span class="px-4 py-2 rounded-xl bg-forest-800/80 border border-leaf-500/30 text-leaf-400 font-mono">
            Hardware + Embedded C++
          </span>
          <span class="px-4 py-2 rounded-xl bg-amber-500/15 border border-amber-400/40 text-amber-400 font-medium">
            No Wi-Fi / Cloud Required
          </span>
        </div>

        <div class="mt-10 pt-6 border-t border-white/10">
          <p class="text-leaf-400 text-xs font-semibold uppercase tracking-widest mb-3">Presented by our team</p>
          <div class="grid grid-cols-2 sm:grid-cols-3 gap-2 text-sm sm:text-base">
            <div class="rounded-xl bg-white/5 border border-leaf-400/30 px-3 py-2 text-white"><strong>Kritagya Prajapati</strong> <span class="text-leaf-400 text-xs">(C)</span></div>
            <div class="rounded-xl bg-white/5 border border-white/10 px-3 py-2 text-slate-200">Prashanna Magar</div>
            <div class="rounded-xl bg-white/5 border border-white/10 px-3 py-2 text-slate-200">Aadesh Bhandari</div>
            <div class="rounded-xl bg-white/5 border border-white/10 px-3 py-2 text-slate-200">Suraj Shah</div>
            <div class="rounded-xl bg-white/5 border border-white/10 px-3 py-2 text-slate-200">Bardan Budha</div>
          </div>
          <p class="mt-4 font-mono text-xs text-leaf-400/80">Use ← / → Arrow Keys or Spacebar to navigate</p>
        </div>
      </div>

      <!-- Subtle decorative SVG water drop -->
      <svg class="hidden md:block absolute right-12 bottom-16 w-64 h-64 text-leaf-400/10 pointer-events-none" viewBox="0 0 200 200" fill="currentColor">
        <path d="M100 18 C100 18 35 90 35 130 A65 65 0 0 0 165 130 C165 90 100 18 100 18 Z"/>
        <circle cx="80" cy="130" r="10" fill="#0f2d26"/>
        <circle cx="120" cy="115" r="7" fill="#0f2d26"/>
      </svg>
    </section>

    <!-- ==================== SLIDE 2: THE CORE IDEA ==================== -->
    <section class="slide bg-eco-light text-slate-800" data-slide="2">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-600 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">02 / Concept</p>
        <h2 class="text-3xl sm:text-5xl font-bold text-forest-900 mb-8">The Core Idea</h2>

        <div class="grid md:grid-cols-2 gap-8 items-center">
          <div class="space-y-5">
            <p class="text-lg sm:text-xl text-slate-600 leading-relaxed">
              A fully offline system that checks how wet the soil is and monitors the surrounding air. It switches the water pump on when the soil is dry and stops it when enough water has been supplied.
            </p>
            <div class="space-y-3 pt-2">
              <div class="flex items-start gap-4 p-4 rounded-2xl bg-white shadow-sm border border-emerald-100">
                <div class="w-10 h-10 rounded-xl bg-emerald-100 text-leaf-600 flex items-center justify-center shrink-0 font-bold">1</div>
                <div>
                  <h3 class="font-semibold text-forest-900">Sense Soil &amp; Climate</h3>
                  <p class="text-sm text-slate-600">Capacitive probe measures soil moisture on <code>A0</code>; DHT11 reads air temperature &amp; humidity on <code>D2</code>.</p>
                </div>
              </div>
              <div class="flex items-start gap-4 p-4 rounded-2xl bg-white shadow-sm border border-emerald-100">
                <div class="w-10 h-10 rounded-xl bg-amber-100 text-amber-600 flex items-center justify-center shrink-0 font-bold">2</div>
                <div>
                  <h3 class="font-semibold text-forest-900">Decide Autonomously</h3>
                  <p class="text-sm text-slate-600">The Arduino reads the sensor values and follows simple rules and timers to decide when the pump should run.</p>
                </div>
              </div>
              <div class="flex items-start gap-4 p-4 rounded-2xl bg-white shadow-sm border border-emerald-100">
                <div class="w-10 h-10 rounded-xl bg-forest-800 text-leaf-400 flex items-center justify-center shrink-0 font-bold">3</div>
                <div>
                  <h3 class="font-semibold text-forest-900">Actuate Safely Offline</h3>
                  <p class="text-sm text-slate-600">A relay acts like an electronic switch. It controls the pump, which uses its own power supply. Internet is not required.</p>
                </div>
              </div>
            </div>
          </div>

          <!-- Minimalist Closed-Loop SVG Visual -->
          <div class="bg-forest-900 rounded-3xl p-8 text-white shadow-xl flex flex-col items-center justify-center">
            <svg viewBox="0 0 320 260" class="w-full max-w-sm">
              <defs>
                <marker id="arrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto">
                  <path d="M0,0 L0,6 L6,3 z" fill="#34d399" />
                </marker>
              </defs>
              <!-- Nodes -->
              <rect x="95" y="15" width="130" height="50" rx="14" fill="#134e4a" stroke="#34d399" stroke-width="2"/>
              <text x="160" y="38" text-anchor="middle" fill="#fff" font-size="13" font-weight="600">Soil &amp; Climate</text>
              <text x="160" y="54" text-anchor="middle" fill="#34d399" font-size="10">Moisture + DHT11</text>

              <rect x="180" y="110" width="125" height="50" rx="14" fill="#134e4a" stroke="#fbbf24" stroke-width="2"/>
              <text x="242" y="133" text-anchor="middle" fill="#fff" font-size="13" font-weight="600">Arduino Uno</text>
              <text x="242" y="149" text-anchor="middle" fill="#fbbf24" font-size="10">Logic &amp; Timers</text>

              <rect x="95" y="195" width="130" height="50" rx="14" fill="#134e4a" stroke="#34d399" stroke-width="2"/>
              <text x="160" y="218" text-anchor="middle" fill="#fff" font-size="13" font-weight="600">Relay &amp; Pump</text>
              <text x="160" y="234" text-anchor="middle" fill="#34d399" font-size="10">Waters Soil</text>

              <rect x="15" y="110" width="125" height="50" rx="14" fill="#0a1f1a" stroke="#10b981" stroke-width="1.5" stroke-dasharray="4 3"/>
              <text x="77" y="133" text-anchor="middle" fill="#34d399" font-size="12" font-weight="600">Feedback Loop</text>
              <text x="77" y="149" text-anchor="middle" fill="#94a3b8" font-size="10">Moisture Rises</text>

              <!-- Arrows -->
              <path d="M225 40 Q260 40 260 105" fill="none" stroke="#34d399" stroke-width="2.5" marker-end="url(#arrow)" class="flow-line"/>
              <path d="M242 160 Q242 220 230 220" fill="none" stroke="#34d399" stroke-width="2.5" marker-end="url(#arrow)" class="flow-line"/>
              <path d="M95 220 Q60 220 60 165" fill="none" stroke="#34d399" stroke-width="2.5" marker-end="url(#arrow)" class="flow-line"/>
              <path d="M77 110 Q77 40 90 40" fill="none" stroke="#34d399" stroke-width="2.5" marker-end="url(#arrow)" class="flow-line"/>
            </svg>
            <p class="text-xs text-slate-300 mt-4 font-mono">Closed-Loop Autonomous Control</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 3: REAL-LIFE PROBLEM ==================== -->
    <section class="slide bg-dot-dark text-white" data-slide="3">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-400 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">03 / Motivation</p>
        <h2 class="text-3xl sm:text-5xl font-bold mb-10">Real-Life Problems It Solves</h2>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-6">
          <div class="p-6 rounded-2xl bg-forest-800/70 border border-white/10 hover:border-leaf-400/50 transition">
            <div class="w-12 h-12 rounded-xl bg-blue-500/20 text-blue-300 flex items-center justify-center mb-5">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M12 2.69l5.66 5.66a8 8 0 1 1-11.31 0z"/></svg>
            </div>
            <h3 class="text-xl font-bold mb-2">Over-Watering</h3>
            <p class="text-sm text-slate-300 leading-relaxed">Wastes scarce freshwater, washes away soil nutrients, and causes root rot in potted or farm crops.</p>
          </div>

          <div class="p-6 rounded-2xl bg-forest-800/70 border border-white/10 hover:border-amber-400/50 transition">
            <div class="w-12 h-12 rounded-xl bg-amber-500/20 text-amber-300 flex items-center justify-center mb-5">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="5"/><path d="M12 1v2M12 21v2M4.22 4.22l1.42 1.42M18.36 18.36l1.42 1.42M1 12h2M21 12h2"/></svg>
            </div>
            <h3 class="text-xl font-bold mb-2">Under-Watering</h3>
            <p class="text-sm text-slate-300 leading-relaxed">Forgetting to water during hot days causes wilting, plant stress, and reduced crop yield.</p>
          </div>

          <div class="p-6 rounded-2xl bg-forest-800/70 border border-white/10 hover:border-leaf-400/50 transition">
            <div class="w-12 h-12 rounded-xl bg-leaf-500/20 text-leaf-400 flex items-center justify-center mb-5">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><circle cx="12" cy="12" r="10"/><path d="M12 6v6l4 2"/></svg>
            </div>
            <h3 class="text-xl font-bold mb-2">Manual Labor</h3>
            <p class="text-sm text-slate-300 leading-relaxed">Daily checking and manual switching consumes time for busy homeowners, schools, and small farms.</p>
          </div>

          <div class="p-6 rounded-2xl bg-forest-800/70 border border-white/10 hover:border-rose-400/50 transition">
            <div class="w-12 h-12 rounded-xl bg-rose-500/20 text-rose-300 flex items-center justify-center mb-5">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><path d="M1 1l22 22M16.72 11.06A10.94 10.94 0 0 1 19 12.55M5 12.55a10.94 10.94 0 0 1 5.17-2.39M10.71 5.05A16 16 0 0 1 22.58 9M1.42 9a15.91 15.91 0 0 1 4.7-2.88M8.53 16.11a6 6 0 0 1 6.95 0M12 20h.01"/></svg>
            </div>
            <h3 class="text-xl font-bold mb-2">Internet Reliance</h3>
            <p class="text-sm text-slate-300 leading-relaxed">IoT systems fail during Wi-Fi outages or in rural areas without stable broadband or cloud subscriptions.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 4: SYSTEM ARCHITECTURE ==================== -->
    <section class="slide bg-eco-light text-slate-800" data-slide="4">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-600 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">04 / Architecture</p>
        <h2 class="text-3xl sm:text-5xl font-bold text-forest-900 mb-6">System Block Diagram</h2>
        <p class="text-slate-600 mb-8 max-w-2xl">This diagram shows the path of information and how the pump is switched on and off.</p>

        <div class="bg-white rounded-3xl p-6 sm:p-10 shadow-lg border border-emerald-100 overflow-x-auto">
          <svg viewBox="0 0 900 360" class="w-full min-w-[620px]" role="img" aria-label="Two sensors send readings to the Arduino. The Arduino controls a relay. The relay switches a separately powered water pump, which waters the plant.">
            <defs>
              <marker id="simpleArrow" markerWidth="9" markerHeight="9" refX="7" refY="4" orient="auto"><path d="M0 0 L0 8 L8 4 Z" fill="#0f766e"/></marker>
            </defs>
            <rect x="18" y="38" width="190" height="92" rx="16" fill="#ecfdf5" stroke="#10b981" stroke-width="2.5"/>
            <text x="113" y="70" text-anchor="middle" fill="#064e3b" font-size="17" font-weight="700">Soil sensor</text>
            <text x="113" y="96" text-anchor="middle" fill="#047857" font-size="13">Checks soil wetness</text>
            <text x="113" y="115" text-anchor="middle" fill="#047857" font-size="12">AOUT → A0</text>

            <rect x="18" y="220" width="190" height="92" rx="16" fill="#ecfdf5" stroke="#10b981" stroke-width="2.5"/>
            <text x="113" y="252" text-anchor="middle" fill="#064e3b" font-size="17" font-weight="700">DHT11 sensor</text>
            <text x="113" y="278" text-anchor="middle" fill="#047857" font-size="13">Reads air temperature</text>
            <text x="113" y="297" text-anchor="middle" fill="#047857" font-size="12">and humidity · D2</text>

            <rect x="280" y="105" width="205" height="140" rx="20" fill="#0f2d26" stroke="#34d399" stroke-width="3"/>
            <text x="382" y="153" text-anchor="middle" fill="#ffffff" font-size="22" font-weight="800">Arduino Uno</text>
            <text x="382" y="181" text-anchor="middle" fill="#a7f3d0" font-size="14">Reads sensors</text>
            <text x="382" y="204" text-anchor="middle" fill="#fbbf24" font-size="14">Makes the decision</text>
            <text x="382" y="225" text-anchor="middle" fill="#cbd5e1" font-size="12">Controls relay · D7</text>

            <rect x="555" y="105" width="150" height="140" rx="18" fill="#fffbeb" stroke="#f59e0b" stroke-width="2.5"/>
            <text x="630" y="153" text-anchor="middle" fill="#78350f" font-size="19" font-weight="700">Relay</text>
            <text x="630" y="181" text-anchor="middle" fill="#92400e" font-size="13">Works as a</text>
            <text x="630" y="201" text-anchor="middle" fill="#92400e" font-size="13">switch for</text>
            <text x="630" y="221" text-anchor="middle" fill="#92400e" font-size="13">the pump</text>

            <rect x="755" y="38" width="130" height="80" rx="15" fill="#eff6ff" stroke="#3b82f6" stroke-width="2.5"/>
            <text x="820" y="70" text-anchor="middle" fill="#1e3a8a" font-size="15" font-weight="700">5V pump</text>
            <text x="820" y="94" text-anchor="middle" fill="#1d4ed8" font-size="12">Water to plant</text>
            <rect x="755" y="220" width="130" height="72" rx="15" fill="#fef2f2" stroke="#ef4444" stroke-width="2"/>
            <text x="820" y="250" text-anchor="middle" fill="#991b1b" font-size="14" font-weight="700">Separate</text>
            <text x="820" y="271" text-anchor="middle" fill="#991b1b" font-size="14" font-weight="700">5V supply</text>

            <path d="M208 84 C238 84 245 135 275 145" fill="none" stroke="#0f766e" stroke-width="3" marker-end="url(#simpleArrow)"/>
            <path d="M208 266 C238 266 245 215 275 205" fill="none" stroke="#0f766e" stroke-width="3" marker-end="url(#simpleArrow)"/>
            <path d="M485 175 L550 175" fill="none" stroke="#0f766e" stroke-width="3" marker-end="url(#simpleArrow)"/>
            <path d="M705 145 C730 145 730 78 750 78" fill="none" stroke="#0f766e" stroke-width="3" marker-end="url(#simpleArrow)"/>
            <path d="M755 256 C730 256 725 220 705 220" fill="none" stroke="#dc2626" stroke-width="2.5" stroke-dasharray="6 5" marker-end="url(#simpleArrow)"/>
            <text x="450" y="330" text-anchor="middle" fill="#475569" font-size="13">Sensor readings → decision → pump switching → watering</text>
          </svg>
        </div>

        <div class="mt-6 flex flex-wrap gap-4 text-xs sm:text-sm text-slate-600">
          <span class="px-3 py-1.5 rounded-lg bg-emerald-100 text-forest-900 font-medium">Green: sensors and Arduino control</span>
          <span class="px-3 py-1.5 rounded-lg bg-red-100 text-red-900 font-medium">Red: separate pump power supply</span>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 5: HARDWARE COMPONENTS ==================== -->
    <section class="slide bg-dot-dark text-white" data-slide="5">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-400 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">05 / Bill of Materials</p>
        <h2 class="text-3xl sm:text-5xl font-bold mb-8">Hardware Components &amp; Specs</h2>

        <div class="grid sm:grid-cols-2 lg:grid-cols-3 gap-5">
          <div class="p-5 rounded-2xl bg-forest-800/80 border border-leaf-500/30">
            <h3 class="text-lg font-bold text-leaf-400 mb-1">Arduino Uno</h3>
            <p class="text-xs font-mono text-slate-400 mb-3">ATmega328P · 5V Logic</p>
            <p class="text-sm text-slate-200">14 digital I/O &amp; 6 analog input pins. The main controller. It reads the sensors and decides when to turn the pump on or off.</p>
          </div>

          <div class="p-5 rounded-2xl bg-forest-800/80 border border-leaf-500/30">
            <h3 class="text-lg font-bold text-leaf-400 mb-1">Capacitive Moisture Sensor</h3>
            <p class="text-xs font-mono text-slate-400 mb-3">v1.2 / v2.0 · Pin A0</p>
            <p class="text-sm text-slate-200">Measures how much moisture is in the soil. Its analog output is connected to A0.</p>
          </div>

          <div class="p-5 rounded-2xl bg-forest-800/80 border border-leaf-500/30">
            <h3 class="text-lg font-bold text-leaf-400 mb-1">DHT11 Climate Sensor</h3>
            <p class="text-xs font-mono text-slate-400 mb-3">Digital Signal · Pin D2</p>
            <p class="text-sm text-slate-200">Measures the air temperature and humidity around the plant.</p>
          </div>

          <div class="p-5 rounded-2xl bg-forest-800/80 border border-amber-400/30">
            <h3 class="text-lg font-bold text-amber-400 mb-1">5V 1-Channel Relay</h3>
            <p class="text-xs font-mono text-slate-400 mb-3">Active-Low · Pin D7</p>
            <p class="text-sm text-slate-200">Acts as a switch: the Arduino controls the relay, and the relay switches the pump circuit.</p>
          </div>

          <div class="p-5 rounded-2xl bg-forest-800/80 border border-amber-400/30">
            <h3 class="text-lg font-bold text-amber-400 mb-1">Pump &amp; External Power</h3>
            <p class="text-xs font-mono text-slate-400 mb-3">DC Motor · Battery / Adapter</p>
            <p class="text-sm text-slate-200">Moves water to the plant. It is powered by a separate 5V DC supply and switched by the relay.</p>
          </div>

          <div class="p-5 rounded-2xl bg-forest-800/80 border border-white/15">
            <h3 class="text-lg font-bold text-white mb-1">Breadboard &amp; Jumpers</h3>
            <p class="text-xs font-mono text-slate-400 mb-3">+5V &amp; GND Distribution</p>
            <p class="text-sm text-slate-200">Connects the sensor and relay control wires neatly to the Arduino power and ground.</p>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 6: WIRING & SAFETY ==================== -->
    <section class="slide bg-eco-light text-slate-800" data-slide="6">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-600 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">06 / Assembly &amp; Safety</p>
        <h2 class="text-3xl sm:text-5xl font-bold text-forest-900 mb-8">Wiring &amp; Electrical Safety</h2>

        <div class="grid md:grid-cols-2 gap-6">
          <div class="p-6 rounded-2xl bg-white shadow-sm border border-emerald-100 space-y-4">
            <h3 class="text-xl font-bold text-forest-900">Power Rail Distribution</h3>
            <div class="flex items-center gap-3 p-3 rounded-xl bg-red-50 border border-red-200">
              <span class="w-8 h-8 rounded-lg bg-red-500 text-white font-bold flex items-center justify-center">+</span>
              <div>
                <p class="font-semibold text-sm text-red-900">Positive Rail (+5V)</p>
                <p class="text-xs text-red-700">Arduino <code>5V</code> → DHT11 <code>VCC</code>, Moisture <code>VCC</code>, Relay <code>VCC</code></p>
              </div>
            </div>
            <div class="flex items-center gap-3 p-3 rounded-xl bg-slate-100 border border-slate-300">
              <span class="w-8 h-8 rounded-lg bg-slate-800 text-white font-bold flex items-center justify-center">−</span>
              <div>
                <p class="font-semibold text-sm text-slate-900">Common Ground (GND)</p>
                <p class="text-xs text-slate-600">Arduino <code>GND</code> → Breadboard <code>−</code> rail shared by all modules</p>
              </div>
            </div>
            <div class="p-3 rounded-xl bg-emerald-50 border border-emerald-200 text-sm text-emerald-900">
              <strong>Sensor output:</strong> Connect the moisture sensor's analog output pin (usually marked <code>AOUT</code>) to Arduino <code>A0</code>.
            </div>
          </div>

          <div class="p-6 rounded-2xl bg-forest-900 text-white shadow-lg flex flex-col justify-between">
            <div>
              <span class="inline-block px-3 py-1 rounded-full bg-amber-500/20 text-amber-400 text-xs font-semibold mb-4">Critical Safety Rule</span>
              <h3 class="text-2xl font-bold mb-3">Never Power the Pump from Arduino Pins</h3>
              <p class="text-slate-300 text-sm leading-relaxed mb-5">
                The pump needs more current than an Arduino pin can provide. Use its separate, correctly rated 5V supply; let the relay switch the pump circuit.
              </p>
            </div>
            <div class="p-4 rounded-xl bg-forest-800 border border-leaf-500/30 text-sm space-y-1.5 font-mono">
              <p><span class="text-amber-400">External (+)</span> → Relay <span class="text-leaf-400">COM</span></p>
              <p>Relay <span class="text-leaf-400">NO</span> → Water Pump <span class="text-amber-400">(+)</span></p>
              <p>Water Pump <span class="text-slate-400">(−)</span> → External <span class="text-slate-400">(−)</span></p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 7: CONTROL LOGIC & HYSTERESIS ==================== -->
    <section class="slide bg-dot-dark text-white" data-slide="7">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-400 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">07 / Firmware Intelligence</p>
        <h2 class="text-3xl sm:text-5xl font-bold mb-8">Hysteresis &amp; Safety Timers</h2>

        <div class="grid md:grid-cols-2 gap-8 items-stretch">
          <!-- Hysteresis Graph Card -->
          <div class="p-6 rounded-3xl bg-forest-800/75 border border-leaf-500/30">
            <h3 class="text-xl font-bold mb-2">Why Hysteresis Matters</h3>
            <p class="text-sm text-slate-300 mb-5">We use two different moisture levels so the pump does not keep switching on and off around one value.</p>

            <svg viewBox="0 0 380 150" class="w-full bg-forest-950/70 rounded-xl p-2">
              <!-- Deadband highlight -->
              <rect x="0" y="45" width="380" height="50" fill="rgba(16, 185, 129, 0.14)" />
              <!-- Threshold Lines -->
              <line x1="0" y1="45" x2="380" y2="45" stroke="#34d399" stroke-width="1.5" stroke-dasharray="5 4"/>
              <text x="10" y="38" fill="#34d399" font-size="11" font-family="JetBrains Mono">OFF ≥ 50% (Stop Pump)</text>

              <line x1="0" y1="95" x2="380" y2="95" stroke="#fbbf24" stroke-width="1.5" stroke-dasharray="5 4"/>
              <text x="10" y="112" fill="#fbbf24" font-size="11" font-family="JetBrains Mono">ON &lt; 30% (Start Pump)</text>

              <!-- Moisture Curve -->
              <path d="M10 120 Q80 110 120 95 T210 38 T300 72 T370 115" fill="none" stroke="#60a5fa" stroke-width="3"/>
              <circle cx="120" cy="95" r="5" fill="#fbbf24"/>
              <circle cx="210" cy="45" r="5" fill="#34d399"/>
              <text x="195" y="75" fill="#94a3b8" font-size="10" font-family="Inter">Safe Deadband (No Chatter)</text>
            </svg>
          </div>

          <!-- Safety Timers -->
          <div class="flex flex-col justify-center gap-5">
            <div class="p-6 rounded-2xl bg-forest-800/75 border border-amber-400/30">
              <div class="flex items-center justify-between mb-2">
                <h3 class="text-lg font-bold text-amber-400">Max Runtime Cutoff</h3>
                <span class="font-mono text-sm px-3 py-1 rounded-lg bg-amber-500/20 text-amber-300">15s</span>
              </div>
              <p class="text-xs font-mono text-slate-400 mb-2">MAX_PUMP_RUNTIME_MS = 15000UL</p>
              <p class="text-sm text-slate-300">Stops the pump after 15 seconds in one run. This limits how long it can run if a sensor reading or setup is not behaving as expected.</p>
            </div>

            <div class="p-6 rounded-2xl bg-forest-800/75 border border-leaf-400/30">
              <div class="flex items-center justify-between mb-2">
                <h3 class="text-lg font-bold text-leaf-400">Soak Cooldown Period</h3>
                <span class="font-mono text-sm px-3 py-1 rounded-lg bg-leaf-500/20 text-leaf-300">30s</span>
              </div>
              <p class="text-xs font-mono text-slate-400 mb-2">PUMP_COOLDOWN_MS = 30000UL</p>
              <p class="text-sm text-slate-300">Waits 30 seconds after watering so the water can spread through the soil before the system checks again.</p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 8: CALIBRATION & CODE ==================== -->
    <section class="slide bg-eco-light text-slate-800" data-slide="8">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-600 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">08 / Software</p>
        <h2 class="text-3xl sm:text-5xl font-bold text-forest-900 mb-6">Calibration &amp; Code Highlights</h2>

        <div class="grid md:grid-cols-5 gap-6 items-start">
          <div class="md:col-span-3 rounded-2xl bg-forest-950 p-5 sm:p-6 shadow-xl overflow-x-auto">
            <div class="flex items-center gap-2 mb-4">
              <span class="w-3 h-3 rounded-full bg-rose-500"></span>
              <span class="w-3 h-3 rounded-full bg-amber-400"></span>
              <span class="w-3 h-3 rounded-full bg-leaf-500"></span>
              <span class="ml-2 text-xs font-mono text-slate-400">smart_irrigation_offline.ino</span>
            </div>
            <pre class="font-mono text-xs sm:text-sm text-slate-200 leading-relaxed"><code><span class="tok-cm">// Calibrate via Serial Monitor (9600 baud)</span>
<span class="tok-kw">int</span> dryRaw = <span class="tok-num">820</span>; <span class="tok-cm">// Value in dry air (0%)</span>
<span class="tok-kw">int</span> wetRaw = <span class="tok-num">360</span>; <span class="tok-cm">// Value in wet soil/water (100%)</span>

<span class="tok-kw">int</span> <span class="tok-fn">readMoisturePercent</span>() {
  <span class="tok-kw">int</span> raw = <span class="tok-fn">analogRead</span>(MOISTURE_PIN);
  <span class="tok-kw">int</span> pct = <span class="tok-fn">map</span>(raw, dryRaw, wetRaw, <span class="tok-num">0</span>, <span class="tok-num">100</span>);
  <span class="tok-kw">return</span> <span class="tok-fn">constrain</span>(pct, <span class="tok-num">0</span>, <span class="tok-num">100</span>);
}

<span class="tok-cm">// Non-blocking millis() safety cutoff</span>
<span class="tok-kw">if</span> (pumpOn &amp;&amp; (now - pumpStartMs &gt;= MAX_PUMP_RUNTIME_MS)) {
  <span class="tok-fn">setPumpState</span>(<span class="tok-kw">false</span>);
}</code></pre>
          </div>

          <div class="md:col-span-2 space-y-4">
            <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
              <h3 class="font-bold text-forest-900 mb-1">1. Why <code>map()</code> + <code>constrain()</code>?</h3>
              <p class="text-sm text-slate-600">Converts the sensor reading (0–1023) into an estimated moisture percentage from 0–100. The dry and wet values must be calibrated for the sensor.</p>
            </div>
            <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
              <h3 class="font-bold text-forest-900 mb-1">2. Non-Blocking <code>millis()</code></h3>
              <p class="text-sm text-slate-600">Uses the Arduino clock to check elapsed time without pausing the whole program with <code>delay()</code>.</p>
            </div>
            <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
              <h3 class="font-bold text-forest-900 mb-1">3. Serial Telemetry (9600)</h3>
              <p class="text-xs font-mono bg-slate-100 p-2.5 rounded-lg text-forest-900">
                Raw: 760 | Moisture: 13% | Temp: 25.4 C | Pump: ON
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 9: ADVANTAGES & LIMITATIONS ==================== -->
    <section class="slide bg-dot-dark text-white" data-slide="9">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-400 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">09 / Evaluation</p>
        <h2 class="text-3xl sm:text-5xl font-bold mb-8">Advantages &amp; Limitations</h2>

        <div class="grid md:grid-cols-2 gap-6">
          <div class="p-7 rounded-3xl bg-forest-800/80 border border-leaf-500/40">
            <h3 class="text-2xl font-bold text-leaf-400 mb-5 flex items-center gap-2">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M20 6L9 17l-5-5"/></svg>
              Key Advantages
            </h3>
            <ul class="space-y-3 text-slate-200">
              <li class="flex gap-3"><span class="text-leaf-400 font-bold">•</span><span><strong>100% Offline Reliability:</strong> Works anywhere with zero Wi-Fi or cloud fees.</span></li>
              <li class="flex gap-3"><span class="text-leaf-400 font-bold">•</span><span><strong>Low Cost &amp; Accessible:</strong> Built with affordable, widely available STEM components.</span></li>
              <li class="flex gap-3"><span class="text-leaf-400 font-bold">•</span><span><strong>Corrosion-Resistant Probe:</strong> Capacitive sensor lasts much longer than bare metal probes.</span></li>
              <li class="flex gap-3"><span class="text-leaf-400 font-bold">•</span><span><strong>Built-in Hardware Protection:</strong> Relay isolation, hysteresis, and safety timers prevent damage and flooding.</span></li>
            </ul>
          </div>

          <div class="p-7 rounded-3xl bg-forest-950/80 border border-amber-400/35">
            <h3 class="text-2xl font-bold text-amber-400 mb-5 flex items-center gap-2">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M12 9v4M12 17h.01M10.29 3.86L1.82 18a2 2 0 0 0 1.71 3h16.94a2 2 0 0 0 1.71-3L13.71 3.86a2 2 0 0 0-3.42 0z"/></svg>
              Current Limitations
            </h3>
            <ul class="space-y-3 text-slate-300">
              <li class="flex gap-3"><span class="text-amber-400 font-bold">•</span><span><strong>No Remote Phone Alerts:</strong> Requires local observation or USB Serial Monitor for live logs.</span></li>
              <li class="flex gap-3"><span class="text-amber-400 font-bold">•</span><span><strong>Single-Zone Control:</strong> Drives one pump based on one soil probe reading.</span></li>
              <li class="flex gap-3"><span class="text-amber-400 font-bold">•</span><span><strong>Initial Calibration Required:</strong> Users must measure <code>dryRaw</code> and <code>wetRaw</code> for each specific sensor.</span></li>
            </ul>
          </div>
        </div>
      </div>
    </section>

    <!-- ==================== SLIDE 10: FUTURE SCOPE & CONCLUSION ==================== -->
    <section class="slide bg-eco-light text-slate-800" data-slide="10">
      <div class="max-w-6xl mx-auto w-full">
        <p class="text-leaf-600 font-mono text-xs sm:text-sm font-semibold uppercase tracking-widest mb-2">10 / Next Steps</p>
        <h2 class="text-3xl sm:text-5xl font-bold text-forest-900 mb-8">Future Scope &amp; Conclusion</h2>

        <div class="grid sm:grid-cols-2 lg:grid-cols-4 gap-5 mb-10">
          <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
            <div class="text-2xl mb-2">📺</div>
            <h3 class="font-bold text-forest-900 mb-1">16×2 I2C LCD</h3>
            <p class="text-sm text-slate-600">Display live moisture %, temp, and pump status without a laptop.</p>
          </div>
          <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
            <div class="text-2xl mb-2">☀️</div>
            <h3 class="font-bold text-forest-900 mb-1">Solar Power</h3>
            <p class="text-sm text-slate-600">Add a small solar panel + battery pack for fully off-grid garden use.</p>
          </div>
          <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
            <div class="text-2xl mb-2">📶</div>
            <h3 class="font-bold text-forest-900 mb-1">ESP32 Upgrade</h3>
            <p class="text-sm text-slate-600">Optional Wi-Fi dashboard and phone notifications for IoT monitoring.</p>
          </div>
          <div class="p-5 rounded-2xl bg-white shadow-sm border border-emerald-100">
            <div class="text-2xl mb-2">🚰</div>
            <h3 class="font-bold text-forest-900 mb-1">Multi-Zone Valves</h3>
            <p class="text-sm text-slate-600">Control multiple plant beds individually using solenoid valves.</p>
          </div>
        </div>

        <div class="p-8 rounded-3xl bg-forest-900 text-white flex flex-col sm:flex-row items-center justify-between gap-6 shadow-xl">
          <div>
            <h3 class="text-2xl sm:text-3xl font-extrabold text-leaf-400 mb-2">Thank You!</h3>
            <p class="text-slate-300 text-sm sm:text-base max-w-xl">
              An affordable, resilient step toward smarter water conservation—running autonomously even without the internet.
            </p>
          </div>
          <div class="text-right shrink-0">
            <p class="font-semibold text-white">Presented by the project team</p>
            <p class="text-xs font-mono text-amber-400">Questions &amp; Demo Ready</p>
          </div>
        </div>
      </div>
    </section>

  </main>

  <!-- Floating Bottom Controls -->
  <nav class="fixed bottom-4 left-1/2 -translate-x-1/2 z-50 flex items-center gap-2 sm:gap-3 px-4 py-2 rounded-full bg-forest-950/85 backdrop-blur-md border border-white/15 shadow-2xl text-white">
    <button id="prevBtn" title="Previous Slide (←)" class="p-2 rounded-full hover:bg-white/15 transition disabled:opacity-35 disabled:cursor-not-allowed">
      <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M15 18l-6-6 6-6"/></svg>
    </button>

    <span id="slideCounter" class="font-mono text-xs sm:text-sm px-2 min-w-[4.5rem] text-center text-leaf-400 font-semibold">
      1 / 10
    </span>

    <button id="nextBtn" title="Next Slide (→ or Space)" class="p-2 rounded-full hover:bg-white/15 transition disabled:opacity-35 disabled:cursor-not-allowed">
      <svg class="w-5 h-5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path d="M9 18l6-6-6-6"/></svg>
    </button>

    <div class="w-px h-5 bg-white/20 mx-1"></div>

    <button id="fullscreenBtn" title="Toggle Fullscreen (F)" class="p-2 rounded-full hover:bg-white/15 transition text-slate-300 hover:text-white">
      <svg id="fsIcon" class="w-4 h-4" fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24">
        <path d="M8 3H5a2 2 0 0 0-2 2v3m18 0V5a2 2 0 0 0-2-2h-3m0 18h3a2 2 0 0 0 2-2v-3M3 16v3a2 2 0 0 0 2 2h3"/>
      </svg>
    </button>
  </nav>

  <script>
    (function () {
      const slides = Array.from(document.querySelectorAll('.slide'));
      const totalSlides = slides.length;
      const progressBar = document.getElementById('progressBar');
      const slideCounter = document.getElementById('slideCounter');
      const prevBtn = document.getElementById('prevBtn');
      const nextBtn = document.getElementById('nextBtn');
      const fullscreenBtn = document.getElementById('fullscreenBtn');

      let currentIndex = 0;

      function updateSlide(index) {
        if (index < 0 || index >= totalSlides) return;
        currentIndex = index;

        slides.forEach((slide, i) => {
          slide.classList.toggle('active', i === currentIndex);
        });

        const progress = ((currentIndex + 1) / totalSlides) * 100;
        progressBar.style.width = `${progress}%`;
        slideCounter.textContent = `${currentIndex + 1} / ${totalSlides}`;

        prevBtn.disabled = currentIndex === 0;
        nextBtn.disabled = currentIndex === totalSlides - 1;
      }

      prevBtn.addEventListener('click', () => updateSlide(currentIndex - 1));
      nextBtn.addEventListener('click', () => updateSlide(currentIndex + 1));

      // Keyboard navigation
      document.addEventListener('keydown', (e) => {
        if (e.key === 'ArrowRight' || e.key === ' ' || e.key === 'PageDown') {
          e.preventDefault();
          updateSlide(currentIndex + 1);
        } else if (e.key === 'ArrowLeft' || e.key === 'PageUp') {
          e.preventDefault();
          updateSlide(currentIndex - 1);
        } else if (e.key === 'Home') {
          updateSlide(0);
        } else if (e.key === 'End') {
          updateSlide(totalSlides - 1);
        } else if (e.key.toLowerCase() === 'f') {
          toggleFullscreen();
        }
      });

      function toggleFullscreen() {
        try {
          if (!document.fullscreenElement) {
            document.documentElement.requestFullscreen();
          } else {
            document.exitFullscreen();
          }
        } catch (err) {
          console.warn('Fullscreen not supported:', err);
        }
      }

      fullscreenBtn.addEventListener('click', toggleFullscreen);

      // Initialize first slide state
      updateSlide(0);
    })();
  </script>
</body>
</html>
