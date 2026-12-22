---
title: Получить идентификаторы пользователей почты FinderDestTable::getMailUserId
description: Метод FinderDestTable::getMailUserId выбирает из кодов получателей вида U1 пользователей почты и возвращает их идентификаторы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `FinderDestTable::getMailUserId` выбирает из кодов получателей коды пользователей и возвращает идентификаторы пользователей почты среди них. У пользователя почты поле `EXTERNAL_AUTH_ID` равно `email`.

Сигнатура метода в классе `Bitrix\Main\FinderDestTable`:

```php
public static function getMailUserId($code)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| code\* | `string` \| `array` | Задает код получателя или массив кодов, например `U1` или `['U1', 'SG3']` |

## Возвращаемое значение

Метод возвращает массив идентификаторов пользователей почты. Идентификаторы — строки, например `'15'`. Если среди кодов нет пользователей почты, метод возвращает пустой массив.

## Особенности

- Метод берет только коды вида `U<число>` с прописной буквой `U`. Коды групп, отделов и других получателей не подходят, как и код `u1` в нижнем регистре.
- Если среди кодов есть коды пользователей, метод читает пользователей одним запросом к [UserTable](../user-table/index.md). Порядок идентификаторов в результате может не совпадать с порядком кодов.
- Метод не проверяет активность пользователя.

## Примеры

**Пример.** Код проверяет коды получателей. Пользователь с идентификатором `1` — не пользователь почты, остальные коды — не коды пользователей:

```php
<?php
use Bitrix\Main\FinderDestTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$mailUserIds = FinderDestTable::getMailUserId(['U1', 'SG3', 'DR5']);

var_dump($mailUserIds);
```

Код выведет `array(0) { }`.

## Смотрите также

- [FinderDestTable](index.md)
- [FinderDestTable::convertRights](convert-rights.md)
- [UserTable::getExternalUserTypes](../user-table/get-external-user-types.md)
