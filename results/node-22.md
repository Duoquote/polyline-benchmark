## Node v22.23.5, precision 5

- Runtime: Node v22.23.5 (V8 12.4.254.21-node.57)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 5%, worst 95%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.05M | **1.19M** | **127k** | **12.4k** | 262 | **495k** |
| @mapbox/polyline@1.2.1 | **8.73M** | 951k | 85.3k | 8.66k | 277 | 353k |
| **@duoquote/polytini@0.1.12 (lite)** | 8.47M | 1.11M | 102k | 9.19k | 168 | 388k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.15M | 1.09M | 104k | 9.51k | 159 | 400k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.22M | 1.08M | 104k | 9.52k | 159 | 393k |
| @placemarkio/polyline@2.0.3 | 8.51M | 948k | 86.5k | 8.38k | 249 | 361k |
| @googlemaps/polyline-codec@1.0.28 | 6.53M | 1.07M | 106k | 9.69k | 165 | 378k |
| google-polyline@2.0.0 | 7.55M | 859k | 71.7k | 7.37k | **311** | 334k |
| @pirxpilot/google-polyline@4.0.1 | 6.68M | 737k | 68.2k | 6.97k | 232 | 303k |
| polyline-encoded@0.0.9 | 1.87M | 235k | 22.0k | 1.91k | 58.1 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 552k | 70.2k | 6.46k | 529 | 33.2 | 31.8k |
| decode-google-map-polyline@1.0.1 | 127k | 21.2k | 2.14k | 205 | 13.5 | 13.9k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **10.9M** | **1.93M** | **200k** | **17.7k** | **1.49k** | 534k |
| **@duoquote/polytini@0.1.12** | 8.31M | 1.70M | 171k | 15.9k | 1.29k | **559k** |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.29M | 810k | 87.2k | 8.73k | 437 | 497k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.54M | 820k | 84.3k | 8.47k | 442 | 495k |
| google-polyline@2.0.0 | 5.03M | 674k | 64.5k | 4.99k | 158 | 235k |
| @pirxpilot/google-polyline@4.0.1 | 4.12M | 564k | 66.4k | 5.18k | 161 | 237k |
| @placemarkio/polyline@2.0.3 | 3.35M | 533k | 49.9k | 4.30k | 136 | 191k |
| @mapbox/polyline@1.2.1 | 3.09M | 483k | 45.2k | 3.91k | 130 | 176k |
| @googlemaps/polyline-codec@1.0.28 | 1.55M | 218k | 19.0k | 1.30k | 108 | 88.9k |
| @lp-labs/polyline-codec@0.1.0 | 740k | 93.0k | 8.21k | 724 | 47.6 | 41.3k |
| polyline-encoded@0.0.9 | 164k | 17.5k | 1.68k | 161 | 15.9 | 11.1k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 0.92x | **1.25x** | **1.48x** | **1.44x** | 0.95x | **1.40x** |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| **@duoquote/polytini@0.1.12 (lite)** | 0.97x | 1.17x | 1.19x | 1.06x | 0.61x | 1.10x |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.93x | 1.15x | 1.22x | 1.10x | 0.57x | 1.13x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.94x | 1.14x | 1.22x | 1.10x | 0.58x | 1.11x |
| @placemarkio/polyline@2.0.3 | 0.97x | 1.00x | 1.02x | 0.97x | 0.90x | 1.02x |
| @googlemaps/polyline-codec@1.0.28 | 0.75x | 1.13x | 1.24x | 1.12x | 0.59x | 1.07x |
| google-polyline@2.0.0 | 0.87x | 0.90x | 0.84x | 0.85x | **1.12x** | 0.95x |
| @pirxpilot/google-polyline@4.0.1 | 0.76x | 0.77x | 0.80x | 0.80x | 0.84x | 0.86x |
| polyline-encoded@0.0.9 | 0.21x | 0.25x | 0.26x | 0.22x | 0.21x | 0.35x |
| @lp-labs/polyline-codec@0.1.0 | 0.06x | 0.07x | 0.08x | 0.06x | 0.12x | 0.09x |
| decode-google-map-polyline@1.0.1 | 0.01x | 0.02x | 0.03x | 0.02x | 0.05x | 0.04x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **3.53x** | **3.99x** | **4.43x** | **4.53x** | **11x** | 3.03x |
| **@duoquote/polytini@0.1.12** | 2.69x | 3.53x | 3.78x | 4.06x | 9.93x | **3.17x** |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.71x | 1.68x | 1.93x | 2.23x | 3.37x | 2.82x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.79x | 1.70x | 1.86x | 2.17x | 3.40x | 2.81x |
| google-polyline@2.0.0 | 1.62x | 1.40x | 1.43x | 1.27x | 1.22x | 1.33x |
| @pirxpilot/google-polyline@4.0.1 | 1.33x | 1.17x | 1.47x | 1.33x | 1.24x | 1.34x |
| @placemarkio/polyline@2.0.3 | 1.08x | 1.10x | 1.10x | 1.10x | 1.05x | 1.09x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.50x | 0.45x | 0.42x | 0.33x | 0.83x | 0.50x |
| @lp-labs/polyline-codec@0.1.0 | 0.24x | 0.19x | 0.18x | 0.19x | 0.37x | 0.23x |
| polyline-encoded@0.0.9 | 0.05x | 0.04x | 0.04x | 0.04x | 0.12x | 0.06x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.28M | **996k** | **106k** | **12.1k** | **1.52k** | **421k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.08M | 825k | 92.1k | 10.7k | 1.23k | 361k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **5.28M** | 616k | 58.0k | 4.64k | 420 | 266k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **11.9M** | **2.55M** | **273k** | **24.7k** | **1.80k** | 628k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 7.77M | 1.71M | 182k | 16.7k | 1.40k | **631k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 2.93M | 542k | 48.3k | 3.50k | 130 | 176k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **714k** |
| **@duoquote/polytini@0.1.12** | 495k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 421k |
| **@duoquote/polytini@0.1.12 (web entry)** | 400k |
| **@duoquote/polytini@0.1.12 (wasm)** | 393k |
| **@duoquote/polytini@0.1.12 (lite)** | 388k |
| @googlemaps/polyline-codec@1.0.28 | 378k |
| @placemarkio/polyline@2.0.3 | 361k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 361k |
| @mapbox/polyline@1.2.1 | 353k |
| google-polyline@2.0.0 | 334k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 314k |
| @pirxpilot/google-polyline@4.0.1 | 303k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 266k |
| polyline-encoded@0.0.9 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 31.8k |
| decode-google-map-polyline@1.0.1 | 13.9k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (Float64Array)** | **631k** |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 628k |
| **@duoquote/polytini@0.1.12** | 559k |
| **@duoquote/polytini@0.1.12 (wasm)** | 534k |
| **@duoquote/polytini@0.1.12 (web entry)** | 497k |
| **@duoquote/polytini@0.1.12 (lite)** | 495k |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 475k |
| @pirxpilot/google-polyline@4.0.1 | 237k |
| google-polyline@2.0.0 | 235k |
| @placemarkio/polyline@2.0.3 | 191k |
| @mapbox/polyline@1.2.1 | 176k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 176k |
| @googlemaps/polyline-codec@1.0.28 | 88.9k |
| @lp-labs/polyline-codec@0.1.0 | 41.3k |
| polyline-encoded@0.0.9 | 11.1k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 80.5 | **119** | **127** | **124** | 26.2 | **72.5** |
| @mapbox/polyline@1.2.1 | **87.3** | 95.1 | 85.3 | 86.6 | 27.7 | 51.6 |
| **@duoquote/polytini@0.1.12 (lite)** | 84.7 | 111 | 102 | 91.9 | 16.8 | 56.8 |
| **@duoquote/polytini@0.1.12 (web entry)** | 81.5 | 109 | 104 | 95.1 | 15.9 | 58.6 |
| **@duoquote/polytini@0.1.12 (wasm)** | 82.2 | 108 | 104 | 95.2 | 15.9 | 57.5 |
| @placemarkio/polyline@2.0.3 | 85.1 | 94.8 | 86.5 | 83.8 | 24.9 | 52.8 |
| @googlemaps/polyline-codec@1.0.28 | 65.3 | 107 | 106 | 96.9 | 16.5 | 55.3 |
| google-polyline@2.0.0 | 75.5 | 85.9 | 71.7 | 73.7 | **31.1** | 48.9 |
| @pirxpilot/google-polyline@4.0.1 | 66.8 | 73.7 | 68.2 | 69.7 | 23.2 | 44.3 |
| polyline-encoded@0.0.9 | 18.7 | 23.5 | 22.0 | 19.1 | 5.81 | 18.2 |
| @lp-labs/polyline-codec@0.1.0 | 5.52 | 7.02 | 6.46 | 5.29 | 3.32 | 4.66 |
| decode-google-map-polyline@1.0.1 | 1.27 | 2.12 | 2.14 | 2.05 | 1.35 | 2.04 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **109** | **193** | **200** | **177** | **149** | 78.1 |
| **@duoquote/polytini@0.1.12** | 83.1 | 170 | 171 | 159 | 129 | **81.8** |
| **@duoquote/polytini@0.1.12 (web entry)** | 52.9 | 81.0 | 87.2 | 87.3 | 43.7 | 72.7 |
| **@duoquote/polytini@0.1.12 (lite)** | 55.4 | 82.0 | 84.3 | 84.7 | 44.2 | 72.4 |
| google-polyline@2.0.0 | 50.3 | 67.4 | 64.5 | 49.9 | 15.8 | 34.3 |
| @pirxpilot/google-polyline@4.0.1 | 41.2 | 56.4 | 66.4 | 51.8 | 16.1 | 34.6 |
| @placemarkio/polyline@2.0.3 | 33.5 | 53.3 | 49.9 | 43.0 | 13.6 | 28.0 |
| @mapbox/polyline@1.2.1 | 30.9 | 48.3 | 45.2 | 39.1 | 13.0 | 25.8 |
| @googlemaps/polyline-codec@1.0.28 | 15.5 | 21.8 | 19.0 | 13.0 | 10.8 | 13.0 |
| @lp-labs/polyline-codec@0.1.0 | 7.40 | 9.30 | 8.21 | 7.24 | 4.76 | 6.04 |
| polyline-encoded@0.0.9 | 1.64 | 1.75 | 1.68 | 1.61 | 1.59 | 1.62 |
