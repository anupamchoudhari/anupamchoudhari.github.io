---
title: "Software Factories, Part 2: Decide What Goes Dark"
slug: software-factories-decide-what-goes-dark
date: 2026-12-29
draft: false
series: "Software Factories"
description: "Some work can now ship without anyone reading the code. Choosing which work, and owning the trade-offs, is the new leadership call."
image: images/software-factories-decide-what-goes-dark-cover.png
imageAlt: "Software Factories, part 2. Beside it, a belt where agents write, agentic tests replace human review, and each release loops back as new work. Line below: Not every room should go dark."
themes: [ai-that-ships]
kind: essay
---

<style>
  .art { margin: 0.4rem 0; }
  .art img { display: block; max-width: 100%; height: auto; }
</style>

<figure class="art">
  <img src="/images/software-factories-decide-what-goes-dark-cover.png" alt="Software Factories, part 2. Beside it, a belt where agents write, agentic tests replace human review, and each release loops back as new work. Line below: Not every room should go dark." width="1200" height="630">
</figure>

[Part 1](/software-factories-find-the-bottleneck/) argued that our engineering processes were built for a time when writing code was expensive. Now that agents write it fast, work piles up at review, approvals and QA instead. The first step is to find those bottlenecks and rebuild them as agentic checks. Once they keep pace with the agents, a bigger opportunity opens up: how much can we let run without a human watching?

Manufacturing has a name for the far end of that question. A dark factory, sometimes called a lights-out factory, runs with nobody on the floor (think of any heavy engineering plant with conveyor belts), so nobody needs the lights on. Automobile manufacturers have run lines like these for years, with parts being made through the night with almost no human intervention. Software factories borrow the phrase. The lights go off on a piece of work when agents write it, agentic tests verify it, and it ships without any person reading the code on the way.

### Light and dark

It is tempting to treat this as one switch for the whole engineering team. It isn't. Every enterprise will end up with some rooms dark and some rooms lit, and the real decision is which is which.

