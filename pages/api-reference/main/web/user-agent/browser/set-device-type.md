---
title: Задать тип устройства Browser::setDeviceType
description: Метод Browser::setDeviceType задает тип устройства константой DeviceType и возвращает текущий объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Browser::setDeviceType` задает тип устройства.

Сигнатура метода в классе `Bitrix\Main\Web\UserAgent\Browser`:

```php
public function setDeviceType(int $deviceType): Browser
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| deviceType\* | `int` | Задает тип устройства константой класса `Bitrix\Main\Web\UserAgent\DeviceType`, например `DeviceType::TABLET` |

## Возвращаемое значение

Метод возвращает текущий объект `Bitrix\Main\Web\UserAgent\Browser`, поэтому вызовы можно объединять в цепочку.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\TypeError` | Значение нельзя привести к целому числу, например `'tablet'` или `null` |

## Особенности

- Метод не проверяет, что значение — одна из констант `DeviceType`. Строка из цифр, например `'3'`, приводится к числу, если в файле не включен `strict_types`.
- Сбросить тип в `null` нельзя. Чтобы вернуть неизвестный тип, передайте `DeviceType::UNKNOWN`.

## Примеры

**Пример.** Код задает тип устройства:

```php
<?php
use Bitrix\Main\Web\UserAgent\Browser;
use Bitrix\Main\Web\UserAgent\DeviceType;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$browser = new Browser('MyCrawler');
$browser->setDeviceType(DeviceType::TV);

echo $browser->getDeviceType();
```

Код выведет `4`.

## Смотрите также

- [Browser::getDeviceType](get-device-type.md)
