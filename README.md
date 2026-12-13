# ESPHome Festool CT-F I Bluetooth Remote Emulator (ESP32-C5)

Emulate a **Festool CT-F I Bluetooth remote control** (model `#578499`) on an **ESP32-C5** running **ESPHome** to remotely start and stop Festool dust extractors from **Home Assistant** — with no donor remote, no soldering, and no hardware modifications.

Tested with a Festool dust extractor equipped with the **CT-F I/M Bluetooth Receiver Module (`#578968`)**.

## Features

- **Pure BLE Emulation:** Speaks the native Festool `0xFE3A` Bluetooth Low Energy protocol directly to the extractor's Bluetooth receiver.
- **Fast Response (~0.5 s):** Uses ESP-IDF's native Bluedroid NVS GATT cache (`CONFIG_BT_GATTC_CACHE_NVS_FLASH`) to skip over-the-air service discovery after the first connection.
- **Home Assistant Runtime Configuration:** Set and update the extractor MAC(s), emulated remote MAC, and serial number right from Home Assistant (persisted in flash across reboots) without reflashing.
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
- **nRF Connect for Mobile** (Android or iOS) — used once to read your extractor's BLE MAC address.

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
   > **Multiple ESP32-C5 boards:** Give each board a unique `name` and `friendly_name` here, and assign each board its own unique `Remote MAC` in Home Assistant (see Step 3).
4. **Flash the ESP32-C5** over USB for the first time (subsequent updates work via OTA).
   > **Note:** The first build takes slightly longer because `CONFIG_BT_GATTC_CACHE_NVS_FLASH: "y"` builds Bluedroid with NVS GATT caching enabled.
5. **Add the device in Home Assistant** (*Settings → Devices & Services → ESPHome*).

---

## 2. Find Your Dust Extractor's BLE MAC Address

1. Switch the dust extractor dial to **AUTO** (standby mode).
2. Press and **hold** the Bluetooth pairing button on the extractor / `CT-F I/M` module for **~3 seconds** until its blue LED **flashes rapidly** (fast flash, active for 60 seconds).
   > **Important:** A short 1-second tap triggers *slow* flashing (for battery packs). You need the **3-second hold (fast flash)**.
