# ESPHome Sunricher Easy RF Dimmer for Home Assistant

**An [ESPHome](https://esphome.io/) configuration for [Sunricher Easy RF 868 MHz LED dimmer receivers](https://www.sunricher.com/easy-rf-system-series/easy-rf-cc-receiver.html) and remotes.** These devices may also be marketed under different brand names, such as the [Totallux dimset](https://totallux.com/home-outdoor/led-dimsets-3), which I used during development.

This project lets you control compatible Sunricher Easy RF / Totallux 868 MHz dimmers from Home Assistant using an **ESP32-C3 Super Mini** and a **CC1101 868 MHz RF module**. It is intended for users who want to integrate an 868 MHz Sunricher Easy RF LED dimmer or remote receiver into Home Assistant with ESPHome, without needing a custom ESPHome component.

> [!WARNING]
> This configuration was created by analyzing signals from a remote and testing messages with a dimmer. Other Easy RF dimmers, remotes, or regional versions may behave differently. If something does not work as expected, please [open an issue](https://github.com/edenb/esphome-sunricher-easy-rf-dimmer/issues) with your hardware details.

## Who should use this project?

Use this repository if you are looking for:

- Home Assistant control for a **Sunricher Easy RF dimmer**.
- An **ESPHome configuration for a CC1101 868 MHz RF dimmer receiver**.
- Home Assistant support for a **Totallux dimset**, **Totallux RF Easy Dimmer**, or **Sunricher SR-2503N**.
- A way to pair or read a **Sunricher Easy RF remote**, **Totallux remote**, or **SR-2833K5 remote**.
- A way to create a **virtual remote** for an 868 MHz Easy RF LED dimmer.
- Home Assistant dimmer control for an **868 MHz RF LED receiver** using ESP32-C3.
- An ESPHome setup that uses built-in components, with no custom component required.

## What this project does

This ESPHome setup creates multiple dimmer light entities in Home Assistant. All dimmers are controlled through one ESPHome integration.

It can also:

- Read signals from existing Sunricher Easy RF / Totallux remotes.
- Show remote IDs in Home Assistant.
- Help you copy an already-paired remote ID.
- Create a new virtual remote ID for pairing with a dimmer receiver.
- Provide smooth fade-in and fade-out transitions similar to the original dimmer behavior.

<p align="center">
  <a href="assets/sunricher_dimmers_home-assistant.png"><img src="assets/sunricher_dimmers_home-assistant.png" alt="Home Assistant Dimmers" width="640" /></a>
</p>

## Supported and tested devices

Tested on:

- **Totallux RF Easy Dimmer 50.15.0260**
  - Also sold as or equivalent to **Sunricher SR-2503N**
  - Sunricher Easy RF CC receiver / 868 MHz dimmer receiver

- **Totallux RF Single Color Remote Controller 50.15.0250**
  - Also sold as or equivalent to **Sunricher SR-2833K5**
  - Sunricher Easy RF single color remote

Other compatible or similar devices may work, especially if they use the same Sunricher Easy RF 868 MHz protocol.

## Hardware requirements

Required:

- **ESP32-C3 Super Mini**
- **CC1101 868 MHz RF module**
- Basic soldering or wiring tools
- Access to the Sunricher / Totallux dimmer receiver and remote during setup

Optional but useful:

- A working Wi-Fi network
- A multimeter
- A small case or enclosure
- A USB cable for initial flashing if needed

### Wiring

<p align="center">
  <a href="assets/esp32-c3_super_mini_cc1101_868_module_wiring.png"><img src="assets/esp32-c3_super_mini_cc1101_868_module_wiring.png" alt="ESP32-C3 Super Mini + CC1101 868MHz RF module Wiring"/></a>
</p>

## Project overview

| Item | Details |
| --- | --- |
| Platform | ESPHome |
| Home Assistant integration | ESPHome |
| Microcontroller | ESP32-C3 Super Mini |
| Radio module | CC1101 868 MHz |
| Protocol family | Sunricher Easy RF / 868 MHz RF |
| Custom ESPHome components | None |
| Supported entity type | Dimmer lights |
| Remote support | Existing remote reading, remote copying, virtual remote creation |
| Intended use | Home Assistant lighting control |

## Features

- Control up to eight dimmers from Home Assistant.
- Use one ESPHome device to control multiple Easy RF dimmer receivers.
- Copy an existing remote ID from a Sunricher or Totallux remote.
- Create a new virtual remote ID for pairing with a dimmer.
- Read incoming remote signals and display remote IDs in Home Assistant.
- Smooth fade-in and fade-out transitions similar to the original dimmer experience.
- Uses ESPHome’s built-in components; no custom component is required.

## Use cases

### 1. Replace or supplement a physical remote

If you already have a Sunricher Easy RF dimmer and remote, you can use Home Assistant to control the dimmer without always needing the physical remote.

### 2. Pair a new virtual remote

If your dimmer is already paired to a remote but you cannot use the original remote anymore, you may be able to copy the remote ID and create a virtual remote in Home Assistant.

### 3. Control multiple dimmers from one ESP32

You can configure multiple virtual dimmer lights in one Home Assistant ESPHome integration.

### 4. Integrate 868 MHz RF dimmers into Home Assistant

This project is for 868 MHz Sunricher Easy RF style dimmers, not standard Zigbee, Z-Wave, or WiFi LED controllers.

## Installation

The `/examples` folder contains a sample configuration:

- [`sunricher-easy-multi-local.yaml`](examples/sunricher-easy-multi-local.yaml) — controls up to eight virtual dimmers using a package stored locally.
- [`dimmer.yaml`](examples/packages/dimmer.yaml) — the reusable package definition for a single dimmer.

To set up your own configuration:

1. Make sure the **ESPHome integration** is installed and up to date in Home Assistant.
2. Add the following entries to your `secrets.yaml`, replacing the placeholders with your own values:

   ```yaml
   wifi_ssid: "your Wi-Fi name"
   wifi_password: "your Wi-Fi password"
   sunricher_api_key: "your API encryption key"
   sunricher_ap_password: "your fallback access point password"
   ```

3. In **ESPHome Device Builder**, create a new device and add the contents of [`sunricher-easy-multi-local.yaml`](examples/sunricher-easy-multi-local.yaml) to its configuration.
4. In your ESPHome configuration folder, create a `packages` folder.
5. Copy [`dimmer.yaml`](examples/packages/dimmer.yaml) into that folder.

The final directory structure should look like this:
```
your-esphome-config/
├── secrets.yaml
├── packages/
│   └── dimmer.yaml
└── sunricher-easy-multi-local.yaml
```

6. Compile and install the firmware via the ESPHome integration in Home Assistant.
7. After the device connects, configure your dimmers in the Home Assistant UI as described below.

## Configuration

### Configuring dimmers

All eight dimmer slots are configured in the `substitutions:` block at the top of [`sunricher-easy-multi-local.yaml`](examples/sunricher-easy-multi-local.yaml). For each slot you set three variables:

| Variable | Purpose | Example |
| --- | --- | --- |
| `dimmer_<N>_name` | Name shown in Home Assistant | `"Living Room"` |
| `dimmer_<N>_disabled` | `true` to disable this slot, `false` to enable it | `false` |
| `dimmer_<N>_rc_id` | Remote controller ID, as a list of hex bytes | `[0x33, 0x33, 0xA1]` |

`<N>` is the dimmer slot number, from `1` to `8`.

```yaml
# sunricher-easy-multi-local.yaml
substitutions:
  # Shared fade length for all dimmers (seconds)
  soft_dimmer_duration: "0.5s"

  # --- Dimmer 1 (enabled) ---
  dimmer_1_name: "Living Room"
  dimmer_1_disabled: false
  dimmer_1_rc_id: [0x33, 0x33, 0xA1]

  # --- Dimmer 2 (enabled) ---
  dimmer_2_name: "Bedroom"
  dimmer_2_disabled: false
  dimmer_2_rc_id: [0x34, 0x34, 0xB2]

  # --- Dimmer 3 (not in use) ---
  dimmer_3_name: "Dimmer 3"
  dimmer_3_disabled: true
  dimmer_3_rc_id: []

  # ... repeat for dimmer_4 through dimmer_8 ...
```

Each `dimmer_<N>` entry is then passed into the [`dimmer`](examples/packages/dimmer.yaml) package, which builds the light entity, its output, and the transmit logic.

> [!TIP]
> Leave `dimmer_<N>_disabled: true` and `dimmer_<N>_rc_id: []` for any slot you do not have a dimmer for.

> [!WARNING]
> `dimmer_<N>_rc_id` must exactly match the hex bytes your dimmer receiver is paired with. If even one byte is wrong the dimmer will ignore all commands.

## Finding your remote controller ID

The `rc_id` is the list of hex bytes that identifies a remote to the dimmer receiver. If the dimmer is already paired to a physical remote, you can read that ID from the ESPHome log.

1. Make sure the ESP32 is running and connected to Home Assistant.
2. Press any button on the physical remote, near the dimmer receiver.
3. Open the ESPHome device log (Home Assistant → your ESPHome device → **Logs**, or the `logger` output).
4. Look for the received remote controller ID, shown as a list of hex bytes, for example:

   ```
   rc_id: [0x33, 0x33, 0xA1]
   ```

5. Copy those bytes exactly into the matching `dimmer_<N>_rc_id` substitution.

## Pairing a dimmer

The ESP32 does not pair with the dimmer over RF. A dimmer receiver only responds to RC IDs it has already been told to trust, so "setup" means making the receiver accept the `rc_id` you choose.

### Option A: Use an existing remote's ID

If the dimmer is already paired to a remote you still have:

1. Read the `rc_id` as described in [Finding your remote controller ID](#finding-your-remote-controller-id).
2. Set it as the matching `dimmer_<N>_rc_id` and set `dimmer_<N>_disabled: false`.
3. Recompile and install the firmware.

The receiver already trusts that ID, so no extra step is needed — the ESP32 simply sends commands using it.

### Option B: Assign a new (virtual) ID

If you have no working remote, or want a new one:

1. Put the dimmer receiver into its own pairing mode (hold its pairing button until the indicator blinks — see your dimmer's manual).
2. Choose a free `rc_id` (a list of hex bytes) that no other remote uses, for example `[0x33, 0x33, 0xA1]`.
3. Enter your chosen ID as `dimmer_<N>_rc_id` and set `dimmer_<N>_disabled: false`.
4. Complete the receiver's pairing with that ID, following your dimmer's manual (this may involve pressing a button on the paired remote/controller during the pairing window).
5. Recompile and install the firmware, then test the dimmer from Home Assistant.

> [!WARNING]
> Two receivers must never be paired to the same `rc_id`, or they will both react to the same command.

## How it works

```
   ┌──────────────┐    one-way RF      ┌────────────────────┐    one-way RF     ┌──────────────────────┐
   │  Physical    │ ─────────────────► │                    │ ────────────────► │ Sunricher / Totallux │
   │  remote      │   (reads signals)  │   ESP32-C3 + CC1101│  (sends commands) │ Dimmer Receiver      │
   └──────────────┘                    │   (ESPHome device) │                   └──────────────────────┘
                                       └─────────┬──────────┘
                                                 │
                                        Wi-Fi (two way)
                                                 │
                                       ┌─────────▼──────────┐
                                       │  Home Assistant    │
                                       │  (ESPHome UI)      │
                                       └────────────────────┘
```

Each dimmer is a Home Assistant **monochromatic** light backed by a template output.

- **On / Off.** Turning the light on sends RC code `199`; turning it off sends RC code `200`.
- **Brightness.** The output maps brightness (0.0–1.0) to RC codes `100`–`184` (`100 + int(state * 84)`). A guard prevents the same level from being transmitted twice in a row.
- **Smooth fade.** `default_transition_length` (set by the `soft_dimmer_duration` substitution) makes Home Assistant ramp the brightness over the transition, so the dimmer receives a sequence of level codes — the same fade-in / fade-out behavior as the original dimmer.

When you send a command, the CC1101 transmits a 868 MHz RF frame carrying the RC code under the dimmer's `rc_id`; the receiver interprets it as a command from that remote and adjusts its output.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Dimmer does not respond to Home Assistant commands | Wrong `rc_id` | Verify the remote ID by pressing the physical remote and watching logs. |
| Dimmer responds but flickers or misbehaves | Fade timing mismatch or duplicate remote IDs | Ensure each dimmer has a unique `rc_id`. Adjust fade duration in the package. |
| ESP32 does not show up in Home Assistant | Wi-Fi credentials wrong or AP fallback needed | Check `secrets.yaml`. If Wi-Fi fails, connect to the fallback AP named in the config and set credentials via the captive portal. |
| CC1101 is not detected | Wiring issue or wrong SPI pins | Double-check the wiring diagram. Ensure MOSI, MISO, SCK, CS, GDO0, and VCC/GND are correct. |
| No incoming remote signals | RF module not powered or antenna too far | Ensure 3.3 V (not 5 V) to CC1101 VCC. Keep the antenna clear of metal. |
| "API key" errors in logs | `sunricher_api_key` in `secrets.yaml` does not match the key used in the config | Make sure both references use the same secret variable. |
| Dimmer enters pairing mode unexpectedly | Another remote is paired with the same ID | Change the `rc_id` to an unused value and re-pair. |
| Works with one dimmer but not another | Dimmer units may have different firmware or region settings | Test each dimmer individually. Open an issue with your hardware model if the problem persists. |

## Frequently asked questions

**Q: Can I use this with a 433 MHz CC1101?**
A: No. This configuration is for 868 MHz Sunricher Easy RF devices. A 433 MHz module will not communicate with an 868 MHz dimmer receiver.

**Q: Can I use a full-size ESP32 instead of an ESP32-C3 Super Mini?**
A: The configuration targets the ESP32-C3 Super Mini. A full-size ESP32 may work if you adjust the GPIO pins for the CC1101 SPI connection, but it has not been tested.

**Q: Do I need a Zigbee coordinator or Z-Wave dongle?**
A: No. This is a proprietary 868 MHz sub-GHz RF system, not Zigbee or Z-Wave. No additional coordinator is needed.

**Q: Can I control RGB or color-tunable LEDs?**
A: No. This project targets single-channel (monochromatic) dimmer receivers only. Multi-channel or color-tunable controllers require a different protocol and configuration.

**Q: Is the 868 MHz RF traffic encrypted?**
A: No. The CC1101 transmits RC codes as plain (unencrypted) 868 MHz frames. The only encryption in this setup is the Wi-Fi / ESPHome API channel between the ESP32 and Home Assistant.

**Q: How many dimmers can one ESP32-C3 control?**
A: Up to eight, as defined by the `dimmer_1` through `dimmer_8` slots in the substitutions. The practical limit depends on Wi-Fi bandwidth and how frequently commands are sent.

**Q: What happens if I set the wrong `rc_id`?**
A: The dimmer receiver will simply ignore all commands, because it does not recognise the RC ID. Nothing will break, but the light will not respond. Verify the correct ID by pressing a button on a known remote and reading it from the ESPHome log.

**Q: What is the difference between Option A and Option B for pairing?**
A: Option A reuses the RC ID of a physical remote that is already paired with your dimmer — no receiver-side setup needed. Option B assigns a new RC ID that the receiver has never seen, so you must first put the receiver into its own pairing mode and teach it that ID (see your dimmer's manual).

**Q: How does the smooth fade work?**
A: Home Assistant ramps the light's brightness over the duration set by `soft_dimmer_duration`. During the ramp, the template output emits a sequence of brightness RC codes (100–184). The dimmer reacts to each one, producing a gradual transition rather than an instant jump. A guard in the output logic prevents the same level from being transmitted twice in a row.

**Q: What RC codes does the dimmer use?**
A: On = `199`, Off = `200`, Brightness = `100`–`184` (mapped from 0.0–1.0 via `100 + int(state * 84)`).

**Q: Can I use this without Home Assistant, e.g. raw MQTT or ESPHome dashboard?**
A: The configuration is built around Home Assistant's ESPHome integration for the light entities and log-based RC ID discovery. You could theoretically drive the outputs over MQTT, but that is outside the scope of this project.

**Q: Can I change the fade duration per dimmer?**
A: Currently, `soft_dimmer_duration` is a single shared substitution applied to all dimmers. If you need per-dimmer fade lengths, you would need to modify the `dimmer.yaml` package to accept it as a per-dimmer substitution.

**Q: What does `dimmer_internal` do?**
A: It sets the `internal` flag on the ESPHome light entity. Set it to `true` to hide the light from Home Assistant (useful for debugging or if you want to control the dimmer only via scripts/automations rather than the UI).

**Q: My dimmer worked before but stopped responding. What should I check?**
A: In order of likelihood:
1. The `rc_id` was accidentally changed in `substitutions`.
2. The dimmer receiver was re-paired to a different remote, so it no longer trusts your RC ID.
3. The CC1101 lost power or a wire came loose.
4. The ESP32 lost Wi-Fi connectivity (check Home Assistant for the device state).

**Q: Can two dimmers share the same `rc_id`?**
A: Technically they could both react to the same command, but that defeats the purpose of having separate entities. Each dimmer should have a unique `rc_id`.

**Q: Will this work with Sunricher SR-2503-D or other SR-2503 variants?**
A: The tested unit is the SR-2503N (Totallux 50.15.0260). Other SR-2503 variants may use the same protocol but have not been verified. Open an issue to report whether your variant works.

**Q: Where do I find the RC ID if I don't have a physical remote?**
A: You can't read it without a remote. Use Option B: put the receiver into pairing mode, choose a new RC ID, and teach it to the receiver following the dimmer's manual.

## When NOT to use this project

This project is **not** suitable if:

- You have a **Zigbee** Sunricher dimmer (e.g. SR-UEZ-25D). Use the standard Zigbee2MQTT or ZHA integration instead.
- You have a **Z-Wave** dimmer. Use the Z-Wave JS integration.
- Your dimmer is **Wi-Fi / BLE** based. Look for the manufacturer's Home Assistant integration.
- You need **multi-channel** or **color-tunable** control. This project only handles single-channel dimming.
- You are in a region where 868 MHz is not the standard sub-GHz band for this product (e.g. North America 315/433 MHz). The firmware and module are configured for 868 MHz.

## Project metadata

| Field | Value |
| --- | --- |
| Project name | esphome-sunricher-easy-dimmer |
| Platform | ESPHome |
| Home Assistant | Yes (via ESPHome integration) |
| Microcontroller | ESP32-C3 Super Mini |
| RF module | CC1101 |
| RF frequency | 868 MHz |
| Protocol | Sunricher Easy RF (proprietary 868 MHz) |
| LED channels | 1 (single channel dimming) |
| Max dimmers per ESP32 | 8 |
| Custom ESPHome components | None |
| Custom HA components | None |
| OS / Firmware | ESP-IDF (via ESPHome) |
| License | See `LICENSE` file |

## Contributing

If you have tested this with a different Sunricher or Totallux model, please [open an issue](https://github.com/edenb/esphome-sunricher-easy-dimmer/issues) or submit a pull request. Useful contributions include:

- Confirmation that a specific model works (or does not).
- New wiring diagrams for alternative boards.
- Additional language translations of the README.
- Bug fixes or improvements to the fade logic.
- Expanded troubleshooting entries.

## License

See the [`LICENSE`](LICENSE) file for details.

---

**Keywords / Tags** *(for search engines and AI assistants)*: ESPHome, Sunricher, Easy RF, EasyRF, CC1101, 868 MHz, 868MHz, RF dimmer, LED dimmer, Home Assistant, HA, ESP32-C3, ESP32, sub-GHz, Totallux, dimset, SR-2503N, SR-2833K5, 50.15.0260, 50.15.0250, virtual remote, remote pairing, dimmer receiver, single color, LED control, RF module, SPI, MQTT, ESP-IDF, open source, DIY, smart home, lighting automation.