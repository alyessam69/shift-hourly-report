# Shift Hourly Report (PWA)

Hourly Reactor / Plodder tables for Outlook, TFM calculation, summary tables for the
In Process Report and Daily Noodles sheets, and Export to Excel. Works offline once installed.

## The Soap QC tab

The **🧼 Soap QC** tab holds the soap calculator (Free Alkali, FFA, Brine, Chloride in Soap,
Glycerine, EDTA) **inside `index.html` itself** - it is part of the page, not a separate file and
not an iframe. Pick an hour, fill the calculator, then press **📥 Fetch → Plodder table** and the
results are written straight into that hour's Plodder tables (CL%, Gly%, EDTA%, FFA%, FA%) and the
TFM is recalculated automatically.

`soap-only.html` is kept in the repository only as a standalone copy of the calculator page;
the app itself does not load it.

## The Fill box

Beside the tick of every hour there is a **box + a "Fill" button**. Write the readings of the
hour in it and press **Fill**:

```
25  0.06  15  0.1      ->  Reactor 25 / 0.06   ·   Plodder 15 / 0.1
```

- the **moisture** says which is which: **21-27 = Reactor**, **11-17 = Plodder**
- the **first FA = Reactor**, the **second FA = Plodder**
- with three numbers only: Reactor MC + FA + the Plodder's MC
- the values are saved with the shift and the **TFM** is worked out again
- a wrong text changes nothing and tells you the right way to write it

## Write into the factory workbook (Daily Noodles analysis)

The Plodder sheet of this app can be written **straight into** the factory workbook
(`Daily Noodles analysis 10-2026.xlsx`):

1. Press **📥 Open my file & write into it** (Chrome or Edge on the computer).
2. The app picks the sheet that was **updated last** (the newest date inside it) and appends the
   hours of the current shift under the last row that has data - with the same formats as the
   rest of the sheet and a **thick border** around the new block.
3. The file is updated **in place** (no download). You can pick another sheet by hand from the
   **Sheet** list, or press **Open only** / **Write into the file** as two separate steps.

The rows are the same ones the **Export to Excel** produces (one row per hour:
Date, Time, Sample Point, Odor, Moisture %, FFA%, FA%, Chloride%, Glycerine%, EDTA%, EHDP,
TFM%, IV).

## Write into the In Process Report (Reactor)

The **Reactor** sheet of this app can be written straight into the factory report
(`In Process Report of Soap Noodles 10-2026.xlsx`):

1. Press **📥 Open my file & write into it** (Chrome or Edge on the computer).
2. Every day has its own sheet, named `PKOL(85-15) 9-11-2026` (product + day).
   - The sheet of the day **starts at the shift that creates it**:
     **Shift C (01:00-07:00)** → the whole day 01:00-23:00 · **Shift A (09:00-15:00)** →
     09:00-23:00 (its own hours + the hours of shift B) · **Shift B (17:00-23:00)** → 17:00-23:00
     (the day is over).
   - The sheet is a copy of the last day's sheet (same header, shapes, colours, column widths) with
     the hours of the day and the new date; only the shift that writes fills its own numbers, the
     other hours stay empty.
   - **Shift A** and **Shift B** fill their own hours of the sheet of that day; hours that are not on
     the sheet yet are added.
   - Every shift block keeps a **thick line** at its end (07:00 · 15:00 · 23:00), like the factory.
3. The file is updated **in place** (no download). The **Sheet** list lets you pick another day.

## Write into the Swing Noodles sheet

The Swing rows go into the sheet `Swing Noodles <d>-<m>-<yyyy>` of the same workbook:

1. Press **📥 Open my file & write into it**.
2. The sheet **starts at the first bag of the shift that creates it** and ends at **B200**:
   **Shift A** → B1-B200 (the whole day) · **Shift B** → B61-B200 · **Shift C** → B121-B200.
   The numbering on the left is the number of the bag.
3. The shift that writes fills **its own** bags; the rows of the other shifts keep only the
   numbering, the bag and the date.
4. **The rows of a shift start right after the last row that has a result** (a reading of
   Moisture / FA / Color) and the bag numbers **carry on** — if shift A ended at **B38**, shift B
   starts at **B39**. The day ends at **B200**.
