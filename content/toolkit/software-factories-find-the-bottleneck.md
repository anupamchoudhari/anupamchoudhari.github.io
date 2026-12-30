---
title: "Software Factories, Part 1: Find the Bottleneck"
slug: software-factories-find-the-bottleneck
date: 2026-12-23
draft: false
series: "Software Factories"
description: "Sprints, tickets and code review were built for a time when writing code was expensive. Agents changed that. So where does the work pile up now?"
image: images/software-factories-find-the-bottleneck-cover.png
imageAlt: "Software Factories, part 1. Beside it, a belt where agents work fast and a pile of work waits in front of Human Review, the bottleneck. Line below: First, find the bottleneck."
themes: [ai-that-ships]
kind: essay
---

<style>
  .art { margin: 0.4rem 0; }
  .art img { display: block; max-width: 100%; height: auto; }
</style>

<figure class="art">
  <img src="/images/software-factories-find-the-bottleneck-cover.png" alt="Software Factories, part 1. Beside it, a belt where agents work fast and a pile of work waits in front of Human Review, the bottleneck. Line below: First, find the bottleneck." width="1200" height="630">
</figure>

Every enterprise process I have worked inside was designed around one quiet assumption: execution is expensive.

A sprint exists because engineering hours are scarce and have to be rationed. A ticket exists so those hours go to the right problem. Code review exists because a mistake made by an expensive person is expensive to undo. The quarterly roadmap, the change advisory board, the build-vs-buy memo, the SaaS contract priced per seat: each one is a tool for allocating labour that costs a lot and moves slowly.

