# 🛠️ Интеграция платы E32_400M33S_S3_ZERO в Meshtastic

Эта инструкция описывает, как добавить поддержку самодельной платы ESP32S3 Zero + SX1278 (433MHz) в проект Meshtastic и собрать прошивку с использованием PlatformIO.

---

## 📷 Внешний вид

<img src="https://raw.githubusercontent.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/master/FOTO/1755444562436.jpg" width="500"/>

## 📦 Подготовка среды

Meshtastic использует [PlatformIO](https://platformio.org/) — кроссплатформенную среду разработки для микроконтроллеров.

### Шаги:

1. Установите PlatformIO (через Visual Studio Code или вручную).
2. Клонируйте репозиторий прошивки Meshtastic:
   ```bash
   git clone https://github.com/meshtastic/firmware.git
   cd firmware
   git submodule update --init
3. 	Обновите репозиторий:
    ```bash
    git pull --recurse-submodules
4. 	Откройте папку  в Visual Studio Code.


## 📁 Добавление платы E32_400M33S_S3_ZERO
1. Создайте каталог для платы

  Перейдите в папку **variants** и создайте новый каталог **E32_400M33S_S3_ZERO**

2. Скопируйте файлы конфигурации из папки **Meshtastic** https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/

   - pins_arduino.h
   - variant.h
   - platformio.ini

Вставьте их в созданную папку **E32_400M33S_S3_ZERO** ,после этого перезапустить Visual Studio Code

3. Откройте палитру команд:
   - Windows: **Ctrl+Shift+P**

4. Выберите **E32_400M33S_S3_ZERO**
5. Сборка:
    PlatformIO: Build
6. Загрузка прошивки:
    PlatformIO: Upload
---

## 📁 Собранная прошивка *.bin

1. Прейдите по [ссылке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware), чтобы скачать собранную прошивку
2. Прошейте в программе Flash Download Tool, выбрав ESP32S3, три файла: bootloader.bin, firmware.bin, partitions.bin как показано на [рисунке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware/Screenshot_4.jpg)

🔗 Источники
https://meshtastic.org/docs/development/firmware/build/