# Upsy Desky

Just like <https://github.com/tjhorner/upsy-desky>, but with a `DOIT esp32 DevKit v1`, an added temperature sensor and some not-so-beautiful wiring ;-).

* [Upsy Desky](#upsy-desky)
  * [Iterations](#iterations)
  * [Changes to upstream](#changes-to-upstream)
  * [How To...](#how-to)
    * [Set up a development environment?](#set-up-a-development-environment)
    * [Connect to upsy-desky the very first time?](#connect-to-upsy-desky-the-very-first-time)
    * [Change initial settings?](#change-initial-settings)
    * [Perform an upgrade? (e.g., after incorporating upstream changes)](#perform-an-upgrade-eg-after-incorporating-upstream-changes)
  * [Upstream](#upstream)
  * [Wiring](#wiring)
  * [Additional Documentation](#additional-documentation)
  * [Licenses](#licenses)
  * [References](#references)

## Iterations

1. Initially I forked <https://github.com/tjhorner/jarvis-desk> to <https://github.com/shadow1runner/jarvis-desk>; I wired everything as stipulated there, but was not really successful (most likely I had some wires wrong or did some wrong code modifications); anyway, doing more research let to...
2. ... <https://github.com/shadow1runner/FullyJarvis> which in comparison to the former uses one logic shifter less since only the UART connectivity is required; this did work fine, except for the fact that - no matter what I tried changing in code - the screen of the handset never turned off again, and it was the mere fact of not understanding the why which led to
3. ... the current iteration which is, again based on 1. (and what you are reading currently); doing it the second time was way smoother, already having gained more experience didn't hurt either ;-)


## Changes to upstream

This fork has rather small adjustments from the great upstream repo <https://github.com/tjhorner/upsy-desky> (also: cf. commit history):

* I had a `DOIT esp32 DevKit v1` at hand, which also features an `ESP32-WROOM-32` (just as upstream does), but:
  * it has voltage regulators from 5V to 3.3 V already built-in
  * can be powered from 5V (provided by the desk) via its `VIN` pin [1]
* thus, there was no need of having:
  * the `CP2102N` USB/UART adapter
  * the USB-C receptacle
  * 3V3 voltage regulator
* changed the default units to metric units as per SI standard
* changed the GPIO pins based on the PinOut shown below

![Pinout](docs/doit_esp32_devkit_v1_pinout.png)

In comparison to the upstream pinout:

![ESP32 Wroom](https://www.mischianti.org/wp-content/uploads/2021/02/ESP32-wroom-32-pinout-mischianti-high-resolution.png)

| RJ45 Pin [^0] | Color LAN cable | Schematic Name | *Upstream* ESP32 mapped Pin | *New* DOIT esp32 DevKit v1 GPIO Pin | *My* wire color to esp32 | Note              |
| ------------- | --------------- | -------------- | --------------------------- | ----------------------------------- | ------------------------ | ----------------- |
| 1             | orange/white    | `DESK_1`       | `18`                        | `GPIO32`                            | blue                     | `button_m_pin`    |
| 2             | orange          | `DESK_2`       | `17`                        | `GPIO16` (`RX2`)                    | white                    | UART RX[^1], 5V   |
| 3             | green/white     | GND            | N/A (GND)                   | N/A (GND)                           |                          |                   |
| 4             | blue            | `DESK_4`       | `16`                        | `GPIO17` (`TX2`)                    | gray                     | UART TX[^1], 5V   |
| 5             | blue/white      | +5V            | N/A (+5V)                   | N/A (+5V)                           |                          |                   |
| 6             | green           | `DESK_6`       | `19`                        | `GPIO33`                            | green                    | `button_bit4_pin` |
| 7             | brown/white     | `DESK_7`       | `21`                        | `GPIO25`                            | yellow                   | `button_bit1_pin` |
| 8             | brown           | `DESK_8`       | `22`                        | `GPIO26`                            | purple                   | `button_bit2_pin` |

[^0]
![Numbering schema](https://www.cisco.com/c/dam/en/us/support/docs/wan/t1-e1-t3-e3/5708-RJ45.gif)

[^1]
Note: The UART mappings are exchanged in comparison to upstream:

* the original did the swapping during the final mapping to the IC
* this one does it as part of the logic level shifters
* upstream:
  * uart.tx_pin: `16`
  * standing_desk_uart_rx_pin: `17`
* local:
  * standing_desk_uart_tx_pin: `GPIO17`
  * standing_desk_uart_rx_pin: `GPIO16`

Thus:

* `GPIO17` (UART2TX) is mapped to the `DESK_4` (RX) port (upstream: `16` -> `DESK_4`)
* `GPIO16` (UART2RX) is mapped to the `DESK_2` (TX) port (upstream: `17` -> `DESK_2`)

## How To...

Any standing desk that uses RJ45 to connect to the keypad is likely compatible, but the control boxes listed [here](https://upsy-desky.tjhorner.dev/docs/reference/compatibility/) are verified to be compatible.

### Set up a development environment?

* As usual: DON'T try getting it running on Windows, just get a Linux somewhere (e.g., a Raspberry) and you are good to go via running [setup.sh](tools/setup.sh)
* useful commands, after `cd firmware`:
  * our desk's config, `fully-jarvis.yaml`, with its secrets, lives in [shadow1runner/infrastructure.wolf.tirol](https://github.com/shadow1runner/infrastructure.wolf.tirol) (`esphome/`, `docs/ESPHome.md`); it pulls `firmware/stock.yaml` from here as a package, pinned to a commit of `master`, so changes here reach the desk once that pin moves (Renovate). Build and flash it from there; press the board's `BOOT` button briefly when a USB upload starts
  * `esphome run debug.yaml` in case you need more information
  * `esphome logs debug.yaml` for connecting to `LOGGER` (UART0)

### Connect to upsy-desky the very first time?

* `fully-jarvis` is configured to auto-reconnect to known WiFi networks; in case this fails, it goes into AP mode and spawns a network named `fully-jarvis`
* connect to said WiFi, using the fallback hotspot password (`wifi_ap_password` in infrastructure.wolf.tirol's `esphome/secrets.yaml`)
* once there, it asks you to join a "real" WiFi, simply select one from the list and enter the password
* `fully-jarvis` will reboot and (try to) connect to known WiFi networks

### Change initial settings?

* after connecting to a known WiFi network (cf. [Connect to upsy-desky the very first time?](#connect-to-upsy-desky-the-very-first-time)), you should be able to connect via <http://fully-jarvis.local/>
* otherwise check your home network for a the IP address of a device named `fully-jarvis`
* there you can change settings (like units etc.)
* make sure to press the `Upsy Desky Restart` button once done such that the settings are persisted in flash and take effect

### Perform an upgrade? (e.g., after incorporating upstream changes)

* Bring in upstream: `git fetch upstream && git merge upstream/master` on `master` (merge, don't rebase: the fork's history has merges of upstream), push to `origin`
* The desk's firmware is built in [shadow1runner/infrastructure.wolf.tirol](https://github.com/shadow1runner/infrastructure.wolf.tirol): `esphome/fully-jarvis.yaml` pins this repository to a commit of `master` (Renovate moves the pin); after the pin has moved, in its `esphome/`:
  * `mise run esphome:update fully-jarvis` builds it and flashes it over the air, after checking that the device at its `use_address` really is `fully-jarvis` (see its `docs/ESPHome.md`)
  * over USB instead: `uv run --locked esphome run fully-jarvis.yaml --device /dev/cu.usbserial-<...>`, pressing the board's `BOOT` button briefly when the upload starts
* Don't flash the release binaries of this repository's CI onto the desk: they are the generic `stock.yaml` / `debug.yaml` images, without this desk's pinout, WiFi and authenticated OTA

## Upstream

* For any further information see upstream <https://github.com/tjhorner/upsy-desky/>

## Wiring

Cf. `pcb` folder

> Note: 44e848bba46ff77500eab2dd5d7e8c4475432bc6 and 44b5dc0cdc3e29ba02147292698e92e65c89b479 tried to mitigate connectivity issues when the board, after boot, just didn't want to connect to Wifi; these did not help though (and have thus been reverted); what brought long-term remedy was connecting the USB board via USB (powered by one of the monitors), then enough stable voltage (?) lead to a clean boot.

## Additional Documentation

You can find everything you need in the [GitHub wiki](https://github.com/tjhorner/upsy-desky/wiki/Getting-Started).

## Licenses

The ESPHome configs are licensed under MIT; everything else (enclosure and PCB design) are CC BY-NC-SA 4.0. The appropriate license files are available in the root of the repo.

## References

[1] PinOut and schematics of DOIT ESP32 Devkit V1: <https://github.com/SmartArduino/SZDOITWiKi/wiki/ESP8266---ESP32>
