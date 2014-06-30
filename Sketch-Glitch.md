### Sketch Glitch entry point

When sketching, the game looks up to the monster sprite data. Function `C2/F5D2`:

```
C2:F5D2 A0 00 28        LDY #$2800
C2:F5D5 22 09 B1 C1     JSL $C1B109
C2:F5D9 AD 8D 89        LDA $898D
C2:F5DC 29 FE           AND #$FE
C2:F5DE 8D 8D 89        STA $898D
C2:F5E1 A0 03 00        LDY #$0003
C2:F5E4 B1 76           LDA ($76),Y
C2:F5E6 0A              ASL
C2:F5E7 AA              TAX
C2:F5E8 C2 20           REP $20
C2:F5EA BD 01 20        LDA $2001,X
C2:F5ED AA              TAX
C2:F5EE 7B              TDC
C2:F5EF E2 20           SEP $20
C2:F5F1 22 D1 24 C1     JSL $C124D1
C2:F5F5 4C 09 F8        JMP $F809
```

When the sketch misses, instruction `LDA ($76),Y` (loaded from `7E:2D71` according to masterZed) contains 0xFF instead of the enemy slot number (from 0 to 5). So `LDA $2001,X` is fetching the 16-bit integer `$7E:20FF - $7E:2100` which is in the middle of the [[spell table|Battle spell table]]. `$7E:20FF` contains information about the usability of the 28th spell (was used/available). `$7E:2100` contains the aiming byte of the 28th spell. In an example of a working sketch glitch, the 16-bit integer `$7E:20FF - $7E:2100` is 0x417f.

The function `C1/24D1` and sub-functions are executed with X = 0x417F. X is used as an offset for many memory fetches, which will generate many mistakes. The main mistake will be to set the height of the enemy sprite to 0. Then, during a double loop to copy the enemy sprite from one place to another, the number of iterations of the loop will be 255, because the height will first be decreased by one (0 - 1 = 255) and the loop will stop when the height is zero.

The size template is taken as the address t = $(D27004 + (X << 2) + X). For X = 0x417F, the address becomes $D2B77F so t = 0xFE. Then, the disposition of tiles in the enemy sprite is extracted starting address D = $(D2AC24 + 32 * t) = $D2DDC0. The height is then computed from the number of consecutive non-empty values in [D,D+0x20]. However, $D2DDC0 = 0 so it sets the height to 0.

***

