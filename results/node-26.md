## Node v26.13.1, precision 5

- Runtime: Node v26.13.1 (V8 14.6.202.34-node.40)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 3%, worst 55%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 8.23M | **1.35M** | **133k** | **12.2k** | **914** | **545k** |
| @googlemaps/polyline-codec@1.0.28 | 8.88M | 1.26M | 119k | 10.7k | 833 | 397k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.09M | 1.15M | 107k | 9.85k | 806 | 408k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.59M | 1.06M | 98.3k | 9.16k | 834 | 405k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.75M | 1.08M | 98.9k | 9.10k | 815 | 398k |
| @placemarkio/polyline@2.0.3 | **9.91M** | 1.03M | 88.2k | 8.93k | 730 | 373k |
| @mapbox/polyline@1.2.1 | 9.84M | 991k | 86.8k | 8.80k | 713 | 355k |
| google-polyline@2.0.0 | 8.25M | 961k | 82.3k | 8.10k | 691 | 344k |
| @pirxpilot/google-polyline@4.0.1 | 6.38M | 697k | 61.8k | 6.28k | 556 | 287k |
| polyline-encoded@0.0.9 | 2.27M | 256k | 23.6k | 2.44k | 111 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 663k | 76.0k | 7.06k | 641 | 40.6 | 36.7k |
| decode-google-map-polyline@1.0.1 | 245k | 38.7k | 3.98k | 392 | 22.7 | 24.0k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 7.71M | 1.41M | 140k | **13.1k** | **1.17k** | 525k |
| **@duoquote/polytini@0.1.10 (wasm)** | **8.94M** | **1.50M** | **155k** | 10.7k | 1.10k | 444k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.90M | 841k | 88.3k | 8.85k | 855 | **543k** |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.04M | 760k | 79.8k | 8.06k | 792 | 489k |
| @pirxpilot/google-polyline@4.0.1 | 5.20M | 660k | 70.4k | 5.54k | 571 | 255k |
| google-polyline@2.0.0 | 5.13M | 692k | 65.8k | 5.19k | 524 | 251k |
| @placemarkio/polyline@2.0.3 | 4.07M | 573k | 55.0k | 4.76k | 432 | 214k |
| @mapbox/polyline@1.2.1 | 3.67M | 543k | 48.6k | 4.10k | 377 | 179k |
| @googlemaps/polyline-codec@1.0.28 | 1.94M | 255k | 22.4k | 1.95k | 170 | 103k |
| @lp-labs/polyline-codec@0.1.0 | 802k | 93.7k | 8.71k | 787 | 60.1 | 44.7k |
| polyline-encoded@0.0.9 | 306k | 31.2k | 3.08k | 297 | 28.5 | 19.4k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 0.84x | **1.36x** | **1.53x** | **1.39x** | **1.28x** | **1.54x** |
| @googlemaps/polyline-codec@1.0.28 | 0.90x | 1.27x | 1.37x | 1.22x | 1.17x | 1.12x |
| **@duoquote/polytini@0.1.10 (lite)** | 0.92x | 1.17x | 1.24x | 1.12x | 1.13x | 1.15x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.87x | 1.07x | 1.13x | 1.04x | 1.17x | 1.14x |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.89x | 1.09x | 1.14x | 1.04x | 1.14x | 1.12x |
| @placemarkio/polyline@2.0.3 | **1.01x** | 1.03x | 1.02x | 1.02x | 1.02x | 1.05x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.84x | 0.97x | 0.95x | 0.92x | 0.97x | 0.97x |
| @pirxpilot/google-polyline@4.0.1 | 0.65x | 0.70x | 0.71x | 0.71x | 0.78x | 0.81x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.27x | 0.28x | 0.16x | 0.35x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.06x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.04x | 0.05x | 0.04x | 0.03x | 0.07x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 2.10x | 2.60x | 2.88x | **3.19x** | **3.11x** | 2.94x |
| **@duoquote/polytini@0.1.10 (wasm)** | **2.43x** | **2.76x** | **3.19x** | 2.60x | 2.91x | 2.49x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.61x | 1.55x | 1.82x | 2.16x | 2.27x | **3.04x** |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.37x | 1.40x | 1.64x | 1.96x | 2.10x | 2.74x |
| @pirxpilot/google-polyline@4.0.1 | 1.42x | 1.22x | 1.45x | 1.35x | 1.51x | 1.43x |
| google-polyline@2.0.0 | 1.40x | 1.27x | 1.35x | 1.26x | 1.39x | 1.40x |
| @placemarkio/polyline@2.0.3 | 1.11x | 1.06x | 1.13x | 1.16x | 1.15x | 1.20x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.53x | 0.47x | 0.46x | 0.48x | 0.45x | 0.57x |
| @lp-labs/polyline-codec@0.1.0 | 0.22x | 0.17x | 0.18x | 0.19x | 0.16x | 0.25x |
| polyline-encoded@0.0.9 | 0.08x | 0.06x | 0.06x | 0.07x | 0.08x | 0.11x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.55M | 867k | 94.9k | 10.1k | **1.25k** | **401k** |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 2.32M | **888k** | **95.3k** | **10.5k** | 1.25k | 390k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.23M** | 631k | 60.8k | 6.46k | 502 | 263k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **8.93M** | **1.85M** | **194k** | 12.3k | 1.21k | 493k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 8.42M | 1.46M | 145k | **13.6k** | **1.24k** | **570k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.37M | 590k | 52.3k | 4.46k | 404 | 194k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **644k** |
| **@duoquote/polytini@0.1.10** | 545k |
| **@duoquote/polytini@0.1.10 (lite)** | 408k |
| **@duoquote/polytini@0.1.10 (web entry)** | 405k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 401k |
| **@duoquote/polytini@0.1.10 (wasm)** | 398k |
| @googlemaps/polyline-codec@1.0.28 | 397k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 390k |
| @placemarkio/polyline@2.0.3 | 373k |
| @mapbox/polyline@1.2.1 | 355k |
| google-polyline@2.0.0 | 344k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 288k |
| @pirxpilot/google-polyline@4.0.1 | 287k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 263k |
| polyline-encoded@0.0.9 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 36.7k |
| decode-google-map-polyline@1.0.1 | 24.0k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **570k** |
| **@duoquote/polytini@0.1.10 (lite)** | 543k |
| **@duoquote/polytini@0.1.10** | 525k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 493k |
| **@duoquote/polytini@0.1.10 (web entry)** | 489k |
| **@duoquote/polytini@0.1.10 (wasm)** | 444k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 405k |
| @pirxpilot/google-polyline@4.0.1 | 255k |
| google-polyline@2.0.0 | 251k |
| @placemarkio/polyline@2.0.3 | 214k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 194k |
| @mapbox/polyline@1.2.1 | 179k |
| @googlemaps/polyline-codec@1.0.28 | 103k |
| @lp-labs/polyline-codec@0.1.0 | 44.7k |
| polyline-encoded@0.0.9 | 19.4k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 82.3 | **135** | **133** | **122** | **91.4** | **79.8** |
| @googlemaps/polyline-codec@1.0.28 | 88.8 | 126 | 119 | 107 | 83.3 | 58.1 |
| **@duoquote/polytini@0.1.10 (lite)** | 90.9 | 115 | 107 | 98.5 | 80.6 | 59.7 |
| **@duoquote/polytini@0.1.10 (web entry)** | 85.9 | 106 | 98.3 | 91.6 | 83.4 | 59.2 |
| **@duoquote/polytini@0.1.10 (wasm)** | 87.5 | 108 | 98.9 | 91.0 | 81.5 | 58.2 |
| @placemarkio/polyline@2.0.3 | **99.1** | 103 | 88.2 | 89.3 | 73.0 | 54.5 |
| @mapbox/polyline@1.2.1 | 98.4 | 99.1 | 86.8 | 88.0 | 71.3 | 52.0 |
| google-polyline@2.0.0 | 82.5 | 96.1 | 82.3 | 81.0 | 69.1 | 50.3 |
| @pirxpilot/google-polyline@4.0.1 | 63.8 | 69.7 | 61.8 | 62.8 | 55.6 | 42.0 |
| polyline-encoded@0.0.9 | 22.7 | 25.6 | 23.6 | 24.4 | 11.1 | 18.1 |
| @lp-labs/polyline-codec@0.1.0 | 6.63 | 7.60 | 7.06 | 6.41 | 4.06 | 5.37 |
| decode-google-map-polyline@1.0.1 | 2.45 | 3.87 | 3.98 | 3.92 | 2.27 | 3.51 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 77.1 | 141 | 140 | **131** | **117** | 76.8 |
| **@duoquote/polytini@0.1.10 (wasm)** | **89.4** | **150** | **155** | 107 | 110 | 64.9 |
| **@duoquote/polytini@0.1.10 (lite)** | 59.0 | 84.1 | 88.3 | 88.5 | 85.5 | **79.4** |
| **@duoquote/polytini@0.1.10 (web entry)** | 50.4 | 76.0 | 79.8 | 80.6 | 79.2 | 71.5 |
| @pirxpilot/google-polyline@4.0.1 | 52.0 | 66.0 | 70.4 | 55.4 | 57.1 | 37.4 |
| google-polyline@2.0.0 | 51.3 | 69.2 | 65.8 | 51.9 | 52.4 | 36.7 |
| @placemarkio/polyline@2.0.3 | 40.7 | 57.3 | 55.0 | 47.6 | 43.2 | 31.3 |
| @mapbox/polyline@1.2.1 | 36.7 | 54.3 | 48.6 | 41.0 | 37.7 | 26.1 |
| @googlemaps/polyline-codec@1.0.28 | 19.4 | 25.5 | 22.4 | 19.5 | 17.0 | 15.0 |
| @lp-labs/polyline-codec@0.1.0 | 8.02 | 9.37 | 8.71 | 7.87 | 6.01 | 6.54 |
| polyline-encoded@0.0.9 | 3.06 | 3.12 | 3.08 | 2.97 | 2.85 | 2.83 |
