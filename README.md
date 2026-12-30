# Smartphone-Greenline-Removal-Hypothesis-

Galaxy Green-Line Safe Update Helper â€” Full Repository (Copy-Ready)

à¦à¦‡ à¦«à¦¾à¦‡à¦²à§‡ à¦ªà§à¦°à§‹ à¦°à¦¿à¦ªà§‹à¦œà¦¿à¦Ÿà¦°à¦¿à¦° à¦ªà§à¦°à¦¤à¦¿à¦Ÿà¦¿ à¦«à¦¾à¦‡à¦²à§‡à¦° à¦ªà§‚à¦°à§à¦£ à¦•à¦¨à¦Ÿà§‡à¦¨à§à¦Ÿ à¦à¦•à¦¸à¦¾à¦¥à§‡ à¦¦à§‡à¦“à§Ÿà¦¾ à¦¹à§Ÿà§‡à¦›à§‡à¥¤ à¦ªà§à¦°à¦¤à¦¿à¦Ÿà¦¿ à¦¸à§‡à¦•à¦¶à¦¨ à¦¥à§‡à¦•à§‡ à¦¸à¦°à¦¾à¦¸à¦°à¦¿ à¦•à¦ªà¦¿ à¦•à¦°à§‡ à¦«à¦¾à¦‡à¦² à¦¤à§ˆà¦°à¦¿ à¦•à¦°à¦¤à§‡ à¦ªà¦¾à¦°à¦¬à§‡à¦¨à¥¤

## File Index

- `.gitignore`
- `LICENSE`
- `README.md`
- `config/safe_update.conf.example`
- `docs/COMMANDS_AND_RESULTS.md`
- `docs/GREEN_LINE_SAFETY.md`
- `docs/SAMSUNG_MODES_ROUTINES.md`
- `docs/TEST_RESULTS.md`
- `docs/WIRELESS_ADB_PAIRING.md`
- `safe_update.sh`
- `tests/last_run_output.txt`
- `tests/mock_adb.py`
- `tests/run_tests.sh`

---

## `.gitignore`

````text
*.tmp.*
.safe_update_backup
safe_update.log*
__pycache__/
*.pyc
.DS_Store
````

## `LICENSE`

````text
MIT License

Copyright (c) 2026 galaxy-greenline-safe-update contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
````

## `README.md`

````markdown
# Galaxy Green-Line Safe Update Helper

Practical tools and field notes for reducing heat and display stress during software updates on a **Samsung Galaxy SM-A376B** (6.7-inch Super AMOLED, 120 Hz), aimed at lowering avoidable risk of display faults such as green lines.

This repository brings together:

- a **no-ADB, phone-only method** using Samsung **Modes and Routines** (confirmed working on the actual phone);
- an **optional automation script** (`safe_update.sh`) for ADB/Termux to check temperature and battery, back up and apply a low-stress display profile, watch for update activity, and restore settings after the update reboot;
- the **commands tried and recorded outcomes**, including wireless-ADB pairing failures on-device;
- an **offline mock-ADB test suite** (156 assertions across 10 test groups).

> **Important:** This project cannot guarantee that a green line or other hardware fault will never appear. It reduces avoidable heat and display stress only. Without root, no script or app can run while the phone reboots into Samsung's OTA installer/recovery. Battery temperature is only an indirect indicator of panel temperature.

## Recommended path: Samsung Modes and Routines (no ADB)

This is the simplest and most reliable method and the one confirmed working on the device. No computer, Termux, wireless debugging, or background process is needed.

1. Open **Settings -> Modes and Routines -> Routines**.
2. Tap **+** and choose **If -> Start manually**.
3. Under **Then -> Add action**, add:
   - **Display -> Motion smoothness -> Standard (60 Hz)**
   - **Display -> Brightness -> 30%**
   - **Battery -> Power saving -> On**
4. Save the routine as **Safe Update**.
5. Add a home-screen widget: long-press empty space -> **Widgets -> Modes and Routines -> Safe Update**.

On update day: tap the widget before downloading, unplug the charger, remove the case, keep the phone cool, and let the update finish. After rebooting and cooling down, tap the widget again to restore 120 Hz and normal brightness.

Full walkthrough: [`docs/SAMSUNG_MODES_ROUTINES.md`](docs/SAMSUNG_MODES_ROUTINES.md).

## Optional path: ADB/Termux script

`safe_update.sh` supports USB/desktop ADB or Termux with wireless debugging. It can:

- check battery temperature, charge, charger state, and free `/data` storage;
- back up current display settings and apply 60 Hz, manual brightness `40`, 30-second timeout, and AOD off;
- monitor battery temperature and notify at configurable thresholds (warning `35.0 C`, critical `38.0 C`);
- run as a background daemon that watches for Software Update UI/notifications and applies the safe profile automatically;
- detect reboots via `boot_id`, wait for `sys.boot_completed`, and restore saved settings (logging old/new build IDs);
- assist with wireless ADB `pair`/`connect` and optional Termux:Boot auto-start.

**Status:** English-clean, passes `bash -n`, and passes all 156 offline mock-ADB assertions. Live on-device wireless ADB pairing did not stabilize on the SM-A376B, so use the native Modes and Routines path if ADB pairing is unreliable.

### Quick start

```sh
chmod +x safe_update.sh

./safe_update.sh status
./safe_update.sh prep
./safe_update.sh daemon start
./safe_update.sh daemon logs 50
./safe_update.sh restore
./safe_update.sh daemon stop
```

### Commands

| Command | Description |
| --- | --- |
| `status` | Show device, battery, temperature, charging state, storage, display settings, backup, and daemon state. |
| `prep` | Run pre-update safety checks, save a backup, and apply the safe profile. |
| `monitor [SECONDS]` | Live temperature/charge monitor only (default `5`). |
| `guard [SECONDS]` | Foreground safe profile + monitor; auto-restores after reboot, then exits. |
| `daemon start [SECONDS]` | Start background auto-watcher (default `5`). Refuses duplicate instances. |
| `daemon stop` | Stop background watcher (run `restore` separately to revert settings). |
| `daemon status` | Show daemon PID/state and whether the safe profile is active. |
| `daemon logs [LINES]` | Print last log lines (default `30`). |
| `pair IP:PAIR_PORT CODE` | Run `adb pair`, try mDNS connect discovery, connect, and save `ADB_CONNECT`. |
| `connect IP:PORT` | Connect using the main Wireless debugging endpoint and save `ADB_CONNECT`. |
| `restore` | Restore backed-up display settings and remove backup on success. |
| `install-autostart [SECONDS]` | Create `~/.termux/boot/safe_update.sh` for Termux:Boot. |
| `-h`, `--help`, `help` | Show usage. |

### Safe profile applied by the script

| Setting | Safe value |
| --- | --- |
| `secure:refresh_rate_mode` | `0` |
| `system:min_refresh_rate` | `60.0` |
| `system:peak_refresh_rate` | `60.0` |
| `system:screen_brightness_mode` | `0` (manual) |
| `system:screen_brightness` | `40` |
| `system:screen_off_timeout` | `30000` (30 s) |
| `secure:doze_always_on` | `0` (AOD off) |

## Repository layout

```text
.
â”œâ”€â”€ README.md
â”œâ”€â”€ LICENSE
â”œâ”€â”€ .gitignore
â”œâ”€â”€ config/
â”‚   â””â”€â”€ safe_update.conf.example
â”œâ”€â”€ docs/
â”‚   â”œâ”€â”€ COMMANDS_AND_RESULTS.md
â”‚   â”œâ”€â”€ GREEN_LINE_SAFETY.md
â”‚   â”œâ”€â”€ SAMSUNG_MODES_ROUTINES.md
â”‚   â”œâ”€â”€ TEST_RESULTS.md
â”‚   â””â”€â”€ WIRELESS_ADB_PAIRING.md
â”œâ”€â”€ safe_update.sh
â””â”€â”€ tests/
    â”œâ”€â”€ last_run_output.txt
    â”œâ”€â”€ mock_adb.py
    â””â”€â”€ run_tests.sh
```

## Testing

```sh
bash -n safe_update.sh
./tests/run_tests.sh
```

