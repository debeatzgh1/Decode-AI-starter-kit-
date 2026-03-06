
<html lang="en-GB">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Decode AI | Starter Kit</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap');

        :root {
            --banner-bg: rgba(15, 23, 42, 0.85);
            --accent: #3b82f6;
            --glass: rgba(255, 255, 255, 0.03);
            --glass-border: rgba(255, 255, 255, 0.1);
        }

        [data-theme="light"] {
            --banner-bg: rgba(255, 255, 255, 0.9);
            --page-bg: #f8fafc;
            --glass: rgba(15, 23, 42, 0.03);
            --glass-border: rgba(15, 23, 42, 0.1);
        }

        body {
            background-color: #050505;
            color: #e2e8f0;
            font-family: 'Plus Jakarta Sans', sans-serif;
            overflow-x: hidden;
            scroll-behavior: smooth;
        }

        /* LIVE CANVAS BANNER */
        .hero-banner {
            position: relative;
            height: 60px;
            background: var(--banner-bg);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--glass-border);
            z-index: 1000;
        }

        #bannerCanvas {
            position: absolute;
            inset: 0;
            pointer-events: none;
            opacity: 0.4;
        }

        /* CAROUSEL */
        .carousel-track {
            display: inline-block;
            white-space: nowrap;
            animation: scroll 35s linear infinite;
        }
        @keyframes scroll {
            from { transform: translateX(0); }
            to { transform: translateX(-50%); }
        }

        /* LAZY LOAD ANIMATION */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease-out;
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        /* MODAL POPUP */
        .popup-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.8);
            backdrop-filter: blur(10px); display: none; z-index: 9999;
            align-items: center; justify-content: center;
        }

        .glass-card {
            background: var(--glass);
            border: 1px solid var(--glass-border);
            backdrop-filter: blur(10px);
            border-radius: 24px;
        }
    </style>
