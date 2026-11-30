# Capture CLI

[csharg](https://github.com/siemens/csharg) is a CLI tool to script or automate
captures – such as for automated tests or performance measures.

- uses the well-established pcapng "quasi standard" format.
- time-boxed captures.
- capture stream can written into files and pipes.
- supports Linux and Windows.
- standalone Golang binary executable.
- can also be included into other application as a Go module.

> [!NOTE] csharg doesn't log in to Siemens Industrial Edge devices, so it cannot
> capture from Edgeshark on devices requiring a login. Please use the [Wireshark
> capture plugin](capture-extcap) instead, which [logs in](iedlogin) when
> necessary.
