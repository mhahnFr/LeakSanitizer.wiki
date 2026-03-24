Here you can find all information about the LeakSanitizer as well as the documentation of the available API.

## The features
Apart from finding memory leaks this sanitizer has a few more sophisticated features:
- Crashes are caught.
- The behavior can be adjusted.
- Optional statistical bookkeeping can be queried with a **C** API.

### Behavior
The behavior of this sanitizer can be adjusted using [environment variables][1].

> [!TIP]
> **Example**:
> ```shell
> LSAN_INDIRECT_LEAKS=true ./a.out
> ```

### Statistics
The statistics can be printed automatically by setting the environment variable [`LSAN_AUTO_STATS`][4] to a valid
time interval.

Alternatively, the **C** API can be used. Activate the statistical bookkeeping by setting the environment variable
[`LSAN_STATS_ACTIVE`][5] to `true`.

Read the documentation of the full set of functions [here][2].

> [!TIP]
> **Example** of printing the statistics:
> ```C
> #include <string.h> // For strdup(...)
> 
> #include <lsan_stats.h>
> 
> int main(void) {
>     void* pointer = strdup("Example leak");
> 
>     lsan_printStats();
>     lsan_printFragmentationStats();
> }
> ```
> Execute it as follows: 
> ```shell
> LSAN_STATS_ACTIVE=true ./a.out
> ```

### Signal handlers
The following signal handlers are available:

| Signal            | Action                                                            |
|-------------------|-------------------------------------------------------------------|
| `SIGUSR1`         | Prints the current memory statistics if they have been activated. |
| `SIGUSR2`         | Prints a stacktrace where the signal was received.                |
| Any deadly signal | is caught and a stacktrace of the crash is printed.               |

Your own signal handlers take precedence. More about signal handlers [here][3].

[1]: Behaviour
[2]: lsan_stats.h
[3]: Signal-handlers
[4]: Behaviour#lsan_auto_stats
[5]: Behaviour#lsan_stats_active