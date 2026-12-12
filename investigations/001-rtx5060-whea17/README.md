# Case 001 — RTX 5060: PCIe WHEA Event 17 and black screen

**Status:** ongoing; preliminary observations as of 2026-12-12 14:22 BRT (UTC−03). [Português](README.pt-BR.md)

## Environment
Intel Core i5-12400F; Gigabyte B760M Gaming AC DDR4 physical rev. 1.0; Zotac RTX 5060 Twin Edge OC 8 GB; 32 GB DDR4 (XMP 3600 MT/s); Corsair CX650; Windows 11 Pro; NVIDIA 621.40; HDMI and DisplayPort displays; AVerMedia GC311 G2 and OBS for PS5 streaming.

## Incident
Both displays lost signal under light load on December 12. Caps Lock responded and Win+Ctrl+Shift+B produced a beep, but video did not return until reboot. Reliability Monitor showed LiveKernelEvent 1a8; the shortcut itself can trigger a black-screen diagnostic dump, so this is not proof of a GPU fault.

## Evidence
A 14-day System log query returned 62 corrected WHEA-Logger ID 17 events, all attributed to Intel PCIe root port VEN_8086 DEV_460D, BDF 0:1:0. The first observed events coincide with GPU installation on November 30. GPU enumerates at 01:00.0. One inspected event reported CorrectableErrorStatus 0x1 (Receiver Error), UncorrectableErrorStatus 0x0. This does not identify the faulty endpoint or establish causality.

| Date (2026) | Count before interventions |
|---|---:|
| Nov 30 | 4 |
| Dec 1 | 3 |
| Dec 2 | 1 |
| Dec 4 | 1 |
| Dec 5 | 31 |
| Dec 6 | 15 |
| Dec 7 | 1 |
| Dec 11 | 3 |
| Dec 12 | 3 |

Dec 5–6 included OBS streaming. Correlation is not proof.

## Interventions and results
1. Forced CPU PCIe Gen3 temporarily: no errors in a short observation window.
2. Corrected motherboard standoff placement and reseated GPU, improving alignment. Restored PCIe Auto on BIOS F21c.
3. GPU-Z render test (~7 min) and Hogwarts Legacy (~30 min) produced no new events; one additional ID 17 appeared at 10:49:06 during subsequent idle.
4. Updated BIOS F21c to F25 via Q-Flash; restored XMP 3600, Above 4G decoding, ReBAR, CPU/PCH PCIe Auto, disabled platform power management/native ASPM. NVIDIA driver unchanged.
5. Post-update GPU-Z reported PCIe 4.0 x8 under load. After final BIOS configuration, Hogwarts Legacy ran ~30 min. At 12:27 and 14:22, queries since the current boot returned no ID 17 entries. No recurrent black screen reported by cutoff.

## Reproduction and next steps
See [test procedure](TEST_RESULTS.md). Planned: normal use and approximately five-hour PS5/OBS stream on Dec 13; record uptime, event counts and symptoms. If errors recur, preserve evidence and change one variable at a time.

## Open questions
Could firmware, PCIe signal integrity, power-state transitions, driver behavior or GPU hardware explain this? Comparable B760/RTX 50-series cases are welcome.

## Limitations
Multiple variables changed, including mounting and BIOS settings. Observation period is short; no controlled cross-test or raw log archive is published yet. The BIOS update is a candidate intervention, not a proven fix. Data are transcribed from the operator's diagnostic session, not independently verified. No claim that all events had the same error status. Reddit discussion link pending.
