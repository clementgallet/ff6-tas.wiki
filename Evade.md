For every call of `C2/5A83` when battle timer is incremented:
* if low byte of battle timer n is <= 10
  * manage entity number n
  * check if entity number n runs from combat (`C2/5AC9`)
* else
  * subtract 10 from n
  * call function n:
    * 1/ Enemy Roulette completion (`C2/5AFA`)
    * 2/ Increment time counters (`C2/5AFC`)
    * 3/ Nothing
    * 4/ Nothing
    * 5/ Nothing
    * 6/ Check if characters run (`C2/5B04`)

***

Per character abilty to run is set here:

```


C2/0EC2: BF B5 7C ED  LDA $ED7CB5,X  (character start level info)
C2/0EC6: 29 03        AND #$03
C2/0EC8: 49 03        EOR #$03
C2/0ECA: 1A           INC 
C2/0ECB: 1A           INC 
C2/0ECC: 8D DC 11     STA $11DC      (invert and add 2.  this gives you
                                      5 - (bottom two bits of Level byte) ,
                                      the amount to add to the character's
                                      "Run Success" variable.)

...

C2/28C9: A5 DC        LDA $DC ($11DC)
C2/28CB: 9D 71 3D     STA $3D71,X      (Amount to add to character's "Run Success" variable.  has range
                                        of 2 thru 5.  higher means that, on average, they can run away
                                        quicker from battle.)
```
