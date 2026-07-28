# Handoff: Surgery Board — Colchester Hospital (Vets for Pets)

## Overview
An internal, staff-only "Surgery Board" web app for a veterinary hospital's prep room — a digital replacement for the physical dry-wipe surgery whiteboard. Two views in one app:

1. **Display view** — read-only board shown full-screen on a wall-mounted TV (landscape). Large, high-contrast, readable across a room. No visible controls.
2. **Admin view** — the same board, editable from staff work computers: roster management, patient rows, board date, clear-for-new-day.

This is a prototype for internal review: sample data only, no backend, no authentication. Production will need real persistence, auth, and multi-client sync (see "State Management").

## About the Design Files
The file in this bundle (`Surgery Board.dc.html`) is a **design reference created in HTML** — a working prototype showing intended look and behavior, not production code to copy directly. Recreate it in your target codebase's environment (React, Vue, etc.) using its established patterns. If no environment exists yet, a small React or Svelte SPA with a lightweight backend (or even a shared JSON store) is appropriate — the app is a single page with two view modes.

## Fidelity
**High-fidelity.** Colors, typography, spacing, and interactions are final-intent. Recreate the UI closely. The Vets for Pets logo is a real brand asset supplied by the client (`uploads/vets-for-pets_logo_core-green-and-dark-teal_rgb-1.webp`, transparent WebP).

## Data Model
```
Board (one per day)
├─ date: ISO date string
├─ vetsIn: vetId[]            // roster; a vet can be "in" without patients
├─ nursesIn: nurseId[]        // whole-day roster, NOT assigned to vets/patients
├─ leadNurse: nurseId | null  // exactly one of nursesIn flagged as lead
└─ patients: Patient[]

Patient {
  id, vetId,                  // grouped under an operating vet
  name,                       // pet's first name
  surname,                    // owner's surname
  breed, sex: 'M'|'F',
  weight: string,             // free text, e.g. "12.4 kg"
  ward: 'ICU'|'Dog ward'|'Cat ward'|'Exotic'|'ISO',
  procedure: string,
  notes: string,              // free text
  alert: boolean              // renders notes as a standout flag (FIV+, muzzle…)
}

Staff (managed pick-lists, persist across days)
├─ vets:   [{id, name}]
└─ nurses: [{id, name}]
```
Staff names come from managed pick-lists (add once, reuse) — never free-typed per row.

## Screens / Views

### 1. Display view (TV)
- Full viewport, background `#fafcfb` (near-white), text `#1b2529`. All sizes in `vw` so it scales to any TV; padding `2.4vw 3.2vw`.
- **Header**: left — Vets for Pets logo (height 2.2vw) above "Colchester Hospital" (2.4vw, weight 800, `#00463c`) and "SURGERY BOARD" label (1.15vw, weight 700, uppercase, letter-spacing 0.16em, `#00695a`). Right-aligned — long-form date (1.8vw, weight 700) and live clock HH:MM (1.2vw, `#66757c`, tabular-nums, updates every 30s).
- **Roster block**: bordered top+bottom (`2px solid #dde3e5`), two lines:
  - "VETS IN" label (0.95vw, weight 800, uppercase, `#66757c`, fixed 8vw column) + vet names joined with " · " (1.55vw, weight 600, `#22323a`).
  - "NURSES IN" same label + nurse names as flex-wrapped items; the lead nurse gets an amber "LEAD" badge (0.8vw, weight 800, `#8a5a12` on `#fdf0da`, border `#ecd3a4`, radius 0.3vw).
- **Vet sections** (only vets in the roster who have ≥1 patient): lime accent bar (0.35vw × 1.7vw, `#78be20`) + vet name (1.7vw, weight 800) + patient count (1vw, `#8b979c`).
  - Column header row: 0.85vw, weight 800, uppercase, letter-spacing 0.12em, `#8b979c`.
  - Grid: `1.05fr 1.05fr 1.25fr 0.45fr 0.65fr 0.8fr 1.7fr 1.55fr`, column gap 1.2vw → Patient / Surname / Breed / Sex / Weight / Ward / Procedure / Notes.
  - Patient rows: 1.4vw text, padding 0.85vw 0, `border-top: 1px solid #e4e9eb`. Patient name weight 700; surname weight 600 `#33424a`; weight tabular-nums.
  - **Sex chip**: "M" — `#1d4e79` on `#e6eef6`, border `#c3d5e5`; "F" — `#7c3a55` on `#f6e9ee`, border `#e3c6d2`. min-width 1.9vw, centered, weight 800, radius 0.35vw.
  - **Ward chip** (1vw, weight 800, radius 0.35vw, nowrap): ICU — `#8a5a12` on `#fdf0da` border `#ecd3a4`; ISO — `#9a3423` on `#faece9` border `#e5c0b8`; all other wards neutral — `#4c5b62` on `#eef2f0` border `#d7dedb`.
  - **Notes**: plain text `#4c5b62`, unless `alert` is true → amber flag chip: 1.1vw, weight 800, `#8a3a12` on `#fcecda`, `1.5px solid #eabf8a`, radius 0.4vw.
