## Chrome 158.0.8127.37 (headless), precision 5

- Browser: Chrome 158.0.8127.37 (headless), through playwright-core with the installed Chrome
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/browser.js` (esbuild, browser conditions)
- google.maps.geometry.encoding: not included (needs GOOGLE_MAPS_API_KEY)

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh browser context. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 5%, worst 58%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 10.3M | **1.38M** | **138k** | **12.1k** | **1.12k** | 552k |
| **@duoquote/polytini@0.1.10 (lite)** | 11.1M | 1.33M | 125k | 11.8k | 1.08k | 559k |
| **@duoquote/polytini@0.1.10 (wasm)** | 10.8M | 1.33M | 125k | 11.1k | 1.04k | **581k** |
| @placemarkio/polyline@2.0.3 | 11.8M | 1.33M | 118k | 11.1k | 1.05k | 546k |
| **@duoquote/polytini@0.1.10** | 10.5M | 1.33M | 125k | 11.1k | 1.02k | 577k |
| @mapbox/polyline@1.2.1 | **12.1M** | 1.29M | 111k | 11.1k | 1.00k | 535k |
| **@duoquote/polytini@0.1.10 (web entry)** | 10.5M | 1.29M | 121k | 10.8k | 1.02k | 559k |
| google-polyline@2.0.0 | 9.76M | 1.18M | 103k | 10.3k | 930 | 501k |
| @pirxpilot/google-polyline@4.0.1 | 7.55M | 833k | 75.5k | 7.41k | 717 | 393k |
| polyline-encoded@0.0.9 | 2.42M | 286k | 24.9k | 2.70k | 106 | 150k |
| @lp-labs/polyline-codec@0.1.0 | 862k | 94.2k | 9.13k | 826 | 66.2 | 49.7k |
| decode-google-map-polyline@1.0.1 | 262k | 44.4k | 4.66k | 462 | 30.2 | 28.6k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 5.63M | **1.38M** | **160k** | **14.3k** | **1.14k** | 498k |
| **@duoquote/polytini@0.1.10 (wasm)** | **8.70M** | **1.38M** | 138k | 10.00k | 995 | 411k |
| **@duoquote/polytini@0.1.10 (lite)** | 6.15M | 870k | 90.9k | 9.30k | 913 | 559k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.63M | 870k | 90.9k | 9.09k | 909 | **571k** |
| google-polyline@2.0.0 | 5.41M | 714k | 70.2k | 5.56k | 559 | 260k |
| @pirxpilot/google-polyline@4.0.1 | 5.19M | 645k | 67.8k | 5.88k | 615 | 265k |
| @placemarkio/polyline@2.0.3 | 4.26M | 635k | 56.3k | 4.76k | 457 | 214k |
| @mapbox/polyline@1.2.1 | 3.74M | 556k | 48.2k | 4.17k | 387 | 192k |
| @googlemaps/polyline-codec@1.0.28 | 2.72M | 367k | 32.5k | 3.03k | 285 | 150k |
| @lp-labs/polyline-codec@0.1.0 | 1.02M | 119k | 11.1k | 998 | 81.4 | 55.1k |
| polyline-encoded@0.0.9 | 366k | 36.7k | 3.64k | 354 | 34.6 | 22.8k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 0.85x | **1.07x** | **1.24x** | **1.09x** | **1.12x** | 1.03x |
| **@duoquote/polytini@0.1.10 (lite)** | 0.92x | 1.03x | 1.12x | 1.06x | 1.08x | 1.04x |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.89x | 1.03x | 1.12x | 1.00x | 1.04x | **1.09x** |
| @placemarkio/polyline@2.0.3 | 0.97x | 1.03x | 1.06x | 1.00x | 1.05x | 1.02x |
| **@duoquote/polytini@0.1.10** | 0.87x | 1.03x | 1.12x | 1.00x | 1.02x | 1.08x |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.87x | 1.00x | 1.09x | 0.97x | 1.02x | 1.04x |
| google-polyline@2.0.0 | 0.80x | 0.91x | 0.92x | 0.92x | 0.93x | 0.94x |
| @pirxpilot/google-polyline@4.0.1 | 0.62x | 0.65x | 0.68x | 0.67x | 0.72x | 0.74x |
| polyline-encoded@0.0.9 | 0.20x | 0.22x | 0.22x | 0.24x | 0.11x | 0.28x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.07x | 0.08x | 0.07x | 0.07x | 0.09x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.05x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 1.51x | **2.48x** | **3.32x** | **3.43x** | **2.95x** | 2.59x |
| **@duoquote/polytini@0.1.10 (wasm)** | **2.33x** | **2.48x** | 2.86x | 2.40x | 2.57x | 2.14x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.65x | 1.57x | 1.89x | 2.23x | 2.36x | 2.91x |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.51x | 1.57x | 1.89x | 2.18x | 2.35x | **2.98x** |
| google-polyline@2.0.0 | 1.45x | 1.29x | 1.46x | 1.33x | 1.44x | 1.36x |
| @pirxpilot/google-polyline@4.0.1 | 1.39x | 1.16x | 1.41x | 1.41x | 1.59x | 1.38x |
| @placemarkio/polyline@2.0.3 | 1.14x | 1.14x | 1.17x | 1.14x | 1.18x | 1.12x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.73x | 0.66x | 0.67x | 0.73x | 0.74x | 0.78x |
| @lp-labs/polyline-codec@0.1.0 | 0.27x | 0.21x | 0.23x | 0.24x | 0.21x | 0.29x |
| polyline-encoded@0.0.9 | 0.10x | 0.07x | 0.08x | 0.08x | 0.09x | 0.12x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.27M | 667k | **88.9k** | **11.1k** | **1.23k** | **365k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.71M** | 645k | 64.5k | 6.78k | 559 | 309k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 2.27M | **678k** | 65.6k | 7.02k | 735 | 323k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | 5.88M | 1.48M | **182k** | **14.8k** | **1.20k** | **550k** |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **8.89M** | **1.74M** | 167k | 11.4k | 1.08k | 440k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.74M | 645k | 55.6k | 4.60k | 409 | 198k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **602k** |
| **@duoquote/polytini@0.1.10 (wasm)** | 581k |
| **@duoquote/polytini@0.1.10** | 577k |
| **@duoquote/polytini@0.1.10 (lite)** | 559k |
| **@duoquote/polytini@0.1.10 (web entry)** | 559k |
| @googlemaps/polyline-codec@1.0.28 | 552k |
| @placemarkio/polyline@2.0.3 | 546k |
| @mapbox/polyline@1.2.1 | 535k |
| google-polyline@2.0.0 | 501k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 445k |
| @pirxpilot/google-polyline@4.0.1 | 393k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 365k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 323k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 309k |
| polyline-encoded@0.0.9 | 150k |
| @lp-labs/polyline-codec@0.1.0 | 49.7k |
| decode-google-map-polyline@1.0.1 | 28.6k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (web entry)** | **571k** |
| **@duoquote/polytini@0.1.10 (lite)** | 559k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 550k |
| **@duoquote/polytini@0.1.10** | 498k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 440k |
| **@duoquote/polytini@0.1.10 (wasm)** | 411k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 377k |
| @pirxpilot/google-polyline@4.0.1 | 265k |
| google-polyline@2.0.0 | 260k |
| @placemarkio/polyline@2.0.3 | 214k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 198k |
| @mapbox/polyline@1.2.1 | 192k |
| @googlemaps/polyline-codec@1.0.28 | 150k |
| @lp-labs/polyline-codec@0.1.0 | 55.1k |
| polyline-encoded@0.0.9 | 22.8k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 103 | **138** | **138** | **121** | **112** | 80.8 |
| **@duoquote/polytini@0.1.10 (lite)** | 111 | 133 | 125 | 118 | 108 | 81.7 |
| **@duoquote/polytini@0.1.10 (wasm)** | 108 | 133 | 125 | 111 | 104 | **85.1** |
| @placemarkio/polyline@2.0.3 | 118 | 133 | 118 | 111 | 105 | 80.0 |
| **@duoquote/polytini@0.1.10** | 105 | 133 | 125 | 111 | 102 | 84.5 |
| @mapbox/polyline@1.2.1 | **121** | 129 | 111 | 111 | 100 | 78.3 |
| **@duoquote/polytini@0.1.10 (web entry)** | 105 | 129 | 121 | 108 | 102 | 81.7 |
| google-polyline@2.0.0 | 97.6 | 118 | 103 | 103 | 93.0 | 73.3 |
| @pirxpilot/google-polyline@4.0.1 | 75.5 | 83.3 | 75.5 | 74.1 | 71.7 | 57.6 |
| polyline-encoded@0.0.9 | 24.2 | 28.6 | 24.9 | 27.0 | 10.6 | 21.9 |
| @lp-labs/polyline-codec@0.1.0 | 8.62 | 9.42 | 9.13 | 8.26 | 6.62 | 7.27 |
| decode-google-map-polyline@1.0.1 | 2.62 | 4.44 | 4.66 | 4.62 | 3.02 | 4.19 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 56.3 | **138** | **160** | **143** | **114** | 72.8 |
| **@duoquote/polytini@0.1.10 (wasm)** | **87.0** | **138** | 138 | 100.0 | 99.5 | 60.1 |
| **@duoquote/polytini@0.1.10 (lite)** | 61.5 | 87.0 | 90.9 | 93.0 | 91.3 | 81.7 |
| **@duoquote/polytini@0.1.10 (web entry)** | 56.3 | 87.0 | 90.9 | 90.9 | 90.9 | **83.6** |
| google-polyline@2.0.0 | 54.1 | 71.4 | 70.2 | 55.6 | 55.9 | 38.1 |
| @pirxpilot/google-polyline@4.0.1 | 51.9 | 64.5 | 67.8 | 58.8 | 61.5 | 38.8 |
| @placemarkio/polyline@2.0.3 | 42.6 | 63.5 | 56.3 | 47.6 | 45.7 | 31.4 |
| @mapbox/polyline@1.2.1 | 37.4 | 55.6 | 48.2 | 41.7 | 38.7 | 28.1 |
| @googlemaps/polyline-codec@1.0.28 | 27.2 | 36.7 | 32.5 | 30.3 | 28.5 | 22.0 |
| @lp-labs/polyline-codec@0.1.0 | 10.2 | 11.9 | 11.1 | 9.98 | 8.14 | 8.06 |
| polyline-encoded@0.0.9 | 3.66 | 3.67 | 3.64 | 3.54 | 3.46 | 3.33 |
