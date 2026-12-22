---
permalink: /indie-games-with-ai-agents/brief-a-coding-agent/
title: "How to Brief a Coding Agent for a Game"
description: "Turn \"make it jump nicely\" into numbers a coding agent can use: a one-breath pitch, jump height and gravity formulas, a short brief to copy, and checks that prove it."
image: /assets/indie-games/mind-the-goat.jpg
---

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "BreadcrumbList",
  "itemListElement": [
    { "@type": "ListItem", "position": 1, "name": "Building Indie Games with AI Agents", "item": "https://mohammed-brueckner.com/indie-games-with-ai-agents/" },
    { "@type": "ListItem", "position": 2, "name": "How to Brief a Coding Agent for a Game", "item": "https://mohammed-brueckner.com/indie-games-with-ai-agents/brief-a-coding-agent/" }
  ]
}
</script>

<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "TechArticle",
  "headline": "How to Brief a Coding Agent for a Game",
  "description": "A one-breath pitch, jump height and gravity formulas, a short brief to copy, and checks that prove the result.",
  "author": {
    "@id": "https://mohammed-brueckner.com/#person"
  },
  "publisher": {
    "@id": "https://mohammed-brueckner.com/#person"
  },
  "datePublished": "2026-12-22",
  "dateModified": "2026-12-22",
  "inLanguage": "en",
  "image": "https://mohammed-brueckner.com/assets/indie-games/mind-the-goat.jpg",
  "mainEntityOfPage": "https://mohammed-brueckner.com/indie-games-with-ai-agents/brief-a-coding-agent/",
  "about": [
    "AI coding agents",
    "Game development",
    "Game feel"
  ]
}
</script>

# How to Brief a Coding Agent for a Game

Give the agent a one-sentence pitch, the numbers behind the feel, a list of limits and a way to prove the result. Leave one of them out and it fills the gap with the average of every game it has seen. The example below is the first game from my book [*Building Indie Games with AI Agents*](https://mohammed-brueckner.com/indie-games-with-ai-agents/), in which a goat jumps across rooftops to eat pies.

![A white goat runs across terracotta rooftops at dusk towards a floating pie](/assets/indie-games/mind-the-goat.jpg)

## Pitch it in one breath

Fill the four gaps and read the sentence aloud without inhaling:

> You [do one thing with your hands] to [get something you want] while [something makes it hard], and it is [one feeling].

For the goat: you press to jump and hold to jump higher, to get pies, while the roofs come faster and faster, and it is "one more try". Keep the feeling in view later on. When two versions both work, take the one with more of it.

## Replace adjectives with numbers

"Make the goat jump nicely" gets you a correct jump that nobody wants to repeat. Nobody has an opinion about a gravity of 920 either, but most people can tell you whether a jump should take longer. So choose the height and the time first and calculate the forces from them:

- gravity = 2 × height ÷ time²
- start speed = 2 × height ÷ time

A jump that rises 100 pixels in half a second needs a gravity of 800 and a start speed of 400. For the goat, the numbers work out like this:

| Question | Formula | The goat |
|---|---|---|
| How long up? | speed ÷ rising gravity | 370 ÷ 920 = 0.40 s |
| How high? | speed² ÷ (2 × rising gravity) | 370² ÷ 1840 = 74 pixels |
| How long down? | √(2 × height ÷ falling gravity) | √(148 ÷ 1550) = 0.31 s |
| How far at the start? | time in the air × running speed | 0.71 s × 150 = 107 pixels |
| How far at top speed? | the same | 0.71 s × 275 = 196 pixels |

The goat falls with more gravity than it rises, because players find the real thing unconvincing. The last two rows keep the game fair: every gap between roofs has to be clearly narrower than the jump at that speed. If you change the jump later, the gaps have to change with it.

Two more numbers forgive the player. With a **jump buffer** of 0.12 seconds, a press shortly before landing still counts. With **coyote time** of 0.08 seconds, so does a press just after the roof has ended.

## Write the brief

This is a shortened version of the brief from the book. You can paste it into any coding agent and change the goat.

```text
GOAL
A one-button running game in a single file, index.html,
that opens with a double click.
A goat runs over rooftops by itself.
Press to jump, hold to jump higher. Pies give points.
Falling ends the run. The feeling is "one more try".

NUMBERS, all in one table called FEEL
Running speed 150 to 275 px/s, +2.4 per second.
Jump speed 370, gravity 920 up and 1550 down.
Jump buffer 0.12 s, coyote time 0.08 s.
Gap between roofs: 36 + random * min(110, speed * 0.36).
From crash to running again: at most 1.6 s.

LIMITS
No libraries, no other files, no network.
All randomness comes from one generator with a seed.

THE GAME PLAYS ITSELF
Until a key is pressed, a computer player runs the goat
with the same button.

PROOF
Play four minutes each with seeds 1 to 5.
Report the longest run, crashes and pies eaten.
Check every gap against the jump distance at that speed.
Show me three screenshots.
```

Very little of it concerns code. The agent knows how to write a loop, and it cannot know that you want to be running again 1.6 seconds after a crash.

## Check what the agent was rewarded for

The first computer player had a sensible instruction: take the jump that keeps the goat alive longest. At the first gap it jumped far too early and hit the opposite wall, because that crash came 0.15 seconds later than the others. The fix was a goal that scores zero for any crash and looks ahead until after the landing.

Your brief works the same way. When the result is absurd, read the goal again and look for what it rewards. Then ask the agent to find the loopholes for you: "Name five ways to score well on this goal while ruining the game."

## Play it, then say what is wrong

Once the checks pass, play. A remark such as "after a crash I look at my phone" is useful because it translates into a number, here the time from crash to running. Change one number per round, or you will not know which one helped.

The agent will need fewer corrections with every new model. Deciding what the game should feel like is still up to you, and the same division of work shows up when people build [data products with an agent](https://mohammed-brueckner.com/citizen-developers/).

The [free sample](https://leanpub.com/building-indie-games-with-ai-agents/sample.pdf) has the unabridged brief. The [full book](https://leanpub.com/building-indie-games-with-ai-agents) goes on to a platformer, a 3D race, a block world and an action game.