That assumption is breaking. On the [Pragmatic Engineer podcast](https://newsletter.pragmaticengineer.com/p/software-engineering-after-code-becomes), Satya Nadella described the new reality simply. Generating code has become cheap. Verifying it is the hard part. When the cost of a working first draft falls towards the cost of tokens, a lot of the machinery we built to ration production starts to look strange. We are carefully rationing something that is no longer scarce.

### Nobody builds on an empty lot

Most of what I read about software factories assumes a clean slate: a new repo, a small team, a product with no customers yet. Enterprises never get that. The factory has to be built inside a plant that is still running. Payroll still has to go out on the first of the month. The compliance calendar does not move. Customers expect the product they bought last year to behave the same way tomorrow.
<style>
  .sf-fields svg { width: 100%; height: auto; font-family: var(--sans); }
  .sf-fields .n { fill: var(--ink); font-size: 13px; font-weight: 600; }
  .sf-fields .q { fill: var(--ink-soft); font-size: 11.5px; }
  .sf-fields .sf-narrow .n { font-size: 17px; } .sf-fields .sf-narrow .q { font-size: 13.5px; }
  .sf-fields .new { fill: var(--link); } .sf-fields .old { fill: #e07a4a; } .sf-fields .item { fill: var(--ink-soft); }
  .sf-fields .sf-narrow { display: none; }
  @media (max-width: 600px) { .sf-fields .sf-wide { display: none; } .sf-fields .sf-narrow { display: block; } }
  .sf-fields figcaption { color: var(--ink-soft); font-size: .9rem; }
</style>
<figure class="sf-fields" role="img" aria-label="Greenfield versus brownfield, as two belts. Greenfield: a new belt is laid piece by piece on empty ground, and only then does work start to flow, as with personal websites, prototypes and product launches. Brownfield: an old belt is already carrying work. A new section is built above it, the work is routed over it without ever stopping, the old section is removed and the new one is lowered into place, as with legacy migrations and feature updates.">
<svg class="sf-wide" viewBox="0 0 760 300" aria-hidden="true">
<text class="n" x="24" y="30">Greenfield</text>
<text class="q" x="24" y="46">personal websites, prototypes, product launches</text>
<g id="sf-gf"></g>
<line x1="24" x2="736" y1="138" y2="138" stroke="var(--rule)"/>
<text class="n" x="24" y="180">Brownfield</text>
<text class="q" x="24" y="196">legacy migrations, feature updates</text>
<g id="sf-bf"></g>
</svg>
<svg class="sf-narrow" viewBox="0 0 380 300" aria-hidden="true">
<text class="n" x="12" y="30">Greenfield</text>
<text class="q" x="12" y="50">websites, prototypes, product launches</text>
<g id="sf-gf-n"></g>
<line x1="12" x2="368" y1="138" y2="138" stroke="var(--rule)"/>
<text class="n" x="12" y="180">Brownfield</text>
<text class="q" x="12" y="200">legacy migrations, feature updates</text>
<g id="sf-bf-n"></g>
</svg>
<figcaption>Greenfield switches on when it is ready. Brownfield never switches off: the new section is built and swapped in while the work keeps moving.</figcaption>
</figure>
<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg', g = 200, yA = 26, yB = 176;
  var V = [
    { gf: document.getElementById('sf-gf'), bf: document.getElementById('sf-bf'), ox: 60, k: 1 },
    { gf: document.getElementById('sf-gf-n'), bf: document.getElementById('sf-bf-n'), ox: 20, k: 0.5625 }
  ];
  function el(p, tag, a) { var e = document.createElementNS(NS, tag); for (var k in a) e.setAttribute(k, a[k]); p.appendChild(e); return e; }
  function draw(v) {
    var gf = v.gf, bf = v.bf, k = v.k, X = function (x) { return v.ox + (x - 60) * k; };
    gf.textContent = ''; bf.textContent = '';
    var tA = g % 300, tB = g % 360, i, s, x;
    for (i = 0; i < 8; i++) { s = tA - 12 * i; if (s < 0) continue; el(gf, 'rect', { x: X(60 + 80 * i), y: yA + 86 - Math.max(0, 20 - 2 * s), width: 78 * k, height: 8, rx: 4, 'class': 'new', 'fill-opacity': Math.min(1, s / 10) }); }
    for (i = 0; i < 12; i++) { s = tA - 110 - 20 * i; x = 60 + 3 * s; if (s >= 0 && x <= 700) el(gf, 'circle', { cx: X(x), cy: yA + 79, r: 5, 'class': 'item' }); }
    var nb = Math.min(4, Math.floor(tB / 30)), off = tB < 270 ? -36 : (tB < 300 ? -36 + 36 * (tB - 270) / 30 : 0), routed = tB >= 150;
    var oldOp = tB < 150 ? 1 : (tB < 270 ? 1 - 0.75 * (tB - 150) / 120 : 0);
    el(bf, 'rect', { x: X(60), y: yB + 86, width: 240 * k, height: 8, rx: 4, 'class': 'old' });
    el(bf, 'rect', { x: X(460), y: yB + 86, width: 240 * k, height: 8, rx: 4, 'class': 'old' });
    if (tB < 300) el(bf, 'rect', { x: X(300), y: yB + 86, width: 160 * k, height: 8, 'class': 'old', 'fill-opacity': oldOp });
    if (tB >= 120 && tB < 300) el(bf, 'path', { d: 'M' + X(270) + ' ' + (yB + 90) + 'L' + X(300) + ' ' + (yB + 90 + off) + 'M' + X(460) + ' ' + (yB + 90 + off) + 'L' + X(490) + ' ' + (yB + 90), stroke: 'var(--link)', 'stroke-width': 4, 'stroke-linecap': 'round', fill: 'none' });
    for (i = 0; i < 4; i++) if (i < nb || tB >= 300) el(bf, 'rect', { x: X(300 + 40 * i), y: yB + 86 + off, width: 40 * k, height: 8, 'class': 'new' });
    var sp = k < 1 ? 75 : 60;
    for (i = 0; i < 12; i++) {
      x = 60 + (3 * g) % sp + sp * i; if (x > 700) continue;
      var dy = 0;
      if (routed) { if (x >= 270 && x < 300) dy = off * (x - 270) / 30; else if (x >= 300 && x <= 460) dy = off; else if (x > 460 && x < 490) dy = off * (490 - x) / 30; }
      el(bf, 'circle', { cx: X(x), cy: yB + 79 + dy, r: 5, 'class': 'item' });
    }
  }
  function all() { V.forEach(draw); }
  all();
  var on = true, fig = document.querySelector('.sf-fields');
  if ('IntersectionObserver' in window) new IntersectionObserver(function (e) { on = e[0].isIntersecting; }).observe(fig);
  if (!window.matchMedia('(prefers-reduced-motion: reduce)').matches) setInterval(function () { if (!on) return; g++; all(); }, 60);
})();
</script>


I was talking recently with a friend about speeding up slow processes in a legacy healthcare system built on .NET. The conversation kept coming back to one question: who owns the rewrite? Even when the push comes from the top, someone has to make sure the old system keeps working while the new one is built. I faced the same thing at my last company. We were rebuilding the harness behind our benefits concierge, and I could not let its answers sound any different to the people asking. The new harness had to earn its place while the old one kept answering.

This is why Satya frames AI transformation as brownfield work: building on a site that is already in use, not on empty land. Teams build their factories while doing their day jobs. That makes the first design question less about which agents to deploy and more about which existing processes we are willing to take apart while they are still carrying load.

### The belt moves at the speed of inspection

The tempting mental model for a world of cheap tokens is a conveyor belt. Work goes in one end, finished software comes out the other, and you speed things up by adding more workers along the line.

The picture is useful once you remember how real belts behave. A line runs only as fast as its slowest station. When generation became cheap, the slowest station moved. It is now inspection: does this work, is it safe, and does anyone understand it? In most enterprises that station is still one person reading a pull request, or one analyst checking a report before it goes to a customer.

