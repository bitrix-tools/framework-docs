---
title: Получить фильтр доступных записей AccessibleController::getEntityFilter
description: Метод AccessibleController::getEntityFilter возвращает фильтр, который оставляет в выборке только записи, доступные пользователю контроллера для действия. Если фильтра нет, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleController::getEntityFilter` возвращает фильтр для выборки записей. Фильтр содержит условия, при которых в выборку попадают только записи, доступные пользователю контроллера для действия.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleController`:

```php
public function getEntityFilter(string $action, string $entityName, $params = null): ?array;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| action\* | `string` | Задает строку действия, например `document_read` |
| entityName\* | `string` | Задает имя набора записей, для которого нужен фильтр. Комментарий к интерфейсу советует передавать имя ORM-класса таблицы, например `UserFieldTable::class` |
| params | `mixed` | Задает данные для фильтра. По умолчанию — `null` |

Сигнатура PHP не объявляет тип параметра `params`.

## Возвращаемое значение

Метод возвращает массив условий фильтра. Если фильтр для действия недоступен, метод возвращает `null`.

## Особенности

Реализация [BaseAccessController::getEntityFilter](../base-access-controller/get-entity-filter.md) находит класс фильтра по строке действия и возвращает результат его метода `getFilter`. Если класса фильтра нет, она возвращает `null`.

## Примеры

**Пример.** Функция возвращает фильтр доступных записей или выбрасывает исключение, если у контроллера нет фильтра для действия. У контроллера пользовательских полей модуля `main` классов фильтров нет, поэтому функция выбрасывает исключение, а код выводит его сообщение:

```php
<?php
use Bitrix\Main\Access\AccessibleController;
use Bitrix\Main\UserField\Access\ActionDictionary;
use Bitrix\Main\UserField\Access\UserFieldAccessController;
use Bitrix\Main\UserFieldTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

function getAccessFilter(AccessibleController $controller, string $action, string $entityName): array
{
    $filter = $controller->getEntityFilter($action, $entityName);
    if ($filter === null)
    {
        throw new \LogicException('No access filter for action ' . $action);
    }

    return $filter;
}

try
{
    getAccessFilter(
        UserFieldAccessController::getInstance(1),
        ActionDictionary::ACTION_USER_FIELD_VIEW,
        UserFieldTable::class
    );
}
catch (\LogicException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет `No access filter for action user_field_view`.

## Смотрите также

- [AccessibleController::check](check.md)
- [BaseAccessController::getEntityFilter](../base-access-controller/get-entity-filter.md)
