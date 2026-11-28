## Node v24.22.3, HERE Flexible Polyline, precision 5

- Runtime: Node v24.22.3 (V8 13.6.233.17-node.63)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 3%, worst 14%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **7.58M** | **897k** | **78.9k** | **7.77k** | **610** | **375k** |
| @here/flexpolyline@0.1.0 | 496k | 54.3k | 5.47k | 486 | 35.6 | 29.4k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **4.83M** | **734k** | **79.7k** | **8.05k** | **812** | **490k** |
| @here/flexpolyline@0.1.0 | 328k | 42.3k | 3.85k | 318 | 25.1 | 19.2k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **75.8** | **89.7** | **78.9** | **77.7** | **61.0** | **54.9** |
| @here/flexpolyline@0.1.0 | 4.96 | 5.43 | 5.47 | 4.86 | 3.56 | 4.30 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (flexible)** | **48.3** | **73.4** | **79.7** | **80.5** | **81.2** | **71.7** |
| @here/flexpolyline@0.1.0 | 3.28 | 4.23 | 3.85 | 3.18 | 2.51 | 2.82 |
