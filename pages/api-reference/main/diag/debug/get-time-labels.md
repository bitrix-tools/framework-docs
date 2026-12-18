---
title: Получить результаты замеров Debug::getTimeLabels
description: Метод Debug::getTimeLabels возвращает массив замеров времени текущего запроса. Ключ — метка, значение — массив с ключом time.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Debug::getTimeLabels` возвращает результаты всех замеров, которые завершил метод [endTimeLabel](end-time-label.md) в текущем запросе.

Сигнатура метода в классе `Bitrix\Main\Diag\Debug`:

```php
public static function getTimeLabels()
```

## Возвращаемое значение

Метод возвращает массив. Ключ — метка замера, значение — массив с одним ключом:

| Ключ | Тип | Описание |
| --- | --- | --- |
| `time` | `float` или `null` | Суммарное время замеров с этой меткой в секундах, округленное до шести знаков после запятой. Значение `null` означает, что для метки не вызывали [startTimeLabel](start-time-label.md) |

Если замеров не было, метод возвращает пустой массив.

## Особенности

- Замер, который начали, но не завершили, в массив не попадает. Метод возвращает время на момент последнего вызова [endTimeLabel](end-time-label.md).
- Метки общие для всего кода в запросе. В массиве могут быть метки других модулей, например Диска или Опросов. Читайте свои метки по ключу.

## Примеры

**Пример.** Код замеряет два участка с метками `rates` и `units` и выводит время каждого:

```php
<?php
use Bitrix\Main\Diag\Debug;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Debug::startTimeLabel('rates');
usleep(300000);
Debug::endTimeLabel('rates');

Debug::startTimeLabel('units');
usleep(100000);
Debug::endTimeLabel('units');

foreach (Debug::getTimeLabels() as $name => $label)
{
    echo $name . ': ' . round($label['time'], 1) . PHP_EOL;
}
```

Код выведет:

```text
rates: 0.3
units: 0.1
```

Точное время немного больше паузы и меняется от запуска к запуску, поэтому пример округляет его до одного знака. Пример значения без округления — `0.300265`.

## Смотрите также

- [Debug::startTimeLabel](start-time-label.md)
- [Debug::endTimeLabel](end-time-label.md)
