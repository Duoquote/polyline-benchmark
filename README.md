# polyline-benchmark

<p align="center">
  <a href="https://github.com/Duoquote/polyline-benchmark/actions/workflows/ci.yml"><img alt="CI" src="https://img.shields.io/github/actions/workflow/status/Duoquote/polyline-benchmark/ci.yml?branch=main&style=flat&label=CI"></a>
  <a href="docs/methodology.md#whats-in-the-comparison"><img alt="libraries compared" src="https://raw.githubusercontent.com/Duoquote/polyline-benchmark/main/docs/badges/libraries.svg"></a>
  <a href="#results"><img alt="runtimes" src="https://raw.githubusercontent.com/Duoquote/polyline-benchmark/main/docs/badges/runtimes.svg"></a>
  <a href="results"><img alt="last benchmark run" src="https://raw.githubusercontent.com/Duoquote/polyline-benchmark/main/docs/badges/last-run.svg"></a>
  <a href="LICENSE"><img alt="license: MIT" src="https://img.shields.io/github/license/Duoquote/polyline-benchmark?style=flat"></a>
</p>

Speed and memory of the JavaScript libraries that encode and decode Google's [encoded polyline format](https://developers.google.com/maps/documentation/utilities/polylinealgorithm), the strings Google Maps, OSRM, Valhalla and GraphHopper return for route geometry. Every library passes the same correctness test before it's timed, then runs through the same harness on Bun, Node 22 to 26, Deno and Chrome. I started it in 2021 with five decoders; [polytini](https://github.com/Duoquote/polytini) is the codec I wrote while rebuilding it in 2026, so read its rows knowing that.

<!-- charts:top -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/overview-dark.svg">
  <img alt="Heatmap of polytini against the fastest other library: a row per runtime (Bun, Node 22 to 26, Deno, Chrome) and a column per case (decode and encode at 10 to 100,000 points and on the real-world lines). Each cell gives the ratio and names the fastest other library; hatched cells are within the noise." src="docs/charts/overview-light.svg">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/grouped-decode-dark.svg">
  <img alt="Decode speed relative to @mapbox/polyline: a panel per runtime, a group of bars per line length, one bar per library, on a log scale." src="docs/charts/grouped-decode-light.svg">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/grouped-encode-dark.svg">
  <img alt="Encode speed relative to @mapbox/polyline: a panel per runtime, a group of bars per line length, one bar per library, on a log scale." src="docs/charts/grouped-encode-light.svg">
</picture>
<!-- /charts:top -->

## Best at what

Across all 8 runtimes (geometric mean over runtimes and sizes):

<!-- best -->
| Situation | Best | Runner-up | Margin |
|---|---|---|--:|
| Decode short lines (10 and 100 points) | **@duoquote/polytini** | @placemarkio/polyline | 1.04x faster |
| Decode long lines (10,000 and 100,000 points) | **@duoquote/polytini** | @googlemaps/polyline-codec | 1.13x faster |
| Decode real-world lines (median 82 points) | **@duoquote/polytini** | @googlemaps/polyline-codec | 1.26x faster |
| Encode, any length | **@duoquote/polytini** | google-polyline | 2.18x faster |
| Decode to typed arrays | **@duoquote/polytini (wasm, Float64Array)** | @duoquote/polytini (Float64Array) | 1.03x faster, within the noise |
| Encode from typed arrays | **@duoquote/polytini (Float64Array)** | @duoquote/polytini (wasm, Float64Array) | 1.07x faster |
| Decode 1000 lines in one call | **@duoquote/polytini (wasm decodeMany/encodeMany)** | @duoquote/polytini (wasm, Float64Array) | 1.48x faster |
| Least memory per decode (10,000 points, [lat, lng] arrays) | **@duoquote/polytini (764.8 KB)** | @googlemaps/polyline-codec (766.2 KB) | 0.2% less |
| Smallest bundle, decode only (gzipped) | @placemarkio/polyline (230 B) | @googlemaps/polyline-codec (252 B) | 22 B smaller |
| Smallest bundle, decode and encode (gzipped) | @placemarkio/polyline (424 B) | google-polyline (464 B) | 40 B smaller |
| Strict validation (throws on bad input) | **@duoquote/polytini** | @lp-labs/polyline-codec | 17x faster |
| HERE Flexible Polyline (encode and decode) | **@duoquote/polytini (flexible)** | @here/flexpolyline | 25x faster |
<!-- /best -->

## Since the 0.1.4 run

The run before this one had polytini 0.1.4. This one has 0.1.10 ([changelog](https://github.com/Duoquote/polytini/blob/main/CHANGELOG.md#0110)) on the same machine and setup, with Chrome 158 instead of 157, because the installed Chrome updated itself. What changed in the table above:

- Encode: 2.01x before, 2.18x now, ahead of `google-polyline` both times. 0.1.10's encoders round with fewer operations; its own paired runs put encoding from 100 points up at 0.77 to 0.92 of 0.1.9's time.
- Encode from typed arrays: the WASM build led by 1.03x before, inside the noise. The JS `Float64Array` path leads now, by 1.07x.
- Decode, short lines: 1.01x before, a tie, and 1.04x now.
- Decode, long lines: 1.20x before and 1.13x now. polytini's decode loops didn't change between the two versions, so I read that as the spread between runs, not a slowdown.
- Decode to typed arrays is still even, with the WASM build ahead by 1.03x this time, and one call for 1000 lines went from 1.57x to 1.48x.
## Results

Calls per second, higher is better, fastest first, the fastest in each column in bold. A call is one `encode()` or `decode()` of one line. Between rounds a cell moved by a median of <!-- spread -->3% to 6%<!-- /spread --> depending on the runtime, so a gap smaller than that between the top libraries isn't a reliable ranking; the heatmap hatches those cells and the best-at-what table marks them. Relative numbers (`@mapbox/polyline` = 1.0x), typed arrays, batch calls, memory and sizes are in [docs/results.md](docs/results.md), and every chart is in [docs/charts.md](docs/charts.md).

<details>
<summary>Bun</summary>

<!-- results:bun -->
Bun v1.4.3, 2026-11-28. `@duoquote/polytini` resolved to `src/bun.js`. Between rounds a cell moved by a median of 6%, 80% at worst.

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
<!-- /results:bun -->

</details>

<details>
<summary>Node 22</summary>

<!-- results:node-22 -->
Node v22.23.5, 2026-11-28. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 4%, 100% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 8.19M | **1.24M** | **130k** | **12.4k** | 262 | **500k** |
| @placemarkio/polyline@2.0.3 | 8.52M | 959k | 86.2k | 8.82k | **275** | 374k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.13M | 1.10M | 107k | 9.64k | 167 | 409k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.30M | 1.12M | 107k | 9.58k | 159 | 410k |
| **@duoquote/polytini@0.1.10 (lite)** | 8.64M | 1.12M | 102k | 9.17k | 169 | 399k |
| @mapbox/polyline@1.2.1 | **8.66M** | 955k | 86.3k | 8.70k | 252 | 367k |
| @googlemaps/polyline-codec@1.0.28 | 6.67M | 1.08M | 110k | 10.0k | 173 | 383k |
| google-polyline@2.0.0 | 7.54M | 896k | 78.1k | 7.51k | 232 | 339k |
| @pirxpilot/google-polyline@4.0.1 | 6.73M | 757k | 70.3k | 7.07k | 228 | 304k |
| polyline-encoded@0.0.9 | 2.03M | 251k | 22.4k | 1.98k | 56.9 | 133k |
| @lp-labs/polyline-codec@0.1.0 | 560k | 72.0k | 6.49k | 524 | 34.0 | 33.0k |
| decode-google-map-polyline@1.0.1 | 132k | 21.6k | 2.17k | 205 | 13.7 | 14.4k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 7.66M | **1.44M** | **145k** | **13.5k** | **1.20k** | **539k** |
| **@duoquote/polytini@0.1.10 (wasm)** | **8.13M** | 1.28M | 129k | 9.29k | 910 | 404k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.67M | 831k | 86.7k | 8.61k | 440 | 502k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.14M | 771k | 81.6k | 8.11k | 428 | 478k |
| google-polyline@2.0.0 | 5.11M | 677k | 65.0k | 5.08k | 159 | 234k |
| @pirxpilot/google-polyline@4.0.1 | 4.18M | 586k | 68.0k | 5.33k | 165 | 240k |
| @placemarkio/polyline@2.0.3 | 3.43M | 551k | 51.8k | 4.42k | 140 | 198k |
| @mapbox/polyline@1.2.1 | 2.98M | 488k | 46.2k | 3.95k | 132 | 175k |
| @googlemaps/polyline-codec@1.0.28 | 1.56M | 221k | 19.7k | 1.34k | 107 | 88.8k |
| @lp-labs/polyline-codec@0.1.0 | 752k | 94.1k | 8.54k | 743 | 48.7 | 40.9k |
| polyline-encoded@0.0.9 | 168k | 17.8k | 1.70k | 166 | 16.1 | 10.4k |
<!-- /results:node-22 -->

</details>

<details>
<summary>Node 23</summary>

<!-- results:node-23 -->
Node v23.11.1, 2026-11-28. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 5%, 88% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 9.03M | **1.23M** | **135k** | **12.7k** | 244 | **496k** |
| @placemarkio/polyline@2.0.3 | 9.61M | 1.01M | 90.2k | 9.32k | **386** | 370k |
| @mapbox/polyline@1.2.1 | **10.1M** | 951k | 93.7k | 9.39k | 339 | 361k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.66M | 1.22M | 112k | 10.0k | 177 | 418k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.89M | 1.17M | 111k | 10.1k | 179 | 420k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.75M | 1.16M | 112k | 10.0k | 175 | 417k |
| @googlemaps/polyline-codec@1.0.28 | 7.55M | 1.17M | 117k | 10.8k | 182 | 388k |
| google-polyline@2.0.0 | 8.69M | 935k | 79.3k | 7.76k | 238 | 336k |
| @pirxpilot/google-polyline@4.0.1 | 7.53M | 782k | 71.1k | 7.17k | 269 | 313k |
| polyline-encoded@0.0.9 | 2.08M | 243k | 24.2k | 2.17k | 65.8 | 131k |
| @lp-labs/polyline-codec@0.1.0 | 571k | 72.3k | 6.57k | 550 | 32.8 | 33.5k |
| decode-google-map-polyline@1.0.1 | 141k | 23.7k | 2.48k | 225 | 14.8 | 15.5k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | **7.55M** | **1.39M** | 139k | **12.6k** | **1.13k** | **525k** |
| **@duoquote/polytini@0.1.10 (wasm)** | 4.82M | 1.38M | **144k** | 10.2k | 1.03k | 409k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.65M | 832k | 85.5k | 8.40k | 411 | 510k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.05M | 777k | 81.0k | 8.12k | 415 | 472k |
| google-polyline@2.0.0 | 5.10M | 680k | 65.3k | 5.05k | 158 | 241k |
| @pirxpilot/google-polyline@4.0.1 | 4.21M | 588k | 67.4k | 5.34k | 159 | 245k |
| @placemarkio/polyline@2.0.3 | 3.41M | 571k | 54.1k | 4.70k | 137 | 203k |
| @mapbox/polyline@1.2.1 | 3.04M | 499k | 46.8k | 4.02k | 131 | 180k |
| @googlemaps/polyline-codec@1.0.28 | 1.58M | 225k | 19.6k | 1.36k | 111 | 87.7k |
| @lp-labs/polyline-codec@0.1.0 | 761k | 97.7k | 8.68k | 739 | 49.3 | 42.4k |
| polyline-encoded@0.0.9 | 195k | 20.1k | 1.96k | 194 | 18.4 | 12.9k |
<!-- /results:node-23 -->

</details>

<details>
<summary>Node 24</summary>

<!-- results:node-24 -->
Node v24.22.3, 2026-11-28. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 4%, 51% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 8.78M | **1.25M** | **132k** | **12.7k** | **1.04k** | **546k** |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.78M | 1.22M | 113k | 10.3k | 808 | 425k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.16M | 1.16M | 109k | 10.0k | 853 | 424k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.42M | 1.20M | 112k | 10.3k | 794 | 429k |
| @googlemaps/polyline-codec@1.0.28 | 7.87M | 1.19M | 113k | 10.4k | 832 | 402k |
| @placemarkio/polyline@2.0.3 | 9.60M | 1.05M | 85.5k | 8.89k | 674 | 378k |
| @mapbox/polyline@1.2.1 | **9.78M** | 969k | 86.1k | 8.69k | 655 | 376k |
| google-polyline@2.0.0 | 8.38M | 924k | 77.5k | 7.84k | 597 | 332k |
| @pirxpilot/google-polyline@4.0.1 | 7.47M | 784k | 68.7k | 7.14k | 560 | 322k |
| polyline-encoded@0.0.9 | 2.29M | 252k | 23.9k | 2.19k | 183 | 126k |
| @lp-labs/polyline-codec@0.1.0 | 637k | 76.0k | 6.86k | 625 | 46.5 | 36.6k |
| decode-google-map-polyline@1.0.1 | 196k | 31.4k | 3.20k | 320 | 21.4 | 19.7k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 7.07M | 1.42M | 140k | **13.1k** | **1.14k** | **513k** |
| **@duoquote/polytini@0.1.10 (wasm)** | **9.35M** | **1.45M** | **155k** | 10.7k | 1.06k | 416k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.66M | 823k | 85.5k | 8.54k | 839 | 512k |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.09M | 742k | 80.5k | 7.89k | 787 | 479k |
| @pirxpilot/google-polyline@4.0.1 | 5.05M | 598k | 66.8k | 5.26k | 564 | 253k |
| google-polyline@2.0.0 | 5.11M | 678k | 64.9k | 5.04k | 507 | 240k |
| @placemarkio/polyline@2.0.3 | 3.99M | 594k | 55.0k | 4.74k | 441 | 212k |
| @mapbox/polyline@1.2.1 | 3.50M | 509k | 47.5k | 4.01k | 377 | 185k |
| @googlemaps/polyline-codec@1.0.28 | 1.78M | 236k | 20.5k | 1.43k | 130 | 97.1k |
| @lp-labs/polyline-codec@0.1.0 | 780k | 88.6k | 8.17k | 727 | 55.0 | 42.7k |
| polyline-encoded@0.0.9 | 250k | 26.1k | 2.55k | 249 | 24.1 | 15.1k |
<!-- /results:node-24 -->

</details>

<details>
<summary>Node 25</summary>

<!-- results:node-25 -->
Node v25.2.1, 2026-11-28. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 4%, 48% at worst.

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
<!-- /results:node-25 -->

</details>

<details>
<summary>Node 26</summary>

<!-- results:node-26 -->
Node v26.13.1, 2026-11-28. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 3%, 55% at worst.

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
<!-- /results:node-26 -->

</details>

<details>
<summary>Deno</summary>

<!-- results:deno -->
Deno v2.5.4, 2026-11-28. `@duoquote/polytini` resolved to `src/deno.js`. Between rounds a cell moved by a median of 3%, 56% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 9.00M | 1.14M | **124k** | **11.7k** | 846 | **494k** |
| @googlemaps/polyline-codec@1.0.28 | 8.19M | **1.20M** | 116k | 10.6k | **857** | 395k |
| **@duoquote/polytini@0.1.10 (lite)** | 9.20M | 1.16M | 108k | 10.0k | 830 | 410k |
| **@duoquote/polytini@0.1.10 (wasm)** | 8.68M | 1.06M | 100k | 9.22k | 811 | 401k |
| **@duoquote/polytini@0.1.10 (web entry)** | 8.74M | 1.05M | 99.8k | 9.14k | 810 | 403k |
| @placemarkio/polyline@2.0.3 | **10.1M** | 995k | 88.2k | 8.93k | 677 | 367k |
| @mapbox/polyline@1.2.1 | 9.91M | 972k | 85.5k | 8.76k | 662 | 369k |
| google-polyline@2.0.0 | 8.25M | 910k | 76.8k | 7.89k | 609 | 333k |
| @pirxpilot/google-polyline@4.0.1 | 6.27M | 694k | 63.1k | 6.34k | 519 | 284k |
| polyline-encoded@0.0.9 | 2.27M | 259k | 23.2k | 2.17k | 183 | 126k |
| @lp-labs/polyline-codec@0.1.0 | 651k | 75.5k | 6.98k | 631 | 48.2 | 36.9k |
| decode-google-map-polyline@1.0.1 | 195k | 30.2k | 3.15k | 317 | 21.2 | 19.8k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.10** | 5.11M | 1.30M | **146k** | **13.8k** | **1.13k** | 495k |
| **@duoquote/polytini@0.1.10 (wasm)** | **8.90M** | **1.44M** | 136k | 10.0k | 1.02k | 408k |
| **@duoquote/polytini@0.1.10 (lite)** | 5.80M | 832k | 87.0k | 8.81k | 850 | **520k** |
| **@duoquote/polytini@0.1.10 (web entry)** | 5.06M | 770k | 80.6k | 8.06k | 804 | 495k |
| @pirxpilot/google-polyline@4.0.1 | 5.15M | 608k | 62.2k | 5.43k | 569 | 254k |
| google-polyline@2.0.0 | 5.11M | 675k | 64.6k | 5.05k | 515 | 239k |
| @placemarkio/polyline@2.0.3 | 4.11M | 582k | 54.1k | 4.72k | 445 | 211k |
| @mapbox/polyline@1.2.1 | 3.55M | 504k | 46.7k | 3.99k | 375 | 188k |
| @googlemaps/polyline-codec@1.0.28 | 1.75M | 232k | 20.2k | 1.41k | 128 | 94.6k |
| @lp-labs/polyline-codec@0.1.0 | 756k | 87.1k | 8.10k | 750 | 55.2 | 42.6k |
| polyline-encoded@0.0.9 | 253k | 25.8k | 2.54k | 244 | 24.4 | 16.1k |
<!-- /results:deno -->

</details>

<details>
<summary>Chrome</summary>

<!-- results:browser -->
Chrome 158.0.8127.37 (headless), 2026-11-28. `@duoquote/polytini` resolved to `src/browser.js`. Between rounds a cell moved by a median of 5%, 58% at worst.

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
<!-- /results:browser -->

</details>

### Memory and size

<!-- charts:more -->
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/memory-decode-dark.svg">
  <img alt="Memory allocated per decode call relative to @mapbox/polyline at 100, 10,000 and 100,000 points, on Node 24 and Deno" src="docs/charts/memory-decode-light.svg">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/memory-encode-dark.svg">
  <img alt="Memory allocated per encode call relative to @mapbox/polyline at 100, 10,000 and 100,000 points, on Node 24 and Deno" src="docs/charts/memory-encode-light.svg">
</picture>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/charts/size-dark.svg">
  <img alt="Gzipped bundle size of every library for decode only, encode only, both and the whole entry, smallest first" src="docs/charts/size-light.svg">
</picture>
<!-- /charts:more -->

## Running it

```sh
npm ci
npm test              # correctness, every library
npm run bench:all     # everything, about 10 minutes
npm run bench:clean   # one step at a time, pinned, about 30 minutes: the published numbers
npm run bench:quick   # about a minute, for checking changes
```

How it's measured, the library list and what's left out: [docs/methodology.md](docs/methodology.md).

## License

MIT, see [LICENSE](LICENSE).
