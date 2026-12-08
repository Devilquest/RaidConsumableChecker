<div align="center">

# Raid Consumable Checker

**Raid consumable tracker for World of Warcraft Vanilla 1.12 with inventory counts, buff timers, and in-game configuration.**

[![Version](https://img.shields.io/badge/version-2.1.0-blue.svg)](#changelog)
[![License: MIT](https://img.shields.io/badge/License-MIT-f59e0b.svg)](LICENSE)
![WoW Version](https://img.shields.io/badge/WoW-1.12.x-orange.svg)

</div>

---

## Table of Contents
- [About the Project](#about-the-project)
- [Key Features](#key-features)
- [Installation](#installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Advanced Customization](#advanced-customization)
- [Troubleshooting](#troubleshooting)
- [Requirements](#requirements)
- [Known Limitations](#known-limitations)
- [Credits & Contact](#credits-and-contact)
- [Changelog](#changelog)
- [License](#license)

---

## About the Project

Raid Consumable Checker is a standalone World of Warcraft Vanilla (1.12.x) addon that displays raid consumables and tracked buffs in a single categorized window. It tracks bag counts against configured targets, monitors active buff durations with color-coded borders, supports clicking icons to consume items, and provides an in-game configuration menu for managing items and categories without editing Lua files.

---

## Key Features
- **In-Game Configuration**: Add, edit, reorder, and delete consumables and categories from an in-game menu without manual file editing.
- **Visual Inventory Tracking**: Displays all configured raid consumables in one organized window.
- **Real-Time Buff Monitoring**: Uses color-coded borders to indicate buff status:
  - **Green**: Buff active with more than 5 minutes remaining.
  - **Orange**: Buff active with less than 5 minutes remaining (warning).
  - **Red**: Buff not active.
  - **Black**: Items without buff tracking (instant-effect items such as healing or mana potions).
- **Buff Time Display**: Shows remaining time for active buffs (e.g., `"45m"`, `"2h"`).
- **Item Counter**: Displays current/required count for each consumable (e.g., `"5/10"`).
- **Click to Use**: Left-clicking any configured consumable uses it from bags.
- **Overwrite Confirmation**: Prompts for confirmation before using a consumable when the buff is already active.
- **Organized Categories**: Groups consumables into customizable categories.
- **Dynamic UI**: Updates the window layout and icons when settings change without requiring `/reload`.
- **Weapon Enchant Tracking**: Supports temporary main-hand weapon enchants (Wizard Oil, Rogue Poisons, Sharpening Stones, and similar effects).
- **Data Migration**: Imports legacy `v1.x` settings from `RaidConsumableChecker_Data.lua` on first load.

---

## Installation

### Method 1: Direct Download (Recommended)
1. Click the **`<> Code`** button at the top of the repository page.
2. Select **Download ZIP**.
3. Extract the ZIP file.
4. Rename the folder from `RaidConsumableChecker-main` to `RaidConsumableChecker` (if needed).
5. Move the `RaidConsumableChecker` folder to `World of Warcraft/Interface/AddOns/`.
6. Restart WoW or type `/reload` in-game.

### Method 2: Git Clone
Navigate to the WoW installation folder's `Interface/AddOns/` directory and run:
```bash
git clone https://github.com/Devilquest/RaidConsumableChecker.git
```

### Verification
After installation, the folder structure should match:
```text
World of Warcraft/
└── Interface/
    └── AddOns/
        └── RaidConsumableChecker/
            ├── Core/
            │   ├── RaidConsumableChecker_Buffs.lua
            │   ├── RaidConsumableChecker_Config.lua
            │   ├── RaidConsumableChecker_Core.lua
            │   └── RaidConsumableChecker_UI.lua
            ├── RaidConsumableChecker.toc
            └── RaidConsumableChecker_Constants.lua
```

**Common Issues:**
- **Incorrect (too nested)**: `AddOns/RaidConsumableChecker-main/RaidConsumableChecker/`
- **Correct**: `AddOns/RaidConsumableChecker/`

---

## Usage

### Commands
- `/rcc`: Toggle the Raid Consumable Checker window.
- `/raidcheck`: Alternative command to toggle the window.
- `/consumables`: Alternative command to toggle the window.

*Tip: Create a macro containing `/rcc` and drag it to an action bar for quick access.*

### Interface Controls

**Window Interactions:**
- **Left Click on Item**: Use the consumable.
- **Hover over Item**: View tooltip with item details, buff status, and description.
- **Drag Title Bar**: Move the window.
- **Click `X` Button**: Close the window.
- **Config Button**: Open the in-game settings menu.

**Visual Indicators:**
- **Item Border Colors**:
  - **Green**: Buff active (`>5` minutes remaining).
  - **Orange**: Buff expiring soon (`<5` minutes remaining).
  - **Red**: Buff not active.
  - **Black**: No buff to track (instant-effect items).
- **Item Counter (bottom of icon)**: Current inventory / Required amount.
  - **Green**: Sufficient quantity in bags.
  - **Red**: Below required quantity.
- **Buff Timer (center of icon)**: Time remaining on active buffs.

**Runtime Behavior:**
- Scans buffs every 2 seconds while the window is open.
- Updates inventory counts when items are looted or used.
- Displays a confirmation dialog to prevent accidental buff overwrites.
- Displays a question mark icon for missing or invalid item icons.

---

## Configuration

### In-Game Menu

Click the **Config** button in the main window to open the management menu without editing Lua files.

**Menu Capabilities:**
- **Manage Items**: Add, edit, or delete raid consumables, set required counts, and link them to buffs.
- **Manage Categories**: Create groups such as `"Flasks"`, `"Potions"`, or `"Raid Buffs"`.
- **Reorder**: Use the **Up** and **Down** buttons to control the display order of items and categories. Moving a category moves all items within it as a block.
- **Icon Preview**: Previews the icon while typing its name (e.g., `INV_Potion_77`).
- **Keyboard Navigation**: Press `Tab` and `Shift + Tab` to cycle focus across active form fields (disabled fields are skipped).

---

### Reference: Configuration Fields

| Field | Necessity | Description |
| :--- | :---: | :--- |
| **Type** | Essential | **Consumable** (physical item) vs. **Buff** (class buff). Selecting *Buff* disables inventory-related fields. |
| **Item Name** | Essential | Exact name of the item in bags. **Required for click-to-use and inventory counts.** Disabled for *Buff* type. |
| **Display Name** | Optional | Custom label for the UI (falls back to Item Name or Buff Name if left empty). |
| **Buff Name(s)** | Essential | Name(s) of the buff to track. Accepts one or more comma-separated names (e.g., `Arcane Intellect, Arcane Brilliance`) or `EQUIPPED_WEAPON`*. **Required for buff tracking.** |
| **Required Count** | Optional | Target quantity to carry. If empty or `0`, the counter is hidden. Disabled if *Type* is **Buff**. |
| **Item ID** | Optional | Reference only (not used at runtime). Disabled if *Type* is **Buff**. |
| **Icon Name** | Essential | Client icon name (e.g., `INV_Potion_01`). Missing or invalid names fall back to a question mark icon. |
| **Description** | Optional | Extra text shown in tooltips. |

> **\* Special Keyword `EQUIPPED_WEAPON`:**
> Temporary enchants such as **Wizard Oils**, **Mana Oils**, **Sharpening Stones**, and **Rogue Poisons** appear in WoW as buffs matching the name of the equipped weapon. With this keyword, the addon searches for an active buff matching the currently equipped **Main Hand** weapon.
> - The border turns **Green** when an enchant is active and **Orange** when less than 5 minutes remain.

### Understanding Item Types

Toggle between **Consumable** and **Buff** at the top of the item configuration form:

- **Consumable (Default)**: Physical items carried in bags (Flasks, Potions, Food). All fields are enabled.
- **Buff**: Class buffs or auras (Arcane Intellect, Mark of the Wild, Power Word: Fortitude, etc.).
  - *Item Name*, *Required Count*, and *Item ID* are disabled (grayed out).
  - The inventory counter is hidden in the main UI.

> **Auto-Correction**: Saving an entry as *Consumable* with an empty *Item Name* and a *Required Count* of `0` converts it to **Buff** to keep the UI clean.

> **Note**: Saving an item requires at least an **Item Name** or a **Buff Name**. Providing an **Icon Name** avoids the default question mark fallback.

### Reference: Category Fields

| Field | Necessity | Description |
| :--- | :---: | :--- |
| **Category Name** | Essential | Display title for the section (e.g., `"Main Elixirs"`). |
| **Dashes** | Optional | Number of dashes (`--`) rendered in the UI header line. Default is `20`. |

---

### Dynamic Naming Priority

The label displayed below each icon is resolved in the following order:

1. **Display Name**: Shown whenever populated.
2. **Item Name**: Used when *Display Name* is empty.
3. **Buff Name**: Used when both *Display Name* and *Item Name* are empty (such as class buffs like Arcane Intellect or Power Word: Fortitude).
   - *Note: When multiple buffs are listed (e.g., `Arcane Intellect, Arcane Brilliance`), the first name in the list is used as the label.*

---

### Example Configurations

#### 1. Standard Consumable (Tracks Item & Buff)
*Example: Flask of Supreme Power*
- **Item Name**: `Flask of Supreme Power`
- **Display Name**: *(Optional)*
- **Buff Name**: `Supreme Power`
- **Required Count**: `1`
- **Item ID**: *(Optional)*
- **Icon Name**: `INV_Potion_41`
- **Result**: Displays bag count for flasks and sets the border to Green, Orange, or Red based on buff status.

#### 2. Instant Item (Tracks Item Only)
*Example: Major Healing Potion*
- **Item Name**: `Major Healing Potion`
- **Display Name**: *(Optional)*
- **Buff Name**: *(Leave Empty)*
- **Required Count**: `10`
- **Item ID**: *(Optional)*
- **Icon Name**: `INV_Potion_54`
- **Result**: Displays potion bag count; border stays Black because no buff is tracked.

#### 3. Weapon Enchant (Oil / Stone / Poison)
*Example: Wizard Oil*
- **Item Name**: `Wizard Oil`
- **Display Name**: *(Optional)*
- **Buff Name**: `EQUIPPED_WEAPON`
- **Required Count**: `5`
- **Item ID**: *(Optional)*
- **Icon Name**: `INV_Potion_104`
- **Result**: Tracks oil count in bags while monitoring the main-hand weapon enchant on the border.

#### 4. Class Buff (Tracks Buff Only)
*Example: Mage Intellect*
- **Item Name**: *(Leave Empty)*
- **Display Name**: `Mage Intellect`
- **Buff Name**: `Arcane Intellect, Arcane Brilliance`
- **Required Count**: *(Leave Empty)*
- **Item ID**: *(Leave Empty)*
- **Icon Name**: `SPELL_Holy_Magicalsentry`
- **Result**: Displays `Mage Intellect` as the label, hides the inventory counter, and tracks whether either the single-target or group Intellect buff is active.

---

### Tips for Finding Information
- **Icon Names**: Look up items on [Wowhead Classic](https://www.wowhead.com/classic/). Only the short icon name is needed (e.g., `INV_Potion_41`) rather than the full texture path.
- **Buff Names**: Must match **exactly** as displayed in the in-game buff bar tooltip. Hover over an active buff to verify spelling; some items grant buffs with different names (e.g., `"Troll's Blood Potion"` grants `"Regeneration"`).
- **Weapon Enchants**: Enter `EQUIPPED_WEAPON` in the **Buff Name** field to track Wizard Oil and similar temporary weapon enchants.

---

### Common Configuration Mistakes

**Incorrect Buff Name (Case-Sensitive):**
- `supreme power` (Wrong: lowercase)
- `Supreme Power` (Correct: exact match with in-game tooltip)

**Missing Underscores in Icon Names:**
- `INV Potion 41` (Wrong: spaces)
- `INV_Potion_41` (Correct: exact internal icon name)

**Incorrect Item Name (Click-to-Use):**
- `major healing potion` (Wrong: case mismatch)
- `Major Healing Potion` (Correct: exact match with bag item name)

**Adding Buff Tracking to Instant Items:**
- Instant potions such as Healing or Mana potions do not grant a buff. Entering a **Buff Name** keeps the border red; leave **Buff Name** empty for instant items.

---

## Advanced Customization

Colors, fonts, window dimensions, and timing constants can be modified in `RaidConsumableChecker_Constants.lua`. Each setting includes inline comments.

**Common advanced customizations:**
- Border colors for different buff states.
- Text colors for inventory counts.
- Font sizes and font files.
- Window padding and spacing.
- Buff scan interval (`BUFF_SCAN_INTERVAL`).
- Warning threshold (`BUFF_WARNING_THRESHOLD`, when the orange border appears).

*Warning: Only edit `RaidConsumableChecker_Constants.lua` when comfortable with Lua.*

### Data Migration
When upgrading from `v1.x`, the addon migrates existing entries from `RaidConsumableChecker_Data.lua` (if present) into the in-game storage system on first login:
- **Legacy Support**: Preserves existing custom lists without manual re-entry.
- **Saved Variables**: Once migrated, all changes persist in `WTF/Account/[AccountName]/SavedVariables/RaidConsumableChecker.lua`.

---

## Troubleshooting

**The window does not appear:**
- Check if the addon is enabled in the AddOns menu at character selection.
- Run `/reload` to refresh the UI.
- Verify folder structure: `Interface/AddOns/RaidConsumableChecker/`.

**Items show question mark icons:**
- Indicates an invalid or missing icon name. Verify the icon name on Wowhead Classic.
- Question marks are intentional fallbacks; the addon still functions.

**Buff tracking is not working:**
- Verify **Buff Name** matches the exact in-game tooltip (hover over the buff bar).
- Case-sensitive: `"Supreme Power"` != `"supreme power"`.
- For weapon enchants, use the special keyword `EQUIPPED_WEAPON`.

**Item counter shows wrong amount:**
- Verify **Item Name** matches the exact bag item name (case-sensitive).
- Open and close bags to trigger an inventory update.
- Run `/reload` to force a full refresh.

**Click to use does not work:**
- Confirm the exact case-sensitive **Item Name** is entered in the configuration menu.
- For buff-only entries (such as Mage Intellect), leave **Item Name** empty.

**Window position resets:**
- Position is saved in `SavedVariables`.
- Exit the game properly (avoid `Alt+F4`) so settings flush to disk.
- `/reload` preserves the saved position.

**Borders are always black:**
- Expected for entries without a **Buff Name** (instant-effect items).
- If buff tracking is expected, verify **Buff Name** is entered accurately in the configuration menu.

**Confirmation dialog appears when using an item:**
- Intentional safeguard against accidental buff overwrites.
- Click **Yes** to use the item anyway, or **No** to cancel.

---

## Requirements
- **Game Version**: World of Warcraft 1.12.x (Vanilla).
- **Dependencies**: None (standalone addon).

---

## Known Limitations
- Compatible only with World of Warcraft Vanilla 1.12.x.
- Buff names must match exact in-game spelling and capitalization.
- Weapon enchant tracking supports main-hand weapons only.
- Window must be open for buff scanning to run (performance optimization).
- No support for tracking multiple stacks of the same buff.

---

## Credits & Contact <a id="credits-and-contact"></a>

### Authors
- **Devilquest** - *Lead Developer* - [@devilquest](https://github.com/devilquest)

### Related Projects
- **[MageUtility](https://github.com/Devilquest/MageUtility)**: WoW 1.12 interface for Mage teleports, portals, and mana gems.
- **[VendorPriceScan](https://github.com/Devilquest/VendorPriceScan)**: WoW 1.12 addon for scanning and storing item vendor prices.
- **[AHPriceChecker](https://github.com/Devilquest/AHPriceChecker)**: WoW 1.12 addon that highlights Auction House buyouts below vendor sell price.
- **[AHPriceMemory](https://github.com/Devilquest/AHPriceMemory)**: WoW 1.12 addon that remembers and auto-fills Auction House prices per item and stack size.

---

## Changelog

### [2.1.0]
- **Added**: Keyboard form navigation in the configuration UI.
  - **Tab focus cycling**: Forward focus cycling between EditBoxes using `Tab` and reverse cycling using `Shift + Tab`.
  - **Disabled field skipping**: Automatic skipping of disabled or grayed-out inputs during keyboard navigation.

### [2.0.0]
- **Added**: In-game configuration UI and legacy migration.
  - **Configuration menu**: In-game management for adding, editing, reordering, and deleting items and categories without `/reload`, launched via the main window **Config** button.
  - **Automatic data migration**: First-login migration from legacy `v1.x` `RaidConsumableChecker_Data.lua` files into `SavedVariables`.
  - **Shorthand icon paths**: Short icon name resolution (e.g., `INV_Potion_41`) with live icon preview.
- **Changed**: Core refactoring and database validation.
  - **Database integrity checks**: Improved initialization and core logic modularity.

### [1.1.0]
- **Added**: Buff-only tracking and display customization.
  - **Buff-only entries**: Support for entries without `itemName` or `requiredCount`, hiding inventory counters when `requiredCount` is omitted.
  - **Multi-buff table syntax**: Support for multiple buff names with multi-buff variant listing in tooltips.
  - **Display name priority**: Optional `displayName` field with priority fallback (`displayName` > `itemName` > `buffName`).

### [1.0.0]
- **Added**: Initial release.
  - **Visual consumable tracking**: Color-coded buff status borders, remaining buff time display, and real-time inventory counts.
  - **Click-to-use consumables**: Item usage from the window with active-buff overwrite confirmation.
  - **Layout and utilities**: Organized categories, dynamic window sizing, weapon enchant tracking, fallback icons, and three slash commands (`/rcc`, `/raidcheck`, `/consumables`).

---

## License
This project is licensed under the [MIT License](LICENSE).

Copyright &copy; 2026 Devilquest.

---

## Donations
**Donations are always greatly appreciated. Thank you for your support!**

<div align="center">
<a href="https://www.buymeacoffee.com/devilquest" target="_blank"><img src="https://i.imgur.com/RHHFQWs.png" alt="Buy Me A Dinosaur"></a>
</div>
