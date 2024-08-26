Плата [Huidu HD-WF2](https://www.hdwell.com/Product/index46.html) для HUB75 панелей на основе чипа **ESP32-S3**

![Huidu HD-WF2](https://github.com/user-attachments/assets/9598e253-491d-4c3e-ac11-dd3706ad1d80)

Дополнительно обсуждение, распиновка и пр. можно найти в теме либы [ESP32-HUB75-MatrixPanel-DMA](https://github.com/mrcodetastic/ESP32-HUB75-MatrixPanel-DMA/discussions/667).

## Распиновка

```
#define WF2_X1_R1_PIN 2
#define WF2_X1_R2_PIN 3
#define WF2_X1_G1_PIN 6
#define WF2_X1_G2_PIN 7
#define WF2_X1_B1_PIN 10
#define WF2_X1_B2_PIN 11
#define WF2_X1_E_PIN 21

#define WF2_X2_R1_PIN 4
#define WF2_X2_R2_PIN 5
#define WF2_X2_G1_PIN 8
#define WF2_X2_G2_PIN 9
#define WF2_X2_B1_PIN 12
#define WF2_X2_B2_PIN 13
#define WF2_X2_E_PIN -1        // Currently unknown, so X2 port will not work (yet) with 1/32 scan panels

#define WF2_A_PIN 39
#define WF2_B_PIN 38
#define WF2_C_PIN 37
#define WF2_D_PIN 36
#define WF2_OE_PIN 35
#define WF2_CLK_PIN 34
#define WF2_LAT_PIN 33

#define WF2_BUTTON_TEST     17  // Test key button on PCB, 1=normal, 0=pressed
#define WF2_LED_RUN_PIN     40  // Status LED on PCB
#define WF2_BM8563_I2C_SDA  41  // RTC BM8563 I2C port
#define WF2_BM8563_I2C_SCL  42
#define WF2_USB_DM_PIN 19
#define WF2_USB_DP_PIN 20
```

Четыре открытые пятки на плате под батарейкой возле кварца это `gnd`, `Vcc`, `gpio46`, `gpio45` 


## Прошивка
Прошить плату довольно просто через `USB-A to type-c` кабель, обычно такой используется для зарядки телефонов.
_Type-c_ порт подключается к компу/ноутбуку/USB хабу, _USB-A_ порт подключается к плате. В режим прошивки плата загоняется путём замыкания двух дырок на плате под чипом esp перед подачей питания. Либо можно просто поймать удачный момент воткнув в плату кабель и тут же запустив команду прошивки. Плата включает режим usb на 1 секунду, потом usb пропадает, придется изловчиться что бы поймать этот момент.

## Конфигурация
готовые конфиги для платы можно взять в проекте в папке [/profiles/hu-wf2](https://github.com/vortigont/FireLamp_JeeUI/tree/master/profiles/hu-wf2). Подложите файлы либо в каталог `/data/` перед прошивкой файловой системы либо залейте через FTP после прошивки платы и подключения к WiFi сети.
Образы прошивки доступные через [веб-прошивальщик](https://vortigont.github.io/ESPWebFlasher/FireLamp/) уже содержат преднастроеный профиль для панели 64x32.


## Дополнительно

Профиль платы для PlatformIO - [huidu_hd.json](https://github.com/vortigont/FireLamp_JeeUI/blob/master/boards/huidu_hd.json)

[ESP32-S3 Datasheet](https://www.espressif.com/sites/default/files/documentation/esp32-s3_datasheet_en.pdf)

[ESP32-S3: Strapping pins undocumented pull-up resistors](https://github.com/espressif/esp-idf/issues/9731)

