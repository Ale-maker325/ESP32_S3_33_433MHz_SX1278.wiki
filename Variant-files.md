# 📄 Файли варіанта E32_400M33S_S3_ZERO

Три файли для самостійної збірки Meshtastic **2.7.26**. Скопіюйте їх у папку `variants/esp32s3/E32_400M33S_S3_ZERO`. Покрокова інструкція — на сторінці [Meshtastic](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Meshtastic#️-самостійна-збірка).

| Файл | Призначення |
| --- | --- |
| [variant.h](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/variant.h) | виводи плати, тип радіомодуля, дисплей |
| [pins_arduino.h](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/pins_arduino.h) | стандартні виводи Arduino, беруться з `variant.h` |
| [platformio.ini](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/platformio.ini) | налаштування збірки |

Опис контролера `esp32-s3-zero` уже є в Meshtastic, додавати його окремо не потрібно.

## Файл 1: variant.h

```cpp
//*************************************************  RGB NEOPIXEL   ****************************************************/
// Board has RGB LED 21
#define ENABLE_AMBIENTLIGHTING
#define HAS_NEOPIXEL                         // Enable the use of neopixels
#define NEOPIXEL_COUNT 1                     // How many neopixels are connected
#define NEOPIXEL_DATA 21                     // gpio pin used to send data to the neopixels
#define NEOPIXEL_TYPE (NEO_RGB + NEO_KHZ800) // type of neopixels in use
//************************************************  END LED  ***************************************************/


//*************************************************   OLED   ****************************************************/
// Дисплей OLED
// #define HAS_SCREEN 1
#define USE_SSD1306
// #define USE_SH1106 1
#define I2C_SCL 13
#define I2C_SDA 12
//***********************************************   END OLED  ***************************************************/


//*************************************************   I2C2   ****************************************************/
// Другий I2C для підключення зовнішніх пристроїв
#define I2C_SDA1 17
#define I2C_SCL1 18
//*************************************************  END I2C2  ***************************************************/

//*************************************************   GPS   ******************************************************/
/*
  No GPS - but free pins are available.
*/
//#define HAS_GPS 0
//#undef GPS_RX_PIN
//#undef GPS_TX_PIN

//*************************************************  END GPS  *****************************************************/

//*************************************************   BUTTON   ****************************************************/
// Пін кнопки
#define BUTTON_PIN 0   
#define BUTTON_NEED_PULLUP

//*************************************************  END BUTTON  ***************************************************/


//***************************************************   UART   *****************************************************/
// UART
#define UART_TX 43
#define UART_RX 44

//*************************************************   END UART   ****************************************************/


//***************************************************   FAN    ******************************************************/
//#define RF95_FAN_EN 5 // Пін для керування вентилятором якщо буде це потрібно. Теоретично достатньо радіатора,
                        // або навіть можна обійтись і без радіатора, якщо не буде суттєвого нагріву модема, бо 
                        // проєкт меш-мережі не передбачає високих навантажень на радіомодем
//*************************************************   END FAN   *****************************************************/


//*************************************************   SPI    ******************************************************/
// Одна прошивка для двох сумісних за виводами модулів: E32 (SX1278) та E22
// (SX1262/SX1268/LLCC68). Під час запуску прошивка сама визначає, який модуль
// припаяно.

//Піни, які приєднані до модема SX127x
#define LORA_CS 7
#define LORA_DIO1 1
#define LORA_RESET 3
#define LORA_DIO0 2
#define LORA_RXEN 10   // спільний RXEN для обох типів модулів

// Піни для SPI інтерфейсу радіомодема
#define LORA_MOSI 9
#define LORA_MISO 11
#define LORA_SCK 8

// --- SX126x (E22-400M30S та сумісні за виводами SX1262/LLCC68) ---
#define SX126X_CS     LORA_CS
#define SX126X_RESET  LORA_RESET
#define SX126X_DIO1   LORA_DIO1
#define SX126X_BUSY   LORA_DIO0
#define SX126X_RXEN   LORA_RXEN
#define SX126X_MAX_POWER 22

#define SX126X_DIO3_TCXO_VOLTAGE 1.8
// Модулі SX126x бувають з TCXO і без нього: прошивка спробує обидва варіанти.
#define TCXO_OPTIONAL

// За замовчуванням TXEN підключений до окремого піна контролера.
// Якщо на вашій платі TXEN модуля E22 з'єднаний з його DIO2 — розкоментуйте
// рядок нижче. УВАГА: модулі E32 (SX1278) у цьому режимі не працюють.
// #define SX126X_DIO2_AS_RF_SWITCH

#ifdef SX126X_DIO2_AS_RF_SWITCH
    #define SX126X_TXEN RADIOLIB_NC // передачу вмикає сам чип через DIO2
#else
    #define LORA_TXEN 6
    #define SX126X_TXEN LORA_TXEN

    //Тип радіомодема
    #define USE_RF95

    //Піни для управління завданим радіомодемом
    // #define USE_RF95_RFO
    #define RF95_CS LORA_CS
    #define RF95_IRQ LORA_DIO0
    #define RF95_DIO1 LORA_DIO1
    #define RF95_RESET LORA_RESET
    #define RF95_TXEN LORA_TXEN
    #define RF95_RXEN LORA_RXEN
    #define RF95_MAX_POWER 20 // Максимум для чипа SX1278, дБм (підсилювач модуля додає решту)
#endif

// Модулі E22 бувають на різних чипах з однаковими виводами, тому увімкнені всі три.
#define USE_SX1262
#define USE_SX1268
#define USE_LLCC68

//*************************************************  END SPI   *****************************************************/
```

## Файл 2: pins_arduino.h

```cpp
// Need this file for ESP32-S3
// No need to modify this file, changes to pins imported from variant.h
// Most is similar to https://github.com/espressif/arduino-esp32/blob/master/variants/esp32s3/pins_arduino.h

#ifndef Pins_Arduino_h
#define Pins_Arduino_h

#include <stdint.h>
#include <variant.h>

#define USB_VID 0x303a
#define USB_PID 0x1001

// Serial
static const uint8_t TX = UART_TX;
static const uint8_t RX = UART_RX;

// Default SPI will be mapped to Radio
static const uint8_t SS = LORA_CS;
static const uint8_t SCK = LORA_SCK;
static const uint8_t MOSI = LORA_MOSI;
static const uint8_t MISO = LORA_MISO;

// The default Wire will be mapped to PMU and RTC
static const uint8_t SCL = I2C_SCL;
static const uint8_t SDA = I2C_SDA;

#endif /* Pins_Arduino_h */


```

## Файл 3: platformio.ini

```ini
[env:E32_400M33S_S3_ZERO] 
extends = esp32s3_base
board = esp32-s3-zero


build_flags = 
  ${esp32s3_base.build_flags}
  -I variants/esp32s3/E32_400M33S_S3_ZERO
  -D E32_400M33S_S3_ZERO
  -D PRIVATE_HW
  -D OLED_UA
  -D HW_VERSION=E32_400M33S_S3_ZERO

  -D ARDUINO_USB_CDC_ON_BOOT=1
  -D ARDUINO_USB_MODE=1

  -D GPS_POWER_TOGGLE ; comment this line to disable triple press function on the user button to turn off gps entirely.
  ; -D MESHTASTIC_EXCLUDE_PAXCOUNTER=1
  ; -D MESHTASTIC_EXCLUDE_BATTERY=1
  ; -D MAX_NUM_NODES=100

lib_deps =
  ${esp32s3_base.lib_deps}
  adafruit/Adafruit NeoPixel @ ^1.12.0 
```
