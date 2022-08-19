Here are some endgames that Quackle does not solve properly that Macondo does (often much more slowly, however):

https://woogles.io/game/RSwBsyCj?turn=23

(Curiously, Quackle does not solve it even after I give it the first two moves).

### For testing purposes

Francis at Ortograf has some cool endgames. This one requires 25 ply to solve (Macondo lucks out and can also solve it in 24). Luckily the tree is very narrow otherwise we would not be able to do this:

#### 25-ply endgame

```
load cgp 14C/13QI/12FIE/10VEE1R/9KIT2G/8CIG1IDE/8UTA2AS/7ST1SYPh1/6JA5A1/5WOLD2BOBA/3PLOT1R1NU1EX/Y1VEIN1NOR1mOA1/UT1AT1N1L2FEH1/GUR2WIRER5/SNEEZED8 ADENOOO/AHIILMM 353/236 0 lex CSW19;

endgame 25
```

```
Best sequence has a spread difference of -116
Best sequence:
1) (Pass)
2)  9M H.
3) (Pass)
4)  9M ..M
5) (Pass)
6) 12L ...I
7) (Pass)
8) 13L ...M
9) (Pass)
10)  O9 .....A
11) (Pass)
12)  O9 ......L
13) 15N A.
14) (Pass)
15) 15M D..
16) (Pass)
17) 15L O...
18) (Pass)
19) 15K N....
20) (Pass)
21) 15J E.....
22) (Pass)
23) 13I .O
24) (Pass)
25) 13G .O..
```

#### 0-pt play

This one requires the first move to be a zero-pt play.

```
load cgp IBADAT1B7/2CAFE1OD1TRANQ/2TUT2RENIED2/3REV2YOMIM2/4RAFT1NISI2/5COR2N1x2/6LA1AGEE2/6LIAISED2/5POKY2W3/4JOWS7/V2LUZ9/ORPIN10/L1OE11/TUX12/I14 EEEEGH?/AGHNOSU 308/265 0 lex CSW19;

endgame 12
```

```
Best sequence has a spread difference of -42
Best sequence:
1)  6M .u
2)  6F ...N
3)  N1 E.
4)  O2 .UAG
5) (Pass)
6)  6E S....
7) (Pass)
8)  A1 .O
9) (Pass)
10) (Pass)
```

Note that Macondo can solve both these endgames very fast (within 3-6 seconds on my home computer) because the tree of options is very small.
