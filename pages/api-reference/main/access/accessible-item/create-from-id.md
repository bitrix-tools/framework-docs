---
title: Создать объект по идентификатору AccessibleItem::createFromId
description: Статический метод AccessibleItem::createFromId создает объект для проверки прав по его идентификатору. Контроллер доступа может создавать им объект, когда проверяет действие по идентификатору.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessibleItem::createFromId` создает объект для проверки прав по идентификатору. Контроллер доступа может вызывать его в защищенном методе `loadItem`, когда проверяет действие методом `checkByItemId`. Так устроен, например, контроллер пользовательских полей `Bitrix\Main\UserField\Access\UserFieldAccessController`.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\AccessibleItem`:

```php
public static function createFromId(int $itemId): AccessibleItem;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId\* | `int` | Задает идентификатор объекта |

## Возвращаемое значение

Метод возвращает объект, который реализует интерфейс `AccessibleItem`.

## Особенности

Реализация может сузить тип возвращаемого значения до своего класса. Например, `Bitrix\Mail\Access\Model\MailboxModel` и `Bitrix\Tasks\Flow\Access\FlowModel` объявляют метод так: `public static function createFromId(int $itemId): self`.

Интерфейс не задает, загружает ли метод данные объекта и возвращает ли тот же объект при повторном вызове. Это решает реализация. Например, `Bitrix\Main\UserField\Access\Model\UserFieldModel::createFromId` при каждом вызове создает новый объект и только запоминает идентификатор.

## Примеры

**Пример.** Функция создает объекты для проверки прав по списку идентификаторов. Функция получает класс объекта в параметре, поэтому работает с любой реализацией интерфейса. Код создает модели пользовательских полей и выводит их идентификаторы:

```php
<?php
use Bitrix\Main\Access\AccessibleItem;
use Bitrix\Main\UserField\Access\Model\UserFieldModel;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

/**
 * @param class-string<AccessibleItem> $itemClass
 * @return AccessibleItem[]
 */
function createAccessItems(string $itemClass, array $ids): array
{
    if (!is_subclass_of($itemClass, AccessibleItem::class))
    {
        throw new \InvalidArgumentException('Class must implement AccessibleItem');
    }

    $items = [];
    foreach ($ids as $id)
    {
        $items[] = $itemClass::createFromId((int)$id);
    }

    return $items;
}

foreach (createAccessItems(UserFieldModel::class, [12, 15]) as $item)
{
    echo $item->getId() . PHP_EOL;
}
```

Код выведет `12` и `15`.

## Смотрите также

- [AccessibleItem::getId](get-id.md)
- [AccessibleUser::createFromId](../user/accessible-user/create-from-id.md)
