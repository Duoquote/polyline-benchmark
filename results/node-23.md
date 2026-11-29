## Node v23.11.1, precision 5

- Runtime: Node v23.11.1 (V8 12.9.202.28-node.14)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 5%, worst 112%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.86M | **1.23M** | **133k** | **12.5k** | 238 | **496k** |
| @mapbox/polyline@1.2.1 | **10.2M** | 967k | 89.6k | 9.11k | **363** | 358k |
| **@duoquote/polytini@0.1.12 (lite)** | 9.32M | 1.22M | 110k | 9.92k | 180 | 413k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.81M | 1.15M | 109k | 9.66k | 174 | 410k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.67M | 1.13M | 108k | 9.53k | 174 | 416k |
| @placemarkio/polyline@2.0.3 | 9.56M | 1.02M | 89.1k | 9.23k | 233 | 359k |
| @googlemaps/polyline-codec@1.0.28 | 7.27M | 1.14M | 115k | 10.4k | 177 | 377k |
| google-polyline@2.0.0 | 8.28M | 905k | 77.5k | 7.75k | 232 | 340k |
| @pirxpilot/google-polyline@4.0.1 | 7.20M | 749k | 69.6k | 7.09k | 332 | 303k |
| polyline-encoded@0.0.9 | 2.11M | 239k | 22.4k | 2.08k | 64.4 | 129k |
| @lp-labs/polyline-codec@0.1.0 | 561k | 70.4k | 6.50k | 544 | 33.4 | 33.4k |
| decode-google-map-polyline@1.0.1 | 137k | 23.0k | 2.39k | 219 | 14.5 | 15.4k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | 5.01M | **1.71M** | **198k** | **20.1k** | **1.83k** | **1.08M** |
| **@duoquote/polytini@0.1.12** | **7.98M** | 1.69M | 168k | 15.6k | 1.26k | 537k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.28M | 818k | 86.6k | 8.65k | 418 | 497k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.53M | 826k | 85.3k | 8.35k | 359 | 495k |
| google-polyline@2.0.0 | 4.99M | 674k | 64.2k | 4.98k | 153 | 236k |
| @pirxpilot/google-polyline@4.0.1 | 4.04M | 561k | 66.1k | 5.16k | 156 | 237k |
| @placemarkio/polyline@2.0.3 | 3.32M | 551k | 53.2k | 4.56k | 135 | 201k |
| @mapbox/polyline@1.2.1 | 3.00M | 491k | 46.1k | 3.94k | 128 | 180k |
| @googlemaps/polyline-codec@1.0.28 | 1.55M | 215k | 19.1k | 1.33k | 107 | 87.8k |
| @lp-labs/polyline-codec@0.1.0 | 750k | 95.9k | 8.51k | 745 | 48.5 | 41.6k |
| polyline-encoded@0.0.9 | 193k | 20.0k | 1.93k | 189 | 18.1 | 12.9k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 0.87x | **1.27x** | **1.48x** | **1.37x** | 0.66x | **1.38x** |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | **1.00x** | 1.00x |
| **@duoquote/polytini@0.1.12 (lite)** | 0.92x | 1.26x | 1.23x | 1.09x | 0.50x | 1.15x |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.87x | 1.19x | 1.21x | 1.06x | 0.48x | 1.15x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.85x | 1.16x | 1.21x | 1.05x | 0.48x | 1.16x |
| @placemarkio/polyline@2.0.3 | 0.94x | 1.06x | 0.99x | 1.01x | 0.64x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.72x | 1.18x | 1.28x | 1.14x | 0.49x | 1.05x |
| google-polyline@2.0.0 | 0.81x | 0.94x | 0.86x | 0.85x | 0.64x | 0.95x |
| @pirxpilot/google-polyline@4.0.1 | 0.71x | 0.77x | 0.78x | 0.78x | 0.91x | 0.85x |
| polyline-encoded@0.0.9 | 0.21x | 0.25x | 0.25x | 0.23x | 0.18x | 0.36x |
| @lp-labs/polyline-codec@0.1.0 | 0.06x | 0.07x | 0.07x | 0.06x | 0.09x | 0.09x |
| decode-google-map-polyline@1.0.1 | 0.01x | 0.02x | 0.03x | 0.02x | 0.04x | 0.04x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | 1.67x | **3.49x** | **4.30x** | **5.09x** | **14x** | **6.00x** |
| **@duoquote/polytini@0.1.12** | **2.66x** | 3.44x | 3.65x | 3.96x | 9.87x | 2.99x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.76x | 1.67x | 1.88x | 2.19x | 3.28x | 2.76x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.84x | 1.68x | 1.85x | 2.12x | 2.81x | 2.75x |
| google-polyline@2.0.0 | 1.67x | 1.37x | 1.39x | 1.26x | 1.20x | 1.31x |
| @pirxpilot/google-polyline@4.0.1 | 1.35x | 1.14x | 1.44x | 1.31x | 1.22x | 1.32x |
| @placemarkio/polyline@2.0.3 | 1.11x | 1.12x | 1.16x | 1.16x | 1.06x | 1.12x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.52x | 0.44x | 0.42x | 0.34x | 0.84x | 0.49x |
| @lp-labs/polyline-codec@0.1.0 | 0.25x | 0.20x | 0.18x | 0.19x | 0.38x | 0.23x |
| polyline-encoded@0.0.9 | 0.06x | 0.04x | 0.04x | 0.05x | 0.14x | 0.07x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.11M | **1000k** | **110k** | **13.3k** | **1.71k** | **424k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.12M | 802k | 88.7k | 10.5k | 1.24k | 354k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **5.79M** | 636k | 63.1k | 5.02k | 445 | 261k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 5.21M | **2.17M** | **258k** | **26.7k** | **2.09k** | **1.39M** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | **8.46M** | 1.84M | 184k | 17.1k | 1.33k | 611k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.01M | 573k | 50.3k | 3.85k | 128 | 176k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **760k** |
| **@duoquote/polytini@0.1.12** | 496k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 424k |
| **@duoquote/polytini@0.1.12 (wasm)** | 416k |
| **@duoquote/polytini@0.1.12 (lite)** | 413k |
| **@duoquote/polytini@0.1.12 (web entry)** | 410k |
| @googlemaps/polyline-codec@1.0.28 | 377k |
| @placemarkio/polyline@2.0.3 | 359k |
| @mapbox/polyline@1.2.1 | 358k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 354k |
| google-polyline@2.0.0 | 340k |
| @pirxpilot/google-polyline@4.0.1 | 303k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 298k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 261k |
| polyline-encoded@0.0.9 | 129k |
| @lp-labs/polyline-codec@0.1.0 | 33.4k |
| decode-google-map-polyline@1.0.1 | 15.4k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **1.39M** |
| **@duoquote/polytini@0.1.12 (wasm)** | 1.08M |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 975k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 611k |
| **@duoquote/polytini@0.1.12** | 537k |
| **@duoquote/polytini@0.1.12 (web entry)** | 497k |
| **@duoquote/polytini@0.1.12 (lite)** | 495k |
| @pirxpilot/google-polyline@4.0.1 | 237k |
| google-polyline@2.0.0 | 236k |
| @placemarkio/polyline@2.0.3 | 201k |
| @mapbox/polyline@1.2.1 | 180k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 176k |
| @googlemaps/polyline-codec@1.0.28 | 87.8k |
| @lp-labs/polyline-codec@0.1.0 | 41.6k |
| polyline-encoded@0.0.9 | 12.9k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 88.6 | **123** | **133** | **125** | 23.8 | **72.5** |
| @mapbox/polyline@1.2.1 | **102** | 96.7 | 89.6 | 91.1 | **36.3** | 52.4 |
| **@duoquote/polytini@0.1.12 (lite)** | 93.2 | 122 | 110 | 99.2 | 18.0 | 60.4 |
| **@duoquote/polytini@0.1.12 (web entry)** | 88.1 | 115 | 109 | 96.6 | 17.4 | 60.0 |
| **@duoquote/polytini@0.1.12 (wasm)** | 86.7 | 113 | 108 | 95.3 | 17.4 | 60.8 |
| @placemarkio/polyline@2.0.3 | 95.6 | 102 | 89.1 | 92.3 | 23.3 | 52.5 |
| @googlemaps/polyline-codec@1.0.28 | 72.7 | 114 | 115 | 104 | 17.7 | 55.2 |
| google-polyline@2.0.0 | 82.8 | 90.5 | 77.5 | 77.5 | 23.2 | 49.8 |
| @pirxpilot/google-polyline@4.0.1 | 72.0 | 74.9 | 69.6 | 70.9 | 33.2 | 44.4 |
| polyline-encoded@0.0.9 | 21.1 | 23.9 | 22.4 | 20.8 | 6.44 | 18.9 |
| @lp-labs/polyline-codec@0.1.0 | 5.61 | 7.04 | 6.50 | 5.44 | 3.34 | 4.89 |
| decode-google-map-polyline@1.0.1 | 1.37 | 2.30 | 2.39 | 2.19 | 1.45 | 2.26 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | 50.1 | **171** | **198** | **201** | **183** | **158** |
| **@duoquote/polytini@0.1.12** | **79.8** | 169 | 168 | 156 | 126 | 78.6 |
| **@duoquote/polytini@0.1.12 (web entry)** | 52.8 | 81.8 | 86.6 | 86.5 | 41.8 | 72.8 |
| **@duoquote/polytini@0.1.12 (lite)** | 55.3 | 82.6 | 85.3 | 83.5 | 35.9 | 72.4 |
| google-polyline@2.0.0 | 49.9 | 67.4 | 64.2 | 49.8 | 15.3 | 34.5 |
| @pirxpilot/google-polyline@4.0.1 | 40.4 | 56.1 | 66.1 | 51.6 | 15.6 | 34.7 |
| @placemarkio/polyline@2.0.3 | 33.2 | 55.1 | 53.2 | 45.6 | 13.5 | 29.4 |
| @mapbox/polyline@1.2.1 | 30.0 | 49.1 | 46.1 | 39.4 | 12.8 | 26.3 |
| @googlemaps/polyline-codec@1.0.28 | 15.5 | 21.5 | 19.1 | 13.3 | 10.7 | 12.8 |
| @lp-labs/polyline-codec@0.1.0 | 7.50 | 9.59 | 8.51 | 7.45 | 4.85 | 6.08 |
| polyline-encoded@0.0.9 | 1.93 | 2.00 | 1.93 | 1.89 | 1.81 | 1.89 |
