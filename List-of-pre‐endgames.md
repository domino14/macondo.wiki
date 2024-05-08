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

### Another non-bag emptier

`1T13/1W3Q9/VERB1U9/1E1OPIUM5C1/1LAWIN1I5O1/1Y3A1E5R1/7V4NO1/NOTArIZE1C2UN1/6ODAH2LA1/3TAHA2I2LED/2JUT4R2A1O/3G5P4D/3R3BrIEFING/3I5L4E/3K2DESYNES1M AEFGSTX/EEIORST 370/341 0 lex CSW19;`

```

   A B C D E F G H I J K L M N O                       Nigel           341
   ------------------------------    ->                Eldar  AEFGSTX  370
 1|= T   '       =       '     = |
 2|  W       Q       "       -   |   Bag + unseen: (9)
 3|V E R B   U '   '       -     |
 4|' E   O P I U M       -   C ' |   E E I O O R R S T
 5|  L A W I N   I     -     O   |
 6|  Y       A   E   "       R   |
 7|    '       ' V '       N O   |
 8|N O T A r I Z E   C   ' U N = |
 9|    '       O D A H     L A   |
10|  "   T A H A     I     L E D |   Turn 17:
11|    J U T         R -   A   O |   Nigel played 11C J.T for 24 pts from a rac
12|'     G       '   P   -     D |   k of EIJORTT
13|    - R     ' B r I E F I N G |
14|  -   I   "       L       - E |
15|=     K     D E S Y N E S   M |
   ------------------------------
```

XI 10I, AXE 6F and EX 6H win 70/72. The best bag-emptying moves only win 68/72. (They all block bingos at the left but allow TOREROS if EI is in the bag

The X moves only lose if IE are in the bag, in that order. This is because we would draw the I and we can't outrun TOREROS. If we instead draw the E, we have FA(N)TEEGS.

### Yet another complex non-bag emptier

`1AURICLE7/3U11/3R11/3A11/3LINGERED4/3I2R2MAVEN1/3S2UT6I/WIPER1BOO5N/7MY5G/7C5ZA/7O6T/3NOYADE2Q1Te/4FAX1FAJITAS/2DITHERS4V1/OPED6WHISK ?ABILOT/EEEEGNU 363/429 0 lex NWL18;`


```
   A B C D E F G H I J K L M N O     ->          JoshuaSokol  ?ABILOT  363
   ------------------------------              JacksonSmylie           429
 1|= A U R I C L E       '     = |
 2|  -   U   "       "       -   |   Bag + unseen: (11)
 3|    - R     '   '       -     |
 4|'     A       '       -     ' |   E E E E G L N N O O U 
 5|      L I N G E R E D         |
 6|  "   I   " R     M A V E N   |
 7|    ' S     U T '       '   I |
 8|W I P E R   B O O     '     N |
 9|    '       ' M Y       '   G |
10|  "       "   C   "       Z A |   Turn 18:
11|        -     O     -       T |   JacksonSmylie played 15A OPED for 35 pts f
12|'     N O Y A D E     Q   T e |   rom a rack of DEELNOP
13|    -   F A X   F A J I T A S |
14|  - D I T H E R S "       V   |
15|O P E D       =     W H I S K |
   ------------------------------
```

`13A BIO` here shows up as winning 0% of games. Even if we're just counting sure wins, this seems wrong. For example if we draw EGN, with a rack of AEGLNT? we have bingos in several spots that cannot be outrun by anything.

If we turn off pass generation it gives us different results that may be more correct. We have to see what is happening here with passes and debug that.

### A simpler non-bag emptier, but the answer is wrong

`12BEN/9JUDOS1/11R1TE/7BRAVI2X/6QI3L2U/5P1OKA1L2L/5O1TOME3T/5U1AA1N1ORe/5R4G1FID/5I4R2Z1/3HIE4A1VAU/3IDS1P1FINO2/2TEE2OY1L1W2/2Y1MaRTENS4/GAGE3EW6 ACDINST/ACEEHIO 345/357 0 lex CSW21;`

```
   A B C D E F G H I J K L M N O                   alexkstan           357
   ------------------------------    ->               KongCH  ACDINST  345
 1|=     '       =       ' B E N |
 2|  -       "       J U D O S   |   Bag + unseen: (9)
 3|    -       '   '     R - T E |
 4|'     -       B R A V I     X |   A C E E E H I N O 
 5|        -   Q I     - L     U |
 6|  "       P   O K A   L   " L |
 7|    '     O ' T O M E   '   T |
 8|=     '   U   A A   N ' O R e |
 9|    '     R '   '   G   F I D |
10|  "       I       " R     Z   |   Turn 25:
11|      H I E         A   V A U |   alexkstan played 11M .AU for 19 pts from a
12|'     I D S   P   F I N O   ' |    rack of ACEHIOU
13|    T E E   ' O Y   L   W     |
14|  - Y   M a R T E N S     -   |
15|G A G E       E W     '     = |
   ------------------------------
```

(U)NICA is correctly spotted as the "best" play here by win% (counting ties as half wins). However, the excellent 11D (HIE)D is very incorrectly classified as a 0% win. It _should_ have the following stats:

```
W-L-T: 27-42-3
Guaranteed Wins: 'H+A H+C H+E H+I H+N H+O O+A O+C O+E O+H O+I O+N E+C N+A N+C N+E N+H N+I N+O'
Guaranteed Ties: 'E+H'
Possible Losses: 'A+E A+O A+I A+N A+C A+H E+A E+E E+I E+N E+O I+C I+E I+H I+A I+N I+O C+E C+H C+I C+N C+O C+A'
```

In reality HIED might be even better because sometimes the opponent has to block column 1 or column 3 and might need to guess.