## Deno v2.5.4, HERE Flexible Polyline, precision 5

- Runtime: Deno v2.5.4 (V8 14.0.365.5-rusty)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/deno.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 3%, worst 12%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **7.63M** | **906k** | **80.5k** | **8.24k** | **638** | **378k** |
| @here/flexpolyline@0.1.0 | 480k | 52.9k | 5.22k | 472 | 34.4 | 28.6k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **4.66M** | **713k** | **79.9k** | **8.07k** | **812** | **487k** |
| @here/flexpolyline@0.1.0 | 313k | 41.4k | 3.73k | 314 | 25.4 | 18.8k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **76.3** | **90.6** | **80.5** | **82.4** | **63.8** | **55.3** |
| @here/flexpolyline@0.1.0 | 4.80 | 5.29 | 5.22 | 4.72 | 3.44 | 4.19 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **46.6** | **71.3** | **79.9** | **80.7** | **81.2** | **71.3** |
| @here/flexpolyline@0.1.0 | 3.13 | 4.14 | 3.73 | 3.14 | 2.54 | 2.75 |
