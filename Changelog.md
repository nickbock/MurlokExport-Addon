### 1.7.5
- Fixed the addon failing to load with a Lua error in Export.lua ("unexpected symbol near ','") in the most recent daily builds, after Murlok.io changed its data format. Update to the newest build to fix it.

### 1.7.4
- The Consumables panel at the Auction House is now part of Gorloc Consumables itself (version 1.1.0 or newer), so it also works without MurlokExport. Update Gorloc Consumables to keep the panel. The Consumables tab in MurlokExport is unchanged.

### 1.7.3
- Updated for patch 12.1.5
- Fixed an error at login, and the Consumables panel missing from the Auction House, when another addon loads the Auction House early

### 1.7.2
- The number next to each hero talent in the class list now shows how many of the spec's top 50 players play that hero talent, as on Murlok.io (for example 47 Lightsmith and 3 Herald of the Sun for Holy Paladin). Gear, talents and stats are still those of that hero talent's own top 50 players.

### 1.7.1
- The Consumables date now says what it is: the date of the Wowhead guide's last change. The recommendations are checked against the guides every week.
- At the Auction House, the button that reopens the Consumables panel is now a side tab on the edge of the Auction House window, like the tabs next to the quest log.

### 1.7.0
- New: Consumables. The recommended flasks, potions, food, weapon buffs, enchants and gems for each spec, from the Wowhead class guides. These are PvE recommendations, so they show with the Mythic+ list: on the Consumables tab in the compact view, or behind the Consumables button in the Equipment panel when maximized.
- New: at the Auction House, a Consumables panel lists what your current spec should buy, with how many you already have. Click an item to search for it.
- The recommendations come from Gorloc Consumables, a separate free addon: https://www.curseforge.com/wow/addons/gorloc-consumables
- A short "What's new" window now shows once after an update that brings something new.

### 1.6.2
- Simplified Chinese (zhCN) translation completed and corrected, thanks to 枫聖御雷

### 1.6.1
- Updated for patch 12.1
- Daily Murlok.io data updates resumed
- MurlokExport is now maintained by Tevoll. Big thanks to Alexandrix for creating the addon and handing it over.

### 1.6.0
- preview of traits before importing loadout string implemented

### 1.5.0
- Minor improvements added 
    - new Midnight traits are enabled and count statistic is shown
    - overlapping in traits frame resolved
- Now content for 2v2, 3v3, blitz and RBG PvP added
- Enchantment source item retrieval via wowhead
    - enchant_db stores now already retrieved source data

### 1.4.0
- New daemon hunter spec for Midnight added

### 1.3.0
- option to hide minimap button added
- position of minimap button saved in variables
- missing item effects added
- bug fix: all talent buttons reset in ME if a talent changed 

### 1.2.0
- Naming for "saved talent loadouts" according to mythic+ or solo pvp adapted. Name includes now selected mode.
- AddOn configuration added
    - Show only current character class/spec/hero talents
    - Maximized or minimized view
- Support for localization added
- Maximize/Minimize button added
- Equipment view shows now enchantment details and source item/spell for it
- Folders restructured

### 1.1.0
- Major code refactoring

### 1.0.0
- First release
