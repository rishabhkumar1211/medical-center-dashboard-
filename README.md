# Medical Center dashboard

An interactive hospital dashboard concept built with plain HTML, CSS and JavaScript (no build step, no dependencies).

## Views

- **Home** – a 12-column widget grid. Drag any widget and the others move aside, then it springs into its new slot (FLIP animations). Layout is saved in `localStorage`; *Reset layout* restores it. Keyboard: focus a widget and press `Alt + arrow keys`.
- **Patient flow** – kanban board (Waiting → Triage → With doctor → Discharged). Drag cards between columns or use the arrow button.
- **Bed management** – five wards of beds. Click a free bed to assign a waiting patient, or discharge, clean, reserve and release beds.
- **Staff** – coverage per department. *Apply* runs the AI suggestion and animates nurses moving between departments; drag nurses by hand; *Undo last* reverts.

All views share one state object, so changes in one view update the others. All names and numbers are sample data.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
npx serve .
```

## Notes

- Drag and drop uses Pointer Events, so it works with mouse, pen and touch (on touch, drag widgets by the handle at the top of each card).
- Respects `prefers-reduced-motion` and supports light and dark color schemes.
