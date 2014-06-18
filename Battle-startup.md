`$BE`: RNG index

Three random number generator functions:

1. Random number [0..1]: `C2/4B53`
2. Random number [0..255]: `C2/4B5A`
3. Random number [0..A-1]: `C2/4B65`

Init battle function (`C2/23ED`):

* set frame counter (`$021E`) * 4 (4, 8,...,240) to `$BE`
* load battle formation (`C2/30E8`): adds [0..3] to battle formation (`$11E0`), incrementing `$BE` by 1
* get a random number for each entity for periodic damage/healing, incrementing `$BE` by 10
* load enemy properties (`C2/2EE1` -> `C2/2C30`), save each monster's vigor to [56..63]. Increments `$BE` by the number of monsters
* determine front/back/side/pincer
* determine if preemptive (`C2/2E93` - `C2/2E99`: fonction pointers)
  * if front attack, preemptive if [0..255] < 0x20 (0x40 for Gale Hairpin)
  * if side attack, preemptive if [0..255] < 0x38 (0x70 for Gale Hairpin)
* load ATBs (`C2/2575`). For each entity, assign a specific incrementor (unique element in 0, 8, .., 72; see `C2/522A`).
  * If front attack, set top byte of ATB = [0 .. Speed(`$3B19`,Y)-1] + Speed + specific_incrementor + (10 - number of valid entities) * 16. Top byte of ATB is set to 255 if overflowed.
  * If back or pincer, set top byte ATB of characters to specific_incrementor + 1
  * If preemptive or side attack, set top byte ATB of monsters to 2