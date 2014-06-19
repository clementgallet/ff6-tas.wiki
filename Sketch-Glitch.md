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

### Then what?

This function loads these addresses:
```
C1/24FF:	BF0270D2	LDA $D27002,X
C1/250E:	BF0070D2	LDA $D27000,X
C1/251B:	BF0170D2	LDA $D27001,X
C1/2524:	BF0270D2	LDA $D27002,X
C1/2539:	BF0470D2	LDA $D27004,X
```

Range `D27000-D2777F` contains monster visual specifications (384 elements, 5 bytes each). The structure of this table is:

```
Monster Graphics Specifications:
$0000-$0001                         Pointer to graphic data
$0002                               ?
$0003                               Palette index
$0004                               Size template
```

`$D27004,X` is set to `$81AA` which is then used in function `C1/215F`:

```
C1/216A:	ADAC81  	LDA $81AC
C1/216D:	2940    	AND #$40
C1/216F:	D024    	BNE $2195
C1/2171:	C220    	REP #$20
C1/2173:	ADAA81  	LDA $81AA
C1/2176:	0A      	ASL A
C1/2177:	0A      	ASL A
C1/2178:	0A      	ASL A
C1/2179:	18      	CLC 
C1/217A:	6F20A8D2	ADC $D2A820
C1/217E:	AA      	TAX 
C1/217F:	7B      	TDC 
C1/2180:	E220    	SEP #$20
C1/2182:	A400    	LDY $00
C1/2184:	BF0000D2	LDA $D20000,X
C1/2188:	992D82  	STA $822D,Y
C1/218B:	C8      	INY 
C1/218C:	C8      	INY 
C1/218D:	E8      	INX 
C1/218E:	C01000  	CPY #$0010
C1/2191:	D0F1    	BNE $2184
C1/2193:	8023    	BRA $21B8
C1/2195:	C220    	REP #$20
C1/2197:	ADAA81  	LDA $81AA
C1/219A:	0A      	ASL A
C1/219B:	0A      	ASL A
C1/219C:	0A      	ASL A
C1/219D:	0A      	ASL A
C1/219E:	0A      	ASL A
C1/219F:	18      	CLC 
C1/21A0:	6F22A8D2	ADC $D2A822		(Load Pointer to 16-High Monster Composition Data)
C1/21A4:	AA      	TAX 
C1/21A5:	7B      	TDC 
C1/21A6:	E220    	SEP #$20
C1/21A8:	A400    	LDY $00
C1/21AA:	BF0000D2	LDA $D20000,X
C1/21AE:	992D82  	STA $822D,Y
C1/21B1:	C8      	INY 
C1/21B2:	E8      	INX 
C1/21B3:	C02000  	CPY #$0020
C1/21B6:	D0F2    	BNE $21AA
```

It gives in pseudo-code:
```cpp
if ($81AC & 0x40) == 0 // 8-High Monster
{
  X = $81AA * 8 + $D2A820
  for (Y = 0; Y < 0x10; Y += 2, X++)
    $(822D+Y) = $(D20000+X)
}
else // 16-High Monster
{
  X = $81AA * 32 + $D2A822
  for (Y = 0; Y < 0x20; Y++, X++)
    $(822D+Y) = $(D20000+X)
}
```


To investigate: function `C1/2233` copy a bunch of bytes:
```
C1/2246:	AD5482  	LDA $8254
C1/2249:	A8      	TAY 
C1/224A:	18      	CLC 
C1/224B:	691800  	ADC #$0018
C1/224E:	8D5482  	STA $8254
C1/2251:	A90800  	LDA #$0008
C1/2254:	8512    	STA $12
C1/2256:	B764    	LDA [$64],Y
C1/2258:	9210    	STA ($10)
C1/225A:	E610    	INC $10
C1/225C:	E610    	INC $10
C1/225E:	C8      	INY 
C1/225F:	C8      	INY 
C1/2260:	C612    	DEC $12
C1/2262:	D0F2    	BNE $2256
```
It copies 0x08*2 bytes from [$64]+$8254 (possibly corrupted) to the address in $10.
Also, the caller, function `C1/22A5`, can loop a lot, so a whole lot of copies!!