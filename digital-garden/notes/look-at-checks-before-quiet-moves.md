---
title: "Look at checks before quiet moves"
date: 2026-12-29
lastmod: 2026-12-29
draft: false
tags: ["chess", "learning"]
summary: "I had the right queen move, one move too early. Giving a check first would have started a winning attack."
status: "seeding"
type: "note"
---

A *quiet* move is one that isn't a check or a capture. In this game I played a quiet queen move when a bishop sacrifice, with check, was winning. My next move then lost the game.

## The move I missed

I was Black, and about a pawn ahead. White had just played **11. Bxg5**, attacking my knight on f6 with my queen behind it.

<figure style="margin: 1.5rem auto; max-width: 400px;">
<img src="../../img/chess/checks-first-sacrifice.svg" alt="Chess position after 11.Bxg5, seen from Black's side. Black's bishop on c5 can capture the pawn on f2 with check to White's king on e1. Black's queen on d8 can move to d4. Black's rook is on h2 and Black's other bishop is on g2." style="display: block; width: 100%; height: auto;">
<figcaption><small>My 11th move. Green: the bishop sacrifice I missed. Blue: the queen move I played.</small></figcaption>
</figure>

I played **11... Qd4**. Looking back, I felt I should have sacrificed my bishop to pull the king out and stop it castling. The engine agreed: **11... Bxf2+** was the best move.

If the king takes the bishop, **12. Kxf2 Qd4+** is the same queen move, but now it's a check. White has to deal with it straight away. In the game, White had time for **12. Be3**, which blocked my attack.

## Why the king is in trouble

One line shows the danger. If the king steps to e2, I can give up the other bishop too:

<figure style="margin: 1.5rem auto; max-width: 400px;">
<img src="../../img/chess/checks-first-mate.svg" alt="Chess position from a line that was not played, seen from Black's side. White's king is on e2. Black's bishop on g2 can give check on f3, and Black's queen on d4 can then give checkmate on f2, supported by the rook on h2." style="display: block; width: 100%; height: auto;">
<figcaption><small>Not played in the game. Green: 13... Bf3+. Red: the mate that follows on f2.</small></figcaption>
</figure>

**13... Bf3+ 14. Kxf3 Qf2#** is checkmate. White has better defences than this, but they were all losing.

## What the engine showed

| Black's move | Stockfish, in pawns for White |
|---|---|
| 11... Bxf2+ (missed) | about -7.5 |
| 11... Qd4 (played) | about +0.9 |
| 12... Qd6 (missed) | about +1 |
| 12... Qg4 (played) | about +7 |

The second mistake decided the game. After **12... Qg4 13. Qxg4 Nxg4**, White can take my bishop on c5 for free. **12... Qd6** would have kept it protected.

## The sacrifice is not always right

The same idea, Bxf2+, was good on move 9, bad on move 10 and winning on move 11. Small changes around it decided whether it worked. A check is worth looking at first, not always worth playing.

I also thought I should have castled on move 5. That was the better move, but it made a small difference. I was ahead again a few moves later.

## Next time

1. Before a quiet move, list every check and capture, even the ones that look silly.
2. If I like a move, ask: *can I play it with check instead?*
3. Before offering a queen trade, ask: *what is left unprotected when the queens are gone?*

It happened in [[When a file opens near the king, bring the other rook]] too: the winning move was on the board, and I played something else first.
