With the functions in this header, all statistics about the allocations can be queried.

### `size_t lsan_getTotalMallocs()`
Returns the total count of allocations ever registered by the sanitizer.

### `size_t lsan_getTotalBytes()`
Returns the total count of allocated bytes ever registered by the sanitizer.

### `size_t lsan_getTotalFrees()`
Returns the total count of freed objects that were previously registered by the sanitizer.

### `size_t lsan_getCurrentMallocCount()`
Returns the count of the currently allocated objects registered by the sanitizer.

### `size_t lsan_getCurrentByteCount()`
Returns the count of the currently allocated bytes registered by the sanitizer.

### `size_t lsan_getMallocPeek()`
Returns the highest count of objects in the heap at the same time.

### `size_t lsan_getBytePeek()`
Returns the highest count of bytes in the heap at the same time.

### `void lsan_printFStats()`
Abbreviation for [`lsan_printFragmentationStats()`][3].

> [!NOTE]
> Added in version **1.2**.

### `void lsan_printFragmentationStats()`
Prints the statistics of the memory fragmentation. The bar has a size of 100 characters, it can be
adjusted by using [`lsan_printFragmentationWithWidth(size_t)`][4]. The output stream defined by
[`LSAN_PRINT_COUT`][2] is used for the printing. The byte amounts are printed human-readable if
[`LSAN_HUMAN_PRINT`][5] is set to `true`.  
This function already checks for the availability of the memory statistics using [`LSAN_STATS_ACTIVE`][1]
and guarantees to _not_ crash the program, even in the case th memory fragmentation statistics are unavailable.

> [!TIP]
> **Example**:
> ```
> Stats of the memory fragmentation so far:
> 97587 objects in the heap, peek 120463, 415640 deleted objects.
> 
> 5.49 MiB currently used, peek 7.25 MiB.
> [=...................................................=....======.....====.==========================.] of 13.55 MiB total
> 
> 97587 objects currently in the heap, peek 120463 objects.
> [=.=.=.=..=.===..============.........=========.=====================================================] of 122854 objects total
> ```

> [!NOTE]
> Added in version **1.2**.

### `void lsan_printFStatsWithWidth(size_t)`
Abbreviation for [`lsan_printFragmentationStatsWithWidth(size_t)`][4].

> [!NOTE]
> Added in version **1.2**.

### `void lsan_printFragmentationStatsWithWidth(size_t)`
Prints the statistics of the memory fragmentation. The size of the bar is specified by the given argument.
The output stream defined by [`LSAN_PRINT_COUT`][2] is used for the printing. The byte amounts are printed 
human-readable if [`LSAN_HUMAN_PRINT`][5] is set to `true`.  
This function already checks for the availability of the memory fragmentation statistics using [`LSAN_STATS_ACTIVE`][1]
and guarantees to not crash the program, even in the case the memory fragmentation statistics are unavailable.

> [!TIP]
> **Example** with a width of `65`:
> ```
> Stats of the memory fragmentation so far:
> 97587 objects in the heap, peek 120463, 415640 deleted objects.
> 
> 5.49 MiB currently used, peek 7.25 MiB.
> [=....................................====...=====================] of 13.55 MiB total
> 
> 97587 objects currently in the heap, peek 120463 objects.
> [===.=..=..========......======.==================================] of 122854 objects total
> ```

> [!NOTE]
> Added in version **1.2**.

### `void lsan_printStats()`
Prints the statistics of the allocations. The bar has a size of 100 characters, it can be adjusted by
using [`lsan_printStatsWithWidth(size_t)`][7]. The output stream defined by [`LSAN_PRINT_COUT`][2]
is used for the printing. The byte amounts are printed human-readable if [`LSAN_HUMAN_PRINT`][5]
is set to `true`.  
This function already checks for the availability of the memory statistics using [`LSAN_STATS_ACTIVE`][1]
and guarantees to _not_ crash the program, even in the case the memory statistics are unavailable.

> [!TIP]
> **Example**:
> ```
> Stats of the memory usage so far:
> 297 objects in the heap, peek 661, 485 deleted objects.
> 
> 7.72 MiB currently used, peek 7.72 MiB.
> [====================================================================================================] of 7.72 MiB peek
> 
> 297 objects currently in the heap, peek 661 objects.
> [=============================================.......................................................] of 661 objects peek
> ```

### `void lsan_printStatsWithWidth(size_t)`
Prints the statistics of the allocations. The size of the bar is specified by the given argument. The output
stream defined by [`LSAN_PRINT_COUT`][2] is used for the printing. The byte amounts are printed
human-readable if [`LSAN_HUMAN_PRINT`][5] is set to `true`.  
This function already checks for the availability of the memory statistics using [`LSAN_STATS_ACTIVE`][1] 
and guarantees to _not_ crash the program, even in the case the memory statistics are unavailable.

> [!TIP]
> **Example** with a width of `65`:
> ```
> Stats of the memory usage so far:
> 299 objects in the heap, peek 661, 565 deleted objects.
> 
> 7.72 MiB currently used, peek 7.72 MiB.
> [=================================================================] of 7.72 MiB peek
> 
> 299 objects currently in the heap, peek 661 objects.
> [==============================...................................] of 661 objects peek
> ```

[1]: Behaviour#lsan_stats_active
[2]: Behaviour#lsan_print_cout
[3]: #void-lsan_printfragmentationstats
[4]: #void-lsan_printfragmentationstatswithwidthsize_t
[5]: Behaviour#lsan_human_print
[7]: #void-lsan_printstatswithwidthsize_t