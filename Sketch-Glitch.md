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

When the sketch misses, instruction `LDA ($76),Y` (loaded from `7E:2D71` according to masterZed) contains 0xff instead of some low values (probably the enemy number, from 0 to 5). So `LDA $2001,X` is fetching the 16-bit integer `$7E:20FF - $7E:2100` which was supposed to contain the corresponding enemy sprite id. `$7E:20FF` contains information about the usability of the 28th spell (was used/available). `$7E:2100` contains the aiming byte of the 28th spell. In an example of working sketch glitch conditions, the 16-bit integer `$7E:20FF - $7E:2100` is 0x417f.

The function `C1/24D1` and sub-functions are executed with X = 0x417F. X is used as an offset for many memory fetches, which will generate many mistakes. The main mistake will be to set the height of the enemy sprite to 0. Then, during a double loop to copy the enemy sprite from one place to another, the number of iterations of the loop will be 255, because the height will first be decreased by one (0 - 1 = 255) and the loop will stop when the height is zero.

The size template is taken as the address t = $(D27004 + (X << 2) + X). For X = 0x417F, the address becomes $D2B77F so t = 0xFE. Then, the disposition of tiles in the enemy sprite is extracted starting address D = $(D2AC24 + 32 * t) = $D2DDC0. The height is then computed from the number of consecutive non-empty values in [D,D+0x20]. However, $D2DDC0 = 0 so it sets the height to 0.

***

### What's in this battle spell table?

During battle startup, the spell list is compressed and stored for each character. The table starts at `$208E` and each spell (and lores also) takes 4 bytes:

1. Spell id
2. Spell availability (see function `C2/5763`).
3. Aiming byte (from $C46AC0 + 14*spell_id)
4. Spell MP cost (from $C46AC5 + 14*spell_id)

Here is the content of the spell aiming byte:
* Bit 0 = Cursor Moveable
* Bit 1 = One Side Only
* Bit 2 = Autoselect both parties
* Bit 3 = Autoselect one party
* Bit 4 = Auto Confirm
* Bit 5 = Manual Party Select
* Bit 6 = Cursor Start on Enemy
* Bit 7 = Randomize selection

Here is the list of all aiming bytes available and the corresponding spells:
* `0b00000000` (Self): Warp
* `0b00000001` (Allies or enemies, single): Safe, Haste, Bserk, Rflect, Shell, Vanish, Life, Life 2
* `0b00000010` (Self): Quick
* `0b00000011` (Allies, single target): Antdot, Remedy, Regen, Life 3
* `0b00000100` (Allies and enemies, multi target): Quake, W Wind, Merton
* `0b00100001` (Allies or enemies, single or multi target): Float, Cure, Cure 2, Cure 3
* `0b00101001` (Allies or enemies, multi or single target): Haste 2
* `0b01000001` (Enemies or allies, single target): Poison, Drain, Break, Doom, Pearl, Flare, Scan, Slow, Rasp, Mute, Sleep, Muddle, Stop, Imp, Osmose, Dispel
* `0b01000011` (Enemies, single target): Demi
* `0b01100001` (Enemies or allies, single or multi target): Fire, Ice, Bolt, Fire 2, Ice 2, Bolt 2, Bio, Fire 3, Ice 3, Bolt 3
* `0b01101001` (Enemies or allies, multi or single target): Slow 2
* `0b01101010` (Enemies, multi target, cancel if press right?): X-Zone
* `0b01101110` (Enemies, multi target): Quartr, Meteor, Ultima

At the battle startup and after each turn, function `C2/083F` is called. For a given entity, if his Imp status is toggled, the attack/spell costs him MP to cast, or the attack itself affects his MP because he's a target [or the caster, if it's a draining attack]), then it updates availability of entries on Esper, Magic and Lore menus (function `C2/5763`).

In function `C2/5763`, carry is set if Imped and spell not Imp, or insufficient MP. Then, spell availability is rotated right, putting the carry in bit 7.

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

### Then what?

Tree of called functions and variables that are possibly corrupted:
* `C1/24D1`
  * `C1/2020`
    * erase $AE3F -> $CE3F I think...?
  * `C1/24F5`
    * corrupt $6169 (16-bits), $81A8 (16-bits), $81AA, $81AB, $81AC, $64, $66
    * `C1/210B`
  * `C1/24E5`
    * `C1/215F`
      * erase $822D -> $824D ?
      * rewrite $822D -> $824D from $D20000,X (possible garbage data)
  * `C1/22A5`
    * `C1/2209`
	  * corrupt $8250, $824F
    * `C1/2233`
      * copy bytes from address in $64 + $8254 (not corrupted?) to address in $61 (corrupted?)
	* loop those two functions $8252 times
	* loop the loop $8253 times, each time adding 0x0200 to $61


