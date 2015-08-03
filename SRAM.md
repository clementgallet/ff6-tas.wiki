* 600-FFF : Data that is stored to Save-RAM
* 600-84F : Character data (592 bytes, 37 bytes each character)
* 600: Outside battle character Sprite set
* 601: Outside battle character Level adjustment factor (among other things)
* 602: Outside battle character Name (6 bytes)
* 608: Outside battle character unmodified Level
* 609: Outside battle character unmodified Current HP (2 bytes)
* 60B: Outside battle character unmodified Max HP (2 bytes)
* 60D: Outside battle character unmodified Current MP (2 bytes)
* 60F: Outside battle character unmodified Max MP (2 bytes)
* 611: Outside battle character XP (3 bytes)
* 614: Outside battle character Statuses (2 bytes)
* 616: Outside battle character Commands (4 bytes)
* 61A: Outside battle character Vigor
* 61B: Outside battle character Speed
* 61C: Outside battle character Stamina
* 61D: Outside battle character Magic Power
* 61E: Outside battle character Esper equipped
* 61F: Outside battle character Right hand
* 620: Outside battle character Left hand
* 621: Outside battle character Helmet
* 622: Outside battle character Armor
* 623: Outside battle character Relic 1
* 624: Outside battle character Relic 2
* (note that the above structure repeats for each character)
* 850-85F: Setup of current parties (16 bytes)
* 860-862: Gold (3 bytes)
* 863-865: Game Time (3 bytes)
* 866-868: Steps (3 Bytes)
* 869-968: Items possessed (256 bytes)
* 969-A68: Item quantities (256 bytes)
* A69-A6C: Espers possessed (4 bytes)
* A6D: Active party
* A6E-CF5: Percentage learned of spells by characters (54 spells X 12 characters = 648 bytes) (#$FF = known)
* CF6: Time Morph will last
* CF7: Known sword techs??
* CF8-D27: Sword tech names (48 bytes) (Seems to be a holdover from FF6j, I dunno)
* D28: BlitzList Sabin's blitzes. Each bit is a blitz; 1 is acquired, 0 isn't.
* D29-D2B: Known lores (3 bytes, 1 bit per lore)
* D2C-D4B: Known rages (32 bytes, 1 bit per rage)
* D4C: Known dances (1 bit for each dance)
* D4D: (Bit 7 = 1: Short command set, 6-4: Battle speed, 3 = 1: Wait battle mode, 2-0: Message speed)
* D4E: (Bit 7 = 1: Reequip empty, 6 = 1: Cursor memory, 5 = 1: Sound mono, 4 = 1: Gauge off, 3-0: Wallpaper)
* D4F-D53 : Not sure...
* D54: Config (Magic order, among other things)
* D55-D56: Font color
* D57-DC6: Colors for each wallpaper component (7 components X 8 wallpapers X 2 bytes each = 112 bytes)
* DC7: Number of saves (likely to be two bytes)
* DC9-DDC: List of 20 permanently-stored battle variables
* DD0: Bit 0 = Fanatics’ Tower
* DD1: Bit 2 = Morph Available
* DD3-DD4: Doom Gaze’s HP
* DD5: Battles fought with the cursed shield
* DDD-E1C: Monster formations beaten (to fight on veldt) (64 bytes)
* E1D-1E3F: (35 bytes which appear to be unused, at least in my save files)
* E40-E6F: Treasure chests opened (Only the first 33 bytes are known to be used)
* E70-E7F: Unused (at least all my save files have this filled with 55h, indicating that it is never disturbed [and I have a lot a save files])
* E80-F5F: Event bits
* F60: Map XY position (2 bytes)
* F62: Airship’s XY position (2 bytes)
* F64: Map zone
* F6D: RndCounter Acts just like 2.
* F6E: Danger counter for random battles
* F80: Song? (Needs verification)
* FA1: RNG index for random battles
* FA2: RNG index for random battle formation
* FA3: RNG offset for random battle formation
* FA4: RNG offset for random battles
* FA5: Veldt encounter pack
* FC2-FD1: Event words
* FF9 : Which monster is it
* FFE: SRAM Checksum (2 bytes)