---
title: Получить описание статуса Result::getDescription
description: Метод Result::getDescription возвращает описание статуса доставки или null, если описание не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::getDescription` возвращает описание статуса доставки, например `UNKNOWN_USER`. Контроллер записывает сюда поле `statusDescription` уведомления.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function getDescription()
```

## Возвращаемое значение

Метод возвращает значение свойства `description`, которое записал [setDescription](set-description.md). До первого вызова сеттера свойство не заполнено, и метод возвращает `null`.

## Особенности

По этому значению контроллер вычисляет признак [isBlacklistable](is-blacklistable.md). Сам метод значение не разбирает.

## Примеры

**Пример.** Код проверяет описание у нового результата, затем задает его и выводит значение:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
var_dump($result->getDescription());

$result->setDescription('UNKNOWN_USER');
echo $result->getDescription() . PHP_EOL;
```

Код выведет:

```text
NULL
UNKNOWN_USER
```

## Смотрите также

- [setDescription](set-description.md)
- [isBlacklistable](is-blacklistable.md)
