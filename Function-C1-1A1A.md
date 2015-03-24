- Should break the stack

```
$C1/1A1A 8D 71 43    STA $4371  [$00:4371]   
$C1/1A1D A6 36       LDX $36    [$00:1336]   
$C1/1A1F 8E 75 43    STX $4375  [$00:4375]   
$C1/1A22 A9 80       LDA #$80                
$C1/1A24 8D 0B 42    STA $420B  [$00:420B]   
$C1/1A27 AB          PLB                     
$C1/1A28 60          RTS                     
```