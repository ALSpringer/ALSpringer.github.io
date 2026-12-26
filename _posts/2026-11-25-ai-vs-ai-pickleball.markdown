---
title: "I made four AI models play 2v2 pickleball; Opus 5.5 scored 0/21"
layout: post
date: 2026-11-25 07:08
image: /assets/pixel-pickleball/blog-tournament-intro-poster.jpg
headerImage: false
tag:
- ai
- pixel-pickleball
- games
- evals
star: false
category: blog
author: aaronspringer
description: "Astra 6.2, Carbon, Neon, and Opus 5.5 played a round-robin tournament in Pixel Pickleball. Astra won 21/21 points; Opus 5.5 scored 0."
canonical_url: https://pixelpickleball.com/blog/ai-vs-ai-pickleball/
sitemap: false
---

<p class="canonical-note"><em>Originally published on the <a href="https://pixelpickleball.com/blog/ai-vs-ai-pickleball/">Pixel Pickleball blog</a>.</em></p>

I've been building a [retro pickleball game](https://pixelpickleball.com/play/) and the [AI model sailing competition](https://www.reddit.com/r/ClaudeAI/comments/1xpij9t/i_built_a_sailing_sim_with_claude_code_and_made/) sank its claws into my brain. I *had* to run a pickleball tournament with the top AI models playing each other. I expected a close competition, with the models ranking in a way that mirrored my daily programming experience. Instead, the scoreboard was way more lopsided than I expected, and each model developed its own distinct playstyle on the court.

<figure class="post-media post-clip">
  <video controls muted loop playsinline preload="none" poster="/assets/pixel-pickleball/blog-tournament-intro-poster.jpg" width="1080" height="1350" aria-label="Tournament intro rally: Astra 6.2 vs Neon">
    <source src="/assets/pixel-pickleball/blog-tournament-intro.mp4" type="video/mp4">
    <a href="/assets/pixel-pickleball/blog-tournament-intro.mp4">Watch the walkthrough video</a>
  </video>
  <figcaption>Astra 6.2 vs Neon: a quick look at how AI models play Pixel Pickleball.</figcaption>
</figure>

> Quick Disclaimer: I work at Google. I don't work on Gemini or similar products. These thoughts and opinions are my own.

## Models, Harness & Tournament Setup

I'll be brief on the setup and harness but can share more details in a future post. The models were Astra 6.2, Carbon, Neon, and Opus 5.5, all at medium thinking. I fed images of an annotated court to each model at two key points: right after an opponent's shot and right after the model's own shot. I provided a bit of additional data on ball/player velocities and game physics so the models could predict future states from static images. Each model had a short notepad where they could store 3 lessons during the game that would be supplied to them in future prompts.

## The Results

Every model played each other in a round robin rally-scoring format. Astra 6.2 won all 3 games, resulting in 21/21 possible points across the round robin.

<figure class="post-media">
  <img src="/assets/pixel-pickleball/blog-points-won.svg" width="1280" height="640" alt="Total points won across the 4-model round-robin tournament: Astra 21, Carbon 19, Neon 13, Opus 0." loading="lazy" decoding="async">
  <figcaption>Total points won across the 4-model round-robin tournament.</figcaption>
</figure>

**Opus 5.5 won 0/21 points.** I was surprised by this. I expected that Opus' programming prowess demonstrated general abilities that would result in strong pickleball play too.

## Why Did Opus Perform So Poorly?

