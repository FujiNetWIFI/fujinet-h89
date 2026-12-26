# FujiNet for the Heathkit H89

Software that runs on the H89 to use the H89-ESP32 FujiNet card (an 82C55
at 0D0H): FNDISK for CP/M and FN.DVD for HDOS make the FujiNet's drive slots
disks, FNDISK and LP.DVD print on the FujiNet's printer, NPIP copies files
to and from the network on both, NC (NetCat) makes the H19 a terminal for
TELNET, SSH and other network URLs, and FNBOOT starts
FNCONFIG from the monitor, with no disk. FNCONFIG, which
picks the images for the FujiNet's drive slots, is in
[fujinet-config](https://github.com/FujiNetWIFI/fujinet-config) (`make h89`).

[Releases](https://github.com/FujiNetWIFI/fujinet-h89/releases) have every
file built: the programs, the drivers, FNCONFIG, and the disks with them on.

## FNDISK: FujiNet drives for CP/M

`FNDISK.COM` makes the FujiNet's eight drive slots CP/M drives, D: to K:
on an H17 system, and its printer the list device UL1:, under Heath/Zenith
CP/M 2.2.04:

```
A>B:FNDISK
FNDISK: FujiNet drives for H89 CP/M
Installed.
  D: slot 1  GAMES.H8D (read/write)
  E: slot 2  -
  ...
LST: is UL1:, the FujiNet's printer (STAT LST:=LPT: for the BIOS's).
A>DIR D:
A>PIP LST:=D:README.TXT
```

- **Images** are H17 disks: `.h8d` files of 40 tracks of ten 256-byte
  sectors, in the layout Heath's CP/M gives a hard-sectored disk (the same
  as z88dk's `appmake +cpmdisk -f hz89`). A slot is a drive only while the
  FujiNet has an image mounted in it and its name ends in `.h8d`; any other
  slot gives `Bdos Err On x: Select`.
- **It runs on the system as it is:** 64K, smaller, or with a bigger BIOS
  (CF, RTC, LPT drivers). No MOVCPM needed. What it costs depends on the
  system, and FNDISK says which:
  - *Above the BIOS*, if the BIOS's RAM ends below the top of memory with
    room for it (the resident part is 8E5H bytes): a system made smaller
    with `MOVCPM17 62 *` and `SYSGEN`, for one. The driver goes to the top of
    memory and **the TPA doesn't shrink**.

    ```
    Installed at F71BH, above the BIOS; the TPA is unchanged.
    ```
  - *Below the CCP*, on any other system, such as the stock 64K one. The
    driver sits at the top of the TPA in whole pages (2.25K), so the TPA
    ends there instead of at the BDOS, 4.25K lower: the driver, and the
    CCP's 2K, which programs could have overwritten and CP/M reloads at a
    fixed address on every warm boot.

    ```
    Installed at CF00H; the TPA ends at CEFFH.
    ```
- `FNDISK x` puts slot 1 on drive x: instead (not one of the BIOS's own).
  Running it again lists the drives.
- FNDISK has the FujiNet mount the images in its slots, so the drives work
  without running FNCONFIG first. Use FNCONFIG to change the images; it
  returns to CP/M with a warm boot, which logs the drives in afresh.
- **Printing:** installing sets LST: to UL1:, the FujiNet's printer
  ([where it goes](#where-printing-goes)), so `PIP LST:=`, ^P and
  programs' printing go there. `STAT LST:=LPT:` gives LST: back to the
  BIOS's printer, and `STAT LST:=UL1:` brings it back. Characters go as they
  are, a line at a time, and what's left of a line when the program ends.
- **If the printer doesn't answer** (it's turned off in the FujiNet's web
  UI), the first line waits 15 s, and the rest of that program's printing
  is dropped.

### How it works

FNDISK copies its resident part to the top of memory, if the BIOS's RAM
(the word at BIOS+4BH) ends below where it would start, or else to the page
below the CCP (the BIOS less 1600H; or below where 0006H points, if
something already lowered it), and adds that address to each address word in
it: `tools/mkreloc.py` finds them by comparing builds at 0 and at 100H, and
checks them against one at 1234H. Below the CCP it lowers the BDOS address at
0006H to the driver, which passes BDOS calls on, so programs stop short of
it. Then it points the BIOS jump table's disk entries (HOME to WRITE), and LIST,
LISTST and WBOOT, at it. Calls for the BIOS's drives go straight on; calls
for a FujiNet drive are served over FujiBus: the FujiNet serves an image as
512-byte sectors, and a CP/M record is a quarter of one. Reads keep the
last sector; writes go through at once.

A warm boot reloads the CCP and BDOS, and with them 0006H, but not the
jump table, which stays as FNDISK left it; below the CCP the driver puts
0006H back at the next SELDSK, which the CCP makes before it runs a program.
Neither place is one a warm boot overwrites.

LIST and LISTST go to the BIOS unless the IOBYTE has LST: on UL1:. LIST
keeps characters in a 64-byte buffer and sends them to the FujiNet's
printer (FujiBus device 40H, `W`) at LF or FF, when the buffer fills, and at
WBOOT, where every program ends. LISTST always says ready.

## FN.DVD: FujiNet drives for HDOS 2.0

`FN.DVD` is an HDOS 2.0 device driver: the FujiNet's drive slots 1 to 8 are
units FN0: to FN7:.

```
>MOUNT FN0:
VOLUME 000, MOUNTED ON FN0:
LABEL: FUJINET TEST DISK
>CAT FN0:
>COPY FN0:PIP.ABS=SY0:PIP.ABS
```

- **Install it** by copying `FN.DVD` (it's on `build/fn-hdos.h8d`) onto the
  system disk in SY0:, then rebooting: HDOS takes in the drivers on SY0: as
  it starts. The stock HDOS 2.0 disk is full; DK.DVD (the H47 driver) can
  make way.
- **Images** are H17 disks (`.h8d`) formatted by HDOS. A slot is a unit only
  while the FujiNet has an `.h8d` mounted in it: MOUNT says *Unit Not
  Available* for an empty slot and *Unable to Read this Disk* for anything
  else. An image mounted read only is write locked. FN.DVD has the FujiNet
  mount the images in its slots when it loads, and MOUNT does so again, so FNCONFIG isn't needed to start.
- HDOS loads the driver on first use and keeps it until the next boot: it
  takes about 4.3K (the driver, and a 256-byte GRT for each unit).
  `LOAD FN:` loads it at once.
- **DISMOUNT before changing the slots with FNCONFIG**, and MOUNT again after.
  RESET doesn't suit FN: (it waits for the drive to go not-ready, which a
  FujiNet slot never does).

### How it works

The driver is a PIC file assembled at origin 0 with its own header;
`tools/mkpic.py` builds the relocation table HDOS needs from two more
assemblies at other origins, and proves it by applying it. HDOS sector *n*
is half *n* AND 1 of FujiNet sector *n*/2, so an HDOS group (two sectors from
an even one) is one FujiNet sector and is written without reading it first.
A byte count of 0 is HDOS asking whether the disk is write-protected, and
writes nothing.

## LP.DVD: the FujiNet's printer for HDOS 2.0

`LP.DVD` is an HDOS 2.0 device driver: LP: prints on the FujiNet's printer
([where it goes](#where-printing-goes)).

```
>COPY LP:=FN0:README.TXT
```

- **Install it** as FN.DVD: copy `LP.DVD` (also on `build/fn-hdos.h8d`) onto
  SY0:, then reboot. The stock HDOS 2.0 disk has no LP.DVD, so it clashes
  with nothing; rename it (FP.DVD gives FP:) to keep a Heath LP: driver.
  Making room for both drivers takes DK.DVD and TEST47.ABS off the stock
  disk.
- It prints as Heath's LP: drivers do: lines end in CR LF (HDOS's end in
  NL alone), tabs become spaces to the next column of 8, and the NULs that
  pad a file's last sector are dropped. Lines go a whole one at a time, and
  what's left at CLOSE.
- **If the printer doesn't answer** (it's turned off in the FujiNet's web
  UI), the first line waits 15 s (CTL-C cuts it short), then the job fails
  with *Write Failure*; the next OPEN tries again.
- HDOS loads it on first use; it takes 1.4K, with no GRT. `LOAD LP:` loads
  it at once. It has no SET options.

FNDISK, FN.DVD, LP.DVD and NPIP share their FujiBus code (`common/`).

## Where printing goes

The FujiNet keeps what it's sent in one file, until the Print button in its
web UI (or `/print`) downloads it; the next line printed starts a new one.

- "Use as virtual printer" has to be on. The emulator's FujiNet has it off.
- The printer type decides the file. *file printer (RAW)* keeps every byte,
  and so does *file printer (TRIM)*, the default, unless a line holds 9BH
  (the Atari's end of line). *Epson 80* makes a PDF, in which FF starts a
  page. *file printer (ASCII)* drops CR and LF, so doesn't suit the H89.

## NPIP: files to and from the FujiNet

`NPIP.COM` (CP/M, on `build/fndisk-cpm.h8d`) and `NPIP.ABS` (HDOS, on
`build/fn-hdos.h8d`) copy a file PIP's way, `dest=source`, where either
side can be a URL the FujiNet opens:

```
A>NPIP
*C:=TNFS://APPS.IRATA.ONLINE/boot.zx
boot.zx        [################................] 20480/40960
*TNFS://myhost/up/=A:README.TXT
README.TXT     [################################] 2048/2048
*LST:=http://myhost/notes.txt
notes.txt      [################################] 1311/1311
*
A>NPIP B:X.COM=SD:/X.COM
```

```
>SY1:NPIP SY1:=TNFS://APPS.IRATA.ONLINE/boot.zx
>RUN SY1:NPIP.ABS LP:=SY1:README.TXT
```

- **With no arguments** NPIP gives PIP's `*` prompt, a copy a line, until
  an empty line or ^C. Under HDOS ^D leaves it too, at once, as it leaves
  PIP's. With arguments, it makes the one copy.
- **A URL** is a scheme of two letters or more, then `:/`: `TNFS://`,
  `HTTP://`, `SD:/` (the FujiNet's own SD card), and so on; `N:` in front
  is allowed. Anything else is the system's: `B:NAME.EXT`, `SY1:NAME.EXT`,
  or a device.
- **Case:** the CCP and HDOS make a command line capitals, so type a URL
  with lower case in it at the `*` prompt, which keeps it, or put it in a
  file of copies. The FujiNet finds an 8.3 name whatever its case, but not a
  directory's.
- **A file of copies:** `NPIP @FILE` takes its lines from a text file on a
  disk, each a `dest=source` as it would be typed at the `*` prompt, and
  keeps their case:

  ```
  A>NPIP @B:COPIES.TXT
  >SY1:NPIP @SY1:COPIES.TXT
  ```

  Empty lines are skipped, and a copy that fails doesn't stop the ones
  after it.
- **A destination that names only a place** takes the source's name: a
  drive or disk (`C:`, `SY1:`), or a URL ending in `/` (or just a host).
  From a URL the name is made a local one: capitals, letters and digits,
  8.3 (`Long-Name-File.txt` is `LONGNAME.TXT`).
- **Devices:** under CP/M, `LST:`, `PUN:` and `CON:`, which stop at the
  first ^Z, as PIP does. `LST:` is the FujiNet's printer when FNDISK has it
  on UL1: ([where it goes](#where-printing-goes)), the BIOS's otherwise.
  Under HDOS, any device: `LP:`, or `TT:` for the screen.
- **The progress line** shows the source's name, a bar, and the bytes
  copied of how many: a local file's size, or what the FujiNet reports for a
  network file under 64K. A larger network file's size comes from its
  directory's listing (TNFS, SD: and other file systems); over HTTP it shows
  `?`, and so does any size that turns out wrong. There's none for `CON:`
  and `TT:`.
- **Whole records:** a copy on a CP/M disk is filled out to a 128-byte
  record with ^Z, on an HDOS disk to a 256-byte sector with NULs, and a file
  sent from one goes with its last record or sector whole.
- **^C** stops a copy, or the `*` prompt, and leaves NPIP (^D is a key for
  the prompt only, and only under HDOS). What it had copied goes: a network
  file is deleted, and a CP/M file is written as `NAME.$$$`, so an old `NAME`
  stays. HDOS replaces an old file when the copy starts.
- **Errors** say which side and why: `sd:/NOSUCH.TXT - not found`. A BDOS
  error (Select, R/O, a bad sector) ends NPIP as it ends PIP.
- **Wildcards:** a `*` (or `?`) in the source's name copies every file it
  names, to a drive or disk, a directory URL, or (each in turn) a device:

  ```
  A>NPIP B:=TNFS://HOST/DIR/*.TXT
  A>NPIP SD:/BAK/=B:A?.COM
  >SY1:NPIP SD:/BAK/=SY1:*.ABS
  ```

  A local name takes `*` and `?`, as PIP's do (HDOS matches `NAME.EXT`
  against DIRECT.SYS, and leaves its system files out). A URL takes only
  `*`, and only in its last part: the FujiNet filters that directory's
  listing, and `?` there is the query. HTTP has no directory to list. The
  destination can't be a file name: `x:*.*` and `URL/*` mean the drive or the
  directory itself. A directory in the listing is left out. The first copy
  that fails stops the rest; "n files copied." ends a run of more than one.
  Up to 8K of names; none of PIP's options.

### How it works

`npip/` is the program; `cpm/npip/npip.asm` and `hdos/npip/npip.asm` are
each system's part: the console, files and devices. The source is network
unit N1 (71H), a network destination N2, N3 asks a directory for a
size, and N4 lists one for a `*`.

- A network source is OPENed, then STATUS says how many bytes are waiting;
  READs ask for up to 512 of them at a time, and STATUS is asked again only
  when they're gone, and says the end with error 136. HTTP never gets a READ
  for more than it holds. FujiBus takes a READ's reply short (`FUJI_SHORT` in
  `common/fujibus.inc`).
- A network destination is written 512 bytes at a time, and an HTTP one
  gets no STATUS until CLOSE, as STATUS would send the PUT early. To take
  back a partial copy, NPIP deletes a file system's, and drops an HTTP PUT
  unsent with a LOCK, which HTTP doesn't do but which ends the channel
  (DELETE would delete the server's copy).
- ^C is a key like any other: CP/M's console is read through the BIOS (BDOS
  would keep a ^C for itself), and HDOS's is made raw while NPIP runs. It's
  looked for between blocks and while FujiBus waits; a reply given up on is
  drained at once, so a disk driver's next call starts clean.

## NC: the H19 as a network terminal

`NC.COM` (CP/M) and `NC.ABS` (HDOS) are NetCat, built from
[netcat](https://github.com/FujiNetWIFI/netcat) (`make h89-cpm h89-hdos`).
They're on `fujinet-cpm.h8d` and `fujinet-hdos.h8d`.

```
A>NC N:TELNET://BBS.FOZZTEXX.COM/
>RUN SY1:NC.ABS
```

With no URL on the command line NC asks for one; type it there when the URL is
case-sensitive, since both systems upper-case the command line. The H19 is the
terminal: bytes from the host go straight to it, and TELNET and SSH are told
`term=h19`. Press **BREAK** to hang up (CTRL-@ does too). A RETURN at the URL
prompt quits.

## FNBOOT: FNCONFIG from the FujiNet's flash

FNBOOT is about 100 bytes, started with the monitor's Go. It restarts the
ESP32, which puts the boot image it keeps in flash (`/autorun.img`) in its
first drive slot, and boots FNCONFIG from that:

```
  H: Go 017200
FujiNet boot .........................................................
```

- **Where it lives** is `BOOT_ORG` (`make BOOT_ORG=...`):
  - `0x0F80` (the default): the unused bytes at the end of MTR-90 (444-142
    and 444-84). `make monitor-rom MTR=2732_444-142_mtr90.u518` puts it in a
    copy of the ROM, `build/monitor-fnboot.rom`, to burn into a 2732.
    `G017200`.
  - `0x1000`: an EPROM of its own, if the board decodes it there. `G020000`.
  - RAM clear of 2040H-BB68H, such as `0xC000`. `G300000`.

  The monitor takes split octal; `R` then `H` switches it to hex.
- **The boot image** is `make autorun CONFIG_ABS=.../h89-hdos/config.abs`:
  `build/autorun.img`. The FujiNet's firmware has to ship it as
  `/autorun.img` for the H89. Today the H89 builds as the RS232 platform and
  ships the MS-DOS one, and fn-h89 doesn't mount one on the H89 at all
  (`#ifndef PINMAP_H89` in `rs232Fuji.cpp`).
- **FNCONFIG returns to the monitor**, after mounting the drives (ESC) or not
  (Q). Go again restarts the ESP32, so FNCONFIG comes back whatever was mounted.
- **When it fails:**
  - An empty slot: a bell and the monitor's prompt. Go then RETURN tries
    again.
  - A bad sector: stage 2 says so (`bad boot sector`, `read error`), then
    the same.
  - No card, or no answer: it waits, with no timeout; SHIFT+RESET.
- Needs 48K, and an MTR-88, MTR-89 or MTR-90 monitor: it uses the monitor's
  delay routine (002BH), RST 38H vector (2031H) and 2 ms tick (201BH).

### How it works

FNBOOT does as little as it can: it sends one fixed request (READ sector 0
of device 31H), SLIP-decodes the reply to 227AH so that the sector lands at
2280H, and jumps there if it got all 512 bytes. It doesn't check the
checksum or time out.

Sector 0 is stage 2 (`boot/stage2.asm`), and `tools/fnboot.py` puts
`FNCONFIG.ABS` after it. Stage 2:

1. Checks its own reply.
2. Loads FNCONFIG to 2A80H, last sector first. Each reply's header lands
   below its sector, in space that's loaded next.
3. Runs FNCONFIG in HDOS's place.

FNCONFIG makes only four HDOS calls (`.SCIN`, `.SCOUT`, `.CONSL`, `.EXIT`).
`boot/shim.asm` answers them from 2040H, through the monitor's RST 38H
vector, with the console's 8250 polled. The monitor's own 2 ms tick is at
201BH, where HDOS keeps its own.

Two things the monitor needs, which stage 2 sees to:

- **The HALT check.** Stage 2 sets bit 7 of the monitor's MFLAG (2008H).
  Otherwise every tick enters the monitor if the byte before the PC is
  76H, and an instruction that only ends in one (`LD A,'v'`) trips it.
- **A clean command line.** It zeroes 2100H-227FH, which z88dk's HDOS
  start-up reads as a command line.

## Building

Needs z88dk (`z88dk-z80asm`, `z88dk-appmake`) on PATH.

```
make                    # build/FNDISK.COM, build/NPIP.COM, build/fndisk-cpm.h8d,
                        # build/FN.DVD, build/LP.DVD, build/NPIP.ABS,
                        # build/fn-hdos.h8d
make tools-disk CONFIG=../fujinet-config/r2r/h89-cpm/config.com NC=../netcat/r2r/h89-cpm/nc.com
                        # build/fujinet-cpm.h8d: FNCONFIG.COM, FNDISK.COM, NPIP.COM,
                        # NC.COM (NC= is optional)
make hdos-tools-disk CONFIG_ABS=../fujinet-config/r2r/h89-hdos/config.abs NC_ABS=../netcat/r2r/h89-hdos/nc.abs
                        # build/fujinet-hdos.h8d: FNCONFIG.ABS, FN.DVD, LP.DVD,
                        # NPIP.ABS, NC.ABS (NC_ABS= is optional)
make autorun CONFIG_ABS=../fujinet-config/r2r/h89-hdos/config.abs
                        # build/autorun.img: FNBOOT's boot image
make monitor-rom MTR=.../2732_444-142_mtr90.u518
                        # build/monitor-fnboot.rom: MTR-90 with FNBOOT in it
make check              # the host tools' tests (no emulator)
```

`tools/hdosfs.py` reads and writes HDOS disk images: it converts Heath's
`.h17disk` images to `.h8d`, lists (and checks) them, and takes files off
and puts them on.

## Testing

On [fujinet-go-h89-desktop](../fujinet-go-h89-desktop)'s headless H89,
with FujiNet in-process:

```
tests/make-62k-boot.sh cpm62.h8d
tests/fndisk-e2e.sh --config FNCONFIG.COM --boot cpm62.h8d
```

The second first runs FNDISK on the rig's 64K system (below the CCP), on the
62K one (above the BIOS), and on the 64K one with something lowering 0006H,
and checks where it installed, that 0006H points at it (or, above the BIOS,
is still the BDOS's), and that a warm boot and a second run (which says
where it is) keep it there. (`--boot` is optional; without it
the 62K case is skipped.) Then
it mounts an H17 image in slot 1 with FNCONFIG, loads FNDISK, reads
and writes D:, warm boots, and checks on the host that the file written is
in the image byte for byte. Then it prints two files on UL1: and one on
CRT:, and checks that the FujiNet's printer (turned on, as RAW, for the
test: its `SD/paper`) got the first two byte for byte, the end of the
second, which has no CR LF, included. `FNCONFIG.COM` must be built with
`-DH89_RIG_KEYS` (the rig types only printable keys; ` stands in for ESC):

```
make -C ../fujinet-config FUJINET_LIB=... \
  CFLAGS_EXTRA_H89-CPM="-DBUILD_H89 -DH89_RIG_KEYS" h89-cpm/r2r
```

Changing the flags alone rebuilds nothing: remove `build/config/h89-cpm`
(or `-hdos`) first.

For HDOS:

```
tests/make-hdos-boot.sh boot.h8d            # HDOS 2.0 with FN.DVD and LP.DVD on SY0:
tests/fn-hdos-e2e.sh --boot boot.h8d --config FNCONFIG.ABS
```

The second mounts an image with FNCONFIG, then LOADs, MOUNTs, CATs, TYPEs,
RUNs from and COPYs onto FN0:, COPYs a file to LP:, DISMOUNTs and MOUNTs
again, and checks on the host that the copy is in the image byte for byte,
that the printer got the file as LP: puts it, and that HDOS put both
drivers where they should; then it tries a read-only image, an empty slot,
an image that isn't an H17 disk, and printing with the printer off (which
has to fail, and leave FN0: working). `FNCONFIG.ABS` must be built with
`-DH89_RIG_KEYS` (`CFLAGS_EXTRA_H89-HDOS`).

For NPIP:

```
tests/npip-cpm-e2e.sh --boot cpm62.h8d [--tnfs-root DIR]
tests/npip-hdos-e2e.sh --boot boot.h8d
tests/npip-wild-cpm-e2e.sh --boot cpm62.h8d
tests/npip-wild-hdos-e2e.sh --boot boot.h8d
```

Each copies between a disk and the FujiNet's SD card (`SD:/` URLs) both
ways, at the `*` prompt and from the command line, a file over 64K among
them (its size, as it copies, has to come from its directory); tries a
missing file and an unknown device; prints (`LST:` through FNDISK,
`LP:`); copies to the screen (`CON:`, `TT:`); and presses ^C in a
download, an upload and at the prompt. On the host, every copy has to be
the source byte for byte, and what ^C stopped has to be gone. The CP/M one
also copies over HTTP from a server it starts, and with `--tnfs-root DIR`,
over TNFS: the `tnfsd` on this machine has to serve DIR on 16384 (a TNFS URL
has no port). `--key ctrl-c` needs a fujinet-go-h89-desktop that has the
ctrl- keys.

The `npip-wild-*` ones copy by `*` and `?`, from the SD card and from the
disk, to the SD card, the disk and the printer, and try the refusals and ^C
in the middle of a batch.

For FNBOOT:

```
tests/fnboot-e2e.sh --config FNCONFIG.ABS
```

The emulator only takes stock ROMs, so this puts FNBOOT in RAM at 0C000H
with the debugger and types `G300000`. The FujiNet gets the boot image in
its flash: FNCONFIG has to come up, and ESC has to bring back the monitor.
Then, with no image, Go has to come straight back. Any HDOS `FNCONFIG.ABS`
does (the rig presses a real ESC here). The emulator's FujiNet keeps
running when EN drops, so only real hardware shows the restart bringing
the image back.

`tests/fujibus-disk-probe.py HOST PORT SD_DIR` checks the FujiNet's disk
device directly over BoIP, against an RS232 fujinet-pc: 512-byte sectors
from 0, the end of an image, and the fixes FNDISK needed in the firmware (a
request without a sector field, STATUS, writing past the end, reading after
an unmount).
