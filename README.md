
```text
      ██╗ █████╗  ██████╗██╗  ██╗████████╗██████╗ ██╗   ██╗
      ██║██╔══██╗██╔════╝╚██╗██╔╝╚══██╔══╝██╔══██╗╚██╗ ██╔╝
      ██║███████║██║      ╚███╔╝    ██║   ██████╔╝ ╚████╔╝ 
 ██   ██║██╔══██║██║      ██╔██╗    ██║   ██╔══██╗  ╚██╔╝  
 ╚█████╔╝██║  ██║╚██████╗██╔╝ ██╗   ██║   ██████╔╝   ██║   
  ╚════╝ ╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝   ╚═╝   ╚═════╝    ╚═╝   
```

# Terraria Modding Setup Guide

Created by **Jacxtby** — Step-by-step installation, backup, and mod list guide for modded Terraria (tModLoader — Calamity + Fargo's Souls + Thorium + QoL & Content mods).

---

## 1. Base Game Preparation

1. **Install** Game version **`1.4.6.1` a tModLoader version`2026.9.3.1`)**.
2. **Turn OFF** Automatic Updates:
   - Navigate to `C:\Program Files (x86)\Steam\steamapps\`
   - Right-click `appmanifest_105600.acf` > **Properties** > Check **Read-only** > **Apply** > **OK**.
   - Right-click `appmanifest_1281930.acf` > **Properties** > Check **Read-only** > **Apply** > **OK**.
3. **Create** User data directory in `Documents`:
   - Launch the game once, then exit to generate the default save folder.

---

## 2. Folder Structure & Backups

### 2.1 Create `BACKUP` Folder Structure
Create the following directory tree:
```text
BACKUP/
└── TERRARIA BACKUP/
    ├── STEAM/
    ├── DOCS/
    └── MODS/
```

### 2.2 Backup Vanilla Files & Workshop Content
- **Copy** your clean Game directory -> `BACKUP\TERRARIA BACKUP\STEAM`
- **Copy** your User data directory (`Documents\My Games\Terraria`) -> `BACKUP\TERRARIA BACKUP\DOCS`
- **Copy** the `1281930` folder from `C:\Program Files (x86)\Steam\steamapps\workshop\content` -> `BACKUP\TERRARIA BACKUP\MODS`

### 2.3 Create `MODDING` Folder Structure

Create the following directory tree:
```
MODDING/
└── TERRARIA MODDING/
    └── 1281930/
