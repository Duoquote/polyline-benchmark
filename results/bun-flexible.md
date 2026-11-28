## Bun v1.4.3, HERE Flexible Polyline, precision 5

- Runtime: Bun v1.4.3 (JavaScriptCore)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/bun.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 10%, worst 32%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **8.23M** | **897k** | **91.0k** | **8.84k** | **815** | **381k** |
| @here/flexpolyline@0.1.0 | 198k | 26.4k | 2.50k | 189 | 13.0 | 11.7k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **5.08M** | **937k** | **102k** | **9.82k** | **956** | **424k** |
| @here/flexpolyline@0.1.0 | 143k | 20.2k | 1.79k | 156 | 13.5 | 8.38k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **82.3** | **89.7** | **91.0** | **88.4** | **81.5** | **55.7** |
| @here/flexpolyline@0.1.0 | 1.98 | 2.64 | 2.50 | 1.89 | 1.30 | 1.72 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **50.8** | **93.7** | **102** | **98.2** | **95.6** | **62.1** |
| @here/flexpolyline@0.1.0 | 1.43 | 2.02 | 1.79 | 1.56 | 1.35 | 1.23 |
