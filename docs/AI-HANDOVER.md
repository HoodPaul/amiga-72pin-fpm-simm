# AI handover for Amiga 72-pin FPM SIMM (1M×16)

Last updated: 29 December 2026.

Reviewed source baseline: `585b9872bba091a76626c91eca698f355505787c` on `main`.
This identifies the source reviewed before this documentation change, not a
claim that a later checkout or manufacturing batch uses that exact commit.

## 29 December 2026 · SIMM project names

Use **Amiga 72-pin FPM SIMM (1M×16)** for this design and **Rev A7** for the PCB revision. The separate [Amiga 72-pin FPM SIMM (1M×4)](https://github.com/HoodPaul/amiga-72pin-fpm-simm-1mx4) uses Rev X1. The chip organisation distinguishes the designs because both support 4 MB and 8 MB assemblies.

Checked the project links, chip counts and documentation changes against `585b9872bba0`. The CAD, BOMs, manufacturing files and test evidence are unchanged. The next hardware check is still a complete memory test with duration and errors recorded.

## 29 December 2026 · Test photographs

Checked the [photographs](hardware-tests/2026-11-07/README.md), ATK address ranges, module sizes, links and documentation changes against `d3e99a2dc383`. The 4 MB and 8 MB single-region tests were in progress. The five-module result remains 18 MB detected. Record the duration, patterns, final result and any errors on the next complete run. The design, assembly files, manufacturing data and archived checks are unchanged.

## 29 December 2026 · KiCad board previews

Rendered both sides of the Rev A7 SIMM in KiCad 10.0.9 from `b1f5bc1b3c89`. The temporary render copy hides components and solder paste to show the gold pads. Checked the images, board markings and local links. The PCB and manufacturing files are unchanged.

The initial A4000D result remains 18 MB detected. Extended memory and refresh tests are still outstanding.

## 29 December 2026 · Project links

Linked the A7 and X1 SIMM designs and the A4000D IDE expansion. Aligned the project history and handover with the existing A4000D test report. Checked the README links and reviewed the file changes against `7ffd5dba6821`. The design and manufacturing files are unchanged.

## 29 December 2026 · Reproduction and safety

The [safety notice](../DISCLAIMER.md) and [reproduction terms](../NOTICE.md#permission-to-reproduce) apply to this project. Personal and non-commercial builds are free of licence fees. Sales and other commercial use require permission. Preserve the existing artwork and template credits. This update changes no design or manufacturing files and adds no hardware test results.

## Resume here

Read [AGENTS.md](../AGENTS.md), the [documentation index](README.md),
[main README](../README.md) and [source workflow](../source/WORKFLOW.md).
The project is the A7 common PCB for 4 MB single-sided and 8 MB double-sided
5 V FPM modules, intended for Amiga 4000 experiments. Paul of UK Computing,
Jon of JMC Electronics and AI assistance through Codex are credited collaborators.

## Current hardware evidence

The [7 November 2026 A4000D test](2026-11-07-FIRST-A4000D-HARDWARE-TEST.md) recorded 2 MB of Chip RAM from one 8 MB double-sided SIMM and 16 MB of Fast RAM from four 4 MB single-sided SIMMs. All five used Hyundai HY5118160JC-70 chips. Extended diagnostics are still pending. The alternative configuration with two 8 MB Fast RAM modules remains untested. Record extended memory and retention test results for this configuration before drawing broader conclusions.

## Position on 24 October 2026

- **24 October 2026, owner report:** fabrication of the **15 JLCPCB PCBs is complete and the boards are in transit**. No independent carrier verification was performed.
- Receipt, finished-board inspection, assembly, socket fit and Amiga testing remain pending. Do not describe the first prototype as operational.
- Donor RAM was last reported in transit on 21 October. No later donor receipt or passive-component purchase confirmation has been supplied.
- Production-file review is complete for the package identified in [JLCPCB review](JLCPCB-PRODUCTION-REVIEW.md). Do not repeat its historical confirmation step or assume it validates another package.
- Current order finish is ENIG 2 microinch, with no bevel, black mask and white silk. The older PCBWay hard-gold/bevel proposal is historical.
- This change adds AI/project guides and updates status only. Native CAD, libraries, BOMs, Gerbers, drills and validation reports are unchanged. No new KiCad, electrical or physical testing is claimed.

## 9 November 2026: untested DRAM sourcing options

LG/GoldStar **GM71C18160CJ-6/-7** and Samsung **KM416C1200AJ-6/-7** have been added to [compatibility research](compatibility-research.md#high-confidence-lggoldstar-and-samsung-alternatives-untested-9-november-2026) as **promising but entirely untested** candidates. Their 5 V, 1M × 16 FPM, 1K-refresh and 42-pin SOJ characteristics are consistent with the original Hyundai design requirements. Confirm exact part pinout/physical dimensions and carry out full hardware validation before changing any assembly BOM or calling a candidate proven. The successful 7 November 2026 A4000D test continues to apply only to Hyundai HY5118160JC-70.

## Important corrections to older chat context

Use the delivered BOM: capacitors are **220 nF / 0805**, not 100 nF. The 70 ns
4 MB build fits PD1/PD2/PD3; the 8 MB build fits only PD3 amongst PD links.
PD4 stays open. R1/R2 are 0 ohm rear-rank links and R3/R4 are 10 kohm pull-ups
for 8 MB only. See [assembly options](../assembly-options.csv) and
[assembly guide](ASSEMBLY.md), which remain authoritative.

The 2 MB Chip RAM goal uses the four-chip 8 MB assembly with unused capacity;
it is not a separately validated 2 MB module. The two-module 8 MB Fast RAM
configuration also remains a host-wiring inference pending tests.

## Established validation limits

Saved reports record 864 tracks, 195 vias, zero unconnected items and 321 logical
mapping assertions. They also retain 144 contact-edge errors, 46 parity warnings
and seven ignored DRC check types. No ERC report is included. The native CAD/DRC
figures remain dated saved-data findings and were not rerun for this change.

On 24 October, `source/review_mapping.py` was rerun against the reviewed
`docs/design-data.json` in a separate working copy: **321 assertions passed**.
The generated report was not substituted for the archived repository report.
This verifies JSON logical mapping only, not native CAD parity, timing or hardware.
Read [testing](TESTING.md) and [compatibility research](compatibility-research.md).

## Next actions recorded on 24 October 2026

1. Review this documentation PR; merge only when authorised.
2. When boards arrive, record receipt and inspect quantity, thickness, edges, contacts, mask/silk and artwork before fitting.
3. Confirm donor arrival and complete chip markings; test donors before removal where equipment permits. Confirm the passive parts against the selected BOM.
4. Follow [assembly](ASSEMBLY.md), then use the [hardware test log](HARDWARE-TEST-LOG.md) for staged inspection and actual host results.
5. Keep failed/unproven configurations visible and distinguish source findings from physical measurements. Record future circuit changes as a new reviewed revision; preserve the manufactured A7 baseline.

Do not invent tracking, arrival dates, measured results, successful tests or
manufacturer certificates. Update this current record after each meaningful
session, with PR/commit, real checks and outstanding work. Keep manufacturing
history in [PROJECT-HISTORY.md](PROJECT-HISTORY.md) rather than duplicating it.
