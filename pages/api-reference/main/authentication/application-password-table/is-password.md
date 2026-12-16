---
title: Проверить вид пароля приложения ApplicationPasswordTable::isPassword
description: Метод ApplicationPasswordTable::isPassword проверяет, что строка по виду похожа на пароль приложения — 16 строчных латинских букв без учета пробелов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ApplicationPasswordTable::isPassword` проверяет, что строка по виду похожа на пароль приложения. Метод не ищет пароль в базе. Вызовите его перед [findPassword](find-password.md), чтобы не искать пароль приложения, если пользователь ввел обычный пароль.

Сигнатура метода в классе `Bitrix\Main\Authentication\ApplicationPasswordTable`:

```php
public static function isPassword($password)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| password\* | `string` | Строка, которую ввел пользователь. Пробелы метод удаляет перед проверкой |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если после удаления пробелов в строке ровно 16 символов и все они — строчные латинские буквы от `a` до `z`. Иначе метод возвращает `false`. Для значения, которое не является строкой, метод тоже возвращает `false`.

## Примеры

**Пример.** Код проверяет пароль, введенный группами по четыре буквы, и обычный пароль:

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(ApplicationPasswordTable::isPassword('qkge wtkz yvqi umpy'));
var_dump(ApplicationPasswordTable::isPassword('Report-2026'));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [ApplicationPasswordTable::findPassword](find-password.md)
- [ApplicationPasswordTable::generatePassword](generate-password.md)
