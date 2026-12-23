---
title: Начать обход результата ResultIterator::rewind
description: Метод ResultIterator::rewind начинает обход и читает первую строку. Вернуться к началу результата после обхода нельзя.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultIterator::rewind` начинает обход и читает первую строку результата. Метод не возвращает итератор к началу. Цикл `foreach` сам вызывает `rewind` перед первым шагом.

Сигнатура метода в классе `Bitrix\Main\DB\ResultIterator`:

```php
public function rewind(): void
```

## Возвращаемое значение

Метод ничего не возвращает. Чтобы получить прочитанную строку, вызовите [current](current.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | Номер текущей строки, который возвращает метод [key](key.md), больше нуля, то есть итератор уже прошел первую строку |

## Особенности

{% note warning "" %}

Не вызывайте `rewind` перед циклом `foreach` по тому же итератору. Цикл вызовет метод еще раз, и первая строка пропадет из обхода без исключения.

{% endnote %}

Если текущая строка первая, повторный вызов не выбрасывает исключение, а читает вторую строку.

Подробнее о повторном цикле `foreach` — в разделе [Повторный обход](index.md#repeat).

## Примеры

**Пример.** Код трижды вызывает `rewind`. Второй вызов читает вторую строку, третий выбрасывает исключение:

```php
<?php
use Bitrix\Main\DB\ArrayResult;
use Bitrix\Main\NotSupportedException;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new ArrayResult([
    ['CODE' => 'kg'],
    ['CODE' => 'pcs'],
]);

$iterator = $result->getIterator();

try
{
    $iterator->rewind();
    echo $iterator->current()['CODE'] . "\n";

    $iterator->rewind();
    echo $iterator->current()['CODE'] . "\n";

    $iterator->rewind();
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет:

```text
kg
pcs
Could not rewind the iterator
```

## Смотрите также

- [ResultIterator::next](next.md)
- [Result::getIterator](../result/get-iterator.md)
- [Result::fetchAll](../result/fetch-all.md)
