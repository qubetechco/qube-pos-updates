# Qube POS updates

Signed update files for Qube POS, served by GitHub Pages at **https://updates.qubetechco.com**.
No source code is kept here (that is the private `qubetechco/qube-pos` repository).

- `api/app-updates/pc/latest` and `api/app-updates/pc/files/…`: the Windows program
- `api/app-updates/phone/latest` and `api/app-updates/phone/files/…`: the phone app

Every `latest` is signed with Qube Tech Co's update key; Qube POS installs nothing that is not signed with it, so these
files are safe to be public. Written only by `node scripts/publish-update.mjs` in `qubetechco/qube-pos`; do not edit by hand.
