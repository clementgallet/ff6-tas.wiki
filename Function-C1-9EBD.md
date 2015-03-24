- We jumped in the middle of an instruction, so the first JSR is not intended.
- Might be interesting

```
$C1/9EBD 20 AB 60    JSR $60AB  [$C5:60AB]
$C1/9EC0 20 37 BC    JSR $BC37  [$C5:BC37]   
$C1/9EC3 20 54 BC    JSR $BC54  [$C5:BC54]   
$C1/9EC6 A5 12       LDA $12    [$00:1312]   
$C1/9EC8 80 05       BRA $05    [$9ECF]      
$C1/9ECA 20 37 BC    JSR $BC37  [$C5:BC37]   
$C1/9ECD A5 10       LDA $10    [$00:1310]   
$C1/9ECF 30 14       BMI $14    [$9EE5]      
$C1/9ED1 AA          TAX                     
$C1/9ED2 BD E0 7A    LDA $7AE0,x[$00:7AE4]   
$C1/9ED5 F0 09       BEQ $09    [$9EE0]      
$C1/9ED7 A9 10       LDA #$10                
$C1/9ED9 85 28       STA $28    [$00:1328]   
$C1/9EDB A9 40       LDA #$40                
$C1/9EDD 85 29       STA $29    [$00:1329]   
$C1/9EDF 60          RTS                     
```