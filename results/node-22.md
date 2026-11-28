## Node v22.23.5, precision 5

- Runtime: Node v22.23.5 (V8 12.4.254.21-node.57)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 100%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 8.19M | **1.24M** | **130k** | **12.4k** | 262 | **500k** |
| @placemarkio/polyline@2.0.3 | 8.52M | 959k | 86.2k | 8.82k | **275** | 374k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.13M | 1.10M | 107k | 9.64k | 167 | 409k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.30M | 1.12M | 107k | 9.58k | 159 | 410k |
| **@duoquote/polytini@0.1.10 (lite)** | 8.64M | 1.12M | 102k | 9.17k | 169 | 399k |
| @mapbox/polyline@1.2.1 | **8.66M** | 955k | 86.3k | 8.70k | 252 | 367k |
| @googlemaps/polyline-codec@1.0.28 | 6.67M | 1.08M | 110k | 10.0k | 173 | 383k |
| google-polyline@2.0.0 | 7.54M | 896k | 78.1k | 7.51k | 232 | 339k |
| @pirxpilot/google-polyline@4.0.1 | 6.73M | 757k | 70.3k | 7.07k | 228 | 304k |
| polyline-encoded@0.0.9 | 2.03M | 251k | 22.4k | 1.98k | 56.9 | 133k |
| @lp-labs/polyline-codec@0.1.0 | 560k | 72.0k | 6.49k | 524 | 34.0 | 33.0k |
| decode-google-map-polyline@1.0.1 | 132k | 21.6k | 2.17k | 205 | 13.7 | 14.4k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 7.66M | **1.44M** | **145k** | **13.5k** | **1.20k** | **539k** |
| **@duoquote/polytini@0.1.10 (wasm)** | **8.13M** | 1.28M | 129k | 9.29k | 910 | 404k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.67M | 831k | 86.7k | 8.61k | 440 | 502k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.14M | 771k | 81.6k | 8.11k | 428 | 478k |
| google-polyline@2.0.0 | 5.11M | 677k | 65.0k | 5.08k | 159 | 234k |
| @pirxpilot/google-polyline@4.0.1 | 4.18M | 586k | 68.0k | 5.33k | 165 | 240k |
| @placemarkio/polyline@2.0.3 | 3.43M | 551k | 51.8k | 4.42k | 140 | 198k |
| @mapbox/polyline@1.2.1 | 2.98M | 488k | 46.2k | 3.95k | 132 | 175k |
| @googlemaps/polyline-codec@1.0.28 | 1.56M | 221k | 19.7k | 1.34k | 107 | 88.8k |
| @lp-labs/polyline-codec@0.1.0 | 752k | 94.1k | 8.54k | 743 | 48.7 | 40.9k |
| polyline-encoded@0.0.9 | 168k | 17.8k | 1.70k | 166 | 16.1 | 10.4k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 0.95x | **1.30x** | **1.50x** | **1.42x** | 1.04x | **1.36x** |
| @placemarkio/polyline@2.0.3 | 0.98x | 1.00x | 1.00x | 1.01x | **1.10x** | 1.02x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.94x | 1.15x | 1.24x | 1.11x | 0.67x | 1.11x |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.96x | 1.17x | 1.24x | 1.10x | 0.63x | 1.12x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.00x | 1.17x | 1.19x | 1.05x | 0.67x | 1.09x |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.77x | 1.13x | 1.27x | 1.15x | 0.69x | 1.04x |
| google-polyline@2.0.0 | 0.87x | 0.94x | 0.91x | 0.86x | 0.92x | 0.92x |
| @pirxpilot/google-polyline@4.0.1 | 0.78x | 0.79x | 0.82x | 0.81x | 0.91x | 0.83x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.26x | 0.23x | 0.23x | 0.36x |
| @lp-labs/polyline-codec@0.1.0 | 0.06x | 0.08x | 0.08x | 0.06x | 0.14x | 0.09x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.02x | 0.03x | 0.02x | 0.05x | 0.04x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 2.57x | **2.96x** | **3.14x** | **3.42x** | **9.08x** | **3.08x** |
| **@duoquote/polytini@0.1.10 (wasm)** | **2.73x** | 2.63x | 2.80x | 2.35x | 6.91x | 2.31x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.90x | 1.70x | 1.88x | 2.18x | 3.34x | 2.88x |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.72x | 1.58x | 1.77x | 2.05x | 3.25x | 2.74x |
| google-polyline@2.0.0 | 1.72x | 1.39x | 1.41x | 1.29x | 1.21x | 1.34x |
| @pirxpilot/google-polyline@4.0.1 | 1.40x | 1.20x | 1.47x | 1.35x | 1.26x | 1.37x |
| @placemarkio/polyline@2.0.3 | 1.15x | 1.13x | 1.12x | 1.12x | 1.06x | 1.13x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.52x | 0.45x | 0.43x | 0.34x | 0.81x | 0.51x |
| @lp-labs/polyline-codec@0.1.0 | 0.25x | 0.19x | 0.19x | 0.19x | 0.37x | 0.23x |
| polyline-encoded@0.0.9 | 0.06x | 0.04x | 0.04x | 0.04x | 0.12x | 0.06x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.28M | **878k** | 89.0k | 9.92k | 1.19k | **377k** |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 1.91M | 849k | **94.3k** | **11.0k** | **1.26k** | 355k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **5.30M** | 616k | 57.9k | 4.66k | 420 | 266k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | 7.75M | 1.49M | 152k | **14.4k** | **1.19k** | **567k** |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **9.10M** | **1.55M** | **157k** | 11.0k | 1.01k | 463k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.00M | 552k | 49.1k | 3.59k | 132 | 183k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **598k** |
| **@duoquote/polytini@0.1.10** | 500k |
| **@duoquote/polytini@0.1.10 (wasm)** | 410k |
| **@duoquote/polytini@0.1.10 (web entry)** | 409k |
| **@duoquote/polytini@0.1.10 (lite)** | 399k |
| @googlemaps/polyline-codec@1.0.28 | 383k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 377k |
| @placemarkio/polyline@2.0.3 | 374k |
| @mapbox/polyline@1.2.1 | 367k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 355k |
| google-polyline@2.0.0 | 339k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 319k |
| @pirxpilot/google-polyline@4.0.1 | 304k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 266k |
| polyline-encoded@0.0.9 | 133k |
| @lp-labs/polyline-codec@0.1.0 | 33.0k |
| decode-google-map-polyline@1.0.1 | 14.4k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **567k** |
| **@duoquote/polytini@0.1.10** | 539k |
| **@duoquote/polytini@0.1.10 (lite)** | 502k |
| **@duoquote/polytini@0.1.10 (web entry)** | 478k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 463k |
| **@duoquote/polytini@0.1.10 (wasm)** | 404k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 383k |
| @pirxpilot/google-polyline@4.0.1 | 240k |
| google-polyline@2.0.0 | 234k |
| @placemarkio/polyline@2.0.3 | 198k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 183k |
| @mapbox/polyline@1.2.1 | 175k |
| @googlemaps/polyline-codec@1.0.28 | 88.8k |
| @lp-labs/polyline-codec@0.1.0 | 40.9k |
| polyline-encoded@0.0.9 | 10.4k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 81.9 | **124** | **130** | **124** | 26.2 | **73.1** |
| @placemarkio/polyline@2.0.3 | 85.2 | 95.9 | 86.2 | 88.2 | **27.5** | 54.7 |
| **@duoquote/polytini@0.1.10 (web entry)** | 81.3 | 110 | 107 | 96.4 | 16.7 | 59.8 |
| **@duoquote/polytini@0.1.10 (wasm)** | 83.0 | 112 | 107 | 95.8 | 15.9 | 60.0 |
| **@duoquote/polytini@0.1.10 (lite)** | 86.4 | 112 | 102 | 91.7 | 16.9 | 58.4 |
| @mapbox/polyline@1.2.1 | **86.6** | 95.5 | 86.3 | 87.0 | 25.2 | 53.7 |
| @googlemaps/polyline-codec@1.0.28 | 66.7 | 108 | 110 | 100 | 17.3 | 56.1 |
| google-polyline@2.0.0 | 75.4 | 89.6 | 78.1 | 75.1 | 23.2 | 49.6 |
| @pirxpilot/google-polyline@4.0.1 | 67.3 | 75.7 | 70.3 | 70.7 | 22.8 | 44.5 |
| polyline-encoded@0.0.9 | 20.3 | 25.1 | 22.4 | 19.8 | 5.69 | 19.4 |
| @lp-labs/polyline-codec@0.1.0 | 5.60 | 7.20 | 6.49 | 5.24 | 3.40 | 4.83 |
| decode-google-map-polyline@1.0.1 | 1.32 | 2.16 | 2.17 | 2.05 | 1.37 | 2.10 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 76.6 | **144** | **145** | **135** | **120** | **78.8** |
| **@duoquote/polytini@0.1.10 (wasm)** | **81.3** | 128 | 129 | 92.9 | 91.0 | 59.1 |
| **@duoquote/polytini@0.1.10 (lite)** | 56.7 | 83.1 | 86.7 | 86.1 | 44.0 | 73.5 |
| **@duoquote/polytini@0.1.10 (web entry)** | 51.4 | 77.1 | 81.6 | 81.1 | 42.8 | 69.9 |
| google-polyline@2.0.0 | 51.1 | 67.7 | 65.0 | 50.8 | 15.9 | 34.3 |
| @pirxpilot/google-polyline@4.0.1 | 41.8 | 58.6 | 68.0 | 53.3 | 16.5 | 35.2 |
| @placemarkio/polyline@2.0.3 | 34.3 | 55.1 | 51.8 | 44.2 | 14.0 | 29.0 |
| @mapbox/polyline@1.2.1 | 29.8 | 48.8 | 46.2 | 39.5 | 13.2 | 25.6 |
| @googlemaps/polyline-codec@1.0.28 | 15.6 | 22.1 | 19.7 | 13.4 | 10.7 | 13.0 |
| @lp-labs/polyline-codec@0.1.0 | 7.52 | 9.41 | 8.54 | 7.43 | 4.87 | 5.99 |
| polyline-encoded@0.0.9 | 1.68 | 1.78 | 1.70 | 1.66 | 1.61 | 1.52 |
