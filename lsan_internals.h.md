> [!IMPORTANT]
> All the variables defined in this header are deprecated since version **1.11**. _This entire header will be removed
> with version **2** of this sanitizer._  
> Please use the [environment variables][1] instead.

Using the variables defined in this header, the behaviour of the sanitizer can be adjusted.

### `extern bool __lsan_humanPrint`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_HUMAN_PRINT`][2].

If this value is set to `true`, the byte amounts are printed in a human friendly way.  
Defaults to `true`.

### `extern bool __lsan_printCout`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_PRINT_COUT`][3].

If this value is set to `true`, normal messages are printed to the standard output stream. Otherwise,
the standard error stream is also used for normal messages.  
Defaults to `false`.

> [!NOTE]
> Added in version **1.1**.

### `extern bool __lsan_printFormatted`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_PRINT_FORMATTED`][4].

If this value is set to `true`, ANSI escape codes are used to format the output of this sanitizer.
Otherwise, the output is not formatted using escape codes.  
Defaults to `true`.

> [!NOTE]
> Added in version **1.1**.

### `extern bool __lsan_printLicense`
> [!WARNING]
> **_Deprecated_** since version 1.8: This option is no longer supported.  
> _Will be removed in version 2_.

If this value is set to `true`, the license information is printed upon normal termination of the
program.

> [!NOTE]
> Added in version **1.1**.

### `extern bool __lsan_printWebsite`
> [!WARNING]
> **_Deprecated_** since version 1.8: This option is no longer supported.  
> _Will be removed in version 2_.

If this value is set to `true`, the link to the home page of the LeakSanitizer is printed.

> [!NOTE]
> Added in version **1.4**.

### `extern bool __lsan_invalidCrash`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_INVALID_CRASH`][5].

If this value is set to `true`, the program is terminated when doing something invalid regarding the 
memory management.  
Defaults to `true`.

### `extern bool __lsan_invalidFree`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_INVALID_FREE`][6].

If this value is set to `true`, the freed pointers are checked for whether they have previously been
allocated using the sanitizer. If a pointer which is unknown to the sanitizer is freed, a warning
or a termination is issued, according to the value [`__lsan_invalidCrash`](#extern-bool-__lsan_invalidcrash).
Freeing a `null` pointer is _not_ checked by this flag, but by [`__lsan_freeNull`](#extern-bool-__lsan_freenull).  
Defaults to `false`.

### `extern bool __lsan_freeNull`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_FREE_NULL`][7].

If this value is set to `true`, a warning is issued when a `null` pointer is freed. It does not cause
a termination of the program, regardless of [`__lsan_invalidCrash`](#extern-bool-__lsan_invalidcrash).  
Defaults to `false`.

### `extern bool __lsan_zeroAllocation`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_ZERO_ALLOCATION`][8].

If this value is set to `true`, a warning is issued when zero bytes are allocated. It does not cause a termination of
the program, regardless of [`__lsan_invalidCrash`](#extern-bool-__lsan_invalidcrash).  
Defaults to `false`.

> [!NOTE]
> Added in version **1.8**.

### `extern bool __lsan_trackMemory`
> [!WARNING]
> **_Deprecated_** since version 1.5: replaced by [`__lsan_statsActive`](#extern-bool-__lsan_statsactive).  
> _Will be removed in version 2_.

If this value is set to `true`, the memory fragmentation can be analyzed. It should be set at the very
beginning of the program in order to get realistic results.  
Defaults to `false`.

> [!NOTE]
> Added in version **1.2**.

### `extern bool __lsan_statsActive`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_STATS_ACTIVE`][9].

If this value is set to `true`, the memory allocation statistics can be analyzed.

It should be set at the very beginning of the program in order to get realistic results.  
Defaults to `false`.

> [!NOTE]
> Added in version **1.5**.

### `extern bool __lsan_printExitPoint`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_PRINT_EXIT_POINT`][10].

If this value is set to `true`, a callstack of the exit point is printed upon regular termination.

Defaults to `false`.

> [!NOTE]
> Added in version **1.7**.

### `extern bool __lsan_printBinaries`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_PRINT_BINARIES`][11].

If this value is set to `true` the name of the binary file a given callstack frame comes from is
printed as well.

Defaults to `true`.

> [!NOTE]
> Added in version **v1.8**.

### `extern bool __lsan_printFunctions`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_PRINT_FUNCTIONS`][12].

If this value is set to `false` the function names are omitted if source file and line number information
is available.

Defaults to `true`.

> [!NOTE]
> Added in version **v1.8**.

### `extern bool __lsan_relativePaths`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_RELATIVE_PATHS`][13].

If this value is set to `true` the printed file paths are allowed to be relative paths.

Defaults to `true`.

> [!NOTE]
> Added in version **v1.8**.

### `extern size_t __lsan_leakCount`
> [!IMPORTANT]
> No longer supported.

This value defines the count of leaks that are printed at the exit of the program. If more leaks are detected,
the first leaks are printed and a message about the truncation is also printed.  
Defaults to `100`.

> [!NOTE]
> Added in version **1.3**.

### `extern size_t __lsan_callstackSize`
> [!IMPORTANT]
> Superseded by the environment variable [`LSAN_CALLSTACK_SIZE`][14].

This value defines the number of functions that are printed in a callstack. If there are more functions in such
a callstack a message about the truncation is printed.  
Defaults to `20`.

> [!NOTE]
> Added in version **1.3**.

### `extern size_t __lsan_firstPartyThreshold`
> [!IMPORTANT]
> No longer supported.

This value defines the number of first party frames upon which callstacks are considered to be first party.

Up to this amount of frames callstacks are considered to be user initiated.  
Defaults to `3`.

> [!NOTE]
> Added in version **1.7**.

### `extern const char * __lsan_firstPartyRegex`
> [!IMPORTANT]
> No longer supported.

This string defines the regular expression which matching binary file names are considered to be first party.

This regular expression is applied to the absolute path of the binary file names.

> [!NOTE]
> Added in version **1.8**.

[1]: Behaviour
[2]: Behaviour#lsan_human_print
[3]: Behaviour#lsan_print_cout
[4]: Behaviour#lsan_print_formatted
[5]: Behaviour#lsan_invalid_crash
[6]: Behaviour#lsan_invalid_free
[7]: Behaviour#lsan_free_null
[8]: Behaviour#lsan_zero_alloction
[9]: Behaviour#lsan_stats_active
[10]: Behaviour#lsan_print_exit_point
[11]: Behaviour#lsan_print_binaries
[12]: Behaviour#lsan_print_functions
[13]: Behaviour#lsan_relative_paths
[14]: Behaviour#lsan_callstack_size