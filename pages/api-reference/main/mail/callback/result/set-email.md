---
title: Задать адрес получателя Result::setEmail
description: Метод Result::setEmail записывает адрес получателя в результат доставки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setEmail` записывает адрес получателя, к которому относится статус доставки. По этому адресу контроллер заносит получателя в черный список.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setEmail($email)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| email\* | `string` | Адрес получателя, например `demo@example.ru` |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет адрес как есть и не проверяет его формат: проверку делает `Address`, который вызывает контроллер до заполнения результата.

## Примеры

**Пример.** Код задает адрес получателя и выводит его:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setEmail('demo@example.ru');

echo $result->getEmail() . PHP_EOL;
```

Код выведет:

```text
demo@example.ru
```

## Смотрите также

- [getEmail](get-email.md)
- [isBlacklistable](is-blacklistable.md)
