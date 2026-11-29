## Node v24.22.3, precision 5

- Runtime: Node v24.22.3 (V8 13.6.233.17-node.63)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 54%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.76M | **1.23M** | **131k** | **12.1k** | **1.03k** | **534k** |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.68M | 1.20M | 112k | 10.1k | 793 | 424k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.68M | 1.19M | 113k | 10.1k | 789 | 415k |
| **@duoquote/polytini@0.1.12 (lite)** | 9.10M | 1.15M | 108k | 9.74k | 833 | 417k |
| @googlemaps/polyline-codec@1.0.28 | 7.84M | 1.19M | 114k | 10.2k | 830 | 396k |
| @placemarkio/polyline@2.0.3 | **9.59M** | 1.01M | 85.8k | 8.80k | 654 | 371k |
| @mapbox/polyline@1.2.1 | 9.57M | 961k | 84.5k | 8.31k | 637 | 362k |
| google-polyline@2.0.0 | 8.09M | 903k | 75.6k | 7.56k | 601 | 331k |
| @pirxpilot/google-polyline@4.0.1 | 7.25M | 777k | 69.2k | 7.12k | 560 | 317k |
| polyline-encoded@0.0.9 | 2.24M | 252k | 22.6k | 2.10k | 176 | 127k |
| @lp-labs/polyline-codec@0.1.0 | 638k | 74.3k | 6.81k | 635 | 47.0 | 36.2k |
| decode-google-map-polyline@1.0.1 | 190k | 30.7k | 3.22k | 308 | 21.2 | 20.3k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **11.5M** | **1.72M** | **197k** | **19.6k** | **1.79k** | **963k** |
| **@duoquote/polytini@0.1.12** | 7.57M | 1.68M | 164k | 15.0k | 1.27k | 537k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.63M | 820k | 85.4k | 8.57k | 826 | 517k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.27M | 814k | 86.3k | 8.59k | 846 | 518k |
| @pirxpilot/google-polyline@4.0.1 | 5.00M | 600k | 66.3k | 5.27k | 548 | 249k |
| google-polyline@2.0.0 | 4.93M | 666k | 63.5k | 4.94k | 502 | 237k |
| @placemarkio/polyline@2.0.3 | 3.96M | 584k | 54.7k | 4.68k | 437 | 207k |
| @mapbox/polyline@1.2.1 | 3.36M | 498k | 45.9k | 3.91k | 360 | 177k |
| @googlemaps/polyline-codec@1.0.28 | 1.76M | 235k | 20.5k | 1.40k | 128 | 93.6k |
| @lp-labs/polyline-codec@0.1.0 | 754k | 87.8k | 8.08k | 736 | 53.9 | 41.4k |
| polyline-encoded@0.0.9 | 255k | 25.9k | 2.51k | 243 | 23.8 | 15.9k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 0.92x | **1.28x** | **1.55x** | **1.45x** | **1.62x** | **1.48x** |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.91x | 1.25x | 1.33x | 1.22x | 1.24x | 1.17x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.91x | 1.24x | 1.34x | 1.22x | 1.24x | 1.15x |
| **@duoquote/polytini@0.1.12 (lite)** | 0.95x | 1.19x | 1.28x | 1.17x | 1.31x | 1.15x |
| @googlemaps/polyline-codec@1.0.28 | 0.82x | 1.24x | 1.35x | 1.23x | 1.30x | 1.10x |
| @placemarkio/polyline@2.0.3 | **1.00x** | 1.05x | 1.02x | 1.06x | 1.03x | 1.02x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.85x | 0.94x | 0.89x | 0.91x | 0.94x | 0.91x |
| @pirxpilot/google-polyline@4.0.1 | 0.76x | 0.81x | 0.82x | 0.86x | 0.88x | 0.88x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.27x | 0.25x | 0.28x | 0.35x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.08x | 0.07x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.06x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **3.41x** | **3.45x** | **4.31x** | **5.02x** | **4.97x** | **5.43x** |
| **@duoquote/polytini@0.1.12** | 2.25x | 3.37x | 3.57x | 3.84x | 3.52x | 3.03x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.67x | 1.65x | 1.86x | 2.19x | 2.29x | 2.92x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.57x | 1.64x | 1.88x | 2.20x | 2.35x | 2.92x |
| @pirxpilot/google-polyline@4.0.1 | 1.49x | 1.21x | 1.45x | 1.35x | 1.52x | 1.41x |
| google-polyline@2.0.0 | 1.46x | 1.34x | 1.39x | 1.26x | 1.39x | 1.34x |
| @placemarkio/polyline@2.0.3 | 1.18x | 1.17x | 1.19x | 1.20x | 1.21x | 1.17x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.52x | 0.47x | 0.45x | 0.36x | 0.36x | 0.53x |
| @lp-labs/polyline-codec@0.1.0 | 0.22x | 0.18x | 0.18x | 0.19x | 0.15x | 0.23x |
| polyline-encoded@0.0.9 | 0.08x | 0.05x | 0.05x | 0.06x | 0.07x | 0.09x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.21M | **945k** | **109k** | **12.0k** | **1.48k** | **428k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.04M | 829k | 95.9k | 10.9k | 1.26k | 383k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.16M** | 625k | 60.8k | 4.99k | 451 | 254k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **11.9M** | **2.14M** | **258k** | **26.7k** | **2.07k** | **1.32M** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 7.39M | 1.69M | 171k | 16.0k | 1.29k | 590k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.33M | 581k | 50.7k | 3.95k | 374 | 189k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **740k** |
| **@duoquote/polytini@0.1.12** | 534k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 428k |
| **@duoquote/polytini@0.1.12 (web entry)** | 424k |
| **@duoquote/polytini@0.1.12 (lite)** | 417k |
| **@duoquote/polytini@0.1.12 (wasm)** | 415k |
| @googlemaps/polyline-codec@1.0.28 | 396k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 383k |
| @placemarkio/polyline@2.0.3 | 371k |
| @mapbox/polyline@1.2.1 | 362k |
| google-polyline@2.0.0 | 331k |
| @pirxpilot/google-polyline@4.0.1 | 317k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 299k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 254k |
| polyline-encoded@0.0.9 | 127k |
| @lp-labs/polyline-codec@0.1.0 | 36.2k |
| decode-google-map-polyline@1.0.1 | 20.3k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **1.32M** |
| **@duoquote/polytini@0.1.12 (wasm)** | 963k |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 915k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 590k |
| **@duoquote/polytini@0.1.12** | 537k |
| **@duoquote/polytini@0.1.12 (web entry)** | 518k |
| **@duoquote/polytini@0.1.12 (lite)** | 517k |
| @pirxpilot/google-polyline@4.0.1 | 249k |
| google-polyline@2.0.0 | 237k |
| @placemarkio/polyline@2.0.3 | 207k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 189k |
| @mapbox/polyline@1.2.1 | 177k |
| @googlemaps/polyline-codec@1.0.28 | 93.6k |
| @lp-labs/polyline-codec@0.1.0 | 41.4k |
| polyline-encoded@0.0.9 | 15.9k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 87.6 | **123** | **131** | **121** | **103** | **78.1** |
| **@duoquote/polytini@0.1.12 (web entry)** | 86.8 | 120 | 112 | 101 | 79.3 | 62.0 |
| **@duoquote/polytini@0.1.12 (wasm)** | 86.8 | 119 | 113 | 101 | 78.9 | 60.8 |
| **@duoquote/polytini@0.1.12 (lite)** | 91.0 | 115 | 108 | 97.4 | 83.3 | 61.0 |
| @googlemaps/polyline-codec@1.0.28 | 78.4 | 119 | 114 | 102 | 83.0 | 58.0 |
| @placemarkio/polyline@2.0.3 | **95.9** | 101 | 85.8 | 88.0 | 65.4 | 54.3 |
| @mapbox/polyline@1.2.1 | 95.7 | 96.1 | 84.5 | 83.1 | 63.7 | 53.0 |
| google-polyline@2.0.0 | 80.9 | 90.3 | 75.6 | 75.6 | 60.1 | 48.4 |
| @pirxpilot/google-polyline@4.0.1 | 72.5 | 77.7 | 69.2 | 71.2 | 56.0 | 46.3 |
| polyline-encoded@0.0.9 | 22.4 | 25.2 | 22.6 | 21.0 | 17.6 | 18.6 |
| @lp-labs/polyline-codec@0.1.0 | 6.38 | 7.43 | 6.81 | 6.35 | 4.70 | 5.30 |
| decode-google-map-polyline@1.0.1 | 1.90 | 3.07 | 3.22 | 3.08 | 2.12 | 2.98 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **115** | **172** | **197** | **196** | **179** | **141** |
| **@duoquote/polytini@0.1.12** | 75.7 | 168 | 164 | 150 | 127 | 78.6 |
| **@duoquote/polytini@0.1.12 (lite)** | 56.3 | 82.0 | 85.4 | 85.7 | 82.6 | 75.7 |
| **@duoquote/polytini@0.1.12 (web entry)** | 52.7 | 81.4 | 86.3 | 85.9 | 84.6 | 75.7 |
| @pirxpilot/google-polyline@4.0.1 | 50.0 | 60.0 | 66.3 | 52.7 | 54.8 | 36.5 |
| google-polyline@2.0.0 | 49.3 | 66.6 | 63.5 | 49.4 | 50.2 | 34.6 |
| @placemarkio/polyline@2.0.3 | 39.6 | 58.4 | 54.7 | 46.8 | 43.7 | 30.2 |
| @mapbox/polyline@1.2.1 | 33.6 | 49.8 | 45.9 | 39.1 | 36.0 | 25.9 |
| @googlemaps/polyline-codec@1.0.28 | 17.6 | 23.5 | 20.5 | 14.0 | 12.8 | 13.7 |
| @lp-labs/polyline-codec@0.1.0 | 7.54 | 8.78 | 8.08 | 7.36 | 5.39 | 6.06 |
| polyline-encoded@0.0.9 | 2.55 | 2.59 | 2.51 | 2.43 | 2.38 | 2.33 |
