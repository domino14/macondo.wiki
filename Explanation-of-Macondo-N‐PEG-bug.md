Macondo has a bug for pre-endgames where the pre-endgame has N tiles in the bag, and the pre-endgame play does not empty the bag.

The following CSW21 position elucidates the situation:

```
   A B C D E F G H I J K L M N O     ->              player1  ACDINST  345
   ------------------------------                    player2           357
 1|=     '       =       ' B E N |
 2|  -       "       J U D O S   |   Bag + unseen: (9)
 3|    -       '   '     R - T E |
 4|'     -       B R A V I     X |   A C E E E H I N O 
 5|        -   Q I     - L     U |
 6|  "       P   O K A   L   " L |
 7|    '     O ' T O M E   '   T |
 8|=     '   U   A A   N ' O R e |
 9|    '     R '   '   G   F I D |
10|  "       I       " R     Z   |   Turn 0:
11|      H I E         A   V A U |
12|'     I D S   P   F I N O   ' |
13|    T E E   ' O Y   L   W     |
14|  - Y   M a R T E N S     -   |
15|G A G E       E W     '     = |
   ------------------------------
```

CGP: ``` load cgp 12BEN/9JUDOS1/11R1TE/7BRAVI2X/6QI3L2U/5P1OKA1L2L/5O1TOME3T/5U1AA1N1ORe/5R4G1FID/5I4R2Z1/3HIE4A1VAU/3IDS1P1FINO2/2TEE2OY1L1W2/2Y1MaRTENS4/GAGE3EW6 ACDINST/ 345/357 0 lex CSW21;```

We wish to analyze the play 11C (HIE)D. Macondo plays this for us, then tries every possible play for our opponent, for every permutation of tiles that they could hold. Then, when it's our turn again, it solves all possible endgames, and then tallies the results. This part seemingly works fine.

### A specific situation: H and A are in the bag, in that order

The problem occurs when we consider that the opponent might pass, instead of making a tile play. Let's look at this situation:

```
   A B C D E F G H I J K L M N O                     player1           353
   ------------------------------    ->              player2  CEEEINO  357
 1|=     '       =       ' B E N |
 2|  -       "       J U D O S   |   Bag + unseen: (8)
 3|    -       '   '     R - T E |
 4|'     -       B R A V I     X |   A A C H I N S T 
 5|        -   Q I     - L     U |
 6|  "       P   O K A   L   " L |
 7|    '     O ' T O M E   '   T |
 8|=     '   U   A A   N ' O R e |
 9|    '     R '   '   G   F I D |
10|  "       I       " R     Z   |   Turn 1:
11|      H I E D       A   V A U |   player1 played 11D ...D for 8 pts from a r
12|'     I D S   P   F I N O   ' |   ack of ACDINST
13|    T E E   ' O Y   L   W     |
14|  - Y   M a R T E N S     -   |
15|G A G E       E W     '     = |
   ------------------------------
```

The opponent is on turn with the rack CEEEINO. **This situation corresponds to the tiles H and A being in the bag, in that order**, after player1 plays (HIE)D. 

If player2 passes, then Macondo tries all possible plays for player1, starting with a pass -- the reason we start with a pass is an optimization to quickly end the game and see who wins. In this case (if player2 passes and then player1 passes, and we end the game after two passes), it's easy to see that player2 would win the game -- they would have 357 - 9 = 348 pts, and player1 would have 353 - 12 = 341 pts if they draw the H (remember, we are considering H, and A in the bag, in that order, so they drew the H).

### The bug

The bug lies in some logic that assumes that because player2 wins the game in one situation where they pass, and player1 passes back, that player1 cannot control their destiny and thus this should be marked as a potential loss for player1. But this is clearly wrong, because we should assume, since we're solving for player1, that player1 should always make their winningest possible play. Our pre-endgame engine gives results assuming that the player we are solving for is always playing optimally.

### Potential fix

Macondo's pre-endgame engine is currently designed to show only _sure_ wins and ties for the solving player, as opposed to playing out the pre-endgame for both sides and assuming both sides will play optimally. This second approach in many cases might be more desirable, and it's an option I'll consider adding in the future. But the first approach has a bug in its implementation as shown above.

I believe the solution here is to play out the pre-endgame for the side-to-solve in this situation. Let's look again at the situation above:

```
   A B C D E F G H I J K L M N O     ->              player1  ACHINST  353
   ------------------------------                    player2           357
 1|=     '       =       ' B E N |
 2|  -       "       J U D O S   |   Bag + unseen: (8)
 3|    -       '   '     R - T E |
 4|'     -       B R A V I     X |   A C E E E I N O 
 5|        -   Q I     - L     U |
 6|  "       P   O K A   L   " L |
 7|    '     O ' T O M E   '   T |
 8|=     '   U   A A   N ' O R e |
 9|    '     R '   '   G   F I D |
10|  "       I       " R     Z   |   Turn 2:
11|      H I E D       A   V A U |   player2 passed, holding a rack of CEEEINO
12|'     I D S   P   F I N O   ' |
13|    T E E   ' O Y   L   W     |
14|  - Y   M a R T E N S     -   |
15|G A G E       E W     '     = |
```

We played (HIE)D and then the opponent passed. The bag had H and A, in that order. 

Now, we have a very clear win if we play our best pre-endgame play of A8 SCATHIN(G) here. We've now already considered all potential responses to (HIE)D, including pass, so we should label the (H, A) in the bag situation as a win for (HIE)D.

#### A gotcha?

##### Gotcha 1

Assume that A8 SCATHIN(G) didn't actually win for all 8 possible draws (I don't know, maybe the opponent has some crazy bingo, just assume it doesn't win). Let's guess it wins if the bag has CEEEINO, but loses if the A is in the bag. In this situation, if we as player 1 make our winningest play, we actually end up losing the game, so this should mark (HIE)D as a loss if (H, A) are in the bag:

- Us: (HIE)D
- Them: pass
- Us: SCATHIN(G), draw the A, they win

So we need to make sure we check the draws when we solve the pre-endgame on our side.

##### Gotcha 2

An even trickier potential situation. Assume that when we solve the 1-in-the-bag pre-endgame for our side, holding the rack of ACHINST, that we find three moves that are all "tied for first":

- Move 1 has a W-L-T record of 6-1-1  = 6.5 pts
- Move 2 has a W-L-T record of 6-1-1  = 6.5 pts
- Move 3 has a W-L-T record of 5-0-3  = 6.5 pts

All other moves have fewer "points". In this case, if the first two moves win if the A is in the bag, but the third move ties if the A is in the bag, then we can't assume that (HIE)D would be a win for us if we made our best pre-endgame play after our opponent passed. We have to assume that we could pick move 3, since they're all tied in points, and that therefore (HIE)D should be counted as a guaranteed tie, at best.

Note _also_ that if we counted a tie as, for example, 1/3 of a win instead of 1/2 a win, then the moves would have this many points: (6.33, 6.33, 6). So in this case, then we would only choose between moves 1 and 2, and therefore would have a guaranteed win with (HIE)D since we would pick one of those two. So this is all tricky and depends on what exactly a tie means in relation to a win. Since tournaments tend to count a tie as half a win, we can adopt that convention, but in the larger picture, it goes to show it is kind of hard to define what it means to perfectly solve a pre-endgame. And this is before we even talk about solving the pre-endgame on _both_ sides, which we want to do eventually (it would probably be a separate mode). It would be more computationally intensive

### How to fix

Rewrite the peg algorithm's recursive solve function to allow for this. It shouldn't be a great amount of work since the whole thing is recursive in nature.