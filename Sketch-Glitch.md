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

When the sketch misses, instruction `LDA ($76),Y` (loaded from `7E:2D71` according to masterZed) contains 0xff instead of some low values. So `LDA $2001,X` is fetching the 16-bit integer `$7E:20FF - $7E:2100`). `$7E:20FF` contains information about the usability of the 28th spell (was used/available). `$7E:2100` contains the aiming byte of the 28th spell.

When sketch glitch conditions are present, the 16-bit integer `$7E:20FF - $7E:2100` is 0x417f, and the following code in function `C1/24F5` is executed with X = 0x477b starting `C1/24FF`. X is used as an index for many fetches in this function.