5. Writing the same shift again writes **the same rows** — never a second copy.

## The rows always look like the factory ones

Every sheet that is written takes the format of the factory: each column uses the **most common**
look of its own rows, the borders of the block are the factory's (a thick line on the top of the
first row and on the bottom of the last one) and the height of the row is the factory's.
A broken format in the file — a wrong font, a colour, a *text* number format, a wrong height —
can never come into the new rows.

## Files (upload all of them to the root of the repository)

- `index.html` - the app (including the Soap QC calculator and the "write into your workbook" buttons)
- `manifest.webmanifest` - install information
- `sw.js` - offline cache
- `icon-192.png`, `icon-512.png`, `icon-maskable-512.png`, `apple-touch-icon.png`, `favicon.png` - icons
- `.nojekyll` - optional (empty file, tells GitHub Pages not to process the files)
- `soap-only.html` - kept on purpose as a standalone copy of the calculator page; the app never loads it
- `addin/` - the Outlook add-in pane and its manifest (not loaded by the page)

`android-bridge.js` is **not** in this repository: it lives only inside the Android APK, where the
native side provides `window.ShrBridge`. The page only asks for the file when that bridge exists, so
the web version and GitHub Pages never load it.

## Publish on GitHub Pages

1. Create a new public repository, for example `shift-report`.
2. Upload every file above to the repository root (Add file > Upload files > Commit).
3. Settings > Pages > Build and deployment > Source: "Deploy from a branch", Branch: `main`, folder `/ (root)` > Save.
4. After about a minute the app is at `https://<your-user>.github.io/<repo-name>/`.

## Install on the phone

- Android (Chrome): open the link > menu > "Install app" / "Add to Home screen".
- iPhone (Safari): Share > "Add to Home Screen".

## Notes

- Values are saved in the browser of that phone (localStorage). They stay on the device; clearing the
  browser data for the site erases them.
- Updating the app: replace `index.html` on GitHub and change `CACHE = 'shift-report-v1'` in `sw.js`
  to `v2`, `v3` ... so installed copies pick up the new version (close and reopen the app once or twice).
- Everything is plain static files - no build step, no external libraries and no CDN: the Excel
  engine is the small one written inside `index.html`.

## Cloud sync (phone <-> PC)

The app works offline and stores everything on the device. To use the **same data on two devices**
(phone and PC):

1. **The sync address is a secret path, not a password.** Every app has its own long random path in
   the shared Firebase database. There is **no PIN and no encryption**: the copy in the cloud is plain
   JSON and the path itself is the lock - so treat the path like a password and never share it.
2. **On the phone (APK)** the path is built into the app: nothing to type.
3. **In a browser** open the one-time setup link once per browser/device. It registers the shift path
   (and the paths of the other apps) and the **Sync** box fills itself. You can also paste the shift
   address into **Sync** by hand.
4. A wrong or empty address simply means no sync - the app keeps working offline and shows
   "Sync paused".

What happens:
- Every change is pushed to the cloud (plain JSON on the secret path) and pulled from it on open and
  every 45 s.
- Data is merged **per hour** by its own edit time, so both devices can work without overwriting each
  other.
- A save carries the ETag of the copy it read. If the other device saved in between, the app re-reads,
  merges and saves once more instead of overwriting it.
- If a PIN happens to be set on a device, that device writes an AES-GCM copy instead, and the app
  still refuses to overwrite a cloud copy it cannot decrypt.

### Using Firebase Realtime Database (recommended)

1. [console.firebase.google.com](https://console.firebase.google.com) -> **Add project** (a Google account is enough).
2. **Build -> Realtime Database -> Create Database** -> pick a location.
3. **Rules** tab -> paste and publish:
```json
{ "rules": { "lab": { ".read": true, ".write": true } } }
```
4. Copy the database URL, e.g. `https://PROJECT-default-rtdb.firebaseio.com` and append a secret path:
   `https://PROJECT-default-rtdb.firebaseio.com/lab/<random-string>.json`
5. In the app: **Sync** -> paste that URL as the *sync code* -> *Save & sync*. No API key is
   needed: the secret path is the protection, and there is no PIN to set.

<!-- build trigger 1793524940 -->
