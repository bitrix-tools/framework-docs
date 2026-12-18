---
title: Получить приоритет сообщения Context::getPriority
description: Метод Context::getPriority возвращает приоритет сообщения или null, если приоритет не задавали.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::getPriority` возвращает приоритет сообщения. Если приоритет не задавали, метод возвращает `null`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function getPriority()
```

## Возвращаемое значение

Метод возвращает значение свойства `priority`, которое записал [setPriority](set-priority.md). До первого вызова сеттера свойство не заполнено.

## Примеры

**Пример.** Код проверяет приоритет нового контекста, затем задает обычный приоритет:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = new Context();
var_dump($context->getPriority());

$context->setPriority(Context::PRIORITY_NORMAL);
echo $context->getPriority() . PHP_EOL;
```

Код выведет:

```text
NULL
2
```

## Смотрите также

- [Context::setPriority](set-priority.md)
