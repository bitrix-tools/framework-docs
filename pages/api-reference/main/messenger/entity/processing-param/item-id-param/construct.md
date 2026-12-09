---
title: Создать параметр с идентификатором объекта ItemIdParam::__construct
description: Конструктор ItemIdParam создает параметр отправки, который сохраняет вместе с сообщением очереди идентификатор объекта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ItemIdParam::__construct` создает параметр отправки с идентификатором объекта. Конструктор записывает значение в публичное свойство `itemId`, доступное только для чтения.

Сигнатура метода в классе `Bitrix\Main\Messenger\Entity\ProcessingParam\ItemIdParam`:

```php
public function __construct(public readonly int|string $itemId)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| itemId\* | `int\|string` | Задает идентификатор объекта, к которому относится сообщение. Длина идентификатора — до 64 символов |

## Примеры

**Пример.** Код создает параметр для объекта с составным идентификатором и выводит значение свойства `itemId`:

```php
<?php
use Bitrix\Main\Messenger\Entity\ProcessingParam\ItemIdParam;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$unitId = 42;
$param = new ItemIdParam('unit-' . $unitId);

echo $param->itemId;
```

Код выведет `unit-42`.

## Смотрите также

- [ItemIdParam::applyTo](apply-to.md)
- [AbstractMessage::send](../../abstract-message/send.md)
