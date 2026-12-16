---
title: GeoIp\Result — результат получения геоданных
description: Класс Bitrix\Main\Service\GeoIp\Result — результат, который возвращает обработчик геолокации. Наследует Bitrix\Main\Result и дополнительно хранит объект GeoIp\Data.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Service\GeoIp`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Result` — результат, который возвращает обработчик геолокации. Объект возвращают метод [Manager::getDataResult](../manager/get-data-result.md) и метод обработчика [Base::getDataResult](../base/get-data-result.md).

Класс наследует [Bitrix\Main\Result](../../../result/index.md) и хранит признак успеха и ошибки. Сверх этого объект хранит геоданные в объекте [Data](../data/index.md). Геоданные возвращает метод [getGeoData](get-geo-data.md).

Свой обработчик геолокации создает объект `Result`, передает в него заполненный объект `Data` методом [setGeoData](set-geo-data.md) или добавляет ошибку.

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает успешный результат с пустым объектом `Data` | |
| [getGeoData](get-geo-data.md) | Возвращает геоданные | |
| [setGeoData](set-geo-data.md) | Заменяет геоданные | |

## Наследование {#inheritance}

Класс наследует [Bitrix\Main\Result](../../../result/index.md).

### Унаследованные методы {#inherited-methods}

Методы [isSuccess](../../../result/is-success.md), [addError](../../../result/add-error.md), [addErrors](../../../result/add-errors.md), [getError](../../../result/get-error.md), [getErrors](../../../result/get-errors.md), [getErrorMessages](../../../result/get-error-messages.md), [getErrorCollection](../../../result/get-error-collection.md), [setData](../../../result/set-data.md) и [getData](../../../result/get-data.md) работают как в классе [Bitrix\Main\Result](../../../result/index.md).

## Смотрите также

- [Data](../data/index.md)
- [Base::getDataResult](../base/get-data-result.md)
- [Manager::getDataResult](../manager/get-data-result.md)
- [Bitrix\Main\Result](../../../result/index.md)
