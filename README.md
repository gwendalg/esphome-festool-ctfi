# ESPHome Festool CT-F I Bluetooth Remote Emulator (ESP32-C5)

Emulate a **Festool CT-F I Bluetooth remote control** (model [`#578499`](https://www.festool.com/accessory/dust-extraction/additions-to-the-system/modules/578499---ct-f-i) on an [**ESP32-C5**](https://www.amazon.com/dp/B0HC2SRRRV) running [**ESPHome**](https://esphome.io/) to remotely start and stop Festool dust extractors from [**Home Assistant**](https://www.home-assistant.io/) — with no donor remote, no soldering, and no hardware modifications.

Tested with a Festool dust extractor equipped with the **CT-F I/M Bluetooth Receiver Module** (model [`#578968`](https://www.festool.com/accessory/dust-extraction/additions-to-the-system/modules/578968---bt-ct-26-48-i)).

## Contents

| Section | Description |
| :--- | :--- |
| [Features](#features) | Key capabilities of the ESP32-C5 BLE emulator |
| [Repository Contents](#repository-contents) | Single- and dual-extractor YAML configs and templates |
| [Requirements](#requirements) | Hardware and software prerequisites |
| [Setup](#setup) | Complete setup and usage walkthrough |
| &nbsp;&nbsp;↳ [1. Prepare & Flash the ESP32-C5](#1-prepare--flash-the-esp32-c5) | Initial build, secrets setup, and USB/OTA flashing |
| &nbsp;&nbsp;↳ [2. Pair with Your Dust Extractor](#2-pair-with-your-dust-extractor-one-click-auto-discovery) | One-click BLE auto-discovery pairing and multi-extractor setup |
| &nbsp;&nbsp;↳ [3. Daily Use & Automations](#3-daily-use--automations) | Toggling extractors from Home Assistant and expanding to 3+ units |
| [Detecting ON/OFF State (Power Monitoring)](#detecting-onoff-state-power-monitoring) | BLE stateless-toggle limitation and true ON/OFF control via smart plug |
| [Protocol Technical Notes](#protocol-technical-notes) | GAP vs. GATT role split, timing diagrams, and BLE identifiers |
| [Troubleshooting](#troubleshooting) | Common pairing and connection issues |
| [3D-Printable Enclosure](#3d-printable-enclosure) | Link to the custom `ESP32-C5` cylindrical case on Printables |
| [Disclaimer](#disclaimer) | Project notice and safety reminder |

---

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
| [`docs/reverse-engineering.md`](docs/reverse-engineering.md) | Full write-up of the BLE reverse-engineering journey, captures, dead ends, and reproducible steps. |

---

## Requirements

- An **ESP32-C5** development board (uses ESP-IDF framework in ESPHome).
- **ESPHome** (via Home Assistant ESPHome Device Builder or CLI).
- A **Festool dust extractor** with built-in Bluetooth or the **CT-F I/M** retrofit receiver module (`#578968` / `#202097`).

---

## Setup

### 1. Prepare & Flash the ESP32-C5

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

### 2. Pair with Your Dust Extractor (One-Click Auto-Discovery)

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

#### Pairing a Second Extractor (Dual / Multi-Extractor Config)
- Only put **one** extractor into fast-flash mode at a time (both discovery and pairing target the currently fast-flashing extractor).
- Put Extractor 2 into **fast-flash** mode and press **`Extractor 2 Pair (FE3A)`** — **`Extractor 2 MAC`** will be auto-filled and saved automatically.
- Both extractors share the same `Remote MAC` on the ESP32-C5; Bluedroid stores separate bond keys and NVS GATT caches per extractor MAC.

#### Using Alongside a Physical `CT-F I` Button
- Festool extractors store up to **5 remotes** simultaneously.
- As long as your ESP32-C5's **`Remote MAC`** does not match your physical `CT-F I` remote's MAC, both work side-by-side independently.
- If you ever need to factory-reset a physical `CT-F I` remote, hold its **Bluetooth + MAN** buttons together for **10 seconds** until it flashes purple, then re-pair it with the extractor.

#### Optional Configuration Entities (Home Assistant)

Under **Configuration** on the ESP32-C5 device page in Home Assistant:

| Entity | Default | Notes |
| :--- | :--- | :--- |
| **Extractor MAC** *(or Extractor 1 / 2 MAC)* | `00:00:00:00:00:00` | Filled automatically during **Pair**. You can also enter a MAC manually (uppercase with colons, e.g., from nRF Connect) as a fallback if the scan misses it. |
| **Remote MAC** | `E0:23:3E:00:00:01` | Emulated BLE Static Random Address for this ESP32-C5. **Must start with `C`, `D`, `E`, or `F`** (top two bits = `11`). Change the last bytes if you deploy multiple ESP32-C5 boards to the same extractor. |
| **Remote Serial** | `40000001` | Optional serial number exposed in BLE Device Info (`0x2A25`). |

All values are saved automatically in the ESP32-C5's flash and persist across reboots.

### 3. Daily Use & Automations

- Keep the dust extractor dial set to **AUTO**.
- Press **`Toggle Vacuum (MAN)`** *(or **`Extractor 1 Toggle (MAN)`** / **`Extractor 2 Toggle (MAN)`**)* in Home Assistant — or trigger the `button.press` action from any Home Assistant automation (e.g., smart plugs / current-sensing outlets on miter saws, table saws, routers, or voice assistants).
- Normal toggles do **not** scan — they immediately send a targeted BLE directed advertisement to the saved extractor MAC (~0.5 s round-trip).
- Because the protocol sends a stateless `MAN` toggle (identical to pressing the physical button on the hose), pressing once turns the extractor **ON** and pressing again turns it **OFF**.
- In [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml), the toggle script runs in `mode: queued`, so automations that trigger both extractors simultaneously execute cleanly back-to-back (~0.5 s each).

#### Adding a 3rd (or 4th, 5th…) Extractor
In [`festool-ctfi-dual.yaml`](festool-ctfi-dual.yaml):
1. Duplicate one `text:` entity (`Extractor 3 MAC` with `id: extractor_3_mac`).
2. Add an `else if (slot == 3)` branch in `run_extractor_action` to auto-fill `id(extractor_3_mac)` during pairing.
3. Duplicate the three `button:` entities (`Toggle`, `Pair`, and `Clear Bond & Cache`) pointing at `id(extractor_3_mac).state` with `slot: 3`.

---

## Detecting ON/OFF State (Power Monitoring)

### BLE Protocol Limitation
The ESP32-C5 **cannot determine whether the dust extractor is currently ON or OFF over BLE alone**:
- **Silent outside pairing:** During normal operation (`AUTO` standby or running), the `CT-FM I` receiver does not broadcast BLE advertisements — it only listens as a GAP Central scanner.
- **Stateless `MAN` toggle:** Reading the `0xFE3A` control characteristics (`5f270001` / `5f270003`) returns `0 bytes`. Writing `0x03` is a blind toggle, identical to pressing the physical `MAN` button on a hose-mounted `CT-F I` remote.
- **External triggers:** Because the extractor can also be started by a corded tool plugged into its outlet, the front panel, or a physical `CT-F I` remote, tracking software button presses alone will drift out of sync.

### True ON/OFF Control with a Power-Monitoring Smart Plug
The simplest and most reliable way to track real-time running state (regardless of what started the vacuum) is to plug the dust extractor into a **heavy-duty power-monitoring smart plug** rated for **15 A / 16 A inductive motor loads** (such as a Shelly Plug, Athom ESPHome plug, or Zigbee energy-monitoring plug) and leave the plug switched **ON** at all times:

1. **Detect running state:** Standby draw is typically `< 5 W`, while the running extractor draws several hundred watts (`> 100 W`).
2. **Wrap the toggle in a Home Assistant Template Switch:** Combine the plug's wattage sensor with your ESP32-C5's **`Toggle Vacuum (MAN)`** button so `turn_on` only toggles when currently off, and `turn_off` only toggles when currently on.

Example `configuration.yaml` snippet for Home Assistant:

```yaml
template:
  - binary_sensor:
      - name: "Festool Extractor Running"
        unique_id: festool_extractor_running
        device_class: running
        state: "{{ states('sensor.dust_extractor_power') | float(0) > 100 }}"

  - switch:
      - name: "Festool Dust Extractor"
        unique_id: festool_dust_extractor_switch
        state: "{{ is_state('binary_sensor.festool_extractor_running', 'on') }}"
        turn_on:
          - condition: state
            entity_id: binary_sensor.festool_extractor_running
            state: "off"
          - action: button.press
            target:
              entity_id: button.festool_ctf_remote_toggle_vacuum_man
        turn_off:
          - condition: state
            entity_id: binary_sensor.festool_extractor_running
            state: "on"
          - action: button.press
            target:
              entity_id: button.festool_ctf_remote_toggle_vacuum_man
```

> **Tip:** Replace `sensor.dust_extractor_power` and `button.festool_ctf_remote_toggle_vacuum_man` with your actual Home Assistant entity IDs. Always ensure your smart plug is rated for the full amperage of your dust extractor (plus any corded tool plugged into the extractor's outlet).

---

## Protocol Technical Notes

The Festool `CT-F I` ↔ `CT-F I/M` BLE control protocol separates **GAP** (connection setup) from **GATT** (data commands) in reverse of typical BLE sensors, so a coin-cell remote can stay in deep sleep until pressed:

| BLE Layer | ESP32-C5 (Emulated `CT-F I`) | `CT-FM I` Extractor |
| :--- | :--- | :--- |
| **GAP** *(who connects)* | **Peripheral** — advertises and accepts `CONNECT_IND` *(via `esp32_ble_server`)*; briefly acts as **Observer** (active scanner) during pairing auto-discovery | **Central** — continuously scans and initiates `CONNECT_IND` |
| **GATT** *(who writes data)* | **Client** — writes `0x03` to `5f270001` *(via `ble_client`; passive GATT server for `0x180A`/`0xFE39` is unused during toggles)* | **Server** — hosts Service `0xFE3A` / Char `5f270001` and toggles the motor |

### 1. Pairing Sequence (~3.5–4.5 s, one-time)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/pairing-sequence-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/pairing-sequence-light.svg">
  <img alt="Festool CT-F I Pairing Sequence Timing Diagram" src="docs/pairing-sequence-light.svg">
</picture>

### 2. Normal Button Press — `MAN` Toggle (~0.5 s action / ~0.7 s total)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/button-press-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/button-press-light.svg">
  <img alt="Festool CT-F I Normal Button Press MAN Toggle Timing Diagram" src="docs/button-press-light.svg">
</picture>

**Key BLE Identifiers:**
- **Auto-Discovery Manufacturer Data:** Company ID `0x044F` (`flags [1B] + model ID [4B LE] + serial number [4B LE]`).
- **Pairing Advertisement (`ADV_TYPE_IND`):** `02 01 04 05 16 3A FE 03 00` (`Flags = 0x04`, 16-bit Service Data UUID `0xFE3A`, payload `03 00`).
- **Control Service / Characteristic (on Extractor GATT Server):** Service `0000fe3a-0000-1000-8000-00805f9b34fb`, Characteristic `5f270001-7f6b-452b-bccf-c3f18104389c`, command value `0x03` (Write With Response).

For the full story of how this protocol was decoded (including proximity sniffing, fake-extractor capture, Bluedroid NVS caching pitfalls, and a reproducible playbook), see [`docs/reverse-engineering.md`](docs/reverse-engineering.md).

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

## 3D-Printable Enclosure

A custom, two-piece threaded cylindrical enclosure designed for the **`ESP32-C5_MINI_V1.0`** board is available on Printables: **[ESP32-C5 Mini Cylindrical Threaded Case](https://www.printables.com/model/1955044-esp32-c5-mini-cylindrical-threaded-case)**.

[![ESP32-C5 Mini Cylindrical Threaded Case](https://media.printables.com/media/prints/c66ca73e-550b-4aa4-92dd-c3e4537f08c3/images/14845516_23216383-1d7b-4bbf-ab64-62e629c188c8_280d2caf-e42a-4a91-bf93-7609da5a64d6/thumbs/cover/320x240/png/esp32-c5-case_xray_iso.webp)](https://www.printables.com/model/1955044-esp32-c5-mini-cylindrical-threaded-case)

---

## Disclaimer

This is an independent, community-developed open-source project and is not affiliated with, endorsed by, or sponsored by Festool GmbH. Festool and CLEANTEC are trademarks of Festool GmbH. Use at your own risk, and always ensure your dust extractor and connected tools are operated safely.
