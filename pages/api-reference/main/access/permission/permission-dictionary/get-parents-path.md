---
title: Получить путь предков права PermissionDictionary::getParentsPath
description: Статический метод PermissionDictionary::getParentsPath возвращает путь предков права — идентификатор без последнего уровня. Для права верхнего уровня метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `PermissionDictionary::getParentsPath` возвращает путь предков права. Метод отбрасывает последний уровень идентификатора, поэтому для права `1.2.3` он вернет `1.2`, а для права `1.2` — `1`.

Сигнатура метода в классе `Bitrix\Main\Access\Permission\PermissionDictionary`:

```php
public static function getParentsPath(string $permissionId): ?string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `string` | Задает идентификатор права, для которого нужен путь предков |

## Возвращаемое значение

Метод возвращает строку — идентификатор без последнего уровня. Для права верхнего уровня, в идентификаторе которого нет разделителя `DELIMITER`, метод возвращает `null`.

## Особенности

- Метод работает с идентификатором как со строкой: разбивает ее по разделителю `DELIMITER`, отбрасывает последний элемент и собирает остаток обратно. Словарь прав метод не читает и наличие права не проверяет.
- Метод возвращает только ближайшего предка. Полная цепочка предков получается повторными вызовами — так работает [recursiveValidatePermission](recursive-validate-permission.md).
- Защищенный метод `validateRow` класса `AccessPermissionTable` вызывает `getParentsPath`, когда проверяет, что дочернее право не выдано при запрещенном родительском.

## Примеры

**Пример.** Код запрашивает путь предков для трех идентификаторов: вложенного права, права первого уровня и права верхнего уровня:

```php
<?php
use Bitrix\Main\Access\Permission\PermissionDictionary;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo var_export(PermissionDictionary::getParentsPath('1.2.3'), true) . "\n";
echo var_export(PermissionDictionary::getParentsPath('1.2'), true) . "\n";
echo var_export(PermissionDictionary::getParentsPath('1'), true) . "\n";
```

Код выведет:

```text
'1.2'
'1'
NULL
```

## Смотрите также

- [PermissionDictionary](index.md)
- [PermissionDictionary::recursiveValidatePermission](recursive-validate-permission.md)
- [AccessPermissionTable](../access-permission-table/index.md)