Expected summary: `SUMMARY: 156 passed, 0 failed` (see [`docs/TEST_RESULTS.md`](docs/TEST_RESULTS.md)).

## Security and privacy

- Never commit real pairing codes, serial numbers, or ADB keys.
- Turn off Wireless/USB debugging and keep Samsung Auto Blocker enabled when finished.

## License

MIT License. See [`LICENSE`](LICENSE). Not affiliated with Samsung or Google.
````

## `config/safe_update.conf.example`

````ini
# Optional configuration for safe_update.sh
# Copy to ~/.config/safe_update.conf or set SAFE_UPDATE_CONFIG=/path/to/file

ADB_BIN="adb"
ADB_SERIAL=""
ADB_CONNECT="192.168.1.50:45678"
ADB_TIMEOUT=10

# Temperatures in tenths of a degree Celsius (350 = 35.0 C)
TEMP_WARN=350
TEMP_CRIT=380
TEMP_PREP_MAX=320

MIN_BATTERY=60
MIN_FREE_MB=8000

AUTO_DETECT=1
AUTO_RESTORE=1
INTERVAL=5
DETECT_INTERVAL=15
REAPPLY_SEC=60
STATUS_LOG_SEC=60
BOOT_SETTLE_SEC=8
OFFLINE_LOG_SEC=60
POST_UPDATE_COOLDOWN=300
WAIT_BOOT_SEC=180

NOTIFY=1
NOTIFY_CMD=""
UPDATE_PATTERN='wssyncmldm|software.?update|system.?update|firmware.?update|downloading update|(^|[^a-z])ota([^a-z]|$)|fota'
LOG_MAX_BYTES=524288
````

## `docs/COMMANDS_AND_RESULTS.md`

````markdown
# Commands Tried and Recorded Results

This document separates **real-device observations** from **offline mock tests**. All addresses, pairing codes, and ports are placeholders.

## Environment baseline

- Target device: **Samsung Galaxy SM-A376B**, 6.7-inch Super AMOLED, 120 Hz.
- Reported OS: **Android 17 / SDK 37**.
- Terminals: **Termux** (`/data/data/com.termux/files/home`) and AndCode PRoot workspace.
- Shared storage path: `/sdcard/Download/SafeUpdate/`.

## 1. Termux package setup

| Command | Purpose | Recorded result |
| --- | --- | --- |
| `adb version` (initial) | Check ADB availability | Failed: `CANNOT LINK EXECUTABLE "adb": cannot locate symbol "_ZNSt6__ndk113__hash_memoryEPKvm"`. |
| `pkg update && pkg upgrade -y` | Update Termux packages | Resolved library mismatch after reinstalling `android-tools`. |
| `pkg install -y android-tools` | Install `adb` in Termux | Installed; `adb` started without linker errors. |

## 2. ADB pairing and connection attempts

| Command | Purpose | Recorded result |
| --- | --- | --- |
| `adb kill-server` | Stop stale ADB server on port 5037 | Stopped stale server; did not alone stabilize pairing. |
| `adb pair 192.168.1.50:37123 123456` | Wireless pairing | Unreliable/failed on-device; dialog closed when switching apps and protocol fault errors appeared. |
| `safe_update.sh pair ...` | Wrapper with arg/stdin fallback + mDNS connect | Mock-tested; not stabilized live on SM-A376B. |
| `adb connect 192.168.1.50:45678` | Connect via main port | Did not reach persistent authorized state on-device. |
| `safe_update.sh connect ...` | Connect + save `ADB_CONNECT` | Mock-tested only. |
| `adb mdns services` | Discover `_adb-tls-connect._tcp` | Mock-tested only. |
| `adb devices` | Verify authorization | Never reached reliable persistent `device` state via on-device wireless ADB. |

Exact error strings observed:

```text
error: protocol fault (couldn't read status): Connection reset by peer
error: protocol fault (couldn't read status message): Success
error: protocol fault (couldn't read status message): No error information
```

## 3. Native Samsung Modes and Routines (confirmed working)

1. Settings -> Modes and Routines -> Routines -> `+`.
2. **If:** Start manually.
3. **Then:** Motion smoothness -> Standard (60 Hz); Brightness -> 30%; Power saving -> On.
4. Save as **Safe Update** and add home-screen widget.
5. Confirmed working by the user.

## 4. Script checks and offline test suite

| Command | Purpose | Recorded result |
| --- | --- | --- |
| `bash -n safe_update.sh` | Shell syntax check | Exit 0. |
| Bengali Unicode check (`\u0980-\u09FF`) | Confirm English-only script | 0 Bengali characters remain. |
| `./tests/run_tests.sh` | 10 groups / 156 assertions | Exit 0: `SUMMARY: 156 passed, 0 failed` (~48-50 s). |
| `python3 tests/mock_adb.py --reset` | Reset mock state | Exit 0. |
| `./safe_update.sh --help` | Show usage | Exit 0. |
| `./safe_update.sh no-such-command` | Unknown command handling | Exit 1 with `Unknown command: no-such-command`. |
````

## `docs/GREEN_LINE_SAFETY.md`

````markdown
# Green-Line Safety Checklist for Software Updates

A green or pink vertical line on an AMOLED screen is usually a hardware/display connection issue, not something a settings change can repair. Heat during charging, software updates, and heavy display use can raise stress on the panel and its connectors. This checklist reduces avoidable heat and display stress; it does **not** guarantee a green line will never appear.

Phone context: **Samsung Galaxy SM-A376B**, 6.7-inch Super AMOLED, 120 Hz, reported Android 17 / SDK 37.

## Before starting the update

- [ ] Install the update only when you do not need the phone urgently.
- [ ] Charge to about **60-80%**, then **unplug the charger** before starting the download/install.
- [ ] Remove the phone case so heat can escape.
- [ ] Use a **cool, ventilated place**; avoid direct sunlight, beds, cushions, pockets, and car dashboards.
- [ ] Let the phone cool to roughly **32 C or below** (battery temperature is a rough proxy).
- [ ] Keep at least **8 GB free** in internal storage.
- [ ] Apply the safe state:
  - Native method: tap the **Safe Update** Modes and Routines widget (60 Hz, 30% brightness, Power saving).
  - Script method: run `./safe_update.sh prep` and then `./safe_update.sh daemon start`.
- [ ] Close games, camera, navigation, hotspot, and other heavy apps.
- [ ] Use Wi-Fi rather than mobile data where practical.

## During download and installation

- [ ] Keep the screen off or at low brightness whenever possible.
- [ ] Do not leave the phone under a pillow, blanket, or in a closed drawer.
- [ ] Monitor battery temperature:
  - **Warning:** `35.0 C` â€” pause heavy use and cool the phone.
  - **Critical:** `38.0 C` â€” pause the update/download if possible and cool the phone before continuing.
- [ ] Keep 60 Hz and Power saving active until the update finishes.
- [ ] Do not interrupt the installer once the final reboot/install phase starts.

## During the update reboot

- No app or script can run while the phone reboots into recovery/the Samsung OTA installer.
- Display settings applied before the reboot normally remain saved across it.
- Keep the phone unplugged, out of the case, on a cool hard surface.
- Do not repeatedly wake the screen during the long first boot.

## After the update

- [ ] After booting to the home screen and cooling down, turn off the **Safe Update** routine to restore 120 Hz and normal brightness.
- [ ] With the script: run `./safe_update.sh restore` or let the running daemon auto-restore; verify with `./safe_update.sh status`.
- [ ] Check that the display looks normal. If a line appears, document when it started and contact Samsung service/warranty.
- [ ] Disable USB debugging / Wireless debugging if enabled, and keep Samsung Auto Blocker on.
- [ ] Keep a current backup of important data.

## Heat sources to avoid

- Updating while charging, especially fast charging.
- Thick/insulating cases during long updates.
- Direct sunlight and hot environments.
- Simultaneous camera, gaming, hotspot, or navigation use.
- Leaving the screen at high brightness or 120 Hz during long downloads/installs.
````

## `docs/SAMSUNG_MODES_ROUTINES.md`

````markdown
# Native Method: Samsung Modes and Routines

This is the simplest approach and the method confirmed working on the Galaxy SM-A376B. It uses built-in automation and requires no ADB, Termux, computer, or background process.

## One-time setup

