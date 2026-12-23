---
title: Проверить, есть ли текущая строка ResultIterator::valid
description: Метод ResultIterator::valid проверяет, не закончились ли строки результата.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ResultIterator::valid` проверяет, есть ли у итератора текущая строка. В цикле `foreach` PHP вызывает метод сам и завершает цикл, когда метод возвращает `false`.

Сигнатура метода в классе `Bitrix\Main\DB\ResultIterator`:

```php
public function valid(): bool
```

## Возвращаемое значение

Метод возвращает `false`, если при последнем чтении итератор не получил строку. В остальных случаях метод возвращает `true`.

## Особенности

До начала обхода метод возвращает `true`, даже если результат пуст. Перед проверкой вызовите [rewind](rewind.md).

## Примеры

**Пример.** Код проверяет итератор пустого результата до и после вызова `rewind`:

```php
<?php
use Bitrix\Main\DB\ArrayResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$iterator = (new ArrayResult([]))->getIterator();
var_dump($iterator->valid());

$iterator->rewind();
var_dump($iterator->valid());
```

Код выведет `bool(true)` и `bool(false)`.

## Смотрите также

- [ResultIterator::rewind](rewind.md)
- [ResultIterator::current](current.md)
