<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content=" width=device-width, initial-scale=1.0">
    <title>Grably | Delivery Universitario Azul Tecno - ITZ</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts: Inter -->
    <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
    <!-- Lucide Icons -->
    <script src="https://unpkg.com/lucide@latest"></script>
    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        sans: ['Inter', 'sans-serif'],
                    },
                    colors: {
                        tecno: {
                            navy: '#0B2241',      // Azul Marino Institucional
                            blue: '#1B4988',      // Azul Tecno
                            cyan: '#00A8E8',      // Cian Tecnológico
                            cyanHover: '#008CC2',
                            ice: '#F2F6FC',       // Fondo azul hielo muy claro
                            border: '#D6E4F7',
                        }
                    }
                }
            }
        }
    </script>
    <style>
        .no-scrollbar::-webkit-scrollbar {
            display: none;
        }
        .no-scrollbar {
            -ms-overflow-style: none;
            scrollbar-width: none;
        }
        .building-node {
            cursor: pointer;
            transition: all 0.25s cubic-bezier(0.4, 0, 0.2, 1);
        }
        .building-node:hover .b-roof {
            filter: brightness(1.18);
        }
        @keyframes dash-flow {
            to {
                stroke-dashoffset: -24;
            }
        }
        .route-animated {
            stroke-dasharray: 8 4;
            animation: dash-flow 0.7s linear infinite;
        }
        @keyframes radar-pulse {
            0% { transform: scale(0.92); opacity: 0.9; }
            50% { transform: scale(1.15); opacity: 0.45; }
            100% { transform: scale(0.92); opacity: 0.9; }
        }
        .radar-ring {
            transform-box: fill-box;
            transform-origin: center;
            animation: radar-pulse 2s infinite ease-in-out;
        }
        .courier-pin-svg {
            transition: transform 1.2s ease-in-out;
            cursor: pointer;
        }
    </style>
