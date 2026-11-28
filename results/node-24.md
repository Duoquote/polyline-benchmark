## Node v24.22.3, precision 5

- Runtime: Node v24.22.3 (V8 13.6.233.17-node.63)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 51%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 8.78M | **1.25M** | **132k** | **12.7k** | **1.04k** | **546k** |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.78M | 1.22M | 113k | 10.3k | 808 | 425k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.16M | 1.16M | 109k | 10.0k | 853 | 424k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.42M | 1.20M | 112k | 10.3k | 794 | 429k |
| @googlemaps/polyline-codec@1.0.28 | 7.87M | 1.19M | 113k | 10.4k | 832 | 402k |
| @placemarkio/polyline@2.0.3 | 9.60M | 1.05M | 85.5k | 8.89k | 674 | 378k |
| @mapbox/polyline@1.2.1 | **9.78M** | 969k | 86.1k | 8.69k | 655 | 376k |
| google-polyline@2.0.0 | 8.38M | 924k | 77.5k | 7.84k | 597 | 332k |
| @pirxpilot/google-polyline@4.0.1 | 7.47M | 784k | 68.7k | 7.14k | 560 | 322k |
| polyline-encoded@0.0.9 | 2.29M | 252k | 23.9k | 2.19k | 183 | 126k |
| @lp-labs/polyline-codec@0.1.0 | 637k | 76.0k | 6.86k | 625 | 46.5 | 36.6k |
| decode-google-map-polyline@1.0.1 | 196k | 31.4k | 3.20k | 320 | 21.4 | 19.7k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 7.07M | 1.42M | 140k | **13.1k** | **1.14k** | **513k** |
| **@duoquote/polytini@0.1.10 (wasm)** | **9.35M** | **1.45M** | **155k** | 10.7k | 1.06k | 416k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.66M | 823k | 85.5k | 8.54k | 839 | 512k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.09M | 742k | 80.5k | 7.89k | 787 | 479k |
| @pirxpilot/google-polyline@4.0.1 | 5.05M | 598k | 66.8k | 5.26k | 564 | 253k |
| google-polyline@2.0.0 | 5.11M | 678k | 64.9k | 5.04k | 507 | 240k |
| @placemarkio/polyline@2.0.3 | 3.99M | 594k | 55.0k | 4.74k | 441 | 212k |
| @mapbox/polyline@1.2.1 | 3.50M | 509k | 47.5k | 4.01k | 377 | 185k |
| @googlemaps/polyline-codec@1.0.28 | 1.78M | 236k | 20.5k | 1.43k | 130 | 97.1k |
| @lp-labs/polyline-codec@0.1.0 | 780k | 88.6k | 8.17k | 727 | 55.0 | 42.7k |
| polyline-encoded@0.0.9 | 250k | 26.1k | 2.55k | 249 | 24.1 | 15.1k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 0.90x | **1.29x** | **1.53x** | **1.46x** | **1.59x** | **1.45x** |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.90x | 1.25x | 1.31x | 1.19x | 1.23x | 1.13x |
| **@duoquote/polytini@0.1.10 (lite)** | 0.94x | 1.19x | 1.26x | 1.15x | 1.30x | 1.13x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.86x | 1.24x | 1.31x | 1.18x | 1.21x | 1.14x |
| @googlemaps/polyline-codec@1.0.28 | 0.80x | 1.23x | 1.32x | 1.19x | 1.27x | 1.07x |
| @placemarkio/polyline@2.0.3 | 0.98x | 1.08x | 0.99x | 1.02x | 1.03x | 1.01x |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.86x | 0.95x | 0.90x | 0.90x | 0.91x | 0.88x |
| @pirxpilot/google-polyline@4.0.1 | 0.76x | 0.81x | 0.80x | 0.82x | 0.85x | 0.86x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.28x | 0.25x | 0.28x | 0.33x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.07x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.05x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 2.02x | 2.78x | 2.95x | **3.25x** | **3.03x** | **2.77x** |
| **@duoquote/polytini@0.1.10 (wasm)** | **2.67x** | **2.84x** | **3.26x** | 2.68x | 2.82x | 2.25x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.62x | 1.61x | 1.80x | 2.13x | 2.22x | 2.77x |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.46x | 1.46x | 1.70x | 1.96x | 2.09x | 2.59x |
| @pirxpilot/google-polyline@4.0.1 | 1.44x | 1.17x | 1.41x | 1.31x | 1.49x | 1.37x |
| google-polyline@2.0.0 | 1.46x | 1.33x | 1.37x | 1.26x | 1.34x | 1.30x |
| @placemarkio/polyline@2.0.3 | 1.14x | 1.17x | 1.16x | 1.18x | 1.17x | 1.15x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.51x | 0.46x | 0.43x | 0.36x | 0.34x | 0.52x |
| @lp-labs/polyline-codec@0.1.0 | 0.22x | 0.17x | 0.17x | 0.18x | 0.15x | 0.23x |
| polyline-encoded@0.0.9 | 0.07x | 0.05x | 0.05x | 0.06x | 0.06x | 0.08x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.18M | **889k** | 95.0k | 10.2k | 1.21k | **397k** |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 1.97M | 838k | **96.0k** | **11.0k** | **1.26k** | 380k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.33M** | 638k | 61.5k | 5.00k | 454 | 256k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **9.29M** | **1.75M** | **193k** | 12.7k | **1.19k** | 493k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 6.85M | 1.38M | 145k | **13.4k** | 1.18k | **567k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.42M | 591k | 51.7k | 4.01k | 376 | 191k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **598k** |
| **@duoquote/polytini@0.1.10** | 546k |
| **@duoquote/polytini@0.1.10 (web entry)** | 429k |
| **@duoquote/polytini@0.1.10 (wasm)** | 425k |
| **@duoquote/polytini@0.1.10 (lite)** | 424k |
| @googlemaps/polyline-codec@1.0.28 | 402k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 397k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 380k |
| @placemarkio/polyline@2.0.3 | 378k |
| @mapbox/polyline@1.2.1 | 376k |
| google-polyline@2.0.0 | 332k |
| @pirxpilot/google-polyline@4.0.1 | 322k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 299k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 256k |
| polyline-encoded@0.0.9 | 126k |
| @lp-labs/polyline-codec@0.1.0 | 36.6k |
| decode-google-map-polyline@1.0.1 | 19.7k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **567k** |
| **@duoquote/polytini@0.1.10** | 513k |
| **@duoquote/polytini@0.1.10 (lite)** | 512k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 493k |
| **@duoquote/polytini@0.1.10 (web entry)** | 479k |
| **@duoquote/polytini@0.1.10 (wasm)** | 416k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 407k |
| @pirxpilot/google-polyline@4.0.1 | 253k |
| google-polyline@2.0.0 | 240k |
| @placemarkio/polyline@2.0.3 | 212k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 191k |
| @mapbox/polyline@1.2.1 | 185k |
| @googlemaps/polyline-codec@1.0.28 | 97.1k |
| @lp-labs/polyline-codec@0.1.0 | 42.7k |
| polyline-encoded@0.0.9 | 15.1k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 87.8 | **125** | **132** | **127** | **104** | **79.8** |
| **@duoquote/polytini@0.1.10 (wasm)** | 87.8 | 122 | 113 | 103 | 80.8 | 62.3 |
| **@duoquote/polytini@0.1.10 (lite)** | 91.6 | 116 | 109 | 100 | 85.3 | 62.0 |
| **@duoquote/polytini@0.1.10 (web entry)** | 84.2 | 120 | 112 | 103 | 79.4 | 62.7 |
| @googlemaps/polyline-codec@1.0.28 | 78.7 | 119 | 113 | 104 | 83.2 | 58.8 |
| @placemarkio/polyline@2.0.3 | 96.0 | 105 | 85.5 | 88.9 | 67.4 | 55.3 |
| @mapbox/polyline@1.2.1 | **97.8** | 96.9 | 86.1 | 86.9 | 65.5 | 55.0 |
| google-polyline@2.0.0 | 83.8 | 92.4 | 77.5 | 78.4 | 59.7 | 48.6 |
| @pirxpilot/google-polyline@4.0.1 | 74.7 | 78.4 | 68.7 | 71.4 | 56.0 | 47.1 |
| polyline-encoded@0.0.9 | 22.9 | 25.2 | 23.9 | 21.9 | 18.3 | 18.4 |
| @lp-labs/polyline-codec@0.1.0 | 6.37 | 7.60 | 6.86 | 6.25 | 4.65 | 5.35 |
| decode-google-map-polyline@1.0.1 | 1.96 | 3.14 | 3.20 | 3.20 | 2.14 | 2.89 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 70.7 | 142 | 140 | **131** | **114** | **75.1** |
| **@duoquote/polytini@0.1.10 (wasm)** | **93.5** | **145** | **155** | 107 | 106 | 60.9 |
| **@duoquote/polytini@0.1.10 (lite)** | 56.6 | 82.3 | 85.5 | 85.4 | 83.9 | 74.9 |
| **@duoquote/polytini@0.1.10 (web entry)** | 50.9 | 74.2 | 80.5 | 78.9 | 78.7 | 70.0 |
| @pirxpilot/google-polyline@4.0.1 | 50.5 | 59.8 | 66.8 | 52.6 | 56.4 | 37.0 |
| google-polyline@2.0.0 | 51.1 | 67.8 | 64.9 | 50.4 | 50.7 | 35.2 |
| @placemarkio/polyline@2.0.3 | 39.9 | 59.4 | 55.0 | 47.4 | 44.1 | 31.0 |
| @mapbox/polyline@1.2.1 | 35.0 | 50.9 | 47.5 | 40.1 | 37.7 | 27.1 |
| @googlemaps/polyline-codec@1.0.28 | 17.8 | 23.6 | 20.5 | 14.3 | 13.0 | 14.2 |
| @lp-labs/polyline-codec@0.1.0 | 7.80 | 8.86 | 8.17 | 7.27 | 5.50 | 6.25 |
| polyline-encoded@0.0.9 | 2.50 | 2.61 | 2.55 | 2.49 | 2.41 | 2.21 |
