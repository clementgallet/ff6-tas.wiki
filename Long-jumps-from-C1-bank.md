## Destination addresses

Possible addresses seems to be:
* 0Exx
* AExx
* EExx
* CExx

## JML (5C) opcode

List of destination addresses from JML instructions in C1 bank:
* 00:5E00 (Open Bus)
* 0B:307A (DSP)
* 0B:F002 (ROM)
* 0C:F002 (ROM)
* 0F:297B (Open Bus)
* 10:D062 (ROM)
* 10:F07A (ROM)
* 13:D062 (ROM)
* 1C:F07A (ROM)
* 20:6B24 (SRAM)
* 22:C56F (ROM)
* 23:F07A (ROM)
* 2E:AD48 (ROM)
* 5B:A46F (ROM)
* 5C:BD6F (ROM)
* 5D:9C7B (ROM)
* 5F:5E5D (ROM)
* 62:AD7B (ROM)
* 69:187B (ROM)
* 6A:896A (ROM)
* 72:BF7F (ROM)
* 74:4C6F (ROM)
* 7B:606F (ROM)
* 7F:296F (WRAM)
* 80:207B (Open Bus)
* 8D:1A7A (WRAM)
* 8D:C115 (ROM)
* 99:C2E4 (ROM)
* A4:606F (SRAM)
* A8:9E6F (ROM)
* AE:606F (SRAM)
* B2:206F (Open Bus)
* BF:EE62 (ROM)
* C2:606F (ROM)
* CD:D002 (ROM)
* D1:5CDB (ROM)
* DF:58D1 (ROM)
* DF:9C62 (ROM)
* E0:E87A (ROM)
* E7:D002 (ROM)
* E9:387B (ROM)
* E9:8F8E (ROM)
* EE:D002 (ROM)
* F0:15C9 (ROM)
* F1:D000 (ROM)
* F3:D002 (ROM)
* F4:D002 (ROM)
* F6:4EF6 (ROM)
* F6:73F6 (ROM)
* F6:D002 (ROM)
* F7:D000 (ROM)

--- 

### SRAM jumps

We can jump to $106F in SRAM from $C1/CEC7, $C1/DC11, $C1/F791 or $C1/F80F.
$606F is stored from $166F of first save slot

```
$166F        Shadow's Sprite set (03)
$1670        Shadow's Level adjustment factor (03)
$1671-$1676  Shadow's Name
```

First instruction is ORA $03,S, unharmed.

We can jump from $C1/2459
6B24 is stored from $1724 of second save slot
```
$1724        Strago's Helmet
$1725        Strago's Armor
$1726        Strago's Relic 1
$1727        Strago's Relic 2
$1728        Relm's Sprite set
$1729        Relm's Level adjustment factor
$172A-$172F  Relm's Name
```

---

Values available for renaming characters (JP):
* 20 - 5C
* 60 - CC
* CE - D1
* D3

--- 

With these values, we can trigger the ending using the following code:

```
C2 20         REP #$20       16-bit accumulator
A9 C4 26      LDA #$25CA
4A            LSR A          A is #$12E5
85 A2         STA $A2
A9 C4 26      LDA #$26C4
4A            LSR A          A is #$1362
92 A2         STA ($A2)      Store to $12E5
A9 C2 2B      LDA #$2BC2
4A            LSR A          A is #$15E1
5C 7A 8D C1   JML $C18D7A    Will call TCS then RTS.
                             We still have 16-bit accumulator, I hope it won't break things
                             We could switch to using 16-bit X register if it does
```


With the flow in different names:

```
Shadow's Sprite and Level adjustment factor
AE/606F: 03 03        ORA $03,S    Harmless
Shadow's name
AE/6071: C2 20        REP #$20     16-bit accumulator
AE/6073: 80 8D        BRA $6002
Terra's name
AE/6002: A9 C4 26     LDA #$25CA
AE/6005: 80 20        BRA $6027
Locke's Name
AE/6027: 4A           LSR A        A is #$12E5
AE/6028: 85 A2        STA $A2
AE/602A: 80 20        BRA $604C
Cyan's Name
AE/604C: 48           PHA
AE/604D: A9 C4 26     LDA #$26C4
AE/6050: 80 44        BRA $6096
Edgar's Name
AE/6096: 4A           LSR A        A is #$1362
AE/6097: 92 A2        STA ($A2)    Store to $12E5
AE/6099: 80 20        BRA $60BB
Sabin's name
AE/60BB: A9 C2 2B     LDA #$2BC2
AE/60BE: 80 20        BRA $60E0
Celes's Name
AE/60E0: 4A           LSR A        A is #$15E1
AE/60E1: 28           PLP          Restore 8-bit accumulator
AE/60E2: 5C 7A 8D C1  JML $C18D7A  Will call TCS then RTS.
```

## JSL (22) opcode

C1/00009D
C1/000129
C1/0001A0
C1/0001A0
C1/0001A0
C1/0001A0
C1/0006A0
C1/0007A0
C1/010029
C1/1B0E4C
C1/200880
C1/2010E2
C1/207F85
C1/2564AA
C1/2564AA
C1/291085
C1/2910A7
C1/2910A7
C1/2916A5
C1/2916A5
C1/2916A5
C1/3803A9
C1/380490
C1/380490
C1/3810A5
C1/801090
C1/850309
C1/8506A9
C1/8506A9
C1/850CA9
C1/8516A9
C1/8516A9
C1/8516A9
C1/8518A9
C1/9D1A1A
C1/9D1A1A
C1/A41E20
C1/A41E20
C1/A41E20
C1/A41E20
C1/A41E20
C1/A41E20
C1/A41E20
C1/A41E20
C1/A50D90
C1/A57D85
C1/A57D85
C1/A81085
C1/A87D18
C1/AD0710
C1/AD0710
C1/AE1A1A
C1/AE1A1A
C1/B709D0
C1/B91230
C1/B91230
C1/B91230
C1/BF0043

## Intermediate jump

Jumping a bit before C1/CE59 execute the following code:

```
$C1/CE59 A5 0E       LDA $0E    [$00:130E]   
$C1/CE5B 0A          ASL A                   
$C1/CE5C 85 12       STA $12    [$00:1312]   
$C1/CE5E 0A          ASL A                   
$C1/CE5F 0A          ASL A                   
$C1/CE60 85 10       STA $10    [$00:1310]
...
RTS
```

So by filling $0E and $0F carefully, we can write many addresses in $11 and $12. As the stack pointer is on $11, it will return to the 16bit address $11.