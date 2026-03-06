<!DOCTYPE html>
<html lang="en-GB" data-theme="dark">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Decode AI | Starter Kit</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.0.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Plus+Jakarta+Sans:wght@300;400;600;800&display=swap');

        :root {
            /* Smooth Transitions */
            --transition: all 0.4s cubic-bezier(0.4, 0, 0.2, 1);
            
            /* Dark Mode (Default) */
            --bg-main: #050505;
            --bg-card: rgba(255, 255, 255, 0.03);
            --border: rgba(255, 255, 255, 0.08);
            --text-main: #e2e8f0;
            --text-muted: #94a3b8;
            --banner: rgba(15, 23, 42, 0.9);
            --accent: #3b82f6;
        }

        [data-theme="light"] {
            --bg-main: #f8fafc;
            --bg-card: #ffffff;
            --border: rgba(0, 0, 0, 0.06);
            --text-main: #0f172a;
            --text-muted: #64748b;
            --banner: rgba(255, 255, 255, 0.85);
            --accent: #2563eb;
        }

        body {
            background-color: var(--bg-main);
            color: var(--text-main);
            font-family: 'Plus Jakarta Sans', sans-serif;
            transition: var(--transition);
            overflow-x: hidden;
        }

        /* DYNAMIC GLASS CARD */
        .glass-card {
            background: var(--bg-card);
            border: 1px solid var(--border);
            backdrop-filter: blur(12px);
            border-radius: 24px;
            transition: var(--transition);
        }
        .glass-card:hover {
            border-color: var(--accent);
            transform: translateY(-5px);
        }

        /* TOP BANNER & CANVAS */
        .hero-banner {
            position: fixed;
            top: 0; width: 100%; height: 60px;
            background: var(--banner);
            backdrop-filter: blur(20px);
            border-bottom: 1px solid var(--border);
            z-index: 1000;
            transition: var(--transition);
        }

        #bannerCanvas {
            position: absolute;
            inset: 0;
            pointer-events: none;
            opacity: 0.5;
        }

        /* CAROUSEL ANIMATION */
        .carousel-track {
            display: inline-block;
            white-space: nowrap;
            animation: scroll 35s linear infinite;
        }
        @keyframes scroll {
            from { transform: translateX(0); }
            to { transform: translateX(-50%); }
        }

        /* THEME TOGGLE BUTTON */
        .theme-btn {
            background: var(--bg-card);
            border: 1px solid var(--border);
            color: var(--text-main);
            padding: 6px 16px;
            border-radius: 99px;
            font-size: 11px;
            font-weight: 800;
            text-transform: uppercase;
            cursor: pointer;
            transition: var(--transition);
        }
        .theme-btn:hover { border-color: var(--accent); }

        /* REVEAL ON SCROLL */
        .reveal {
            opacity: 0;
            transform: translateY(30px);
            transition: all 0.8s ease-out;
        }
        .reveal.active {
            opacity: 1;
            transform: translateY(0);
        }

        .popup-overlay {
            position: fixed; inset: 0; background: rgba(0,0,0,0.7);
            backdrop-filter: blur(10px); display: none; z-index: 9999;
            align-items: center; justify-content: center;
        }
    </style>
