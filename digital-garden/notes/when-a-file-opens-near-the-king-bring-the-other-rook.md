---
title: "When a file opens near the king, bring the other rook"
date: 2026-12-29
lastmod: 2026-12-29
draft: false
tags: ["chess", "learning"]
summary: "We both had a sleeping rook and the same open file. My opponent missed the rook move twice, I missed it once, and then it won me the game."
status: "seeding"
type: "note"
---

A file is a column of the board. It is *open* when no pawns are left on it, which makes it a road for rooks. In this game the g-file opened in front of my king, and I thought the game turned when my opponent didn't bring his rook over in time. The engine agreed, but it also showed that I had missed the same idea.

## The rook that stayed home

I was Black, and I was losing badly. White had already brought one rook to the g-file, and I had traded it off. His other rook was still on a1.

<figure style="margin: 1.5rem auto; max-width: 400px;">
<img src="../../img/chess/open-file-missed-rook.svg" alt="Chess position before White's 15th move, seen from Black's side. White's unused rook on a1 can move to g1, where it would attack Black's queen on g8 along the open g-file. Black's king is on h8 and White's queen is on h6." style="display: block; width: 100%; height: auto;">
<figcaption><small>Before White's 15th move. Green: the rook move he missed. Red: the attack on my queen.</small></figcaption>
</figure>

**15. Rg1** would have attacked my queen. My best reply was to give her up for the rook. Instead he played **15. Qf6+**, I blocked with **15... Qg7**, and the game was about equal.

## Then I missed it too

After **16. Qh4**, the move **16... Rg8** was winning for me. I took a bishop with **16... Bxc4** instead, which gave him another chance to play Rg1. He took back with **17. dxc4**, and this time I found **17... Rg8**.

<figure style="margin: 1.5rem auto; max-width: 400px;">
<img src="../../img/chess/open-file-mate-threat.svg" alt="Chess position after 17...Rg8, seen from Black's side. Black's rook on g8 stands behind the queen on g7, and the queen threatens checkmate on g2 next to White's king on h1. White's rook is still on a1." style="display: block; width: 100%; height: auto;">
<figcaption><small>After 17... Rg8. Green: my rook joins in. Red: the threat of mate on g2.</small></figcaption>
</figure>

He missed the threat with **18. Qe7**, and **18... Qg2#** was checkmate. The rook made it work: it protected the queen, so the king couldn't take her. White's other rook never left a1.

## What the engine showed

| Move played | Better move | Stockfish, in pawns for White |
|---|---|---|
| 15. Qf6+ | 15. Rg1 | from about +6.5 to -0.3 |
| 16... Bxc4 | 16... Rg8 | from about -7.5 to 0 |
| 17. dxc4 | 17. Rg1 | from about 0 to -7.5 |

On moves 15, 16 and 17, one of us had a better rook move and didn't play it.

## What this does not prove

I didn't outplay him from the start. I was about 6 pawns behind before move 15, and I needed his mistakes to get back in.

A rook on an open file isn't always the best move either. It worked here because the file led to the king or the queen.

## Next time

1. When a file opens near either king, ask: *who can put a rook on it first?*
2. If one rook gets traded, ask: *where is my other rook?*
3. Before taking a piece, check whether a rook move is stronger.

It is a similar lesson to [[A pin works best when you attack the pinned piece again]]: the first piece makes the opening, and the second one makes it count.
