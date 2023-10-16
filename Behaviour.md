The LeakSanitizer allows you to adjust its behaviour using a set of variables.

| Environment name             | C API name                   | Since | Description |
|------------------------------|------------------------------|-------|-------------|
| `LSAN_HUMAN_PRINT`           | `__lsan_humanPrint`          |       |             |
| `LSAN_PRINT_COUT`            | `__lsan_printCout`           |       |             |
| `LSAN_PRINT_FORMATTED`       | `__lsan_printFormatted`      |       |             |
| `LSAN_PRINT_LICENSE`         | `__lsan_printLicense`        |       |             |
| `LSAN_PRINT_WEBSITE`         | `__lsan_printWebsite`        |       |             |
| `LSAN_INVALID_CRASH`         | `__lsan_invalidCrash`        |       |             |
| `LSAN_INVALID_FREE`          | `__lsan_invalidFree`         |       |             |
| `LSAN_FREE_NULL`             | `__lsan_freeNull`            |       |             |
| `LSAN_STATS_ACTIVE`          | `__lsan_statsActive`         |       |             |
| `LSAN_PRINT_EXIT_POINT`      | `__lsan_printExitPoint`      |       |             |
| `LSAN_LEAK_COUNT`            | `__lsan_leakCount`           |       |             |
| `LSAN_CALLSTACK_SIZE`        | `__lsan_callstackSize`       |       |             |
| `LSAN_FIRST_PARTY_THRESHOLD` | `__lsan_firstPartyThreshold` |       |             |

Deprecated variables:

| Environment name           | C API name                | Since | Description |
|----------------------------|---------------------------|-------|-------------|
| `LSAN_PRINT_STATS_ON_EXIT` | `__lsan_printStatsOnExit` |       |             |
| -                          | `__lsan_trackMemory`      |       |             |