- **Empty state**: "No surgeries on the board yet" centered, 1.6vw, `#8b979c`.
- **Exit control**: fixed bottom-right "Admin view" button at `opacity: 0.12`, full opacity on hover — invisible from across the room.

### 2. Admin view (work computers)
- Background `#eef2ef`; content column max-width 1160px, centered.
- **Sticky top bar** (white, `border-bottom: 1px solid #dbe1e3`): logo (22px) + "Colchester Hospital — Surgery Board" (16px, 800, `#00463c`) + "ADMIN" chip (10.5px, 800, `#00695a` on `#e3f1ec`); right side — board date `<input type="date">`, "Clear board…" (danger-ghost: `#9a3423`, border `#dcb9b1`), "Open display view" (primary: white on `#00695a`, hover `#00554a`, radius 6px).
- **"Who's in today" card** (white, `border: 1px solid #dbe1e3`, radius 10px, padding 20/24): two columns (1fr / 1.3fr, gap 28px).
  - Vets: checkbox rows (16px checkboxes, `accent-color: #00695a`) + name (14px, 600) + subtle ✕ remove-from-staff-list button (blocked if the vet has patients on the board). "Add vet to staff list" input + Add button (tinted: `#00695a` on `#e3f1ec`).
  - Nurses: same rows; when checked, a "Lead" radio appears (radio group, `accent-color: #c98a1e`). Unchecking the lead nurse clears `leadNurse`.
- **One card per vet in the roster** (even with zero patients): lime bar (4×20px `#78be20`) + vet name (16px, 800) + "+ Add patient" button.
  - Table grid: `1fr 1fr 1.2fr 0.4fr 0.6fr 0.75fr 1.6fr 1.5fr 90px`, gap 14px; header 10.5px uppercase `#8b979c`; rows 13.5px, `border-top: 1px solid #e9edef`, Edit (outline, `#00695a`) + ✕ delete (confirm dialog) in last column.
  - Empty group: dashed placeholder "No patients yet — add the first one".
  - Ward chip and alert-note chip: same palette as display view at 11–12px.
- **No vets ticked**: dashed card "Tick the vets who are in today…".
- **Patient modal** (overlay `rgba(20,32,37,0.45)`, card 560px, radius 12px, shadow `0 18px 50px rgba(15,30,36,0.25)`): 2-column field grid — Patient name / Owner surname / Breed / (Sex select + Weight) / Procedure (full) / Notes (full) / alert checkbox (full) / Ward select + Vet select. Primary action "Add to board" / "Save changes"; click-outside or Cancel closes. Patient name is required.

## Interactions & Behavior
- View toggle: admin "Open display view" ↔ display's low-opacity "Admin view" button. Default view is admin (configurable).
- Add patient: opens modal pre-scoped to that vet (vet re-assignable via select limited to vets in the roster).
- Edit: opens same modal pre-filled. Delete and Clear-board use confirm dialogs.
- **Clear board**: removes all patients, empties roster, resets date to today; staff pick-lists are kept.
- Speed matters: every action is ≤2 clicks from the board; no nested navigation.
- Clock ticks every 30s (display view).

## State Management
Prototype persists the whole board to `localStorage` (key `v4p-surgery-board-v1`) on every change, with a migration/backfill step for stale saves (missing `ward` → default; missing `leadNurse` → first nurse in roster). In production:
- Board + staff lists in a small backend (per-day board records keyed by date).
- The TV display should poll or subscribe (WebSocket/SSE) so edits appear within seconds.
- Same-day multi-editor conflicts are low-risk (last-write-wins per row is acceptable).

## Design Tokens
- **Font**: Public Sans (Google Fonts), weights 400–800. Fallback: system-ui, sans-serif.
- **Brand**: primary green `#00695a` (hover `#00554a`), dark heading green `#00463c`, lime accent `#78be20`, tint `#e3f1ec` (hover `#d2e8df`).
- **Neutrals**: page `#eef2ef` (admin) / `#fafcfb` (display), text `#1b2529` / `#22323a` / `#33424a`, muted `#4c5b62` / `#66757c` / `#8b979c`, borders `#dbe1e3` / `#e4e9eb` / `#e9edef` / `#c6d0d4`.
- **Alert amber**: text `#8a3a12`, bg `#fcecda`, border `#eabf8a`. **Danger**: `#9a3423`.
- **Sex chips**: M `#1d4e79`/`#e6eef6`/`#c3d5e5`; F `#7c3a55`/`#f6e9ee`/`#e3c6d2`.
- Radii: 6px controls, 10px cards, 12px modal. Display view uses vw units throughout — keep that (or a root-em scaling scheme) so it fits any TV.

## Assets
- `uploads/vets-for-pets_logo_core-green-and-dark-teal_rgb-1.webp` — official Vets for Pets logo, 7500×1250, transparent background. Supplied by client; included in this bundle.

## Files
- `Surgery Board.dc.html` — the full prototype (markup, styles, logic, sample data). Sample data (3 operating vets + 1 idle, 5 nurses with lead, 7 patients) is in the `seed` object in the script — reuse it for dev fixtures.