<style>
  .sf-belt svg { width: 100%; height: auto; font-family: var(--sans); }
  .sf-belt .t { fill: var(--ink); font-size: 13px; font-weight: 600; }
  .sf-belt .q { fill: var(--ink-soft); font-size: 11.5px; }
  .sf-belt .sf-narrow .t { font-size: 15px; } .sf-belt .sf-narrow .q { font-size: 13px; }
  .sf-belt .box { fill: none; stroke: var(--rule); stroke-width: 1.25; }
  .sf-belt .hot { fill: var(--link); fill-opacity: .1; stroke: var(--link); stroke-width: 2; }
  .sf-belt .belt { fill: var(--rule); }
  .sf-belt .w { fill: #e07a4a; } .sf-belt .i { fill: var(--link); } .sf-belt .d { fill: #3f9b5a; }
  .sf-belt .loop { fill: none; stroke: var(--ink-soft); stroke-width: 1.25; }
  .sf-belt .sf-narrow { display: none; }
  @media (max-width: 600px) { .sf-belt .sf-wide { display: none; } .sf-belt .sf-narrow { display: block; max-width: 420px; margin: 0 auto; } }
  .sf-belt figcaption { color: var(--ink-soft); font-size: .9rem; }
  .art figcaption { color: var(--ink-soft); font-size: .9rem; margin-top: .5rem; }
  .body hr { border: 0; border-top: 1px solid var(--rule); width: 40%; margin: 2.5rem auto; }
  .body blockquote p { font-size: inherit; margin: 0; }
  .body blockquote { margin: 1.25rem 0 1.25rem 2rem; padding: .25rem 0 .25rem 1.1rem; border-left: 3px solid var(--link); color: var(--ink); font-size: 1.5rem; font-style: italic; line-height: 1.4; }
  @media (max-width: 600px) { .body blockquote { margin-left: 1rem; font-size: 1.25rem; } }
</style>
<figure class="sf-belt" role="img" aria-label="Two conveyor belts fed by the same work. Today: agents write fast, and the backlog piles up in front of human review, the bottleneck. Lights off: agentic tests and evals replace human review, nothing piles up, and each release feeds new work back onto the belt, so the shipped pile grows faster and faster.">
<svg class="sf-wide" viewBox="0 0 760 340" aria-hidden="true">
<defs><marker id="sf-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="var(--ink-soft)"/></marker></defs>
<text class="t" x="24" y="30">Today: agents write, people review</text>
<rect class="belt" x="40" y="116" width="696" height="8" rx="4"/>
<rect class="box" x="170" y="56" width="120" height="76" rx="8"/><text class="t" x="230" y="76" text-anchor="middle">Coding agents</text><text class="q" x="230" y="92" text-anchor="middle">fast</text>
<rect class="hot" x="430" y="56" width="120" height="76" rx="8"/><text class="t" x="490" y="76" text-anchor="middle">Human review</text><text class="q" x="490" y="92" text-anchor="middle">bottleneck</text>
<rect class="box" x="600" y="56" width="136" height="76" rx="8"/>
<text class="q" x="111" y="146" text-anchor="middle">product backlog</text><text class="q" x="364" y="146" text-anchor="middle">waits for review</text><text class="t" x="668" y="146" text-anchor="middle">Shipped</text>
<g id="sf-l0"></g>
<line x1="24" x2="736" y1="166" y2="166" stroke="var(--rule)"/>
<text class="t" x="24" y="192">Lights off: agentic tests replace human review</text>
<path class="loop" d="M668 228V212H111V226" marker-end="url(#sf-arrow)"/>
<text class="q" x="440" y="206" text-anchor="middle">each release feeds new work</text>
<rect class="belt" x="40" y="292" width="696" height="8" rx="4"/>
<rect class="box" x="170" y="232" width="120" height="76" rx="8"/><text class="t" x="230" y="252" text-anchor="middle">Coding agents</text><text class="q" x="230" y="268" text-anchor="middle">fast</text>
<rect class="box" x="430" y="232" width="120" height="76" rx="8"/><text class="t" x="490" y="252" text-anchor="middle">Agentic tests</text><text class="q" x="490" y="268" text-anchor="middle">evals, scenarios</text>
<rect class="box" x="600" y="232" width="136" height="76" rx="8"/>
<text class="q" x="111" y="322" text-anchor="middle">product backlog</text><text class="t" x="668" y="322" text-anchor="middle">Shipped, compounding</text>
<g id="sf-l1"></g>
</svg>
<svg class="sf-narrow" viewBox="0 0 380 530" aria-hidden="true">
<defs><marker id="sf-arrow-n" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto-start-reverse"><path d="M0 0L10 5L0 10z" fill="var(--ink-soft)"/></marker></defs>
<text class="t" x="95" y="22" text-anchor="middle">Today</text><text class="q" x="95" y="40" text-anchor="middle">people review</text>
<text class="t" x="285" y="22" text-anchor="middle">Lights off</text><text class="q" x="285" y="40" text-anchor="middle">agentic tests review</text>
<line x1="190" x2="190" y1="10" y2="520" stroke="var(--rule)"/>
<rect class="belt" x="92" y="64" width="6" height="420" rx="3"/><rect class="belt" x="282" y="64" width="6" height="420" rx="3"/>
<rect class="box" x="25" y="156" width="140" height="66" rx="8"/><text class="t" x="95" y="178" text-anchor="middle">Coding agents</text><text class="q" x="95" y="195" text-anchor="middle">fast</text>
<rect class="hot" x="25" y="324" width="140" height="66" rx="8"/><text class="t" x="95" y="346" text-anchor="middle">Human review</text><text class="q" x="95" y="363" text-anchor="middle">bottleneck</text>
<rect class="box" x="215" y="156" width="140" height="66" rx="8"/><text class="t" x="285" y="178" text-anchor="middle">Coding agents</text><text class="q" x="285" y="195" text-anchor="middle">fast</text>
<rect class="box" x="215" y="324" width="140" height="66" rx="8"/><text class="t" x="285" y="346" text-anchor="middle">Agentic tests</text><text class="q" x="285" y="363" text-anchor="middle">evals, scenarios</text>
<path class="loop" d="M330 470H366V80H336" marker-end="url(#sf-arrow-n)"/>
<text class="t" x="95" y="502" text-anchor="middle">Shipped</text><text class="t" x="285" y="502" text-anchor="middle">Shipped,</text><text class="t" x="285" y="520" text-anchor="middle">compounding</text>
<g id="sf-v0"></g><g id="sf-v1"></g>
</svg>
<figcaption>The same work arrives on both belts. With people reviewing, it piles up in front of them. With agentic tests in their place, nothing waits, and each release feeds the next.</figcaption>
</figure>
<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg', T = 14;
  var P = [[5, 4, 40, 0], [3, 2, 2, 0]];
  function lane(q, b, s) { return { q: q, b: b, s: s, bt: 0, it: 0, m1: [], m2: [], nx: 6 }; }
  function seed() { return [lane(20, 18, 4), lane(20, 0, 6)]; }
  var L = seed(), t = 0;
  function step(l, p) {
    l.nx--; l.m1 = l.m1.map(function (e) { return e + 1; }); l.m2 = l.m2.map(function (e) { return e + 1; });
    if (l.nx <= 0) { if (l.q < 28) l.q++; l.nx = p[3] ? Math.max(3, p[0] - Math.floor(l.s / 3)) : p[0]; }
    if (l.bt > 0) { if (--l.bt === 0) l.m1.push(0); } else if (l.q > 0) { l.q--; l.bt = p[1]; }
    l.m1 = l.m1.filter(function (e) { if (e >= T) { l.b = Math.min(l.b + 1, 32); return false; } return true; });
    if (l.it > 0) { if (--l.it === 0) l.m2.push(0); } else if (l.b > 0) { l.b--; l.it = p[2]; }
    l.m2 = l.m2.filter(function (e) { if (e >= T) { l.s++; return false; } return true; });
  }
  function sq(g, x, y, cls, z) {
    var r = document.createElementNS(NS, 'rect');
    r.setAttribute('x', x); r.setAttribute('y', y); r.setAttribute('width', z); r.setAttribute('height', z); r.setAttribute('rx', 2); r.setAttribute('class', cls);
    g.appendChild(r);
  }
  function pileH(g, n, xr, y, cls, dir) {
    for (var k = 0; k < Math.min(n, 36); k++) { var c = Math.floor(k / 4); sq(g, dir > 0 ? xr + 14 * c : xr - 14 * (c + 1), y - 14 * (k % 4 + 1), cls, 12); }
  }
  function drawH(l, i) {
    var g = document.getElementById('sf-l' + i), y = [115, 291][i];
    g.textContent = '';
    pileH(g, l.q, 160, y, 'w', -1); pileH(g, l.b, 420, y, 'w', -1); pileH(g, l.s, 604, y, 'd', 1);
    if (l.bt > 0) sq(g, 224, y - 14, 'i', 12);
    if (l.it > 0) sq(g, 484, y - 14, 'i', 12);
    var tb = 420 - 14 * Math.ceil((l.b + 1) / 4) + 7, ts = 604 + 14 * Math.floor(Math.min(l.s, 35) / 4) + 7;
    l.m1.forEach(function (e) { sq(g, 290 + (tb - 290) * e / T - 6, y - 14, 'w', 12); });
    l.m2.forEach(function (e) { sq(g, 550 + (ts - 550) * e / T - 6, y - 14, 'd', 12); });
  }
  function slot(cx, k) { return cx - 33 + 11 * (k % 6); }
  function pileV(g, n, cx, y0, cls, up, cap) {
    for (var k = 0; k < Math.min(n, cap); k++) { var r = Math.floor(k / 6); sq(g, slot(cx, k), up ? y0 - 11 * (r + 1) : y0 + 11 * r, cls, 9); }
  }
  function drawV(l, i) {
    var g = document.getElementById('sf-v' + i), cx = [95, 285][i];
    g.textContent = '';
    pileV(g, l.q, cx, 150, 'w', true, 30); pileV(g, l.b, cx, 318, 'w', true, 36); pileV(g, l.s, cx, 400, 'd', false, 42);
    if (l.bt > 0) sq(g, cx - 5, 203, 'i', 10);
    if (l.it > 0) sq(g, cx - 5, 371, 'i', 10);
    var tb = 318 - 11 * Math.ceil((l.b + 1) / 6), ts = 400 + 11 * Math.floor(Math.min(l.s, 41) / 6);
    l.m1.forEach(function (e) { sq(g, cx - 4.5, 222 + (tb - 222) * e / T, 'w', 9); });
    l.m2.forEach(function (e) { sq(g, cx - 4.5, 390 + (ts - 390) * e / T, 'd', 9); });
  }
  function draw() { L.forEach(drawH); L.forEach(drawV); }
  draw();
  if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    var on = true, fig = document.querySelector('.sf-belt');
    if ('IntersectionObserver' in window) new IntersectionObserver(function (e) { on = e[0].isIntersecting; }).observe(fig);
    setInterval(function () { if (!on) return; t++; if (t >= 900) { t = 0; L = seed(); } else { L.forEach(function (l, i) { step(l, P[i]); }); } draw(); }, 70);
  }
})();
</script>

