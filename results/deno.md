## Deno v2.5.4, precision 5

- Runtime: Deno v2.5.4 (V8 14.0.365.5-rusty)
- CPU: AMD Ryzen 7 5800X 8-Core Processor, 16 threads, 64 GiB RAM
- OS: Windows_NT 10.0.26300 x64
- Date: 2026-11-29
- `@duoquote/polytini` resolved to `src/deno.js`

Calls per second: whole encode() or decode() calls, one line each, so higher is better. Each cell is the median of 5 rounds, and each round is the median sample of a 120 ms tinybench run in a fresh process. Rows are fastest first (geometric mean over the columns, relative to each column's fastest), and the fastest in each column is in bold. The relative tables divide by @mapbox/polyline. The typed-array tables use flat arrays instead of [lat, lng] arrays, and the batch tables decode all 1000 real-world lines in one call, so they aren't comparable with the main tables. Million points per second is at the end.

Spread between the fastest and slowest round of a cell: median 4%, worst 53%.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.89M | 1.11M | **127k** | **11.8k** | 841 | **487k** |
| @googlemaps/polyline-codec@1.0.28 | 8.25M | **1.20M** | 116k | 10.6k | **848** | 381k |
| **@duoquote/polytini@0.1.12 (lite)** | 9.13M | 1.17M | 108k | 9.73k | 829 | 402k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.52M | 1.04M | 100.0k | 9.22k | 794 | 394k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.31M | 1.03M | 97.2k | 9.07k | 800 | 396k |
| @mapbox/polyline@1.2.1 | **9.84M** | 972k | 86.3k | 8.69k | 651 | 368k |
| @placemarkio/polyline@2.0.3 | 9.83M | 999k | 83.6k | 8.82k | 651 | 355k |
| google-polyline@2.0.0 | 8.64M | 919k | 78.6k | 7.79k | 606 | 333k |
| @pirxpilot/google-polyline@4.0.1 | 6.24M | 684k | 61.9k | 6.21k | 499 | 276k |
| polyline-encoded@0.0.9 | 2.27M | 256k | 23.1k | 2.11k | 182 | 123k |
| @lp-labs/polyline-codec@0.1.0 | 645k | 73.1k | 6.85k | 619 | 46.7 | 36.0k |
| decode-google-map-polyline@1.0.1 | 186k | 30.2k | 3.11k | 312 | 20.8 | 19.7k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **11.9M** | **2.28M** | **179k** | **18.5k** | **1.70k** | **739k** |
| **@duoquote/polytini@0.1.12** | 5.23M | 1.51M | 171k | 15.4k | 1.26k | 517k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.73M | 827k | 86.6k | 8.78k | 843 | 514k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.19M | 805k | 86.0k | 8.55k | 834 | 522k |
| @pirxpilot/google-polyline@4.0.1 | 4.99M | 603k | 61.9k | 5.31k | 569 | 253k |
| google-polyline@2.0.0 | 5.02M | 664k | 63.9k | 4.92k | 509 | 242k |
| @placemarkio/polyline@2.0.3 | 4.00M | 580k | 53.5k | 4.62k | 428 | 205k |
| @mapbox/polyline@1.2.1 | 3.56M | 499k | 46.2k | 3.94k | 372 | 185k |
| @googlemaps/polyline-codec@1.0.28 | 1.74M | 230k | 20.2k | 1.39k | 127 | 92.5k |
| @lp-labs/polyline-codec@0.1.0 | 745k | 85.7k | 7.91k | 737 | 55.1 | 42.0k |
| polyline-encoded@0.0.9 | 250k | 25.5k | 2.48k | 245 | 23.4 | 16.2k |

| decode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 0.90x | 1.14x | **1.47x** | **1.35x** | 1.29x | **1.33x** |
| @googlemaps/polyline-codec@1.0.28 | 0.84x | **1.23x** | 1.34x | 1.22x | **1.30x** | 1.04x |
| **@duoquote/polytini@0.1.12 (lite)** | 0.93x | 1.20x | 1.25x | 1.12x | 1.27x | 1.09x |
| **@duoquote/polytini@0.1.12 (web entry)** | 0.87x | 1.07x | 1.16x | 1.06x | 1.22x | 1.07x |
| **@duoquote/polytini@0.1.12 (wasm)** | 0.84x | 1.06x | 1.13x | 1.04x | 1.23x | 1.08x |
| @mapbox/polyline@1.2.1 | **1.00x** | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @placemarkio/polyline@2.0.3 | 1.00x | 1.03x | 0.97x | 1.01x | 1.00x | 0.97x |
| google-polyline@2.0.0 | 0.88x | 0.94x | 0.91x | 0.90x | 0.93x | 0.91x |
| @pirxpilot/google-polyline@4.0.1 | 0.63x | 0.70x | 0.72x | 0.71x | 0.77x | 0.75x |
| polyline-encoded@0.0.9 | 0.23x | 0.26x | 0.27x | 0.24x | 0.28x | 0.34x |
| @lp-labs/polyline-codec@0.1.0 | 0.07x | 0.08x | 0.08x | 0.07x | 0.07x | 0.10x |
| decode-google-map-polyline@1.0.1 | 0.02x | 0.03x | 0.04x | 0.04x | 0.03x | 0.05x |

| encode, vs @mapbox/polyline = 1.00x | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **3.33x** | **4.57x** | **3.88x** | **4.70x** | **4.57x** | **4.00x** |
| **@duoquote/polytini@0.1.12** | 1.47x | 3.03x | 3.70x | 3.91x | 3.40x | 2.80x |
| **@duoquote/polytini@0.1.12 (lite)** | 1.61x | 1.66x | 1.88x | 2.23x | 2.27x | 2.78x |
| **@duoquote/polytini@0.1.12 (web entry)** | 1.46x | 1.61x | 1.86x | 2.17x | 2.24x | 2.82x |
| @pirxpilot/google-polyline@4.0.1 | 1.40x | 1.21x | 1.34x | 1.35x | 1.53x | 1.37x |
| google-polyline@2.0.0 | 1.41x | 1.33x | 1.38x | 1.25x | 1.37x | 1.31x |
| @placemarkio/polyline@2.0.3 | 1.12x | 1.16x | 1.16x | 1.17x | 1.15x | 1.11x |
| @mapbox/polyline@1.2.1 | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x | 1.00x |
| @googlemaps/polyline-codec@1.0.28 | 0.49x | 0.46x | 0.44x | 0.35x | 0.34x | 0.50x |
| @lp-labs/polyline-codec@0.1.0 | 0.21x | 0.17x | 0.17x | 0.19x | 0.15x | 0.23x |
| polyline-encoded@0.0.9 | 0.07x | 0.05x | 0.05x | 0.06x | 0.06x | 0.09x |

| decode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 2.35M | **978k** | **100k** | **11.4k** | **1.41k** | **419k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 2.17M | 770k | 87.0k | 10.1k | 1.18k | 367k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | **4.22M** | 631k | 61.5k | 5.03k | 450 | 256k |

| encode, typed arrays, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **11.6M** | **3.03M** | **229k** | **24.0k** | **1.94k** | **900k** |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 5.38M | 1.68M | 200k | 17.2k | 1.35k | 571k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 3.22M | 564k | 50.5k | 3.79k | 374 | 184k |

| decode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | **672k** |
| **@duoquote/polytini@0.1.12** | 487k |
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | 419k |
| **@duoquote/polytini@0.1.12 (lite)** | 402k |
| **@duoquote/polytini@0.1.12 (wasm)** | 396k |
| **@duoquote/polytini@0.1.12 (web entry)** | 394k |
| @googlemaps/polyline-codec@1.0.28 | 381k |
| @mapbox/polyline@1.2.1 | 368k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 367k |
| @placemarkio/polyline@2.0.3 | 355k |
| google-polyline@2.0.0 | 333k |
| **@duoquote/polytini@0.1.12 (deck.gl binaryPaths)** | 278k |
| @pirxpilot/google-polyline@4.0.1 | 276k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 256k |
| polyline-encoded@0.0.9 | 123k |
| @lp-labs/polyline-codec@0.1.0 | 36.0k |
| decode-google-map-polyline@1.0.1 | 19.7k |

| encode, real-world lines/s | 1000 lines, each or in one call |
|---|--:|
| **@duoquote/polytini@0.1.12 (wasm, Float64Array)** | **900k** |
| **@duoquote/polytini@0.1.12 (wasm)** | 739k |
| **@duoquote/polytini@0.1.12 (Float64Array)** | 571k |
| **@duoquote/polytini@0.1.12 (web entry)** | 522k |
| **@duoquote/polytini@0.1.12** | 517k |
| **@duoquote/polytini@0.1.12 (lite)** | 514k |
| **@duoquote/polytini@0.1.12 (wasm decodeMany/encodeMany)** | 502k |
| @pirxpilot/google-polyline@4.0.1 | 253k |
| google-polyline@2.0.0 | 242k |
| @placemarkio/polyline@2.0.3 | 205k |
| @mapbox/polyline@1.2.1 | 185k |
| ol@10.11.0 (encodeDeltas/decodeDeltas) | 184k |
| @googlemaps/polyline-codec@1.0.28 | 92.5k |
| @lp-labs/polyline-codec@0.1.0 | 42.0k |
| polyline-encoded@0.0.9 | 16.2k |

| decode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 88.9 | 111 | **127** | **118** | 84.1 | **71.3** |
| @googlemaps/polyline-codec@1.0.28 | 82.5 | **120** | 116 | 106 | **84.8** | 55.7 |
| **@duoquote/polytini@0.1.12 (lite)** | 91.3 | 117 | 108 | 97.3 | 82.9 | 58.9 |
| **@duoquote/polytini@0.1.12 (web entry)** | 85.2 | 104 | 100.0 | 92.2 | 79.4 | 57.6 |
| **@duoquote/polytini@0.1.12 (wasm)** | 83.1 | 103 | 97.2 | 90.7 | 80.0 | 57.9 |
| @mapbox/polyline@1.2.1 | **98.4** | 97.2 | 86.3 | 86.9 | 65.1 | 53.8 |
| @placemarkio/polyline@2.0.3 | 98.3 | 99.9 | 83.6 | 88.2 | 65.1 | 52.0 |
| google-polyline@2.0.0 | 86.4 | 91.9 | 78.6 | 77.9 | 60.6 | 48.7 |
| @pirxpilot/google-polyline@4.0.1 | 62.4 | 68.4 | 61.9 | 62.1 | 49.9 | 40.4 |
| polyline-encoded@0.0.9 | 22.7 | 25.6 | 23.1 | 21.1 | 18.2 | 18.0 |
| @lp-labs/polyline-codec@0.1.0 | 6.45 | 7.31 | 6.85 | 6.19 | 4.67 | 5.27 |
| decode-google-map-polyline@1.0.1 | 1.86 | 3.02 | 3.11 | 3.12 | 2.08 | 2.89 |

| encode, million points/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **119** | **228** | **179** | **185** | **170** | **108** |
| **@duoquote/polytini@0.1.12** | 52.3 | 151 | 171 | 154 | 126 | 75.7 |
| **@duoquote/polytini@0.1.12 (lite)** | 57.3 | 82.7 | 86.6 | 87.8 | 84.3 | 75.1 |
| **@duoquote/polytini@0.1.12 (web entry)** | 51.9 | 80.5 | 86.0 | 85.5 | 83.4 | 76.3 |
| @pirxpilot/google-polyline@4.0.1 | 49.9 | 60.3 | 61.9 | 53.1 | 56.9 | 37.0 |
| google-polyline@2.0.0 | 50.2 | 66.4 | 63.9 | 49.2 | 50.9 | 35.4 |
| @placemarkio/polyline@2.0.3 | 40.0 | 58.0 | 53.5 | 46.2 | 42.8 | 30.0 |
| @mapbox/polyline@1.2.1 | 35.6 | 49.9 | 46.2 | 39.4 | 37.2 | 27.0 |
| @googlemaps/polyline-codec@1.0.28 | 17.4 | 23.0 | 20.2 | 13.9 | 12.7 | 13.5 |
| @lp-labs/polyline-codec@0.1.0 | 7.45 | 8.57 | 7.91 | 7.37 | 5.51 | 6.14 |
| polyline-encoded@0.0.9 | 2.50 | 2.55 | 2.48 | 2.45 | 2.34 | 2.37 |
