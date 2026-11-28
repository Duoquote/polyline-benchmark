## Node v23.11.1, precision 5

- Runtime: Node v23.11.1 (V8 12.9.202.28-node.14)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 5%, worst 88%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 9.03M | **1.23M** | **135k** | **12.7k** | 244 | **496k** |
| @placemarkio/polyline@2.0.3 | 9.61M | 1.01M | 90.2k | 9.32k | **386** | 370k |
| @mapbox/polyline@1.2.1 | **10.1M** | 951k | 93.7k | 9.39k | 339 | 361k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.66M | 1.22M | 112k | 10.0k | 177 | 418k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.89M | 1.17M | 111k | 10.1k | 179 | 420k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.75M | 1.16M | 112k | 10.0k | 175 | 417k |
| @googlemaps/polyline-codec@1.0.28 | 7.55M | 1.17M | 117k | 10.8k | 182 | 388k |
| google-polyline@2.0.0 | 8.69M | 935k | 79.3k | 7.76k | 238 | 336k |
| @pirxpilot/google-polyline@4.0.1 | 7.53M | 782k | 71.1k | 7.17k | 269 | 313k |
| polyline-encoded@0.0.9 | 2.08M | 243k | 24.2k | 2.17k | 65.8 | 131k |
| @lp-labs/polyline-codec@0.1.0 | 571k | 72.3k | 6.57k | 550 | 32.8 | 33.5k |
| decode-google-map-polyline@1.0.1 | 141k | 23.7k | 2.48k | 225 | 14.8 | 15.5k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **7.55M** | **1.39M** | 139k | **12.6k** | **1.13k** | **525k** |
| **@duoquote/polytini@0.1.10 (wasm)** | 4.82M | 1.38M | **144k** | 10.2k | 1.03k | 409k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.65M | 832k | 85.5k | 8.40k | 411 | 510k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.05M | 777k | 81.0k | 8.12k | 415 | 472k |
| google-polyline@2.0.0 | 5.10M | 680k | 65.3k | 5.05k | 158 | 241k |
| @pirxpilot/google-polyline@4.0.1 | 4.21M | 588k | 67.4k | 5.34k | 159 | 245k |
| @placemarkio/polyline@2.0.3 | 3.41M | 571k | 54.1k | 4.70k | 137 | 203k |
| @mapbox/polyline@1.2.1 | 3.04M | 499k | 46.8k | 4.02k | 131 | 180k |
| @googlemaps/polyline-codec@1.0.28 | 1.58M | 225k | 19.6k | 1.36k | 111 | 87.7k |
| @lp-labs/polyline-codec@0.1.0 | 761k | 97.7k | 8.68k | 739 | 49.3 | 42.4k |
| polyline-encoded@0.0.9 | 195k | 20.1k | 1.96k | 194 | 18.4 | 12.9k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 0.89x | **1.30x** | **1.44x** | **1.35x** | 0.72x | **1.38x** |
| @placemarkio/polyline@2.0.3 | 0.95x | 1.06x | 0.96x | 0.99x | **1.14x** | 1.02x |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| **@duoquote/polytini@0.1.10 (lite)** | 0.95x | 1.29x | 1.20x | 1.07x | 0.52x | 1.16x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.88x | 1.23x | 1.19x | 1.07x | 0.53x | 1.16x |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.86x | 1.22x | 1.20x | 1.07x | 0.52x | 1.16x |
| @googlemaps/polyline-codec@1.0.28 | 0.74x | 1.23x | 1.24x | 1.15x | 0.54x | 1.08x |
| google-polyline@2.0.0 | 0.86x | 0.98x | 0.85x | 0.83x | 0.70x | 0.93x |
| @pirxpilot/google-polyline@4.0.1 | 0.74x | 0.82x | 0.76x | 0.76x | 0.79x | 0.87x |
| polyline-encoded@0.0.9 | 0.20x | 0.26x | 0.26x | 0.23x | 0.19x | 0.36x |
| @lp-labs/polyline-codec@0.1.0 | 0.06x | 0.08x | 0.07x | 0.06x | 0.10x | 0.09x |
| decode-google-map-polyline@1.0.1 | 0.01x | 0.02x | 0.03x | 0.02x | 0.04x | 0.04x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **2.48x** | **2.79x** | 2.98x | **3.14x** | **8.63x** | **2.92x** |
| **@duoquote/polytini@0.1.10 (wasm)** | 1.58x | 2.76x | **3.09x** | 2.55x | 7.85x | 2.27x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.86x | 1.67x | 1.83x | 2.09x | 3.14x | 2.83x |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.66x | 1.56x | 1.73x | 2.02x | 3.17x | 2.62x |
| google-polyline@2.0.0 | 1.68x | 1.36x | 1.40x | 1.25x | 1.20x | 1.34x |
| @pirxpilot/google-polyline@4.0.1 | 1.38x | 1.18x | 1.44x | 1.33x | 1.21x | 1.36x |
| @placemarkio/polyline@2.0.3 | 1.12x | 1.14x | 1.16x | 1.17x | 1.05x | 1.13x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.52x | 0.45x | 0.42x | 0.34x | 0.85x | 0.49x |
| @lp-labs/polyline-codec@0.1.0 | 0.25x | 0.20x | 0.19x | 0.18x | 0.38x | 0.24x |
| polyline-encoded@0.0.9 | 0.06x | 0.04x | 0.04x | 0.05x | 0.14x | 0.07x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | 2.04M | **841k** | **90.1k** | **10.9k** | **1.24k** | 368k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.03M | 756k | 84.1k | 10.2k | 1.23k | **379k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **6.06M** | 659k | 62.0k | 5.04k | 452 | 256k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **7.69M** | 1.43M | 150k | **13.7k** | **1.16k** | **562k** |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 5.06M | **1.65M** | **176k** | 12.0k | 1.13k | 479k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.10M | 583k | 51.2k | 3.92k | 130 | 180k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **607k** |
| **@duoquote/polytini@0.1.10** | 496k |
| **@duoquote/polytini@0.1.10 (web entry)** | 420k |
| **@duoquote/polytini@0.1.10 (lite)** | 418k |
| **@duoquote/polytini@0.1.10 (wasm)** | 417k |
| @googlemaps/polyline-codec@1.0.28 | 388k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 379k |
| @placemarkio/polyline@2.0.3 | 370k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 368k |
| @mapbox/polyline@1.2.1 | 361k |
| google-polyline@2.0.0 | 336k |
| @pirxpilot/google-polyline@4.0.1 | 313k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 296k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 256k |
| polyline-encoded@0.0.9 | 131k |
| @lp-labs/polyline-codec@0.1.0 | 33.5k |
| decode-google-map-polyline@1.0.1 | 15.5k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **562k** |
| **@duoquote/polytini@0.1.10** | 525k |
| **@duoquote/polytini@0.1.10 (lite)** | 510k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 479k |
| **@duoquote/polytini@0.1.10 (web entry)** | 472k |
| **@duoquote/polytini@0.1.10 (wasm)** | 409k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 390k |
| @pirxpilot/google-polyline@4.0.1 | 245k |
| google-polyline@2.0.0 | 241k |
| @placemarkio/polyline@2.0.3 | 203k |
| @mapbox/polyline@1.2.1 | 180k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 180k |
| @googlemaps/polyline-codec@1.0.28 | 87.7k |
| @lp-labs/polyline-codec@0.1.0 | 42.4k |
| polyline-encoded@0.0.9 | 12.9k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 90.3 | **123** | **135** | **127** | 24.4 | **72.6** |
| @placemarkio/polyline@2.0.3 | 96.1 | 101 | 90.2 | 93.2 | **38.6** | 54.1 |
| @mapbox/polyline@1.2.1 | **101** | 95.1 | 93.7 | 93.9 | 33.9 | 52.8 |
| **@duoquote/polytini@0.1.10 (lite)** | 96.6 | 122 | 112 | 100 | 17.7 | 61.2 |
| **@duoquote/polytini@0.1.10 (web entry)** | 88.9 | 117 | 111 | 101 | 17.9 | 61.4 |
| **@duoquote/polytini@0.1.10 (wasm)** | 87.5 | 116 | 112 | 100 | 17.5 | 61.1 |
| @googlemaps/polyline-codec@1.0.28 | 75.5 | 117 | 117 | 108 | 18.2 | 56.8 |
| google-polyline@2.0.0 | 86.9 | 93.5 | 79.3 | 77.6 | 23.8 | 49.1 |
| @pirxpilot/google-polyline@4.0.1 | 75.3 | 78.2 | 71.1 | 71.7 | 26.9 | 45.8 |
| polyline-encoded@0.0.9 | 20.8 | 24.3 | 24.2 | 21.7 | 6.58 | 19.2 |
| @lp-labs/polyline-codec@0.1.0 | 5.71 | 7.23 | 6.57 | 5.50 | 3.28 | 4.90 |
| decode-google-map-polyline@1.0.1 | 1.41 | 2.37 | 2.48 | 2.25 | 1.48 | 2.26 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **75.5** | **139** | 139 | **126** | **113** | **76.9** |
| **@duoquote/polytini@0.1.10 (wasm)** | 48.2 | 138 | **144** | 102 | 103 | 59.9 |
| **@duoquote/polytini@0.1.10 (lite)** | 56.5 | 83.2 | 85.5 | 84.0 | 41.1 | 74.6 |
| **@duoquote/polytini@0.1.10 (web entry)** | 50.5 | 77.7 | 81.0 | 81.2 | 41.5 | 69.0 |
| google-polyline@2.0.0 | 51.0 | 68.0 | 65.3 | 50.5 | 15.8 | 35.3 |
| @pirxpilot/google-polyline@4.0.1 | 42.1 | 58.8 | 67.4 | 53.4 | 15.9 | 35.8 |
| @placemarkio/polyline@2.0.3 | 34.1 | 57.1 | 54.1 | 47.0 | 13.7 | 29.7 |
| @mapbox/polyline@1.2.1 | 30.4 | 49.9 | 46.8 | 40.2 | 13.1 | 26.4 |
| @googlemaps/polyline-codec@1.0.28 | 15.8 | 22.5 | 19.6 | 13.6 | 11.1 | 12.8 |
| @lp-labs/polyline-codec@0.1.0 | 7.61 | 9.77 | 8.68 | 7.39 | 4.93 | 6.21 |
| polyline-encoded@0.0.9 | 1.95 | 2.01 | 1.96 | 1.94 | 1.84 | 1.88 |
