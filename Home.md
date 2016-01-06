# Welcome to the ZTSniff wiki!

## What is ZTSniff?
ZT Sniff originally started life around mid-2015. The name is short for "Zero Traffic" Sniff and hails to the original idea of creating a port-sniffer for LAN segments that would build a network map by passively observing network traffic to determine available services. A large portion of the passive detection was to be focussed around the observation of Simple Service Discovery Protocol (SSDP) and Multicast DNS (mDNS) packets.

As the original code was coming to life, it was decided that rather than re-write all the boilerplate code for threading a Pcap sniffer (as well as the PCap 'book keeping'), that the project would be designed to be a framework for writing future sniffing applications with much greater ease and less time/code being involved. As such, ZTSniff as it currently stands offers the following:

* Extendable through dynamically-loaded plugins
* Multithreading built-in following the Producer/Consumer model
* Multiple User Interface options available as UI code is provided via and abstracted plugin interface

The ZTSniff core framework is built using several existing Open Source libraries. These libraries currently (as of January 2016) include:

* Glib 2.0 - Used primarily for data structures and Asynchronous Queues (used for thread communication)
* LibXML 2.0 - Made available so plugins have access to XML parsing functionality (initially utilised in the SSDP sniffer plugin, available in the existing source tree)
* LibPCap 1.5 - It wouldn't be a packet sniffer application without LibPcap. Plugin developers should rarely need the services of LibPcap directly, however, as the core framework takes care of session setup
* LibCurl 7.35.0 - Another library brought in for functionality required by the SSDP sniffer plugin, Curl allows simple retrieval of data from almost any URL you could think of. In the case of SSDP, curl is used to download XML descriptor files from devices, as advertised in SSDP Notify messages.
* PThreads - The standard POSIX Threads library. Similar to LibPcap, plugin developers won't need to utilise this library directly as threads are managed by the core framework code.
Use of the functionality of these libraries is automatically available to plugin developers with no additional linkage requirements, as all symbols are loaded as the core framework loads.