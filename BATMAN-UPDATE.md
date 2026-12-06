# Batman Returns co-op update on 6 December 2026

The portable Windows ZIP, Windows installer, and emulator core bundle include
the November 29 fixes for co-op grab ownership and dynamite pickup and throwing.
[Gameplay source](https://github.com/Linn1024/batmanReturnsCoop/commit/cee794b16e26d0c1545cae0711169de5661e29bd)

Both packaged cores passed boss and regular enemy grab tests, dynamite tests
for both players, and save-state, video, and audio replay checks. Both loaded
a save made with the October release and resumed co-op. The portable app passed
ROM picker, controls, and ten-slot save checks. The installer passed ROM
validation, launcher startup, and reinstall checks for existing saves and
controls. The emulator bundle passed Libretro API checks for all eight DLLs.
[Downloads and verification files](https://github.com/Linn1024/coop-releases/releases/tag/windows-2026-10-27)

# Batman Returns core update ? 27 October 2026

Batman Returns co-op update: 2026-10-27
Source: https://github.com/Linn1024/batmanReturnsCoop/commit/b253591486d7e0e0bded242498a4785d378ae0e6
Core SHA-256: c5c6603484c7bc6d6b711070a19c99ec0ce28f554824620840171f3aa7c8d8f0
Source archive SHA-256: 09176faec4dc52afcee08c1573194601bf464074f8fc55f2c7e677b3cb45b0b9
Fixed enemy grab ownership, including two-enemy grabs beside an idle partner.
Built from the matching packaged source; original ROM not included.

PASS Batman Returns update b253591486d7e0e0bded242498a4785d378ae0e6
PASS fresh packaged core: native single/double grab initiation comparison; both players; nearby/overlapping partner; simultaneous holds/clashes.
PASS buffered combos, color menu, old save layouts, opening co-op, state/video/audio replay.
PASS fresh installer: wrong-ROM rejection; valid installation; reinstall preserves saves/settings; hidden launcher boot.
Other games retain their previous binaries and source archives byte-for-byte.
No new full-campaign or physical-controller validation.

Updated assets: `Coop-Cores-Windows-x64.zip`, `BatmanReturnsCoop-0.1.0-Windows-Setup.zip`, `SHA256SUMS.txt`, `VERIFICATION.txt`.
