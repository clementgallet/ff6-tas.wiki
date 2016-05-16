### Early Narshe Exit

Things we can do when exiting Narshe early with Terra, Vicks and Wedge. Glitched characters are characters with the Terra sprite, generally level 0, not participating in any fight, but present for cutscenes. Having only glitched characters triggers an instant Game Over during a fight.

- Go to the snowfields in Narshe and trigger the Kefka at Narshe sequence. At the end you will be able to select a party between Cyan, Edgar, Sabin, Celes, Locke, Gau. All members are glitched.
- Go to Zozo and beat Dadaluma. You will have the option of composing your party among Terra, Cyan, Edgar, Sabin, Vicks, Wedge, Celes, Locke. Celes takes the mandatory 4th slot, and Locke is placed in a glitched 5th slot. If you choose less that 4 members, you can make Locke appear in the party by freeing the 4th slot and trigger a menu update. All party members are glitched.
- Go to the Imperial Camp to trigger the Doma episode. Either exit after Cyan has beaten Leader (+glitched Cyan in party) or do the entire Imperial Camp (+playable Cyan and glitched Sabin)
- Recruit Shadow in Kohlingen
- Infiltrate the Magitek Factory until after Number 024
- Go to the Cave of the Sealed Gate, and open the Gate. Then go to Vector and do the banquet. Then ship to Thamasa. Game will softlock when talking to Strago.

From WoR World Map:

- Go to Tzen and recruit Sabin
- Go to the Colosseum
- Save Cid (does not give Celes in the party)
- Enter Narshe, and go up past the Snowfields to fight Tritoch and enter Umaro's Cave
- Enter Narshe by the secret passage and recruit Mog

Things that softlocks

- Go to Arvis's house in Narshe. Both doors are locked.
- Talking to Edgar in Figaro Castle
- Enter Sabin's house without Sabin
- Talking to Shadow in South Figaro
- Talking to Vargas without Locke and/or Edgar
- Talking to Banon in Returners Hideout without the required characters
- Talking to Shadow in front of the Old Man house
- Enter Phantom Train without Sabin or Cyan
- Jump in the waterfall without Sabin or Cyan
- Take the ship in Nikeah without Sabin and/or Cyan
- Enter Doma (even with Cyan)
- Cid cutscene in the Magitek Factory
- Trying to ship from Albrook (need to enter the port from WoR Albrook)
- Meet Gau in the WoR Veldt. He is untargetable and we cannot escape the fight
- Save Shadow in the Cave of the Veldt. You won't be able to exit Strago's House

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

### Route A: Kefka/Phantom

1. Reach the first save point and save (no reset) on slot 3. Escape Narshe by saving again, only up to address `$1F64`, leaving the rest at value 0. By reloading the save, you will appear in the WoB World Map (id `0000`) at the coordinates specified by uninitialized RAM (TBD which coordinates are optimal).

2. Go to Narshe, buy Sprint Shoes and other necessary equipment (Earrings? Wall Ring? Magus Hat?), go up to the snowfield and beat Kefka. After the fight, take Sabin and Cyan, and leave Narshe on coord X=0F. Save on slot 3 and reset after `$1FC0` has been written.

3. Go to Kohlingen and recruit Shadow, without triggering any fight

4. Reach Vector, and enter Magitek Factory until the save file behind Ifrit. Save on slot 3 and reset after `1F65` has been written.

5. Go to Phantom Train from the Forest exit, and go to the first save point. Save on slot 3 and reset after `1F64` has been written.

6. Load save slot 3 (Cave to the Ancient Castle), take the Gold Hairpin and ACE

Still to be determined:
- Kefka fight:
-- Heal at the Narshe bucket to remove Magitek status, use Terra's DA (with Earrings/Magus Hat/LVLup?)
-- Use TekMissile (with Earrings/Magus Hat/LVLup?)
-- Use TekMissile and Black Belt for DA (buying BB at Tzen meaning Magitek Factory before Kefka?)
- What coords to choose from uninitialized RAM?
- How to move quickly to Vector or Phantom Train. From Narshe, it requires several resets and much walking. Maybe take a chocobo?

### Route B: WoR/Umaro

1. Reach the first save point and escape Narshe.

2. Go to Kohlingen and recruit Shadow (or just rename him)

3. Reach Vector, and enter Magitek Factory until the save file behind Ifrit. Save on slot 3 and reset after `1F65` has been written.

4. Go to Narshe, go up to the snowfield. Save on slot 3 and reset after `1F64` has been written.

5. Load save slot 3 (Gogo's Lair), and exit to the WoR World Map

6. Warp close to Narshe and enter from WoR. Beat Tritoch and enter Umaro's Lair. Grab X-Ether and ACE

### Route C: Imperial/Phantom

1. Reach the first save point and escape Narshe.

2. Go to Kohlingen and recruit Shadow (or just rename him)

3. Reach Vector, and enter Magitek Factory until the save file behind Ifrit. Save on slot 3 and reset after `1F65` has been written.

4. Go the Imperial Camp and do the entire script until the end, where you get Cyan and Sabin in the team.

5. Go to Phantom Train from the Forest exit, and go to the first save point. Save on slot 3 and reset after `1F64` has been written.

6. Load save slot 3 (Cave to the Ancient Castle), take the Gold Hairpin and ACE

### Route D: Tzen/Phantom

Same as Route C except do half of Imperial Camp until you get Cyan, then exit. Reach WoR like in route B and go to Tzen WoR. Get Sabin here. Go the Phantom Train.

### Route E: Zozo/Phantom

Same as Route C except do Zozo instead of Imperial Camp to get Cyan and Sabin