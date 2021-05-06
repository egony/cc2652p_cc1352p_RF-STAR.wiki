# ZigBee stick v4 (RF-STAR modules)

### PCBs and firmware for boards based on RF-STAR modules (cc2652p/cc1352p chips)
_____
The entire family of coordinators based on cc1352p/cc2652p chips was given the general name **ZigBee stick v4**, because it based on and inherits the [stick v3](https://github.com/egony/MODKAM-STICK-V3).

RF-STAR modules with cc2652p/cc1352p chips are more expensive than [Ebyte modules](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki/Home-EN), but they have options with an IPX connector and an external antenna output on the board. I recommend using modules like RF-BM-2652P2 with a soldered IPX connector - there is the less trouble with those modules. You can buy modules, for example, [in this store](https://aliexpress.ru/item/1005001585991549.html).

Modules are compatible with Launchpad firmware from [Koenkk](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_3.x.0/bin). Use the firmware named CC1352P2_CC2652P_**launchpad**_*.zip. On March 2021, Koen's firmware does not support LEDs.

I made [coordinator firmware](https://github.com/egony/cc2652p_cc1352p_RF-STAR/tree/main/firmware/coordinator) based on patches from [Koenkk](https://github.com/Koenkk/Z-Stack-firmware/blob/master/coordinator/Z-Stack_3.x.0/firmware.patch). It is strongly recommend to read the description of the firmware!

Modules can be flashed via jtag [similar to the cc2538 chip](https://modkam.ru/?p=1188), but **CC1352P1F** chip should be selected. You can also flash [via jtag using Raspberry Pi](https://www.youtube.com/watch?v=0XOozGlbU7U), but this method does not always work.

After the first flashing via jtag, it is possible to flash without programmer, using the BSL - backdoor serial loader built into the chip. USB dongles are flashed via USB, shields (Pi hats) - directly on the single board computers. Flashing instructions - [on this page](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki/Flashing).

Some modules come with BSL activated. They can be flashed first time without a programmer. But impossible to predict if BSL activated in a particular module. 

Below are the devices (ZigBee coordinators) based on these modules.

Dimensions and type of components:
- C1,2 - tantalum, b-case или a-case.
- C3.4 - 0805
- R1-3 - 0805
- LED1 - green, LED2 - red. (1206) !!! Attention! Solder the green LED in place of R, red - in place of G
- Buttons 3*4mm.
- PCB thickness - 1.6mm.

## Zigbee USB dongle.

Board for housing [VG-S48](https://aliexpress.com/item/33004560005.html)/[AK-N-12](https://aliexpress.ru/item/32764195967.html)

![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0.jpg)
![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0_sch.png)

Auto BSL parts are used to automatically activate the bootloader when flashing. You don't have to install them, but then you have to install and press buttons for flashing (information [in the memo](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Flashing_v4.zip)). Transistors - NPN, for example BC847C in SOT-23 package (marking 1G).

Both USB-A and Micro-USB can be used.

Attention! The LED markings on the board are reversed! Solder the green LED into place of R, red into place of G.

The device uses a CH340C USB-UART chip (exactly "C" at the end!). Because of this, the port in the zigbee2mqtt config will NOT be ttyAMA0 or ttyACM0!

It will be something like this:

    serial:
      port: /dev/ttyUSB0 # <--- specify which port appeared in the system when the stick was plugged in

    advanced:
      baudrate: 115200
      rtscts: false


[Gerber files](https://github.com/egony/cc2652p_cc1352p_RF-STAR/raw/main/files/cc2652_RF-STAR_coordinator_rev1.0.zip) of this board.

## Shield for single board computers.

Shield for single board computers like Raspberry Pi, Orange Pi and and others GPIO compatible. Installed on the edge of the GPIO pins (for Raspbery Pi 2..4, these are pins 1-10).

![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0.jpg)
![](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0_sch.png)

You should know that the use of USB3 can negatively affect the performance of the shield (however, this is also true for USB sticks).

It is strongly recommend to read the notes for basic information to [configuring single board devices](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

[Gerber files](https://github.com/egony/cc2652p_cc1352p_RF-STAR/raw/main/files/Pi_Shield_2652_RF-STAR_rev1.0.zip) of this board.

## How to buy

If you are interested in these devices and their newer versions - contact me in [Telegram](http://t.me/Egony). 