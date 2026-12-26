<!DOCTYPE html>
<html lang="pt-BR" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Lydie — Manual da Marca Interativo</title>

  <!-- Fontes Oficiais: Cormorant Garamond & DM Sans -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,300;0,400;0,500;0,600;1,300;1,400;1,500&family=DM+Sans:ital,opsz,wght@0,9..40,300;0,9..40,400;0,9..40,500;0,9..40,600;1,9..40,400&display=swap" rel="stylesheet">

  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  <script>
    tailwind.config = {
      theme: {
        extend: {
          colors: {
            marfim: '#F8F5F0',
            marfimEscuro: '#EFEAE0',
            olivaProfundo: '#2F3526',
            dourado: '#B8962E',
            douradoClaro: '#D4B75A',
            verdeOliva: '#666D49',
            rosaBlush: '#E8C6C8',
            textoSuave: '#5A5E52'
          },
          fontFamily: {
            serif: ['"Cormorant Garamond"', 'Georgia', 'serif'],
            sans: ['"DM Sans"', 'system-ui', 'sans-serif']
          }
        }
      }
    }
  </script>

  <style>
    body {
      background-color: #F8F5F0;
      color: #2F3526;
      font-family: 'DM Sans', sans-serif;
      -webkit-font-smoothing: antialiased;
      overflow-x: hidden;
    }

    /* Texturas sutis de alta joalheria */
    .texture-olive-box {
      background-color: #2F3526;
      background-image: radial-gradient(rgba(255, 255, 255, 0.035) 1px, transparent 0);
      background-size: 6px 6px;
    }
    .texture-cotton {
      background-color: #FBF9F5;
      background-image: radial-gradient(rgba(184, 150, 46, 0.045) 1px, transparent 0);
      background-size: 8px 8px;
    }
    .hairline-gold {
      border-color: rgba(184, 150, 46, 0.28);
    }

    /* Efeito de brilho metálico interativo na caixa */
    .foil-card {
      position: relative;
      overflow: hidden;
      transition: transform 0.25s ease, box-shadow 0.25s ease;
    }
    .foil-card::after {
      content: '';
      position: absolute;
      inset: 0;
      background: radial-gradient(circle at var(--mx, 50%) var(--my, 50%), rgba(236, 211, 128, 0.22), transparent 55%);
      opacity: 0;
      transition: opacity 0.3s ease;
      pointer-events: none;
    }
    .foil-card:hover::after {
      opacity: 1;
    }

    /* Sliders estilizados */
    input[type="range"] {
      -webkit-appearance: none;
      appearance: none;
      height: 4px;
      background: rgba(184, 150, 46, 0.3);
      border-radius: 999px;
      outline: none;
    }
    input[type="range"]::-webkit-slider-thumb {
      -webkit-appearance: none;
      appearance: none;
      width: 16px;
      height: 16px;
      border-radius: 999px;
      background: #2F3526;
      border: 2px solid #B8962E;
      cursor: pointer;
      transition: transform 0.15s ease;
    }
    input[type="range"]::-webkit-slider-thumb:hover {
      transform: scale(1.15);
    }

    /* Grade de área de respiro */
    .safe-zone-box {
      outline: 1px dashed rgba(184, 150, 46, 0.85);
      outline-offset: 18px;
      position: relative;
    }

    /* Animação suave de entrada */
    .fade-up {
      opacity: 0;
      transform: translateY(16px);
      transition: opacity 0.6s ease, transform 0.6s ease;
    }
    .fade-up.visible {
      opacity: 1;
      transform: translateY(0);
    }

    /* Impressão / Exportar PDF */
    @media print {
      header, .no-print, #toast { display: none !important; }
      body { background: #FFFFFF !important; }
      section { break-inside: avoid; page-break-inside: avoid; padding-top: 24px !important; padding-bottom: 24px !important; }
    }
  </style>
</head>
<body class="selection:bg-dourado/25 selection:text-olivaProfundo">

  <!-- Notificação Toast (substitui qualquer alert) -->
  <div id="toast" role="status" aria-live="polite"
       class="fixed bottom-6 right-6 z-50 bg-olivaProfundo text-marfim text-xs tracking-[0.18em] uppercase px-5 py-3.5 rounded-full shadow-xl border border-dourado/50 opacity-0 translate-y-2 pointer-events-none transition-all duration-300">
    Copiado
  </div>

  <!-- Barra de Navegação Superior -->
  <header class="sticky top-0 z-40 bg-marfim/90 backdrop-blur-md border-b hairline-gold">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 h-16 flex items-center justify-between gap-4">
      <a href="#capa" class="flex items-center gap-2.5 shrink-0">
        <!-- Ícone Lótus -->
        <svg width="26" height="20" viewBox="0 0 120 82" fill="none" xmlns="http://www.w3.org/2000/svg" class="text-dourado">
          <path d="M60 10C60 10 73 27 73 45C73 56 67.5 64 60 68C52.5 64 47 56 47 45C47 27 60 10 60 10Z" stroke="currentColor" stroke-width="2.6" stroke-linejoin="round"/>
          <path d="M60 68C48 63 34 50 28 31C41 32 52 42 56 56" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M60 68C72 63 86 50 92 31C79 32 68 42 64 56" stroke="currentColor" stroke-width="2.4" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M60 68C43 68 24 62 14 48C27 47 40 52 50 61" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
          <path d="M60 68C77 68 96 62 106 48C93 47 80 52 70 61" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round"/>
        </svg>
        <span class="font-serif text-2xl tracking-wide text-olivaProfundo">Lydie</span>
        <span class="hidden sm:inline text-[10px] uppercase tracking-[0.22em] text-verdeOliva border-l hairline-gold pl-2.5">Manual Interativo</span>
      </a>

      <!-- Links Desktop -->
      <nav class="hidden lg:flex items-center gap-6 text-[11px] uppercase tracking-[0.18em] text-textoSuave">
        <a href="#essencia" class="hover:text-dourado transition-colors">Essência</a>
        <a href="#logotipos" class="hover:text-dourado transition-colors">Logotipos</a>
        <a href="#cores" class="hover:text-dourado transition-colors">Paleta</a>
        <a href="#tipografia" class="hover:text-dourado transition-colors">Tipografia</a>
        <a href="#elementos" class="hover:text-dourado transition-colors">Elementos</a>
        <a href="#aplicacoes" class="hover:text-dourado transition-colors">Aplicações</a>
        <a href="#checklist" class="hover:text-dourado transition-colors">Checklist</a>
      </nav>

      <!-- Ações -->
      <div class="flex items-center gap-2 no-print">
        <button onclick="window.print()" class="px-3.5 py-2 rounded-full border border-olivaProfundo/25 text-[11px] uppercase tracking-[0.16em] text-olivaProfundo hover:border-dourado hover:text-dourado transition-colors">
          Imprimir / PDF
        </button>
        <button id="mobileMenuBtn" onclick="toggleMobileMenu()" class="lg:hidden p-2 rounded-lg border hairline-gold text-olivaProfundo" aria-label="Abrir menu">
          <svg width="20" height="20" fill="none" stroke="currentColor" stroke-width="1.8" viewBox="0 0 24 24">
            <path stroke-linecap="round" d="M4 7h16M4 12h16M4 17h16"/>
          </svg>
        </button>
      </div>
    </div>

    <!-- Menu Mobile -->
    <div id="mobileMenu" class="hidden lg:hidden bg-marfim border-t hairline-gold px-6 py-4 space-y-2.5 text-xs uppercase tracking-[0.18em] text-olivaProfundo">
      <a href="#essencia" onclick="toggleMobileMenu()" class="block py-1.5">01 · Essência</a>
      <a href="#logotipos" onclick="toggleMobileMenu()" class="block py-1.5">02 · Estúdio de Logotipos</a>
      <a href="#cores" onclick="toggleMobileMenu()" class="block py-1.5">03 · Paleta &amp; Contraste</a>
      <a href="#tipografia" onclick="toggleMobileMenu()" class="block py-1.5">04 · Simulador Tipográfico</a>
      <a href="#elementos" onclick="toggleMobileMenu()" class="block py-1.5">05 · Elementos &amp; Estampa</a>
      <a href="#aplicacoes" onclick="toggleMobileMenu()" class="block py-1.5">06 · Simulador de Aplicações</a>
      <a href="#checklist" onclick="toggleMobileMenu()" class="block py-1.5">07 · Checklist Interativo</a>
    </div>
  </header>

  <!-- CAPA EDITORIAL -->
  <section id="capa" class="border-b hairline-gold">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 py-16 md:py-24 grid md:grid-cols-12 gap-10 items-center">
      <div class="md:col-span-7 space-y-6">
        <div class="inline-flex items-center gap-2 px-3.5 py-1.5 rounded-full bg-white/80 border hairline-gold text-[10px] uppercase tracking-[0.24em] text-dourado">
          <span>✦</span>
          <span>Brand Book Digital · Edição 2026</span>
        </div>
        <h1 class="font-serif text-5xl sm:text-6xl font-light leading-[1.06] text-olivaProfundo">
          Ouro, luz e <span class="italic text-dourado">delicadeza</span> em cada detalhe.
        </h1>
        <p class="text-textoSuave text-base sm:text-lg font-light leading-relaxed max-w-xl">
          Bem-vinda ao guia vivo da identidade visual da <strong class="font-medium text-olivaProfundo">Lydie</strong>. Teste combinações de cores, simule tamanhos de logotipo, edite textos tipográficos e visualize embalagens em tempo real.
        </p>
        <div class="pt-2 flex flex-wrap gap-3 no-print">
          <a href="#logotipos" class="px-6 py-3 rounded-full bg-olivaProfundo text-marfim text-xs uppercase tracking-[0.2em] hover:bg-verdeOliva transition-colors shadow-sm">
            Testar Logotipos
          </a>
          <a href="#cores" class="px-6 py-3 rounded-full border border-olivaProfundo/30 text-olivaProfundo text-xs uppercase tracking-[0.2em] hover:border-dourado hover:text-dourado transition-colors">
            Explorar Paleta
          </a>
        </div>
      </div>

      <!-- Cartão da Capa com Efeito Foil Interativo -->
      <div class="md:col-span-5">
        <div class="foil-card texture-olive-box rounded-2xl p-10 sm:p-14 text-center shadow-2xl border border-dourado/35" onmousemove="updateFoil(event, this)">
          <div class="absolute inset-3.5 rounded-xl border border-dourado/25 pointer-events-none"></div>
          <svg viewBox="0 0 260 185" class="w-full max-w-[240px] mx-auto relative z-10" fill="none" xmlns="http://www.w3.org/2000/svg">
            <!-- Flor de Lótus Refinada -->
            <g stroke="#B8962E" stroke-width="1.35" stroke-linecap="round" stroke-linejoin="round">
              <path d="M130 16C130 16 142 32 142 47C142 56 137 63 130 67C123 63 118 56 118 47C118 32 130 16 130 16Z"/>
              <path d="M130 67C119 63 106 51 100 34C112 35 122 44 126 57"/>
              <path d="M130 67C141 63 154 51 160 34C148 35 138 44 134 57"/>
              <path d="M130 67C115 67 98 61 89 48C101 47 112 52 121 60"/>
              <path d="M130 67C145 67 162 61 171 48C159 47 148 52 139 60"/>
              <path d="M130 67C126 71 124 75 130 79C136 75 134 71 130 67Z"/>
              <path d="M130 67C120 70 112 72 106 70C111 66 119 65 127 67"/>
              <path d="M130 67C140 70 148 72 154 70C149 66 141 65 133 67"/>
            </g>
            <!-- Wordmark Lydie -->
            <text x="130" y="142" text-anchor="middle" fill="#F8F5F0" font-family="'Cormorant Garamond', Georgia, serif" font-size="68" font-weight="400" letter-spacing="3">Lydıe</text>
            <!-- Estrela 4 pontas no i -->
            <path d="M168.5 89 L170.3 94.7 L176 96.5 L170.3 98.3 L168.5 104 L166.7 98.3 L161 96.5 L166.7 94.7 Z" fill="#B8962E"/>
            <text x="130" y="170" text-anchor="middle" fill="#B8962E" font-family="'DM Sans', sans-serif" font-size="9" letter-spacing="5.5">IDENTIDADE VISUAL</text>
          </svg>
        </div>
      </div>
    </div>
  </section>

  <!-- 01. ESSÊNCIA E POSICIONAMENTO -->
  <section id="essencia" class="py-20 border-b hairline-gold fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-12">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">01 · Essência &amp; Território</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Luxo Silencioso e Luminoso</h2>
        </div>
        <p class="text-sm text-textoSuave max-w-md font-light">
          A herança histórica da antiga Lídia — berço do ouro e da nobreza — traduzida com a leveza e a sofisticação da sonoridade francesa.
        </p>
      </div>

      <div class="grid md:grid-cols-3 gap-6">
        <div class="bg-white/80 rounded-2xl border hairline-gold p-7 space-y-3 hover:shadow-md transition-shadow">
          <div class="w-10 h-10 rounded-full bg-marfim border hairline-gold flex items-center justify-center text-dourado text-sm">✦</div>
          <h3 class="font-serif text-2xl text-olivaProfundo">Significado do Nome</h3>
          <p class="text-sm text-textoSuave leading-relaxed font-light">
            <strong>Lydie</strong> evoca prosperidade, ouro puro e elegância clássica. Sua terminação suave equilibra força histórica com delicadeza contemporânea.
          </p>
        </div>

        <div class="bg-white/80 rounded-2xl border hairline-gold p-7 space-y-3 hover:shadow-md transition-shadow">
          <div class="w-10 h-10 rounded-full bg-marfim border hairline-gold flex items-center justify-center text-dourado">
            <svg width="20" height="16" viewBox="0 0 120 82" fill="none" stroke="currentColor" stroke-width="3">
              <path d="M60 12C60 12 72 28 72 45C72 56 67 64 60 68C53 64 48 56 48 45C48 28 60 12 60 12Z"/>
              <path d="M60 68C48 63 34 50 28 31C41 32 52 42 56 56"/>
              <path d="M60 68C72 63 86 50 92 31C79 32 68 42 64 56"/>
            </svg>
          </div>
          <h3 class="font-serif text-2xl text-olivaProfundo">Flor de Lótus</h3>
          <p class="text-sm text-textoSuave leading-relaxed font-light">
            Simboliza pureza, renovação e beleza orgânica. O traço fino e simétrico garante presença de alta joalheria em qualquer superfície.
          </p>
        </div>

        <div class="bg-white/80 rounded-2xl border hairline-gold p-7 space-y-3 hover:shadow-md transition-shadow">
          <div class="w-10 h-10 rounded-full bg-marfim border hairline-gold flex items-center justify-center text-dourado text-base">✧</div>
          <h3 class="font-serif text-2xl text-olivaProfundo">Estrela no “i”</h3>
          <p class="text-sm text-textoSuave leading-relaxed font-light">
            Representa o ponto exato de luz refletido em uma joia. Funciona como assinatura autoral e microelemento de apoio em divisórias e cartões.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- 02. ESTÚDIO INTERATIVO DE LOGOTIPOS -->
  <section id="logotipos" class="py-20 border-b hairline-gold bg-marfimEscuro/40 fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">02 · Estúdio Interativo</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Sistema de Logotipos</h2>
        </div>
        <p class="text-sm text-textoSuave max-w-md font-light">
          Teste versões, fundos, área de respiro e redução mínima em tempo real. Você também pode baixar o arquivo vetorial (SVG) da versão selecionada.
        </p>
      </div>

      <div class="grid lg:grid-cols-12 gap-8 items-start">
        <!-- Controles do Estúdio -->
        <div class="lg:col-span-4 bg-white/85 rounded-2xl border hairline-gold p-6 space-y-6 no-print">
          <!-- Escolher Versão -->
          <div class="space-y-2.5">
            <label class="text-[11px] uppercase tracking-[0.2em] text-verdeOliva font-medium block">1. Versão do Logotipo</label>
            <div class="grid grid-cols-2 gap-2">
              <button onclick="setLogoVariant('vertical')" id="var-vertical" class="logo-var-btn px-3 py-2.5 rounded-xl text-xs font-medium bg-olivaProfundo text-marfim transition-all">Principal Vertical</button>
              <button onclick="setLogoVariant('monogram')" id="var-monogram" class="logo-var-btn px-3 py-2.5 rounded-xl text-xs font-medium bg-marfim text-olivaProfundo border hairline-gold hover:border-dourado transition-all">Monograma “L”</button>
              <button onclick="setLogoVariant('horizontal')" id="var-horizontal" class="logo-var-btn px-3 py-2.5 rounded-xl text-xs font-medium bg-marfim text-olivaProfundo border hairline-gold hover:border-dourado transition-all">Horizontal</button>
              <button onclick="setLogoVariant('symbol')" id="var-symbol" class="logo-var-btn px-3 py-2.5 rounded-xl text-xs font-medium bg-marfim text-olivaProfundo border hairline-gold hover:border-dourado transition-all">Símbolo Lótus</button>
            </div>
          </div>

          <!-- Escolher Fundo -->
          <div class="space-y-2.5">
            <label class="text-[11px] uppercase tracking-[0.2em] text-verdeOliva font-medium block">2. Fundo de Aplicação</label>
            <div class="flex flex-wrap gap-2">
              <button onclick="setLogoBg('marfim')" id="bg-marfim" class="logo-bg-btn flex items-center gap-2 px-3 py-2 rounded-full text-xs border-2 border-dourado bg-marfim text-olivaProfundo">
                <span class="w-3.5 h-3.5 rounded-full bg-[#F8F5F0] border border-black/15"></span>Marfim
              </button>
              <button onclick="setLogoBg('olivaProfundo')" id="bg-olivaProfundo" class="logo-bg-btn flex items-center gap-2 px-3 py-2 rounded-full text-xs border border-black/10 bg-white text-olivaProfundo">
                <span class="w-3.5 h-3.5 rounded-full bg-[#2F3526]"></span>Oliva Profundo
              </button>
              <button onclick="setLogoBg('verdeOliva')" id="bg-verdeOliva" class="logo-bg-btn flex items-center gap-2 px-3 py-2 rounded-full text-xs border border-black/10 bg-white text-olivaProfundo">
                <span class="w-3.5 h-3.5 rounded-full bg-[#666D49]"></span>Verde Oliva
              </button>
              <button onclick="setLogoBg('rosaBlush')" id="bg-rosaBlush" class="logo-bg-btn flex items-center gap-2 px-3 py-2 rounded-full text-xs border border-black/10 bg-white text-olivaProfundo">
                <span class="w-3.5 h-3.5 rounded-full bg-[#E8C6C8]"></span>Rosa Blush
              </button>
            </div>
          </div>

          <!-- Controle de Tamanho / Redução Mínima -->
          <div class="space-y-2">
            <div class="flex justify-between items-center">
              <label for="logoScale" class="text-[11px] uppercase tracking-[0.2em] text-verdeOliva font-medium">3. Teste de Redução</label>
              <span id="logoScaleValue" class="text-xs font-mono text-olivaProfundo font-medium">220 px</span>
            </div>
            <input id="logoScale" type="range" min="48" max="280" value="220" class="w-full" oninput="updateLogoScale(this.value)" />
            <div id="scaleWarning" class="hidden text-[11px] text-amber-800 bg-amber-50 border border-amber-200 rounded-xl p-2.5 leading-snug">
              ⚠ Abaixo de <strong>80 px</strong>: a norma recomenda trocar para o <strong>Monograma “L”</strong> ou o <strong>Símbolo Lótus</strong>.
            </div>
          </div>

          <!-- Área de Respiro & Download -->
          <div class="pt-2 border-t hairline-gold flex flex-col gap-3">
            <label class="flex items-center justify-between cursor-pointer text-xs text-olivaProfundo">
              <span>Mostrar Área de Respiro (altura do “d”)</span>
              <input type="checkbox" id="safeZoneToggle" onchange="toggleSafeZone()" class="w-4 h-4 accent-olivaProfundo rounded" />
            </label>
            <button onclick="downloadCurrentSVG()" class="w-full py-2.5 rounded-full bg-dourado text-white text-xs uppercase tracking-[0.18em] hover:bg-olivaProfundo transition-colors">
              Baixar SVG desta Versão
            </button>
          </div>
        </div>

        <!-- Palco de Pré-visualização -->
        <div class="lg:col-span-8 space-y-4">
          <div id="logoStage" class="min-h-[380px] sm:min-h-[430px] rounded-2xl border hairline-gold flex items-center justify-center p-10 transition-colors duration-300 relative overflow-hidden bg-marfim">
            <div id="logoContainer" class="transition-all duration-200 flex items-center justify-center">
              <!-- SVG injetado dinamicamente via JS -->
            </div>
            <div id="stageBadge" class="absolute bottom-4 left-4 text-[10px] uppercase tracking-[0.2em] px-3 py-1 rounded-full bg-white/80 text-olivaProfundo border hairline-gold">
              Principal Vertical · Marfim Quente (#F8F5F0)
            </div>
          </div>

          <!-- Resumo rápido de aplicação -->
          <div class="grid sm:grid-cols-3 gap-3 text-xs">
            <div class="bg-white/75 rounded-xl border hairline-gold p-4">
              <span class="text-[10px] uppercase tracking-[0.18em] text-dourado block mb-1">Área de Proteção</span>
              <p class="text-textoSuave font-light">Margem livre equivalente à altura da letra <strong class="text-olivaProfundo">“d”</strong> ao redor da marca.</p>
            </div>
            <div class="bg-white/75 rounded-xl border hairline-gold p-4">
              <span class="text-[10px] uppercase tracking-[0.18em] text-dourado block mb-1">Redução Mínima</span>
              <p class="text-textoSuave font-light">Mínimo de <strong class="text-olivaProfundo">2,5 cm</strong> (impresso) ou <strong class="text-olivaProfundo">80 px</strong> (digital) para o logo completo.</p>
            </div>
            <div class="bg-white/75 rounded-xl border hairline-gold p-4">
              <span class="text-[10px] uppercase tracking-[0.18em] text-dourado block mb-1">Acabamento Nobre</span>
              <p class="text-textoSuave font-light">Em caixas e sacolas escuras, priorize <strong class="text-olivaProfundo">hot stamping dourado fosco</strong>.</p>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 03. PALETA CROMÁTICA & VERIFICADOR DE CONTRASTE -->
  <section id="cores" class="py-20 border-b hairline-gold fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">03 · Sistema Cromático</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Paleta Oficial &amp; Contraste</h2>
        </div>
        <p class="text-sm text-textoSuave max-w-md font-light">
          Clique em qualquer cor para copiar o código HEX. Abaixo, simule combinações de fundo e texto para validar a legibilidade.
        </p>
      </div>

      <!-- Barra de Proporção 60-20-10-5-5 -->
      <div class="mb-8">
        <div class="flex flex-wrap justify-between gap-2 text-[10px] uppercase tracking-[0.2em] text-textoSuave mb-2">
          <span>Regra de Distribuição Visual</span>
          <span>60% Marfim · 20% Oliva Profundo · 10% Dourado · 5% Verde Oliva · 5% Blush</span>
        </div>
        <div class="h-3.5 w-full rounded-full overflow-hidden flex border hairline-gold shadow-inner">
          <div style="width:60%; background:#F8F5F0" title="Marfim Quente — 60%"></div>
          <div style="width:20%; background:#2F3526" title="Oliva Profundo — 20%"></div>
          <div style="width:10%; background:#B8962E" title="Dourado Lydie — 10%"></div>
          <div style="width:5%; background:#666D49" title="Verde Oliva — 5%"></div>
          <div style="width:5%; background:#E8C6C8" title="Rosa Blush — 5%"></div>
        </div>
      </div>

      <!-- Cartões das 5 Cores -->
      <div id="swatchGrid" class="grid grid-cols-2 sm:grid-cols-3 lg:grid-cols-5 gap-4 mb-10">
        <!-- Preenchido via JS para garantir dados sincronizados -->
      </div>

      <!-- Simulador de Contraste entre Cores da Marca -->
      <div class="bg-white/85 rounded-2xl border hairline-gold p-6 sm:p-8">
        <div class="flex flex-col lg:flex-row lg:items-center justify-between gap-6">
          <div class="space-y-4 lg:w-5/12">
            <div>
              <span class="text-[10px] uppercase tracking-[0.22em] text-dourado">Laboratório de Contraste</span>
              <h3 class="font-serif text-2xl text-olivaProfundo">Testar Combinação da Paleta</h3>
            </div>

            <div class="space-y-3">
              <div>
                <span class="text-[11px] uppercase tracking-[0.16em] text-textoSuave block mb-1.5">Cor de Fundo</span>
                <div id="contrastBgPicker" class="flex flex-wrap gap-2"></div>
              </div>
              <div>
                <span class="text-[11px] uppercase tracking-[0.16em] text-textoSuave block mb-1.5">Cor do Texto / Símbolo</span>
                <div id="contrastFgPicker" class="flex flex-wrap gap-2"></div>
              </div>
            </div>
          </div>

          <div id="contrastPreview" class="lg:w-7/12 rounded-2xl p-8 border hairline-gold transition-colors duration-300 flex flex-col justify-between min-h-[190px]">
            <div class="flex items-center justify-between gap-4">
              <span class="text-[10px] uppercase tracking-[0.22em] opacity-80">Prévia Real</span>
              <span id="contrastBadge" class="text-[10px] uppercase tracking-[0.16em] px-3 py-1 rounded-full font-medium"></span>
            </div>
            <div class="my-4">
              <p class="font-serif text-3xl sm:text-4xl font-light">Lydie · Coleção Essência</p>
              <p class="text-xs sm:text-sm opacity-90 mt-1 font-light">Ouro, luz e delicadeza em cada detalhe.</p>
            </div>
            <div class="flex items-center justify-between text-[11px] opacity-80 pt-2 border-t border-current/15">
              <span id="contrastPairLabel">Marfim Quente + Oliva Profundo</span>
              <span id="contrastRatioLabel" class="font-mono">Contraste: 12.1:1</span>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- 04. SIMULADOR TIPOGRÁFICO EDITÁVEL -->
  <section id="tipografia" class="py-20 border-b hairline-gold bg-marfimEscuro/40 fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">04 · Tipografia Viva</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Cormorant Garamond &amp; DM Sans</h2>
        </div>
        <p class="text-sm text-textoSuave max-w-md font-light">
          Clique diretamente nos textos abaixo para digitar títulos de coleções ou legendas e testar a hierarquia oficial da marca.
        </p>
      </div>

      <div class="grid lg:grid-cols-12 gap-6">
        <!-- Controles Tipográficos -->
        <div class="lg:col-span-4 bg-white/85 rounded-2xl border hairline-gold p-6 space-y-5 no-print">
          <div>
            <label for="typoSize" class="flex justify-between text-[11px] uppercase tracking-[0.18em] text-verdeOliva mb-2">
              <span>Tamanho do Título</span>
              <span id="typoSizeVal" class="font-mono text-olivaProfundo">48 px</span>
            </label>
            <input id="typoSize" type="range" min="28" max="68" value="48" class="w-full" oninput="updateTypoPreview()" />
          </div>

          <div>
            <label for="typoTrack" class="flex justify-between text-[11px] uppercase tracking-[0.18em] text-verdeOliva mb-2">
              <span>Espaçamento (Subtítulo)</span>
              <span id="typoTrackVal" class="font-mono text-olivaProfundo">0.22em</span>
            </label>
            <input id="typoTrack" type="range" min="5" max="35" value="22" class="w-full" oninput="updateTypoPreview()" />
          </div>

          <div class="space-y-2">
            <span class="text-[11px] uppercase tracking-[0.18em] text-verdeOliva block">Estilo do Título</span>
            <div class="flex gap-2">
              <button onclick="setTypoStyle('normal')" id="ts-normal" class="flex-1 py-2 rounded-xl text-xs bg-olivaProfundo text-marfim">Regular</button>
              <button onclick="setTypoStyle('italic')" id="ts-italic" class="flex-1 py-2 rounded-xl text-xs bg-marfim border hairline-gold text-olivaProfundo">Itálico</button>
            </div>
          </div>

          <div class="pt-3 border-t hairline-gold space-y-2 text-xs text-textoSuave font-light">
            <p><strong class="text-olivaProfundo font-medium">Títulos:</strong> Cormorant Garamond (300/400)</p>
            <p><strong class="text-olivaProfundo font-medium">Apoio &amp; Legendas:</strong> DM Sans (400/500)</p>
          </div>
        </div>

        <!-- Área Editável -->
        <div class="lg:col-span-8 bg-white/90 rounded-2xl border hairline-gold p-8 sm:p-12 flex flex-col justify-center space-y-5 relative">
          <span class="absolute top-4 right-5 text-[10px] uppercase tracking-[0.2em] text-dourado no-print">✎ Clique no texto para editar</span>

          <p id="previewSubtitle" contenteditable="true" spellcheck="false"
             class="font-sans text-xs uppercase text-verdeOliva outline-none focus:bg-marfim/80 rounded px-1 -mx-1"
             style="letter-spacing: 0.22em;">
            COLEÇÃO SOLAR · OURO 18K
          </p>

          <h3 id="previewHeadline" contenteditable="true" spellcheck="false"
              class="font-serif font-light text-olivaProfundo leading-[1.12] outline-none focus:bg-marfim/80 rounded px-1 -mx-1"
              style="font-size: 48px;">
            Joias pensadas para atravessar o tempo com leveza.
          </h3>

          <div class="w-16 h-[1px] bg-dourado/60"></div>

          <p id="previewBody" contenteditable="true" spellcheck="false"
             class="font-sans text-sm sm:text-base text-textoSuave font-light leading-relaxed max-w-2xl outline-none focus:bg-marfim/80 rounded px-1 -mx-1">
            Cada peça Lydie é desenhada com proporções equilibradas, brilho suave e acabamento cuidadoso para iluminar a rotina e os momentos inesquecíveis.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- 05. ELEMENTOS GRÁFICOS & GERADOR DE ESTAMPA -->
  <section id="elementos" class="py-20 border-b hairline-gold fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">05 · Repertório Visual</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Estampa &amp; Moldura Editorial</h2>
        </div>
        <p class="text-sm text-textoSuave max-w-md font-light">
          Personalize a escala da estampa institucional para papel de seda ou edite a frase dentro da moldura dourada.
        </p>
      </div>

      <div class="grid md:grid-cols-2 gap-8">
        <!-- Gerador de Estampa (Pattern) -->
        <div class="bg-white/85 rounded-2xl border hairline-gold p-6 space-y-4">
          <div class="flex items-center justify-between">
            <h3 class="font-serif text-2xl text-olivaProfundo">Estampa Institucional</h3>
            <div class="flex gap-1.5 no-print">
              <button onclick="setPatternTheme('olivaProfundo')" class="w-6 h-6 rounded-full bg-[#2F3526] border-2 border-dourado" title="Oliva Profundo"></button>
              <button onclick="setPatternTheme('marfim')" class="w-6 h-6 rounded-full bg-[#F8F5F0] border border-black/20" title="Marfim Quente"></button>
              <button onclick="setPatternTheme('rosaBlush')" class="w-6 h-6 rounded-full bg-[#E8C6C8] border border-black/15" title="Rosa Blush"></button>
            </div>
          </div>

          <div id="patternPreview" class="h-64 rounded-xl border hairline-gold overflow-hidden transition-colors duration-300 relative" style="background-color:#2F3526;">
            <!-- Pattern SVG em background -->
          </div>

          <div class="flex items-center gap-4 pt-1 no-print">
            <span class="text-[11px] uppercase tracking-[0.16em] text-textoSuave shrink-0">Densidade</span>
            <input id="patternScale" type="range" min="54" max="120" value="84" class="w-full" oninput="renderPattern()" />
            <span id="patternScaleLabel" class="text-xs font-mono text-olivaProfundo shrink-0">84px</span>
          </div>
        </div>

        <!-- Moldura Editorial Interativa -->
        <div class="bg-white/85 rounded-2xl border hairline-gold p-6 space-y-4 flex flex-col justify-between">
          <div class="flex items-center justify-between">
            <h3 class="font-serif text-2xl text-olivaProfundo">Moldura Editorial</h3>
            <span class="text-[10px] uppercase tracking-[0.18em] text-dourado">Editável</span>
          </div>

          <div class="h-64 rounded-xl bg-marfim border hairline-gold p-5 flex items-center justify-center relative">
            <div class="w-full h-full border border-dourado/75 rounded-lg relative flex flex-col items-center justify-center px-6 text-center">
              <!-- Lótus no topo da moldura -->
              <div class="absolute -top-3.5 bg-marfim px-3">
                <svg width="34" height="24" viewBox="0 0 120 82" fill="none" stroke="#B8962E" stroke-width="2.5">
                  <path d="M60 10C60 10 73 27 73 45C73 56 67.5 64 60 68C52.5 64 47 56 47 45C47 27 60 10 60 10Z"/>
                  <path d="M60 68C48 63 34 50 28 31C41 32 52 42 56 56"/>
                  <path d="M60 68C72 63 86 50 92 31C79 32 68 42 64 56"/>
                </svg>
              </div>
              <!-- Estrelas nos 4 cantos -->
              <span class="absolute top-2 left-2.5 text-dourado text-[10px]">✦</span>
              <span class="absolute top-2 right-2.5 text-dourado text-[10px]">✦</span>
              <span class="absolute bottom-2 left-2.5 text-dourado text-[10px]">✦</span>
              <span class="absolute bottom-2 right-2.5 text-dourado text-[10px]">✦</span>

              <p contenteditable="true" spellcheck="false" class="font-serif italic text-2xl sm:text-3xl text-olivaProfundo leading-snug outline-none focus:bg-white/70 rounded px-2">
                Ouro, luz e delicadeza em cada detalhe.
              </p>
              <span class="mt-3 text-[9px] uppercase tracking-[0.28em] text-verdeOliva">LYDIE JOIAS</span>
            </div>
          </div>

          <p class="text-xs text-textoSuave font-light">
            Ideal para frases de marca, avisos no Instagram, cartões de presente e certificados de garantia.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- 06. SIMULADOR DE APLICAÇÕES REAIS -->
  <section id="aplicacoes" class="py-20 border-b hairline-gold bg-marfimEscuro/40 fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">06 · Aplicações</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Embalagem, Papelaria &amp; Digital</h2>
        </div>

        <!-- Abas Interativas -->
        <div class="flex flex-wrap gap-2 bg-white/85 p-1.5 rounded-full border hairline-gold self-start no-print">
          <button onclick="setAppTab('caixa')" id="tab-caixa" class="app-tab-btn px-4 py-2 rounded-full text-xs bg-olivaProfundo text-marfim transition-all">Caixa Rígida</button>
          <button onclick="setAppTab('papelaria')" id="tab-papelaria" class="app-tab-btn px-4 py-2 rounded-full text-xs text-textoSuave hover:text-olivaProfundo transition-all">Cartão &amp; Tag</button>
          <button onclick="setAppTab('instagram')" id="tab-instagram" class="app-tab-btn px-4 py-2 rounded-full text-xs text-textoSuave hover:text-olivaProfundo transition-all">Instagram</button>
        </div>
      </div>

      <!-- Painel 1: Caixa Rígida -->
      <div id="panel-caixa" class="app-panel grid md:grid-cols-12 gap-8 items-center bg-white/85 rounded-2xl border hairline-gold p-8 sm:p-10">
        <div class="md:col-span-6 flex justify-center">
          <div class="foil-card texture-olive-box w-64 h-64 sm:w-72 sm:h-72 rounded-xl shadow-[0_28px_50px_-14px_rgba(47,53,38,0.6)] border border-dourado/40 flex items-center justify-center relative" onmousemove="updateFoil(event, this)">
            <div class="absolute inset-x-0 bottom-5 h-[1px] bg-black/40"></div>
            <div class="absolute inset-3 rounded-lg border border-dourado/20 pointer-events-none"></div>
            <svg viewBox="0 0 220 140" class="w-44 relative z-10" fill="none">
              <g stroke="#D4B75A" stroke-width="1.4" stroke-linecap="round" stroke-linejoin="round">
                <path d="M110 14C110 14 120 27 120 39C120 47 115.5 53 110 56C104.5 53 100 47 100 39C100 27 110 14 110 14Z"/>
                <path d="M110 56C101 52 90 43 86 29C96 30 104 37 107 47"/>
                <path d="M110 56C119 52 130 43 134 29C124 30 116 37 113 47"/>
                <path d="M110 56C98 56 84 51 77 40C86 39 95 43 103 50"/>
                <path d="M110 56C122 56 136 51 143 40C134 39 125 43 117 50"/>
              </g>
              <text x="110" y="114" text-anchor="middle" fill="#D4B75A" font-family="'Cormorant Garamond', serif" font-size="56" letter-spacing="2.5">Lydıe</text>
              <path d="M141.5 72 L143 76.5 L147.5 78 L143 79.5 L141.5 84 L140 79.5 L135.5 78 L140 76.5 Z" fill="#D4B75A"/>
            </svg>
          </div>
        </div>
        <div class="md:col-span-6 space-y-4">
          <span class="text-[10px] uppercase tracking-[0.22em] text-dourado">Especificação de Produção</span>
          <h3 class="font-serif text-3xl text-olivaProfundo">Caixa Rígida em Hot Stamping</h3>
          <p class="text-sm text-textoSuave font-light leading-relaxed">
            Passe o cursor sobre a caixa ao lado para visualizar o reflexo do acabamento metálico. A combinação de papel fosco em <strong>Oliva Profundo (#2F3526)</strong> com gravação em <strong>Dourado Lydie (#B8962E)</strong> transmite valor imediato ao abrir o pedido.
          </p>
          <ul class="space-y-2 text-xs text-textoSuave">
            <li><span class="text-dourado mr-2">✦</span>Papel colorido na massa fosco 120g sobre papelão rígido</li>
            <li><span class="text-dourado mr-2">✦</span>Hot stamping dourado acetinado centralizado na tampa</li>
            <li><span class="text-dourado mr-2">✦</span>Berço interno em veludo Marfim Quente ou Rosa Blush</li>
          </ul>
        </div>
      </div>

      <!-- Painel 2: Papelaria (Cartão + Tag) -->
      <div id="panel-papelaria" class="app-panel hidden grid md:grid-cols-12 gap-8 items-center bg-white/85 rounded-2xl border hairline-gold p-8 sm:p-10">
        <div class="md:col-span-7 flex flex-wrap items-center justify-center gap-6 bg-rosaBlush/45 rounded-2xl p-8 border hairline-gold">
          <!-- Cartão de Agradecimento -->
          <div class="texture-cotton w-52 sm:w-56 p-6 rounded-md shadow-xl border border-dourado/30 text-center space-y-4">
            <svg viewBox="0 0 220 135" class="w-32 mx-auto" fill="none">
              <g stroke="#B8962E" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">
                <path d="M110 12C110 12 120 25 120 37C120 45 115.5 51 110 54C104.5 51 100 45 100 37C100 25 110 12 110 12Z"/>
                <path d="M110 54C101 50 90 41 86 27C96 28 104 35 107 45"/>
                <path d="M110 54C119 50 130 41 134 27C124 28 116 35 113 45"/>
              </g>
              <text x="110" y="110" text-anchor="middle" fill="#2F3526" font-family="'Cormorant Garamond', serif" font-size="54" letter-spacing="2">Lydıe</text>
              <path d="M140.5 68 L142 72.5 L146.5 74 L142 75.5 L140.5 80 L139 75.5 L134.5 74 L139 72.5 Z" fill="#B8962E"/>
            </svg>
            <p id="cardQuotePreview" class="font-serif italic text-base text-olivaProfundo leading-snug">
              Ouro, luz e delicadeza em cada detalhe.
            </p>
          </div>

          <!-- Tag Circular Monograma -->
          <div class="texture-cotton w-32 h-32 rounded-full shadow-lg border border-dourado/35 flex flex-col items-center justify-center relative p-3">
            <span class="w-2.5 h-2.5 rounded-full bg-rosaBlush/70 border border-dourado/50 absolute top-2.5"></span>
            <div class="w-full h-full rounded-full border border-dourado/60 flex flex-col items-center justify-center pt-2">
              <svg width="26" height="18" viewBox="0 0 120 82" fill="none" stroke="#B8962E" stroke-width="3">
                <path d="M60 10C60 10 73 27 73 45C73 56 67.5 64 60 68C52.5 64 47 56 47 45C47 27 60 10 60 10Z"/>
                <path d="M60 68C48 63 34 50 28 31C41 32 52 42 56 56"/>
                <path d="M60 68C72 63 86 50 92 31C79 32 68 42 64 56"/>
              </svg>
              <span class="font-serif text-3xl text-olivaProfundo leading-none mt-0.5">L</span>
            </div>
          </div>
        </div>

        <div class="md:col-span-5 space-y-4">
          <span class="text-[10px] uppercase tracking-[0.22em] text-dourado">Personalize a Frase do Cartão</span>
          <h3 class="font-serif text-3xl text-olivaProfundo">Papel Algodão &amp; Tag Circular</h3>
          <input type="text" value="Ouro, luz e delicadeza em cada detalhe."
                 oninput="document.getElementById('cardQuotePreview').textContent = this.value || 'Ouro, luz e delicadeza em cada detalhe.'"
                 class="w-full px-4 py-2.5 rounded-xl bg-marfim border hairline-gold text-sm text-olivaProfundo focus:outline-none focus:border-dourado no-print" />
          <p class="text-xs text-textoSuave font-light leading-relaxed">
            Impresso em papel algodão 300g Marfim Quente. A tag circular utiliza o Monograma “L” para manter leitura perfeita mesmo em brincos pequenos.
          </p>
        </div>
      </div>

      <!-- Painel 3: Instagram -->
      <div id="panel-instagram" class="app-panel hidden grid md:grid-cols-12 gap-8 items-center bg-white/85 rounded-2xl border hairline-gold p-8 sm:p-10">
        <div class="md:col-span-6 flex justify-center">
          <div class="bg-white rounded-3xl shadow-xl border border-black/10 p-5 w-full max-w-[290px]">
            <div class="flex items-center justify-between text-xs font-medium text-olivaProfundo mb-4">
              <span>lydie.joias</span>
              <span class="text-textoSuave">•••</span>
            </div>
            <div class="flex items-center gap-3.5 mb-4">
              <div class="w-16 h-16 rounded-full texture-olive-box border-2 border-dourado flex flex-col items-center justify-center shrink-0">
                <svg width="20" height="14" viewBox="0 0 120 82" fill="none" stroke="#D4B75A" stroke-width="3.5">
                  <path d="M60 10C60 10 73 27 73 45C73 56 67.5 64 60 68C52.5 64 47 56 47 45C47 27 60 10 60 10Z"/>
                  <path d="M60 68C48 63 34 50 28 31C41 32 52 42 56 56"/>
                  <path d="M60 68C72 63 86 50 92 31C79 32 68 42 64 56"/>
                </svg>
                <span class="font-serif text-xl text-marfim leading-none">L</span>
              </div>
              <div>
                <p class="font-serif text-base font-medium text-olivaProfundo">Lydie</p>
                <p id="instaBioPreview" class="text-[10.5px] text-textoSuave leading-snug">Ouro, luz e delicadeza em cada detalhe. ✦ Joias autorais e atemporais.</p>
              </div>
            </div>
            <div class="flex justify-between gap-2 py-2.5 border-y border-black/5 mb-3 text-[9px] text-textoSuave text-center">
              <div><div class="w-10 h-10 rounded-full bg-olivaProfundo border border-dourado/60 mx-auto mb-1 flex items-center justify-center text-dourado text-xs">✦</div>Coleções</div>
              <div><div class="w-10 h-10 rounded-full bg-marfim border border-dourado/60 mx-auto mb-1 flex items-center justify-center text-dourado text-xs">✧</div>Cuidados</div>
              <div><div class="w-10 h-10 rounded-full bg-rosaBlush/70 border border-dourado/60 mx-auto mb-1 flex items-center justify-center text-olivaProfundo text-xs">L</div>A Marca</div>
              <div><div class="w-10 h-10 rounded-full bg-verdeOliva/85 border border-dourado/60 mx-auto mb-1 flex items-center justify-center text-marfim text-xs">✦</div>Envios</div>
            </div>
            <div class="grid grid-cols-3 gap-1.5">
              <div class="aspect-square rounded bg-marfim border hairline-gold flex items-center justify-center font-serif italic text-[10px] text-olivaProfundo">Luz</div>
              <div class="aspect-square rounded bg-olivaProfundo flex items-center justify-center font-serif text-xs text-douradoClaro">Lydie</div>
              <div class="aspect-square rounded bg-rosaBlush/60 flex items-center justify-center font-serif italic text-[10px] text-olivaProfundo">Ouro</div>
              <div class="aspect-square rounded bg-verdeOliva/25"></div>
              <div class="aspect-square rounded bg-marfimEscuro border hairline-gold flex items-center justify-center text-[8px] uppercase tracking-widest text-olivaProfundo">Essência</div>
              <div class="aspect-square rounded bg-olivaProfundo/85 flex items-center justify-center text-dourado text-xs">✦</div>
            </div>
          </div>
        </div>
        <div class="md:col-span-6 space-y-4">
          <span class="text-[10px] uppercase tracking-[0.22em] text-dourado">Prévia de Bio Editável</span>
          <h3 class="font-serif text-3xl text-olivaProfundo">Presença Editorial no Instagram</h3>
          <textarea rows="2"
                    oninput="document.getElementById('instaBioPreview').textContent = this.value"
                    class="w-full px-4 py-2.5 rounded-xl bg-marfim border hairline-gold text-sm text-olivaProfundo focus:outline-none focus:border-dourado no-print">Ouro, luz e delicadeza em cada detalhe. ✦ Joias autorais e atemporais.</textarea>
          <p class="text-xs text-textoSuave font-light leading-relaxed">
            Use o <strong>Monograma Circular</strong> na foto de perfil, capas de destaque seguindo as cores oficiais e um feed que alterne fotos macro das joias em travertino/linho com respiro tipográfico.
          </p>
        </div>
      </div>
    </div>
  </section>

  <!-- 07. CHECKLIST INTERATIVO DE CONSISTÊNCIA -->
  <section id="checklist" class="py-20 fade-up">
    <div class="max-w-6xl mx-auto px-4 sm:px-6">
      <div class="flex flex-col md:flex-row md:items-end justify-between gap-4 mb-10">
        <div>
          <span class="text-[11px] uppercase tracking-[0.25em] text-dourado">07 · Controle de Qualidade</span>
          <h2 class="font-serif text-4xl font-light text-olivaProfundo mt-1.5">Checklist Antes de Publicar ou Imprimir</h2>
        </div>
        <div class="flex items-center gap-3 bg-white/85 px-4 py-2.5 rounded-full border hairline-gold">
          <span class="text-[11px] uppercase tracking-[0.16em] text-textoSuave">Aderência:</span>
          <span id="scoreText" class="font-mono text-sm font-medium text-olivaProfundo">0 / 6</span>
        </div>
      </div>

      <!-- Barra de Progresso -->
      <div class="h-2 w-full rounded-full bg-marfimEscuro overflow-hidden mb-8 border hairline-gold">
        <div id="scoreBar" class="h-full bg-dourado transition-all duration-300" style="width: 0%;"></div>
      </div>

      <div id="checklistItems" class="grid md:grid-cols-2 gap-4">
        <!-- Renderizado via JS -->
      </div>
    </div>
  </section>

  <!-- Rodapé -->
  <footer class="bg-olivaProfundo text-marfim/80 py-12 border-t border-dourado/30">
    <div class="max-w-6xl mx-auto px-4 sm:px-6 flex flex-col sm:flex-row items-center justify-between gap-4 text-xs">
      <div class="flex items-center gap-3">
        <span class="font-serif text-2xl text-marfim">Lydie</span>
        <span class="text-dourado">✦</span>
        <span class="uppercase tracking-[0.2em] text-[10px] text-marfim/70">Manual da Marca Interativo</span>
      </div>
      <p class="font-serif italic text-sm text-douradoClaro">“Ouro, luz e delicadeza em cada detalhe.”</p>
    </div>
  </footer>

  <!-- LÓGICA INTERATIVA -->
  <script>
    // =========================================================================
    // DADOS OFICIAIS DA PALETA LYDIE
    // =========================================================================
    const PALETTE = [
      { id: 'marfim', name: 'Marfim Quente', hex: '#F8F5F0', rgb: '248, 245, 240', cmyk: '2, 3, 6, 0', pct: '60%', role: 'Base e respiro visual' },
      { id: 'olivaProfundo', name: 'Oliva Profundo', hex: '#2F3526', rgb: '47, 53, 38', cmyk: '66, 48, 74, 58', pct: '20%', role: 'Textos e caixas rígidas' },
      { id: 'dourado', name: 'Dourado Lydie', hex: '#B8962E', rgb: '184, 150, 46', cmyk: '25, 34, 92, 8', pct: '10%', role: 'Lótus, estrela e hot stamping' },
      { id: 'verdeOliva', name: 'Verde Oliva', hex: '#666D49', rgb: '102, 109, 73', cmyk: '56, 41, 75, 22', pct: '5%', role: 'Apoio botânico e subtítulos' },
      { id: 'rosaBlush', name: 'Rosa Blush', hex: '#E8C6C8', rgb: '232, 198, 200', cmyk: '6, 23, 14, 0', pct: '5%', role: 'Sedas, forros e campanhas' }
    ];

    const CHECKLIST = [
      'O fundo respeita a paleta oficial (Marfim Quente, Oliva Profundo, Verde Oliva ou Rosa Blush)?',
      'A área de respiro (altura da letra “d”) ao redor do logotipo foi preservada?',
      'Para tamanhos abaixo de 2,5 cm ou 80 px, foi usado o Monograma “L” ou a Flor isolada?',
      'Os títulos usam Cormorant Garamond e os textos corridos usam DM Sans?',
      'A foto ou layout tem luz natural suave e amplo espaço negativo sem poluição visual?',
      'O logotipo está livre de sombras, contornos artificiais ou distorções de proporção?'
    ];

    // Estado do Estúdio de Logotipos
    let currentVariant = 'vertical';
    let currentBg = 'marfim';
    let currentScale = 220;
    let showSafeZone = false;

    // Estado do Verificador de Contraste
    let contrastBg = PALETTE[0];
    let contrastFg = PALETTE[1];

    // Estado da Estampa
    let patternTheme = 'olivaProfundo';

    // =========================================================================
    // UTILITÁRIOS: TOAST & CÓPIA SEGURA (compatível com iFrame)
    // =========================================================================
    let toastTimer;
    function showToast(message) {
      const toast = document.getElementById('toast');
      toast.textContent = message;
      toast.classList.remove('opacity-0', 'translate-y-2');
      toast.classList.add('opacity-100', 'translate-y-0');
      clearTimeout(toastTimer);
      toastTimer = setTimeout(() => {
        toast.classList.add('opacity-0', 'translate-y-2');
        toast.classList.remove('opacity-100', 'translate-y-0');
      }, 2000);
    }

    function copyText(text, label) {
      try {
        const ta = document.createElement('textarea');
        ta.value = text;
        ta.style.position = 'fixed';
        ta.style.opacity = '0';
        document.body.appendChild(ta);
        ta.focus();
        ta.select();
        document.execCommand('copy');
        document.body.removeChild(ta);
        showToast(`${label || text} copiado`);
      } catch (e) {
        showToast('Não foi possível copiar automaticamente');
      }
    }

    function toggleMobileMenu() {
      document.getElementById('mobileMenu').classList.toggle('hidden');
    }

    function updateFoil(e, el) {
      const rect = el.getBoundingClientRect();
      const x = ((e.clientX - rect.left) / rect.width) * 100;
      const y = ((e.clientY - rect.top) / rect.height) * 100;
      el.style.setProperty('--mx', x + '%');
      el.style.setProperty('--my', y + '%');
    }

    // =========================================================================
    // ESTÚDIO DE LOGOTIPOS (SVG DINÂMICO)
    // =========================================================================
    function getLogoColors(bgKey) {
      const map = {
        marfim: { bg: '#F8F5F0', text: '#2F3526', lotus: '#B8962E', star: '#B8962E', label: 'Marfim Quente (#F8F5F0)' },
        olivaProfundo: { bg: '#2F3526', text: '#B8962E', lotus: '#B8962E', star: '#B8962E', label: 'Oliva Profundo (#2F3526)' },
        verdeOliva: { bg: '#666D49', text: '#F8F5F0', lotus: '#F8F5F0', star: '#F8F5F0', label: 'Verde Oliva (#666D49)' },
        rosaBlush: { bg: '#E8C6C8', text: '#2F3526', lotus: '#666D49', star: '#B8962E', label: 'Rosa Blush (#E8C6C8)' }
      };
      return map[bgKey] || map.marfim;
    }

    function buildLogoSVG(variant, colors) {
      const lotusPaths = `
        <path d="M130 16C130 16 142 32 142 47C142 56 137 63 130 67C123 63 118 56 118 47C118 32 130 16 130 16Z"/>
        <path d="M130 67C119 63 106 51 100 34C112 35 122 44 126 57"/>
        <path d="M130 67C141 63 154 51 160 34C148 35 138 44 134 57"/>
        <path d="M130 67C115 67 98 61 89 48C101 47 112 52 121 60"/>
        <path d="M130 67C145 67 162 61 171 48C159 47 148 52 139 60"/>
        <path d="M130 67C126 71 124 75 130 79C136 75 134 71 130 67Z"/>
        <path d="M130 67C120 70 112 72 106 70C111 66 119 65 127 67"/>
        <path d="M130 67C140 70 148 72 154 70C149 66 141 65 133 67"/>
      `;

      if (variant === 'vertical') {
        return `<svg id="activeLogoSvg" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 260 175" width="${currentScale}" fill="none">
          <g stroke="${colors.lotus}" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">${lotusPaths}</g>
          <text x="130" y="148" text-anchor="middle" fill="${colors.text}" font-family="'Cormorant Garamond', Georgia, serif" font-size="72" font-weight="400" letter-spacing="2.5">Lydıe</text>
          <path d="M170.5 92 L172.3 97.7 L178 99.5 L172.3 101.3 L170.5 107 L168.7 101.3 L163 99.5 L168.7 97.7 Z" fill="${colors.star}"/>
        </svg>`;
      }

      if (variant === 'monogram') {
        return `<svg id="activeLogoSvg" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 200 200" width="${currentScale}" fill="none">
          <circle cx="100" cy="100" r="88" stroke="${colors.lotus}" stroke-width="1.3"/>
          <path d="M100 28 L101.5 32.5 L106 34 L101.5 35.5 L100 40 L98.5 35.5 L94 34 L98.5 32.5 Z" fill="${colors.star}"/>
          <g transform="translate(22, 34) scale(0.6)" stroke="${colors.lotus}" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">${lotusPaths}</g>
          <text x="100" y="152" text-anchor="middle" fill="${colors.text}" font-family="'Cormorant Garamond', Georgia, serif" font-size="74" font-weight="400">L</text>
        </svg>`;
      }

      if (variant === 'horizontal') {
        return `<svg id="activeLogoSvg" xmlns="http://www.w3.org/2000/svg" viewBox="0 0 320 105" width="${Math.round(currentScale * 1.2)}" fill="none">
          <g transform="translate(-40, 12) scale(0.85)" stroke="${colors.lotus}" stroke-width="1.7" stroke-linecap="round" stroke-linejoin="round">${lotusPaths}</g>
          <text x="128" y="72" fill="${colors.text}" font-family="'Cormorant Garamond', Georgia, serif" font-size="64" font-weight="400" letter-spacing="2">Lydıe</text>
          <path d="M245.5 22 L247 26.8 L252 28.5 L247 30.2 L245.5 35 L244 30.2 L239 28.5 L244 26.8 Z" fill="${colors.star}"/>
        </svg>`;
      }

      // Símbolo isolado
      return `<svg id="activeLogoSvg" xmlns="http://www.w3.org/2000/svg" viewBox="75 0 110 95" width="${Math.round(currentScale * 0.85)}" fill="none">
        <path d="M130 2 L131.6 6.8 L136.5 8.5 L131.6 10.2 L130 15 L128.4 10.2 L123.5 8.5 L128.4 6.8 Z" fill="${colors.star}"/>
        <g transform="translate(0, 8)" stroke="${colors.lotus}" stroke-width="1.5" stroke-linecap="round" stroke-linejoin="round">${lotusPaths}</g>
      </svg>`;
    }

    function renderLogoStudio() {
      const colors = getLogoColors(currentBg);
      const stage = document.getElementById('logoStage');
      const container = document.getElementById('logoContainer');
      const badge = document.getElementById('stageBadge');
      const warning = document.getElementById('scaleWarning');

      stage.style.backgroundColor = colors.bg;
      container.innerHTML = buildLogoSVG(currentVariant, colors);
      container.classList.toggle('safe-zone-box', showSafeZone);

      const names = { vertical: 'Principal Vertical', monogram: 'Monograma “L”', horizontal: 'Assinatura Horizontal', symbol: 'Símbolo Lótus' };
      badge.textContent = `${names[currentVariant]} · ${colors.label}`;

      // Aviso de redução mínima para o logo completo
      const isFullLogo = (currentVariant === 'vertical' || currentVariant === 'horizontal');
      warning.classList.toggle('hidden', !(isFullLogo && currentScale < 80));
    }

    function setLogoVariant(v) {
      currentVariant = v;
      document.querySelectorAll('.logo-var-btn').forEach(btn => {
        btn.classList.remove('bg-olivaProfundo', 'text-marfim');
        btn.classList.add('bg-marfim', 'text-olivaProfundo', 'border', 'hairline-gold');
      });
      const active = document.getElementById('var-' + v);
      active.classList.add('bg-olivaProfundo', 'text-marfim');
      active.classList.remove('bg-marfim', 'text-olivaProfundo', 'border', 'hairline-gold');
      renderLogoStudio();
    }

    function setLogoBg(bg) {
      currentBg = bg;
      document.querySelectorAll('.logo-bg-btn').forEach(btn => {
        btn.classList.remove('border-2', 'border-dourado');
        btn.classList.add('border', 'border-black/10');
      });
      const active = document.getElementById('bg-' + bg);
      active.classList.add('border-2', 'border-dourado');
      active.classList.remove('border', 'border-black/10');
      renderLogoStudio();
    }

    function updateLogoScale(val) {
      currentScale = parseInt(val, 10);
      document.getElementById('logoScaleValue').textContent = `${currentScale} px`;
      renderLogoStudio();
    }

    function toggleSafeZone() {
      showSafeZone = document.getElementById('safeZoneToggle').checked;
      renderLogoStudio();
    }

    function downloadCurrentSVG() {
      const svgEl = document.getElementById('activeLogoSvg');
      if (!svgEl) return;
      const serializer = new XMLSerializer();
      const source = '<?xml version="1.0" standalone="no"?>\n' + serializer.serializeToString(svgEl);
      const blob = new Blob([source], { type: 'image/svg+xml;charset=utf-8' });
      const url = URL.createObjectURL(blob);
      const a = document.createElement('a');
      a.href = url;
      a.download = `lydie-logo-${currentVariant}-${currentBg}.svg`;
      document.body.appendChild(a);
      a.click();
      document.body.removeChild(a);
      URL.revokeObjectURL(url);
      showToast('SVG baixado com sucesso');
    }

    // =========================================================================
    // PALETA & VERIFICADOR DE CONTRASTE (WCAG)
    // =========================================================================
    function hexToLuminance(hex) {
      const rgb = hex.replace('#', '').match(/.{2}/g).map(x => {
        const c = parseInt(x, 16) / 255;
        return c <= 0.03928 ? c / 12.92 : Math.pow((c + 0.055) / 1.055, 2.4);
      });
      return 0.2126 * rgb[0] + 0.7152 * rgb[1] + 0.0722 * rgb[2];
    }

    function getContrastRatio(hex1, hex2) {
      const l1 = hexToLuminance(hex1);
      const l2 = hexToLuminance(hex2);
      return (Math.max(l1, l2) + 0.05) / (Math.min(l1, l2) + 0.05);
    }

    function renderPaletteSection() {
      const grid = document.getElementById('swatchGrid');
      grid.innerHTML = PALETTE.map(c => `
        <div class="bg-white/85 rounded-2xl border hairline-gold overflow-hidden flex flex-col justify-between hover:-translate-y-1 transition-transform shadow-sm">
          <button onclick="copyText('${c.hex}', '${c.name} (${c.hex})')" class="h-28 w-full relative group text-left p-3 flex items-end" style="background-color:${c.hex};">
            <span class="text-[10px] uppercase tracking-[0.16em] px-2.5 py-1 rounded-full bg-white/90 text-olivaProfundo opacity-0 group-hover:opacity-100 transition-opacity shadow-sm">
              Copiar HEX
            </span>
          </button>
          <div class="p-4 space-y-1.5">
            <div class="flex items-center justify-between gap-2">
              <h3 class="font-serif text-lg text-olivaProfundo leading-tight">${c.name}</h3>
              <span class="text-[10px] font-mono text-dourado">${c.pct}</span>
            </div>
            <p class="text-xs font-mono text-olivaProfundo cursor-pointer hover:text-dourado" onclick="copyText('${c.hex}', 'HEX ${c.hex}')">${c.hex}</p>
            <p class="text-[10px] text-textoSuave">RGB ${c.rgb}</p>
            <p class="text-[10px] text-textoSuave/80 pt-1 border-t hairline-gold">${c.role}</p>
          </div>
        </div>
      `).join('');

      renderContrastPickers();
      updateContrastPreview();
    }

    function renderContrastPickers() {
      const bgWrap = document.getElementById('contrastBgPicker');
      const fgWrap = document.getElementById('contrastFgPicker');

      bgWrap.innerHTML = PALETTE.map(c => `
        <button onclick="selectContrastBg('${c.id}')" title="${c.name}"
                class="w-8 h-8 rounded-full transition-transform hover:scale-110 ${contrastBg.id === c.id ? 'ring-2 ring-dourado ring-offset-2' : 'border border-black/15'}"
                style="background-color:${c.hex};"></button>
      `).join('');

      fgWrap.innerHTML = PALETTE.map(c => `
        <button onclick="selectContrastFg('${c.id}')" title="${c.name}"
                class="w-8 h-8 rounded-full transition-transform hover:scale-110 ${contrastFg.id === c.id ? 'ring-2 ring-dourado ring-offset-2' : 'border border-black/15'}"
                style="background-color:${c.hex};"></button>
      `).join('');
    }

    function selectContrastBg(id) {
      contrastBg = PALETTE.find(c => c.id === id);
      renderContrastPickers();
      updateContrastPreview();
    }

    function selectContrastFg(id) {
      contrastFg = PALETTE.find(c => c.id === id);
      renderContrastPickers();
      updateContrastPreview();
    }

    function updateContrastPreview() {
      const box = document.getElementById('contrastPreview');
      const badge = document.getElementById('contrastBadge');
      const pairLabel = document.getElementById('contrastPairLabel');
      const ratioLabel = document.getElementById('contrastRatioLabel');

      const ratio = getContrastRatio(contrastBg.hex, contrastFg.hex);
      box.style.backgroundColor = contrastBg.hex;
      box.style.color = contrastFg.hex;

      pairLabel.textContent = `${contrastBg.name} + ${contrastFg.name}`;
      ratioLabel.textContent = `Contraste: ${ratio.toFixed(1)}:1`;

      if (ratio >= 4.5) {
        badge.textContent = '✓ Excelente Leitura (Aprovado)';
        badge.className = 'text-[10px] uppercase tracking-[0.14em] px-3 py-1 rounded-full font-medium bg-emerald-900/90 text-white';
      } else if (ratio >= 2.6) {
        badge.textContent = '✦ Ideal para Títulos Grandes / Hot Stamping';
        badge.className = 'text-[10px] uppercase tracking-[0.14em] px-3 py-1 rounded-full font-medium bg-amber-800/90 text-white';
      } else {
        badge.textContent = '✕ Baixo Contraste — Evitar em Textos';
        badge.className = 'text-[10px] uppercase tracking-[0.14em] px-3 py-1 rounded-full font-medium bg-rose-900/90 text-white';
      }
    }

    // =========================================================================
    // SIMULADOR TIPOGRÁFICO
    // =========================================================================
    function updateTypoPreview() {
      const size = document.getElementById('typoSize').value;
      const track = (document.getElementById('typoTrack').value / 100).toFixed(2);
      document.getElementById('typoSizeVal').textContent = `${size} px`;
      document.getElementById('typoTrackVal').textContent = `${track}em`;
      document.getElementById('previewHeadline').style.fontSize = `${size}px`;
      document.getElementById('previewSubtitle').style.letterSpacing = `${track}em`;
    }

    function setTypoStyle(style) {
      const hl = document.getElementById('previewHeadline');
      hl.style.fontStyle = style;
      document.getElementById('ts-normal').className = style === 'normal'
        ? 'flex-1 py-2 rounded-xl text-xs bg-olivaProfundo text-marfim'
        : 'flex-1 py-2 rounded-xl text-xs bg-marfim border hairline-gold text-olivaProfundo';
      document.getElementById('ts-italic').className = style === 'italic'
        ? 'flex-1 py-2 rounded-xl text-xs bg-olivaProfundo text-marfim'
        : 'flex-1 py-2 rounded-xl text-xs bg-marfim border hairline-gold text-olivaProfundo';
    }

    // =========================================================================
    // GERADOR DE ESTAMPA (PATTERN)
    // =========================================================================
    function setPatternTheme(key) {
      patternTheme = key;
      renderPattern();
    }

    function renderPattern() {
      const scale = document.getElementById('patternScale').value;
      document.getElementById('patternScaleLabel').textContent = `${scale}px`;
      const container = document.getElementById('patternPreview');

      const themes = {
        olivaProfundo: { bg: '#2F3526', stroke: '%23B8962E' },
        marfim: { bg: '#F8F5F0', stroke: '%23B8962E' },
        rosaBlush: { bg: '#E8C6C8', stroke: '%23666D49' }
      };
      const t = themes[patternTheme];

      const tileSvg = `<svg xmlns='http://www.w3.org/2000/svg' width='100' height='100' viewBox='0 0 100 100'>
        <g fill='none' stroke='${t.stroke}' stroke-width='1.1' stroke-linecap='round' stroke-linejoin='round' opacity='0.78'>
          <path d='M50 22C50 22 57 32 57 41C57 47 54 51 50 53C46 51 43 47 43 41C43 32 50 22 50 22Z'/>
          <path d='M50 53C43 50 35 43 32 33C39 34 45 39 48 47'/>
          <path d='M50 53C57 50 65 43 68 33C61 34 55 39 52 47'/>
          <path d='M50 53C41 53 31 50 26 42C33 41 40 44 45 49'/>
          <path d='M50 53C59 53 69 50 74 42C67 41 60 44 55 49'/>
        </g>
        <path d='M50 11 L51.1 14.3 L54.5 15.5 L51.1 16.7 L50 20 L48.9 16.7 L45.5 15.5 L48.9 14.3 Z' fill='${t.stroke}' opacity='0.85'/>
        <path d='M12 78 L12.9 80.6 L15.5 81.5 L12.9 82.4 L12 85 L11.1 82.4 L8.5 81.5 L11.1 80.6 Z' fill='${t.stroke}' opacity='0.55'/>
        <path d='M88 78 L88.9 80.6 L91.5 81.5 L88.9 82.4 L88 85 L87.1 82.4 L84.5 81.5 L87.1 80.6 Z' fill='${t.stroke}' opacity='0.55'/>
      </svg>`;

      container.style.backgroundColor = t.bg;
      container.style.backgroundImage = `url("data:image/svg+xml,${tileSvg.replace(/\n/g, '')}")`;
      container.style.backgroundSize = `${scale}px ${scale}px`;
    }

    // =========================================================================
    // ABAS DE APLICAÇÕES
    // =========================================================================
    function setAppTab(tab) {
      document.querySelectorAll('.app-panel').forEach(p => p.classList.add('hidden'));
      document.getElementById('panel-' + tab).classList.remove('hidden');

      document.querySelectorAll('.app-tab-btn').forEach(btn => {
        btn.classList.remove('bg-olivaProfundo', 'text-marfim');
        btn.classList.add('text-textoSuave');
      });
      const active = document.getElementById('tab-' + tab);
      active.classList.add('bg-olivaProfundo', 'text-marfim');
      active.classList.remove('text-textoSuave');
    }

    // =========================================================================
    // CHECKLIST INTERATIVO
    // =========================================================================
    function renderChecklist() {
      const wrap = document.getElementById('checklistItems');
      wrap.innerHTML = CHECKLIST.map((item, idx) => `
        <label class="flex items-start gap-3.5 bg-white/85 rounded-2xl border hairline-gold p-5 cursor-pointer hover:border-dourado transition-colors">
          <input type="checkbox" class="brand-check mt-0.5 w-4 h-4 accent-olivaProfundo rounded shrink-0" onchange="updateChecklistScore()" />
          <span class="text-sm text-textoSuave font-light leading-relaxed">${item}</span>
        </label>
      `).join('');
      updateChecklistScore();
    }

    function updateChecklistScore() {
      const checks = document.querySelectorAll('.brand-check');
      const done = Array.from(checks).filter(c => c.checked).length;
      const pct = Math.round((done / checks.length) * 100);
      document.getElementById('scoreText').textContent = `${done} / ${checks.length}`;
      document.getElementById('scoreBar').style.width = `${pct}%`;
      if (done === checks.length) {
        showToast('Peça 100% alinhada ao Manual da Lydie ✦');
      }
    }

    // =========================================================================
    // ANIMAÇÃO DE ENTRADA AO ROLAR
    // =========================================================================
    function initScrollReveal() {
      const observer = new IntersectionObserver(entries => {
        entries.forEach(entry => {
          if (entry.isIntersecting) entry.target.classList.add('visible');
        });
      }, { threshold: 0.08 });
      document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));
    }

    // Inicialização
    window.addEventListener('DOMContentLoaded', () => {
      renderLogoStudio();
      renderPaletteSection();
      renderPattern();
      renderChecklist();
      initScrollReveal();
    });
  </script>
</body>
</html>
