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

The  function `C1/24D1` and sub-functions are executed with X = 0x417f. X is used as an offset for many memory fetches, which will generate many mistakes.

***

### What's in this battle spell table?

During battle startup, the spell list is compressed and stored for each character. The table starts at `$208E` and each spell (and lores also) takes 4 bytes:

1. Spell id
2. Spell availability (see function `C2/5763`).
3. Aiming byte (from $C46AC0 + 14*spell_id)
4. Spell MP cost (from $C46AC5 + 14*spell_id)

At the battle startup and after each turn, function `C2/083F` is called. For a given entity, if his Imp status is toggled, the attack/spell costs him MP to cast, or the attack itself affects his MP because he's a target [or the caster, if it's a draining attack]), then it updates availability of entries on Esper, Magic and Lore menus (function `C2/5763`).

In function `C2/5763`, carry is set if Imped and spell not Imp, or insufficient MP. Then, spell availability is rotated right, putting the carry in bit 7.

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

* $81A8: tile pointer
* $81AA: index to map used
* $81AB: Stencil bit
* $81AC: first bit is 8-bit or 16-bit bitmap, rest is ??? (comes from $D27002+5*enemy_id)
* $824D: loop decrementor, inited as 0x10
* $824E: loop incrementor, inited as 0, incremented by 2, used as index X for next two variables:
* $824F: temp for $822E,X, shifted left every loop iteration
* $8250: temp for $822D,X, rotated left every loop iteration
* $8251: constant, set as sprite width
* $8252: loop decrementor, set as sprite width
* $8253: loop decrementor, set as sprite height
* $8254: loop incrementor, set as 0, incremented by 0x18 or 0x20
* $8256: width/8
* $8257: height/8
* $2000: group formation mould index?
* $61: how a specific enemy in a specific mould is shifted when displayed (see `C1/205A`)
* $64: $81A8 * 8 (temp?)
* $66: $81A9 * 32 (temp?)

***

### Function C1/205A

***

### Function C1/215F

```cpp

for (X=0; X<0x20; X++)
  $(822D+X) = 0;

if ($81AC & 0x40) == 0 // 8-High Monster
{
  X = $81AA * 8 + $D2A820 (contains 0xA822)
  for (Y = 0; Y < 0x10; Y += 2, X++)
    $(822D+Y) = $(D20000+X)
}
else // 16-High Monster
{
  X = $81AA * 32 + $D2A822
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

Test with Geiger's debugger, non glitch case:
```
$C1/2256 B7 64       LDA [$64],y[$E9:CF10]   A:0008 X:0000 Y:0000 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:AE3F]   A:0102 X:0000 Y:0000 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$E9:CF40]   A:0008 X:0002 Y:0030 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:B03F]   A:AC7F X:0002 Y:0030 P:eNvmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$E9:CFE8]   A:0008 X:0004 Y:00D8 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:B25F]   A:72AE X:0004 Y:00D8 P:envmxdIzc
...
$C1/2256 B7 64       LDA [$64],y[$E9:D108]   A:0008 X:0008 Y:01F8 P:envmxdIzc
$C1/2258 92 10       STA ($10)  [$7E:B69F]   A:1E28 X:0008 Y:01F8 P:envmxdIzc
```

During glitch:
* $8250 = 0x00, so the following BCC is always executed:
```
C1/222F:	2E5082  	ROL $8250
C1/22AA:	9005    	BCC $22B1
```
* $8251 = 0x10
* $8252 = 0x04
* $8253 = 0xFF
* $8254 = 0x10
* $8255 = 0x10
* $8256 = 0x06
* $61 = 0xB03F
* $64 = 0x74D0
* $66 = 0x00EA