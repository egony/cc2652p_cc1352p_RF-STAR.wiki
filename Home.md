UNDER CONSTRUCTION!!!

![Стик v4](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/cc2652p_RF-STAR_rev.1.0.jpg)
![Стик v4](https://github.com/egony/cc2652p_cc1352p_RF-STAR/blob/main/images/Pi_Shield_2652_RF-STAR_rev1.0.jpg)

# ZigBee стик v4 (модули RF-STAR)

### Платы для стика v4 на базе модулей RF-STAR (чипы cc2652p/cc1352p)
_____
Все семейство координаторов на базе чипов cc1352p/cc2652p получило общее название **ZigBee стик v4**, т.к. является наследниками [стика v3](https://github.com/egony/MODKAM-STICK-V3).

Модули RF-STAR c чипами cc2652p/cc1352p несколько дороже [модулей Ebyte](https://github.com/egony/cc2652p_E72-2G4M20S1E/wiki), но при этом у них есть варианты с IPX разъемом и выходом на внешнюю антенну на плате. Рекомендую использовать модули RF-BM-2652P2 с распаянным разъемом IPX - с таким модулем меньше всего мороки. Купить модули можно, например, [в этом магазине](https://aliexpress.ru/item/1005001585991549.html). 

Модули совместимы с прошивками для Launchpad от [Koenkk](https://github.com/Koenkk/Z-Stack-firmware/tree/master/coordinator/Z-Stack_3.x.0/bin). Следует использовать прошивку CC1352P2_CC2652P_launchpad_*.zip.

Устройства прошиваются через jtag [аналогично чипу cc2538](https://modkam.ru/?p=1188), но следует выбрать чип CC1352P1F. После первой прошивки через jtag возможно прошивать без использования программатора через backdoor bootloader. Памятка по прошивке [в этом архиве](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/files/Flashing_v4.zip).

Ниже представлены устройства (ZigBee координаторы) на базе этих модулей. 

Размеры и тип компонентов те же, что и в стике v3:
- C1,2 - b-case.
- C3,4 - 0805 
- R1-3 - 0805
- LED1 - green, LED2 - red.
- Buttons 3*4mm.
- Толщина PCB - 1.6mm.





## Плата для пайки SMA прямо на модуль.

Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание SMA разьема непосредственно к ним. Можно не распаивать SMA и использовать встроенную антенну, но в этом случае лучше обрезать плату по линии отделяющей SMA часть.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5.jpg)
![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.5_sch.png)
![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/E72_Antenna_Cut.jpg)

Дорожки, отмеченные красным, нужно удалить и зачистить места для пайки антенного разъема.

Возможно использование как USB-A, так и Micro-USB.

В устройстве использован USB-UART чип CH340C (именно "C" в конце!). Из-за этого в конфиге zigbee2mqtt порт будет НЕ ttyAMA0! 

Будет примерно так:

    serial:
      port: /dev/ttyUSB0 # <--- уточнить, какой порт в системе появился при включении стика

    advanced:
      baudrate: 115200
      rtscts: false


[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/cc2652_E72_coordinator_rev1.5_sma.zip) этой платы.

Файлы для печати корпуса под эту версию стика разработки [ArtBrayko](https://t.me/ArtBrayko) можно [скачать здесь](https://www.thingiverse.com/thing:4695634).

## Плата в форм-факторе [стика v3](https://github.com/egony/MODKAM-STICK-V3/wiki).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E.jpg)

Контуры платы, типоразмеры элементов и посадочные места разьемов аналогичны [стику v3](https://github.com/egony/MODKAM-STICK-V3/wiki) (т.е. корпус от v3 подходит).

Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание к ним кабеля для соединения с SMA разьемом. Но, конечно, можно не распаивать SMA и использовать встроенную антенну.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_sch.png)

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_rev1.0.zip) этой платы.

## Шилд для одноплатников.

Шилд для одноплатников типа Raspberry Pi, Orange Pi и совместимых по разьему GPIO. Устанавливается на край гребенки GPIO (для Raspbery Pi 2..4 это пины 1-10).

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_PiShield_rev.1.1.jpg)

Обратите внимание на соединение антенного контакта модуля с платой - нужно точно совместить контакт с отверстием в плате и пропаять. Дорожки антенны на модуле следует перерезать.

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_PiShield_sch.png)

Следует помнить, что использование USB3 на одноплатнике может негативно влиять на работоспособность шилда (впрочем, это справедливо и для USB стиков).

Для получения базовой информации по конфигурированию одноплатников смотрите [памятку](https://github.com/egony/MODKAM-STICK-V3/blob/master/files/readme_pi_shield.txt).

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_Pi_Shield_rev1.1.zip) этой платы.

***

## Плата для фабричного корпуса.

Плата для корпуса [VG-S48](https://aliexpress.ru/item/33004560005.html)/[AK-N-12](https://aliexpress.ru/item/32764195967.html)

![](https://github.com/egony/cc2652p_E72-2G4M20S1E/blob/master/images/cc2652p_E72-2G4M20S1E_rev.1.7.jpg)

Схема полностью аналогична первой плате. Для работы со внешней антенной предполагается перерезание дорожек встроенной антенны и подпаивание SMA разъема непосредственно к ним. Использовать встроенную антенну не предполагается. Корпус в районе антенного разъема придется слегка подпилить. 

Корпус предназначен для использования с USB-A, но плата поддерживает и Micro-USB.

Светодиоды распаиваются с двух сторон платы.

[Герберы](https://github.com/egony/cc2652p_E72-2G4M20S1E/raw/master/files/Gerber_cc2652_E72-2G4M20S1E_rev1.7.zip) этой платы.


