# Basking Log

A local-first desktop app for Windows that watches a turtle tank — or any aquarium / aquaterrarium — through a webcam or IP camera and keeps an activity log of what happens in it.

No cloud, no account, no telemetry: footage never leaves your network, and the journal stays in a folder on your PC.

[Читать по-русски ↓](#по-русски)

---

## Download

Latest installer: [Releases](../../releases) → `Basking.Log-Setup-0.1.3-beta-x64.exe`
Landing page with the same file: <https://basking-log.shox2498.workers.dev/>

- **Windows 10 / 11, x64.** The installer is per-user and does not need administrator rights.
- **A camera:** built-in or USB webcam, or an IP camera with an MJPEG / HLS stream (RTSP alone will not play in a browser-based renderer).
- Installer size: 128,819,170 bytes (about 129 MB).

Each release lists the file size and its SHA-256, so the download can be checked:

- SHA-256: `709ca7cad75c7b7e180a2644979c420a9377ffa04c5dac3f17c2a1585e2d6a8c`

```powershell
Get-FileHash Basking.Log-Setup-0.1.3-beta-x64.exe -Algorithm SHA256
```

## Install

1. Run the installer and follow the wizard.
2. **SmartScreen** may say “Windows protected your PC” — click **More info → Run anyway**.
3. **Smart App Control** (Windows 11) may block the app outright: the installer is not code-signed yet, which is what both warnings are about. There is no bypass button — switch it off in **Windows Security → App & browser control → Smart App Control**.
   - On current builds (24H2 / 25H2 with the March 2026 updates) it can be turned back on later.
   - On older builds the toggle is greyed out and switching it off is permanent.
4. Launch **Basking Log** from the Start menu.

The first screen asks for the interface language (English / Russian). Everything else is configured in **Settings**.

## What it does

- **Watches the tank.** Frame differencing on one or more cameras produces motion, visibility and obstruction signals — every logged event carries a confidence score instead of claiming certainty.
- **Runs in the system tray.** Closing or minimizing the window keeps tracking in the background; the tray menu opens the window, pauses tracking or quits the app (`Ctrl+Q` also quits).
- **Understands zones.** Basking platform, water, feeding spot and other areas are drawn per camera, so the journal says *where* the animal was, not just that it moved.
- **Keeps a history.** Sessions with start, duration, zone and confidence; CSV export; automatic retention limits so the disk does not fill up.
- **Saves evidence.** A snapshot for each event, optionally a short clip.
- **Logs care.** Water changes, tank cleaning, feeding, misting and custom care events, with the tank volume taken from the pet profile.
- **Stays offline.** Cameras are read over your own network; nothing is uploaded anywhere.

## Where the data lives

`%APPDATA%\Basking Log` — the folder holds the journal, settings, zones and media. It survives uninstalling the app; **Settings → Data** can export everything into a single `.zip` and restore it later, or wipe it completely.

## Beta notes

- This is an early beta: the build stops working after **31 January 2027** (UTC) and shows a window asking to download a newer version. Your journal and media stay in place after updating.
- Detection is heuristic. It is meant to answer “what is the animal doing right now, roughly”, not to replace your eyes.
- The installer is unsigned, so Windows may warn — see the install steps above.

## License

Basking Log is proprietary, closed-source software — **licensed, not sold**. The source code is not published in this repository; it hosts release builds and their notes only. Use of the app is governed by the [EULA](EULA.txt) (© 2026 Shomakhmud Shoumarov); the 0.1.3-beta build stops working after 31 January 2027 (UTC) and is provided without warranty. Third-party components are covered by [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt); Electron and Chromium license texts ship with the installed app.

## Feedback

Bugs, ideas and camera models that do not work: [basking.log.app@gmail.com](mailto:basking.log.app@gmail.com)

---

# По-русски

[Read in English ↑](#basking-log)

Basking Log — локальное настольное приложение для Windows, которое следит за аквариумом с черепахой — или любым другим аквариумом или акватеррариумом — через веб-камеру или IP-камеру и ведёт журнал активности.

Без облака, без учётной записи и без телеметрии: видео не покидает вашу сеть, а журнал хранится в папке на вашем компьютере.

## Загрузка

Последний установщик: [Releases](../../releases) → `Basking.Log-Setup-0.1.3-beta-x64.exe`
Страница загрузки с тем же файлом: <https://basking-log.shox2498.workers.dev/>

- **Windows 10 / 11, x64.** Установщик ставится для текущего пользователя и не требует прав администратора.
- **Камера:** встроенная или USB-веб-камера либо IP-камера с потоком MJPEG / HLS (один RTSP в браузерном движке не воспроизводится).
- Размер установщика: 128 819 170 байт (около 129 МБ).

В каждом релизе указаны размер файла и его SHA-256, чтобы скачанное можно было проверить:

- SHA-256: `709ca7cad75c7b7e180a2644979c420a9377ffa04c5dac3f17c2a1585e2d6a8c`

```powershell
Get-FileHash Basking.Log-Setup-0.1.3-beta-x64.exe -Algorithm SHA256
```

## Установка

1. Запустите установщик и следуйте шагам мастера.
2. **SmartScreen** может показать «Windows защитила ваш компьютер» — нажмите **Подробнее → Выполнить всё равно**.
3. **Smart App Control** (Windows 11) может полностью заблокировать приложение: установщик пока не подписан кодом, поэтому и появляются оба предупреждения. Кнопки обхода нет — отключите его в разделе **Безопасность Windows → Управление приложениями и браузером → Smart App Control**.
   - В актуальных сборках (24H2 / 25H2 с обновлениями марта 2026 года) его можно снова включить позже.
   - В более старых сборках переключатель неактивен, и отключение необратимо.
4. Запустите **Basking Log** из меню «Пуск».

При первом запуске приложение попросит выбрать язык интерфейса (English / Russian). Всё остальное настраивается в разделе **Настройки**.

## Что умеет приложение

- **Следит за аквариумом.** Разностное сравнение кадров с одной или нескольких камер даёт сигналы движения, видимости и перекрытия — каждое событие в журнале получает оценку уверенности вместо утверждения наверняка.
- **Работает в системном трее.** Закрытие или сворачивание окна оставляет мониторинг работать в фоне; в меню значка в трее можно открыть окно, поставить трекинг на паузу или выйти из приложения (`Ctrl+Q` тоже завершает работу).
- **Понимает зоны.** Платформа для сушки (зона «Сушка»), вода, место кормления и другие области рисуются для каждой камеры, поэтому в журнале видно, *где* находилось животное, а не только что оно двигалось.
- **Ведёт историю.** Сессии с временем начала, длительностью, зоной и уверенностью; экспорт в CSV; автоматические лимиты хранения, чтобы диск не переполнялся.
- **Сохраняет подтверждения.** Снимок для каждого события и при желании короткий клип.
- **Записывает уход.** Подмены воды, чистка аквариума, кормление, опрыскивание и свои события ухода; объём аквариума берётся из профиля питомца.
- **Работает офлайн.** Камеры читаются через вашу собственную сеть; ничего никуда не загружается.

## Где хранятся данные

`%APPDATA%\Basking Log` — в папке хранятся журнал, настройки, зоны и медиафайлы. Она сохраняется после удаления приложения. В разделе **Настройки → Данные** всё можно экспортировать в один `.zip` и восстановить позже либо полностью удалить.

## Примечания к бете

- Это ранняя бета: сборка перестаёт работать после **31 января 2027 года** (UTC) и показывает окно с предложением скачать новую версию. Журнал и медиафайлы при обновлении остаются на месте.
- Детекция эвристическая. Она отвечает на вопрос «чем животное занимается прямо сейчас примерно», а не заменяет ваши глаза.
- Установщик не подписан, поэтому Windows может предупреждать — см. шаги установки выше.

## Лицензия

Basking Log — проприетарное приложение с закрытым исходным кодом: программа **лицензируется, а не продаётся**. Исходники не публикуются в этом репозитории — здесь лежат только релизные сборки и примечания к ним. Использование приложения регулируется [EULA](EULA.txt) (© 2026 Shomakhmud Shoumarov): сборка 0.1.3-beta перестаёт работать после 31 января 2027 года (UTC) и поставляется без гарантий. Сторонние компоненты описаны в [THIRD_PARTY_LICENSES.txt](THIRD_PARTY_LICENSES.txt); тексты лицензий Electron и Chromium поставляются вместе с установленным приложением.

## Обратная связь

Ошибки, идеи и модели камер, которые не работают: [basking.log.app@gmail.com](mailto:basking.log.app@gmail.com)
