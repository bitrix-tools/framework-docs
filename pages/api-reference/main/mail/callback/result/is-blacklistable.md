---
title: Проверить допустимость черного списка Result::isBlacklistable
description: Метод Result::isBlacklistable возвращает признак того, что адрес получателя можно занести в черный список, или null, если признак не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::isBlacklistable` сообщает, что адрес получателя можно занести в черный список. Контроллер выставляет признак, когда описание статуса равно `UNKNOWN_USER` или `UNROUTEABLE`.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function isBlacklistable()
```

## Возвращаемое значение

Метод возвращает значение свойства `isBlacklistable`, которое записал [setBlacklistable](set-blacklistable.md). Свойство объявлено без начального значения, поэтому до первого вызова сеттера метод возвращает `null`.

## Особенности

Контроллер заносит адрес в черный список, только когда выполнены оба условия: ошибка постоянная и признак черного списка выставлен. Один признак без второго записи в черный список не создает.

## Примеры

**Пример.** Код проверяет признак у нового результата, затем задает его:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->isBlacklistable());

$result->setBlacklistable(true);
var_dump($result->isBlacklistable());
```

Код выведет:

```text
NULL
bool(true)
```

## Смотрите также

- [setBlacklistable](set-blacklistable.md)
- [isPermanentError](is-permanent-error.md)
