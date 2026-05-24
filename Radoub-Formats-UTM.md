# UTM Format

UTM files store merchant/store blueprints using the GFF format with a high-level API.

---

## Overview

UTM (Universal Template Merchant) files define store templates for NWN modules. While UTM is technically a GFF file, Radoub.Formats provides a high-level API specifically for store data, making it easier to work with pricing, inventory panels, and buy/sell restrictions.

---

## Structure

```mermaid
flowchart TB
    UTM[UTM File] --> Identity[Identity]
    UTM --> Pricing[Pricing]
    UTM --> Panels[Store Panels]
    UTM --> Restrictions[Buy Restrictions]
    Identity --> Name[ResRef, Tag, LocName]
    Pricing --> Markup[MarkUp/MarkDown]
    Pricing --> Gold[StoreGold, MaxBuyPrice]
    Pricing --> BM[BlackMarket Settings]
    Panels --> P0[Panel 0: Armor]
    Panels --> P1[Panel 1: Misc]
    Panels --> P2[Panel 2: Potions]
    Panels --> P3[Panel 3: Rings]
    Panels --> P4[Panel 4: Weapons]
    Restrictions --> WillBuy[WillOnlyBuy]
    Restrictions --> WontBuy[WillNotBuy]
```

### Identity fields

| Property | Type | Description |
|----------|------|-------------|
| ResRef | string | Blueprint filename (max 16 chars) |
| Tag | string | Store tag (max 32 chars) |
| LocName | CExoLocString | Store name (localized) |
| Comment | string | Designer comment |
| PaletteID | byte | Toolset palette ID |

### Pricing fields

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| MarkDown | int | 50 | Buy price % (what store pays player) |
| MarkUp | int | 150 | Sell price % (what player pays store) |
| StoreGold | int | -1 | Store's gold (-1 = infinite) |
| MaxBuyPrice | int | -1 | Max price store pays (-1 = no limit) |
| IdentifyPrice | int | 100 | Cost to identify (-1 = unavailable) |

**Pricing example**:
- Item base value — 100 gold
- MarkUp = 150 — Player pays 150 gold to buy
- MarkDown = 50 — Player receives 50 gold when selling

### Black market fields

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| BlackMarket | bool | false | Store buys stolen items |
| BM_MarkDown | int | 25 | Buy price % for stolen items |

### Script fields

| Property | Description |
|----------|-------------|
| OnOpenStore | Script when store opens |
| OnStoreClosed | Script when store closes |

---

## Store panels

Stores have 5 inventory panels:

| Panel ID | Constant | Description |
|----------|----------|-------------|
| 0 | StorePanels.Armor | Armor items |
| 1 | StorePanels.Miscellaneous | Miscellaneous items |
| 2 | StorePanels.Potions | Potions and scrolls |
| 3 | StorePanels.RingsAmulets | Rings and amulets |
| 4 | StorePanels.Weapons | Weapons |

### StorePanel

| Property | Type | Description |
|----------|------|-------------|
| PanelId | int | Panel ID (0-4) |
| Items | List\<StoreItem\> | Items in this panel |

### StoreItem

| Property | Type | Default | Description |
|----------|------|---------|-------------|
| InventoryRes | string | | Item blueprint ResRef |
| Infinite | bool | false | Infinite stock (never runs out) |
| Repos_PosX | ushort | 0xFFFF | Grid X position (toolset) |
| Repos_PosY | ushort | 0xFFFF | Grid Y position (toolset) |

---

## Buy restrictions

### WillOnlyBuy

List of base item types (baseitems.2da indices) the store will **exclusively** buy. Empty list means no restriction.

### WillNotBuy

List of base item types the store will **refuse** to buy.

**Example** — A weapons-only store might have:
- `WillOnlyBuy = [1, 2, 3, 4, ...]` (weapon base item indices)
- Or `WillNotBuy = [16, 17, 18, ...]` (armor, clothing indices)

---

## GFF field mapping

UTM files use these GFF fields:

**Root struct**:
- `ResRef` (CResRef) - Blueprint filename
- `Tag` (CExoString) - Store tag
- `LocName` (CExoLocString) - Store name
- `MarkDown` (INT) - Buy price percentage
- `MarkUp` (INT) - Sell price percentage
- `StoreGold` (INT) - Gold reserves
- `MaxBuyPrice` (INT) - Maximum buy price
- `IdentifyPrice` (INT) - Identify cost
- `BlackMarket` (BYTE) - Accepts stolen goods
- `BM_MarkDown` (INT) - Stolen goods buy price
- `OnOpenStore` (CResRef) - Open script
- `OnStoreClosed` (CResRef) - Close script
- `StoreList` (List) - Inventory panels
- `WillOnlyBuy` (List) - Allowed base items
- `WillNotBuy` (List) - Rejected base items
- `Comment` (CExoString) - Designer comment
- `PaletteID` (BYTE) - Toolset palette ID

**StoreList struct** (StructID = panel ID):
- Contains nested `ItemList` of store items

