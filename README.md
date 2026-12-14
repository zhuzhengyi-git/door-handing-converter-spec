# Architectural Door Handing Converter & Multipoint Lock Spec (US ↔ DIN 107 ↔ UK ↔ ISO)

Open architectural specification crosswalk and interactive top-down SVG plan converter translating custom entrance door handing across **North American (LH / RH / LHR / RHR)**, **German DIN 107 (DIN links / DIN rechts)**, **UK (NHS HTM 59 & retail)**, and **ISO / IS 4043 (5 / 6 closing rotation)** conventions.

- **Live interactive SVG converter**: [zhuzhengyi-git.github.io/door-handing-converter-spec/](https://zhuzhengyi-git.github.io/door-handing-converter-spec/)
- **Full illustrated handing guide**: [dooream.com/guides/door-handing-explained/](https://dooream.com/guides/door-handing-explained/)
- **Multipoint lock specification guide**: [dooream.com/guides/multipoint-locks-explained/](https://dooream.com/guides/multipoint-locks-explained/)
- **Oversized pivot door sizing & hardware calculator**: [dooream.com/pivots/#calculator](https://dooream.com/pivots/#calculator)

---

## Why international door handing orders fail

A custom armoured entrance door leaf cannot be re-handed on site. Frame rebates, steel lock keeps, multipoint cylinder offsets, drop-seal plungers, drainage thresholds, concealed power conduits and floor pivot pockets are machined before coating.

- **Outward-opening doors**: US and German DIN 107 letters **agree** (`LHR` = `DIN links`, `RHR` = `DIN rechts`).
- **Inward-opening doors**: US and German DIN 107 letters are **opposites** (`LH` = `DIN rechts`, `RH` = `DIN links`), because US handing is read from outside while DIN 107 is read from the pull side where hinge barrels show.
- **Offset pivot doors**: when the wide walk-through leaf opens inwards, the narrow heel between the pivot pin and frame jamb swings **outwards**. Always check exterior wall sconces, stone reveals, pull bars and step risers along the tail sweep.
- **Double & unequal double doors**: across 678 custom Wuyi factory shop drawings audited in 2026, **78.3%** were multi-leaf pairs (`43.4%` equal double, `22.4%` four-leaf with sidelights, `12.5%` unequal mother-and-son). Always name the **active leaf** seen from outside.

---

## Quick crosswalk table (single, double & offset pivot)

| Door type | Swing | Hinge / pivot / active side (from outside) | US code | German DIN 107 | UK (HTM 59 pull side) | ISO / IS 4043 |
|---|---|---|---|---|---|---|
| Single | Inward | Left hinges | `LH` | `DIN rechts` | Right hand | `5.0` (clockwise closing) |
| Single | Inward | Right hinges | `RH` | `DIN links` | Left hand | `6.0` (anticlockwise closing) |
| Single | Outward | Left hinges | `LHR` | `DIN links` | Left hand | `6.1` (anticlockwise closing) |
| Single | Outward | Right hinges | `RHR` | `DIN rechts` | Right hand | `5.1` (clockwise closing) |
| Double | Inward | Left active leaf | `LHA` | `DIN rechts Gehfluegel` | Symmetrical / wider leaf | `5.0` (active leaf) |
| Double | Inward | Right active leaf | `RHA` | `DIN links Gehfluegel` | Symmetrical / wider leaf | `6.0` (active leaf) |
| Double | Outward | Left active leaf | `LHRA` | `DIN links Gehfluegel` | Symmetrical / wider leaf | `6.1` (active leaf) |
| Double | Outward | Right active leaf | `RHRA` | `DIN rechts Gehfluegel` | Symmetrical / wider leaf | `5.1` (active leaf) |
| Offset pivot | Inward | Left offset axis | `LH (Pivot)` | `DIN rechts` (tail outward) | Right hand | `5.0` |
| Offset pivot | Inward | Right offset axis | `RH (Pivot)` | `DIN links` (tail outward) | Left hand | `6.0` |
| Offset pivot | Outward | Left offset axis | `LHR (Pivot)` | `DIN links` (tail inward) | Left hand | `6.1` |
| Offset pivot | Outward | Right offset axis | `RHR (Pivot)` | `DIN rechts` (tail inward) | Right hand | `5.1` |

Machine-readable tables are included in [`data/door-handing-crosswalk.csv`](data/door-handing-crosswalk.csv) and [`data/door-handing-crosswalk.json`](data/door-handing-crosswalk.json).

---

## Eight-line shop drawing checklist (zero ambiguity)

1. Door tag matching the architectural plan and schedule (e.g. `D01`).
2. Plan sketch showing the leaf at 90°, the swing arc, and `INSIDE` / `OUTSIDE` clearly labelled.
3. `"Seen from outside"` written before any left/right reference.
4. Swing direction (`opens inwards` or `opens outwards`).
5. Hinge side or offset pivot axis distance in millimetres (plus tail sweep direction on pivot doors).
6. Active leaf on pairs (`seen from outside`) and flush-bolt arrangement on the inactive leaf.
7. System-tagged code as cross-check only (`US: LH; DIN rechts`).
8. Signed shop drawing matching the architectural elevation before fabrication begins.

---

## Related engineering resources

- [Door Handing Chart & Full Guide — Dooream](https://dooream.com/guides/door-handing-explained/)
- [Multipoint Locks & Architectural Hardware — Dooream](https://dooream.com/locks/)
- [Oversized Pivot Door Engineering Spec Repo (678-order dataset)](https://github.com/zhuzhengyi-git/oversized-pivot-door-engineering-spec)
- [Interactive Pivot Door Weight & Hardware Calculator](https://dooream.com/pivots/#calculator)

Maintained by **Dooream** (Zhejiang Jingyi Door Industry Co., Ltd., Wuyi, Zhejiang, China). MIT License.
