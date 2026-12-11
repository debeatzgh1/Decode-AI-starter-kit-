<!-- ===================== MULTI-GUIDE EBOOK LIBRARY (TABBED + MINI CAROUSELS) ===================== -->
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
    <h2 class="guide-title">How to Use AI t
