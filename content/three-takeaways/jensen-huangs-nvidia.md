---
title: "Jensen Huang's Nvidia"
slug: jensen-huangs-nvidia
date: 2026-12-31
draft: false
themes: [leadership-from-books]
kind: book
byline: "The Thinking Machine, by Stephen Witt"
description: "Jensen founded Nvidia in a graphics market that didn't exist. Then he iterated and innovated until AI found GPUs."
blurb: "Self-drive, desperation, and markets worth zero billion dollars."
image: images/jensen-huangs-nvidia-cover.png
imageAlt: "Three Takeaways: Jensen Huang's Nvidia, from The Thinking Machine by Stephen Witt. Iterate and innovate, until AI finds GPUs, beside a line drawing of a chip."
---

<style>
  .art { margin: 0.4rem 0; }
  .art img { display: block; max-width: 100%; height: auto; }
  .art-photo img { max-width: min(420px, 100%); }
  .art figcaption { font-family: var(--sans); font-size: 0.86rem; color: var(--ink-soft); margin-top: 0.5rem; }
</style>

<figure class="art">
  <img src="/images/jensen-huangs-nvidia-cover.png" alt="Three Takeaways: Jensen Huang's Nvidia, from The Thinking Machine by Stephen Witt. Iterate and innovate, until AI finds GPUs, beside a line drawing of a chip." width="1200" height="630">
</figure>

