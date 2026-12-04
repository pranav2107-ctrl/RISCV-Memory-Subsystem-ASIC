# Functional verification results (Cadence Xcelium)

## Unit-level testbenches

| Testbench | Result | Checks |
| --- | --- | --- |
| lsu_tb | PASSED | 271 |
| store_buffer_tb | PASSED | 50 |
| cache_tag_array_tb | PASSED | 13 |
| cache_data_array_tb | PASSED | 12 |
| repl_unit_tb | PASSED | 14 |
| bus_tb | PASSED | 2398 checks, 3001 transactions |
| cfg_regs_tb | PASSED | 28 |

## Cache, subsystem and program level

| Config | cache_tb checks | mem_subsystem_tb checks | soc_tb (memcpy / bsort / dot / matmul) |
| --- | --- | --- | --- |
| C0 | 4761 | 16311 | PASSED x4 |
| C1 | 4695 | 16323 | PASSED x4 |
| C2 | 4734 | 16391 | PASSED x4 |
| C3 | 4744 | 16311 | PASSED x4 |
| C4 | 4758 | 16283 | PASSED x4 |
| C5 | 4704 | 16315 | PASSED x4 |
| icache_C2 | 6010 | n/a | n/a |
| lru_C2 | 4741 | 16328 | n/a |
| lru_C4_stb2 | n/a | 16327 | n/a |

Program references: memcpy 411 instructions (97 words), bubble sort 3637 (69 words), dot product 1603 (112 words), matrix multiply 17,846 (193 words). All 24 program runs (4 programs x 6 configurations) passed.
