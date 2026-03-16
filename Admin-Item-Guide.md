# Admin Guide: Setting Up Your Auction Item Catalog

This guide walks through everything an auction administrator needs to know to build and manage the item catalog in AuctionKit — from adding a single item to bulk-importing an entire catalog via CSV.

---

## Table of Contents

1. [Navigating to Items](#1-navigating-to-items)
2. [The Items Catalog Overview](#2-the-items-catalog-overview)
3. [Adding a Single Item](#3-adding-a-single-item)
4. [Item Field Reference](#4-item-field-reference)
5. [Adding Item Photos](#5-adding-item-photos)
6. [Quick-Add Multiple Items at Once](#6-quick-add-multiple-items-at-once)
7. [Importing Items from a CSV File](#7-importing-items-from-a-csv-file)
8. [Editing an Existing Item](#8-editing-an-existing-item)
9. [Searching and Filtering Items](#9-searching-and-filtering-items)
10. [Managing Item Status](#10-managing-item-status)
11. [Exporting Your Catalog](#11-exporting-your-catalog)
12. [Tips & Best Practices](#12-tips--best-practices)

---

## 1. Navigating to Items

After opening your auction, click **Items** in the left-hand navigation sidebar. The badge next to "Items" shows the total number of items currently in the catalog.

```
┌─────────────────────┐
│ 🏠 Dashboard        │
│ 🏷️  Items      [20] │  ← Click here
│ 👥 Bidders      [8] │
│ 📡 Live Bidding     │
│ 💳 Checkout         │
│ 📊 Reports          │
│ ⚙️  Settings         │
└─────────────────────┘
```

> **Shortcut:** The breadcrumb at the top of every page (Auctions → Items) lets you navigate back to the auction list at any time.

---

## 2. The Items Catalog Overview

The Items page is your central hub for managing everything that will be up for bid.

### Grid View (default)

Each card displays:
- **Item photo** — the first uploaded image, or a tag icon if none is set
- **Category badge** and **Item Code** (e.g., `ITEM-001`)
- **Status pill** — `open` (green) or `closed` (grey)
- **Title** and short description excerpt
- **Donated By** donor credit
- **Starting Bid** → **Current Bid** and bid count
- **Fair Market Value (FMV)**
- **Buy Now** button (if a buy-now price is configured)
- **Action icons**: Edit ✏️ · Duplicate 📋 · Lock/Unlock 🔒 · Delete 🗑️

```
┌──────────────────────────────────────────────────────────────┐
│  Auction Items                 [Export CSV] [Import CSV]     │
│  Manage items available for bidding  [Add Multiple] [+Add]   │
│                                                              │
│  [🔍 Search items...]  [All Categories ▼]  [All Statuses ▼]  │
│                                          Clear   20 items ⊞≡ │
├──────────────────┬──────────────────┬──────────────────┤
│ 🏖️              │ 🎨              │ 🍽️              │
│ TRAVEL  001 open│ ART & COL 002 open│ DINING  003 open│
│ Weekend Beach   │ Watercolor       │ Private Chef    │
│ House Getaway   │ Painting—"Golden  │ Dinner for 8    │
│                 │ Hour"            │                  │
│ $500 → $500     │ $200 → $200      │ $300 → $300      │
│ FMV: $2,400     │ FMV: $1,200      │ FMV: $1,800      │
│ ✏️ 📋 🔒 🗑️       │ ✏️ 📋 🔒 🗑️       │ ✏️ 📋 🔒 🗑️       │
└──────────────────┴──────────────────┴──────────────────┘
```

### List View

Click the **≡** icon (top-right of the filter bar) to switch to a compact table view — useful when managing large catalogs. Each row shows the thumbnail, item code, title, category, status, starting bid, and action buttons.

Toggle back to grid view with the **⊞** icon.

---

## 3. Adding a Single Item

Click the **+ Add Item** button in the top-right corner of the page.

The **Add Auction Item** dialog appears with two sections:

**Top section — Details:**
```
┌─────────────────────────────────────────┐
│  Add Auction Item                       │
├─────────────────────────────────────────┤
│  Item Title *                           │
│  [ e.g. Weekend Getaway               ] │
│                                         │
│  Category          Donated By           │
│  [ e.g. Travel... ][ Donor name       ] │
│                                         │
│  Description                            │
│  ┌─ Heading ▼ ─ Sans Serif ▼ ─────────┐ │
│  │ B  I  U  A  ≡  ≡  ≡              │ │
│  │                                   │ │
│  │  (rich text editor)               │ │
│  └───────────────────────────────────┘ │
│                                         │
│  Starting Bid ($)   Bid Increment ($)   │
│  [     $50        ] [      $10        ] │
└─────────────────────────────────────────┘
```

**Lower section — Pricing & Photos:**
```
┌─────────────────────────────────────────┐
│  Item Code          Fair Market Value   │
│  [ ITEM-001       ] [                 ] │
│                                         │
│  Buy Now Price ($) (Bypasses bidding)   │
│  [                                    ] │
│                                         │
│  Online Bidding                    [●]  │
│  Allow bids through the platform.       │
│                                         │
│  Photos  Up to 5 — click a slot or      │
│  drag a photo                           │
│  ┌──────────┐  ┌──────────┐             │
│  │  📷      │  │  📷      │  ...        │
│  │ Click or │  │ Click or │             │
│  │  drag    │  │  drag    │             │
│  └──────────┘  └──────────┘             │
│                                         │
│        [Cancel]   [✓ Add Item]          │
└─────────────────────────────────────────┘
```

Fill in your fields and click **✓ Add Item** to save. The item is immediately added to the catalog in `open` status.

---

## 4. Item Field Reference

| Field | Required | Notes |
|---|---|---|
| **Item Title** | ✅ Yes | The public-facing name shown to bidders. Be descriptive — e.g., *"3-Night Stay at Oceanfront Beach House"* rather than just *"Beach House"*. |
| **Category** | No | Free-text field. Use consistent category names (e.g., *Travel & Experiences*, *Art & Collectibles*, *Dining & Food*) — they power the category filter dropdown. |
| **Donated By** | No | Name of the donor or sponsor. Displayed on the item card and in reports. |
| **Description** | No | Rich-text editor supporting bold, italics, bullet lists, and links. Include redemption details, expiration dates, restrictions, and any background on the donation. |
| **Starting Bid ($)** | ✅ Yes | The minimum first bid accepted. Defaults to $50. |
| **Bid Increment ($)** | ✅ Yes | The minimum amount each subsequent bid must increase by. Defaults to $10. |
| **Item Code** | No | Auto-generated as `ITEM-001`, `ITEM-002`, etc. if left blank. Override with your own numbering — many organizations use paddle numbers (e.g., `101`, `102`). |
| **Fair Market Value ($)** | No | Used for donor acknowledgment letters and tax receipts. Not shown to bidders on the public page. |
| **Buy Now Price ($)** | No | Lets a bidder immediately win the item at a fixed price, bypassing further bidding. Leave blank to disable. |
| **Online Bidding** | No | Toggle **on** to allow bidders to bid via the public link. Toggle **off** for in-person paddle-raise items only. |
| **Photos** | No | Up to 5 images per item. See [Section 5](#5-adding-item-photos). |

> **Pricing tip:** Set your Starting Bid at roughly 30–40% of Fair Market Value for maximum bidding engagement. Set your Bid Increment at about 5–10% of the starting bid.

> **Buy Now tip:** A Buy Now price at ~150% of FMV encourages early commitment from top bidders without leaving money on the table.

---

## 5. Adding Item Photos

Photos are managed in the **Photos** section at the bottom of the Add or Edit Item dialog.

You can add up to **5 photos** per item:

### Method A — Drag & Drop
Drag an image file from your desktop directly onto any empty photo slot.

### Method B — Click to Browse
Click any empty slot (the camera icon with *"Click or drag"*) to open a file browser. Select any **JPG, PNG, WEBP, or GIF** file up to **10 MB**.

### Method C — External URL
If your images are already hosted online (your organization's website, Google Drive, Dropbox, etc.), you can paste the full image URL directly into the field. Any URL beginning with `http://` or `https://` is displayed without storing a local copy.

### Managing photos

- The **first photo** is the primary image shown on item cards and the public auction page.
- Click the **×** on a thumbnail to remove it.
- Photos are stored securely in your browser's local storage (IndexedDB) and persist across sessions on the same device.

> **Note:** Photos are stored in the browser on your current device. If you switch computers, you will need to re-upload photos. For a multi-admin setup, use external image URLs (Method C) so photos are accessible from any device.

---

## 6. Quick-Add Multiple Items at Once

When building a catalog from scratch, use **Add Multiple** to enter many items in a fast spreadsheet-style interface.

Click **Add Multiple** in the toolbar. The Quick Add Items dialog appears:

```
┌──────────────────────────────────────────────────────────────────┐
│  Quick Add Items                                                 │
│  Enter item titles row by row. Tab moves between columns,        │
│  auto-adds a new row at the end. Rows without a title are        │
│  ignored on save.                                                │
├──────────────────────┬────────────┬─────────────┬───────────────┤
│  TITLE *             │  CATEGORY  │  DONATED BY │  STARTING BID │
├──────────────────────┼────────────┼─────────────┼───────────────┤
│  Item name (req'd)   │  Category  │  Donor      │  $0        ×  │
│  Item name (req'd)   │  Category  │  Donor      │  $0        ×  │
│  Item name (req'd)   │  Category  │  Donor      │  $0        ×  │
│  Item name (req'd)   │  Category  │  Donor      │  $0        ×  │
│  Item name (req'd)   │  Category  │  Donor      │  $0        ×  │
├──────────────────────┴────────────┴─────────────┴───────────────┤
│  + Add Row                        [Cancel]  [✓ Save Items]       │
└──────────────────────────────────────────────────────────────────┘
```

**How it works:**
- Each row becomes one auction item.
- **Title** is the only required field per row.
- Press **Tab** at the end of a row to jump to the next row automatically (a new row is created if you're on the last one).
- Click **+ Add Row** to manually append more rows.
- Click **×** on any row to remove it.
- Rows with no title are silently skipped on save.
- Click **✓ Save Items** to add all rows to the catalog at once.

> **Tip:** This is ideal for data-entry sessions working from a paper donor list. Enter titles and basic info now, then go back and add photos, rich descriptions, FMV, and pricing to each item via **Edit**.

---

## 7. Importing Items from a CSV File

If your catalog data already exists in Excel, Google Sheets, or Airtable, you can import it directly.

Click **Import CSV** in the toolbar:

```
┌──────────────────────────────────────────────────────────┐
│  Import Items from CSV                               [×]  │
│                                                          │
│  [ ↑ Upload File ]  [ ≡ Paste CSV ]                      │
│                                                          │
│  ┌────────────────────────────────────────────────────┐  │
│  │                                                    │  │
│  │                     📄                             │  │
│  │        Click to choose a CSV file, or             │  │
│  │              drag and drop here                   │  │
│  │      Accepted: .csv — Column headers are          │  │
│  │               matched automatically               │  │
│  └────────────────────────────────────────────────────┘  │
│                                                          │
│  RECOGNIZED COLUMN HEADERS                              │
│  title / item / name      category / type               │
│  donated_by / donor / sponsor    description / desc     │
│  startingBid / value / min bid   increment / step       │
└──────────────────────────────────────────────────────────┘
```

### Step 1 — Prepare your CSV

Export your spreadsheet as a `.csv` file. AuctionKit automatically recognizes these column header names (case-insensitive):

| Data | Accepted Column Names |
|---|---|
| Item title | `title`, `item`, `name` |
| Category | `category`, `type` |
| Donor | `donated_by`, `donor`, `sponsor` |
| Description | `description`, `desc` |
| Starting bid | `startingBid`, `value`, `min bid` |
| Bid increment | `increment`, `step` |
| Fair Market Value | `fairMarketValue`, `fmv` |
| Buy Now price | `buyNowPrice`, `buy now` |
| Item code | `itemCode`, `code`, `number` |

**Example CSV structure:**
```csv
title,category,donated_by,startingBid,increment,fairMarketValue,description
"Weekend Beach Getaway","Travel","Coastal Retreats LLC",500,50,2400,"3-night stay..."
"Watercolor Painting","Art & Collectibles","Sarah Mitchell Studio",200,25,1200,"Original 24x36..."
```

> **Tip:** Column headers don't need to match exactly — the system uses fuzzy matching. A column named `"Donor Name"` will correctly map to **Donated By**.

### Step 2 — Upload or Paste

- **Upload File tab:** Click the drop zone or drag your `.csv` file onto it.
- **Paste CSV tab:** Paste raw CSV text directly if you prefer not to save a file first.

### Step 3 — Review & Import

After uploading, AuctionKit previews the detected column mapping before importing. Items are **added** to the existing catalog — they do not replace existing items.

---

## 8. Editing an Existing Item

Click the **✏️ pencil icon** on any item card or list row to open the Edit Item dialog.

```
┌─────────────────────────────────────────┐
│  Edit Item                              │
├─────────────────────────────────────────┤
│  Item Title *                           │
│  [ Weekend Beach House Getaway        ] │
│                                         │
│  Category             Donated By        │
│  [ Travel & Experiences ][ Coastal... ] │
│                                         │
│  Description                            │
│  ┌───────────────────────────────────┐  │
│  │ Enjoy a luxurious 3-night stay at │  │
│  │ a stunning oceanfront beach house │  │
│  │ in the Outer Banks...             │  │
│  └───────────────────────────────────┘  │
│                                         │
│  [$500]  [$50]  Item Code: ITEM-001     │
│  FMV: [$2,400]  Buy Now: [$2,000]       │
│                                         │
│  Online Bidding                    [●]  │
│                                         │
│  Photos  Up to 5                        │
│  ┌────────┐  ┌──────────┐               │
│  │ 🏖️  × │  │  📷      │               │
│  └────────┘  └──────────┘               │
│                                         │
│        [Cancel]   [✓ Save Changes]      │
└─────────────────────────────────────────┘
```

The Edit dialog is identical to the Add dialog, but pre-filled with the item's current values. All fields — including photos — can be updated at any time.

Click **✓ Save Changes** to apply your updates. The catalog and any live bidding views update immediately.

### Other per-item actions

| Icon | Action | Notes |
|---|---|---|
| ✏️ **Edit** | Open the Edit Item dialog | Available on open and closed items |
| 📋 **Duplicate** | Create a copy of the item | Appends "(Copy)" to the title. Useful for similar items from the same donor. |
| 🔒 **Lock** | Close the item (end bidding) | Records the current highest bidder as the winner |
| 🔓 **Unlock** | Reopen a closed item | Existing bids and winner record are preserved |
| 🗑️ **Delete** | Permanently remove the item | **Cannot be undone.** If you just want to stop bidding, use Lock instead. |

---

## 9. Searching and Filtering Items

As your catalog grows, use the filter bar to quickly find what you need.

### Text Search

Type any part of an item's **title, description, category, or donor name** in the search box. Results filter in real time — no need to press Enter.

```
[🔍 spa                    ]   → Shows: "Luxury Spa Day Package"
                                         "Annual Garden Design Consultation"
                                         (2 items)
```

### Filter by Category

Click the **All Categories** dropdown to filter by a specific category. Only categories that exist in your catalog are listed.

```
All Categories ▼
─────────────────
All Categories
Travel & Experiences
Art & Collectibles
Dining & Food
Health & Wellness
Jewelry & Accessories
Sports & Recreation
Services
Electronics & Tech
Pets & Animals
Home & Garden
```

### Filter by Status

Click the **All Statuses** dropdown to show only `open` or `closed` items. During the auction, use this to see at a glance which items are still accepting bids.

### Clearing Filters

Click **Clear** to reset all active filters and return to the full 20-item view.

---

## 10. Managing Item Status

Each item is either **open** (accepting bids) or **closed** (bidding ended, winner recorded).

### Closing an item manually

Click the **🔒 lock icon** on an item card or row. The status pill changes from green `open` to grey `closed`, and the highest bidder is recorded as the winner.

### Reopening an item

Click the **🔓 unlock icon** on a closed item to resume bidding. Existing bids are preserved.

### Closing all items at once

Go to **Live Bidding** and use the **Close All** button to close every open item simultaneously — ideal at the end of a fixed-time silent auction.

> **Important:** Closing an item does not process payment. After closing, go to **Checkout** to charge winners. See the Checkout admin guide for details.

---

## 11. Exporting Your Catalog

Click **Export CSV** to download the full item catalog as a spreadsheet.

The export includes:

| Column | Description |
|---|---|
| Item Code | e.g., `ITEM-001` |
| Title | Full item title |
| Category | As entered |
| Donated By | Donor/sponsor name |
| Description | Plain text (HTML stripped) |
| Starting Bid | Original minimum bid |
| Bid Increment | Step amount |
| Fair Market Value | FMV (if entered) |
| Buy Now Price | Buy-now amount (if set) |
| Current Bid | Highest bid at time of export |
| Bid Count | Total number of bids placed |
| Status | `open` or `closed` |

**Common uses:**
- Share the catalog with board members or volunteers for review
- Create donor acknowledgment and tax receipt records
- Archive the final results after the event closes
- Re-import a prior year's catalog as a starting point

---

## 12. Tips & Best Practices

### Before the Event

- ✅ **Add all items before going live.** Once the auction is published and bidders are active, avoid deleting items that already have bids placed.
- ✅ **Use consistent category names.** Decide on your categories upfront and apply them uniformly — they power the category filter that bidders and administrators use.
- ✅ **Always enter a Fair Market Value.** Even if you don't display it publicly, FMV is required for donor acknowledgment letters and bidder tax documentation.
- ✅ **Add photos.** Items with photos consistently receive more and higher bids. Use high-quality landscape-oriented photos at least 800px wide. The **first photo** is the primary display image.
- ✅ **Write compelling descriptions.** A strong description includes: what the item is, any expiration dates or blackout periods, redemption instructions, and the donor's story if relevant.
- ✅ **Set Buy Now prices strategically.** A buy-now price at ~150% of FMV encourages early commitment from top bidders without leaving money on the table.
- ✅ **Preview the public page** before going live (Settings → Advanced → Publish) to confirm items appear as expected.

### During the Event

- 🔒 **Close items progressively** as the auctioneer calls them — don't close everything at once unless you're running a fixed-close silent auction.
- 🔍 **Use the Status filter** set to `open` to see remaining active items at a glance.
- 📊 **Watch Current Bid** vs. FMV in real time on the Items page to identify underperforming items that may benefit from a verbal push from the auctioneer.

### Item Numbering

- Item codes are auto-generated (`ITEM-001`, `ITEM-002`, etc.) but fully customizable.
- Many organizations use **paddle numbers** as item codes (e.g., `101`, `102`, `103`) so bidders can reference them verbally during a live event.
- If importing from CSV, include an `itemCode` column to set your own numbering scheme.

### Working with Large Catalogs

- Use **Import CSV** for 20+ items — it's much faster than manual entry.
- Use **Add Multiple** for 5–20 items when you have them in a list format.
- Use **Add Item** for individual high-value items that need detailed descriptions and photos.
- After a bulk import, use the search box to find items by name and add photos/descriptions item by item.

---

*For help with other areas of AuctionKit, see the companion admin guides:*
- *Registering Bidders*
- *Running Live Bidding*
- *Processing Checkout & Charging Winners*
- *Settings & Event Configuration*
