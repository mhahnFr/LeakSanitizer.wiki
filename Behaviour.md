The LeakSanitizer allows you to adjust its behaviour using a set of variables.

| Environment name             | C API name                   | Since | Description |
|------------------------------|------------------------------|-------|-------------|
| `LSAN_HUMAN_PRINT`           | `__lsan_humanPrint`          | v1.0  |             |
| `LSAN_PRINT_COUT`            | `__lsan_printCout`           | v1.1  |             |
| `LSAN_PRINT_FORMATTED`       | `__lsan_printFormatted`      | v1.1  |             |
| `LSAN_PRINT_LICENSE`         | `__lsan_printLicense`        | v1.1  |             |
| `LSAN_PRINT_WEBSITE`         | `__lsan_printWebsite`        | v1.4  |             |
| `LSAN_INVALID_CRASH`         | `__lsan_invalidCrash`        | v1.0  |             |
| `LSAN_INVALID_FREE`          | `__lsan_invalidFree`         | v1.0  |             |
| `LSAN_FREE_NULL`             | `__lsan_freeNull`            | v1.0  |             |
| `LSAN_STATS_ACTIVE`          | `__lsan_statsActive`         | v1.5  |             |
| `LSAN_PRINT_EXIT_POINT`      | `__lsan_printExitPoint`      | v1.7  |             |
| `LSAN_LEAK_COUNT`            | `__lsan_leakCount`           | v1.3  |             |
| `LSAN_CALLSTACK_SIZE`        | `__lsan_callstackSize`       | v1.3  |             |
| `LSAN_FIRST_PARTY_THRESHOLD` | `__lsan_firstPartyThreshold` | v1.7  |             |

Deprecated variables:

| Environment name           | C API name                | Since | Deprecated | Description |
|----------------------------|---------------------------|-------|------------|-------------|
| `LSAN_PRINT_STATS_ON_EXIT` | `__lsan_printStatsOnExit` | v1.0  | v1.7       |             |
| -                          | `__lsan_trackMemory`      | v1.2  | v1.5       |             |
