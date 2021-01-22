Welcome to the OSaaS wiki!

### Specification

see here [specification](./specification.md).

# About

OSaaS is a concept for a Go-centric, dynamically compiled runtime shell with TTY and GUI interfaces, to function as a cross platform application environment, after which this environment itself will become part of a per-thread parallel, cryptographically secured processing kernel based on a similar model as Plan 9, except treating each processing thread as its own independent system and running code on that core/thread according to a scheduling system that uses randomness and latency cost to multiplex computing resources with minimal sacrifice to either throughput or latency sensitive applications (streaming video and VR telepresence being the two nearly polar opposites of this spectrum).

The idea is to go step by step in building a platform that allows one codebase to produce a consistent result on every platform, but to decouple also the entire build system and tooling from the platform. After this, the idea is this becomes the target itself, and includes a low level interface to render UI as well as the standard pipe interface, and then from the application development level, you have a high level environment with transparent implementation of low level stuff. 

There is a number of quirks to deal with between different operating systems and the differences in the Go implementation that the plugin system highlights. There is quirks in the exec library relating to command line quoting that currently causes a workaround to be required to use Go's ldflags `-X` tags.

Note that by making the GUI system natively understand streaming (reliable) channels, and implementing further layers (such as, for gio ops probably the updates need to be diffs) remote and local interfaces can be graphical with only the latency penalty between processing and I/O. So, the higher level picture here is this becomes a cross-platform, networked user interface with TTY and a server side model of streaming operations, as is the architecture at the intra-computer level.