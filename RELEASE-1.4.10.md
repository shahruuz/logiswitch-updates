# Install and release LogiSwitch 1.4.10 (for a Claude Code session on Shahrouz's Mac)

1.4.10 has three changes. See `changes/1.4.10.patch` and pull request 1.
- A short Bluetooth dropout no longer sends the keyboard and mouse to the other computer (the device
  must stay away 3 s before the other one follows).
- Updates are manual only: nothing is checked, downloaded or installed by itself. Mac: menu bar icon >
  Update > Check for updates now. PC: tray icon > Check for updates now. The Mac no longer pushes
  PC files to the PC unless the PC asks.
- The edge hold is 100 ms (it was 50 ms in every earlier version).

Because 1.4.9 still updates by itself, the PC will install 1.4.10 automatically after step 5. That is
the last automatic update; after it, updates come only when Shahrouz presses Check for updates now. Do the steps in this order. Stop and tell
Shahrouz if a step fails. Ask him before step 5, because step 5 sends the update to his PC too.

## 1. Get the files

```bash
W="$HOME/Downloads/LogiSwitch-1.4.10-release"
rm -rf "$W" && git clone https://github.com/shahruuz/logiswitch-updates "$W/repo"
git -C "$W/repo" checkout fix/bluetooth-dropout-follow
ditto -x -k "$W/repo/LogiSwitch-1.4.10.zip" "$W/src"
cat "$W/src/LogiSwitch/version.txt"     # must say 1.4.10
```

## 2. Install on this Mac (this stops the jumps on the Mac at once)

```bash
bash "$W/src/LogiSwitch/install.sh"
```

This builds `LogiSwitch.swift` and restarts the app. The new Swift code was written without a compiler.
If the build fails, fix `$W/src/LogiSwitch/LogiSwitch.swift` with the smallest change that keeps the
behavior, and run install.sh again. Write down every change: step 4 needs a new zip then.

## 3. Test on this Mac

```bash
A="$HOME/Library/Application Support/LogiSwitch"
"$A/LogiSwitch" --self-test             # must end with "all passed"
grep "started v" "$A/watch.log" | tail -1   # must say v1.4.10
```

Then ask Shahrouz to do these things, and check `$A/watch.log` after each:
- Wait 5 minutes: watch.log must show no "update check" line (updates are manual now).
- Push the pointer against the Mac's left edge: both devices go to the PC at once.
- Come back, then press Easy-Switch key 1 on the keyboard: the mouse follows about 3 seconds later.

## 4. Make the release files

Only if step 2 changed a file: put the changed files in the zip again (same folder layout,
`LogiSwitch/...`) and copy it over `$W/repo/LogiSwitch-1.4.10.zip`. Then:

```bash
cd "$W/repo"
printf 'version=1.4.10\nfile=LogiSwitch-1.4.10.zip\nsha256=%s\n' "$(shasum -a 256 LogiSwitch-1.4.10.zip | cut -d' ' -f1)" > latest.txt
```

Sign `latest.txt` with the SAME private key that signed 1.4.9. It never left this Mac: look for how 1.4.9
was signed (a script, the shell history, the Keychain, a key file). If you cannot find it, stop and ask
Shahrouz. Do NOT make a new key: 1.4.9 has the public key built in, so a new key makes both computers
ignore the update. The signature is ECDSA P-256 over the exact bytes of latest.txt, saved as base64 of
the raw 64-byte r||s value, on one line, in `latest.sig`.

Check the signature before you publish (it must print "signature OK"):

```bash
cat > "$W/verify.swift" <<'SWIFT'
import CryptoKit
import Foundation
let pub = "D3r2BqVJUxeZsi15QeEzxMLSWbC4EA5OgcC7+2sfBaKhKqrf6o48b6cQ9lbPCzu4L/aRAomNbpm6tC0V3Mrhdg=="
let man = try! Data(contentsOf: URL(fileURLWithPath: "latest.txt"))
let s = try! String(contentsOfFile: "latest.sig", encoding: .utf8).trimmingCharacters(in: .whitespacesAndNewlines)
let key = try! P256.Signing.PublicKey(rawRepresentation: Data(base64Encoded: pub)!)
let sig = try! P256.Signing.ECDSASignature(rawRepresentation: Data(base64Encoded: s)!)
print(key.isValidSignature(sig, for: man) ? "signature OK" : "BAD signature - do not publish")
SWIFT
xcrun swift "$W/verify.swift"
```

## 5. Publish (ask Shahrouz first)

This sends 1.4.10 to every computer that runs LogiSwitch.

```bash
cd "$W/repo"
git add latest.txt latest.sig LogiSwitch-1.4.10.zip
git commit -m "LogiSwitch 1.4.10"
git checkout main && git merge --no-ff fix/bluetooth-dropout-follow -m "Merge LogiSwitch 1.4.10" && git push origin main
```

Optional: put the same three files (`latest.txt`, `latest.sig`, `LogiSwitch-1.4.10.zip`) on the backup
feed at sghadimi.com/tools/logiswitch/update/. The apps use it only when GitHub cannot be reached.

## 6. The PC

The PC installs 1.4.10 by itself within about an hour (it checks the feed every hour). If clipboard sync
is on, the Mac also sends it to the PC when they connect. To see it: PC log
`%LOCALAPPDATA%\LogiSwitch\` (watch log) shows the new version after the next start.
