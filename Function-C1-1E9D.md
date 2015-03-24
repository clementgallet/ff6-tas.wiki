- Might break the stack

```
$C1/1E9D D0 F4       BNE $F4    [$1E93]      
$C1/1E9F E6 10       INC $10    [$00:1310]   
$C1/1EA1 FA          PLX                     
$C1/1EA2 E8          INX                     
$C1/1EA3 E8          INX                     
$C1/1EA4 E0 0C 00    CPX #$000C              
$C1/1EA7 D0 CC       BNE $CC    [$1E75]      
$C1/1EA9 7B          TDC                     
$C1/1EAA AA          TAX                     
$C1/1EAB 46 24       LSR $24    [$00:1324]   
$C1/1EAD 90 43       BCC $43    [$1EF2]      
$C1/1EAF BD 93 80    LDA $8093,x[$00:8097]   
$C1/1EB2 4A          LSR A                   
$C1/1EB3 4A          LSR A                   
$C1/1EB4 4A          LSR A                   
$C1/1EB5 85 14       STA $14    [$00:1314]   
$C1/1EB7 BD 9F 80    LDA $809F,x[$00:80A3]   
$C1/1EBA 4A          LSR A                   
$C1/1EBB 4A          LSR A                   
$C1/1EBC 4A          LSR A                   
$C1/1EBD 85 16       STA $16    [$00:1316]   
$C1/1EBF BD FF 80    LDA $80FF,x[$00:8103]   
$C1/1EC2 85 10       STA $10    [$00:1310]   
$C1/1EC4 BD 00 81    LDA $8100,x[$00:8104]   
$C1/1EC7 85 12       STA $12    [$00:1312]   
$C1/1EC9 BD CF 80    LDA $80CF,x[$00:80D3]   
$C1/1ECC 18          CLC                     
$C1/1ECD 69 03       ADC #$03                
$C1/1ECF 0A          ASL A                   
$C1/1ED0 0A          ASL A                   
$C1/1ED1 85 22       STA $22    [$00:1322]   
$C1/1ED3 BD D0 80    LDA $80D0,x[$00:80D4]   
$C1/1ED6 05 22       ORA $22    [$00:1322]   
$C1/1ED8 09 03       ORA #$03                
$C1/1EDA 85 19       STA $19    [$00:1319]   
$C1/1EDC BF 16 C4 C2 LDA $C2C416,x[$C2:C41A] 
$C1/1EE0 85 26       STA $26    [$00:1326]   
$C1/1EE2 BF 17 C4 C2 LDA $C2C417,x[$C2:C41B] 
$C1/1EE6 85 27       STA $27    [$00:1327]   
$C1/1EE8 A0 02 00    LDY #$0002              
$C1/1EEB B1 26       LDA ($26),y[$00:0000]   
$C1/1EED 85 18       STA $18    [$00:1318]   
$C1/1EEF 20 5B 1F    JSR $1F5B  [$C5:1F5B]   
$C1/1EF2 E8          INX                     
$C1/1EF3 E8          INX                     
$C1/1EF4 E0 0C 00    CPX #$000C              
$C1/1EF7 D0 B2       BNE $B2    [$1EAB]      
$C1/1EF9 60          RTS                     
```