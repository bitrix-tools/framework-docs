---
title: Определить браузер DetectorInterface::detectBrowser
description: Метод DetectorInterface::detectBrowser возвращает Browser с названием браузера, платформой и типом устройства по строке User-Agent.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DetectorInterface::detectBrowser` определяет браузер по строке User-Agent. Реализация `Bitrix\Main\Web\UserAgent\Detector` возвращает объект [Browser](../browser/index.md).

Сигнатура метода в интерфейсе `Bitrix\Main\Web\UserAgent\DetectorInterface`:

```php
public function detectBrowser(?string $userAgent): Browser
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userAgent\* | `string` \| `null` | Строка User-Agent. `null` допустим |

## Возвращаемое значение

Метод возвращает объект [Browser](../browser/index.md). Реализация `Detector` записывает в него переданное значение User-Agent, в том числе `null`.

## Особенности

- При `null` класс `Detector` не ищет приложения Битрикс24. Если в настройках PHP задан `browscap`, он вызывает `get_browser(null)`, и PHP берет заголовок `User-Agent` текущего запроса. Без `browscap` вернется `Browser` со значениями по умолчанию.
- `Detector` распознает браузеры Битрикс24 по подстрокам `Bitrix24.Disk`, `BitrixDesktop`, `BitrixMobile`, `Bitrix24/` и `CardDavBitrix24`. Для мобильного приложения он определяет платформу и тип устройства по той же строке, для остальных тип устройства задан заранее.
- Для остальных строк `Detector` вызывает функцию `get_browser`, только если в настройках PHP задан `browscap`. Без `browscap` метод возвращает объект `Browser` без названия браузера и платформы.
- Интерфейс не накладывает ограничений на разбор строки. Своя реализация может определять браузер любым способом.

## Примеры

**Пример.** Код определяет браузер по строке Chrome для Windows:

```php
<?php
use Bitrix\Main\Web\UserAgent\Detector;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$detector = new Detector();
$userAgent = 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/120.0.0.0 Safari/537.36';
$browser = $detector->detectBrowser($userAgent);

echo get_class($browser) . PHP_EOL;
var_dump($browser->getUserAgent() === $userAgent);
```

Код выведет:

```text
Bitrix\Main\Web\UserAgent\Browser
bool(true)
```

**Пример.** Своя реализация возвращает браузер для служебного бота:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DetectorInterface;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoDetector implements DetectorInterface
{
    public function detectBrowser(?string $userAgent): Browser
    {
        return new Browser('DemoBot', 'Linux', DeviceType::DESKTOP);
    }
}

$browser = (new DemoDetector())->detectBrowser('DemoBot/1.0');

echo $browser->getName() . ' ' . $browser->getPlatform();
```

Код выведет `DemoBot Linux`.

## Смотрите также

- [Browser](../browser/index.md)
- [DeviceType](../device-type/index.md)
- [Platform](../platform/index.md)
