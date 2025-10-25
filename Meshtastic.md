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

5. Переключите репозиторий на нужную ветку разработки ПО (например последняя стабильная ветка 2.6.12 beta)


## 📁 Добавление платы E32_400M33S_S3_ZERO

1.  Создайте каталог для платы в папке **variants** : **E32_400M33S_S3_ZERO**
2. Скопируйте файлы конфигурации из [**папки Meshtastic**](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/)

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

1. Прейдите по [ссылке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware/E32_400M33S_beta_version/), чтобы скачать собранную стабильную версию прошивки для платы
2. Переведите плату в режим прошивки при помощи кнопок **BOOT/RESET** Прошейте в программе Flash Download Tool (скачайте с официального сайта), выбрав ESP32S3, и файл: **firmware.factory.bin** как показано на [рисунке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware/firmware_boot.jpg). Перед загрузкой прошивки не забудьте выполнить **ERASE** , дождитесь его окончания и после прошейте прошивку: **START**

🔗 Источники
https://meshtastic.org/docs/development/firmware/build/

---

## 📁 Таблица соответствия мощностей работы передатчика

| Мощность в прошивке   | Выдаваемая мощность,dBm |
|-----------------------|-------------------------|
| 2                     | 24 (250 mW)             |
| 5                     | 27.4 (500 mW)           |
| 7                     | 29.4 (850 mW)           |
| 9                     | 31 (1250 mW)            |
| 10                    | 31.8 (1500 mW)          |
| 12                    | 33 (2000 mW)            |

1. В стандартной прошивке Мештастик для региона **UA_433** не поддерживается установка мощности больше 10.
2. Для того, чтобы мощность была более 10, необходимо редактировать прошивку.
3. Если вам нужно **UA_433**, то в собранной [прошивке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware/E32_400M33S_beta_version/) в **UA_433** это учтено и можно выбирать больше. Либо если вам не нужно именно **UA_433**, то можно выбрать страну, где можно выбрать настройку мощности больше, например Австралию.
4. Настройка мощности **1** не работает с данным передатчиком. Минимальная мощность: **2 (250mW)**
---

## 📁 Определения в прошивке

1. Пины подключения дисплея OLED SSD1306 0.96

     - SDA - 12
     - SCL - 13

2. Дополнительный I2C

     - SDA1 - 17
     - SCL1 - 18 

3. Остальные настройки осуществляются через [**Meshtastic Web**](https://meshtastic.org/docs/software/web-client/) либо через командную строку на компьютере [**Meshtastic CLI**](https://meshtastic.org/docs/software/python/cli/installation/), либо через приложение на телефоне