3. Open **nRF Connect** on your phone and tap **Scan**.
4. Look for the device named **`CT-FM I`** (or your extractor's Bluetooth name) and note its BLE MAC address (e.g., `AA:BB:CC:DD:EE:FF`).
5. *(For `festool-ctfi-dual.yaml`)* Repeat for your second dust extractor.

---

## 3. Configure in Home Assistant

Open your ESP32-C5 device page in Home Assistant. Under **Configuration**, set:

| Entity | Value | Notes |
| :--- | :--- | :--- |
| **Extractor MAC** *(or Extractor 1 / 2 MAC)* | `XX:XX:XX:XX:XX:XX` | The `CT-FM I` MAC address found in Step 2 (uppercase with colons). |
| **Remote MAC** | `E0:23:3E:00:00:01` | Emulated BLE Static Random Address for this ESP32-C5. **Must start with `C`, `D`, `E`, or `F`** (top two bits = `11`). Must differ from any physical `CT-F I` remote or other ESP32-C5 paired to the same extractor. |
| **Remote Serial** | `40000001` | Optional serial number exposed in BLE Device Info (`0x2A25`). |

All values are saved automatically in the ESP32-C5's flash and persist across reboots.

---

## 4. Pair with Your Dust Extractor

1. Ensure the dust extractor is in **AUTO** mode and within BLE range (~10–15 m) of the ESP32-C5.
2. **Hold** the pairing button on the dust extractor for **~3 seconds** until the blue LED **flashes rapidly**.
3. In Home Assistant, press **`Pair with Extractor (FE3A)`** *(or **`Extractor 1 Pair (FE3A)`** in the dual config)*.
4. The extractor's blue LED will briefly go **solid blue** (~2–3 seconds on the very first connection while the GATT table is discovered and cached in NVS flash), then turn **off** — and the extractor will toggle on!

### Pairing a Second Extractor (Dual / Multi-Extractor Config)
- Only put **one** extractor into fast-flash mode at a time (pairing uses undirected advertising).
- Enter its MAC in **Extractor 2 MAC**, put Extractor 2 into **fast-flash** mode, and press **`Extractor 2 Pair (FE3A)`**.
- Both extractors share the same `Remote MAC` on the ESP32-C5; Bluedroid stores separate bond keys and NVS GATT caches per extractor MAC.

### Using Alongside a Physical `CT-F I` Button
- Festool extractors store up to **5 remotes** simultaneously.
- As long as your ESP32-C5's **`Remote MAC`** does not match your physical `CT-F I` remote's MAC, both work side-by-side independently.
- If you ever need to factory-reset a physical `CT-F I` remote, hold its **Bluetooth + MAN** buttons together for **10 seconds** until it flashes purple, then re-pair it with the extractor.

---

## 5. Daily Use & Automations

- Keep the dust extractor dial set to **AUTO**.
- Press **`Toggle Vacuum (MAN)`** *(or **`Extractor 1 Toggle (MAN)`** / **`Extractor 2 Toggle (MAN)`**)* in Home Assistant — or trigger the `button.press` action from any Home Assistant automation (e.g., smart plugs / current-sensing outlets on miter saws, table saws, routers, or voice assistants).
- Because the protocol sends a stateless `MAN` toggle (identical to pressing the physical button on the hose), pressing once turns the extractor **ON** and pressing again turns it **OFF**.
- In [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml), the toggle script runs in `mode: queued`, so automations that trigger both extractors simultaneously execute cleanly back-to-back (~0.5 s each).

### Adding a 3rd (or 4th, 5th…) Extractor
In [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml), no BLE script changes are required — simply duplicate:
1. One `text:` entity (`Extractor 3 MAC` with `id: extractor_3_mac`).
2. The three `button:` entities (`Toggle`, `Pair`, and `Clear Bond & Cache`) pointing at `id(extractor_3_mac).state`.

---

## Protocol Technical Notes

The Festool `CT-F I` ↔ `CT-F I/M` BLE control protocol uses **reversed GAP/GATT roles** so the coin-cell remote can stay in deep sleep until pressed:

1. **Pairing Advertisement (Undirected `ADV_TYPE_IND`):**
   - Broadcasts from a BLE Static Random Address (`BLE_ADDR_TYPE_RANDOM`) with 9 bytes of raw ADV data:
     ```text
     02 01 04 05 16 3A FE 03 00
     ```
     (`Flags = 0x04`, 16-bit Service Data UUID `0xFE3A`, payload `03 00`).
2. **Normal `MAN` Trigger (Directed `ADV_TYPE_DIRECT_IND_LOW`):**
   - Once bonded, the remote sends **Directed Advertising** (0-byte payload) addressed directly to the extractor's Static Random MAC (`peer_addr_type = BLE_ADDR_TYPE_RANDOM`). The extractor connects automatically in standby (`AUTO`) mode.
3. **Security (LE Secure Connections — Just Works):**
   - Immediately upon connection, the peripheral (remote) sends an SMP Security Request (`esp_ble_set_encryption(..., ESP_BLE_SEC_ENCRYPT_NO_MITM)`), completing Just Works bonding (first time) or link re-encryption (subsequent toggles).
4. **Reversed GATT Client Write:**
   - On the encrypted incoming link, the remote attaches a GATT Client (`esp_ble_gattc_open`) to the extractor's GATT Server, locates Service **`0xFE3A`** (`0000fe3a-0000-1000-8000-00805f9b34fb`), and writes a single byte **`0x03`** (Write With Response) to Characteristic **`5f270001-7f6b-452b-bccf-c3f18104389c`**.
5. **Clean Disconnect:**
   - The remote disconnects ~100–200 ms after the write completes, returning the extractor's blue LED to off.

---

## Troubleshooting

| Symptom | Likely Cause & Fix |
| :--- | :--- |
| **Extractor won't pair during `Pair (FE3A)`** | Make sure the extractor dial is in **AUTO** and its blue LED is **fast-flashing** (hold pairing button ~3 s, not a 1 s tap). Confirm **`Extractor MAC`** in Home Assistant matches the `CT-FM I` MAC from nRF Connect. |
| **Logs say `No response from ...`** | Extractor is switched off, dial is not in **AUTO**, out of BLE range, or the bond was cleared/changed. Re-pair after verifying `Extractor MAC` and `Remote MAC`. |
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
