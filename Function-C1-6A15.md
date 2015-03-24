- Load and maybe draw Battle command name

```
$C1/6A15 20 A2 18    JSR $18A2  [$C5:18A2]   
$C1/6A18 C2 20       REP #$20                
$C1/6A1A AF 16 42 00 LDA $004216[$00:4216]   
$C1/6A1E AA          TAX                     
$C1/6A1F 7B          TDC                     
$C1/6A20 E2 20       SEP #$20                
$C1/6A22 BF 00 E3 EC LDA $ECE300,x[$EC:E304] 
$C1/6A26 20 EF 66    JSR $66EF  [$C5:66EF]   
$C1/6A29 E8          INX                     
$C1/6A2A C6 10       DEC $10    [$00:1310]   
$C1/6A2C D0 F4       BNE $F4    [$6A22]      
$C1/6A2E 60          RTS                     
```