***

Range `D27000-D2777F` contains monster visual specifications (384 elements, 5 bytes each). The structure of this table is:

```
Monster Graphics Specifications:
$0000-$0001                         Pointer to graphic data
$0002                               ?
$0003                               Palette index
$0004                               Size template
```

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
* $83F1, $8589, $8721: modified copies of $8259
* $2000: group formation mold index
* $61: how a specific enemy in a specific mold is shifted when displayed (see `C1/205A`)
* $64-$66: actual pointer to the beginning of the monster sprite, computed from $81A8 and $81A9

***

### Function C1/215F

```cpp

for (X=0; X<0x20; X++)
  $(822D+X) = 0;

if ($81AC & 0x40) == 0 // 8-High Monster
{
  X = $81AA * 8 + $D2A820 // contains 0xA824
  for (Y = 0; Y < 0x10; Y += 2, X++)
    $(822D+Y) = $(D20000+X)
}
else // 16-High Monster
{
  X = $81AA * 32 + $D2A822 // contains 0xAC24
  for (Y = 0; Y < 0x20; Y++, X++)
    $(822D+Y) = $(D20000+X)
}

/* Get the OR of all elements in $822D - $824D */
Z = 0;
for (X=0; X<0x20; X+=2)
{
  if ($(822D+X) == 0)
    break;
  Z = Z | $(822D+X);
}

Z = (Z >> 8) & (Z & 0x00FF << 8); // swap low and high bytes in Z

// Set $12 to be the position of the lowest 1 in Z?
for (Y = 0; Y < 0x10; Y++){
  Z <<= 1;
  if (Z >= 0x10000){ // Carry set
    Z -= 0x10000;
    $12 = Y;
}

$8253 = min(X, $8257); // Yes, the X from before. It probably contains the size of the array $822D - $824D
$8251 = $8252 = min($12, $8256);
$824D = $824E = 0;
```

***

### Function C1/22A5

```c
char i = 0; // $824D
char j = 0; // $824E
char k; // $824F
char l; // $8250
char m = 0; // $8254
char n; // $12
char sprite[20] // $822D
short address_to; // $10
short address_from; // $64
char offset = 0; // Y
const short base_address; // $61
const char const_sprite_width; // $8251
char sprite_width; // $8252
char sprite_height; // $8253


for (; sprite_height != 0; sprite_height--){
offset = 0;
for (sprite_width = const_sprite_width; sprite_width != 0; sprite_width--){

if (i == 0){
  i = 0x10;
  l = sprite[j];
  k = sprite[j+1];
  j = j + 2;
}
i--;

// Basically, shift left the 16-bit integer (l << 8) | k.
k <<= 1;
rotate_left(l);

if (carry_set){
  address_to = base_address;
  if (bit16_mode){ // $81AC
    for (n = 0; n < 0x8; n++){
      address_to[offset + 2*n] = address_from[m + 2*n] // two bytes copied
    }
    for (n = 0; n < 0x8; n++){
      address_to[offset + 2*n + 0x10] = address_from[m + n + 0x10] & 0x00FF // two bytes copied
    }
    m += 0x18;
  }
  else {
    for (n = 0; n < 0x10; n++){
      address_to[offset + 2*n] = address_from[m + 2*n] // two bytes copied
    }
    m += 0x20;

  }  
}
offset += 0x20;
}

i = 0;
base_address += 0x200;
}
```

Test with Geiger's debugger, during glitch:
* $8251 = 0x10
* $8252 = 0x04
* $8253 = 0xFF
* $8254 = 0x10
* $8255 = 0x10
* $8256 = 0x06
* $61 = 0xB03F
* $64 = 0x74D0
* $66 = 0x00EA

