# ZTSniff Bootstrap Sequence
The sequence of events that the ZTSniff core takes at start-up are summarised below:

1. Setup communication queues for basic I/O
2. Load plugins into memory
3. Setup resources for each plugin:
  1. Create PCap context and apply compiled BPF filter
  2. Create ASyncQueue for thread pair communication
  3. Threads created and started. Capturing thread first, Process thread next
4. Load UI Framework. Wait for confirmation from user before switching from console to UI
5. Setup key bindings for built-in commands
6. Enter ZTSniff main loop

## Setup communication queues for basic I/O
The ZTSniff Core provides two functions that offer `printf()`-like functionality, but using
an asynchronous queue to act as a buffer. The library functions "print" onto the queue and a thread dedicated to servicing a single stream will read the line from the queue and output in a manner appropriate for the loaded UI plugin.

```c
void ztprint(char *tag, char *f, ...)
```
**ztprint()** works just like the standard printf() function, except the first parameter is a short tag to prefix the output with.

Example:
```c
ztprint(" ZT-IO ", "Framework initialisation finished successfully\n");
```
The above code comes from the UI loading code and is a simple example with no format string parameters.

```c
ztprint(MYTAG,"M-SEARCH|%s|%s\n",
			ssdp_shorten_urn_type(line[1]),
			ssdp_shorten_urn_class(line[1]));
```

## Load plugins into memory
## Setup resources for each plugin:
### Create PCap context and apply compiled BPF filter
### Create ASyncQueue for thread pair communication
### Threads created and started. Capturing thread first, Process thread next
## Load UI Framework
## Wait for confirmation from user before switching from console to UI
## Setup key bindings for built-in commands
## Enter ZTSniff main loop