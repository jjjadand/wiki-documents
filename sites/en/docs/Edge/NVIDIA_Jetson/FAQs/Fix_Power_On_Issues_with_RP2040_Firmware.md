---
description: Install RP2040 firmware v1.6 to resolve a power-on issue on reComputer Classic J401 and reServer Industrial J401.
title: Fix Power-On Issues with RP2040 Firmware v1.6
tags:
  - Jetson
  - reComputer Classic
  - reServer Industrial
keywords:
  - RP2040
  - MCU firmware
  - UF2
  - power-on
  - J401
image: https://files.seeedstudio.com/wiki/other/Seeed-Studio-summary.png
slug: /jetson_rp2040_power_on_fix
displayed_sidebar: JetsonSidebar
last_update:
  date: 12/30/2026
  author: Dayu
createdAt: '2026-12-29'
updatedAt: '2026-12-29'
url: https://wiki.seeedstudio.com/jetson_rp2040_power_on_fix/
---

import '@site/src/css/jetson-product-wiki-style.css';

# Fix Power-On Issues with RP2040 Firmware v1.6

<div className="jetson-product-page">
  <div className="jetson-product-hardware-gallery jetson-product-hardware-gallery--two">
    <figure>
      <img
        src="https://files.seeedstudio.com/wiki/reComputer/Application/reComputer_J4012.png"
        alt="Front and side views of the black reComputer Classic J4012"
        style={{aspectRatio: '4 / 3', objectFit: 'contain', backgroundColor: '#fff'}}
      />
      <figcaption>
        <a className="jetson-product-button" href="https://www.seeedstudio.com/reComputer-Classic-Optional-Accessories-NVIDIA-Jetson-Orin-Powered-Edge-AI-Box.html" target="_blank" rel="noopener noreferrer">Buy One · reComputer Classic</a>
      </figcaption>
    </figure>
    <figure>
      <img
        src="https://files.seeedstudio.com/wiki/reServer-Industrial/1.png"
        alt="Front and rear views of the silver reServer Industrial J401"
        style={{aspectRatio: '4 / 3', objectFit: 'contain', backgroundColor: '#fff'}}
      />
      <figcaption>
        <a className="jetson-product-button" href="https://www.seeedstudio.com/reServer-Industrial-J401-optional-accessories.html" target="_blank" rel="noopener noreferrer">Buy One · reServer Industrial</a>
      </figcaption>
    </figure>
  </div>
</div>

Use this guide if your **reComputer Classic J401** or **reServer Industrial J401** fails to start normally when powered on. The patch updates the RP2040 microcontroller that manages startup. Both products use the same file. Follow the steps for your device because the jumper positions and cable order differ.

## Download the firmware

[Download `Jetson_RP2040_v1.6.uf2`](https://files.seeedstudio.com/Driver/Jetson_RP2040_v1.6.uf2)

SHA-256 `c64a28cf3f158c577fa73ddc1fabf67190e7922790288d02a1f02aadfe56b951`

## reComputer Classic J401

You need two jumpers, a USB-C data cable, and a computer.

1. **Turn off the reComputer and disconnect DC power. Fit both jumpers on J17.** From the front, locate J17 with the screw on its right. Bridge the two holes in the top row for **GND and BOOT**. Bridge the second and third holes down the left column for **GND and SEL**. The back view shows the same two pairs with the signal names printed next to the holes. Use two jumpers total.

   ![Front of J17 with the horizontal GND and BOOT pair on the top row and the vertical GND and SEL pair on the left](https://files.seeedstudio.com/wiki/Others/recomputer-j401-j17-front.jpg)

   ![Back of J17 showing the GND and BOOT labels beside one pair and the GND and SEL labels beside the other](https://files.seeedstudio.com/wiki/Others/recomputer-j401-j17-back.jpg)

2. **Power on the reComputer, then connect the USB-C data cable.** Connect the port outlined in green to your computer.

   ![reComputer Classic J401 rear panel with the USB-C port outlined in green](https://files.seeedstudio.com/wiki/Others/recomputer-j401-usb-c.jpg)

3. **Open the `RPI-RP2` drive on your computer.** The board LED stays off in update mode. On Windows, the drive letter may differ from the one shown.

   ![RPI-RP2 drive in File Explorer with INDEX.HTM and INFO_UF2.TXT](https://files.seeedstudio.com/wiki/Others/recomputer-j401-rpi-rp2.jpg)

4. **Copy the UF2 file to the root of `RPI-RP2`.** Keep the reComputer powered on and the USB-C cable connected during the transfer. When the write completes, the drive disappears automatically.

5. **Power off and remove both jumpers from J17.** Power on the reComputer again and confirm that it starts normally.

## reServer Industrial J401

You need two jumper caps, a USB data cable, and a computer.

1. **Turn off the reServer and disconnect DC power. Fit both jumper caps.** Use the pin numbers printed above the header. Place one cap across pins **3 and 4** and the other across pins **5 and 6**.

   ![reServer Industrial jumper header with caps bridging pins 3 and 4 and pins 5 and 6](https://files.seeedstudio.com/wiki/Others/reserver-industrial-jumpers.jpg)

2. **With the reServer off, connect the DEBUG port to your computer.** Use the port outlined in red and labeled **DEBUG**. The adjacent **DEVICE** port is for the Jetson module.

   ![reServer Industrial panel with a USB cable plugged into the red-outlined DEBUG port beside DEVICE](https://files.seeedstudio.com/wiki/Others/reserver-industrial-debug-port.jpg)

3. **Power on the reServer and open the `RPI-RP2` drive on your computer.** Leave both jumper caps and the USB cable in place. The board LED normally stays off during this step.

   ![RPI-RP2 drive mounted in Windows File Explorer during the reServer Industrial update](https://files.seeedstudio.com/wiki/Others/reserver-industrial-rpi-rp2.jpg)

4. **Copy the UF2 file to the root of `RPI-RP2` and wait for the transfer to finish.** Keep the reServer powered on and the USB cable connected while the file is being copied.

5. **Power off and remove both jumper caps.** Power on the reServer again and confirm that it starts normally.

## If the update drive does not appear

Power off the device and check both jumper connections. Confirm that you are using a USB data cable and the port shown for your product. Follow the connection and power-on sequence for your product again.

If the update fails or the device still does not start, include the product model, whether `RPI-RP2` appeared, and any file transfer errors when you contact support. [Seeed Technical Support](https://www.seeedstudio.com/contacts)



## Tech Support & Product Discussion

Thank you for choosing our products! We are here to provide you with different support to ensure that your experience with our products is as smooth as possible. We offer several communication channels to cater to different preferences and needs.

<div class="button_tech_support_container">
<a href="https://forum.seeedstudio.com/" class="button_forum"></a>
<a href="https://www.seeedstudio.com/contacts" class="button_email"></a>
</div>

<div class="button_tech_support_container">
<a href="https://discord.gg/eWkprNDMU7" class="button_discord"></a>
<a href="https://github.com/Seeed-Studio/wiki-documents/discussions/69" class="button_discussion"></a>
</div>
