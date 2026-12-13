# Reverse-Engineering the Festool CT-F I ↔ CT-F I/M BLE Protocol

This document records the investigation, dead ends, packet captures, and firmware lessons from reverse-engineering the **Festool CT-F I Bluetooth Remote Control (`#578499`)** and **CT-F I/M Receiver Module (`#578968`)** using only an **ESP32-C5** (running ESPHome / ESP-IDF) and **nRF Connect for Mobile** — with no dedicated BLE hardware sniffer and no soldering.

> **Privacy note:** All device MAC addresses and serial numbers below are sanitized placeholders (`AA:BB:CC:...`, `E0:23:3E:00:00:xx`, `40000001`).

---

## Table of Contents

1. [Goal & Initial Clues](#1-goal--initial-clues)
2. [Dead End #1: Emulating Service `0xFE39`](#2-dead-end-1-emulating-service-0xfe39)
3. [Breakthrough #1: Proximity Sniffing Raw BLE Advertisements](#3-breakthrough-1-proximity-sniffing-raw-ble-advertisements)
4. [Breakthrough #2: Triggering Connection & Mandatory SMP Bonding](#4-breakthrough-2-triggering-connection--mandatory-smp-bonding)
5. [Breakthrough #3: Reversed GATT Roles & Capturing the `0x03` Command](#5-breakthrough-3-reversed-gatt-roles--capturing-the-0x03-command)
6. [ESPHome / ESP-IDF Implementation Challenges & Fixes](#6-esphome--esp-idf-implementation-challenges--fixes)
7. [Evolution to Multi-Extractor & One-Click Auto-Discovery](#7-evolution-to-multi-extractor--one-click-auto-discovery)
8. [ON/OFF State Limitation](#8-onoff-state-limitation)
9. [Reproducible Playbook for Extending This Work](#9-reproducible-playbook-for-extending-this-work)

---

## 1. Goal & Initial Clues

The objective was to emulate a physical Festool **`CT-F I`** hose-mounted remote (`#578499`) on an **ESP32-C5** running **ESPHome** so Home Assistant could start and stop a Festool dust extractor equipped with the **`CT-F I/M`** receiver (`#578968`).

Initial inspection of a real `CT-F I` remote with **nRF Connect** showed:
- Nordic Secure DFU Service (`0xFE59`)
- Proprietary Festool Service **`0xFE39`** (`0000fe39-0000-1000-8000-00805f9b34fb`):
  - `3734fe01-c847-11e6-9d9d-cec0c932ce01` `[W]`
  - `3734fe02-c847-11e6-9d9d-cec0c932ce01` `[N]`
  - `3734fe03-c847-11e6-9d9d-cec0c932ce01` `[WNR]`
- Standard Device Information Service (`0x180A`): Manufacturer `"Festool"`, Model `"10029918"`, Serial Number (`0x2A25`)
- Raw advertising + scan response data containing Service UUID `0xFE39`, Festool Manufacturer Data (Company ID **`0x044F`**), and local name `"CT-F I"`.

---

## 2. Dead End #1: Emulating Service `0xFE39`

The first prototype emulated the `0xFE39` advertisement, `0x044F` manufacturer data, and the `0xFE39` / `0x180A` GATT server on the ESP32-C5.

- **Result:** nRF Connect discovered and connected to the ESP32-C5 cleanly, **but the `CT-F I/M` dust extractor completely ignored it** — zero connection events during either pairing or normal operation.
- **Takeaway:** `0xFE39` is the **Festool Work App** management/configuration service, *not* the remote-control trigger protocol. Additionally, older community discussions (such as `gilbertf/libft` on the Festool Owners Group forum) focused on the wired internal bus between the Bluetooth module and extractor, leaving the over-the-air BLE control handshake undocumented.

---

## 3. Breakthrough #1: Proximity Sniffing Raw BLE Advertisements

Because nRF Connect hides or aggregates short transient BLE bursts, we flashed a lightweight **proximity raw-ADV sniffer** onto the ESP32-C5 using `esp32_ble_tracker` (active scanning, filtering by RSSI / nearby devices, logging exact raw `ADV` and `SCAN_RSP` hex payloads and address types).

Running three controlled tests next to the ESP32-C5 revealed the exact advertising layer:

### Test A — Real `CT-F I` Remote (Normal / Pairing Trigger)
```text
MAC=E0:23:3E:00:00:01 (RANDOM) Name='' ADV(9)=02.01.04.05.16.3A.FE.03.00 RSP(0)=none
```
Decoded byte-by-byte:
- `02 01 04` — Flags (`0x04`: BR/EDR Not Supported)
- `05 16 3A FE 03 00` — 16-bit Service Data UUID **`0xFE3A`**, payload **`03 00`**
- Address type: **BLE Static Random Address** (`BLE_ADDR_TYPE_RANDOM`, top two bits of the first byte = `11`, i.e., `0xC0`–`0xFF`).

### Test B — Real `CT-F I` Remote (Extended / App Mode)
```text
MAC=E0:23:3E:00:00:01 (RANDOM) Name='CT-F I'
ADV(10)=02.01.05.02.0A.00.03.02.39.FE
RSP(21)=0C.FF.4F.04.00.<model:4B LE>.<serial:4B LE>.07.08.43.54.2D.46.20.49
```

### Test C — `CT-FM I` Extractor (Pairing Button Held ~3 s → Fast Flash)
```text
MAC=CC:00:00:00:00:01 (RANDOM) Name='CT-FM I'
ADV(10)=02.01.05.02.0A.00.03.02.39.FE
RSP(22)=0C.FF.4F.04.00.<model:4B LE>.<serial:4B LE>.08.08.43.54.2D.46.4D.20.49
```

### Key Discoveries from Proximity Sniffing
1. **The trigger UUID is `0xFE3A`, not `0xFE39`.**
2. **Slow flash vs. Fast flash on the extractor:**
   - A **1-second tap** (slow blue flash) is for Bluetooth battery packs and ignores `0xFE3A` remotes.
   - A **3-second hold** (fast blue flash, active for 60 s) puts the `CT-FM I` into remote-pairing mode.
3. **Decoding Festool Manufacturer Data (`0x044F`):**
   - `md.data[0]` = flags (`0x00`)
   - `md.data[1..4]` = 32-bit little-endian model/article identifier
   - `md.data[5..8]` = 32-bit little-endian **device serial number** (verified against printed serial numbers on both the remote and extractor!)
4. **Why the extractor MAC cannot be computed from its serial number:**
   - Nordic nRF52 chips assign a factory-programmed 46-bit hardware random Static Address (FICR), completely independent of Festool's serial number. However, because the fast-flashing extractor broadcasts `0x044F` with its serial number and name `"CT-FM I"`, the ESP32-C5 can auto-discover it during pairing.

---

## 4. Breakthrough #2: Triggering Connection & Mandatory SMP Bonding

When we configured the ESP32-C5 to set a Static Random MAC and broadcast the exact 9-byte raw `0xFE3A` packet (`02 01 04 05 16 3A FE 03 00`):

1. **Slow flash on extractor:** Nothing happened.
2. **Fast flash on extractor:** Within ~200 ms, **`CT-FM I` connected immediately** (`ESP_GATTS_CONNECT_EVT`) and its blue LED turned **solid blue**!
3. **Stuck on solid blue (unbonded):** The extractor sat connected without starting the motor, and when powered off, Bluedroid logged `Deleting unpaired device`.
4. **Adding SMP Security Request:** Sending `esp_ble_set_encryption(peer_bda, ESP_BLE_SEC_ENCRYPT_NO_MITM)` immediately in `on_connect` (with `io_capability: none` and `auth_req_mode: sc_bond`) completed **LE Secure Connections "Just Works" bonding** in ~0.8 s (`Authentication complete`, `mode = 9`).
5. **Still no motor start:** Even after bonding, the extractor waited silently. Something had to be sent *over the encrypted GATT link*.

---

## 5. Breakthrough #3: Reversed GATT Roles & Capturing the `0x03` Command

### Step A — Inspecting the Extractor's Own GATT Table
Connecting to the fast-flashing `CT-FM I` with nRF Connect revealed that the **extractor itself** hosts Service **`0xFE3A`** (`0000fe3a-0000-1000-8000-00805f9b34fb`) with two characteristics:
- `5f270001-7f6b-452b-bccf-c3f18104389c` (`[R W WNR]`)
- `5f270003-7f6b-452b-bccf-c3f18104389c` (`[R W WNR]`)

Reading both characteristics after bonding returned `0 bytes` — proving they are write-triggered commands rather than readable state registers.

### Step B — Turning the ESP32-C5 into a Fake Extractor (Capturing the Real Remote)
Instead of needing an expensive over-the-air BLE sniffer or MITM proxy, we temporarily turned the ESP32-C5 into a **fake `CT-FM I` extractor**:
- **GAP Central (`ble_client`)** connecting automatically whenever the real `CT-F I` remote advertised.
- **GATT Server (`esp32_ble_server`)** exposing Service `0xFE3A` with characteristics `5f270001` and `5f270003` and logging every incoming write.

Pressing the physical `CT-F I` remote immediately captured the entire secret:

```text
[First press — Pairing]
ADV MAC=E0:23:3E:00:00:01 len=9 data=02.01.04.05.16.3A.FE.03.00
auth success type = 1 mode = 9
>>> WRITE 5f270001 (len=1): 03 <<<
Remote disconnected (~100 ms later)

[Subsequent presses — Already Bonded]
ADV MAC=E0:23:3E:00:00:01 len=0 data=          <-- 0-byte ADV_DIRECT_IND!
auth success type = 1 mode = 9
>>> WRITE 5f270001 (len=1): 03 <<<
Remote disconnected (~100 ms later)
```

### The Complete Protocol Picture
Festool intentionally **separates and reverses** the typical BLE GAP and GATT roles so the coin-cell remote can sleep between presses:

| Layer | Remote (`CT-F I` / ESP32-C5) | Extractor (`CT-FM I`) |
| :--- | :--- | :--- |
| **GAP** (connection setup) | **Peripheral** — broadcasts `0xFE3A` (pairing) or 0-byte `ADV_DIRECT_IND` (toggle) | **Central** — continuously scans and initiates `CONNECT_IND` |
| **SMP** (security) | Requests LE Secure Connections Just Works bonding / LTK re-encryption | Completes ECDH bonding (first time) or fast LTK re-encryption |
| **GATT** (control command) | **Client** — writes **`0x03`** (Write With Response) to `5f270001`, waits ~200 ms, disconnects | **Server** — hosts `0xFE3A` / `5f270001`, acknowledges write, and toggles motor ON/OFF |

---

## 6. ESPHome / ESP-IDF Implementation Challenges & Fixes

Translating the decoded protocol into a fast, reliable ESPHome configuration uncovered several subtle ESP-IDF / Bluedroid behaviors:

### 1. Opening a GATT Client on an Incoming GAP Peripheral Link
- In ESPHome, incoming GAP Peripheral connections are handled by `esp32_ble_server: on_connect:`.
- Inside `on_connect:`, the ESP32-C5 requests encryption (`esp_ble_set_encryption`), waits until `id(ctfm_client)->is_paired()` becomes `true`, sets `BLE_ADDR_TYPE_RANDOM`, and calls `id(ctfm_client)->connect()`.
- Bluedroid recognizes the existing encrypted ACL handle to that peer MAC and attaches the GATT Client directly onto the active connection!

### 2. Fixing a 4 ms `on_connect` Race Condition
- Initially, calling `ble_client.ble_write` immediately inside `ble_client: on_connect:` logged:
  ```text
  [W][ble_client.automation:172]: Cannot write to BLE characteristic - not connected
  ```
- **Cause:** ESPHome's `BLEClientConnectTrigger` fired ~4 ms before `BLEClientWriteAction` finished caching the discovered characteristic handle on `ESP_GATTC_SEARCH_CMPL_EVT`.
- **Fix:** Adding `- delay: 50ms` immediately before `- ble_client.ble_write:` completely eliminated the race — and toggled the dust extractor ON and OFF reliably on the very first test!

### 3. Speeding Up Toggles from ~2.5 s to ~0.5 s (NVS GATT Caching)
- On every connection, full GATT service discovery took ~1.9 s (making each button press ~2.5 s).
- **Failed shortcut (manual handle caching):** Caching handle `0x001C` manually and calling `esp_ble_gattc_write_char()` directly without discovery appeared to return `ESP_OK`, **but the extractor stopped responding on subsequent presses** (it wouldn't turn off).
  - **Root cause:** Without Bluedroid NVS caching enabled, ESPHome's `BLEClientBase::release_services()` invokes `esp_ble_gattc_cache_clean()` on disconnect, wiping Bluedroid's internal handle table so raw writes to `0x001C` fail silently.
- **Proper fix:** Enabling ESP-IDF's native Bluedroid NVS cache in `sdkconfig_options`:
  ```yaml
  esp32:
    framework:
      type: esp-idf
      sdkconfig_options:
        CONFIG_BT_GATTC_CACHE_NVS_FLASH: "y"
  ```
  With this single flag, Bluedroid persists the GATT table per extractor MAC in NVS flash across disconnects and reboots, keeping standard `ble_client.ble_write` working reliably at **~0.5 s** per toggle.

### 4. ESPHome Logger Validation Rule
- Per-component log overrides under `logger: logs:` must be at least as severe as the global `logger: level:`. Using global `level: INFO` with `esp32_ble: ERROR`, `esp32_ble_client: WARN`, and `esp32_ble_server: WARN` keeps logs clean and valid.

---

## 7. Evolution to Multi-Extractor & One-Click Auto-Discovery

Once the core single-extractor toggle worked reliably, three usability upgrades shaped the final repository:

1. **Coexistence with physical `CT-F I` remotes:**
   - Festool extractors store up to **5 bonded remotes**. Assigning the ESP32-C5 a distinct Static Random `Remote MAC` (top two bits = `11`, e.g., `E0:23:3E:00:00:01`) lets Home Assistant and physical hose remotes work side-by-side without interfering.
2. **Runtime configuration & multi-extractor queueing (`festool-ctfi-dual.yaml`):**
   - Moving `Extractor MAC`, `Remote MAC`, and `Remote Serial` into Home Assistant `template` `text` entities (`restore_value: true`) eliminated hardcoded MACs in YAML.
   - Because normal `MAN` presses use **directed advertising (`ADV_DIRECT_IND`)** aimed at a single extractor MAC, one ESP32-C5 can control 2+ extractors cleanly by swapping `ctfm_client->set_address(...)` inside a `mode: queued` ESPHome script. Bluedroid automatically maintains separate bonds and NVS GATT caches per extractor MAC.
3. **One-click BLE auto-discovery during pairing:**
   - Rather than requiring nRF Connect to look up each extractor's random MAC, pressing **Pair** runs a brief (≤ 4 s) on-demand active scan (`esp32_ble_tracker`, `continuous: false`, `active: true`), matches Festool's `0x044F` manufacturer data (ignoring `"CT-F I"` remotes and `"BP "` battery packs), auto-fills & persists `Extractor MAC` in Home Assistant/flash, and immediately proceeds to `0xFE3A` pairing.

---

## 8. ON/OFF State Limitation

We verified directly against the `CT-FM I` hardware that the ESP32-C5 cannot determine whether the extractor motor is running over BLE alone:
- Outside of the 60-second pairing window, `CT-FM I` emits no BLE advertisements.
- Reading `5f270001` and `5f270003` returns `0 bytes`, and `0x03` is a stateless toggle.
- Because the extractor can also be started by a corded tool plugged into its outlet, the front panel, or a physical `CT-F I` remote, reliable state feedback requires an external sensor — most simply a **15 A / 16 A power-monitoring smart plug** paired with a Home Assistant Template Switch (see [README.md](../README.md#detecting-onoff-state-power-monitoring)).

---

## 9. Reproducible Playbook for Extending This Work

If you want to reverse-engineer other Festool BLE accessories (such as Bluetooth battery packs `BP ...`, suction power controls, or `0xFE39` Festool Work App telemetry), the same zero-cost methodology applies:

1. **Proximity Raw-ADV Sniffer (ESP32 + `esp32_ble_tracker`):**
   - Enable `active: true` and log raw `ADV` + `SCAN_RSP` bytes, address type (`PUBLIC` vs `RANDOM`), and RSSI for nearby devices (`RSSI > -60 dBm`) across every button state (idle, short press, 3 s hold, pairing).
2. **Enumerate the Peer's GATT Table (nRF Connect):**
   - Connect while the device is advertising (e.g., fast-flash mode) and record all services, characteristic UUIDs, properties (`R`, `W`, `WNR`, `N`, `I`), and whether reads/writes trigger bonding.
3. **Impersonate the Opposite Role on an ESP32:**
   - To see what a peripheral *writes* (like the real `CT-F I` button), run a GAP Central + GATT Server on the ESP32 exposing the target service UUIDs with `on_write` hex logging, bond with the real device, and press its buttons.
   - To see what a central *writes* (like the Festool Work App), advertise the target device's exact `ADV` + `SCAN_RSP` bytes and log incoming GATT server writes.
4. **Watch for Reversed GAP/GATT Roles & NVS GATT Caching:**
   - Always check whether the GATT Client runs on the GAP Peripheral side, and enable `CONFIG_BT_GATTC_CACHE_NVS_FLASH: "y"` in ESP-IDF whenever fast repeated reconnections are required.
