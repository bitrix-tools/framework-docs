---
title: Получить время круга StopWatch::flyback
description: Метод StopWatch::flyback возвращает время текущего круга, обнуляет секундомер и сразу запускает новый отрезок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `StopWatch::flyback` возвращает время текущего круга, обнуляет накопленное время и сразу запускает новый отрезок. Так измеряют длительность повторяющихся шагов, не останавливая секундомер.

Сигнатура метода в классе `Bitrix\Main\Diag\StopWatch`:

```php
public function flyback(): float
```

## Возвращаемое значение

Метод возвращает время круга в секундах как `float`. Это результат [stop](stop.md) до обнуления, поэтому значение округлено до числа знаков из [конструктора](construct.md).

## Особенности

- После вызова секундомер уже идет: следующий круг начинается сразу, без отдельного [start](start.md).
- Время предыдущих кругов метод не хранит. Чтобы получить сумму, складывайте возвращенные значения сами.

## Примеры

**Пример.** Код измеряет два круга подряд. Оба значения больше нуля:

```php
<?php
use Bitrix\Main\Diag\StopWatch;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$timer = (new StopWatch())->start();

usleep(1000);
$firstLap = $timer->flyback();

usleep(1000);
$secondLap = $timer->stop();

var_dump($firstLap > 0, $secondLap > 0);
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [StopWatch::stop](stop.md)
- [StopWatch::reset](reset.md)
- [StopWatch::start](start.md)
