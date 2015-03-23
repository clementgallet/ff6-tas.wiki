- Again, JSR $78E1 is executing PLY and might break the stack

```
$C1/74BE 61 2D       ADC ($2D,x)
$C1/74C0 7D 61 2D    ADC $2D61,x
$C1/74C3 63 61       ADC $61,s
$C1/74C5 F0 18       BEQ $18    [$74DF]      
$C1/74C7 A9 01       LDA #$01                
$C1/74C9 8D 9E 7A    STA $7A9E  [$00:7A9E]   
$C1/74CC 20 E1 78    JSR $78E1  [$C5:78E1]   
$C1/74CF 90 0E       BCC $0E    [$74DF]      
$C1/74D1 8D 4D 7B    STA $7B4D  [$00:7B4D]   
$C1/74D4 9C 4E 7B    STZ $7B4E  [$00:7B4E]   
$C1/74D7 9C 4F 7B    STZ $7B4F  [$00:7B4F]   
$C1/74DA 8A          TXA                     
$C1/74DB 8D 9F 7A    STA $7A9F  [$00:7A9F]   
$C1/74DE 60          RTS                     
```