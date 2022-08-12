# Welcome to the LeakSanitizer wiki!
Here you can find all informations about the LeakSanitizer as well as the documentation of the source code (coming soon).

## The features
- Sending a ``SIGUSR1`` prints statistics of the current memory usage.
- Sending a ``SIGUSR2`` prints a callstack where the signal has been received.
- More about signal handlers [[here|Signal handlers]].

The statistic can be queried inside of your program, refer to the [[documentation of ``lsan_stats.h``|lsan_stats.h]].

The warnings and errors displayed by this library can also be adjusted, refer to the [[documentation of ``lsan_internals.h``|lsan_internals.h]].

This wiki is licensed under the terms of the GPL 3.0. See [[LICENSE]] for more informations.

© Copyright 2022 [mhahnFr](https://www.github.com/mhahnFr)
