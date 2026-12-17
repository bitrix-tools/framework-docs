---
title: Запретить доступ Access\Event\EventResult::forbidAccess
description: Метод Access\Event\EventResult::forbidAccess записывает в результат решение о запрете доступа и возвращает объект результата, поэтому вызов можно объединить в цепочку.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `forbidAccess` записывает в результат решение о запрете доступа. Обработчик события `onBeforeCheck` или `onAfterCheck` возвращает такой результат, чтобы контроллер доступа запретил действие.

Сигнатура метода в классе `Bitrix\Main\Access\Event\EventResult`:

```php
public function forbidAccess(): self
```

## Возвращаемое значение

Метод возвращает тот же объект результата, поэтому вызов объединяется в цепочку с конструктором и другими методами.

**Пример.** Результат создает конструктор, решение записывает метод:

```php
(new EventResult(EventResult::SUCCESS))->forbidAccess();
```

## Особенности

- Метод записывает значение `false` в защищенное свойство `$isAccess`. Тип результата метод не меняет, тип задает конструктор.
- Один запрет перевешивает разрешения других обработчиков. Класс [Bitrix\Main\Access\Event\Event](../event/index.md) объединяет решения по «и», поэтому действие запрещено, если его запретил хотя бы один обработчик.

## Примеры

**Пример.** Код создает объект события и добавляет два результата, один с разрешением и один с запретом, затем выводит решение события:

```php
<?php
use Bitrix\Main\Access\Event\Event;
use Bitrix\Main\Access\Event\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$event = new Event('demo.controller', 'onBeforeCheck', []);
$event->addResult((new EventResult(EventResult::SUCCESS))->allowAccess());
$event->addResult((new EventResult(EventResult::SUCCESS))->forbidAccess());

var_export($event->isAccess());
```

Код выведет `false`.

## Смотрите также

- [EventResult::allowAccess](allow-access.md)
- [EventResult::isAccess](is-access.md)
- [EventResult](index.md)