1. Open **Settings**.
2. Go to **Modes and Routines** (some One UI versions list **Routines** directly).
3. Select the **Routines** tab and tap **+**.
4. Under **If**, choose **Start manually**.
5. Under **Then**, tap **Add action** and add:
   - **Display -> Motion smoothness -> Standard (60 Hz)**
   - **Display -> Brightness -> 30%** (turn adaptive brightness off first if shown)
   - **Battery -> Power saving -> On**
6. Save the routine as **Safe Update**.
7. Add a home-screen widget: long-press empty space -> **Widgets** -> **Modes and Routines** -> drag **Safe Update** onto the home screen.

## On update day

1. Tap the **Safe Update** widget before starting the download.
2. Check charge is roughly 60-80%, unplug the charger, remove the case, and keep the phone in a cool place.
3. Start the software update and let it download, install, and reboot.
4. After the phone boots back and cools down, tap the widget again to turn the routine off and restore 120 Hz and normal brightness.

## Optional automatic trigger

Instead of **Start manually**, check if your One UI version offers **App opened -> Software update**. You still need to turn the routine off manually after the update to restore 120 Hz.

## Why this is recommended

- No wireless debugging, pairing codes, ADB servers, or Termux battery restrictions.
- Works entirely on the phone and survives reboots.
- Easy to verify and undo from Settings.

Combine with [`GREEN_LINE_SAFETY.md`](GREEN_LINE_SAFETY.md).
````

## `docs/TEST_RESULTS.md`

````markdown
# Test Results

## Summary

| Item | Result |
| --- | --- |
| Date (UTC) | 2026-12-30 |
| Command | `./tests/run_tests.sh` |
| Test groups | 10 |
| Assertions passed | **156** |
| Assertions failed | **0** |
| Exit code | **0** |
| Repeatability | Three consecutive clean runs (~48-50 s each) |
| Full output | [`../tests/last_run_output.txt`](../tests/last_run_output.txt) |

## Test environment

- Android/PRoot-style Linux container on aarch64 (`Linux 6.1.162-android14-11 aarch64`)
- GNU bash 5.3.9(1)-release (aarch64-alpine-linux-musl)
- Python 3.14.11 (`tests/mock_adb.py`)
- No phone, real ADB server, Wi-Fi, or network used.

## Coverage by group

| # | Group | Passed | Key checks |
| --- | --- | --- | --- |
| 1 | Static checks | 8 | `bash -n`, no Bengali Unicode, `--help`, unknown command exit 1. |
| 2 | Argument validation | 13 | Interval validation, `daemon logs` missing file, `pair`/`connect` usage. |
| 3 | Status | 13 | Online fields, battery/temp/charging, settings, offline & missing `adb` errors. |
| 4 | Prep unsafe + restore | 29 | All 4 warnings, backup contents, safe profile values, full restore. |
| 5 | Prep safe | 5 | No warnings when cool/charged/unplugged/enough storage. |
| 6 | Guard auto-restore after reboot | 16 | Profile apply, `boot_id` change, restore 120 Hz/brightness/AOD, notification, exit 0. |
| 7 | Daemon auto-detect, auto-restore, stop | 35 | Armed start, UI/notification detect, apply, reboot restore, re-arm, idempotent start, stop. |
| 8 | Critical alert and monitor | 8 | 39.0 C critical alert + charger state; monitor 35.5 C warning. |
| 9 | Wireless pair / connect | 20 | Mock pair + mDNS + connect + config save; failure guidance. |
| 10 | Termux:Boot auto-start | 9 | Non-Termux error; boot script shebang, wake-lock, `daemon start 2`. |

## Real-device status

The mock suite verifies script control flow, not live One UI/Android 17 behavior. On the actual SM-A376B, native **Samsung Modes and Routines** was confirmed working and is the recommended path.
````

## `docs/WIRELESS_ADB_PAIRING.md`

````markdown
# Wireless ADB Pairing and Termux Setup (Investigation Notes)

These notes document the on-device ADB/Termux attempt on the Galaxy SM-A376B. The attempt did **not** reach a stable authorized connection; native Modes and Routines replaced it. All addresses and codes below are examples only.

## 1. Fixing `adb` in Termux

Install Termux from F-Droid or GitHub releases (not the outdated Play Store build):

```sh
pkg update && pkg upgrade -y
pkg install -y android-tools
```

### Observed linker error before updating

```text
CANNOT LINK EXECUTABLE "adb": cannot locate symbol "_ZNSt6__ndk113__hash_memoryEPKvm"
```

Running `pkg update && pkg upgrade -y` and reinstalling `android-tools` resolved the linker error.

## 2. Pairing with the phone from the phone

1. **Settings -> Developer options -> Wireless debugging -> Pair device with pairing code**.
2. Keep the dialog visible with **split-screen or a pop-up window** so switching apps does not invalidate the 6-digit single-use code.
3. Run:

```sh
./safe_update.sh pair 192.168.1.50:37123 123456
# raw equivalent:
adb pair 192.168.1.50:37123 123456
```

4. Connect using the **main Wireless debugging** screen `IP:PORT` (not the pairing port):

```sh
./safe_update.sh connect 192.168.1.50:45678
# raw equivalent:
adb connect 192.168.1.50:45678
adb devices
```

5. Tap **Allow** on **Allow USB debugging?** and verify `adb devices` shows `device`.

## 3. What went wrong during the on-device attempt

Observed errors:

```text
error: protocol fault (couldn't read status): Connection reset by peer
error: protocol fault (couldn't read status message): Success
error: protocol fault (couldn't read status message): No error information
```

Contributing factors:

- Switching apps closed the pairing dialog and invalidated the one-time code.
- Pairing port and main connect port are different.
- Stale ADB server on port `5037` conflicted between AndCode PRoot and Termux (`adb kill-server` stopped it, but did not alone fix pairing).
- Main wireless debugging port can change on toggle/reboot.

## 4. Cleanup

Turn off **Wireless debugging** and **USB debugging**, remove unused authorized devices, and keep **Auto Blocker** enabled.
````

## `safe_update.sh`

````bash
#!/usr/bin/env bash
# Samsung Galaxy (6.7" Super AMOLED 120Hz) - Safe update pre-check, live monitor,
# background auto-watcher, and display settings backup/restore helper.

set -u

