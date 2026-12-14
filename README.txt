<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>TD 2026 Annual Impact Booklet — Student Worker Guide</title>
  <style>
    body {
      font-family: 'Segoe UI', Arial, sans-serif;
      background: #f4f4f4;
      padding: 32px;
      color: #222;
      max-width: 1100px;
      margin: 0 auto;
    }
    h1 { font-size: 1.5rem; color: #005587; margin-bottom: 4px; }
    h2 { font-size: 1.1rem; color: #005587; margin: 32px 0 10px 0; border-bottom: 2px solid #005587; padding-bottom: 6px; }
    h3 { font-size: 0.95rem; color: #005587; margin: 0 0 6px 0; }
    p { font-size: 0.88rem; line-height: 1.6; margin: 6px 0; }

    .intro-box {
      background: #fff;
      border-left: 5px solid #005587;
      border-radius: 6px;
      padding: 18px 22px;
      margin: 18px 0 28px 0;
      box-shadow: 0 1px 4px rgba(0,0,0,0.07);
    }
    .intro-box ul { margin: 8px 0 0 0; padding-left: 20px; font-size: 0.88rem; line-height: 1.8; }

    .legend {
      display: flex;
      gap: 20px;
      margin: 0 0 24px 0;
      font-size: 0.85rem;
      align-items: center;
    }
    .legend-item { display: flex; align-items: center; gap: 6px; }
    .swatch { width: 18px; height: 18px; border-radius: 3px; display: inline-block; }
    .blue-swatch { background: #005587; }
    .gray-swatch { background: #c8cdd1; border: 1px solid #bbb; }

    /* Slide cards */
    .slide-card {
      background: #fff;
      border-radius: 8px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.09);
      padding: 20px;
      margin-bottom: 24px;
      display: grid;
      grid-template-columns: 180px 1fr;
      gap: 24px;
      align-items: start;
    }
    .slide-card .slide-num {
      font-size: 0.7rem;
      font-weight: bold;
      text-transform: uppercase;
      letter-spacing: 0.06em;
      color: #fff;
      background: #005587;
      display: inline-block;
      padding: 2px 8px;
      border-radius: 3px;
      margin-bottom: 8px;
    }

    /* Thumbnail */
    .thumb {
      width: 100%;
      aspect-ratio: 4 / 3;
      border: 1px solid #ddd;
      border-radius: 4px;
      overflow: hidden;
      display: flex;
      flex-direction: column;
    }
    .B { background: #005587; }
    .G { background: #c8cdd1; }
    .row { display: flex; flex: 1; }
    .col { display: flex; flex-direction: column; }
    .f1 { flex: 1; }
    .f2 { flex: 2; }
    .f3 { flex: 3; }
    .f4 { flex: 4; }
    .gap { gap: 2px; }

    /* Content side */
    .slide-content h3 { font-size: 1rem; margin-bottom: 4px; }
    .slide-content .layout-desc {
      font-size: 0.8rem;
      color: #777;
      margin-bottom: 10px;
      font-style: italic;
    }

    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 0.82rem;
      margin-top: 8px;
    }
    th {
      background: #005587;
      color: #fff;
      padding: 7px 10px;
      text-align: left;
    }
    td { padding: 7px 10px; border-bottom: 1px solid #eee; }
    tr:nth-child(even) td { background: #f7f9fb; }

    .note {
      font-size: 0.8rem;
      background: #eef4fb;
      border-left: 3px solid #005587;
      padding: 8px 12px;
      border-radius: 4px;
      margin-top: 10px;
      color: #333;
    }
    .ask {
      background: #fff8e1;
      border-left: 3px solid #f0a500;
      color: #7a5500;
    }

    /* Checklist */
    .checklist {
      background: #fff;
      border-radius: 8px;
      padding: 20px 24px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
      margin-top: 36px;
    }
    .checklist ul { list-style: none; padding: 0; margin: 0; }
    .checklist li {
      padding: 7px 0;
      font-size: 0.88rem;
      border-bottom: 1px solid #eee;
      display: flex;
      align-items: center;
      gap: 10px;
    }
    .checklist li:last-child { border-bottom: none; }
    .checklist li::before {
      content: "☐";
      font-size: 1rem;
      color: #005587;
    }

    /* Pending table */
    .pending {
      background: #fff;
      border-radius: 8px;
      padding: 20px 24px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.08);
      margin-top: 24px;
    }

    @media (max-width: 600px) {
      .slide-card { grid-template-columns: 1fr; }
    }
  </style>
</head>
<body>

<h1>TD 2026 Annual Impact Booklet — Student Worker Guide</h1>
<p style="color:#555; font-size:0.88rem;">For: <strong>Jansyn</strong> &nbsp;|&nbsp; Prepared by: <strong>Javier Pineda</strong></p>

<div class="intro-box">
  <h3>What We're Building</h3>
  <p>This is a <strong>flipbook-style impact booklet</strong> for Talent Development's 2026 Annual Report. Think magazine, not a list. When someone opens it, they should feel like TD had a big, meaningful year — and the numbers should prove it.</p>
  <p>The Canva template has <strong>18 slides</strong> already laid out for you. Your job is to fill each slide with the right content, following this guide one slide at a time.</p>
  <ul>
    <li>🔵 <strong>Blue areas = photos or images.</strong> Every blue block needs a real photo — no color fills.</li>
    <li>⬜ <strong>Gray areas = text.</strong> Keep copy short — no paragraph longer than 2 sentences per slide.</li>
    <li>Every slide needs <strong>at least one real number</strong> where stats are called for.</li>
    <li>If a number is missing, type <strong>[ASK JAVIER]</strong> in that spot — never make up a number.</li>
    <li>Tone is <strong>warm, proud, and professional.</strong> This celebrates TD's work.</li>
  </ul>
</div>

<div class="legend">
  <div class="legend-item"><div class="swatch blue-swatch"></div> Image area (blue)</div>
  <div class="legend-item"><div class="swatch gray-swatch"></div> Text / content area (gray)</div>
</div>

<h2>Slide-by-Slide Instructions</h2>

<!-- SLIDE 1 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 1</div>
    <div class="thumb col">
      <div class="B f2"></div>
      <div class="G f1"></div>
      <div class="B f2"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Cover Page</h3>
    <div class="layout-desc">Blue top band · Gray center band · Blue bottom band</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue top</td><td>Tulane campus or team photo (full width)</td></tr>
        <tr><td>Gray center</td><td><strong>Title:</strong> Talent Development 2026 Annual Impact Report</td></tr>
        <tr><td>Gray center</td><td><strong>Subtitle:</strong> A Year of Growth, Connection, and Excellence</td></tr>
        <tr><td>Blue bottom</td><td>Tulane HR logo + TD wordmark</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 2 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 2</div>
    <div class="thumb row gap">
      <div class="G f1"></div>
      <div class="G f1"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Introduction / Table of Contents</h3>
    <div class="layout-desc">Two equal gray panels side by side</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Left column heading</td><td>A Message from Talent Development</td></tr>
        <tr><td>Left column body</td><td><em>"2026 was a year defined by growth — not just for the staff we serve, but for our team. From launching WaveWorks to celebrating over 600 staff milestones, we showed up for Tulane every single week."</em></td></tr>
        <tr><td>Right column heading</td><td>What's Inside</td></tr>
        <tr><td>Right column body</td><td>01 Orientation · 02 Learning &amp; Development · 03 Performance Management · 04 Recognition</td></tr>
      </tbody>
    </table>
    <div class="note">📌 Ask Javier if he wants to approve the message text before you finalize this slide.</div>
  </div>
</div>

<!-- SLIDE 3 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 3</div>
    <div class="thumb col">
      <div class="G f1"></div>
      <div class="G f3"></div>
      <div class="B f1"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Year at a Glance</h3>
    <div class="layout-desc">Gray top header · Large gray body for stats · Blue accent bar at bottom</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray top</td><td><strong>Heading:</strong> "2026 By the Numbers"</td></tr>
        <tr><td>Gray middle</td><td>6 bold stats (see below) — large number, short label underneath each</td></tr>
        <tr><td>Blue bottom</td><td>Tulane branding / section label</td></tr>
      </tbody>
    </table>
    <table style="margin-top:10px;">
      <thead><tr><th>Stat Label</th><th>Number</th></tr></thead>
      <tbody>
        <tr><td>New hires welcomed</td><td><strong>1,207</strong></td></tr>
        <tr><td>Learning Lineup articles published</td><td><strong>64</strong></td></tr>
        <tr><td>Professional Development Week sessions</td><td><strong>37</strong></td></tr>
        <tr><td>Employee Resource Fair vendors</td><td><strong>50</strong></td></tr>
        <tr><td>Staff milestones celebrated</td><td><strong>602</strong></td></tr>
        <tr><td>Spotlight Speakers featured</td><td><strong>42</strong></td></tr>
      </tbody>
    </table>
    <div class="note">💡 Layout tip: Think scoreboard — big number on top, short label underneath. 3 stats on the left, 3 on the right.</div>
  </div>
</div>

<!-- SLIDE 4 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 4</div>
    <div class="thumb row gap">
      <div class="G f3"></div>
      <div class="col f2 gap">
        <div class="B f1"></div>
        <div class="G f1"></div>
        <div class="B f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Section Intro — Orientation</h3>
    <div class="layout-desc">Gray left panel · Right column alternates image–text–image</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray left — section label</td><td>01 / Orientation</td></tr>
        <tr><td>Gray left — headline</td><td><em>"Every Journey at Tulane Starts Here"</em></td></tr>
        <tr><td>Gray left — body</td><td><em>Welcoming new staff, introducing our systems, and grounding employees in Tulane's values — from day one.</em></td></tr>
        <tr><td>Top blue box</td><td>Photo from a New Hire Orientation session</td></tr>
        <tr><td>Middle gray box</td><td>Pull stat: "1,207 new hires welcomed in 2026"</td></tr>
        <tr><td>Bottom blue box</td><td>Photo of a Spotlight Speaker presenting</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 5 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 5</div>
    <div class="thumb col">
      <div class="B f2"></div>
      <div class="row gap f3">
        <div class="G f1"></div>
        <div class="G f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Orientation Highlights</h3>
    <div class="layout-desc">Full-width blue image on top · Two gray columns below</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue top</td><td>Wide photo from a Friday orientation session</td></tr>
        <tr><td>Gray left column heading</td><td>New Hire Friday Orientation</td></tr>
        <tr><td>Gray left column body</td><td>Weekly in-person welcome for all new Tulane staff, every Friday on the Uptown Campus throughout the year.</td></tr>
        <tr><td>Gray right column heading</td><td>Tulane Spotlight Speaker Series</td></tr>
        <tr><td>Gray right column body</td><td>42 speakers recruited, 22 actively sharing their Tulane story with new hires every week.</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 6 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 6</div>
    <div class="thumb row gap">
      <div class="B f2"></div>
      <div class="G f3"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Spotlight Speaker Feature</h3>
    <div class="layout-desc">Tall blue image on left · Gray text panel on right</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue left</td><td>Photo of a speaker presenting at orientation — the laughing woman with the microphone already in the Canva is perfect ✅</td></tr>
        <tr><td>Gray right — heading</td><td>Tulane Spotlight Speaker Series</td></tr>
        <tr><td>Gray right — rating</td><td><strong>4.92 / 5.0 — New Hire Orientation rating (74 responses)</strong></td></tr>
        <tr><td>Gray right — stat 1</td><td><strong>42 speakers recruited</strong></td></tr>
        <tr><td>Gray right — stat 2</td><td><strong>22 actively presenting every week</strong></td></tr>
        <tr><td>Gray right — testimony</td><td>Use this confirmed quote: <em>"I am excited to join Tulane and feel much more confident starting my journey here."</em><br><br>Then find 2–3 more quotes from the orientation feedback file that talk about how the program helped them feel welcomed or prepared — not about the facilitator. Focus on quotes that mention Tulane, feeling ready, or being excited to start.</td></tr>
      </tbody>
    </table>
    <div class="note">💡 Spotlight Speaker is part of the weekly Friday Orientation session — it is not a separate event. No separate attendance count is needed. The 1,207 new hire number covers this.</div>
    <div class="note">💡 All testimony quotes should be about the <strong>orientation experience</strong> — how it helped people get started at Tulane — not about any individual person running the session.</div>
  </div>
</div>

<!-- SLIDE 7 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 7</div>
    <div class="thumb row gap">
      <div class="col f1 gap">
        <div class="G f1"></div>
        <div class="G f1"></div>
        <div class="G f1"></div>
      </div>
      <div class="col f1 gap">
        <div class="G f1"></div>
        <div class="G f1"></div>
        <div class="G f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Orientation: What New Hires Learn</h3>
    <div class="layout-desc">Six equal gray cells in a 2×3 grid — use as stat or feature cards</div>
    <table>
      <thead><tr><th>Card</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Card 1</td><td><strong>New Hire Friday Orientation</strong> — Weekly in-person welcome every Friday on the Uptown Campus</td></tr>
        <tr><td>Card 2</td><td><strong>Tulane Spotlight Speaker Series</strong> — Real Tulane voices sharing their story with new hires every week</td></tr>
        <tr><td>Card 3</td><td><strong>Rooted in Core Values</strong> — Grounding new staff in Tulane's 5 core values from day one</td></tr>
        <tr><td>Card 4</td><td><strong>Performance vs. Development Goals</strong> — Introducing new hires to how goal-setting works at Tulane</td></tr>
        <tr><td>Card 5</td><td><strong>WaveWorks Navigation</strong> — Showing new hires where to go in WaveWorks so they don't feel lost</td></tr>
        <tr><td>Card 6</td><td><strong>Manager Orientation Sessions</strong> — Helping new managers understand their role and tools at Tulane</td></tr>
      </tbody>
    </table>
    <div class="note">💡 Important: Orientation is about welcoming and orienting new staff — not performance management training. WaveWorks appears here only as navigation help ("here's where to go"), not goal-setting or reviews. Each card should have a bold short title and 1 sentence of description.</div>
  </div>
</div>

<!-- SLIDE 8 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 8</div>
    <div class="thumb row gap">
      <div class="col f3 gap">
        <div class="G f3"></div>
        <div class="G f1"></div>
      </div>
      <div class="B f2"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Section Intro — Learning &amp; Development</h3>
    <div class="layout-desc">Gray left panel (text) · Tall blue image on right</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray left — section label</td><td>02 / Learning &amp; Development</td></tr>
        <tr><td>Gray left — headline</td><td><em>"Building Skills That Last"</em></td></tr>
        <tr><td>Gray left — body</td><td><em>From LinkedIn Learning highlights to live workshops and Professional Development Week, TD kept Tulane staff growing all year long.</em></td></tr>
        <tr><td>Gray left — stat</td><td>64 articles published · 212 LinkedIn posts live</td></tr>
        <tr><td>Blue right</td><td>Photo from a workshop, PDW session, or training event</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 9 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 9</div>
    <div class="thumb row gap">
      <div class="G f3"></div>
      <div class="col f2 gap">
        <div class="B f1"></div>
        <div class="B f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>The Learning Lineup</h3>
    <div class="layout-desc">Gray left panel · Two stacked blue image boxes on right</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray left — heading</td><td>The Learning Lineup</td></tr>
        <tr><td>Gray left — body</td><td><em>Every week, TD delivered curated learning content directly to Tulane staff — covering topics from time management to collaborative communication.</em></td></tr>
        <tr><td>Gray left — stat</td><td><strong>64 articles</strong> published · <strong>212 LinkedIn posts</strong> live</td></tr>
        <tr><td>Blue top right</td><td>Screenshot or graphic of a Learning Lineup article</td></tr>
        <tr><td>Blue bottom right</td><td>Screenshot of a LinkedIn post or newsletter header</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 10 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 10</div>
    <div class="thumb col">
      <div class="B f2"></div>
      <div class="row gap f3">
        <div class="G f1"></div>
        <div class="G f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>L&amp;D Highlights</h3>
    <div class="layout-desc">Full-width blue image on top · Two gray columns below</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue top</td><td>Photo from a learning session or the Andrea Flack-Wetherald talk</td></tr>
        <tr><td>Gray left column — heading</td><td>Featured Programs</td></tr>
        <tr><td>Gray left column — list</td><td>Mastering Self Motivation · The Courage to Change · Career Advancement Tips · Building Winning Teams · Prioritization Course</td></tr>
        <tr><td>Gray right column — heading</td><td>More Highlights</td></tr>
        <tr><td>Gray right column — list</td><td>Problem Solving &amp; Decision Making · Zoom AI &amp; Collaborative Communication · Growing Through Connection · Andrea Flack-Wetherald Talk (Nov)</td></tr>
      </tbody>
    </table>
    <div class="note">💡 Keep each title to one line. These can be small cards or a simple two-column list.</div>
  </div>
</div>

<!-- SLIDE 11 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 11</div>
    <div class="thumb col">
      <div class="B" style="flex:1"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Professional Development Week — Statement Slide</h3>
    <div class="layout-desc">Full blue page — bold statement only</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Full background</td><td>Full-bleed PDW photo — the LEGO group photo already in the Canva is great ✅</td></tr>
        <tr><td>Overlay — headline</td><td>Professional Development Week</td></tr>
        <tr><td>Overlay — date</td><td>September 2026</td></tr>
        <tr><td>Overlay — stat 1</td><td><strong>768 unique attendees</strong></td></tr>
        <tr><td>Overlay — stat 2</td><td><strong>34 sessions · 4.60 / 5.0 overall rating</strong></td></tr>
        <tr><td>Overlay — stat 3</td><td><strong>63% of attendees came back for more than one session</strong></td></tr>
        <tr><td>Overlay — subhead</td><td>Wellbeing · WaveWorks · LEGO Sessions · Hidden Gems</td></tr>
      </tbody>
    </table>
    <div class="note">📌 This slide should feel like a <strong>poster</strong> — big image, big text, minimal words. Use white text over the photo.</div>
    <div class="note">💡 Top session: TulaneAI Fundamentals (275 attendees) — you can call that out as a fun fact if space allows.</div>
  </div>
</div>

<!-- SLIDE 12 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 12</div>
    <div class="thumb col">
      <div class="B f2"></div>
      <div class="G f1"></div>
      <div class="row gap f2">
        <div class="G f1"></div>
        <div class="G f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Section Intro — Performance Management</h3>
    <div class="layout-desc">Blue top image · Gray title band · Two gray columns below</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue top</td><td>Photo from a WaveWorks training or manager session</td></tr>
        <tr><td>Gray band — section label</td><td>03 / Performance Management</td></tr>
        <tr><td>Gray band — headline</td><td><em>"A Culture of Continuous Growth"</em></td></tr>
        <tr><td>Gray left column</td><td><em>In 2026, TD helped Tulane move from once-a-year check-ins to year-round partnerships between employees and managers.</em></td></tr>
        <tr><td>Gray right column</td><td>Key milestone: <strong>Annual Performance Review went live December 1, 2026</strong> — for all Tulane staff.</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 13 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 13</div>
    <div class="thumb row gap">
      <div class="G f3"></div>
      <div class="col f2 gap">
        <div class="B f3"></div>
        <div class="G f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>WaveWorks Story</h3>
    <div class="layout-desc">Gray left panel · Blue image right (tall) with gray accent below</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray left — heading</td><td>Introducing WaveWorks</td></tr>
        <tr><td>Gray left — body</td><td><em>In 2026, Tulane launched WaveWorks — a new performance management system built for continuous feedback, goal tracking, and employee development year-round.</em></td></tr>
        <tr><td>Gray left — timeline</td><td>Feb: Performance Management in WaveWorks → June: Adding Goals → Oct: Welcoming CPM → Dec: Annual Review</td></tr>
        <tr><td>Gray left — enrollment stat</td><td><strong>477 employees enrolled in live WaveWorks performance review sessions</strong> (193 all-staff + 228 managers + 56 employee showcase)</td></tr>
        <tr><td>Gray left — stat 2</td><td>[ASK JENNA — # of employees with active goals in WaveWorks]</td></tr>
        <tr><td>Blue right</td><td>Screenshot of WaveWorks dashboard or a training session photo</td></tr>
        <tr><td>Gray bottom right</td><td>Short caption or tagline</td></tr>
      </tbody>
    </table>
    <div class="note ask">📌 [ASK JENNA] for WaveWorks active goal count — this number comes from the Oracle/WaveWorks admin dashboard and Jenna will have access to pull it.</div>
  </div>
</div>

<!-- SLIDE 14 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 14</div>
    <div class="thumb row gap">
      <div class="G f3"></div>
      <div class="col f2 gap">
        <div class="B f1"></div>
        <div class="B f1"></div>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Competencies in Action</h3>
    <div class="layout-desc">Gray left panel · Two stacked blue image boxes on right</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray left — heading</td><td>Competencies in Action</td></tr>
        <tr><td>Gray left — body</td><td><em>TD introduced, taught, and reinforced Tulane's competency framework all year — helping staff and managers understand how their work connects to institutional goals.</em></td></tr>
        <tr><td>Gray left — list</td><td>2026 Competencies (Feb) · Competency Info Sessions (Mar) · Flexibility &amp; Growth (Apr) · Customer Focus: Service That Shines (Apr) · Manager Competencies in WaveWorks (Jun) · Building Winning Teams – Manager Competencies (Sept)</td></tr>
        <tr><td>Blue top right</td><td>Graphic of Tulane's competency framework or wheel</td></tr>
        <tr><td>Blue bottom right</td><td>Photo from a competency session</td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 15 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 15</div>
    <div class="thumb col">
      <div class="G f3"></div>
      <div class="B f1"></div>
      <div class="G f1"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Section Intro — Recognition</h3>
    <div class="layout-desc">Gray top for section title + narrative · Blue accent image band · Gray footer</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Gray top — section label</td><td>04 / Recognition</td></tr>
        <tr><td>Gray top — headline</td><td><em>"Celebrating the People Who Make Tulane Great"</em></td></tr>
        <tr><td>Gray top — body</td><td><em>From milestones to football games, TD made sure no achievement went unnoticed in 2026.</em></td></tr>
        <tr><td>Blue band</td><td>Wide photo from Employee Appreciation Week or the Resource Fair</td></tr>
        <tr><td>Gray footer</td><td>Pull stat: <strong>602 staff milestones celebrated</strong></td></tr>
      </tbody>
    </table>
  </div>
</div>

<!-- SLIDE 16 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 16</div>
    <div class="thumb col gap">
      <div class="B f1"></div>
      <div class="G f1"></div>
      <div class="G f1"></div>
      <div class="B f1"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Staff Milestones &amp; Awards</h3>
    <div class="layout-desc">Alternating blue–gray–gray–blue horizontal stripes</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue top stripe</td><td><strong>Heading:</strong> 2026 Staff Recognition Milestones — award photo</td></tr>
        <tr><td>Gray row 1</td><td><strong>602 total milestones</strong> — 5 yrs: 219 · 10 yrs: 120 · 15 yrs: 91 · 20 yrs: 76 · 25 yrs: 47 · 30 yrs: 27 · 35 yrs: 15 · 40 yrs: 7</td></tr>
        <tr><td>Gray row 2</td><td>🏆 Spirit of Tulane Award — 18 recipients · President's Team Excellence — 10 · President's Staff Excellence — 8</td></tr>
        <tr><td>Blue bottom stripe</td><td>Photo from an awards ceremony or milestone event</td></tr>
      </tbody>
    </table>
    <div class="note">💡 Consider using a simple dot or bar graphic for the milestone year breakdown — it reads faster than a text list.</div>
  </div>
</div>

<!-- SLIDE 17 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 17</div>
    <div class="thumb col">
      <div class="B f2"></div>
      <div class="G f2"></div>
      <div class="B f1"></div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Employee Appreciation Week &amp; Resource Fair</h3>
    <div class="layout-desc">Blue top image · Gray center for event details · Blue bottom accent</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Blue top</td><td>Photo from Employee Appreciation Week or the football game</td></tr>
        <tr><td>Gray center — left</td><td><strong>Employee Appreciation Week — October</strong><br>Raffle prizes (hotel stay, Jazzfest) · Free coffee across 3 campuses · Employee discounts · Free Reily membership · Appreciation Football Game Oct. 24<br><strong>1,382 raffle entries · 1,240 Kudos sent during October</strong></td></tr>
        <tr><td>Gray center — right</td><td><strong>Employee Resource Fair — September</strong><br>50 vendors and campus partners. Staff connected with resources across health, wellness, finance, and professional development.<br><strong>402 employees attended · 90% rated it Very Good or Excellent · 100% of vendors said they'd return</strong></td></tr>
        <tr><td>Blue bottom</td><td>Tulane branding / tagline</td></tr>
      </tbody>
    </table>
    <div class="note">💡 All numbers on this slide are confirmed — no placeholders needed. The 1,240 Kudos spike in October is a direct result of Appreciation Week — it shows real cultural impact, not just an event.</div>
  </div>
</div>

<!-- SLIDE 18 -->
<div class="slide-card">
  <div>
    <div class="slide-num">Slide 18</div>
    <div class="thumb col">
      <div class="G" style="flex:1; display:flex; align-items:center; justify-content:center;">
        <span style="font-size:0.65rem; color:#888; font-style:italic;">thank you</span>
      </div>
    </div>
  </div>
  <div class="slide-content">
    <h3>Closing / Thank You</h3>
    <div class="layout-desc">All gray · Centered text · Clean and simple</div>
    <table>
      <thead><tr><th>Area</th><th>What to put</th></tr></thead>
      <tbody>
        <tr><td>Center — heading</td><td>Thank You for a Remarkable Year</td></tr>
        <tr><td>Center — subhead</td><td><em>Here's to everything we'll build together in 2027.</em></td></tr>
        <tr><td>Center — logos</td><td>Tulane HR + Talent Development</td></tr>
        <tr><td>Center — link</td><td>hr.tulane.edu/talent-development-training</td></tr>
      </tbody>
    </table>
    <div class="note">💡 Keep this slide clean and minimal. Less is more on a closing slide.</div>
  </div>
</div>

<!-- PENDING DATA TABLE -->
<div class="pending">
  <h2 style="margin-top:0; border:none; padding:0;">📋 Still Needed from Javier Before Finalizing</h2>
  <table>
    <thead>
      <tr><th>Item</th><th>Goes on Slide</th><th>Status</th></tr>
    </thead>
    <tbody>
      <tr><td>WaveWorks active goal count — <strong>ask Jenna</strong></td><td>Slide 13</td><td>⏳ Still needed</td></tr>
      <tr><td>2–3 additional testimony quotes from orientation feedback file (about the program, not the facilitator)</td><td>Slide 6</td><td>⏳ Jansyn to pull from feedback file</td></tr>
      <tr style="background:#f0f8f0;"><td>PDW total unique attendees (768) + rating (4.60/5)</td><td>Slide 11</td><td>✅ Confirmed</td></tr>
      <tr style="background:#f0f8f0;"><td>Employee Resource Fair attendance (402) + survey scores</td><td>Slide 17</td><td>✅ Confirmed</td></tr>
      <tr style="background:#f0f8f0;"><td>Appreciation Week raffle entries (1,382) + Kudos (1,240)</td><td>Slide 17</td><td>✅ Confirmed</td></tr>
      <tr style="background:#f0f8f0;"><td>Total Kudos submitted in 2026 (1,880)</td><td>Slide 16</td><td>✅ Confirmed</td></tr>
      <tr style="background:#f0f8f0;"><td>LinkedIn Learning hours (4,506) + completions (2,995)</td><td>Slide 9 or 10</td><td>✅ Confirmed</td></tr>
    </tbody>
  </table>
  <p style="font-size:0.82rem; margin-top:10px; color:#555;">Only <strong>1 data point</strong> is still outstanding: WaveWorks adoption numbers. Everything else is ready to go.</p>
</div>

<!-- CHECKLIST -->
<div class="checklist">
  <h2 style="margin-top:0; border:none; padding:0;">✅ Before You Submit — Checklist</h2>
  <ul>
    <li>All 18 slides have content filled in</li>
    <li>Every blue area has a real photo (no color fills)</li>
    <li>All known numbers are filled in with real data</li>
    <li>Every missing number is flagged with [ASK JAVIER]</li>
    <li>No slide has a paragraph longer than 2 sentences</li>
    <li>Fonts and branding are consistent throughout</li>
    <li>Final version shared with Javier for review before publishing</li>
  </ul>
</div>

</body>
</html>
