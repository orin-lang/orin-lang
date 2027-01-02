# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

74 runs, 2026-10-18 to 2027-01-02. Latest: [`148472c2cd`](https://github.com/orin-lang/orin-lang/commit/148472c2cdb025d701598706b95f6b90f7f7fa44).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `148472c2cd` (main), 2027-01-02T11:13:50Z. Machine: AMD EPYC 9V74 80-Core Processor, 4 cores, 15.6 GiB, Linux-7.0.0-1024-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

<details><summary>Tool versions</summary>

- cc: `cc (Ubuntu 15.2.0-16ubuntu1) 15.2.0`
- clang: `Ubuntu clang version 21.1.8 (6ubuntu1)`
- go: `go version go1.24.13 linux/amd64`
- java: `openjdk version "21.0.13.1" 2026-11-17 LTS`
- python: `3.14.4`
- rustc: `rustc 1.101.0 (4fe83d837 2026-12-22)`
- valgrind: `valgrind-3.26.0`

</details>

### Wall time, seconds (median; min-max)

| benchmark | Orin (C backend) | Orin (LLVM backend) | C | Go | Java | Rust |
|---|---:|---:|---:|---:|---:|---:|
| appends | 0.007 (0.007-0.007) | 0.006 (0.006-0.006) | 0.004 (0.004-0.004) | 0.009 (0.007-0.010) | 0.066 (0.057-0.068) | 0.003 (0.003-0.003) |
| bintrees | 0.319 (0.317-0.321) | 0.318 (0.314-0.321) | 0.805 (0.800-0.817) | 0.965 (0.959-0.977) | 0.276 (0.274-0.278) | 0.950 (0.945-0.951) |
| bytesstr | 0.032 (0.031-0.032) | 0.028 (0.027-0.028) | 0.017 (0.017-0.029) | 0.009 (0.007-0.009) | 0.079 (0.076-0.096) | 0.033 (0.032-0.034) |
| fib | 0.274 (0.274-0.274) | 0.290 (0.289-0.290) | 0.134 (0.133-0.135) | 0.515 (0.513-0.516) | 0.322 (0.319-0.329) | 0.238 (0.237-0.240) |
| html | 0.121 (0.121-0.122) | 0.106 (0.105-0.108) | 0.133 (0.133-0.134) | 0.181 (0.172-0.190) | n/a | n/a |
| html_hand | 0.100 (0.100-0.101) | 0.084 (0.083-0.087) | n/a | n/a | n/a | n/a |
| http_parse | 0.092 (0.092-0.092) | 0.077 (0.077-0.077) | n/a | n/a | n/a | n/a |
| mapfreq | 0.121 (0.120-0.121) | 0.120 (0.119-0.123) | 0.064 (0.063-0.065) | 0.088 (0.088-0.089) | n/a | n/a |
| mutres | 0.140 (0.140-0.140) | 0.088 (0.088-0.088) | 0.032 (0.032-0.032) | 0.036 (0.036-0.037) | 0.071 (0.066-0.073) | 0.033 (0.033-0.034) |
| nbody | 0.070 (0.069-0.070) | 0.064 (0.064-0.065) | 0.064 (0.064-0.064) | 0.072 (0.071-0.073) | n/a | n/a |
| pqueue | 0.125 (0.123-0.126) | 0.103 (0.103-0.103) | 0.061 (0.060-0.062) | 0.163 (0.160-0.164) | 0.202 (0.195-0.209) | 0.075 (0.075-0.075) |
| qsort_func | 0.183 (0.179-0.188) | 0.182 (0.181-0.189) | 0.162 (0.161-0.162) | 0.308 (0.304-0.333) | n/a | n/a |
| qsort_inplace | 0.097 (0.096-0.105) | 0.107 (0.103-0.108) | 0.075 (0.075-0.076) | 0.113 (0.096-0.115) | n/a | n/a |
| sieve | 0.104 (0.103-0.106) | 0.108 (0.106-0.109) | 0.092 (0.091-0.094) | 0.212 (0.186-0.231) | 0.145 (0.141-0.147) | 0.095 (0.094-0.095) |
| sortedmap | 0.207 (0.206-0.208) | 0.210 (0.210-0.212) | n/a | n/a | n/a | n/a |
| streams | 0.114 (0.113-0.115) | 0.098 (0.097-0.099) | n/a | n/a | n/a | n/a |
| strings | 0.064 (0.064-0.065) | 0.063 (0.063-0.063) | 0.062 (0.062-0.062) | 0.063 (0.058-0.066) | 0.192 (0.188-0.194) | 0.025 (0.025-0.025) |
| tasks | 3.297 (3.207-3.377) | 3.252 (3.157-3.293) | n/a | n/a | n/a | n/a |
| url | 0.274 (0.271-0.287) | 0.240 (0.239-0.243) | n/a | n/a | n/a | n/a |
| wordfreq | 0.096 (0.096-0.097) | 0.097 (0.096-0.097) | 0.092 (0.092-0.092) | 0.094 (0.094-0.095) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.88x | 1.59x | 2.38x | 17.21x | 0.84x |
| bintrees | 0.40x | 0.40x | 1.20x | 0.34x | 1.18x |
| bytesstr | 1.84x | 1.60x | 0.50x | 4.57x | 1.91x |
| fib | 2.05x | 2.17x | 3.86x | 2.41x | 1.78x |
| html | 0.91x | 0.80x | 1.35x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 1.89x | 1.88x | 1.38x | n/a | n/a |
| mutres | 4.42x | 2.77x | 1.15x | 2.24x | 1.05x |
| nbody | 1.08x | 1.00x | 1.13x | n/a | n/a |
| pqueue | 2.05x | 1.70x | 2.68x | 3.32x | 1.24x |
| qsort_func | 1.13x | 1.12x | 1.91x | n/a | n/a |
| qsort_inplace | 1.28x | 1.43x | 1.50x | n/a | n/a |
| sieve | 1.13x | 1.16x | 2.29x | 1.57x | 1.03x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.04x | 1.02x | 1.02x | 3.11x | 0.40x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.04x | 1.05x | 1.02x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.007 | 0.006 | 0.004 | 0.013 | 0.089 | 0.003 | 4.8 | 5.1 | 4.8 | 8.7 | 48.2 | 5.2 |
| bintrees | 0.318 | 0.318 | 0.804 | 2.051 | 0.317 | 0.949 | 17.7 | 17.9 | 9.6 | 12.0 | 301.2 | 10.1 |
| bytesstr | 0.031 | 0.027 | 0.017 | 0.012 | 0.092 | 0.032 | 11.6 | 11.8 | 11.6 | 7.2 | 103.3 | 5.0 |
| fib | 0.274 | 0.289 | 0.133 | 0.516 | 0.333 | 0.238 | 1.6 | 1.9 | 1.5 | 1.7 | 39.0 | 2.1 |
| html | 0.121 | 0.106 | 0.133 | 0.234 | n/a | n/a | 4.0 | 4.2 | 2.1 | 7.5 | n/a | n/a |
| html_hand | 0.100 | 0.083 | n/a | n/a | n/a | n/a | 2.6 | 2.9 | n/a | n/a | n/a | n/a |
| http_parse | 0.092 | 0.077 | n/a | n/a | n/a | n/a | 1.8 | 2.0 | n/a | n/a | n/a | n/a |
| mapfreq | 0.120 | 0.120 | 0.064 | 0.098 | n/a | n/a | 11.2 | 11.5 | 5.0 | 7.2 | n/a | n/a |
| mutres | 0.139 | 0.087 | 0.031 | 0.037 | 0.093 | 0.033 | 1.6 | 1.9 | 1.5 | 1.7 | 39.2 | 2.1 |
| nbody | 0.069 | 0.064 | 0.064 | 0.073 | n/a | n/a | 1.9 | 2.0 | 1.9 | 1.7 | n/a | n/a |
| pqueue | 0.124 | 0.103 | 0.060 | 0.172 | 0.256 | 0.075 | 6.3 | 6.5 | 4.8 | 15.0 | 62.4 | 5.2 |
| qsort_func | 0.183 | 0.181 | 0.161 | 0.378 | n/a | n/a | 36.3 | 36.5 | 22.0 | 38.2 | n/a | n/a |
| qsort_inplace | 0.096 | 0.107 | 0.075 | 0.144 | n/a | n/a | 16.9 | 17.2 | 16.8 | 35.3 | n/a | n/a |
| sieve | 0.104 | 0.107 | 0.092 | 0.333 | 0.167 | 0.095 | 77.9 | 78.3 | 77.7 | 231.6 | 116.3 | 78.5 |
| sortedmap | 0.206 | 0.210 | n/a | n/a | n/a | n/a | 11.3 | 11.5 | n/a | n/a | n/a | n/a |
| streams | 0.113 | 0.097 | n/a | n/a | n/a | n/a | 39.8 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.064 | 0.063 | 0.061 | 0.083 | 0.363 | 0.025 | 46.3 | 46.5 | 34.8 | 23.6 | 139.5 | 20.1 |
| tasks | 3.894 | 3.806 | n/a | n/a | n/a | n/a | 14.2 | 14.4 | n/a | n/a | n/a | n/a |
| url | 0.273 | 0.239 | n/a | n/a | n/a | n/a | 6.5 | 6.8 | n/a | n/a | n/a | n/a |
| wordfreq | 0.096 | 0.096 | 0.092 | 0.096 | n/a | n/a | 2.3 | 2.5 | 1.9 | 6.7 | n/a | n/a |

### Executed instructions (valgrind; the regression metric)

| benchmark | Orin C | Orin LLVM | C | Orin C/C | Orin LLVM/C | note |
|---|---:|---:|---:|---:|---:|---|
| appends | 60,400,772 | 43,975,921 | 18,927,528 | 3.19x | 2.32x |  |
| bintrees | 4,217,620,672 | 4,213,208,672 | 11,630,513,653 | 0.36x | 0.36x |  |
| bytesstr | 349,647,302 | 259,442,214 | 103,926,345 | 3.36x | 2.50x |  |
| fib | 3,200,259,974 | 2,342,472,695 | 2,780,168,191 | 1.15x | 0.84x |  |
| html | 1,578,539,881 | 1,381,614,309 | 1,521,579,763 | 1.04x | 0.91x |  |
| html_hand | 1,201,359,492 | 981,755,142 | n/a | n/a | n/a |  |
| http_parse | 1,466,351,718 | 1,315,702,540 | n/a | n/a | n/a |  |
| mapfreq | 1,013,672,036 | 996,589,606 | 681,408,460 | 1.49x | 1.46x |  |
| mutres | 2,280,222,503 | 1,420,196,665 | 267,649,004 | 8.52x | 5.31x |  |
| nbody | 655,257,772 | 768,199,227 | 386,175,925 | 1.70x | 1.99x |  |
| pqueue | 1,345,424,537 | 1,321,812,594 | 359,470,959 | 3.74x | 3.68x |  |
| qsort_func | 1,321,582,619 | 1,278,327,861 | 1,064,640,746 | 1.24x | 1.20x |  |
| qsort_inplace | 609,054,444 | 521,084,133 | 275,674,911 | 2.21x | 1.89x |  |
| sieve | 423,203,478 | 451,732,608 | 161,705,202 | 2.62x | 2.79x |  |
| sortedmap | 1,332,999,881 | 1,338,880,696 | n/a | n/a | n/a |  |
| streams | 1,207,160,843 | 1,173,803,239 | n/a | n/a | n/a |  |
| strings | 653,262,663 | 578,559,505 | 734,241,667 | 0.89x | 0.79x |  |
| tasks | n/a | n/a | n/a | n/a | n/a | llvm skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits; orin skipped: multi-threaded (20,000 tasks, channels): valgrind serialises threads, so the count would include scheduler waits |
| url | 4,188,201,883 | 4,071,298,898 | n/a | n/a | n/a |  |
| wordfreq | 758,664,559 | 707,702,438 | 864,991,540 | 0.88x | 0.82x |  |

### Parallel speedup (std:task; worker threads = first argument of the program)

| benchmark | threads | wall s (min-max) | CPU s (user+sys) | speedup | efficiency | CPU vs 1 thread | output |
|---|---:|---:|---:|---:|---:|---:|---|
| parallel_collatz | 1 | 0.411 (0.410-0.412) | 0.410 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.243 (0.242-0.243) | 0.438 | 1.69x | 85 % | 1.07x | same |
| parallel_collatz | 4 | 0.149 (0.149-0.149) | 0.501 | 2.76x | 69 % | 1.22x | same |
| streams_parallel | 1 | 0.427 (0.424-0.429) | 0.427 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.222 (0.221-0.223) | 0.424 | 1.93x | 96 % | 0.99x | same |
| streams_parallel | 4 | 0.149 (0.149-0.151) | 0.536 | 2.86x | 72 % | 1.25x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.557 (2.541-2.567) | 4.430 | 427.2 | 32,508,776,754 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
| 2027-01-02T11:13:50Z | `148472c2cd` | main | 32,508,776,754 | 2.557 | [json](history/2027-01-02-148472c2cdb0.json) |
| 2027-01-01T12:18:37Z | `148472c2cd` | main | 32,508,445,734 | 3.000 | [json](history/2027-01-01-148472c2cdb0.json) |
| 2026-12-31T12:07:23Z | `148472c2cd` | main | 32,507,345,331 | 2.743 | [json](history/2026-12-31-148472c2cdb0.json) |
| 2026-12-30T11:42:24Z | `148472c2cd` | main | 32,508,666,136 | 2.701 | [json](history/2026-12-30-148472c2cdb0.json) |
| 2026-12-29T12:11:23Z | `148472c2cd` | main | 32,508,481,731 | 2.835 | [json](history/2026-12-29-148472c2cdb0.json) |
| 2026-12-28T12:54:44Z | `148472c2cd` | main | 32,509,458,748 | 2.194 | [json](history/2026-12-28-148472c2cdb0.json) |
| 2026-12-27T11:06:18Z | `148472c2cd` | main | 32,508,470,598 | 2.146 | [json](history/2026-12-27-148472c2cdb0.json) |
| 2026-12-26T10:57:01Z | `148472c2cd` | main | 32,508,538,193 | 2.137 | [json](history/2026-12-26-148472c2cdb0.json) |
| 2026-12-25T11:33:33Z | `148472c2cd` | main | 32,508,361,392 | 3.484 | [json](history/2026-12-25-148472c2cdb0.json) |
| 2026-12-24T11:20:04Z | `148472c2cd` | main | 32,509,409,657 | 2.705 | [json](history/2026-12-24-148472c2cdb0.json) |
| 2026-12-23T11:20:10Z | `148472c2cd` | main | 32,508,778,174 | 2.382 | [json](history/2026-12-23-148472c2cdb0.json) |
| 2026-12-22T11:07:51Z | `148472c2cd` | main | 32,508,874,155 | 2.245 | [json](history/2026-12-22-148472c2cdb0.json) |
| 2026-12-21T11:36:40Z | `148472c2cd` | main | 32,508,805,728 | 2.125 | [json](history/2026-12-21-148472c2cdb0.json) |
| 2026-12-20T10:02:36Z | `148472c2cd` | main | 32,508,900,904 | 2.257 | [json](history/2026-12-20-148472c2cdb0.json) |
| 2026-12-19T10:01:13Z | `148472c2cd` | main | 32,508,336,567 | 2.720 | [json](history/2026-12-19-148472c2cdb0.json) |
| 2026-12-18T10:27:36Z | `148472c2cd` | main | 32,508,968,934 | 2.624 | [json](history/2026-12-18-148472c2cdb0.json) |
| 2026-12-17T11:00:06Z | `148472c2cd` | main | 32,509,127,649 | 2.944 | [json](history/2026-12-17-148472c2cdb0.json) |
| 2026-12-16T15:13:29Z | `148472c2cd` | main | 32,507,932,093 | 2.468 | [json](history/2026-12-16-148472c2cdb0.json) |
| 2026-12-14T20:31:14Z | `148472c2cd` | main | 32,507,502,465 | 2.254 | [json](history/2026-12-14-148472c2cdb0.json) |
| 2026-12-13T19:00:01Z | `148472c2cd` | main | 32,508,524,407 | 2.840 | [json](history/2026-12-13-148472c2cdb0.json) |
| 2026-12-12T19:27:04Z | `148472c2cd` | main | 32,509,472,483 | 2.871 | [json](history/2026-12-12-148472c2cdb0.json) |
| 2026-12-11T20:36:03Z | `148472c2cd` | main | 32,508,265,577 | 2.033 | [json](history/2026-12-11-148472c2cdb0.json) |
| 2026-12-10T19:20:46Z | `148472c2cd` | main | 32,509,172,587 | 2.708 | [json](history/2026-12-10-148472c2cdb0.json) |
| 2026-12-09T17:45:38Z | `148472c2cd` | main | 32,509,201,549 | 2.503 | [json](history/2026-12-09-148472c2cdb0.json) |
| 2026-12-08T15:18:36Z | `148472c2cd` | main | 32,508,343,059 | 2.586 | [json](history/2026-12-08-148472c2cdb0.json) |
| 2026-12-07T14:45:01Z | `148472c2cd` | main | 32,507,332,265 | 1.943 | [json](history/2026-12-07-148472c2cdb0.json) |
| 2026-12-06T13:00:11Z | `148472c2cd` | main | 32,508,955,358 | 2.433 | [json](history/2026-12-06-148472c2cdb0.json) |
| 2026-12-05T13:03:45Z | `148472c2cd` | main | 32,507,449,394 | 2.340 | [json](history/2026-12-05-148472c2cdb0.json) |
| 2026-12-04T05:11:54Z | `148472c2cd` | main | 32,509,091,405 | 2.907 | [json](history/2026-12-04-148472c2cdb0.json) |
| 2026-12-03T03:37:40Z | `148472c2cd` | main | 32,508,371,412 | 2.934 | [json](history/2026-12-03-148472c2cdb0.json) |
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
