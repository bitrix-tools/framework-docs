---
title: Задать приоритет сообщения Context::setPriority
description: Метод Context::setPriority записывает приоритет сообщения константой PRIORITY_* и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Context::setPriority` записывает приоритет сообщения. Приоритет задают одной из констант `PRIORITY_HIGH`, `PRIORITY_NORMAL` или `PRIORITY_LOW`.

Сигнатура метода в классе `Bitrix\Main\Mail\Context`:

```php
public function setPriority($priority)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| priority\* | `int` | Приоритет сообщения. Обычно константа `PRIORITY_HIGH`, `PRIORITY_NORMAL` или `PRIORITY_LOW` |

## Возвращаемое значение

Метод возвращает объект `Context`, поэтому вызов можно продолжить другим методом.

## Особенности

Массовую рассылку модуль `sender` помечает значением `PRIORITY_LOW`. Модули `crm` и `bizproc` ставят то же значение в контексте писем из активностей.

## Примеры

**Пример.** Код задает низкий приоритет и выводит значение константы:

```php
<?php
use Bitrix\Main\Mail\Context;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$context = (new Context())->setPriority(Context::PRIORITY_LOW);

echo $context->getPriority() . PHP_EOL;
echo Context::PRIORITY_LOW . PHP_EOL;
```

Код выведет:

```text
3
3
```

## Смотрите также

- [Context::getPriority](get-priority.md)
- [Context](index.md)
