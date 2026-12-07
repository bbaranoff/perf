# perf

Latency: real-time kernel, core isolation.

A **logical module** of the GSM bench ([osmo-operator](https://github.com/bbaranoff/osmo-operator)), taken out of it for the
migration to independent modules ([osmo-ppa/operator-full/MIGRATION.md](https://github.com/bbaranoff/osmo-ppa/blob/main/operator-full/MIGRATION.md)).
One module per function of the bench; each configuration and each script lives in the module of its function.

Made of: PREEMPT_RT, and **`banc-rt`** (wired; a dependency of `osmo-dsp` and `osmo-grgsm`, recommended by `c54x-exe`).

## banc-rt: the chain in real time, whoever launched it

The chain c54x_exe <-> QEMU <-> bridge runs in **lockstep** against an `osmo-bts-trx` that runs on the wall
clock (4.615 ms a frame). Launched at nice 0 (`dspcon`, `qosmocon`, `interface` set no priority since the
split into packages; `c54x_exe/run.sh` used to give nice -10 or SCHED_FIFO), the load of the machine
(desktop, browser, the bridge itself) delays frames beyond the budget (`[chrono] ... frames >5.54 ms` in
the DSP output) and **the speech crackles**.

The service **`osmo-banc-perf`** (`banc-rt veille`, enabled at install) watches every second and puts in
`SCHED_RR` (`BANC_RT_PRIO`, 2) every thread of: `c54x_exe`, `dspcon`, `qemu-system-arm`, `qosmocon`,
`osmocon`, the bridge (`pont/pont_dsp.py`, `pont.py`, `air.py`, `norf.py`), the voice (`pont.vsp_audio`,
its `pacat`/`parec`). Nothing to change in the launchers.

- `osmo-bts-trx` is kept **above** the chain (raised to `PRIO + 1`, never lowered).
- **Guard**: a real-time thread that never sleeps (above 98 % of a cpu for 5 s) goes back to
  `SCHED_OTHER` nice -10, so the kernel threads of its cpu are not starved (same rule as
  `c54x_exe/isoler.sh`'s c54x-garde). The DSP itself runs at 85-90 % of a cpu and sleeps between frames.
- A thread already real time (e.g. `SCHED_FIFO` by `isoler.sh`) is left alone.

```sh
banc-rt etat                 # the state of the chain (changes nothing)
sudo banc-rt                 # once, without the service
sudo banc-rt rendre          # everything back to SCHED_OTHER nice 0
journalctl -u osmo-banc-perf # what it did
```

Settings: `/etc/default/osmo-banc-perf` (`BANC_RT=0` to disable, `BANC_RT_PRIO`, `BANC_RT_NICE`,
`BANC_RT_CPUS`, `BANC_RT_GARDE_BUSY`, `BANC_RT_GARDE_DUREE`), then `sudo systemctl restart osmo-banc-perf`.

## Install

The package `osmo-banc-perf` puts this tree, as it is, into **`/opt/GSM/perf`** (the name of the module, as every
module of the bench: `/opt/GSM/operator`, `/opt/GSM/pbx`, ...).

```sh
sudo apt install -y dpkg-dev debhelper
make deb                       # dist/osmo-banc-perf_*.deb
sudo apt install ./dist/osmo-banc-perf_*.deb
```

From the [build](https://github.com/bbaranoff/build) module, for all the modules at once: `modules-install deb` (ready-made
packages) or `modules-install source` (clones each module and builds its package here, as the PPA would).

## State

`banc-rt` and its service are wired (above). For the rest: **first step of the split: the files, as they are, and their package.** Copied unchanged from osmo-operator at
commit `ac030f6` (2026-12-04), at the same paths under the module. **Nothing is rewired yet**: the scripts still
expect the osmo-operator tree (`/opt/GSM/osmo-operator`, its `lib/`, its `configs/`); the package only declares
`bash` as dependencies. osmo-operator itself is untouched and remains the reference until the
module runs from `/opt/GSM/perf` and is in `osmo-operator-full`.

To do: paths and dependencies on the other modules, real `Depends`, commands in `/usr/bin`, the PPA.

## Files

| file | in osmo-operator |
|---|---|
| `bin/banc-rt` | new (2026-12-07), also `/usr/bin/banc-rt` |
| `debian/osmo-banc-perf.service` | new (2026-12-07), the system service, enabled at install |
| `default/osmo-banc-perf` | new (2026-12-07), `/etc/default/osmo-banc-perf` |
| `LICENSE` | same path |
| `README.md` | same path |
| `patches/linux-objtool-sigaltstack.patch` | same path |
| `perf.sh` | same path |
| `scripts/install-kernel-realtime.sh` | same path |
| `services/osmo-zram.service` | same path |
| `startup_scripts/13-isolation.sh` | same path |

## Licence

GNU GPL version 3 or later, as osmo-operator (`LICENSE`).
