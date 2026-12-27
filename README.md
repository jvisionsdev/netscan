# netscan

🇬🇧 English · 🇩🇪 [Deutsch](README.de.md)

A Bash script for Linux that lists all devices on the local network with IP address, name, vendor and MAC address, plus some extra details.

- **No root needed**, installs nothing.
- **Changes nothing** on the devices. It pings them, asks for their names and briefly checks whether a few well-known ports are open.
- A run takes about 5–15 seconds.
- Output in **English, German, French and Spanish**.

## What it finds out

| Detail | Source |
|---|---|
| Devices | Ping to every address of the local /24 network, then the ARP table (also finds devices that ignore ping) |
| Name | Reverse DNS at the router (e.g. FRITZ!Box), otherwise mDNS/Bonjour, otherwise NetBIOS |
| Vendor | MAC prefix from the IEEE list; randomized "private" MACs (phones) are detected |
| Services and model | mDNS services such as printers, AirPlay, Google Cast, SMB, HomeKit, Quick Share |
| System | rough guess from the TTL of the ping reply |
| Open ports | short list: SSH, DNS, web, SMB, IPP, RTSP, MQTT, RDP, Home Assistant, Plex, iPhone (62078) … |
| Web interface | title of the start page if a web server is running |
| 3D printers | OctoPrint-compatible API (OctoPrint, PrusaLink and others), Klipper/Moonraker, Anycubic LAN info; ports of common brands (Bambu Lab, Creality, Elegoo, Flashforge …) |

## Example (made-up data)

```
IP address       Name                          Vendor                    MAC address
────────────────────────────────────────────────────────────────────────────────────
192.168.1.1      router                        Example Networks Inc.     00:00:5e:00:53:01
                 ↳ router
                 ↳ System probably Linux/Android/Apple (TTL 64)
                 ↳ open: 53 DNS, 80 Web, 443 Web (https)
                 ↳ Web interface: “Router Login”
192.168.1.20     office-printer                Example Printers Ltd.     00:00:5e:00:53:14
                 ↳ Model: Example LaserJet 100
                 ↳ Services: printer, scanner, web interface
                 ↳ open: 80 Web, 631 printing (IPP), 9100 printer
192.168.1.42     phone                         (private MAC)             02:00:5e:00:53:2a
                 ↳ randomized MAC, usually a phone, tablet or laptop
                 ↳ System probably Linux/Android/Apple (TTL 64)
```

## Requirements

Tested on Linux Mint 22, intended for Ubuntu/Debian-like systems. Required:

`bash`, `iproute2` (`ip`), `ping`, `dig` (dnsutils/bind9-dnsutils), `avahi-utils`, `nmblookup` (samba-common-bin), `curl`, `perl`, `ieee-data`

Without `avahi-utils` or `nmblookup` the script still runs but finds fewer names.

## Installation

```
git clone https://github.com/jvisionsdev/netscan.git
mkdir -p ~/.local/bin
ln -s "$PWD/netscan/netscan" ~/.local/bin/netscan
```

On Mint and Ubuntu, `~/.local/bin` is added to the search path automatically at the next login.

## Usage

```
netscan              # normal run
netscan --fast       # skip port and web checks (also: -s)
netscan --lang fr    # choose language: de, en, es, fr
netscan --help
```

## Language

The language follows the system locale (`LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG`); English is used when no translation exists. Set it with `--lang XX` or permanently with the environment variable `NETSCAN_LANG`, e.g. in `~/.bashrc`:

```
export NETSCAN_LANG=fr
```

More languages can be added in the script as another `L_xx` array.

## Limitations

- Scans only the local /24 network of the default connection.
- Devices in standby, such as sleeping phones, often don't answer. Only the router knows the complete list.
- The system guess based on TTL is only a rough hint.
- Only use the script on networks you own or are allowed to scan.

## License

MIT, see [LICENSE](LICENSE).
