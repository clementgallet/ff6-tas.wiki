- I don't know, it's some code around animation code
- Does not break the stack, I think

```
$C1/BC37 AD A0 62    LDA $62A0
$C1/BC3A F0 05       BEQ $05
$C1/BC3C 20 5B AA    JSR $AA5B
$C1/BC3F 80 0E       BRA $0E    [$BC4F]      
$C1/BC41 A2 6E 2C    LDX #$2C6E              
$C1/BC44 86 10       STX $10
$C1/BC46 A0 01 00    LDY #$0001              
$C1/BC49 B2 10       LDA ($10)
$C1/BC4B 29 80       AND #$80                
$C1/BC4D 11 10       ORA ($10),y
$C1/BC4F 85 10       STA $10
$C1/BC51 64 11       STZ $11
$C1/BC53 60          RTS                     
```