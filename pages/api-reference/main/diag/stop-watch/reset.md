---
title: Сбросить время секундомера StopWatch::reset
description: Метод StopWatch::reset обнуляет накопленное время и останавливает запущенный отрезок. Работает как вызов set с нулевым значением.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `StopWatch::reset` обнуляет накопленное время и останавливает запущенный отрезок. Метод возвращает результат вызова [set](set.md) с нулевым значением.

Сигнатура метода в классе `Bitrix\Main\Diag\StopWatch`:

```php
public function reset(): static
```

## Возвращаемое значение

Метод возвращает объект секундомера. Поэтому вызовы можно объединять в цепочку: `(new StopWatch())->reset()->start()`.

## Особенности

Метод не только обнуляет время, но и отбрасывает запущенный отрезок: после `reset` отсчет не идет, пока не вызван [start](start.md).

## Примеры

**Пример.** Код запускает секундомер, сбрасывает его и проверяет накопленное время:

```php
<?php
use Bitrix\Main\Diag\StopWatch;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$timer = (new StopWatch())->start();
usleep(1000);
$timer->reset();

var_dump($timer->get());
```

Код выведет `float(0)`.

## Смотрите также

- [StopWatch::set](set.md)
- [StopWatch::start](start.md)
- [StopWatch::get](get.md)
