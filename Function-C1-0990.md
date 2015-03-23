- Could have been interesting, except that BRK breaks it all

```
$C1/0990 62 7B 8F    PER $8F7B  [$990E]
$C1/0993 41 21       EOR ($21,x)
$C1/0995 00 A9       BRK #$A9
$C1/0997 F5 8F       SBC $8F,x
$C1/0999 40          RTI
```