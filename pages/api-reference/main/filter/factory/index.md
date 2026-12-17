---
title: Factory — создание фильтра по типу объекта
description: Класс Bitrix\Main\Filter\Factory создает фильтр Filter по имени типа объекта и собирает обработчики из события OnBuildFilterFactoryMethods.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `Factory` создает фильтр [Filter](../filter/index.md), когда код знает тип объекта и параметры настроек, но не выбирает провайдер данных. Конструктор [__construct](../filter/construct.md) требует готовый провайдер, а `Factory` находит его по имени типа объекта.

Обработчики типов возвращает событие `OnBuildFilterFactoryMethods`. Модуль `main` регистрирует обработчик `FactoryMain` в `main/install/index.php`, он отвечает на тип `USER`. Свои обработчики есть у модулей `socialnetwork` (`FactorySocialnetwork`) и `intranet` (`FactoryIntranet`).

Так фильтр получают контроллер `Bitrix\Main\Controller\Filter\Base` и селектор объектов инфоблока `Bitrix\Iblock\Component\Selector\Entity`.

Класс относится к подсистеме фильтров ядра. Не путайте его с интерфейсом [Bitrix\Main\Access\Filter\FilterFactory](../../access/filter/filter-factory/index.md) из подсистемы прав, у которого другая задача и отдельная страница [FilterFactory](../../access/filter/filter-factory/index.md).

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [createEntityFilter](create-entity-filter.md) | Создает фильтр по типу объекта | |

## Смотрите также

- [Filter](../filter/index.md)
- [Создать фильтр Filter::__construct](../filter/construct.md)
- [EventResult — результат обработчика события](../../event-result/index.md)
