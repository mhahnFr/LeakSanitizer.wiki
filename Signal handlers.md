The LeakSanitizer adds a few signal handlers to your program.

### SIGUSR1
The ``SIGUSR1`` causes the current memory statistics to be printed. It shows you the amount of the currently
allocated objects and the amount of the currently allocated bytes as well as their peek values.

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

### SIGUSR2
The ``SIGUSR2`` causes the callstack of the signal handler to be print. One can easily see what the program is actually doing
using that callstack.

> **Example**:
> ```
> The current callstack:
> In: callstackSignal(int)
> at: _sigtramp + 29
> at: renderer_draw_coloured_point + 437
> at: renderer_draw_line + 192
> at: renderer_draw_core + 618
> at: renderer_draw + 109
> at: delegate_render_frame + 110
> at: do_loop_hook2 + 34
> at: __CFRUNLOOP_IS_CALLING_OUT_TO_A_TIMER_CALLBACK_FUNCTION__ + 20
> at: __CFRunLoopDoTimer + 859
> at: __CFRunLoopDoTimers + 322
> at: __CFRunLoopRun + 1871
> at: CFRunLoopRunSpecific + 462
> at: RunCurrentEventLoopInMode + 292
> at: ReceiveNextEventCommon + 584
> at: ReceiveNextEventCommon + 584
> at: _BlockUntilNextEventMatchingListInModeWithFilter + 64
> at: _DPSNextEvent + 883
> at: -[NSApplication(NSEvent) _nextEventMatchingEventMask:untilDate:inMode:dequeue:] + 1352
> at: -[NSApplication run] + 658
> at: mlx_loop + 153
> at: onApplicationFinishedLaunching + 393
> at: main + 109
> at: start + 1
> ```

### SIGSEGV and SIGBUS
Upon receipt of a memory violation signal, the program is terminated and the callstack of the violation is printed.
The faulty address is also printed.

> **Example**:
> ```
> Segmentation fault on address 0x20!
> In: _sigtramp + 29
> at: generate_read_file + 222
> at: generate_parse_arguments + 25
> at: main + 47
> at: start + 1
> 
> libc++abi.dylib: terminating
> ```
