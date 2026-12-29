# RootKaro 2.0.1

Windows x64 Rust release, rebuilt from recovered source using fresh build tools and fresh upstream Android/scrcpy downloads.

[Download the latest EXE](https://github.com/ETHAN96308/ROOTKARO-BLACK-SCREEN-TOOL/releases/latest/download/RootKaro-Black-Screen-Tool.exe) · [Download ZIP](https://github.com/ETHAN96308/ROOTKARO-BLACK-SCREEN-TOOL/releases/download/v2.0.1.0/RootKaro-2.0.1.0.zip) · [Release notes](https://github.com/ETHAN96308/ROOTKARO-BLACK-SCREEN-TOOL/releases/tag/v2.0.1.0) · [Checksums](https://github.com/ETHAN96308/ROOTKARO-BLACK-SCREEN-TOOL/releases/download/v2.0.1.0/SHA256SUMS.txt)

EXE SHA-256:

```text
1e524b81d2448b2a0c00f38fae8c944eb3df7ae17c1fbb8d3f10839f30ef2ee3
```

This version retains server login, profiles/themes, files, work-time/activity reporting, utility tools and signed automatic-update support. It uses a native Rust updater with verification and a recovery copy. It does not include FTP deployment credentials or FTP deployment code. The build leaves Windows' secure-desktop UAC policy unchanged; the normal administrator prompt still applies.

29 Rust tests, the separate C#/Rust hardware-identity comparison, 23 local PHP contract checks and five PHP syntax checks passed. The designated tester confirmed that live login works and the main window opens. Microsoft Defender custom scans found no threats in the EXE, fresh upstream tool directories and release package. [Scan details](https://github.com/ETHAN96308/ROOTKARO-BLACK-SCREEN-TOOL/releases/download/v2.0.1.0/scan-result.json) identify the scanned EXE and scanner versions. A scan result is not a guarantee that a program is virus-free; the EXE has no Authenticode publisher signature.

Website metadata deployment, authenticated website-panel checks, production signed-update delivery and historical-client migration remain pending hosting access. The reported UltraViewer Task Manager scenario remains unverified. No production server settings, accounts, databases or keys were replaced during this rebuild.

Older 1.6 and 2.0 packages remain in draft under the earlier security hold. This release does not clear those old binaries or the untrusted backup. This public repository distributes release binaries and documentation; private source/configuration is not published here.
