# HW-Monitor
CPU &amp; GPU monitor in the style of CPU-Z: temperature, fan RPM, load, clocks. 14 themes, rain/snow/storm effects, RU/EN UI. PyQt6, Windows. | Монитор CPU и GPU в стиле CPU-Z: температура, вентиляторы, загрузка, частота. 14 тем, погода, RU/EN.


# HW Monitor

[English](#english) · [Русский](#русский)

[![Build](https://github.com/ТВОЙ_ЛОГИН/hw-monitor/actions/workflows/build.yml/badge.svg)](https://github.com/ТВОЙ_ЛОГИН/hw-monitor/actions)
[![Release](https://img.shields.io/github/v/release/ТВОЙ_ЛОГИН/hw-monitor)](https://github.com/ТВОЙ_ЛОГИН/hw-monitor/releases/latest)
[![License](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)

<!-- Put screenshots into screenshots/ and uncomment / Положи скриншоты в screenshots/ и раскомментируй:
![CPU](screenshots/cpu.png)
![GPU](screenshots/gpu.png)
![Themes](screenshots/themes.png)
-->

---

## English

**A good-looking CPU and GPU monitor in the style of CPU-Z.**
Temperature, fan speed, load, clocks and detailed model information. 14 themes, weather effects, Russian and English interface.

### Features

**Processor**
- Load, temperature and frequency on animated circular gauges
- A fan with spinning blades; the rotation speed follows the real RPM
- Load history graph and per-thread load bars
- Model info: name, vendor, architecture, cores and threads, base and current clock, L2/L3 cache, Family/Model/Stepping, instruction sets, power, RAM, OS

**Graphics card**
- Load, temperature, video memory, fan
- Load and temperature graphs
- Info: model, driver, memory size and usage, core and memory clocks, power
- NVIDIA is read directly through NVML, other GPUs through the sensor driver

**Appearance**
- 14 themes: Mono (default), Neon Cyber, Ocean, Sunset, Forest, Sakura, Dracula, Matrix, Gold, Ice, Lava, Midnight, Toxic, Light. Smooth animated switching
- Weather over the window: rain, snow, storm with lightning flashes
- Intro animation: the gauges quickly sweep to maximum and settle back to the real value (on startup only, can be replayed in settings)
- Russian and English UI, switched with the EN/RU button in the header. The language is picked from the system locale on first run

Settings are stored in `~/.hw_monitor.json`.

### Download

Get the ready-made `HWMonitor.exe` from [Releases](../../releases/latest). No installation: download and run.

### Sensor driver (please read)

Windows does not expose CPU temperature and fan speed to regular programs, so a sensor driver is required. HW Monitor uses the open-source [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor).

On first launch the app **asks** whether it may install it. If you agree, it will:
1. download the latest LibreHardwareMonitor from GitHub into `%LOCALAPPDATA%\HWMonitor\LHM`;
2. ask for administrator rights once (UAC prompt);
3. install [PawnIO](https://github.com/namazso/PawnIO) via `winget` (needed for hardware access);
4. create a scheduled task `HWMonitorLHM` so the driver starts with Windows;
5. start it. Data is read from the local web server at `127.0.0.1:8085`.

Without the driver the app still works, but temperature and fans show N/A. The "Don't ask again" button disables the prompt; you can install the driver later from the Appearance tab.

#### Removing the driver
Run `uninstall.bat` from this repository. It stops and deletes the scheduled task, the driver services, the `%LOCALAPPDATA%\HWMonitor` folder and PawnIO. If PawnIO is not removed, uninstall it in Settings → Apps.

### Warnings

- The exe is **not code-signed**, so SmartScreen and some antivirus programs may complain. This is a common false positive for unsigned Python apps; the source is open and you can build it yourself.
- Antivirus may react to LibreHardwareMonitor because it accesses hardware at a low level. This is normal for this kind of tool.
- On some systems, "Memory Integrity" (Core Isolation) blocks the sensor driver.
- Readings depend on your hardware; some motherboards do not report fans.

### Run from source

Python 3.10+ is required (tested on 3.14).

```
git clone https://github.com/YOUR_LOGIN/hw-monitor.git
cd hw-monitor
pip install -r requirements.txt
python main.py
```

### Build the exe

```
build.bat
```

Output: `dist\HWMonitor.exe`. The icon comes from `icon.ico`. If PyInstaller does not support your Python version yet, use 3.13 or build in GitHub Actions.

Cloud build: **Actions → Build → Run workflow**. Pushing a `v*` tag builds the exe and publishes it to Releases automatically.

### Linux

Main metrics are read through `psutil`, CPU info from `/proc/cpuinfo`. No sensor driver is needed or offered. Windows is the primary platform; Linux is untested.

### Project layout

| File | Purpose |
|---|---|
| `main.py` | the whole application |
| `icon.ico` | window and exe icon |
| `build.bat` | local build |
| `uninstall.bat` | removes the sensor driver |
| `.github/workflows/build.yml` | build and release in GitHub Actions |

### License

[GPL-3.0](LICENSE). The app uses PyQt6, which is distributed under the GPL.
LibreHardwareMonitor and PawnIO are downloaded separately and have their own licenses.

---

## Русский

**Красивый монитор процессора и видеокарты в стиле CPU-Z.**
Температура, обороты вентиляторов, загрузка, частота, подробная информация о модели. 14 тем, погодные эффекты, русский и английский язык.

### Возможности

**Процессор**
- Загрузка, температура и частота на анимированных круговых шкалах
- Вентилятор с вращающимися лопастями, скорость вращения зависит от реальных RPM
- График загрузки и нагрузка по каждому потоку
- Информация о модели: название, производитель, архитектура, ядра и потоки, базовая и текущая частота, кэш L2/L3, Family/Model/Stepping, набор инструкций, мощность, ОЗУ, система

**Видеокарта**
- Загрузка, температура, видеопамять, вентилятор
- Графики загрузки и температуры
- Информация: модель, драйвер, объём и занятость памяти, частоты ядра и памяти, мощность
- NVIDIA читается напрямую через NVML, остальные видеокарты через драйвер датчиков

**Оформление**
- 14 тем: Mono (по умолчанию), Neon Cyber, Ocean, Sunset, Forest, Sakura, Dracula, Matrix, Gold, Ice, Lava, Midnight, Toxic, Light. Переключение плавное, с анимацией
- Погода поверх окна: дождь, снег, гроза со вспышками
- Вступительная анимация: шкалы быстро разгоняются до максимума и возвращаются к реальному значению (только при запуске, повторить можно в настройках)
- Интерфейс на русском и английском, язык переключается кнопкой EN/RU в шапке. При первом запуске выбирается по языку системы

Настройки сохраняются в `~/.hw_monitor.json`.

### Скачать

Готовый `HWMonitor.exe` лежит в разделе [Releases](../../releases/latest). Установка не нужна: скачал и запустил.

### Драйвер датчиков (важно прочитать)

Windows не отдаёт температуру процессора и обороты вентиляторов обычным программам, поэтому нужен драйвер датчиков. HW Monitor использует [LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) (открытый код).

При первом запуске программа **спросит**, можно ли его установить. Если согласишься, она:
1. скачает последнюю версию LibreHardwareMonitor с GitHub в `%LOCALAPPDATA%\HWMonitor\LHM`;
2. один раз запросит права администратора (окно UAC);
3. поставит [PawnIO](https://github.com/namazso/PawnIO) через `winget` (нужен для доступа к датчикам);
4. создаст задачу планировщика `HWMonitorLHM`, чтобы драйвер стартовал вместе с Windows;
5. запустит его. Данные читаются с локального веб-сервера `127.0.0.1:8085`.

Без драйвера программа работает, но температура и вентиляторы показывают N/A. Кнопка «Не спрашивать» отключает предложение, поставить драйвер можно позже во вкладке «Оформление».

#### Удаление драйвера
Запусти `uninstall.bat` из репозитория. Он остановит и удалит задачу планировщика, службы драйвера, папку `%LOCALAPPDATA%\HWMonitor` и PawnIO. Если PawnIO не удалился, сделай это через «Параметры → Приложения».

### Предупреждения

- Exe **не подписан**, поэтому SmartScreen и некоторые антивирусы могут ругаться. Это типичные ложные срабатывания для неподписанных Python-программ. Исходный код открыт, можешь собрать сам.
- Антивирус может отреагировать на LibreHardwareMonitor: он обращается к железу на низком уровне. Для таких программ это нормально.
- На некоторых системах включённая «Целостность памяти» (Memory Integrity) блокирует драйвер датчиков.
- Показания зависят от железа: у некоторых материнских плат вентиляторы не определяются.

### Запуск из исходников

Нужен Python 3.10+ (проверялось на 3.14).

```
git clone https://github.com/ТВОЙ_ЛОГИН/hw-monitor.git
cd hw-monitor
pip install -r requirements.txt
python main.py
```

### Сборка exe

```
build.bat
```

Результат: `dist\HWMonitor.exe`. Иконка берётся из `icon.ico`. Если PyInstaller пока не поддерживает твою версию Python, используй 3.13 или собери через GitHub Actions.

Сборка в облаке: **Actions → Build → Run workflow**. При пуше тега `v*` exe собирается и публикуется в Releases автоматически.

### Linux

Основные показатели читаются через `psutil`, информация о процессоре из `/proc/cpuinfo`. Драйвер датчиков на Linux не нужен и не предлагается. Основная платформа проекта Windows, Linux не тестировался.

### Структура

| Файл | Назначение |
|---|---|
| `main.py` | вся программа |
| `icon.ico` | иконка окна и exe |
| `build.bat` | локальная сборка |
| `uninstall.bat` | удаление драйвера датчиков |
| `.github/workflows/build.yml` | сборка и релиз в GitHub Actions |

### Лицензия

[GPL-3.0](LICENSE). Программа использует PyQt6, которая распространяется под GPL.
LibreHardwareMonitor и PawnIO скачиваются отдельно, у них свои лицензии.
