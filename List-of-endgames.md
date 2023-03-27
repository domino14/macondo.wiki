Here are some endgames that Quackle does not solve properly that Macondo does (often much more slowly, however):

https://woogles.io/game/RSwBsyCj?turn=23

(Curiously, Quackle does not solve it even after I give it the first two moves).

### For testing purposes

Francis at Ortograf has some cool endgames. This one requires 25 ply to solve (Macondo lucks out and can also solve it in 24). Luckily the tree is very narrow otherwise we would not be able to do this:

#### 25-ply endgame

```
load cgp 14C/13QI/12FIE/10VEE1R/9KIT2G/8CIG1IDE/8UTA2AS/7ST1SYPh1/6JA5A1/5WOLD2BOBA/3PLOT1R1NU1EX/Y1VEIN1NOR1mOA1/UT1AT1N1L2FEH1/GUR2WIRER5/SNEEZED8 ADENOOO/AHIILMM 353/236 0 lex CSW19;
```

```
   A B C D E F G H I J K L M N O     ->              player1  ADENOOO  353
   ------------------------------                    player2           236
 1|=     '       =       '     C |
 2|  -       "       "       Q I |   Bag + unseen: (7)
 3|    -       '   '       F I E |
 4|'     -       '     V E E   R |   A H I I L M M 
 5|        -         K I T     G |
 6|  "       "     C I G   I D E |
 7|    '       '   U T A   ' A S |
 8|=     '       S T   S Y P h = |
 9|    '       J A '       ' A   |
10|  "       W O L D "   B O B A |   Turn 0:
11|      P L O T   R   N U   E X |
12|Y   V E I N   N O R   m O A ' |
13|U T - A T   N   L     F E H   |
14|G U R     W I R E R       -   |
15|S N E E Z E D =       '     = |
   ------------------------------
```

```
endgame -plies 25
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
```

```

   A B C D E F G H I J K L M N O     ->              player1  EEEEGH?  308
   ------------------------------                    player2           265
 1|I B A D A T   B       '     = |
 2|  - C A F E   O D " T R A N Q |   Bag + unseen: (7)
 3|    T U T   ' R E N I E D     |
 4|'     R E V   ' Y O M I M   ' |   A G H N O S U 
 5|        R A F T   N I S I     |
 6|  "       C O R   " N   x "   |
 7|    '       L A ' A G E E     |
 8|=     '     L I A I S E D   = |
 9|    '     P O K Y     W '     |
10|  "     J O W S   "       "   |   Turn 0:
11|V     L U Z         -         |
12|O R P I N     '       -     ' |
13|L   O E     '   '       -     |
14|T U X     "       "       -   |
15|I     '       =       '     = |
   ------------------------------
```

```
endgame -plies 12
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

#### Another 0-pt play

```
macondo> load cgp 14B/2V1J8LI/2U1OM6TAN/2GOWANS3RIDE/2HIERATIC1ELL1/4DE1O1E1I1E1/7L1TOFFS1/2ZABAIONES1I2/2AM3N2T1R2/2PUDU1S2R4/9TAU3/4QADI1OK4/5XENOGAmY2/4VEE8/6PHT6 CGNOWY?/EEIRR 368/395 0 lex NWL20;

   A B C D E F G H I J K L M N O     ->              player1  ?CGNOWY  368
   ------------------------------                    player2           395
 1|=     '       =       '     B |
 2|  - V   J "       "       L I |   Bag + unseen: (5)
 3|    U   O M '   '       T A N |
 4|'   G O W A N S       R I D E |   E E I R R 
 5|    H I E R A T I C - E L L   |
 6|  "     D E   O   E   I   E   |
 7|    '       ' L ' T O F F S   |
 8|=   Z A B A I O N E S ' I   = |
 9|    A M     ' N '   T   R     |
10|  " P U D U   S   " R     "   |   Turn 0:
11|        -         T A U       |
12|'     - Q A D I   O K -     ' |
13|    -     X E N O G A m Y     |
14|  -     V E E     "       -   |
15|=     '     P H T     '     = |
   ------------------------------
```

```
> endgame -plies 11
```

```
Best sequence has a spread difference of 29
Best sequence:
1)  3B N.
2)  2A RE.
3)  9B G..
4)  9B ...E
5) L13 .y
6) I13 .R.
7) 15L COWY
```




### Tough endgames

#### Nigel vs Eldar 2019 Worlds

This one takes over a day to solve as of 3/26/23. This is a good candidate for speeding up.

```
macondo> load cgp 4EXODE6/1DOFF1KERATIN1U/1OHO8YEN/1POOJA1B3MEWS/5SQUINTY2A/4RHINO1e3V/2B4C2R3E/GOAT1D1E2ZIN1d/1URACILS2E4/1PIG1S4T4/2L2R4T4/2L2A1GENII3/2A2T1L7/5E1A7/5D1M7 AEEIRUW/V 410/409 0 lex CSW19;

   A B C D E F G H I J K L M N O     ->              player1  AEEIRUW  410
   ------------------------------                    player2           409
 1|=     ' E X O D E     '     = |
 2|  D O F F " K E R A T I N - U |   Bag + unseen: (1)
 3|  O H O     '   '       Y E N |
 4|' P O O J A   B       M E W S |   V 
 5|        - S Q U I N T Y     A |
 6|  "     R H I N O " e     " V |
 7|    B       ' C '   R   '   E |
 8|G O A T   D   E     Z I N   d |
 9|  U R A C I L S '   E   '     |
10|  P I G   S       " T     "   |   Turn 0:
11|    L   - R         T         |
12|'   L -   A   G E N I I     ' |
13|    A     T ' L '       -     |
14|  -       E   A   "       -   |
15|=     '   D   M       '     = |
   ------------------------------

