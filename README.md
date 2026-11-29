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
| Decode short lines (10 and 100 points) | **@duoquote/polytini** | @placemarkio/polyline | 1.04x faster, within the noise |
| Decode long lines (10,000 and 100,000 points) | **@duoquote/polytini** | @googlemaps/polyline-codec | 1.13x faster |
| Decode real-world lines (median 82 points) | **@duoquote/polytini** | @googlemaps/polyline-codec | 1.27x faster |
| Encode, any length | **@duoquote/polytini** | google-polyline | 2.45x faster |
| Decode to typed arrays | **@duoquote/polytini (wasm, Float64Array)** | @duoquote/polytini (Float64Array) | 1.25x faster |
| Encode from typed arrays | **@duoquote/polytini (wasm, Float64Array)** | @duoquote/polytini (Float64Array) | 1.44x faster |
| Decode 1000 lines in one call | **@duoquote/polytini (wasm decodeMany/encodeMany)** | @duoquote/polytini (wasm, Float64Array) | 1.59x faster |
| Least memory per decode (10,000 points, [lat, lng] arrays) | **@duoquote/polytini (764.8 KB)** | @googlemaps/polyline-codec (766.2 KB) | 0.2% less |
| Smallest bundle, decode only (gzipped) | @placemarkio/polyline (230 B) | @googlemaps/polyline-codec (252 B) | 22 B smaller |
| Smallest bundle, decode and encode (gzipped) | @placemarkio/polyline (424 B) | google-polyline (464 B) | 40 B smaller |
| Strict validation (throws on bad input) | **@duoquote/polytini** | @lp-labs/polyline-codec | 17x faster |
| HERE Flexible Polyline (encode and decode) | **@duoquote/polytini (flexible)** | @here/flexpolyline | 25x faster |
<!-- /best -->

## Since the 0.1.10 run

