<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AP Macroeconomics — Complete Study Guide</title>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:ital,wght@0,400;0,600;0,700;1,400;1,600&family=JetBrains+Mono:wght@300;400;500;600&family=Outfit:wght@300;400;500;600&display=swap" rel="stylesheet">
<style>
:root {
  --bg: #0b0c0e;
  --s1: #111316;
  --s2: #17191d;
  --s3: #1e2026;
  --border: #2c2f38;
  --border2: #383c47;
  --text: #ddd9d0;
  --muted: #6b6d78;
  --dim: #3d4050;

  /* accent palette */
  --gold: #c8a45a;
  --gold2: #e8c87a;
  --teal: #4ab8a8;
  --blue: #5b8fe8;
  --red: #e05a5a;
  --green: #5ab87a;
  --purple: #9b7be8;
  --orange: #e8855a;

  /* semantic */
  --warn: var(--red);
  --ok: var(--green);
  --info: var(--blue);
  --flag: var(--orange);
}

*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }

html { scroll-behavior: smooth; }

body {
  background: var(--bg);
  color: var(--text);
  font-family: 'Outfit', sans-serif;
  font-size: 15px;
  line-height: 1.7;
  min-height: 100vh;
}

/* ─── HERO ─── */
.hero {
  min-height: 340px;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  text-align: center;
  padding: 70px 32px 60px;
  position: relative;
  overflow: hidden;
  background: var(--bg);
}
.hero-grid {
  position: absolute; inset: 0;
  background-image:
    linear-gradient(rgba(200,164,90,0.06) 1px, transparent 1px),
    linear-gradient(90deg, rgba(200,164,90,0.06) 1px, transparent 1px);
  background-size: 48px 48px;
  mask-image: radial-gradient(ellipse 80% 80% at 50% 50%, black 20%, transparent 100%);
}
.hero-glow {
  position: absolute;
  width: 600px; height: 300px;
  background: radial-gradient(ellipse, rgba(200,164,90,0.08) 0%, transparent 70%);
  top: 0; left: 50%; transform: translateX(-50%);
  pointer-events: none;
}
.hero-eye {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px; letter-spacing: 0.35em;
  text-transform: uppercase; color: var(--gold);
  margin-bottom: 20px;
  opacity: 0; animation: fadeup .6s ease forwards .1s;
}
.hero h1 {
  font-family: 'Cormorant Garamond', serif;
  font-size: clamp(48px, 8vw, 90px);
  font-weight: 700;
  line-height: 1;
  color: var(--text);
  letter-spacing: -0.01em;
  opacity: 0; animation: fadeup .6s ease forwards .2s;
}
.hero h1 em {
  font-style: italic;
  background: linear-gradient(135deg, var(--gold2), var(--gold));
  -webkit-background-clip: text; -webkit-text-fill-color: transparent; background-clip: text;
}
.hero-sub {
  margin-top: 16px; font-size: 14px; color: var(--muted);
  font-family: 'JetBrains Mono', monospace; letter-spacing: 0.05em;
  opacity: 0; animation: fadeup .6s ease forwards .3s;
}
.hero-pills {
  display: flex; gap: 8px; justify-content: center; flex-wrap: wrap;
  margin-top: 32px;
  opacity: 0; animation: fadeup .6s ease forwards .45s;
}
.pill {
  font-family: 'JetBrains Mono', monospace;
  font-size: 9.5px; letter-spacing: 0.15em; text-transform: uppercase;
  padding: 5px 13px; border-radius: 20px; border: 1px solid;
}
.pill-r { border-color: var(--red); color: var(--red); background: rgba(224,90,90,.06); }
.pill-g { border-color: var(--green); color: var(--green); background: rgba(90,184,122,.06); }
.pill-b { border-color: var(--blue); color: var(--blue); background: rgba(91,143,232,.06); }
.pill-o { border-color: var(--orange); color: var(--orange); background: rgba(232,133,90,.06); }

/* ─── STICKY NAV ─── */
.nav-wrap {
  position: sticky; top: 0; z-index: 200;
  background: rgba(11,12,14,.92);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border);
}
.nav {
  display: flex; overflow-x: auto; scrollbar-width: none;
  padding: 0 24px;
  max-width: 1100px; margin: 0 auto;
}
.nav::-webkit-scrollbar { display: none; }
.nav a {
  font-family: 'JetBrains Mono', monospace;
  font-size: 9.5px; letter-spacing: 0.12em; text-transform: uppercase;
  color: var(--muted); text-decoration: none;
  padding: 13px 13px; white-space: nowrap;
  border-bottom: 2px solid transparent;
  transition: color .2s, border-color .2s;
}
.nav a:hover { color: var(--gold); border-bottom-color: var(--gold); }

/* ─── LAYOUT ─── */
.page { max-width: 980px; margin: 0 auto; padding: 0 24px 100px; }

/* ─── UNIT SECTION ─── */
.unit {
  margin-top: 72px;
  opacity: 0; animation: fadeup .5s ease forwards .05s;
}
.unit-header {
  display: flex; align-items: center; gap: 16px;
  margin-bottom: 32px; padding-bottom: 16px;
  border-bottom: 1px solid var(--border);
}
.unit-badge {
  font-family: 'JetBrains Mono', monospace;
  font-size: 9px; letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--bg); background: var(--gold);
  padding: 4px 10px; border-radius: 2px; flex-shrink: 0;
}
.unit-badge.r { background: var(--red); }
.unit-badge.b { background: var(--blue); }
.unit-badge.g { background: var(--green); }
.unit-badge.p { background: var(--purple); }
.unit-badge.t { background: var(--teal); }
.unit-badge.o { background: var(--orange); }

.unit-title {
  font-family: 'Cormorant Garamond', serif;
  font-size: 28px; font-weight: 600;
  color: var(--text);
}
.unit-status {
  margin-left: auto; flex-shrink: 0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 9px; letter-spacing: 0.12em; text-transform: uppercase;
  padding: 4px 10px; border: 1px solid; border-radius: 2px;
}
.us-r { border-color: var(--red); color: var(--red); }
.us-o { border-color: var(--orange); color: var(--orange); }
.us-g { border-color: var(--green); color: var(--green); }

/* ─── CARD ─── */
.cards { display: grid; gap: 14px; }
.card {
  background: var(--s1);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 24px 26px;
  transition: border-color .2s;
}
.card:hover { border-color: var(--border2); }
.card.warn { border-left: 3px solid var(--red); }
.card.flag { border-left: 3px solid var(--orange); }
.card.good { border-left: 3px solid var(--green); }

.ctitle {
  font-family: 'JetBrains Mono', monospace;
  font-size: 10.5px; letter-spacing: 0.14em; text-transform: uppercase;
  color: var(--gold); margin-bottom: 16px;
  padding-bottom: 10px; border-bottom: 1px solid var(--border);
}
.ctitle.r { color: var(--red); }
.ctitle.b { color: var(--blue); }
.ctitle.g { color: var(--green); }
.ctitle.t { color: var(--teal); }
.ctitle.p { color: var(--purple); }