```
$C1/2256 B7 64       LDA [$64],y[$EA:74D0]   A:0008 X:0020 Y:0000 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:CE9F]   A:DB67 X:0020 Y:0000 P:eNvmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:74E8]   A:0008 X:0020 Y:0018 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:CF7F]   A:00DF X:0020 Y:0018 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7668]   A:0008 X:002E Y:0198 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:DE1F]   A:FC03 X:002E Y:0198 P:eNvmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7AB8]   A:0008 X:00B8 Y:05E8 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:667F]   A:F50A X:00B8 Y:05E8 P:eNvmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7B30]   A:0008 X:00BE Y:0660 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:6C3F]   A:0100 X:00BE Y:0660 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7C20]   A:0008 X:00C4 Y:0750 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:725F]   A:F800 X:00C4 Y:0750 P:eNvmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7D88]   A:0008 X:0020 Y:08B8 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:CE9F]   A:000F X:0020 Y:08B8 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7E00]   A:0008 X:0026 Y:0930 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:D47F]   A:034B X:0026 Y:0930 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:7EF0]   A:0008 X:002A Y:0A20 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:D9DF]   A:C1FE X:002A Y:0A20 P:eNvmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:80D0]   A:0008 X:003C Y:0C00 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:EAFF]   A:327E X:003C Y:0C00 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$EA:82B0]   A:0008 X:0080 Y:0DE0 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:2E7F]   A:BCDD X:0080 Y:0DE0 P:eNvmxdIzc
...
$C1/2233 5A          PHY                     A:000B X:00BA Y:00A0 P:envMxdIZC
$C1/2234 C2 20       REP #$20                A:000B X:00BA Y:00A0 P:envMxdIZC
$C1/2236 98          TYA                     A:000B X:00BA Y:00A0 P:envmxdIZC
$C1/2237 18          CLC                     A:00A0 X:00BA Y:00A0 P:envmxdIzC
$C1/2238 65 61       ADC $61    [$00:0061]   A:00A0 X:00BA Y:00A0 P:envmxdIzc
$C1/223A 85 10       STA $10    [$00:0010]   A:68DF X:00BA Y:00A0 P:envmxdIzc
$C1/223C 7B          TDC                     A:68DF X:00BA Y:00A0 P:envmxdIzc
$C1/223D E2 20       SEP #$20                A:0000 X:00BA Y:00A0 P:envmxdIZc
$C1/223F AD AC 81    LDA $81AC  [$7E:81AC]   A:0000 X:00BA Y:00A0 P:envMxdIZc
$C1/2242 10 37       BPL $37    [$227B]      A:00D4 X:00BA Y:00A0 P:eNvMxdIzc
$C1/2244 C2 20       REP #$20                A:00D4 X:00BA Y:00A0 P:eNvMxdIzc
$C1/2246 AD 54 82    LDA $8254  [$7E:8254]   A:00D4 X:00BA Y:00A0 P:eNvmxdIzc
$C1/2249 A8          TAY                     A:0ED0 X:00BA Y:00A0 P:envmxdIzc
$C1/224A 18          CLC                     A:0ED0 X:00BA Y:0ED0 P:envmxdIzc
$C1/224B 69 18 00    ADC #$0018              A:0ED0 X:00BA Y:0ED0 P:envmxdIzc
$C1/224E 8D 54 82    STA $8254  [$7E:8254]   A:0EE8 X:00BA Y:0ED0 P:envmxdIzc
$C1/2251 A9 08 00    LDA #$0008              A:0EE8 X:00BA Y:0ED0 P:envmxdIzc
$C1/2254 85 12       STA $12    [$00:0012]   A:0008 X:00BA Y:0ED0 P:envmxdIzc
$C1/2256 B7 64       LDA [$64],y[$EA:83A0]   A:0008 X:00BA Y:0ED0 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:68DF]   A:0000 X:00BA Y:0ED0 P:envmxdIZc
...
$C1/2233 5A          PHY                     A:000B X:00C2 Y:00A0 P:envMxdIZC
$C1/2234 C2 20       REP #$20                A:000B X:00C2 Y:00A0 P:envMxdIZC
$C1/2236 98          TYA                     A:000B X:00C2 Y:00A0 P:envmxdIZC
$C1/2237 18          CLC                     A:00A0 X:00C2 Y:00A0 P:envmxdIzC
$C1/2238 65 61       ADC $61    [$00:0061]   A:00A0 X:00C2 Y:00A0 P:envmxdIzc
$C1/223A 85 10       STA $10    [$00:0010]   A:70DF X:00C2 Y:00A0 P:envmxdIzc
$C1/223C 7B          TDC                     A:70DF X:00C2 Y:00A0 P:envmxdIzc
$C1/223D E2 20       SEP #$20                A:0000 X:00C2 Y:00A0 P:envmxdIZc
$C1/223F AD AC 81    LDA $81AC  [$7E:81AC]   A:0000 X:00C2 Y:00A0 P:envMxdIZc
$C1/2242 10 37       BPL $37    [$227B]      A:00D4 X:00C2 Y:00A0 P:eNvMxdIzc
$C1/2244 C2 20       REP #$20                A:00D4 X:00C2 Y:00A0 P:eNvMxdIzc
$C1/2246 AD 54 82    LDA $8254  [$7E:8254]   A:00D4 X:00C2 Y:00A0 P:eNvmxdIzc
$C1/2249 A8          TAY                     A:0FC0 X:00C2 Y:00A0 P:envmxdIzc
$C1/224A 18          CLC                     A:0FC0 X:00C2 Y:0FC0 P:envmxdIzc
$C1/224B 69 18 00    ADC #$0018              A:0FC0 X:00C2 Y:0FC0 P:envmxdIzc
$C1/224E 8D 54 82    STA $8254  [$7E:8254]   A:0FD8 X:00C2 Y:0FC0 P:envmxdIzc
$C1/2251 A9 08 00    LDA #$0008              A:0FD8 X:00C2 Y:0FC0 P:envmxdIzc
$C1/2254 85 12       STA $12    [$00:0012]   A:0008 X:00C2 Y:0FC0 P:envmxdIzc
$C1/2256 B7 64       LDA [$64],y[$EA:8490]   A:0008 X:00C2 Y:0FC0 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:70DF]   A:68DF X:00C2 Y:0FC0 P:envmxdIzc
...
$C1/2233 5A          PHY                     A:0001 X:00FE Y:01E0 P:envMxdIZC
=> X = 0x00FE
```

