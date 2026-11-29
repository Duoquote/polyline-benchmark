## Chrome 158.0.8127.37 (headless), precision 5

- Browser: Chrome 158.0.8127.37 (headless), through playwright-core with the installed Chrome
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/browser.js` (esbuild, browser conditions)
- google.maps.geometry.encoding: not included (needs GOOGLE_MAPS_API_KEY)

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh browser context. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 51%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 10.3M | **1.43M** | **138k** | **12.5k** | **1.12k** | 548k |
| **@duoquote/polytini@0.1.12 (lite)** | 10.8M | 1.38M | 129k | 11.8k | 1.08k | 559k |
| @placemarkio/polyline@2.0.3 | 12.1M | 1.33M | 118k | 11.4k | 1.04k | 549k |
| **@duoquote/polytini@0.1.12 (wasm)** | 10.8M | 1.33M | 125k | 11.1k | 1.02k | **570k** |
| **@duoquote/polytini@0.1.12** | 10.5M | 1.33M | 125k | 11.1k | 1.03k | 563k |
| **@duoquote/polytini@0.1.12 (web entry)** | 10.5M | 1.33M | 125k | 11.1k | 1.02k | 563k |
| @mapbox/polyline@1.2.1 | **12.1M** | 1.29M | 111k | 10.8k | 995 | 532k |
| google-polyline@2.0.0 | 9.76M | 1.21M | 103k | 10.3k | 922 | 483k |
| @pirxpilot/google-polyline@4.0.1 | 7.55M | 833k | 76.9k | 7.41k | 702 | 394k |
| polyline-encoded@0.0.9 | 2.43M | 265k | 27.2k | 2.70k | 111 | 148k |
| @lp-labs/polyline-codec@0.1.0 | 847k | 98.8k | 9.20k | 781 | 66.3 | 48.3k |
| decode-google-map-polyline@1.0.1 | 263k | 44.5k | 4.62k | 458 | 30.2 | 28.3k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **10.8M** | **2.11M** | **182k** | **18.2k** | **1.64k** | **733k** |
| **@duoquote/polytini@0.1.12** | 5.80M | 1.48M | 167k | 14.8k | 1.19k | 499k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.80M | 909k | 95.2k | 9.52k | 952 | 585k |
| **@duoquote/polytini@0.1.12 (lite)** | 6.15M | 889k | 90.9k | 9.30k | 907 | 557k |
| @pirxpilot/google-polyline@4.0.1 | 5.19M | 656k | 69.0k | 5.88k | 604 | 264k |
| google-polyline@2.0.0 | 5.41M | 714k | 70.2k | 5.48k | 543 | 245k |
| @placemarkio/polyline@2.0.3 | 4.26M | 615k | 55.6k | 4.71k | 451 | 214k |
| @mapbox/polyline@1.2.1 | 3.81M | 548k | 48.2k | 4.12k | 388 | 187k |
| @googlemaps/polyline-codec@1.0.28 | 2.74M | 364k | 32.3k | 3.02k | 281 | 146k |
| @lp-labs/polyline-codec@0.1.0 | 1.02M | 116k | 10.8k | 998 | 83.5 | 55.4k |
| polyline-encoded@0.0.9 | 361k | 36.5k | 3.58k | 348 | 34.0 | 22.8k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 0.85x | **1.11x** | **1.24x** | **1.16x** | **1.12x** | 1.03x |
| **@duoquote/polytini@0.1.12 (lite)** | 0.89x | 1.07x | 1.16x | 1.09x | 1.08x | 1.05x |
| @placemarkio/polyline@2.0.3 | 1.00x | 1.03x | 1.06x | 1.06x | 1.05x | 1.03x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.89x | 1.03x | 1.12x | 1.03x | 1.02x | **1.07x** |
| **@duoquote/polytini@0.1.12** | 0.87x | 1.03x | 1.12x | 1.03x | 1.04x | 1.06x |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.87x | 1.03x | 1.12x | 1.03x | 1.02x | 1.06x |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.80x | 0.94x | 0.92x | 0.95x | 0.93x | 0.91x |
| @pirxpilot/google-polyline@4.0.1 | 0.62x | 0.65x | 0.69x | 0.69x | 0.71x | 0.74x |
| polyline-encoded@0.0.9 | 0.20x | 0.21x | 0.24x | 0.25x | 0.11x | 0.28x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.07x | 0.09x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.05x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **2.84x** | **3.84x** | **3.77x** | **4.41x** | **4.23x** | **3.91x** |
| **@duoquote/polytini@0.1.12** | 1.52x | 2.70x | 3.46x | 3.59x | 3.07x | 2.66x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.52x | 1.66x | 1.98x | 2.31x | 2.46x | 3.12x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.62x | 1.62x | 1.89x | 2.26x | 2.34x | 2.97x |
| @pirxpilot/google-polyline@4.0.1 | 1.36x | 1.20x | 1.43x | 1.43x | 1.56x | 1.41x |
| google-polyline@2.0.0 | 1.42x | 1.30x | 1.46x | 1.33x | 1.40x | 1.31x |
| @placemarkio/polyline@2.0.3 | 1.12x | 1.12x | 1.15x | 1.14x | 1.16x | 1.14x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.72x | 0.66x | 0.67x | 0.73x | 0.72x | 0.78x |
| @lp-labs/polyline-codec@0.1.0 | 0.27x | 0.21x | 0.22x | 0.24x | 0.22x | 0.30x |
| polyline-encoded@0.0.9 | 0.09x | 0.07x | 0.07x | 0.08x | 0.09x | 0.12x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.61M | **1.08M** | **100k** | **13.3k** | **1.53k** | **425k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.48M | 833k | 76.2k | 9.09k | 844 | 353k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.71M** | 656k | 64.5k | 6.90k | 631 | 319k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **11.1M** | **2.86M** | **235k** | **25.0k** | **1.90k** | **851k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 5.97M | 1.60M | 190k | 15.4k | 1.22k | 552k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.72M | 645k | 54.8k | 4.65k | 407 | 194k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **702k** |
| **@duoquote/polytini@0.1.12 (wasm)** | 570k |
| **@duoquote/polytini@0.1.12** | 563k |
| **@duoquote/polytini@0.1.12 (web entry)** | 563k |
| **@duoquote/polytini@0.1.12 (lite)** | 559k |
| @placemarkio/polyline@2.0.3 | 549k |
| @googlemaps/polyline-codec@1.0.28 | 548k |
| @mapbox/polyline@1.2.1 | 532k |
| google-polyline@2.0.0 | 483k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 442k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 425k |
| @pirxpilot/google-polyline@4.0.1 | 394k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 353k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 319k |
| polyline-encoded@0.0.9 | 148k |
| @lp-labs/polyline-codec@0.1.0 | 48.3k |
| decode-google-map-polyline@1.0.1 | 28.3k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **851k** |
| **@duoquote/polytini@0.1.12 (wasm)** | 733k |
| **@duoquote/polytini@0.1.12 (web entry)** | 585k |
| **@duoquote/polytini@0.1.12 (lite)** | 557k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 552k |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 505k |
| **@duoquote/polytini@0.1.12** | 499k |
| @pirxpilot/google-polyline@4.0.1 | 264k |
| google-polyline@2.0.0 | 245k |
| @placemarkio/polyline@2.0.3 | 214k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 194k |
| @mapbox/polyline@1.2.1 | 187k |
| @googlemaps/polyline-codec@1.0.28 | 146k |
| @lp-labs/polyline-codec@0.1.0 | 55.4k |
| polyline-encoded@0.0.9 | 22.8k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 103 | **143** | **138** | **125** | **112** | 80.2 |
| **@duoquote/polytini@0.1.12 (lite)** | 108 | 138 | 129 | 118 | 108 | 81.7 |
| @placemarkio/polyline@2.0.3 | 121 | 133 | 118 | 114 | 104 | 80.4 |
| **@duoquote/polytini@0.1.12 (wasm)** | 108 | 133 | 125 | 111 | 102 | **83.4** |
| **@duoquote/polytini@0.1.12** | 105 | 133 | 125 | 111 | 103 | 82.4 |
| **@duoquote/polytini@0.1.12 (web entry)** | 105 | 133 | 125 | 111 | 102 | 82.4 |
| @mapbox/polyline@1.2.1 | **121** | 129 | 111 | 108 | 99.5 | 77.8 |
| google-polyline@2.0.0 | 97.6 | 121 | 103 | 103 | 92.2 | 70.7 |
| @pirxpilot/google-polyline@4.0.1 | 75.5 | 83.3 | 76.9 | 74.1 | 70.2 | 57.6 |
| polyline-encoded@0.0.9 | 24.3 | 26.5 | 27.2 | 27.0 | 11.1 | 21.7 |
| @lp-labs/polyline-codec@0.1.0 | 8.47 | 9.88 | 9.20 | 7.81 | 6.63 | 7.07 |
| decode-google-map-polyline@1.0.1 | 2.63 | 4.45 | 4.62 | 4.58 | 3.02 | 4.14 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **108** | **211** | **182** | **182** | **164** | **107** |
| **@duoquote/polytini@0.1.12** | 58.0 | 148 | 167 | 148 | 119 | 73.0 |
| **@duoquote/polytini@0.1.12 (web entry)** | 58.0 | 90.9 | 95.2 | 95.2 | 95.2 | 85.6 |
| **@duoquote/polytini@0.1.12 (lite)** | 61.5 | 88.9 | 90.9 | 93.0 | 90.7 | 81.5 |
| @pirxpilot/google-polyline@4.0.1 | 51.9 | 65.6 | 69.0 | 58.8 | 60.4 | 38.7 |
| google-polyline@2.0.0 | 54.1 | 71.4 | 70.2 | 54.8 | 54.3 | 35.9 |
| @placemarkio/polyline@2.0.3 | 42.6 | 61.5 | 55.6 | 47.1 | 45.1 | 31.3 |
| @mapbox/polyline@1.2.1 | 38.1 | 54.8 | 48.2 | 41.2 | 38.8 | 27.4 |
| @googlemaps/polyline-codec@1.0.28 | 27.4 | 36.4 | 32.3 | 30.2 | 28.1 | 21.4 |
| @lp-labs/polyline-codec@0.1.0 | 10.2 | 11.6 | 10.8 | 9.98 | 8.35 | 8.11 |
| polyline-encoded@0.0.9 | 3.61 | 3.65 | 3.58 | 3.48 | 3.40 | 3.34 |
