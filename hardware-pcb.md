---
title: Buy the eSpa Mini v2.2 - Pre-Assembled Spa Automation Board
description: Buy a pre-assembled eSpa Mini v2.2 board for compatible spa pools. ESP32-C6 controller with 2.4GHz WiFi and local MQTT integration for Home Assistant and OpenHAB. Ships worldwide.
head:
  - - meta
    - property: og:title
      content: Buy the eSpa Mini v2.2 - Pre-Assembled Spa Automation Board
  - - meta
    - property: og:description
      content: Buy a pre-assembled eSpa Mini v2.2 board for compatible spa pools. ESP32-C6 controller with 2.4GHz WiFi and local MQTT integration for Home Assistant and OpenHAB. Ships worldwide.
---

# Buying a Pre-Built PCB

If building your own hardware is not your thing, you can [purchase a pre-built eSpa PCB online](https://store.jonathangiles.net/product/espa-mini/). This PCB is designed to be a drop-in solution for people wanting to add their spa pool to their home automation systems, and comes with all the required components already soldered in place. It is professionally manufactured and assembled, and every board is flashed and checked before it ships. Earlier versions of the eSpa have been used by many people in the eSpa community.

::: warning
These pre-built eSpa PCBs are built by hobby PCB designers for fun. They are not affiliated with any spa pool manufacturers, and there is no warranty or guarantee that they will work on your spa pool. Please refer to the [compatibility](/compatibility) page to see if your spa pool is compatible with the eSpa project.

Also, note that these PCBs are not certified by any regulatory body, and you are using them at your own risk. If you require a certified, warrantied solution, please consult your spa pool manufacturer about their supported options.

Finally, note that these PCBs are not intended to be a money-making enterprise – they are sold at cost to cover the expenses of manufacturing and shipping. The goal is to get the eSpa into more hands, so that more people can integrate their spa pool into their home automation systems.
**Never connect the eSpa to your spa pool and a computer at the same time.** Always unplug the spa cable before connecting USB-C to a computer. The RJ-45 port is only for connecting to a compatible spa pool controller – never plug it into an Ethernet network, router, or PoE port.
:::

[![eSpa Mini v2](/images/espa-mini-v2-composite.jpg)](https://store.jonathangiles.net/product/espa-mini/)

::: tip
You can buy the eSpa Mini from the [online store](https://store.jonathangiles.net/product/espa-mini/). It ships worldwide.
:::

The [eSpa Mini v2.2](https://store.jonathangiles.net/product/espa-mini/) runs the eSpa [firmware](/firmware) and connects to [certain spa pools](/compatibility). The eSpa allows for you to control and monitor the operation of your spa pool, and integrate it into home automation software such as Home Assistant and OpenHAB by making use of the MQTT broker support in the firmware.

Note: There is no cloud service offered with eSpa or the firmware that it runs – everything is local to your home network, and you are required to set up integration with the device by integrating it with an MQTT broker running on your network.

## Features

Meet the **eSpa Mini v2.2** 🎉 – a compact, pre-assembled board that brings your [compatible spa pool](/compatibility) into your smart home. Plug it in, connect it to your 2.4GHz WiFi and MQTT broker, and control your spa from Home Assistant, OpenHAB, or anything that speaks MQTT. See [Getting Started](/getting-started) for setup.

**What's included:** one assembled eSpa Mini board, pre-flashed with the eSpa firmware. A 3D printed enclosure and an RJ-45 cable are available as optional extras when ordering.

### 📶 Smart and connected

* 🧠 **ESP32-C6 module** with 8MB of flash and an on-board antenna.
* 📡 **Modern wireless hardware** – 2.4GHz WiFi 6, Bluetooth LE 5, and an 802.15.4 radio for Thread / Zigbee. The current eSpa firmware uses WiFi only.
* 🔌 **One cable, zero fuss** – plugs straight into your spa pool controller with a standard RJ-45 cable.

### ⚡ Powered by your spa

* 🚫🔋 **No power supply needed** – the eSpa draws its power from the spa controller over the same RJ-45 cable.
* ❄️ **Efficient power conversion** – a switch-mode regulator turns the spa's 12V into a clean 3.3V.
* 💻 **Bench friendly** – power it from USB-C to flash and test it on your desk, no spa required. (Never connect it to your spa and your computer at the same time.)

### 🛡️ On-board electrical protection

* 🔥 **Resettable fuse** on the 12V input, to help limit current if the board develops a fault.
* ⚡ **Surge protection** (TVS diode) on the 12V input, to help suppress voltage spikes.
* 🧲 **Static (ESD) protection and series resistors on the spa data lines.**
* 🔒 **Static (ESD) protection on the USB-C data lines.**
* 💪 **Robust power supply** – a 25V-rated input capacitor and generously sized output capacitors.

These measures reduce risk, but cannot guarantee protection against damage to the eSpa, your spa controller, or other connected equipment.

### 🛠️ Easy to use and hack on

* 🔁 **USB-C** for flashing firmware and viewing logs – no special programmer needed.
* 🌈 **RGB status LED** for the firmware to use, plus a red power LED.
* 🔘 **Reset and Boot buttons** – Boot recovers a board that won't flash, and the firmware can also use it as a user button once running.
* 📌 **Two 7-pin headers (14 pins total)** exposing GPIO 1, 2, 3, 6, 7, 11, 15, 22, and 23, plus 3.3V, EN, GND, RX, and TX, for adding your own sensors and gadgets.
* 📦 **Compact 32 x 51mm board** with a single M2 mounting hole, designed to fit the [3D printable enclosure](/hardware-enclosure).

### ✅ Professionally assembled and pre-flashed

* 🏭 **Professionally manufactured** and machine-assembled from standard, widely available components.
* 🚀 **Ready to go** – every board is flashed with the eSpa firmware and checked for power-on and WiFi before it ships.

## Enclosure

A 3D printable enclosure is available for the eSpa Mini. See the [enclosure page](/hardware-enclosure) for photos, printing recommendations, and download links for STL files.

## Important disclaimers

* This is a custom PCB built and designed by hobby PCB / firmware developers, for people who like to tinker with home automation. It is developed and supplied by people who are in no way affiliated with any of the suppliers of spa pools or spa pool control systems, and all names (such as Spanet) are owned by their respective owners. These suppliers have their own wifi solutions that you might want to consider, if you want to have a proper certified solution.
* All efforts have been made to keep the eSpa as cost-effective as possible. The eSpa is not intended to be a money-making enterprise – the goal is to get the eSpa into more hands, so that more people can integrate their spa pool into their home automation systems.
* The eSpa is supplied as-is. Whilst it has been [tested on various spa pools](/compatibility), there is no guarantee that it will work on your spa pool. Further, there is no warranty that the eSpa will not do damage to your spa pool. You are using this at your own risk!
* There is no guarantee that the companies producing the spa pool controllers will not change their design in the future, rendering these PCBs obsolete on new versions of the controller. We have no insight into when, or if, this will ever happen.

<Reviews />