***



## How $8259+ is filled?

### Relevent functions during battle startup finding formation, mold, and filling everything

(not in order)
* C1/0E86: Set mold and enemies coordinates from battle formation
* C1/257C: For each slot of a mold, check if there is an actual monster and call C1/205A, C1/211F, C1/22A5 if so
* C1/205A: Get monster palette index, 8 vs. 16 color flag, stencil flag [set for large bitmaps],
 and tile map index.  Get tile width and height for formation mold slot.  Calculate
 tile bank pointer, and memory offset of where to start outputting monster's sprite.
* C1/211F: For a monster, save computed width and height
* C1/22A5: Copy the monster's sprite from ROM to RAM
* C1/3E72: Fill mold monsters disposition on the screen, including flipped monsters sprites
* From 

***

```c

short formation_number; // $11E0
char* formation_array; // $CF6200

/* From function C1/0E86 */
int formation_offset = formation_number * 0xF;
char mould_index = formation_array[formation_offset] >> 4; // $2000
char enemy_presence = formation_array[formation_offset+1] & 0x3F; // $61AA, xx654321
char* enemy_id = formation_array[formation_offset+2]
/* How $2001,X , containing enemy id, is filled? Maybe somewhere in C2/5072 since it erased the array */

for (i=0; i<6; i++) if ((enemy_presence >> i) & 1){
tbc...
```

### Function C1/3E72

```c
char sprite_infos1[0x6][0x44]; // $8259
char sprite_infos2[0x6][0x44]; // $83F1
char sprite_infos3[0x6][0x44]; // $8589
char sprite_infos4[0x6][0x44]; // $8721
char* mold_pointers; // $C2C4A4
char* grid_infos; // $C2B9E7

char mold_number; // $2000

char grid_i = 0;

zeroing(sprite_infos1);
zeroing(sprite_infos2);
zeroing(sprite_infos3);
zeroing(sprite_infos4);

char mold_offset = 0xC * mold_number // $26
mold_pointer = *(short)(mold_pointers + mold_offset);

for (char enemy = 0; enemy < 0x6; enemy++) { // 6 - $16
  char hor_offset = *(char)(mold_pointer); // $18
  mold_pointer++;
  char vert_offset = *(char)(mold_pointer); // $19
  mold_pointer++;

  while (*(char)(mold_pointer) >= 0) {
    char grid_pos = *(char)(mold_pointer)
    sprite_infos1[enemy][grid_i++] = *(grid_infos + 4*grid_pos) - hor_offset;
    sprite_infos1[enemy][grid_i++] = *(grid_infos + 4*grid_pos + 1) - vert_offset;
    sprite_infos1[enemy][grid_i++] = *(grid_infos + 4*grid_pos + 2);
    sprite_infos1[enemy][grid_i++] = *(grid_infos + 4*grid_pos + 3);
    mold_pointer++;
  }
  sprite_infos1[enemy][grid_i++] = *(char)(mold_pointer);
}

copyto(sprite_infos1,sprite_infos2);
copyto(sprite_infos1,sprite_infos3);
copyto(sprite_infos1,sprite_infos4);

char *enemy_width // $812F

char t = 0; // $14
for (char sprite_off = 0; sprite_off < 0x198; sprite_off += 4){
  char s = 0x11; // $12
  char width = *(enemy_width+2*t) * 8; // $10
  t++;
  loc_sprite = *(sprite_infos1 + sprite_off);
  if ( loc_sprite != 0xFF ) {
    loc_sprite = (loc_sprite ^ 0xFF) - 0x20 + width;
  }
  *(sprite_infos2 + sprite_off) = loc_sprite;
  *(sprite_infos4 + sprite_off) = loc_sprite;
}

/* The rest does not matter. Mainly, it's the same with heigth instead of width and copy to sprite_infos3 and sprite_infos4 */
```