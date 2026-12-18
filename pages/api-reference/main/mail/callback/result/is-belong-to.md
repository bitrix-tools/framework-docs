---
title: Проверить принадлежность результата модулю Result::isBelongTo
description: Метод Result::isBelongTo сравнивает модуль и тип объекта результата с переданными значениями. Модуль сравнивается строго, тип объекта — нестрого.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Result::isBelongTo` проверяет, что результат доставки относится к указанному модулю и типу объекта. Обработчик события `OnMailEventMailChangeStatus` вызывает его первым, чтобы пропустить результаты чужих модулей.

Сигнатура метода в классе `Bitrix\Main\Mail\Callback\Result`:

```php
public function isBelongTo($moduleId, $entityType = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| moduleId\* | `string` | Идентификатор модуля, например `sender` |
| entityType | `string`\|`null` | Тип объекта, например `rcpt`. По умолчанию — `null` |

## Возвращаемое значение

Метод возвращает `true`, если оба значения совпали, и `false`, если не совпал модуль или тип объекта.

## Особенности

Модуль метод сравнивает строго, поэтому значение другого типа не совпадет даже при одинаковом написании. Тип объекта метод сравнивает нестрого: `null` в параметре совпадает только с результатом, у которого тип не задан. Результат с заданным типом на вызов без параметра `entityType` отвечает `false`.

Метод не меняет объект и не обращается к базе данных.

## Примеры

**Пример.** Код заполняет результат с типом объекта и без него, затем сравнивает оба с разными модулями и типами:

```php
<?php
use Bitrix\Main\Mail\Callback\Result;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$typed = (new Result())
    ->setModuleId('sender')
    ->setEntityType('demo_letter');

var_dump($typed->isBelongTo('sender', 'demo_letter'));
var_dump($typed->isBelongTo('crm', 'demo_letter'));
var_dump($typed->isBelongTo('sender', 'rcpt'));
var_dump($typed->isBelongTo('sender'));

$untyped = (new Result())->setModuleId('sender');
var_dump($untyped->isBelongTo('sender'));
```

Код выведет:

```text
bool(true)
bool(false)
bool(false)
bool(false)
bool(true)
```

## Смотрите также

- [sendEvent](send-event.md)
- [setModuleId](set-module-id.md)
- [setEntityType](set-entity-type.md)
