# Plugin Manifest Format
This page provides a brief summary of the format of the Plugin Manifest that is mandatory in ALL sniffer plugins for ZTSniff.

## The _zt_plugin_ structure
The _zt_plugin_ structure is defined in [zt-plugin.h](https://github.com/owenjklan/ztsniff/blob/master/zt-plugin.h) as follows:

`struct _zt_plugin {
    char name[ZT_PLUGIN_NAME_MAX]; /** Name of our plugin */
    char tag[ZT_PLUGIN_TAG_MAX]; /** "Tag" string for our plugin */
    char filter[ZT_PLUGIN_FILTER_MAX]; /** BPF Filter code string for our plugin */
    pcap_handler   _f_capture;  /** Address of our function to pass to pcap */
    packet_handler _f_process;  /** Address of our function to read queue that
				   is filled by pcap thread */
    attach_handler _f_attach;   /** Address to call to service the 'attach' request from the UI. */

  #ifdef _ZT_INTERNAL/** Code added only for non-plugin code, ie. The core */
    void *handle;               /** Handle used by the dynamic loader. */
    struct _zt_plugin *next;    /** List-maintenance pointer for loaded plugins */
  #endif /** _ZT_INTERNAL */
};   /**  struct  _zt_plugin  */
typedef struct _zt_plugin zt_plugin;`