# Synthesis results (Cadence Genus 21.14, 10 ns clock, slow corner)

## Area and timing

| Config | Cell area (um²) | Leaf cells | Sequential | Combinational | Worst slack (ps) | TNS | Violating paths |
| --- | --- | --- | --- | --- | --- | --- | --- |
| C0 | 565,326.3 | 49,172 | 21,050 | 28,122 | 5.5 | 0.0 | 0 |
| C1 | 583,752.3 | 54,095 | 21,244 | 32,851 | 10.0 | 0.0 | 0 |
| C2 | 590,606.8 | 54,775 | 21,374 | 33,401 | 2.5 | 0.0 | 0 |
| C3 | 530,494.6 | 46,526 | 19,677 | 26,849 | 1.9 | 0.0 | 0 |
| C4 | 599,780.4 | 62,383 | 21,309 | 41,074 | 15.5 | 0.0 | 0 |
| C5 | 1,125,449.7 | 110,647 | 40,638 | 70,009 | 0.3 | 0.0 | 0 |

## Power

| Config | Leakage (mW) | Internal (mW) | Switching (mW) | Total (mW) | Register share |
| --- | --- | --- | --- | --- | --- |
| C0 | 3.315 | 32.646 | 1.077 | 37.038 | 93.84% |
| C1 | 3.403 | 33.463 | 1.080 | 37.946 | 92.72% |
| C2 | 3.451 | 31.427 | 0.515 | 35.393 | 95.53% |
| C3 | 3.095 | 30.494 | 1.031 | 34.619 | 93.11% |
| C4 | 3.351 | 33.825 | 1.231 | 38.406 | 91.73% |
| C5 | 6.655 | 64.541 | 2.045 | 73.236 | 91.79% |

Power numbers are synthesis estimates with default switching activity (not SAIF-based). Memory, latch and clock categories are 0 because no macros, latches or clock tree exist yet.
