<p align="center">
  <img src="../bochs/build/android/bochs/icon.png" width="88" height="88" alt="">
</p>

<h1 align="center">Bochs · ROM BIOS fork</h1>

<p align="center">
  <a href="https://github.com/bochs-emu/Bochs">Upstream project</a> ·
  <a href="../README.md">Original README</a> ·
  <a href="https://github.com/bochs-emu/Bochs/releases">Official releases</a> ·
  <a href="../LICENSE">License</a>
</p>

Bochs is a portable x86 PC emulator. This unofficial fork carries a small
floppy disk patch on [`fix-rombios-int1e-dpt`](https://github.com/JamesLinYJ/Bochs/tree/fix-rombios-int1e-dpt).
The fork’s `master` branch retains the original BIOS behavior.

## Why 512 bytes can be too few

When IBM PC DOS reads an XDF disk, it can install a new diskette parameter
table through interrupt `1Eh`. In the [reported example](https://github.com/bochs-emu/Bochs/issues/859),
one physical sector holds **8,192 bytes**. The original BIOS sets up a transfer
of just **512 bytes** for that sector.

| Floppy reads and writes (`INT 13h`) | Original BIOS | Patched branch |
| --- | --- | --- |
| Bytes per sector | Always 512 | Derived from the active table’s size code |
| End of track | Calculated from the request | Read from the active table |
| Gap and data length | Fixed at `00h` and `FFh` | Read from the active table |

[View JamesLinYJ’s one-file patch](https://github.com/JamesLinYJ/Bochs/commit/76c287bc472518e7104557ba5646dca0110cb2dc)
in `bochs/bios/rombios.c`. It changes BIOS source only, not the emulated
floppy controller or the bundled ROM images.
