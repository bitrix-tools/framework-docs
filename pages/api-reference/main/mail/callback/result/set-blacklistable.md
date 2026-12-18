---
title: Задать допустимость черного списка Result::setBlacklistable
description: Метод Result::setBlacklistable записывает признак того, что адрес получателя можно занести в черный список.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setBlacklistable` записывает признак того, что адрес получателя допускает черный список. Контроллер проверяет его вместе с признаком постоянной ошибки и добавляет адрес в черный список.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setBlacklistable($isBlacklistable)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isBlacklistable\* | `bool` | `true`, если адрес можно занести в черный список |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение без приведения к логическому типу.

## Примеры

**Пример.** Код разрешает черный список для адреса и выводит признак:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setBlacklistable(true);

var_dump($result->isBlacklistable());
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [isBlacklistable](is-blacklistable.md)
- [setPermanentError](set-permanent-error.md)
