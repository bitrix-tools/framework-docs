---
title: Получить список прав AccessiblePermissionDictionary::getList
description: Метод AccessiblePermissionDictionary::getList возвращает список прав словаря. Ключ элемента — идентификатор права, значение — имя константы и уровень права.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessiblePermissionDictionary::getList` возвращает список прав словаря. По этому списку подсистема доступа строит форму настроек и проверяет, что право известно словарю.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Permission\AccessiblePermissionDictionary`:

```php
public static function getList(): array;
```

## Возвращаемое значение

Метод возвращает массив. Ключ элемента — идентификатор права, значение — массив с ключами `NAME` и `LEVEL`:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `NAME` | `string` | Имя константы, которая объявляет право |
| `LEVEL` | `int` | Уровень права: число разделителей `DELIMITER` в идентификаторе |

## Особенности

- Базовая реализация в классе [PermissionDictionary](../permission-dictionary/index.md) собирает список рефлексией по константам вызывающего класса, поэтому модулю не нужно перечислять права повторно.
- Часть констант базовый класс в список не включает: `VALUE_NO`, `VALUE_YES`, `DELIMITER`, `TYPE_VARIABLES`, `TYPE_MULTIVARIABLES`, `TYPE_DEPENDENT_VARIABLES`, `TYPE_TOGGLER` и `HINT_PREFIX`.
- Если две константы объявляют одинаковое значение, в списке остается только последняя: ключом элемента служит значение константы.
- Уровень права базовый класс считает по разделителю `DELIMITER`: для `1` уровень `0`, для `1.2` — `1`.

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

## Смотрите также

- [AccessiblePermissionDictionary](index.md)
- [PermissionDictionary::getList](../permission-dictionary/get-list.md)
