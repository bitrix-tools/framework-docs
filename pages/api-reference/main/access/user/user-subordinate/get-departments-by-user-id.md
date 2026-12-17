---
title: Получить отделы пользователя UserSubordinate::getDepartmentsByUserId
description: Статический метод UserSubordinate::getDepartmentsByUserId возвращает идентификаторы отделов пользователя из поля UF_DEPARTMENT через UserTable.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `UserSubordinate::getDepartmentsByUserId` возвращает идентификаторы отделов пользователя. Метод выбирает поле `UF_DEPARTMENT` через [UserTable](../../../user-table/index.md) и объединяет значения из всех найденных строк. Метод [UserModel::getUserDepartments](../user-model/get-user-departments.md) вызывает его, чтобы получить отделы пользователя модели.

Сигнатура метода в классе `Bitrix\Main\Access\User\UserSubordinate`:

```php
public static function getDepartmentsByUserId(int $userId): array
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Задает идентификатор пользователя, чьи отделы нужно получить |

## Возвращаемое значение

Метод возвращает массив идентификаторов отделов. Значения идут в том порядке, в котором они записаны в поле `UF_DEPARTMENT`. Если поле пустое или хранит не массив, метод возвращает пустой массив.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\SystemException` | Установка без модуля `intranet`. ORM не находит поле `UF_DEPARTMENT` в описании `UserTable` |

## Особенности

- Поле `UF_DEPARTMENT` объявляет модуль `intranet`. На установке без модуля метод завершается исключением, потому что ORM не находит поле в описании `UserTable`.
- Результат метод сохраняет в статическом свойстве `$cache` с ключом `DEP_<идентификатор пользователя>`. Пустой результат тоже сохраняется, поэтому повторный вызов в том же скрипте не повторяет запрос.
- Существование пользователя метод не проверяет. Если пользователя с таким идентификатором нет, метод возвращает пустой массив.

## Примеры

**Пример.** Код выводит идентификаторы отделов пользователя с идентификатором `1` и их количество:

```php
<?php
use Bitrix\Main\Access\User\UserSubordinate;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$departments = UserSubordinate::getDepartmentsByUserId(1);

echo implode(', ', $departments) . PHP_EOL;
echo count($departments) . PHP_EOL;
```

Например: пользователь состоит в одном отделе с идентификатором `1`, поэтому код выводит идентификатор отдела и его количество.

```text
1
1
```

## Смотрите также

- [UserModel::getUserDepartments](../user-model/get-user-departments.md)
- [UserSubordinate::getSubordinate](get-subordinate.md)
- [UserTable](../../../user-table/index.md)
