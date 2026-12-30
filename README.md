# PF Berthing Chart

A single-page tool for drawing platform berthing charts at any station: trains, PFs and timings go in, and you get a print-ready chart (PDF / SVG). Bars are drawn to the exact minute.

**Open it:** https://optgdlidiv.github.io/pf-berthing/ (after GitHub Pages is switched on, see below)

## Daily use
1. **Open file** → pick your station file (e.g. `Bijwasan_Jn_Berthing.json`), or **+ New station**.
2. Edit in **Trains**: PF, Type (Terminating / Originating / Term → Orig / Passing / EMU / Passenger), train no., PF from / to, days (`Daily`, `1,3,5`, `Ex.4,7`; 1 = Mon … 7 = Sun).
   Days can also go in brackets after each train no. — Arr `19337(1),20983(3,6)`, Dep `19338(1),20984(3,6)` — leave Days blank; the chart shows one line per pair and the day filter shows only that day's trains.
   *Paste from Excel* works with columns `PF · Type · Arr · Dep · From · To · Days · Load · Remarks`.
3. **Save file** (Ctrl+S). In Chrome / Edge it writes back to the same file; in other browsers it downloads a fresh copy.
4. **Chart → Download PDF** (A3 / A4 / A2 landscape, multi-sheet if needed) or **Download SVG**.

Checks flag clashes (same PF, overlapping time, common day), bad timings and load > PF capacity. *Free PF finder* lists the free PFs for a proposed slot.

## Two chart formats
- **PF Berthing** – one row per PF, terminating / originating boxes.
- **Lines** – *Station setup → Washing / Stabling / Center lines*: choose **Line type** (Washing line, Stabling line, Center line, Stabling & washing line combined) and press **+ Add line**. Lines are named WL 1, SL 1, CL 1, SWL 1 … and can be renamed (here or by clicking the name on the chart) or deleted.
  Enter stays in **Line occupations**: Line · Train/rake · Activity · From · To · Days. Activities follow the line type – washing: PM maintenance, Secondary, RPC; stabling / center: Stabling, Stabled after maintenance, RPC; combined: all (e.g. maintained 4 h then stabled 2 h on the same line).
  The chart shows one block per line (00–24 hrs × Mon–Sun), grouped by type; a stay past midnight continues in the next day's row.
Pick what to view/print in **Chart**: PF Berthing, All lines, or one line type. Click a title, PF number or line name on the chart to rename it.

## Import from Excel (auto-fill)
**Import Excel** (top bar) reads an .xlsx or .csv and fills everything in. It recognises, sheet by sheet:
- **Old PF berthing charts** – PF numbers, capacities, coloured boxes (red terminating / green originating / red+green Term → Orig), train numbers with days in brackets, printed timings (or box positions if no timing is printed), station name and w.e.f. date.
- **Stabling / washing line charts** – line names, 7 day rows, activity colours matched to the sheet's own legend, overnight stays joined across days.
- **Any train list or timetable** – columns found from headings and contents (PF, train no., arr./dep. train, PF from/to, arrival/departure time, days in any form such as *Mon, Wed* or *Ex Sun*, type, load, remarks). Each column guess can be changed. With only arrival or departure times the PF window is assumed (default 30 min, editable) and noted on the row; rows without PF become **Auto** and can be auto-allocated straight away.

A preview shows every row first; anything uncertain is highlighted. Import into a new station, or add to / replace the current one. Old .xls files: open in Excel and *Save As .xlsx*.

## Auto PF allocation and PFs not to be used
- In **Trains**, set PF = **Auto** (pasted rows with a blank PF are Auto too) and press **Auto-allocate PFs**. A preview shows the PF chosen for each train before anything changes; **Apply** (undo available).
- Choice of PF: free on every running day incl. clearance gap and not blocked → capacity closest to the load → shortest idle gap before the train → lower PF number.
- If no PF is free, the timing can be adjusted in 5-min steps (later only, or earlier/later, up to a limit you set). Adjusted rows are flagged with the original TT timing, shown orange on the chart, listed in Checks, and have a **Revert** button. Adjusted timings are proposals – confirm with TT / Control.
- **Station setup → PF table → Not to be used**: whole day, or a time window and days, with a reason. Auto-allocation avoids it, the chart greys it out, Free PF finder shows it as BLOCKED, and trains placed there are flagged. The dialog option *also move trains that sit on a PF not to be used* re-plans them in one go. **Re-plan all** reallocates every train.

## Train count
**Train count** tab: PF-wise and station-total counts of Terminating, Originating (and how many terminate & originate on the same PF), Passing, EMU and Passenger trains, with the train numbers. Comma-separated train nos. are counted individually (`19337(1),20983(3,6)` = 2); a train no. in several rows is counted once. Choose *All days* or one day; download as CSV.

## Where the data lives
- **Google Drive (recommended):** click **Drive: off** in the top bar and follow the one-time setup. It uses a small Apps Script ([`drive/Code.gs`](drive/Code.gs)) that you deploy from your own Google account. Each **Save** writes into your Drive folder **PF Berthing Charts**:
  - `stations/<station>.json` – current data (trains, PFs, change log)
  - `charts/<station>.svg` – picture of the current chart
  - `versions/<station>/<date_time>_<name>.json` – a copy of **every** save; *Change log → Saved versions* lets you download any version or open it again
  - **PF Berthing – Change log** (Google Sheet) – one row per change: when, station, who, old → new
- **Without Drive:** work is kept in this browser; **Save** writes the station `.json` file, **Download file** gives a copy any time.
- No berthing data is stored in this GitHub repository (it holds only the page; `.json` files are git-ignored).

## Change log
Every edit is recorded with date-time, your name and *old → new*, e.g. `22492 [PF 1 06:00-06:30]: PF 1 → 7`. It is kept inside the station file, shown in the **Change log** tab (downloadable as CSV) and, with Drive connected, added to the Change log Google Sheet on each Save.
