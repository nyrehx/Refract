# Refract

[![Release](https://img.shields.io/github/v/release/nyrehx/Refract)](https://github.com/nyrehx/Refract/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/nyrehx/Refract/total)](https://github.com/nyrehx/Refract/releases)
[![Build](https://github.com/nyrehx/Refract/actions/workflows/build.yml/badge.svg)](https://github.com/nyrehx/Refract/actions/workflows/build.yml)
![Android 8.0+](https://img.shields.io/badge/Android-8.0%2B-3DDC84?logo=android&logoColor=white)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](https://www.gnu.org/licenses/gpl-3.0)

**[Русский](#русский)** · **[English](#english)**

---

## Русский

Refract помогает открывать сайты и видео, которые грузятся плохо или не открываются из-за фильтрации трафика у провайдера. Нажмите одну кнопку, и приложение само подберёт рабочие настройки. Root не нужен, регистрация не нужна.

[Скачать](#скачать) · [Установить](#установка-за-4-шага) · [Возможности](#что-умеет) · [Вопросы](#частые-вопросы) · [Дисклеймер](#дисклеймер)

### Что умеет

- **Подключение в одно касание.** Приложение само перебирает способы подключения и защиту DNS и запоминает удачные для каждой сети.
- **YouTube в приоритете.** Сначала подбирается вариант, при котором работает видео, картинки и плеер, потом всё остальное. Если что-то не грузится, есть кнопка «другой вариант».
- **Режим для мобильной сети.** В 4G и 5G приложение ждёт ответа дольше, проверяет меньше вариантов сразу и бережёт трафик.
- **Свежие правила без переустановки.** Список способов обновляется из этого репозитория. Если он недоступен, используется встроенный.
- **Режим приватности.** Технические данные скрыты, снимки экрана запрещены, уведомление нейтральное.
- **Простой экран.** Большая кнопка, статус и меню «Ещё».

<!-- Скриншоты: положите файлы в docs/ и вставьте сюда -->

### Чем отличается от оригинала

Refract основан на [ByeDPIAndroid](https://github.com/dovecoteescapee/ByeDPIAndroid).

| | ByeDPIAndroid | Refract |
|---|---|---|
| Настройка | вручную | автоматический подбор |
| Защита DNS | адрес задаётся вручную | выбирается сама |
| Мобильная сеть | общие настройки | отдельный режим |
| Обновление правил | — | из репозитория |

### Скачать

Откройте [последний релиз](https://github.com/nyrehx/Refract/releases/latest) и выберите **один** файл:

| Файл | Кому |
|---|---|
| `Refract-…-arm64-v8a.apk` | почти всем телефонам, выпущенным за последние годы |
| `Refract-…-universal.apk` | если не уверены или первый файл не установился |
| `Refract-…-armeabi-v7a.apk` | старым и очень бюджетным устройствам |
| `x86`, `x86_64` | эмуляторам и редким устройствам |

### Установка за 4 шага

1. Откройте скачанный файл.
2. Если Android спросит, разрешите установку из этого источника. Play Защита может предупредить о незнакомом приложении: так бывает с программами не из Google Play. Скачивайте APK только со страницы релизов этого репозитория.
3. Откройте Refract и нажмите большую кнопку.
4. Подтвердите запрос на подключение VPN. Первый подбор может занять несколько минут.

**Почему просят VPN?** Это единственный способ в Android обработать трафик других приложений без root. Приложение создаёт «VPN» внутри самого телефона.

### Частые вопросы

**Это VPN или нет?** Нет в привычном смысле. Удалённого сервера нет: трафик идёт напрямую к сайтам. Ваш IP-адрес не скрывается, анонимности приложение не даёт.

**Сажает ли батарею?** Расход зависит от объёма трафика и качества сети, замеров мы не публикуем. Заметнее всего он во время подбора. Дальше приложение раз в несколько минут проверяет, что маршрут жив.

**Что делать, если перестало открываться?** Откройте «Ещё» и выберите другой вариант, затем «Переподобрать маршрут». Проверьте, что вы установили последнюю версию.

**Не работает только в мобильной сети.** Некоторые операторы временами пропускают только «белый список» сайтов. Тогда приложение сообщит об ограничении сети: обойти его этим способом нельзя.

**Что приложение отправляет в интернет?** Аналитики и рекламы нет. Само приложение обращается к DNS-серверам, проверочным сайтам, а также к GitHub и jsDelivr за правилами.

**Совместимо ли с другим VPN?** Нет: Android держит включённым только один.

**Нужна ли геолокация?** Нет.

### Дисклеймер

Проект предназначен для изучения сетевых технологий и повышения стабильности соединения. Он предоставляется «как есть», без гарантий. Вы сами отвечаете за соблюдение законов своей страны и правил вашей сети. Проект не связан с Google, YouTube и другими упомянутыми сервисами.

---

## English

Refract helps open websites and videos that load poorly or not at all because your provider filters traffic. Tap one button and the app finds working settings by itself. No root, no sign-up.

[Download](#download) · [Install](#install-in-4-steps) · [Features](#features) · [FAQ](#faq) · [Disclaimer](#disclaimer)

### Features

- **One-tap connect.** Tries connection methods and DNS protection, then remembers what worked on each network.
- **YouTube first.** Video, images and the player are checked before anything else. A "next variant" button helps if something still fails.
- **Mobile network mode.** On 4G/5G the app waits longer, tests fewer variants at once and saves data.
- **Rules update without reinstalling.** The method list is fetched from this repository, with a built-in copy as a fallback.
- **Privacy mode.** Technical details hidden, screenshots blocked, neutral notification.
- **Minimal screen.** One button, a status line and a menu. The interface is currently in Russian.

### Differences from the original

Based on [ByeDPIAndroid](https://github.com/dovecoteescapee/ByeDPIAndroid). Refract adds automatic selection of methods and DNS, a mobile network mode, remote rule updates and a new interface.

### Download

Open the [latest release](https://github.com/nyrehx/Refract/releases/latest) and pick **one** file: `arm64-v8a` for most phones, `universal` if unsure, `armeabi-v7a` for old or very cheap devices.

### Install in 4 steps

1. Open the downloaded APK.
2. Allow installation from this source if asked. Play Protect may warn about an unknown app. Only download from this repository's Releases page.
3. Open Refract and tap the big button.
4. Accept the VPN request. The first search can take a few minutes.

**Why VPN permission?** It is Android's only way to handle other apps' traffic without root. The "VPN" lives entirely inside your phone.

### FAQ

**Is it a VPN?** Not in the usual sense. There is no remote server, your IP address is not hidden and it provides no anonymity.

**Does it drain the battery?** It depends on traffic and signal; we publish no measurements. The search phase costs the most.

**It stopped working.** Choose another variant in the menu, search again, and check for a new release.

**Only mobile data fails.** Some carriers at times allow only an allowlist of sites. This method cannot get around that.

**What does the app send out?** No analytics or ads. It contacts DNS servers, test sites, and GitHub/jsDelivr for rules.

### Disclaimer

Provided "as is", without warranty, for studying networking and improving connection stability. You are responsible for following the laws and network rules that apply to you. Not affiliated with Google, YouTube or other services mentioned.

---

**Credits:** [ByeDPIAndroid](https://github.com/dovecoteescapee/ByeDPIAndroid), [byedpi](https://github.com/hufrea/byedpi), [hev-socks5-tunnel](https://github.com/heiher/hev-socks5-tunnel), [ByeByeDPI](https://github.com/romanvht/ByeByeDPI). License: GPL-3.0; the modified sources are `smartconnect.patch` in this repository.