```

### 2.4 Setup Modding Directory

- **Copy** the `1281930` folder -> `MODDING\TERRARIA MODDING`
- **Copy** downloaded Mods -> `MODDING\TERRARIA MODDING\1281930`

---

## 3. Download & Install Mods (tModLoader)

| **#** | **Mod Name**                               | **Author**                         |
| ----- | ------------------------------------------ | ---------------------------------- |
| 1     | **absoluteAquarian Utilities**             | absoluteAquarian                   |
| 2     | **Achievement Mod**                        | metalkingpig                       |
| 3     | **Aether's Blessing: QoL**                 | BlockCrusader                      |
| 4     | **AlchemistNPC Lite**                      | Gregg / VVV101 et al.              |
| 5     | **Angler Shop**                            | NotLeon                            |
| 6     | **AutoTrash**                              | jopojelly                          |
| 7     | **Better Boss Health Bar**                 | not_UN_Owen maintained by Setnour6 |
| 8     | **Better Classes**                         | Battle Guy                         |
| 9     | **Better Zoom**                            | NotLeon                            |
| 10    | **Biome Titles**                           | Dice & Blooming Dragon             |
| 11    | **Bless of Ores**                          | KoKoNya                            |
| 12    | **Boss Bag Glows in inventory**            | -Cyril-                            |
| 13    | **Boss Checklist**                         | SheepishShepherd & jopojelly       |
| 14    | **Boss Cursor**                            | Kgoyo                              |
| 15    | **Bosses As NPCs**                         | Rijam                              |
| 16    | **Bosses Drop Bars**                       | FaceTheFox                         |
| 17    | **Bottomless Potions**                     | Firebird                           |
| 18    | **Boulders Immunity**                      | CraerSU                            |
| 19    | **Calamity - Fargo's Souls DLC**           | Javyz et al.                       |
| 20    | **Calamity Mod**                           | The Calamity Dev Team              |
| 21    | **Calamity Mod Infernum Mode**             | Lucille Karma                      |
| 22    | **Calamity Mod Music**                     | The Calamity Dev Team              |
| 23    | **Calamity Shop**                          | Enrique                            |
| 24    | **Calamity's Vanities**                    | YuH owned by Hypera                |
| 25    | **Can I Shimmer This? [CIST]**             | MutantWafflez (Terry)              |
| 26    | **Chad's Furniture Ported**                | Cabe Bedlam                        |
| 27    | **Chest Have More Stuff!**                 | phuder123                          |
| 28    | **Compatibility Checker**                  | JamzOJamz                          |
| 29    | **Consolaria**                             | RoA Gang                           |
| 30    | **Craftable infinite Health/Mana Potions** | Maeum                              |
| 31    | **Crystilium**                             | Graydee & Uzi                      |
| 32    | **Don't Break Tombstones**                 | PronoesPro                         |
| 33    | **Endless Ammo Bags**                      | UnVoicingCow                       |
| 34    | **Every Weapon is Craftable**              | KimitFrg777                        |
| 35    | **Expanded Inventory**                     | CoinPurse                          |
| 36    | **Fargo's Best of Both Worlds**            | Fargowilta                         |
| 37    | **Fargo's Enemy Modifiers**                | Fargowilta                         |
| 38    | **Fargo's Fallen Stars**                   | Fargowilta                         |
| 39    | **Fargo's Loot Bonus**                     | Fargowilta                         |
| 40    | **Fargo's Mutant Mod**                     | Fargowilta et al.                  |
| 41    | **Fargo's Souls Mod**                      | Fargowilta et al.                  |
| 42    | **Fargo's Music Mod**                      | Fargowilta et al.                  |
| 43    | **Heart Crystal & Life Fruit Glow**        | Chev                               |
| 44    | **Impact Library**                         | Seraph                             |
| 45    | **Industrial Pickaxes**                    | Crimsanity                         |
| 46    | **Lan's UI Lib**                           | Lanboost                           |
| 47    | **Lan's Unlimited Buff Slots**             | Lanboost                           |
| 48    | **Lan's Unlimited Pets**                   | Lanboost                           |
| 49    | **Loot Beams**                             | ChemAtDark                         |
| 50    | **Lucky Crates and Lucky Slimes!**         | Dev Lord                           |
| 51    | **LuiAFK Reborn**                          | miningcrack & TheBrutalSkull ^-^   |
| 52    | **LuiAFK Reborn DLC**                      | LuiAFK Reborn DLC Team             |
| 53    | **Luminance**                              | Lucille Karma                      |
| 54    | **Magic Builder**                          | GabsGoncs                          |
| 55    | **Max Stack Plus Extra**                   | RighteousRyan & NuovaPrime         |
| 56    | **Meteorite Spawner**                      | Cherry Bomb                        |
| 57    | **More Biome Chests**                      | Moo Moo                            |
| 58    | **More Boulders**                          | CraerSU                            |
| 59    | **More Endless Ammo**                      | HumanGamer                         |
| 60    | **More Pylons**                            | 承影_chengying                       |
| 61    | **More Terra Weapons**                     | not_UN_Owen                        |
| 62    | **More Traps**                             | redim_x                            |
| 63    | **More Zenith Items**                      | NoNumbersAvailable                 |
| 64    | **MrPlague's Authentic Races**             | MrPlague                           |
| 65    | **N Terraria Utilities**                   | Nakano15                           |
| 66    | **No More Items Stuck in Blocks**          | Cyrilly                            |
| 67    | **No More Missing Starter Items**          | Guard Boi                          |
| 68    | **No Pylon Restrictions**                  | Jacklz                             |
| 69    | **Ore Excavator**                          | CrazyContraption                   |
| 70    | **Ore Seeds**                              | SuperAndyHero                      |
| 71    | **Particle Library**                       | SnowyStarfall                      |
| 72    | **Pets Overhaul**                          | Pearlie                            |
| 73    | **Pets Overhaul: Calamity Addon**          | Pearlie                            |
| 74    | **Plentiful Ores**                         | valkyrienyanko                     |
| 75    | **Presents and Goodie Bags**               | HenryKado                          |
| 76    | **Q.O.L. 3000**                            | BlockCrusader                      |
| 77    | **Recipe Browser**                         | jopojelly                          |
| 78    | **Seasonal Event Toggle**                  | MythicPhoenixx                     |
| 79    | **Shorter Respawn Time**                   | jopojelly                          |
| 80    | **Spirit Classic**                         | Team Spirit                        |
| 81    | **Spooky Mod**                             | The Spooky Mod Team                |
| 82    | **Starter Bags**                           | RHM                                |
| 83    | **Stataria**                               | KQE                                |
| 84    | **Structure Helper**                       | ScalarVector                       |
| 85    | **Subworld Library**                       | John Snail                         |
| 86    | **The Shop Market**                        | Jacklz                             |
| 87    | **Thorium Mod**                            | DivermanSam & the Goons            |
| 88    | **Tianic's Custom Races**                  | Tianic                             |
| 89    | **Tile Functions Library**                 | Snek                               |
| 90    | **Torch God Tweaks**                       | direwolf420                        |
| 91    | **Travelling Merchant Sells More Items**   | tieeeeen1994                       |
| 92    | **Unlimited Crystals**                     | BlinDeex                           |
| 93    | **Useful NPCs**                            | Gortart & Lonely Star              |
| 94    | **{VSC Framework} Dialect**                | the pixelated Sign Painter         |
| 95    | **Where's My Items**                       | jopojelly & alienmist325           |
| 96    | **WiK's Weapon Scaling**                   | WIK & Suweeka                      |
| 97    | **Wing Slot**                              | abluescarab                        |
| 98    | **Wombat's General Improvements**          | Wombat                             |
| 99    | **Yagunmu Boss / Yharim Boss**             | Codex                              |
| 100   | **Starter Class**                          | Rafadesuyo                         |
| 101   | **Ore Processing Mod**                     | 20jonas02                          |
| 102   | **Stockable Shops**                        | GabeHasWon                         |
| 103   | **Auto Reforge**                           | Sad Onion                          |
| 104   | **Housing API**                            | the Path Of Terraria Team          |
| 105   | **Echoes of the Ancients**                 | RandomZachOfKindness et al.        |
| 106   | **Mount and Journey**                      | Qz                                 |
| 107   | **Exotic Life Fruits**                     | Moker                              |
| 108   | **Moon Heart Life Upgrade**                | PronoesPro                         |
| 109   | **Wing Slot Extra**                        | Aitherix                           |
| 110   | **Accessories+**                           | Destructor_Ben                     |
| 111   | **Mod of Headshots**                       | onlyenot                           |
| 112   | **Sunflower Lord**                         | PATJUST                            |
| 113   | **Teach The Angler to Fish**               | i aquito                           |
| 114   | **New Beginnings**                         | Team Spirit                        |
| 115   | **Terminal Cheat Mod**                     | LofkaMod                           |
| 116   | **Armed Zombies!**                         | LevitatingGT                       |
| 117   | **Pacifist Route**                         | GabeHasWon & Sivaexo               |
| 118   | **More Sentries**                          | GabeHasWon                         |
| 119   | **TY's Yoyo Redux**                        | Typhlosionater & stormytuna        |
| 120   | **Mod of Redemption**                      | Halm & Tied                        |
| 121   | **Bombus Apis**                            | SkippZz                            |
| 122   | **The Clicker Class**                      | DivermanSam et al.                 |
| 123   | **The Stars Above**                        | PaperLuigi                         |
| 124   | **FlameThrowers+**                         | Lil Chief                          |
| 125   | **Sharky**                                 | osmiumdust, LDAnvil                |
| 126   | **Infinite Minions**                       | Volt                               |
| 127   | **Mechanica**                              | MichaelZ                           |
| 128   | **Borderlands Death System ( Bordereal )** | Bordereal Studio                   |
| 129   | **Terraria Borderlands Mod**               | Cche3414                           |
| 130   | **Vaultaria**                              | Doctor Zeus                        |
| 131   | TerraPlayerBot                             | liyunfan1223                       |