*The Thinking Machine* is Stephen Witt's biography of Jensen Huang, the founder and CEO of Nvidia. How a company that made graphics cards for gamers ended up making the chips that run AI is the book's big story, and [a video by my close friend Shrinath](https://youtu.be/fAkqFRHEGIo) sums up the technical reasons behind its success very well. These takeaways are about Jensen, and a few of his "Jensenisms", more than about the company. They also stay away from the recent news about Jensen himself, the Bollywood memes around it and the market's reaction. In fact, I waited for the frenzy to die down before posting this.

## 1. Self-drive

Most biographies start with the formative years, where either a mom or a dad played a huge part. Jensen's starts with him learning all of it on his own. At around nine, his parents sent him to the US, and he ended up at a rural school in Kentucky that turned out to be a reform school. Later came his teenage years waiting tables at Denny's, and a career of outworking everyone around him.

Self-drive, in my opinion, is more nature than nurture. Nobody can teach it to you. You are either born with it, or you learn it from the challenges life throws at you. It comes from an innate desire to give yourself a better chance at success than your peers. At least, that's how it starts, until you find your flow in the thing you're doing.

Jensen found his drive washing dishes at Denny's. I vividly remember finding mine washing dishes in a dining hall at RIT, my grad college. (The similarities end there, give or take a few trillion dollars.)

First I was on the dish line. I mastered the art of putting four dishes in each hand, eight every two seconds, without missing a single slot on the moving washing line. Then it was mastering the other side of the washer, where you rack the dishes and the steaming hot steel pots and pans without ever letting the line stop. I still remember my first promotion, to the customer-facing Mongolian station, where students wait in front of you while you stir-fry the ingredients in their bowl to their liking.

Once you get into the flow of the afternoon rush, you automatically start eyeing the next leap. For me, the final frontier was supposed to be the cash counter, but that never happened in my 12 months there. I ended up moving to a much more interesting (and lucrative) job, taking notes on behalf of differently abled students. It got me into a couple of courses in Criminology and English Literature.

Self-drive is building the muscle of continuously rediscovering yourself, to find your flow in the next challenge life throws at you.

## 2. Desperation over inspiration

> "There was a bizarre brilliance to it all: just iterate, iterate, iterate, execute, execute, execute. The way I see it now, tech debt is the battle scar of the survivor."

That's one of Nvidia's early engineers, looking back. It is literally the playbook of every 0-to-1 journey. Most companies at this stage fail because they don't listen to their customers and don't iterate fast enough. Execution here means both technical execution and distribution, and these two are the main reasons companies go under and run out of money.

You don't worry about the mess you are creating at the base (the tech debt). What you worry about most is creating value for your customers, and for your complementers: the companies whose products make yours more valuable, an idea that comes from Andy Grove's *Only the Paranoid Survive* ([my review of it](https://medium.com/@anupam.choudhari/only-the-paranoid-survive-a-book-review-for-techpreneurs-76aaaaa1577f) from a couple of years back).

Desperation, rather than inspiration, drives the decisions on this journey. Nvidia's first chip, the NV1, used curved (quadratic) surfaces as its basic building block, where most of the industry used triangles. That made it possible to port Sega Saturn games, but then Microsoft announced that DirectX, its graphics layer for Windows games, would support only triangles. Jensen had bet against DirectX with an exotic geometric approach that almost no game supported, and the NV1 flopped, even with a million-dollar Sega contract.

The next chip, the RIVA 128, dropped the quadratic approach and the audio features and lined up with Direct3D. By then Nvidia had almost run out of money and had laid off more than half its staff. They had to get it right on the first tape-out, the first design sent to the factory, with no money for a second try. Desperation meant Nvidia bought an in-system emulator from a company that was going out of business, so the chip could be tested in simulation before it was ever made. Jensen never let go of that feeling. His well-known line, repeated for years:

> "Our company is 30 days from going out of business."

## 3. Zero-billion-dollar markets

Innovation is the only way tech companies reach escape velocity, and sometimes they need to think outside their area of expertise. You can't always rely on the early-adopter market to become big enough (and especially not to die on you).

Turning gaming chips into AI chips didn't happen by accident. But it didn't happen without naysayers questioning it either. CUDA, the software that let programmers use Nvidia's gaming chips for general computing, stayed an expensive bet for more than six years, until the first early adoption came from the researchers behind AlexNet, the image-recognition network that kicked off the deep learning boom. In fact, the AlexNet developers had to beg for free GPUs, only to hear a no from the Nvidia team, who didn't believe neural nets were even a viable architecture for AI.

Jensen calls this a zero-billion-dollar market: a market that doesn't exist yet. Some might call it category creation, but creating a category takes steadfastness and a stable base. And in most category-creation markets, it's the second or the third player who takes the cake (think Google, Facebook). Nvidia is a clear outlier here.

The only reason I can think of is another Jensenism: **speed of light**. It is Jensen's way of judging work. You don't compare a plan with last quarter or with a competitor. You compare it with the physical limit, meaning how fast or cheap the job could be if physics were the only thing in the way. Say a chip takes a year to go from design to factory. Instead of asking whether that beats a competitor's 14 months, you work out what the job needs at its bare minimum, say three months, and ask where the other nine went. Measuring against a first principle like the speed of light, instead of a competitor, is what lets you see around corners.

My go-to first principle is customer centricity. Customers may not always know the solutions, but they are the best judges of the problems.

Jensen has a spicy, contrary take on this. He says that sometimes you might want to ignore your customers, especially when they don't understand a new industry yet. On [the Lex Fridman podcast](https://www.youtube.com/watch?v=vif8NQcjVf0), he described putting CUDA on GeForce, and into every PC, "whether customers use it or not." The goal was to build an installed base. Nvidia then went to universities, wrote books and taught classes to attract developers. This is the trap Clayton Christensen describes in *The Innovator's Dilemma* (one of Jensen's go-to books): listen only to your best customers, and you miss the market that replaces them. Gamers would never have asked for CUDA.

## GTC 2017

Back in 2017, I was fortunate enough to attend Nvidia's GPU Technology Conference (GTC), representing EdGE Networks, which had won the Best of Show award in India. I watched Jensen talk about AI in the keynote and launch the Volta series of GPUs (they even awarded us one, along with a bunch of credits). I came away with a feeling that AI was going to be big.

Jensen had the audacity to go all in and make it what it is today. Nvidia wasn't even among the world's 50 most valuable companies then. By 2025, it was number one.

<figure class="art art-photo">
  <img src="/images/jensen-huangs-nvidia-gtc-2017.jpg" alt="Anupam standing beside the EdGE Networks banner at the GPU Technology Conference in 2017." width="900" height="1200" loading="lazy">
  <figcaption>At the EdGE Networks booth, GTC 2017, San Jose.</figcaption>
</figure>

### Further reading

- [*The Thinking Machine*](https://www.penguinrandomhouse.com/books/757558/the-thinking-machine-by-stephen-witt/), Stephen Witt: the full story, with far more on Nvidia than fits here.
- [Shrinath's video](https://youtu.be/fAkqFRHEGIo) on the technical reasons behind Nvidia's success.
- *Only the Paranoid Survive*, Andy Grove: complementers, and why a company should always feel one mistake away from going under. I wrote [a review of it for techpreneurs](https://medium.com/@anupam.choudhari/only-the-paranoid-survive-a-book-review-for-techpreneurs-76aaaaa1577f) a couple of years back.
- [Jensen Huang on the Lex Fridman podcast](https://www.youtube.com/watch?v=vif8NQcjVf0): CUDA on every GeForce, and building an installed base before customers asked for it.
- *The Innovator's Dilemma*, Clayton Christensen: why leading companies lose to cheaper products they dismissed.
