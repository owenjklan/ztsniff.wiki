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
Is a short snippet from the developmental SSDP Sniffer plugin, available in the `plugins/` directory of the main source tree. `MYTAG` is a `#define` of a string constant, eg. "xUPnPx", used here for the _`tag`_ parameter of calls to `ztprintf()`.

An example line of the above output would be: 

`[xUPnPx  ] M-SEARCH|U-PnP Device|MediaServer:1`;

## Load plugins into memory
Plugin files are individually parsed and loaded into memory. Plugins are essentially checked for all required symbols and a copy of the Plugin Manifest is loaded and saved into a linked list of loaded plugins.

## Setup resources for each plugin
### Create PCap context and apply compiled BPF filter
Before launch of the capture and processing threads, the core will do the work necessary to provide a LibPCap context to the capture thread. The core framework will also take the plugin's filter string, as defined in it's manifest, and compile it as a BPF (Berkley Packet Filter) program and apply that to the pcap context.

### Create ASyncQueue for thread pair communication
Both threads will also receive a handle to an asynchronous queue, known only to this thread pair. The thread management and data structures handling is done utilising the GLib 2.0 library.

### Threads created and started
Capture thread is called. Thread execution starts with the capture wrapper function, `zt_capture_stub()`, defined in ztsniff.c. The capture function can begin writing packets of interest onto the async. queue without the process thread having started.

The Process thread is launched last. It receives a handle to the async. queue (which the thread will _pop_ from), as well as a pointer to it's `zt_plugin` structure. A 'this' reference of sorts.

## Load UI Framework

## Wait for confirmation from user before switching from console to UI

## Setup key bindings for built-in commands

## Enter ZTSniff main loop
From this point the master thread will try to pop master call commands from the master communications queue. This will happen in a loop until an exit command has been received, probably from the UI threads. Using the asynchronous queue means that the master thread will be put to sleep until there is something to pop from the queue.