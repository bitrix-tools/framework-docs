---
title: Найти пароль приложения ApplicationPasswordTable::findPassword
description: Метод ApplicationPasswordTable::findPassword сравнивает введенное значение с паролями приложений пользователя и возвращает найденную запись или false.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ApplicationPasswordTable::findPassword` сравнивает значение с паролями приложений пользователя и возвращает запись совпавшего пароля. По записи видно, для какого приложения создан пароль.

Сигнатура метода в классе `Bitrix\Main\Authentication\ApplicationPasswordTable`:

```php
public static function findPassword($userId, $password, $passwordOriginal = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| userId\* | `int` | Идентификатор пользователя, среди паролей которого метод ищет совпадение |
| password\* | `string` | Значение для проверки. Если `passwordOriginal` равен `true` — пароль, который ввел пользователь. Пробелы метод удаляет. Если `false` — хеш пароля, метод сравнивает его с полем `PASSWORD` без изменений |
| passwordOriginal | `bool` | Признак, что в `password` передан сам пароль, а не хеш. По умолчанию — `true` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает массив с ключами совпавшей записи. Если совпало несколько паролей, метод возвращает последний созданный. Если совпадения нет, метод возвращает `false`.

#|
|| Ключ | Описание ||
|| ID<br>`string` | Идентификатор пароля. Метод возвращает значение из базы без приведения к `int` ||
|| PASSWORD<br>`string` | Хеш пароля из базы ||
|| APPLICATION_ID<br>`string` | Идентификатор приложения, для которого создан пароль ||
|#

## Примеры

**Пример.** Код проверяет значение, которое пользователь с идентификатором `1` ввел вместо пароля, и выводит приложение:

```php
<?php
use Bitrix\Main\Authentication\ApplicationPasswordTable;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$userId = 1;
$typed = 'qkge wtkz yvqi umpy';

if (ApplicationPasswordTable::isPassword($typed))
{
    $appPassword = ApplicationPasswordTable::findPassword($userId, $typed);

    if ($appPassword !== false)
    {
        echo 'Application: ' . $appPassword['APPLICATION_ID'];
    }
    else
    {
        echo 'Application password not found';
    }
}
```

Если у пользователя есть такой пароль приложения `demo_reports`, код выведет:

```text
Application: demo_reports
```

## Смотрите также

- [ApplicationPasswordTable::isPassword](is-password.md)
- [ApplicationPasswordTable::generatePassword](generate-password.md)
