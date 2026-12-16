# 📡 Плата ESP32-S3 Zero + E32-400M33S (433 МГц)

Плата на базі **ESP32-S3 Zero** з радіомодулем **Ebyte E32-400M33S** (SX1278, до 2 Вт). Основне призначення — вузол мережі **Meshtastic**.

<img src="https://raw.githubusercontent.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/master/FOTO/1755444562436.jpg" width="450"/>

> ⚠️ **Не вмикайте плату без антени 433 МГц.** Передача без антени може пошкодити радіомодуль.

## 📚 Зміст

| Сторінка | Про що |
| --- | --- |
| [📡 Meshtastic](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Meshtastic) | готова прошивка 2.7.26, як прошити та налаштувати |
| [📄 Файли варіанта](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Variant-files) | повний текст `variant.h`, `pins_arduino.h`, `platformio.ini` |
| [📌 Розпіновка](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Pinout) | радіомодуль, дисплей, гребінка, роз'єм живлення |
| [⚡ Живлення](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Power-management) | допустима напруга, споживання, потужність передавача |
| [🧪 Приклад LoRa](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Firmware-examples) | приклад на RadioLib для власних проєктів |

## 📐 Що є на платі

- контролер ESP32-S3 Zero з USB Type-C для живлення та прошивання;
- радіомодуль E32-400M33S;
- живлення від зовнішнього джерела: рекомендовано 7–24 В, **максимум 28 В**;
- вихід 5 В для вентилятора з керуванням через MOSFET (GPIO 5);
- RGB-світлодіод (GPIO 21);
- гребінка з вільними виводами та двома шинами I2C.

Напругу батареї плата не вимірює.

## 💬 Зворотний зв'язок

Питання та побажання — у [репозиторії проєкту](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/issues).
