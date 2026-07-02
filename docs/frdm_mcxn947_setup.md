# WallaBMC on NXP FRDM-MCXN947 — Setup Guide

This is a from-scratch, copy/paste guide to reproduce the build/flash/debug
environment for running [wallabmc](https://github.com/tenstorrent-riscv-software/wallabmc)
on an NXP FRDM-MCXN947 dev board. Written for Ubuntu 22.04 (should work
unmodified on later Ubuntu/Debian).

Board port branch: https://github.com/wrouwet/wallabmc/tree/frdm-mcxn947-port

## 0. What you need

- An FRDM-MCXN947 board and a USB-C cable, connected to the port labeled
  for the **MCU-Link** debug probe (not the target USB port).
- A free NXP account (for downloading LinkServer) at nxp.com.
- ~10GB free disk space, a decent internet connection (Zephyr's full
  module checkout is a few GB).

---

## 1. Install host build dependencies

```bash
sudo apt update && sudo apt install -y --no-install-recommends \
  git cmake ninja-build gperf ccache dfu-util device-tree-compiler wget \
  python3-dev python3-pip python3-setuptools python3-tk python3-wheel python3-venv \
  xz-utils file make gcc gcc-multilib g++-multilib libsdl2-dev libmagic1 \
  libusb-1.0-0-dev
```

### Python 3.12 is required

The Zephyr SDK toolchain installer needs Python >= 3.12. Ubuntu 22.04 ships
3.10, so add the deadsnakes PPA:

```bash
sudo add-apt-repository -y ppa:deadsnakes/ppa
sudo apt update
sudo apt install -y python3.12 python3.12-venv python3.12-dev
```

---

## 2. Create the west workspace

```bash
mkdir -p ~/wallabmc-workspace
python3.12 -m venv ~/wallabmc-workspace/.venv
source ~/wallabmc-workspace/.venv/bin/activate
pip install --upgrade pip
pip install west

cd ~/wallabmc-workspace
west init -m https://github.com/tenstorrent-riscv-software/wallabmc.git --mr main .
west update          # pulls Zephyr core + all HAL modules, several GB, takes a while
pip install -r zephyr/scripts/requirements.txt
```

> If you're working from your own fork instead of upstream, point `-m` at
> your fork's URL, e.g. `https://github.com/wrouwet/wallabmc.git` (and
> `--mr frdm-mcxn947-port` for this board-port branch).

From here on, always `source ~/wallabmc-workspace/.venv/bin/activate` in
any new shell before running `west`.

---

## 3. Install the Zephyr SDK (ARM toolchain)

```bash
cd ~/wallabmc-workspace
west sdk install -t arm-zephyr-eabi
```