Look at what changes on the second belt. Nothing piles up in front of review, because review is now a suite of agentic tests and evals that runs as fast as the agents write. The shipped pile also grows faster over time. Every release produces new work, even if it is only a bug report from a user. When there is no person in the loop, that new work goes straight back onto the belt. This is the compounding effect early adopters keep talking about.

Anthropic's guide on [the path to an AI-native SDLC](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start) gives useful words for how to get there. It describes three stages for each part of the lifecycle. At *crawl*, people prompt the agent. At *walk*, people approve what it produces. At *run*, people set the limits and policies, and the agent works inside them. A dark room is a stage that has reached run. Their chart also makes the Part 1 point: one change spent 15 of its 20 days waiting, most of it in review.

<figure class="art">
  <img src="/images/anthropic-ai-native-sdlc-crawl-walk-run.png" alt="Chart titled Which stage should you fix first. One change spent 15 of its 20 days waiting, most of it at deploy review (7 days). Beside each stage, a crawl, walk, run scale shows how much agents do: build is already at run, test at walk, and deploy review moves up from crawl to walk." width="1600" height="892" loading="lazy">
  <figcaption>Image: Anthropic, <a href="https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start">The path to an AI-native SDLC</a>.</figcaption>
</figure>

The same guide suggests a way to decide which rooms get there. A senior engineer and whoever owns your controls sort recent changes into three lists: exploration, routine and critical. The first two can move towards fewer human approvals as the data supports it. The third stays lit.

