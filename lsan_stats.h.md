In this header, all statistics about the allocations can be queried.

### ``extern bool __lsan_printStatsOnExit``
Defaults to `false`. Setting it to `true` will cause the sanitizer to print the statistics upon normal
termination of the program.

### ``size_t __lsan_getTotalMallocs()``
Returns the total count of alloctions ever registered by the sanitizer.

### ``size_t __lsan_getTotalBytes()``
Returns the total count of allocated bytes ever registered by the sanitizer.

### ``size_t __lsan_getTotalFrees()``
Returns the total count of freed objects that were previously registered by the sanitizer.

### ``size_t __lsan_getCurrentMallocCount()``
Returns the count of the currently allocated objects registered by the sanitizer.

### ``size_t __lsan_getCurrentByteCount()``
Returns the count of the currently allocated bytes registered by the sanitizer.

### ``size_t __lsan_getMallocPeek()``
Returns the highest count of objects in the heap at the same time.

### ``size_t __lsan_getBytePeek()``
Returns the highest count of bytes in the heap at the same time.

### ``bool __lsan_statsAvailable()``
Returns whether the memory statistics can be queried savely. If it returns `false`, but the
memory statistics are queried regardless, the sanitizer might crash.

### ``void __lsan_printStats()``
Prints the statistics of the allocations. The bar has a size of 100 characters, it can be adjusted by
using [``__lsan_printStatsWithWidth(size_t)``](#void-__lsan_printstatswithwidthsize_t).
The output stream defined by [``__lsan_printCout``](https://github.com/mhahnFr/LeakSanitizer/wiki/lsan_internals.h#extern-bool-__lsan_printcout)
is used for the printing. The byte amounts are printed in a humanfriendly if [``__lsan_humanPrint``](https://github.com/mhahnFr/LeakSanitizer/wiki/lsan_internals.h#extern-bool-__lsan_humanprint)
is set to `true`. This function already checks for the availability of the memory statistics using the
function [``__lsan_statsAvailable()``](#bool-__lsan_statsavailable), and guarantees to _not_
crash the program, even in the case the memory statistics are unavailable.

Example:
```
Stats of the memory usage so far:
299 objects in the heap, peek 661, 525 deleted objects.

7.72 MiB currently used, peek 7.72 MiB.
[****************************************************************************************************] of 7.72 MiB peek

299 objects currently in the heap, peek 661 objects.
[**********************************************                                                      ] of 661 objects peek
```

### ``void __lsan_printStatsWithWidth(size_t)``
Prints the statistics of the allocations. The size of the bar is specified by the given argument. The output
stream defined by [``__lsan_printCout``](https://github.com/mhahnFr/LeakSanitizer/wiki/lsan_internals.h#extern-bool-__lsan_printcout)
is used for the printing. The byte amounts are printed in a humanfriendly if [``__lsan_humanPrint``](https://github.com/mhahnFr/LeakSanitizer/wiki/lsan_internals.h#extern-bool-__lsan_humanprint)
is set to `true`. This function already checks for the availability of the memory statistics using the function
[``__lsan_statsAvailable()``](#bool-__lsan_statsavailable), and guarantees to _not_ crash the program,
even in the case the memory statistics are unavailable.

Example with a width of `65`:
```
Stats of the memory usage so far:
299 objects in the heap, peek 661, 685 deleted objects.

7.72 MiB currently used, peek 7.72 MiB.
[*****************************************************************] of 7.72 MiB peek

299 objects currently in the heap, peek 661 objects.
[******************************                                   ] of 661 objects peek
```
