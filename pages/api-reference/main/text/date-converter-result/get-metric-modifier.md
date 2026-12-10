---
title: Получить уточняющие слова DateConverterResult::getMetricModifier
description: Метод DateConverterResult::getMetricModifier возвращает список слов, которые уточняют день и время, — «следующий», «конец», «утром», время 15:30.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `DateConverterResult::getMetricModifier` возвращает слова, которые уточняют день и время. Например, для текста «в начале следующей недели» это слова «следующей» и «начале». Метод [getMetrics](get-metrics.md) возвращает слово, которое задает сам день.

Сигнатура метода в классе `Bitrix\Main\Text\DateConverterResult`:

```php
public function getMetricModifier()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает массив, который передан в конструктор. Для результатов метода [DateConverter::decode](../date-converter/decode.md) каждый элемент массива описывает одно слово и содержит ключи:

#|
|| Ключ | Описание ||
|| TYPE<br>`string` | Содержит значение слова:

- уточнение — `NEXT`, `PREVIOUS`, `THIS`, `STARTOF`, `MIDDLEOF`, `ENDOF`, `BEFORE`, `AFTER`,
- время — `HHMM` для времени цифрами, `MORNING`, `LUNCH`, `WORKDAY`, `EVENING` для времени суток ||
|| VALUE<br>`string` | Содержит время в формате `ЧЧ:ММ`. Ключ есть только у времени ||
|| POSITION<br>`int` | Содержит позицию слова в тексте в символах ||
|| COUNT<br>`int` | Содержит длину слова в символах. Для времени цифрами — длину всего времени, `5` для `15:30` ||
|| MATCH<br>`string` | Содержит слово из текста. Для времени цифрами — только часы, например `15` ||
|#

Если уточняющих слов нет, метод возвращает пустой массив. Уточнения и время суток, например `NEXT` и `MORNING`, в одном результате не встречаются, потому что при уточнениях метод `decode` время суток не учитывает. Время цифрами `HHMM` встречается вместе с уточнениями.

## Примеры

**Пример.** Код выводит уточняющие слова для текста о сроке:

```php
<?php
use Bitrix\Main\Text\DateConverter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$results = DateConverter::decode('послезавтра вечером');

foreach ($results as $result)
{
    foreach ($result->getMetricModifier() as $modifier)
    {
        echo $modifier['MATCH'] . ': ' . $modifier['TYPE'] . ' ' . ($modifier['VALUE'] ?? '') . PHP_EOL;
    }
}
```

Код выведет `вечером: EVENING 20:00`.

## Смотрите также

- [DateConverterResult::getMetrics](get-metrics.md)
- [DateConverter::decode](../date-converter/decode.md)
