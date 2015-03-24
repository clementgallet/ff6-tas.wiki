- The MVP should write some values somewhere
- Lot of function calls

```
$C1/0202 0D 20 DC    ORA $DC20  [$00:DC20]   A:0010 X:0004 Y:0000 P:eNVMxdIzc
$C1/0205 44 20 51    MVP 51 20               A:0010 X:0004 Y:0000 P:eNVMxdIzc
$C1/0208 2F 20 CA 02 AND $02CA20
$C1/020C 20 96 44    JSR $4496  [$C5:4496]   
$C1/020F 22 F5 BE C2 JSL $C2BEF5[$C2:BEF5]   
$C1/0213 20 96 93    JSR $9396  [$C5:9396]   
$C1/0216 22 BA B3 C2 JSL $C2B3BA[$C2:B3BA]   
$C1/021A AD BF E9    LDA $E9BF  [$00:E9BF]   
$C1/021D D0 04       BNE $04    [$0223]      
$C1/021F 22 03 00 C2 JSL $C20003[$C2:0003]   
$C1/0223 7A          PLY                     
$C1/0224 FA          PLX                     
$C1/0225 6B          RTL                     
```