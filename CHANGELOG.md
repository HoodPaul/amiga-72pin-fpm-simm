# Changelog

Selected project milestones. Source revisions, fabrication progress and hardware
validation are separate; see [project history](docs/PROJECT-HISTORY.md).

## 29 December 2026 · Project name

- Added the 1M×16 DRAM organisation to the [project name](README.md) to distinguish it from the 1M×4 design. Both capacities still use the Rev A7 PCB.

## 29 December 2026 · Memory test photographs

- Added [photographs of the 4 MB and 8 MB tests and the five fitted SIMMs](docs/hardware-tests/2026-11-07/README.md). Recorded the displayed address ranges and test stages separately from the 18 MB Kickstart scan.

## 29 December 2026 · KiCad board previews

- Added front and rear KiCad renders of the bare Rev A7 SIMM to the README. The original layout drawings remain available.

## 29 December 2026 · Project links, reproduction and safety

- Linked the A7 and X1 SIMM designs and the A4000D IDE expansion. Aligned the project history and handover with the existing A4000D test report.
- Added the [safety notice](DISCLAIMER.md) and a warning in the README.
- Clarified [permission for personal and non-commercial builds](NOTICE.md#permission-to-reproduce) and how to request commercial use. The PCB and fabrication files are unchanged.

## 9 November 2026: alternative DRAM sourcing research

- Add **LG/GoldStar GM71C18160CJ-6/-7** and **Samsung KM416C1200AJ-6/-7** as **high-confidence, untested candidate** replacements for future Rev A7 builds.
- Record FPM, 5 V, 1M × 16, 1K refresh and SOJ package requirements, source references, excluded similarly named parts and a physical validation plan.
- No alternative chips have been tested in the A4000D. The proven Hyundai assembly, KiCad design, footprints, existing BOMs and manufacturing outputs are unchanged.

## 7 November 2026 · First Amiga 4000D test

- [Kickstart Memory Scan detected 18 MB](docs/2026-11-07-FIRST-A4000D-HARDWARE-TEST.md) across five A7 modules. Extended testing remains outstanding.

## Unreleased documentation change, 24 October 2026

- Record Paul's report that PCB fabrication is complete and the 15 JLCPCB boards are in transit.
- Add shared AI instructions, Claude entry point, current handover, documentation index, design/development/testing guides, a blank hardware test log, contribution guidance and decision records.
- Correct the fabrication note's superseded confirmation status without changing the original exports.
- Native CAD, BOMs, libraries, Gerbers, drills and archived validation reports are unchanged.

## Recorded on 21 October 2026

- Owner-reported PCBs in manufacture and donor RAM in transit.

## A7 design history

A7 preserves the accepted four-layer routing and uploaded manual artwork while
adding JMC branding and aligning PD references. See the detailed
[revision history](docs/PROJECT-HISTORY.md) and [production CAM review](docs/JLCPCB-PRODUCTION-REVIEW.md).
No assembled-module hardware validation is recorded at this checkpoint.
