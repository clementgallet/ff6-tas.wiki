- Don't know really

```
$C1/607A 7B          TDC
$C1/607B A9 3E       LDA #$3E                
$C1/607D 8D 92 7B    STA $7B92  [$00:7B92]   
$C1/6080 AD 92 7B    LDA $7B92  [$00:7B92]   
$C1/6083 F0 08       BEQ $08    [$608D]      
$C1/6085 20 00 5E    JSR $5E00  [$C5:5E00]   
$C1/6088 80 F6       BRA $F6    [$6080]      
$C1/608A EE 92 E9    INC $E992  [$00:E992]   
$C1/608D 60          RTS                     
```