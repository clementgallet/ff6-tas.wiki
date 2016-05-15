### ACE Items

Getting one of the following items: X-Ether, Charm Bangle, Gold Hairpin and Czarina Ring, can lead to ACE on the JP version. Using sub-frame reset, we can get one of these items much quicker than planned.

Here is the locations of each item:
```
Czarina Ring:
- Drop from Air Force -- IAF WoB
- Shop in Nikeah WoR, South Figaro WoR, Jidoor WoR and Thamasa WoR

Gold Haipin:
- Lone Wolf -- Narshe WoB post airship
- Chest in Mt Zozo (WoR)
- Chest in Ancient Castle (WoR)
- Bet Crystal Orb at the Colosseum (WoR)

Charm Bangle:
- Price at Vector Banquet (WoB)
- Bet Snow Muffler at the Colosseum (WoR)

X-Ether:
- Steal from Laser Gun -- IAF WoB
- Chest in Umaro's Cave (WoR)
- Chest in Ancient Castle (WoR)
- Treasure from Locke (WoR)
```

### Current route

1. Reach the first save point and save (no reset) on slot 3. Escape Narshe by saving again, only up to address `$1F64`, leaving the rest at value 0. By reloading the save, you will appear in the WoB World Map (id `0000`) at the coordinates specified by uninitialized RAM (TBD which coordinates are optimal).

2. Go to Kohlingen and recruit Shadow.

3. Go to Narshe, buy Sprint Shoes, go up to the snowfield and beat Kefka. After the fight, take Sabin and Cyan (and Shadow?), and leave Narshe on coord X=0F. Save on slot 3 and reset after `$1FC0` has been written.

4. Reach Vector, and enter Magitek Factory until the save file behind Ifrit. Save on slot 3 and reset after `1F65` has been written.

5. Go to Phantom Train from the Forest exit, and go to the first save point. Save on slot 3 and reset after `1F64` has been written.

6. Load save slot 3, take the Gold Hairpin and ACE

Still to be determined:

- What coords to choose from uninitialized RAM?
- How to move quickly to Vector or Phantom Train. From Narshe, it requires several resets and much walking. Maybe take a chocobo and manage to keep it across savefile?
- Also, we could actually use boats to move quickly between towns!
- Steps 2-4 can be done in different orders, the only constraint is: no battle after Kefka at Narshe without Shadow.

### Alternate routes

- Go to the Imperial Camp and follow the script until the end. You will now have Cyan and Sabin in the team, so you can go to the Phantom Train without doing Kefka at Narshe.
- Go to Kefka at Narshe, use the Save Point to warp to Gogo's Lair. Exit using the pillar to be on the WoR World Map. Reach Narshe from the WoR, beat Tritoch to access Umaro's Lair and grab the X-Ether.