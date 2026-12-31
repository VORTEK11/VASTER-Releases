# Компоненты, лицензии и исходники

Автор приложения VASTER и тем Black Orbit и White Orbit — Vortek. Для сторонних программ, данных и ресурсов действуют лицензии их авторов. Этот репозиторий не содержит исходного кода VASTER.

## Что входит в установщик

| Компонент | Назначение | Условия и исходники |
| --- | --- | --- |
| [sing-box 1.14.11](https://github.com/SagerNet/sing-box/releases/tag/v1.14.11) | Отдельный сетевой процесс, запускаемый при работе VPN | © 2022 nekohasekai, GPL-3.0-or-later. Исходный тег в `sing-box-1.14.11.zip`, тексты лицензии в `engine/LICENSE` и `engine/COPYING.txt`. |
| [Go 1.26.12](https://go.dev/dl/go1.26.12.src.tar.gz) и зависимости sing-box | Код среды выполнения и модулей | Лицензия Go и отдельные условия модулей находятся в архиве исходников. |
| [svg-country-flags 1.2.10](https://github.com/hampusborgos/country-flags) | Изображения национальных и территориальных флагов | Public domain, уведомление в `FLAGS-NOTICE.md`. |
| [Windows SDK for .NET 10.0.19041.87](https://www.nuget.org/packages/Microsoft.Windows.SDK.NET.Ref/10.0.19041.87) | Microsoft.Windows.SDK.NET.dll и WinRT.Runtime.dll обеспечивают доступ к системным функциям Windows для Island | © Microsoft Corporation. [Условия Microsoft](https://aka.ms/WinSDKLicenseURL). |

### Как получить материалы

Откройте **Assets** на странице [выпуска 2.3.1](https://github.com/VORTEK11/VASTER-Releases/releases/tag/v2.3.1). Для изучения стороннего кода скачайте оба ZIP. Для запуска приложения они не требуются.

- **sing-box-1.14.11.zip** содержит [исходный тег SagerNet](https://github.com/SagerNet/sing-box/tree/v1.14.11), включая Makefile, go.mod и go.sum. Исполняемый файл движка не модифицировался.
- **VASTER-2.3.1-third-party-sources.zip** содержит каталог `sources`, параметры сборки из бинарника, версии 129 модулей, их лицензии и уведомления. В `INDEX.txt` указан путь к каждому модулю. Папка `notices` содержит отдельные копии уведомлений. Включено также [дерево исходников SagerNet/naiveproxy](https://github.com/SagerNet/naiveproxy/tree/467414d80e1158e1a98dbd8b5b315ea860ec30f8) для Cronet 154.0.8037.49.
- Вторая подборка исключает примеры закрытых ключей из публичных тестов и демонстрационных серверов сторонних проектов. Перечень исключённых файлов и ссылки на оригиналы находятся в `OMISSIONS.txt`. Хеши Go h1 относятся к оригиналам. Для получения неизменённого модуля используйте его имя и версию из `MODULES.txt` с командой `go mod download`. В `HASHES.txt` приведены SHA-256 исходных и приложенных архивов.
- Контрольные суммы файлов выпуска находятся в **SHA256SUMS.txt**. Права по лицензиям сторонних проектов сохраняются.

## Что загружается отдельно

**Microsoft .NET Desktop Runtime.** При отсутствии совместимой среды после нажатия «Установить» мастер автоматически скачивает [пакет Microsoft .NET Desktop Runtime 10.0.16 x64](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) и сверяет его размер, SHA-512 и цифровую подпись. Условия отображает установщик Microsoft.

**Zapret.** По запросу приложение загружает [пакет Flowseal 2.0.0](https://github.com/Flowseal/zapret-discord-youtube/releases/tag/2.0.0) напрямую из GitHub Releases. В дистрибутив VASTER его файлы, драйвер WinDivert и служба не входят. Оригинальное уведомление доступно в файле `ZAPRET-NOTICE.md` и [в репозитории Flowseal](https://github.com/Flowseal/zapret-discord-youtube/blob/2.0.0/LICENSE.txt).

| Проект | Источник |
| --- | --- |
| Flowseal и zapret2 | [Скрипты 2.0.0](https://github.com/Flowseal/zapret-discord-youtube/tree/2.0.0), [zapret2 v1.0.7](https://github.com/bol-van/zapret2/tree/v1.0.7), MIT |
| WinDivert | [Исходники и лицензии](https://github.com/basil00/WinDivert/tree/v2.2.2), LGPLv3 или GPLv2 по выбору. Для комплекта Flowseal сверяйте именно [контрольные суммы zapret2 x64](https://github.com/bol-van/zapret2/releases/download/v1.0.7/sha256sum.txt). |
| Cygwin | [Исходники 3.4.10](https://github.com/cygwin/cygwin/tree/cygwin-3.4.10), [условия Cygwin](https://cygwin.com/licensing.html) |

Лаунчеры, игры, Steam, Discord и VPN-подписки в комплект не входят. Упоминание сервисов описывает совместимость и не означает партнёрства с их владельцами.

[Руководство](USER_GUIDE.md) · [На главную](README.md)
