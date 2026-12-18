---
title: Проверить ошибку доставки Result::isError
description: Метод Result::isError возвращает признак ошибки доставки или null, если признак не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::isError` сообщает, что доставка письма завершилась ошибкой. Контроллер выставляет этот признак для статусов `defered` и `bounced`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function isError()
```

## Возвращаемое значение

Метод возвращает значение свойства `isError`, которое записал [setError](set-error.md). Свойство объявлено без начального значения, поэтому до первого вызова сеттера метод возвращает `null`, а не `false`.

## Особенности

Метод не вычисляет ошибку сам: он возвращает только тот признак, который записал сеттер.

## Примеры

**Пример.** Код проверяет признак у нового результата, затем отмечает ошибку и снимает ее:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->isError());

$result->setError(true);
var_dump($result->isError());

$result->setError(false);
var_dump($result->isError());
```

Код выведет:

```text
NULL
bool(true)
bool(false)
```

## Смотрите также

- [setError](set-error.md)
- [isPermanentError](is-permanent-error.md)