This installs to `~/zephyr-sdk-<version>/` (e.g. `~/zephyr-sdk-1.0.1/`).
`-t arm-zephyr-eabi` restricts the download to just the ARM toolchain
(skip the flag to install every architecture's toolchain — several extra GB).

---

## 4. Install NXP LinkServer (flash/debug tool for the on-board MCU-Link probe)

1. Go to **nxp.com/linkserver**, sign in (free account), accept the EULA,
   and download the Linux **amd64.deb** package (there's a separate
   `arm64.deb` for Arm hosts — you want amd64 for a typical laptop/PC).
2. It downloads as a self-extracting installer, e.g.
   `LinkServer_26.6.137.x86_64.deb.bin`. Run it:

   ```bash
   chmod +x ~/Downloads/LinkServer_*.deb.bin
   ~/Downloads/LinkServer_*.deb.bin --target /tmp/linkserver-extract --noexec --keep
   sudo /tmp/linkserver-extract/install.sh acceptLicense skipIdeSelect
   ```

   (`skipIdeSelect` skips associating with MCUXpresso IDE, which we're not
   using here. `acceptLicense` accepts NXP's license non-interactively.)

3. This installs to `/usr/local/LinkServer_<version>/` and adds udev rules
   so the probe is usable without `sudo`. Note the exact install path —
   you'll need it on your `PATH` below.

4. Plug in the board and verify it enumerates:

   ```bash
   lsusb -d 1fc9:
   # Bus 001 Device 005: ID 1fc9:0143 NXP Semiconductors MCU-LINK FRDM-MCXN947 ...
   ```

   If it doesn't show up, replug the cable and make sure it's in the
   MCU-Link USB port, not the target USB port.

Add LinkServer to your `PATH` (adjust the version number to what you
installed):

```bash
export PATH="/usr/local/LinkServer_26.6.137:$PATH"
```

Add that line to your `~/.bashrc` if you don't want to repeat it every
session.

---

## 5. Build

```bash
source ~/wallabmc-workspace/.venv/bin/activate
cd ~/wallabmc-workspace

# wallabmc requires sysbuild (MCUboot + app) for all real hardware boards
west build -p always --sysbuild -b frdm_mcxn947/mcxn947/cpu0 wallabmc
```

Output lands in `build/wallabmc/zephyr/zephyr.signed.bin` (the signed app
image) and `build/mcuboot/zephyr/zephyr.bin` (the bootloader) — sysbuild
handles combining/flashing both.

Rebuild after code changes with the same command; drop `-p always` for
an incremental build (`-p auto` or omit `-p` entirely).

---

## 6. Flash

```bash
source ~/wallabmc-workspace/.venv/bin/activate
export PATH="/usr/local/LinkServer_26.6.137:$PATH"
cd ~/wallabmc-workspace
west flash
```

This programs both the MCUboot and app images via the on-board MCU-Link
probe and resets the target to run it. First run may print a note about
MCU-Link firmware being older than the bundled version — that's just
informational (`-u none` on manual LinkServer invocations skips the
firmware check if it ever gets in your way).

If you see a `ConnectionResetError` on a sysbuild flash (two images
flashed back-to-back can occasionally trip up the LinkServer backend),
just run `west flash` again — it's a transient hiccup, not a real error.

---

## 7. Open a UART terminal to interact with the board

The board's console is bridged through the MCU-Link probe's USB VCOM
interface — no separate USB-serial adapter needed. Find the device:

```bash
ls -la /dev/serial/by-id/ | grep -i mcu-link
# usually /dev/ttyACM0, but check by-id if you have other serial devices
```

**Settings: 115200 baud, 8N1, no flow control.**

Using `screen` (usually preinstalled):

```bash
screen /dev/ttyACM0 115200
```

- To exit `screen`: `Ctrl-A` then `k`, then `y` to confirm (or `Ctrl-A`
  then `\`).
- To open it in its own terminal window instead of taking over your
  current shell:

  ```bash
  gnome-terminal --title="WallaBMC Console" -- screen /dev/ttyACM0 115200
  ```

Using `minicom` instead:

```bash
minicom -D /dev/ttyACM0 -b 115200
```
(Exit with `Ctrl-A` then `X`.)

Reset the board (e.g. `west flash` again, or press the on-board RESET
button) while the terminal is open to watch it boot from scratch. You
should see:

```
*** Booting MCUboot v2.4.0-rc1-... ***
I: Starting bootloader
I: Bootloader chainload address offset: 0x14000
I: Jumping to the first image slot

                +---------------------+
                | Welcome to WallaBMC |
                +---------------------+
...
uart:~$
```

`uart:~$` is a live interactive Zephyr shell — type `help` for available
commands (e.g. `kernel threads`, `net iface`, `config` commands, etc.).

---

## 8. Debug (GDB over SWD)

Start a GDB server via LinkServer:

```bash
export PATH="/usr/local/LinkServer_26.6.137:$PATH"
cd ~/wallabmc-workspace
LinkServer gdbserver --probe '#1' -u none --core cm33_core0 \
  --gdb-port 3333 --semihost-port 8888 \
  -o /device/memory/1/flash-driver=MCXN9xx_S.cfx \
  -o /device/memory/1/location=0x10000000 \
  MCXN947:FRDM-MCXN947
```

In another terminal, attach GDB (adjust the SDK version path):

```bash
~/zephyr-sdk-1.0.1/gnu/arm-zephyr-eabi/bin/arm-zephyr-eabi-gdb-py \
  ~/wallabmc-workspace/build/wallabmc/zephyr/zephyr.elf \
  -ex "target extended-remote :3333"
```

Or use VS Code: the workspace already has `.vscode/launch.json` configured
("Debug (LinkServer / MCXN947 cpu0)") — just hit F5. It auto-starts the
gdbserver as a pre-launch task.

---

## 9. VS Code quick reference

Open `~/wallabmc-workspace` in VS Code (`code ~/wallabmc-workspace`). It
already has:

- `.vscode/tasks.json` — build / pristine build / flash / start-gdbserver
  tasks (Ctrl+Shift+B for the default build task)
- `.vscode/launch.json` — F5 to build-attach-debug via Cortex-Debug
- `.vscode/settings.json` — points IntelliSense/Python at the venv and SDK

Required extensions (`ms-vscode.cpptools`, `marus25.cortex-debug`) —
install if missing:

```bash
code --install-extension ms-vscode.cpptools
code --install-extension marus25.cortex-debug
```

> Note: the current `.vscode/tasks.json` build task targets the plain
> `hello_world` sample used for the initial toolchain sanity check. Point
> it at `wallabmc` with `--sysbuild` (see §5) if you want the build task
> to build the actual BMC firmware instead.

---

## 10. What's specific to this board port

Board support lives in 4 files (see the `frdm-mcxn947-port` branch):

- `boards/frdm_mcxn947_mcxn947_cpu0.conf` / `.overlay` — app-level Kconfig
  + devicetree (enables on-board LAN8741 Ethernet PHY/MAC, RTC, LEDs,
  reset button, and the `host-console-uart` alias)
- `sysbuild/mcuboot/boards/frdm_mcxn947_mcxn947_cpu0.conf` / `.overlay` —
  MCUboot's board-specific flash sector count and code-partition override

**Known limitations:**
- Persistent config storage is **disabled** (`CONFIG_PERSISTENT_STORAGE=n`)
  — settings won't survive reboot. The board's internal flash needs
  self-write relocation to enable it safely (like the existing STM32
  port), or NVS could target the external Winbond W25Q64 QSPI flash
  (currently disabled in devicetree) instead.
- `host-console-uart` is wired to the Arduino-header UART
  (`flexcomm2_lpuart2`, pins D0/D1) since there's no physical "host"
  wired to a devkit — wire an external target's serial console there if
  you want the console-bridge/logging feature to do anything.
- Ethernet has only been verified to bring up the driver
  (`eth_nxp_enet_qos_mac: Link is down` at boot with no cable) — DHCP has
  not yet been tested with a cable connected to a live network.
