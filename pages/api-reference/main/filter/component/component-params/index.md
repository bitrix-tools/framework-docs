---
title: ComponentParams — параметры компонента main.ui.filter
description: Класс Bitrix\Main\Filter\Component\ComponentParams собирает массив параметров компонента main.ui.filter из объекта Filter.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Filter\Component`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ComponentParams` превращает объект [Filter](../../filter/index.md) в массив параметров компонента `bitrix:main.ui.filter`. Массив передают в компонент, чтобы фильтр получил идентификатор, поля и оформление.

Класс нужен, когда страница строит фильтр по объекту `Filter` и подключает компонент через фасад `Bitrix\UI\Toolbar\Facade\Toolbar` или напрямую. Метод [get](get.md) создает объект и сразу возвращает параметры, метод [getParams](get-params.md) работает на готовом объекте.

Не путайте класс с `Bitrix\Main\Grid\Component\ComponentParams`. Тот класс собирает параметры грида, а не фильтра.

В компоненте `biconnector.apachesuperset.dashboard.list` модуля `biconnector` результат метода [get](get.md) передают в метод `addFilter` фасада `Bitrix\UI\Toolbar\Facade\Toolbar`. Фасад подключает `bitrix:main.ui.filter` и передает параметры в компонент. Похожее место — компонент `ai.prompt.library.grid`.

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает объект параметров для фильтра | |
| [get](get.md) | Создает объект и возвращает параметры компонента | |
| [getParams](get-params.md) | Возвращает параметры компонента для фильтра | |

## Смотрите также

- [Filter](../../filter/index.md)
- [Filter::getID](../../filter/get-id.md)
- [Filter::getFieldArrays](../../filter/get-field-arrays.md)
- [Factory](../../factory/index.md)