</head>
<body class="bg-tecno-ice text-slate-800 font-sans antialiased selection:bg-tecno-cyan selection:text-white">

    <!-- Notificación Toast Flotante -->
    <div id="toast" class="fixed bottom-5 left-1/2 transform -translate-x-1/2 z-50 hidden transition-all duration-300">
        <div class="bg-tecno-navy text-white px-5 py-3 rounded-full shadow-2xl flex items-center gap-3 text-sm font-semibold border border-tecno-cyan/40">
            <span class="w-2.5 h-2.5 rounded-full bg-tecno-cyan animate-ping"></span>
            <span id="toast-message">Ubicación actualizada</span>
        </div>
    </div>

    <!-- HEADER / BARRA SUPERIOR AZUL TECNO -->
    <header class="sticky top-0 z-40 bg-white/95 backdrop-blur-md border-b border-tecno-border shadow-sm">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
            <div class="flex items-center justify-between h-16 sm:h-20 gap-3">
                
                <!-- Logo Grably Azul Tecno -->
                <div class="flex items-center gap-2.5 shrink-0 cursor-pointer" onclick="resetFilters()">
                    <div class="w-10 h-10 sm:w-11 sm:h-11 rounded-2xl bg-gradient-to-br from-tecno-navy via-tecno-blue to-tecno-cyan flex items-center justify-center text-white font-black text-2xl shadow-lg shadow-tecno-blue/25 border border-tecno-cyan/30">
                        G
                    </div>
                    <div>
                        <div class="flex items-center gap-1.5">
                            <span class="font-black text-xl sm:text-2xl tracking-tight text-tecno-navy">Grably</span>
                            <span class="bg-tecno-blue text-white text-[10px] font-extrabold px-2 py-0.5 rounded-md uppercase tracking-wider">ITZ • TecNM</span>
                        </div>
                        <p class="text-[11px] text-slate-500 hidden sm:block leading-none font-medium">Campus Zacatepec • 9 Edificios / 12 Salones</p>
                    </div>
                </div>

                <!-- Selector Rápido de Edificio (1-9) y Salón (1-12) -->
                <div class="flex-1 max-w-md">
                    <span class="block text-[10px] font-bold uppercase tracking-wider text-tecno-blue mb-0.5 pl-1">Tu punto de entrega en el Tecno:</span>
                    <div class="flex items-center gap-1.5">
                        <div class="relative flex-1">
                            <div class="absolute inset-y-0 left-0 pl-2.5 flex items-center pointer-events-none text-tecno-cyan">
                                <i data-lucide="building-2" class="w-3.5 h-3.5"></i>
                            </div>
                            <select id="header-building-select" onchange="selectBuilding(parseInt(this.value))" class="w-full pl-8 pr-2 py-1.5 bg-tecno-ice hover:bg-blue-100/70 text-tecno-navy text-xs sm:text-sm font-bold rounded-xl border border-tecno-border focus:ring-2 focus:ring-tecno-cyan transition cursor-pointer outline-none">
                                <!-- Opciones Edificio 1 a 9 -->
                            </select>
                        </div>
                        <div class="relative w-28 sm:w-32">
                            <div class="absolute inset-y-0 left-0 pl-2.5 flex items-center pointer-events-none text-tecno-blue">
                                <i data-lucide="door-open" class="w-3.5 h-3.5"></i>
                            </div>
                            <select id="header-classroom-select" onchange="selectClassroom(parseInt(this.value))" class="w-full pl-8 pr-2 py-1.5 bg-tecno-ice hover:bg-blue-100/70 text-tecno-navy text-xs sm:text-sm font-bold rounded-xl border border-tecno-border focus:ring-2 focus:ring-tecno-cyan transition cursor-pointer outline-none">
                                <!-- Opciones Salón 1 a 12 -->
                            </select>
                        </div>
                    </div>
                </div>

                <!-- Barra de Búsqueda (Desktop) -->
                <div class="hidden xl:flex flex-1 max-w-xs relative">
                    <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-400">
                        <i data-lucide="search" class="w-4 h-4"></i>
                    </div>
                    <input type="text" id="search-input-desktop" oninput="handleSearch(this.value)" placeholder="Buscar chilaquiles, frappé, hojas..." class="w-full pl-10 pr-4 py-2 bg-tecno-ice text-sm rounded-full border border-tecno-border focus:bg-white focus:border-tecno-cyan focus:ring-2 focus:ring-tecno-cyan/20 transition outline-none">
                </div>

                <!-- Acciones Derecha -->
                <div class="flex items-center gap-2 shrink-0">
                    <!-- Botón Vender en Grably -->
                    <button onclick="openEntrepreneurModal()" class="flex items-center gap-1.5 px-3 py-2 rounded-xl bg-tecno-ice hover:bg-blue-100 text-tecno-navy border border-tecno-border font-bold text-xs sm:text-sm transition" title="Publicar producto como emprendedor ITZ">
                        <i data-lucide="store" class="w-4 h-4 text-tecno-cyan"></i>
                        <span class="hidden md:inline">Vender en Grably</span>
                    </button>

                    <!-- Botón Pedido Activo -->
                    <button id="active-order-btn" onclick="openTrackingModal()" class="hidden items-center gap-1.5 px-3 py-2 rounded-xl bg-cyan-100 text-tecno-navy border border-tecno-cyan font-bold text-xs sm:text-sm animate-pulse">
                        <span class="w-2 h-2 rounded-full bg-tecno-cyan"></span>
                        <span class="hidden sm:inline">Rastrear</span>
                    </button>

                    <!-- Botón Carrito -->
                    <button onclick="toggleCartDrawer(true)" class="relative flex items-center gap-2 bg-gradient-to-r from-tecno-blue to-tecno-cyan hover:from-tecno-navy hover:to-tecno-blue text-white px-3.5 sm:px-4 py-2 sm:py-2.5 rounded-xl font-bold text-sm shadow-md shadow-tecno-blue/25 transition active:scale-95">
                        <i data-lucide="shopping-bag" class="w-4 h-4 sm:w-5 sm:h-5"></i>
                        <span id="cart-total-header" class="hidden sm:inline">$0</span>
                        <span id="cart-badge" class="bg-white text-tecno-navy text-xs font-black px-1.5 py-0.5 rounded-full min-w-[20px] text-center">0</span>
                    </button>
                </div>
            </div>

            <!-- Barra de Búsqueda (Móvil / Tablet) -->
            <div class="pb-3 xl:hidden">
                <div class="relative">
                    <div class="absolute inset-y-0 left-0 pl-3.5 flex items-center pointer-events-none text-slate-400">
                        <i data-lucide="search" class="w-4 h-4"></i>
                    </div>
                    <input type="text" id="search-input-mobile" oninput="handleSearch(this.value)" placeholder="¿Qué se te antoja hoy en el Tecno? (chilaquiles, burritos, café...)" class="w-full pl-10 pr-4 py-2 bg-tecno-ice text-sm rounded-xl border border-tecno-border focus:bg-white focus:border-tecno-cyan outline-none">
                </div>
            </div>
        </div>
    </header>

    <!-- CONTENIDO PRINCIPAL -->
    <main class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 py-6 space-y-8">

        <!-- SECCIÓN 1: HERO AZUL TECNO & MAPA APPLE MAPS DARK MODE DEL ITZ -->
        <section class="grid grid-cols-1 lg:grid-cols-12 gap-6 items-stretch">
            
            <!-- Columna Izquierda: Panel Azul Tecno + Selector de Salón + Repartidor Asignado -->
            <div class="lg:col-span-5 bg-gradient-to-br from-tecno-navy via-[#102d56] to-tecno-blue text-white rounded-3xl p-6 shadow-xl border border-tecno-blue/40 flex flex-col justify-between relative overflow-hidden">
                <div class="absolute -right-14 -top-14 w-56 h-56 rounded-full bg-tecno-cyan/20 blur-3xl pointer-events-none"></div>
                
                <div class="space-y-3.5 relative z-10">
                    <div class="flex flex-wrap items-center gap-2">
                        <span class="bg-tecno-cyan text-tecno-navy text-[11px] font-black px-3 py-1 rounded-full uppercase tracking-wide shadow-sm">
                            ⚡ Azul Tecno • ITZ
                        </span>
                        <span class="bg-white/10 border border-white/15 text-blue-100 text-[11px] font-semibold px-3 py-1 rounded-full">
                            Envío fijo $5 MXN
                        </span>
                    </div>

                    <h1 class="text-2xl sm:text-3xl font-black tracking-tight leading-tight">
                        Tu comida directo a tu salón del <span class="text-tecno-cyan">Tecno de Zacatepec</span>.
                    </h1>
                    
                    <p class="text-blue-100/90 text-xs sm:text-sm leading-relaxed">
                        Toca cualquiera de los <strong>9 Edificios</strong> en el mapa satelital oscuro y elige tu aula (<strong>Salón 1 al 12</strong>) y repartidor compañero.
                    </p>
                </div>

                <!-- Tarjeta de Punto de Entrega Activo -->
                <div class="mt-5 bg-tecno-navy/60 backdrop-blur-md border border-tecno-cyan/30 rounded-2xl p-4 space-y-3 relative z-10">
                    <div class="flex items-center justify-between">
                        <span class="text-[11px] font-bold uppercase tracking-wider text-tecno-cyan">Destino seleccionado en Campus</span>
                        <span class="text-[11px] bg-emerald-500/20 text-emerald-300 border border-emerald-400/30 px-2 py-0.5 rounded-full font-bold">
                            ⏱️ ~9 min
                        </span>
                    </div>

                    <div class="flex items-center gap-3">
                        <div class="w-12 h-12 rounded-xl bg-gradient-to-br from-tecno-cyan to-tecno-blue text-white flex items-center justify-center font-black text-xl shrink-0 shadow-md border border-white/20">
                            E<span id="card-building-num">1</span>
                        </div>
                        <div class="min-w-0">
                            <h2 id="card-building-title" class="font-extrabold text-base sm:text-lg leading-tight truncate">Edificio 1 • Salón 1</h2>
                            <p id="card-building-zone" class="text-xs text-blue-200 truncate">Zona Norte • Ing. Sistemas y Cómputo</p>
                        </div>
                    </div>

                    <!-- Selector rápido de los 12 salones como botones -->
                    <div class="pt-2.5 border-t border-white/15">
                        <div class="flex items-center justify-between mb-1.5">
                            <span class="text-[10px] font-bold uppercase text-blue-200">Elige tu Salón (1 - 12):</span>
                            <span class="text-[10px] font-semibold text-tecno-cyan">12 aulas por edificio</span>
                        </div>
                        <div id="classroom-pills" class="grid grid-cols-6 gap-1.5">
                            <!-- Generado por JS del 1 al 12 -->
                        </div>
                    </div>
                </div>

                <!-- Repartidor Seleccionado Rápido -->
                <div class="mt-4 bg-white/10 border border-white/15 rounded-2xl p-3 flex items-center justify-between gap-2 relative z-10">
                    <div class="flex items-center gap-2.5 min-w-0">
                        <div id="hero-courier-avatar" class="w-9 h-9 rounded-full bg-tecno-cyan text-tecno-navy font-black text-xs flex items-center justify-center shrink-0">
                            DR
                        </div>
                        <div class="min-w-0">
                            <p class="text-[10px] text-blue-200 uppercase font-bold">Repartidor asignado:</p>
                            <p id="hero-courier-name" class="text-xs font-extrabold text-white truncate">Diego Ramírez • 4.9 ★</p>
                        </div>
                    </div>
                    <a href="#repartidores-section" class="text-[11px] font-bold bg-tecno-cyan/20 hover:bg-tecno-cyan/30 text-tecno-cyan px-2.5 py-1.5 rounded-lg transition shrink-0">
                        Cambiar
                    </a>
                </div>
            </div>

            <!-- Columna Derecha: MAPA INTERACTIVO ESTILO APPLE MAPS DARK MODE (CAPTURA REAL ITZ) -->
            <div class="lg:col-span-7 bg-[#0f1722] rounded-3xl border border-slate-700/80 shadow-2xl p-4 sm:p-5 flex flex-col justify-between text-white">
                <div class="flex flex-wrap items-center justify-between gap-2 mb-3">
                    <div>
                        <h2 class="font-extrabold text-white text-base sm:text-lg flex items-center gap-2">
                            <span class="w-2.5 h-2.5 rounded-full bg-tecno-cyan animate-ping"></span>
                            Mapa en Vivo • Instituto Tecnológico de Zacatepec
                        </h2>
                        <p class="text-xs text-slate-400">Toca un edificio (1 al 9) o un repartidor en ruta • Vista estilo Apple Maps</p>
                    </div>
                    <div class="flex items-center gap-3 text-[11px] font-semibold bg-slate-800/90 px-3 py-1.5 rounded-xl border border-slate-700">
                        <span class="flex items-center gap-1.5 text-slate-300">
                            <span class="w-2.5 h-2.5 rounded-sm bg-[#3b5978] border border-slate-400 inline-block"></span> Edificios 1-9
                        </span>
                        <span class="flex items-center gap-1.5 text-tecno-cyan font-bold">
                            <span class="w-2.5 h-2.5 rounded-full bg-tecno-cyan inline-block"></span> Repartidores
                        </span>
                    </div>
                </div>

                <!-- SVG DEL CAMPUS ITZ REPRODUCIENDO LA GEOMETRÍA REAL DE LA CAPTURA -->
                <div class="relative w-full bg-[#1d4a3a] rounded-2xl border border-slate-700 overflow-hidden select-none shadow-inner">
                    <svg id="itz-campus-map" viewBox="0 0 820 490" class="w-full h-auto block">
                        <defs>
                            <!-- Brillo Cian para Edificio Activo -->
                            <filter id="cyan-glow" x="-30%" y="-30%" width="160%" height="160%">
                                <feGaussianBlur stdDeviation="4" result="blur" />
                                <feComposite in="SourceGraphic" in2="blur" operator="over" />
                            </filter>
                        </defs>

                        <!-- 1. FONDO VERDE BOSQUE OSCURO (#1d4a3a) COMO EN APPLE MAPS -->
                        <rect x="0" y="0" width="820" height="490" fill="#1d4a3a"/>

                        <!-- Áreas verdes interiores / jardines sutiles -->
                        <path d="M 480 280 L 820 260 L 820 490 L 420 490 Z" fill="#194233"/>

                        <!-- 2. MANZANAS DEL CAMPUS EN GRIS PIZARRA AZULADO (#25364a) -->
                        <!-- Bloque Principal Oeste (entre Av. Tecnológico y vialidad interna) -->
                        <path d="M 105 58 L 325 58 L 368 185 L 435 345 L 445 385 L 285 405 L 220 450 L 105 450 Z" 
                              fill="#25364a" stroke="#324861" stroke-width="1.5"/>

                        <!-- Bloque Noreste (Zona Canchas y Edificios Superiores) -->
                        <path d="M 355 58 L 695 58 L 675 190 L 570 215 L 445 210 L 385 150 Z" 
                              fill="#25364a" stroke="#324861" stroke-width="1.5"/>

                        <!-- Bloque Central-Este (Zona Instituto Angloamericano / Zacatepec Institute of Technology) -->
                        <path d="M 445 220 L 575 225 L 555 375 L 460 390 L 435 335 Z" 
                              fill="#25364a" stroke="#324861" stroke-width="1.5"/>

                        <!-- 3. CANCHAS DEPORTIVAS Y ALBERCA (SUPERIOR DERECHA COMO EN LA FOTO) -->
                        <g>
                            <rect x="515" y="75" width="150" height="95" rx="10" fill="#1f5e43" stroke="#2e8560" stroke-width="1.5"/>
                            <!-- Cancha Futbol -->
                            <rect x="528" y="86" width="75" height="48" rx="3" fill="#236b4c" stroke="#6ee7b7" stroke-width="1.2"/>
                            <line x1="565" y1="86" x2="565" y2="134" stroke="#6ee7b7" stroke-width="1"/>
                            <circle cx="565" cy="110" r="8" fill="none" stroke="#6ee7b7" stroke-width="1"/>
                            <!-- Alberca / Cancha 2 -->
                            <rect x="612" y="86" width="42" height="48" rx="3" fill="#1d4ed8" fill-opacity="0.45" stroke="#38bdf8" stroke-width="1.2"/>
                            <text x="590" y="156" text-anchor="middle" fill="#a7f3d0" font-size="9" font-weight="800" letter-spacing="0.8">
                                ZONA DEPORTIVA ITZ
                            </text>
                        </g>

                        <!-- 4. VIALIDADES EN ASFALTO OSCURO (#121820) -->
                        <!-- Calle Superior Transversal (Hacia Centro / Cocina Económica Vero) -->
                        <rect x="0" y="38" width="820" height="18" fill="#121820"/>
                        <text x="34" y="50" fill="#93c5fd" font-size="10" font-weight="700">← Centro</text>
                        
                        <!-- Marcador Cocina Económica "Vero" (Arriba como en la captura) -->
                        <g transform="translate(325, 24)">
                            <circle cx="0" cy="0" r="8" fill="#ea580c" stroke="#ffffff" stroke-width="1.5"/>
                            <text x="0" y="3" text-anchor="middle" fill="#fff" font-size="8">🍴</text>
                            <text x="13" y="3" fill="#fdba74" font-size="9.5" font-weight="700">Cocina Económica "Vero"</text>
                        </g>

                        <!-- AVENIDA TECNOLÓGICO (Vertical Izquierda con doble línea y texto vertical) -->
                        <rect x="78" y="0" width="26" height="490" fill="#121820"/>
                        <line x1="78" y1="0" x2="78" y2="490" stroke="#334155" stroke-width="1.5"/>
                        <line x1="104" y1="0" x2="104" y2="490" stroke="#334155" stroke-width="1.5"/>
                        <text x="91" y="255" text-anchor="middle" fill="#cbd5e1" font-size="10.5" font-weight="800" letter-spacing="2.5" transform="rotate(-90 91 255)">
                            AVENIDA TECNOLÓGICO
                        </text>

                        <!-- Vialidad Interna Norte -> Sur (Con la curva inferior exacta de la captura) -->
                        <path d="M 328 56 L 372 185 L 435 335 L 458 388 Q 465 408 430 412 L 295 405 Q 245 402 225 445 L 104 445" 
                              fill="none" stroke="#121820" stroke-width="14" stroke-linecap="round" stroke-linejoin="round"/>
                        
                        <!-- Calles secundarias internas -->
                        <path d="M 104 195 L 368 195 M 104 285 L 415 285 M 372 185 L 560 218" 
                              fill="none" stroke="#121820" stroke-width="8" stroke-linecap="round"/>

                        <!-- Flechas blancas de sentido único (↓) como en Apple Maps -->
                        <g fill="#e2e8f0" font-size="12" font-weight="900">
                            <text x="385" y="232" transform="rotate(-22 385 232)">↓</text>
                            <text x="415" y="302" transform="rotate(-22 415 302)">↓</text>
                            <text x="444" y="370" transform="rotate(-22 444 370)">↓</text>
                        </g>

                        <!-- 5. PUNTOS DE REFERENCIA DE LA CAPTURA -->
                        <!-- Jardín de Eventos Natiz -->
                        <g transform="translate(215, 178)">
                            <circle cx="0" cy="0" r="6" fill="#ec4899" stroke="#fff" stroke-width="1.5"/>
                            <text x="10" y="3" fill="#f9a8d4" font-size="9" font-weight="700">Jardín de Eventos Natiz</text>
                        </g>

                        <!-- Instituto Angloamericano -->
                        <g transform="translate(215, 266)">
                            <circle cx="0" cy="0" r="6" fill="#92400e" stroke="#fff" stroke-width="1.5"/>
                            <text x="10" y="3" fill="#fde68a" font-size="9" font-weight="700">Instituto Angloamericano</text>
                        </g>

                        <!-- Zacatepec Institute of Technology (Pin central) -->
                        <g transform="translate(362, 342)">
                            <circle cx="0" cy="0" r="7" fill="#475569" stroke="#ffffff" stroke-width="2"/>
                            <circle cx="0" cy="0" r="2.5" fill="#00A8E8"/>
                            <text x="12" y="-1" fill="#f8fafc" font-size="9.5" font-weight="800">Zacatepec Institute</text>
                            <text x="12" y="10" fill="#cbd5e1" font-size="9" font-weight="700">of Technology</text>
                        </g>

                        <!-- 6. CAPA DE LOS 9 EDIFICIOS DEL ITZ (3D / AZUL ACERO #3b5978) -->
                        <g id="map-buildings-layer"></g>

                        <!-- 7. CAPA DE RUTA ACTIVA DE ENTREGA (SI HAY PEDIDO EN CURSO) -->
                        <g id="map-tracking-layer" class="hidden">
                            <path id="delivery-route-path" d="" fill="none" stroke="#00A8E8" stroke-width="4.5" stroke-linecap="round" stroke-linejoin="round" class="route-animated" filter="url(#cyan-glow)"/>
                        </g>

                        <!-- 8. CAPA DE REPARTIDORES DISPONIBLES PATRULLANDO EN VIVO -->
                        <g id="map-couriers-layer"></g>

                        <!-- Brújula estilo Apple Maps (Esquina inferior derecha) -->
                        <g transform="translate(778, 445)">
                            <circle cx="0" cy="0" r="18" fill="#1e293b" fill-opacity="0.9" stroke="#475569" stroke-width="1.5"/>
                            <polygon points="0,-11 3,-3 -3,-3" fill="#ef4444"/>
                            <text x="0" y="7" text-anchor="middle" fill="#f8fafc" font-size="10" font-weight="900">N</text>
                        </g>
                    </svg>
                </div>
            </div>
        </section>

        <!-- SECCIÓN 2: REPARTIDORES DISPONIBLES EN EL CAMPUS (ESTUDIANTES EN VIVO) -->
        <section id="repartidores-section" class="bg-white rounded-3xl border border-tecno-border p-5 sm:p-6 shadow-sm space-y-4">
            <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 border-b border-slate-100 pb-4">
                <div>
                    <div class="flex items-center gap-2">
                        <span class="w-2.5 h-2.5 rounded-full bg-emerald-500 animate-pulse"></span>
                        <h2 class="text-lg sm:text-xl font-black text-tecno-navy">Repartidores Disponibles en el Campus</h2>
                        <span id="couriers-online-badge" class="bg-tecno-ice text-tecno-blue border border-tecno-border text-xs font-extrabold px-2.5 py-0.5 rounded-full">
                            5 en línea
                        </span>
                    </div>
                    <p class="text-xs text-slate-500 mt-0.5">Compañeros estudiantes verificados listos para llevar tu pedido a cualquier salón. Elige tu favorito:</p>
                </div>

                <button onclick="openCourierSignupModal()" class="inline-flex items-center justify-center gap-2 px-4 py-2.5 rounded-xl bg-tecno-navy hover:bg-tecno-blue text-white font-bold text-xs sm:text-sm shadow-md transition shrink-0">
                    <i data-lucide="bike" class="w-4 h-4 text-tecno-cyan"></i>
                    <span>Ser Repartidor Grably</span>
                </button>
            </div>

            <!-- Grid de Tarjetas de Repartidores -->
            <div id="couriers-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-5 gap-3.5">
                <!-- Generado dinámicamente por JS -->
            </div>
        </section>

        <!-- SECCIÓN 3: FILTROS POR CATEGORÍA -->
        <section class="space-y-3">
            <div class="flex items-center justify-between">
                <h2 class="text-lg sm:text-xl font-black text-tecno-navy">Menú Estudiantil y Emprendedores ITZ</h2>
                <span id="results-count" class="text-xs font-bold text-tecno-blue">Mostrando 8 opciones</span>
            </div>
            
            <div id="category-filters" class="flex items-center gap-2.5 overflow-x-auto no-scrollbar pb-2">
                <!-- Categorías renderizadas por JS -->
            </div>
        </section>

        <!-- SECCIÓN 4: CATÁLOGO DE PRODUCTOS Y EMPRENDEDORES -->
        <section>
            <div id="products-grid" class="grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-3 xl:grid-cols-4 gap-5">
                <!-- Tarjetas renderizadas por JS -->
            </div>

            <!-- Estado vacío -->
            <div id="empty-state" class="hidden text-center py-16 bg-white rounded-3xl border border-tecno-border">
                <div class="text-5xl mb-3">🔍</div>
                <h3 class="text-lg font-bold text-tecno-navy">No encontramos ese antojo</h3>
                <p class="text-sm text-slate-500 mt-1 mb-4">Prueba con otra búsqueda o explora todas las categorías.</p>
                <button onclick="resetFilters()" class="px-5 py-2.5 bg-tecno-blue text-white font-bold rounded-xl text-sm hover:bg-tecno-navy transition">
                    Ver todo el catálogo Grably
                </button>
            </div>
        </section>

    </main>

    <!-- FOOTER INSTITUCIONAL AZUL TECNO -->
    <footer class="bg-tecno-navy text-white mt-16 py-8 border-t border-tecno-blue">
        <div class="max-w-7xl mx-auto px-4 sm:px-6 lg:px-8 flex flex-col sm:flex-row items-center justify-between gap-4 text-sm">
            <div class="flex items-center gap-2.5">
                <span class="w-7 h-7 rounded-lg bg-tecno-cyan text-tecno-navy font-black flex items-center justify-center text-sm">G</span>
                <span class="font-black">Grably ITZ</span>
                <span class="text-blue-300">•</span>
                <span class="text-blue-200 text-xs sm:text-sm">Instituto Tecnológico de Zacatepec • 9 Edificios / 12 Salones</span>
            </div>
            <p class="text-xs text-blue-300">Cultura Empresarial • Plataforma Adhocrática Estudiantil</p>
        </div>
    </footer>

    <!-- ===================================================================== -->
    <!-- MODAL 1: PERSONALIZACIÓN DE PRODUCTO                                  -->
    <!-- ===================================================================== -->
    <div id="product-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/65 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-tecno-border">
            <div class="relative h-52 sm:h-56 bg-slate-200">
                <img id="modal-img" src="" alt="Producto" class="w-full h-full object-cover">
                <button onclick="closeProductModal()" class="absolute top-4 right-4 w-9 h-9 rounded-full bg-white/95 text-tecno-navy flex items-center justify-center shadow-md hover:bg-white transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
                <span id="modal-vendor-badge" class="absolute bottom-3 left-4 bg-tecno-navy/95 text-white text-xs font-bold px-3 py-1 rounded-full shadow">
                    Vendedor
                </span>
            </div>

            <div class="p-6 space-y-5">
                <div>
                    <div class="flex items-start justify-between gap-2">
                        <h3 id="modal-title" class="text-xl font-extrabold text-tecno-navy">Nombre del Platillo</h3>
                        <span id="modal-price" class="text-xl font-black text-tecno-blue">$0</span>
                    </div>
                    <p id="modal-desc" class="text-sm text-slate-600 mt-1.5">Descripción detallada.</p>
                </div>

                <div id="modal-options-container" class="space-y-2.5">
                    <label class="block text-xs font-bold uppercase tracking-wider text-slate-500">Personaliza tu orden:</label>
                    <div id="modal-options-list" class="grid grid-cols-2 gap-2"></div>
                </div>

                <div>
                    <label for="modal-notes" class="block text-xs font-bold uppercase tracking-wider text-slate-500 mb-1">Instrucciones para el repartidor / vendedor</label>
                    <input type="text" id="modal-notes" placeholder="Ej. Salsa aparte, cambio de $100, tocar puerta..." class="w-full px-3.5 py-2.5 bg-tecno-ice rounded-xl text-sm border border-tecno-border focus:bg-white focus:border-tecno-cyan outline-none">
                </div>

                <div class="flex items-center gap-4 pt-2 border-t border-slate-100">
                    <div class="flex items-center bg-tecno-ice rounded-xl p-1 border border-tecno-border">
                        <button onclick="changeModalQty(-1)" class="w-9 h-9 rounded-lg bg-white text-tecno-navy font-bold shadow-sm hover:bg-slate-50">-</button>
                        <span id="modal-qty" class="w-10 text-center font-extrabold text-tecno-navy">1</span>
                        <button onclick="changeModalQty(1)" class="w-9 h-9 rounded-lg bg-white text-tecno-navy font-bold shadow-sm hover:bg-slate-50">+</button>
                    </div>
                    <button onclick="confirmAddToCartFromModal()" class="flex-1 bg-gradient-to-r from-tecno-blue to-tecno-cyan hover:from-tecno-navy hover:to-tecno-blue text-white font-extrabold py-3 px-5 rounded-xl shadow-lg transition flex items-center justify-between">
                        <span>Agregar a Grably</span>
                        <span id="modal-total-btn">$0</span>
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- DRAWER LATERAL: CARRITO DE COMPRAS Y CHECKOUT                         -->
    <!-- ===================================================================== -->
    <div id="cart-drawer" class="fixed inset-0 z-50 hidden">
        <div onclick="toggleCartDrawer(false)" class="absolute inset-0 bg-slate-900/55 backdrop-blur-sm"></div>
        
        <div class="absolute inset-y-0 right-0 max-w-md w-full bg-white shadow-2xl flex flex-col justify-between">
            <!-- Header Carrito -->
            <div class="p-5 border-b border-tecno-border flex items-center justify-between bg-tecno-ice">
                <div class="flex items-center gap-2.5">
                    <div class="w-9 h-9 rounded-xl bg-tecno-blue text-white flex items-center justify-center">
                        <i data-lucide="shopping-bag" class="w-5 h-5"></i>
                    </div>
                    <div>
                        <h3 class="font-black text-tecno-navy text-lg leading-none">Tu Pedido Grably</h3>
                        <p class="text-xs text-slate-500 mt-1">Entrega directa en tu salón del ITZ</p>
                    </div>
                </div>
                <button onclick="toggleCartDrawer(false)" class="p-2 rounded-xl hover:bg-blue-100 text-slate-600 transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <!-- Contenido Scrolleable -->
            <div class="flex-1 overflow-y-auto p-5 space-y-6">
                <div id="cart-items-container" class="space-y-3"></div>

                <!-- Formulario de Entrega -->
                <div id="checkout-form-section" class="hidden space-y-4 pt-4 border-t border-tecno-border">
                    <h4 class="font-extrabold text-tecno-navy text-sm flex items-center gap-2">
                        <i data-lucide="map-pin" class="w-4 h-4 text-tecno-cyan"></i>
                        Confirma Edificio, Salón y Repartidor
                    </h4>

                    <div class="space-y-3">
                        <div>
                            <label class="block text-xs font-bold text-slate-600 mb-1">Tu Nombre *</label>
                            <input type="text" id="checkout-name" placeholder="Ej. Valeria Gómez" class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm focus:bg-white focus:ring-2 focus:ring-tecno-cyan outline-none">
                        </div>

                        <div class="grid grid-cols-2 gap-2.5">
                            <div>
                                <label class="block text-xs font-bold text-slate-600 mb-1">Edificio (1 - 9) *</label>
                                <select id="checkout-building" onchange="selectBuilding(parseInt(this.value))" class="w-full px-3 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm font-bold text-tecno-navy focus:bg-white focus:ring-2 focus:ring-tecno-cyan outline-none">
                                </select>
                            </div>
                            <div>
                                <label class="block text-xs font-bold text-slate-600 mb-1">Salón (1 - 12) *</label>
                                <select id="checkout-classroom" onchange="selectClassroom(parseInt(this.value))" class="w-full px-3 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm font-bold text-tecno-navy focus:bg-white focus:ring-2 focus:ring-tecno-cyan outline-none">
                                </select>
                            </div>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-600 mb-1">Repartidor Disponible *</label>
                            <select id="checkout-courier" onchange="selectCourier(parseInt(this.value))" class="w-full px-3 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm font-bold text-tecno-navy focus:bg-white focus:ring-2 focus:ring-tecno-cyan outline-none">
                            </select>
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-600 mb-1">Referencia adicional (opcional)</label>
                            <input type="text" id="checkout-reference" placeholder="Ej. Planta alta, sudadera azul..." class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm focus:bg-white focus:ring-2 focus:ring-tecno-cyan outline-none">
                        </div>

                        <div>
                            <label class="block text-xs font-bold text-slate-600 mb-1">Método de Pago</label>
                            <div class="grid grid-cols-2 gap-2">
                                <label class="cursor-pointer">
                                    <input type="radio" name="payment-method" value="Efectivo contra entrega" checked class="peer sr-only">
                                    <div class="p-2.5 rounded-xl border border-tecno-border peer-checked:border-tecno-cyan peer-checked:bg-tecno-ice text-center text-xs font-bold text-tecno-navy transition">
                                        💵 Efectivo
                                    </div>
                                </label>
                                <label class="cursor-pointer">
                                    <input type="radio" name="payment-method" value="Transferencia SPEI" class="peer sr-only">
                                    <div class="p-2.5 rounded-xl border border-tecno-border peer-checked:border-tecno-cyan peer-checked:bg-tecno-ice text-center text-xs font-bold text-tecno-navy transition">
                                        📱 Transferencia
                                    </div>
                                </label>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Resumen y Botón Confirmar -->
            <div id="cart-footer" class="hidden p-5 bg-tecno-ice border-t border-tecno-border space-y-4">
                <div class="space-y-1.5 text-sm">
                    <div class="flex justify-between text-slate-600">
                        <span>Subtotal productos</span>
                        <span id="summary-subtotal" class="font-bold">$0.00</span>
                    </div>
                    <div class="flex justify-between text-tecno-blue">
                        <span class="flex items-center gap-1">Tarifa estudiantil campus <span class="text-[10px] bg-blue-100 px-1.5 py-0.5 rounded font-extrabold">Fija</span></span>
                        <span class="font-bold">$5.00</span>
                    </div>
                    <div class="flex justify-between text-base font-black text-tecno-navy pt-2 border-t border-tecno-border">
                        <span>Total a pagar</span>
                        <span id="summary-total" class="text-tecno-blue">$0.00</span>
                    </div>
                </div>

                <button onclick="placeOrder()" class="w-full py-3.5 bg-gradient-to-r from-tecno-navy via-tecno-blue to-tecno-cyan hover:opacity-95 text-white font-extrabold rounded-xl shadow-lg transition flex items-center justify-center gap-2">
                    <span>Confirmar Pedido Azul Tecno</span>
                    <i data-lucide="arrow-right" class="w-4 h-4"></i>
                </button>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 2: SEGUIMIENTO EN TIEMPO REAL                                   -->
    <!-- ===================================================================== -->
    <div id="tracking-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/70 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-lg w-full overflow-hidden shadow-2xl border border-tecno-border">
            <div class="bg-gradient-to-r from-tecno-navy to-tecno-blue text-white p-5 flex items-center justify-between">
                <div>
                    <span class="text-[11px] uppercase tracking-wider text-tecno-cyan font-extrabold">Rastreo Grably en Vivo</span>
                    <h3 id="tracking-status-title" class="text-lg font-extrabold mt-0.5">Orden confirmada</h3>
                </div>
                <button onclick="closeTrackingModal()" class="p-2 rounded-full bg-white/10 hover:bg-white/20 text-white transition">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <div class="p-6 space-y-5">
                <!-- Barra de Progreso -->
                <div class="space-y-2">
                    <div class="flex justify-between text-xs font-bold text-slate-500">
                        <span id="tracking-eta">Tiempo estimado: 9 min</span>
                        <span id="tracking-step-counter" class="text-tecno-blue">Paso 1 de 4</span>
                    </div>
                    <div class="w-full h-3 bg-tecno-ice rounded-full overflow-hidden p-0.5 border border-tecno-border">
                        <div id="tracking-progress-bar" class="h-full bg-gradient-to-r from-tecno-blue to-tecno-cyan rounded-full transition-all duration-700 w-1/4"></div>
                    </div>
                </div>

                <!-- Pasos -->
                <div class="grid grid-cols-4 gap-2 text-center text-[11px]">
                    <div id="step-1" class="p-2 rounded-xl bg-tecno-ice border border-tecno-cyan text-tecno-navy font-bold">
                        <div class="text-base mb-1">📲</div>
                        Confirmado
                    </div>
                    <div id="step-2" class="p-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-400 font-medium">
                        <div class="text-base mb-1">🍳</div>
                        Preparando
                    </div>
                    <div id="step-3" class="p-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-400 font-medium">
                        <div class="text-base mb-1">🛵</div>
                        En camino
                    </div>
                    <div id="step-4" class="p-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-400 font-medium">
                        <div class="text-base mb-1">🎉</div>
                        Entregado
                    </div>
                </div>

                <!-- Repartidor Asignado & PIN -->
                <div class="bg-tecno-ice rounded-2xl p-4 border border-tecno-border flex items-center justify-between gap-3">
                    <div class="flex items-center gap-3">
                        <div id="tracking-courier-avatar" class="w-12 h-12 rounded-full bg-tecno-navy text-tecno-cyan font-black flex items-center justify-center text-base border-2 border-tecno-cyan">
                            DR
                        </div>
                        <div>
                            <p class="text-xs text-slate-500 font-medium">Repartidor compañero:</p>
                            <p id="tracking-courier-name" class="font-extrabold text-tecno-navy text-sm">Diego Ramírez</p>
                            <p id="tracking-courier-career" class="text-[11px] text-tecno-blue font-bold">Ing. Sistemas • Semestre 7</p>
                        </div>
                    </div>

                    <div class="text-right bg-white px-3 py-2 rounded-xl border border-tecno-border shadow-sm">
                        <p class="text-[10px] uppercase font-bold text-slate-400">PIN Entrega</p>
                        <p id="delivery-pin" class="text-lg font-black text-tecno-blue tracking-widest">4829</p>
                    </div>
                </div>

                <!-- Resumen Destino -->
                <div class="text-xs text-slate-600 bg-blue-50/70 p-3.5 rounded-xl border border-tecno-border space-y-1">
                    <p><span class="font-bold text-tecno-navy">Entrega en:</span> <span id="tracking-dest" class="font-extrabold text-tecno-blue">Edificio 1 • Salón 1</span></p>
                    <p><span class="font-bold text-tecno-navy">Estudiante:</span> <span id="tracking-client">Cliente</span></p>
                    <p><span class="font-bold text-tecno-navy">Total:</span> <span id="tracking-total" class="font-extrabold text-tecno-navy">$0</span></p>
                </div>

                <div class="flex gap-3">
                    <button onclick="advanceTrackingDemo()" id="demo-advance-btn" class="flex-1 py-2.5 bg-tecno-ice hover:bg-blue-100 text-tecno-navy border border-tecno-border font-bold rounded-xl text-xs transition">
                        ⚡ Avanzar estado (Demo)
                    </button>
                    <button onclick="closeTrackingModal()" class="flex-1 py-2.5 bg-tecno-blue text-white font-bold rounded-xl text-xs hover:bg-tecno-navy transition">
                        Ver ruta en mapa ITZ
                    </button>
                </div>
            </div>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 3: MODO EMPRENDEDOR ("VENDER EN GRABLY")                        -->
    <!-- ===================================================================== -->
    <div id="entrepreneur-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/65 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-tecno-border">
            <div class="bg-gradient-to-r from-tecno-navy to-tecno-blue text-white p-5 flex items-center justify-between">
                <div>
                    <span class="text-[10px] uppercase tracking-wider bg-tecno-cyan text-tecno-navy px-2 py-0.5 rounded font-black">Cultura Adhocrática ITZ</span>
                    <h3 class="text-lg font-extrabold mt-1">Vender en Grably</h3>
                </div>
                <button onclick="closeEntrepreneurModal()" class="p-2 rounded-full bg-white/10 hover:bg-white/20 text-white">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form onsubmit="publishNewProduct(event)" class="p-6 space-y-4">
                <p class="text-xs text-slate-500">
                    Publica tus snacks, comida o material escolar al instante sin burocracia para toda la comunidad del Tecnológico de Zacatepec.
                </p>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nombre de tu puesto / emprendimiento *</label>
                    <input type="text" id="emp-vendor" required placeholder="Ej. Brownies Edificio 5" class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Nombre del producto *</label>
                    <input type="text" id="emp-name" required placeholder="Ej. Brownie de Chocolate con Nuez" class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Precio (MXN) *</label>
                        <input type="number" id="emp-price" required min="5" max="500" placeholder="25" class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Categoría *</label>
                        <select id="emp-category" class="w-full px-3 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                            <option value="Comida Rápida">Comida Rápida</option>
                            <option value="Antojitos">Antojitos</option>
                            <option value="Bebidas">Bebidas</option>
                            <option value="Postres y Snacks">Postres y Snacks</option>
                            <option value="Papelería Express">Papelería Express</option>
                        </select>
                    </div>
                </div>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Descripción breve *</label>
                    <textarea id="emp-desc" required rows="2" placeholder="Describe qué incluye tu producto..." class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan"></textarea>
                </div>

                <button type="submit" class="w-full py-3 bg-gradient-to-r from-tecno-blue to-tecno-cyan hover:opacity-95 text-white font-extrabold rounded-xl shadow-lg transition">
                    🚀 Publicar en Grably ahora
                </button>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- MODAL 4: REGISTRO RÁPIDO "SER REPARTIDOR GRABLY"                      -->
    <!-- ===================================================================== -->
    <div id="courier-signup-modal" class="fixed inset-0 z-50 hidden items-center justify-center bg-slate-900/65 backdrop-blur-sm p-4">
        <div class="bg-white rounded-3xl max-w-md w-full overflow-hidden shadow-2xl border border-tecno-border">
            <div class="bg-gradient-to-r from-tecno-navy to-tecno-blue text-white p-5 flex items-center justify-between">
                <div>
                    <span class="text-[10px] uppercase tracking-wider bg-emerald-400 text-tecno-navy px-2 py-0.5 rounded font-black">Sin Burocracia • ITZ</span>
                    <h3 class="text-lg font-extrabold mt-1">Ser Repartidor Grably</h3>
                </div>
                <button onclick="closeCourierSignupModal()" class="p-2 rounded-full bg-white/10 hover:bg-white/20 text-white">
                    <i data-lucide="x" class="w-5 h-5"></i>
                </button>
            </div>

            <form onsubmit="registerNewCourier(event)" class="p-6 space-y-4">
                <p class="text-xs text-slate-500">
                    Gana ingresos extras entre tus horas libres entregando pedidos dentro de los 9 edificios del Tecnológico de Zacatepec.
                </p>

                <div>
                    <label class="block text-xs font-bold text-slate-700 mb-1">Tu Nombre Completo *</label>
                    <input type="text" id="new-courier-name" required placeholder="Ej. Carlos Mendoza" class="w-full px-3.5 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                </div>

                <div class="grid grid-cols-2 gap-3">
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Carrera ITZ *</label>
                        <select id="new-courier-career" class="w-full px-3 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                            <option value="Ing. Sistemas">Ing. Sistemas</option>
                            <option value="Ing. Industrial">Ing. Industrial</option>
                            <option value="Ing. Gestión Emp.">Ing. Gestión Emp.</option>
                            <option value="Ing. Bioquímica">Ing. Bioquímica</option>
                            <option value="Ing. Electromecánica">Ing. Electromecánica</option>
                        </select>
                    </div>
                    <div>
                        <label class="block text-xs font-bold text-slate-700 mb-1">Zona Actual *</label>
                        <select id="new-courier-zone" class="w-full px-3 py-2 bg-tecno-ice border border-tecno-border rounded-xl text-sm outline-none focus:ring-2 focus:ring-tecno-cyan">
                            <option value="Cerca de Edificio 1">Cerca de Edificio 1</option>
                            <option value="Explanada Central">Explanada Central</option>
                            <option value="Cerca de Edificio 4">Cerca de Edificio 4</option>
                            <option value="Zona Canchas / Cafetería">Zona Canchas / Cafetería</option>
                        </select>
                    </div>
                </div>

                <button type="submit" class="w-full py-3 bg-tecno-navy hover:bg-tecno-blue text-white font-extrabold rounded-xl shadow-lg transition flex items-center justify-center gap-2">
                    <i data-lucide="check-circle-2" class="w-4 h-4 text-tecno-cyan"></i>
                    <span>Activarme en el Mapa en Vivo</span>
                </button>
            </form>
        </div>
    </div>

    <!-- ===================================================================== -->
    <!-- LÓGICA JAVASCRIPT DE GRABLY AZUL TECNO                                -->
    <!-- ===================================================================== -->
    <script>
        // 1. LOS 9 EDIFICIOS DEL ITZ DISTRIBUIDOS EN LA GEOMETRÍA REAL DEL MAPA APPLE DARK MODE
        const itzBuildings = [
            { id: 1, name: 'Edificio 1', zone: 'Zona Norte • Ing. Sistemas y Cómputo',   x: 135, y: 82,  w: 84, h: 42 },
            { id: 2, name: 'Edificio 2', zone: 'Zona Norte • Ciencias Básicas',          x: 235, y: 82,  w: 82, h: 42 },
            { id: 3, name: 'Edificio 3', zone: 'Zona Noreste • Ing. Industrial',         x: 395, y: 82,  w: 84, h: 42 },
            { id: 4, name: 'Edificio 4', zone: 'Zona Este • Ing. Bioquímica / Química',  x: 472, y: 152, w: 84, h: 42 },
            { id: 5, name: 'Edificio 5', zone: 'Zona Centro • Gestión Empresarial',      x: 135, y: 215, w: 84, h: 42 },
            { id: 6, name: 'Edificio 6', zone: 'Zona Centro • Ing. Electromecánica',     x: 255, y: 215, w: 86, h: 42 },
            { id: 7, name: 'Edificio 7', zone: 'Zona Explanada • Centro Información',    x: 465, y: 245, w: 84, h: 42 },
            { id: 8, name: 'Edificio 8', zone: 'Zona Sur-Este • Laboratorios Pesados',   x: 465, y: 305, w: 84, h: 42 },
            { id: 9, name: 'Edificio 9', zone: 'Zona Sur • Posgrado y Dirección',        x: 145, y: 332, w: 94, h: 44 }
        ];

        const CLASSROOMS_COUNT = 12;

        // 2. REPARTIDORES ESTUDIANTES DISPONIBLES EN TIEMPO REAL
        const defaultCouriers = [
            {
                id: 1,
                name: 'Diego Ramírez',
                initials: 'DR',
                career: 'Ing. Sistemas • 7°',
                rating: 4.9,
                deliveriesToday: 14,
                status: 'Disponible ahora',
                locationText: 'Cerca de Edificio 3',
                eta: '6 min',
                color: '#00A8E8',
                x: 365,
                y: 145
            },
            {
                id: 2,
                name: 'Sofía Hernández',
                initials: 'SH',
                career: 'Ing. Gestión Emp. • 5°',
                rating: 5.0,
                deliveriesToday: 19,
                status: 'Disponible ahora',
                locationText: 'Explanada Central',
                eta: '7 min',
                color: '#38bdf8',
                x: 398,
                y: 255
            },
            {
                id: 3,
                name: 'Mateo Salgado',
                initials: 'MS',
                career: 'Ing. Industrial • 6°',
                rating: 4.8,
                deliveriesToday: 11,
                status: 'Disponible ahora',
                locationText: 'Zona Cafetería / Vero',
                eta: '8 min',
                color: '#22d3ee',
                x: 325,
                y: 62
            },
            {
                id: 4,
                name: 'Valeria Ortiz',
                initials: 'VO',
                career: 'Ing. Bioquímica • 8°',
                rating: 4.9,
                deliveriesToday: 16,
                status: 'En ruta • Libre pronto',
                locationText: 'Pasillo Edificio 4 y 7',
                eta: '9 min',
                color: '#60a5fa',
                x: 445,
                y: 205
            },
            {
                id: 5,
                name: 'Emiliano Cruz',
                initials: 'EC',
                career: 'Ing. Electromecánica • 4°',
                rating: 4.8,
                deliveriesToday: 9,
                status: 'Disponible ahora',
                locationText: 'Acceso Sur / Edificio 9',
                eta: '8 min',
                color: '#0284c7',
                x: 270,
                y: 385
            }
        ];

        // 3. CATÁLOGO DE COMIDA Y PRODUCTOS ESTUDIANTILES
        const categories = [
            { id: 'Todo', icon: '🔥', label: 'Todo' },
            { id: 'Comida Rápida', icon: '🍔', label: 'Comida Rápida' },
            { id: 'Antojitos', icon: '🌮', label: 'Antojitos' },
            { id: 'Bebidas', icon: '🧋', label: 'Bebidas' },
            { id: 'Postres y Snacks', icon: '🧁', label: 'Postres y Snacks' },
            { id: 'Papelería Express', icon: '📐', label: 'Papelería Express' }
        ];

        const defaultProducts = [
            {
                id: 1,
                name: 'Chilaquiles Verdes con Pollo y Crema',
                vendor: 'Cocina Económica "Vero" / ITZ',
                category: 'Antojitos',
                price: 45,
                rating: 4.9,
                reviews: 142,
                time: '8-10 min',
                image: 'https://images.unsplash.com/photo-1599974579688-8dbdd335c77f?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '🍲',
                desc: 'Totopos crujientes bañados en salsa verde casera, pechuga deshebrada, crema, queso fresco y cebolla.',
                options: ['Con Huevo Estrellado (+$10)', 'Extra Queso', 'Sin Cebolla', 'Salsa Aparte']
            },
            {
                id: 2,
                name: 'Orden de 4 Tacos de Canasta Surtidos',
                vendor: 'Tacos de Canasta La Explanada',
                category: 'Antojitos',
                price: 35,
                rating: 4.8,
                reviews: 168,
                time: '7-9 min',
                image: 'https://images.unsplash.com/photo-1551504734-5ee1c4a1479b?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '🌮',
                desc: 'Calientitos de papa, frijol, chicharrón prensado y adobo con salsa verde y cebollitas curtidas.',
                options: ['Salsa Verde', 'Salsa Roja Picante', 'Con Cebollitas']
            },
            {
                id: 3,
                name: 'Frappé Oreo con Crema Batida (16 oz)',
                vendor: 'Frappés & Café Edificio 1',
                category: 'Bebidas',
                price: 42,
                rating: 4.9,
                reviews: 121,
                time: '8-10 min',
                image: 'https://images.unsplash.com/photo-1572490122747-3968b75cc699?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '🥤',
                desc: 'Bebida helada cremosa con galleta Oreo triturada, crema batida y jarabe de chocolate.',
                options: ['Base Café', 'Base Leche', 'Sin Crema Batida']
            },
            {
                id: 4,
                name: 'Burrito Norteño de Arrachera y Queso',
                vendor: 'Burritos & Tortas Edificio 5',
                category: 'Comida Rápida',
                price: 54,
                rating: 4.9,
                reviews: 94,
                time: '10-12 min',
                image: 'https://images.unsplash.com/photo-1626700051175-6818013e1d4f?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '🌯',
                desc: 'Tortilla de harina grande rellena de arrachera asada, frijoles refritos, quesillo fundido y pico de gallo.',
                options: ['Con Guacamole', 'Salsa Habanera', 'Sin Frijoles']
            },
            {
                id: 5,
                name: 'Kit Hojas Milimétricas + Lápiz 2H + Goma',
                vendor: 'Papelería Express Edificio 6',
                category: 'Papelería Express',
                price: 18,
                rating: 5.0,
                reviews: 71,
                time: '5-7 min',
                image: 'https://images.unsplash.com/photo-1513542789411-b6a5d4f31634?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '📐',
                desc: 'Kit de rescate para laboratorio y dibujo técnico: 10 hojas milimétricas, goma blanca y lápiz 2H.',
                options: ['Agregar Pluma Azul (+$6)', 'Agregar Folder Manila (+$5)']
            },
            {
                id: 6,
                name: 'Vasito de Gomitas Enchiladas y Mango',
                vendor: 'Snacks & Gomitas Bioquímica',
                category: 'Postres y Snacks',
                price: 25,
                rating: 4.9,
                reviews: 112,
                time: '6-8 min',
                image: 'https://images.unsplash.com/photo-1582058091505-f87a2e55a40f?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '🍬',
                desc: 'Mix de gomitas picositas con chamoy artesanal, tajín, limón y trocitos de mango deshidratado.',
                options: ['Extra Chamoy', 'Poco Picante', 'Con Cacahuates']
            },
            {
                id: 7,
                name: 'Torta Cubana Especial ITZ',
                vendor: 'Tortas El Tecno • Av. Tecnológico',
                category: 'Comida Rápida',
                price: 55,
                rating: 4.8,
                reviews: 88,
                time: '10-13 min',
                image: 'https://images.unsplash.com/photo-1509722747041-616f39b57569?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '🥪',
                desc: 'Telera doradita con milanesa, pierna, salchicha, quesillo, aguacate, jitomate y rajas.',
                options: ['Con Rajas', 'Sin Cebolla', 'Con Chipotle']
            },
            {
                id: 8,
                name: 'Café Americano Caliente + Dona Glaseada',
                vendor: 'Cafetería Central ITZ',
                category: 'Bebidas',
                price: 28,
                rating: 4.7,
                reviews: 103,
                time: '7-9 min',
                image: 'https://images.unsplash.com/photo-1509042239860-f550ce710b93?auto=format&fit=crop&w=600&q=80',
                fallbackEmoji: '☕',
                desc: 'Combo ideal para clases de las 7:00 AM. Café recién hecho y dona glaseada suave.',
                options: ['Con Azúcar', 'Sin Azúcar', 'Dona de Chocolate']
            }
        ];

        // 4. ESTADO DE LA APLICACIÓN
        let products = JSON.parse(localStorage.getItem('grably_tecno_products')) || defaultProducts;
        let couriers = JSON.parse(localStorage.getItem('grably_tecno_couriers')) || defaultCouriers;
        let selectedBuildingId = parseInt(localStorage.getItem('grably_tecno_building')) || 1;
        let selectedClassroomId = parseInt(localStorage.getItem('grably_tecno_classroom')) || 1;
        let selectedCourierId = parseInt(localStorage.getItem('grably_tecno_courier')) || 1;

        let activeCategory = 'Todo';
        let searchQuery = '';
        let cart = [];
        let selectedProduct = null;
        let modalQty = 1;
        const DELIVERY_FEE = 5;

        let activeOrder = JSON.parse(localStorage.getItem('grably_tecno_active_order')) || null;
        let trackingInterval = null;
        let patrolInterval = null;

        // 5. INICIALIZACIÓN
        window.onload = () => {
            lucide.createIcons();
            populateSelectors();
            renderCampusMap();
            renderCouriersSection();
            updateLocationAndCourierUI();
            renderCategories();
            renderProducts();
            updateCartUI();
            startCourierPatrolAnimation();

            if (activeOrder && activeOrder.step < 4) {
                const activeBtn = document.getElementById('active-order-btn');
                activeBtn.classList.remove('hidden');
                activeBtn.classList.add('flex');
                updateMapTrackingRoute();
                startTrackingSimulation();
            }
        };

        // 6. SELECTORES DE EDIFICIO (1-9), SALÓN (1-12) Y REPARTIDOR
        function populateSelectors() {
            const buildingOptions = itzBuildings.map(b => 
                `<option value="${b.id}">${b.name} (${b.zone.split('•')[1].trim().split(' ')[0]})</option>`
            ).join('');

            const classroomOptions = Array.from({ length: CLASSROOMS_COUNT }, (_, i) => i + 1).map(num => 
                `<option value="${num}">Salón ${num}</option>`
            ).join('');

            const courierOptions = couriers.map(c => 
                `<option value="${c.id}">${c.name} (${c.rating} ★ • ${c.eta})</option>`
            ).join('');

            document.getElementById('header-building-select').innerHTML = buildingOptions;
            document.getElementById('checkout-building').innerHTML = buildingOptions;
            document.getElementById('header-classroom-select').innerHTML = classroomOptions;
            document.getElementById('checkout-classroom').innerHTML = classroomOptions;
            document.getElementById('checkout-courier').innerHTML = courierOptions;
        }

        function selectBuilding(buildingId) {
            selectedBuildingId = buildingId;
            localStorage.setItem('grably_tecno_building', buildingId);
            updateLocationAndCourierUI();
            renderCampusMap();
            const b = itzBuildings.find(x => x.id === buildingId);
            showToast(`📍 Destino: ${b.name} • Salón ${selectedClassroomId}`);
        }

        function selectClassroom(classroomId) {
            selectedClassroomId = classroomId;
            localStorage.setItem('grably_tecno_classroom', classroomId);
            updateLocationAndCourierUI();
            const b = itzBuildings.find(x => x.id === selectedBuildingId);
            showToast(`🚪 Aula seleccionada: ${b.name} • Salón ${classroomId}`);
        }

        function selectCourier(courierId) {
            selectedCourierId = courierId;
            localStorage.setItem('grably_tecno_courier', courierId);
            updateLocationAndCourierUI();
            renderCouriersSection();
            renderCampusMap();
            const c = couriers.find(x => x.id === courierId);
            if (c) showToast(`🛵 Repartidor elegido: ${c.name} (${c.career})`);
        }

        function updateLocationAndCourierUI() {
            const b = itzBuildings.find(x => x.id === selectedBuildingId) || itzBuildings[0];
            const c = couriers.find(x => x.id === selectedCourierId) || couriers[0];

            document.getElementById('header-building-select').value = selectedBuildingId;
            document.getElementById('header-classroom-select').value = selectedClassroomId;
            document.getElementById('checkout-building').value = selectedBuildingId;
            document.getElementById('checkout-classroom').value = selectedClassroomId;
            document.getElementById('checkout-courier').value = selectedCourierId;

            document.getElementById('card-building-num').textContent = b.id;
            document.getElementById('card-building-title').textContent = `${b.name} • Salón ${selectedClassroomId}`;
            document.getElementById('card-building-zone').textContent = b.zone;

            document.getElementById('hero-courier-avatar').textContent = c.initials;
            document.getElementById('hero-courier-name').textContent = `${c.name} • ${c.rating} ★`;

            // Renderizar botones rápidos del Salón 1 al 12
            const pillsContainer = document.getElementById('classroom-pills');
            pillsContainer.innerHTML = Array.from({ length: CLASSROOMS_COUNT }, (_, i) => i + 1).map(num => {
                const isSelected = num === selectedClassroomId;
                return `
                    <button type="button" onclick="selectClassroom(${num})" 
                        class="py-1 rounded-lg text-[11px] font-extrabold transition ${
                            isSelected 
                            ? 'bg-tecno-cyan text-tecno-navy shadow-sm scale-105' 
                            : 'bg-white/10 hover:bg-white/20 text-blue-100'
                        }">
                        S-${num}
                    </button>
                `;
            }).join('');
        }

        // 7. RENDERIZADO DEL MAPA APPLE DARK MODE (9 EDIFICIOS + REPARTIDORES EN VIVO)
        function renderCampusMap() {
            const layer = document.getElementById('map-buildings-layer');
            layer.innerHTML = itzBuildings.map(b => {
                const isSelected = b.id === selectedBuildingId;
                // Estilo 3D/Sombra Azul Acero (#3b5978) o Cian Brillante (#00A8E8) si está seleccionado
                const roofFill = isSelected ? '#00A8E8' : '#3b5978';
                const shadowFill = isSelected ? '#0284c7' : '#1e2f42';
                const strokeColor = isSelected ? '#ffffff' : '#64748b';
                const textColor = isSelected ? '#0B2241' : '#f8fafc';
                const subColor = isSelected ? '#0B2241' : '#bae6fd';

                return `
                    <g class="building-node" onclick="selectBuilding(${b.id})" ${isSelected ? 'filter="url(#cyan-glow)"' : ''}>
                        <!-- Base / Profundidad 3D del edificio -->
                        <rect x="${b.x}" y="${b.y + 4}" width="${b.w}" height="${b.h}" rx="7" fill="${shadowFill}"/>
                        <!-- Techo principal del edificio -->
                        <rect class="b-roof" x="${b.x}" y="${b.y}" width="${b.w}" height="${b.h}" rx="7" fill="${roofFill}" stroke="${strokeColor}" stroke-width="${isSelected ? 2.2 : 1.2}"/>
                        <!-- Etiqueta Edificio -->
                        <text x="${b.x + b.w / 2}" y="${b.y + 18}" text-anchor="middle" fill="${textColor}" font-size="11" font-weight="900">
                            ${b.name.toUpperCase()}
                        </text>
                        <text x="${b.x + b.w / 2}" y="${b.y + 31}" text-anchor="middle" fill="${subColor}" font-size="8" font-weight="700">
                            Salones 1-12
                        </text>
                    </g>
                `;
            }).join('');

            renderCouriersOnMap();

            if (activeOrder && activeOrder.step < 4) {
                updateMapTrackingRoute();
            }
        }

        function renderCouriersOnMap() {
            const courierLayer = document.getElementById('map-couriers-layer');
            courierLayer.innerHTML = couriers.map(c => {
                const isSelected = c.id === selectedCourierId;
                return `
                    <g class="courier-pin-svg" transform="translate(${c.x}, ${c.y})" onclick="selectCourier(${c.id})">
                        ${isSelected ? `<circle cx="0" cy="0" r="18" fill="#00A8E8" fill-opacity="0.35" class="radar-ring"/>` : ''}
                        <circle cx="0" cy="0" r="12" fill="${isSelected ? '#00A8E8' : '#0B2241'}" stroke="#ffffff" stroke-width="2"/>
                        <text x="0" y="3.5" text-anchor="middle" fill="${isSelected ? '#0B2241' : '#00A8E8'}" font-size="8.5" font-weight="900">
                            ${c.initials}
                        </text>
                    </g>
                `;
            }).join('');
        }

        // Simulación suave de patrullaje de repartidores en los pasillos del Tec
        function startCourierPatrolAnimation() {
            if (patrolInterval) clearInterval(patrolInterval);
            patrolInterval = setInterval(() => {
                couriers.forEach(c => {
                    const dx = (Math.random() - 0.5) * 14;
                    const dy = (Math.random() - 0.5) * 14;
                    c.x = Math.max(120, Math.min(620, c.x + dx));
                    c.y = Math.max(60, Math.min(395, c.y + dy));
                });
                renderCouriersOnMap();
            }, 2800);
        }

        function updateMapTrackingRoute() {
            const trackingLayer = document.getElementById('map-tracking-layer');
            if (!activeOrder || activeOrder.step >= 4) {
                trackingLayer.classList.add('hidden');
                return;
            }

            trackingLayer.classList.remove('hidden');
            const targetBuilding = itzBuildings.find(b => b.id === activeOrder.buildingId) || itzBuildings[0];
            const assignedCourier = couriers.find(c => c.id === activeOrder.courierId) || couriers[0];

            const startX = assignedCourier.x;
            const startY = assignedCourier.y;
            const endX = targetBuilding.x + targetBuilding.w / 2;
            const endY = targetBuilding.y + targetBuilding.h / 2;

            const d = `M ${startX} ${startY} L ${startX} ${endY} L ${endX} ${endY}`;
            document.getElementById('delivery-route-path').setAttribute('d', d);
        }

        // 8. MÓDULO DE REPARTIDORES DISPONIBLES EN EL CAMPUS
        function renderCouriersSection() {
            const grid = document.getElementById('couriers-grid');
            document.getElementById('couriers-online-badge').textContent = `${couriers.length} en línea`;

            grid.innerHTML = couriers.map(c => {
                const isSelected = c.id === selectedCourierId;
                return `
                    <div onclick="selectCourier(${c.id})" 
                        class="cursor-pointer rounded-2xl p-3.5 border transition-all flex flex-col justify-between ${
                            isSelected 
                            ? 'bg-tecno-ice border-tecno-cyan ring-2 ring-tecno-cyan/30 shadow-md' 
                            : 'bg-slate-50/70 hover:bg-tecno-ice/60 border-slate-200'
                        }">
                        <div>
                            <div class="flex items-center justify-between gap-2 mb-2.5">
                                <div class="flex items-center gap-2.5 min-w-0">
                                    <div class="w-10 h-10 rounded-full flex items-center justify-center font-black text-xs text-tecno-navy shrink-0 shadow-sm border border-white" style="background-color: ${c.color}">
                                        ${c.initials}
                                    </div>
                                    <div class="min-w-0">
                                        <h3 class="font-extrabold text-tecno-navy text-xs sm:text-sm truncate">${c.name}</h3>
                                        <p class="text-[11px] text-slate-500 truncate">${c.career}</p>
                                    </div>
                                </div>
                            </div>

                            <div class="space-y-1 text-[11px]">
                                <div class="flex items-center justify-between">
                                    <span class="font-extrabold text-tecno-blue">${c.rating} ★ <span class="text-slate-400 font-normal">(${c.deliveriesToday} hoy)</span></span>
                                    <span class="font-bold text-tecno-navy bg-white px-2 py-0.5 rounded-md border border-tecno-border">⏱️ ${c.eta}</span>
                                </div>
                                <p class="text-emerald-700 font-bold flex items-center gap-1 pt-1">
                                    <span class="w-1.5 h-1.5 rounded-full bg-emerald-500"></span>
                                    ${c.status}
                                </p>
                                <p class="text-slate-500 truncate">📍 ${c.locationText}</p>
                            </div>
                        </div>

                        <div class="mt-3 pt-2 border-t border-slate-200/70 flex items-center justify-between">
                            <span class="text-[11px] font-extrabold ${isSelected ? 'text-tecno-blue' : 'text-slate-400'}">
                                ${isSelected ? '✓ Seleccionado' : 'Elegir repartidor'}
                            </span>
                            <i data-lucide="chevron-right" class="w-3.5 h-3.5 ${isSelected ? 'text-tecno-cyan' : 'text-slate-400'}"></i>
                        </div>
                    </div>
                `;
            }).join('');

            lucide.createIcons();
        }

        function openCourierSignupModal() {
            const modal = document.getElementById('courier-signup-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeCourierSignupModal() {
            const modal = document.getElementById('courier-signup-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function registerNewCourier(e) {
            e.preventDefault();
            const name = document.getElementById('new-courier-name').value.trim();
            const career = document.getElementById('new-courier-career').value;
            const zone = document.getElementById('new-courier-zone').value;

            const parts = name.split(' ');
            const initials = (parts[0][0] + (parts[1] ? parts[1][0] : 'G')).toUpperCase();

            const newCourier = {
                id: Date.now(),
                name: name,
                initials: initials,
                career: `${career} • Activo`,
                rating: 5.0,
                deliveriesToday: 1,
                status: 'Disponible ahora',
                locationText: zone,
                eta: '6 min',
                color: '#00A8E8',
                x: 340,
                y: 210
            };

            couriers.unshift(newCourier);
            localStorage.setItem('grably_tecno_couriers', JSON.stringify(couriers));
            selectedCourierId = newCourier.id;
            localStorage.setItem('grably_tecno_courier', selectedCourierId);

            populateSelectors();
            renderCouriersSection();
            renderCampusMap();
            updateLocationAndCourierUI();
            closeCourierSignupModal();
            e.target.reset();
            showToast(`🛵 ¡Bienvenido ${name}! Ya apareces en el mapa del ITZ`);
        }

        // 9. CATEGORÍAS Y CATÁLOGO
        function renderCategories() {
            const container = document.getElementById('category-filters');
            container.innerHTML = categories.map(cat => {
                const isActive = activeCategory === cat.id;
                return `
                    <button onclick="setCategory('${cat.id}')" 
                        class="flex items-center gap-2 px-4 py-2.5 rounded-2xl text-sm font-bold whitespace-nowrap transition-all ${
                            isActive 
                            ? 'bg-gradient-to-r from-tecno-navy to-tecno-blue text-white shadow-md scale-105' 
                            : 'bg-white text-tecno-navy hover:bg-blue-50 border border-tecno-border'
                        }">
                        <span>${cat.icon}</span>
                        <span>${cat.label}</span>
                    </button>
                `;
            }).join('');
        }

        function setCategory(catId) {
            activeCategory = catId;
            renderCategories();
            renderProducts();
        }

        function handleSearch(val) {
            searchQuery = val.toLowerCase().trim();
            document.getElementById('search-input-desktop').value = val;
            document.getElementById('search-input-mobile').value = val;
            renderProducts();
        }

        function resetFilters() {
            activeCategory = 'Todo';
            searchQuery = '';
            document.getElementById('search-input-desktop').value = '';
            document.getElementById('search-input-mobile').value = '';
            renderCategories();
            renderProducts();
        }

        function renderProducts() {
            const grid = document.getElementById('products-grid');
            const emptyState = document.getElementById('empty-state');
            const countLabel = document.getElementById('results-count');

            const filtered = products.filter(p => {
                const matchesCat = activeCategory === 'Todo' || p.category === activeCategory;
                const matchesSearch = p.name.toLowerCase().includes(searchQuery) || 
                                      p.vendor.toLowerCase().includes(searchQuery) ||
                                      p.desc.toLowerCase().includes(searchQuery);
                return matchesCat && matchesSearch;
            });

            countLabel.textContent = `Mostrando ${filtered.length} ${filtered.length === 1 ? 'opción' : 'opciones'}`;

            if (filtered.length === 0) {
                grid.innerHTML = '';
                emptyState.classList.remove('hidden');
                return;
            }

            emptyState.classList.add('hidden');
            grid.innerHTML = filtered.map(product => `
                <div class="group bg-white rounded-3xl border border-tecno-border overflow-hidden shadow-sm hover:shadow-xl hover:-translate-y-1 transition-all duration-300 flex flex-col justify-between">
                    <div>
                        <div class="relative h-44 bg-gradient-to-br from-blue-100 to-slate-200 overflow-hidden cursor-pointer" onclick="openProductModal(${product.id})">
                            <img src="${product.image}" alt="${product.name}" 
                                onerror="this.style.display='none'; this.nextElementSibling.style.display='flex';"
                                class="w-full h-full object-cover group-hover:scale-105 transition-transform duration-500">
                            <div class="hidden w-full h-full items-center justify-center text-6xl bg-gradient-to-br from-tecno-ice to-blue-100">
                                ${product.fallbackEmoji}
                            </div>
                            
                            <span class="absolute top-3 right-3 bg-white/95 backdrop-blur-sm text-tecno-navy text-[11px] font-extrabold px-2.5 py-1 rounded-full shadow-sm">
                                ⏱️ ${product.time}
                            </span>

                            <span class="absolute bottom-3 left-3 bg-tecno-navy/95 backdrop-blur-sm text-white text-[11px] font-bold px-2.5 py-1 rounded-lg">
                                ${product.vendor}
                            </span>
                        </div>

                        <div class="p-4 pb-2 cursor-pointer" onclick="openProductModal(${product.id})">
                            <div class="flex items-center justify-between text-xs text-slate-500 mb-1">
                                <span class="font-bold text-tecno-blue">${product.category}</span>
                                <span class="flex items-center gap-1 font-extrabold text-tecno-navy">
                                    ⭐ ${product.rating} <span class="font-normal text-slate-400">(${product.reviews})</span>
                                </span>
                            </div>
                            <h3 class="font-extrabold text-tecno-navy text-base leading-snug group-hover:text-tecno-blue transition">
                                ${product.name}
                            </h3>
                            <p class="text-xs text-slate-500 mt-1 line-clamp-2">
                                ${product.desc}
                            </p>
                        </div>
                    </div>

                    <div class="p-4 pt-3 flex items-center justify-between border-t border-slate-100 mt-2">
                        <div>
                            <span class="text-[11px] text-slate-400 block">Precio</span>
                            <span class="text-lg font-black text-tecno-navy">$${product.price} <span class="text-xs font-semibold text-slate-500">MXN</span></span>
                        </div>
                        <button onclick="quickAddToCart(${product.id})" class="px-4 py-2 bg-tecno-ice hover:bg-tecno-blue text-tecno-blue hover:text-white border border-tecno-border font-extrabold rounded-xl text-xs transition flex items-center gap-1.5 active:scale-95">
                            <i data-lucide="plus" class="w-4 h-4"></i>
                            <span>Agregar</span>
                        </button>
                    </div>
                </div>
            `).join('');

            lucide.createIcons();
        }

        // 10. MODAL DE PERSONALIZACIÓN
        function openProductModal(productId) {
            selectedProduct = products.find(p => p.id === productId);
            if (!selectedProduct) return;

            modalQty = 1;
            document.getElementById('modal-img').src = selectedProduct.image;
            document.getElementById('modal-vendor-badge').textContent = selectedProduct.vendor;
            document.getElementById('modal-title').textContent = selectedProduct.name;
            document.getElementById('modal-price').textContent = `$${selectedProduct.price} MXN`;
            document.getElementById('modal-desc').textContent = selectedProduct.desc;
            document.getElementById('modal-notes').value = '';
            document.getElementById('modal-qty').textContent = modalQty;

            const optionsList = document.getElementById('modal-options-list');
            if (selectedProduct.options && selectedProduct.options.length > 0) {
                document.getElementById('modal-options-container').classList.remove('hidden');
                optionsList.innerHTML = selectedProduct.options.map(opt => `
                    <label class="flex items-center gap-2 p-2.5 rounded-xl border border-tecno-border hover:bg-tecno-ice cursor-pointer text-xs font-semibold text-tecno-navy">
                        <input type="checkbox" value="${opt}" class="modal-option-checkbox rounded text-tecno-blue focus:ring-tecno-cyan">
                        <span>${opt}</span>
                    </label>
                `).join('');
            } else {
                document.getElementById('modal-options-container').classList.add('hidden');
            }

            updateModalTotalButton();
            const modal = document.getElementById('product-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeProductModal() {
            const modal = document.getElementById('product-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
            selectedProduct = null;
        }

        function changeModalQty(delta) {
            if (modalQty + delta >= 1) {
                modalQty += delta;
                document.getElementById('modal-qty').textContent = modalQty;
                updateModalTotalButton();
            }
        }

        function updateModalTotalButton() {
            if (!selectedProduct) return;
            document.getElementById('modal-total-btn').textContent = `$${selectedProduct.price * modalQty} MXN`;
        }

        function confirmAddToCartFromModal() {
            if (!selectedProduct) return;
            const checkedBoxes = document.querySelectorAll('.modal-option-checkbox:checked');
            const selectedOptions = Array.from(checkedBoxes).map(cb => cb.value);
            const notes = document.getElementById('modal-notes').value.trim();

            addToCart(selectedProduct, modalQty, selectedOptions, notes);
            closeProductModal();
        }

        // 11. CARRITO DE COMPRAS
        function quickAddToCart(productId) {
            const product = products.find(p => p.id === productId);
            if (product) addToCart(product, 1, [], '');
        }

        function addToCart(product, qty, options, notes) {
            const itemKey = `${product.id}-${options.join(',')}-${notes}`;
            const existingIndex = cart.findIndex(item => item.key === itemKey);

            if (existingIndex > -1) {
                cart[existingIndex].qty += qty;
            } else {
                cart.push({
                    key: itemKey,
                    id: product.id,
                    name: product.name,
                    vendor: product.vendor,
                    price: product.price,
                    qty: qty,
                    options: options,
                    notes: notes
                });
            }

            updateCartUI();
            showToast(`Agregado: ${qty}x ${product.name}`);
        }

        function updateCartQty(index, delta) {
            cart[index].qty += delta;
            if (cart[index].qty <= 0) cart.splice(index, 1);
            updateCartUI();
        }

        function updateCartUI() {
            const totalItems = cart.reduce((sum, item) => sum + item.qty, 0);
            const subtotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const total = subtotal > 0 ? subtotal + DELIVERY_FEE : 0;

            document.getElementById('cart-badge').textContent = totalItems;
            document.getElementById('cart-total-header').textContent = `$${total}`;

            const container = document.getElementById('cart-items-container');
            const formSection = document.getElementById('checkout-form-section');
            const footer = document.getElementById('cart-footer');

            if (cart.length === 0) {
                container.innerHTML = `
                    <div class="text-center py-12 space-y-3">
                        <div class="text-5xl">🛍️</div>
                        <h4 class="font-extrabold text-tecno-navy">Tu bolsa Grably está vacía</h4>
                        <p class="text-xs text-slate-500 max-w-xs mx-auto">Agrega comida, bebidas o material escolar y recíbelo en tu edificio del ITZ.</p>
                    </div>
                `;
                formSection.classList.add('hidden');
                footer.classList.add('hidden');
                return;
            }

            formSection.classList.remove('hidden');
            footer.classList.remove('hidden');

            container.innerHTML = cart.map((item, idx) => `
                <div class="bg-tecno-ice p-3.5 rounded-2xl border border-tecno-border flex items-center justify-between gap-3">
                    <div class="flex-1 min-w-0">
                        <span class="text-[10px] font-extrabold text-tecno-blue uppercase">${item.vendor}</span>
                        <h5 class="font-bold text-tecno-navy text-sm truncate">${item.name}</h5>
                        ${item.options.length > 0 ? `<p class="text-[11px] text-slate-500 mt-0.5">+ ${item.options.join(', ')}</p>` : ''}
                        ${item.notes ? `<p class="text-[11px] text-tecno-blue italic mt-0.5">"${item.notes}"</p>` : ''}
                        <p class="font-black text-tecno-navy text-sm mt-1">$${item.price * item.qty} MXN</p>
                    </div>
                    <div class="flex items-center gap-2 bg-white px-2 py-1 rounded-xl border border-tecno-border shadow-sm">
                        <button onclick="updateCartQty(${idx}, -1)" class="w-6 h-6 rounded-lg hover:bg-slate-100 font-bold text-slate-600">-</button>
                        <span class="text-xs font-black w-4 text-center text-tecno-navy">${item.qty}</span>
                        <button onclick="updateCartQty(${idx}, 1)" class="w-6 h-6 rounded-lg hover:bg-slate-100 font-bold text-tecno-blue">+</button>
                    </div>
                </div>
            `).join('');

            document.getElementById('summary-subtotal').textContent = `$${subtotal.toFixed(2)}`;
            document.getElementById('summary-total').textContent = `$${total.toFixed(2)} MXN`;
        }

        function toggleCartDrawer(open) {
            const drawer = document.getElementById('cart-drawer');
            if (open) {
                drawer.classList.remove('hidden');
                updateLocationAndCourierUI();
            } else {
                drawer.classList.add('hidden');
            }
        }

        // 12. CHECKOUT Y SEGUIMIENTO EN VIVO
        function placeOrder() {
            const name = document.getElementById('checkout-name').value.trim();
            const reference = document.getElementById('checkout-reference').value.trim();

            if (!name) {
                showToast('⚠️ Escribe tu nombre para entregar tu pedido');
                return;
            }

            const b = itzBuildings.find(x => x.id === selectedBuildingId) || itzBuildings[0];
            const c = couriers.find(x => x.id === selectedCourierId) || couriers[0];
            const subtotal = cart.reduce((sum, item) => sum + (item.price * item.qty), 0);
            const total = subtotal + DELIVERY_FEE;
            const randomPin = Math.floor(1000 + Math.random() * 9000);

            activeOrder = {
                id: 'GRB-' + Math.floor(100 + Math.random() * 900),
                client: name,
                buildingId: b.id,
                classroomId: selectedClassroomId,
                courierId: c.id,
                courierName: c.name,
                courierInitials: c.initials,
                courierCareer: c.career,
                locationLabel: `${b.name} • Salón ${selectedClassroomId}${reference ? ` (${reference})` : ''}`,
                total: total,
                pin: randomPin,
                step: 1
            };

            localStorage.setItem('grably_tecno_active_order', JSON.stringify(activeOrder));

            cart = [];
            updateCartUI();
            toggleCartDrawer(false);

            const activeBtn = document.getElementById('active-order-btn');
            activeBtn.classList.remove('hidden');
            activeBtn.classList.add('flex');

            updateMapTrackingRoute();
            openTrackingModal();
            startTrackingSimulation();
        }

        function openTrackingModal() {
            if (!activeOrder) return;
            document.getElementById('tracking-dest').textContent = activeOrder.locationLabel;
            document.getElementById('tracking-client').textContent = activeOrder.client;
            document.getElementById('tracking-total').textContent = `$${activeOrder.total} MXN`;
            document.getElementById('delivery-pin').textContent = activeOrder.pin;
            document.getElementById('tracking-courier-avatar').textContent = activeOrder.courierInitials || 'DR';
            document.getElementById('tracking-courier-name').textContent = activeOrder.courierName || 'Diego Ramírez';
            document.getElementById('tracking-courier-career').textContent = activeOrder.courierCareer || 'Ing. Sistemas • ITZ';
            
            updateTrackingVisuals();
            const modal = document.getElementById('tracking-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeTrackingModal() {
            const modal = document.getElementById('tracking-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function startTrackingSimulation() {
            if (trackingInterval) clearInterval(trackingInterval);
            trackingInterval = setInterval(() => {
                if (activeOrder && activeOrder.step < 4) {
                    activeOrder.step++;
                    localStorage.setItem('grably_tecno_active_order', JSON.stringify(activeOrder));
                    updateTrackingVisuals();
                    updateMapTrackingRoute();
                } else {
                    clearInterval(trackingInterval);
                }
            }, 7000);
        }

        function advanceTrackingDemo() {
            if (activeOrder && activeOrder.step < 4) {
                activeOrder.step++;
                localStorage.setItem('grably_tecno_active_order', JSON.stringify(activeOrder));
                updateTrackingVisuals();
                updateMapTrackingRoute();
            }
        }

        function updateTrackingVisuals() {
            if (!activeOrder) return;
            const step = activeOrder.step;

            const titles = {
                1: 'Orden confirmada por el vendedor',
                2: 'Preparando tu pedido en el ITZ...',
                3: `${activeOrder.courierName} va hacia Edificio ${activeOrder.buildingId}`,
                4: `¡Entregado en Salón ${activeOrder.classroomId}!`
            };

            const etas = {
                1: 'Tiempo estimado: 9-11 min',
                2: 'Tiempo estimado: 6-8 min',
                3: 'Tiempo estimado: 2 min',
                4: 'Pedido completado'
            };

            const widths = { 1: '25%', 2: '50%', 3: '75%', 4: '100%' };

            document.getElementById('tracking-status-title').textContent = titles[step];
            document.getElementById('tracking-eta').textContent = etas[step];
            document.getElementById('tracking-step-counter').textContent = `Paso ${step} de 4`;
            document.getElementById('tracking-progress-bar').style.width = widths[step];

            for (let i = 1; i <= 4; i++) {
                const el = document.getElementById(`step-${i}`);
                if (i <= step) {
                    el.className = 'p-2 rounded-xl bg-tecno-ice border border-tecno-cyan text-tecno-navy font-extrabold transition-all';
                } else {
                    el.className = 'p-2 rounded-xl bg-slate-50 border border-slate-200 text-slate-400 font-medium transition-all';
                }
            }

            if (step === 4) {
                document.getElementById('demo-advance-btn').classList.add('hidden');
                document.getElementById('active-order-btn').classList.add('hidden');
                localStorage.removeItem('grably_tecno_active_order');
                showToast(`🎉 ¡Tu pedido Grably llegó al Salón ${activeOrder.classroomId}!`);
            } else {
                document.getElementById('demo-advance-btn').classList.remove('hidden');
            }
        }

        // 13. MODO EMPRENDEDOR ("VENDER EN GRABLY")
        function openEntrepreneurModal() {
            const modal = document.getElementById('entrepreneur-modal');
            modal.classList.remove('hidden');
            modal.classList.add('flex');
        }

        function closeEntrepreneurModal() {
            const modal = document.getElementById('entrepreneur-modal');
            modal.classList.add('hidden');
            modal.classList.remove('flex');
        }

        function publishNewProduct(e) {
            e.preventDefault();
            const vendor = document.getElementById('emp-vendor').value.trim();
            const name = document.getElementById('emp-name').value.trim();
            const price = parseFloat(document.getElementById('emp-price').value);
            const category = document.getElementById('emp-category').value;
            const desc = document.getElementById('emp-desc').value.trim();

            const categoryEmojis = {
                'Comida Rápida': '🍔',
                'Antojitos': '🌮',
                'Bebidas': '🥤',
                'Postres y Snacks': '🍪',
                'Papelería Express': '✏️'
            };

            const newProd = {
                id: Date.now(),
                name: name,
                vendor: vendor,
                category: category,
                price: price,
                rating: 5.0,
                reviews: 1,
                time: '9 min',
                image: '',
                fallbackEmoji: categoryEmojis[category] || '🦅',
                desc: desc,
                options: ['Entrega directa en salón']
            };

            products.unshift(newProd);
            localStorage.setItem('grably_tecno_products', JSON.stringify(products));
            activeCategory = 'Todo';
            renderCategories();
            renderProducts();
            closeEntrepreneurModal();
            e.target.reset();
            showToast(`🚀 ¡"${name}" ya está publicado en Grably!`);
        }

        // 14. TOAST NOTIFICATIONS
        let toastTimeout;
        function showToast(msg) {
            const toast = document.getElementById('toast');
            document.getElementById('toast-message').textContent = msg;
            toast.classList.remove('hidden');
            
            clearTimeout(toastTimeout);
            toastTimeout = setTimeout(() => {
                toast.classList.add('hidden');
            }, 3000);
        }
    </script>
</body>
</html>