<figure class="art">
  <img src="/images/anthropic-ai-native-sdlc-risk-tiers.png" alt="Three risk tiers for a team's code, from lower to higher risk. Exploration, such as prototypes and throwaway scripts: people review the output. Routine, such as small, well-tested changes: people review test results and findings. Critical, such as payments and authentication: people review every step, spec to release." width="1600" height="835" loading="lazy">
  <figcaption>Image: Anthropic, <a href="https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start">The path to an AI-native SDLC</a>.</figcaption>
</figure>

Jeff Bezos and Amazon famously use a handy decision-making framework to tell them apart. They split decisions into one-way doors, which are hard or impossible to reverse, and two-way doors, which we can walk back through if we got it wrong.

- Exploration and routine work is mostly made of two-way doors. If a change is wrong, we revert it and try again. Prompt tuning is a good example: an agent rewrites a prompt and keeps the change only if it scores at least as well on the existing evals, so a worse prompt never ships.
- Critical work is full of one-way doors. Think of a change to how customers are billed. Once invoices go out with the wrong amount, reverting the code doesn't recall the invoices or the trust. The agentic tests are also hard to write, because what counts as correct lives in contracts and edge cases that are seldom documented.

Nobody should flip a room straight to dark. The guide's advice is to run a new agent in shadow mode first: it assesses live changes without acting on them, and the team compares its calls with their own until they trust it.

