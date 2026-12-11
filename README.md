!-- ===================== MULTI-GUIDE EBOOK LIBRARY (TABBED + MINI CAROUSELS) ===================== -->
<style>
  :root{
    --brand:#16a34a; --brand-2:#0ea5a4; --ink:#111827; --muted:#6b7280; --line:#e5e7eb;
    --bg:#ffffff; --card:#f8fafc; --shadow:0 10px 30px rgba(2,6,23,.08);
  }
  .library-wrap{max-width:980px;margin:18px auto;padding:0 12px;font-family:Inter,system-ui,-apple-system,"Segoe UI",Roboto,Arial;color:var(--ink)}
  .lib-head{display:flex;flex-wrap:wrap;gap:8px;margin:6px 0 14px}
  .lib-tab{padding:10px 12px;border-radius:999px;border:1px solid var(--line);background:#eefaf0;color:#166534;font-weight:700;cursor:pointer}
  .lib-tab.active{background:var(--brand);color:#fff;border-color:var(--brand)}
  .guide{display:none}
  .guide.active{display:block}
  .guide-title{font-size:20px;margin:6px 0 8px}
  /* Carousel shell */
  .carousel{position:relative;background:var(--bg);border:1px solid var(--line);border-radius:12px;box-shadow:var(--shadow);overflow:hidden}
  .track{display:flex;transition:transform .45s cubic-bezier(.2,.9,.3,1);touch-action:pan-y;will-change:transform}
  .slide{min-width:100%;padding:18px;background:var(--card)}
  .slide img{width:100%;border-radius:8px;margin-bottom:10px;display:block}
  .slide h3{margin:.2rem 0 .4rem 0;font-size:18px}
  .slide p,.slide ul{color:#374151;line-height:1.6;margin:.35rem 0}
  .slide ul{padding-left:18px}
  /* Controls */
  .nav-btn{position:absolute;top:50%;transform:translateY(-50%);width:42px;height:42px;border:none;border-radius:999px;background:var(--ink);color:#fff;cursor:pointer;display:flex;align-items:center;justify-content:center;box-shadow:0 6px 20px rgba(0,0,0,.18)}
  .nav-btn:active{transform:translateY(-50%) scale(.98)}
  .prev{left:10px}.next{right:10px}
  /* Footer */
  .foot{display:flex;align-items:center;justify-content:space-between;gap:10px;padding:10px 12px;background:#fff;border-top:1px solid var(--line)}
  .dots{display:flex;gap:6px}
  .dot{width:10px;height:10px;border-radius:999px;background:#e5e7eb;cursor:pointer}
  .dot.active{background:var(--brand)}
  .counter{font-size:13px;color:var(--muted)}
  .cta{background:var(--brand-2);color:#fff;border:none;border-radius:10px;padding:10px 14px;font-weight:800;cursor:pointer}
  .cta:active{transform:scale(.98)}
  /* Expandable blocks */
  details{background:#ffffff;border:1px dashed var(--line);border-radius:10px;padding:10px 12px;margin-top:8px}
  details summary{cursor:pointer;font-weight:700;color:#0f766e}
  /* Modal (Google Form) */
  #formModal{display:none;position:fixed;inset:0;background:rgba(0,0,0,.65);z-index:9999;align-items:center;justify-content:center;padding:12px}
  #formCard{background:#fff;border-radius:12px;box-shadow:var(--shadow);width:100%;max-width:820px;max-height:90vh;overflow:hidden;display:flex;flex-direction:column}
  #formHead{display:flex;align-items:center;justify-content:space-between;padding:10px 12px;border-bottom:1px solid var(--line)}
  #formHead h4{margin:0}
  #closeForm{background:#ef4444;color:#fff;border:none;border-radius:10px;padding:8px 12px;cursor:pointer}
  #formModal iframe{width:100%;height:72vh;border:0}
  /* Floating CTA */
  #floatAll{position:fixed;right:16px;bottom:16px;background:var(--brand);color:#fff;border:none;border-radius:999px;padding:12px 16px;font-weight:900;cursor:pointer;box-shadow:0 12px 28px rgba(0,0,0,.22);z-index:9998}
  #floatAll:active{transform:scale(.98)}
  /* Responsive */
  @media (max-width:640px){.lib-tab{font-size:13px;padding:8px 10px}.nav-btn{width:36px;height:36px}}
</style>

<div class="library-wrap" id="aiLibrary">
  <div class="lib-head" role="tablist" aria-label="AI eBook Library Tabs">
    <button class="lib-tab active" data-target="g1" role="tab" aria-selected="true">📝 AI Blogging for Beginners</button>
    <button class="lib-tab" data-target="g2" role="tab" aria-selected="false">🚀 AI Prompt for Startups</button>
    <button class="lib-tab" data-target="g3" role="tab" aria-selected="false">📷 AI Prompts for Photography</button>
    <button class="lib-tab" data-target="g4" role="tab" aria-selected="false">✍️ AI Prompt for Bloggers</button>
    <button class="lib-tab" data-target="g5" role="tab" aria-selected="false">💡 Blogging: Passion → Profit</button>
    <button class="lib-tab" data-target="g6" role="tab" aria-selected="false">🔥 Profitable AI Blog Niches 2025</button>
    <button class="lib-tab" data-target="g7" role="tab" aria-selected="false">🎥 TikTok & Reels with AI</button>
    <button class="lib-tab" data-target="g8" role="tab" aria-selected="false">💼 LinkedIn → AI Gigs</button>
    <button class="lib-tab" data-target="g9" role="tab" aria-selected="false">🎙 Start a Podcast with AI</button>
  </div>

  <!-- ===== Guide 1: AI Blogging for Beginners ===== -->
  <section class="guide active" id="g1">
    <h2 class="guide-title">AI Blogging for Beginners — From Zero to First 10 Posts</h2>
    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="AI blog getting started thumbnail">
          <h3>Welcome & Mindset</h3>
          <p>AI helps you publish faster without lowering quality. Start with a tight niche and a repeatable weekly cadence.</p>
          <details><summary>Read full plan</summary>
            <ul>
              <li>Pick 1 audience & 1 outcome (e.g., “Remote devs → land first client”).</li>
              <li>Decide cadence: 2 posts/week, 1 newsletter, 3 shorts.</li>
              <li>Create a 10-post roadmap using AI outlines.</li>
            </ul>
          </details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Keyword research with AI thumbnail">
          <h3>AI Keyword Research</h3>
          <p>Use AI to generate long-tail keywords & clusters. Validate with a free SERP checker and search intent review.</p>
          <details><summary>Templates & steps</summary>
            <ul>
              <li>Ask AI: “Give 30 long-tails for [niche] grouped by intent.”</li>
              <li>Build a topical map: 3 pillars × 5 sub-posts each.</li>
              <li>Prioritize by difficulty, traffic potential, buyer intent.</li>
            </ul>
          </details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Drafting with AI thumbnail">
          <h3>Draft Faster with AI</h3>
          <p>Prompt for outline → section drafts → examples → tighten with your voice. Always add your own data or stories.</p>
          <details><summary>Pro workflow</summary>
            <ul>
              <li>Outline + FAQ + schema hints.</li>
              <li>Ask for 3 intro angles & 3 CTAs.</li>
              <li>Human edit for clarity, cites, and claims.</li>
            </ul>
          </details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="On-page SEO with AI thumbnail">
          <h3>On-Page SEO & UX</h3>
          <p>Optimize titles, meta, headers, internal links, and scannability. Add TOC, pull-quotes, and illustrations.</p>
          <details><summary>Checklist</summary>
            <ul>
              <li>Compelling title ≤ 60 chars.</li>
              <li>Meta with benefit + keyword.</li>
              <li>One clear CTA; related posts block.</li>
            </ul>
          </details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Distribution thumbnail">
          <h3>Publish & Distribute</h3>
          <p>Repurpose to LinkedIn, X, and Reels with AI summaries. Build an email capture with a simple lead magnet.</p>
          <details><summary>Distribution kit</summary>
            <ul>
              <li>Auto-summary + 3 hooks + 5 hashtags.</li>
              <li>Weekly roundup email (AI-assisted).</li>
              <li>Update old posts every 60–90 days.</li>
            </ul>
          </details>
        </article>
      </div>
      <button class="nav-btn prev" aria-label="Previous slide">❮</button>
      <button class="nav-btn next" aria-label="Next slide">❯</button>
      <div class="foot">
        <div class="dots" aria-label="Slide dots"></div>
        <div class="counter">Slide 1 of 5</div>
        <button class="cta" data-open-form>Get PDF</button>
      </div>
    </div>
  </section>

  <!-- ===== Guide 2: AI Prompt for Startups ===== -->
  <section class="guide" id="g2">
    <h2 class="guide-title">AI Prompt for Startups — Ship Faster, Validate Cheaper</h2>
    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide">
          <img data-thumb-rand alt="Startup discovery thumbnail">
          <h3>Customer Discovery with AI</h3>
          <p>Generate personas, interview scripts, and objection lists. Summarize 10 interviews into clear JTBD insights.</p>
          <details><summary>Prompts & outputs</summary><ul><li>Persona matrix (role, goals, pains, channels)</li><li>Interview script with branching questions</li><li>Objection-response library</li></ul></details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Positioning thumbnail">
          <h3>Positioning & Offers</h3>
          <p>Use AI to reframe your value prop across 5 ICPs. Package into 3 tiered offers with outcome-based pricing.</p>
          <details><summary>Template</summary><ul><li>Who we help → painful status quo</li><li>After state → measurable wins</li><li>Why us → proof + moat</li></ul></details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Landing page thumbnail">
          <h3>Landing Page in an Hour</h3>
          <p>Ask AI for headline variants, bullets, FAQs, and social proof layout. Ship a no-code MVP page and collect emails.</p>
          <details><summary>Sections</summary><ul><li>Hero: promise + CTA</li><li>3 benefits with micro-proof</li><li>FAQ + risk reversal</li></ul></details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Outbound motion thumbnail">
          <h3>Outbound with Relevance</h3>
          <p>Prompt AI for 3-line, ultra-personalized cold emails tied to a trigger (hire, tech stack, new funding).</p>
          <details><summary>Cadence</summary><ul><li>Day 1 email, Day 3 bump</li><li>Day 5 value drop</li><li>Day 10 breakup</li></ul></details>
        </article>
        <article class="slide">
          <img data-thumb-rand alt="Analytics thumbnail">
          <h3>Analyze & Iterate</h3>
          <p>Feed call notes to AI → get patterns, next experiments, and a weekly growth brief for the team.</p>
          <details><summary>Deliverables</summary><ul><li>Insight deck</li><li>Experiment backlog</li><li>Roadmap doc</li></ul></details>
        </article>
      </div>
      <button class="nav-btn prev">❮</button><button class="nav-btn next">❯</button>
      <div class="foot"><div class="dots"></div><div class="counter">Slide 1 of 5</div><button class="cta" data-open-form>Get PDF</button></div>
    </div>
  </section>

  <!-- ===== Guide 3: AI Prompts for Photography ===== -->
  <section class="guide" id="g3">
    <h2 class="guide-title">AI Prompts for Photography — Plan, Shoot, Edit, Publish</h2>
    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide"><img data-thumb-rand alt="Shot list thumbnail"><h3>Concept & Shot List</h3><p>Use AI to generate mood boards, scenes, and a location-aware shot list with props and lighting notes.</p><details><summary>Prompt pack</summary><ul><li>10 scene ideas by time of day</li><li>Lens & aperture suggestions</li><li>Backup indoor set</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Lighting plan thumbnail"><h3>Lighting & Styling</h3><p>Ask AI for light diagrams, outfit palettes, and backdrop options tailored to your camera & space.</p><details><summary>Checklist</summary><ul><li>Key/fill/rim ratios</li><li>Wardrobe color harmony</li><li>Texture accents</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Editing thumbnail"><h3>Edit Faster</h3><p>Batch cull with AI suggestions, apply style LUTs, and auto-caption for Instagram carousels.</p><details><summary>Workflow</summary><ul><li>Auto keywording</li><li>Smart crops</li><li>Export presets</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Client delivery thumbnail"><h3>Client Delivery</h3><p>AI crafts curated galleries, selects hero images, and drafts usage-rights summaries.</p><details><summary>Deliverables</summary><ul><li>Proof gallery</li><li>Social kit</li><li>License PDF</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Growth thumbnail"><h3>Grow the Business</h3><p>Identify micro-niches, pitch brands with mini-specs, and track a simple CRM with AI summaries.</p><details><summary>Next steps</summary><ul><li>12-week content plan</li><li>UGC packages</li><li>Referral scripts</li></ul></details></article>
      </div>
      <button class="nav-btn prev">❮</button><button class="nav-btn next">❯</button>
      <div class="foot"><div class="dots"></div><div class="counter">Slide 1 of 5</div><button class="cta" data-open-form>Get PDF</button></div>
    </div>
  </section>

  <!-- ===== Guide 4: AI Prompt for Bloggers ===== -->
  <section class="guide" id="g4">
    <h2 class="guide-title">AI Prompt for Bloggers — Repeatable Systems</h2>
    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide"><img data-thumb-rand alt="Idea engine thumbnail"><h3>Idea Engine</h3><p>Generate 50 post ideas mapped to funnel stages (TOFU/MOFU/BOFU) & seasonal spikes.</p><details><summary>Prompts</summary><ul><li>“List 30 Q&A questions buyers ask about [topic].”</li><li>“Create a topical map around [keyword].”</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Outline thumbnail"><h3>Rock-Solid Outlines</h3><p>Demand structure: promise, proof, process, pitfalls, payoff, and CTA. Add stats for credibility.</p><details><summary>Template</summary><ul><li>Hook & claim</li><li>Evidence & examples</li><li>Step-by-step</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Voice thumbnail"><h3>Voice Consistency</h3><p>Feed AI your samples → build a “voice card” for tone, rhythm, and phrases to use/avoid.</p><details><summary>Voice card</summary><ul><li>3 tone sliders</li><li>Dos/Don’ts</li><li>Signature lines</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Repurpose thumbnail"><h3>Repurpose Everywhere</h3><p>Turn posts into threads, carousels, shorts, and email drips automatically.</p><details><summary>Outputs</summary><ul><li>3 hooks × 3 captions</li><li>10-tweet thread</li><li>Short video script</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Monetize thumbnail"><h3>Monetize</h3><p>Affiliate hubs, lead magnets, and productized services. Track revenue per post.</p><details><summary>Quick wins</summary><ul><li>Resource page</li><li>Lead-magnet A/B</li><li>Consultation CTA</li></ul></details></article>
      </div>
      <button class="nav-btn prev">❮</button><button class="nav-btn next">❯</button>
      <div class="foot"><div class="dots"></div><div class="counter">Slide 1 of 5</div><button class="cta" data-open-form>Get PDF</button></div>
    </div>
  </section>

  <!-- ===== Guide 5: The Ultimate Guide to Blogging: Passion → Profits ===== -->
  <section class="guide" id="g5">
    <h2 class="guide-title">The Ultimate Guide to Blogging — From Passion to Profits</h2>
    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide"><img data-thumb-rand alt="Niche focus thumbnail"><h3>Find the Profitable Passion</h3><p>Intersect passion with solvable pains & wallet. Validate demand before writing 10k words.</p><details><summary>Validation</summary><ul><li>Search intent review</li><li>Community pain scans</li><li>Offer pre-sell</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Content engine thumbnail"><h3>Content Engine</h3><p>3 pillars × 5 spokes strategy. Each post ladders to a product or service.</p><details><summary>Map example</summary><ul><li>Pillar A: Fundamentals</li><li>Pillar B: Tools</li><li>Pillar C: Case studies</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Authority thumbnail"><h3>Build Authority</h3><p>Publish playbooks, original mini-research, and showcase results. Collect testimonials.</p><details><summary>Assets</summary><ul><li>One pager</li><li>Lead magnet</li><li>Win wall</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Email funnel thumbnail"><h3>Email Funnel</h3><p>Welcome series → value drops → soft pitch. Use AI to segment & personalize.</p><details><summary>Sequence</summary><ul><li>Day 0 Lead magnet</li><li>Day 2 Story</li><li>Day 5 Offer</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Revenue stack thumbnail"><h3>Revenue Stack</h3><p>Affiliates, coaching, templates, cohort courses, and sponsorships.</p><details><summary>Roadmap</summary><ul><li>$1k/mo affiliates</li><li>$3k/mo services</li><li>$5k/mo products</li></ul></details></article>
      </div>
      <button class="nav-btn prev">❮</button><button class="nav-btn next">❯</button>
      <div class="foot"><div class="dots"></div><div class="counter">Slide 1 of 5</div><button class="cta" data-open-form>Get PDF</button></div>
    </div>
  </section>

  <!-- ===== Guide 6: 🔥 Profitable AI Blog Niches 2025 ===== -->
  <section class="guide" id="g6">
    <h2 class="guide-title">🔥 Top Niches to Start an AI-Powered Blog in 2025 (That Can Make You Money)</h2>
    <div class="carousel" data-carousel>
      <div class="track">
        <article class="slide"><img data-thumb-rand alt="Intro niches thumbnail"><h3>Why AI Niches Now</h3><p>AI compresses research, writing, and graphics. Focus on niches with high intent, evergreen demand, and partner offers.</p><details><summary>Criteria</summary><ul><li>Buyer-led pain</li><li>Recurring content</li><li>Clear monetization</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Finance niche thumbnail"><h3>1) AI-Powered Personal Finance</h3><p>Budgeting, investing, side hustles. Build calculators & trackers with AI.</p><details><summary>Ideas</summary><ul><li>ETF explainers</li><li>Debt payoff hub</li><li>Side hustle teardowns</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Health niche thumbnail"><h3>2) AI Health & Fitness</h3><p>Meal plans, workout scripts, habit tracking.</p><details><summary>Ideas</summary><ul><li>Macro coach</li><li>Home HIIT plans</li><li>Sleep protocols</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="Education niche thumbnail"><h3>3) AI Education & Skills</h3><p>Language learning, coding, exam prep. Interactive lessons & quizzes.</p><details><summary>Ideas</summary><ul><li>Daily prompts</li><li>Portfolio challenges</li><li>Micro-certs</li></ul></details></article>
        <article class="slide"><img data-thumb-rand alt="SMB niche thumbnail"><h3>4) AI for Small Businesses</h3><p>Local SEO, automations, templates. Case studies sell.</p><details><summary>Ideas</summary><ul><li>WhatsApp funnels</li><li>Receipt scanners</li><li>Review replies</li></ul></details></article>
      </div>
      <button class="nav-btn prev">❮</button><button class="nav-btn next">❯</button>
      <div class="foot"><div class="dots"></div><div class="counter">Slide 1 of 5</div><button class="cta" data-open-form>Get PDF</button></div>
    </div>
  </section>

  <!-- ===== Guide 7: TikTok & Reels with AI ===== -->
  <section class="guide" id="g7">
    <h2 class="guide-title">How to Use AI to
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
        Support:  | Debeatzgh Digital Node
    </footer>

    <div id="popup" class="popup-overlay" onclick="closePopup()">
        <div class="glass-card p-10 max-w-lg w-full m-6 relative" onclick="event.stopPropagation()">
            <h2 class="text-2xl font-black mb-4 text-blue-500">Decoder Priority Access</h2>
            <p class="text-muted text-sm mb-6">Redirecting to the passion-to-profit blueprint. Check your connection to ensure the node is active.</p>
            <a href="https://wa.me/233270201181" class="block w-full bg-blue-600 text-white text-center py-4 rounded-xl font-bold">Initialize Download</a>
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


<html lang="en-GB">
<head>
    <style>
        :root {
            /* Light Mode Variables */
            --banner-bg: rgba(255, 255, 255, 0.8);
            --banner-text: #1e293b;
            --page-bg: #f8fafc;
            --accent: #3b82f6;
            --glass-border: rgba(0, 0, 0, 0.1);
        }

        [data-theme="dark"] {
            /* Dark Mode Variables */
            --banner-bg: rgba(15, 23, 42, 0.9);
            --banner-text: #f1f5f9;
            --page-bg: #0f172a;
            --glass-border: rgba(255, 255, 255, 0.1);
        }

        body {
            margin: 0;
            padding-top: 50px; /* Space for fixed banner */
            background-color: var(--page-bg);
            transition: background 0.3s ease;
            font-family: 'Inter', system-ui, sans-serif;
        }

        /* Top Banner */
        .top-banner {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            height: 45px;
            background: var(--banner-bg);
            backdrop-filter: blur(12px);
            -webkit-backdrop-filter: blur(12px);
            border-bottom: 1px solid var(--glass-border);
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 0 20px;
            z-index: 10005;
            box-sizing: border-box;
            color: var(--banner-text);
        }

        /* Auto Carousel */
        .carousel-container {
            flex-grow: 1;
            overflow: hidden;
            white-space: nowrap;
            position: relative;
            margin: 0 40px;
        }

        .carousel-track {
            display: inline-block;
            animation: scroll-text 20s linear infinite;
        }

        .carousel-item {
            display: inline-block;
            font-size: 0.85rem;
            font-weight: 500;
            letter-spacing: 0.5px;
            padding-right: 50px; /* Space between loops */
        }

        @keyframes scroll-text {
            from { transform: translateX(0); }
            to { transform: translateX(-50%); }
        }

        /* Dark Mode Toggle */
        .theme-toggle {
            cursor: pointer;
            background: var(--glass-border);
            border: 1px solid var(--glass-border);
            border-radius: 20px;
            padding: 4px 12px;
            font-size: 0.75rem;
            color: var(--banner-text);
            display: flex;
            align-items: center;
            gap: 8px;
            transition: 0.3s;
        }

        .theme-toggle:hover {
            border-color: var(--accent);
        }
    </style>
</head>
<body>

    <header class="top-banner">
        <span style="font-weight: 800; font-size: 1rem; color: var(--accent);">D.</span>

        <div class="carousel-container">
            <div class="carousel-track">
                <span class="carousel-item">The Ultimate Beginner-Friendly Blueprint to Start Making Money with AI • </span>
                <span class="carousel-item">Widgets, tools, templates & creative resources for Bloggers, Creators & Developers • </span>
            </div>
        </div>

        <div class="theme-toggle" onclick="toggleTheme()" id="theme-btn">
            <span id="theme-icon">🌙</span> Dark Mode
        </div>
    </header>

    <script>
        function toggleTheme() {
            const body = document.documentElement;
            const btn = document.getElementById('theme-btn');
            const icon = document.getElementById('theme-icon');

            if (body.getAttribute('data-theme') === 'dark') {
                body.removeAttribute('data-theme');
                btn.innerHTML = '🌙 Dark Mode';
            } else {
                body.setAttribute('data-theme', 'dark');
                btn.innerHTML = '☀️ Light Mode';
            }
        }

        // Set dark mode as default based on your preference
        document.documentElement.setAttribute('data-theme', 'dark');
        document.getElementById('theme-btn').innerHTML = '☀️ Light Mode';
    </script>

</body>
</html>





# The Ultimate Beginner-Friendly Blueprint to Start Making Money with AI

### Artificial Intelligence is no longer a futuristic concept. It’s a powerful tool anyone can use — especially side hustlers, students, bloggers, and startup founders.

But here’s the problem:

Most beginners feel overwhelmed.

Too many tools.
Too many tutorials.
Too much noise.

That’s why this **Decode AI Starter Kit** exists — to give you a clear, practical, and profitable starting point.

If you run blogs, build digital products, or want to grow your online income (like we do at Debeatzgh), this guide will save you months of confusion.

---

# 🔎 What Is the “Decode AI Starter Kit”?

The Decode AI Starter Kit is a curated system of:

* Essential AI tools
* Beginner workflows
* Monetization strategies
* Automation setups
* AI prompts you can start using today

It’s not theory. It’s execution.

---

# 🧠 Step 1: Core AI Tools You Must Start With

You don’t need 50 tools. You need the right 5.

## 1️⃣ OpenAI – ChatGPT

Best for:

* Blog writing
* Affiliate product descriptions
* Script writing
* Business ideas
* Prompt creation

Why it matters:
It replaces brainstorming, copywriting, and research time.

---

## 2️⃣ Canva

Best for:

* Social media posts
* eBook covers
* YouTube thumbnails
* Lead magnets

AI features:

* Magic Design
* Background remover
* AI image generation

---

## 3️⃣ CapCut

Best for:

* Faceless YouTube
* TikTok automation
* Reel monetization

AI features:

* Auto captions
* Text-to-speech
* AI script assist

---

## 4️⃣ Notion AI

Best for:

* Organizing AI projects
* Content calendars
* Idea storage
* Business planning

---

## 5️⃣ ElevenLabs

Best for:

* AI voiceovers
* YouTube narration
* Course content

---

# 💰 Step 2: Turn AI Into Income (Side Hustle Models)

Here’s where most people get stuck.

AI tools are powerful — but only if connected to a money strategy.

## 🔥 Model 1: AI Blogging

Use ChatGPT to:

* Generate blog outlines
* Create SEO articles
* Repurpose content

Monetize with:

* Affiliate links
* Digital products
* Ads

This works perfectly with your AI and blogging-focused brand.

---

## 🔥 Model 2: AI Prompt Selling

Create:

* Prompt packs for startups
* Photography prompt guides
* Blogging prompt bundles

Sell on:

* Gumroad
* Your website
* Paystack checkout pages

You already have multiple AI eBook projects — this is your unfair advantage.

---

## 🔥 Model 3: AI Content Repurposing Agency

Offer services:

* Turn blog posts into carousels
* Turn slides into videos
* Convert podcasts into scripts

Charge clients monthly.

---

## 🔥 Model 4: Faceless Video Automation

Workflow:

1. Script with ChatGPT
2. Voice with ElevenLabs
3. Edit with CapCut
4. Post consistently

Monetize via:

* YouTube ads
* Affiliate links
* Sponsored promotions

---

# ⚙️ Step 3: Simple AI Workflow for Beginners

Here’s a clean starter system:

IDEA → SCRIPT → DESIGN → PUBLISH → MONETIZE

Example:

1. Ask ChatGPT for 10 blog ideas
2. Turn one into a full article
3. Design thumbnail in Canva
4. Post on Blogger or WordPress
5. Share to Facebook + Telegram
6. Add affiliate links

Repeat weekly.

Consistency beats complexity.

---

# 🧩 Step 4: Beginner AI Prompt Framework

Use this structure every time:

**Act as [role]
Create [specific output]
For [target audience]
In [tone/style]
Include [extra instructions]**

Example:

> Act as a digital marketing expert.
> Create a beginner-friendly blog post about AI side hustles for students in Ghana.
> Use simple language and include monetization ideas.

This alone increases output quality dramatically.

---

# 📊 Step 5: Scaling the Decode AI System

Once you’re comfortable:

* Automate email capture
* Build lead magnets
* Launch mini-courses
* Sell premium AI prompt packs
* Create subscription communities

AI becomes your productivity multiplier.

---

# 🚨 Common Mistakes Beginners Make

❌ Using too many tools
❌ Copying content without personalization
❌ Not monetizing early
❌ Waiting for “perfect”

Start messy. Improve weekly.

---

# 🎯 Who Is This Starter Kit For?

* Bloggers
* Students
* Affiliate marketers
* Startup founders
* Digital product creators
* Side hustlers

Especially those in emerging markets looking for low-cost business models.

---

# 🌍 Why This Matters Now

AI is becoming standard in business workflows. Early adopters gain:

* Faster execution
* Lower operational cost
* Higher productivity
* Scalable systems

Late adopters struggle to compete.

---

# 🏁 Final Words: Start Before You Feel Ready

The Decode AI Starter Kit is not about mastering AI.

It’s about using AI immediately.

Start with:

* One tool
* One idea
* One monetization method

Build momentum.

Then expand.


<html lang="en">
<head>
    <style>
        :root {
            --nav-bg: rgba(13, 17, 23, 0.9);
            --nav-border: #30363d;
            --nav-accent: #58a6ff;
            --nav-hover: #1f6feb;
            --glow-color: rgba(88, 166, 255, 0.5);
        }

        /* Dock Container */
        .nav-dock {
            position: fixed;
            right: 20px;
            top: 50%;
            transform: translateY(-50%);
            display: flex;
            flex-direction: column;
            align-items: center;
            gap: 15px;
            z-index: 10000;
        }

        /* Launcher (>) */
        #nav-launcher {
            width: 38px;
            height: 38px;
            background: var(--nav-bg);
            border: 1px solid var(--nav-border);
            color: var(--nav-accent);
            border-radius: 10px;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1.4rem;
            backdrop-filter: blur(8px);
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.4);
        }

        #nav-launcher.open {
            color: white;
            background: var(--nav-hover);
            border-color: var(--nav-accent);
        }

        /* Button Group */
        .nav-group {
            display: flex;
            flex-direction: column;
            gap: 10px;
            pointer-events: none;
        }

        .nav-group.active {
            pointer-events: auto;
        }

        .nav-btn {
            width: 34px;
            height: 34px;
            background: var(--nav-bg);
            border: 1px solid var(--nav-border);
            color: #c9d1d9;
            border-radius: 50%;
            cursor: pointer;
            display: flex;
            align-items: center;
            justify-content: center;
            opacity: 0;
            transform: scale(0.5) translateX(30px);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
            text-decoration: none;
            position: relative;
        }

        /* Active/Open State for Buttons */
        .nav-group.active .nav-btn {
            opacity: 1;
            transform: scale(1) translateX(0);
        }

        /* Heartbeat Glow Animation */
        @keyframes heartbeatGlow {
            0% { box-shadow: 0 0 0 0 var(--glow-color); transform: scale(1); }
            50% { box-shadow: 0 0 15px 5px var(--glow-color); transform: scale(1.1); }
            100% { box-shadow: 0 0 0 0 var(--glow-color); transform: scale(1); }
        }

        .heartbeat-active {
            animation: heartbeatGlow 1.2s ease-in-out 2; /* Runs twice on open */
        }

        .nav-btn:hover {
            background: var(--nav-hover);
            color: white;
            border-color: var(--nav-accent);
        }

        /* Staggered transition delays for a smooth "pop-in" effect */
        .nav-group.active .nav-btn:nth-child(1) { transition-delay: 0.1s; }
        .nav-group.active .nav-btn:nth-child(2) { transition-delay: 0.2s; }
        .nav-group.active .nav-btn:nth-child(3) { transition-delay: 0.3s; }

        .nav-btn svg { width: 18px; height: 18px; }
    </style>
</head>
<body>

    <div class="nav-dock">
        <button id="nav-launcher" onclick="toggleNav()">›</button>

        <div class="nav-group" id="navGroup">
            <button class="nav-btn" onclick="window.scrollTo({top: 0, behavior: 'smooth'})">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="18 15 12 9 6 15"></polyline></svg>
            </button>

            <a href="https://debeatzgh1.github.io/Online-business-kit/" class="nav-btn">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round" stroke-linejoin="round"><path d="M3 9l9-7 9 7v11a2 2 0 0 1-2 2H5a2 2 0 0 1-2-2z"></path><polyline points="9 22 9 12 15 12 15 22"></polyline></svg>
            </a>

            <button class="nav-btn" onclick="window.scrollTo({top: document.body.scrollHeight, behavior: 'smooth'})">
                <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="6 9 12 15 18 9"></polyline></svg>
            </button>
        </div>
    </div>

    <script>
        function toggleNav() {
            const group = document.getElementById('navGroup');
            const launcher = document.getElementById('nav-launcher');
            const buttons = document.querySelectorAll('.nav-btn');
            
            const isOpen = group.classList.toggle('active');
            launcher.classList.toggle('open');
            launcher.innerText = isOpen ? '‹' : '›';

            if (isOpen) {
                // Trigger heartbeat animation on each button when opened
                buttons.forEach((btn, index) => {
                    // Slight delay before heartbeat starts to match the pop-in
                    setTimeout(() => {
                        btn.classList.add('heartbeat-active');
                    }, (index + 1) * 200);

                    // Remove class after animation ends so it can re-trigger next time
                    setTimeout(() => {
                        btn.classList.remove('heartbeat-active');
                    }, 3000);
                });
            }
        }
    </script>

</body>
</html>


<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Debeatzgh Multi-Tab Launcher</title>

<link href="https://cdn.jsdelivr.net/npm/tailwindcss@3.4.1/dist/tailwind.min.css" rel="stylesheet">

<style>
.modal-bg{
  display:none;
  position:fixed;
  inset:0;
  background:rgba(0,0,0,.7);
  backdrop-filter:blur(6px);
  z-index:9999;
}
.modal-box{
  width:96%;
  height:94%;
  background:#fff;
  border-radius:18px;
  overflow:hidden;
  display:flex;
  flex-direction:column;
}

.tabs{
  display:flex;
  gap:6px;
  padding:10px;
  background:#0f172a;
}
.tab{
  padding:8px 14px;
  border-radius:10px;
  font-size:13px;
  font-weight:700;
  color:#cbd5f5;
  cursor:pointer;
}
.tab.active{
  background:#2563eb;
  color:#fff;
}

.controls{
  display:flex;
  gap:8px;
  padding:8px 10px;
  background:#020617;
}
.ctrl-btn{
  background:rgba(255,255,255,.15);
  color:#fff;
  padding:6px 12px;
  border-radius:8px;
  font-size:12px;
  font-weight:700;
  cursor:pointer;
}

iframe{
  flex:1;
  width:100%;
  border:none;
}
</style>
</head>

<body class="bg-gray-100">

<header class="text-center py-10">
  <h1 class="text-3xl font-bold">AI & Knowledge Hub</h1>
  <p class="text-gray-600 mt-2 max-w-xl mx-auto">
    Open trusted platforms in one distraction-free workspace.
  </p>
</header>

<!-- LAUNCHER CARDS -->
<div class="max-w-6xl mx-auto grid grid-cols-1 md:grid-cols-2 gap-6 px-6">

  <div class="bg-white rounded-xl shadow p-6">
    <h3 class="text-xl font-bold mb-2">Build With AI</h3>
    <p class="text-sm text-gray-600 mb-4">WordPress AI deep-dives & guides</p>
    <button onclick="openLauncher('wordpress')"
      class="w-full bg-blue-600 text-white py-3 rounded-xl font-bold">
      Open
    </button>
  </div>

  <div class="bg-white rounded-xl shadow p-6">
    <h3 class="text-xl font-bold mb-2">AI Knowledge Blog</h3>
    <p class="text-sm text-gray-600 mb-4">Beginner-friendly Blogger content</p>
    <button onclick="openLauncher('blogger')"
      class="w-full bg-emerald-600 text-white py-3 rounded-xl font-bold">
      Open
    </button>
  </div>

</div>

<!-- MODAL -->
<div class="modal-bg" id="modal">
  <div class="modal-box" id="modalBox">

    <!-- TABS -->
    <div class="tabs">
      <div class="tab active" data-tab="wordpress">WordPress</div>
      <div class="tab" data-tab="blogger">Blogger</div>
      <div class="tab" data-tab="signin">Sign In</div>
      <div class="tab" data-tab="about">About</div>
    </div>

    <!-- CONTROLS -->
    <div class="controls">
      <div class="ctrl-btn" onclick="goBack()">⟵ Back</div>
      <div class="ctrl-btn" onclick="goForward()">⟶ Forward</div>
      <div class="ctrl-btn" onclick="toggleFS()">⛶ Fullscreen</div>
      <div class="ctrl-btn" onclick="closeLauncher()">✕ Close</div>
    </div>

    <!-- IFRAME -->
    <iframe id="frame"></iframe>

  </div>
</div>

<script>
const modal = document.getElementById("modal");
const frame = document.getElementById("frame");
const tabs = document.querySelectorAll(".tab");

/* ===== URL MAP (FIXED) ===== */
const URLS = {
  wordpress: "https://debeatzgh.wordpress.com/build-with-ai-2/",
  blogger: "https://debeatzgh2.blogspot.com/",
  signin: "https://docs.google.com/forms/d/e/1FAIpQLSdXCPUz1JBq0W8MHN9VOE0p6cnp5Wtr74Ox2gqLLyzKi0UwKA/viewform",
  about: "https://form.jotform.com/241335470278053"
};

/* ===== HISTORY ===== */
let historyStack = [];
let historyIndex = -1;

function load(url){
  frame.src = url;
  if(historyStack[historyIndex] !== url){
    historyStack = historyStack.slice(0, historyIndex + 1);
    historyStack.push(url);
    historyIndex++;
  }
}

/* ===== OPEN ===== */
function openLauncher(tab){
  modal.style.display = "flex";
  switchTab(tab);
}

/* ===== CLOSE ===== */
function closeLauncher(){
  modal.style.display = "none";
  frame.src = "";
  historyStack = [];
  historyIndex = -1;
  if(document.fullscreenElement) document.exitFullscreen();
}

/* ===== SWITCH TAB (FIXED) ===== */
tabs.forEach(tabEl => {
  tabEl.addEventListener("click", () => {
    switchTab(tabEl.dataset.tab);
  });
});

function switchTab(tab){
  tabs.forEach(t => t.classList.remove("active"));
  document.querySelector(`.tab[data-tab="${tab}"]`).classList.add("active");
  load(URLS[tab]);
}

/* ===== NAVIGATION ===== */
function goBack(){
  if(historyIndex > 0){
    historyIndex--;
    frame.src = historyStack[historyIndex];
  }
}
function goForward(){
  if(historyIndex < historyStack.length - 1){
    historyIndex++;
    frame.src = historyStack[historyIndex];
  }
}

/* ===== FULLSCREEN ===== */
function toggleFS(){
  const el = document.getElementById("modalBox");
  if(!document.fullscreenElement) el.requestFullscreen();
  else document.exitFullscreen();
}
</script>

</body>
</html>