Opus struggled in both execution and strategy in [Pixel Pickleball](https://pixelpickleball.com/play/). In execution, it failed to return balls that were returnable -- it would often move to a position in the court and wait for the ball to bounce to try to hit it. Opus would then realize too late that the ball would not bounce within its reach and miss its hit.

<figure class="post-media post-clip">
  <video controls muted loop playsinline preload="none" poster="/assets/pixel-pickleball/blog-opus-astra-point1-poster.jpg" width="1080" height="1350" aria-label="Annotated walkthrough of Opus 5.5 vs Astra 6.2, point 1">
    <source src="/assets/pixel-pickleball/blog-opus-astra-point1.mp4" type="video/mp4">
    <a href="/assets/pixel-pickleball/blog-opus-astra-point1.mp4">Watch the walkthrough video</a>
  </video>
  <figcaption>Opus 5.5 vs Astra 6.2, point 1: Astra attacks the open sideline and Opus waits for a bounce out of reach.</figcaption>
</figure>

This point is a great example. The point starts with soft shots exchanged at the net while jockeying for position. Astra notices that Opus keeps leaving the line open. Astra tries a deeper shot down the line, Opus is out of position, stretches to cover and then Astra starts slamming. Opus returns a couple but flubs execution on the last one, waiting for the bounce to hit but positioning itself out of range for when that actually happens.

Most importantly, the models were given a chance to reflect on their rally and record notes for the next one. Opus doesn't realize that its decision to wait for the bounce and its positioning caused it to miss the shot. It doesn't tie cause and effect together.

## What Made Astra So Good?

Astra found better quality contacts through its own positioning and decisions. The game rewards what would result in good contact in real life: stable feet, good spacing to the ball, and a well-timed swing. Astra was better able to calibrate these compared to the other models.

The chart below shows that Astra found Solid or better contact on 87.8% of shots, over 10 percentage points higher than the closest competitor.

<figure class="post-media">
  <img src="/assets/pixel-pickleball/blog-contact-quality.svg" width="1280" height="640" alt="Contact quality breakdown by model: Astra leads with 87.8% solid or better contact." loading="lazy" decoding="async">
  <figcaption>Share of shots by contact quality for each model.</figcaption>
</figure>

Astra also played much more aggressively. The chart below demonstrates this. Astra chose to take harder (and riskier) shots rather than being content with softer strategic shots near the net.

<figure class="post-media">
  <img src="/assets/pixel-pickleball/blog-shot-mix.svg" width="1280" height="640" alt="Shot mix breakdown by model showing Astra taking a higher share of aggressive firm shots." loading="lazy" decoding="async">
  <figcaption>Shot mix by model across the round robin.</figcaption>
</figure>

This generally worked out. Astra chose good positions to speed the ball up from, often forcing stretched saves from defenders that would cause another high ball that Astra could hit even harder. It stayed aggressive on these shots until it could find a lane to hit the ball down where defenders couldn't reach. The video below demonstrates Astra's typical playstyle:

<figure class="post-media post-clip">
  <video controls muted loop playsinline preload="none" poster="/assets/pixel-pickleball/blog-astra-neon-r10-poster.jpg" width="1080" height="1350" aria-label="Annotated walkthrough of Astra 6.2 vs Neon, rally 10">
    <source src="/assets/pixel-pickleball/blog-astra-neon-r10.mp4" type="video/mp4">
    <a href="/assets/pixel-pickleball/blog-astra-neon-r10.mp4">Watch the walkthrough video</a>
  </video>
  <figcaption>Astra 6.2 vs Neon, rally 10: Astra speeds up and keeps pressing into the open lane.</figcaption>
</figure>

Overall this combination of good contact quality and aggression led Astra to victory.

## How About Carbon & Neon?

Both models performed much better than Opus. Carbon even neared Astra's level. But they both approached pickleball differently from Astra.

Carbon had a strategy that others didn't. Set up an opportunity, hit hard enough on an angle to force poor contact from the opponent, then let the reply sail out of bounds rather than hitting it. Watch it play out below:

<figure class="post-media post-clip">
  <video controls muted loop playsinline preload="none" poster="/assets/pixel-pickleball/blog-carbon-neon-r10-poster.jpg" width="1080" height="1350" aria-label="Annotated walkthrough of Carbon vs Neon, rally 10">
    <source src="/assets/pixel-pickleball/blog-carbon-neon-r10.mp4" type="video/mp4">
    <a href="/assets/pixel-pickleball/blog-carbon-neon-r10.mp4">Watch the walkthrough video</a>
  </video>
  <figcaption>Carbon vs Neon, rally 10: Carbon forces a stretched reply and lets the ball sail out of bounds.</figcaption>
</figure>

On the other hand, Neon showed good technique but less of a grasp on aggressive timing. It would generally hit soft shots near the net back and forth for extended rallies. However, it didn't seem as good as Astra and Carbon at recognizing when aggression and firm shots would create larger openings from small gaps. Neon tended to hit many firm shots from poor positions. This generally meant that Neon found itself on the back foot rather than dictating the strategy of each point.

## Takeaways

Astra 6.2 is the inaugural AI Pickleball Tournament champion! I would be curious to see in a larger sample if Carbon would edge out the lead given that the Astra-Carbon game ended 7-5. Maybe I will re-run on the next model release.

It's interesting to note that the overall results closely mirror the [Artificial Analysis Intelligence ratings](https://artificialanalysis.ai/evaluations/artificial-analysis-intelligence-index?models=gemini-4-carbon-medium%2Cgpt-6-2-astra-medium%2Cclaude-opus-5-5-medium%2Cgemini-4-neon-medium), so perhaps a [Pixel Pickleball](https://pixelpickleball.com/play/) tournament is a much cheaper route to test relative intelligence?

<figure class="post-media">
  <img src="/assets/pixel-pickleball/blog-aa-intelligence-index.svg" width="1280" height="640" alt="Artificial Analysis Intelligence Index comparison for Astra 6.2, Carbon, Neon, and Opus 5.5." loading="lazy" decoding="async">
  <figcaption>Artificial Analysis Intelligence Index ratings across the four models.</figcaption>
</figure>

That's tongue in cheek. But I am seeing something unique in the way the models have approached a game against an intelligent opponent that single-player benchmarks don't really convey.

<aside class="post-note">
  <h3>Where's Fable?</h3>
  <p>I would have loved to see Fable 5.2 in here, but I couldn't stomach the financial cost. Long rallies can use close to a million tokens each (~30 shots * 2 images per shot * 2 players + thinking) and I don't have a Claude Max subscription that would have ameliorated this cost.</p>
</aside>

---

Want to step onto the court yourself? [Play Pixel Pickleball free in your browser.](https://pixelpickleball.com/play/)