macondo> endgame -plies 12
plies 12, maxtime 0, maxnodes 0

   A B C D E F G H I J K L M N O     ->              player1  AEEIRUW  410
   ------------------------------                    player2           409
 1|=     ' E X O D E     '     = |
 2|  D O F F " K E R A T I N - U |   Bag + unseen: (1)
 3|  O H O     '   '       Y E N |
 4|' P O O J A   B       M E W S |   V 
 5|        - S Q U I N T Y     A |
 6|  "     R H I N O " e     " V |
 7|    B       ' C '   R   '   E |
 8|G O A T   D   E     Z I N   d |
 9|  U R A C I L S '   E   '     |
10|  P I G   S       " T     "   |   Turn 0:
11|    L   - R         T         |
12|'   L -   A   G E N I I     ' |
13|    A     T ' L '       -     |
14|  -       E   A   "       -   |
15|=     '   D   M       '     = |
   ------------------------------
```

```jsonl
{"level":"info","initialHashKey":386337752410212050,"time":"2023-03-24T23:18:25-04:00","message":"starting-zobrist-key"}
{"level":"info","time":"2023-03-24T23:18:25-04:00","message":"-- Spread swing estimate found after 1 plies: 33.000000"}
{"level":"info","time":"2023-03-24T23:18:25-04:00","message":" 1) 15A WEIRE."}
{"level":"info","time":"2023-03-24T23:18:25-04:00","message":"-- Spread swing estimate found after 2 plies: 33.000000"}
{"level":"info","time":"2023-03-24T23:18:25-04:00","message":" 1) 15A WEIRE."}
{"level":"info","time":"2023-03-24T23:18:25-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-24T23:18:28-04:00","message":"-- Spread swing estimate found after 3 plies: 52.000000"}
{"level":"info","time":"2023-03-24T23:18:28-04:00","message":" 1) 15B AIRE."}
{"level":"info","time":"2023-03-24T23:18:28-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-24T23:18:28-04:00","message":" 3) A14 EW"}
{"level":"info","time":"2023-03-24T23:18:31-04:00","message":"-- Spread swing estimate found after 4 plies: 52.000000"}
{"level":"info","time":"2023-03-24T23:18:31-04:00","message":" 1) 15B AIRE."}
{"level":"info","time":"2023-03-24T23:18:31-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-24T23:18:31-04:00","message":" 3) A14 EW"}
{"level":"info","time":"2023-03-24T23:18:31-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-24T23:20:40-04:00","message":"-- Spread swing estimate found after 5 plies: 64.000000"}
{"level":"info","time":"2023-03-24T23:20:40-04:00","message":" 1) 11E U."}
{"level":"info","time":"2023-03-24T23:20:40-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-24T23:20:40-04:00","message":" 3) 15B AIRE."}
{"level":"info","time":"2023-03-24T23:20:40-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-24T23:20:40-04:00","message":" 5) A14 EW"}
{"level":"info","time":"2023-03-24T23:23:17-04:00","message":"-- Spread swing estimate found after 6 plies: 64.000000"}
{"level":"info","time":"2023-03-24T23:23:17-04:00","message":" 1) 11E U."}
{"level":"info","time":"2023-03-24T23:23:17-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-24T23:23:17-04:00","message":" 3) 15B AIRE."}
{"level":"info","time":"2023-03-24T23:23:17-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-24T23:23:17-04:00","message":" 5) A14 EW"}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":"-- Spread swing estimate found after 7 plies: 70.000000"}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 1) 15E E."}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 3) D14 UR"}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 5) 15B AI..."}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 6) (Pass)"}
{"level":"info","time":"2023-03-24T23:57:48-04:00","message":" 7) A14 EW"}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":"-- Spread swing estimate found after 8 plies: 70.000000"}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 1) 15E E."}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 3) D14 UR"}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 5) 15B AI..."}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 6) (Pass)"}
{"level":"info","time":"2023-03-25T00:37:27-04:00","message":" 7) A14 EW"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":"-- Spread swing estimate found after 9 plies: 72.000000"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 1) 11J I."}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 3) 15F .U."}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 5) 11B A."}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 6) (Pass)"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 7)  3F RE"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 8) (Pass)"}
{"level":"info","time":"2023-03-25T04:30:10-04:00","message":" 9) 10I EW."}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":"-- Spread swing estimate found after 10 plies: 72.000000"}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 1) 11J I."}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 3) 15F .U."}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 5) 11B A."}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 6) (Pass)"}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 7)  3F RE"}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 8) (Pass)"}
{"level":"info","time":"2023-03-25T08:44:07-04:00","message":" 9) 10I EW."}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":"-- Spread swing estimate found after 11 plies: 72.000000"}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 1) 11J I."}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 3) 15F .U."}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 5) 11B A."}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 6) (Pass)"}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 7)  3F RE"}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 8) (Pass)"}
{"level":"info","time":"2023-03-25T20:21:24-04:00","message":" 9) 10I EW."}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":"-- Spread swing estimate found after 12 plies: 72.000000"}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 1) 11J I."}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 2) (Pass)"}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 3) 15F .U."}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 4) (Pass)"}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 5) 11B A."}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 6) (Pass)"}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 7)  3F RE"}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 8) (Pass)"}
{"level":"info","time":"2023-03-26T08:24:47-04:00","message":" 9) 10I EW."}
{"level":"info","time-elapsed-sec":119182.060219869,"passprune-plays":3424041804,"time":"2023-03-26T08:24:47-04:00","message":"solve-returning"}
```

```
Best sequence has a spread difference of 72
Best sequence:
1) 11J I.
2) (Pass)
3) 15F .U.
4) (Pass)
5) 11B A.
6) (Pass)
7)  3F RE
8) (Pass)
9) 10I EW.
```