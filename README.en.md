# OFM-Dali – RGBW extension

*[Deutsche Fassung](README.md)* (the German version is the reference; the documents in `doc/` are in German)

This fork extends the OpenKNX DALI gateway (`OFM-Dali`, device `GW-REG1-Dali`) with **RGBW**: red, green, blue and white through **one 6-byte object according to KNX DPT 251.600** (`DPT_Colour_RGBW`), as offered for example by the MDT DALI Control gateway. It controls DALI DT8 drivers with **one** short address per luminaire (RGBW mode).

| | |
|---|---|
| **Version** | `rgbw-v2`: PR state after the review of 22 Dec 2026, commit `6ee8b33`, branch `rgbw-v2` of this fork |
| **Base** | `OpenKNX/OFM-Dali`, branch `v1dev`, commit `493201d` |
| **ETS application** | The version number is set by the device project `GW-REG1-Dali`; it is not part of this PR. Tested with a locally generated 0.14 (`ReplacesVersions` up to 0.13). The official release is 0.12; a device on 0.12 can be updated directly. |
| **Tested** | 20–22 Dec 2026 on the RP2040 gateway (`GW-REG1-Dali`, tests RP1–RP10) and on the ESP32 gateway (REG1-LAN-TP-Dali, tests ES1–ES7) with five DA4-M as RGBW, RGB, Tc and DT6: single gear, groups (also mixed), lock, relative dimming, group color passed on to the members, *Broadcast RGBW*, brightness from the RGBW value, HCL (on TW). All passed, some after corrections ([test log, section 9, German](doc/RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32)). The tests of the first PR state from November are in sections 1–8 of the test log. |
| **Unchanged** | the color types HSV, RGB, TW and xyY and all other channel types, except the changes listed in section 3 |

## Contents

