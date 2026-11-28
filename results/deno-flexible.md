## Deno v2.5.4, HERE Flexible Polyline, precision 5

- Runtime: Deno v2.5.4 (V8 14.0.365.5-rusty)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/deno.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 50%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **7.72M** | **925k** | **81.3k** | **8.13k** | **633** | **387k** |
| @here/flexpolyline@0.1.0 | 484k | 53.5k | 5.41k | 477 | 35.3 | 28.6k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **4.75M** | **714k** | **79.5k** | **8.00k** | **812** | **495k** |
| @here/flexpolyline@0.1.0 | 318k | 41.2k | 3.77k | 316 | 25.0 | 17.6k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **77.2** | **92.5** | **81.3** | **81.3** | **63.3** | **56.6** |
| @here/flexpolyline@0.1.0 | 4.84 | 5.35 | 5.41 | 4.77 | 3.53 | 4.19 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **47.5** | **71.4** | **79.5** | **80.0** | **81.2** | **72.4** |
| @here/flexpolyline@0.1.0 | 3.18 | 4.12 | 3.77 | 3.16 | 2.50 | 2.58 |
