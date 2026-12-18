---
title: Задать постоянную ошибку Result::setPermanentError
description: Метод Result::setPermanentError записывает признак постоянной ошибки доставки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setPermanentError` записывает признак того, что ошибка доставки постоянная. Обработчики события по нему решают, менять ли статус записи окончательно.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setPermanentError($isPermanentError)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isPermanentError\* | `bool` | `true`, если ошибка постоянная |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение без приведения к логическому типу.

## Примеры

**Пример.** Код отмечает постоянную ошибку и выводит признак:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setPermanentError(true);

var_dump($result->isPermanentError());
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [isPermanentError](is-permanent-error.md)
- [isBlacklistable](is-blacklistable.md)
