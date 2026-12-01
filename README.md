# Vectorworks Home Screen Items – Viewer

A local HTML tool for reviewing Vectorworks Home Screen items per distributor (e.g. **US**, GM, EG).
You can load any Home Screen Items CSV file from the Vectorworks Partner Services Portal. The tool reads it directly in the browser and displays it as a card view with image, text, priority, recipients, and license types.

## Usage

1. Download the CSV file: [Vectorworks Partner Services – Portal (Home Screen)](https://partners.vectorworks.net/home-screen/)
2. Open `index.html` in your browser (double-click it or drag it into a browser window).
3. Select the CSV using **“Load CSV file”** or drag it into the window.

Without a CSV loaded, the page opens empty with a short instruction.
All data is processed locally in the browser and never uploaded.

## Features

- **Distributor** selector: lists only the distributors that actually appear in live items of the loaded CSV, with item counts; defaults to GM if available
- Shows only items with `Live = Yes` that list the selected distributor in `Distributors`
- Expired items (those with an `Expire Date` before today) are hidden by default; **“include expired items”** adds them even when `Live` is not `Yes`
- One card per item: image, title, text, link, priority, recipients, license types, versions, platform, live period, ID
- Sorting: category → priority (default) or priority only; items without a priority are listed last
- Filters: category, recipients, license type
  - Recipients supports multiple checkbox selections; uncheck a recipient or use “Clear” to remove selections. An item is shown when its recipients match **at least one** selected recipient (OR) or include “All Products”. “All Products” always matches, including when exact match is enabled.
  - “pro” also shows “all”
  - “Exact license type match only” excludes the “all” license-type fallback; it does not affect the “All Products” recipient rule
- Duplicate items: cards are marked when the same title appears more than once in the currently filtered results
  - Each duplicate group gets its own color, shared by the matching cards and badges
  - Default: same title + category
  - Alternative: same title across all categories
  - Option “duplicate items only”
- Duplicate priorities: cards also show “duplicate priority” when the same priority is assigned to items with the same recipients in the currently displayed results
  - Default: same category + same recipients
  - Alternative: same recipients across all categories
  - Priority remains a sort value; it does not affect item duplicate detection
- Counter for the number of items shown

## Expected CSV columns

Required: `Live`, `Distributors`, `Title`, `Priority`, `Recipients`, `License Types`, `Category`
Optional: `Request ID`, `Pinned`, `Text`, `Link`, `Link Text`, `Image URL`, `Versions`, `Platform`, `Go Live Date`, `Expire Date`

If a required column is missing, the page displays a notice.

## Notes

- Images are loaded from the Vectorworks servers using the `Image URL`, so an internet connection is required.
  Images that cannot be loaded are shown as “Image not available”.
- The duplicate priority check runs per selected distributor and compares the exact recipients value and does not take live periods into account.
- No dependencies, no build step: a single HTML file with embedded CSS and JavaScript.

## Files

| File | Content |
|---|---|
| `index.html` | The tool |
| `README.md` | This description |
