---
title: Получить список прав PermissionDictionary::getList
description: Статический метод PermissionDictionary::getList возвращает список прав словаря. Ключ элемента — идентификатор права, значение — имя константы и уровень права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `PermissionDictionary::getList` возвращает список прав словаря. Список строится из констант класса, поэтому модулю не нужно объявлять права повторно.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\PermissionDictionary`:

```php
public static function getList(): array
```

## Возвращаемое значение

Метод возвращает массив. Ключ элемента — идентификатор права, то есть значение константы. Значение элемента — массив с ключами `NAME` и `LEVEL`.

| Ключ | Тип | Описание |
| --- | --- | --- |
| `NAME` | `string` | Имя константы, которая объявляет право |
| `LEVEL` | `int` | Уровень права: число разделителей `DELIMITER` в идентификаторе |

## Особенности

- Список метод получает рефлексией: берет константы вызывающего класса через `getConstants` класса `ReflectionClass`. В список попадают и константы, унаследованные от базового класса.
- Часть констант метод пропускает: `VALUE_NO`, `VALUE_YES`, `DELIMITER`, `TYPE_VARIABLES`, `TYPE_MULTIVARIABLES`, `TYPE_DEPENDENT_VARIABLES`, `TYPE_TOGGLER` и `HINT_PREFIX`.
- Константы `HINT_SUFFIX` в списке исключений нет, поэтому она остается в результате под ключом `_MSGVER_1` с именем `HINT_SUFFIX`.
- Ключом элемента служит значение константы. Если две константы объявляют одинаковое значение, в списке останется только последняя.
- Уровень права метод считает защищенным `getLevel`: `1` — уровень `0`, `1.2` — уровень `1`, `1.2.3` — уровень `2`.
- По этому списку работают защищенный `getName` и, через него, методы [getTitle](get-title.md) и [getPermission](get-permission.md).

## Примеры

**Пример.** В примере объявлен словарь `DemoPermissionDictionary` с тремя правами, одно из которых вложенное. Код выводит список прав:

```php
<?php
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoPermissionDictionary extends PermissionDictionary
{
    public const DEMO_VIEW = 1;
    public const DEMO_EDIT = '1.2';
    public const DEMO_DELETE = 2;
}

echo var_export(DemoPermissionDictionary::getList(), true) . "\n";
```

Код выведет:

```text
array (
  1 => 
  array (
    'NAME' => 'DEMO_VIEW',
    'LEVEL' => 0,
  ),
  '1.2' => 
  array (
    'NAME' => 'DEMO_EDIT',
    'LEVEL' => 1,
  ),
  2 => 
  array (
    'NAME' => 'DEMO_DELETE',
    'LEVEL' => 0,
  ),
  '_MSGVER_1' => 
  array (
    'NAME' => 'HINT_SUFFIX',
    'LEVEL' => 0,
  ),
)
```

В списке три объявленных права и унаследованная константа `HINT_SUFFIX` под ключом `_MSGVER_1`.

## Смотрите также

- [PermissionDictionary](index.md)
- [PermissionDictionary::getPermission](get-permission.md)
- [PermissionDictionary::getParentsPath](get-parents-path.md)