</head>
<body>

    <header class="hero-banner fixed top-0 w-full flex items-center px-6 overflow-hidden">
        <canvas id="bannerCanvas"></canvas>
        <div class="flex items-center gap-4 z-10 shrink-0">
            <span class="font-black text-xl text-blue-500">D.</span>
            <div class="h-6 w-[1px] bg-white/10"></div>
        </div>

        <div class="flex-grow overflow-hidden z-10 mx-8">
            <div class="carousel-track font-bold text-[10px] uppercase tracking-widest text-gray-400">
                <span class="mx-10">🚀 Decode AI Starter Kit: Your blueprint to digital wealth •</span>
                <span class="mx-10">🔥 Affiliate Links, Side Hustles, and Automation hacks •</span>
                <span class="mx-10">💡 Tools, Templates, and Resources for Creators •</span>
                <span class="mx-10">🚀 Decode AI Starter Kit: Your blueprint to digital wealth •</span>
                <span class="mx-10">🔥 Affiliate Links, Side Hustles, and Automation hacks •</span>
            </div>
        </div>

        <button onclick="toggleTheme()" class="z-10 bg-white/5 border border-white/10 px-4 py-1.5 rounded-full text-[10px] font-bold uppercase tracking-tighter hover:border-blue-500 transition">
            <i class="fas fa-moon mr-2"></i> Theme
        </button>
    </header>

    <main class="pt-40 px-6 max-w-5xl mx-auto">
        <section class="text-center mb-32 reveal">
            <h1 class="text-5xl md:text-7xl font-extrabold mb-8 tracking-tighter leading-tight">
                THE ULTIMATE <br><span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-500">MONEY BLUEPRINT.</span>
            </h1>
            <p class="text-gray-500 text-lg max-w-2xl mx-auto mb-10">
                Artificial Intelligence is no longer futuristic. It’s a tool for side hustlers, students, and founders to gain an unfair advantage.
            </p>
            <div class="flex flex-wrap justify-center gap-4">
                <button onclick="openPopup('starter')" class="bg-blue-600 text-white px-8 py-4 rounded-2xl font-bold hover:scale-105 transition shadow-lg shadow-blue-500/20">Access Kit</button>
                <a href="#workflow" class="glass-card px-8 py-4 rounded-2xl font-bold">View Workflow</a>
            </div>
        </section>

        <section class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-32">
            <div class="glass-card p-8 reveal">
                <div class="w-12 h-12 bg-blue-500/20 rounded-xl flex items-center justify-center mb-6 text-blue-500">
                    <i class="fas fa-brain"></i>
                </div>
                <h3 class="text-xl font-bold mb-3">ChatGPT</h3>
                <p class="text-gray-500 text-sm">Automate blog outlines, affiliate descriptions, and script writing.</p>
            </div>
            <div class="glass-card p-8 reveal" style="transition-delay: 100ms;">
                <div class="w-12 h-12 bg-purple-500/20 rounded-xl flex items-center justify-center mb-6 text-purple-500">
                    <i class="fas fa-palette"></i>
                </div>
                <h3 class="text-xl font-bold mb-3">Canva AI</h3>
                <p class="text-gray-500 text-sm">Design eBook covers and social media content in seconds.</p>
            </div>
            <div class="glass-card p-8 reveal" style="transition-delay: 200ms;">
                <div class="w-12 h-12 bg-green-500/20 rounded-xl flex items-center justify-center mb-6 text-green-500">
                    <i class="fas fa-microphone"></i>
                </div>
                <h3 class="text-xl font-bold mb-3">ElevenLabs</h3>
                <p class="text-gray-500 text-sm">The world's best AI voices for your YouTube & course content.</p>
            </div>
        </section>

        <section id="workflow" class="py-20 border-t border-white/5 reveal">
            <h2 class="text-3xl font-black mb-12 uppercase tracking-tighter">Turn AI Into <span class="text-blue-500">Income</span></h2>
            <div class="space-y-4">
                <div class="glass-card p-6 flex justify-between items-center group cursor-pointer hover:bg-blue-500/5">
                    <div class="flex gap-4 items-center">
                        <span class="text-blue-500 font-mono">01</span>
                        <h4 class="font-bold">AI Blogging & Affiliate Marketing</h4>
                    </div>
                    <i class="fas fa-chevron-right text-gray-700 group-hover:text-blue-500 transition"></i>
                </div>
                <div class="glass-card p-6 flex justify-between items-center group cursor-pointer hover:bg-blue-500/5">
                    <div class="flex gap-4 items-center">
                        <span class="text-blue-500 font-mono">02</span>
                        <h4 class="font-bold">AI Prompt Selling (Gumroad/Paystack)</h4>
                    </div>
                    <i class="fas fa-chevron-right text-gray-700 group-hover:text-blue-500 transition"></i>
                </div>
                <div class="glass-card p-6 flex justify-between items-center group cursor-pointer hover:bg-blue-500/5">
                    <div class="flex gap-4 items-center">
                        <span class="text-blue-500 font-mono">03</span>
                        <h4 class="font-bold">Faceless Video Automation</h4>
                    </div>
                    <i class="fas fa-chevron-right text-gray-700 group-hover:text-blue-500 transition"></i>
                </div>
            </div>
        </section>
    </main>

    <div id="popup" class="popup-overlay" onclick="closePopup(event)">
        <div class="glass-card p-10 max-w-lg w-full m-6 relative" onclick="event.stopPropagation()">
            <button onclick="closePopup()" class="absolute top-6 right-6 text-gray-500 hover:text-white"><i class="fas fa-times"></i></button>
            <h2 class="text-2xl font-black mb-4">The Decoder's Secret</h2>
            <p class="text-gray-500 text-sm mb-6">
                You've taken the first step toward the **Decode AI Starter Kit**. This curated system includes automation setups and prompts you can start using today.
            </p>
            <div class="space-y-3 mb-8">
                <div class="bg-white/5 p-4 rounded-xl border border-white/5 text-xs">
                    <span class="text-blue-400 font-bold uppercase">Prompt Framework:</span><br>
                    Act as [role] + Create [output] + For [audience]
                </div>
            </div>
            <a href="https://wa.me/233549757544" class="block text-center bg-blue-600 text-white py-4 rounded-xl font-bold">Claim Full Guide</a>
        </div>
    </div>

    <script>
        // CANVAS ANIMATION
        const canvas = document.getElementById('bannerCanvas');
        const ctx = canvas.getContext('2d');
        let dots = [];

        function initCanvas() {
            canvas.width = window.innerWidth;
            canvas.height = 60;
            dots = Array.from({length: 50}, () => ({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                vx: (Math.random() - 0.5) * 0.5,
                vy: (Math.random() - 0.5) * 0.5
            }));
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = '#3b82f6';
            dots.forEach(d => {
                d.x += d.vx; d.y += d.vy;
                if(d.x < 0 || d.x > canvas.width) d.vx *= -1;
                if(d.y < 0 || d.y > canvas.height) d.vy *= -1;
                ctx.beginPath();
                ctx.arc(d.x, d.y, 1, 0, Math.PI * 2);
                ctx.fill();
            });
            requestAnimationFrame(animate);
        }

        window.addEventListener('resize', initCanvas);
        initCanvas();
        animate();

        // REVEAL ON SCROLL
        function reveal() {
            var reveals = document.querySelectorAll(".reveal");
            reveals.forEach(r => {
                var windowHeight = window.innerHeight;
                var elementTop = r.getBoundingClientRect().top;
                if (elementTop < windowHeight - 100) r.classList.add("active");
            });
        }
        window.addEventListener("scroll", reveal);
        reveal(); // Initial check

        // THEME & POPUP
        function toggleTheme() {
            const body = document.documentElement;
            const isDark = body.getAttribute('data-theme') === 'dark';
            body.setAttribute('data-theme', isDark ? 'light' : 'dark');
        }

        function openPopup(id) {
            document.getElementById('popup').style.display = 'flex';
        }

        function closePopup(e) {
            document.getElementById('popup').style.display = 'none';
        }
    </script>
</body>
</html>
