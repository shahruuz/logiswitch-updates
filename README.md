# LogiSwitch updates

Signed update feed for LogiSwitch: one Logitech keyboard and mouse for a Mac and a Windows PC
(screen edge or Easy-Switch, the other device follows; optional encrypted clipboard sync).
About the tool: https://sghadimi.com/tools/logiswitch/

- `latest.txt`: the newest version, its zip and the zip's SHA-256.
- `latest.sig`: an ECDSA P-256 signature of latest.txt. The signing key never leaves the developer's Mac.
- `LogiSwitch-<version>.zip`: the source of that version.

LogiSwitch 1.4.10 and older check here every hour (and sghadimi.com if GitHub cannot be reached).
From 1.4.11, LogiSwitch checks only when you choose "Check for updates now" in its menu. It installs only a
newer version whose signature and checksum are correct, and ignores anything else.

To install by hand: download the newest zip, unzip it, then double-click `Install.cmd` (Windows)
or run `bash LogiSwitch/install.sh` (Mac).
