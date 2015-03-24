- Animation scripts

```
$C1/A26A 24 88       BIT $88
$C1/A26C 88          DEY                     
$C1/A26D C0 FE FF    CPY #$FFFE              
$C1/A270 D0 E3       BNE $E3    [$A255]      
$C1/A272 A0 1E 00    LDY #$001E              
$C1/A275 A7 22       LDA [$22]  [$00:0000]   
$C1/A277 20 1E A4    JSR $A41E  [$C5:A41E]   
$C1/A27A 29 FF 00    AND #$00FF              
$C1/A27D 97 26       STA [$26],y[$00:0000]   
$C1/A27F E6 22       INC $22    [$00:1322]   
$C1/A281 D0 02       BNE $02    [$A285]      
$C1/A283 E6 24       INC $24    [$00:1324]   
$C1/A285 88          DEY                     
$C1/A286 88          DEY                     
$C1/A287 C0 0E 00    CPY #$000E              
$C1/A28A D0 E9       BNE $E9    [$A275]      
$C1/A28C A5 26       LDA $26    [$00:1326]   
$C1/A28E 18          CLC                     
$C1/A28F 69 20 00    ADC #$0020              
$C1/A292 85 26       STA $26    [$00:1326]   
$C1/A294 E6 10       INC $10    [$00:1310]   
$C1/A296 E6 10       INC $10    [$00:1310]   
$C1/A298 C6 16       DEC $16    [$00:1316]   
$C1/A29A F0 03       BEQ $03    [$A29F]      
$C1/A29C 4C DF A1    JMP $A1DF  [$C5:A1DF]   
```