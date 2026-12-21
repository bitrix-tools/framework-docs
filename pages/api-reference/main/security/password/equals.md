---
title: Сверить пароль с хешем Password::equals
description: Метод Password::equals хеширует введенный пароль так же, как он сохранен, и сравнивает строки в постоянное время через hash_equals.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Password::equals` сверяет пароль с сохраненным хешем. Формат хеша метод определяет по его длине, поэтому подходят и новые хеши `$6$`, и старые хеши с md5.

Сигнатура метода в классе `Bitrix\Main\Security\Password`:

```php
public static function equals($hash, $password, $original = true): bool
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| hash\* | `string` | Задает сохраненный хеш пароля |
| password\* | `string` | Задает пароль, который ввел пользователь |
| original | `bool` | Сравнивает строки как есть, если равен `false`. По умолчанию — `true` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает `true`, если пароль подходит к хешу, и `false`, если не подходит.

## Особенности

Формат хеша метод определяет по длине строки:

#|
|| Длина хеша | Формат ||
|| Больше 100 символов | SHA-512: соль берут из самого хеша и хешируют пароль заново методом [hash](hash.md) ||
|| Больше 32 символов | Устаревший формат «соль и md5»: соль — все символы до последних 32 ||
|| До 32 символов | Устаревший md5-хеш без соли ||
|#

Старые хеши тоже проверяются. Это совместимость с паролями, которые сохранены до перехода на SHA-512: пользователь входит со своим паролем, а пароль пересчитывают в новый формат при входе. Для новых паролей используйте только [hash](hash.md).

Сравнение выполняет функция `hash_equals`, поэтому время работы не зависит от того, сколько символов совпало.

При `original = false` метод не хеширует пароль, а сравнивает две строки как есть. Так проверяют контрольную строку, которую уже хранят в нужном виде.

## Примеры

**Пример.** Код сверяет верный и неверный пароль с одним хешем:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hash = Password::hash('demo_password');

var_dump(Password::equals($hash, 'demo_password'));
var_dump(Password::equals($hash, 'other_password'));
```

Код выведет:

```text
bool(true)
bool(false)
```

**Пример.** Код собирает устаревший хеш «соль и md5» и сверяет с ним пароль:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$salt = 'demo_salt';
$hash = $salt . md5($salt . 'demo_password');

var_dump(Password::equals($hash, 'demo_password'));
```

Код выведет `bool(true)`.

**Пример.** Код сравнивает строки как есть, без хеширования:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

var_dump(Password::equals('demo_password', 'demo_password', false));
var_dump(Password::equals(Password::hash('demo_password'), 'demo_password', false));
```

Код выведет:

```text
bool(true)
bool(false)
```

## Смотрите также

- [Захешировать пароль](hash.md)
- [Проверить необходимость перехеширования](need-rehash.md)
