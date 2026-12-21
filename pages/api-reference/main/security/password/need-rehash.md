---
title: Проверить необходимость перехеширования Password::needRehash
description: Метод Password::needRehash сообщает, что хеш пароля сохранен в устаревшем формате и пароль пора пересчитать.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Password::needRehash` проверяет, в каком формате сохранен хеш. Устаревший хеш пересчитывают методом [hash](hash.md), когда пользователь ввел верный пароль при входе.

Сигнатура метода в классе `Bitrix\Main\Security\Password`:

```php
public static function needRehash($hash): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash\* | `string` | Задает сохраненный хеш пароля |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает `true`, если хеш в устаревшем формате и пароль стоит пересчитать, и `false`, если формат актуальный.

## Особенности

Проверка зависит от константы `CRYPT_SHA512`:

#|
|| Условие | Устаревшим считается ||
|| `CRYPT_SHA512 == 1` | Любой хеш длиной не больше 100 символов: новые хеши `$6$` длиннее ||
|| Иначе | Любой хеш длиной не больше 32 символов: устаревшие хеши «соль и md5» длиннее ||
|#

Метод смотрит только на длину строки и не проверяет сам пароль. Поэтому перехешируют после того, как [equals](equals.md) подтвердил пароль: иначе можно перезаписать хеш неверным паролем.

## Примеры

**Пример.** Код проверяет новый хеш:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Password::needRehash(Password::hash('demo_password')));
```

Код выведет `bool(false)`.

**Пример.** Код проверяет устаревший хеш «соль и md5»:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$salt = 'demo_salt';
$hash = $salt . md5($salt . 'demo_password');

var_dump(Password::needRehash($hash));
```

Код выведет `bool(true)`.

## Смотрите также

- [Захешировать пароль](hash.md)
- [Сверить пароль с хешем](equals.md)
