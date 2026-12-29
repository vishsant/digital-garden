---
title: "A pin works best when you attack the pinned piece again"
date: 2026-12-29
lastmod: 2026-12-29
draft: false
tags: ["chess", "learning"]
summary: "A pin alone left my game equal. Attacking the pinned knight again set the problem that won the queen."
status: "seeding"
type: "note"
---

A piece is pinned when moving it would expose something more valuable behind it. In this game I pinned a knight to the queen, and at first I thought the pin alone had won. It hadn't. Right after the pin, the game was still equal. The queen only fell after I attacked the knight again and Black moved it.

## The position

I was White. After Black castled, I pinned the f6 knight with my bishop. A few moves later I played **9. Nd5**, adding a second attacker.

<figure style="margin: 1.5rem auto; max-width: 400px;">
<img src="../../img/chess/pin-before.svg" alt="Chess position after 9.Nd5. White's bishop on h4 pins the knight on f6 to the queen on d8, and White's knight on d5 attacks the pinned knight." style="display: block; width: 100%; height: auto;">
<figcaption><small>After 9. Nd5. Red: the pin on the queen. Green: the second attacker.</small></figcaption>
</figure>

Now I threatened to take on f6. If the queen recaptured, my bishop would take her. If the g-pawn recaptured, Black's king would lose its cover.

Black took my knight with **9... Nxd5**, moving the pinned piece, and **10. Bxd8** won the queen.

<figure style="margin: 1.5rem auto; max-width: 400px;">
<img src="../../img/chess/pin-after.svg" alt="Chess position after 10.Bxd8. The black knight has moved to d5 and White's bishop has captured the queen on d8." style="display: block; width: 100%; height: auto;">
<figcaption><small>After 10. Bxd8. The knight left, so the queen fell.</small></figcaption>
</figure>

## What the engine showed

| Moment | Stockfish, in pawns for White |
|---|---|
| After the pin, 6. Bg5 | +0.1 |
| After Black's inaccurate recapture, 8... exd4 | +1.0 |
| After the second attack, 9. Nd5 | +1.0 |
| After the mistake, 9... Nxd5 | +7.4 |

The big jump came from Black's mistake, not from my move. The second attack kept my advantage and gave Black a harder problem to solve.

## What a pin does not do

A pin against the queen is *relative*: the knight can still legally move. It is just usually expensive.

It also didn't stop the g-pawn. Black's best reply was **9... g5**, which blocks the bishop's path to the queen. I would have been only about one pawn better.

## Next time

1. After pinning a piece, ask: *can I attack it again?*
2. Before relying on the pin, ask: *how can it be broken?* Look for ...h6 and ...g5, or a piece stepping in between.
3. When my own piece is pinned, check what is behind it before moving it.

I will know I have learned this when I spot it in a different position, not just this one. That is the test in [[Mastery Is Flexible Reconstruction]].
