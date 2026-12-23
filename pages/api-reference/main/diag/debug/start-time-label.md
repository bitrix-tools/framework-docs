---
title: Начать замер времени Debug::startTimeLabel
description: Метод Debug::startTimeLabel запускает отсчет времени для метки. Повторный замер с той же меткой прибавляет время к предыдущему.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Debug::startTimeLabel` начинает замер времени с заданной меткой. Замер завершает метод [endTimeLabel](end-time-label.md) с той же меткой.

Сигнатура метода в классе `Bitrix\Main\Diag\Debug`:

```php
public static function startTimeLabel($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Задает метку замера, например `import`. Методы [endTimeLabel](end-time-label.md) и [getTimeLabels](get-time-labels.md) находят замер по этой метке |

Сигнатура PHP не объявляет тип `name`. Метка становится ключом массива, поэтому передавайте строку.

## Особенности

- При первом вызове с меткой метод создает секундомер [`Bitrix\Main\Diag\StopWatch`](../stop-watch/index.md) и хранит его до конца запроса.
- Повторный замер с той же меткой продолжает прежний секундомер. Секундомер прибавляет время нового замера к времени предыдущих.
- Если вызвать метод еще раз до [endTimeLabel](end-time-label.md), отсчет начнется заново. Время с первого вызова не попадет в результат.
- Метод не меняет результат в [getTimeLabels](get-time-labels.md). Результат обновляет только метод [endTimeLabel](end-time-label.md).

## Примеры

**Пример.** Код дважды замеряет участок с меткой `import`. На каждом участке код ждет 0,1 секунды:

```php
<?php
use Bitrix\Main\Diag\Debug;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['kg', 'g'] as $code)
{
    Debug::startTimeLabel('import');
    usleep(100000);
    Debug::endTimeLabel('import');
}

$labels = Debug::getTimeLabels();
echo round($labels['import']['time'], 1);
```

Код выведет `0.2`.

Время замера складывается из двух участков. Точное значение немного больше 0,2 секунды и меняется от запуска к запуску, поэтому пример округляет его до одного знака.

## Смотрите также

- [Debug::endTimeLabel](end-time-label.md)
- [Debug::getTimeLabels](get-time-labels.md)
