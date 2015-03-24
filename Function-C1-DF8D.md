- Inside animation code, should not do much

```
$C1/DF8D 85 28       STA $28    [$00:1328]   
$C1/DF8F 20 47 E0    JSR $E047  [$C5:E047]   
$C1/DF92 A5 28       LDA $28    [$00:1328]   
$C1/DF94 9D A6 74    STA $74A6,x[$00:74AA]   
$C1/DF97 84 12       STY $12    [$00:1312]   
$C1/DF99 60          RTS                     
```