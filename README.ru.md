<p align="center"><img src="assets/banner.svg" alt="Баннер stream-browser" width="100%"></p>

<p align="center">🌐 <a href="README.md">English</a> · <a href="README.ru.md">Русский</a></p>

<h1 align="center">Stream Browser</h1>

<p align="center"><strong>Предрелизный браузер для Android на GeckoView, который находит медиа на странице и скачивает видео в фоне, включая HLS/DASH через yt-dlp.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/platform-Android%2010%2B-3DDC84?style=flat-square&labelColor=1a1b27" alt="Платформа: Android 10+">
  <img src="https://img.shields.io/badge/engine-GeckoView-FF7139?style=flat-square&labelColor=1a1b27" alt="Движок: GeckoView">
  <img src="https://img.shields.io/badge/language-Java%20%2B%20C%2B%2B-ED8B00?style=flat-square&labelColor=1a1b27" alt="Языки: Java + C++">
  <a href="https://github.com/FoxCoderGit/stream-browser/releases"><img src="https://img.shields.io/github/v/release/FoxCoderGit/stream-browser?style=flat-square&labelColor=1a1b27&color=2ea043" alt="Последний релиз"></a>
  <a href="https://github.com/FoxCoderGit/stream-browser/stargazers"><img src="https://img.shields.io/github/stars/FoxCoderGit/stream-browser?style=flat-square&labelColor=1a1b27&color=e3b341" alt="Звёзды на GitHub"></a>
  <img src="https://img.shields.io/badge/status-pre--release-orange?style=flat-square&labelColor=1a1b27" alt="Статус: предрелиз">
</p>

<p align="center">
  <a href="https://github.com/FoxCoderGit/stream-browser/releases/tag/v0.3.2"><strong>Скачать v0.3.2</strong></a> ·
  <a href="https://github.com/FoxCoderGit/stream-browser/releases">Релизы</a> ·
  <a href="#-как-это-работает">Как это работает</a> ·
  <a href="https://github.com/FoxCoderGit/stream-browser/issues">Задачи (Issues)</a>
</p>

Браузер для Android на GeckoView со встроенным обнаружением медиа и фоновыми загрузками. Интерфейс использует Material 3 Expressive, а нативное ядро на C++ классифицирует тип потока и вычисляет параллельные диапазоны загрузки.

