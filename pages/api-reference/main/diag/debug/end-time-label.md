---
title: Завершить замер времени Debug::endTimeLabel
description: Метод Debug::endTimeLabel останавливает отсчет времени для метки и сохраняет суммарное время замеров. Без вызова startTimeLabel метод сохраняет null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Debug::endTimeLabel` завершает замер, который начал метод [startTimeLabel](start-time-label.md) с той же меткой. Метод сохраняет время замера в результат, который возвращает метод [getTimeLabels](get-time-labels.md).

Сигнатура метода в классе `Bitrix\Main\Diag\Debug`:

```php
public static function endTimeLabel($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает метку замера — ту же, что в [startTimeLabel](start-time-label.md) |

Сигнатура PHP не объявляет тип `name`.

## Особенности

- Метод записывает в ключ `time` суммарное время всех замеров с этой меткой в секундах, округленное до шести знаков после запятой.
- Если для метки не вызывали [startTimeLabel](start-time-label.md), метод записывает в ключ `time` значение `null`. Ошибки не возникает.
- Повторный вызов без нового [startTimeLabel](start-time-label.md) не меняет время, потому что секундомер уже остановлен.

## Примеры

**Пример.** Код завершает замер с меткой `export`, которую не начинали:

```php
<?php
use Bitrix\Main\Diag\Debug;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

Debug::endTimeLabel('export');

var_dump(Debug::getTimeLabels()['export']);
```

Код выведет:

```text
array(1) {
  ["time"]=>
  NULL
}
```

Метка появилась в результате, но без времени. Если ключ `time` содержит `null`, проверьте имя метки в вызове `startTimeLabel`.

## Смотрите также

- [Debug::startTimeLabel](start-time-label.md)
- [Debug::getTimeLabels](get-time-labels.md)
