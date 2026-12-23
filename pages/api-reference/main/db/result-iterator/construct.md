---
title: Создать итератор результата ResultIterator::__construct
description: Конструктор ResultIterator::__construct создает итератор для объекта результата. Конструктор не читает строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `ResultIterator::__construct` создает итератор для объекта результата. Обычно вызывать конструктор не нужно. Метод [Result::getIterator](../result/get-iterator.md) сам создает итератор.

Сигнатура метода в классе `Bitrix\Main\DB\ResultIterator`:

```php
public function __construct(Result $result)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| result\* | [Bitrix\Main\DB\Result](../result/index.md) | Задает результат, строки которого нужно обойти |

## Особенности

Конструктор не читает строки. Чтобы получить первую строку, начните обход методом [rewind](rewind.md) или циклом `foreach`.

## Примеры

**Пример.** Код создает итератор и передает его в `LimitIterator` — класс PHP, который ограничивает обход. Цикл получает две строки из трех:

```php
<?php
use Bitrix\Main\DB\ArrayResult;
use Bitrix\Main\DB\ResultIterator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new ArrayResult([
    ['CODE' => 'kg'],
    ['CODE' => 'pcs'],
    ['CODE' => 'box'],
]);

$iterator = new ResultIterator($result);

foreach (new LimitIterator($iterator, 0, 2) as $row)
{
    echo $row['CODE'] . "\n";
}
```

Код выведет:

```text
kg
pcs
```

## Смотрите также

- [Result::getIterator](../result/get-iterator.md)
- [ResultIterator::rewind](rewind.md)
