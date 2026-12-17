---
title: Разрешить доступ Access\Event\EventResult::allowAccess
description: Метод Access\Event\EventResult::allowAccess записывает в результат решение о разрешении доступа и возвращает объект результата, поэтому вызов можно объединить в цепочку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `allowAccess` записывает в результат решение о разрешении доступа. Обработчик события `onBeforeCheck` или `onAfterCheck` возвращает такой результат, чтобы контроллер доступа разрешил действие.

Сигнатура метода в классе `Bitrix\Main\Access\Event\EventResult`:

```php
public function allowAccess(): self
```

## Возвращаемое значение

Метод возвращает тот же объект результата, поэтому вызов объединяется в цепочку с конструктором и другими методами.

**Пример.** Результат создает конструктор, решение записывает метод:

```php
(new EventResult(EventResult::SUCCESS))->allowAccess();
```

## Особенности

- Метод записывает значение `true` в защищенное свойство `$isAccess`. Тип результата метод не меняет, тип задает конструктор.
- Контроллер доступа учитывает результат, только если у него тип `EventResult::SUCCESS`. Результат с другим типом класс [Bitrix\Main\Access\Event\Event](../event/index.md) пропускает.

## Примеры

**Пример.** Код создает объект события и добавляет два результата с разрешением, затем выводит решение события:

```php
<?php
use Bitrix\Main\Access\Event\Event;
use Bitrix\Main\Access\Event\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$event = new Event('demo.controller', 'onBeforeCheck', []);
$event->addResult((new EventResult(EventResult::SUCCESS))->allowAccess());
$event->addResult((new EventResult(EventResult::SUCCESS))->allowAccess());

var_export($event->isAccess());
```

Код выведет `true`.

## Смотрите также

- [EventResult::forbidAccess](forbid-access.md)
- [EventResult::isAccess](is-access.md)
- [EventResult](index.md)
