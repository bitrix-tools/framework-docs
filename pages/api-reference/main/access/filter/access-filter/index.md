---
title: AccessFilter — фильтр выборки по правам доступа
description: Интерфейс Bitrix\Main\Access\Filter\AccessFilter описывает фильтр, который превращает права пользователя в условия фильтра ORM. Одна реализация обслуживает несколько объектов выборки.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Filter`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Интерфейс `AccessFilter` реализуют, когда подсистема прав ограничивает не отдельный объект, а список записей. Метод [getFilter](get-filter.md) превращает права пользователя в условия фильтра ORM, и эти условия передают в ключ `filter` метода `getList`. Возвращает фильтр [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md), создает его [FilterFactory](../filter-factory/index.md), а проверку одного объекта выполняют методы [AccessibleController](../../accessible-controller/index.md).

## Методы интерфейса

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает фильтр для контроллера доступа | |
| [getFilter](get-filter.md) | Возвращает условия фильтра для выборки записей объекта | |

## Реализации

В модуле `main` интерфейс реализует класс:

| Класс | Описание |
| --- | --- |
| [AbstractAccessFilter](../abstract-access-filter/index.md) | Абстрактный класс, основа для своих фильтров. Сохраняет контроллер в свойстве `$controller`, модель пользователя — в свойстве `$user` |

Реализации в других модулях:

| Класс | Описание |
| --- | --- |
| `Bitrix\Catalog\Access\Filter\StoreDocumentFilter` | Фильтр складских документов, их строк, отгрузок и строк отгрузок |
| `Bitrix\BIConnector\Access\Filter\DashboardViewFilter` | Фильтр дашбордов и групп дашбордов конструктора отчетов |

## Смотрите также

- [FilterFactory](../filter-factory/index.md)
- [BaseAccessController::getEntityFilter](../../base-access-controller/get-entity-filter.md)
- [AccessibleController](../../accessible-controller/index.md)
- [AccessibleUser](../../user/accessible-user/index.md)