The run before this one had polytini 0.1.10. This one has 0.1.12 ([changelog](https://github.com/Duoquote/polytini/blob/main/CHANGELOG.md#0112)) on the same machine and setup, with Chrome 158 again. 0.1.11 only fixed a bug and didn't change the speed, so it didn't get a run. What changed in the table above:

- Encode: 2.18x before, 2.45x now, ahead of `google-polyline` both times. 0.1.12's encode loops check the range with one comparison instead of four; its own paired runs put encoding from 100 points up at 0.75 to 0.98 of 0.1.11's time, depending on the runtime.
- Encode from typed arrays: the JS `Float64Array` path led the WASM build by 1.07x before. Now the WASM build leads, by 1.44x. Its encoder uses 128-bit SIMD since 0.1.12.
- Decode to typed arrays: the WASM build led by 1.03x, inside the noise. Now it leads by 1.25x.
- Decode 1000 lines in one call: 1.48x before, 1.59x now.
- Decode to `[lat, lng]` arrays: 1.04x, 1.13x and 1.27x on short, long and real-world lines, where they were before (1.04x, 1.13x and 1.26x). 0.1.12 didn't change those decoders. The short-line lead is inside the noise this time.

## Results

Calls per second, higher is better, fastest first, the fastest in each column in bold. A call is one `encode()` or `decode()` of one line. Between rounds a cell moved by a median of <!-- spread -->4% to 6%<!-- /spread --> depending on the runtime, so a gap smaller than that between the top libraries isn't a reliable ranking; the heatmap hatches those cells and the best-at-what table marks them. Relative numbers (`@mapbox/polyline` = 1.0x), typed arrays, batch calls, memory and sizes are in [docs/results.md](docs/results.md), and every chart is in [docs/charts.md](docs/charts.md).

<details>
<summary>Bun</summary>

<!-- results:bun -->
Bun v1.4.3, 2026-11-29. `@duoquote/polytini` resolved to `src/bun.js`. Between rounds a cell moved by a median of 6%, 84% at worst.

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
<!-- /results:bun -->

</details>

<details>
<summary>Node 22</summary>

<!-- results:node-22 -->
Node v22.23.5, 2026-11-29. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 5%, 95% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.05M | **1.19M** | **127k** | **12.4k** | 262 | **495k** |
| @mapbox/polyline@1.2.1 | **8.73M** | 951k | 85.3k | 8.66k | 277 | 353k |
| **@duoquote/polytini@0.1.12 (lite)** | 8.47M | 1.11M | 102k | 9.19k | 168 | 388k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.15M | 1.09M | 104k | 9.51k | 159 | 400k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.22M | 1.08M | 104k | 9.52k | 159 | 393k |
| @placemarkio/polyline@2.0.3 | 8.51M | 948k | 86.5k | 8.38k | 249 | 361k |
| @googlemaps/polyline-codec@1.0.28 | 6.53M | 1.07M | 106k | 9.69k | 165 | 378k |
| google-polyline@2.0.0 | 7.55M | 859k | 71.7k | 7.37k | **311** | 334k |
| @pirxpilot/google-polyline@4.0.1 | 6.68M | 737k | 68.2k | 6.97k | 232 | 303k |
| polyline-encoded@0.0.9 | 1.87M | 235k | 22.0k | 1.91k | 58.1 | 124k |
| @lp-labs/polyline-codec@0.1.0 | 552k | 70.2k | 6.46k | 529 | 33.2 | 31.8k |
| decode-google-map-polyline@1.0.1 | 127k | 21.2k | 2.14k | 205 | 13.5 | 13.9k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **10.9M** | **1.93M** | **200k** | **17.7k** | **1.49k** | 534k |
| **@duoquote/polytini@0.1.12** | 8.31M | 1.70M | 171k | 15.9k | 1.29k | **559k** |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.29M | 810k | 87.2k | 8.73k | 437 | 497k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.54M | 820k | 84.3k | 8.47k | 442 | 495k |
| google-polyline@2.0.0 | 5.03M | 674k | 64.5k | 4.99k | 158 | 235k |
| @pirxpilot/google-polyline@4.0.1 | 4.12M | 564k | 66.4k | 5.18k | 161 | 237k |
| @placemarkio/polyline@2.0.3 | 3.35M | 533k | 49.9k | 4.30k | 136 | 191k |
| @mapbox/polyline@1.2.1 | 3.09M | 483k | 45.2k | 3.91k | 130 | 176k |
| @googlemaps/polyline-codec@1.0.28 | 1.55M | 218k | 19.0k | 1.30k | 108 | 88.9k |
| @lp-labs/polyline-codec@0.1.0 | 740k | 93.0k | 8.21k | 724 | 47.6 | 41.3k |
| polyline-encoded@0.0.9 | 164k | 17.5k | 1.68k | 161 | 15.9 | 11.1k |
<!-- /results:node-22 -->

</details>

<details>
<summary>Node 23</summary>

<!-- results:node-23 -->
Node v23.11.1, 2026-11-29. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 5%, 112% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.86M | **1.23M** | **133k** | **12.5k** | 238 | **496k** |
| @mapbox/polyline@1.2.1 | **10.2M** | 967k | 89.6k | 9.11k | **363** | 358k |
| **@duoquote/polytini@0.1.12 (lite)** | 9.32M | 1.22M | 110k | 9.92k | 180 | 413k |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.81M | 1.15M | 109k | 9.66k | 174 | 410k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.67M | 1.13M | 108k | 9.53k | 174 | 416k |
| @placemarkio/polyline@2.0.3 | 9.56M | 1.02M | 89.1k | 9.23k | 233 | 359k |
| @googlemaps/polyline-codec@1.0.28 | 7.27M | 1.14M | 115k | 10.4k | 177 | 377k |
| google-polyline@2.0.0 | 8.28M | 905k | 77.5k | 7.75k | 232 | 340k |
| @pirxpilot/google-polyline@4.0.1 | 7.20M | 749k | 69.6k | 7.09k | 332 | 303k |
| polyline-encoded@0.0.9 | 2.11M | 239k | 22.4k | 2.08k | 64.4 | 129k |
| @lp-labs/polyline-codec@0.1.0 | 561k | 70.4k | 6.50k | 544 | 33.4 | 33.4k |
| decode-google-map-polyline@1.0.1 | 137k | 23.0k | 2.39k | 219 | 14.5 | 15.4k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | 5.01M | **1.71M** | **198k** | **20.1k** | **1.83k** | **1.08M** |
| **@duoquote/polytini@0.1.12** | **7.98M** | 1.69M | 168k | 15.6k | 1.26k | 537k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.28M | 818k | 86.6k | 8.65k | 418 | 497k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.53M | 826k | 85.3k | 8.35k | 359 | 495k |
| google-polyline@2.0.0 | 4.99M | 674k | 64.2k | 4.98k | 153 | 236k |
| @pirxpilot/google-polyline@4.0.1 | 4.04M | 561k | 66.1k | 5.16k | 156 | 237k |
| @placemarkio/polyline@2.0.3 | 3.32M | 551k | 53.2k | 4.56k | 135 | 201k |
| @mapbox/polyline@1.2.1 | 3.00M | 491k | 46.1k | 3.94k | 128 | 180k |
| @googlemaps/polyline-codec@1.0.28 | 1.55M | 215k | 19.1k | 1.33k | 107 | 87.8k |
| @lp-labs/polyline-codec@0.1.0 | 750k | 95.9k | 8.51k | 745 | 48.5 | 41.6k |
| polyline-encoded@0.0.9 | 193k | 20.0k | 1.93k | 189 | 18.1 | 12.9k |
<!-- /results:node-23 -->

</details>

<details>
<summary>Node 24</summary>

<!-- results:node-24 -->
Node v24.22.3, 2026-11-29. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 4%, 54% at worst.

| decode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12** | 8.76M | **1.23M** | **131k** | **12.1k** | **1.03k** | **534k** |
| **@duoquote/polytini@0.1.12 (web entry)** | 8.68M | 1.20M | 112k | 10.1k | 793 | 424k |
| **@duoquote/polytini@0.1.12 (wasm)** | 8.68M | 1.19M | 113k | 10.1k | 789 | 415k |
| **@duoquote/polytini@0.1.12 (lite)** | 9.10M | 1.15M | 108k | 9.74k | 833 | 417k |
| @googlemaps/polyline-codec@1.0.28 | 7.84M | 1.19M | 114k | 10.2k | 830 | 396k |
| @placemarkio/polyline@2.0.3 | **9.59M** | 1.01M | 85.8k | 8.80k | 654 | 371k |
| @mapbox/polyline@1.2.1 | 9.57M | 961k | 84.5k | 8.31k | 637 | 362k |
| google-polyline@2.0.0 | 8.09M | 903k | 75.6k | 7.56k | 601 | 331k |
| @pirxpilot/google-polyline@4.0.1 | 7.25M | 777k | 69.2k | 7.12k | 560 | 317k |
| polyline-encoded@0.0.9 | 2.24M | 252k | 22.6k | 2.10k | 176 | 127k |
| @lp-labs/polyline-codec@0.1.0 | 638k | 74.3k | 6.81k | 635 | 47.0 | 36.2k |
| decode-google-map-polyline@1.0.1 | 190k | 30.7k | 3.22k | 308 | 21.2 | 20.3k |

| encode, calls/s | 10 pts | 100 pts | 1,000 pts | 10,000 pts | 100,000 pts | real-world line |
|---|--:|--:|--:|--:|--:|--:|
| **@duoquote/polytini@0.1.12 (wasm)** | **11.5M** | **1.72M** | **197k** | **19.6k** | **1.79k** | **963k** |
| **@duoquote/polytini@0.1.12** | 7.57M | 1.68M | 164k | 15.0k | 1.27k | 537k |
| **@duoquote/polytini@0.1.12 (lite)** | 5.63M | 820k | 85.4k | 8.57k | 826 | 517k |
| **@duoquote/polytini@0.1.12 (web entry)** | 5.27M | 814k | 86.3k | 8.59k | 846 | 518k |
| @pirxpilot/google-polyline@4.0.1 | 5.00M | 600k | 66.3k | 5.27k | 548 | 249k |
| google-polyline@2.0.0 | 4.93M | 666k | 63.5k | 4.94k | 502 | 237k |
| @placemarkio/polyline@2.0.3 | 3.96M | 584k | 54.7k | 4.68k | 437 | 207k |
| @mapbox/polyline@1.2.1 | 3.36M | 498k | 45.9k | 3.91k | 360 | 177k |
| @googlemaps/polyline-codec@1.0.28 | 1.76M | 235k | 20.5k | 1.40k | 128 | 93.6k |
| @lp-labs/polyline-codec@0.1.0 | 754k | 87.8k | 8.08k | 736 | 53.9 | 41.4k |
| polyline-encoded@0.0.9 | 255k | 25.9k | 2.51k | 243 | 23.8 | 15.9k |
<!-- /results:node-24 -->

</details>

<details>
<summary>Node 25</summary>

<!-- results:node-25 -->
Node v25.2.1, 2026-11-29. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 4%, 51% at worst.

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
<!-- /results:node-25 -->

</details>

<details>
<summary>Node 26</summary>

<!-- results:node-26 -->
Node v26.13.1, 2026-11-29. `@duoquote/polytini` resolved to `src/node.js`. Between rounds a cell moved by a median of 4%, 49% at worst.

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
<!-- /results:node-26 -->

</details>

<details>
<summary>Deno</summary>

<!-- results:deno -->
Deno v2.5.4, 2026-11-29. `@duoquote/polytini` resolved to `src/deno.js`. Between rounds a cell moved by a median of 4%, 53% at worst.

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
<!-- /results:deno -->

</details>

<details>
<summary>Chrome</summary>

<!-- results:browser -->
Chrome 158.0.8127.37 (headless), 2026-11-29. `@duoquote/polytini` resolved to `src/browser.js`. Between rounds a cell moved by a median of 4%, 51% at worst.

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
