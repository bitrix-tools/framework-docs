---
title: Получить число в диапазоне RandomSequence::rand
description: Метод RandomSequence::rand возвращает следующее псевдослучайное целое число последовательности в диапазоне от min до max включительно.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RandomSequence::rand` берет следующее число последовательности и переводит его в диапазон от `min` до `max` включительно. Метод сдвигает состояние последовательности на один шаг, как [getNext](get-next.md).

Сигнатура метода в классе `Bitrix\Main\Type\RandomSequence`:

```php
public function rand($min, $max)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| min\* | `int` | Задает нижнюю границу диапазона |
| max\* | `int` | Задает верхнюю границу диапазона. Должна быть больше `min` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP их не объявляет.

## Возвращаемое значение

Метод возвращает целое число от `min` до `max`, если `min` неотрицательный. Значение `max + 1` метод вернет, только если [getNext](get-next.md) вернул `4294967295`. Отрицательный `min` меняет результат, подробнее — в разделе «Особенности».

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotSupportedException` | `min` больше или равен `max`. Текст исключения `max parameter must be greater than min.` |

Метод бросает исключение до того, как берет число, поэтому состояние последовательности не меняется.

## Особенности

Метод отбрасывает дробную часть функцией `intval`, то есть округляет к нулю. Поэтому при отрицательном `min` результат перекошен:

- `rand(-5, -1)` возвращает числа от `-4` до `0`. Значение `-5` выпадает, только если `getNext` вернул `0`.
- `rand(-2, 2)` возвращает `0` вдвое чаще остальных чисел, а `-2` выпадает, только если `getNext` вернул `0`.

Для отрицательного диапазона вызовите метод с неотрицательными границами и вычтите сдвиг. Например, где `$sequence` — объект `RandomSequence`, числа от `-5` до `-1` дает код:

```php
$value = $sequence->rand(0, 4) - 5;
```

## Примеры

**Пример 1.** Код получает пять чисел от одного до шести, как при бросках игрального кубика:

```php
<?php
use Bitrix\Main\Type\RandomSequence;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sequence = new RandomSequence('demo.dice');
$rolls = [];

for ($i = 0; $i < 5; $i++)
{
    $rolls[] = $sequence->rand(1, 6);
}

echo implode(' ', $rolls);
```

Код выведет пять чисел от `1` до `6`. При каждом запуске числа одни и те же.

**Пример 2.** Код передает одинаковые границы и перехватывает исключение:

```php
<?php
use Bitrix\Main\NotSupportedException;
use Bitrix\Main\Type\RandomSequence;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sequence = new RandomSequence('demo');

try
{
    $sequence->rand(5, 5);
}
catch (NotSupportedException $exception)
{
    echo $exception->getMessage();
}
```

Код выведет текст исключения: `max parameter must be greater than min.`

## Смотрите также

- [RandomSequence::getNext](get-next.md)
- [RandomSequence::randString](rand-string.md)
