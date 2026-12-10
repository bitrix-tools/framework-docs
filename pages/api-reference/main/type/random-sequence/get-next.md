---
title: Получить следующее число RandomSequence::getNext
description: Метод RandomSequence::getNext возвращает следующее псевдослучайное целое число последовательности и сдвигает ее состояние.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `RandomSequence::getNext` возвращает следующее число последовательности. Каждый вызов сдвигает состояние, поэтому следующий вызов вернет следующее число последовательности.

Сигнатура метода в классе `Bitrix\Main\Type\RandomSequence`:

```php
public function getNext()
```

## Возвращаемое значение

Метод возвращает целое число от `0` до `4294967295` (`0xFFFFFFFF`) на 64-битном PHP. Отрицательных чисел метод не возвращает, хотя докблок метода обещает знаковое 32-битное число.

## Особенности

Методы [rand](rand.md) и [randString](rand-string.md) берут числа из этой же последовательности. Вызов `getNext` между ними меняет их результаты.

## Примеры

**Пример.** Код получает первое число последовательности, проверяет диапазон и сравнивает число с первым числом новой последовательности с тем же начальным значением:

```php
<?php
use Bitrix\Main\Type\RandomSequence;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$sequence = new RandomSequence('demo');
$value = $sequence->getNext();

var_dump($value >= 0 && $value <= 0xFFFFFFFF);
var_dump($value === (new RandomSequence('demo'))->getNext());
```

Код выведет:

```text
bool(true)
bool(true)
```

Число попало в диапазон и совпало с первым числом новой последовательности.

## Смотрите также

- [RandomSequence::rand](rand.md)
- [RandomSequence::__construct](construct.md)