<style>
  .sf-belt svg { width: 100%; height: auto; font-family: var(--sans); }
  .sf-belt .t { fill: var(--ink); font-size: 13px; font-weight: 600; }
  .sf-belt .q { fill: var(--ink-soft); font-size: 11.5px; }
  .sf-belt .sf-narrow .t { font-size: 15px; } .sf-belt .sf-narrow .q { font-size: 13px; }
  .sf-belt .box { fill: none; stroke: var(--rule); stroke-width: 1.25; }
  .sf-belt .hot { fill: var(--link); fill-opacity: .1; stroke: var(--link); stroke-width: 2; }
  .sf-belt .belt { fill: var(--rule); }
  .sf-belt .w { fill: #e07a4a; } .sf-belt .i { fill: var(--link); } .sf-belt .d { fill: #3f9b5a; }
  .sf-belt .sf-narrow { display: none; }
  @media (max-width: 600px) { .sf-belt .sf-wide { display: none; } .sf-belt .sf-narrow { display: block; max-width: 420px; margin: 0 auto; } }
  .sf-belt figcaption { color: var(--ink-soft); font-size: .9rem; }
</style>
<figure class="sf-belt" role="img" aria-label="Two conveyor belts fed by the same work, each with a build station, a human review station and a shipped pile. Before: developers are the bottleneck, so the backlog piles up in front of them while human review keeps up. Today: agents write fast, so the backlog moves and piles up in front of human review, the new bottleneck.">
<svg class="sf-wide" viewBox="0 0 760 330" aria-hidden="true">
<text class="t" x="24" y="30">Before: people write the code</text>
<rect class="belt" x="40" y="116" width="696" height="8" rx="4"/>
<rect class="hot" x="170" y="56" width="120" height="76" rx="8"/><text class="t" x="230" y="76" text-anchor="middle">Developers</text><text class="q" x="230" y="92" text-anchor="middle">bottleneck</text>
<rect class="box" x="430" y="56" width="120" height="76" rx="8"/><text class="t" x="490" y="76" text-anchor="middle">Human Review</text><text class="q" x="490" y="92" text-anchor="middle">keeps up</text>
<rect class="box" x="600" y="56" width="136" height="76" rx="8"/>
<text class="q" x="111" y="146" text-anchor="middle">backlog waits for developers</text><text class="t" x="668" y="146" text-anchor="middle">Shipped</text>
<g id="sf-l0"></g>
<line x1="24" x2="736" y1="166" y2="166" stroke="var(--rule)"/>
<text class="t" x="24" y="196">Today: agents write, people review</text>
<rect class="belt" x="40" y="282" width="696" height="8" rx="4"/>
<rect class="box" x="170" y="222" width="120" height="76" rx="8"/><text class="t" x="230" y="242" text-anchor="middle">Agents</text><text class="q" x="230" y="258" text-anchor="middle">fast</text>
<rect class="hot" x="430" y="222" width="120" height="76" rx="8"/><text class="t" x="490" y="242" text-anchor="middle">Human Review</text><text class="q" x="490" y="258" text-anchor="middle">bottleneck</text>
<rect class="box" x="600" y="222" width="136" height="76" rx="8"/>
<text class="q" x="364" y="312" text-anchor="middle">backlog waits for review</text><text class="t" x="668" y="312" text-anchor="middle">Shipped</text>
<g id="sf-l1"></g>
</svg>
<svg class="sf-narrow" viewBox="0 0 380 520" aria-hidden="true">
<text class="t" x="95" y="22" text-anchor="middle">Before</text><text class="q" x="95" y="40" text-anchor="middle">people write the code</text>
<text class="t" x="285" y="22" text-anchor="middle">Today</text><text class="q" x="285" y="40" text-anchor="middle">agents write, people review</text>
<line x1="190" x2="190" y1="10" y2="510" stroke="var(--rule)"/>
<rect class="belt" x="92" y="64" width="6" height="420" rx="3"/><rect class="belt" x="282" y="64" width="6" height="420" rx="3"/>
<rect class="hot" x="25" y="156" width="140" height="66" rx="8"/><text class="t" x="95" y="178" text-anchor="middle">Developers</text><text class="q" x="95" y="195" text-anchor="middle">bottleneck</text>
<rect class="box" x="25" y="324" width="140" height="66" rx="8"/><text class="t" x="95" y="346" text-anchor="middle">Human Review</text><text class="q" x="95" y="363" text-anchor="middle">keeps up</text>
<rect class="box" x="215" y="156" width="140" height="66" rx="8"/><text class="t" x="285" y="178" text-anchor="middle">Agents</text><text class="q" x="285" y="195" text-anchor="middle">fast</text>
<rect class="hot" x="215" y="324" width="140" height="66" rx="8"/><text class="t" x="285" y="346" text-anchor="middle">Human Review</text><text class="q" x="285" y="363" text-anchor="middle">bottleneck</text>
<text class="t" x="95" y="502" text-anchor="middle">Shipped</text><text class="t" x="285" y="502" text-anchor="middle">Shipped</text>
<g id="sf-v0"></g><g id="sf-v1"></g>
</svg>
<figcaption>The same work arrives on both belts. The backlog piles up wherever people still do the work.</figcaption>
</figure>
<script>
(function () {
  var NS = 'http://www.w3.org/2000/svg', T = 14;
  var P = [[14, 40, 8], [14, 4, 40]];
  function lane(q, b, s) { return { q: q, b: b, s: s, bt: 0, it: 0, m1: [], m2: [], nx: 6 }; }
  function seed() { return [lane(14, 0, 3), lane(0, 18, 4)]; }
  var L = seed(), t = 0;
  function step(l, p) {
    l.nx--; l.m1 = l.m1.map(function (e) { return e + 1; }); l.m2 = l.m2.map(function (e) { return e + 1; });
    if (l.nx <= 0) { if (l.q < 28) l.q++; l.nx = p[0]; }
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
  // Wide: horizontal belts, piles 4 high.
  function pileH(g, n, xr, y, cls, dir) {
    for (var k = 0; k < Math.min(n, 36); k++) { var c = Math.floor(k / 4); sq(g, dir > 0 ? xr + 14 * c : xr - 14 * (c + 1), y - 14 * (k % 4 + 1), cls, 12); }
  }
  function drawH(l, i) {
    var g = document.getElementById('sf-l' + i), y = [115, 281][i];
    g.textContent = '';
    pileH(g, l.q, 160, y, 'w', -1); pileH(g, l.b, 420, y, 'w', -1); pileH(g, l.s, 604, y, 'd', 1);
    if (l.bt > 0) sq(g, 224, y - 14, 'i', 12);
    if (l.it > 0) sq(g, 484, y - 14, 'i', 12);
    var tb = 420 - 14 * Math.ceil((l.b + 1) / 4) + 7, ts = 604 + 14 * Math.floor(Math.min(l.s, 35) / 4) + 7;
    l.m1.forEach(function (e) { sq(g, 290 + (tb - 290) * e / T - 6, y - 14, 'w', 12); });
    l.m2.forEach(function (e) { sq(g, 550 + (ts - 550) * e / T - 6, y - 14, 'd', 12); });
  }
  // Narrow: vertical belts side by side, piles 6 wide.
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


Review is rarely the only queue. In most engineering teams, work also waits for the weekly change advisory board, for QA sign-off, for user acceptance testing that depends on business users who already have day jobs, and for sprint planning that only moves every two weeks. Adding agents in front of any of these just makes the pile taller. So the first step is not choosing agents. It is mapping where work actually waits today, and being honest about which of those queues exist only because execution used to be expensive.

Once the bottleneck is named, the redesign question is how we widen it. For inspection, that means a few things. Written scenarios that describe what correct looks like, so a reviewer checks against a list instead of their memory. [Private evals](/enterprise-ai-evals/), a set of tests the team owns, that tell us when a model change helps or hurts. Traces from production, the record of what the system actually did for real users, fed back into those tests. And simulated copies of the systems we depend on, so agents can test against them without touching the real thing.

### Efficiency is the floor

Here is where I think the current conversation undersells itself. If we use factories only to run today's processes faster, we get a cheaper copy of the organisation we already have. Margins improve, headcount plans change, and the story ends there.

The more interesting effect is that work which never cleared the bar suddenly does. StrongDM built a [Digital Twin Universe](https://factory.strongdm.ai/techniques/dtu), behavioural clones of services like Okta and Slack, purely so their agents had something realistic to test against. In other words, the inspection station itself was the first thing that became worth building. Two years ago no sane engineering leader would have staffed that project. Now it is a side effect of running the factory.

Every enterprise has a backlog of things that were always "not worth it", or "important but not urgent":

- A configuration personalised for each customer rather than a shared template
- An internal tool for a team of five that IT would never prioritise (these days I've seen IT teams build such tools themselves and turn into competition for engineering)
- The legacy migration that never made it past the business case
- A UI re-skin the ever-busy pods never picked up, until the design itself went stale and all that design effort was wasted

That backlog is where the frontier is. When execution is nearly free, the question for leaders changes. We stop asking how to do the same work with fewer people and start asking what becomes worth doing, and what we have to rebuild so we can verify it.

Rebuilding the checks is the hard part, and it forces a decision about how much we are willing to let run without a human watching. That is the subject of [Part 2: Decide What Goes Dark](/software-factories-decide-what-goes-dark/).
