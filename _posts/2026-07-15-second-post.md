---
title: First Project - Seeed Studio Xiao Macropad
date: 2026-12-30 00:00:00 -400
categories: [Project]
tags: [project, SAMD, RP2040, baremetal]
---

# Seeed Studio Xiao Macropad V1

This project was inspired by a video I saw online where a designer used a Seeed Studio Xiao module to create a macropad. I had a bunch of extra key switches laying around due to recently swapping out the switches in my keyboard, so I thought it would be a fun little project to make a simple macropad.

## V1 Hardware

I designed the PCB in KiCad 10 and chose to go with a SAMD21 Xiao module. I could have gone with another microcontroller, but I haven't used the SAMD series MCU's in a while, so I thought it would be a good oppurtunity to use them again.

The design is fairly simple, containing 11 key switches, and a USB powered SMD Xiao module. The keys are arranged in a simple matrix like you would see in a membrane keypad or a fullsize keyboard. This allowed me the ability to scan rows and columns of switches rather than individual switches, reducing the overall GPIO pins required for the design. The routing and layout were simple enough to be contained on a two layer board.

I manufactured the design at JLCPCB and ordered the Xiao modules on Digikey. An image of the final design can be seen in the image below.

![Macro pad V1 layout](/assets/img/2026-12-30_images/macro_pad_v1_layout.png)

I plan on making a few different variants of the software to allow for customizable macropads for different users. For example, I would have some macros for vscode shortcuts, while some of my coworkers could have different macros for their own specialized design software.

I may make some more iterations of this design with different configurations depending on how it feels to use. Maybe a two column design for tighter workspaces, or a design with a control dial.

## V1 Firmware

I made the unfortunate discovery after the fact that the SAMD21 is not supported by the QMK open source project, which makes the project a little less fun. My plan for the firmware was to use QMK to allow for it to be configurable after initial programming, allowing users to reconfigure it to their needs.

Since QMK did not have support for the SAMD21, I made a simple arduino HID device that uses `<keyboard.h>` to mimic keyboard inputs. To solve this issue, future iterations of the board will have a supported microcontroller onboard.

## V1 Final Results

After ordering the boards, assembling a sample, writing the firmware, and flashing the application to it ..... it mostly didn't work! Before I explain why, enjoy the (non)beauty shot below of the assembled board (the black PCB looks sick).

![Macro pad V1 IRL board](/assets/img/2026-12-30_images/macro_pad_v1_irl.jpg)

The good news is that the bottom row worked! The bad news is the rest of the buttons didn't. That was due to an unfortunate case of misunderstanding how the Seeed Xiao pins work. Apparently some of the pins labelled D# are actually not usable as regular GPIO and are connected directly to VCC or GND. Besides that silly mistake, I also forgot to connect a net.

The good news is that the bottom row worked, allowing me to register the the macropad as a simple HID device using the Arduino keyboard library and proving the functionality of the setup.

## Seeed Studio Xiao Macropad V2

To amend the issues with the first version of this board, I made a few hardware changes, and looked into setting up a QMK firmware profile for the macropad.

Thankfully, the hardware changes were minor, just connecting the disconnected net, and shuffling some of the signals to different GPIO pins on the Xiao module. I also opted for the RP2040 module this time, since it is footprint compatible with the SAMD21 and has QMK support. The new layout is shown below.

![Macro pad V2 layout](/assets/img/2026-12-30_images/macro_pad_v2_layout.png)

This time, after ordering the boards and assembling a sample ..... It worked!!! Below is the final assembled V2 board.

![Macro pad V2 IRL board](/assets/img/2026-12-30_images/macro_pad_v2_irl.jpg)

## Enclosures

A couple of my close friends are mechanical engineers, so I requested a simple enclosure design for 3D printing. My friend [Eric Yu](https://www.linkedin.com/in/ericyuqy/) made a very elegant design for the enclosure and even iterated on it for a revision 2! Both versions are shown below. My friend [Mateas Schneider](https://www.linkedin.com/in/mateas-schneider/) 3D printed the enclosures and did some mechanical design review. I used M2 socket head cap screws and heated inserts for both version of the enclosure.

| Version 1 Enclosure | Version 2 Enclosure |
| :---: | :---: |
| ![Macro pad V2 IRL board + V1 enclosure](/assets/img/2026-12-30_images/macro_pad_v2_enclosure_v1_irl_front_view.jpg) | ![Macro pad V2 IRL board + V2 enclosure](/assets/img/2026-12-30_images/macro_pad_v2_enclosure_v2_irl_front_view.jpg) |
| ![Macro pad V2 IRL board + V1 enclosure](/assets/img/2026-12-30_images/macro_pad_v2_enclosure_v1_irl_iso_view.jpg) | ![Macro pad V2 IRL board + V2 enclosure](/assets/img/2026-12-30_images/macro_pad_v2_enclosure_v2_irl_iso_view.jpg) |

One of the critical problems the enclosures solve is switch alignment. When soldering the switches with no alignment plate (as shown in the images with no enclosure above), they can come out misaligned since the holes for the switches allow for a bit of wiggle room. Both revisions of the enclosure add a mounting/alignment plate that aligns all the switches perfectly in an orthogonal grid, for easy and elegant assembly every time!

## QMK Setup and Via Usage

Once the boards are flashed using the RP2040 drag-and-drop method, they should be ready to register as QMK devices, making them customizable via a [web interface](https://www.usevia.app/).

Simply plug in the macropad to your computer, enable the design tab in the browser configurator, and side load the custom macropad json description file. This is required since I have not actually released the device as a product, so it is not automatically detected via a unique product ID or manufacturer ID in the QMK software.

If everything works properly, the device should be recognized properly and the key functionality should be customizable like any other via-capable keyboard.

## Final Remarks

This project was fairly straightforward, but it was a great exercise for using KiCad 10 and troubleshooting. I had a lot of fun making something that I actually use on a daily basis.

For reference, I added a lock key, some multimedia controls (volume controls, media playback controls) as well as some VSCode shortcuts to my personal daily driver keypad.

I might look into making the QMK setup publicly available so Via can recognize the macropad without needing the sideloaded config file.

That's all for this project! Thanks for reading my blog! I have another project on the way, so stay tuned for future posts!