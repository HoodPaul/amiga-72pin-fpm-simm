# First successful Amiga 4000D hardware test: 7 November 2026

**Kickstart Memory Scan detected 18.00 MB across all five Rev A7 SIMMs.** Paul reported that the A4000D was working. The separate Amiga Test Kit photographs below show the 4 MB and 8 MB variants under test.

## Test configuration

| Item | Observed or reported outcome |
| --- | --- |
| Host for the five-module scan | [Paul’s Amiga 4000D](https://hoodpaul.github.io/amiga-builds/builds/a4000d.html#first-memory-test), AMIGAstore.eu Rev 2B replica motherboard |
| Board design | Rev A7, four-layer custom 72-pin FPM SIMM |
| DRAM | Hyundai HY5118160JC-70, 70 ns FPM, recovered from donor SIMMs |
| Chip RAM | One fully populated **8 MB double-sided** module in dedicated Chip RAM socket; **2.00 MB Chip RAM detected** |
| Fast RAM | Four **4 MB front-only (single-sided)** modules in four Fast RAM sockets; **16.00 MB Fast RAM detected** |
| Utility for the five-module scan | Kickstart Memory Scan. The version is not visible. |
| Screen result | **18.00 MB Total Memory Detected** |
| Breakdown | **Chip 2.00 MB; Fast 16.00 MB; Slow 0.00 MB** |
| Operation | Paul reports that the system is alive and working |
| Evidence | [Test photographs and original scan](hardware-tests/2026-11-07/README.md) |
| Full diagnostic tests | No completed memory-pattern, sustained refresh/retention, graphics/DMA, cold/warm restart, or timed stress-test result supplied |

## Individual module tests

Paul supplied these photographs on 29 December 2026 from the 7 November bench session. The socket photo shows two Hyundai HY5118160JC-70 chips on the front of a Rev A7 module. The two screens show **Amiga Test Kit 1.21** running its single-region memory test.

[![Rev A7 SIMM in a test socket with two Hyundai HY5118160JC-70 chips visible](hardware-tests/2026-11-07/rev-a7-test-socket.webp)](hardware-tests/2026-11-07/rev-a7-test-socket.webp)

| Module | Region shown | Test in progress | Block on screen |
| --- | --- | --- | --- |
| 4 MB single-sided | `00200000–005FFFFF` | Round 2.4, Checkboard #3 | Filling `0x400000–0x47FFFF` |
| 8 MB double-sided | `10000000–107FFFFF` | Round 2.1, Random Fill | Checking `0x10200000–0x1027FFFF` |

| 4.00 MB | 8.00 MB |
| --- | --- |
| [![ATK 1.21 running round 2.4 on the 4 MB region from 00200000 to 005FFFFF](hardware-tests/2026-11-07/rev-a7-atk-4mb.webp)](hardware-tests/2026-11-07/rev-a7-atk-4mb.webp) | [![ATK 1.21 running round 2.1 on the 8 MB region from 10000000 to 107FFFFF](hardware-tests/2026-11-07/rev-a7-atk-8mb.webp)](hardware-tests/2026-11-07/rev-a7-atk-8mb.webp) |

Neither screen gives a final result, an error count or a total run time. The 8 MB range belongs to the individual module test. The A4000D scan below shows how much of that capacity the Chip RAM socket could use.

## Five modules together

<a href="hardware-tests/2026-11-07/rev-a7-five-simms.webp"><img src="hardware-tests/2026-11-07/rev-a7-five-simms.webp" alt="Five black Rev A7 SIMMs fitted together in the Amiga 4000D motherboard sockets" width="400"></a>

[Kickstart Memory Scan showing 18.00 MB](hardware-tests/2026-11-07/a4000d-reva7-memory-scan-18mb.png) · [All photographs](hardware-tests/2026-11-07/README.md)

## Significance

The physical **8 MB** double-sided module is recognised as **2 MB Chip RAM** by this A4000D, as originally intended. This is **not** an 8 MB Chip RAM upgrade; the remaining 6 MB is not available to the host as additional Chip RAM.

The four 4 MB front-only modules are recognised together as the full **16 MB Fast RAM** complement. Thus **both principal Rev A7 assembly variants have achieved successful initial host recognition together in one machine**.

These results replace the earlier 'no prototype assembled or tested' project status for this particular configuration. They do not demonstrate the alternative layout of two double-sided 8 MB modules in Fast slots 1 and 3, nor do they validate other motherboard revisions or all assembled PCBs.

## Donor inventory background

Six donor Hyundai SIMMs were photographed after arrival in late October 2026. The identified memory chips were marked **HY5118160JC-70**. Donor PCB revisions included **6B18AA**, **6B17AA** and **6B15AA**; these markings describe donor PCB revisions rather than different chip specifications.

## Remaining validation

- Run and record a complete memory-pattern test of all recognised RAM, including any errors and test duration.
- Check retention/refresh behaviour and Chip RAM graphics/DMA operation over sustained use.
- Record module identifiers and repeatability across cold and warm starts.
- Build and independently test the remaining two intended A4000D sets. The planned three-system total is **three double-sided 8 MB physical Chip modules plus twelve 4 MB front-only Fast modules**.
- Keep alternative two-8 MB Fast configurations explicitly untested until measured.

## Preservation and provenance

Paul supplied the original installation photograph and Kickstart scan on 7 November 2026. The 29 December update adds the individual tests and a closer view of the five installed SIMMs. The two hardware close-ups exclude barcode labels. The ATK screens are unchanged.

Do not change the accepted Rev A7 KiCad design, assembly BOMs, donor requirements, PCB routing, artwork, JLCPCB files, or historical CAM/DRC findings to reflect this milestone. In particular, initial host recognition does not supersede the separate need for full diagnostic validation.
