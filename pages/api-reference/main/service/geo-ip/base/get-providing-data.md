---
title: Получить набор полей обработчика Base::getProvidingData
description: Метод Base::getProvidingData возвращает объект ProvidingData с полями, которые обработчик геолокации заполняет. Класс Manager по нему решает, опрашивать ли обработчик.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Base::getProvidingData` возвращает набор полей, которые обработчик заполняет в объекте [Data](../data/index.md). Набор описывает объект [ProvidingData](../providing-data/index.md). Свойство со значением `true` означает, что обработчик заполняет это поле.

Сигнатура метода в классе `Bitrix\Main\Service\GeoIp\Base`:

```php
public function getProvidingData()
```

## Возвращаемое значение

Метод возвращает объект [ProvidingData](../providing-data/index.md). Базовый класс возвращает новый объект `ProvidingData`, в котором ни одно поле не равно `true`.

| Обработчик | Набор полей |
| --- | --- |
| `GeoIP2` | Для `TYPE` = `city` — [ProvidingData::createForCity](../providing-data/create-for-city.md), иначе — [ProvidingData::createForCountry](../providing-data/create-for-country.md) |
| `MaxMind` | Для `SERVICE` = `GeoLite2Country` или `GeoIP2Country` — [ProvidingData::createForCountry](../providing-data/create-for-country.md), иначе — [ProvidingData::createForCity](../providing-data/create-for-city.md) |
| `Extension` | Страна, город с координатами и временной зоной, организация, провайдер, автономная система — в зависимости от того, какие базы расширения `geoip` доступны |
| `SypexGeo` | `countryName`, `countryCode`, `regionName`, `regionGeonameId`, `regionCode`, `cityName`, `cityGeonameId`, `latitude`, `longitude`, `timezone` |

## Особенности

Методы `Manager`, которые возвращают одно поле, требуют это поле от обработчика. Если в наборе обработчика поля нет, `Manager` пропускает обработчик.

| Метод `Manager` | Требует поля |
| --- | --- |
| [getCountryCode](../manager/get-country-code.md) | `countryCode` |
| [getCountryName](../manager/get-country-name.md) | `countryName` |
| [getCityName](../manager/get-city-name.md) | `cityName` |
| [getCityPostCode](../manager/get-city-post-code.md) | `zipCode` |
| [getGeoPosition](../manager/get-geo-position.md) | `latitude`, `longitude` |
| [getGeoPositionLatitude](../manager/get-geo-position-latitude.md) | `latitude` |
| [getGeoPositionLongitude](../manager/get-geo-position-longitude.md) | `longitude` |
| [getOrganizationName](../manager/get-organization-name.md) | `organizationName` |
| [getIspName](../manager/get-isp-name.md) | `ispName` |
| [getTimezoneName](../manager/get-timezone-name.md) | `timezone` |

Метод [Manager::getDataResult](../manager/get-data-result.md) требует поля из своего параметра `required`. Без него набор полей не проверяется.

Класс `Manager` считает поле заполненным, если свойство не равно `null`. Значение `false` тоже считается заполненным полем, поэтому не задавайте его для полей, которых нет.

Форма настроек обработчика в административном разделе показывает набор полей флажками.

## Примеры

**Пример.** Код выводит поля, которые заполняет обработчик `SypexGeo`:

```php
<?php
use Bitrix\Main\Service\GeoIp\Manager;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$handler = Manager::getHandlerByClassName('\Bitrix\Main\Service\GeoIp\SypexGeo');
$providingData = $handler?->getProvidingData();

if ($providingData)
{
    $fields = array_keys(array_filter(get_object_vars($providingData)));
    echo implode(', ', $fields);
}
```

Код выведет:

```text
countryName, regionName, cityName, countryCode, regionCode, cityGeonameId, regionGeonameId, latitude, longitude, timezone
```

## Смотрите также

- [ProvidingData](../providing-data/index.md)
- [Base::getDataResult](get-data-result.md)
- [Manager::getDataResult](../manager/get-data-result.md)
