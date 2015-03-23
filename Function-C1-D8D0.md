- Inside animation number 6 (clue: it uses a random number before the entry point)

```
$C1/D8D0 24 85       BIT $85
$C1/D8D2 1A          INC A
$C1/D8D3 A2 00 01    LDX #$0100              
$C1/D8D6 86 1C       STX $1C
$C1/D8D8 A2 F5 44    LDX #$44F5              
$C1/D8DB 7B          TDC                     
$C1/D8DC 20 6E 0D    JSR $0D6E
$C1/D8DF 20 62 E5    JSR $E562
$C1/D8E2 AE C6 7A    LDX $7AC6
$C1/D8E5 60          RTS                     
```