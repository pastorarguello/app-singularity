<!DOCTYPE html>
<html lang="es" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Singularidad Prisma Solar: Edición I</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Fuentes: Bree Serif, Nunito Sans y JetBrains Mono -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Bree+Serif&family=JetBrains+Mono:wght@400;600&family=Nunito+Sans:wght@400;600;700;800&display=swap" rel="stylesheet">
    <!-- Font Awesome -->
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">

    <script>
        tailwind.config = {
            theme: {
                extend: {
                    fontFamily: {
                        display: ['Bree Serif', 'serif'],
                        sans: ['Nunito Sans', 'sans-serif'],
                        mono: ['JetBrains Mono', 'monospace'],
                    },
                    colors: {
                        solar: '#ffedd5',
                        tangerine: '#ea580c',
                        espresso: '#2c1810',
                        creamsoft: '#fffaf5',
                        plumdeep: '#4a1d3d',
                        goldwarm: '#d97706'
                    }
                }
            }
        }
    </script>

    <style>
        /* Estética Cálida Editorial / Revista Ilustrada en naranja quemado, ciruela, crema y espresso */
        body {
            background-color: #fffaf5;
            color: #2c1810;
            background-image: radial-gradient(circle at 90% 5%, rgba(234, 88, 12, 0.08), transparent 35%),
                              radial-gradient(circle at 10% 90%, rgba(74, 29, 61, 0.07), transparent 40%);
        }

        .warm-card {
            background: #ffffff;
            border: 1px solid rgba(44, 24, 16, 0.1);
            box-shadow: 0 14px 32px -18px rgba(74, 29, 61, 0.16);
        }

        /* Optimización para guardar / imprimir en .PDF */
        @media print {
            body {
                background: #ffffff !important;
                color: #111827 !important;
            }
            .no-print {
                display: none !important;
            }
            .warm-card {
                box-shadow: none !important;
                border: 1px solid #cbd5e1 !important;
                break-inside: avoid;
            }
            .print-header-i {
                display: block !important;
            }
        }
    </style>
