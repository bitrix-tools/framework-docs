---
title: DetectorInterface — интерфейс детектора браузера
description: Интерфейс Bitrix\Main\Web\UserAgent\DetectorInterface задает метод detectBrowser, который определяет браузер, платформу и тип устройства по строке User-Agent.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Web\UserAgent`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Обзор интерфейса

Интерфейс `DetectorInterface` задает контракт детектора браузера. Детектор получает строку User-Agent и возвращает объект [Browser](../browser/index.md) с названием браузера, платформой и типом устройства.

Реализация в ядре — `Bitrix\Main\Web\UserAgent\Detector`, страницы у нее нет. [Browser::detect](../browser/detect.md) берет детектор из сервис-локатора по ключу `main.browserDetector`, а если его там нет, создает `Detector`. Свою реализацию интерфейса можно зарегистрировать в сервис-локаторе под этим ключом.

Результат описывают классы [Browser](../browser/index.md), [DeviceType](../device-type/index.md) и [Platform](../platform/index.md).

## Методы интерфейса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [detectBrowser](detect-browser.md) | Определяет браузер по строке User-Agent | |

## Реализации {#implementations}

| Класс | Особенность реализации |
| --- | --- |
| `Bitrix\Main\Web\UserAgent\Detector` | Сначала распознает браузеры Битрикс24 по известным подстрокам, затем обращается к функции `get_browser`, если настроен `browscap`. Иначе возвращает `Browser` без названия браузера и платформы |

## Смотрите также

- [Browser](../browser/index.md)
- [DeviceType](../device-type/index.md)
- [Platform](../platform/index.md)
