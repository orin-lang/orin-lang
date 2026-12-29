# Orin benchmark history

Written by `.github/workflows/bench.yml` (nightly and manual runs on `main`); one JSON file per run in [`history/`](history/), charts rendered by `tooling/benchmarks` (`bench-report render`, no external services). The same data as a stand-alone page: [`report.html`](report.html). Metrics and methodology: `docs/benchmarks.md` on `main`. Do not edit this branch by hand.

70 runs, 2026-10-18 to 2026-12-29. Latest: [`148472c2cd`](https://github.com/orin-lang/orin-lang/commit/148472c2cdb025d701598706b95f6b90f7f7fa44).

Instruction counts are the regression metric: they are deterministic for single-threaded programs, while wall time on a shared runner moves by 10-25 % between identical binaries.

![Orin to C wall-time ratio per benchmark over time](charts/ratio_wall.svg)

![Orin to C executed-instruction ratio per benchmark over time](charts/ratio_instructions.svg)

![Self-compile instructions and wall time over time](charts/selfcompile.svg)

![Parallel speedup by worker threads](charts/parallel.svg)

## Latest run


Commit `148472c2cd` (main), 2026-12-29T12:11:23Z. Machine: AMD EPYC 7763 64-Core Processor, 4 cores, 15.6 GiB, Linux-7.0.0-1024-azure-x86_64-with-glibc2.43. Runs per cell: 5 (median after one warm-up).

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
| appends | 0.009 (0.009-0.009) | 0.008 (0.008-0.008) | 0.005 (0.005-0.005) | 0.012 (0.011-0.015) | 0.075 (0.072-0.090) | 0.005 (0.004-0.005) |
| bintrees | 0.410 (0.406-0.411) | 0.397 (0.393-0.404) | 1.019 (1.016-1.023) | 1.291 (1.286-1.295) | 0.331 (0.325-0.338) | 1.188 (1.178-1.210) |
| bytesstr | 0.038 (0.037-0.038) | 0.034 (0.033-0.035) | 0.028 (0.027-0.028) | 0.008 (0.008-0.012) | 0.097 (0.095-0.102) | 0.037 (0.037-0.037) |
| fib | 0.330 (0.330-0.334) | 0.334 (0.333-0.334) | 0.177 (0.176-0.177) | 0.597 (0.596-0.599) | 0.421 (0.419-0.438) | 0.294 (0.294-0.296) |
| html | 0.159 (0.159-0.162) | 0.148 (0.146-0.150) | 0.160 (0.160-0.163) | 0.237 (0.232-0.243) | n/a | n/a |
| html_hand | 0.125 (0.125-0.127) | 0.112 (0.110-0.112) | n/a | n/a | n/a | n/a |
| http_parse | 0.124 (0.124-0.127) | 0.107 (0.106-0.107) | n/a | n/a | n/a | n/a |
| mapfreq | 0.156 (0.156-0.158) | 0.157 (0.156-0.158) | 0.075 (0.074-0.077) | 0.116 (0.114-0.117) | n/a | n/a |
| mutres | 0.167 (0.167-0.169) | 0.101 (0.101-0.103) | 0.037 (0.037-0.037) | 0.045 (0.044-0.045) | 0.083 (0.081-0.091) | 0.038 (0.038-0.038) |
| nbody | 0.083 (0.083-0.083) | 0.079 (0.078-0.079) | 0.073 (0.073-0.074) | 0.087 (0.087-0.088) | n/a | n/a |
| pqueue | 0.145 (0.144-0.145) | 0.125 (0.125-0.126) | 0.073 (0.072-0.073) | 0.201 (0.198-0.204) | 0.250 (0.243-0.269) | 0.089 (0.089-0.090) |
| qsort_func | 0.217 (0.216-0.218) | 0.218 (0.218-0.219) | 0.185 (0.184-0.185) | 0.388 (0.383-0.394) | n/a | n/a |
| qsort_inplace | 0.111 (0.110-0.111) | 0.109 (0.109-0.110) | 0.086 (0.086-0.087) | 0.122 (0.106-0.128) | n/a | n/a |
| sieve | 0.115 (0.113-0.116) | 0.119 (0.118-0.121) | 0.098 (0.097-0.102) | 0.383 (0.311-0.429) | 0.167 (0.163-0.172) | 0.104 (0.103-0.108) |
| sortedmap | 0.247 (0.246-0.249) | 0.253 (0.251-0.254) | n/a | n/a | n/a | n/a |
| streams | 0.139 (0.136-0.155) | 0.108 (0.107-0.111) | n/a | n/a | n/a | n/a |
| strings | 0.077 (0.076-0.077) | 0.074 (0.074-0.075) | 0.074 (0.074-0.074) | 0.071 (0.070-0.083) | 0.242 (0.227-0.246) | 0.032 (0.031-0.033) |
| tasks | 3.949 (3.849-4.138) | 3.881 (3.805-3.956) | n/a | n/a | n/a | n/a |
| url | 0.337 (0.333-0.340) | 0.303 (0.302-0.304) | n/a | n/a | n/a | n/a |
| wordfreq | 0.127 (0.125-0.128) | 0.127 (0.126-0.128) | 0.113 (0.111-0.121) | 0.118 (0.117-0.119) | n/a | n/a |

### Ratio to C (wall-time median; lower is better, 1.00x = as fast as C)

| benchmark | Orin C/C | Orin LLVM/C | Go/C | Java/C | Rust/C |
|---|---:|---:|---:|---:|---:|
| appends | 1.95x | 1.61x | 2.47x | 16.03x | 0.96x |
| bintrees | 0.40x | 0.39x | 1.27x | 0.32x | 1.17x |
| bytesstr | 1.37x | 1.22x | 0.31x | 3.52x | 1.35x |
| fib | 1.87x | 1.89x | 3.38x | 2.38x | 1.66x |
| html | 1.00x | 0.92x | 1.48x | n/a | n/a |
| html_hand | n/a | n/a | n/a | n/a | n/a |
| http_parse | n/a | n/a | n/a | n/a | n/a |
| mapfreq | 2.07x | 2.08x | 1.54x | n/a | n/a |
| mutres | 4.49x | 2.71x | 1.20x | 2.22x | 1.01x |
| nbody | 1.13x | 1.07x | 1.19x | n/a | n/a |
| pqueue | 1.99x | 1.73x | 2.77x | 3.44x | 1.23x |
| qsort_func | 1.18x | 1.18x | 2.10x | n/a | n/a |
| qsort_inplace | 1.28x | 1.26x | 1.41x | n/a | n/a |
| sieve | 1.17x | 1.21x | 3.89x | 1.70x | 1.06x |
| sortedmap | n/a | n/a | n/a | n/a | n/a |
| streams | n/a | n/a | n/a | n/a | n/a |
| strings | 1.04x | 1.00x | 0.96x | 3.27x | 0.43x |
| tasks | n/a | n/a | n/a | n/a | n/a |
| url | n/a | n/a | n/a | n/a | n/a |
| wordfreq | 1.13x | 1.13x | 1.05x | n/a | n/a |

### CPU time (user + sys, median s) and peak RSS (MiB)

| benchmark | orin CPU | llvm CPU | c CPU | go CPU | java CPU | rust CPU | orin RSS | llvm RSS | c RSS | go RSS | java RSS | rust RSS |
|---|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|---:|
| appends | 0.009 | 0.007 | 0.004 | 0.017 | 0.110 | 0.004 | 4.8 | 5.1 | 4.8 | 9.0 | 48.1 | 5.2 |
| bintrees | 0.410 | 0.396 | 1.019 | 2.805 | 0.383 | 1.188 | 17.7 | 17.9 | 9.6 | 12.3 | 301.2 | 10.1 |
| bytesstr | 0.038 | 0.033 | 0.027 | 0.013 | 0.118 | 0.037 | 11.7 | 11.9 | 11.6 | 6.3 | 104.6 | 5.1 |
| fib | 0.330 | 0.333 | 0.176 | 0.599 | 0.435 | 0.293 | 1.6 | 1.9 | 1.5 | 1.7 | 38.8 | 2.1 |
| html | 0.159 | 0.147 | 0.159 | 0.315 | n/a | n/a | 3.9 | 4.2 | 2.1 | 7.6 | n/a | n/a |
| html_hand | 0.125 | 0.111 | n/a | n/a | n/a | n/a | 2.7 | 2.9 | n/a | n/a | n/a | n/a |
| http_parse | 0.124 | 0.107 | n/a | n/a | n/a | n/a | 1.8 | 1.9 | n/a | n/a | n/a | n/a |
| mapfreq | 0.156 | 0.156 | 0.075 | 0.130 | n/a | n/a | 11.2 | 11.5 | 5.0 | 7.5 | n/a | n/a |
| mutres | 0.167 | 0.101 | 0.037 | 0.045 | 0.114 | 0.038 | 1.6 | 1.8 | 1.5 | 1.8 | 39.1 | 2.1 |
| nbody | 0.083 | 0.078 | 0.073 | 0.088 | n/a | n/a | 1.9 | 2.0 | 2.0 | 1.8 | n/a | n/a |
| pqueue | 0.144 | 0.125 | 0.072 | 0.216 | 0.322 | 0.089 | 6.3 | 6.5 | 4.8 | 14.7 | 62.1 | 5.2 |
| qsort_func | 0.217 | 0.218 | 0.184 | 0.491 | n/a | n/a | 36.4 | 36.6 | 22.0 | 41.5 | n/a | n/a |
| qsort_inplace | 0.110 | 0.109 | 0.086 | 0.152 | n/a | n/a | 17.0 | 17.2 | 16.8 | 35.0 | n/a | n/a |
| sieve | 0.115 | 0.118 | 0.098 | 0.625 | 0.191 | 0.104 | 77.9 | 78.3 | 77.7 | 285.8 | 116.0 | 78.5 |
| sortedmap | 0.247 | 0.252 | n/a | n/a | n/a | n/a | 11.3 | 11.5 | n/a | n/a | n/a | n/a |
| streams | 0.138 | 0.108 | n/a | n/a | n/a | n/a | 39.8 | 40.1 | n/a | n/a | n/a | n/a |
| strings | 0.076 | 0.074 | 0.074 | 0.090 | 0.460 | 0.032 | 46.3 | 46.5 | 34.8 | 21.4 | 139.3 | 20.1 |
| tasks | 4.740 | 4.614 | n/a | n/a | n/a | n/a | 14.2 | 14.5 | n/a | n/a | n/a | n/a |
| url | 0.337 | 0.302 | n/a | n/a | n/a | n/a | 6.5 | 6.7 | n/a | n/a | n/a | n/a |
| wordfreq | 0.127 | 0.127 | 0.112 | 0.121 | n/a | n/a | 2.4 | 2.6 | 1.9 | 6.5 | n/a | n/a |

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
| parallel_collatz | 1 | 0.488 (0.483-0.489) | 0.488 | 1.00x | 100 % | 1.00x | same |
| parallel_collatz | 2 | 0.287 (0.287-0.288) | 0.520 | 1.70x | 85 % | 1.06x | same |
| parallel_collatz | 4 | 0.180 (0.178-0.181) | 0.602 | 2.71x | 68 % | 1.23x | same |
| streams_parallel | 1 | 0.495 (0.493-0.495) | 0.494 | 1.00x | 100 % | 1.00x | same |
| streams_parallel | 2 | 0.260 (0.259-0.261) | 0.496 | 1.90x | 95 % | 1.00x | same |
| streams_parallel | 4 | 0.173 (0.173-0.175) | 0.621 | 2.86x | 71 % | 1.26x | same |

Speedup = wall(1 thread) / wall(n); efficiency = speedup / n. CPU time that grows with n is overhead or oversubscription (more threads than free cores).

### Self-compile (orin2 compiles compiler/main.or)

| wall s (min-max) | CPU s | peak RSS MiB | instructions | output identical to stage2.c |
|---:|---:|---:|---:|---|
| 2.835 (2.820-3.070) | 5.168 | 427.0 | 32,508,481,731 | yes |


## All runs

| date | commit | ref | self-compile instructions | self-compile wall s | file |
|---|---|---|---:|---:|---|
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
