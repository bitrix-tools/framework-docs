---
title: Создать последовательность RandomSequence::__construct
description: Конструктор RandomSequence создает псевдослучайную последовательность. Начальное значение задает, какие числа и строки она выдаст.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `RandomSequence::__construct` создает последовательность и задает ее начальное состояние по начальному значению `seed`. Последовательности с одинаковым начальным значением выдают одинаковые числа и строки.

Сигнатура метода в классе `Bitrix\Main\Type\RandomSequence`:

```php
public function __construct($seed = "")
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| seed | `string` | Задает начальное значение последовательности. По умолчанию — пустая строка |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Особенности

Конструктор вычисляет начальное состояние из хеша `md5` строки `seed`. Поэтому подходит строка любой длины, в том числе пустая.

Состояние меняется с каждым вызовом [getNext](get-next.md), [rand](rand.md) и [randString](rand-string.md). Чтобы начать последовательность заново, создайте новый объект с тем же начальным значением.

## Примеры

**Пример.** Код создает три последовательности: две с начальным значением `A` и одну с `B`. Затем сравнивает первые строки последовательностей:

```php
<?php
use Bitrix\Main\Type\RandomSequence;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = new RandomSequence('A');
$second = new RandomSequence('A');
$other = new RandomSequence('B');

$firstString = $first->randString();

var_dump($firstString === $second->randString());
var_dump($firstString === $other->randString());
```

Код выведет:

```text
bool(true)
bool(false)
```

Последовательности с начальным значением `A` выдали одну и ту же строку, последовательность с `B` — другую.

## Смотрите также

- [RandomSequence](index.md)
- [RandomSequence::randString](rand-string.md)
