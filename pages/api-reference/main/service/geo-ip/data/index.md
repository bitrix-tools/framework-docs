---
title: Data — геоданные
description: Класс Bitrix\Main\Service\GeoIp\Data хранит геоданные по IP-адресу — континент, страну, регион, город, координаты, временную зону, провайдера. Объект возвращает метод GeoIp\Result::getGeoData.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Service\GeoIp`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Data` хранит геоданные по IP-адресу в публичных свойствах. Методов у класса нет.

Объект `Data` возвращает метод [Result::getGeoData](../result/get-geo-data.md). Результат приходит из [Manager::getDataResult](../manager/get-data-result.md) или из метода обработчика [Base::getDataResult](../base/get-data-result.md). Свой обработчик создает объект `Data`, заполняет свойства и передает его в [Result::setGeoData](../result/set-geo-data.md).

Методы `Manager`, которые возвращают одно значение, например [Manager::getCountryCode](../manager/get-country-code.md), читают соответствующее свойство `Data`.

Перед возвратом результата `Manager` отправляет событие `onGeoIpGetResult` модуля `main`. Обработчики события получают в параметре `data` этот же объект `Data`, а в параметре `originalData` — его копию.

## Свойства {#properties}

Свойства объявлены без типа PHP. Обработчики записывают значения из своего источника без приведения типа. Поле, которое обработчик не заполнил, равно `null`, свойство `geonames` — пустой массив.

| Свойство | Тип | Описание |
| --- | --- | --- |
| `ip` | `string` | IP-адрес, для которого получены геоданные. Заполняет `Manager` |
| `ipNetwork` | `string` | Сеть, к которой относится адрес, в нотации CIDR, например `203.0.113.0/24`. Заполняют `GeoIP2` и `MaxMind` |
| `lang` | `string` | Код языка, на котором записаны названия |
| `continentName` | `string` | Название континента |
| `countryName` | `string` | Название страны. Возвращает [Manager::getCountryName](../manager/get-country-name.md) |
| `regionName` | `string` | Название региона — административной единицы первого уровня |
| `subRegionName` | `string` | Название административной единицы второго уровня |
| `cityName` | `string` | Название города. Возвращает [Manager::getCityName](../manager/get-city-name.md) |
| `continentCode` | `string` | Код континента |
| `countryCode` | `string` | Код страны. Возвращает [Manager::getCountryCode](../manager/get-country-code.md) |
| `regionCode` | `string` | Код региона |
| `subRegionCode` | `string` | Код административной единицы второго уровня |
| `cityGeonameId` | `string` | Идентификатор города в базе GeoNames. `SypexGeo` записывает сюда идентификатор города из ответа своего сервиса |
| `regionGeonameId` | `string` | Идентификатор региона в базе GeoNames. `SypexGeo` записывает сюда идентификатор региона из ответа своего сервиса |
| `subRegionGeonameId` | `string` | Идентификатор административной единицы второго уровня в базе GeoNames |
| `geonames` | `array` | Названия мест по идентификаторам. Ключ — идентификатор из свойств `*GeonameId`, значение — массив названий, где ключ — код языка. Названия в кодировке UTF-8. По умолчанию пустой массив |
| `zipCode` | `string` | Почтовый индекс. Возвращает [Manager::getCityPostCode](../manager/get-city-post-code.md) |
| `latitude` | `string` | Широта. Возвращает [Manager::getGeoPositionLatitude](../manager/get-geo-position-latitude.md) |
| `longitude` | `string` | Долгота. Возвращает [Manager::getGeoPositionLongitude](../manager/get-geo-position-longitude.md) |
| `timezone` | `string` | Временная зона, например `UTC`. Возвращает [Manager::getTimezoneName](../manager/get-timezone-name.md) |
| `ispName` | `string` | Название интернет-провайдера. Возвращает [Manager::getIspName](../manager/get-isp-name.md) |
| `organizationName` | `string` | Название организации, которой принадлежит адрес. Возвращает [Manager::getOrganizationName](../manager/get-organization-name.md) |
| `asn` | `string` | Номер автономной системы |
| `asnOrganizationName` | `string` | Название организации — владельца автономной системы |
| `handlerClass` | `string` | Имя класса обработчика, который вернул геоданные, например `\Bitrix\Main\Service\GeoIp\GeoIP2`. Заполняет `Manager` |

Какие свойства заполняет конкретный обработчик, сообщает его метод [Base::getProvidingData](../base/get-providing-data.md).

## Наследники {#implementations}

Класс [ProvidingData](../providing-data/index.md) наследует `Data` и описывает набор полей, которые заполняет обработчик. Свойства у него те же, значение `true` означает, что обработчик заполняет поле.

## Смотрите также

- [Result](../result/index.md)
- [ProvidingData](../providing-data/index.md)
- [Manager](../manager/index.md)
- [Геолокация](../../../../../advanced/geolocation.md)
