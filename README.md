# mbp143-display

Panel self refresh for the built-in screen of the 15" MacBook Pro of
2017 (MacBookPro14,3) on Linux, with packages for Arch/CachyOS and for
Ubuntu.

Panel self refresh (PSR) lets the panel show a still picture from its
own memory, so that the graphics engine can stop sending it and power
down until the picture changes. The kernel's Intel graphics driver
(i915) does this on most laptops, but leaves it off on Apple's panel:
on its own, PSR freezes or blanks that panel. macOS runs PSR on it
after writing two of the panel's own registers that i915 does not
write.

This package replaces the kernel's `i915` driver with the same driver
plus that one addition:

- It runs PSR on the built-in screen, with the two writes, and saves
  about 0.4 W while the picture stands still: reading, a terminal
  waiting for input, a paused video.
- It does this on the MacBookPro14,3 only. On any other computer the
  driver behaves like the kernel's own.

Wi-Fi, sound and Thunderbolt on the same machine:
[mbp143-wifi](https://github.com/dnlbtz/mbp143-wifi),
[mbp143-audio](https://github.com/dnlbtz/mbp143-audio),
[mbp143-thunderbolt](https://github.com/dnlbtz/mbp143-thunderbolt).

## How it performs

The same MacBookPro14,3, idle, backlight at 924 of 1023, PSR on against
off in the same boot, the power the whole machine draws as its SMC
reports it (key `PSTR`), six rounds of 20 s each:

| | system power |
|---|---|
| PSR off (the kernel's own driver) | 16.33 W |
| PSR on | 15.91 W |
| saved | 0.42 W |

## Supported hardware

The MacBookPro14,3 only (15", 2017, Touch Bar):

    $ cat /sys/class/dmi/id/product_name
    MacBookPro14,3

Other Macs with an Intel graphics engine have panels with Apple's panel
controller too, and may need the same two writes, but the driver has
only run on the MacBookPro14,3 and leaves other Macs alone; see "Other
Macs" below.

Tested with: the change on one MacBookPro14,3 under CachyOS (kernel
7.3.6), nearly four hours in one boot: the panel powered off and on 31
times, a hibernation and resume, brightness changes, and three hours of
use; PSR was on whenever the panel was, with no error from the driver
or the panel. The packages: the Arch package installed on that machine,
PSR on after the restart and after a hibernation; the Ubuntu package's
build, install and removal on Ubuntu 26.04 (kernel 7.0.0-44). Not yet
run on a MacBookPro14,3 with Ubuntu.

## Install

Download the package from the
[releases](https://github.com/dnlbtz/mbp143-display/releases) and
install it:

    sudo pacman -U mbp143-display-dkms-*.pkg.tar.zst      # Arch/CachyOS
    sudo apt install ./mbp143-display-dkms_*.deb          # Ubuntu 26.04

The install builds the driver for every installed kernel with DKMS,
which takes about two minutes per kernel; on Ubuntu that takes the
kernel's source package `linux-source`, which apt installs with it.
Then restart the computer: the graphics driver drives the screen and
cannot be swapped while it does.

## Uninstall

    sudo pacman -R mbp143-display-dkms                    # Arch/CachyOS
    sudo apt remove mbp143-display-dkms                   # Ubuntu 26.04

Then restart the computer. The kernel's own driver is back, with PSR
off as before.

## Check that it works

    $ sudo cat /sys/module/i915/parameters/apple_psr
    -1
    $ journalctl -k -b -o cat | grep "Apple's panel controller"
    i915 0000:00:02.0: [drm] PSR on Apple's panel controller, with its vendor writes (apple_psr=-1)
    $ sudo grep 'PSR mode' /sys/kernel/debug/dri/0000:00:02.0/i915_edp_psr_status
    PSR mode: PSR1 enabled

If the first command says "No such file", the kernel's own driver is
running: the computer has not been restarted since the install, or DKMS
could not build the driver for this kernel (see "Kernel updates").
Without the journal line the machine is not a MacBookPro14,3. The
third command needs the screen on: while it is off, PSR is too. In the
same file, `Source PSR/PanelReplay status: SRDENT` means the panel is
showing the picture from its own memory at that moment.

## If the screen freezes or goes black

Not seen in testing, but if it happens: switch the addition off for one
boot by adding `i915.apple_psr=0` to the kernel command line in the
boot menu (GRUB: press `e` on the entry, append it to the line that
starts with `linux`, boot with Ctrl-X), then uninstall the package or
report it (see "Report a result").

## Kernel updates

DKMS builds the driver again for every new kernel. The driver differs
between kernel series (7.0, 7.3, ...), so the package carries one patch
per series, for 7.0, 7.3 and 7.4 so far:

- A new kernel of a series the package has (7.3.7 after 7.3.6) gets the
  driver. On Arch/CachyOS the driver's sources come with the package
  (mainline 7.3.6), and the build checks that the new kernel's
  interface to the graphics driver (`include/drm/intel`) is still the
  one they were written for, and refuses the build if not; that kernel
  then runs with its own driver, PSR off.
- A kernel of a new series (7.5) gets no build: DKMS reports the
  failure, and that kernel runs with its own driver, PSR off, until a
  release of this package adds the series.

Nothing else changes in either case.

## What changes on the machine

- `/usr/src/mbp143-display-<version>/` holds what DKMS builds from: the
  patches, the build script, and on Arch/CachyOS the mainline kernel's
  graphics driver sources for the series the package carries.
- DKMS puts the built driver at
  `/lib/modules/<kernel>/updates/dkms/i915.ko*`. The kernel's own
  `kernel/drivers/gpu/drm/i915/i915.ko*` it moves to
  `/var/lib/dkms/mbp143-display/original_module/<kernel>/<arch>/` and
  puts back when the package is removed; until then the package
  manager's check of the kernel package (`pacman -Qkk`, `dpkg
  --verify`) reports that file as missing. The initramfs is rebuilt
  with the new driver.
- On Arch/CachyOS the driver is built from mainline's sources, so a
  distribution kernel's own changes to i915 are not in it. CachyOS's
  7.3.6-1 has four: a wake of the panel before its capabilities are
  read, a stricter check of the firmware's boot picture, a lane quirk
  for the MacBookPro15,1, and RC6 off on some other laptops. On Ubuntu
  the build takes Ubuntu's own sources.
- Nothing else: no service, no configuration file, no change to the
  kernel command line.

## The parts

| part | what it does |
|---|---|
| `patches/7.3.patch` | the change for kernel 7.3 (mainline 7.3.6): `display/intel_psr.c` lifts the no-PSR quirk for Apple's panel controller on the MacBookPro14,3 and makes the two writes, `display/intel_display_types.h` two flags; with a description at the top |
| `patches/7.4.patch` | the same change for kernel 7.4 (mainline 7.4) |
| `patches/7.0.patch` | the same change for kernel 7.0 (Ubuntu 26.04's 7.0.0-44) |
| `dkms.conf`, `packaging/dkms/dkmsPrepare` | the DKMS build: the kernel's own `drivers/gpu/drm/i915` and `drivers/platform/x86/intel_ips.h`, the patch of the kernel's series applied, the trace headers pointed at their own directory so that the driver builds against the kernel's headers package; on Ubuntu from `linux-source`, elsewhere from the copy below. A kernel series without a patch is refused |
| `packaging/dkms/kernel/7.3.6`, `packaging/dkms/kernel/7.4.0` | mainline 7.3.6's and 7.4's `drivers/gpu/drm/i915`, `drivers/platform/x86/intel_ips.h` and `include/drm/intel`, for distributions without a kernel source package; a kernel whose `include/drm/intel` differs is refused |
| `packaging/dkms/vendorKernel` | adds such a copy for another kernel version, from kernel.org |
| `packaging/arch/PKGBUILD` | the package for Arch and CachyOS |
| `packaging/debian/buildDeb` | the package for Ubuntu and Kubuntu, built with `dpkg-deb`; it rebuilds the initramfs, which carries `i915` there |

## How it works

The panel's controller is Apple's own (sink OUI `00-10-FA` in its
DisplayPort registers). The kernel's table of panels with known faults
marks every sink with that OUI "no PSR", so i915 never tries. With the
mark lifted and nothing else changed, the panel freezes on its last
picture at the first PSR entry, or goes black.

macOS's framebuffer driver, read in a disassembler and traced on the
same machine, writes two of the controller's vendor registers through
the DisplayPort AUX channel:

| register | value | when | without it |
|---|---|---|---|
| DPCD `0x4D2` | `01` | before the sink's PSR is enabled | the picture freezes |
| DPCD `0x4D4` | `01` (FIFO mode) | once before the first PSR entry after that | the panel goes black |

The driver makes the same two writes at the same points. i915 enables
the sink's PSR again at every panel power-on, so both are written again
after the panel has been off. macOS also writes `0x4DD = 01` when the
graphics engine enters its deepest power state; written right after
`0x4D4` the panel refuses it and later reports an error, after which
i915 keeps PSR off until the next boot, so the driver leaves it out.

The rest stays as i915 has it. macOS lets the panel's hot plug line end
PSR; i915 masks it, and the driver keeps that: the panel pulses that
line often while PSR runs, and unmasked each pulse ends PSR, about five
times a second, which costs more than PSR saves.

## Other Macs

`i915.apple_psr=1` on the kernel command line turns the change on for
every Mac with Apple's panel controller. The two writes may be what
other panels need too, or not; on a wrong guess the screen freezes or
goes black at the first still picture, and `i915.apple_psr=0` (or no
parameter, on any Mac but the MacBookPro14,3) gives the kernel's own
behaviour back. A report of either outcome helps (see "Report a
result").

## Report a result

Open an issue at
[github.com/dnlbtz/mbp143-display](https://github.com/dnlbtz/mbp143-display/issues)
with the model (`cat /sys/class/dmi/id/product_name`), the
distribution and kernel (`uname -r`), and the output of the three
commands in "Check that it works".

## Building from source

    git clone https://github.com/dnlbtz/mbp143-display
    cd mbp143-display/packaging/arch && makepkg -f    # Arch/CachyOS
    packaging/debian/buildDeb                         # Ubuntu, from the top

For a kernel version whose sources the package does not carry yet
(Arch/CachyOS): `packaging/dkms/vendorKernel 7.3.7` adds them from
kernel.org, and a new series needs its own `patches/<x.y>.patch`.

## License

GPL-2.0 (`LICENSE`); the i915 sources keep their own licence, mostly
MIT, as their headers say.
