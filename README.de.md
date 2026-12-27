# netscan

🇬🇧 [English](README.md) · 🇩🇪 Deutsch

Ein Bash-Skript für Linux, das alle Geräte im lokalen Netz auflistet: mit IP-Adresse, Name, Hersteller und MAC-Adresse und dazu einigen Zusatzinfos.

- **Braucht kein root** und installiert nichts.
- **Verändert nichts** an den Geräten. Es pingt sie an, fragt nach ihren Namen und prüft kurz, ob einige bekannte Ports offen sind.
- Der Lauf dauert etwa 5–15 Sekunden.
- Ausgabe auf **Deutsch, Englisch, Französisch und Spanisch**.

## Was es herausfindet

| Angabe | Quelle |
|---|---|
| Geräte | Ping an alle Adressen des eigenen /24-Netzes, danach die ARP-Tabelle (findet auch Geräte, die Ping ignorieren) |
| Name | Reverse-DNS beim Router (z. B. Fritz!Box), sonst mDNS/Bonjour, sonst NetBIOS |
| Hersteller | MAC-Präfix aus der IEEE-Liste; zufällige „private“ MACs (Handys) werden erkannt |
| Dienste und Modell | mDNS-Dienste wie Drucker, AirPlay, Google Cast, SMB, HomeKit, Quick Share |
| System | grobe Schätzung aus der TTL der Ping-Antwort |
| Offene Ports | kurze Liste: SSH, DNS, Web, SMB, IPP, RTSP, MQTT, RDP, Home Assistant, Plex, iPhone (62078) … |
| Weboberfläche | Titel der Startseite, wenn ein Webserver läuft |
| 3D-Drucker | OctoPrint-kompatible API (OctoPrint, PrusaLink u. a.), Klipper/Moonraker, Anycubic-LAN-Info; Ports gängiger Marken (Bambu Lab, Creality, Elegoo, Flashforge …) |

## Beispiel (erfundene Daten)

```
IP-Adresse       Name                          Hersteller                MAC-Adresse
────────────────────────────────────────────────────────────────────────────────────
192.168.1.1      router                        Beispiel Netzwerk GmbH    00:00:5e:00:53:01
                 ↳ Router
                 ↳ System vermutl. Linux/Android/Apple (TTL 64)
                 ↳ offen: 53 DNS, 80 Web, 443 Web (https)
                 ↳ Weboberfläche: „Router-Login“
192.168.1.20     drucker-buero                 Beispiel Drucker AG       00:00:5e:00:53:14
                 ↳ Modell: Beispiel LaserJet 100
                 ↳ Dienste: Drucker, Scanner, Weboberfläche
                 ↳ offen: 80 Web, 631 Drucken (IPP), 9100 Drucker
192.168.1.42     handy                         (private MAC)             02:00:5e:00:53:2a
                 ↳ zufällige MAC, meist Handy/Tablet/Laptop
                 ↳ System vermutl. Linux/Android/Apple (TTL 64)
```

## Voraussetzungen

Getestet unter Linux Mint 22 und für Ubuntu/Debian-artige Systeme gedacht. Benötigt werden:

`bash`, `iproute2` (`ip`), `ping`, `dig` (dnsutils/bind9-dnsutils), `avahi-utils`, `nmblookup` (samba-common-bin), `curl`, `perl`, `ieee-data`

Fehlt `avahi-utils` oder `nmblookup`, läuft das Skript trotzdem, findet dann aber weniger Namen.

## Installation

```
git clone https://github.com/jvisionsdev/netscan.git
mkdir -p ~/.local/bin
ln -s "$PWD/netscan/netscan" ~/.local/bin/netscan
```

Unter Mint und Ubuntu liegt `~/.local/bin` nach der nächsten Anmeldung automatisch im Suchpfad.

## Aufruf

```
netscan              # normaler Lauf
netscan --fast       # ohne Port- und Webprüfung (auch: -s, --schnell)
netscan --lang fr    # Sprache wählen: de, en, es, fr
netscan --help
```

## Sprache

Die Sprache richtet sich nach der Systemsprache (`LANGUAGE`, `LC_ALL`, `LC_MESSAGES`, `LANG`). Fehlt eine Übersetzung, wird Englisch verwendet. Festlegen lässt sie sich mit `--lang XX` oder dauerhaft mit der Umgebungsvariable `NETSCAN_LANG`, zum Beispiel in `~/.bashrc`:

```
export NETSCAN_LANG=de
```

Weitere Sprachen lassen sich im Skript als zusätzliches Array `L_xx` ergänzen.

## Grenzen

- Durchsucht nur das eigene /24-Netz der Standardverbindung.
- Geräte im Standby, etwa schlafende Handys, antworten oft nicht. Die vollständige Liste kennt nur der Router.
- Die Systemschätzung über die TTL ist nur ein grober Hinweis.
- Nutze das Skript nur in Netzen, die dir gehören oder in denen du scannen darfst.

## Lizenz

MIT, siehe [LICENSE](LICENSE).