> ⚠️ **Предрелиз:** текущая версия — [0.3.2, предрелиз](https://github.com/FoxCoderGit/stream-browser/releases/tag/v0.3.2). В Assets релиза лежит APK для Android 10 и новее на ARM64 и x86-64. Это отладочная сборка для тестирования.

## ✨ Основные возможности

| Возможность | Описание |
| --- | --- |
| 🏠 **Минималистичная домашняя страница** | Поиск Google, локальная история запросов и папки закладок. |
| 🎬 **Меню «Медиа»** | Показывает текущее видео, подтверждённый источник и ожидаемый результат. При смене видео уже открытое меню тоже обновляется. |
| ⬇️ **Фоновые загрузки** | Прямые файлы скачиваются в фоне, с параллельными диапазонами и возобновлением, когда сервер отдаёт стабильный ETag. |
| 📺 **Поддержка HLS / DASH** | HLS, DASH и загрузка по URL страницы обрабатываются через yt-dlp и FFmpeg. Доступность потока зависит от сайта и способа воспроизведения. |
| 📁 **Предсказуемое хранение** | Файлы сохраняются в `Download/StreamBrowser`. Для очереди загрузок контекст сессии хранится локально в зашифрованном виде. |
| ⚙️ **Нативное ядро** | Ядро на C++ классифицирует медиа и вычисляет параллельные диапазоны загрузки. |

## 🚀 Установка

Скачайте APK из Assets [предрелиза v0.3.2](https://github.com/FoxCoderGit/stream-browser/releases/tag/v0.3.2). Требования: **Android 10 или новее, ARM64 или x86-64**. Учтите: это отладочная сборка для тестирования, а не стабильный релиз.

## 🏗️ Как это работает

```mermaid
flowchart LR
    A[Веб-страница в GeckoView] --> B{Медиа обнаружено}
    B -->|Прямой файл| C[Нативное ядро на C++:<br/>классификация + параллельные диапазоны]
    B -->|HLS / DASH / URL страницы| D[yt-dlp + FFmpeg]
    B -->|только blob:, источник не подтверждён| E[Действие «Загрузка по URL страницы»]
    C --> F[Фоновая загрузка<br/>возобновление по стабильному ETag]
    D --> F
    E --> D
    F --> G[(Download/StreamBrowser)]
```

Патч работает внутри GeckoView. Для сайтов, где плеер отдаёт только `blob:`-URL, а ссылка на сетевой поток не подтверждена, доступно отдельное действие «Загрузка по URL страницы». Загрузка потоков, защищённых DRM, не поддерживается.

### Структура проекта

| Путь | Назначение |
| --- | --- |
| `app/src/main/java/` | Интерфейс браузера, закладки, фоновые задачи, транспорт и сохранение файлов |
| `app/src/main/cpp/` | Классификация медиа и расчёт диапазонов загрузки |
| `gecko/` | Патч GeckoView, наблюдение за плеером и происхождение бинарных зависимостей |
| `tools/` | Подготовка зависимостей, сборка и проверка APK |

## 🛠️ Сборка из исходников

Требования: JDK 21, Python 3, Android SDK 37.2, NDK 27.2.12479018 и CMake 3.22.1. Путь к Android SDK можно задать через `ANDROID_HOME` или файл `local.properties`.

```powershell
python tools/prepare_gecko.py
python tools/prepare_runtime.py
.\gradlew.bat :app:assembleDebug :app:testDebugUnitTest :app:lintDebug
```

APK появляется в `app/build/outputs/apk/debug/`. В Windows при кириллице в пути используйте `tools/build.ps1`: он собирает проект во временной папке с латинским путём и возвращает APK в `artifacts/`. Команды JNI-тестов и подробности о зависимостях — в [BUILDING.txt](BUILDING.txt).

## ⚠️ Ограничения и статус

- **Предрелиз / отладочная сборка** (v0.3.2), предназначенная для тестирования.
- Доступность потока зависит от сайта и способа воспроизведения; HLS/DASH обрабатываются через yt-dlp и FFmpeg.
- Для возобновления загрузки сервер должен отдавать стабильный ETag.
- Потоки, защищённые DRM, не поддерживаются.
- Там, где плеер отдаёт только `blob:`, а сетевой источник не подтверждён, используйте отдельное действие «Загрузка по URL страницы».

## ❓ Частые вопросы

**Куда скачиваются файлы?**
В `Download/StreamBrowser`. Контекст сессии очереди загрузок хранится локально в зашифрованном виде.

**Можно ли скачать видео, защищённое DRM?**
Нет, загрузка DRM-потоков не поддерживается.

**Это стабильный релиз?**
Нет — v0.3.2 это предрелизная отладочная сборка для тестирования, для Android 10+ на ARM64 и x86-64.

## 📄 Лицензии

Собственный код проекта пока не опубликован под открытой лицензией. GeckoView, Material Symbols и компоненты загрузчика распространяются под своими лицензиями. Происхождение и условия собраны в [THIRD_PARTY.txt](THIRD_PARTY.txt).

---

### Другие проекты FoxCoderGit

- [AstraGram](https://github.com/FoxCoderGit/AstraGram) — неофициальный клиент Telegram для Android с плагинами на Python и загрузкой через yt-dlp.
- [video-downloader-bot](https://github.com/FoxCoderGit/video-downloader-bot) — self-hosted бот Telegram для загрузки видео через yt-dlp.
- [apk-inspector](https://github.com/FoxCoderGit/apk-inspector) — анализ APK локально в браузере, без загрузки на сервер.
- [mymusik](https://github.com/FoxCoderGit/mymusik) — музыкальный плеер для Android с рекомендациями ONNX на устройстве.