List of potential distinct glitch effect based on Spell aiming and availability. **Common spells in bold**.
* **Template 1-173 to 1-19D (zeros): (3,14), (2,76), (2,B8), (2,62), (2,82), (3,12), (2,42), (1,D0), (2,E6), (1,B6), (1,B2), (3,1A), (3,42), (3,B8), (3,D2), (3,D4), (3,EE), (4,8), (4,18), (4,20), (4,3E), (4,BA), (4,D4), (21,23), (21,25), (21,34), (21,35), (21,5D), (21,5F), (21,63), (21,D5), (29,E), (29,19), (29,3B), (29,3E), (29,49), (29,72), (29,79), (41,1), (41,E), (41,1B), (41,28), (41,35), (41,3D), (41,4F), (41,57), (41,5C), (41,64), (41,69), (41,71), (41,83), (41,90), (41,A5), (41,AA), (41,B7), (41,BF), (41,C4), (41,D1), (41,D2), (41,E6), (43,9), (43,16), (43,23), (43,2B), (43,30), (43,95), (43,A1), (61,C), (61,2E), (61,3C), (61,54), (61,9C), (61,C8), (61,CA), (69,38), (69,52), (69,6A), (69,72), (69,AE), (69,F0), (6A,36), (6A,52), (6A,56), (6A,7A), (6A,A8), (6A,CE), (6A,D4), (6E,8), (6E,3C), (6E,82), (6E,9A), (6E,EC)**
* Template 0-8F: (2,40), (69,68), (69,88)
* Template 0-97: (69,DA)
* **Template 0-9B: (43,CC)**
* Template 0-9F: (6E,46)
* Template 0-A3: (4,62)
* **Template 0-A7: (61,44)**
* Template 0-AB: (2,FE), (6E,92)
* Template 0-AE: (4,34)
* Template 0-AF: (29,40), (69,B2)
* **Template 0-B6: (43,E0)**
* Template 0-B7: (2,80)
* Template 0-BA: (4,8A)
* **Template 0-BE: (43,F0)**
* Template 0-BF: (4,F4), (6E,80)
* Template 0-C3: (2,F2), (6E,68)
* **Template 0-C6: (3,2C), (69,7A), (6A,86), (6E,9C)**
* Template 0-C7: (2,2E), (2,DE), (4,32), (69,78), (6A,EE)
* Template 0-CB: (2,AA)
* Template 0-D3: (6E,C2)
* **Template 0-DB: (1,D8), (6A,3A)**
* Template 0-DF: (4,4A), (6A,C2), (6A,FA), (6E,20)
* Template 0-E3: (69,A8)
* Template 0-107: (4,10), (69,28), (69,92)
* Template 0-10B: (4,4C)
* **Template 0-10F: (3,17), (21,2C)**
* Template 0-112: (6E,96)
* Template 0-113: (2,7)
* Template 0-116: (2,2F)
* Template 0-117: (4,A0)
* Template 0-11B: (2,37), (4,57)
* **Template 0-11F: (3,80), (3,E7), (21,7C), (69,E4)**
* **Template 0-12D: (1,D9), (3,11), (3,A9), (69,F9), (6E,D9)**
* Template 0-12E: (4,4F), (6A,C4), (6E,97)
* Template 0-133: (6A,34)
* **Template 0-13B: (1,B8), (2,C0), (6E,C1)**
* Template 0-13F: (29,4E), (29,59)
* **Template 1-A6: (41,11), (41,67), (41,DC), (41,EF), (41,F2), (6A,58)**
* **Template 1-B2: (41,31), (41,E1), (43,D), (43,17), (43,20), (6E,B4)**
* **Template 1-BC: (3,68), (3,FA), (29,70), (61,46)**
* **Template 1-CB: (3,72)**
* Template 1-CC: (4,30)
* **Template 1-CF: (3,FE)**
* **Template 1-D0: (61,EE)**
* **Template 1-DC: (61,B4), (69,D4)**
* Template 1-E7: (29,A6)
* **Template 1-F4: (3,C), (3,22)**
* Template 1-F7: (2,D6), (29,23)
* Template 1-F8: (29,28), (69,5A)
* **Template 1-FE: (29,50), (29,80), (41,26), (41,36), (41,39), (41,48), (41,7C), (41,7F), (41,9E), (41,C8), (41,D5), (41,E2), (41,E4), (41,F4), (43,A), (43,24)**
* **Template 1-129: (2,4C), (3,58)**
* Template 1-16F: (2,E), (69,EA), (6E,D0)
* **Template 1-170: (3,FC)**
* **Template 1-19E: (41,1C), (41,B2), (41,CD), (41,D9), (41,FF)**
* **Template 1-1CE: (2,F4), (61,B6)**
* Template 1-1CF: (29,47), (29,5F)

***

### More details

After that the integer `$7E:20FF - $7E:2100` has been wrongly interpreted as the enemy id, the following occurs:
* [[Function C1/24F5]] is gathering information in the ROM about the monster [[visual specifications]].
* [[Function C1/215F]] is setting the array `$822D - $824C` which is supposed to contain the disposition of tiles in the enemy sprite. It also computes the enemy sprite width and height.
* [[Function C1/22A5]] is copying the tiles from ROM to RAM at the right places based on `$822D - $824C`

Because the enemy sprite height will be 0 in case of the glitch, the reads on table `$822D - $824C` will go well over `$824C`, so we need to determine how further addresses are set. Addresses $824C to $8258 are temporary variables used in the previous functions, but addresses $8258+ are set during the battle startup, based on the formation mold in [[Function C1/3E72]].

***

### Relevant addresses in normal conditions

