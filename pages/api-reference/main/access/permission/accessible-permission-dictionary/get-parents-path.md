---
title: Получить путь предков права AccessiblePermissionDictionary::getParentsPath
description: Метод AccessiblePermissionDictionary::getParentsPath возвращает путь предков права — идентификатор без последнего уровня. Для права верхнего уровня метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessiblePermissionDictionary::getParentsPath` возвращает путь предков права. Путь нужен, чтобы связать вложенные права с родительскими: например, дочернее право нельзя выдать, если родительское запрещено.

Сигнатура метода в интерфейсе `Bitrix\Main\Access\Permission\AccessiblePermissionDictionary`:

```php
public static function getParentsPath(string $permissionId): ?string;
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| permissionId\* | `string` | Задает идентификатор права, для которого нужен путь предков |

## Возвращаемое значение

Метод возвращает строку — идентификатор без последнего уровня. Для права верхнего уровня, в идентификаторе которого нет разделителя `DELIMITER`, метод возвращает `null`.

## Особенности

- Базовая реализация в классе [PermissionDictionary](../permission-dictionary/index.md) работает с идентификатором как со строкой: разбивает его по разделителю `DELIMITER`, отбрасывает последний элемент и собирает остаток обратно.
- Метод возвращает только ближайшего предка. Полную цепочку предков получают повторными вызовами — так работает [recursiveValidatePermission](../permission-dictionary/recursive-validate-permission.md).
- Словарь прав метод не читает: наличие права в списке [getList](../permission-dictionary/get-list.md) не проверяется.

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

- [AccessiblePermissionDictionary](index.md)
- [PermissionDictionary::getParentsPath](../permission-dictionary/get-parents-path.md)