**Item struct**:
- `InventoryRes` (CResRef) - Item blueprint
- `Infinite` (BYTE) - Infinite stock flag
- `Repos_PosX`, `Repos_PosY` (WORD) - Grid position

---

## Usage in Radoub.Formats

### Reading

```csharp
using Radoub.Formats.Utm;

var utm = UtmReader.Read("nw_yourstore.utm");

// Identity
Console.WriteLine($"Store: {utm.LocName.GetDefault()}");
Console.WriteLine($"Tag: {utm.Tag}");

// Pricing
Console.WriteLine($"Markup: {utm.MarkUp}%");
Console.WriteLine($"Markdown: {utm.MarkDown}%");
Console.WriteLine($"Gold: {(utm.StoreGold == -1 ? "Infinite" : utm.StoreGold.ToString())}");

// Black market
if (utm.BlackMarket)
{
    Console.WriteLine($"Buys stolen goods at {utm.BM_MarkDown}%");
}

// Inventory by panel
foreach (var panel in utm.StoreList)
{
    string panelName = StorePanels.GetPanelName(panel.PanelId);
    Console.WriteLine($"\n{panelName} ({panel.Items.Count} items):");

    foreach (var item in panel.Items)
    {
        string stock = item.Infinite ? "(infinite)" : "";
        Console.WriteLine($"  {item.InventoryRes} {stock}");
    }
}

// Restrictions
if (utm.WillOnlyBuy.Count > 0)
{
    Console.WriteLine($"\nOnly buys: {string.Join(", ", utm.WillOnlyBuy)}");
}
if (utm.WillNotBuy.Count > 0)
{
    Console.WriteLine($"Won't buy: {string.Join(", ", utm.WillNotBuy)}");
}
```

### Writing

```csharp
using Radoub.Formats.Utm;

var utm = new UtmFile
{
    ResRef = "my_store",
    Tag = "my_store_tag",
    MarkUp = 120,      // 20% markup
    MarkDown = 60,     // 40% markdown
    StoreGold = 5000,  // Limited gold
    IdentifyPrice = 50
};

utm.LocName.SetString(0, "Bob's Weapon Emporium");

// Add weapons panel
var weaponsPanel = new StorePanel { PanelId = StorePanels.Weapons };
weaponsPanel.Items.Add(new StoreItem
{
    InventoryRes = "nw_wswls001",
    Infinite = true
});
weaponsPanel.Items.Add(new StoreItem
{
    InventoryRes = "nw_wswgs001",
    Infinite = true
});
utm.StoreList.Add(weaponsPanel);

// Add armor panel
var armorPanel = new StorePanel { PanelId = StorePanels.Armor };
armorPanel.Items.Add(new StoreItem
{
    InventoryRes = "nw_aarcl001",
    Infinite = false  // Limited stock
});
utm.StoreList.Add(armorPanel);

// Only buy weapons (refuse other items)
utm.WillNotBuy.AddRange(new[] { 16, 17, 18 }); // Armor types

// Write to file
byte[] buffer = UtmWriter.Write(utm);
File.WriteAllBytes("my_store.utm", buffer);
```

### Using GameDataService for 2DA lookups

```csharp
using Radoub.Formats.Services;
using Radoub.Formats.Utm;

using var service = new GameDataService();
var utm = UtmReader.Read("nw_yourstore.utm");

// Display buy restrictions with names
Console.WriteLine("Will not buy:");
foreach (int baseItemId in utm.WillNotBuy)
{
    string? itemName = service.Get2DAValue("baseitems", baseItemId, "Label");
    Console.WriteLine($"  {itemName ?? baseItemId.ToString()}");
}
```

---

## Round-trip support

UTM reader/writer supports round-trip editing:

```csharp
// Read
var utm = UtmReader.Read("input.utm");

// Modify pricing
utm.MarkUp = 100;  // No markup (fair prices!)
utm.MarkDown = 75;

// Add new item to weapons panel
var weaponsPanel = utm.StoreList.FirstOrDefault(p => p.PanelId == StorePanels.Weapons);
if (weaponsPanel != null)
{
    weaponsPanel.Items.Add(new StoreItem { InventoryRes = "special_sword", Infinite = false });
}

// Write
byte[] buffer = UtmWriter.Write(utm);
File.WriteAllBytes("output.utm", buffer);
```

---

## Implementation notes

### Panel struct IDs

Store panels use the GFF struct ID to identify the panel type. Panel 0 (Armor) has struct type 0, Panel 4 (Weapons) has struct type 4.

### Infinite stock

When `Infinite = true`, the item never depletes regardless of player purchases. Useful for "standard" inventory items. Limited stock items (`Infinite = false`) are removed when purchased.

### Pricing percentages

- MarkUp/MarkDown are percentages of the item's calculated value
- 100 = base price, higher = more expensive
- Store appraisal affects actual prices shown to player

### Black market

When `BlackMarket = true`, the store accepts items with the "Stolen" flag set. `BM_MarkDown` typically offers lower prices than `MarkDown` for regular items.

---

*Page freshness: 2026-05-24* <!-- verified no Utm/ parser changes since 2026-04-22 -->
