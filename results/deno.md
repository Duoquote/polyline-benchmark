## Deno v2.5.4, precision 5

- Runtime: Deno v2.5.4 (V8 14.0.365.5-rusty)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/deno.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 3%, worst 56%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 9.00M | 1.14M | **124k** | **11.7k** | 846 | **494k** |
| @googlemaps/polyline-codec@1.0.28 | 8.19M | **1.20M** | 116k | 10.6k | **857** | 395k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.20M | 1.16M | 108k | 10.0k | 830 | 410k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.68M | 1.06M | 100k | 9.22k | 811 | 401k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.74M | 1.05M | 99.8k | 9.14k | 810 | 403k |
| @placemarkio/polyline@2.0.3 | **10.1M** | 995k | 88.2k | 8.93k | 677 | 367k |
| @mapbox/polyline@1.2.1 | 9.91M | 972k | 85.5k | 8.76k | 662 | 369k |
| google-polyline@2.0.0 | 8.25M | 910k | 76.8k | 7.89k | 609 | 333k |
| @pirxpilot/google-polyline@4.0.1 | 6.27M | 694k | 63.1k | 6.34k | 519 | 284k |
| polyline-encoded@0.0.9 | 2.27M | 259k | 23.2k | 2.17k | 183 | 126k |
| @lp-labs/polyline-codec@0.1.0 | 651k | 75.5k | 6.98k | 631 | 48.2 | 36.9k |
| decode-google-map-polyline@1.0.1 | 195k | 30.2k | 3.15k | 317 | 21.2 | 19.8k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 5.11M | 1.30M | **146k** | **13.8k** | **1.13k** | 495k |
| **@duoquote/polytini@0.1.10 (wasm)** | **8.90M** | **1.44M** | 136k | 10.0k | 1.02k | 408k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.80M | 832k | 87.0k | 8.81k | 850 | **520k** |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.06M | 770k | 80.6k | 8.06k | 804 | 495k |
| @pirxpilot/google-polyline@4.0.1 | 5.15M | 608k | 62.2k | 5.43k | 569 | 254k |
| google-polyline@2.0.0 | 5.11M | 675k | 64.6k | 5.05k | 515 | 239k |
| @placemarkio/polyline@2.0.3 | 4.11M | 582k | 54.1k | 4.72k | 445 | 211k |
| @mapbox/polyline@1.2.1 | 3.55M | 504k | 46.7k | 3.99k | 375 | 188k |
| @googlemaps/polyline-codec@1.0.28 | 1.75M | 232k | 20.2k | 1.41k | 128 | 94.6k |
| @lp-labs/polyline-codec@0.1.0 | 756k | 87.1k | 8.10k | 750 | 55.2 | 42.6k |
| polyline-encoded@0.0.9 | 253k | 25.8k | 2.54k | 244 | 24.4 | 16.1k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 0.91x | 1.18x | **1.45x** | **1.34x** | 1.28x | **1.34x** |
| @googlemaps/polyline-codec@1.0.28 | 0.83x | **1.23x** | 1.36x | 1.22x | **1.29x** | 1.07x |
| **@duoquote/polytini@0.1.10 (lite)** | 0.93x | 1.19x | 1.27x | 1.14x | 1.25x | 1.11x |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.88x | 1.09x | 1.17x | 1.05x | 1.22x | 1.09x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.88x | 1.08x | 1.17x | 1.04x | 1.22x | 1.09x |
| @placemarkio/polyline@2.0.3 | **1.01x** | 1.02x | 1.03x | 1.02x | 1.02x | 0.99x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.83x | 0.94x | 0.90x | 0.90x | 0.92x | 0.90x |
| @pirxpilot/google-polyline@4.0.1 | 0.63x | 0.71x | 0.74x | 0.72x | 0.78x | 0.77x |
| polyline-encoded@0.0.9 | 0.23x | 0.27x | 0.27x | 0.25x | 0.28x | 0.34x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.07x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.05x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 1.44x | 2.58x | **3.12x** | **3.45x** | **3.03x** | 2.63x |
| **@duoquote/polytini@0.1.10 (wasm)** | **2.51x** | **2.85x** | 2.91x | 2.51x | 2.72x | 2.17x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.63x | 1.65x | 1.86x | 2.21x | 2.27x | **2.76x** |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.43x | 1.53x | 1.72x | 2.02x | 2.14x | 2.63x |
| @pirxpilot/google-polyline@4.0.1 | 1.45x | 1.21x | 1.33x | 1.36x | 1.52x | 1.35x |
| google-polyline@2.0.0 | 1.44x | 1.34x | 1.38x | 1.26x | 1.38x | 1.27x |
| @placemarkio/polyline@2.0.3 | 1.16x | 1.15x | 1.16x | 1.18x | 1.19x | 1.12x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.49x | 0.46x | 0.43x | 0.35x | 0.34x | 0.50x |
| @lp-labs/polyline-codec@0.1.0 | 0.21x | 0.17x | 0.17x | 0.19x | 0.15x | 0.23x |
| polyline-encoded@0.0.9 | 0.07x | 0.05x | 0.05x | 0.06x | 0.07x | 0.09x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.21M | **868k** | **92.5k** | 9.98k | 1.18k | **379k** |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 2.04M | 813k | 92.0k | **10.3k** | **1.19k** | 367k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.33M** | 638k | 61.0k | 5.05k | 466 | 256k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **9.02M** | **1.73M** | 164k | 11.5k | 1.09k | 462k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 5.25M | 1.45M | **166k** | **14.8k** | **1.24k** | **543k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.36M | 579k | 50.9k | 3.79k | 379 | 187k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **587k** |
| **@duoquote/polytini@0.1.10** | 494k |
| **@duoquote/polytini@0.1.10 (lite)** | 410k |
| **@duoquote/polytini@0.1.10 (web entry)** | 403k |
| **@duoquote/polytini@0.1.10 (wasm)** | 401k |
| @googlemaps/polyline-codec@1.0.28 | 395k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 379k |
| @mapbox/polyline@1.2.1 | 369k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 367k |
| @placemarkio/polyline@2.0.3 | 367k |
| google-polyline@2.0.0 | 333k |
| @pirxpilot/google-polyline@4.0.1 | 284k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 280k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 256k |
| polyline-encoded@0.0.9 | 126k |
| @lp-labs/polyline-codec@0.1.0 | 36.9k |
| decode-google-map-polyline@1.0.1 | 19.8k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **543k** |
| **@duoquote/polytini@0.1.10 (lite)** | 520k |
| **@duoquote/polytini@0.1.10 (web entry)** | 495k |
| **@duoquote/polytini@0.1.10** | 495k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 462k |
| **@duoquote/polytini@0.1.10 (wasm)** | 408k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 385k |
| @pirxpilot/google-polyline@4.0.1 | 254k |
| google-polyline@2.0.0 | 239k |
| @placemarkio/polyline@2.0.3 | 211k |
| @mapbox/polyline@1.2.1 | 188k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 187k |
| @googlemaps/polyline-codec@1.0.28 | 94.6k |
| @lp-labs/polyline-codec@0.1.0 | 42.6k |
| polyline-encoded@0.0.9 | 16.1k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 90.0 | 114 | **124** | **117** | 84.6 | **72.3** |
| @googlemaps/polyline-codec@1.0.28 | 81.9 | **120** | 116 | 106 | **85.7** | 57.8 |
| **@duoquote/polytini@0.1.10 (lite)** | 92.0 | 116 | 108 | 100 | 83.0 | 60.0 |
| **@duoquote/polytini@0.1.10 (wasm)** | 86.8 | 106 | 100 | 92.2 | 81.1 | 58.7 |
| **@duoquote/polytini@0.1.10 (web entry)** | 87.4 | 105 | 99.8 | 91.4 | 81.0 | 59.0 |
| @placemarkio/polyline@2.0.3 | **101** | 99.5 | 88.2 | 89.3 | 67.7 | 53.7 |
| @mapbox/polyline@1.2.1 | 99.1 | 97.2 | 85.5 | 87.6 | 66.2 | 54.1 |
| google-polyline@2.0.0 | 82.5 | 91.0 | 76.8 | 78.9 | 60.9 | 48.8 |
| @pirxpilot/google-polyline@4.0.1 | 62.7 | 69.4 | 63.1 | 63.4 | 51.9 | 41.6 |
| polyline-encoded@0.0.9 | 22.7 | 25.9 | 23.2 | 21.7 | 18.3 | 18.4 |
| @lp-labs/polyline-codec@0.1.0 | 6.51 | 7.55 | 6.98 | 6.31 | 4.82 | 5.39 |
| decode-google-map-polyline@1.0.1 | 1.95 | 3.02 | 3.15 | 3.17 | 2.12 | 2.90 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 51.1 | 130 | **146** | **138** | **113** | 72.4 |
| **@duoquote/polytini@0.1.10 (wasm)** | **89.0** | **144** | 136 | 100 | 102 | 59.7 |
| **@duoquote/polytini@0.1.10 (lite)** | 58.0 | 83.2 | 87.0 | 88.1 | 85.0 | **76.1** |
| **@duoquote/polytini@0.1.10 (web entry)** | 50.6 | 77.0 | 80.6 | 80.6 | 80.4 | 72.4 |
| @pirxpilot/google-polyline@4.0.1 | 51.5 | 60.8 | 62.2 | 54.3 | 56.9 | 37.2 |
| google-polyline@2.0.0 | 51.1 | 67.5 | 64.6 | 50.5 | 51.5 | 35.0 |
| @placemarkio/polyline@2.0.3 | 41.1 | 58.2 | 54.1 | 47.2 | 44.5 | 30.8 |
| @mapbox/polyline@1.2.1 | 35.5 | 50.4 | 46.7 | 39.9 | 37.5 | 27.5 |
| @googlemaps/polyline-codec@1.0.28 | 17.5 | 23.2 | 20.2 | 14.1 | 12.8 | 13.8 |
| @lp-labs/polyline-codec@0.1.0 | 7.56 | 8.71 | 8.10 | 7.50 | 5.52 | 6.24 |
| polyline-encoded@0.0.9 | 2.53 | 2.58 | 2.54 | 2.44 | 2.44 | 2.35 |
