---
title: Получить координаты Manager::getGeoPosition
description: Статический метод Manager::getGeoPosition возвращает широту и долготу по IP-адресу одним массивом или null, если координат нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::getGeoPosition` возвращает широту и долготу по IP-адресу одним массивом. Координаты метод берет из свойств `latitude` и `longitude` ответа обработчика геолокации.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function getGeoPosition($ip = '', $lang = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ip | `string` | IP-адрес. По умолчанию `''` — метод берет адрес текущего посетителя из [getRealIp](get-real-ip.md) |
| lang | `string` | Код языка, например `en`. Если код передан, метод пропускает обработчики, которые не поддерживают этот язык. По умолчанию `''` — подходят все обработчики |

## Возвращаемое значение

Метод возвращает массив с двумя ключами.

| Ключ | Описание |
| --- | --- |
| latitude | Широта из ответа обработчика |
| longitude | Долгота из ответа обработчика |

Метод возвращает `null` в трех случаях:

- нет установленного и активного обработчика, который поддерживает язык из `lang` и отдает обе координаты, или ни один такой обработчик не ответил без ошибки,
- адрес не передан и адрес посетителя определить не удалось,
- обработчик ответил, но одна из координат пустая.

## Исключения

Метод бросает те же исключения, что и [getDataResult](get-data-result.md#exceptions).

## Особенности

- Метод получает данные через [getDataResult](get-data-result.md) и передает поля `latitude` и `longitude` как обязательные. Обработчики, у которых этих полей нет в [getProvidingData](../base/get-providing-data.md), метод пропускает.
- Числовое значение `0` и пустую строку в координате метод тоже считает пустыми и возвращает `null`.
- В консольном скрипте адреса посетителя нет. Передавайте IP в параметре `ip`.

## Примеры

**Пример.** Код получает координаты для адреса и выводит их через запятую:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$position = Manager::getGeoPosition('92.50.195.50');

if ($position === null)
{
    echo 'Координаты не определены';
}
else
{
    echo htmlspecialcharsbx($position['latitude']) . ', ' . htmlspecialcharsbx($position['longitude']);
}
```

Если ни один обработчик не вернул координаты, код выведет `Координаты не определены`.

## Смотрите также

- [Manager::getGeoPositionLatitude](get-geo-position-latitude.md)
- [Manager::getGeoPositionLongitude](get-geo-position-longitude.md)
