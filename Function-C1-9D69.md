- I don't really understand what is PER
- The following is like [[Function C1 9D74]]

```
$C1/9D69 EC 99 3B    CPX $3B99  [$00:3B99]   A:0010 X:0004 Y:0000 P:eNVMxdIzc
$C1/9D6C 62 E8 C8    PER $C8E8  [$6657]      A:0010 X:0004 Y:0000 P:eNVMxdIzc
$C1/9D6F C0 08 00    CPY #$0008              
$C1/9D72 D0 F2       BNE $F2    [$9D66]      
$C1/9D74 A5 10       LDA $10    [$00:1310]   
$C1/9D76 29 03       AND #$03
...
```
