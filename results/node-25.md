## Node v25.2.1, precision 5

- Runtime: Node v25.2.1 (V8 14.1.146.11-node.14)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-28
- `@duoquote/polytini` resolved to `src/node.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 48%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 8.27M | **1.25M** | **119k** | **10.8k** | **860** | 397k |
| **@duoquote/polytini@0.1.10** | 8.38M | 1.11M | 112k | 10.6k | 800 | **466k** |
| **@duoquote/polytini@0.1.10 (lite)** | 9.11M | 1.14M | 107k | 9.85k | 818 | 415k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.92M | 1.06M | 100.0k | 9.18k | 804 | 399k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.85M | 1.06M | 99.8k | 8.91k | 803 | 403k |
| @placemarkio/polyline@2.0.3 | **10.1M** | 997k | 88.1k | 8.94k | 659 | 369k |
| @mapbox/polyline@1.2.1 | 9.92M | 982k | 87.3k | 8.85k | 658 | 373k |
| google-polyline@2.0.0 | 8.47M | 940k | 80.3k | 7.89k | 620 | 343k |
| @pirxpilot/google-polyline@4.0.1 | 6.27M | 694k | 62.6k | 6.25k | 501 | 289k |
| polyline-encoded@0.0.9 | 2.28M | 251k | 23.7k | 2.18k | 177 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 672k | 76.9k | 7.12k | 643 | 47.3 | 37.2k |
| decode-google-map-polyline@1.0.1 | 201k | 32.1k | 3.30k | 329 | 21.5 | 20.7k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 7.66M | 1.45M | 143k | **13.4k** | **1.17k** | 515k |
| **@duoquote/polytini@0.1.10 (wasm)** | **9.11M** | **1.46M** | **155k** | 10.6k | 1.06k | 434k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.85M | 825k | 86.5k | 8.75k | 857 | **524k** |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.09M | 761k | 80.6k | 8.04k | 788 | 489k |
| @pirxpilot/google-polyline@4.0.1 | 5.18M | 651k | 69.3k | 5.58k | 563 | 253k |
| google-polyline@2.0.0 | 5.20M | 684k | 65.2k | 5.15k | 513 | 251k |
| @placemarkio/polyline@2.0.3 | 4.10M | 573k | 54.9k | 4.69k | 429 | 213k |
| @mapbox/polyline@1.2.1 | 3.54M | 517k | 47.1k | 4.02k | 376 | 188k |
| @googlemaps/polyline-codec@1.0.28 | 1.70M | 233k | 19.8k | 1.63k | 144 | 94.5k |
| @lp-labs/polyline-codec@0.1.0 | 761k | 86.8k | 8.16k | 730 | 56.2 | 42.1k |
| polyline-encoded@0.0.9 | 257k | 26.5k | 2.60k | 253 | 24.8 | 16.4k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 0.83x | **1.27x** | **1.36x** | **1.22x** | **1.31x** | 1.06x |
| **@duoquote/polytini@0.1.10** | 0.84x | 1.13x | 1.28x | 1.20x | 1.22x | **1.25x** |
| **@duoquote/polytini@0.1.10 (lite)** | 0.92x | 1.16x | 1.23x | 1.11x | 1.24x | 1.11x |
| **@duoquote/polytini@0.1.10 (wasm)** | 0.90x | 1.07x | 1.14x | 1.04x | 1.22x | 1.07x |
| **@duoquote/polytini@0.1.10 (web entry)** | 0.89x | 1.08x | 1.14x | 1.01x | 1.22x | 1.08x |
| @placemarkio/polyline@2.0.3 | **1.01x** | 1.02x | 1.01x | 1.01x | 1.00x | 0.99x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| google-polyline@2.0.0 | 0.85x | 0.96x | 0.92x | 0.89x | 0.94x | 0.92x |
| @pirxpilot/google-polyline@4.0.1 | 0.63x | 0.71x | 0.72x | 0.71x | 0.76x | 0.77x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.27x | 0.25x | 0.27x | 0.33x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.07x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.06x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 2.16x | 2.80x | 3.04x | **3.33x** | **3.10x** | 2.74x |
| **@duoquote/polytini@0.1.10 (wasm)** | **2.58x** | **2.82x** | **3.28x** | 2.65x | 2.83x | 2.31x |
| **@duoquote/polytini@0.1.10 (lite)** | 1.65x | 1.60x | 1.84x | 2.18x | 2.28x | **2.79x** |
| **@duoquote/polytini@0.1.10 (web entry)** | 1.44x | 1.47x | 1.71x | 2.00x | 2.10x | 2.60x |
| @pirxpilot/google-polyline@4.0.1 | 1.47x | 1.26x | 1.47x | 1.39x | 1.50x | 1.35x |
| google-polyline@2.0.0 | 1.47x | 1.32x | 1.38x | 1.28x | 1.37x | 1.33x |
| @placemarkio/polyline@2.0.3 | 1.16x | 1.11x | 1.16x | 1.17x | 1.14x | 1.13x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.48x | 0.45x | 0.42x | 0.41x | 0.38x | 0.50x |
| @lp-labs/polyline-codec@0.1.0 | 0.22x | 0.17x | 0.17x | 0.18x | 0.15x | 0.22x |
| polyline-encoded@0.0.9 | 0.07x | 0.05x | 0.06x | 0.06x | 0.07x | 0.09x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 2.24M | **875k** | **93.9k** | **10.4k** | **1.23k** | **399k** |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 1.98M | 784k | 85.5k | 9.30k | 1.04k | 353k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.17M** | 640k | 62.6k | 5.07k | 459 | 259k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | **9.15M** | **1.82M** | **192k** | 12.3k | **1.19k** | 494k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 8.02M | 1.40M | 144k | **13.1k** | 1.14k | **562k** |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.35M | 588k | 52.0k | 4.01k | 381 | 193k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | **525k** |
| **@duoquote/polytini@0.1.10** | 466k |
| **@duoquote/polytini@0.1.10 (lite)** | 415k |
| **@duoquote/polytini@0.1.10 (web entry)** | 403k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 399k |
| **@duoquote/polytini@0.1.10 (wasm)** | 399k |
| @googlemaps/polyline-codec@1.0.28 | 397k |
| @mapbox/polyline@1.2.1 | 373k |
| @placemarkio/polyline@2.0.3 | 369k |
| **@duoquote/polytini@0.1.10 (Float64Array)** | 353k |
| google-polyline@2.0.0 | 343k |
| @pirxpilot/google-polyline@4.0.1 | 289k |
| **@duoquote/polytini@0.1.10 (deck.gl binaryPaths)** | 286k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 259k |
| polyline-encoded@0.0.9 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 37.2k |
| decode-google-map-polyline@1.0.1 | 20.7k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.10 (Float64Array)** | **562k** |
| **@duoquote/polytini@0.1.10 (lite)** | 524k |
| **@duoquote/polytini@0.1.10** | 515k |
| **@duoquote/polytini@0.1.10 (wasm, Float64Array)** | 494k |
| **@duoquote/polytini@0.1.10 (web entry)** | 489k |
| **@duoquote/polytini@0.1.10 (wasm)** | 434k |
| **@duoquote/polytini@0.1.10 (wasm decodeMany/encodeMany)** | 400k |
| @pirxpilot/google-polyline@4.0.1 | 253k |
| google-polyline@2.0.0 | 251k |
| @placemarkio/polyline@2.0.3 | 213k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 193k |
| @mapbox/polyline@1.2.1 | 188k |
| @googlemaps/polyline-codec@1.0.28 | 94.5k |
| @lp-labs/polyline-codec@0.1.0 | 42.1k |
| polyline-encoded@0.0.9 | 16.4k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| @googlemaps/polyline-codec@1.0.28 | 82.7 | **125** | **119** | **108** | **86.0** | 58.1 |
| **@duoquote/polytini@0.1.10** | 83.8 | 111 | 112 | 106 | 80.0 | **68.3** |
| **@duoquote/polytini@0.1.10 (lite)** | 91.1 | 114 | 107 | 98.5 | 81.8 | 60.7 |
| **@duoquote/polytini@0.1.10 (wasm)** | 89.2 | 106 | 100.0 | 91.8 | 80.4 | 58.4 |
| **@duoquote/polytini@0.1.10 (web entry)** | 88.5 | 106 | 99.8 | 89.1 | 80.3 | 58.9 |
| @placemarkio/polyline@2.0.3 | **101** | 99.7 | 88.1 | 89.4 | 65.9 | 54.1 |
| @mapbox/polyline@1.2.1 | 99.2 | 98.2 | 87.3 | 88.5 | 65.8 | 54.6 |
| google-polyline@2.0.0 | 84.7 | 94.0 | 80.3 | 78.9 | 62.0 | 50.2 |
| @pirxpilot/google-polyline@4.0.1 | 62.7 | 69.4 | 62.6 | 62.5 | 50.1 | 42.3 |
| polyline-encoded@0.0.9 | 22.8 | 25.1 | 23.7 | 21.8 | 17.7 | 18.1 |
| @lp-labs/polyline-codec@0.1.0 | 6.72 | 7.69 | 7.12 | 6.43 | 4.73 | 5.45 |
| decode-google-map-polyline@1.0.1 | 2.01 | 3.21 | 3.30 | 3.29 | 2.15 | 3.02 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 76.6 | 145 | 143 | **134** | **117** | 75.3 |
| **@duoquote/polytini@0.1.10 (wasm)** | **91.1** | **146** | **155** | 106 | 106 | 63.5 |
| **@duoquote/polytini@0.1.10 (lite)** | 58.5 | 82.5 | 86.5 | 87.5 | 85.7 | **76.6** |
| **@duoquote/polytini@0.1.10 (web entry)** | 50.9 | 76.1 | 80.6 | 80.4 | 78.8 | 71.5 |
| @pirxpilot/google-polyline@4.0.1 | 51.8 | 65.1 | 69.3 | 55.8 | 56.3 | 37.1 |
| google-polyline@2.0.0 | 52.0 | 68.4 | 65.2 | 51.5 | 51.3 | 36.7 |
| @placemarkio/polyline@2.0.3 | 41.0 | 57.3 | 54.9 | 46.9 | 42.9 | 31.1 |
| @mapbox/polyline@1.2.1 | 35.4 | 51.7 | 47.1 | 40.2 | 37.6 | 27.5 |
| @googlemaps/polyline-codec@1.0.28 | 17.0 | 23.3 | 19.8 | 16.3 | 14.4 | 13.8 |
| @lp-labs/polyline-codec@0.1.0 | 7.61 | 8.68 | 8.16 | 7.30 | 5.62 | 6.16 |
| polyline-encoded@0.0.9 | 2.57 | 2.65 | 2.60 | 2.53 | 2.48 | 2.40 |
