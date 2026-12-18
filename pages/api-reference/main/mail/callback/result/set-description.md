---
title: Задать описание статуса Result::setDescription
description: Метод Result::setDescription записывает описание статуса доставки в результат и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setDescription` записывает описание статуса доставки, которое передал сервис отправки. По описанию контроллер решает, можно ли занести адрес в черный список.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setDescription($description)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| description\* | `string` | Описание статуса, например `UNKNOWN_USER` или `UNROUTEABLE` |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет описание как есть и сам не проверяет его по списку известных значений. Проверку делает `Callback\Controller::isBlacklistable`, когда заполняет результат.

## Примеры

**Пример.** Код задает описание статуса и выводит его:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setDescription('UNKNOWN_USER');

echo $result->getDescription() . PHP_EOL;
```

Код выведет:

```text
UNKNOWN_USER
```

## Смотрите также

- [getDescription](get-description.md)
- [isBlacklistable](is-blacklistable.md)
