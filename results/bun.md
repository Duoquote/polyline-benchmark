## Bun v1.4.3, precision 5

- Runtime: Bun v1.4.3 (JavaScriptCore)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/bun.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 6%, worst 84%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 11.1M | 1.51M | **147k** | **14.5k** | **1.31k** | **605k** |
| **@duoquote/polytini@0.1.12 (lite)** | **11.9M** | **1.54M** | 140k | 13.7k | 1.24k | 573k |
| **@duoquote/polytini@0.1.12 (web entry)** | 11.4M | 1.42M | 143k | 13.6k | 1.26k | 569k |
| **@duoquote/polytini@0.1.12 (wasm)** | 10.8M | 1.43M | 141k | 13.8k | 1.22k | 540k |
| @googlemaps/polyline-codec@1.0.28 | 11.1M | 1.29M | 126k | 12.1k | 1.08k | 459k |
| @placemarkio/polyline@2.0.3 | 11.4M | 1.06M | 104k | 10.7k | 992 | 428k |
| google-polyline@2.0.0 | 10.4M | 1.02M | 99.0k | 9.92k | 894 | 403k |
| @mapbox/polyline@1.2.1 | 9.72M | 972k | 95.3k | 9.20k | 831 | 382k |
| @pirxpilot/google-polyline@4.0.1 | 3.89M | 454k | 43.9k | 4.16k | 389 | 199k |
| polyline-encoded@0.0.9 | 3.60M | 326k | 32.6k | 3.28k | 306 | 155k |
| decode-google-map-polyline@1.0.1 | 409k | 44.7k | 4.57k | 457 | 39.3 | 28.8k |
| @lp-labs/polyline-codec@0.1.0 | 528k | 49.3k | 4.85k | 448 | 29.2 | 25.4k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | **10.7M** | **2.28M** | **233k** | **20.9k** | 1.79k | 611k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.57M | 1.76M | 193k | 18.9k | **1.85k** | **924k** |
| **@duoquote/polytini@0.1.12 (lite)** | 6.85M | 1.07M | 109k | 10.6k | 963 | 444k |
| **@duoquote/polytini@0.1.12 (web entry)** | 6.57M | 991k | 103k | 10.3k | 931 | 429k |
| google-polyline@2.0.0 | 6.66M | 947k | 82.1k | 6.39k | 591 | 281k |
| @pirxpilot/google-polyline@4.0.1 | 7.11M | 818k | 81.6k | 5.76k | 538 | 261k |
| @placemarkio/polyline@2.0.3 | 4.07M | 500k | 47.5k | 3.91k | 362 | 196k |
| @mapbox/polyline@1.2.1 | 3.57M | 416k | 40.6k | 3.57k | 339 | 159k |
| @googlemaps/polyline-codec@1.0.28 | 1.57M | 211k | 19.8k | 1.84k | 172 | 91.0k |
| @lp-labs/polyline-codec@0.1.0 | 499k | 51.9k | 5.02k | 441 | 34.9 | 24.5k |
| polyline-encoded@0.0.9 | 363k | 36.2k | 3.62k | 352 | 30.6 | 22.6k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 1.14x | 1.55x | **1.54x** | **1.57x** | **1.58x** | **1.58x** |
| **@duoquote/polytini@0.1.12 (lite)** | **1.23x** | **1.59x** | 1.47x | 1.49x | 1.49x | 1.50x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.17x | 1.46x | 1.50x | 1.48x | 1.52x | 1.49x |
| **@duoquote/polytini@0.1.12 (wasm)** | 1.11x | 1.47x | 1.48x | 1.50x | 1.47x | 1.41x |
| @googlemaps/polyline-codec@1.0.28 | 1.15x | 1.33x | 1.32x | 1.32x | 1.29x | 1.20x |
| @placemarkio/polyline@2.0.3 | 1.17x | 1.09x | 1.09x | 1.17x | 1.19x | 1.12x |
| google-polyline@2.0.0 | 1.07x | 1.05x | 1.04x | 1.08x | 1.08x | 1.05x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @pirxpilot/google-polyline@4.0.1 | 0.40x | 0.47x | 0.46x | 0.45x | 0.47x | 0.52x |
| polyline-encoded@0.0.9 | 0.37x | 0.34x | 0.34x | 0.36x | 0.37x | 0.41x |
| decode-google-map-polyline@1.0.1 | 0.04x | 0.05x | 0.05x | 0.05x | 0.05x | 0.08x |
| @lp-labs/polyline-codec@0.1.0 | 0.05x | 0.05x | 0.05x | 0.05x | 0.04x | 0.07x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | **3.01x** | **5.46x** | **5.75x** | **5.85x** | 5.28x | 3.84x |
| **@duoquote/polytini@0.1.12 (wasm)** | 2.40x | 4.22x | 4.76x | 5.31x | **5.45x** | **5.81x** |
| **@duoquote/polytini@0.1.12 (lite)** | 1.92x | 2.58x | 2.68x | 2.97x | 2.84x | 2.79x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.84x | 2.38x | 2.55x | 2.89x | 2.75x | 2.70x |
| google-polyline@2.0.0 | 1.87x | 2.27x | 2.02x | 1.79x | 1.74x | 1.77x |
| @pirxpilot/google-polyline@4.0.1 | 1.99x | 1.96x | 2.01x | 1.62x | 1.59x | 1.64x |
| @placemarkio/polyline@2.0.3 | 1.14x | 1.20x | 1.17x | 1.10x | 1.07x | 1.23x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.44x | 0.51x | 0.49x | 0.52x | 0.51x | 0.57x |
| @lp-labs/polyline-codec@0.1.0 | 0.14x | 0.12x | 0.12x | 0.12x | 0.10x | 0.15x |
| polyline-encoded@0.0.9 | 0.10x | 0.09x | 0.09x | 0.10x | 0.09x | 0.14x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 14.3M | **2.70M** | **281k** | **27.2k** | **2.79k** | **940k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | **14.6M** | 2.50M | 243k | 22.1k | 2.10k | 810k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 8.94M | 974k | 85.1k | 8.91k | 754 | 348k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 7.72M | 2.19M | **253k** | **25.6k** | **2.16k** | **1.23M** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | **11.4M** | **2.38M** | 247k | 22.7k | 1.99k | 684k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.64M | 404k | 39.8k | 3.72k | 252 | 176k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **1.10M** |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 940k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 810k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 609k |
| **@duoquote/polytini@0.1.12** | 605k |
| **@duoquote/polytini@0.1.12 (lite)** | 573k |
| **@duoquote/polytini@0.1.12 (web entry)** | 569k |
| **@duoquote/polytini@0.1.12 (wasm)** | 540k |
| @googlemaps/polyline-codec@1.0.28 | 459k |
| @placemarkio/polyline@2.0.3 | 428k |
| google-polyline@2.0.0 | 403k |
| @mapbox/polyline@1.2.1 | 382k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 348k |
| @pirxpilot/google-polyline@4.0.1 | 199k |
| polyline-encoded@0.0.9 | 155k |
| decode-google-map-polyline@1.0.1 | 28.8k |
| @lp-labs/polyline-codec@0.1.0 | 25.4k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **1.23M** |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 956k |
| **@duoquote/polytini@0.1.12 (wasm)** | 924k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 684k |
| **@duoquote/polytini@0.1.12** | 611k |
| **@duoquote/polytini@0.1.12 (lite)** | 444k |
| **@duoquote/polytini@0.1.12 (web entry)** | 429k |
| google-polyline@2.0.0 | 281k |
| @pirxpilot/google-polyline@4.0.1 | 261k |
| @placemarkio/polyline@2.0.3 | 196k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 176k |
| @mapbox/polyline@1.2.1 | 159k |
| @googlemaps/polyline-codec@1.0.28 | 91.0k |
| @lp-labs/polyline-codec@0.1.0 | 24.5k |
| polyline-encoded@0.0.9 | 22.6k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 111 | 151 | **147** | **145** | **131** | **88.5** |
| **@duoquote/polytini@0.1.12 (lite)** | **119** | **154** | 140 | 137 | 124 | 83.9 |
| **@duoquote/polytini@0.1.12 (web entry)** | 114 | 142 | 143 | 136 | 126 | 83.2 |
| **@duoquote/polytini@0.1.12 (wasm)** | 108 | 143 | 141 | 138 | 122 | 79.0 |
| @googlemaps/polyline-codec@1.0.28 | 111 | 129 | 126 | 121 | 108 | 67.1 |
| @placemarkio/polyline@2.0.3 | 114 | 106 | 104 | 107 | 99.2 | 62.6 |
| google-polyline@2.0.0 | 104 | 102 | 99.0 | 99.2 | 89.4 | 58.9 |
| @mapbox/polyline@1.2.1 | 97.2 | 97.2 | 95.3 | 92.0 | 83.1 | 55.9 |
| @pirxpilot/google-polyline@4.0.1 | 38.9 | 45.4 | 43.9 | 41.6 | 38.9 | 29.1 |
| polyline-encoded@0.0.9 | 36.0 | 32.6 | 32.6 | 32.8 | 30.6 | 22.7 |
| decode-google-map-polyline@1.0.1 | 4.09 | 4.47 | 4.57 | 4.57 | 3.93 | 4.22 |
| @lp-labs/polyline-codec@0.1.0 | 5.28 | 4.93 | 4.85 | 4.48 | 2.92 | 3.72 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | **107** | **228** | **233** | **209** | 179 | 89.4 |
| **@duoquote/polytini@0.1.12 (wasm)** | 85.7 | 176 | 193 | 189 | **185** | **135** |
| **@duoquote/polytini@0.1.12 (lite)** | 68.5 | 107 | 109 | 106 | 96.3 | 64.9 |
| **@duoquote/polytini@0.1.12 (web entry)** | 65.7 | 99.1 | 103 | 103 | 93.1 | 62.8 |
| google-polyline@2.0.0 | 66.6 | 94.7 | 82.1 | 63.9 | 59.1 | 41.1 |
| @pirxpilot/google-polyline@4.0.1 | 71.1 | 81.8 | 81.6 | 57.6 | 53.8 | 38.1 |
| @placemarkio/polyline@2.0.3 | 40.7 | 50.0 | 47.5 | 39.1 | 36.2 | 28.7 |
| @mapbox/polyline@1.2.1 | 35.7 | 41.6 | 40.6 | 35.7 | 33.9 | 23.3 |
| @googlemaps/polyline-codec@1.0.28 | 15.7 | 21.1 | 19.8 | 18.4 | 17.2 | 13.3 |
| @lp-labs/polyline-codec@0.1.0 | 4.99 | 5.19 | 5.02 | 4.41 | 3.49 | 3.59 |
| polyline-encoded@0.0.9 | 3.63 | 3.62 | 3.62 | 3.52 | 3.06 | 3.30 |
