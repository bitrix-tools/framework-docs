---
title: Получить долготу Manager::getGeoPositionLongitude
description: Статический метод Manager::getGeoPositionLongitude возвращает долготу по IP-адресу из ответа обработчика геолокации.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Manager::getGeoPositionLongitude` возвращает долготу по IP-адресу. Долготу метод берет из свойства `longitude` ответа обработчика геолокации и не меняет ее тип.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Manager`:

```php
public static function getGeoPositionLongitude($ip = '', $lang = '')
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| ip | `string` | IP-адрес. По умолчанию `''` — метод берет адрес текущего посетителя из [getRealIp](get-real-ip.md) |
| lang | `string` | Код языка, например `en`. Если код передан, метод пропускает обработчики, которые не поддерживают этот язык. По умолчанию `''` — подходят все обработчики |

## Возвращаемое значение

Метод возвращает долготу из ответа обработчика.

- `''` — нет установленного и активного обработчика, который поддерживает язык из `lang` и отдает нужное поле, ни один такой обработчик не ответил без ошибки или адрес не передан и адрес посетителя определить не удалось.
- `null` — обработчик ответил, но долготы для этого адреса в ответе нет.

## Исключения

Метод бросает те же исключения, что и [getDataResult](get-data-result.md#exceptions).

## Особенности

- Метод получает данные через [getDataResult](get-data-result.md) и передает поле `longitude` как обязательное. Обработчики, у которых этого поля нет в [getProvidingData](../base/get-providing-data.md), метод пропускает.
- Чтобы получить широту и долготу одним вызовом, используйте [getGeoPosition](get-geo-position.md).
- В консольном скрипте адреса посетителя нет. Передавайте IP в параметре `ip`.

## Примеры

**Пример.** Код получает долготу для адреса и выводит ее:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$longitude = Manager::getGeoPositionLongitude('92.50.195.50');

if ($longitude === '' || $longitude === null)
{
    echo 'Долгота не определена';
}
else
{
    echo 'Долгота: ' . htmlspecialcharsbx($longitude);
}
```

Если ни один обработчик не вернул долготу, код выведет `Долгота не определена`.

## Смотрите также

- [Manager::getGeoPositionLatitude](get-geo-position-latitude.md)
- [Manager::getGeoPosition](get-geo-position.md)
