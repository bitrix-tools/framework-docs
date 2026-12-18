---
title: Задать признак ошибки Result::setError
description: Метод Result::setError записывает признак ошибки доставки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setError` записывает признак того, что доставка письма завершилась ошибкой. Обработчики события проверяют его методом [isError](is-error.md), чтобы отличить успешную доставку от сбоя.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setError($isError)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| isError\* | `bool` | `true`, если доставка завершилась ошибкой |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение без приведения к логическому типу. Логические признаки контроллер вычисляет сам по статусу уведомления.

## Примеры

**Пример.** Код отмечает результат как ошибку и выводит признак:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setError(true);

var_dump($result->isError());
```

Код выведет:

```text
bool(true)
```

## Смотрите также

- [isError](is-error.md)
- [setPermanentError](set-permanent-error.md)
