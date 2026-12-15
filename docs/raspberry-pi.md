Raspberry Pi Reference Platform
Tested reference
Component	Specification
Hardware	Raspberry Pi 3 Model B+
RAM	1 GB
OS	Raspberry Pi OS
DNS service	Unbound
Integration	AdGuard Home / Pi-hole
Network transport	IPv4
Resource considerations

The Raspberry Pi 3B+ has limited memory compared with modern servers.

The stable profile therefore starts with:

16 MB message cache.
32 MB RRset cache.
Two worker threads.
Two cache slabs per cache.

These are conservative initial values, not measured performance optima.

Recommendations
Use reliable storage.
Prefer wired Ethernet for a fixed DNS server.
Keep sufficient free memory.
Monitor CPU and memory usage.
Avoid unnecessary background services.
Use a reliable power supply.
Testing status

Raspberry Pi OS on Raspberry Pi 3B+ is the original reference environment.

Record the exact OS release, architecture, Unbound version and test results when reproducing the configuration.

Other devices require independent validation.
