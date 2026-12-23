---
title: ResultIterator — итератор результата запроса
description: 'Класс Bitrix\Main\DB\ResultIterator обходит строки результата запроса в цикле foreach. Метод Result::getIterator создает объект. Обойти строки второй раз нельзя.'
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\DB`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `ResultIterator` обходит строки результата запроса по одной. Класс реализует интерфейс PHP `Iterator`.

Обычно создавать итератор не нужно. Когда код обходит объект [Result](../result/index.md) в цикле `foreach`, PHP сам вызывает метод [Result::getIterator](../result/get-iterator.md) и получает объект `ResultIterator`. Так же работают результат SQL-запроса из [Connection::query](../connection/query.md), результат `getList` ORM-класса и [ArrayResult](../array-result/index.md).

Объект итератора нужен, если вы передаете строки в код, который принимает `Iterator`, или управляете обходом вручную. Для остальных задач используйте `foreach` по результату или методы [fetch](../result/fetch.md) и [fetchAll](../result/fetch-all.md).

## Методы класса {#methods}

| Метод | Описание | С версии |
| --- | --- | --- |
| [__construct](construct.md) | Создает итератор для объекта результата | |
| [current](current.md) | Возвращает текущую строку | |
| [next](next.md) | Читает следующую строку | |
| [key](key.md) | Возвращает номер текущей строки, начиная с нуля | |
| [valid](valid.md) | Проверяет, есть ли текущая строка | |
| [rewind](rewind.md) | Начинает обход и читает первую строку | |

## Как работает обход {#iteration}

Итератор читает строки методом [fetch](../result/fetch.md) и возвращает значения с теми же преобразованиями. Итератор хранит в памяти только текущую строку.

Итератор и результат используют одну позицию чтения:

- итератор начинает с текущей позиции результата, а не с первой строки,
- метод `fetch` уже не вернет строку, которую прочитал итератор,
- каждый итератор считает номера строк от нуля.

## Повторный обход {#repeat}

Прочитать строки второй раз нельзя — итератор движется только вперед. Результат повторного обхода зависит от того, что обходит код:

| Что обходит код | Первый цикл дошел до конца | Код прервал первый цикл через `break` |
| --- | --- | --- |
| Объект `Result` | Второй цикл не выполнится ни разу | Второй цикл продолжит со следующей строки. Номера снова начнутся с нуля |
| Один и тот же объект `ResultIterator` | Второй цикл выбросит исключение `Bitrix\Main\NotSupportedException`, если в первом была хотя бы одна строка | Если код прервал цикл на первой строке, второй цикл продолжит со второй строки. Если на любой следующей, второй цикл выбросит исключение `Bitrix\Main\NotSupportedException` |

Чтобы обойти строки несколько раз, сохраните их в массив методом [fetchAll](../result/fetch-all.md).

## Примеры {#examples}

**Пример 1.** Код создает результат из массива и обходит его в двух циклах. Первый цикл останавливается после первой строки:

```php
<?php
use Bitrix\Main\DB\ArrayResult;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$result = new ArrayResult([
    ['CODE' => 'kg'],
    ['CODE' => 'pcs'],
    ['CODE' => 'box'],
]);

foreach ($result as $number => $row)
{
    echo $number . ' ' . $row['CODE'] . "\n";
    break;
}

foreach ($result as $number => $row)
{
    echo $number . ' ' . $row['CODE'] . "\n";
}
```

Код выведет:

```text
0 kg
0 pcs
1 box
```

Для второго цикла PHP получил новый итератор, поэтому номера снова начались с нуля. Второй цикл не получил строку `kg`.

**Пример 2.** Код дважды обходит один и тот же объект итератора:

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
    foreach ($iterator as $row)
    {
        echo $row['CODE'] . "\n";
    }

    foreach ($iterator as $row)
    {
        echo $row['CODE'] . "\n";
    }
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

- [Result::getIterator](../result/get-iterator.md)
- [Result::fetch](../result/fetch.md)
- [ArrayResult](../array-result/index.md)
