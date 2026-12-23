---
title: Создать секундомер StopWatch::__construct
description: Конструктор StopWatch::__construct создает секундомер и задает точность округления результата метода get.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `StopWatch::__construct` создает секундомер. Параметр задает, до скольких знаков после запятой метод [get](get.md) округляет результат.

Сигнатура метода в классе `Bitrix\Main\Diag\StopWatch`:

```php
public function __construct(int $precision = 6)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| precision | `int` | Задает число знаков после запятой для округления в методе [get](get.md). По умолчанию — `6` |

## Возвращаемое значение

Метод не возвращает значение. Он создает объект с нулевым накопленным временем и без запущенного отрезка.

## Примеры

**Пример.** Два секундомера получают одно и то же время, но разную точность и выводят его по-разному:

```php
<?php
use Bitrix\Main\Diag\StopWatch;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$fast = (new StopWatch(2))->set(1.23456);
$exact = (new StopWatch())->set(1.23456);

echo $fast->get() . ' ' . $exact->get();
```

Код выведет `1.23 1.23456`.

## Смотрите также

- [StopWatch::get](get.md)
- [StopWatch::set](set.md)
