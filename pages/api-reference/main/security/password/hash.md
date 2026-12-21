---
title: Захешировать пароль Password::hash
description: Метод Password::hash хеширует пароль со случайной солью алгоритмом SHA-512, а при его недоступности — устаревшим способом соль и md5.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Password::hash` хеширует пароль и возвращает строку для хранения. Формат зависит от того, поддерживает ли PHP хеширование SHA-512.

Сигнатура метода в классе `Bitrix\Main\Security\Password`:

```php
public static function hash($password, $salt = null): string
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| password\* | `string` | Задает пароль |
| salt | `string` | Задает соль. По умолчанию — `null`, тогда соль случайная |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Метод возвращает строку `string` с солью и хешем. Формат зависит от константы `CRYPT_SHA512`:

#|
|| Условие | Формат | Длина ||
|| `CRYPT_SHA512 == 1` | `$6$` и соль, затем `$` и хеш: `$6${соль}${хеш}`. Соль — 16 символов | 106 байт ||
|| Иначе | Соль из 8 символов и сразу за ней md5-хеш от соли и пароля | 40 байт ||
|#

## Особенности

По умолчанию соль случайная: 16 символов функцией `Random::getString` для SHA-512 и 8 символов функцией `Random::getStringByAlphabet` для устаревшего формата. Поэтому один и тот же пароль дает разные хеши, и сравнивать хеши между собой нельзя, для сверки есть [equals](equals.md).

Своя соль нужна, только чтобы воспроизвести хеш, например в тестах. В рабочем коде соль не задают.

Для SHA-512 метод вызывает `crypt` с числом раундов по умолчанию — 5000.

## Примеры

**Пример.** Код хеширует пароль и выводит префикс и длину хеша:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hash = Password::hash('demo_password');

echo substr($hash, 0, 3) . ' ' . strlen($hash);
```

Код выведет `$6$ 106`.

**Пример.** Код хеширует один пароль дважды и сравнивает результаты:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = Password::hash('demo_password');
$second = Password::hash('demo_password');

echo $first === $second ? 'same' : 'different';
```

Код выведет `different`.

**Пример.** Код хеширует пароль с заданной солью и сверяет пароль с хешем:

```php
<?php
use Bitrix\Main\Security\Password;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$hash = Password::hash('demo_password', 'demo_salt_1234567');

var_dump(Password::equals($hash, 'demo_password'));
```

Код выведет `bool(true)`.

## Смотрите также

- [Сверить пароль с хешем](equals.md)
- [Проверить необходимость перехеширования](need-rehash.md)