.card p, .card li { color: #b8b4ac; font-size: 14px; line-height: 1.8; }
.card ul, .card ol { padding-left: 20px; }
.card li { margin-bottom: 5px; }

/* ─── FORMULA GRID ─── */
.fg { display: grid; grid-template-columns: repeat(auto-fill, minmax(210px, 1fr)); gap: 10px; margin: 14px 0; }
.fm {
  background: var(--s2);
  border: 1px solid var(--border);
  border-radius: 3px;
  padding: 14px 16px;
}
.fm-lbl { font-family: 'JetBrains Mono', monospace; font-size: 9px; color: var(--muted); letter-spacing: 0.15em; text-transform: uppercase; margin-bottom: 6px; }
.fm-eq { font-family: 'JetBrains Mono', monospace; font-size: 14px; color: var(--gold2); font-weight: 500; line-height: 1.4; }
.fm-note { font-size: 12px; color: var(--muted); margin-top: 5px; line-height: 1.5; }

/* ─── CALLOUTS ─── */
.rule {
  background: rgba(200,164,90,.05);
  border: 1px solid rgba(200,164,90,.2);
  border-left: 3px solid var(--gold);
  border-radius: 2px; padding: 13px 16px;
  font-size: 14px; color: #c0bdb5; margin: 10px 0;
}
.rule strong { color: var(--gold2); }
.warn-box {
  background: rgba(224,90,90,.06);
  border: 1px solid rgba(224,90,90,.25);
  border-left: 3px solid var(--red);
  border-radius: 2px; padding: 12px 16px;
  font-size: 13px; color: #e8a0a0; margin: 10px 0;
}
.tip-box {
  background: rgba(90,184,122,.05);
  border: 1px solid rgba(90,184,122,.2);
  border-left: 3px solid var(--green);
  border-radius: 2px; padding: 12px 16px;
  font-size: 13px; color: #90d8a8; margin: 10px 0;
}
.flag-box {
  background: rgba(232,133,90,.05);
  border: 1px solid rgba(232,133,90,.25);
  border-left: 3px solid var(--orange);
  border-radius: 2px; padding: 12px 16px;
  font-size: 13px; color: #e8b090; margin: 10px 0;
}

/* ─── TABLE ─── */
.t { width: 100%; border-collapse: collapse; margin: 12px 0; font-size: 13px; }
.t th, .t td { border: 1px solid var(--border); padding: 10px 14px; text-align: left; vertical-align: top; }
.t th {
  background: var(--s3);
  color: var(--gold);
  font-family: 'JetBrains Mono', monospace;
  font-size: 9.5px; letter-spacing: 0.1em; text-transform: uppercase;
}
.t tr:nth-child(even) td { background: var(--s2); }
.t td { color: #b0ada6; }
.t td:first-child { color: var(--teal); font-family: 'JetBrains Mono', monospace; font-size: 12px; }
.t .r { color: var(--red) !important; }
.t .g { color: var(--green) !important; }
.t .o { color: var(--orange) !important; }

/* ─── CHAIN REACTIONS ─── */
.chain { display: flex; align-items: center; flex-wrap: wrap; gap: 6px; margin: 14px 0; }
.cs {
  font-family: 'JetBrains Mono', monospace; font-size: 11.5px;
  padding: 7px 12px; border-radius: 3px;
  background: var(--s3); color: var(--text); border: 1px solid var(--border);
}
.cs.r { background: rgba(224,90,90,.12); border-color: rgba(224,90,90,.3); color: var(--red); }
.cs.g { background: rgba(90,184,122,.1); border-color: rgba(90,184,122,.3); color: var(--green); }
.cs.o { background: rgba(232,133,90,.1); border-color: rgba(232,133,90,.3); color: var(--orange); }
.cs.b { background: rgba(91,143,232,.1); border-color: rgba(91,143,232,.3); color: var(--blue); }
.ca { color: var(--muted); font-size: 20px; line-height: 1; }

/* ─── CHECKLIST ─── */
.cl { list-style: none; padding: 0; }
.cl li {
  display: flex; align-items: flex-start; gap: 12px;
  padding: 10px 0; border-bottom: 1px solid var(--border);
  font-size: 14px; color: #b0ada6;
}
.cl li::before {
  content: '□';
  font-family: 'JetBrains Mono', monospace;
  color: var(--gold); flex-shrink: 0; margin-top: 2px; font-size: 13px;
}
.cl li.r::before { color: var(--red); content: '⚠'; }

/* ─── GRAPH BOX ─── */
.gbox {
  background: var(--s2);
  border: 1px solid var(--border);
  border-radius: 4px;
  padding: 22px 24px;
  margin: 14px 0;
  font-family: 'JetBrains Mono', monospace;
  font-size: 12px; line-height: 1.7;
  overflow-x: auto; color: var(--muted);
}
.gbox .ax { color: var(--dim); }
.gbox .S { color: var(--green); }
.gbox .D { color: var(--red); }
.gbox .D2 { color: var(--orange); }
.gbox .pt { color: var(--gold2); font-weight: 600; }
.gbox .lbl { color: var(--blue); }
.gbox .note { color: var(--purple); }

/* ─── TWO-COL ─── */
.two { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
@media (max-width: 640px) { .two { grid-template-columns: 1fr; } }

/* ─── DIVIDER ─── */
.divider {
  border: none; border-top: 1px solid var(--border);
  margin: 20px 0;
}

/* ─── SECTION LABEL ─── */
.section-lbl {
  font-family: 'JetBrains Mono', monospace;
  font-size: 9px; letter-spacing: 0.25em; text-transform: uppercase;
  color: var(--muted); margin: 20px 0 10px;
}

/* ─── HIGHLIGHT SPANS ─── */
.hl { font-family: 'JetBrains Mono', monospace; color: var(--gold2); }
.hr { color: var(--red); font-weight: 500; }
.hg { color: var(--green); font-weight: 500; }
.hb { color: var(--blue); font-weight: 500; }
.ht { color: var(--teal); font-weight: 500; }
.ho { color: var(--orange); font-weight: 500; }
b { color: var(--text); }

/* ─── FOOTER ─── */
.footer {
  text-align: center; padding: 48px 24px;
  font-family: 'JetBrains Mono', monospace;
  font-size: 10px; color: var(--dim); letter-spacing: 0.2em;
  border-top: 1px solid var(--border);
}

/* ─── ANIMATION ─── */
@keyframes fadeup {
  from { opacity: 0; transform: translateY(20px); }
  to   { opacity: 1; transform: translateY(0); }
}
</style>
</head>
<body>

<!-- HERO -->
<div class="hero">
  <div class="hero-grid"></div>
  <div class="hero-glow"></div>
  <div class="hero-eye">AP Macroeconomics · Complete Exam Guide · 3 Days Out</div>
  <h1>Macro<em>economics</em></h1>
  <p class="hero-sub">Every College Board topic · All formulas · All chain reactions · All graphs</p>
  <div class="hero-pills">
    <span class="pill pill-r">⚠ Weak: Loanable Funds & Crowding Out</span>
    <span class="pill pill-r">⚠ Weak: PPC · GDP Deflator</span>
    <span class="pill pill-o">↗ Thin: Money Market · MV=PQ · Phillips Curve</span>
    <span class="pill pill-b">+ New: Growth Theory · Fisher · Laffer · FX Graphs</span>
    <span class="pill pill-g">✓ All 7 College Board Units Covered</span>
  </div>
</div>

<!-- NAV -->
<div class="nav-wrap">
  <nav class="nav">
    <a href="#u1">U1 · Basics & PPC</a>
    <a href="#u2">U2 · Measurement</a>
    <a href="#u3">U3 · AD/AS</a>
    <a href="#u4">U4 · Money & Banking</a>
    <a href="#u5">U5 · Loanable Funds</a>
    <a href="#u6">U6 · Policy</a>
    <a href="#u7">U7 · International</a>
    <a href="#graphs">Graph Guide</a>
    <a href="#qr">All Formulas</a>
    <a href="#checklist">Checklist</a>
  </nav>
</div>

<div class="page">

<!-- ══════════════════════════════════════
     UNIT 1: BASICS, PPC, OPPORTUNITY COST
     ══════════════════════════════════════ -->
<section class="unit" id="u1">
  <div class="unit-header">
    <span class="unit-badge">Unit 01</span>
    <h2 class="unit-title">Basic Economic Concepts & the PPC</h2>
    <span class="unit-status us-o">Missed Questions</span>
  </div>
  <div class="cards">

    <div class="card warn">
      <div class="ctitle r">⚠ PPC Shape — You Missed This</div>
      <div class="flag-box"><b>Exact mistake:</b> You chose wrong on the bowed-out shape question. This concept appears on nearly every AP exam.</div>

      <div class="two" style="margin:14px 0">
        <div class="fm">
          <div class="fm-lbl">Bowed-Out (Concave) PPC</div>
          <div class="fm-eq">← Normal, realistic shape</div>
          <div class="fm-note">Law of Increasing Opportunity Costs. Resources are NOT perfectly adaptable. A farmer's field is bad at making semiconductors. As you shift more resources toward one good, each additional unit costs MORE of the other good.</div>
        </div>
        <div class="fm">
          <div class="fm-lbl">Straight-Line PPC</div>
          <div class="fm-eq">← Constant opportunity costs</div>
          <div class="fm-note">Resources are perfectly adaptable between uses. Unrealistic. Only appears in simplified exam questions specifically stating it.</div>
        </div>
      </div>

      <div class="rule"><strong>Why bowed out?</strong> The first workers shifted to Good X are those best suited to producing X. As you keep shifting, you're using workers increasingly ill-suited to X — each one produces less X per unit of Y you sacrifice. Opportunity cost rises.</div>

      <div class="section-lbl">PPC Shifters vs. Movement Along</div>
      <table class="t">
        <thead><tr><th>What happens</th><th>Effect</th><th>Examples</th></tr></thead>
        <tbody>
          <tr><td>Entire PPC shifts OUT</td><td>Economic growth — can produce more of both goods</td><td>Better technology, more capital, more labor, better education, discovery of resources</td></tr>
          <tr><td>Entire PPC shifts IN</td><td>Economic decline</td><td>War destroys capital, disease reduces labor, natural disaster</td></tr>
          <tr><td>Move along the PPC</td><td>Trade-off — no growth, just reallocation</td><td>Producing more guns, fewer butter; moving from unemployment to efficiency</td></tr>
          <tr><td>Point inside the PPC</td><td>Inefficient — unemployed or underused resources</td><td>Recession, structural unemployment</td></tr>
          <tr><td>Point outside the PPC</td><td>Currently unattainable</td><td>Only reachable after economic growth</td></tr>
        </tbody>
      </table>
      <div class="tip-box">Points ON the PPC = productively efficient. The PPC does NOT show allocative efficiency — that requires additional info about what society values most.</div>
    </div>

    <div class="card">
      <div class="ctitle">Opportunity Cost & Comparative Advantage</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Output Table: OC of X</div><div class="fm-eq">Max Y / Max X</div><div class="fm-note">"Other goes Over" — the other good goes in the numerator</div></div>
        <div class="fm"><div class="fm-lbl">Input Table: OC of X</div><div class="fm-eq">Hours for X / Hours for Y</div><div class="fm-note">"Other goes Under" — flip it</div></div>
        <div class="fm"><div class="fm-lbl">Comparative Advantage</div><div class="fm-eq">Lower OC for that good</div><div class="fm-note">Determines who should specialize — NOT absolute advantage</div></div>
        <div class="fm"><div class="fm-lbl">Gains from Trade</div><div class="fm-eq">Both countries consume outside their PPC</div><div class="fm-note">Trade allows consumption beyond what either can produce alone</div></div>
      </div>
      <div class="rule"><strong>Terms of trade</strong> must fall between the two countries' opportunity costs for both to benefit. If Country A has OC of 2 and Country B has OC of 4, trade price must be between 2 and 4.</div>
    </div>

    <div class="card">
      <div class="ctitle">Economic Systems & Incentives</div>
      <div class="two">
        <div>
          <p><b>Command economy:</b> Government decides what, how, and for whom to produce. Inefficient allocation, no price signals.</p>
          <p style="margin-top:10px"><b>Market economy:</b> Prices coordinate production and consumption through supply and demand. Efficient but can fail (externalities, public goods).</p>
        </div>
        <div>
          <p><b>Marginal analysis:</b> Decisions made at the margin — each additional unit. Rational actors continue any activity as long as marginal benefit ≥ marginal cost.</p>
          <p style="margin-top:10px"><b>Ceteris paribus:</b> "All else equal" — isolate the effect of one variable.</p>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     UNIT 2: MEASUREMENT
     ══════════════════════════════════════ -->
<section class="unit" id="u2">
  <div class="unit-header">
    <span class="unit-badge r">Unit 02</span>
    <h2 class="unit-title">Economic Measurement — GDP, Inflation, Unemployment</h2>
    <span class="unit-status us-r">GDP Deflator Missed</span>
  </div>
  <div class="cards">

    <div class="card warn">
      <div class="ctitle r">⚠ Real vs. Nominal GDP — Your Exact Mistake</div>
      <div class="flag-box"><b>What happened:</b> You picked the highest nominal GDP number. But the deflator was rising faster than nominal GDP, meaning real GDP actually fell. Never compare nominal numbers without deflating first.</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Real GDP</div><div class="fm-eq">= (Nominal GDP ÷ Deflator) × 100</div><div class="fm-note">Deflator is an index — e.g., 125 means prices are 25% above base year</div></div>
        <div class="fm"><div class="fm-lbl">GDP Deflator</div><div class="fm-eq">= (Nominal ÷ Real) × 100</div><div class="fm-note">Measures economy-wide inflation across ALL goods in GDP</div></div>
        <div class="fm"><div class="fm-lbl">Nominal GDP Growth</div><div class="fm-eq">% change = (New−Old)/Old × 100</div><div class="fm-note">Includes both real growth AND inflation</div></div>
        <div class="fm"><div class="fm-lbl">Real GDP Growth</div><div class="fm-eq">≈ Nominal growth − Inflation</div><div class="fm-note">Quick estimate under time pressure</div></div>
      </div>
      <div class="tip-box"><b>Fast MCQ trick:</b> If nominal GDP rose 10% but the deflator rose 12%, real GDP FELL by roughly 2%. Compare rates of change — don't just look at the biggest number in the table.</div>
      <div class="rule"><strong>Worked example:</strong> Year 1: Nominal = $500, Deflator = 100. Year 2: Nominal = $600, Deflator = 125. Real GDP Year 2 = (600/125)×100 = <b>$480</b>. Real GDP actually FELL from $500 to $480 despite nominal rising.</div>
    </div>

    <div class="card">
      <div class="ctitle">GDP — What Counts, What Doesn't</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Expenditure Approach</div><div class="fm-eq">GDP = C + I + G + (X−M)</div><div class="fm-note">C=Consumption · I=Investment · G=Gov't Purchases · NX=Net Exports</div></div>
        <div class="fm"><div class="fm-lbl">Income Approach</div><div class="fm-eq">GDP = Wages + Rent + Interest + Profit</div><div class="fm-note">Sum of all incomes earned. Same result as expenditure approach.</div></div>
      </div>
      <table class="t" style="margin-top:14px">
        <thead><tr><th>COUNTS in GDP</th><th>Does NOT count in GDP</th></tr></thead>
        <tbody>
          <tr><td>New goods and services produced this year</td><td>Transfer payments (Social Security, welfare, unemployment)</td></tr>
          <tr><td>Government purchases of goods/services</td><td>Financial transactions (buying stocks, bonds)</td></tr>
          <tr><td>Business investment in new capital</td><td>Used goods (selling a used car)</td></tr>
          <tr><td>New home construction (counts as I)</td><td>Intermediate goods (flour sold to bakery)</td></tr>
          <tr><td>Net exports (exports minus imports)</td><td>Illegal/underground economy activity</td></tr>
        </tbody>
      </table>
      <div class="warn-box">Transfer payments are a constant AP trap. Welfare checks, Social Security, unemployment benefits — NONE count in GDP because no new production occurred in exchange.</div>
    </div>

    <div class="card">
      <div class="ctitle">Unemployment — Types & Calculations</div>
      <table class="t">
        <thead><tr><th>Type</th><th>Cause</th><th>Natural Rate?</th><th>Fix</th></tr></thead>
        <tbody>
          <tr><td>Frictional</td><td>Between jobs, searching, new graduates</td><td class="g">Yes</td><td>Job matching services, information</td></tr>
          <tr><td>Structural</td><td>Skills mismatch, technology replaced jobs, industry declined</td><td class="g">Yes</td><td>Retraining programs, education</td></tr>
          <tr><td>Cyclical</td><td>Recession — insufficient aggregate demand</td><td class="r">No — the "bad" one</td><td>Expansionary fiscal/monetary policy</td></tr>
          <tr><td>Seasonal</td><td>Predictable time-of-year patterns</td><td>Sometimes</td><td>Adjust/plan for it</td></tr>
        </tbody>
      </table>
      <div class="fg" style="margin-top:12px">
        <div class="fm"><div class="fm-lbl">Unemployment Rate</div><div class="fm-eq">= (Unemployed / Labor Force) × 100</div><div class="fm-note">Labor Force = Employed + Actively seeking work. Does NOT include discouraged workers.</div></div>
        <div class="fm"><div class="fm-lbl">Natural Rate (NRU)</div><div class="fm-eq">= Frictional + Structural</div><div class="fm-note">Full employment ≠ 0% unemployment. Roughly 4–5%. Cyclical unemployment = 0 at full employment.</div></div>
        <div class="fm"><div class="fm-lbl">Okun's Rule of Thumb</div><div class="fm-eq">1% ↑ cyclical unemployment ≈ 2% ↓ real GDP</div><div class="fm-note">Approximate relationship between unemployment and output gap.</div></div>
      </div>
      <div class="tip-box">Discouraged workers — people who stopped looking — are NOT counted as unemployed. This means the official rate UNDERSTATES true unemployment. This is a common AP free response point.</div>
    </div>

    <div class="card">
      <div class="ctitle">Inflation — CPI, GDP Deflator & the Rule of 70</div>
      <table class="t">
        <thead><tr><th></th><th>CPI</th><th>GDP Deflator</th></tr></thead>
        <tbody>
          <tr><td>What it measures</td><td>Fixed basket of consumer goods</td><td>All goods/services in GDP (changing basket)</td></tr>
          <tr><td>Imports</td><td>Included (consumers buy imports)</td><td>Excluded (not produced domestically)</td></tr>
          <tr><td>Bias</td><td>Overstates inflation (substitution bias)</td><td>Less substitution bias</td></tr>
          <tr><td>Used for</td><td>Cost of living adjustments (SS, wages)</td><td>Deflating nominal GDP to real GDP</td></tr>
        </tbody>
      </table>
      <div class="fg" style="margin-top:14px">
        <div class="fm"><div class="fm-lbl">Inflation Rate</div><div class="fm-eq">= (New CPI − Old CPI) / Old CPI × 100</div></div>
        <div class="fm"><div class="fm-lbl">Rule of 70</div><div class="fm-eq">Years to double = 70 / growth rate</div><div class="fm-note">Works for GDP growth, inflation, money supply. e.g., 7% growth → doubles in 10 years.</div></div>
        <div class="fm"><div class="fm-lbl">Fisher Equation</div><div class="fm-eq">Real rate = Nominal − Inflation (π)</div><div class="fm-note">r = i − π. If nominal rate = 6%, inflation = 4%, real rate = 2%.</div></div>
        <div class="fm"><div class="fm-lbl">Real Wage</div><div class="fm-eq">Real wage = Nominal wage / Price level</div><div class="fm-note">Purchasing power of wages after accounting for inflation.</div></div>
      </div>
      <div class="rule"><strong>Who inflation hurts vs. helps:</strong> Hurts: creditors (lent money, get repaid in cheaper dollars), people on fixed incomes, savers. Helps: debtors (owe fixed amounts, repay in cheaper dollars), borrowers.</div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     UNIT 3: AD/AS
     ══════════════════════════════════════ -->
<section class="unit" id="u3">
  <div class="unit-header">
    <span class="unit-badge b">Unit 03</span>
    <h2 class="unit-title">Aggregate Demand & Aggregate Supply</h2>
    <span class="unit-status us-o">AD vs. SRAS Shifters Confused</span>
  </div>
  <div class="cards">

    <div class="card warn">
      <div class="ctitle r">⚠ AD vs. SRAS Shifters — Your Confused Area</div>
      <div class="flag-box"><b>The core confusion:</b> Business taxes and technology subsidies shift SRAS (they change production costs), NOT AD. Always ask: does this change what firms CAN produce, or what people WANT TO BUY?</div>
      <div class="rule"><strong>The Quick Test:</strong> "Does this change the COST OF PRODUCTION?" → SRAS. "Does this change SPENDING DESIRE/ABILITY?" → AD.</div>
      <table class="t">
        <thead><tr><th>Government Action</th><th>Shifts</th><th>Direction</th><th>Why</th></tr></thead>
        <tbody>
          <tr><td>Corporate/business tax cut</td><td class="g">SRAS</td><td class="g">Right (↓ costs)</td><td>Lowers per-unit production cost</td></tr>
          <tr><td>Subsidy for business technology</td><td class="g">SRAS</td><td class="g">Right (↓ costs)</td><td>Makes production cheaper</td></tr>
          <tr><td>Transfer payments ↑ (welfare, SS)</td><td class="o">AD</td><td class="o">Right</td><td>More money in consumer pockets → C↑</td></tr>
          <tr><td>Government infrastructure spending</td><td class="o">AD</td><td class="o">Right</td><td>Direct G component increase</td></tr>
          <tr><td>Personal income tax cut</td><td class="o">AD</td><td class="o">Right</td><td>More disposable income → C↑</td></tr>
          <tr><td>Oil price spike</td><td class="r">SRAS</td><td class="r">Left (↑ costs)</td><td>Input cost rises → supply shock</td></tr>
          <tr><td>Minimum wage ↑</td><td class="r">SRAS</td><td class="r">Left (↑ costs)</td><td>Higher labor costs → production more expensive</td></tr>
          <tr><td>Import tariff on materials</td><td class="r">SRAS</td><td class="r">Left (↑ costs)</td><td>Raises input costs for domestic firms</td></tr>
        </tbody>
      </table>
    </div>

    <div class="card">
      <div class="ctitle">Aggregate Demand — Full Picture</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">AD Formula</div><div class="fm-eq">AD = C + I + G + NX</div><div class="fm-note">Same as GDP formula — but shows relationship to price level</div></div>
        <div class="fm"><div class="fm-lbl">Why AD slopes down</div><div class="fm-eq">3 Effects</div><div class="fm-note">1. Wealth effect: ↑P → wealth worth less → C↓. 2. Interest rate effect: ↑P → need more money → rates↑ → I↓. 3. Net export effect: ↑P → exports cost more → NX↓</div></div>
      </div>
      <div class="section-lbl">All AD Shifters</div>
      <ul>
        <li><b>Consumer wealth/confidence:</b> ↑ → C↑ → AD right</li>
        <li><b>Business investment expectations:</b> Optimistic → I↑ → AD right</li>
        <li><b>Interest rates:</b> ↓ → I↑ and C↑ (cheaper to borrow) → AD right</li>
        <li><b>Government spending:</b> ↑ → G↑ → AD right</li>
        <li><b>Personal taxes:</b> ↓ → disposable income↑ → C↑ → AD right</li>
        <li><b>Net exports:</b> Foreign income↑ OR domestic currency weakens → X↑ → AD right</li>
        <li><b>Transfer payments:</b> ↑ → C↑ → AD right</li>
      </ul>
    </div>

    <div class="card">
      <div class="ctitle">Short-Run vs. Long-Run Aggregate Supply</div>
      <div class="two">
        <div>
          <p><b>SRAS (upward sloping):</b></p>
          <ul style="margin-top:8px">
            <li>Wages and prices are <em>sticky</em> in the short run</li>
            <li>Shifts RIGHT: lower input costs, lower business taxes, better technology, more resources, lower wages</li>
            <li>Shifts LEFT: higher input costs (oil shock), higher business taxes, higher wages, supply disruptions</li>
          </ul>
        </div>
        <div>
          <p><b>LRAS (vertical at potential GDP):</b></p>
          <ul style="margin-top:8px">
            <li>All prices and wages fully flexible</li>
            <li>Represents full-employment output</li>
            <li>Shifts RIGHT: economic growth — more capital, labor, technology, better institutions</li>
            <li>Shifts LEFT: destruction of capital/labor, disease, disaster</li>
          </ul>
        </div>
      </div>
      <div class="rule"><strong>Key insight:</strong> LRAS shifting right = long-run economic growth. PPC shifting outward = same thing, different graph. They're equivalent concepts.</div>
    </div>

    <div class="card">
      <div class="ctitle">Output Gaps, Equilibrium & Self-Correction</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Recessionary Gap</div><div class="fm-eq">Actual GDP &lt; Potential GDP</div><div class="fm-note">AD/SRAS intersection LEFT of LRAS. High unemployment. Deflationary pressure.</div></div>
        <div class="fm"><div class="fm-lbl">Inflationary Gap</div><div class="fm-eq">Actual GDP &gt; Potential GDP</div><div class="fm-note">AD/SRAS intersection RIGHT of LRAS. Very low unemployment. Upward price pressure.</div></div>
        <div class="fm"><div class="fm-lbl">Long-Run Equilibrium</div><div class="fm-eq">AD = SRAS = LRAS</div><div class="fm-note">All three intersect at same point. Price stable, full employment.</div></div>
      </div>
      <div class="rule">
        <strong>Self-Correction Mechanism (no government needed):</strong><br>
        Recessionary gap: Unemployment → workers accept lower wages → SRAS shifts RIGHT → economy returns to potential GDP (price level falls).<br><br>
        Inflationary gap: Labor shortage → workers demand higher wages → SRAS shifts LEFT → economy returns to potential GDP (price level rises).
      </div>
      <div class="warn-box">Keynesians say self-correction is "too slow" — wages are sticky downward. That's why they advocate government intervention. Classical economists trust self-correction. This disagreement is a major AP theme.</div>
    </div>

    <div class="card">
      <div class="ctitle">The Multiplier Effect</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">MPC + MPS</div><div class="fm-eq">= 1 (always)</div><div class="fm-note">Every dollar of income is either consumed or saved.</div></div>
        <div class="fm"><div class="fm-lbl">Spending Multiplier</div><div class="fm-eq">= 1 / MPS = 1 / (1−MPC)</div><div class="fm-note">Initial spending × multiplier = total change in GDP</div></div>
        <div class="fm"><div class="fm-lbl">Tax Multiplier</div><div class="fm-eq">= −MPC / MPS</div><div class="fm-note">Negative (tax CUT raises GDP). Always 1 less than spending multiplier in absolute value.</div></div>
        <div class="fm"><div class="fm-lbl">Balanced Budget Multiplier</div><div class="fm-eq">= 1</div><div class="fm-note">Equal ↑G and ↑T → GDP rises by exactly ΔG. The G effect > T effect by exactly 1.</div></div>
      </div>
      <div class="rule"><strong>Why tax multiplier &lt; spending multiplier:</strong> Government spending goes DIRECTLY into GDP (ΔG = ΔAD immediately). A tax cut only raises AD by the amount people spend — they save the rest (MPS). So tax cut multiplier = spending multiplier × MPC.</div>
      <div class="tip-box"><b>Example:</b> MPC = 0.8, MPS = 0.2. Spending multiplier = 1/0.2 = 5. Tax multiplier = −0.8/0.2 = −4. Gov't spends $100B → GDP rises by $500B. Tax cut of $100B → GDP rises by $400B.</div>
    </div>

    <div class="card">
      <div class="ctitle">Stagflation — The Supply Shock Scenario</div>
      <p>A <b>negative supply shock</b> (oil price spike, natural disaster) shifts SRAS LEFT simultaneously causing:</p>
      <div class="chain" style="margin-top:12px">
        <span class="cs r">SRAS shifts LEFT</span><span class="ca">→</span>
        <span class="cs r">Real GDP↓</span><span class="ca">→</span>
        <span class="cs r">Unemployment↑</span><span class="ca AND">AND</span>
        <span class="cs r">Price level↑</span><span class="ca">→</span>
        <span class="cs o">STAGFLATION</span>
      </div>
      <div class="warn-box">Stagflation is a policy nightmare. Expansionary policy fixes unemployment but worsens inflation. Contractionary policy fixes inflation but worsens unemployment. There is no good short-run policy response.</div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     UNIT 4: MONEY & BANKING
     ══════════════════════════════════════ -->
<section class="unit" id="u4">
  <div class="unit-header">
    <span class="unit-badge g">Unit 04</span>
    <h2 class="unit-title">Money, Banking & the Federal Reserve</h2>
    <span class="unit-status us-o">Money Market Graph — Know This</span>
  </div>
  <div class="cards">

    <div class="card">
      <div class="ctitle">Functions & Types of Money</div>
      <div class="two">
        <div>
          <p><b>3 Functions of Money:</b></p>
          <ul style="margin-top:8px">
            <li>Medium of exchange (replaces barter)</li>
            <li>Unit of account (measures value)</li>
            <li>Store of value (saves purchasing power)</li>
          </ul>
        </div>
        <div>
          <p><b>Money Supply (M1 vs. M2):</b></p>
          <ul style="margin-top:8px">
            <li><b>M1:</b> Most liquid — currency, demand deposits (checking accounts), traveler's checks</li>
            <li><b>M2:</b> M1 + savings accounts, money market accounts, small CDs</li>
          </ul>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="ctitle t">The Money Market Graph — AP Tested Heavily</div>
      <div class="gbox">
Nominal
Interest   │
Rate (i%)  │
           │
     i₂ ──┤── ── ── ──✦ E₂    ← <span class="D2">MS₂ (money supply decreased)</span>
           │           |  |
     i₁ ──┤── ──✦ E₁  |  |    ← Original equilibrium
           │      |    |  <span class="D2">│ MS₂</span>
           │      |    <span class="S">│ MS₁</span>
           │      |   /|
           │      |  / |
           │  <span class="D">MD</span>  | /  |
           │  <span class="D">/</span>    |/   |
           └──────────────────── Quantity of Money (Q)
           (MD = Money Demand — downward sloping)
           (MS = Money Supply — VERTICAL, set by the Fed)
      </div>
      <div class="rule"><strong>Key:</strong> Money Supply is VERTICAL — the Fed sets it, quantity does not respond to interest rate. Money Demand is downward sloping — at higher rates, opportunity cost of holding cash is high, so people hold less.</div>
      <table class="t">
        <thead><tr><th>Fed Action</th><th>MS shifts</th><th>Interest Rate</th><th>Investment</th><th>AD</th></tr></thead>
        <tbody>
          <tr><td>Buy bonds (expansionary)</td><td class="g">Right</td><td class="g">Falls</td><td class="g">Rises</td><td class="g">Right</td></tr>
          <tr><td>Sell bonds (contractionary)</td><td class="r">Left</td><td class="r">Rises</td><td class="r">Falls</td><td class="r">Left</td></tr>
          <tr><td>Lower reserve requirement</td><td class="g">Right</td><td class="g">Falls</td><td class="g">Rises</td><td class="g">Right</td></tr>
          <tr><td>Lower discount rate</td><td class="g">Right</td><td class="g">Falls</td><td class="g">Rises</td><td class="g">Right</td></tr>
        </tbody>
      </table>
      <div class="warn-box">The money market graph and the loanable funds market graph both have interest rates on the Y-axis but they are DIFFERENT graphs. Money market → nominal interest rate. Loanable funds → real interest rate. The AP exam tests both.</div>
    </div>

    <div class="card">
      <div class="ctitle">Money Creation — Fractional Reserve Banking</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Reserve Requirement</div><div class="fm-eq">RR = Required reserves / Total deposits</div><div class="fm-note">Fraction banks must hold. Rest can be lent out.</div></div>
        <div class="fm"><div class="fm-lbl">Money Multiplier</div><div class="fm-eq">MM = 1 / RR</div><div class="fm-note">RR = 10% → MM = 10. Max money created from new reserves.</div></div>
        <div class="fm"><div class="fm-lbl">Max New Money</div><div class="fm-eq">= Excess Reserves × MM</div><div class="fm-note">Only excess reserves (not required reserves) multiply through the system.</div></div>
        <div class="fm"><div class="fm-lbl">Excess Reserves</div><div class="fm-eq">= Total Reserves − Required Reserves</div></div>
      </div>
      <div class="rule"><strong>Step-by-step money creation:</strong> Bank A gets $1,000 deposit (RR=10%). Keeps $100, lends $900 → becomes deposit at Bank B. Bank B keeps $90, lends $810 → Bank C. Continues until: total deposits = $1,000 × (1/0.10) = $10,000.</div>
      <div class="tip-box">In practice, the full multiplier rarely plays out — banks hold excess reserves, people keep some cash. The MM gives the MAXIMUM possible money creation.</div>
    </div>

    <div class="card">
      <div class="ctitle">Quantity Theory of Money — MV = PQ</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Equation of Exchange</div><div class="fm-eq">MV = PQ</div><div class="fm-note">M=Money supply, V=Velocity of money, P=Price level, Q=Real output (real GDP)</div></div>
        <div class="fm"><div class="fm-lbl">Velocity (V)</div><div class="fm-eq">V = PQ / M = Nominal GDP / M</div><div class="fm-note">How many times per year each dollar is spent. Assumed constant by quantity theorists.</div></div>
        <div class="fm"><div class="fm-lbl">Quantity Theory Conclusion</div><div class="fm-eq">If V and Q fixed → ΔM → ΔP proportionally</div><div class="fm-note">Doubling the money supply doubles the price level. Inflation is "always and everywhere a monetary phenomenon" (Friedman).</div></div>
      </div>
      <div class="rule"><strong>Policy implication:</strong> If the Fed increases money supply faster than real GDP grows, the result is inflation. Monetarists argue the Fed should grow M at a steady rate equal to real GDP growth.</div>
    </div>

    <div class="card">
      <div class="ctitle">Federal Reserve — Tools & Structure</div>
      <div class="two">
        <div>
          <p><b>Fed's Primary Tools:</b></p>
          <ul style="margin-top:8px">
            <li><b>Open Market Operations (OMO):</b> Most used. Buy bonds → inject reserves. Sell bonds → drain reserves.</li>
            <li><b>Reserve Requirement:</b> Rarely changed. ↓RR → banks lend more.</li>
            <li><b>Discount Rate:</b> Rate Fed charges banks for borrowing. ↓ = cheaper borrowing from Fed.</li>
            <li><b>Interest on Excess Reserves (IOER):</b> Paying banks to hold reserves → reduces money creation.</li>
          </ul>
        </div>
        <div>
          <p><b>Fed's Dual Mandate:</b></p>
          <ul style="margin-top:8px">
            <li>Maximum employment</li>
            <li>Stable prices (≈2% inflation target)</li>
          </ul>
          <p style="margin-top:12px"><b>Fed Independence:</b> Not controlled by President or Congress. Insulated from short-term political pressure to inflate the money supply.</p>
          <div class="tip-box" style="margin-top:10px">Liquidity trap: Even at 0% interest rates, investment may not rise if businesses have no confidence. Monetary policy loses effectiveness — "pushing on a string."</div>
        </div>
      </div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     UNIT 5: LOANABLE FUNDS
     ══════════════════════════════════════ -->
<section class="unit" id="u5">
  <div class="unit-header">
    <span class="unit-badge o">Unit 05</span>
    <h2 class="unit-title">The Loanable Funds Market, Crowding Out & Phillips Curve</h2>
    <span class="unit-status us-r">Your Biggest Weak Area</span>
  </div>
  <div class="cards">

    <div class="card warn">
      <div class="ctitle r">⚠ Loanable Funds Market — Complete Walkthrough</div>
      <div class="flag-box"><b>Your difficulty:</b> Tracing exactly how government deficit spending raises real interest rates and crowds out private investment. Memorize the full chain.</div>

      <div class="gbox">
Real        │
Interest    │          <span class="S">S (private savings — upward sloping)</span>
Rate (r%)   │        /
            │       /
      r₂ ──┼──────/──────────✦ E₂  ← <span class="D2">New equilibrium after gov't borrows</span>
            │     /          /
      r₁ ──┼────/──✦ E₁    /       ← <span class="pt">Original equilibrium</span>
            │   /    \     /
            │  /      \   /
            │ /    <span class="D">D₁</span>   \ / <span class="D2">D₂</span>
            │/          X
            │          / \
            └────────────────────── Quantity of Loanable Funds (Q)
                    Q₁  Q₂
      (D shifts right when gov't borrows → r rises → private I falls = CROWDING OUT)
      </div>

      <div class="chain">
        <span class="cs o">Gov't deficit spending</span><span class="ca">→</span>
        <span class="cs">Gov't borrows in LF market</span><span class="ca">→</span>
        <span class="cs r">Demand for LF shifts RIGHT</span><span class="ca">→</span>
        <span class="cs r">Real interest rate RISES</span><span class="ca">→</span>
        <span class="cs r">Private investment FALLS</span><span class="ca">→</span>
        <span class="cs r">CROWDING OUT</span>
      </div>

      <div class="rule" style="margin-top:14px"><strong>Why does private investment fall?</strong> Government competes with private borrowers for the same pool of savings. Higher demand → higher price of borrowing (real interest rate). Businesses cancel projects that were profitable at r₁ but not at r₂.</div>
      <div class="warn-box"><strong>Long-run growth consequence:</strong> Less private investment today → smaller capital stock in the future → lower productive capacity → lower potential GDP → slower long-run growth. This is the central argument against chronic deficit spending.</div>
      <div class="tip-box"><strong>Government SURPLUS = "Crowding In":</strong> Government becomes a NET SAVER → supplies loanable funds → S shifts right → real interest rates FALL → private investment RISES. This is the opposite effect.</div>
    </div>

    <div class="card">
      <div class="ctitle">Loanable Funds — All Shifters</div>
      <table class="t">
        <thead><tr><th>Curve</th><th>Shifts RIGHT (more)</th><th>Shifts LEFT (less)</th></tr></thead>
        <tbody>
          <tr><td>Supply of LF (Savings)</td><td>Higher household saving rate, foreign capital inflows, government surplus, expansionary monetary policy</td><td>Lower household saving, capital outflows, government deficit, consumer dissaving</td></tr>
          <tr><td>Demand for LF (Borrowing)</td><td>More profitable investment opportunities, government deficit spending, business optimism, new technology opportunities</td><td>Recession (fewer investment opportunities), government surplus, business pessimism</td></tr>
        </tbody>
      </table>
      <div class="rule"><strong>Real vs. Nominal in Loanable Funds:</strong> This market uses the REAL interest rate (adjusted for inflation). Remember: r = i − π. When inflation expectations rise, demand for loanable funds rises (borrowers want to borrow before costs rise) and supply falls (savers want higher nominal return to compensate).</div>
    </div>

    <div class="card">
      <div class="ctitle p">The Phillips Curve — Complete Picture</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Short-Run Phillips Curve (SRPC)</div><div class="fm-eq">Inflation ↑ ↔ Unemployment ↓</div><div class="fm-note">Inverse relationship. Downward sloping. Moving ALONG the curve = AD shifts.</div></div>
        <div class="fm"><div class="fm-lbl">Long-Run Phillips Curve (LRPC)</div><div class="fm-eq">Vertical at NRU</div><div class="fm-note">No long-run tradeoff. Workers adjust expectations. Inflation has no lasting effect on unemployment.</div></div>
        <div class="fm"><div class="fm-lbl">SRPC shifts when</div><div class="fm-eq">Supply shocks OR expectations change</div><div class="fm-note">SRAS shifts → SRPC shifts in same direction (right = worse: more inflation AND more unemployment)</div></div>
        <div class="fm"><div class="fm-lbl">Stagflation on SRPC</div><div class="fm-eq">SRPC shifts RIGHT</div><div class="fm-note">Economy moves to higher inflation AND higher unemployment simultaneously</div></div>
      </div>
      <div class="rule">
        <strong>The AD/AS ↔ Phillips Curve link (critical connection):</strong><br>
        AD shifts RIGHT → move UP-LEFT along SRPC (↑ inflation, ↓ unemployment)<br>
        AD shifts LEFT → move DOWN-RIGHT along SRPC (↓ inflation, ↑ unemployment)<br>
        SRAS shifts LEFT → SRPC shifts RIGHT (stagflation — both worsen simultaneously)<br>
        SRAS shifts RIGHT → SRPC shifts LEFT (both improve simultaneously)
      </div>
      <div class="warn-box">A SRAS shift moves the ENTIRE Phillips curve. An AD shift moves you ALONG the existing Phillips curve. This distinction is one of the most tested on the AP exam.</div>
      <div class="rule"><strong>Rational Expectations:</strong> If people fully anticipate inflation before it happens (rational expectations), then expansionary policy raises prices immediately with NO reduction in unemployment. The SRPC becomes vertical — same as LRPC. Policy is ineffective if fully anticipated.</div>
    </div>

    <div class="card">
      <div class="ctitle">Economic Growth Theory</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Sources of Economic Growth</div><div class="fm-eq">Capital · Labor · Technology</div><div class="fm-note">Investment in physical capital, human capital (education), and technological progress all shift LRAS/PPC right.</div></div>
        <div class="fm"><div class="fm-lbl">Rule of 70</div><div class="fm-eq">Years to double = 70 / growth %</div><div class="fm-note">3% growth → doubles in ~23 years. 7% growth → doubles in 10 years. Small differences in growth rates compound dramatically.</div></div>
        <div class="fm"><div class="fm-lbl">Capital Accumulation</div><div class="fm-eq">Investment today → more capital tomorrow</div><div class="fm-note">But: diminishing returns to capital — each new machine adds less output than the previous one.</div></div>
        <div class="fm"><div class="fm-lbl">Human Capital</div><div class="fm-eq">Education + Training → productivity↑</div><div class="fm-note">Also shifts LRAS right. Treated as investment, not consumption in growth models.</div></div>
      </div>
      <div class="rule"><strong>Why is long-run growth important?</strong> Even 1% extra annual growth compounded over 30 years produces a dramatically higher standard of living. The Rule of 70 shows why: at 2% growth, living standards double in 35 years; at 4%, they double in 17.5 years.</div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     UNIT 6: FISCAL & MONETARY POLICY
     ══════════════════════════════════════ -->
<section class="unit" id="u6">
  <div class="unit-header">
    <span class="unit-badge t">Unit 06</span>
    <h2 class="unit-title">Fiscal Policy, Monetary Policy & Stabilization</h2>
    <span class="unit-status us-o">Know All Chain Reactions</span>
  </div>
  <div class="cards">

    <div class="card">
      <div class="ctitle">Fiscal Policy — Full Chain Reactions</div>
      <p class="section-lbl">Expansionary (fight recession — recessionary gap):</p>
      <div class="chain">
        <span class="cs g">↑G or ↓Taxes</span><span class="ca">→</span>
        <span class="cs">AD shifts right</span><span class="ca">→</span>
        <span class="cs">Real GDP↑</span><span class="ca">→</span>
        <span class="cs g">Unemployment↓</span><span class="ca">→</span>
        <span class="cs o">Price level↑</span>
      </div>
      <p class="section-lbl" style="margin-top:14px">Contractionary (fight inflation — inflationary gap):</p>
      <div class="chain">
        <span class="cs r">↓G or ↑Taxes</span><span class="ca">→</span>
        <span class="cs">AD shifts left</span><span class="ca">→</span>
        <span class="cs r">Real GDP↓</span><span class="ca">→</span>
        <span class="cs r">Unemployment↑</span><span class="ca">→</span>
        <span class="cs g">Price level↓</span>
      </div>
      <div class="fg" style="margin-top:14px">
        <div class="fm"><div class="fm-lbl">Automatic Stabilizers</div><div class="fm-eq">No legislation needed</div><div class="fm-note">Progressive income taxes: recession → income↓ → taxes collected↓ automatically. Unemployment insurance: recession → more benefits paid automatically. Both cushion the fall.</div></div>
        <div class="fm"><div class="fm-lbl">Discretionary Fiscal Policy</div><div class="fm-eq">Requires Congressional action</div><div class="fm-note">New spending bills, tax law changes. Slow — subject to recognition, decision, and implementation lags.</div></div>
        <div class="fm"><div class="fm-lbl">Deficit vs. Debt</div><div class="fm-eq">Deficit = annual shortfall. Debt = accumulated deficits.</div><div class="fm-note">Running a $500B deficit this year adds $500B to the national debt.</div></div>
      </div>
    </div>

    <div class="card">
      <div class="ctitle">Monetary Policy — Full Chain Reactions</div>
      <p class="section-lbl">Expansionary (easy money — fight recession):</p>
      <div class="chain">
        <span class="cs g">Fed buys bonds</span><span class="ca">→</span>
        <span class="cs g">MS↑</span><span class="ca">→</span>
        <span class="cs g">Interest rates↓</span><span class="ca">→</span>
        <span class="cs g">Investment↑</span><span class="ca">→</span>
        <span class="cs g">AD right</span><span class="ca">→</span>
        <span class="cs g">GDP↑, Unemployment↓</span><span class="ca">→</span>
        <span class="cs o">Prices↑</span>
      </div>
      <p class="section-lbl" style="margin-top:14px">Contractionary (tight money — fight inflation):</p>
      <div class="chain">
        <span class="cs r">Fed sells bonds</span><span class="ca">→</span>
        <span class="cs r">MS↓</span><span class="ca">→</span>
        <span class="cs r">Interest rates↑</span><span class="ca">→</span>
        <span class="cs r">Investment↓</span><span class="ca">→</span>
        <span class="cs r">AD left</span><span class="ca">→</span>
        <span class="cs r">GDP↓, Unemployment↑</span><span class="ca">→</span>
        <span class="cs g">Prices↓</span>
      </div>
      <table class="t" style="margin-top:14px">
        <thead><tr><th></th><th>Fiscal Policy</th><th>Monetary Policy</th></tr></thead>
        <tbody>
          <tr><td>Decision maker</td><td>Congress + President</td><td>Federal Reserve (independent)</td></tr>
          <tr><td>Primary tools</td><td>Government spending, taxes</td><td>Open market operations, RR, discount rate</td></tr>
          <tr><td>Speed</td><td class="r">Slow — legislative lags</td><td class="g">Faster — Fed meets ~8x per year</td></tr>
          <tr><td>Crowding out?</td><td class="r">Yes — raises real interest rates</td><td class="g">Expansionary MP lowers rates — no crowding out</td></tr>
          <tr><td>Effectiveness in liquidity trap</td><td class="g">Still works</td><td class="r">Loses effectiveness at zero lower bound</td></tr>
        </tbody>
      </table>
    </div>

    <div class="card">
      <div class="ctitle">Supply-Side Economics & The Laffer Curve</div>
      <div class="two">
        <div>
          <p><b>Supply-side policies</b> aim to shift LRAS (and SRAS) right by reducing costs and increasing incentives to produce:</p>
          <ul style="margin-top:8px">
            <li>Corporate tax cuts</li>
            <li>Deregulation</li>
            <li>Investment subsidies</li>
            <li>Education and job training</li>
            <li>Infrastructure spending</li>
          </ul>
          <div class="tip-box" style="margin-top:10px">Supply-side policies shift LRAS right = permanent growth. Demand-side (Keynesian) policies shift AD right = cyclical stabilization.</div>
        </div>
        <div>
          <p><b>Laffer Curve:</b> The relationship between tax rates and tax revenue.</p>
          <div class="gbox" style="margin-top:8px; font-size:11px">
Tax Revenue │        ✦ (revenue max)
            │      /    \
            │    /        \
            │  /            \
            │/                \
            └───────────────────
           0%  Tax Rate →   100%
(At 0% and 100% tax rate, revenue = $0)
          </div>
          <div class="fm-note" style="padding:8px 0; color:var(--muted)">Key point: If tax rate is above the revenue-maximizing rate, a tax CUT can actually INCREASE revenue by stimulating more economic activity. This is the supply-side argument.</div>
        </div>
      </div>
    </div>

    <div class="card">
      <div class="ctitle">Policy Lags — Why Policy Is Hard</div>
      <table class="t">
        <thead><tr><th>Lag Type</th><th>Definition</th><th>Worse for</th></tr></thead>
        <tbody>
          <tr><td>Recognition lag</td><td>Time to recognize a problem exists (need data)</td><td>Both fiscal and monetary</td></tr>
          <tr><td>Decision/Administrative lag</td><td>Time to decide and implement policy</td><td class="r">Fiscal (Congress is slow)</td></tr>
          <tr><td>Impact/Operational lag</td><td>Time for policy to affect the economy</td><td class="r">Monetary (investment takes time)</td></tr>
        </tbody>
      </table>
      <div class="rule"><strong>The lag problem:</strong> By the time policy takes effect, the economy may have self-corrected, making the policy procyclical (making things worse). This is a key argument against discretionary stabilization policy.</div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     UNIT 7: INTERNATIONAL
     ══════════════════════════════════════ -->
<section class="unit" id="u7">
  <div class="unit-header">
    <span class="unit-badge p">Unit 07</span>
    <h2 class="unit-title">International Trade, Finance & Exchange Rates</h2>
    <span class="unit-status us-o">FX Graphs — Know Both</span>
  </div>
  <div class="cards">

    <div class="card">
      <div class="ctitle">Exchange Rates — The FX Market Graph</div>
      <div class="gbox">
Price of     │
USD in       │    <span class="S">S (Americans supply dollars</span>
foreign      │   /  <span class="S">to buy foreign goods/assets)</span>
currency     │  /
             │ /
  Exchange ──┤──── ✦ E₁   ← Equilibrium exchange rate
     Rate    │      |\
             │      | \
             │      |  \ <span class="D">D (Foreigners demand dollars</span>
             │      |   \ <span class="D">to buy US goods/assets)</span>
             └────────────── Quantity of USD

If D shifts RIGHT → dollar APPRECIATES (worth more foreign currency)
If S shifts RIGHT → dollar DEPRECIATES (worth less foreign currency)
      </div>
      <table class="t">
        <thead><tr><th>Event</th><th>Effect on USD</th><th>Chain Reaction</th></tr></thead>
        <tbody>
          <tr><td>US interest rates ↑</td><td class="g">Appreciates</td><td>Foreigners want US bonds → demand USD↑</td></tr>
          <tr><td>US inflation ↑ (relative)</td><td class="r">Depreciates</td><td>US goods expensive → less demand for USD</td></tr>
          <tr><td>US income rises</td><td class="r">Depreciates</td><td>Americans buy more imports → supply USD↑</td></tr>
          <tr><td>Foreign income rises</td><td class="g">Appreciates</td><td>Foreigners buy more US goods → demand USD↑</td></tr>
          <tr><td>Fed: expansionary MP</td><td class="r">Depreciates</td><td>US interest rates fall → less demand for US assets</td></tr>
        </tbody>
      </table>
    </div>

    <div class="card">
      <div class="ctitle">Appreciation vs. Depreciation — Effects on Trade</div>
      <div class="two">
        <div>
          <p><b>Dollar APPRECIATES:</b></p>
          <ul style="margin-top:8px">
            <li>US exports become <span class="hr">MORE expensive</span> for foreigners → exports↓</li>
            <li>Imports become <span class="hg">CHEAPER</span> for Americans → imports↑</li>
            <li>Net exports (X−M) falls → AD shifts LEFT</li>
            <li>Good for Americans traveling abroad / buying imports</li>
          </ul>
        </div>
        <div>
          <p><b>Dollar DEPRECIATES:</b></p>
          <ul style="margin-top:8px">
            <li>US exports become <span class="hg">CHEAPER</span> for foreigners → exports↑</li>
            <li>Imports become <span class="hr">MORE expensive</span> for Americans → imports↓</li>
            <li>Net exports (X−M) rises → AD shifts RIGHT</li>
            <li>Good for US manufacturers, bad for importers</li>
          </ul>
        </div>
      </div>
      <div class="rule"><strong>Full policy chain (contractionary MP → exchange rate → trade):</strong><br>
      Fed sells bonds → MS↓ → interest rates↑ → foreign investors buy US bonds → demand for USD↑ → dollar appreciates → US exports more expensive → net exports↓ → AD shifts left → GDP↓ further (unintended consequence of tight money).</div>
    </div>

    <div class="card">
      <div class="ctitle">Balance of Payments</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Current Account</div><div class="fm-eq">Goods + Services + Income + Transfers</div><div class="fm-note">Trade in real things. US trade deficit = current account deficit.</div></div>
        <div class="fm"><div class="fm-lbl">Financial/Capital Account</div><div class="fm-eq">Investment flows + asset purchases</div><div class="fm-note">Foreign buying US stocks, bonds, factories = capital account surplus.</div></div>
        <div class="fm"><div class="fm-lbl">BOP Identity</div><div class="fm-eq">Current Account + Capital Account = 0</div><div class="fm-note">Must balance. CA deficit → KA surplus (foreigners invest in US to finance our imports).</div></div>
      </div>
      <div class="rule"><strong>The US trade deficit explained:</strong> Americans buy more imports than they export → send dollars abroad → foreigners invest those dollars back into US stocks, bonds, and real estate → capital account surplus exactly offsets trade deficit.</div>
    </div>

    <div class="card">
      <div class="ctitle">Trade Policy — Tariffs & Quotas</div>
      <table class="t">
        <thead><tr><th></th><th>Tariff</th><th>Quota</th></tr></thead>
        <tbody>
          <tr><td>What it is</td><td>Tax on imports</td><td>Quantity limit on imports</td></tr>
          <tr><td>Effect on domestic price</td><td class="r">Rises</td><td class="r">Rises</td></tr>
          <tr><td>Effect on domestic production</td><td class="g">Rises (protected)</td><td class="g">Rises (protected)</td></tr>
          <tr><td>Government revenue</td><td class="g">Yes — tariff revenue</td><td class="r">No revenue (goes to foreign exporters)</td></tr>
          <tr><td>Deadweight loss</td><td class="r">Yes</td><td class="r">Yes</td></tr>
        </tbody>
      </table>
      <div class="tip-box">Both tariffs and quotas reduce imports, raise domestic prices, protect domestic producers, harm domestic consumers, and create deadweight loss. Economists generally oppose both — comparative advantage says free trade maximizes total output.</div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     GRAPH GUIDE
     ══════════════════════════════════════ -->
<section class="unit" id="graphs">
  <div class="unit-header">
    <span class="unit-badge">Graphs</span>
    <h2 class="unit-title">AP Free Response Graph Guide — Draw These From Memory</h2>
    <span class="unit-status us-r">FRQ Critical</span>
  </div>
  <div class="cards">

    <div class="card">
      <div class="ctitle">The 6 Graphs You Must Draw on the AP Exam</div>
      <table class="t">
        <thead><tr><th>#</th><th>Graph</th><th>Axes</th><th>Key Features</th><th>Common Question</th></tr></thead>
        <tbody>
          <tr><td>1</td><td>Production Possibilities Curve</td><td>Good A (Y) vs. Good B (X)</td><td>Bowed-out curve; points inside, on, outside; shift for growth</td><td>Show effect of new technology; show trade gains</td></tr>
          <tr><td>2</td><td>AD/AS Model</td><td>Price Level (Y) vs. Real GDP (X)</td><td>Downsloping AD; upsloping SRAS; vertical LRAS at potential GDP; label all three; mark equilibrium</td><td>Show recessionary gap; show effect of fiscal/monetary policy; show stagflation</td></tr>
          <tr><td>3</td><td>Money Market</td><td>Nominal Interest Rate (Y) vs. Quantity of Money (X)</td><td>Downsloping MD; VERTICAL MS; label equilibrium nominal interest rate</td><td>Show effect of Fed buying bonds; show effect of ↑ income on money demand</td></tr>
          <tr><td>4</td><td>Loanable Funds Market</td><td>Real Interest Rate (Y) vs. Quantity of LF (X)</td><td>Upsloping S; downsloping D; label equilibrium real interest rate; show crowding out</td><td>Show effect of gov't deficit; show effect of ↑ savings rate</td></tr>
          <tr><td>5</td><td>Phillips Curve</td><td>Inflation Rate (Y) vs. Unemployment Rate (X)</td><td>Downsloping SRPC; vertical LRPC at NRU; show movements along vs. shifts</td><td>Show effect of AD shift (movement along); show supply shock (shifts curve)</td></tr>
          <tr><td>6</td><td>Foreign Exchange Market</td><td>Exchange Rate (Y) vs. Quantity of Currency (X)</td><td>Downsloping D; upsloping S; label equilibrium exchange rate; shift for interest rate changes</td><td>Show effect of US interest rates rising; show effect of inflation</td></tr>
        </tbody>
      </table>
      <div class="warn-box"><b>FRQ Graph Rules:</b> Always label your axes. Always label your curves (AD, SRAS, LRAS, etc.). Always mark the equilibrium point. Show the shift with an arrow AND draw the new curve. Label the new equilibrium. State the direction of change for price and quantity.</div>
    </div>

  </div>
</section>

<!-- ══════════════════════════════════════
     QUICK REFERENCE
     ══════════════════════════════════════ -->
<section class="unit" id="qr">
  <div class="unit-header">
    <span class="unit-badge">Formulas</span>
    <h2 class="unit-title">Every Formula You Need</h2>
  </div>
  <div class="cards">
    <div class="card">
      <div class="ctitle">Complete Formula Sheet</div>
      <div class="fg">
        <div class="fm"><div class="fm-lbl">Real GDP</div><div class="fm-eq">= (Nominal / Deflator) × 100</div></div>
        <div class="fm"><div class="fm-lbl">GDP Expenditure</div><div class="fm-eq">C + I + G + (X−M)</div></div>
        <div class="fm"><div class="fm-lbl">Inflation Rate</div><div class="fm-eq">= (New−Old)/Old × 100</div></div>
        <div class="fm"><div class="fm-lbl">Real Interest Rate</div><div class="fm-eq">r = i − π (Fisher)</div></div>
        <div class="fm"><div class="fm-lbl">Unemployment Rate</div><div class="fm-eq">= Unemployed/Labor Force × 100</div></div>
        <div class="fm"><div class="fm-lbl">MPC + MPS</div><div class="fm-eq">= 1 (always)</div></div>
        <div class="fm"><div class="fm-lbl">Spending Multiplier</div><div class="fm-eq">= 1/MPS</div></div>
        <div class="fm"><div class="fm-lbl">Tax Multiplier</div><div class="fm-eq">= −MPC/MPS</div></div>
        <div class="fm"><div class="fm-lbl">Balanced Budget MM</div><div class="fm-eq">= 1</div></div>
        <div class="fm"><div class="fm-lbl">Money Multiplier</div><div class="fm-eq">= 1/RR</div></div>
        <div class="fm"><div class="fm-lbl">Quantity Theory</div><div class="fm-eq">MV = PQ</div></div>
        <div class="fm"><div class="fm-lbl">Rule of 70</div><div class="fm-eq">Years to double = 70/rate%</div></div>
        <div class="fm"><div class="fm-lbl">BOP Identity</div><div class="fm-eq">CA + KA = 0</div></div>
        <div class="fm"><div class="fm-lbl">Real Wage</div><div class="fm-eq">= Nominal Wage / Price Level</div></div>
        <div class="fm"><div class="fm-lbl">NRU</div><div class="fm-eq">= Frictional + Structural</div></div>
        <div class="fm"><div class="fm-lbl">GDP Deflator</div><div class="fm-eq">= (Nominal/Real) × 100</div></div>
      </div>
    </div>
  </div>
</section>

<!-- ══════════════════════════════════════
     CHECKLIST
     ══════════════════════════════════════ -->
<section class="unit" id="checklist">
  <div class="unit-header">
    <span class="unit-badge r">Exam Prep</span>
    <h2 class="unit-title">Complete Pre-Exam Checklist</h2>
  </div>
  <div class="cards">
    <div class="card">
      <div class="ctitle r">⚠ Your Specific Weak Areas — Do These First</div>
      <ul class="cl">
        <li class="r">Calculate Real GDP from a table where the deflator is rising faster than nominal GDP — don't be fooled by the biggest number.</li>
        <li class="r">Draw the loanable funds market and show exactly how government deficit spending raises the real interest rate and crowds out private investment.</li>
        <li class="r">Explain the long-run growth consequence of crowding out (less capital → lower potential GDP).</li>
        <li class="r">Explain why a government SURPLUS causes "crowding in" — the opposite effect on interest rates and investment.</li>
        <li class="r">Draw a bowed-out PPC and explain why it is concave (Law of Increasing Opportunity Costs).</li>
        <li class="r">List 3 things that shift the PPC outward vs. things that only move a point along the PPC.</li>
        <li class="r">Categorize 5 government actions as AD shifters vs. SRAS shifters and explain why each one.</li>
        <li class="r">Show the difference between a movement ALONG the SRPC (AD shift) vs. a shift of the entire SRPC (SRAS shift).</li>
      </ul>
    </div>
    <div class="card">
      <div class="ctitle">All Topics — Full Checklist</div>
      <ul class="cl">
        <li>Draw all 6 required AP graphs from memory with all labels correct.</li>
        <li>Calculate the spending multiplier and tax multiplier given MPC. Explain why they differ by 1.</li>
        <li>Trace the full chain: Fed buys bonds → all the way to change in GDP, unemployment, and price level.</li>
        <li>Trace the full chain: US interest rates rise → exchange rate → net exports → AD.</li>
        <li>Explain stagflation using both the AD/AS model and the Phillips Curve model.</li>
        <li>Explain the self-correction mechanism for both a recessionary gap and an inflationary gap.</li>
        <li>Use MV = PQ to explain what happens to the price level if the money supply doubles (assuming V and Q fixed).</li>
        <li>Explain the money multiplier: if RR = 20% and new reserves = $500, how much new money is created?</li>
        <li>Apply the Fisher equation: if nominal rate = 8% and inflation = 3%, what is the real rate?</li>
        <li>Apply the Rule of 70: if real GDP grows at 3.5% per year, when does it double?</li>
        <li>Distinguish between the money market graph and the loanable funds market graph (nominal vs. real rate).</li>
        <li>Explain why the Laffer Curve implies a tax cut could increase revenue.</li>
        <li>Explain rational expectations and why it makes anticipated policy ineffective.</li>
        <li>Explain the 3 types of unemployment and which are included in the NRU.</li>
        <li>Explain why discouraged workers cause the official unemployment rate to UNDERSTATE true unemployment.</li>
        <li>Explain the difference between the current account and capital account, and why they must sum to zero.</li>
        <li>Explain the difference between a tariff and a quota, including which generates government revenue.</li>
        <li>Explain the 3 policy lags and which type of policy suffers most from each.</li>
        <li>Explain how automatic stabilizers work without Congressional action.</li>
        <li>Explain the difference between the national deficit (annual) and national debt (accumulated).</li>
      </ul>
    </div>
  </div>
</section>

</div><!-- /page -->

<div class="footer">AP MACROECONOMICS · COMPLETE STUDY GUIDE · ALL COLLEGE BOARD UNITS · 3 DAYS OUT · YOU GOT THIS</div>

</body>
</html>
