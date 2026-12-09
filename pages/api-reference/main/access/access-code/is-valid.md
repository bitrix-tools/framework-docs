---
title: Проверить формат кода доступа AccessCode::isValid
description: Статический метод AccessCode::isValid проверяет, подходит ли строка под один из форматов кода доступа, которые распознает класс AccessCode.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `AccessCode::isValid` проверяет, подходит ли строка под один из форматов кода доступа, например `U1`, `G1` или `DR15`. Модули вызывают метод перед тем, как сохранить код в настройках прав. Так поступает, например, метод [RoleUtil::updateRoleRelations](../role/role-util/update-role-relations.md), когда сохраняет [связи роли](../role/access-role-relation-table/index.md).

Сигнатура метода в классе `Bitrix\Main\Access\AccessCode`:

```php
public static function isValid($code): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `mixed` | Задает строку для проверки |

Сигнатура PHP не объявляет тип параметра. Метод передает значение в функцию `preg_match` без приведения, поэтому передавайте строку.

## Возвращаемое значение

Метод возвращает `true`, если строка подходит хотя бы под один шаблон из свойства `AccessCode::$map`, и `false`, если не подходит ни под один. Список форматов — в разделе [Форматы кодов](index.md#formats) на странице класса.

## Особенности

- Шаблоны учитывают регистр и проверяют строку от начала до конца. Например, для строк `'u1'` и `' U1'` с пробелом в начале метод возвращает `false`. Перевод строки в конце шаблоны допускают: для строки `"U1\n"` метод вернет `true`.
- Метод проверяет только формат. Существует ли пользователь, группа или отдел с таким идентификатором, метод не проверяет.

## Примеры

**Пример.** Код проверяет несколько строк и выводит результат для каждой:

```php
<?php
use Bitrix\Main\Access\AccessCode;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['U1', 'SG7_K', 'AE', 'u1', 'G'] as $code)
{
    echo $code . ': ' . var_export(AccessCode::isValid($code), true) . PHP_EOL;
}
```

Код выведет:

```text
U1: true
SG7_K: true
AE: true
u1: false
G: false
```

## Смотрите также

- [AccessCode::__construct](construct.md)
- [AccessCode::getEntityType](get-entity-type.md)
- [RoleUtil::updateRoleRelations](../role/role-util/update-role-relations.md)
