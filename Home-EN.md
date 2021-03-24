# ZigBee stick v4 (RF-STAR modules)

### Boards for stick v4 based on RF-STAR modules (cc2652p / cc1352p chips)
_____
The entire family of coordinators based on cc1352p / cc2652p chips was given the general name ** ZigBee stick v4 **, because is the heirs of [stick v3] (https://github.com/egony/MODKAM-STICK-V3).

RF-STAR modules with cc2652p / cc1352p chips are somewhat more expensive than [Ebyte modules] (https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki), but they have options with an IPX connector and an external antenna output on the board ... I recommend using modules like RF-BM-2652P2 with a soldered IPX connector - there is the least trouble with such modules. You can buy modules, for example, [in this store] (https://aliexpress.ru/item/1005001585991549.html).

Modules are compatible with Launchpad firmware from [Koenkk] (https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_3.x.0/bin). Use the firmware named CC1352P2_CC2652P_launchpad _ *. Zip.

I made [coordinator firmware] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/tree/main/firmware/coordinator) based on patches from [Koenkk] (https://github.com/Koenkk/Z-Stack -firmware / blob / master / coordinator / Z-Stack_3.x.0 / firmware.patch). The features of the firmware can be found in the description.

Devices are flashed via jtag [similar to the cc2538 chip] (https://modkam.ru/?p=1188), but the CC1352P1F chip should be selected. After the first flashing via jtag, it is possible to flash without using a programmer via the backdoor bootloader. Firmware cheat sheet [in this archive] (https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Flashing_v4.zip).

Below are the devices (ZigBee coordinators) based on these modules.

Dimensions and type of components:
- C1,2 - b-case.
- C3.4 - 0805
- R1-3 - 0805
- LED1 - green, LED2 - red. (0805) !!! Attention! Solder the green LED in place R, red - in place G
- Buttons 3 * 4mm.
- PCB thickness - 1.6mm.

## Board for the factory case.

Board for housing [VG-S48] (https://aliexpress.com/item/33004560005.html) / [AK-N-12] (https://aliexpress.ru/item/32764195967.html)

! [] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0.jpg)
! [] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0_sch.png)

Auto BSL elements are used to automatically activate the bootloader when flashing. You don't have to install them, but then you have to press buttons (information [in the memo] (https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Flashing_v4.zip)). Transistors - NPN, for example BC847C in SOT-23 package (marking 1G).

Both USB-A and Micro-USB can be used.

Attention! The LED markings on the board are reversed! Solder the green LED into place R, red into place G.

The device uses a CH340C USB-UART chip (exactly "C" at the end!). Because of this, the port in the zigbee2mqtt config will NOT be ttyAMA0!

It will be something like this:

    serial:
      port: / dev / ttyUSB0 # <--- specify which port appeared in the system when the stick was turned on

    advanced:
      baudrate: 115200
      rtscts: false


[Gerberas] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/raw/main/files/cc2652_RF-STAR_coordinator_rev1.0.zip) of this board.

## Shield for single board.

Shield for single board Raspberry Pi, Orange Pi and GPIO compatible. Installed on the edge of the GPIO comb (for Raspbery Pi 2..4, these are pins 1-10).

! [] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0.jpg)
! [] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0_sch.png)

It should be remembered that the use of USB3 on a single board can negatively affect the performance of the shield (however, this is also true for USB sticks).

For basic information on configuring single board devices, see the [memo] (https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

[Gerberas] (https://github.com/egony/cc2652p_cc1352p_RF-STAR/raw/main/files/Pi_Shield_2652_RF-STAR_rev1.0.zip) of this board.