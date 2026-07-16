# Bal View Studio

A board for visualising Azure DevOps work items across the steps of an end-to-end business process. Epics, business features and features are imported from an Azure DevOps export and laid out on a kanban-style board with process steps as columns and themes as swim lanes.

## Running

The app is a single static HTML page. Serve the folder with any static file server and open `E2E Process View.html`:

```sh
python3 -m http.server 8642
# → http://localhost:8642/E2E%20Process%20View.html
```

(Opening the file directly via `file://` also works in most browsers; React is loaded from a CDN, so an internet connection is required either way.)

## Features

- **Import data** — populate the active view from an Azure DevOps work item export:
  - **Excel (.xlsx)** — parsed natively in the browser, no libraries. Hierarchy is inferred from row order (epic → its business features → their features), matching the standard ADO query export.
  - **CSV** — flat with a `Parent` column, tree queries with `Title 1/2/3` columns, or hierarchy-ordered rows.
  - **JSON** — an array of `{ id, type, title, assignedTo, state, parent }` objects.
  - Two modes: **Replace contents** or **Merge & update** (matched by work item ID, nothing removed).
  - Maps Baloise work item types ("Baloise Epic") and states (Idea Ongoing, Implementing, Planned in PI, …); items in state "Removed" are skipped; `[E0815]`-style epic refs are extracted from titles.
- **Holding bay** — every imported card (epics and business features with their features) lands in a bay on the left, grouped per epic; nothing is auto-placed on the board. Drag epics onto their process step and business features onto a lane/step (linked items only follow epics on step-to-step moves). Drag any card back onto the bay to unassign it. The bay hides itself when empty.
- **Board editing** — add/rename/delete columns and swim lanes, drag business features between lanes and steps, one epic per step with linked items following.
- **Deleting** — delete an epic (with its business features and features), a business feature (with its features), single features, columns, swim lanes, or clear the whole view — all destructive actions ask for confirmation with exact counts first.
- **Persistence** — the board state is kept in `localStorage`. "Reset demo data" in the view menu restores the demo content.

`sample-import.csv` and `sample-import.json` are included for trying the import.

## Structure

- `E2E Process View.html` — the entire app: template markup plus the logic in an embedded `data-dc-script` block.
- `support.js` — the dc-runtime that renders the template with React (generated file, do not edit).
- `assets/`, `fonts/` — Baloise brand assets.