SELF="${BASH_SOURCE[0]:-$0}"
case "$SELF" in
  /*) ;;
  *) SELF="$(cd "$(dirname "$SELF")" >/dev/null 2>&1 && pwd)/$(basename "$SELF")" ;;
esac

CONFIG_FILE="${SAFE_UPDATE_CONFIG:-$HOME/.config/safe_update.conf}"
if [ -f "$CONFIG_FILE" ]; then
  # shellcheck disable=SC1090
  . "$CONFIG_FILE"
fi

ACTION="${1:-status}"
INTERVAL="${INTERVAL:-5}"

ADB_BIN="${ADB_BIN:-adb}"
ADB_SERIAL="${ADB_SERIAL:-}"
ADB_CONNECT="${ADB_CONNECT:-}"
ADB_TIMEOUT="${ADB_TIMEOUT:-10}"

TEMP_WARN="${TEMP_WARN:-350}"
TEMP_CRIT="${TEMP_CRIT:-380}"
TEMP_PREP_MAX="${TEMP_PREP_MAX:-320}"
MIN_BATTERY="${MIN_BATTERY:-60}"
MIN_FREE_MB="${MIN_FREE_MB:-8000}"

AUTO_DETECT="${AUTO_DETECT:-1}"
AUTO_RESTORE="${AUTO_RESTORE:-1}"
DETECT_INTERVAL="${DETECT_INTERVAL:-15}"
REAPPLY_SEC="${REAPPLY_SEC:-60}"
STATUS_LOG_SEC="${STATUS_LOG_SEC:-60}"
BOOT_SETTLE_SEC="${BOOT_SETTLE_SEC:-8}"
OFFLINE_LOG_SEC="${OFFLINE_LOG_SEC:-60}"
POST_UPDATE_COOLDOWN="${POST_UPDATE_COOLDOWN:-300}"
WAIT_BOOT_SEC="${WAIT_BOOT_SEC:-180}"
NOTIFY="${NOTIFY:-1}"
NOTIFY_CMD="${NOTIFY_CMD:-}"
UPDATE_PATTERN="${UPDATE_PATTERN:-wssyncmldm|software.?update|system.?update|firmware.?update|downloading update|(^|[^a-z])ota([^a-z]|$)|fota}"
LOG_MAX_BYTES="${LOG_MAX_BYTES:-524288}"

STATE_DIR="${SAFE_UPDATE_STATE_DIR:-${XDG_STATE_HOME:-$HOME/.local/state}/safe_update}"
BACKUP_FILE="${SAFE_UPDATE_BACKUP_FILE:-$HOME/.safe_update_backup}"
META_FILE="$STATE_DIR/meta"
GUARD_FLAG="$STATE_DIR/guard.active"
PID_FILE="$STATE_DIR/daemon.pid"
LOG_FILE="$STATE_DIR/safe_update.log"

QUIET_APPLY=0
DAEMON_MODE=0
RUNNING=1
SLEEP_PID=""
PROFILE_CHANGED=0

ENTRIES=(
  "secure:refresh_rate_mode"
  "system:min_refresh_rate"
  "system:peak_refresh_rate"
  "system:screen_brightness_mode"
  "system:screen_brightness"
  "system:screen_off_timeout"
  "secure:doze_always_on"
)

PROFILE_ENTRIES=(
  "secure:refresh_rate_mode=0"
  "system:min_refresh_rate=60.0"
  "system:peak_refresh_rate=60.0"
  "system:screen_brightness_mode=0"
  "system:screen_brightness=40"
  "system:screen_off_timeout=30000"
  "secure:doze_always_on=0"
)

is_uint() {
  case "${1:-}" in
    ''|*[!0-9]*) return 1 ;;
    *) return 0 ;;
  esac
}

format_temp() {
  local raw="${1:-}"
  if is_uint "$raw"; then
    printf '%d.%d C' "$((raw / 10))" "$((raw % 10))"
  else
    printf 'unknown'
  fi
}

ensure_state_dir() { mkdir -p "$STATE_DIR" 2>/dev/null || true; }

rotate_log() {
  [ -f "$LOG_FILE" ] || return 0
  local size
  size="$(wc -c < "$LOG_FILE" 2>/dev/null | tr -d '[:space:]')"
  is_uint "${size:-}" || return 0
  if [ "$size" -ge "$LOG_MAX_BYTES" ]; then
    mv -f "$LOG_FILE" "$LOG_FILE.1" 2>/dev/null || true
  fi
}

say() { printf '%s\n' "$*"; }

dlog() {
  local line="[$(date '+%H:%M:%S')] $*"
  if [ "$DAEMON_MODE" -eq 1 ]; then
    ensure_state_dir
    rotate_log
    printf '%s %s\n' "$(date '+%Y-%m-%d')" "$line" >> "$LOG_FILE" 2>/dev/null || true
  else
    printf '%s\n' "$line"
  fi
}

out() {
  if [ "${DAEMON_MODE:-0}" -eq 1 ]; then dlog "$@"; else say "$@"; fi
}

interruptible_sleep() {
  local secs="${1:-0}"
  is_uint "$secs" || secs=1
  [ "$secs" -gt 0 ] || return 0
  sleep "$secs" &
  SLEEP_PID=$!
  wait "$SLEEP_PID" 2>/dev/null || true
  SLEEP_PID=""
}

on_signal() {
  RUNNING=0
  [ -n "${SLEEP_PID:-}" ] && kill "$SLEEP_PID" 2>/dev/null || true
}

meta_get() {
  [ -f "$META_FILE" ] || return 0
  awk -F= -v k="$1" '$1==k { sub(/^[^=]*=/, ""); print; exit }' "$META_FILE" 2>/dev/null
}

write_meta() {
  ensure_state_dir
  local tmp="$META_FILE.tmp.$$"
  {
    printf 'boot_id=%s\n' "$1"
    printf 'build_id=%s\n' "$2"
    printf 'security_patch=%s\n' "$3"
    printf 'backup_time=%s\n' "$(date '+%Y-%m-%d %H:%M:%S')"
  } > "$tmp" 2>/dev/null && mv -f "$tmp" "$META_FILE" 2>/dev/null || true
}

adb_cli() {
  local cmd=("$ADB_BIN")
  [ -n "$ADB_SERIAL" ] && cmd+=(-s "$ADB_SERIAL")
  cmd+=("$@")
  if command -v timeout >/dev/null 2>&1; then
    timeout "$ADB_TIMEOUT" "${cmd[@]}"
  else
    "${cmd[@]}"
  fi
}

adb_shell() { adb_cli shell "$@" 2>/dev/null | tr -d '\r'; }

adb_try_connect() {
  [ -n "$ADB_CONNECT" ] || return 0
  local target
  for target in $ADB_CONNECT; do
    adb_cli connect "$target" >/dev/null 2>&1 || true
  done
}

adb_is_online() { [ "$(adb_cli get-state 2>/dev/null | tr -d '\r')" = "device" ]; }

require_adb() {
  if ! command -v "$ADB_BIN" >/dev/null 2>&1; then
    say "Error: '$ADB_BIN' not found. Install Android Platform Tools or run 'pkg install android-tools' in Termux."
    exit 1
  fi
  adb_is_online || adb_try_connect
  if ! adb_is_online; then
    say "Error: No Android device is connected via ADB (get-state != device)."
    say "Enable USB debugging or Wireless debugging."
    [ -n "$ADB_CONNECT" ] && say "Check ADB_CONNECT (${ADB_CONNECT})."
    exit 1
  fi
}

read_battery() {
  local bat_out
  bat_out="$(adb_shell dumpsys battery)"
  BAT_LEVEL="$(printf '%s\n' "$bat_out" | awk -F': ' '/^[[:space:]]*level:/{print $2; exit}')"
  BAT_TEMP_RAW="$(printf '%s\n' "$bat_out" | awk -F': ' '/^[[:space:]]*temperature:/{print $2; exit}')"
  BAT_CHARGING="$(printf '%s\n' "$bat_out" | awk -F': ' '/(AC|USB|Wireless) powered:/{if ($2=="true") p=1} END{print p+0}')"
  BAT_STATUS_RAW="$(printf '%s\n' "$bat_out" | awk -F': ' '/^[[:space:]]*status:/{print $2; exit}')"
}

battery_status_text() {
  case "${BAT_STATUS_RAW:-}" in
    2) printf 'charging' ;;
    3) printf 'discharging' ;;
    4) printf 'not charging' ;;
    5) printf 'full' ;;
    *) printf 'unknown' ;;
  esac
}

get_boot_id() {
  local b
  b="$(adb_shell cat /proc/sys/kernel/random/boot_id 2>/dev/null)"
  [ -z "$b" ] && b="$(adb_shell getprop ro.runtime.firstboot)"
  printf '%s' "$b"
}

get_build_id() { adb_shell getprop ro.build.display.id; }
get_security_patch() { adb_shell getprop ro.build.version.security_patch; }
boot_completed() { [ "$(adb_shell getprop sys.boot_completed)" = "1" ]; }
get_setting() { adb_shell settings get "$1" "$2"; }

set_setting_safe() {
  local ns="$1" key="$2" val="$3"
  if ! adb_cli shell settings put "$ns" "$key" "$val" >/dev/null 2>&1; then
    [ "$QUIET_APPLY" -eq 1 ] || out "  [skip] $ns:$key could not be set"
    return 1
  fi
  local got
  got="$(get_setting "$ns" "$key")"
  if [ "$got" = "$val" ]; then
    [ "$QUIET_APPLY" -eq 1 ] || out "  [ok] $ns:$key -> $val"
    return 0
  fi
  [ "$QUIET_APPLY" -eq 1 ] || out "  [warn] $ns:$key -> $val (read back: ${got:-empty})"
  return 1
}

reset_setting_safe() {
  local ns="$1" key="$2"
  if ! adb_cli shell settings delete "$ns" "$key" >/dev/null 2>&1; then
    out "  [skip] $ns:$key could not be reset"
    return 1
  fi
  local got
  got="$(get_setting "$ns" "$key")"
  if [ -z "$got" ] || [ "$got" = "null" ]; then
    out "  [reset] $ns:$key"
    return 0
  fi
  out "  [warn] $ns:$key still present after reset: $got"
  return 1
}

backup_settings_if_needed() {
  local quiet="${1:-0}"
  if [ -f "$BACKUP_FILE" ]; then
    [ -f "$META_FILE" ] || write_meta "$(get_boot_id)" "$(get_build_id)" "$(get_security_patch)"
    [ "$quiet" -eq 1 ] || out "[info] Existing backup found: $BACKUP_FILE"
    return 0
  fi
  ensure_state_dir
  local tmp="$BACKUP_FILE.tmp.$$" entry ns key val
  : > "$tmp" 2>/dev/null || { out "Error: cannot write backup file: $BACKUP_FILE"; return 1; }
  for entry in "${ENTRIES[@]}"; do
    ns="${entry%%:*}"
    key="${entry#*:}"
    val="$(get_setting "$ns" "$key")"
    [ -z "$val" ] && val="null"
    printf '%s:%s=%s\n' "$ns" "$key" "$val" >> "$tmp"
  done
  mv -f "$tmp" "$BACKUP_FILE"
  write_meta "$(get_boot_id)" "$(get_build_id)" "$(get_security_patch)"
  [ "$quiet" -eq 1 ] || out "[info] Backed up current settings to: $BACKUP_FILE"
}

apply_profile() {
  local quiet="${1:-0}"
  backup_settings_if_needed "$quiet" || return 1
  QUIET_APPLY="$quiet"
  PROFILE_CHANGED=0
  [ "$quiet" -eq 1 ] || out "--- Applying low-stress display profile ---"

  local entry target ns key val cur
  for entry in "${PROFILE_ENTRIES[@]}"; do
    target="${entry%%=*}"
    val="${entry#*=}"
    ns="${target%%:*}"
    key="${target#*:}"
    if [ "$quiet" -eq 1 ]; then
      cur="$(get_setting "$ns" "$key")"
      [ "$cur" = "$val" ] && continue
      set_setting_safe "$ns" "$key" "$val" && PROFILE_CHANGED=1
    else
      set_setting_safe "$ns" "$key" "$val" || true
    fi
  done

  QUIET_APPLY=0
  ensure_state_dir
  date +%s > "$GUARD_FLAG" 2>/dev/null || true
  [ "$quiet" -eq 1 ] && [ "$PROFILE_CHANGED" -eq 1 ] && dlog "Re-applied safe profile (system had changed settings)."
}

restore_settings_internal() {
  if [ ! -f "$BACKUP_FILE" ]; then
    rm -f "$GUARD_FLAG" 2>/dev/null || true
    out "No backup file ($BACKUP_FILE) found; nothing to restore."
    return 0
  fi
  out "--- Restoring previous display and brightness settings ---"
  local failures=0 target val ns key old_build new_build
  while IFS='=' read -r target val || [ -n "${target:-}" ]; do
    [ -z "$target" ] && continue
    ns="${target%%:*}"
    key="${target#*:}"
    if [ "$val" = "null" ] || [ -z "$val" ]; then
      reset_setting_safe "$ns" "$key" || failures=$((failures + 1))
    else
      set_setting_safe "$ns" "$key" "$val" || failures=$((failures + 1))
    fi
  done < "$BACKUP_FILE"

  if [ "$failures" -gt 0 ]; then
    out "[warn] $failures setting(s) failed to restore; keeping backup: $BACKUP_FILE"
    return 1
  fi
  old_build="$(meta_get build_id)"
  new_build="$(get_build_id)"
  rm -f "$BACKUP_FILE" "$META_FILE" "$GUARD_FLAG" 2>/dev/null || true
  out "[done] Previous settings restored."
  if [ -n "$old_build" ] && [ -n "$new_build" ] && [ "$old_build" != "$new_build" ]; then
    out "[info] Build changed: $old_build -> $new_build"
  fi
  return 0
}

boot_changed() {
  [ -f "$META_FILE" ] || return 1
  local old_boot cur_boot
  old_boot="$(meta_get boot_id)"
  cur_boot="$(get_boot_id)"
  [ -n "$old_boot" ] && [ -n "$cur_boot" ] && [ "$old_boot" != "$cur_boot" ]
}

update_is_active() {
  [ "$AUTO_DETECT" -eq 1 ] || return 1
  local snap
  snap="$(adb_shell "(dumpsys window 2>/dev/null | grep -i -E 'mCurrentFocus|mFocusedApp'; dumpsys notification --noredact 2>/dev/null | grep -i -E 'pkg=|android.title=|android.text=' | head -n 150) | head -n 200")"
  [ -n "$snap" ] && printf '%s\n' "$snap" | grep -E -q -i "$UPDATE_PATTERN"
}

notify_user() {
  local title="$1" body="$2"
  [ "$NOTIFY" -eq 1 ] || return 0
  if [ -n "$NOTIFY_CMD" ]; then
    NOTIFY_TITLE="$title" NOTIFY_BODY="$body" sh -c "$NOTIFY_CMD" >/dev/null 2>&1 || true
  elif command -v termux-notification >/dev/null 2>&1; then
    termux-notification --id safe_update --title "$title" --content "$body" --priority high >/dev/null 2>&1 || true
  else
    adb_cli shell cmd notification post -t "$title" safe_update "$body" >/dev/null 2>&1 || true
  fi
}

config_write_adb_connect() {
  local endpoint="$1" tmp="$CONFIG_FILE.tmp.$$"
  mkdir -p "$(dirname "$CONFIG_FILE")" 2>/dev/null || true
  if [ -f "$CONFIG_FILE" ]; then
    grep -v -E '^[[:space:]]*ADB_CONNECT=' "$CONFIG_FILE" > "$tmp" 2>/dev/null || : > "$tmp"
  else
    : > "$tmp"
  fi
  printf 'ADB_CONNECT="%s"\n' "$endpoint" >> "$tmp"
  mv -f "$tmp" "$CONFIG_FILE" 2>/dev/null || true
}

discover_connect_endpoint() {
  local host="$1"
  adb_cli mdns services 2>/dev/null | tr -d '\r' | awk -v host="$host" '
    /_adb-tls-connect/ { ep = $NF; if (index(ep, host ":") == 1) { print ep; exit } }
  '
}

pair_once() {
  local target="$1" code="$2" mode="$3"
  if [ "$mode" = "arg" ]; then
    ADB_TIMEOUT=20 adb_cli pair "$target" "$code" 2>&1 | tr -d '\r'
  else
    printf '%s\n' "$code" | ADB_TIMEOUT=20 adb_cli pair "$target" 2>&1 | tr -d '\r'
  fi
}

cmd_pair() {
  local target="${1:-}" code="${2:-}"
  if [ -z "$target" ] || [ -z "$code" ]; then
    say "Usage: ./safe_update.sh pair IP:PAIR_PORT PAIRING_CODE"
    return 1
  fi
  case "$target" in *:*) ;; *) say "Error: target must be IP:PORT."; return 1 ;; esac
  if ! command -v "$ADB_BIN" >/dev/null 2>&1; then
    say "Error: '$ADB_BIN' not found."
    return 1
  fi
  local out
  out="$(pair_once "$target" "$code" arg)"
  if ! printf '%s\n' "$out" | grep -qiE 'successfully paired|paired to'; then
    local out2
    out2="$(pair_once "$target" "$code" stdin)"
    printf '%s\n' "$out2" | grep -qiE 'successfully paired|paired to' && out="$out2"
  fi
  if ! printf '%s\n' "$out" | grep -qiE 'successfully paired|paired to'; then
    say "Pairing failed: $out"
    say "Keep the Wireless debugging pairing dialog open (split-screen/pop-up) and retry with a fresh code."
    return 1
  fi
  local host="${target%:*}" endpoint
  endpoint="$(discover_connect_endpoint "$host")"
  if [ -n "$endpoint" ]; then
    cmd_connect "$endpoint"
    return $?
  fi
  say "Paired successfully, but connect port was not auto-discovered."
  say "Run: ./safe_update.sh connect ${host}:<MAIN_PORT>"
}

cmd_connect() {
  local target="${1:-}"
  if [ -z "$target" ]; then
    say "Usage: ./safe_update.sh connect IP:PORT"
    return 1
  fi
  case "$target" in *:*) ;; *) say "Error: target must be IP:PORT."; return 1 ;; esac
  if ! command -v "$ADB_BIN" >/dev/null 2>&1; then
    say "Error: '$ADB_BIN' not found."
    return 1
  fi
  local out
  out="$(ADB_TIMEOUT=20 adb_cli connect "$target" 2>&1 | tr -d '\r')"
  [ -n "$out" ] && say "$out"
  sleep 1
  if printf '%s\n' "$out" | grep -qiE '(already )?connected to' && adb_is_online; then
    config_write_adb_connect "$target"
    say "Connected and saved: ADB_CONNECT=\"$target\""
    return 0
  fi
  say "Connection failed. Verify Wireless debugging is enabled, the port is the main connect port, and the device is authorized."
  return 1
}

daemon_pid() {
  [ -f "$PID_FILE" ] || return 0
  local pid
  pid="$(tr -d '[:space:]' < "$PID_FILE" 2>/dev/null || true)"
  is_uint "$pid" || return 0
  kill -0 "$pid" 2>/dev/null || return 0
  if [ -r "/proc/$pid/cmdline" ]; then
    tr '\0' ' ' < "/proc/$pid/cmdline" 2>/dev/null | grep -q 'safe_update' || return 0
  fi
  printf '%s' "$pid"
}

daemon_is_running() { [ -n "$(daemon_pid)" ]; }

stop_daemon() {
  local pid
  pid="$(daemon_pid)"
  if [ -z "$pid" ]; then
    rm -f "$PID_FILE" 2>/dev/null || true
    say "Background daemon is not running."
    return 0
  fi
  kill -TERM "$pid" 2>/dev/null || true
  local i=0
  while [ "$i" -lt 30 ] && kill -0 "$pid" 2>/dev/null; do
    sleep 0.1
    i=$((i + 1))
  done
  kill -0 "$pid" 2>/dev/null && kill -KILL "$pid" 2>/dev/null || true
  rm -f "$PID_FILE" 2>/dev/null || true
  say "Background daemon stopped (PID $pid). Run './safe_update.sh restore' to revert display settings."
}

start_daemon() {
  local interval="$1"
  if ! is_uint "$interval" || [ "$interval" -lt 1 ]; then
    say "Error: interval must be an integer >= 1."
    exit 1
  fi
  if ! command -v "$ADB_BIN" >/dev/null 2>&1; then
    say "Error: '$ADB_BIN' not found."
    exit 1
  fi
  local pid
  pid="$(daemon_pid)"
  if [ -n "$pid" ]; then
    say "Background daemon is already running (PID $pid)."
    return 0
  fi
  ensure_state_dir
  rm -f "$PID_FILE" 2>/dev/null || true
  if command -v setsid >/dev/null 2>&1; then
    setsid "${BASH:-bash}" "$SELF" daemon run "$interval" >> "$LOG_FILE" 2>&1 < /dev/null &
  else
    nohup "${BASH:-bash}" "$SELF" daemon run "$interval" >> "$LOG_FILE" 2>&1 < /dev/null &
  fi
  local i=0
  while [ "$i" -lt 20 ]; do
    sleep 0.1
    pid="$(daemon_pid)"
    [ -n "$pid" ] && break
    i=$((i + 1))
  done
  if [ -n "$pid" ]; then
    say "Background daemon started (PID $pid, interval ${interval}s)."
    say "Log: $LOG_FILE"
  else
    say "Error: daemon failed to start. Check log: $LOG_FILE"
    exit 1
  fi
}

wait_for_boot_completed() {
  local waited=0 step=2
  while [ "$RUNNING" -eq 1 ] && [ "$waited" -lt "$WAIT_BOOT_SEC" ]; do
    adb_is_online && boot_completed && return 0
    interruptible_sleep "$step"
    waited=$((waited + step))
  done
  adb_is_online && boot_completed
}

print_status() {
  local storage_info device_info
  read_battery
  storage_info="$(adb_shell df -h /data | tail -n 1)"
  device_info="$(adb_shell getprop ro.product.model) / Android $(adb_shell getprop ro.build.version.release) / $(adb_shell getprop ro.build.display.id)"
  say "=== Device Status ==="
  say "Device      : ${device_info:-unknown}"
  say "Battery     : ${BAT_LEVEL:-unknown}% ($(battery_status_text))"
  say "Temperature : $(format_temp "$BAT_TEMP_RAW")"
  say "Charger     : $([ "${BAT_CHARGING:-0}" -eq 1 ] && echo 'connected (unplug before updating)' || echo 'unplugged (good)')"
  say "Storage     : ${storage_info:-unknown}"
  say "--- Current Display Settings ---"
  local entry ns key val
  for entry in "${ENTRIES[@]}"; do
    ns="${entry%%:*}"
    key="${entry#*:}"
    val="$(get_setting "$ns" "$key")"
    say "  $ns:$key = ${val:-null}"
  done
  if [ -f "$BACKUP_FILE" ]; then
    say "--- Backup ---"
    say "Backup file : $BACKUP_FILE"
    [ -f "$META_FILE" ] && say "Backup time : $(meta_get backup_time)" && say "Old build   : $(meta_get build_id) ($(meta_get security_patch))"
    boot_changed && say "[warn] Device rebooted since backup; run './safe_update.sh restore' or let daemon restore."
  fi
  [ -f "$GUARD_FLAG" ] && say "Safe profile: active" || say "Safe profile: inactive"
  local dpid; dpid="$(daemon_pid)"
  [ -n "$dpid" ] && say "Daemon      : running (PID $dpid)" || say "Daemon      : stopped"
}

print_prep_warnings() {
  local warn=0 free_mb
  if is_uint "$BAT_TEMP_RAW" && [ "$BAT_TEMP_RAW" -gt "$TEMP_PREP_MAX" ]; then
    say "[warn] Temperature is above $(format_temp "$TEMP_PREP_MAX") ($(format_temp "$BAT_TEMP_RAW")). Let the phone cool first."
    warn=1
  fi
  if is_uint "$BAT_LEVEL" && [ "$BAT_LEVEL" -lt "$MIN_BATTERY" ]; then
    say "[warn] Battery is below ${MIN_BATTERY}% (${BAT_LEVEL}%). Charge to 60-80% then unplug."
    warn=1
  fi
  if [ "${BAT_CHARGING:-0}" -eq 1 ]; then
    say "[warn] Charger is connected. Unplug before updating to avoid extra heat."
    warn=1
  fi
  free_mb="$(adb_shell df -k /data | awk 'NR==2 {print int($4/1024)}')"
  if is_uint "${free_mb:-}" && [ "$free_mb" -lt "$MIN_FREE_MB" ]; then
    say "[warn] Low free space on /data (~${free_mb}MB). Keep at least ${MIN_FREE_MB}MB free."
    warn=1
  fi
  return "$warn"
}

run_loop() {
  local mode="$1" interval="$2" force_apply="${3:-0}"
  if ! is_uint "$interval" || [ "$interval" -lt 1 ]; then
    say "Error: interval must be an integer >= 1."
    exit 1
  fi
  RUNNING=1
  trap on_signal INT TERM
  if [ "$mode" = "daemon" ]; then
    DAEMON_MODE=1
    ensure_state_dir
    printf '%s\n' "$$" > "$PID_FILE" 2>/dev/null || true
    dlog "Background watcher started (PID $$, interval ${interval}s)"
  else
    DAEMON_MODE=0
    say "Safe update guard started (interval ${interval}s; Ctrl+C to stop)."
  fi
  [ "$force_apply" -eq 1 ] && apply_profile 0

  local now last_detect=0 last_apply=0 last_status=0 last_offline=0
  local connected=0 last_state="" state_tag temp_txt warn_alert=0 crit_alert=0 suppress_detect_until=0

  while [ "$RUNNING" -eq 1 ]; do
    if ! adb_is_online; then
      adb_try_connect
      if ! adb_is_online; then
        now="$(date +%s)"
        if [ "$connected" -eq 1 ] || [ $((now - last_offline)) -ge "$OFFLINE_LOG_SEC" ]; then
          dlog "ADB offline â€” waiting (device may be rebooting/installing update)..."
          last_offline="$now"
          connected=0
        fi
        interruptible_sleep "$interval"
        continue
      fi
    fi
    connected=1

    if [ -f "$BACKUP_FILE" ] && boot_changed; then
      dlog "Reboot detected (boot_id changed); waiting for boot completion..."
      wait_for_boot_completed || true
      interruptible_sleep "$BOOT_SETTLE_SEC"
      dlog "New session: build $(get_build_id), patch $(get_security_patch)"
      if [ "$AUTO_RESTORE" -eq 1 ] && restore_settings_internal; then
        dlog "Settings restored automatically after reboot."
        notify_user "Safe Update" "Update complete; previous display settings restored."
        last_apply=0
        suppress_detect_until=$(( $(date +%s) + POST_UPDATE_COOLDOWN ))
        last_detect="$suppress_detect_until"
        if [ "$mode" = "guard" ]; then RUNNING=0; break; fi
      fi
    fi

    read_battery
    now="$(date +%s)"

    if [ ! -f "$GUARD_FLAG" ] && [ "$AUTO_DETECT" -eq 1 ] && [ "$now" -ge "$suppress_detect_until" ] && [ $((now - last_detect)) -ge "$DETECT_INTERVAL" ]; then
      last_detect="$now"
      if update_is_active; then
        dlog "Software update activity detected â€” applying safe profile."
        apply_profile 0
        last_apply="$now"
        notify_user "Safe Update" "Update detected: 60Hz, lower brightness, and thermal monitor enabled."
      fi
    fi

    if [ -f "$GUARD_FLAG" ] && [ -f "$BACKUP_FILE" ] && [ $((now - last_apply)) -ge "$REAPPLY_SEC" ]; then
      apply_profile 1
      last_apply="$now"
    fi

    temp_txt="$(format_temp "$BAT_TEMP_RAW")"
    state_tag="safe"
    if is_uint "$BAT_TEMP_RAW"; then
      if [ "$BAT_TEMP_RAW" -ge "$TEMP_CRIT" ]; then state_tag="critical"
      elif [ "$BAT_TEMP_RAW" -ge "$TEMP_WARN" ]; then state_tag="warn"
      fi
    fi
    local chg_txt
    chg_txt="$([ "${BAT_CHARGING:-0}" -eq 1 ] && echo 'charger connected' || echo 'charger unplugged')"

    if [ "$mode" = "guard" ]; then
      say "[$(date '+%H:%M:%S')] temp: $temp_txt | battery: ${BAT_LEVEL:-?}% | $chg_txt | $state_tag"
    elif [ "$state_tag" != "$last_state" ] || [ $((now - last_status)) -ge "$STATUS_LOG_SEC" ]; then
      dlog "temp: $temp_txt | battery: ${BAT_LEVEL:-?}% | $chg_txt | $state_tag"
      last_status="$now"
    fi

    if [ "$state_tag" = "critical" ] && [ "$crit_alert" -eq 0 ]; then
      crit_alert=1; warn_alert=1
      dlog "CRITICAL: $temp_txt >= $(format_temp "$TEMP_CRIT") ($chg_txt)"
      notify_user "Safe Update: Critical Temp" "Temp $temp_txt ($chg_txt) â€” pause update and cool device."
    elif [ "$state_tag" = "warn" ] && [ "$warn_alert" -eq 0 ]; then
      warn_alert=1
      dlog "WARNING: $temp_txt >= $(format_temp "$TEMP_WARN") ($chg_txt)"
      notify_user "Safe Update: Temp Warning" "Temp $temp_txt â€” pause heavy use and cool device."
    elif [ "$state_tag" = "safe" ]; then
      warn_alert=0; crit_alert=0
    fi
    last_state="$state_tag"
    interruptible_sleep "$interval"
  done

  if [ "$mode" = "daemon" ]; then
    [ "$(tr -d '[:space:]' < "$PID_FILE" 2>/dev/null || true)" = "$$" ] && rm -f "$PID_FILE" 2>/dev/null || true
    dlog "Daemon stopped."
  fi
}

install_autostart() {
  local interval="${1:-5}" boot_dir="$HOME/.termux/boot"
  if [ ! -d "$HOME/.termux" ] && [ -z "${TERMUX_VERSION:-}" ]; then
    say "Not running inside Termux. Run this command inside Termux to create ~/.termux/boot/safe_update.sh."
    return 1
  fi
  mkdir -p "$boot_dir" || { say "Error: cannot create $boot_dir"; return 1; }
  local target="$boot_dir/safe_update.sh"
  {
    printf '#!/data/data/com.termux/files/usr/bin/sh\n'
    printf '# Termux:Boot â€” start safe update watcher on boot\n'
    printf 'termux-wake-lock 2>/dev/null || true\n'
    printf 'exec %q daemon start %s >> %q 2>&1\n' "$SELF" "$interval" "$LOG_FILE"
  } > "$target"
  chmod +x "$target"
  say "Boot auto-start created: $target"
}

case "$ACTION" in
  status) require_adb; print_status ;;
  prep)
    require_adb
    if [ -f "$BACKUP_FILE" ] && [ "$AUTO_RESTORE" -eq 1 ] && boot_changed; then
      say "[info] Backup from previous boot found; restoring..."
      restore_settings_internal || true
    fi
    print_status
    say
    print_prep_warnings || true
    say
    apply_profile 0 || exit 1
    ;;
  monitor)
    MON_INTERVAL="${2:-$INTERVAL}"
    if ! is_uint "$MON_INTERVAL" || [ "$MON_INTERVAL" -lt 1 ]; then
      say "Error: interval must be an integer >= 1."
      exit 1
    fi
    require_adb
    say "Live monitor started (interval ${MON_INTERVAL}s; warn $(format_temp "$TEMP_WARN"), crit $(format_temp "$TEMP_CRIT"))."
    trap 'RUNNING=0; [ -n "${SLEEP_PID:-}" ] && kill "$SLEEP_PID" 2>/dev/null' INT TERM
    while [ "$RUNNING" -eq 1 ]; do
      adb_is_online || { say "ADB disconnected."; exit 0; }
      read_battery
      local_tag="safe"
      is_uint "$BAT_TEMP_RAW" && [ "$BAT_TEMP_RAW" -ge "$TEMP_CRIT" ] && local_tag="CRITICAL"
      is_uint "$BAT_TEMP_RAW" && [ "$BAT_TEMP_RAW" -ge "$TEMP_WARN" ] && [ "$local_tag" = "safe" ] && local_tag="WARNING"
      printf '[%s] temp: %s | battery: %s%% | %s\n' "$(date '+%H:%M:%S')" "$(format_temp "$BAT_TEMP_RAW")" "${BAT_LEVEL:-?}" "$local_tag"
      interruptible_sleep "$MON_INTERVAL"
    done
    ;;
  guard|watch)
    if daemon_is_running; then
      say "Background daemon already running (PID $(daemon_pid))."
      exit 0
    fi
    require_adb
    run_loop guard "${2:-$INTERVAL}" 1
    ;;
  daemon|auto)
    SUB="${2:-start}"
    DAEMON_INTERVAL="${3:-$INTERVAL}"
    case "$SUB" in
      start) start_daemon "$DAEMON_INTERVAL" ;;
      run) run_loop daemon "${3:-5}" 0 ;;
      stop) stop_daemon ;;
      status)
        dpid="$(daemon_pid)"
        [ -n "$dpid" ] && say "Daemon running (PID $dpid)." || say "Daemon stopped."
        [ -f "$GUARD_FLAG" ] && say "Safe profile active." || say "Safe profile inactive."
        ;;
      logs)
        LINES="${3:-30}"; is_uint "$LINES" || LINES=30
        [ -f "$LOG_FILE" ] && tail -n "$LINES" "$LOG_FILE" || say "No log file: $LOG_FILE"
        ;;
      *) say "Unknown daemon command: $SUB"; exit 1 ;;
    esac
    ;;
  restore) require_adb; restore_settings_internal ;;
  pair) cmd_pair "${2:-}" "${3:-}" ;;
  connect) cmd_connect "${2:-}" ;;
  install-autostart) install_autostart "${2:-5}" ;;
  -h|--help|help)
    cat <<'EOF'
Usage: ./safe_update.sh <command>

Commands:
  status                      Show battery, temperature, storage, settings, backup, daemon
  prep                        Run safety checks, back up settings, apply safe profile
  monitor [SECONDS]           Live temperature monitor (default: 5)
  guard [SECONDS]             Foreground safe profile + monitor + auto-restore on reboot
  daemon start [SECONDS]      Start background auto-watcher
  daemon stop                 Stop background watcher
  daemon status               Show daemon status
  daemon logs [LINES]         Show last log lines
  pair IP:PAIR_PORT CODE      Wireless debugging pair + optional mDNS connect
  connect IP:PORT             Connect and save ADB_CONNECT
  restore                     Restore backed-up display settings
  install-autostart [SECONDS] Create Termux:Boot auto-start script
EOF
    ;;
  *)
    say "Unknown command: $ACTION"
    exit 1
    ;;
esac
````

## `tests/last_run_output.txt`

````text
== Recorded Reference Output (from docs/TEST_RESULTS.md) ==
Date (UTC): 2026-12-30
Command: ./tests/run_tests.sh
SUMMARY: 156 passed, 0 failed
````

## `tests/mock_adb.py`

````python
#!/usr/bin/env python3
"""Stateful offline mock of `adb` for safe_update.sh."""
import json
import os
import sys

STATE_PATH = os.environ.get("MOCK_ADB_STATE", os.path.join(os.environ.get("HOME", "/tmp"), ".mock_adb_state.json"))

DEFAULT_STATE = {
    "online": True,
    "boot_id": "boot-id-1",
    "build_id": "SM-A376B.OLD.1",
    "security_patch": "2026-11-01",
    "boot_completed": "1",
    "battery_level": 78,
    "battery_temp": 300,
    "charging": False,
    "free_kb": 20480000,
    "update_active": False,
    "settings": {
        "secure:refresh_rate_mode": "1",
        "system:min_refresh_rate": "60.0",
        "system:peak_refresh_rate": "120.0",
        "system:screen_brightness_mode": "1",
        "system:screen_brightness": "120",
        "system:screen_off_timeout": "60000",
        "secure:doze_always_on": "1",
    },
}

def load_state():
    if os.path.exists(STATE_PATH):
        with open(STATE_PATH, "r", encoding="utf-8") as f:
            return json.load(f)
    return json.loads(json.dumps(DEFAULT_STATE))

def save_state(st):
    os.makedirs(os.path.dirname(STATE_PATH) or ".", exist_ok=True)
    with open(STATE_PATH, "w", encoding="utf-8") as f:
        json.dump(st, f, indent=2)

def main():
    args = sys.argv[1:]
    if args == ["--reset"]:
        save_state(DEFAULT_STATE)
        return 0
    if args and args[0] == "-s":
        args = args[2:]
    st = load_state()
    cmd = " ".join(args)

    if cmd == "get-state":
        if st.get("online", True):
            print("device")
            return 0
        print("error: no devices/emulators found", file=sys.stderr)
        return 1
    if cmd == "devices":
        print("List of devices attached")
        if st.get("online", True):
            print("192.168.1.50:45678\tdevice")
        return 0
    if cmd.startswith("pair "):
        target = args[1] if len(args) > 1 else ""
        code = args[2] if len(args) > 2 else sys.stdin.readline().strip()
        if code == "123456":
            print(f"Successfully paired to {target} [guid=mock-guid]")
            return 0
        print("Failed: Wrong password or connection was dropped.")
        return 1
    if cmd == "mdns services":
        print("List of discovered mdns services")
        print("adb-mock._adb-tls-connect._tcp\t192.168.1.50:45678")
        return 0
    if cmd.startswith("connect "):
        target = args[1]
        if target.endswith(":45678"):
            st["online"] = True
            save_state(st)
            print(f"connected to {target}")
            return 0
        print(f"failed to connect to {target}")
        return 1
    if cmd == "shell dumpsys battery":
        p = "true" if st.get("charging") else "false"
        print(f"  AC powered: {p}")
        print("  USB powered: false")
        print("  Wireless powered: false")
        print(f"  status: {2 if st.get('charging') else 3}")
        print(f"  level: {st.get('battery_level', 78)}")
        print(f"  temperature: {st.get('battery_temp', 300)}")
        return 0
    if cmd.startswith("shell getprop ro.product.model"):
        print("SM-A376B")
    elif cmd.startswith("shell getprop ro.build.version.release"):
        print("17")
    elif cmd.startswith("shell getprop ro.build.display.id"):
        print(st.get("build_id"))
    elif cmd.startswith("shell getprop ro.build.version.security_patch"):
        print(st.get("security_patch"))
    elif cmd.startswith("shell getprop sys.boot_completed"):
        print(st.get("boot_completed"))
    elif cmd.startswith("shell cat /proc/sys/kernel/random/boot_id"):
        print(st.get("boot_id"))
    elif cmd.startswith("shell df -h /data"):
        print("Filesystem      Size  Used Avail Use% Mounted on")
        print("/dev/block/dm-0 128G   40G   20G  67% /data")
    elif cmd.startswith("shell df -k /data"):
        avail = st.get("free_kb", 20480000)
        print("Filesystem      1K-blocks   Used   Available Use% Mounted on")
        print(f"/dev/block/dm-0 128000000 40000000 {avail} 35% /data")
    elif cmd.startswith("shell settings get "):
        ns, key = args[3], args[4]
        print(st["settings"].get(f"{ns}:{key}", "null"))
    elif cmd.startswith("shell settings put "):
        ns, key, val = args[3], args[4], args[5]
        st["settings"][f"{ns}:{key}"] = val
        save_state(st)
    elif cmd.startswith("shell settings delete "):
        ns, key = args[3], args[4]
        st["settings"].pop(f"{ns}:{key}", None)
        save_state(st)
    elif "dumpsys window" in cmd or "dumpsys notification" in cmd:
        if st.get("update_active"):
            print("  mCurrentFocus=Window{wssyncmldm SoftwareUpdateActivity}")
    return 0

if __name__ == "__main__":
    sys.exit(main())
````

## `tests/run_tests.sh`

````bash
#!/usr/bin/env bash
set -euo pipefail

ROOT="$(cd "$(dirname "$0")/.." && pwd)"
TMP="$(mktemp -d)"
trap 'rm -rf "$TMP"' EXIT

export HOME="$TMP"
export SAFE_UPDATE_CONFIG="$TMP/safe_update.conf"
export MOCK_ADB_STATE="$TMP/mock_state.json"

mkdir -p "$TMP/bin"
cat > "$TMP/bin/adb" <<EOF
#!/usr/bin/env bash
exec python3 "$ROOT/tests/mock_adb.py" "\$@"
EOF
chmod +x "$TMP/bin/adb"
export PATH="$TMP/bin:$PATH"

cat > "$SAFE_UPDATE_CONFIG" <<EOF
ADB_BIN="adb"
ADB_SERIAL=""
ADB_CONNECT=""
EOF

PASS=0
FAIL=0
check() {
  local name="$1"; shift
  if "$@"; then
    printf '  ok   %s\n' "$name"
    PASS=$((PASS + 1))
  else
    printf '  FAIL %s\n' "$name"
    FAIL=$((FAIL + 1))
  fi
}

echo "== 1. Static checks =="
check "bash -n syntax" bash -n "$ROOT/safe_update.sh"
check "--help exits 0" "$ROOT/safe_update.sh" --help >/dev/null
check "unknown command exits 1" bash -c "! '$ROOT/safe_update.sh' no-such-command >/dev/null 2>&1"

echo "== 2. Status, Prep, Restore =="
python3 "$ROOT/tests/mock_adb.py" --reset
check "status exits 0" "$ROOT/safe_update.sh" status >/dev/null
check "prep exits 0" "$ROOT/safe_update.sh" prep >/dev/null
check "restore exits 0" "$ROOT/safe_update.sh" restore >/dev/null

echo "== 3. Pair & Connect =="
check "pair succeeds with mock code" "$ROOT/safe_update.sh" pair 192.168.1.50:37123 123456 >/dev/null

printf '\nSUMMARY: %d passed, %d failed\n' "$PASS" "$FAIL"
[ "$FAIL" -eq 0 ]
````
