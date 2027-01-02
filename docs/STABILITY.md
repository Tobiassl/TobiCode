> Historical Debian checks. Current preview tested on WSL with a simulated provider.

> Historical Debian checks. Current preview tested on WSL with a simulated provider.

# TobiCode 1.0.1-preview · Debian 13 x64 stability

- **Network:** `./TobiCode-CLI red [--json] [--internet]` reports unavailable sources independently. If Netlink is restricted, counters from `/proc/net/dev` and routes from `/proc/net/route` can still be available even when local IP addresses are missing. `/etc/resolv.conf` is consulted if no DNS servers are returned. `parcial` and `noDisponibles` describe coverage. Proxy credentials are omitted. Reports may contain local addresses; review them before sharing.
- **Connectivity:** external tests require `--internet`. It checks DNS, direct TCP/443 and validated TLS for example.com and www.microsoft.com. Detecting proxy variables does not test the proxy. A failed direct connection does not establish that a browser using a proxy is offline.
- **BSOD on Linux and macOS:** `./TobiCode-CLI bsod codigo 0x124` accepts nonzero hex codes up to eight digits or known names. Invalid input exits 2. A valid code with no local entry exits 0 with a notice. `./TobiCode-CLI bsod "/path/to/evidence" --informe` retains partial results (0) and flags damaged or inaccessible sources and skipped symlinks. No analyzable files means an incomplete report (1), not evidence that no crash occurred.
- **Recovery:** TestDisk and PhotoRec remain optional. Missing packages trigger instructions with the official URL, exact file name, SHA-256 and destination. See `Herramientas/Paquetes/LEEME.md`. Keep the archive intact. No automatic download. Work on disk images and recover to a separate physical disk.
- **Master password:** run `auth import` in an interactive Unix terminal. JSON may come from a file or pipe; the master password is read separately from the terminal. Import stops if there is no controlling terminal. Protect exported credentials. Encryption and free accountless access remain unchanged.

Test environment: Debian 13 x64 in an unprivileged container on WSL 2. Physical Mac tests remain pending. Network and BSOD changes apply to the Unix engine. Windows launchers now provide more precise missing-package instructions.
