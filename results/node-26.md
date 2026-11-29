## Node v26.13.1, precision 5

- Runtime: Node v26.13.1 (V8 14.6.202.34-node.40)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 49%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.30M | **1.31M** | **132k** | **12.3k** | **909** | **540k** |
| @googlemaps/polyline-codec@1.0.28 | 8.93M | 1.26M | 119k | 10.6k | 844 | 390k |
| **@duoquote/polytini@0.1.12 (lite)** | 8.98M | 1.16M | 106k | 9.74k | 807 | 408k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.57M | 1.07M | 100k | 9.07k | 802 | 386k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.37M | 1.06M | 98.8k | 8.90k | 786 | 393k |
| @placemarkio/polyline@2.0.3 | **10.0M** | 1.02M | 87.3k | 8.64k | 708 | 363k |
| @mapbox/polyline@1.2.1 | 9.74M | 986k | 85.5k | 8.62k | 712 | 360k |
| google-polyline@2.0.0 | 8.29M | 955k | 80.6k | 8.15k | 668 | 338k |
| @pirxpilot/google-polyline@4.0.1 | 6.27M | 694k | 62.2k | 6.21k | 546 | 285k |
| polyline-encoded@0.0.9 | 2.21M | 252k | 23.1k | 2.41k | 110 | 120k |
| @lp-labs/polyline-codec@0.1.0 | 654k | 75.2k | 7.02k | 635 | 39.9 | 36.2k |
| decode-google-map-polyline@1.0.1 | 243k | 38.2k | 3.88k | 381 | 22.4 | 23.7k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **11.4M** | 1.78M | **197k** | **19.6k** | **1.91k** | **974k** |
| **@duoquote/polytini@0.1.12** | 8.77M | **1.80M** | 173k | 15.8k | 1.34k | 547k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.89M | 848k | 87.6k | 8.81k | 871 | 524k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.30M | 839k | 88.5k | 8.77k | 848 | 515k |
| @pirxpilot/google-polyline@4.0.1 | 5.14M | 640k | 70.2k | 5.22k | 559 | 254k |
| google-polyline@2.0.0 | 5.14M | 681k | 64.7k | 5.10k | 510 | 242k |
| @placemarkio/polyline@2.0.3 | 4.10M | 568k | 53.9k | 4.49k | 428 | 203k |
| @mapbox/polyline@1.2.1 | 3.70M | 537k | 47.8k | 4.03k | 368 | 183k |
| @googlemaps/polyline-codec@1.0.28 | 1.91M | 251k | 22.0k | 1.93k | 169 | 101k |
| @lp-labs/polyline-codec@0.1.0 | 793k | 91.7k | 8.52k | 744 | 59.7 | 43.8k |
| polyline-encoded@0.0.9 | 301k | 31.2k | 3.06k | 299 | 28.2 | 19.4k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 0.85x | **1.33x** | **1.54x** | **1.42x** | **1.28x** | **1.50x** |
| @googlemaps/polyline-codec@1.0.28 | 0.92x | 1.27x | 1.39x | 1.23x | 1.18x | 1.08x |
| **@duoquote/polytini@0.1.12 (lite)** | 0.92x | 1.18x | 1.24x | 1.13x | 1.13x | 1.13x |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.88x | 1.09x | 1.17x | 1.05x | 1.13x | 1.07x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.86x | 1.08x | 1.16x | 1.03x | 1.10x | 1.09x |
| @placemarkio/polyline@2.0.3 | **1.03x** | 1.03x | 1.02x | 1.00x | 0.99x | 1.01x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.85x | 0.97x | 0.94x | 0.95x | 0.94x | 0.94x |
| @pirxpilot/google-polyline@4.0.1 | 0.64x | 0.70x | 0.73x | 0.72x | 0.77x | 0.79x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.27x | 0.28x | 0.15x | 0.33x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.06x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.04x | 0.05x | 0.04x | 0.03x | 0.07x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **3.07x** | 3.32x | **4.12x** | **4.86x** | **5.20x** | **5.32x** |
| **@duoquote/polytini@0.1.12** | 2.37x | **3.35x** | 3.62x | 3.92x | 3.64x | 2.99x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.59x | 1.58x | 1.83x | 2.18x | 2.37x | 2.86x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.43x | 1.56x | 1.85x | 2.17x | 2.30x | 2.81x |
| @pirxpilot/google-polyline@4.0.1 | 1.39x | 1.19x | 1.47x | 1.29x | 1.52x | 1.38x |
| google-polyline@2.0.0 | 1.39x | 1.27x | 1.35x | 1.26x | 1.38x | 1.32x |
| @placemarkio/polyline@2.0.3 | 1.11x | 1.06x | 1.13x | 1.11x | 1.16x | 1.11x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.52x | 0.47x | 0.46x | 0.48x | 0.46x | 0.55x |
| @lp-labs/polyline-codec@0.1.0 | 0.21x | 0.17x | 0.18x | 0.18x | 0.16x | 0.24x |
| polyline-encoded@0.0.9 | 0.08x | 0.06x | 0.06x | 0.07x | 0.08x | 0.11x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.66M | **987k** | **107k** | **12.0k** | **1.51k** | **440k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.47M | 880k | 95.1k | 10.4k | 1.22k | 390k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.18M** | 632k | 60.9k | 6.36k | 514 | 259k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **11.9M** | **2.32M** | **258k** | **26.5k** | **2.24k** | **1.34M** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 8.93M | 1.67M | 166k | 15.4k | 1.37k | 610k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.35M | 584k | 51.3k | 4.26k | 391 | 189k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **781k** |
| **@duoquote/polytini@0.1.12** | 540k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 440k |
| **@duoquote/polytini@0.1.12 (lite)** | 408k |
| **@duoquote/polytini@0.1.12 (wasm)** | 393k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 390k |
| @googlemaps/polyline-codec@1.0.28 | 390k |
| **@duoquote/polytini@0.1.12 (web entry)** | 386k |
| @placemarkio/polyline@2.0.3 | 363k |
| @mapbox/polyline@1.2.1 | 360k |
| google-polyline@2.0.0 | 338k |
| @pirxpilot/google-polyline@4.0.1 | 285k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 285k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 259k |
| polyline-encoded@0.0.9 | 120k |
| @lp-labs/polyline-codec@0.1.0 | 36.2k |
| decode-google-map-polyline@1.0.1 | 23.7k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **1.34M** |
| **@duoquote/polytini@0.1.12 (wasm)** | 974k |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 966k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 610k |
| **@duoquote/polytini@0.1.12** | 547k |
| **@duoquote/polytini@0.1.12 (lite)** | 524k |
| **@duoquote/polytini@0.1.12 (web entry)** | 515k |
| @pirxpilot/google-polyline@4.0.1 | 254k |
| google-polyline@2.0.0 | 242k |
| @placemarkio/polyline@2.0.3 | 203k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 189k |
| @mapbox/polyline@1.2.1 | 183k |
| @googlemaps/polyline-codec@1.0.28 | 101k |
| @lp-labs/polyline-codec@0.1.0 | 43.8k |
| polyline-encoded@0.0.9 | 19.4k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 83.0 | **131** | **132** | **123** | **90.9** | **79.0** |
| @googlemaps/polyline-codec@1.0.28 | 89.3 | 126 | 119 | 106 | 84.4 | 57.1 |
| **@duoquote/polytini@0.1.12 (lite)** | 89.8 | 116 | 106 | 97.4 | 80.7 | 59.7 |
| **@duoquote/polytini@0.1.12 (web entry)** | 85.7 | 107 | 100 | 90.7 | 80.2 | 56.5 |
| **@duoquote/polytini@0.1.12 (wasm)** | 83.7 | 106 | 98.8 | 89.0 | 78.6 | 57.5 |
| @placemarkio/polyline@2.0.3 | **100** | 102 | 87.3 | 86.4 | 70.8 | 53.2 |
| @mapbox/polyline@1.2.1 | 97.4 | 98.6 | 85.5 | 86.2 | 71.2 | 52.7 |
| google-polyline@2.0.0 | 82.9 | 95.5 | 80.6 | 81.5 | 66.8 | 49.4 |
| @pirxpilot/google-polyline@4.0.1 | 62.7 | 69.4 | 62.2 | 62.1 | 54.6 | 41.7 |
| polyline-encoded@0.0.9 | 22.1 | 25.2 | 23.1 | 24.1 | 11.0 | 17.6 |
| @lp-labs/polyline-codec@0.1.0 | 6.54 | 7.52 | 7.02 | 6.35 | 3.99 | 5.30 |
| decode-google-map-polyline@1.0.1 | 2.43 | 3.82 | 3.88 | 3.81 | 2.24 | 3.47 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **114** | 178 | **197** | **196** | **191** | **143** |
| **@duoquote/polytini@0.1.12** | 87.7 | **180** | 173 | 158 | 134 | 80.1 |
| **@duoquote/polytini@0.1.12 (lite)** | 58.9 | 84.8 | 87.6 | 88.1 | 87.1 | 76.6 |
| **@duoquote/polytini@0.1.12 (web entry)** | 53.0 | 83.9 | 88.5 | 87.7 | 84.8 | 75.3 |
| @pirxpilot/google-polyline@4.0.1 | 51.4 | 64.0 | 70.2 | 52.2 | 55.9 | 37.1 |
| google-polyline@2.0.0 | 51.4 | 68.1 | 64.7 | 51.0 | 51.0 | 35.4 |
| @placemarkio/polyline@2.0.3 | 41.0 | 56.8 | 53.9 | 44.9 | 42.8 | 29.8 |
| @mapbox/polyline@1.2.1 | 37.0 | 53.7 | 47.8 | 40.3 | 36.8 | 26.8 |
| @googlemaps/polyline-codec@1.0.28 | 19.1 | 25.1 | 22.0 | 19.3 | 16.9 | 14.8 |
| @lp-labs/polyline-codec@0.1.0 | 7.93 | 9.17 | 8.52 | 7.44 | 5.97 | 6.41 |
| polyline-encoded@0.0.9 | 3.01 | 3.12 | 3.06 | 2.99 | 2.82 | 2.84 |
