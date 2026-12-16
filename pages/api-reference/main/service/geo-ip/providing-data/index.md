---
title: ProvidingData — набор полей обработчика геолокации
description: Класс Bitrix\Main\Service\GeoIp\ProvidingData описывает, какие поля геоданных заполняет обработчик геолокации. Объект возвращает метод Base::getProvidingData.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Service\GeoIp`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ProvidingData` описывает, какие поля геоданных заполняет обработчик геолокации. Объект возвращает метод обработчика [Base::getProvidingData](../base/get-providing-data.md).

Класс наследует [Data](../data/index.md), поэтому свойства у них одинаковые. В `ProvidingData` свойство со значением `true` означает, что обработчик заполняет это поле. Класс `Manager` пропускает обработчик, если вызов требует поле, которое в наборе равно `null`. Список методов `Manager` и требуемых полей — на странице [Base::getProvidingData](../base/get-providing-data.md).

Для типовых наборов есть статические методы [createForCountry](create-for-country.md) и [createForCity](create-for-city.md). Чтобы собрать свой набор, создайте объект `ProvidingData` и задайте `true` нужным свойствам.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [createForCountry](create-for-country.md) | Создает набор полей континента и страны | |
| [createForCity](create-for-city.md) | Создает набор полей страны, региона, города, координат, временной зоны, провайдера и автономной системы | |

## Наследование {#inheritance}

Класс наследует [Data](../data/index.md). Список свойств — на странице [Data](../data/index.md#properties).

## Смотрите также

- [Base::getProvidingData](../base/get-providing-data.md)
- [Data](../data/index.md)
- [Геолокация: добавить свой обработчик](../../../../../advanced/geolocation.md#custom-handler)
