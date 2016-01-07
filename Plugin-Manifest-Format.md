# Plugin Manifest Format
This page provides a brief summary of the format of the Plugin Manifest that is mandatory in ALL sniffer plugins for ZTSniff. The Plugin Manifest is implemented using the `zt_plugin` structure.

## The _zt_plugin_ structure
The _zt_plugin_ structure is defined in [zt-plugin.h](https://github.com/owenjklan/ztsniff/blob/master/zt-plugin.h) as follows:

```c
    struct _zt_plugin {
        char name[ZT_PLUGIN_NAME_MAX]; /** Name of our plugin */
        char tag[ZT_PLUGIN_TAG_MAX]; /** "Tag" string for our plugin */
        char filter[ZT_PLUGIN_FILTER_MAX]; /** BPF Filter code string for our plugin */
        pcap_handler   _f_capture;  /** Address of our function to pass to pcap */
        packet_handler _f_process;  /** Address of our function to read queue that is filled by pcap thread */
        attach_handler _f_attach;   /** Address to call to service the attach request from the UI. */
    
      #ifdef _ZT_INTERNAL/** Code added only for non-plugin code, ie. The core */
        void *handle;               /** Handle used by the dynamic loader. */
        struct _zt_plugin *next;    /** List-maintenance pointer for loaded plugins */
      #endif /** _ZT_INTERNAL */
    };   /**  struct  _zt_plugin  */
    typedef struct _zt_plugin zt_plugin;
```

**name**, **tag**, and **filter** are character arrays of a fixed size. The most current values for the `ZT_PLUGIN_(NAME|TAG|FILTER)_MAX` constants can be found in [zt-plugin.h](https://github.com/owenjklan/ztsniff/blob/master/zt-plugin.h) but at the time of writing they are set to:

```c
#define ZT_PLUGIN_NAME_MAX    64
#define ZT_PLUGIN_FILTER_MAX  128
#define ZT_PLUGIN_TAG_MAX     12
```

These defined symbols specify enough space for the required strings and the terminating NULL byte. As such, a plugin's maximum length for it's name field is `ZT_PLUGIN_NAME_MAX - 1`, or 63 characters. The same is true for the filter and tag fields.



The `name` is purely used for descriptive, Human-readable purposes. Eg. `'HTTP Proxy Detector 5.1'`

The `filter` field is the text that will be used as the BPF (Berkley Packet Filter) filter string that will be compiled and applied to the PCap instance used for this plugin. Eg. `'tcp port 80 or 8080'`

The `tag` field is used for a short 'tag' to display as a brief output. Eg. `'ProxyDet5'`

## The Capture Function
This routine will be provided as an argument to a call to `pcap_loop()`, made by a wrapper function provided by the core framework code. This wrapper function is `zt_capture_stub()`. This means that the function definition matches that specified by the LibPcap library as a `pcap_handler`. See the documentation for `pcap_loop()` for more information on specifics as ZTSniff is essentially just acting as a simple wrapper to LibPcap functionality in the capture thread.

## The Process Function
text
## The Asynchronous Queue
text
## Functionality Provided by LibPCap
text