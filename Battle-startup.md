### How RNG is generated during fights

`$BE`: offset in the RNG table `0xC0fd00 - 0xC0fdff` 

Three random number generator functions:

1. Random number [0..1]: `C2/4B53`
2. Random number [0..255]: `C2/4B5A`
3. Random number [0..A-1]: `C2/4B65`

Each function increments `$BE` by 1 and looks at the RNG table with offset `$BE`.

### Content of the init battle function (`C2/23ED`) which involved RNG

TODO: Read this http://www14.brinkster.com/assassin17/guides/00BE-results.txt !!!

* initialise `$BE` as frame counter (`$021E`) * 4 (4, 8,...,240)
* load battle formation (`C2/30E8`): adds [0..3] to battle formation (`$11E0`), incrementing `$BE` by 1
* get a random number for each entity for periodic damage/healing, incrementing `$BE` by 10
* load enemy properties (`C2/2EE1` -> `C2/2C30`), save each monster's vigor to [56..63]. Increments `$BE` by the number of monsters
* determine front/back/side/pincer
* determine if preemptive (`C2/2E93` - `C2/2E99`: fonction pointers)
  * if front attack, preemptive if [0..255] < 0x20 (0x40 for Gale Hairpin)
  * if side attack, preemptive if [0..255] < 0x38 (0x70 for Gale Hairpin)
* load ATBs (`C2/2575`). For each entity, assign a specific incrementor (unique element in 0, 8, .., 72; see `C2/522A`).
  * If front attack, set top byte of ATB = [0 .. Speed(`$3B19,Y`)-1] + Speed + specific_incrementor + (10 - number of valid entities) * 16. Top byte of ATB is set to 255 if overflowed.
  * If back or pincer, set top byte ATB of characters to specific_incrementor + 1
  * If preemptive or side attack, set top byte ATB of monsters to 2


***

### Specific incrementor for ATB stratup, to be deciphered

```
Randomly picks a bit set in A

C2/522A: 5A           PHY
C2/522B: 08           PHP 
C2/522C: C2 20        REP #$20       (Set 16-bit Accumulator)
C2/522E: 85 EE        STA $EE
C2/5230: 20 0E 52     JSR $520E      (X = number of bits set in A)
C2/5233: 8A           TXA 
C2/5234: F0 0E        BEQ $5244      (Exit if no bits set)
C2/5236: 20 65 4B     JSR $4B65      (random: 0 to A - 1)
C2/5239: AA           TAX 
C2/523A: 38           SEC 
C2/523B: 7B           TDC 
C2/523C: 2A           ROL 
C2/523D: 24 EE        BIT $EE
C2/523F: F0 FB        BEQ $523C
C2/5241: CA           DEX 
C2/5242: 10 F8        BPL $523C
C2/5244: 28           PLP 
C2/5245: 7A           PLY 
C2/5246: 60           RTS 
```