* $81A8-$81A9: encode the sprite location in memory
* $81AA: index to map used
* $81AB: Stencil bit
* $81AC: first bit is 8-bit or 16-bit color, rest is ??? (comes from $D27002+5*enemy_id)
* $824D: loop decrementor, inited as 0x10
* $824E: loop incrementor, inited as 0, incremented by 2, used as index X for next two variables:
* $824F-$8250: temp for $822D,X-$822E,X, shifted left every loop iteration, if highest bit is set, do the copy
* $8251: constant, set as sprite width
* $8252: loop decrementor, set as sprite width
* $8253: loop decrementor, set as sprite height
* $8254-$8255: loop incrementor, set as 0, incremented by 0x18 or 0x20 depending on color depth
* $8256: width/8
* $8257: height/8
* $8259: tiles offsets, array of 0x198 elements. Set in `C1/3E72`
* $83F1, $8589, $8721: flipped copies of $8259
* $2000: group formation mold index
* $61-$62: RAM address to copy the sprite to
* $64-$66: actual pointer to the beginning of the monster sprite in ROM

***

## Consequences of the glitch

Many addresses in RAM are overwritten, including item list, spell list, equipments.

### Item list

In-battle item list (`$2686 - $2B85`), first arm equipment (`$2B86 - $2B99`) and second arm equipment (`$2B9A - $2BAD`) are computed from item list (`$1869 - $1A68`) and character data (`$1600 - $184F`) during battle startup in function `C2/546E`. Each element takes 5 bytes. After the battle, the in-battle item list and equiped weapons/shields will be stored.

```
In-battle item list
$0000     Item id
$0001     Item flags
          08: Is a shield
          10: Is a weapon
          20: Can be thrown
          40: Is a tool
          80: Usable as an item in battle
$0002     Item targeting
          01: Affects single ally or enemy        10: Auto-accept default selection
          02: Affects enemies or allies only      20: Multiple selection possible
          04: Affects all allies and enemies      40: Enemy selected by default
          08: Affects all allies or all enemies   80: Random selection among all enemies and allies
$0003     Item quantity
$0004     Item equipability
          01: Onscreen character 0 can't equip item
          02: Onscreen character 1 can't equip item
          04: Onscreen character 2 can't equip item
          08: Onscreen character 3 can't equip item

```

### Non-weapon attacks

The glitch can pop items in the inventory with equipping flags, or item directly in arm slots, making it possible to attack with them. Let's see in details what are the properties of these [[Objects as weapons]].

### Magic list

The [[spell table|Battle spell table]] can be overwritten and new spells can be used like enemy attacks, blitz, sword techs, desperation attacks, etc.

### Command lists

Commands can be overwritten by certain formation molds. In-battle commands are stored starting `$202E`, taking 3 bytes per character per slot:
```
$0000     Command id
$0001     Command availability (bit 7 set is command available, same as for magic?)
$0002     Command aiming
```

For mold 2 and aiming byte 0x41, here is the [[list of commands|Extra commands]] you can obtain.

### Digging into ACE

How to jump into RAM? IRQ and NMI pointers are stored into RAM, including the bank. Could we rewrite them?

```
C3/00C8:	A28713  	LDX #$1387
C3/00CB:	8E0115  	STX $1501      (set NMI to C3/1387)
C3/00CE:	A2C713  	LDX #$13C7
C3/00D1:	8E0515  	STX $1505      (set IRQ to C3/13C7)
C3/00D4:	A9C3    	LDA #$C3
C3/00D6:	8D0315  	STA $1503
C3/00D9:	8D0715  	STA $1507
C3/00DC:	60      	RTS
```

Some pointers are stored in RAM as long (with bank), so a potential entry point to execute RAM:
```
C1/0FB4: DC 60 A2     JMP [$A260]   Wronge opcode parsing
C1/B77D: DC BB 87     JMP [$87BB]   Data
C1/DAB7: DC 9B DC     JMP [$DC9B]   Data
C2/6D22: DC 55 7B     JMP [$7B55]   Data
C2/78DC: DC FD 00     JMP [$00FD]   Data
C2/7C30: DC 74 A4     JMP [$A474]   Data
C2/7DEA: DC 1B FF     JMP [$FF1B]   Data
C2/C43B: DC AF DC     JMP [$DCAF]   Data
C2/F381: DC 80 60     JMP [$6080]   Data
```