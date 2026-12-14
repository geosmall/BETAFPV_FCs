# BETAFPV Flight Controllers

Archive of **factory (OEM) Betaflight configurations** for BETAFPV flight controllers.
These are the as-shipped settings captured from each board so they can be restored or
compared after tuning, flashing, or a full chip erase.

Boards were shipped on **Betaflight 4.5.x** (manufacturer `BEFH`, MSP API 1.46); see the table
below for the exact firmware per board. The fleet includes **two Pavo Pico IIs**: the
dRehmFlight test aircraft (backed up in `BETAFPVF405/`, still 4.5.0) and a Betaflight mule
upgraded to **2026.6.1** for CHIRP/sysid test flights — see
[Upgrade campaigns](#upgrade-campaigns-pavo_pico_ii_bf2026_upgrade) below.

## Boards

| Directory         | MCU       | Board name        | Product                            | Firmware |
| ----------------- | --------- | ----------------- | ---------------------------------- | -------- |
| `BETAFPVF405/`    | STM32F405 | `BETAFPVF405`     | Pavo Pico II (dRehmFlight test aircraft) | 4.5.0 |
| `BETAFPVG473/`    | STM32G473 | `BETAFPVG473`     | Air Brushless 4in1 FC (bare board) | 4.5.0    |
| `AIR75_G473/`     | STM32G473 | `BETAFPVG473`     | AIR75 (complete drone)             | 4.5.0    |
| `BETAFPVG473_V2/` | STM32G473 | `BETAFPVG473_V2`  | Bare board; two units (see below)  | 4.5.3; 2026.6.0-alpha |
| `PAVO20_PRO_II_G473/` | STM32G473 | `BETAFPVG473_V3` | Pavo20 Pro II Brushless (complete drone; ICM-42605) | 2025.12.2 |

`BETAFPVG473/` and `AIR75_G473/` both run the `BETAFPVG473` target but are **different
products** — the standalone Air Brushless 4in1 flight controller vs the complete AIR75 75mm
drone. BetaFPV's factory firmware sets `craft_name` to "AIR75" on the FC itself, so the craft
name alone does **not** distinguish them; the folder does. The `AIR75_G473/` backup additionally
has the external clock enabled (`system_hse_mhz = 8`); the `BETAFPVG473/` backups are factory
(HSI).

`BETAFPVG473_V2` is a newer hardware revision. Two units are archived, told apart by
`mcu_id`: the `20260605` backups (ICM-42688-P, Betaflight 4.5.3, factory defaults) and the
`20261213` backups (BMI270, Betaflight 2026.6.0-alpha, craft name "AIR75 F", tuned; its CLI
file adds `resource`, `timer` and `dma show`).

## CLI config backups

Each board directory holds two CLI text exports:

- **`BTFL_<craft>_<timestamp>_<board>.diff`** — output of `diff all`: only the settings
  that differ from firmware defaults, wrapped in `batch start` … `save`. This is the
  authoritative, replayable config.
- **`BTFL_cli_<craft>_<timestamp>_<board>.txt`** — the full Configurator CLI backup: a
  live `status` readout followed by the same `diff all`.

Filenames carry a `YYYYMMDD_HHMMSS` timestamp; the newest reflects the most recent capture.

### OEM firmware (`OEM/`)

The top-level `OEM/` folder archives **as-shipped factory firmware packages** downloaded from
BetaFPV support — one subfolder per product, each holding the compiled Betaflight `.hex` BetaFPV
flashes at the factory plus its matching `diff all` (saved with a `.txt` extension; despite the
name it is a pure `diff all`, not a full CLI backup). These are known-good reference builds for
re-flashing or comparing against later Betaflight versions. The `.hex` is the actual firmware
binary — do not treat it as editable config.

| Folder (`OEM/…`)                                | Product          | Board         | Firmware                 | Source |
| ----------------------------------------------- | ---------------- | ------------- | ------------------------ | ------ |
| `A75_0802SE_…_4.5.0 0520/`                      | AIR75            | `BETAFPVG473` | 4.5.0                    | [BetaFPV](https://support.betafpv.com/hc/en-us/articles/32986946281113) |
| `BF4.5.3 F405_20A_Pavo_Pico_ELRS 20260104/`     | Pavo Pico Ⅱ F405 | `BETAFPVF405` | 4.5.3 `.hex` / 4.5.0 `.txt` | [BetaFPV](https://support.betafpv.com/hc/en-us/articles/50758255044889) |
| `BF4.5.3 G473 3in1_12A_M75 Pro P1_ELRS_BMI270/` | Meteor75 Pro P1  | `BETAFPVG473` | 4.5.3                    | [BetaFPV](https://support.betafpv.com/hc/en-us/articles/53664040865817) |

The Pavo Pico Ⅱ package is internally inconsistent: the `.hex` binary is Betaflight **4.5.3**
(verified from the embedded version string), but the bundled `diff all` was captured on a unit
still running **4.5.0** (its `# version` line). The `.hex` is authoritative for the flashed
firmware; the `# version` line legitimately records the older build the dump came from. Meteor75
Pro P1 is a third product on the `BETAFPVG473` target (alongside the bare 4in1 FC and the AIR75
drone); it has no CLI-backup directory of its own — only this OEM package.

> **Note:** each `.diff` opens with `batch start`, then `defaults nosave`, which resets every
> setting back to firmware defaults in RAM only — nothing is committed and the board does not
> reboot. This
> gives the restore a clean baseline before the captured settings are applied on top; the
> trailing `save` then commits everything to flash at once. Because it is `nosave`, the
> reset is harmless on its own — powering off before `save` leaves the board unchanged.

## Bench safety: the VTX is powered over USB

On these BetaFPV G4 AIO boards the onboard 5.8 GHz VTX is powered over **USB**, not just from a
battery — so it transmits whenever the board is connected, even with no battery. **Attach the
VTX antenna (or set VTX power to 0 / pit) before you plug in USB**, or you can burn out the VTX
chip (transmitting into no antenna reflects RF back into the amplifier). A `status` line showing
`0S battery` does **not** mean the VTX is off — that only means no battery; USB still powers it.

## Generate and save your backup

Connect the FC, open the Betaflight Configurator, and go to the **CLI** tab.

1. Type `diff all` into the command box and press **Enter**.
2. Wait for the text scroll to stop completely.
3. Click the **Save to File** button in the bottom-right corner of the window.
4. Name the file clearly and save it to your computer.

## Restore or apply settings

1. Connect your drone to Betaflight and enter the **CLI** tab.
2. Click **Load from file** (bottom of the CLI tab) and select the `.diff` to apply.
3. Press **Enter** to run the loaded commands, and wait a few seconds for them to execute.
4. Type `save` and press **Enter** to finalize the changes and reboot.

> **Note:** the `.diff` files in this repo already end with a `save` command, so they
> normally finalize and reboot on their own. Step 4 is a catch-all — run it if the board
> didn't save for you (e.g. a diff saved without the trailing `save`).
>
> No **Load from file** button? Open the `.diff` in a text editor, copy all of it, paste into
> the CLI input box, then continue from step 3.

> **Warning:** these configs target specific hardware. Restoring a `.diff` to the wrong
> board, MCU, or firmware version can produce an unflyable or unsafe craft. Match the
> board name and Betaflight version before applying.

## Optional: enable HSE (external clock) on BETAFPVG473

The `BETAFPVG473` target ships with the internal oscillator (`SYSTEM_HSE_MHZ 0`, HSI). If your
specific board has a working 8 MHz crystal, you can switch it to the more accurate external
clock from the CLI:

```
set system_hse_mhz = 8
save
```

After it reboots, run `status` and check the clock source:

- `Clock=168MHz (PLLR-HSE)` → the crystal works; HSE is now active.
- `Clock=168MHz (PLLR-HSI)` → no usable crystal; it fell back. Revert with `set system_hse_mhz = 0` → `save`.

Notes:
- **Verify the crystal first** — this target is shared across several different boards, and
  whether they all carry a working crystal is unconfirmed, so don't assume yours matches another.
  The command above is itself the test (HSE vs HSI in `status`).
- It's a saved setting, so a full erase / reflash-to-defaults reverts it to HSI — re-apply or
  restore from a `.diff`.
- For working ESC reading too, run Betaflight **4.5.0/4.5.1 or ≥ 2025.12.1** (avoid 4.5.2–4.5.4).
- Full background and rationale: `configs/BETAFPVG473_GIT_TRACE.md`.

## Firmware build targets (`configs/`)

`configs/<BOARD_NAME>/config.h` holds the Betaflight **unified target definition** for each
board — the GPL-licensed source that describes the hardware (MCU, IMU, baro, OSD, default
serial RX) so firmware can be built or a custom build configured for it. These are *not* CLI
settings; they define the board, whereas the `.diff`/`.txt` files above tune it.

Each target uses the ICM42688P as its primary gyro/acc plus one or more alternate IMUs:

| Target               | MCU       | IMUs (primary + alt)                       | Notes                             |
| -------------------- | --------- | ------------------------------------------ | --------------------------------- |
| `BETAFPVF405`        | STM32F405 | ICM42688P + BMI270 + MPU6000               | analog OSD (MAX7456)              |
| `BETAFPVF405_ELRS`   | STM32F405 | ICM42688P + BMI270 + MPU6000               | CRSF serial RX baked in on USART3 |
| `BETAFPVG473`        | STM32G473 | ICM42688P + BMI270                         | CRSF on USART3                    |
| `BETAFPVG473_V2`     | STM32G473 | ICM42688P + BMI270 + ICM42622P + LSM6DSK320X | newer revision; no barometer    |
| `BETAFPVG473_V3`     | STM32G473 | ICM42688P + BMI270 + ICM42622P + LSM6DSK320X | CRSF on USART1 **and** USART3   |

Not every target has a matching CLI backup, and vice versa. The `config.h` files are tracked
to the **Betaflight 2025.12.4** released set (`betaflight/config` commit `1359bbecb`).

`configs/BETAFPVG473_V1_vs_V2_vs_V3.md` documents the hardware differences across the
`BETAFPVG473`, `_V2`, and `_V3` targets (clock source, IMU, barometer, gyro clock input, HD OSD,
motor/LED/gyro/ADC pin map).
`configs/BETAFPVG473_GIT_TRACE.md` traces the upstream `betaflight/config` history behind the
G473 gyro and HSE changes, and records the exact commit each archived `config.h` matches.
`configs/BETAFPVG473_IMU_ORIENTATION.md` establishes which physical directions the IMU's sensor
axes point on the AIR75 (V1) board, deriving it twice — from `GYRO_1_ALIGN CW180_DEG` and from
the OEM board photos plus the TDK datasheet — and tabulates the 90°-vs-180° offset that catches
people reading a chip's marking rotation off a photograph.
`configs/BETAFPVF405_IMU_ORIENTATION.md` covers the Pavo Pico II, which needs both alignment
layers: `GYRO_1_ALIGN CW270_DEG` from the target, plus `align_board_roll = 180` present only in
the CLI dumps — the board is installed inverted, so the sensor's Z axis points down in flight.

## Upgrade campaigns (`Pavo_Pico_II_BF2026_Upgrade/`)

This folder archives the migration of the fleet's **second Pavo Pico II — the Betaflight
mule** (`mcu_id 0036003f…`, a different physical unit from the dRehmFlight test aircraft
backed up in `BETAFPVF405/`, `mcu_id 0037004c…`) — from Betaflight **4.5.0 to 2026.6.1**
(Aug 2026), done to support CHIRP test flights for system identification. It is a
self-contained campaign record, not a board backup directory:

- `UPGRADE.md` — the full two-phase procedure (Phase 1: rebuild config and prove airworthy;
  Phase 2: CHIRP system-identification flights and Autotune review), including rollback paths.
- `4.5.0/` — the complete pre-upgrade record (CLI transcript, `diff all`/`dump all`, Modes
  screenshots) plus the OEM rollback `.hex` (duplicate of the `OEM/` copy, kept here so the
  folder works standalone).
- 2026.6.1 CLI captures from each campaign step, a Phase 1 blackbox log (`.BBL`), and the
  hand-written CLI paste blocks used for the migration.

Notable migration gotcha documented there: 4.5's `dshot_idle_value` was renamed `motor_idle`
in 2026.x, and pasting the old name fails silently — the loss was only found in the post-flash
dump. The campaign was then flown at the 2026.6 default idle (550) without issue, making that
the adopted value (BetaFPV's factory 4.5 config used 1150).

## Vendor page archives (`vendor_pages/`)

Snapshots of BetaFPV's own product listings for the boards and aircraft archived here, taken
because BetaFPV revises and retires listings without notice and these pages are the only
public record of some hardware detail (VTX power tables, motor/prop specs, pinout diagrams).
Nine products are captured: the Air 1S and F4 20A AIO flight controllers, the four Matrix 1S
G473 listings, and the AIR75, Meteor75 Pro P1, and Pavo Pico II aircraft.

Each `vendor_pages/<shopify-handle>/` holds:

- `product.json` — the canonical Shopify record, and the artifact that matters. It is the
  diffable one: a re-capture's `git diff` shows exactly which spec BetaFPV edited.
- `SPECS.md` — generated from `product.json`, with source URL and capture date. Regenerate
  it rather than hand-editing.
- `images/` — gallery and inline spec images at ≤1600px.
- `page.mhtml` — a full rendered-page snapshot (MHTML, RFC 2557) written by Chromium's
  `Page.captureSnapshot`. Readable in a Chromium-family browser (Edge or Chrome);
  **Firefox cannot open MHTML.**

Regenerate with `node vendor_pages/capture.mjs` and `node vendor_pages/capture_mhtml.mjs`
(the latter needs `npm install ws` and a Chromium-family browser). See
`vendor_pages/README.md` for the full policy.

**These are vendor claims, not configuration.** Nothing here is restorable to a flight
controller, and where a page disagrees with a CLI dump or a `configs/*/config.h`, the dump or
target wins. Only two product-to-board mappings are confirmed by hardware identifiers rather
than by name — the AIR75 (0802SE 23000KV motors matching its OEM package) and the Pavo Pico II
(STM32F405 in the description). The four `matrix-1s-*` pages are captured as G473 family
context and are **not** confirmed against any `board_name`; read `board_name` off the board
with the CLI instead of inferring a target from a product page.

## Scratch log

`betafpv_75mm.txt` at the repo root is a raw, unstructured CLI session log — six `version` +
`status` captures taken on the bench across `BETAFPVG473`, `BETAFPVG473_V2`, and `BETAFPVF405`
boards. It records firmware versions and live sensor/clock readouts only; it contains **no
settings** and is not a restorable backup.