1. [What is it?](#1-what-is-it)
2. [What is new?](#2-what-is-new)
3. [What has changed?](#3-what-has-changed)
4. [Setting up RGBW in the ETS](#4-setting-up-rgbw-in-the-ets)
5. [Behaviour in operation](#5-behaviour-in-operation)
6. [Limitations and notes](#6-limitations-and-notes)
7. [Installation](#7-installation)
8. [Test](#8-test)
9. [Console](#9-console)
10. [Open points](#10-open-points)
11. [Further documents](#11-further-documents)
12. [Terms and abbreviations](#12-terms-and-abbreviations)

## 1. What is it?

So far the gateway can control color as HSV, RGB, color temperature (TW) and xyY, but has no separate white channel. Many RGBW luminaires and visualisations (e.g. Home Assistant) work with four channels. The extension adds the color type **RGBW**:

- **One object** *Farbe RGBW* (color RGBW) with R, G, B, W and a valid bit per channel (DPT 251.600), plus a status object.
- **DALI DT8, one driver, one short address:** the RGB level and the white level are sent to the driver as a temporary color (`SET TEMPORARY RGB DIMLEVEL`, `SET TEMPORARY WAF DIMLEVEL`). The DT6 approach "four addresses for four channels" is not supported.
- **Color and brightness in one fade:** the driver has only one fade engine; every new command aborts a running fade. Where needed, color and brightness are therefore sent as **one** command (temporary color + `DAPC`, automatic activation according to IEC 62386-209).

Telegram DPT 251.600:

| Byte | Content |
|---|---|
| 0 | Red (0–255, 0–100 % in the ETS) |
| 1 | Green |
| 2 | Blue |
| 3 | White |
| 4 | reserved (0x00) |
| 5 | bit 3 = R valid, bit 2 = G valid, bit 1 = B valid, bit 0 = W valid |

Examples: pure white `00 00 00 FF 00 0F`, change red only `FF 00 00 00 00 08` (single addresses; the other channels stay), all off `00 00 00 00 00 0F`.

Whether values below 100 % change the brightness depends on the parameter *Helligkeit bei RGBW* (brightness with RGBW, section 4):
- **Via object "Dimmen absolut"** (default): the values only set the **mix**. `00 00 00 80 00 0F` is pure white just like `00 00 00 FF 00 0F`. The brightness comes from *Dimmen absolut*, *Schalten* or *Dimmen relativ*.
- **From the RGBW value:** the largest channel is the **brightness**. `00 00 00 80 00 0F` is then white at about 50 %.

## 2. What is new?

| Feature | In short |
|---|---|
| **Color type RGBW** for single addresses and groups | Objects *Farbe RGBW* and *Farbe RGBW Status* (6 bytes). Only channels marked valid are changed (single addresses); all channels 0 switches off. |
| **Brightness with RGBW** (parameter) | *Via object "Dimmen absolut"* (default: color = mix only) or *From the RGBW value* (largest channel = brightness, for clients with only one object). |
| **One command for color and brightness** | Telegrams within 80 ms (collection window) are sent together. Home Assistant sends color and brightness about 20 ms apart; the luminaire fades in one go. |
| **Groups set the whole state** | Every group command to a lit group carries color **and** level; members that were changed individually return to the group state. |
| **Group color passed on to the members** (all color types) | After a color command to a group, the members with the **same** color type take over the color and report it in their color status (RGBW, RGB/HSV with the single status objects, TW also from HCL). With RGBW this also applies when the group sends its color along with *on*, *Dimmen absolut* or *Dimmen relativ*. Nothing is converted. Members with a different color type are reported by the gateway in the log at start; in the ETS a context help at the color type of the group explains the behaviour. |
| **Color after relative dimming** | `UP`/`DOWN` abort a running color change. After relative dimming the gateway therefore sends the stored color once more (`ACTIVATE`); a color change right before dimming appears when the button is released. It does not send it if the driver last got its color from a scene or from *Broadcast RGBW*; if a new command follows at once, the color goes along with it, or is dropped with *off*. Addition to the relative dimming of `v1dev`, with the solution from the first PR state (B25). |
| **Lock with RGBW** | Common lock as for all channel types: it acts on the brightness, the color stays in the driver. A color that is still in the collection window shortly before the lock command is still executed; together with a lock value in one fade. |
| **Broadcast – color RGBW** (new module object) | Color and level to all luminaires in one command, without status and without changing the stored state, e.g. for an alarm or flashing light. |
| **HCL with RGBW** | HCL brightness at switch-on and with the lamp on goes through the collection window (one fade with the color, status updated); the HCL color temperature is skipped for RGBW. Order of the values in section 5. Tested in the first PR state (H1–H5); tested with `rgbw-v2`: HCL on a TW group, passed on to the member (RP10, ES5). |
| **Console commands** | `getCol`, `aastat`, `aaon`, `aawin` (section 9). |

## 3. What has changed?

**For all channel types** (small fixes and additions to the original code, all named in the PR description; details in the [comparison, German](doc/RGBW-Gegenueberstellung.md), section 7):

- The start values for "switch on with last value" are DALI levels for 100 % and 10 % (before: the numbers 100 and 10, i.e. ≈ 1.5 % and 0.1 %).
- *Rot/Grün/Blau absolut* (red/green/blue absolute) now sets *RGB Farbe Status* and the respective single status, like *RGB Farbe*. Before, the status objects stayed unchanged and a visualisation showed the old color.
- If a new command (*on*, *off*, *Dimmen absolut*, lock, group, *Broadcast switch*) follows right after relative dimming, the pending level query is dropped. Before, the driver answered from the middle of the new fade and the status stayed e.g. at "on, 15 %" although the lamp was off (finding G35).
- Group color passed on to the members with the same color type (section 2), with a warning in the log and a context help in the ETS.
- ETS: typo "Einschalten bei rlativ" in the group fixed. Display only: single EVG and group show the blocks the same way, in the order *Farbe* (color), *Treppenlicht* (staircase), *Sperre* (lock); the single EVG says *Verhalten bei Sperre* like the group (before *Sperren*).

**RGBW only** (the existing path is kept for all other types):

- Switching, dimming and color go through the collection window; switching off is an immediate `DAPC 0`.
- *Schalten Status* (switch status) comes immediately on *brighter* from "off" (otherwise only with the next dimming status, finding G16).
- After relative dimming the stored color is sent again, right before the query of the final level (section 2).
- Lock: the common lock; a pending collection window is executed first (section 2).
- Scene, broadcast and group command drop a pending collection window (the driver has already been set).
- Broadcast *switch* sends the level only, no color.
- HCL: the color temperature is skipped (otherwise a DT8 color temperature command would go to the RGBW driver); the HCL brightness with the lamp on goes through the collection window.
- Staircase light: RGBW is not allowed with staircase light. The ETS shows an error, and the firmware does not treat such a channel as RGBW.

**ETS and memory:** the parameter *Farbe ansteuern per* (color control) now has 3 bits, because RGBW is the fifth value. It therefore moved within the parameter memory (single address byte 21, group byte 17). The new parameter *Helligkeit bei RGBW* (brightness with RGBW) uses one of the freed bits for the single EVG (byte 7) and a previously unused bit for the group (byte 17). Layout in detail: [comparison, German](doc/RGBW-Gegenueberstellung.md), section 6. The block size is unchanged. KNX memory: 63 bytes free. Also new in the ETS: the broadcast object *Farbe RGBW*, the error message for RGBW with staircase light and the context help *Farbtyp in Gruppen* (color type in groups). The complete list of all replaced places in the original code, including changes without visible effect (e.g. `currentColor` is initialised with 0), is in the [comparison (German)](doc/RGBW-Gegenueberstellung.md), section 2.

## 4. Setting up RGBW in the ETS

Requirement: an ETS application with RGBW is imported and the device inserted or updated (section 7). Tested with a locally generated 0.14.

### 4.1 Address the drivers and assign groups

1. *Dali-GW → Adressierung* (addressing): scan the drivers and assign short addresses. Short address n belongs to channel An.
2. Open the tab *DALI Einstellungen* (DALI settings) of the channel.
   - Tick the DALI groups under *Gruppen* (e.g. A0 in groups 0 and 1).
   - **Recommendation for RGBW:** set *Power On Level* and *Failure On Level* to **"Inaktiv"** (inactive). The driver then comes back after a loss of its supply with the last level and the last color (with the factory value 100 %: full white) and stays unchanged on a loss of the DALI bus.
   - Set *Fade Time* as desired (1 s in the test).
3. *Auf Gerät übertragen* (write to device). The values are then stored in the driver. Only set them when needed and do not change them constantly: the driver memory only tolerates a limited number of write cycles.

### 4.2 Single address (channel An)

*Dali-GW → Einzeladresse → An*

| Parameter | Setting for RGBW |
|---|---|
| *Gerätetyp* (device type) | **DT8 – Farbe** (can be checked with *Typ auslesen*) |
| *Farbe ansteuern per* (color control) | **RGBW** |
| *Helligkeit bei RGBW* (brightness with RGBW) | **Via object "Dimmen absolut"** (default): the color is the mix only, the brightness comes from *Dimmen absolut*, *Schalten* and *Dimmen relativ*. Right for visualisations with their own brightness address (e.g. Home Assistant with `brightness_address`).<br>**From the RGBW value:** the largest channel is the brightness. For clients that only have one color object. |
| *Einschaltwert Tag / Nacht* (switch-on value day/night) | brightness when switching on if no HCL brightness is active; **0 = last dim value**. To get the last dim value at switch-on, set 0 here, otherwise the set value applies (order in section 5) |
| *Sperrobjekt anzeigen* (show lock object) | optional; then *Sperren bei*, *Verhalten bei Sperre* (no change / switch on = switch-on value / switch off / fixed value in %) and *Verhalten bei Entsperren*. For RGBW as for all channel types: the lock only sets the level, the color stays in the driver. *Switch on* takes the day/night switch-on value (0 = last value). A color that is still in the collection window shortly before the lock command is still executed, together with a lock value in one fade. |
| *HCL aktivieren* | brightness possible, takes priority over day/night at switch-on; an activated color temperature is skipped for RGBW. HCL brightness with RGBW tested in the first PR state (H1–H5); HCL does not respect the lock (finding G24, all channel types). |
| *Betriebsart* (operating mode) | **not** staircase light: RGBW with staircase light is not allowed, the ETS then shows an error. |
| *Farbe übertragen per* | not relevant for RGBW (hidden) |

Objects, example A0 (20 numbers further per channel, A1 = 320–327):

| No. | Object | DPT | Direction |
|---|---|---|---|
| 300 | Schalten (switch) | 1.001 | input |
| 301 | Schalten Status | 1.001 | output |
| 302 | Dimmen relativ | 3.007 | input |
| 303 | Dimmen absolut | 5.001 | input |
| 304 | Dimmen Status | 5.001 | output |
| 305 | Sperren (lock, if shown) | 1.001 | input |
| 306 | **Farbe RGBW** | **251.600**, 6 bytes | input |
| 307 | **Farbe RGBW Status** | **251.600**, 6 bytes | output |

### 4.3 Group (Gn)

*Dali-GW → Gruppen → Gn*

- *Gerätetyp* **Farbig**, *Farbe ansteuern per* **RGBW**. The other parameters are the same as for the single address (4.2), including *Helligkeit bei RGBW*; staircase light is not allowed with RGBW here either.
- Which drivers belong to the group is defined in the tab *DALI Einstellungen* of the drivers (4.1), not in the group.
- Objects as for the single address, e.g. G0 = 1800–1807, G1 = 1819–1826, G2 = 1838–1845.
- A group always gets the complete color: channels without a valid bit become 0 (section 6).
- Members with the **same** color type take over the group color into their color status (section 2). A member with a different color type, e.g. an RGB driver in an RGBW group, follows switching and level of the group, but not its color status. The gateway reports this in the log at start, the ETS explains it in the context help at the color type of the group.

### 4.4 Broadcast (module)

*Dali-GW → Allgemein*

| No. | Object | DPT |
|---|---|---|
| 21 | Dali: Broadcast – Schalten | 1.001 |
| 22 | Dali: Broadcast – Dimmen absolut | 5.001 |
| 26 | **Dali: Broadcast – Farbe RGBW** | 251.600, 6 bytes |

### 4.5 Example Home Assistant (optional)

KNX light with its own brightness address, matching *Helligkeit bei RGBW* = *via object "Dimmen absolut"*:

```yaml
knx:
  light:
    - name: "DALI RGBW A0"
      address: "20/0/0"
      state_address: "20/0/4"
      brightness_address: "20/0/1"
      brightness_state_address: "20/0/5"
      rgbw_address: "20/0/2"
      rgbw_state_address: "20/0/3"
```

Without `brightness_address` Home Assistant only sends the color object; then set *Helligkeit bei RGBW* = *from the RGBW value*.

## 5. Behaviour in operation

| Telegram | At the driver | Status |
|---|---|---|
| *Schalten* on / *Dimmen absolut* > 0 | stored color + level in **one** fade (*on*: switch-on value by the order below) | switch on, dim % |
| *Schalten* off / *Dimmen absolut* 0 / color all 0 | `DAPC 0`; the color stays stored in the driver and in the gateway | off, 0 % |
| Color to a channel that is off | the color is set in the driver, the lamp **stays off**; if *on* or a brightness also arrives within the window, one combined command | only *Farbe RGBW Status* |
| Color only, lamp on | single gear: color, the level stays. Group: color + group level | color |
| Brightness only, lamp on | single gear: level, the color stays. Group: group color + level | dim % |
| Color + brightness within 80 ms | one command, one fade | both |
| Color to a group | as above; the members with the same color type take over the color | color status of the group and of these members |
| *Dimmen relativ* | as in `v1dev` (`UP`/`DOWN`, level query at every step and at the end; *brighter* from "off" starts at the minimum, *darker* down to the minimum switches off). A pending collection window is sent first; before the query at the end the stored color once more with `ACTIVATE` (B25), except after a scene or *Broadcast RGBW*. A new command right afterwards replaces the query and the repeated color | switch on immediately, dim % at the end |
| Scene | unchanged: the driver recalls its stored scene; a pending collection window is dropped | not updated |
| HCL (active, auto mode) | *on*: HCL level with the stored color in one fade. Tracking with the lamp on (*HCL anwenden* = "also when switched on") like *Dimmen absolut*. Color temperature skipped. HCL does not respect the lock (finding G24, all channel types) | dim %, like *Dimmen absolut* |
| Staircase light | not allowed with RGBW (error in the ETS); such a channel runs as in the original code without RGBW handling | as in the original code |
| Lock | common lock as for all channel types, level only: *switch on* = day/night switch-on value (0 = last value), *switch off* = off, *fixed value* in percent; groups use their own parameters. A pending collection window is executed first, a color from it goes with the lock level in one fade | follows |
| During the lock | *Schalten*, *Dimmen*, *Farbe* are discarded (`is locked`) | – |
| Unlock | *Verhalten bei Entsperren* | follows |
| Broadcast *switch* | level only to all (100 % or off), each RGBW luminaire in the color stored in its driver; pending collection windows are dropped | switch status of all channels and groups |
| *Broadcast – Farbe RGBW* | color to all RGBW drivers, level (largest channel) to **all** drivers; all 0 = off | no status |

**Which level applies?**
1. **Level sent:** *Dimmen absolut*, *Dimmen relativ*, after a restart the level read from the driver, in auto mode also the HCL tracking. It is the last level; a group color to a lit group goes out with it. A level sent by hand only switches HCL to *Manu* if *Helligkeit geändert wird* (brightness changed) is ticked (**not** by default); a color switches to *Manu* by default (*Farbe/Temperatur geändert wird*). After the next *off* HCL runs automatically again.
2. **HCL brightness**, if HCL is active and in auto mode: applies at switch-on (*on*) and, if no last level is known, for a group color to a lit group.
3. **Switch-on value day/night**, if no HCL brightness is active. If it is **0**, the last dimming value is used.

So *on* always takes the switch-on value (HCL, otherwise day/night), as for all other channel types. The last dimming value at switch-on only comes with switch-on value 0. *Switch on* at lock and unlock takes, as for all channel types, only the day/night switch-on value, without HCL. *Min/Max* are limits and apply to all values.

**Flashing light:** e.g. *Broadcast – Farbe RGBW* alternating red 100 % and "all 0". A return to the previous state no longer exists (*Broadcast – Zurück* was removed after the review); afterwards switch each group or luminaire again or recall a scene. Proposal for all channel types: finding F1.

## 6. Limitations and notes

- **Overlapping groups:** if a driver is in several groups, the last command wins. The single channels follow switching and level of the group (`v1dev`) and, with the same color type, also its color; the status objects of the **other** groups are not updated. To bring several groups to the same state, send the matching command to each group.
- **Groups always get the complete color:** channels without a valid bit become 0 for groups.
- **Single gear:** two separate commands (more than 80 ms apart) can abort each other's fade. To change color and brightness together, send both within 80 ms.
- **Color right before relative dimming:** if *Dimmen relativ* arrives shortly after a color (e.g. a push button right after the color change), the lamp first dims in the old color and fades to the new one after the button is released (B25).
- **Switching on with a new color from "off":** the color fades from the color stored in the driver; at a low level a mixed color is briefly visible (as specified by the standard). Without a mixed color: send the new color first while the lamp is off, then switch on.
- **After a restart of the gateway** the color is unknown until the first color telegram (on/off and level are read from the driver). Until then, switching on sends the level only.
- **Broadcast in mixed installations:** the level of *Broadcast – Farbe RGBW* also affects normal dimming and switching drivers; their status is not updated (proposal F3 in the [findings, German](doc/RGBW-Befunde-Ausgangscode.md)).
- **Scenes:** unchanged from the original code, the driver recalls level and color itself; not tested with RGBW. Scene color via configuration transfer has no white; store scenes in the driver with level **and** color. A pending collection window is dropped when a scene is recalled.
- **HCL:** adapted in `v15` (color temperature skipped for RGBW, brightness through the collection window, priority over day/night) and tested in the first PR state (H1–H5); with `rgbw-v2` only tested on a TW group (RP10, ES5). HCL does not respect the lock (G24, all channel types); the former RGBW fix (H6) was dropped with the own lock branch. Not tested: curve "Zeittabelle" (time table). The HCL color temperature has no effect on RGBW. HCL needs a valid time and the location, otherwise the log shows `Ungueltige Sonnenstandsdaten` every minute. Original code, all channel types: after *manual* → *auto*, the first *on* uses the HCL value from the switch to *manual* until the next full minute (G23 in the [findings, German](doc/RGBW-Befunde-Ausgangscode.md)).
- **Staircase light:** RGBW is not allowed with staircase light, the ETS shows an error. Such a channel runs as in the original code without RGBW handling. Staircase light with RGBW may follow later if needed (section 10, ideas).
- **Drivers:** tested with the DA4-M (RGBW mode) only, on two gateways (RP2040 and ESP32). The driver must support automatic activation (DT8, on by default; check with `aastat`).
- **Func button on the device** (*Alle Ein/Aus/Umschalten*, all on/off/toggle: `RECALL MAX`/`OFF`) without RGBW handling, as in the original code; state and status are not updated (G13 in the [findings, German](doc/RGBW-Befunde-Ausgangscode.md)).

## 7. Installation

**Requirements:** Windows with Git, VS Code + PlatformIO, ETS, OpenKNXproducer ≥ 3.11.6. Hardware `GW-REG1-Dali` (RP2040) or REG1-LAN-TP-Dali (ESP32), DALI power supply, DT8 RGBW driver (e.g. DA4-M, switch set to *RGBW*).

**1. Set up the firmware project with this fork**

```powershell
git clone -b v1dev https://github.com/OpenKNX/GW-REG1-Dali.git
cd GW-REG1-Dali
git config --global url."https://github.com/".insteadOf "git@github.com:"
restore/Restore-Dependencies.ps1

cd ../OFM-Dali
git remote add rgbw https://github.com/Rangrous86/OFM-Dali.git
git fetch rgbw
git checkout -B rgbw-v2 rgbw/rgbw-v2
```

`lib/OFM-Dali` in the firmware project is a link to this folder. Updates: `git pull rgbw rgbw-v2` in the `OFM-Dali` folder. (`v1dev` in the fork is the first PR state from November and stays unchanged.)

**2. Set the version and generate the ETS application**

In `GW-REG1-Dali/src/DaliGateway.xml`:

```xml
ApplicationVersion="0.14.0"
ReplacesVersions="0.0 0.10 0.11 0.12 0.13"
```

In the same file, set the check `op:verify … ModuleVersion` for `OFM-Dali` to the version in `OFM-Dali/library.json` (currently `0.13`), otherwise the producer stops.

```powershell
cd ..\GW-REG1-Dali
& "$HOME\bin\OpenKNXproducer.exe" create --Debug -h include/knxprod.h src/DaliGateway
```

The producer generates `include/knxprod.h` and `src/DaliGateway.knxprod`. The PlatformIO build does not regenerate the header, so run the producer first after every change to the XML files.

**3. Build and flash**

```powershell
& "$HOME\.platformio\penv\Scripts\platformio.exe" run -e develop_REG1_USB_V1
```

Put the gateway into the bootloader (BOOTSEL button or console command `bootloader`). It appears as drive `RPI-RP2`; copy `.pio/build/develop_REG1_USB_V1/firmware.uf2` to it. Check the drive first:

```powershell
Get-Volume | Where-Object FileSystemLabel -eq 'RPI-RP2'
```

ESP32 (REG1-LAN-TP-Dali): build and upload via USB in one step (`COMx` = serial port of the gateway):

```powershell
& "$HOME\.platformio\penv\Scripts\platformio.exe" run -e develop_REG1_LAN_TP_DALI -t upload --upload-port COMx
```

The first build may stop with a missing `file_index_html.h`; the second one runs through (G31 in the [findings, German](doc/RGBW-Befunde-Ausgangscode.md)).

**4. ETS**

Import `DaliGateway.knxprod`. Update a device on 0.12 or 0.13, otherwise insert it again. Set the parameters (section 4), download. Until the download the LEDs blink if the configuration does not match the version.

**Check:** console (115200 baud, start it from the project folder):

```powershell
& "$HOME\.platformio\penv\Scripts\platformio.exe" device monitor --environment develop_REG1_USB_V1
```

For the ESP32: `device monitor --environment develop_REG1_LAN_TP_DALI --port COMx`.

`i` shows the firmware version and *Configured*; `aastat` shows *automatic activation ON* for every RGBW channel.

## 8. Test

### 8.1 Setup (hardware test after the review, 20–22 Dec 2026)

| | |
|---|---|
| Gateways | `GW-REG1-Dali` (RP2040, USB) and REG1-LAN-TP-Dali (ESP32), one after the other on the same DALI bus; for the ESP32 the configuration was taken over from the ETS unchanged |
| Drivers | five DA4-M: **A0** RGBW (G0), **A1** RGBW (G0 + G3), **A2** RGB (G1 + G3), **A3** Tc (G2, 1500–10000 K), **A4** DT6 (no group); fade time 1.0 s, logarithmic dimming curve |
| Groups | **G0** RGBW (A0 + A1), **G1** RGB (A2), **G2** TW (A3), **G3** RGBW mixed (A1 RGBW, A2 RGB) |
| ETS | application 0.14 (generated locally), *Helligkeit bei RGBW* = via object; lock on A0 and A4: lock value 20 %, no change on unlock; HCL curve 1 "Sonnenstand" (sun position; location = default of the gateway), G2 with HCL curve 1, *HCL anwenden* = "Nur beim Einschalten" (only at switch-on) |
| Sending | Home Assistant (`knx.send`; telegrams with a fixed gap via an unsaved action sequence) and the ETS group monitor |
| Observing | luminaires, ETS group monitor, gateway log (log level *Debug*; on the ESP32 also the DALI telegrams) |

Group addresses in the test setup:

| Object | A0 | A1 | A2 | A3 | A4 |
|---|---|---|---|---|---|
| Switch | 20/0/0 | 20/0/8 | – | – | 20/0/38 |
| Switch status | 20/0/4 | 20/0/12 | 20/0/25 | 20/0/35 | 20/0/41 |
| Dim relative | 20/0/6 | – | – | – | – |
| Dim absolute | 20/0/1 | 20/0/9 | – | – | 20/0/40 |
| Dim status | 20/0/5 | 20/0/13 | 20/0/26 | 20/0/36 | 20/0/42 |
| Color (value) | 20/0/2 | 20/0/10 | – | – | – |
| Color status | 20/0/3 | 20/0/11 | 20/0/27 (RGB), 20/0/28–30 (R/G/B) | 20/0/37 (Tc) | – |
| Lock | 20/0/86 | – | – | – | 20/0/87 |

| Object | G0 (RGBW) | G1 (RGB) | G2 (TW) | G3 (RGBW mixed) |
|---|---|---|---|---|
| Switch / status | 20/0/43 / 44 | 20/0/50 / 51 | 20/0/66 / 67 | 20/0/73 / 74 |
| Dim relative | 20/0/45 | 20/0/52 | 20/0/68 | 20/0/75 |
| Dim absolute / status | 20/0/46 / 47 | 20/0/53 / 54 | 20/0/69 / 70 | 20/0/76 / 77 |
| Color / status | 20/0/48 / 49 | 20/0/55 / 56 (RGB) | 20/0/71 / 72 (Tc) | 20/0/78 / 79 |
| Red / green / blue (each relative, absolute, status) | – | 20/0/57–59 / 60–62 / 63–65 | – | – |

Broadcast: switch 20/0/81, dim absolute 20/0/82, color RGBW 20/0/83. Day/night 20/0/84, scene 20/0/85, HCL curve 1 20/0/88 and 20/0/89 (for observing). HCL needs a valid time: a time source must send it **and** answer read requests, because the gateway reads the time after every restart. Without a time the log shows `Ungueltige Sonnenstandsdaten` every minute.

### 8.2 Test sequence

Each test: first describe what is sent and what counts as passed; then send. Results, log lines and the fixes made during the test are in the [test log, section 9 (German)](doc/RGBW-Testprotokoll.md#9-überarbeitung-nach-dem-review-rgbw-v2-und-hardwaretest-rp2040esp32).

| # | Content | Result |
|---|---|---|
| RP1 | Start: warning for a mixed group | one warning for A2 **passed** |
| RP2 | RGBW basic function A0: on, red, 30 %, white, off | **passed** |
| RP3 | Relative dimming A0 down to off and up again | **passed** |
| RP4 | ETS: staircase light + RGBW, context help | **passed** |
| RP5, RP5b | Lock A0 (RGBW) and A4 (DT6); color right before locking | **passed** (RP5b after two fixes) |
| RP6 | G0: group color passed on to the members | **passed** |
| RP7 | G3 mixed | **passed** |
| RP8 | G1 (RGB) with *Rot absolut* (red absolute) | **passed** (after fixing the status) |
| RP9 | G2 (TW) | **passed** |
| RP10 | G2 with HCL | **passed** |
| ES1–ES5 | Short test on the ESP32 (like RP2, RP5b, RP6, RP8, RP10) | **passed** |
| ES6a–e | Color right before relative dimming (single gear and group, *brighter*/*darker*, counter-test) | **passed** (after restoring B25; ES6a and ES6c repeated with the final state) |
| ES7a, ES7a2 | Member recolored on its own, then G0 *Dimmen absolut* or *relativ* without a color: color status of the member | **passed** (after a correction) |
| ES7b | *Off* right after relative dimming: lamp and status | **passed** (after two corrections) |
| ES7c | *Broadcast RGBW*, then relative dimming: the color stays | **passed** (after a correction) |
| ES7d | *Brightness from the RGBW value* on G0: red 100 %, blue 50 %, *Dimmen absolut* 25 % | **passed** |

The tests of the first PR state (November 2026: single gear, groups, broadcast, lock, driver power loss, restart, day/night, HCL) are in sections 1–8 of the test log.

**Host test without hardware:**

```bash
g++ -std=c++11 -Wall -Isrc test/test_rgbw_helper.cpp -o /tmp/test_rgbw && /tmp/test_rgbw
```

## 9. Console

| Command | Effect |
|---|---|
| `getCol yy [sel]` | queries color type features, color status and color values of driver `yy`, changes nothing; without `sel`: report (233–236), actual (9–12), temporary (201–204) for R, G, B, W |
| `aastat` | reads the DT8 setting *automatic activation* of all RGBW channels |
| `aaon [yy]` | switches automatic activation on permanently in the driver (without `yy`: all RGBW channels); on the DA4-M it is on by default, so it is untested there |
| `aawin nnn` | collection window in ms (0–1000, default 80, 0 = send immediately); valid until restart |

**If RGBW does not work as described** (e.g. color and brightness do not come in one fade): first `aastat`, if *OFF* then `aaon`.

Important log lines: `Got RGBW: R G B W (valid X)`, `Send RGBW: R G B W` (with the addition `(temporary, activated by the following DAPC)` if a `DAPC` follows), `RGBW: level N with temporary color (one fade)`, `RGBW: level N`, `RGBW: group color with the group level N (one fade)`, `RGBW: color (ACTIVATE)`, `RGBW: color for a switched-off channel, lamp stays off (ACTIVATE)`, `RGBW: off`, `RGBW: all channels 0 -> switching off`, `RGBW: brightness from the color value: N %, level N`, `RGBW: color temperature skipped (N K)`, `Broadcast RGBW: …`. At start, if an EVG has a different color type than its group: `Group N: color type of this EVG differs from the group, the group color is not tracked here` (warning). After relative dimming a `Send RGBW` without addition comes before the final query (B25) if the color is sent again.

## 10. Open points

**Open:**
- Regression of the other color types and channel types on hardware: RGB, TW (Tc) and DT6 are checked (RP2–RP10, ES1–ES7); HSV and xyY only from the code.
- HCL brightness on RGBW is only tested in the first PR state (H1–H5); with `rgbw-v2` only HCL on TW.
- Test scenes with color (KNX scenes and scenes stored in the driver) with RGBW.
- Rework scenes in general: today DALI scenes are passed through 1:1; after a scene the gateway does not know the values recalled, all status objects keep their old value. Affects all channel types, so not part of this extension (proposal F4 in the [findings, German](doc/RGBW-Befunde-Ausgangscode.md)).
- Drivers other than the DA4-M. Whether other RGBW drivers also expect the white via `SET TEMPORARY WAF DIMLEVEL` (236) is not checked (B8).
- Tracking on unlock and lock with HCL (G24) for all channel types: as agreed, a separate PR after this one.
- RGB + color temperature combined (issue #10): after this PR.

**Ideas, deliberately postponed:**
- Staircase light with RGBW. Not allowed in the ETS today; may follow in a later version if needed.

**For the maintainer:** agreement on the RGBW extension in the [comparison](doc/RGBW-Gegenueberstellung.md), section 7; findings and proposals for the original code and the DALI library in [RGBW-Befunde-Ausgangscode.md](doc/RGBW-Befunde-Ausgangscode.md) (German).

## 11. Further documents

All in German:

| Document | Content |
|---|---|
| [doc/RGBW-Gegenueberstellung.md](doc/RGBW-Gegenueberstellung.md) | code changes: replaced places, new parts, before/after, changes since the first PR state, ETS and memory, full diff |
| [doc/RGBW-Testprotokoll.md](doc/RGBW-Testprotokoll.md) | version history, driver findings (B1–B30), all test rounds with logs, hardware test after the review (section 9) |
| [doc/RGBW-Befunde-Ausgangscode.md](doc/RGBW-Befunde-Ausgangscode.md) | findings in the original code and the library, for the maintainer |
| [doc/Applikationsbeschreibung-Dali.md](doc/Applikationsbeschreibung-Dali.md) | application description of the gateway, with new RGBW section |

## 12. Terms and abbreviations

**DALI and drivers**

| Term | Meaning |
|---|---|
| EVG, driver | Electronic control gear on the DALI bus; here the LED driver. *Einzel-EVG* (single EVG) = one driver with its own short address. |
| Short address A0–A63 | Individual address of a driver on the DALI bus (A0 = short address 0). |
| Group G0–G15 | DALI group; a command to the group is executed by all drivers of the group at the same time. |
| Broadcast | Command to all drivers on the DALI bus. |
| DT8 | DALI device type 8: drivers with color control (color temperature, RGB, RGBW etc.). |
| DA4-M | The RGBW driver tested (four channels, RGBW mode). |
| Level | DALI brightness value 0–254 (logarithmic); 0 = off, 254 = 100 %. |
| DAPC | *Direct Arc Power Control*: the direct command "level N". |
| Fade, fade time | Smooth transition to a new level or color; the duration is set in the driver. The DA4-M runs only **one** fade at a time, a new command aborts a running one. |
| Temporary color | Color values the driver only stores at first (DT8 commands 235 for R/G/B and 236 for W) and applies with `ACTIVATE` or the next level command. |
| `ACTIVATE` | DT8 command: applies the temporary color without changing the level. |
| Automatic activation | DT8 setting in the driver: the next level command also applies the temporary color, color and brightness change in **one** fade. Required for RGBW in this gateway (`aastat`, `aaon`). |
| MASK | Value 255 = "no value / unchanged". |
| Power On Level, Failure On Level | Level the driver takes after its supply is switched on or when the DALI bus fails; "Inaktiv" (inactive) = MASK = last state. |

**Gateway and RGBW extension**

| Term | Meaning |
|---|---|
| Original code | State of `OpenKNX/OFM-Dali`, branch `v1dev`, commit `493201d`, on which this state is based (the first PR state was based on `a120578`). |
| DPT 251.600 | KNX datapoint type "RGBW": four values (R, G, B, W) with one validity bit each, 6 bytes. |
| Validity bits | Say which of the four color values in the telegram apply (byte 5, section 1). |
| Collection window | Time (default 80 ms, `aawin`) the gateway waits after a color or brightness telegram for the second one, to send both as **one** command. |
| Helligkeit bei RGBW (brightness with RGBW) | Parameter: *via object "Dimmen absolut"* (color = mix only) or *from the RGBW value* (largest channel = brightness, called "slider mode" in the test log). |
| Stored state | On/off, level and color the gateway keeps per channel and group; basis for the status objects, for switching on with the stored color and for a group color to a lit group. |
| HCL, auto/manual | Human Centric Lighting: brightness (and color temperature) following a daily curve. *Auto* = the curve adjusts, *Manu* (manual) = overridden by hand. |
| Switch-on value day/night | Level at switch-on, depending on the *Tag/Nacht* (day/night) object; 0 = last dim value. |
| `v6` … `v15b` | Development states up to the first PR state (test log, section 1). |
| `rgbw-v2` | State after the review, rebuilt on `v1dev` `493201d` (test log, section 9). |

**Abbreviations in the documents** (documents in German)

| Abbreviation | Meaning | Where |
|---|---|---|
| B1–B30 | findings about the DA4-M driver | [test log](doc/RGBW-Testprotokoll.md), section 2 |
| C1–C5 | possible code changes after the first test round (decided 20 Nov) | test log, section 4 |
| G1–G35 | findings in the original code and in the DALI library | [findings](doc/RGBW-Befunde-Ausgangscode.md) |
| F1–F4 | proposals for the original code | findings, section 6 |
| S1–S4 | lock errors in the original code (part of G4) | findings, G4 (fixed in `v1dev`; description in the first version, fork state `838280e`) |
| Plan Punkt 1–12 (plan item) | rework after the first test round (`v14`) | test log, section 4 |
| Phase 0–8 (e.g. 3.9) | steps of the `v13` test sequence | test log, section 4 |
| Testfall 1–14 (test case) | basic test since `v6` | test log, section 5 |
| E, GR, BC, SP, AU, R | tests single EVG, groups, broadcast, lock, driver failure, restart | test log, section 4 |
| RP1–RP10, ES1–ES7 | hardware test after the review, RP2040 and ESP32 gateway | section 8.2, test log section 9 |
| N, H | tests day/night and HCL (from `v15`) | test log, section 4 |
| KR, KT, T | corrections B27/B28 (21 Nov), short test of the PR state (23 Nov), final test without diagnostics T1/T2 (21 Nov) | test log, section 4 |
| SL, SH, HC | older tests: slider mode direct or via Home Assistant, HCL (`v11`/`v12`) | test log, section 3 |
