---
title: Перейти к следующей строке ResultIterator::next
description: Метод ResultIterator::next читает следующую строку результата и увеличивает номер текущей строки.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultIterator::next` читает следующую строку результата методом [Result::fetch](../result/fetch.md) и увеличивает номер строки на единицу. В цикле `foreach` PHP вызывает метод сам.

Сигнатура метода в классе `Bitrix\Main\DB\ResultIterator`:

```php
public function next(): void
```

## Возвращаемое значение

Метод ничего не возвращает. Чтобы получить прочитанную строку, вызовите [current](current.md).

## Особенности

- Если строки закончились, методы [current](current.md) и [valid](valid.md) возвращают `false`. Номер строки увеличивается при каждом вызове `next`, даже если строк больше нет.
- Метод сдвигает позицию самого результата. После этого `Result::fetch` уже не вернет строку, которую прочитал итератор.

## Примеры

**Пример.** Код обходит результат вручную, без `foreach`:

```php
<?php
use Bitrix\Main\DB\ArrayResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new ArrayResult([
    ['CODE' => 'kg'],
    ['CODE' => 'pcs'],
]);

$iterator = $result->getIterator();
$iterator->rewind();

while ($iterator->valid())
{
    echo $iterator->key() . ' ' . $iterator->current()['CODE'] . "\n";
    $iterator->next();
}
```

Код выведет:

```text
0 kg
1 pcs
```

## Смотрите также

- [ResultIterator::current](current.md)
- [ResultIterator::rewind](rewind.md)