### Gatekeeping the backlog

New features are harder to put on autopilot, because there is no history to compare them against. Cheap execution also makes the build trap easy to fall into: shipping features because you can, not because they move anything. If AI is filling up our backlog, we need a gatekeeper who looks at the reasoning behind each feature before it is built, and at its impact after it ships.

One gate that has worked for me is a Kano check. The [Kano model](https://en.wikipedia.org/wiki/Kano_model) sorts a feature by asking two questions:

- How would you feel if the product had it?
- How would you feel if it didn't?

The pair of answers puts the feature in one of six buckets, and each bucket suggests what to do with it:

- **Must-have:** people simply expect it, and only notice when it's missing. Build it.
- **Performance:** the more of it, the happier people are. Build it, and measure how much it moves.
- **Attractive:** it delights people, but nobody misses it when it isn't there. Build it when it's cheap enough.
- **Indifferent:** people don't care either way. Don't build it.
- **Reverse:** people would rather not have it. Don't build it.
- **Questionable:** the answers contradict each other. Rework the question before deciding.

The gate I run works like this:

1. From existing product usage and metrics, create 3 to 20 detailed user personas.
2. For every new feature, have an agent ask the two Kano questions as each persona.
3. If the answers come back indifferent, reverse or questionable, the feature gets a red flag and waits for a person.
4. Otherwise it gets a green flag, along with the metric it is meant to move, and goes on to the belt.
5. If that metric hasn't moved a few weeks after release, the feature goes back to a person.

<style>
  .sf-kano svg { width: 100%; height: auto; font-family: var(--sans); }
  .sf-kano .t { fill: var(--ink); font-size: 13px; font-weight: 600; }
  .sf-kano .q { fill: var(--ink-soft); font-size: 11.5px; }
  .sf-kano .sf-narrow .t { font-size: 15px; } .sf-kano .sf-narrow .q { font-size: 13px; }
  .sf-kano .box { fill: none; stroke: var(--rule); stroke-width: 1.25; }
  .sf-kano .hot { fill: var(--link); fill-opacity: .1; stroke: var(--link); stroke-width: 2; }
  .sf-kano .belt { fill: var(--rule); }
  .sf-kano .w { fill: #e07a4a; } .sf-kano .g { fill: #3f9b5a; } .sf-kano .r { fill: #c94a3a; } .sf-kano .p { fill: var(--link); }
  .sf-kano .lg { fill: #3f9b5a; font-size: 11.5px; font-weight: 600; } .sf-kano .lr { fill: #c94a3a; font-size: 11.5px; font-weight: 600; }
  .sf-kano .sf-narrow .lg, .sf-kano .sf-narrow .lr { font-size: 13px; }
  .sf-kano .sf-narrow { display: none; }
  @media (max-width: 600px) { .sf-kano .sf-wide { display: none; } .sf-kano .sf-narrow { display: block; max-width: 420px; margin: 0 auto; } }
  .sf-kano figcaption { color: var(--ink-soft); font-size: .9rem; }
</style>
<figure class="sf-kano" role="img" aria-label="An agent keeps adding feature ideas to the backlog. Each idea passes through a Kano check, where an agent answers as each of the product's personas. Ideas that come out as must-have, performance or attractive get a green flag and move on to be built. Ideas that come out as indifferent, reverse or questionable get a red flag and wait for a person.">
<svg class="sf-wide" viewBox="0 0 760 270" aria-hidden="true">
<text class="t" x="80" y="30" text-anchor="middle">Backlog</text><text class="q" x="80" y="46" text-anchor="middle">filled by AI</text>
<rect class="belt" x="40" y="146" width="696" height="8" rx="4"/>
<rect class="hot" x="270" y="56" width="150" height="106" rx="8"/><text class="t" x="345" y="78" text-anchor="middle">Kano check</text><text class="q" x="345" y="94" text-anchor="middle">agent answers as</text><text class="q" x="345" y="108" text-anchor="middle">each persona</text>
<g id="sf-k-pw"></g>
<rect class="box" x="600" y="56" width="136" height="106" rx="8"/><text class="t" x="668" y="182" text-anchor="middle">Build</text><text class="q" x="668" y="198" text-anchor="middle">green flag</text>
<rect class="box" x="436" y="196" width="140" height="64" rx="8"/><text class="t" x="506" y="186" text-anchor="middle">Needs a person</text>
<g id="sf-k-w"></g>
</svg>
<svg class="sf-narrow" viewBox="0 0 380 560" aria-hidden="true">
<text class="t" x="190" y="22" text-anchor="middle">Backlog</text><text class="q" x="190" y="40" text-anchor="middle">filled by AI</text>
<rect class="belt" x="187" y="60" width="6" height="440" rx="3"/>
<rect class="hot" x="110" y="170" width="160" height="96" rx="8"/><text class="t" x="190" y="192" text-anchor="middle">Kano check</text><text class="q" x="190" y="210" text-anchor="middle">agent answers as</text><text class="q" x="190" y="226" text-anchor="middle">each persona</text>
<g id="sf-k-pn"></g>
<rect class="box" x="230" y="318" width="140" height="80" rx="8"/><text class="t" x="300" y="416" text-anchor="middle">Needs a person</text>
<rect class="box" x="120" y="440" width="140" height="80" rx="8"/><text class="t" x="190" y="540" text-anchor="middle">Build</text><text class="q" x="190" y="556" text-anchor="middle">green flag</text>
<g id="sf-k-n"></g>
</svg>
<figcaption>Every idea answers the same two questions for each persona: how would you feel with it, and without it? Indifferent, reverse and questionable ideas wait for a person. The rest go on to be built.</figcaption>
</figure>
<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg';
  var CATS = [['performance', 1], ['indifferent', 0], ['must-have', 1], ['attractive', 1], ['reverse', 0], ['performance', 1], ['questionable', 0], ['attractive', 1], ['indifferent', 0], ['must-have', 1]];
  var A = 40, B = 18, CG = 40, CR = 26, SPAWN = 24;
  var L = [
    { g: 'sf-k-w', p: 'sf-k-pw', z: 12,
      pile: function (k) { return [44 + 14 * (k % 5), 132 - 14 * Math.floor(k / 5)]; },
      start: [126, 132], gate: [424, 132], box: [268, 54, 154, 110], build: [612, 70], tray: [448, 204],
      red: function (u) { return u < 0.4 ? [424 + (500 - 424) * u / 0.4, 132] : [500, 132 + (210 - 132) * (u - 0.4) / 0.6]; },
      persons: [[315, 136], [345, 136], [375, 136]], lab: function (x, y) { return [x + 6, y - 8, 'middle']; },
      slot: function (o, k, cols) { return [o[0] + 14 * (k % cols), o[1] + 14 * Math.floor(k / cols)]; }, cols: [8, 8] },
    { g: 'sf-k-n', p: 'sf-k-pn', z: 11,
      pile: function (k) { return [162 + 13 * (k % 5), 140 - 13 * Math.floor(k / 5)]; },
      start: [184.5, 150], gate: [184.5, 272], box: [108, 168, 164, 100], build: [128, 448], tray: [238, 326],
      red: function (u) { return u < 0.4 ? [184.5, 272 + (300 - 272) * u / 0.4] : [184.5 + (300 - 184.5) * (u - 0.4) / 0.6, 300]; },
      persons: [[160, 250], [190, 250], [220, 250]], lab: function (x, y) { return [x - 10, y + 9, 'end']; },
      slot: function (o, k, cols) { return [o[0] + 13 * (k % cols), o[1] + 13 * Math.floor(k / cols)]; }, cols: [10, 9] }
  ];
  var t = 0, items = [], n = 0, built = 0, held = 0;
  function el(p, tag, a, txt) { var e = document.createElementNS(NS, tag); for (var k in a) e.setAttribute(k, a[k]); if (txt) e.textContent = txt; p.appendChild(e); return e; }
  function lerp(a, b, u) { return [a[0] + (b[0] - a[0]) * u, a[1] + (b[1] - a[1]) * u]; }
  function step() {
    t++;
    if (t % SPAWN === 0) { items.push({ age: 0, c: CATS[n % CATS.length] }); n++; }
    items.forEach(function (it) { it.age++; });
    items = items.filter(function (it) {
      var end = A + B + (it.c[1] ? CG : CR);
      if (it.age >= end) { if (it.c[1]) built++; else held++; return false; }
      return true;
    });
    if (t >= 720) { t = 0; items = []; built = 0; held = 0; }
  }
  function draw() {
    L.forEach(function (o) {
      var g = document.getElementById(o.g), pg = document.getElementById(o.p);
      g.textContent = ''; pg.textContent = '';
      var waiting = 12 - Math.floor((t % SPAWN) / SPAWN * 2);
      for (var k = 0; k < waiting; k++) { var q = o.pile(k); el(g, 'rect', { x: q[0], y: q[1], width: o.z, height: o.z, rx: 2, 'class': 'w' }); }
      var busy = false;
      items.forEach(function (it) {
        var a = it.age, pos, cls = 'w', lab = null;
        if (a < A) pos = lerp(o.start, o.gate, a / A);
        else if (a < A + B) { pos = o.gate; busy = true; if (a > A + 10) { cls = it.c[1] ? 'g' : 'r'; lab = it.c[0]; } }
        else {
          var u = (a - A - B) / (it.c[1] ? CG : CR); cls = it.c[1] ? 'g' : 'r'; lab = it.c[0];
          if (it.c[1]) { var bs = o.slot(o.build, built, o.cols[0]); pos = lerp(o.gate, [bs[0], bs[1]], u); }
          else { pos = o.red(u); if (u > 0.95) { var ts = o.slot(o.tray, held, o.cols[1]); pos = ts; } }
        }
        var bx = o.box; if (pos[0] + o.z > bx[0] && pos[0] < bx[0] + bx[2] && pos[1] + o.z > bx[1] && pos[1] < bx[1] + bx[3]) return;
        el(g, 'rect', { x: pos[0], y: pos[1], width: o.z, height: o.z, rx: 2, 'class': cls });
        if (lab) { var l = o.lab(pos[0], pos[1]); el(g, 'text', { x: l[0], y: l[1], 'text-anchor': l[2], 'class': cls === 'g' ? 'lg' : 'lr' }, lab); }
      });
      for (var b = 0; b < Math.min(built, o.cols[0] * 6); b++) { var s = o.slot(o.build, b, o.cols[0]); el(g, 'rect', { x: s[0], y: s[1], width: o.z, height: o.z, rx: 2, 'class': 'g' }); }
      for (var h = 0; h < Math.min(held, o.cols[1] * 4); h++) { var s2 = o.slot(o.tray, h, o.cols[1]); el(g, 'rect', { x: s2[0], y: s2[1], width: o.z, height: o.z, rx: 2, 'class': 'r' }); }
      o.persons.forEach(function (c, i) {
        var on = busy && (Math.floor(t / 4) % 3 === i);
        el(pg, 'circle', { cx: c[0], cy: c[1] - 6, r: 5, 'class': 'p', 'fill-opacity': on ? 1 : 0.35 });
        el(pg, 'path', { d: 'M' + (c[0] - 8) + ' ' + (c[1] + 9) + 'a8 7 0 0 1 16 0z', 'class': 'p', 'fill-opacity': on ? 1 : 0.35 });
      });
    });
  }
  for (var i = 0; i < 200; i++) step();
  draw();
  if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) {
    var on = true, fig = document.querySelector('.sf-kano');
    if ('IntersectionObserver' in window) new IntersectionObserver(function (e) { on = e[0].isIntersecting; }).observe(fig);
    setInterval(function () { if (!on) return; step(); draw(); }, 60);
  }
})();
</script>

