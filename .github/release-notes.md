FujiNet for the Heathkit H89 and the H89-ESP32 FujiNet card. The
[README](https://github.com/FujiNetWIFI/fujinet-h89#readme) says how to use
each file.

Like v1.0.5, this release is for the card without its 74LVC245 (needs
FujiNetWIFI/fujinet-firmware#2232). Cards that still have the 245 should stay
on v1.0.4.

New in v1.0.12: under HDOS, ^D leaves NPIP's `*` prompt at once, as it leaves
PIP's, with no RETURN after it (reported by Glenn F. Roberts). `NPIP @FILE`
takes its copies from a text file on a disk, a `dest=source` a line, and keeps
their case, which a command line can't: `NPIP @B:COPIES.TXT`,
`SY1:NPIP @SY1:COPIES.TXT` (Jeff Tranter). In the repository, `tools/hdosfs.py`
takes wildcards for `get` and `rm` (Jeff Tranter).

New in v1.0.11: NPIP takes wildcards in the source. `NPIP B:=TNFS://HOST/DIR/*.TXT`
copies every .TXT in that directory, `NPIP SD:/BAK/=B:A?.COM` every match on a
disk (HDOS: `SY1:*.ABS`). A local name takes `*` and `?`; a URL only `*`, in its
last part (HTTP has no directory to list). The destination is a drive or disk, a
directory URL or a device, and the first copy that fails stops the rest.

New in v1.0.10: `FN.DVD` has the FujiNet mount its slots as soon as the driver
loads, not only at `MOUNT FNn:`.

New in v1.0.9: NetCat, a network terminal for the H19: `NC.COM` (CP/M) and
`NC.ABS` (HDOS), on the FujiNet disks. `NC N:TELNET://host/` connects; BREAK
hangs up. Built on fujinet-lib 5.1.1.

New in v1.0.8: the drives work without running `FNCONFIG` first. After a
power-up the FujiNet knows its slots' images but has mounted none, so the drives
showed as empty. `FNDISK.COM` now has the FujiNet mount them when it installs
(and when run again), and `MOUNT FNn:` does the same under HDOS (`FN.DVD`).

New in v1.0.7: `FNDISK.COM` installs above the BIOS, at the top of memory,
when the system leaves room there (a 62K system made with `MOVCPM17 62 *`): the
TPA doesn't shrink at all. On other systems it still installs below the CCP,
which costs the driver's 2.25K and the CCP's 2K (4.25K in all, not the 2.5K
v1.0.6 said).

New in v1.0.6: `FNDISK.COM` no longer needs a 62K system: it installs at the top of the TPA,
below the CCP, on the system as it boots (64K, or a BIOS with CF, RTC or LPT
drivers), and lowers the BDOS address to itself. It takes about 2.5K of the
TPA.

H17 disks (`.h8d`):
- `fujinet-cpm.h8d`: FNCONFIG.COM, FNDISK.COM, NPIP.COM and NC.COM, for CP/M
- `fujinet-hdos.h8d`: FNCONFIG.ABS, FN.DVD, LP.DVD, NPIP.ABS and NC.ABS, for HDOS 2.0
- `fndisk-cpm.h8d`: FNDISK.COM and NPIP.COM
- `fn-hdos.h8d`: FN.DVD, LP.DVD and NPIP.ABS

CP/M (Heath/Zenith 2.2.04):
- `FNCONFIG.COM`: picks the images for the FujiNet's drive slots
- `FNDISK.COM`: the drive slots as CP/M drives, and the printer as UL1:
- `NPIP.COM`: copies files to and from the network
- `NC.COM`: NetCat, the H19 as a TELNET/SSH terminal

HDOS 2.0:
- `FNCONFIG.ABS`: picks the images for the FujiNet's drive slots
- `FN.DVD`: the drive slots as FN0: to FN7:. Copy it onto SY0: and reboot.
- `LP.DVD`: the FujiNet's printer as LP:. Copy it onto SY0: and reboot.
- `NPIP.ABS`: copies files to and from the network
- `NC.ABS`: NetCat, the H19 as a TELNET/SSH terminal

FNBOOT (starts FNCONFIG from the monitor, with no disk):
- `fnboot.bin`: assembled at 0F80H, for the spare bytes at the end of MTR-90.
  `tools/fnboot.py patch` puts it in your own copy of the ROM.
- `autorun.img`: the boot image (stage 2, then FNCONFIG.ABS), which the
  FujiNet keeps in its flash as `/autorun.img`
- `stage2.bin`: stage 2 on its own
