---
title: Запустить измерение StopWatch::start
description: Метод StopWatch::start запоминает момент запуска и начинает новый отрезок измерения. Возвращает объект секундомера для цепочки вызовов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `StopWatch::start` запоминает момент запуска и начинает новый отрезок. Момент берется из монотонных часов `hrtime`.

Сигнатура метода в классе `Bitrix\Main\Diag\StopWatch`:

```php
public function start(): static
```

## Возвращаемое значение

Метод возвращает объект секундомера. Поэтому вызовы можно объединять в цепочку: `(new StopWatch())->start()->stop()`.

## Особенности

Повторный вызов без [stop](stop.md) начинает отрезок заново. Момент первого запуска заменяется, и время между двумя запусками теряется.

## Примеры

**Пример.** Код запускает секундомер, ждет немного и останавливает его. Проверка показывает, что накопленное время больше нуля:

```php
<?php
use Bitrix\Main\Diag\StopWatch;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$timer = (new StopWatch())->start();
usleep(1000);
$timer->stop();

var_dump($timer->get() > 0);
```

Код выведет `bool(true)`.

## Смотрите также

- [StopWatch::stop](stop.md)
- [StopWatch::get](get.md)
- [StopWatch::flyback](flyback.md)
