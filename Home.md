Here you can find all informations about the LeakSanitizer as well as the documentation of the source code.

## The features
- Sending a ``SIGUSR1`` prints statistics of the current memory usage.
- Sending a ``SIGUSR2`` prints a callstack where the signal has been received.
- More about signal handlers [[here|Signal handlers]].

### Statistics
The statistic can be queried inside of your program, refer to the [[documentation of lsan_stats.h|lsan_stats.h]].

> **Example**:
> ```C
> #include <lsan_stats.h>
> 
> int main() {
>     void * pointer = malloc(150);
>     
>     __lsan_printStats();
>     
>     __lsan_printFragmentationStats();
> }
> ```

### Adjustments
The warnings and errors displayed by this library can also be adjusted, refer to the [[documentation of lsan_internals.h|lsan_internals.h]].

The values inside that header should be adjusted directly after startup of the program.

> **Example**:
> ```C
> #include <lsan_internals.h>
> 
> int main() {
>     __lsan_leakCount = 50;
> }
> ```

### Invalid `free`s
The LeakSanitizer can also help to find invalid `free`s.

To do so, enable the
[`__lsan_invalidFree`](https://github.com/mhahnFr/LeakSanitizer/wiki/lsan_internals.h#extern-bool-__lsan_invalidfree)
and disable the
[`__lsan_invalidCrash`](https://github.com/mhahnFr/LeakSanitizer/wiki/lsan_internals.h#extern-bool-__lsan_invalidcrash):
> ```C
> #include <lsan_internals.h>
>
> int main() {
>     __lsan_invalidFree  = true;
>     __lsan_invalidCrash = false;
> }
> ```
