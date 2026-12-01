# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

44 runs, 2026-10-18 to 2026-12-01. Latest: [`148472c2cd`](https://github.com/orin-lang/orin-lang/commit/148472c2cdb025d701598706b95f6b90f7f7fa44).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `148472c2cd` (main), 2026-12-01T22:25:02Z. Machine: Intel(R) Xeon(R) Platinum 8370C CPU @ 2.80GHz, 4 cores, 15.6 GiB, Linux-7.0.0-1020-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

<details><summary>Tool versions</summary>

- cc: `cc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- clang: `Ubuntu clang version 21.1.8 (6ubuntu1)`
- go: `go version go1.24.13 linux/amd64`
- java: `openjdk version "21.0.13.1" 2026-11-17 LTS`
- python: `3.14.4`
- rustc: `rustc 1.100.1 (20ddd0171 2026-11-25)`
- valgrind: `valgrind-3.26.0`

</details>

### Wall time, seconds (median; min-max)

| benchmark | Orin (C backend) | Orin (LLVM backend) | C | Go | Java | Rust |
|---|---:|---:|---:|---:|---:|---:|
| appends | 0.007 (0.007-0.008) | 0.006 (0.006-0.006) | 0.006 (0.006-0.006) | 0.010 (0.009-0.011) | 0.076 (0.070-0.090) | 0.003 (0.003-0.003) |
| bintrees | 0.450 (0.443-0.455) | 0.442 (0.438-0.444) | 0.903 (0.900-0.907) | 1.347 (1.340-1.383) | 0.342 (0.337-0.344) | 1.076 (1.073-1.082) |
| bytesstr | 0.041 (0.040-0.041) | 0.038 (0.037-0.039) | 0.036 (0.035-0.037) | 0.008 (0.008-0.009) | 0.095 (0.093-0.106) | 0.030 (0.030-0.031) |
| fib | 0.308 (0.308-0.309) | 0.363 (0.362-0.363) | 0.165 (0.163-0.166) | 0.541 (0.541-0.543) | 0.486 (0.484-0.491) | 0.281 (0.280-0.282) |
| html | 0.147 (0.147-0.148) | 0.127 (0.124-0.127) | 0.134 (0.133-0.134) | 0.232 (0.230-0.237) | n/a | n/a |
| html_hand | 0.118 (0.117-0.118) | 0.092 (0.091-0.093) | n/a | n/a | n/a | n/a |
| http_parse | 0.117 (0.117-0.117) | 0.099 (0.099-0.100) | n/a | n/a | n/a | n/a |
| mapfreq | 0.150 (0.149-0.153) | 0.151 (0.149-0.154) | 0.075 (0.074-0.076) | 0.110 (0.109-0.111) | n/a | n/a |
| mutres | 0.146 (0.146-0.147) | 0.101 (0.100-0.102) | 0.034 (0.034-0.036) | 0.061 (0.060-0.061) | 0.083 (0.080-0.090) | 0.036 (0.036-0.036) |
| nbody | 0.064 (0.063-0.065) | 0.073 (0.072-0.073) | 0.060 (0.059-0.061) | 0.084 (0.084-0.084) | n/a | n/a |
| pqueue | 0.150 (0.149-0.153) | 0.120 (0.117-0.124) | 0.075 (0.071-0.077) | 0.194 (0.188-0.198) | 0.246 (0.243-0.262) | 0.082 (0.081-0.083) |
| qsort_func | 0.215 (0.213-0.217) | 0.228 (0.226-0.230) | 0.193 (0.191-0.196) | 0.379 (0.370-0.386) | n/a | n/a |
| qsort_inplace | 0.118 (0.116-0.118) | 0.113 (0.112-0.114) | 0.092 (0.091-0.092) | 0.103 (0.102-0.104) | n/a | n/a |
| sieve | 0.213 (0.204-0.220) | 0.213 (0.210-0.215) | 0.198 (0.187-0.212) | 0.327 (0.304-0.344) | 0.260 (0.255-0.274) | 0.185 (0.184-0.192) |
| sortedmap | 0.253 (0.251-0.254) | 0.253 (0.252-0.259) | n/a | n/a | n/a | n/a |
| streams | 0.158 (0.154-0.159) | 0.138 (0.132-0.143) | n/a | n/a | n/a | n/a |
| strings | 0.070 (0.070-0.072) | 0.068 (0.066-0.069) | 0.064 (0.063-0.064) | 0.058 (0.056-0.064) | 0.237 (0.234-0.238) | 0.028 (0.028-0.028) |
| tasks | 3.553 (3.524-3.632) | 3.548 (3.468-3.609) | n/a | n/a | n/a | n/a |
| url | 0.311 (0.310-0.329) | 0.306 (0.305-0.319) | n/a | n/a | n/a | n/a |
| wordfreq | 0.105 (0.104-0.107) | 0.106 (0.105-0.106) | 0.095 (0.094-0.095) | 0.113 (0.112-0.114) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.28x | 1.08x | 1.76x | 13.45x | 0.53x |
| bintrees | 0.50x | 0.49x | 1.49x | 0.38x | 1.19x |
| bytesstr | 1.14x | 1.05x | 0.23x | 2.63x | 0.83x |
| fib | 1.87x | 2.20x | 3.28x | 2.95x | 1.71x |
| html | 1.10x | 0.95x | 1.73x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 2.00x | 2.01x | 1.47x | n/a | n/a |
| mutres | 4.30x | 2.97x | 1.78x | 2.44x | 1.06x |
| nbody | 1.07x | 1.21x | 1.41x | n/a | n/a |
| pqueue | 2.00x | 1.60x | 2.58x | 3.28x | 1.09x |
| qsort_func | 1.11x | 1.18x | 1.96x | n/a | n/a |
| qsort_inplace | 1.28x | 1.23x | 1.13x | n/a | n/a |
| sieve | 1.08x | 1.08x | 1.66x | 1.32x | 0.94x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.10x | 1.06x | 0.91x | 3.72x | 0.44x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.11x | 1.12x | 1.19x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.007 | 0.006 | 0.005 | 0.014 | 0.114 | 0.003 | 4.8 | 5.0 | 4.8 | 10.2 | 47.9 | 5.2 |
| bintrees | 0.449 | 0.441 | 0.903 | 3.138 | 0.402 | 1.075 | 17.6 | 17.8 | 9.6 | 12.6 | 301.3 | 10.1 |
| bytesstr | 0.041 | 0.038 | 0.036 | 0.011 | 0.120 | 0.030 | 11.6 | 11.9 | 11.6 | 6.3 | 103.4 | 5.1 |
| fib | 0.308 | 0.362 | 0.165 | 0.542 | 0.504 | 0.281 | 1.6 | 1.8 | 1.5 | 1.7 | 39.0 | 2.1 |
| html | 0.146 | 0.126 | 0.133 | 0.304 | n/a | n/a | 3.9 | 4.1 | 2.1 | 7.7 | n/a | n/a |
| html_hand | 0.118 | 0.092 | n/a | n/a | n/a | n/a | 2.7 | 2.9 | n/a | n/a | n/a | n/a |
| http_parse | 0.117 | 0.098 | n/a | n/a | n/a | n/a | 1.8 | 1.9 | n/a | n/a | n/a | n/a |
| mapfreq | 0.150 | 0.151 | 0.075 | 0.126 | n/a | n/a | 11.2 | 11.4 | 5.0 | 7.6 | n/a | n/a |
| mutres | 0.146 | 0.101 | 0.034 | 0.061 | 0.118 | 0.036 | 1.7 | 1.8 | 1.5 | 1.6 | 39.3 | 2.1 |
| nbody | 0.064 | 0.072 | 0.059 | 0.085 | n/a | n/a | 1.9 | 1.9 | 1.8 | 1.6 | n/a | n/a |
| pqueue | 0.150 | 0.120 | 0.075 | 0.200 | 0.322 | 0.081 | 6.3 | 6.5 | 4.8 | 15.0 | 62.3 | 5.2 |
| qsort_func | 0.215 | 0.227 | 0.193 | 0.459 | n/a | n/a | 36.4 | 36.5 | 22.0 | 36.3 | n/a | n/a |
| qsort_inplace | 0.117 | 0.113 | 0.092 | 0.117 | n/a | n/a | 17.0 | 17.1 | 16.8 | 24.3 | n/a | n/a |
| sieve | 0.212 | 0.213 | 0.197 | 0.461 | 0.289 | 0.185 | 77.9 | 78.3 | 77.7 | 231.7 | 116.2 | 78.5 |
| sortedmap | 0.252 | 0.253 | n/a | n/a | n/a | n/a | 11.2 | 11.5 | n/a | n/a | n/a | n/a |
| streams | 0.157 | 0.137 | n/a | n/a | n/a | n/a | 39.9 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.070 | 0.067 | 0.063 | 0.067 | 0.489 | 0.028 | 46.3 | 46.5 | 34.8 | 21.7 | 139.5 | 20.0 |
| tasks | 3.775 | 3.743 | n/a | n/a | n/a | n/a | 14.2 | 14.4 | n/a | n/a | n/a | n/a |
| url | 0.311 | 0.306 | n/a | n/a | n/a | n/a | 6.5 | 6.7 | n/a | n/a | n/a | n/a |
| wordfreq | 0.104 | 0.105 | 0.094 | 0.116 | n/a | n/a | 2.3 | 2.6 | 1.9 | 6.5 | n/a | n/a |

### Executed instructions (valgrind; the regression metric)

| benchmark | Orin C | Orin LLVM | C | Orin C/C | Orin LLVM/C | note |
|---|---:|---:|---:|---:|---:|---|
| appends | 60,400,606 | 43,975,658 | 18,927,362 | 3.19x | 2.32x |  |
| bintrees | 4,217,620,506 | 4,213,208,409 | 11,630,513,487 | 0.36x | 0.36x |  |
| bytesstr | 349,647,136 | 259,441,951 | 103,926,179 | 3.36x | 2.50x |  |
| fib | 3,200,259,808 | 2,342,472,432 | 2,780,168,025 | 1.15x | 0.84x |  |
| html | 1,578,539,715 | 1,381,614,046 | 1,521,579,597 | 1.04x | 0.91x |  |
| html_hand | 1,201,359,326 | 981,754,879 | n/a | n/a | n/a |  |
| http_parse | 1,466,351,552 | 1,315,702,277 | n/a | n/a | n/a |  |
| mapfreq | 1,013,671,870 | 996,589,343 | 681,408,294 | 1.49x | 1.46x |  |
| mutres | 2,280,222,337 | 1,420,196,402 | 267,648,838 | 8.52x | 5.31x |  |
| nbody | 655,257,509 | 768,198,964 | 386,175,662 | 1.70x | 1.99x |  |
| pqueue | 1,345,424,371 | 1,321,812,331 | 359,470,793 | 3.74x | 3.68x |  |
| qsort_func | 1,321,582,453 | 1,278,327,598 | 1,064,640,580 | 1.24x | 1.20x |  |
| qsort_inplace | 609,054,267 | 521,083,859 | 275,674,745 | 2.21x | 1.89x |  |
| sieve | 423,203,312 | 451,732,345 | 161,705,036 | 2.62x | 2.79x |  |
| sortedmap | 1,332,999,715 | 1,338,880,433 | n/a | n/a | n/a |  |
| streams | 1,207,160,677 | 1,173,802,976 | n/a | n/a | n/a |  |
| strings | 653,262,497 | 578,559,242 | 734,241,501 | 0.89x | 0.79x |  |
| tasks | n/a | n/a | n/a | n/a | n/a | llvm skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits; orin skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits |
| url | 4,188,201,717 | 4,071,298,635 | n/a | n/a | n/a |  |
| wordfreq | 758,664,393 | 707,702,175 | 864,991,374 | 0.88x | 0.82x |  |

### Parallel speedup (std:task; worker threads = first argument of the program)

| benchmark | threads | wall s (min-max) | CPU s (user+sys) | speedup | efficiency | CPU vs 1 thread | output |
|---|---:|---:|---:|---:|---:|---:|---|
| parallel_collatz | 1 | 0.645 (0.644-0.646) | 0.645 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.369 (0.369-0.370) | 0.677 | 1.75x | 87 % | 1.05x | same |
| parallel_collatz | 4 | 0.274 (0.273-0.277) | 0.953 | 2.36x | 59 % | 1.48x | same |
| streams_parallel | 1 | 0.576 (0.575-0.577) | 0.576 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.300 (0.300-0.301) | 0.577 | 1.92x | 96 % | 1.00x | same |
| streams_parallel | 4 | 0.224 (0.224-0.225) | 0.824 | 2.57x | 64 % | 1.43x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.655 (2.646-2.661) | 5.005 | 427.2 | 32,507,766,361 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
| 2026-12-01T22:25:02Z | `148472c2cd` | main | 32,507,766,361 | 2.655 | [json](history/2026-12-01-148472c2cdb0.json) |
| 2026-11-30T15:04:06Z | `148472c2cd` | main | 32,509,091,959 | 3.156 | [json](history/2026-11-30-148472c2cdb0.json) |
| 2026-11-29T13:05:07Z | `148472c2cd` | main | 32,508,556,395 | 2.731 | [json](history/2026-11-29-148472c2cdb0.json) |
| 2026-11-28T12:53:33Z | `148472c2cd` | main | 32,508,650,137 | 2.776 | [json](history/2026-11-28-148472c2cdb0.json) |
| 2026-11-27T13:36:10Z | `148472c2cd` | main | 32,509,615,238 | 2.575 | [json](history/2026-11-27-148472c2cdb0.json) |
| 2026-11-26T13:42:50Z | `148472c2cd` | main | 32,508,987,815 | 2.902 | [json](history/2026-11-26-148472c2cdb0.json) |
| 2026-11-25T14:02:25Z | `148472c2cd` | main | 32,508,995,900 | 2.807 | [json](history/2026-11-25-148472c2cdb0.json) |
| 2026-11-24T14:44:32Z | `148472c2cd` | main | 32,509,049,726 | 2.929 | [json](history/2026-11-24-148472c2cdb0.json) |
| 2026-11-23T14:06:57Z | `148472c2cd` | main | 32,509,283,292 | 2.302 | [json](history/2026-11-23-148472c2cdb0.json) |
| 2026-11-22T12:22:22Z | `148472c2cd` | main | 32,508,585,656 | 2.218 | [json](history/2026-11-22-148472c2cdb0.json) |
| 2026-11-21T12:14:55Z | `148472c2cd` | main | 32,507,877,584 | 2.830 | [json](history/2026-11-21-148472c2cdb0.json) |
| 2026-11-20T12:37:57Z | `148472c2cd` | main | 32,508,382,018 | 2.292 | [json](history/2026-11-20-148472c2cdb0.json) |
| 2026-11-18T12:45:56Z | `148472c2cd` | main | 32,508,554,009 | 2.657 | [json](history/2026-11-18-148472c2cdb0.json) |
| 2026-11-17T12:56:05Z | `148472c2cd` | main | 32,508,876,011 | 2.317 | [json](history/2026-11-17-148472c2cdb0.json) |
| 2026-11-16T12:36:50Z | `148472c2cd` | main | 32,941,276,491 | 2.935 | [json](history/2026-11-16-148472c2cdb0.json) |
| 2026-11-15T11:55:27Z | `148472c2cd` | main | 32,947,512,412 | 2.250 | [json](history/2026-11-15-148472c2cdb0.json) |
| 2026-11-14T11:18:28Z | `148472c2cd` | main | 32,948,196,811 | 2.224 | [json](history/2026-11-14-148472c2cdb0.json) |
| 2026-11-13T12:02:20Z | `148472c2cd` | main | 32,944,948,551 | 2.962 | [json](history/2026-11-13-148472c2cdb0.json) |
| 2026-11-12T12:13:12Z | `148472c2cd` | main | 32,946,589,724 | 2.245 | [json](history/2026-11-12-148472c2cdb0.json) |
| 2026-11-11T11:53:54Z | `148472c2cd` | main | 32,947,093,605 | 3.132 | [json](history/2026-11-11-148472c2cdb0.json) |
| 2026-11-10T12:13:41Z | `148472c2cd` | main | 32,946,478,802 | 2.528 | [json](history/2026-11-10-148472c2cdb0.json) |
| 2026-11-09T12:41:22Z | `148472c2cd` | main | 32,943,133,157 | 3.155 | [json](history/2026-11-09-148472c2cdb0.json) |
| 2026-11-08T11:10:36Z | `148472c2cd` | main | 32,942,986,207 | 2.851 | [json](history/2026-11-08-148472c2cdb0.json) |
| 2026-11-07T11:06:25Z | `148472c2cd` | main | 32,947,521,547 | 2.963 | [json](history/2026-11-07-148472c2cdb0.json) |
| 2026-11-06T11:56:28Z | `148472c2cd` | main | 32,943,001,622 | 2.818 | [json](history/2026-11-06-148472c2cdb0.json) |
| 2026-11-05T11:55:43Z | `148472c2cd` | main | 32,945,209,327 | 2.273 | [json](history/2026-11-05-148472c2cdb0.json) |
| 2026-11-04T12:03:12Z | `148472c2cd` | main | 32,941,929,762 | 3.262 | [json](history/2026-11-04-148472c2cdb0.json) |
| 2026-11-03T11:47:47Z | `148472c2cd` | main | 32,948,784,955 | 3.012 | [json](history/2026-11-03-148472c2cdb0.json) |
| 2026-11-02T12:05:49Z | `148472c2cd` | main | 32,932,422,001 | 2.307 | [json](history/2026-11-02-148472c2cdb0.json) |
| 2026-11-01T11:14:05Z | `148472c2cd` | main | 32,942,553,657 | 2.842 | [json](history/2026-11-01-148472c2cdb0.json) |
| 2026-10-31T10:16:06Z | `148472c2cd` | main | 32,947,431,130 | 2.238 | [json](history/2026-10-31-148472c2cdb0.json) |
| 2026-10-30T10:51:26Z | `148472c2cd` | main | 32,943,606,281 | 2.468 | [json](history/2026-10-30-148472c2cdb0.json) |
| 2026-10-29T10:55:59Z | `148472c2cd` | main | 32,942,981,735 | 3.250 | [json](history/2026-10-29-148472c2cdb0.json) |
| 2026-10-28T10:31:52Z | `148472c2cd` | main | 32,948,464,083 | 2.813 | [json](history/2026-10-28-148472c2cdb0.json) |
| 2026-10-27T09:43:14Z | `148472c2cd` | main | 32,942,699,177 | 2.709 | [json](history/2026-10-27-148472c2cdb0.json) |
| 2026-10-26T09:51:02Z | `148472c2cd` | main | 32,947,201,465 | 2.974 | [json](history/2026-10-26-148472c2cdb0.json) |
| 2026-10-25T09:03:06Z | `148472c2cd` | main | 32,936,964,885 | 2.535 | [json](history/2026-10-25-148472c2cdb0.json) |
| 2026-10-24T08:45:58Z | `148472c2cd` | main | 32,941,665,170 | 2.841 | [json](history/2026-10-24-148472c2cdb0.json) |
| 2026-10-23T09:15:05Z | `148472c2cd` | main | 32,944,434,877 | 3.020 | [json](history/2026-10-23-148472c2cdb0.json) |
| 2026-10-22T09:19:15Z | `148472c2cd` | main | 32,948,490,800 | 2.785 | [json](history/2026-10-22-148472c2cdb0.json) |
| 2026-10-21T09:18:17Z | `148472c2cd` | main | 32,944,599,759 | 3.076 | [json](history/2026-10-21-148472c2cdb0.json) |
| 2026-10-20T09:18:44Z | `4fca791aa7` | main | 32,689,556,132 | 3.135 | [json](history/2026-10-20-4fca791aa730.json) |
| 2026-10-19T09:42:12Z | `4fca791aa7` | main | 32,690,856,642 | 2.491 | [json](history/2026-10-19-4fca791aa730.json) |
| 2026-10-18T08:41:01Z | `f9a96b20cf` | main | 32,474,433,787 | 2.653 | [json](history/2026-10-18-f9a96b20cf4a.json) |
