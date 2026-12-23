---
title: Получить текущую строку ResultIterator::current
description: Метод ResultIterator::current возвращает строку результата, которую итератор прочитал последней.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultIterator::current` возвращает текущую строку результата. Метод не читает новую строку, поэтому повторный вызов возвращает то же значение. В цикле `foreach` PHP вызывает метод сам.

Сигнатура метода в классе `Bitrix\Main\DB\ResultIterator`:

```php
public function current()
```

## Возвращаемое значение

| Значение | Когда возвращает |
| --- | --- |
| `array` | Текущая строка есть. Массив совпадает с результатом метода [Result::fetch](../result/fetch.md) |
| `false` | Строки закончились или результат пуст |
| `null` | Код еще не начал обход |

## Примеры

**Пример.** Код создает итератор и выводит текущую строку до начала обхода, после вызова `rewind` и после вызова `next`:

```php
<?php
use Bitrix\Main\DB\ArrayResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$iterator = (new ArrayResult([['CODE' => 'kg']]))->getIterator();
var_dump($iterator->current());

$iterator->rewind();
echo $iterator->current()['CODE'] . "\n";

$iterator->next();
var_dump($iterator->current());
```

Код выведет:

```text
NULL
kg
bool(false)
```

## Смотрите также

- [ResultIterator::next](next.md)
- [ResultIterator::valid](valid.md)
