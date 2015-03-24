- Middle of "Battle Dynamics Command 15" (?)

```
$C1/AA0A 05 7B       ORA $7B
$C1/AA0C 84 22       STY $22    [$00:1322]   
$C1/AA0E AC 43 62    LDY $6243  [$00:6243]   
$C1/AA11 84 24       STY $24    [$00:1324]   
$C1/AA13 80 0A       BRA $0A    [$AA1F]      
$C1/AA15 A0 01 01    LDY #$0101              
$C1/AA18 84 22       STY $22    [$00:1322]   
$C1/AA1A A0 48 00    LDY #$0048              
$C1/AA1D 84 24       STY $24    [$00:1324]   
$C1/AA1F A4 12       LDY $12    [$00:1312]   
$C1/AA21 5A          PHY                     
$C1/AA22 A9 01       LDA #$01                
$C1/AA24 8D 4E 60    STA $604E  [$00:604E]   
$C1/AA27 20 EC B1    JSR $B1EC  [$C5:B1EC]   
$C1/AA2A 7A          PLY                     
$C1/AA2B 84 12       STY $12    [$00:1312]   
$C1/AA2D 66 13       ROR $13    [$00:1313]   
$C1/AA2F 66 12       ROR $12    [$00:1312]   
$C1/AA31 EE DB 88    INC $88DB  [$00:88DB]   
$C1/AA34 AD DB 88    LDA $88DB  [$00:88DB]   
$C1/AA37 C9 0A       CMP #$0A                
$C1/AA39 D0 8F       BNE $8F    [$A9CA]      
$C1/AA3B 20 37 BC    JSR $BC37  [$C5:BC37]   
$C1/AA3E A5 10       LDA $10    [$00:1310]   
$C1/AA40 30 0A       BMI $0A    [$AA4C]      
$C1/AA42 0A          ASL A                   
$C1/AA43 0A          ASL A                   
$C1/AA44 0A          ASL A                   
$C1/AA45 0A          ASL A                   
$C1/AA46 0A          ASL A                   
$C1/AA47 A8          TAY                     
$C1/AA48 7B          TDC                     
$C1/AA49 99 8B 61    STA $618B,y[$00:618B]   
$C1/AA4C 4C 61 A8    JMP $A861  [$C5:A861]   
```