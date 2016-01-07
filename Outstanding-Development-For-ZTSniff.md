# Outstanding Development for ZTSniff
As of January 2016, ZTSniff is making it's first debut on GitHub. However, it is still far from complete and this is my first project on GitHub.

The following issues are still outstanding:
## Major
* Timestamps and time info are still not implemented anywhere in the code (Yes, you read that correctly)
* Ability to read/write PCAP dump files
* Internal data storage for discovered Hosts & Services not implemented
* Callback de/registration for data events not implemented (above needs to be remedied firstly)
* Complete specification of Sniffer and UI plugin APIs
* A more concise documentation of the code base
* Utilisation of GNU autoconf/automake tools (ie. There is no './configure' functionality available, just a Makefile)

## Minor
* More consistent naming within the code base (ie. Data types are mixed between standard C and GLib data types)
* Ability for plugins to dynamically de/attach from interfaces at runtime
* Existing source modules could use some work to enhance cohesion and conciseness

# Proposed directions for development based on above points
## Timestamps
Yes, I know it seems nonsense to have a network monitoring project that pays no attention to timestamps, but understand that it was never a decision to explicitly exclude them. Much of the design and development to date has been for the purpose of getting the basic thread and plugin model developed as this is the real core of the project.

Because PCAP save files allow specification of either microsecond or nanosecond granularity, it is recommended to aim for the finer granularity offered by nanoseconds, allowing the design to work in scenarios where differences of microseconds matter.

## Internal Network Data Representation
ZTSniff's core framework will (eventually) provide an internal representation of discovered hosts and services. Hosts could be further divided into IPv4 and IPv6 hosts. The proposal for division of services currently comes down to TCP vs. UDP vs. Misc.

Rather than re-invent a data storage system with lists and trees etc. The original author has been considering the idea of utilising SQLite internally. A few perceived benefits are:
* Ability to reside entirely within memory
* The current representation of the network that has been built up can be saved to an SQLite database file for use with any of the many tools which are SQLite-aware.
* Additionaly, previously saved SQLite files could be loaded up and a ZTSniff session could be 'resumed'
* Ability to perform complicated data operations made available through the SQL engine and the well known SQL

Note that discussion of the Data Representations to date are purely theoretical at this point and there is little to no mention or infrastructure for this in the code.

## Callbacks for Data Events
It is envisioned that once a suitable internal data representation has been established, that plugins will be able to not only create and destroy entries themselves, but also register for "Data Events".

For example, the SSDP plugin is looking for Notify and Destroy methods in SSDP packets. When a Notify message comes in, the plugin will check to see if this host has spoken on the network before and, if not, create a new data entry for a host, be it IPv4 or IPv6 or possibly both. When the same host sends a Destroy message, this could indicate that a specific service is no longer available or the device itself. One observable example is enabling Media Sharing on a wifi-connected smartphone (in particular, a Samsung Galaxy S5). In this event, the plugin could destroy or mark as disabled either the host or service or both. If other plugins have taken an interest in hosts or services, they can register a 'host_change' or 'host_destroyed' callback routine to correct their own internal data structures and operations appropriately.

Once again, this discussion is purely theoretical at this stage.

## Completion of Sniffer Plugin API
The existing plugin API for sniffers focuses on the minimum requirements of load/unload and the functions that all plugins are required to supply to feed their framework-supplied Producer and Consumer threads.

Plugin code specifies a **zt_plugin** data structure that is to be named _manifest_. This structure is populated with data items for Plugin Name, BPF Filter etc as well as function pointers for required functionality. When a plugin is loaded, this structure will be sought out by the core framework and if it isn't found, or any required fields are NULL, then plugin loading will fail. NOTE: At startup, if ZTSniff fails to load ANY plugins, then execution will be aborted.

At present, aside from static informational fields, the only function pointers present are for the 'Capture' routine and the 'Process' routine. Each of these routines will be used as the start routine for a separate thread. The 'Capture' routine (Field: __f_capture_) is utilised to receive filtered packets from the PCap library, do any application-specific filtering and place any packets of interest onto an Asynchronous Queue (as provided by GLib). The 'Process' routine (Field: __f_process_) runs in it's own thread and receives a handle to the same Async. Queue that the capture routine is writing to. It pops packets of interest off the queue and from here, any data operations or reporting can be done. Ultimately, from the 'Process' routine, a plugin can do anything it wishes that a C program can do.

A mechanism is in place for plugins to communicate back with the "Master Thread". The Master thread is the original thread that existed from program launch. Once plugins are loaded, the Master goes to sleep, waiting for command messages to come from an Asynchronous Queue. This queue is currently used so that the UI framework can signal that the program is to be shut down but it is also envisioned that other services can be provided to plugins, under the management of the core framework. For example, seeing as the Producer/Consumer thread model is very basic but very useful for many processing tasks, ultimately there will be a means for plugins to request arbitrary thread pairs that come with an Async. Queue for communication purposes. When the plugin is finished, it can then signal to the core that the given thread pair can be cleaned-up and terminated.

## Completion of UI Plugin API
Rather than build the core framework around a specific UI toolkit (eg. console, Qt, Gtk etc), the User Interface is provided by a separate plugin which has it's own API. This way, plugins can request generic UI widgets, like lists, menu windows, dialog boxes etc.

## Code Base Documentation
Although far from totally devoid of (what are believed to be) useful comments, the code base could benefit from a uniform approach to documentation. Doxygen is being considered as the tool of choice at this stage and small portions of the existing header files have had their comments modified to a more Doxygen friendly format. This will be a necessity as more developers come onto the project.