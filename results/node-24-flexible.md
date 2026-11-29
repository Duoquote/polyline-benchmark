## Node v24.22.3, HERE Flexible Polyline, precision 5

- Runtime: Node v24.22.3 (V8 13.6.233.17-node.63)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 3%, worst 12%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **7.54M** | **897k** | **78.3k** | **7.84k** | **612** | **370k** |
| @here/flexpolyline@0.1.0 | 491k | 54.6k | 5.44k | 481 | 35.1 | 29.2k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **4.74M** | **729k** | **79.9k** | **8.12k** | **799** | **491k** |
| @here/flexpolyline@0.1.0 | 333k | 41.9k | 3.82k | 323 | 26.3 | 19.5k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **75.4** | **89.7** | **78.3** | **78.4** | **61.2** | **54.2** |
| @here/flexpolyline@0.1.0 | 4.91 | 5.46 | 5.44 | 4.81 | 3.51 | 4.27 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (flexible)** | **47.4** | **72.9** | **79.9** | **81.2** | **79.9** | **71.8** |
| @here/flexpolyline@0.1.0 | 3.33 | 4.19 | 3.82 | 3.23 | 2.63 | 2.85 |
