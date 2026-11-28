## Bun v1.4.3, precision 5

- Runtime: Bun v1.4.3 (JavaScriptCore)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/bun.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 6%, worst 80%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 11.5M | 1.47M | **150k** | **14.3k** | **1.36k** | **629k** |
| **@duoquote/polytini@0.1.10 (lite)** | **12.1M** | 1.49M | 142k | 13.4k | 1.25k | 576k |
| **@duoquote/polytini@0.1.10 (web entry)** | 11.4M | **1.52M** | 142k | 13.1k | 1.27k | 579k |
| **@duoquote/polytini@0.1.10 (wasm)** | 11.6M | 1.49M | 142k | 12.7k | 1.23k | 566k |
| @googlemaps/polyline-codec@1.0.28 | 11.1M | 1.28M | 128k | 12.2k | 1.12k | 469k |
| @placemarkio/polyline@2.0.3 | 11.8M | 1.11M | 109k | 10.9k | 988 | 429k |
| google-polyline@2.0.0 | 10.3M | 994k | 100k | 10.3k | 897 | 407k |
| @mapbox/polyline@1.2.1 | 9.66M | 972k | 95.5k | 9.26k | 835 | 392k |
| @pirxpilot/google-polyline@4.0.1 | 3.88M | 459k | 44.5k | 4.16k | 386 | 194k |
| polyline-encoded@0.0.9 | 3.71M | 336k | 33.4k | 3.45k | 306 | 160k |
| @lp-labs/polyline-codec@0.1.0 | 538k | 51.8k | 5.16k | 470 | 29.6 | 26.1k |
| decode-google-map-polyline@1.0.1 | 413k | 45.6k | 4.64k | 463 | 40.8 | 29.3k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **10.5M** | **2.11M** | **215k** | **19.2k** | **1.72k** | **619k** |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.78M | 1.64M | 171k | 11.8k | 1.15k | 430k |
| **@duoquote/polytini@0.1.10 (lite)** | 6.90M | 1.05M | 107k | 10.7k | 989 | 424k |
| **@duoquote/polytini@0.1.10 (web entry)** | 6.42M | 973k | 97.5k | 9.67k | 926 | 427k |
| google-polyline@2.0.0 | 6.80M | 935k | 84.9k | 6.44k | 625 | 290k |
| @pirxpilot/google-polyline@4.0.1 | 7.15M | 808k | 83.6k | 5.87k | 545 | 261k |
| @placemarkio/polyline@2.0.3 | 4.19M | 504k | 47.8k | 4.04k | 319 | 205k |
| @mapbox/polyline@1.2.1 | 3.68M | 423k | 41.4k | 3.75k | 334 | 163k |
| @googlemaps/polyline-codec@1.0.28 | 1.61M | 212k | 20.1k | 1.84k | 169 | 92.0k |
| @lp-labs/polyline-codec@0.1.0 | 508k | 52.3k | 5.14k | 470 | 35.4 | 23.5k |
| polyline-encoded@0.0.9 | 361k | 36.6k | 3.69k | 361 | 31.6 | 23.1k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 1.19x | 1.52x | **1.57x** | **1.54x** | **1.63x** | **1.60x** |
| **@duoquote/polytini@0.1.10 (lite)** | **1.26x** | 1.53x | 1.49x | 1.45x | 1.50x | 1.47x |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.18x | **1.56x** | 1.49x | 1.42x | 1.52x | 1.48x |
| **@duoquote/polytini@0.1.10 (wasm)** | 1.20x | 1.53x | 1.49x | 1.37x | 1.47x | 1.44x |
| @googlemaps/polyline-codec@1.0.28 | 1.15x | 1.32x | 1.34x | 1.32x | 1.34x | 1.20x |
| @placemarkio/polyline@2.0.3 | 1.22x | 1.14x | 1.14x | 1.18x | 1.18x | 1.09x |
| google-polyline@2.0.0 | 1.06x | 1.02x | 1.05x | 1.11x | 1.07x | 1.04x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @pirxpilot/google-polyline@4.0.1 | 0.40x | 0.47x | 0.47x | 0.45x | 0.46x | 0.50x |
| polyline-encoded@0.0.9 | 0.38x | 0.35x | 0.35x | 0.37x | 0.37x | 0.41x |
| @lp-labs/polyline-codec@0.1.0 | 0.06x | 0.05x | 0.05x | 0.05x | 0.04x | 0.07x |
| decode-google-map-polyline@1.0.1 | 0.04x | 0.05x | 0.05x | 0.05x | 0.05x | 0.07x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **2.84x** | **4.99x** | **5.20x** | **5.11x** | **5.16x** | **3.81x** |
| **@duoquote/polytini@0.1.10 (wasm)** | 2.38x | 3.88x | 4.12x | 3.16x | 3.44x | 2.65x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.87x | 2.49x | 2.59x | 2.86x | 2.96x | 2.61x |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.74x | 2.30x | 2.36x | 2.58x | 2.78x | 2.63x |
| google-polyline@2.0.0 | 1.85x | 2.21x | 2.05x | 1.72x | 1.87x | 1.79x |
| @pirxpilot/google-polyline@4.0.1 | 1.94x | 1.91x | 2.02x | 1.57x | 1.63x | 1.61x |
| @placemarkio/polyline@2.0.3 | 1.14x | 1.19x | 1.16x | 1.08x | 0.95x | 1.26x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.44x | 0.50x | 0.49x | 0.49x | 0.51x | 0.57x |
| @lp-labs/polyline-codec@0.1.0 | 0.14x | 0.12x | 0.12x | 0.13x | 0.11x | 0.14x |
| polyline-encoded@0.0.9 | 0.10x | 0.09x | 0.09x | 0.10x | 0.09x | 0.14x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | 12.2M | **2.53M** | **238k** | **21.8k** | **2.11k** | **823k** |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **12.4M** | 1.89M | 192k | 18.6k | 1.89k | 755k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 8.94M | 954k | 85.9k | 8.93k | 782 | 365k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **11.2M** | **2.34M** | **239k** | **21.8k** | **1.90k** | **668k** |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 7.23M | 2.01M | 213k | 14.1k | 1.26k | 476k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.65M | 434k | 39.6k | 3.71k | 233 | 173k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **849k** |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 823k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 755k |
| **@duoquote/polytini@0.1.10** | 629k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 609k |
| **@duoquote/polytini@0.1.10 (web entry)** | 579k |
| **@duoquote/polytini@0.1.10 (lite)** | 576k |
| **@duoquote/polytini@0.1.10 (wasm)** | 566k |
| @googlemaps/polyline-codec@1.0.28 | 469k |
| @placemarkio/polyline@2.0.3 | 429k |
| google-polyline@2.0.0 | 407k |
| @mapbox/polyline@1.2.1 | 392k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 365k |
| @pirxpilot/google-polyline@4.0.1 | 194k |
| polyline-encoded@0.0.9 | 160k |
| decode-google-map-polyline@1.0.1 | 29.3k |
| @lp-labs/polyline-codec@0.1.0 | 26.1k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **668k** |
| **@duoquote/polytini@0.1.10** | 619k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 476k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 432k |
| **@duoquote/polytini@0.1.10 (wasm)** | 430k |
| **@duoquote/polytini@0.1.10 (web entry)** | 427k |
| **@duoquote/polytini@0.1.10 (lite)** | 424k |
| google-polyline@2.0.0 | 290k |
| @pirxpilot/google-polyline@4.0.1 | 261k |
| @placemarkio/polyline@2.0.3 | 205k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 173k |
| @mapbox/polyline@1.2.1 | 163k |
| @googlemaps/polyline-codec@1.0.28 | 92.0k |
| @lp-labs/polyline-codec@0.1.0 | 23.5k |
| polyline-encoded@0.0.9 | 23.1k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 115 | 147 | **150** | **143** | **136** | **92.1** |
| **@duoquote/polytini@0.1.10 (lite)** | **121** | 149 | 142 | 134 | 125 | 84.3 |
| **@duoquote/polytini@0.1.10 (web entry)** | 114 | **152** | 142 | 131 | 127 | 84.7 |
| **@duoquote/polytini@0.1.10 (wasm)** | 116 | 149 | 142 | 127 | 123 | 82.8 |
| @googlemaps/polyline-codec@1.0.28 | 111 | 128 | 128 | 122 | 112 | 68.6 |
| @placemarkio/polyline@2.0.3 | 118 | 111 | 109 | 109 | 98.8 | 62.7 |
| google-polyline@2.0.0 | 103 | 99.4 | 100 | 103 | 89.7 | 59.6 |
| @mapbox/polyline@1.2.1 | 96.6 | 97.2 | 95.5 | 92.6 | 83.5 | 57.4 |
| @pirxpilot/google-polyline@4.0.1 | 38.8 | 45.9 | 44.5 | 41.6 | 38.6 | 28.4 |
| polyline-encoded@0.0.9 | 37.1 | 33.6 | 33.4 | 34.5 | 30.6 | 23.4 |
| @lp-labs/polyline-codec@0.1.0 | 5.38 | 5.18 | 5.16 | 4.70 | 2.96 | 3.82 |
| decode-google-map-polyline@1.0.1 | 4.13 | 4.56 | 4.64 | 4.63 | 4.08 | 4.29 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **105** | **211** | **215** | **192** | **172** | **90.6** |
| **@duoquote/polytini@0.1.10 (wasm)** | 87.8 | 164 | 171 | 118 | 115 | 63.0 |
| **@duoquote/polytini@0.1.10 (lite)** | 69.0 | 105 | 107 | 107 | 98.9 | 62.1 |
| **@duoquote/polytini@0.1.10 (web entry)** | 64.2 | 97.3 | 97.5 | 96.7 | 92.6 | 62.5 |
| google-polyline@2.0.0 | 68.0 | 93.5 | 84.9 | 64.4 | 62.5 | 42.5 |
| @pirxpilot/google-polyline@4.0.1 | 71.5 | 80.8 | 83.6 | 58.7 | 54.5 | 38.3 |
| @placemarkio/polyline@2.0.3 | 41.9 | 50.4 | 47.8 | 40.4 | 31.9 | 30.0 |
| @mapbox/polyline@1.2.1 | 36.8 | 42.3 | 41.4 | 37.5 | 33.4 | 23.8 |
| @googlemaps/polyline-codec@1.0.28 | 16.1 | 21.2 | 20.1 | 18.4 | 16.9 | 13.5 |
| @lp-labs/polyline-codec@0.1.0 | 5.08 | 5.23 | 5.14 | 4.70 | 3.54 | 3.44 |
| polyline-encoded@0.0.9 | 3.61 | 3.66 | 3.69 | 3.61 | 3.16 | 3.37 |
