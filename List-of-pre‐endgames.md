### Guaranteed vs likely wins

Showing the need to solve the PEG on the bot side:


`7CHiTLiNS/3GIP1E7/2PURE1R7/QUITE2V1L5/U3DUNITIC4/O6D1N5/I8TO4/N5JIBED4/3MAYA2REV1Z1/2OOGAMIES1ETA1/3LEKS4GOX1/FARAD6AE2/I11AW1/N12Y1/O12N1 EEFIORS/ 340/417 0 lex NWL20;`


```
   A B C D E F G H I J K L M N O                     BestBot           417
   ------------------------------    ->        HappyWanderer  EEFIORS  340
 1|=     '       C H i T L i N S |
 2|  -   G I P   E   "       -   |   Bag + unseen: (9)
 3|    P U R E ' R '       -     |
 4|Q U I T E     V   L   -     ' |   A B E H L O R T W 
 5|U       D U N I T I C         |
 6|O "       "   D   N       "   |
 7|I   '       '   ' T O   '     |
 8|N     '     J I B E D '     = |
 9|    ' M A Y A   ' R E V ' Z   |
10|  " O O G A M I E S   E T A   |   Turn 19:
11|      L E K S       - G O X   |   BestBot played N9 ZAX for 37 pts from a ra
12|F A R A D     '       A E   ' |   ck of AABEHXZ
13|I   -       '   '       A W   |
14|N -       "       "       Y   |
15|O     '       =       '   N = |
   ------------------------------
```


A play like 15M O(N) should win 2/72 times (LT or AT are in the bag, in those orders)
A play like 6H (D)O(N) wins 1/72 times (AT in the bag)

**Important note**: These plays only win with the given bag eventualities if the other side is assumed to be playing to the best of its ability to win. In other words, these are not guaranteed wins.

Our pre-endgame solver should maybe have a mode select: guaranteed wins only, or possible wins. For simplicity, possible wins should be marked possible if both sides play their best and the win occurs. If opponent is playing suboptimally, it becomes too difficult to determine what a possible win is.

### Need to look deeper

`15/11WORT/2F3S3GIB2/2L3PATOOTIE1/2U3ENEMA3E/1ABSEILED5N/6L7S/3GEOID6U/3U2N7I/3A2G7T/1JANKY4DOXIE/3O1aIRDROP3/10NAVVY/4REFILMs3E/5HET6Z AANOQSW/ 360/330 0 lex NWL23;`

```
   A B C D E F G H I J K L M N O                     Michael           330
   ------------------------------    ->                 Josh  AANOQSW  360
 1|=     '       =       '     = |
 2|  -       "       "   W O R T |   Bag + unseen: (10)
 3|    F       S   '   G I B     |
 4|'   L -     P A T O O T I E ' |   A C C E H I R R T U 
 5|    U   -   E N E M A       E |
 6|  A B S E I L E D "       " N |
 7|    '       L   '       '   S |
 8|=     G E O I D       '     U |
 9|    ' U     N   '       '   I |
10|  "   A   " G     "       " T |   Turn 17:
11|  J A N K Y         D O X I E |   Michael played 2L WORT for 25 pts from a r
12|'     O   a I R D R O P     ' |   ack of ORTW
13|    -       '   '   N A V V Y |
14|  -     R E F I L M s     - E |
15|=     '   H E T       '     Z |
   ------------------------------
```

if we solve the peg to endgame plies 6, it shows CCR as a winning draw for A(J)OWAN for example. But you have to look deeper to see that it actually loses.