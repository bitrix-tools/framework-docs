---
title: Получить решение о доступе Access\Event\EventResult::isAccess
description: Метод Access\Event\EventResult::isAccess возвращает решение обработчика о доступе. Если обработчик не вызывал allowAccess или forbidAccess, метод возвращает null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `isAccess` возвращает решение, которое записал обработчик. Класс [Bitrix\Main\Access\Event\Event](../event/index.md) вызывает метод у каждого ответа, когда контроллер доступа собирает решение по событию.

Сигнатура метода в классе `Bitrix\Main\Access\Event\EventResult`:

```php
public function isAccess(): ?bool
```

## Возвращаемое значение

| Значение | Когда возвращается |
| --- | --- |
| `true` | Обработчик вызвал [allowAccess](allow-access.md) |
| `false` | Обработчик вызвал [forbidAccess](forbid-access.md) |
| `null` | Обработчик не вызывал ни один из этих методов. Значение по умолчанию — `null` |

## Особенности

- Свойство `$isAccess` объявлено со значением `null`, поэтому новый результат без вызова `allowAccess` или `forbidAccess` на решение не влияет. Класс [Bitrix\Main\Access\Event\Event](../event/index.md) пропускает такие ответы.
- Класс [Bitrix\Main\Access\Event\Event](../event/index.md) объединяет решения нескольких обработчиков по «и», поэтому один запрет перевешивает разрешения.

## Примеры

**Пример.** Код создает три результата, с разрешением, с запретом и без решения, и выводит значение каждого:

```php
<?php
use Bitrix\Main\Access\Event\EventResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$allowed = (new EventResult(EventResult::SUCCESS))->allowAccess();
$forbidden = (new EventResult(EventResult::SUCCESS))->forbidAccess();
$neutral = new EventResult(EventResult::SUCCESS);

var_export($allowed->isAccess());
echo PHP_EOL;
var_export($forbidden->isAccess());
echo PHP_EOL;
var_export($neutral->isAccess());
```

Код выведет:

```text
true
false
NULL
```

## Смотрите также

- [EventResult::allowAccess](allow-access.md)
- [EventResult::forbidAccess](forbid-access.md)
- [BaseAccessController::check](../../base-access-controller/check.md)
