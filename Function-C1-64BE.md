- Apparently, does not much
- Does not break the stack

```
$C1/64BE A5 41       LDA $41
$C1/64C0 18          CLC                     
$C1/64C1 69 53       ADC #$53                
$C1/64C3 4C D7 63    JMP $63D7

$C1/63D7 C2 20       REP #$20                
$C1/63D9 91 53       STA ($53),y
$C1/63DB A5 55       LDA $55
$C1/63DD 91 51       STA ($51),y
$C1/63DF E2 20       SEP #$20                
$C1/63E1 C8          INY                     
$C1/63E2 C8          INY                     
$C1/63E3 60          RTS                     
```