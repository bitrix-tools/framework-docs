---
title: Задать идентификатор объекта Result::setEntityId
description: Метод Result::setEntityId записывает идентификатор объекта в результат доставки и возвращает объект для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::setEntityId` записывает идентификатор объекта, к которому относится письмо. Обработчик события передает это значение в фильтр запроса по своей таблице.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function setEntityId($entityId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| entityId\* | `string` | Идентификатор объекта, например идентификатор получателя рассылки |

## Возвращаемое значение

Метод возвращает объект `Result`, поэтому вызов можно продолжить другим методом.

## Особенности

Метод сохраняет значение как есть: приведение к целому типу есть только у вызывающего кода.

## Примеры

**Пример.** Код задает идентификатор объекта и выводит его:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = (new Result())->setEntityId('42');

echo $result->getEntityId() . PHP_EOL;
```

Код выведет:

```text
42
```

## Смотрите также

- [getEntityId](get-entity-id.md)
- [setEntityType](set-entity-type.md)
