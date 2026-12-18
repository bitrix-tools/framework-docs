---
title: Задать идентификатор модуля Result::setModuleId
description: Метод Result::setModuleId записывает идентификатор модуля в результат доставки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setModuleId` записывает идентификатор модуля, которому принадлежит письмо. По этому значению обработчики события проверяют методом [isBelongTo](is-belong-to.md), что результат относится к их модулю.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setModuleId($moduleId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, например `sender` |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение как есть: приведение к строке есть только у вызывающего кода. Пустое значение метод тоже записывает как есть, а в [`Tracking::changeStatus`](../../tracking/change-status.md) пустой модуль отменяет фильтр события, и событие получают обработчики всех модулей.

## Примеры

**Пример.** Код задает идентификатор модуля и выводит его:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setModuleId('sender');

echo $result->getModuleId() . PHP_EOL;
```

Код выведет:

```text
sender
```

## Смотрите также

- [getModuleId](get-module-id.md)
- [isBelongTo](is-belong-to.md)
