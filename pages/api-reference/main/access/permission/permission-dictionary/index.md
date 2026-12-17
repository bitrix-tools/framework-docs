---
title: PermissionDictionary — базовый словарь прав доступа
description: Абстрактный класс Bitrix\Main\Access\Permission\PermissionDictionary — основа словаря прав модуля. Наследник объявляет права константами, а методы класса отдают их описание, тип, список и путь предков.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Access\Permission`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `PermissionDictionary` — базовый словарь прав доступа модуля. Класс абстрактный: модуль наследует его и объявляет свои права константами. Имя константы становится именем языковой фразы, из которой класс берет название права, а значение константы — идентификатором права в системе прав.

К классу приходят за описанием права и за списком прав: по этим данным строят форму настроек прав и проверяют набор прав роли. Словари модулей перечислены в разделе «Наследники».

## Константы класса

| Константа | Значение | Назначение |
| --- | --- | --- |
| `VALUE_NO` | `0` | Значение права «не выдано». Используется в `AccessPermissionTable::updateChildPermission` и `AccessPermissionTable::validateRow` |
| `VALUE_YES` | `1` | Значение права «выдано». Используется в `AccessPermissionTable::updateChildPermission` |
| `DELIMITER` | `.` | Разделитель уровней в идентификаторе права. Используется в методах `getParentsPath`, `getLevel` |
| `TYPE_TOGGLER` | `toggler` | Тип права по умолчанию. Его возвращает метод [getType](get-type.md) и подставляет метод [getPermission](get-permission.md) |
| `TYPE_VARIABLES` | `variables` | Тип права, который используют наследники. Например, словарь модуля `sign` |
| `TYPE_MULTIVARIABLES` | `multivariables` | Тип права, который используют наследники. Например, словарь модуля `biconnector` |
| `TYPE_DEPENDENT_VARIABLES` | `dependent_variables` | Тип права, который используют наследники. Например, словари модулей `biconnector` и `note` |
| `HINT_PREFIX` | `HINT_` | Префикс ключа языковой фразы с подсказкой права. Используется в методе [getPermission](get-permission.md) |
| `HINT_SUFFIX` | `_MSGVER_1` | Второй вариант суффикса ключа подсказки. Используется в методе [getPermission](get-permission.md) |

## Методы класса

| Метод | Описание | С версии |
| --- | --- | --- |
| [getType](get-type.md) | Возвращает тип права | |
| [getPermission](get-permission.md) | Возвращает описание права: идентификатор, тип, название и подсказку | |
| [getTitle](get-title.md) | Возвращает название права из языковой фразы | |
| [getList](get-list.md) | Возвращает список прав словаря с именем константы и уровнем | |
| [getParentsPath](get-parents-path.md) | Возвращает путь предков права | |
| [recursiveValidatePermission](recursive-validate-permission.md) | Проверяет право в наборе с учетом всех предков | |

## Наследники

| Класс | Модуль | Особенность |
| --- | --- | --- |
| `Bitrix\Mail\Access\Permission\PermissionDictionary` | `mail` | Переопределяет `getTitle`, `getType`, `getHint` и `getVariables`: добавляет два варианта кода языковой фразы и границы значений для каждого типа права |
| `Bitrix\HumanResources\Access\Permission\PermissionDictionary` | `humanresources` | Переопределяет `getTitle`, `getType`, `getHint` и `getVariables`, часть названий и подсказок подменяет через коды `_MSGVER_1` |
| `Bitrix\Main\UserField\Access\Permission\PermissionDictionary` | `main` | Объявляет константу `USER_FIELD_VIEW`, методы класса не переопределяет |
| `Bitrix\Sender\Access\Permission\PermissionDictionary` | `sender` | Объявляет константы прав рассылок и рекламы, методы класса не переопределяет |
| `Bitrix\Sign\Access\Permission\PermissionDictionary` | `sign` | Переопределяет `getType` и `getTitle`: тип `TYPE_VARIABLES` получает право с именем, остальные права дают пустую строку; название берется из своего кода языковой фразы |
| `Bitrix\Tasks\Access\Permission\PermissionDictionary` | `tasks` | Объявляет константы прав задач, методы класса не переопределяет |
| `Bitrix\Biconnector\Access\Permission\PermissionDictionary` | `biconnector` | Финальный класс: переопределяет `getPermission`, использует типы `TYPE_MULTIVARIABLES` и `TYPE_DEPENDENT_VARIABLES` и значение `VALUE_VARIATION_ALL` |
| `Bitrix\Note\Internal\Access\Permission\PermissionDictionary` | `note` | Финальный класс: переопределяет `getPermission`, строит права коллекций и использует тип `TYPE_DEPENDENT_VARIABLES` |
| `Bitrix\Bizproc\Internal\Access\Permission\PermissionDictionary` | `bizproc` | Финальный класс: переопределяет `getPermission` и `getList`, объявляет значения `VALUE_VARIATION_ALL`, `VALUE_VARIATION_OWN`, `VALUE_VARIATION_DOCUMENT_READ`, `VALUE_VARIATION_DOCUMENT_WRITE` |

## Особенности

- Идентификатор права строится по уровням. Разделитель уровней — константа `DELIMITER` со значением `.`: право `1.2` дочернее к праву `1`, право `1` относится к верхнему уровню.
- Уровень права считает защищенный метод `getLevel`: это число разделителей в идентификаторе. У права `1` уровень `0`, у права `1.2` уровень `1`.
- Метод [getPermission](get-permission.md) отдает описание права, из которого форма настроек прав строит поля права. Так поступает конфигуратор прав каталога товаров: он обходит права каждого раздела формы и добавляет описание права в ответ.
- Защищенный метод `RoleUtil::validatePermissions` перед сохранением прав роли вызывает [recursiveValidatePermission](recursive-validate-permission.md) для первого права набора: `return` в нем стоит внутри `foreach`, поэтому проверка останавливается на первом праве.
- Константы `TYPE_VARIABLES`, `TYPE_MULTIVARIABLES` и `TYPE_DEPENDENT_VARIABLES` класс объявляет, но в базовых методах не использует: [getType](get-type.md) всегда возвращает `TYPE_TOGGLER`, а тип в описании права фиксирован. Наследники применяют эти константы в собственных реализациях методов словаря.
- Метод [getPermission](get-permission.md) не вызывает [getType](get-type.md). Одного переопределения `getType` недостаточно, чтобы изменить вид поля права в форме настроек: наследник переопределяет и `getPermission`.

## Смотрите также

- [AccessPermissionTable](../access-permission-table/index.md)
- [RoleUtil](../../role/role-util/index.md)
