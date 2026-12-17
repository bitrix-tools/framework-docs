---
title: Собрать решение о доступе Event::isAccess
description: Метод Event::isAccess объединяет решения обработчиков события проверки прав. Он учитывает только результаты EventResult с типом SUCCESS и возвращает false, если хотя бы один обработчик запретил доступ.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Event::isAccess` собирает ответы обработчиков в одно решение. Его вызывает контроллер доступа в методе [check](../../base-access-controller/check.md). Если событие `onBeforeCheck` вернуло ответ, отличный от `null`, `check` сразу возвращает этот ответ: правило не выполняется и событие `onAfterCheck` не отправляется. Ответ события `onAfterCheck` заменяет результат правила.

Сигнатура метода в классе `Bitrix\Main\Access\Event\Event`:

```php
public function isAccess(): ?bool
```

## Возвращаемое значение

Метод возвращает решение о доступе. Значение `true` метод возвращает, если все обработчики, которые дали решение, разрешили доступ. Значение `false` метод возвращает, если хотя бы один обработчик запретил доступ. Значение `null` метод возвращает, если ни один обработчик решения не дал.

## Особенности

- Метод перебирает результаты события, которые вернул базовый метод `getResults`. Результат другого класса, не [Bitrix\Main\Access\Event\EventResult](../event-result/index.md), метод пропускает.
- Результат с типом, отличным от `EventResult::SUCCESS`, метод пропускает. Решение обработчика действует, только если обработчик вернул результат успеха.
- Ответ, в котором метод [EventResult::isAccess](../event-result/is-access.md) вернул `null`, на итог не влияет. Такой результат не считается ни разрешением, ни запретом.
- Первое полученное решение метод записывает в переменную итога. Каждое следующее решение он объединяет с текущим через `&&`, поэтому запрет одного обработчика перевешивает разрешения остальных.
- Если подходящих результатов нет, метод возвращает `null`. Контроллер доступа считает такой ответ отсутствием решения и продолжает проверку.

## Примеры

**Пример.** Код создает событие и добавляет ему два результата: разрешение и запрет. Затем код создает второе событие с результатом без решения и тоже запрашивает ответ:

```php
<?php
use Bitrix\Main\Access\Event\Event;
use Bitrix\Main\Access\Event\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$event = new Event('demo', 'onBeforeCheck');
$event->addResult((new EventResult(EventResult::SUCCESS))->allowAccess());
$event->addResult((new EventResult(EventResult::SUCCESS))->forbidAccess());

var_export($event->isAccess());
echo PHP_EOL;

$event = new Event('demo', 'onBeforeCheck');
$event->addResult(new EventResult(EventResult::SUCCESS));

var_export($event->isAccess());
```

Код выведет:

```text
false
NULL
```

## Смотрите также

- [Event](index.md)
- [EventResult](../event-result/index.md)
- [EventResult::isAccess](../event-result/is-access.md)
- [BaseAccessController::check](../../base-access-controller/check.md)
