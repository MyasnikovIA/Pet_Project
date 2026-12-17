# Портфолио pet-проектов и прототипов

**Инженер-программист с 18-летним опытом в IT.**  
Начинал с прикладной электроники и системного администрирования, последние 7 лет — backend/fullstack-разработка на PHP, Java, HTML/JS в «БАРС Групп»: федеральная медицинская информационная система, микросервисы, REST API, PostgreSQL/Oracle, интеграции.

Параллельно в pet-проектах постоянно возвращаюсь к железу и сенсорам: IMU (MPU6050/MPU9250), камеры, VR-трекинг, захват звука (WASAPI loopback/process loopback), WebRTC, OpenCV. Мне интересна задача, где код оживает в устройстве: от прошивки ESP8266 и чтения I²C до трекинга головы через LibOVR и потоковой передачи позы в реальном времени.

**Цель:** перейти в робототехнику, соединить backend-опыт (REST, микросервисы, БД, интеграции) и практику software-hardware (сенсоры, реальное время, компьютерное зрение, Linux). Прямого коммерческого опыта с ROS2 и SLAM пока нет, но есть сильная смежная база и готовность закрыть пробел в короткие сроки.

---

## Ключевые pet-проекты

### 1. Live360Viewer — Android-приложение для USB-камеры Huawei CV60
Панорамная 360°-камера. Приложение написано с нуля после декомпиляции и реверс-инжиниринга заводского приложения.

- Восстановлен проприетарный USB-протокол (SCSI Bulk-Only Transport).
- Реконструированы SCSI-команды вендора (`0x4800`, `0x480A`, `0x4811`, `0x4815`, `0x4820`, `0x4821`, `0x4857` и др.).
- Разобрана логика захвата H.264 live-view и JPEG-фото.
- Реализованы режимы: Sphere (3D), Flat (equirect), WebRTC-стриминг в браузер (со встроенным signaling-сервером на WebSocket), VLC Stream (raw H.264 по TCP), Stream Client (MPEG-TS), захват фото 5/13 МП.
- Протокол переписан на чистом Java/Kotlin — без копирования кода из заводского APK.

**Репозиторий:** https://github.com/MyasnikovIA/Live360Viewer

---

### 2. OculusDK2 — исследование VR «под капотом» и ручная реализация без Oculus SDK
Три шага по одной оси «от готового runtime к полностью самодельному шлему»:

- **SampleLibOVR** — прямой вызов `LibOVRRT64_0_8.dll` из Java через JNA: инициализация, HMD-дескриптор, swap-текстуры, трекинг, off-axis проекции, `ovr_SubmitFrame`.
- **ChromeVR** — мост DK2 ↔ Chromium: сцена в Babylon.js, поза головы по WebSocket, Compositor с захватом экрана через DXGI Desktop Duplication / GDI BitBlt и `ovr_SubmitFrame` с линзовой дисторсией.
- **VrDisplayMPU9250** — полностью самодельный шлем: 7" экран + MPU6050/MPU9250 + ESP8266, без Oculus Runtime.

**Репозиторий:** https://github.com/MyasnikovIA/OculusDK2

---

### 3. MiSphereConverter — пакетная конвертация 360° «рыбий глаз» → панорама
Java + OpenCV. Алгоритм развёртки и склейки восстановлен декомпиляцией оригинального Android-приложения Xiaomi.

- Деление кадра на два объектива, обратная сферическая проекция.
- Карты remap в OpenCV с кэшированием.
- Альфа-смешивание на стыке, перекрытие FOV 195°.
- GUI + CLI + библиотечный режим; пакетная обработка каталога с сохранением структуры.

**Репозиторий:** https://github.com/MyasnikovIA/MiSphereConverter

---

### 3.1. Экосистема 360°-туров (Pano360)
Fullstack: Spring Boot + Android + React/JS. Система создания, редактирования и просмотра интерактивных 360°-туров с точками перехода (hotspots) и метаданными.

- Backend: Spring Boot + PostgreSQL.
- Web-редактор: Pannellum.js с предпросмотром в iframe и импортом/экспортом JSON.
- Android-приложение на Java для навигации.

**Код:**
- Android: https://gitverse.ru/MyasnikovIA/ViewPano360
- Backend: https://gitverse.ru/MyasnikovIA/ViewPano360Web
- Web: https://github.com/MyasnikovIA/Pano360

**Live demo:**  
https://raw.githack.com/MyasnikovIA/Pano360/main/viewer.html?photo=https://raw.githubusercontent.com/MyasnikovIA/Pano360/main/img/04.01.2026/DSCN0027_.JPG

**Видео-демо:**
- https://rutube.ru/video/dc47d094d2d454d3feee679ebf631799/
- https://rutube.ru/shorts/d77132fef6e44d40046a1ced841bc685/
- https://rutube.ru/video/4baec07f444d8c64f2621de25e472efc/
- https://rutube.ru/video/f722a39c59719363964619c3098eb341/

---

### 4. P2P-WebRtc-java — веб-чат и видеоконференция
Java-сервер сигналинга (WebSocket, комнаты, виртуальные потоки `Thread.ofVirtual()`).

- Chrome-расширение (MV3) захватывает камеру/микрофон в отдельном окне (`getUserMedia`) и инжектит `bridge.js` в произвольную вкладку.
- Страница зрителя на WebRTC.
- Медиа идёт P2P, сервер только обменивается SDP/ICE.

**Репозиторий:** https://github.com/MyasnikovIA/P2P-WebRtc-java

---

### 5. FileServer — файловый сервер на чистой Java (JDK-only)
REST API + SSE + WebRTC-сигналинг. HTTP-сервер на `com.sun.net.httpserver` без фреймворков.

