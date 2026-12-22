## HW Monitor 1.0.0

### English

First public release.

**What it does**
- CPU: load, temperature, frequency, fan, history graph, per-thread load, detailed model info
- GPU: load, temperature, video memory, fan, graphs, info
- 14 themes with smooth switching, Mono by default
- Rain, snow and storm effects over the window
- Intro gauge animation on startup
- Russian and English interface (EN/RU button in the header)

**How to use**
1. Download `HWMonitor.exe` below.
2. Run it. The first launch takes 5–10 seconds; this is normal for a single-file exe.
3. To see CPU temperature and fan speed, agree to install the sensor driver. Administrator rights are needed once.

**Important**
- The exe is unsigned; SmartScreen or antivirus may warn you.
- The sensor driver (LibreHardwareMonitor + PawnIO) is downloaded separately and installed only with your consent. Remove it with `uninstall.bat` from the repository.
- This build has not been tested on every hardware configuration. If something is not detected, open an [Issue](../../issues) and include your CPU and motherboard model.

**Verify the download**
The SHA-256 checksum is in `HWMonitor.exe.sha256` next to the exe.

---

### Русский

Первый публичный релиз.

**Что умеет**
- Процессор: загрузка, температура, частота, вентилятор, график, нагрузка по потокам, подробная информация о модели
- Видеокарта: загрузка, температура, видеопамять, вентилятор, графики, информация
- 14 тем с плавным переключением, по умолчанию Mono
- Дождь, снег и гроза поверх окна
- Вступительная анимация шкал при запуске
- Интерфейс на русском и английском (кнопка EN/RU в шапке)

**Как пользоваться**
1. Скачай `HWMonitor.exe` ниже.
2. Запусти. Первый запуск занимает 5–10 секунд, для одного exe-файла это нормально.
3. Чтобы увидеть температуру процессора и обороты вентиляторов, согласись на установку драйвера датчиков. Права администратора нужны один раз.

**Важно**
- Exe не подписан, SmartScreen или антивирус могут предупредить.
- Драйвер датчиков (LibreHardwareMonitor + PawnIO) скачивается отдельно и ставится только с твоего согласия. Удалить его можно скриптом `uninstall.bat` из репозитория.
- Версия проверена не на всех конфигурациях железа. Если что-то не определилось, создай [Issue](../../issues) и укажи модель процессора и материнской платы.

**Проверка файла**
Контрольная сумма SHA-256 лежит рядом с exe в файле `HWMonitor.exe.sha256`.