</head>
<body class="antialiased selection:bg-tangerine selection:text-white">

    <!-- Notificación flotante (sin alert) -->
    <div id="toast-i" class="fixed bottom-6 right-6 z-50 transition-all duration-300 opacity-0 translate-y-6 pointer-events-none no-print">
        <div class="bg-plumdeep text-white px-5 py-3 rounded-2xl shadow-2xl flex items-center gap-2.5 text-sm font-semibold">
            <i class="fa-solid fa-sun text-amber-300"></i>
            <span id="toast-i-msg">Listo</span>
        </div>
    </div>

    <!-- Barra de navegación -->
    <header class="sticky top-0 z-40 bg-creamsoft/90 backdrop-blur-md border-b border-espresso/10 no-print">
        <div class="max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 h-16 flex items-center justify-between">
            <a href="#" class="flex items-center gap-2.5">
                <span class="w-9 h-9 rounded-full bg-gradient-to-br from-tangerine to-plumdeep text-white flex items-center justify-center text-sm">
                    <i class="fa-solid fa-sun"></i>
                </span>
                <div class="leading-none">
                    <span class="font-display text-lg text-espresso block">Amanecer<span class="text-tangerine">IA</span></span>
                    <span class="font-mono text-[10px] text-plumdeep/70 uppercase tracking-widest">Edición I • Singularidad</span>
                </div>
            </a>

            <nav class="hidden md:flex items-center gap-6 text-sm font-semibold text-espresso/75">
                <a href="#vision-i" class="hover:text-tangerine transition">Visión</a>
                <a href="#tarjetas-flip" class="hover:text-tangerine transition">3 Claves</a>
                <a href="#musk-i" class="hover:text-tangerine transition">Elon Musk</a>
                <a href="#guion-i" class="hover:text-tangerine transition">Guion (2m)</a>
                <a href="#fuentes-i" class="hover:text-tangerine transition">Fuentes</a>
            </nav>

            <button onclick="exportarPDF_I()" class="bg-tangerine hover:bg-orange-700 text-white font-bold px-4 py-2 rounded-full text-xs sm:text-sm transition flex items-center gap-2 cursor-pointer shadow-md">
                <i class="fa-solid fa-file-pdf"></i>
                <span>Guardar PDF</span>
            </button>
        </div>
    </header>

    <!-- Encabezado exclusivo para PDF -->
    <div class="hidden print-header-i max-w-4xl mx-auto pt-8 pb-4 border-b-2 border-espresso mb-6 px-4">
        <p class="font-mono text-xs uppercase text-slate-600">Investigación • Edición I</p>
        <h1 class="font-display text-3xl mt-1 text-espresso">La Superinteligencia en la Era de la Singularidad</h1>
        <p class="text-sm text-slate-700 mt-1">Investigación sobre automejora autónoma de la IA, postura de Elon Musk y fuentes bibliográficas.</p>
    </div>

    <!-- Portada -->
    <section class="py-14 sm:py-22 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="grid grid-cols-1 lg:grid-cols-12 gap-10 items-center">
            <div class="lg:col-span-7 space-y-6">
                <span class="inline-flex items-center gap-2 px-3.5 py-1 rounded-full bg-solar text-tangerine font-mono text-xs font-bold">
                    <i class="fa-solid fa-sparkles"></i>
                    <span>HORIZONTE CERCANO • SUPERINTELIGENCIA</span>
                </span>

                <h1 class="font-display text-4xl sm:text-5xl lg:text-6xl text-espresso leading-[1.08]">
                    La Superinteligencia en la Era de la <span class="text-tangerine">Singularidad</span>
                </h1>

                <p class="text-base sm:text-lg text-espresso/80 leading-relaxed">
                    Imagina el instante exacto en que la Inteligencia Artificial deja de ser una simple herramienta programada por nosotros y se vuelve tan avanzada que logra <strong>mejorarse a sí misma sin ayuda humana</strong>, creando una <strong>Superinteligencia</strong> millones de veces más lista que todas las mentes de la Tierra juntas.
                </p>

                <div class="flex flex-wrap gap-3 pt-2 no-print">
                    <a href="#vision-i" class="px-6 py-3 rounded-full bg-plumdeep hover:bg-purple-950 text-white font-bold text-sm transition flex items-center gap-2">
                        <span>Explorar Tema</span>
                        <i class="fa-solid fa-arrow-down text-xs text-amber-300"></i>
                    </a>
                    <a href="#guion-i" class="px-6 py-3 rounded-full warm-card hover:border-tangerine text-espresso font-bold text-sm transition flex items-center gap-2">
                        <i class="fa-solid fa-microphone-lines text-tangerine"></i>
                        <span>Guion Avatar (≤ 2 min)</span>
                    </a>
                </div>
            </div>

            <div class="lg:col-span-5">
                <div class="warm-card rounded-3xl p-7 bg-gradient-to-br from-white to-solar/40 space-y-4">
                    <div class="flex items-center justify-between border-b border-espresso/10 pb-3">
                        <span class="font-mono text-xs font-bold uppercase text-plumdeep">En una sola mirada</span>
                        <i class="fa-solid fa-compass text-tangerine"></i>
                    </div>
                    <p class="text-sm text-espresso/85 leading-relaxed">
                        <strong>1. Transición:</strong> la IA deja de esperar mejoras manuales de los humanos.
                    </p>
                    <p class="text-sm text-espresso/85 leading-relaxed">
                        <strong>2. Escala:</strong> emerge una inteligencia millones de veces superior al intelecto colectivo de la Tierra.
                    </p>
                    <p class="text-sm text-espresso/85 leading-relaxed">
                        <strong>3. Presente:</strong> empresarios como Elon Musk advierten que este avance ya ha llegado.
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- 01. Visión General -->
    <section id="vision-i" class="py-12 sm:py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="mb-8 text-center max-w-2xl mx-auto">
            <span class="font-mono text-xs text-tangerine font-bold uppercase tracking-widest">01 • Concepto Central</span>
            <h2 class="font-display text-3xl sm:text-4xl text-espresso mt-1">¿Por qué cambia todo la Singularidad?</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-6">
            <div class="warm-card rounded-3xl p-6 space-y-3">
                <div class="w-11 h-11 rounded-2xl bg-solar text-tangerine flex items-center justify-center text-lg">
                    <i class="fa-solid fa-wand-magic-sparkles"></i>
                </div>
                <h3 class="font-display text-xl text-espresso">De herramienta a creador</h3>
                <p class="text-sm text-espresso/75 leading-relaxed">
                    Deja de ser software limitado a órdenes humanas para convertirse en un sistema capaz de proponer y aplicar mejoras sobre sí mismo.
                </p>
            </div>

            <div class="warm-card rounded-3xl p-6 space-y-3">
                <div class="w-11 h-11 rounded-2xl bg-plumdeep/10 text-plumdeep flex items-center justify-center text-lg">
                    <i class="fa-solid fa-infinity"></i>
                </div>
                <h3 class="font-display text-xl text-espresso">Crecimiento acelerado</h3>
                <p class="text-sm text-espresso/75 leading-relaxed">
                    Al mejorarse sin ayuda humana, cada generación de IA reduce el tiempo necesario para diseñar una versión todavía más inteligente.
                </p>
            </div>

            <div class="warm-card rounded-3xl p-6 space-y-3">
                <div class="w-11 h-11 rounded-2xl bg-solar text-tangerine flex items-center justify-center text-lg">
                    <i class="fa-solid fa-earth-americas"></i>
                </div>
                <h3 class="font-display text-xl text-espresso">Superinteligencia</h3>
                <p class="text-sm text-espresso/75 leading-relaxed">
                    Una mente artificial millones de veces más lista que todas las mentes de la Tierra juntas, transformando la ciencia y la vida diaria.
                </p>
            </div>
        </div>
    </section>

    <!-- 02. Tarjetas Interactivas de Revelación -->
    <section id="tarjetas-flip" class="py-12 sm:py-16 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 no-print">
        <div class="text-center mb-8">
            <span class="font-mono text-xs text-plumdeep font-bold uppercase tracking-widest">02 • Interacción</span>
            <h2 class="font-display text-2xl sm:text-3xl text-espresso mt-1">Haz clic en cada tarjeta para revelar la clave</h2>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-3 gap-5">
            <button onclick="revelarClave(0)" class="warm-card rounded-3xl p-6 text-left hover:border-tangerine transition cursor-pointer">
                <span class="font-mono text-xs font-bold text-tangerine uppercase">Clave 01</span>
                <h3 class="font-display text-xl text-espresso mt-1">¿Qué es la automejora?</h3>
                <p id="clave-0" class="hidden text-sm text-espresso/80 mt-3 pt-3 border-t border-espresso/10 leading-relaxed">
                    Es la capacidad de una IA para revisar su propio código, detectar fallos y perfeccionar su diseño sin esperar programación humana.
                </p>
                <span id="clave-hint-0" class="text-xs font-semibold text-plumdeep mt-3 inline-block">Toca para ver respuesta →</span>
            </button>

            <button onclick="revelarClave(1)" class="warm-card rounded-3xl p-6 text-left hover:border-tangerine transition cursor-pointer">
                <span class="font-mono text-xs font-bold text-tangerine uppercase">Clave 02</span>
                <h3 class="font-display text-xl text-espresso mt-1">¿Qué tan lista sería?</h3>
                <p id="clave-1" class="hidden text-sm text-espresso/80 mt-3 pt-3 border-t border-espresso/10 leading-relaxed">
                    Millones de veces más lista que todas las mentes de la Tierra juntas, con velocidad y capacidad analítica fuera de escala humana.
                </p>
                <span id="clave-hint-1" class="text-xs font-semibold text-plumdeep mt-3 inline-block">Toca para ver respuesta →</span>
            </button>

            <button onclick="revelarClave(2)" class="warm-card rounded-3xl p-6 text-left hover:border-tangerine transition cursor-pointer">
                <span class="font-mono text-xs font-bold text-tangerine uppercase">Clave 03</span>
                <h3 class="font-display text-xl text-espresso mt-1">¿Cuál es nuestro reto?</h3>
                <p id="clave-2" class="hidden text-sm text-espresso/80 mt-3 pt-3 border-t border-espresso/10 leading-relaxed">
                    Alinear esta Superinteligencia con los valores, la seguridad y el bienestar de toda la humanidad desde hoy.
                </p>
                <span id="clave-hint-2" class="text-xs font-semibold text-plumdeep mt-3 inline-block">Toca para ver respuesta →</span>
            </button>
        </div>
    </section>

    <!-- 03. Postura de Elon Musk -->
    <section id="musk-i" class="py-12 sm:py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8">
        <div class="bg-plumdeep text-white rounded-3xl p-8 sm:p-12 grid grid-cols-1 lg:grid-cols-12 gap-8 items-center">
            <div class="lg:col-span-8 space-y-4">
                <span class="font-mono text-xs text-amber-300 uppercase tracking-widest">03 • Contexto Actual</span>
                <h2 class="font-display text-3xl sm:text-4xl">Elon Musk: “Este avance ha llegado”</h2>
                <p class="text-white/85 text-sm sm:text-base leading-relaxed">
                    Según empresarios tecnológicos como <strong>Elon Musk</strong>, el avance hacia la Singularidad ya está aquí. El crecimiento acelerado de la capacidad de cómputo y el surgimiento de sistemas cada vez más autónomos confirman que esta transformación ya no es solo una teoría del futuro.
                </p>
            </div>
            <div class="lg:col-span-4 bg-white/10 border border-white/20 rounded-2xl p-6 space-y-2.5 text-sm">
                <p><i class="fa-solid fa-check text-amber-300 mr-2"></i>Cómputo a escala masiva</p>
                <p><i class="fa-solid fa-check text-amber-300 mr-2"></i>Sistemas más autónomos</p>
                <p><i class="fa-solid fa-check text-amber-300 mr-2"></i>Ética y seguridad urgentes</p>
            </div>
        </div>
    </section>

    <!-- 04. Guion para Avatar con Voz Clonada (Máx. 2 Minutos) -->
    <section id="guion-i" class="py-12 sm:py-16 max-w-5xl mx-auto px-4 sm:px-6 lg:px-8 no-print">
        <div class="flex flex-col sm:flex-row sm:items-center justify-between gap-4 mb-6">
            <div>
                <span class="font-mono text-xs text-tangerine font-bold uppercase tracking-widest">04 • Video con Avatar</span>
                <h2 class="font-display text-2xl sm:text-3xl text-espresso mt-1">Guion para Voz Clonada (Máx. 2 Min)</h2>
                <p class="text-xs sm:text-sm text-espresso/70 mt-1">
                    Duración estimada: ~1 minuto 40 segundos. Ideal para acompañar con imágenes y videos de apoyo.
                </p>
            </div>
            <button onclick="copiarGuionI()" class="bg-tangerine hover:bg-orange-700 text-white font-bold px-5 py-2.5 rounded-full text-xs sm:text-sm transition flex items-center gap-2 self-start sm:self-auto cursor-pointer">
                <i class="fa-regular fa-copy"></i>
                <span>Copiar Guion</span>
            </button>
        </div>

        <div id="texto-guion-i" class="warm-card rounded-3xl p-6 sm:p-8 space-y-4 text-sm sm:text-base text-espresso/85 leading-relaxed">
            <p><strong class="font-mono text-tangerine">[0:00 - 0:25]</strong> Imagina un momento en el futuro cercano llamado la Singularidad: el instante exacto en que la Inteligencia Artificial deja de ser una simple herramienta y comienza a mejorarse a sí misma sin ayuda humana.</p>
            <p><strong class="font-mono text-tangerine">[0:25 - 0:55]</strong> Con cada ciclo de automejora, su inteligencia se dispara. Así surge una Superinteligencia millones de veces más lista que todas las mentes de la Tierra juntas.</p>
            <p><strong class="font-mono text-tangerine">[0:55 - 1:25]</strong> Según empresarios tecnológicos como Elon Musk, este avance ya ha llegado. Esto abre grandes oportunidades en ciencia y tecnología, pero también nos exige garantizar que actúe a favor de la humanidad.</p>
            <p><strong class="font-mono text-tangerine">[1:25 - 1:40]</strong> Comprender la Singularidad hoy es la clave para prepararnos para el futuro que ya comenzó.</p>
        </div>
    </section>

    <!-- 05. Fuentes de Información -->
    <section id="fuentes-i" class="py-12 sm:py-16 max-w-6xl mx-auto px-4 sm:px-6 lg:px-8 border-t border-espresso/15">
        <div class="mb-6">
            <span class="font-mono text-xs text-plumdeep font-bold uppercase tracking-widest">05 • Referencias</span>
            <h2 class="font-display text-2xl sm:text-3xl text-espresso mt-1">Fuentes de Información</h2>
            <p class="text-xs sm:text-sm text-espresso/70 mt-1">Incluidas automáticamente al exportar o guardar como .PDF.</p>
        </div>

        <div class="grid grid-cols-1 md:grid-cols-2 gap-4 text-sm text-espresso/85">
            <div class="warm-card p-4 rounded-2xl">
                <strong>1.</strong> Bostrom, N. (2014). <em>Superintelligence: Paths, Dangers, Strategies</em>. Oxford University Press.
            </div>
            <div class="warm-card p-4 rounded-2xl">
                <strong>2.</strong> Vinge, V. (1993). <em>The Coming Technological Singularity</em>. NASA / Vision-21 Symposium.
            </div>
            <div class="warm-card p-4 rounded-2xl">
                <strong>3.</strong> Kurzweil, R. (2005 / 2024). <em>The Singularity Is Near</em> y <em>The Singularity Is Nearer</em>. Viking.
            </div>
            <div class="warm-card p-4 rounded-2xl">
                <strong>4.</strong> Good, I. J. (1965). <em>Speculations Concerning the First Ultraintelligent Machine</em>. Advances in Computers.
            </div>
            <div class="warm-card p-4 rounded-2xl md:col-span-2">
                <strong>5.</strong> Musk, E. y reportes recientes sobre cómputo, IA avanzada y transición hacia la Superinteligencia (2024–2026).
            </div>
        </div>
    </section>

    <footer class="py-8 text-center text-xs font-mono text-espresso/60 no-print">
        AmanecerIA • La Superinteligencia en la Era de la Singularidad (Edición I)
    </footer>

    <script>
        function avisarI(msg) {
            const box = document.getElementById('toast-i');
            const txt = document.getElementById('toast-i-msg');
            txt.textContent = msg;
            box.classList.remove('opacity-0', 'translate-y-6');
            setTimeout(() => {
                box.classList.add('opacity-0', 'translate-y-6');
            }, 3000);
        }

        function exportarPDF_I() {
            avisarI('Preparando documento para guardar en .PDF...');
            setTimeout(() => {
                window.print();
            }, 350);
        }

        function copiarGuionI() {
            const texto = document.getElementById('texto-guion-i').innerText;
            const area = document.createElement('textarea');
            area.value = texto;
            area.style.position = 'fixed';
            area.style.opacity = '0';
            document.body.appendChild(area);
            area.select();
            try {
                document.execCommand('copy');
                avisarI('Guion copiado para tu avatar.');
            } catch (e) {
                avisarI('No se pudo copiar el guion.');
            }
            document.body.removeChild(area);
        }

        function revelarClave(idx) {
            const p = document.getElementById(`clave-${idx}`);
            const hint = document.getElementById(`clave-hint-${idx}`);
            const oculto = p.classList.contains('hidden');
            p.classList.toggle('hidden', !oculto);
            hint.textContent = oculto ? 'Toca para ocultar' : 'Toca para ver respuesta →';
        }
    </script>
</body>
</html>