### Comprehension debt is the new technical debt

Tech debt is code we know is messy and plan to clean up later. A dark room creates a less visible kind of debt: code that works and passes every agentic test, but that nobody on the team has read. Call it comprehension debt.

The unfortunate part of comprehension debt is that it comes to bite you when something breaks in a way the agentic tests didn't cover. Whoever picks up the fix is reading that code for the first time, so even a small bug takes longer to understand. With tech debt, someone at least knows where the mess is. With comprehension debt, nobody does.

That changes what the tests are for. They aren't only there to stop bad code from shipping. They become the team's written understanding of the system. If the scenarios describe what correct looks like, a new engineer can read those instead of the code. This is the idea behind the [Eval PRD](/enterprise-ai-evals/) I open-sourced: before a feature is built, the team writes down what right, safe and worth it mean for that feature, as cases with a pass bar, and CI runs those cases on every change. The PRD is the spec, and the evals are how the factory checks it.

The Eval PRD also has a section on keeping it living. That is the best way to stop comprehension debt from becoming a burden for your security and compliance teams. The specs need to be kept up to date, so that those teams can trust your factory.

### Consistency vs speed trade-offs

The enterprise instinct is consistency: every service built and released the same way. That made sense when every line was written by a person who would also maintain it. It let people move between teams and keep up.

