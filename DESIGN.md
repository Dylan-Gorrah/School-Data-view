# SA-SAMS Report 2026 — Design System

> Beast Mode Dev, Phase 5. Locked 3 August 2026. Source: fresh-custom.

---

## 1. Visual Theme

A printed intelligence dossier that happens to live in a browser. Deep navy ink on premium paper-white, with a single electric sky-blue used like a highlighter — sparingly, and only where it must be. Type does the heavy lifting: a sharp optical serif for headlines, a clean grotesque for reading, and mono for every number and label so figures line up like a ledger. Motion is Apple-precise: nothing bounces, nothing decorates. Charts draw themselves once as you reach them, then hold still.

**Mood:** editorial, precise, premium, restrained, institutional-but-modern.

**Elevator:** feels like an FT data investigation designed by Apple's marketing team, printed on good paper.

**What this is NOT:** not a SaaS dashboard. Not a Chart.js report. Not glassmorphism, not gradient cards, not a three-up feature grid.

---

## 2. Color Palette

### Light (default)
| Token | Hex | Usage |
|---|---|---|
| `--paper` | `#FCFCFD` | Page background |
| `--surface` | `#FFFFFF` | Cards, panels |
| `--ink` | `#0B1B33` | Primary text (navy) |
| `--ink-muted` | `#54637A` | Secondary text |
| `--navy` | `#0E2A4E` | Full-bleed moment panels |
| `--sky` | `#0A84D8` | Accent — rules, active states, data |
| `--sky-text` | `#0B6DB4` | Accent used as text (AA-safe) |
| `--border` | `#E3E8EF` | Hairlines |

### Dark
| Token | Hex | Usage |
|---|---|---|
| `--paper` | `#060C16` | Page background (soft navy-black) |
| `--surface` | `#0C1524` | Cards, panels |
| `--ink` | `#E9EFF7` | Primary text (cool white) |
| `--ink-muted` | `#93A4BC` | Secondary text |
| `--sky` | `#56B8F5` | Accent, desaturated for dark |
| `--border` | `#1B2739` | Hairlines |

### Semantic (deltas only)
`--up` `#1F8A5F` / `#43C692` · `--down` `#C0392F` / `#F2705F`

All pairings verified WCAG AA. Sky is never used as body text on light — `--sky-text` is.

---

## 3. Typography

| Role | Font | Weights | Fallback |
|---|---|---|---|
| Display | **Fraunces** (variable, `opsz`, WONK 0, SOFT 0) | 400–700 | `Iowan Old Style, serif` |
| Body | **Instrument Sans** | 400, 500, 600 | `system-ui, sans-serif` |
| Mono | **IBM Plex Mono** | 400, 500 | `ui-monospace, monospace` |

Sourced from Google Fonts CDN with full local fallbacks — deliberate opt-in, because this ships as one portable file.

Every figure is set in mono with `font-variant-numeric: tabular-nums`. Display tracking −0.025em. Mono labels uppercase at 0.09em.

Banned and unused: Inter, Roboto, Poppins, Montserrat, Space Grotesk, system-default-everything.

---

## 4. Component Stylings

- **Rules over boxes.** Sections separate with 1px hairlines and space, not card shadows.
- **Cards** are surface + hairline + sharp 2px radius. No drop shadow in light mode; a 1px inner highlight in dark.
- **Buttons / chips**: 2px radius, mono uppercase label, 1px border, sky fill when active. 44px min touch target.
- **Icons**: custom 24px SVG sprite, 1.5px stroke, square caps. One set only. No emoji anywhere.
- **Charts**: hand-built inline SVG. Hairline axes, no gridline clutter, direct labelling instead of legends where possible.

---

## 5. Layout Principles

Container 1180px. Asymmetric: a fixed left index rail on desktop (numbered 01–09, scroll-linked), content offset right. Sections alternate rhythm — wide chart, narrow prose, full-bleed navy moment panel, back to white. No two consecutive sections share a layout.

Two full-bleed navy "moment" panels interrupt the report at its two hardest findings. They are the only places the layout goes edge to edge.

Grain overlay at 2.5% opacity plus a single soft radial light from top-left. Never flat.

---

## 6. Responsive

320 / 768 / 1024 / 1280. Mobile-first. The desktop index rail becomes a fixed bottom pill that opens a full-screen index. Charts reflow to fewer ticks and taller aspect ratios rather than shrinking. All touch targets ≥44px. Body never below 16px.

---

## 7. Do's / Don'ts

**DO** set every number in mono. **DO** annotate charts directly. **DO** respect `prefers-reduced-motion`. **DO** let white space carry the premium feel.

**DON'T** add a second accent colour. **DON'T** use drop shadows to create hierarchy. **DON'T** animate anything on a loop. **DON'T** round corners past 4px. **DON'T** use a chart library.
