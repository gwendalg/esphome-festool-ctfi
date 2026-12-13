# ESPHome Festool CT-F I Bluetooth Remote Emulator (ESP32-C5)

Emulate a **Festool CT-F I Bluetooth remote control** (model [`#578499`](https://www.festool.com/accessory/dust-extraction/additions-to-the-system/modules/578499---ct-f-i) on an [**ESP32-C5**](https://www.amazon.com/dp/B0HC2SRRRV) running [**ESPHome**](https://esphome.io/) to remotely start and stop Festool dust extractors from [**Home Assistant**](https://www.home-assistant.io/) — with no donor remote, no soldering, and no hardware modifications.

Tested with a Festool dust extractor equipped with the **CT-F I/M Bluetooth Receiver Module** (model [`#578968`](https://www.festool.com/accessory/dust-extraction/additions-to-the-system/modules/578968---bt-ct-26-48-i)).

## Features

- **Pure BLE Emulation:** Speaks the native Festool `0xFE3A` Bluetooth Low Energy protocol directly to the extractor's Bluetooth receiver.
- **One-Click Auto-Discovery Pairing:** No mobile BLE scanner app required — put your extractor into pairing mode, click **Pair** in Home Assistant, and the ESP32-C5 automatically detects the extractor's BLE MAC address, saves it to flash, and completes pairing.
- **Fast Response (~0.5 s):** Uses ESP-IDF's native Bluedroid NVS GATT cache (`CONFIG_BT_GATTC_CACHE_NVS_FLASH`) to skip over-the-air service discovery after the first connection.
- **Home Assistant Runtime Configuration:** View or edit extractor MAC(s), emulated remote MAC, and serial number directly from Home Assistant (persisted in flash across reboots) without reflashing.
- **Single & Multi-Extractor Support:** Control one extractor, or control multiple extractors from a single ESP32-C5 using queued, targeted BLE directed advertising.
- **Works Side-by-Side with Physical Remotes:** Festool extractors support up to 5 paired remotes simultaneously, so your physical hose-mounted `CT-F I` button continues working alongside Home Assistant.

---

## Repository Contents

| File | Description |
| :--- | :--- |
| [`festool-ctfi-single.yaml`](festool-ctfi-single.yaml) | Controls **1** Festool dust extractor from an ESP32-C5. |
| [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml) | Controls **2** (expandable to 3+) Festool dust extractors from a single ESP32-C5 using a queued BLE worker. |
| [`secrets.yaml.example`](secrets.yaml.example) | Template for Wi-Fi and OTA credentials (`secrets.yaml`). |

---

## Requirements

- An **ESP32-C5** development board (uses ESP-IDF framework in ESPHome).
- **ESPHome** (via Home Assistant ESPHome Device Builder or CLI).
- A **Festool dust extractor** with built-in Bluetooth or the **CT-F I/M** retrofit receiver module (`#578968` / `#202097`).

---

## 1. Prepare & Flash the ESP32-C5

1. **Choose a YAML file:**
   - Use [`festool-ctfi-single.yaml`](festool-ctfi-single.yaml) for one dust extractor.
   - Use [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml) to control two or more dust extractors from one ESP32-C5.
2. **Create `secrets.yaml`** in your ESPHome configuration directory (see [`secrets.yaml.example`](secrets.yaml.example)) with your `wifi_ssid`, `wifi_password`, and `ota_password`.
3. **Review `substitutions:`** at the top of the YAML:
   ```yaml
   substitutions:
     name: festool-ctf-remote
     friendly_name: "Festool CT-F I Remote"
     flash_size: 4MB  # Match your ESP32-C5 board (e.g., 4MB or 8MB)
   ```
   > **Multiple ESP32-C5 boards:** Give each board a unique `name` and `friendly_name` here, and assign each board its own unique **`Remote MAC`** in Home Assistant (see Step 2).
4. **Flash the ESP32-C5** over USB for the first time (subsequent updates work via OTA). 
   > **Note:** The first build takes slightly longer because `CONFIG_BT_GATTC_CACHE_NVS_FLASH: "y"` builds Bluedroid with NVS GATT caching enabled.
5. **Add the device in Home Assistant** (*Settings → Devices & Services → ESPHome*).

---

## 2. Pair with Your Dust Extractor (One-Click Auto-Discovery)

No phone app or manual MAC lookup is needed:

1. Switch the dust extractor dial to **AUTO** (standby mode) and make sure it is within BLE range (~10–15 m) of the ESP32-C5.
2. Press and **hold** the Bluetooth pairing button on the extractor / `CT-F I/M` module for **~3 seconds** until its blue LED **flashes rapidly** (fast flash, active for 60 seconds).
   > **Important:** A short 1-second tap triggers *slow* flashing (for battery packs). You need the **3-second hold (fast flash)**.
3. Open your ESP32-C5 device page in Home Assistant and press **`Pair with Extractor (FE3A)`** *(or **`Extractor 1 Pair (FE3A)`** in the dual config)*.
4. The ESP32-C5 automatically:
   - Runs a brief (≤ 4 s) active BLE scan for a fast-flashing Festool extractor (`0x044F` manufacturer data, logging its name and serial number).
   - Populates and saves **`Extractor MAC`** in Home Assistant (persisted in flash across reboots).
   - Immediately broadcasts the `0xFE3A` pairing packet and bonds with the extractor.
5. The extractor's blue LED will briefly go **solid blue** (~2–3 seconds on the very first connection while the GATT table is discovered and cached in NVS flash), then turn **off** — and the extractor will toggle on!

### Pairing a Second Extractor (Dual / Multi-Extractor Config)
- Only put **one** extractor into fast-flash mode at a time (both discovery and pairing target the currently fast-flashing extractor).
- Put Extractor 2 into **fast-flash** mode and press **`Extractor 2 Pair (FE3A)`** — **`Extractor 2 MAC`** will be auto-filled and saved automatically.
- Both extractors share the same `Remote MAC` on the ESP32-C5; Bluedroid stores separate bond keys and NVS GATT caches per extractor MAC.

### Using Alongside a Physical `CT-F I` Button
- Festool extractors store up to **5 remotes** simultaneously.
- As long as your ESP32-C5's **`Remote MAC`** does not match your physical `CT-F I` remote's MAC, both work side-by-side independently.
- If you ever need to factory-reset a physical `CT-F I` remote, hold its **Bluetooth + MAN** buttons together for **10 seconds** until it flashes purple, then re-pair it with the extractor.

### Optional Configuration Entities (Home Assistant)

Under **Configuration** on the ESP32-C5 device page in Home Assistant:

| Entity | Default | Notes |
| :--- | :--- | :--- |
| **Extractor MAC** *(or Extractor 1 / 2 MAC)* | `00:00:00:00:00:00` | Filled automatically during **Pair**. You can also enter a MAC manually (uppercase with colons, e.g., from nRF Connect) as a fallback if the scan misses it. |
| **Remote MAC** | `E0:23:3E:00:00:01` | Emulated BLE Static Random Address for this ESP32-C5. **Must start with `C`, `D`, `E`, or `F`** (top two bits = `11`). Change the last bytes if you deploy multiple ESP32-C5 boards to the same extractor. |
| **Remote Serial** | `40000001` | Optional serial number exposed in BLE Device Info (`0x2A25`). |

All values are saved automatically in the ESP32-C5's flash and persist across reboots.

---

## 3. Daily Use & Automations

- Keep the dust extractor dial set to **AUTO**.
- Press **`Toggle Vacuum (MAN)`** *(or **`Extractor 1 Toggle (MAN)`** / **`Extractor 2 Toggle (MAN)`**)* in Home Assistant — or trigger the `button.press` action from any Home Assistant automation (e.g., smart plugs / current-sensing outlets on miter saws, table saws, routers, or voice assistants).
- Normal toggles do **not** scan — they immediately send a targeted BLE directed advertisement to the saved extractor MAC (~0.5 s round-trip).
- Because the protocol sends a stateless `MAN` toggle (identical to pressing the physical button on the hose), pressing once turns the extractor **ON** and pressing again turns it **OFF**.
- In [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml), the toggle script runs in `mode: queued`, so automations that trigger both extractors simultaneously execute cleanly back-to-back (~0.5 s each).

### Adding a 3rd (or 4th, 5th…) Extractor
In [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml):
1. Duplicate one `text:` entity (`Extractor 3 MAC` with `id: extractor_3_mac`).
2. Add an `else if (slot == 3)` branch in `run_extractor_action` to auto-fill `id(extractor_3_mac)` during pairing.
3. Duplicate the three `button:` entities (`Toggle`, `Pair`, and `Clear Bond & Cache`) pointing at `id(extractor_3_mac).state` with `slot: 3`.

---

## Protocol Technical Notes

The Festool `CT-F I` ↔ `CT-F I/M` BLE control protocol separates **GAP** (connection setup) from **GATT** (data commands) in reverse of typical BLE sensors, so a coin-cell remote can stay in deep sleep until pressed:

| BLE Layer | ESP32-C5 (Emulated `CT-F I`) | `CT-FM I` Extractor |
| :--- | :--- | :--- |
| **GAP** *(who connects)* | **Peripheral** — advertises and accepts `CONNECT_IND` *(via `esp32_ble_server`)*; briefly acts as **Observer** (active scanner) during pairing auto-discovery | **Central** — continuously scans and initiates `CONNECT_IND` |
| **GATT** *(who writes data)* | **Client** — writes `0x03` to `5f270001` *(via `ble_client`; passive GATT server for `0x180A`/`0xFE39` is unused during toggles)* | **Server** — hosts Service `0xFE3A` / Char `5f270001` and toggles the motor |

### 1. Pairing Sequence (~3.5–4.5 s, one-time)

```mermaid
sequenceDiagram
    autonumber
    participant HA as Home Assistant
    participant C5 as ESP32-C5 (CT-F I)
    participant EXT as CT-FM I Extractor

    Note over EXT: t < 0s · User holds pairing button (~3 s) on AUTO → fast-flash (60 s), periodic ADV_IND every ~200–300 ms

    Note over HA,EXT: Phase 1 · GAP Auto-Discovery — ESP32-C5 (GAP Observer) catches next beacon
    HA->>C5: 0.00s · Press "Pair with Extractor (FE3A)" (starts active scan ≤ 4 s)
    EXT->>C5: 0.20s · ADV_IND (UUID 0xFE39, Static Random MAC)
    C5->>EXT: 0.20s · SCAN_REQ (active scan)
    EXT-->>C5: 0.21s · SCAN_RSP (Mfg 0x044F: flags + model + serial, "CT-FM I")
    C5-->>HA: 0.45s · Save & publish Extractor MAC (NVS flash)

    Note over C5,EXT: Phase 2 · GAP Connection — ESP32-C5 (GAP Peripheral) advertises → CT-FM I (GAP Central) connects
    C5->>EXT: 0.50s · ADV_IND (02 01 04 05 16 3A FE 03 00 from Remote MAC)
    EXT->>C5: 0.75s · CONNECT_IND (BLE link up, extractor LED solid blue)

    Note over C5,EXT: Phase 3 · SMP Security — LE Secure Connections "Just Works" Bonding
    C5->>EXT: 0.76s · SMP Security Request (SC + Bond, io_capability: none)
    EXT-->>C5: 1.55s · ECDH Key Exchange complete + LTK saved on both devices

    Note over C5,EXT: Phase 4 · GATT Layer — ESP32-C5 (GATT Client) discovers & writes 0x03 → CT-FM I (GATT Server)
    C5->>EXT: 1.56s · GATT Client Open + Service Discovery (0xFE3A / 5f270001)
    EXT-->>C5: 3.50s · GATT Table returned → cached in NVS flash (handle 0x001C)
    C5->>EXT: 3.55s · ATT Write Req: 0x03 → 5f270001 (after 50 ms guard delay)
    EXT-->>C5: 3.58s · ATT Write Resp: OK (extractor toggles ON)
    C5-->>EXT: 3.80s · LL_TERMINATE_IND (clean disconnect after 200 ms, LED off)
```

### 2. Normal Button Press — `MAN` Toggle (~0.5 s action / ~0.7 s total)

```mermaid
sequenceDiagram
    autonumber
    participant HA as Home Assistant
    participant C5 as ESP32-C5 (CT-F I)
    participant EXT as CT-FM I Extractor

    Note over EXT: Standby (dial on AUTO, blue LED off, already bonded)

    Note over HA,EXT: Phase 1 · GAP Layer — ESP32-C5 (GAP Peripheral) advertises → CT-FM I (GAP Central) connects
    HA->>C5: 0.00s · Press "Toggle Vacuum (MAN)" (no BLE scan)
    C5->>EXT: 0.05s · ADV_DIRECT_IND (0-byte directed ADV to Extractor MAC)
    EXT->>C5: 0.25s · CONNECT_IND (extractor wakes from standby, brief solid blue LED)

    Note over C5,EXT: Phase 2 · SMP Security — Fast Re-Encryption (Stored LTK, no ECDH)
    C5->>EXT: 0.26s · SMP Security Request (ESP_BLE_SEC_ENCRYPT_NO_MITM)
    EXT-->>C5: 0.46s · LL_START_ENC (link re-encrypted via bonded LTK)

    Note over C5,EXT: Phase 3 · GATT Layer — ESP32-C5 (GATT Client) writes 0x03 → CT-FM I (GATT Server)
    C5->>EXT: 0.51s · ATT Write Req: 0x03 → 5f270001 (NVS cache hit, 0 ms discovery)
    EXT-->>C5: 0.54s · ATT Write Resp: OK (extractor toggles ON / OFF)
    C5-->>EXT: 0.74s · LL_TERMINATE_IND (clean disconnect after 200 ms, LED off)
```

**Key BLE Identifiers:**
- **Auto-Discovery Manufacturer Data:** Company ID `0x044F` (`flags [1B] + model ID [4B LE] + serial number [4B LE]`).
- **Pairing Advertisement (`ADV_TYPE_IND`):** `02 01 04 05 16 3A FE 03 00` (`Flags = 0x04`, 16-bit Service Data UUID `0xFE3A`, payload `03 00`).
- **Control Service / Characteristic (on Extractor GATT Server):** Service `0000fe3a-0000-1000-8000-00805f9b34fb`, Characteristic `5f270001-7f6b-452b-bccf-c3f18104389c`, command value `0x03` (Write With Response).

---

## Troubleshooting

| Symptom | Likely Cause & Fix |
| :--- | :--- |
| **Logs say `No fast-flashing extractor found`** | Make sure the extractor dial is in **AUTO**, within BLE range, and its blue LED is **fast-flashing** (hold pairing button ~3 s, not a 1 s tap). If needed, you can also enter **`Extractor MAC`** manually in Home Assistant. |
| **Logs say `No response from ...`** | Extractor is switched off, dial is not in **AUTO**, out of BLE range, or the bond was cleared/changed. Put the extractor into fast-flash mode and press **`Pair (FE3A)`** again. |
| **Changed `Extractor MAC` or `Remote MAC` and toggling stopped working** | Changing either MAC invalidates the existing BLE bond. Press **`Clear Bond & Cache`** (optional), put the extractor into **fast-flash** mode, and press **`Pair (FE3A)`** again. |
| **Extractor connects (solid blue LED) but doesn't toggle** | Press **`Clear Bond & Cache`**, reboot the ESP32-C5, and re-pair while the extractor is fast-flashing. |
| **First press takes ~2.5 s, later presses take ~0.5 s** | Normal behavior — the first connection populates Bluedroid's persistent NVS GATT cache (`CONFIG_BT_GATTC_CACHE_NVS_FLASH`), and all subsequent toggles reuse it. |

---

## 3D-Printable Enclosure (`ESP32-C5-Case`)

A custom, two-piece threaded cylindrical enclosure (`29.0 mm` OD × `36.0 mm` tall) designed for the **`ESP32-C5_MINI_V1.0`** board (`18.0 × 28.0 × 1.6 mm` PCB) with a centered bottom USB-C cutout (`12.5 × 7.0 mm`).

### Enclosure Files

| File | Description |
| :--- | :--- |
| [`case/Bottom_Cap.3mf`](case/Bottom_Cap.3mf) | Threaded base with centered USB-C cutout and integrated drop-in vertical C-channel PCB guide rails. |
| [`case/Main_Body.3mf`](case/Main_Body.3mf) | Threaded cylindrical upper shell with solid top roof. |
| [`case/ESP32-C5-Case.3mf`](case/ESP32-C5-Case.3mf) | Combined multi-part `.3mf` plate containing both `Bottom_Cap` and `Main_Body`. |
| [`case/ESP32-C5-Case.f3d`](case/ESP32-C5-Case.f3d) | Parametric Fusion 360 source file. |

### Design & Printing Recommendations

- **Threaded Assembly:** Modeled `M25×2` thread (`0.15 mm` FDM flank clearance per side / `0.30 mm` total) connecting `Main_Body` onto `Bottom_Cap`, with drop-in vertical C-channel PCB rails built into `Bottom_Cap`.
- **Support-Free & Layer Height:** 100% support-free; **`0.16 mm` layer height** recommended for clean `M25×2` threads.
- **Orientation:** Print **`Bottom_Cap`** flat on its base and **`Main_Body`** upside-down on its solid top roof.
- **Material (RF Transparency):** Use standard non-metallic **PETG** (or **PLA**) — avoid carbon-fiber or metallic-filled filaments so 2.4 GHz / 5 GHz Wi-Fi and BLE pass through cleanly.

---

## Disclaimer

This is an independent, community-developed open-source project and is not affiliated with, endorsed by, or sponsored by Festool GmbH. Festool and CLEANTEC are trademarks of Festool GmbH. Use at your own risk, and always ensure your dust extractor and connected tools are operated safely.
