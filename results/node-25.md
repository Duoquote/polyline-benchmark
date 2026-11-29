## Node v25.2.1, precision 5

- Runtime: Node v25.2.1 (V8 14.1.146.11-node.14)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 51%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 8.12M | **1.23M** | **118k** | **10.7k** | **838** | 386k |
| **@duoquote/polytini@0.1.12** | 8.38M | 1.09M | 112k | 10.5k | 780 | **469k** |
| **@duoquote/polytini@0.1.12 (lite)** | 8.94M | 1.14M | 107k | 9.60k | 795 | 406k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.89M | 1.04M | 98.9k | 8.91k | 798 | 389k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.73M | 1.03M | 98.0k | 8.94k | 778 | 391k |
| @placemarkio/polyline@2.0.3 | **9.91M** | 996k | 83.5k | 8.64k | 653 | 365k |
| @mapbox/polyline@1.2.1 | 9.89M | 964k | 85.4k | 8.70k | 643 | 367k |
| google-polyline@2.0.0 | 8.48M | 920k | 77.5k | 7.75k | 599 | 335k |
| @pirxpilot/google-polyline@4.0.1 | 6.29M | 693k | 61.6k | 6.29k | 511 | 282k |
| polyline-encoded@0.0.9 | 2.20M | 254k | 23.3k | 2.12k | 174 | 122k |
| @lp-labs/polyline-codec@0.1.0 | 660k | 75.1k | 7.01k | 615 | 47.7 | 36.3k |
| decode-google-map-polyline@1.0.1 | 196k | 30.9k | 3.33k | 323 | 21.4 | 20.3k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **11.4M** | **1.77M** | **198k** | **19.9k** | **1.83k** | **1.02M** |
| **@duoquote/polytini@0.1.12** | 8.44M | 1.71M | 171k | 15.6k | 1.28k | 551k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.72M | 834k | 86.2k | 8.66k | 848 | 510k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.25M | 816k | 88.0k | 8.61k | 848 | 515k |
| @pirxpilot/google-polyline@4.0.1 | 5.14M | 645k | 68.8k | 5.44k | 555 | 251k |
| google-polyline@2.0.0 | 5.10M | 677k | 64.6k | 5.09k | 509 | 243k |
| @placemarkio/polyline@2.0.3 | 4.01M | 564k | 53.2k | 4.61k | 423 | 208k |
| @mapbox/polyline@1.2.1 | 3.62M | 510k | 46.5k | 3.95k | 359 | 181k |
| @googlemaps/polyline-codec@1.0.28 | 1.67M | 228k | 19.9k | 1.62k | 142 | 93.1k |
| @lp-labs/polyline-codec@0.1.0 | 746k | 86.9k | 8.11k | 744 | 57.1 | 42.2k |
| polyline-encoded@0.0.9 | 250k | 26.0k | 2.53k | 247 | 24.3 | 16.7k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 0.82x | **1.28x** | **1.38x** | **1.23x** | **1.30x** | 1.05x |
| **@duoquote/polytini@0.1.12** | 0.85x | 1.13x | 1.31x | 1.21x | 1.21x | **1.28x** |
| **@duoquote/polytini@0.1.12 (lite)** | 0.90x | 1.18x | 1.25x | 1.10x | 1.24x | 1.11x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.90x | 1.08x | 1.16x | 1.02x | 1.24x | 1.06x |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.88x | 1.07x | 1.15x | 1.03x | 1.21x | 1.06x |
| @placemarkio/polyline@2.0.3 | **1.00x** | 1.03x | 0.98x | 0.99x | 1.02x | 0.99x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.86x | 0.95x | 0.91x | 0.89x | 0.93x | 0.91x |
| @pirxpilot/google-polyline@4.0.1 | 0.64x | 0.72x | 0.72x | 0.72x | 0.79x | 0.77x |
| polyline-encoded@0.0.9 | 0.22x | 0.26x | 0.27x | 0.24x | 0.27x | 0.33x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.07x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.06x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **3.16x** | **3.47x** | **4.27x** | **5.04x** | **5.09x** | **5.60x** |
| **@duoquote/polytini@0.1.12** | 2.33x | 3.35x | 3.67x | 3.95x | 3.57x | 3.04x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.58x | 1.63x | 1.85x | 2.19x | 2.36x | 2.81x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.45x | 1.60x | 1.89x | 2.18x | 2.36x | 2.84x |
| @pirxpilot/google-polyline@4.0.1 | 1.42x | 1.26x | 1.48x | 1.38x | 1.55x | 1.39x |
| google-polyline@2.0.0 | 1.41x | 1.33x | 1.39x | 1.29x | 1.42x | 1.34x |
| @placemarkio/polyline@2.0.3 | 1.11x | 1.11x | 1.15x | 1.17x | 1.18x | 1.15x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.46x | 0.45x | 0.43x | 0.41x | 0.40x | 0.51x |
| @lp-labs/polyline-codec@0.1.0 | 0.21x | 0.17x | 0.17x | 0.19x | 0.16x | 0.23x |
| polyline-encoded@0.0.9 | 0.07x | 0.05x | 0.05x | 0.06x | 0.07x | 0.09x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.25M | **932k** | **106k** | **11.6k** | **1.49k** | **433k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.11M | 775k | 82.9k | 9.12k | 1.02k | 341k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.09M** | 633k | 61.1k | 5.06k | 461 | 254k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **11.9M** | **2.23M** | **259k** | **26.5k** | **2.08k** | **1.35M** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 8.42M | 1.69M | 174k | 15.8k | 1.35k | 609k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.31M | 580k | 51.1k | 3.95k | 379 | 190k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **618k** |
| **@duoquote/polytini@0.1.12** | 469k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 433k |
| **@duoquote/polytini@0.1.12 (lite)** | 406k |
| **@duoquote/polytini@0.1.12 (web entry)** | 391k |
| **@duoquote/polytini@0.1.12 (wasm)** | 389k |
| @googlemaps/polyline-codec@1.0.28 | 386k |
| @mapbox/polyline@1.2.1 | 367k |
| @placemarkio/polyline@2.0.3 | 365k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 341k |
| google-polyline@2.0.0 | 335k |
| @pirxpilot/google-polyline@4.0.1 | 282k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 280k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 254k |
| polyline-encoded@0.0.9 | 122k |
| @lp-labs/polyline-codec@0.1.0 | 36.3k |
| decode-google-map-polyline@1.0.1 | 20.3k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **1.35M** |
| **@duoquote/polytini@0.1.12 (wasm)** | 1.02M |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 953k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 609k |
| **@duoquote/polytini@0.1.12** | 551k |
| **@duoquote/polytini@0.1.12 (web entry)** | 515k |
| **@duoquote/polytini@0.1.12 (lite)** | 510k |
| @pirxpilot/google-polyline@4.0.1 | 251k |
| google-polyline@2.0.0 | 243k |
| @placemarkio/polyline@2.0.3 | 208k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 190k |
| @mapbox/polyline@1.2.1 | 181k |
| @googlemaps/polyline-codec@1.0.28 | 93.1k |
| @lp-labs/polyline-codec@0.1.0 | 42.2k |
| polyline-encoded@0.0.9 | 16.7k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 81.2 | **123** | **118** | **107** | **83.8** | 56.5 |
| **@duoquote/polytini@0.1.12** | 83.8 | 109 | 112 | 105 | 78.0 | **68.7** |
| **@duoquote/polytini@0.1.12 (lite)** | 89.4 | 114 | 107 | 96.0 | 79.5 | 59.4 |
| **@duoquote/polytini@0.1.12 (wasm)** | 88.9 | 104 | 98.9 | 89.1 | 79.8 | 57.0 |
| **@duoquote/polytini@0.1.12 (web entry)** | 87.3 | 103 | 98.0 | 89.4 | 77.8 | 57.2 |
| @placemarkio/polyline@2.0.3 | **99.1** | 99.6 | 83.5 | 86.4 | 65.3 | 53.4 |
| @mapbox/polyline@1.2.1 | 98.9 | 96.4 | 85.4 | 87.0 | 64.3 | 53.7 |
| google-polyline@2.0.0 | 84.8 | 92.0 | 77.5 | 77.5 | 59.9 | 49.0 |
| @pirxpilot/google-polyline@4.0.1 | 62.9 | 69.3 | 61.6 | 62.9 | 51.1 | 41.2 |
| polyline-encoded@0.0.9 | 22.0 | 25.4 | 23.3 | 21.2 | 17.4 | 17.8 |
| @lp-labs/polyline-codec@0.1.0 | 6.60 | 7.51 | 7.01 | 6.15 | 4.77 | 5.31 |
| decode-google-map-polyline@1.0.1 | 1.96 | 3.09 | 3.33 | 3.23 | 2.14 | 2.98 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **114** | **177** | **198** | **199** | **183** | **149** |
| **@duoquote/polytini@0.1.12** | 84.4 | 171 | 171 | 156 | 128 | 80.6 |
| **@duoquote/polytini@0.1.12 (lite)** | 57.2 | 83.4 | 86.2 | 86.6 | 84.8 | 74.6 |
| **@duoquote/polytini@0.1.12 (web entry)** | 52.5 | 81.6 | 88.0 | 86.1 | 84.8 | 75.3 |
| @pirxpilot/google-polyline@4.0.1 | 51.4 | 64.5 | 68.8 | 54.4 | 55.5 | 36.8 |
| google-polyline@2.0.0 | 51.0 | 67.7 | 64.6 | 50.9 | 50.9 | 35.5 |
| @placemarkio/polyline@2.0.3 | 40.1 | 56.4 | 53.2 | 46.1 | 42.3 | 30.4 |
| @mapbox/polyline@1.2.1 | 36.2 | 51.0 | 46.5 | 39.5 | 35.9 | 26.5 |
| @googlemaps/polyline-codec@1.0.28 | 16.7 | 22.8 | 19.9 | 16.2 | 14.2 | 13.6 |
| @lp-labs/polyline-codec@0.1.0 | 7.46 | 8.69 | 8.11 | 7.44 | 5.71 | 6.17 |
| polyline-encoded@0.0.9 | 2.50 | 2.60 | 2.53 | 2.47 | 2.43 | 2.44 |
