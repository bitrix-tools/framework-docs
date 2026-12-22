---
title: Определить браузер по User-Agent Browser::detect
description: Статический метод Browser::detect определяет браузер, платформу и тип устройства по строке User-Agent. Без аргумента берет User-Agent текущего запроса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Browser::detect` определяет браузер, платформу и тип устройства по строке User-Agent. Ядро вызывает метод, например, при записи истории входов пользователя.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public static function detect(?string $userAgent = null): Browser
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userAgent | `string` или `null` | Задает строку User-Agent. При `null` метод берет заголовок `User-Agent` текущего запроса. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает новый объект `Bitrix\Main\Web\UserAgent\Browser`. Если браузер не определен и база `browscap` не подключена, название и платформа равны `null`, а тип устройства — `DeviceType::UNKNOWN`. Строка User-Agent записывается в объект в любом случае.

## Особенности

- Метод ищет детектор в [ServiceLocator](../../../di/service-locator/index.md) под кодом `main.browserDetector`. Если сервиса нет, метод использует детектор ядра `Bitrix\Main\Web\UserAgent\Detector`. Свой детектор должен реализовать интерфейс [Bitrix\Main\Web\UserAgent\DetectorInterface](../detector-interface/index.md) с методом [detectBrowser](../detector-interface/detect-browser.md).
- Детектор ядра сначала ищет в строке подстроки приложений Битрикс24 с учетом регистра:
  - `Bitrix24.Disk` — название `Bitrix24.Disk` и тип `DESKTOP`,
  - `BitrixDesktop` — название `Bitrix24.Desktop` и тип `DESKTOP`,
  - `BitrixMobile` или `Bitrix24/` — название `Bitrix24.Mobile`, платформа `iOS` или `Android` и тип `MOBILE_PHONE` или `TABLET`,
  - `CardDavBitrix24` без `Bitrix24/` — название `Bitrix24.DAV`, платформа `Android` и тип `MOBILE_PHONE`.
- Платформу приложения детектор ядра тоже ищет с учетом регистра. Для `Bitrix24.Disk` это `Windows`, если в строке есть `Windows`, затем `Linux`, иначе `macOS`. Для `Bitrix24.Desktop` — `Windows`, затем `macOS` по подстроке `Mac OS`, иначе `Linux`. Для `Bitrix24.Mobile` платформа `iOS`, если в строке есть `iPhone`, `iPad` или `Darwin`, иначе `Android`. Планшет на iOS определяется по `iPad`, на Android по `Tablet`.
- Остальные браузеры детектор ядра определяет функцией PHP `get_browser`, только если в `php.ini` задана настройка `browscap` с путем к базе. Тип устройства тогда берется из полей `istablet`, `ismobiledevice` и `device_type` ответа `get_browser`. Без настройки `browscap` метод не определит Chrome, Firefox, Safari и другие браузеры. Название и платформа будут `null`.
- Строка `CardDavBitrix24/1.0` содержит `Bitrix24/`, поэтому детектор вернет `Bitrix24.Mobile`, а не `Bitrix24.DAV`.
- В консольном скрипте и в агентах на cron заголовка `User-Agent` нет. Вызов без аргумента вернет пустой объект.

## Примеры

**Пример.** Код определяет приложение Битрикс24 по строке User-Agent:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = Browser::detect('Mozilla/5.0 (Linux; Android 13; Tablet) BitrixMobile/Version=50');

$deviceLabel = $browser->getDeviceType() === DeviceType::TABLET ? 'планшет' : 'телефон';

echo $browser->getName() . ' ' . $browser->getPlatform() . ' ' . $deviceLabel;
```

Код выведет `Bitrix24.Mobile Android планшет`.

## Смотрите также

- [ServiceLocator](../../../di/service-locator/index.md)
- [Browser::getName](get-name.md)
- [Browser::getDeviceType](get-device-type.md)