- Виртуальные shares, Basic/Bearer/X-Auth-Token/?token/анонимный доступ.
- Квоты, защита от path traversal.
- SSE-поток изменений через WatchService.
- Прямые URL к файлам, WebRTC-сигналинг, встроенный терминал, HTTPS.
- Совместимость с существующим PouchDB-клиентом.

**Репозиторий:** https://github.com/MyasnikovIA/FileServer

---

### 5.1. EasyWebServer — исследовательский проект
Кастомный веб-сервер на Java с нуля.

- Обработка HTTP и сокет-соединений.
- Экспериментальная динамическая компиляция Java-кода «на лету».
- Система кастомных тегов (включая выполнение SQL-запросов из шаблона).

**Репозиторий:** https://github.com/MyasnikovIA/EasyWebServer  
**Видео-демо:** https://rutube.ru/video/55dbd07cee5043bec6f764a0e843a19a/

---

### 6. VoskApiService — офлайн ASR как HTTP-сервис
Java + Vosk + WASAPI.

- HTTP-сервис распознавания речи на Vosk (офлайн).
- GUI + режим без графического интерфейса (headless), CLI-оверрайды.
- Захват микрофона и системного звука: WASAPI loopback и process-loopback (Windows 10 2004+, через `ActivateAudioInterfaceAsync` и COM-callback).

**Репозиторий:** https://github.com/MyasnikovIA/VoskApiService

---

### 7. GovorilkaAPI — HTTP-адаптер над Windows-утилитой синтеза речи
Работает только на Windows.

- WAV по запросу, CORS, GET/POST.
- Автоочистка временных файлов.
- Используется для кнопки «прочитать вслух» в веб-клиенте.

**Репозиторий:** https://github.com/MyasnikovIA/GovorilkaAPI

---

### 8. UniversalAgentProxy — монорепозиторий
Веб-клиент чата + шлюз Anthropic/Ollama + десктопный Java GUI-клиент.

- **ChatDemoNodeJS** — React/TS, на базе демо DeepSeek + TTS/ASR, настраиваемый `apiOrigin`.
- **DeepseekToOllamaApi** — шлюз Anthropic Messages API ↔ Ollama `/api/chat`, оркестратор инструментов, RAG-память, Python-сессия, доступ к БД.
- **AnthropicGui** — десктопный клиент на Java.
- Всё работает с одним `apiOrigin`, без привязки к вендору.

**Репозиторий:** https://github.com/MyasnikovIA/UniversalAgentProxy

---

### 9. ScrcpyProxyServer — удалённый доступ к Android через ADB/scrcpy
Через relay-сервер.

- Relay-сервер: рандеву, реестр устройств, idle-timeout.
- Android-агент: Foreground Service, автозапуск после перезагрузки.
- Windows-клиент: Java GUI, локальный проброс портов, автозапуск scrcpy.
- Протокол: TCP JSON для control + бинарные data-каналы.

**Репозиторий:** https://github.com/MyasnikovIA/ScrcpyProxyServer

---

### 10. xmpp-client-java — лёгкая библиотека XMPP-клиента на Java
- TCP + STARTTLS, SASL PLAIN/SCRAM-SHA-1, BIND/SESSION.
- Ростер, presence, сообщения.
- XEP-0184 / 0333 / 0085 / 0313 / 0077.
- Расширяемая архитектура модулей (`XmppModule`).

**Репозиторий:** https://github.com/MyasnikovIA/xmpp-client-java

---

### 11. Termux_boot_ssh — Android-устройство как Linux-сервер
Модификация Termux с автозапуском скриптов после перезагрузки (`~/.termux/boot`).

- Скрипты развёртывания: Python, PostgreSQL, OpenJDK.
- Краткое руководство по эксплуатации.
- Цель — превратить недорогие Android-ТВ-приставки в Linux-серверы.

**Репозиторий:** https://github.com/MyasnikovIA/Termux_boot_ssh  
**Сборка APK:** https://disk.yandex.ru/d/7SP_x0Jhsb2FFA  
**Видео-демо:** https://rutube.ru/video/d27678c305afd3cd8b0b8346e0490f48/

---

## Дополнительные прототипы и модули

Приведённый список проектов не исчерпывающий. Помимо оформленных репозиториев, есть прототипы и отдельные модули единой системы удалённого присутствия:

- захват и трансляция данных с устройств;
- удалённое управление;
- телеметрия;
- панели мониторинга.

Они пока не вынесены в публичные репозитории с описанием, но их работа зафиксирована на видео-демонстрациях:

- https://rutube.ru/shorts/ed2358665a511c65cac6e02ab2a2d763/
- https://rutube.ru/shorts/e506cb4d5bfa982a43ddd14fc34d28a7/
- https://rutube.ru/shorts/996f3c620e46a2f33732ae3138475ba4/
- https://rutube.ru/video/2dadd4f59b18502d990fddf184e58ac9/?playlist=1435730

Готов по запросу показать код, архитектуру и детали реализации любых из перечисленных модулей.

---

## Что готов быстро освоить

- **ROS2** (ноды, топики, сервисы, действия, launch) — архитектурно близко к тому, что делал руками: pub/sub-рассылка позы ~200 Гц по WebSocket, сигналинг WebRTC (SDP/ICE), relay-маршрутизация сообщений. Готов закрыть пробел в первые недели.
- **C++** — базовый уровень есть (чтение, ABI, JNA-интерфейсы); готов наращивать до уверенного рабочего уровня.
- **SLAM** — понимаю математику позы/кватернионов/проекций (реализовано в OculusDK2 и VrDisplayMPU9250); готов изучать ORB-SLAM/Cartographer на практике.
- **NVIDIA Jetson Orin** — не работал, но есть опыт embedded (ESP8266, Serial, IMU) и Linux; переход на Jetson вижу как задачу на 1–2 недели.
