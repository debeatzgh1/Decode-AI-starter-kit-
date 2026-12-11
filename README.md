<style>
        :root {
            --gh-bg: #0d1117;
            --gh-border: #30363d;
            --hustle-accent: #238636;
            --text-gray: #8b949e;
        }

        /* 1. Slim Top Overlay Banner */
        .mini-hustle-card {
            position: fixed;
            top: 10px; /* Positioned at the top */
            left: 50%;
            transform: translateX(-50%);
            width: 90%;
            max-width: 450px; /* Narrower for a cleaner look */
            background: var(--gh-bg);
            border: 1px solid var(--gh-border);
            border-radius: 8px; /* Slightly sharper professional corners */
            padding: 10px 15px;
            cursor: pointer;
            box-shadow: 0 4px 20px rgba(0,0,0,0.6);
            z-index: 1000;
            overflow: hidden;
            display: flex;
            align-items: center;
            gap: 12px;
            animation: borderPulse 4s infinite;
        }

        @keyframes borderPulse {
            0% { border-color: var(--gh-border); }
            50% { border-color: var(--hustle-accent); box-shadow: 0 0 10px rgba(35, 134, 54, 0.2); }
            100% { border-color: var(--gh-border); }
        }

        /* 2. Compact Auto-Slide Content */
        .slide-container {
            flex-grow: 1;
        }

        .slide-text {
            display: none;
            font-size: 0.8rem; /* Smaller font for top overlay */
            line-height: 1.2;
            color: white;
            animation: fadeSlide 0.5s ease;
        }

        .slide-text.active { display: block; }

        @keyframes fadeSlide {
            from { opacity: 0; transform: translateY(-5px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .hustle-tag {
            background: var(--hustle-accent);
            color: white;
            font-size: 0.65rem;
            font-weight: bold;
            padding: 2px 6px;
            border-radius: 4px;
            text-transform: uppercase;
            white-space: nowrap;
        }

        /* 3. Full-Screen Iframe Overlay */
        #iframe-overlay {
            position: fixed;
            top: 0; left: 0; 
            width: 100%; height: 100%;
            background: rgba(0,0,0,0.9);
            display: none;
            justify-content: center;
            align-items: center;
            z-index: 9999;
            backdrop-filter: blur(8px);
        }

        .iframe-container {
            width: 95%; /* Wider for GitHub Page tools */
            max-width: 1200px;
            height: 90vh;
            background: #ffffff;
            border-radius: 12px;
            position: relative;
            overflow: hidden;
            box-shadow: 0 0 50px rgba(0,0,0,0.5);
        }

        .close-iframe {
            position: absolute;
            top: 10px;
            right: 15px;
            background: #f85149;
            color: white;
            border: none;
            padding: 8px 15px;
            border-radius: 5px;
            cursor: pointer;
            z-index: 10001;
            font-weight: bold;
            font-size: 0.8rem;
        }

        iframe {
            width: 100%;
            height: 100%;
            border: none;
        }
    </style>



    <div class="mini-hustle-card" onclick="openHustleKit()">
        <span class="hustle-tag">NEW</span>
        
        <div class="slide-container">
            <div class="slide-text active">
                <strong>Side Hustle Tools:</strong> Launch your digital business today.
            </div>
            
            <div class="slide-text">
                <strong>Entrepreneur Ideas:</strong> Thrive in the digital economy.
            </div>

            <div class="slide-text">
                <strong>One-Stop Place:</strong> Everything you need online.
            </div>
        </div>

        <span style="color: var(--text-gray); font-size: 1rem;">›</span>
    </div>

    <div id="iframe-overlay" onclick="closeHustleKit(event)">
        <div class="iframe-container" onclick="event.stopPropagation()">
            <button class="close-iframe" onclick="closeHustleKit(event)">CLOSE [X]</button>
            <iframe src="https://debeatzgh1.github.io/Digital-Creator-s-Essential-Guides-Tools/" title="Side Hustle Starter Kit"></iframe>
        </div>
    </div>

    <script>
        // Auto-Slide Logic
        let currentSlide = 0;
        const slides = document.querySelectorAll('.slide-text');
        
        function rotateSlides() {
            slides[currentSlide].classList.remove('active');
            currentSlide = (currentSlide + 1) % slides.length;
            slides[currentSlide].classList.add('active');
        }

        setInterval(rotateSlides, 3500); 

        // Iframe Open/Close Logic
        function openHustleKit() {
            document.getElementById('iframe-overlay').style.display = 'flex';
            document.body.style.overflow = 'hidden'; // Prevent background scroll
        }

        function closeHustleKit(event) {
            document.getElementById('iframe-overlay').style.display = 'none';
            document.body.style.overflow = 'auto'; // Restore scroll
        }
    </script>
<style>
  @keyframes fadeSlideUp {
    0% { opacity: 0; transform: translateY(20px); }
    100% { opacity: 1; transform: translateY(0); }
  }

  @keyframes heartbeat {
    0% { transform: scale(1); }
    25% { transform: scale(1.05); }
    50% { transform: scale(1); }
    75% { transform: scale(1.05); }
    100% { transform: scale(1); }
  }

  #iframe-modal {
    display: none;
    position: fixed;
    z-index: 9999;
    left: 0;
    top: 0;
    width: 100%;
    height: 115%;
    background: rgba(0,0,0,0.6);
    backdrop-filter: blur(4px);
  }

  .modal-content {
    position: relative;
    margin: 2% auto;
    background: #fff;
    border-radius: 16px;
    width: 95%;
    height: 90%;
    box-shadow: 0 8px 24px rgba(0,0,0,0.3);
    overflow: hidden;
    animation: fadeSlideUp 0.3s ease;
  }

  #modal-iframe {
    width: 100%;
    height: 105%;
    border: none;
  }

  .close-btn {
    position: absolute;
    top: 10px;
    right: 18px;
    font-size: 30px;
    color: #333;
    cursor: pointer;
    transition: color 0.2s;
    z-index: 10;
  }
  .close-btn:hover { color: #e11d48; }
</style>

<script>
document.addEventListener("DOMContentLoaded", function () {

  // Floating Button Container
  const btnGroup = document.createElement("div");
  btnGroup.className = "floating-btn-group";
  Object.assign(btnGroup.style, {
    position: "fixed",
    top: "95%",
    left: "18px",
    transform: "translateY(-50%)",
    zIndex: "9999",
    animation: "heartbeat 2.5s infinite ease-in-out, fadeSlideUp 0.6s ease-out forwards"
  });

  // Build Button
  const button = document.createElement("a");
  button.href = "#";
  button.innerText = "Build";  // Updated text
  Object.assign(button.style, {
    background: "#2563eb",
    color: "#fff",
    padding: "8px 14px",
    borderRadius: "10px",
    textDecoration: "none",
    fontSize: "13px",
    fontWeight: "700",
    boxShadow: "0 3px 8px rgba(0,0,0,0.25)",
    whiteSpace: "nowrap",
  });

  // Modal Structure
  const modal = document.createElement("div");
  modal.id = "iframe-modal";
  modal.innerHTML = `
    <div class="modal-content">
      <span class="close-btn">&times;</span>
      <iframe id="modal-iframe" src="" loading="lazy"></iframe>
    </div>
  `;
  document.body.appendChild(modal);

  // Open Iframe Content
  button.addEventListener("click", function (e) {
    e.preventDefault();
    document.getElementById("modal-iframe").src =
      "https://debeatzgh.wordpress.com/";
    document.getElementById("iframe-modal").style.display = "block";
  });

  btnGroup.appendChild(button);
  document.body.appendChild(btnGroup);

  // Close Modal
  document.addEventListener("click", function (e) {
    if (e.target.classList.contains("close-btn") || e.target.id === "iframe-modal") {
      modal.style.display = "none";
      document.getElementById("modal-iframe").src = "";
    }
  });

  // Open external links in new tab
  document.getElementById("modal-iframe").addEventListener("load", function () {
    try {
      const links = this.contentDocument.querySelectorAll("a");
      links.forEach(link => {
        if (!link.href.includes("debeatzgh.wordpress.com/")) {
          link.setAttribute("target", "_blank");
          link.setAttribute("rel", "noopener");
       }
      });
    } catch (err) {
      console.warn("External site - cannot rewrite links");
    }
  });

});
</script>
<!-- ===================== MULTI-GUIDE AI EBOOK LIBRARY — SINGLE BLOCK ===================== -->
<!-- Paste this entire block into your Blogger post (HTML view). -->
<style>
  :root{
    --brand:#0ea5a4; --accent:#16a34a; --ink:#0f1724; --muted:#6b7280; --line:#e6eef0;
    --card:#ffffff; --bg:#f8fafc; --shadow: 0 8px 30px rgba(2,6,23,0.06);
  }
  html {scroll-behavior: smooth;}
  .library {max-width:1080px;margin:20px auto;padding:12px;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,Arial;color:var(--ink)}
  .toc {display:flex;flex-wrap:wrap;gap:8px;margin-bottom:12px;justify-content:center}
  .toc a {background:#eef7f5;color:var(--accent);padding:8px 12px;border-radius:999px;text-decoration:none;font-weight:700;border:1px solid #d7f0ec}
  .toc a:hover {background:var(--accent);color:#fff}
  .guide-wrap {margin:18px 0;padding:8px 0}
  .guide-header {display:flex;justify-content:space-between;align-items:center;gap:12px}
  .guide-title {font-size:20px;margin:6px 0}
  .guide-sub {color:var(--muted);font-size:13px;margin-bottom:6px}

  /* carousel */
  .carousel {position:relative;background:var(--card);border:1px solid var(--line);border-radius:12px;box-shadow:var(--shadow);overflow:hidden}
  .track {display:flex;transition:transform .45s cubic-bezier(.2,.9,.3,1);will-change:transform;touch-action:pan-y}
  .slide {min-width:100%;box-sizing:border-box;padding:18px;background:linear-gradient(180deg,#fff,#fbfffd)}
  .slide img {width:100%;height:auto;border-radius:8px;margin-bottom:12px;display:block}
  .slide h3{margin:.2rem 0 .4rem 0;font-size:18px}
  .slide p,.slide ul{color:#334155;line-height:1.6;margin:.35rem 0}
  .slide ul{padding-left:18px}
  .slide details{margin-top:8px}

  /* controls */
  .nav-btn {position:absolute;top:50%;transform:translateY(-50%);width:44px;height:44px;border-radius:999px;border:none;background:rgba(15,23,42,0.85);color:#fff;display:flex;align-items:center;justify-content:center;cursor:pointer;box-shadow:0 6px 20px rgba(2,6,23,.12)}
  .prev{left:12px}.next{right:12px}
  .foot {display:flex;align-items:center;justify-content:space-between;padding:10px 12px;background:#fff;border-top:1px solid var(--line)}
  .dots {display:flex;gap:8px;align-items:center}
  .dot {width:10px;height:10px;border-radius:999px;background:#e8eef0;cursor:pointer;border:0}
  .dot.active {background:var(--accent);transform:scale(1.15)}
  .counter {font-size:13px;color:var(--muted)}
  .cta {background:var(--brand);color:#fff;border:none;border-radius:10px;padding:10px 14px;font-weight:800;cursor:pointer}

  /* details styling */
  details {background:#fff;border:1px dashed #f1f5f9;padding:10px;border-radius:8px}
  details summary {cursor:pointer;font-weight:700;color:var(--brand);outline:none}

  /* modal */
  #formModal {display:none;position:fixed;inset:0;background:rgba(0,0,0,.65);z-index:99999;align-items:center;justify-content:center;padding:12px}
  #formCard {background:#fff;border-radius:12px;box-shadow:var(--shadow);width:100%;max-width:920px;max-height:90vh;overflow:hidden;display:flex;flex-direction:column}
  #formHead {display:flex;align-items:center;justify-content:space-between;padding:12px;border-bottom:1px solid var(--line)}
  #formHead h4{margin:0;font-size:16px}
  #closeForm {background:#ef4444;color:#fff;border:none;border-radius:8px;padding:8px 12px;cursor:pointer}
  #formCard iframe {width:100%;height:72vh;border:0}

  /* floating button */
  #floatAll {position:fixed;right:18px;bottom:18px;background:var(--accent);color:#fff;border:none;padding:12px 16px;border-radius:999px;font-weight:800;cursor:pointer;box-shadow:0 12px 28px rgba(0,0,0,.18);z-index:99990}

  /* small screens */
  @media (max-width:720px){
    .guide-title{font-size:18px}
    .nav-btn {width:40px;height:40px}
  }
</style>

<div class="library" id="multiLibrary">
  <!-- Table of contents -->
  <nav class="toc" aria-label="Library table of contents">
    <a href="#guide-1">1 • 10 AI Tools for African Freelancers</a>
    <a href="#guide-2">2 • AI for TikTok & Reels</a>
    <a href="#guide-3">3 • LinkedIn → AI Gigs</a>
    <a href="#guide-4">4 • Start a Podcast with AI</a>
    <a href="#guide-5">5 • Top AI Blog Niches 2025</a>
    <a href="#guide-6">6 • Passive Income Blog (ChatGPT + Blogger)</a>
    <a href="#guide-7">7 • Start an AI Freelance Service</a>
  </nav>

  <!-- Combined thumbnail pools (10 images) are randomized by script -->
  <!-- GUIDE 1 -->
  <section class="guide-wrap" id="guide-1" aria-labelledby="g1-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g1-title">1 • 10 AI Tools Every African Freelancer Should Use in 2025</h2>
        <div class="guide-sub">Practical workflows, pricing tips, mobile & bandwidth strategies.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="Cover — 10 AI Tools">
          <h3>Cover & Overview</h3>
          <p>This guide lists 10 essential AI tools (writing, image, video, voice, automation) and shows how African freelancers can use them affordably and efficiently.</p>
          <details><summary>What's inside</summary>
            <ul>
              <li>Tool workflows & quick-starts</li>
              <li>Pricing strategies and mobile tips</li>
              <li>Templates & 30-day action plan</li>
            </ul>
          </details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Tool: ChatGPT">
          <h3>ChatGPT — Writing & Scaffolding</h3>
          <p>Use for proposals, content drafting, and client messages. Start with outlines and iterate — always add local examples and human edits.</p>
          <details><summary>Quick workflow</summary>
            <ul>
              <li>Ask for an outline → expand to sections → localize + humanize</li>
              <li>Use text-only drafts on mobile to save bandwidth</li>
            </ul>
          </details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Tool: Canva">
          <h3>Canva — Fast Visuals</h3>
          <p>Brand kits, thumbnails, and short videos. Template-based production keeps quality high while saving time.</p>
          <details><summary>Pro tips</summary>
            <ul><li>Use Magic Design and Brand Kit</li><li>Export mobile-optimized images (WebP)</li></ul>
          </details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Tool: Descript">
          <h3>Descript — Edit by Text</h3>
          <p>Transcribe, edit, overdub, and export clips quickly. Great for podcasts and repurposing long audio into shorts.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Tool: Runway">
          <h3>Runway — Video & Motion</h3>
          <p>AI-assisted video generation for promos and social content. Test small clips first due to credit costs.</p>
        </article>

      </div>

      <button class="nav-btn prev" aria-label="Previous slide">❮</button>
      <button class="nav-btn next" aria-label="Next slide">❯</button>

      <div class="foot" role="toolbar" aria-label="Slide controls">
        <div class="dots" aria-hidden="false"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- GUIDE 2 -->
  <section class="guide-wrap" id="guide-2" aria-labelledby="g2-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g2-title">2 • How to Use AI to Create Viral Content for TikTok & Instagram Reels</h2>
        <div class="guide-sub">Hooks, scripts, editing & repurposing for short-form virality.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="TikTok AI intro">
          <h3>Intro — AI & Short-Form Video</h3>
          <p>AI speeds ideation and editing so you can test more hooks and formats faster than competitors.</p>
          <details><summary>Why it works</summary><ul><li>High iteration rate</li><li>Low production cost</li></ul></details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Hook writing with AI">
          <h3>Hook Writing</h3>
          <p>Ask AI to produce 10 hooks per concept. Use emotional triggers and specificity.</p>
          <details><summary>Hook examples</summary><ul><li>“I tested X so you don’t have to…”</li><li>“Stop doing this if you want faster results…”</li></ul></details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="AI editing">
          <h3>Editing & Captions</h3>
          <p>Use CapCut/Descript for auto-captions and jump cuts. Big on-screen text helps silent viewers.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Trend discovery">
          <h3>Trend Discovery</h3>
          <p>Blend TrendTok or platform analytics with AI summarization to predict rising sounds and formats.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Distribution & iterate">
          <h3>Post Strategy & Iterate</h3>
          <p>Test 3 hooks × 3 thumbnails × 3 CTAs. Double down on watch time & shares.</p>
        </article>

      </div>

      <button class="nav-btn prev" aria-label="Previous slide">❮</button>
      <button class="nav-btn next" aria-label="Next slide">❯</button>

      <div class="foot">
        <div class="dots"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- GUIDE 3 -->
  <section class="guide-wrap" id="guide-3" aria-labelledby="g3-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g3-title">3 • How to Use LinkedIn to Land AI Freelance Gigs (Step-by-Step)</h2>
        <div class="guide-sub">Profile, outreach, and proposal templates tailored for AI freelancers.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="LinkedIn profile">
          <h3>Profile Optimization</h3>
          <p>Headline = offer + outcome + niche. Use featured projects and measurable outcomes in About.</p>
          <details><summary>Quick checklist</summary><ul><li>Banner as value prop</li><li>Featured case studies</li><li>Keywords in skills</li></ul></details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Content strategy">
          <h3>Content & Authority</h3>
          <p>Post case studies, mini-teardowns, and short video demos to build trust.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Outbound templates">
          <h3>Personalized Outreach</h3>
          <p>Use AI to craft micro-audits and tailored messages referencing the prospect’s product or content.</p>
          <details><summary>Message template</summary><ul><li>Connection → value comment → micro-audit</li></ul></details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Proposals">
          <h3>Proposal & Pricing</h3>
          <p>Use AI to create SOWs and tiered pricing; always present USD + local equivalent for clarity.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Onboarding">
          <h3>Onboarding & Retainers</h3>
          <p>Automate onboarding with forms and templates; offer retainers for steady income.</p>
        </article>
      </div>

      <button class="nav-btn prev">❮</button>
      <button class="nav-btn next">❯</button>

      <div class="foot">
        <div class="dots"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- GUIDE 4 -->
  <section class="guide-wrap" id="guide-4" aria-labelledby="g4-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g4-title">4 • How to Start a Podcast Using AI (No Mic, No Editing Skills Required)</h2>
        <div class="guide-sub">Script, voice, edit, publish — all with AI.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="Podcast planning">
          <h3>Plan & Concept</h3>
          <p>Define audience, promise, and 10-episode arc. Use AI to brainstorm names and artwork.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Scriptwriting AI">
          <h3>Script with AI</h3>
          <p>Generate hook, beats, and takeaways. Ask AI for multiple versions and blend the best bits.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="AI voice">
          <h3>Voice Without a Mic</h3>
          <p>Use ElevenLabs or Murf to create realistic TTS voiceovers with the right pacing and emphasis.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Descript editing">
          <h3>Edit Like Text</h3>
          <p>Descript lets you edit audio by editing the transcript — cut filler, tighten pacing, export clean audio.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Publish and repurpose">
          <h3>Publish & Repurpose</h3>
          <p>Host on Podbean or Anchor and repurpose clips into Reels & social posts for growth.</p>
        </article>
      </div>

      <button class="nav-btn prev">❮</button>
      <button class="nav-btn next">❯</button>

      <div class="foot">
        <div class="dots"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- GUIDE 5 -->
  <section class="guide-wrap" id="guide-5" aria-labelledby="g5-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g5-title">5 • 🔥 Top Niches to Start an AI-Powered Blog in 2025 (That Can Make You Money)</h2>
        <div class="guide-sub">Niches with buyer intent and monetization potential.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="Niches intro">
          <h3>Why Now</h3>
          <p>AI reduces content friction. Choose niches with repeatable needs and monetizable offers.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Finance niche">
          <h3>AI-Powered Personal Finance</h3>
          <p>Build calculators, trackers, and guides; monetize via affiliates and premium templates.</p>
          <details><summary>Ideas</summary><ul><li>Debt payoff planner</li><li>ETF explainers</li><li>Side-hustle teardowns</li></ul></details>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Health niche">
          <h3>AI Health & Fitness</h3>
          <p>Offer personalized meal plans & workout scripts; subscription models work well here.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="SMB niche">
          <h3>AI for Small Businesses</h3>
          <p>Teach local businesses AI tools for marketing and automation — high demand and fast conversions.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Education niche">
          <h3>AI Education & Skills</h3>
          <p>Language learning, coding, and micro-certifications. Build interactive lessons and micro-courses.</p>
        </article>
      </div>

      <button class="nav-btn prev">❮</button>
      <button class="nav-btn next">❯</button>

      <div class="foot">
        <div class="dots"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- GUIDE 6 -->
  <section class="guide-wrap" id="guide-6" aria-labelledby="g6-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g6-title">6 • 📝 How to Build a Passive Income Blog Using ChatGPT and Blogger (Step-by-Step)</h2>
        <div class="guide-sub">A step-by-step system to build, publish and monetize on Blogger using ChatGPT.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="Passive blog overview">
          <h3>Overview & Mindset</h3>
          <p>Focus on consistency, niche clarity, and a repeatable content engine powered by ChatGPT.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Topical map">
          <h3>Topical Map (3×5)</h3>
          <p>Create 3 pillar pages and 5 spoke posts each; interlink and repurpose for social and email.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="SEO & Blogger">
          <h3>SEO & Blogger Setup</h3>
          <p>Optimize titles, meta, images, and labels. Use Blogger's settings for search preferences & sitemap submission.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Monetization">
          <h3>Monetization Stack</h3>
          <p>Combine AdSense baseline with affiliate recommendations and $9–$29 micro-products or templates.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="90-day plan">
          <h3>90-Day Launch Plan</h3>
          <p>Month 1: niche + map + 6 posts. Month 2: lead magnet + 6 posts. Month 3: product MVP + updates.</p>
        </article>
      </div>

      <button class="nav-btn prev">❮</button>
      <button class="nav-btn next">❯</button>

      <div class="foot">
        <div class="dots"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- GUIDE 7 -->
  <section class="guide-wrap" id="guide-7" aria-labelledby="g7-title">
    <div class="guide-header">
      <div>
        <h2 class="guide-title" id="g7-title">7 • How to Start an AI Freelance Service (With No Experience)</h2>
        <div class="guide-sub">From choosing a niche to scaling a repeatable AI service business.</div>
      </div>
    </div>

    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="AI freelance intro">
          <h3>Intro — Why AI Freelance Now</h3>
          <p>AI dramatically reduces technical barriers. Clients pay for outcomes — fast content, conversions, and automation.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Pick your niche">
          <h3>Step 1 — Pick a Niche</h3>
          <p>Ideas: AI content writing, image generation, automation scripts, short-form AI video, presentation design.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Learn one tool">
          <h3>Step 2 — Learn One Tool Well</h3>
          <p>Master ChatGPT for writing, MidJourney for images, or Runway for video. Deliver quality, then expand capabilities.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Build portfolio">
          <h3>Step 3 — Build a Portfolio (No Clients Needed)</h3>
          <p>Make 3–5 polished samples and host on Blogger, Notion, or Drive. Show before/after and business outcomes.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Find clients">
          <h3>Step 4 — Find Clients</h3>
          <p>Use Upwork, Fiverr, LinkedIn, or cold outreach. Offer a free mini-sample to reduce friction and win testimonials.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Deliver and upsell">
          <h3>Step 5 — Deliver & Upsell</h3>
          <p>Overdeliver the first job, get reviews, then propose upsells — strategy calls, additional assets, or retainers.</p>
        </article>

        <article class="slide">
          <img data-thumb-rand alt="Scale & automate">
          <h3>Step 6 — Automate & Scale</h3>
          <p>Automate onboarding and delivery with Zapier, Notion templates, and canned responses. Hire a VA as volume grows.</p>
        </article>
      </div>

      <button class="nav-btn prev">❮</button>
      <button class="nav-btn next">❯</button>

      <div class="foot">
        <div class="dots"></div>
        <div class="counter">Slide 1 of 7</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>
</div>

<!-- Floating button -->
<button id="floatAll" aria-label="Get all PDFs">📥 Get All PDFs</button>

<!-- Modal: Google Form -->
<div id="formModal" role="dialog" aria-modal="true" aria-label="eBook PDF request form">
  <div id="formCard">
    <div id="formHead">
      <h4>Blog — Fill the form</h4>
      <button id="closeForm">Close ✖</button>
    </div>
    <iframe src="https://debeatzgh2.blogspot.com/2025/06/how-to-start-ai-freelance-service-with.html" title="Request eBooks"></iframe>
  </div>
</div>

<script>
/* ---------- Combined thumbnails (10 images) ---------- */
const THUMBS = [
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/07/screenshot_20250731-172809_18122875482548422800.png",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/07/screenshot_20250731-171923_1221954168989747148.png",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-1755041731501842533437809439329.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550417188267308669484942620808.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550417028037724303471824316179.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550753518668254821238386385497.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550753129553143934409952739598.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550753355015215823208011315422.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550752905574451607135626005441.jpg",
  "https://debeatzgh.wordpress.com/wp-content/uploads/2025/08/wp-17550752768858270075844257043940.jpg"
];
function randItem(a){ return a[Math.floor(Math.random()*a.length)] }

/* Assign random thumbnails to every slide that has data-thumb-rand */
document.querySelectorAll('img[data-thumb-rand]').forEach(img => {
  img.src = randItem(THUMBS);
});

/* ---------- Tabs (TOC links highlight on click) ---------- */
document.querySelectorAll('.toc a').forEach(a=>{
  a.addEventListener('click', (e)=>{
    // small visual active state
    document.querySelectorAll('.toc a').forEach(x=> x.style.opacity = '1');
    a.style.opacity = '.85';
  });
});

/* ---------- Carousel initializer for each .carousel ---------- */
function initCarousel(carousel) {
  const track = carousel.querySelector('.track');
  const slides = Array.from(track.children);
  const prev = carousel.querySelector('.prev');
  const next = carousel.querySelector('.next');
  const dotsWrap = carousel.querySelector('.dots');
  const counter = carousel.querySelector('.counter');
  let index = 0, startX=0, isDragging=false;

  // build dots
  slides.forEach((_,i) => {
    const b = document.createElement('button');
    b.className = 'dot' + (i===0 ? ' active' : '');
    b.setAttribute('aria-label','Go to slide '+(i+1));
    b.addEventListener('click', ()=> go(i));
    dotsWrap.appendChild(b);
  });

  function update() {
    track.style.transform = `translateX(${-index*100}%)`;
    Array.from(dotsWrap.children).forEach((d,i)=> d.classList.toggle('active', i===index));
    if(counter) counter.textContent = `Slide ${index+1} of ${slides.length}`;
  }
  function go(i){ index = (i + slides.length) % slides.length; update(); }

  if(prev) prev.addEventListener('click', ()=> go(index-1));
  if(next) next.addEventListener('click', ()=> go(index+1));

  // touch support
  track.addEventListener('touchstart', e => { startX = e.touches[0].clientX; isDragging = true; track.style.transition = 'none'; }, {passive:true});
  track.addEventListener('touchmove', e => {
    if(!isDragging) return;
    const dx = e.touches[0].clientX - startX;
    const pct = (dx / carousel.clientWidth) * 100;
    track.style.transform = `translateX(${-index*100 + pct}%)`;
  }, {passive:true});
  track.addEventListener('touchend', e => {
    if(!isDragging) return;
    isDragging = false; track.style.transition = '';
    const dx = e.changedTouches[0].clientX - startX;
    if(Math.abs(dx) > 50) { if(dx < 0) go(index+1); else go(index-1); } else update();
  });

  // keyboard support when focused
  carousel.setAttribute('tabindex','0');
  carousel.addEventListener('keydown', e => {
    if(e.key === 'ArrowRight') go(index+1);
    if(e.key === 'ArrowLeft') go(index-1);
  });

  update();
}

// init all carousels on the page
document.querySelectorAll('.carousel[data-carousel], .carousel').forEach(initCarousel);

/* ---------- Modal logic ---------- */
const modal = document.getElementById('formModal');
const openers = document.querySelectorAll('[data-open-form], .cta, #floatAll, #floatAll');
const closeBtn = document.getElementById('closeForm');
function openModal(){ modal.style.display = 'flex'; }
function closeModal(){ modal.style.display = 'none'; }
document.querySelectorAll('[data-open-form]').forEach(b => b.addEventListener('click', openModal));
document.querySelectorAll('.cta').forEach(b => b.addEventListener('click', openModal));
document.getElementById('floatAll').addEventListener('click', openModal);
closeBtn.addEventListener('click', closeModal);
modal.addEventListener('click', e => { if(e.target === modal) closeModal(); });

/* Optional: fade-in on load for nicer UX */
document.addEventListener('DOMContentLoaded', () => {
  document.querySelectorAll('.carousel').forEach(c => c.style.opacity = 1);
});
</script>
<!-- ===================== END: MULTI-GUIDE AI EBOOK LIBRARY ===================== -->


