---
title: Получить номер текущей строки ResultIterator::key
description: Метод ResultIterator::key возвращает номер текущей строки. Итератор считает строки от нуля.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultIterator::key` возвращает номер текущей строки. Итератор считает строки, которые прочитал сам, и начинает с нуля. В цикле `foreach` это значение попадает в переменную ключа.

Сигнатура метода в классе `Bitrix\Main\DB\ResultIterator`:

```php
public function key()
```

## Возвращаемое значение

Метод возвращает целое число. До начала обхода метод возвращает `-1`.

## Особенности

Номер не связан с идентификатором записи и с позицией строки в выборке. Если до обхода код прочитал часть строк методом [Result::fetch](../result/fetch.md), итератор все равно начинает с нуля.

## Примеры

**Пример.** Код читает первую строку методом `fetch`, а остальные обходит в цикле:

```php
<?php
use Bitrix\Main\DB\ArrayResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new ArrayResult([
    ['CODE' => 'kg'],
    ['CODE' => 'pcs'],
    ['CODE' => 'box'],
]);

echo $result->fetch()['CODE'] . "\n";

$iterator = $result->getIterator();
echo $iterator->key() . "\n";

foreach ($iterator as $number => $row)
{
    echo $number . ' ' . $row['CODE'] . "\n";
}
```

Код выведет:

```text
kg
-1
0 pcs
1 box
```

## Смотрите также

- [ResultIterator::current](current.md)
- [Как работает обход](index.md#iteration)
