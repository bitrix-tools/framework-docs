---
title: Задать тип объекта Result::setEntityType
description: Метод Result::setEntityType записывает тип объекта в результат доставки, а пустое значение сохраняет как null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setEntityType` записывает тип объекта, к которому относится письмо. Тип уточняет объект внутри модуля, например получателя рассылки.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setEntityType($entityType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityType\* | `string` | Тип объекта, например `rcpt`. Пустое значение метод сохраняет как `null` |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение как есть, кроме пустого: пустое значение записывается как `null`. Поэтому тип можно снять повторным вызовом с пустой строкой.

## Примеры

**Пример.** Код задает тип, выводит его, затем снимает значение пустой строкой и проверяет результат:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new Result();
$result->setEntityType('demo_letter');
echo $result->getEntityType() . PHP_EOL;

$result->setEntityType('');
var_dump($result->getEntityType());
```

Код выведет:

```text
demo_letter
NULL
```

## Смотрите также

- [getEntityType](get-entity-type.md)
- [isBelongTo](is-belong-to.md)
