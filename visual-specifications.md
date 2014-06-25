Range `D27000-D2777F` contains monster visual specifications (384 elements, 5 bytes each). The structure of this table is:

```
Monster Graphics Specifications:
$0000-$0001      Pointer to graphic data
$0002            Bit 7: Color depth (1: 16-bit, 0: 8-bit)
                 Bit 6: Bitmap size (1: large, 0: normal)
$0003            Palette index
$0004            Size template
```
