---
title: Создать диапазон Range::__construct
description: Конструктор Range::__construct строит диапазон байтов из начала, конца и размера файла. Неверный диапазон завершается ArgumentException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `Range::__construct` строит диапазон байтов файла. Вместо начала или конца можно передать `null`: тогда диапазон считается от конца файла или до его конца.

Сигнатура метода в классе `Bitrix\Main\Web\Http\Range`:

```php
public function __construct(?int $start, ?int $end, int $size)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| start\* | `int` \| `null` | Первый байт диапазона. `null` — отсчет от конца файла |
| end\* | `int` \| `null` | Последний байт диапазона. Если `start` равен `null` — количество байтов с конца файла. `null` — до конца файла |
| size\* | `int` | Размер файла в байтах |

## Возвращаемое значение

Конструктор не возвращает значение.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `\Bitrix\Main\ArgumentException` | Начало больше конца или начало не меньше размера файла. Текст — `Requested Range Not Satisfiable` |

## Особенности

- Без начала и с концом конструктор отсчитывает диапазон от конца файла: `Range(null, 500, 1000)` вернет байты с 500 по 999. Если запрошено больше байтов, чем есть в файле, начало получится отрицательным: проверяйте его перед чтением файла.
- С началом и без конца конструктор берет байты до конца файла.
- Конец за пределами файла конструктор урезает до последнего байта: `Range(0, 5000, 1000)` вернет конец `999`.
- Если не указаны оба значения, начало и конец приводятся к нулю: диапазон получается `0–0`. Для пустого файла конструктор выбросит исключение.
- Конструктор сравнивает начало и конец после приведения. Поэтому пара `900–100` при размере файла `1000` завершается исключением, а не пустым диапазоном.

## Примеры

**Пример.** Код строит три диапазона и выводит их границы:

```php
<?php
use Bitrix\Main\Web\Http\Range;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = new Range(0, 99, 1000);
$tail = new Range(null, 500, 1000);
$open = new Range(500, null, 1000);

echo $first->getStart() . '-' . $first->getEnd() . PHP_EOL;
echo $tail->getStart() . '-' . $tail->getEnd() . PHP_EOL;
echo $open->getStart() . '-' . $open->getEnd();
```

Код выведет:

```text
0-99
500-999
500-999
```

**Пример.** Код передает неверный диапазон и выводит сообщение исключения:

```php
<?php
use Bitrix\Main\ArgumentException;
use Bitrix\Main\Web\Http\Range;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

try
{
    new Range(900, 100, 1000);
}
catch (ArgumentException $e)
{
    echo $e->getMessage();
}
```

Код выведет `Requested Range Not Satisfiable`.

## Смотрите также

- [Range::getStart](get-start.md)
- [Range::getEnd](get-end.md)
- [Range::createFromString](create-from-string.md)
