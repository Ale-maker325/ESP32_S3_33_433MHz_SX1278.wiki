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

1. Прейдите по [ссылке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware/E32_400M33S_2.7.15_beta/), чтобы скачать собранную стабильную версию **2.7.15** прошивки для платы.
2. Переведите плату в режим прошивки при помощи кнопок **BOOT/RESET** Прошейте в программе Flash Download Tool (скачайте с официального сайта), выбрав ESP32S3, и файл: **firmware.factory.bin** как показано на [рисунке](https://github.com/Ale-maker325/ESP32_S3_33_433MHz_SX1278/blob/master/Meshtastic/firmware/firmware_boot.jpg). Перед загрузкой прошивки не забудьте выполнить **ERASE** , дождитесь его окончания и после прошейте прошивку: **START**

🔗 Источники
https://meshtastic.org/docs/development/firmware/build/

---

## 📁 Таблица соответствия мощностей работы модема **Ebyte E32-400M33S**

| Мощность в прошивке   | Выдаваемая мощность,dBm |
|-----------------------|-------------------------|
| 2                     | 22.4 (174 mW)           |
| 6                     | 26.4 (437 mW)           |
| 10                    | 29.3 (850 mW)           |
| 12                    | 30.4 (1096 mW)          |
| 13                    | 31   (1260 mW)          |
| 14                    | 31.4 (1380 mW)          |
| 15                    | 31.8 (1510 mW)          |
| 16                    | 32.1 (1620 mW)          |
| 17                    | 32.3 (1670 mW)          |
| 20                    | 32.7 (1862 mW)          |

> * Измерения проводились при питании через USB, при этом напряжение просаживалось до 4.6 вольт *
> * Вполне возможны неточности измерений

1. В стандартной прошивке Мештастик для региона **UA_433** не поддерживается установка мощности больше 10.
2. Для того, чтобы мощность была более 10, необходимо редактировать код проекта. Для этого зайдите прочитайте [**инструкцию**](https://wikimesh.in.ua/uk/%D0%BD%D0%B0%D0%BB%D0%B0%D1%88%D1%82%D1%83%D0%B2%D0%B0%D0%BD%D0%BD%D1%8F/%D0%97%D0%B1%D1%96%D0%BB%D1%8C%D1%88%D0%B5%D0%BD%D0%BD%D1%8F_%D0%BF%D0%BE%D1%82%D1%83%D0%B6%D0%BD%D0%BE%D1%81%D1%82%D1%96).
4. Настройка мощности **1** не работает с данным передатчиком. Минимальная мощность: **2 (174 mW)**
---

## 📁 Определения в прошивке

1. Пины подключения дисплея OLED SSD1306 0.96

     - SDA - 12
     - SCL - 13

2. Дополнительный I2C

     - SDA1 - 17
     - SCL1 - 18 

3. Остальные настройки осуществляются через [**Meshtastic Web**](https://meshtastic.org/docs/software/web-client/) либо через командную строку на компьютере [**Meshtastic CLI**](https://meshtastic.org/docs/software/python/cli/installation/), либо через приложение на телефоне
