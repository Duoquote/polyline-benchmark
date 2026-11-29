## Bun v1.4.3, HERE Flexible Polyline, precision 5

- Runtime: Bun v1.4.3 (JavaScriptCore)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/bun.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 7%, worst 17%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **8.16M** | **885k** | **89.8k** | **8.65k** | **792** | **376k** |
| @here/flexpolyline@0.1.0 | 197k | 26.3k | 2.34k | 183 | 13.2 | 11.6k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **5.05M** | **929k** | **102k** | **9.92k** | **935** | **411k** |
| @here/flexpolyline@0.1.0 | 141k | 20.8k | 1.89k | 167 | 13.7 | 8.43k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **81.6** | **88.5** | **89.8** | **86.5** | **79.2** | **55.1** |
| @here/flexpolyline@0.1.0 | 1.97 | 2.63 | 2.34 | 1.83 | 1.32 | 1.69 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **50.5** | **92.9** | **102** | **99.2** | **93.5** | **60.1** |
| @here/flexpolyline@0.1.0 | 1.41 | 2.08 | 1.89 | 1.67 | 1.37 | 1.23 |
