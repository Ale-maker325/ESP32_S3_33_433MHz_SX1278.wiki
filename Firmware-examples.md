# 🧪 Приклад роботи з LoRa

Приклад для власних проєктів без Meshtastic: бібліотека RadioLib, дисплей SSD1306 та RGB-світлодіод. Код — у папці [src/samples/ESP32S3_E32_M33S](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/tree/master/src/samples/ESP32S3_E32_M33S), головний файл — [src/main.cpp](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/src/main.cpp).

> ⚠️ Перед запуском під'єднайте антену 433 МГц.

> 📌 Приклад зупиняється на старті, якщо дисплей SSD1306 не під'єднаний.

## ▶️ Запуск

1. Відкрийте репозиторій у Visual Studio Code з PlatformIO.
2. У кореневому `platformio.ini` має бути вибрано `default_envs = ESP32S3_E32_M33S`. Приклад `ESP32S3_E32_TEST` — внутрішній тест плати, він не потрібен.
3. Задайте режим і параметри радіо в [settings.h](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/src/samples/ESP32S3_E32_M33S/settings.h).
4. Виконайте **Build** і **Upload**. Журнал — на швидкості 115200.

## 🔀 Режим роботи

У `settings.h` має бути активним лише один рядок:

```cpp
//#define TRANSMITTER   // передавач: надсилає пакети #0, #1, #2...
#define RECEIVER        // приймач
```

Готовий цикл роботи є лише для передавача. У режимі `RECEIVER` приклад ініціалізує модуль, а обробку прийнятих пакетів потрібно додати у `loop()` самостійно.

## 📶 Параметри радіо

| Макрос | Значення | Опис |
| --- | --- | --- |
| `RADIO_1_FREQ` | 441 | частота, МГц |
| `RADIO_1_BANDWIDTH` | 125 | смуга, кГц |
| `RADIO_1_SPREAD_FACTOR` | 9 | від 6 до 12: більше — далі, але повільніше |
| `RADIO_1_CODING_RATE` | 7 | від 5 до 8 |
| `RADIO_1_OUTPUT_POWER` | 10 | потужність чипа, дБм; на виході плати близько 29,3 дБм |
| `RADIO_1_PREAMBLE_LENGTH` | 8 | довжина преамбули |

На приймачі та передавачі параметри мають збігатися. Частоту задайте відповідно до вашої антени та дозволеного діапазону.

## 📌 Виводи

Виводи задані у [platformio.ini прикладу](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/src/samples/ESP32S3_E32_M33S/platformio.ini) і відповідають сторінці [Розпіновка](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/wiki/Pinout).

## 🌀 Вентилятор

У режимі передавача вентилятор (GPIO 5) вмикається автоматично, якщо потужність більша за 1 дБм.
