---
title: Проверить, отмечено ли поле приватным ScalarField::isPrivate
description: Метод ScalarField::isPrivate проверяет, отмечено ли поле приватным. Запрос запрещает приватное поле в фильтре, а в остальных частях запроса — пока не разрешит приватные поля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ScalarField::isPrivate` проверяет, отмечено ли поле приватным. Отметку ставит метод [configurePrivate](configure-private.md) или ключ `private` в массиве `parameters` конструктора.

По этой отметке запрос `Query` пропускает поле при выборке по маске и запрещает его в фильтре. В остальных частях запроса поле доступно только после [enablePrivateFields](../../query/query/enable-private-fields.md).

Сигнатура метода в классе `Bitrix\Main\ORM\Fields\ScalarField`:

```php
public function isPrivate()
```

## Возвращаемое значение

Метод возвращает `true`, если поле приватное, и `false`, если нет.

## Примеры

**Пример.** Код выводит приватные поля [UserTable](../../../user-table/index.md):

```php
<?php
use Bitrix\Main\UserTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (UserTable::getEntity()->getScalarFields() as $field)
{
    if ($field->isPrivate())
    {
        echo $field->getName() . "\n";
    }
}
```

Код выведет `PASSWORD`.

## Смотрите также

- [ScalarField::configurePrivate](configure-private.md)
- [Query::isFieldPrivate](../../query/query/is-field-private.md)