A dark room gives some of that up. Two agents solving similar problems may write very different code. A tool generated for one team may look nothing like the one next door. In return, the work is done faster and costs less.

Generative AI, by design, is not consistent. You can push it towards consistency, but you can't guarantee it. At the same time, AI is good at reading and understanding complex, inconsistent code, so the inconsistency costs less than it used to.

Some teams already make that trade openly. Cat Wu, who leads product for Claude Code at Anthropic, said on [Lenny's podcast](https://www.lennysnewsletter.com/p/how-anthropics-product-team-moves) that her team gives up some product consistency to move faster. With so many ideas to test, some features now overlap, and they accept a less stable experience and more for users to learn.

I think that trade is worth making in more places than most enterprises will admit, as long as someone makes it on purpose. That means writing the trade-offs down, with a lead who owns the decision and is accountable for it. It has to come explicitly from the top, not from a team skipping review under deadline pressure.

---

So the question for leaders isn't whether to turn the lights off. It's how much autonomy we can verify cheaply, and which rooms we are willing to leave dark once we can. Who builds those agentic tests, and who owns the factory around them, is the subject of the next post.

### Further reading

- [The path to an AI-native SDLC](https://claude.com/resources/articles/the-path-to-an-ai-native-sdlc-where-and-how-to-start), Anthropic's guide: the crawl, walk, run stages, risk tiers and shadow mode.
- [AI and cognitive debt](https://refactoring.fm/p/ai-and-cognitive-debt), Luca Rossi: create mode versus review mode, and why to outsource the knowledge but protect the reasoning.
- [How Anthropic's product team moves faster than anyone else](https://www.lennysnewsletter.com/p/how-anthropics-product-team-moves), Cat Wu on Lenny's Podcast.
- [*Invent and Wander*](https://www.goodreads.com/en/book/show/54505323-invent-and-wander), Jeff Bezos: one-way and two-way doors, in his own words.
- [The Kano model](https://en.wikipedia.org/wiki/Kano_model): the full set of feature categories and how the survey works.
