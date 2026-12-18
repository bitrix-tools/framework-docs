---
title: Проверить постоянную ошибку Result::isPermanentError
description: Метод Result::isPermanentError возвращает признак постоянной ошибки доставки или null, если признак не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::isPermanentError` сообщает, что ошибка доставки постоянная и повторная отправка не поможет. Контроллер выставляет этот признак для статуса `bounced`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function isPermanentError()
```

## Возвращаемое значение

Метод возвращает значение свойства `isPermanentError`, которое записал [setPermanentError](set-permanent-error.md). Свойство объявлено без начального значения, поэтому до первого вызова сеттера метод возвращает `null`.

## Особенности

Метод не связан с [isError](is-error.md): постоянной может быть только ошибка, но отдельной проверки в методе нет, он возвращает записанный признак.

## Примеры

**Пример.** Код проверяет признак у нового результата, затем задает постоянную ошибку:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->isPermanentError());

$result->setPermanentError(true);
var_dump($result->isPermanentError());
```

Код выведет:

```text
NULL
bool(true)
```

## Смотрите также

- [setPermanentError](set-permanent-error.md)
- [isError](is-error.md)