</head>
<body>

    <header class="hero-banner flex items-center px-6">
        <canvas id="bannerCanvas"></canvas>
        <div class="flex items-center gap-4 z-10">
            <span class="font-black text-xl text-blue-500">D.</span>
        </div>

        <div class="flex-grow overflow-hidden z-10 mx-8">
            <div class="carousel-track font-bold text-[10px] uppercase tracking-widest opacity-70">
                <span class="mx-10">🚀 Decode AI Starter Kit: Your blueprint to digital wealth •</span>
                <span class="mx-10">🔥 Affiliate Links, Side Hustles, and Automation hacks •</span>
                <span class="mx-10">💡 Tools, Templates, and Resources for Creators •</span>
                <span class="mx-10">🚀 Decode AI Starter Kit: Your blueprint to digital wealth •</span>
            </div>
        </div>

        <button onclick="toggleTheme()" class="theme-btn z-10" id="themeBtn">
            <i class="fas fa-sun mr-2"></i> Light Mode
        </button>
    </header>

    <main class="pt-40 px-6 max-w-5xl mx-auto">
        
        <section class="text-center mb-32 reveal">
            <h1 class="text-5xl md:text-7xl font-extrabold mb-8 tracking-tighter leading-tight">
                THE ULTIMATE <br><span class="text-transparent bg-clip-text bg-gradient-to-r from-blue-400 to-cyan-500">MONEY BLUEPRINT.</span>
            </h1>
            <p class="text-muted text-lg max-w-2xl mx-auto mb-10">
                Artificial Intelligence is a tool for side hustlers and creators. Start your execution today with our curated workflows.
            </p>
            <div class="flex flex-wrap justify-center gap-4">
                <button onclick="openPopup()" class="bg-blue-600 text-white px-8 py-4 rounded-2xl font-bold hover:scale-105 transition shadow-lg">Get Starter Kit</button>
                <a href="#tools" class="glass-card px-8 py-4 rounded-2xl font-bold">Explore Tools</a>
            </div>
        </section>

        <section id="tools" class="grid grid-cols-1 md:grid-cols-3 gap-6 mb-32">
            <div class="glass-card p-8 reveal">
                <div class="w-12 h-12 bg-blue-500/20 rounded-xl flex items-center justify-center mb-6 text-blue-500">
                    <i class="fas fa-robot text-xl"></i>
                </div>
                <h3 class="font-bold text-xl mb-2">ChatGPT</h3>
                <p class="text-muted text-sm">Draft SEO blogs and automate your affiliate scripts.</p>
            </div>
            <div class="glass-card p-8 reveal" style="transition-delay: 100ms;">
                <div class="w-12 h-12 bg-purple-500/20 rounded-xl flex items-center justify-center mb-6 text-purple-500">
                    <i class="fas fa-wand-magic-sparkles text-xl"></i>
                </div>
                <h3 class="font-bold text-xl mb-2">Canva AI</h3>
                <p class="text-muted text-sm">Instant eBook covers and viral social media assets.</p>
            </div>
            <div class="glass-card p-8 reveal" style="transition-delay: 200ms;">
                <div class="w-12 h-12 bg-green-500/20 rounded-xl flex items-center justify-center mb-6 text-green-500">
                    <i class="fas fa-volume-up text-xl"></i>
                </div>
                <h3 class="font-bold text-xl mb-2">ElevenLabs</h3>
                <p class="text-muted text-sm">Narrate your content with high-fidelity AI voices.</p>
            </div>
        </section>

        <section class="py-20 border-t border-white/5 reveal">
            <h2 class="text-3xl font-black mb-12 uppercase tracking-tighter">Income <span class="text-blue-500">Models</span></h2>
            <div class="grid grid-cols-1 md:grid-cols-2 gap-4">
                <div class="glass-card p-6 flex items-center gap-4">
                    <i class="fas fa-check-circle text-blue-500"></i>
                    <span class="font-bold text-sm">AI Blogging & SEO Articles</span>
                </div>
                <div class="glass-card p-6 flex items-center gap-4">
                    <i class="fas fa-check-circle text-blue-500"></i>
                    <span class="font-bold text-sm">Faceless Video Monetization</span>
                </div>
                <div class="glass-card p-6 flex items-center gap-4">
                    <i class="fas fa-check-circle text-blue-500"></i>
                    <span class="font-bold text-sm">Digital Product Design</span>
                </div>
                <div class="glass-card p-6 flex items-center gap-4">
                    <i class="fas fa-check-circle text-blue-500"></i>
                    <span class="font-bold text-sm">AI Prompt Engineering Kits</span>
                </div>
            </div>
        </section>
    </main>

    <footer class="py-20 text-center opacity-50 text-[10px] font-bold uppercase tracking-widest">
        Support: 0549757544 | Debeatzgh Digital Node
    </footer>

    <div id="popup" class="popup-overlay" onclick="closePopup()">
        <div class="glass-card p-10 max-w-lg w-full m-6 relative" onclick="event.stopPropagation()">
            <h2 class="text-2xl font-black mb-4 text-blue-500">Decoder Priority Access</h2>
            <p class="text-muted text-sm mb-6">Redirecting to the passion-to-profit blueprint. Check your connection to ensure the node is active.</p>
            <a href="https://wa.me/233549757544" class="block w-full bg-blue-600 text-white text-center py-4 rounded-xl font-bold">Initialize Download</a>
        </div>
    </div>

    <script>
        // THEME ENGINE
        function toggleTheme() {
            const body = document.documentElement;
            const btn = document.getElementById('themeBtn');
            const current = body.getAttribute('data-theme');
            
            if (current === 'dark') {
                body.setAttribute('data-theme', 'light');
                btn.innerHTML = '<i class="fas fa-moon mr-2"></i> Dark Mode';
                initCanvas('#2563eb'); // Blue dots for light mode
            } else {
                body.setAttribute('data-theme', 'dark');
                btn.innerHTML = '<i class="fas fa-sun mr-2"></i> Light Mode';
                initCanvas('#3b82f6'); // Lighter blue for dark mode
            }
        }

        // CANVAS PARTICLES
        const canvas = document.getElementById('bannerCanvas');
        const ctx = canvas.getContext('2d');
        let dots = [];
        let dotColor = '#3b82f6';

        function initCanvas(color) {
            dotColor = color || dotColor;
            canvas.width = window.innerWidth;
            canvas.height = 60;
            dots = Array.from({length: 40}, () => ({
                x: Math.random() * canvas.width,
                y: Math.random() * canvas.height,
                vx: (Math.random() - 0.5) * 0.4,
                vy: (Math.random() - 0.5) * 0.4
            }));
        }

        function animate() {
            ctx.clearRect(0, 0, canvas.width, canvas.height);
            ctx.fillStyle = dotColor;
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

        window.addEventListener('resize', () => initCanvas());
        initCanvas();
        animate();

        // SCROLL REVEAL
        window.addEventListener("scroll", () => {
            document.querySelectorAll(".reveal").forEach(r => {
                if (r.getBoundingClientRect().top < window.innerHeight - 100) r.classList.add("active");
            });
        });

        function openPopup() { document.getElementById('popup').style.display = 'flex'; }
        function closePopup() { document.getElementById('popup').style.display = 'none'; }
    </script>
</body>
</html>
