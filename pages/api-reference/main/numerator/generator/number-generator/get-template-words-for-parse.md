---
title: Получить служебные слова генератора NumberGenerator::getTemplateWordsForParse
description: Статический метод NumberGenerator::getTemplateWordsForParse возвращает служебные слова, которые обрабатывает генератор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumberGenerator::getTemplateWordsForParse` возвращает служебные слова, которые обрабатывает генератор. Нумератор создает генератор, только если одно из этих слов есть в шаблоне.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\NumberGenerator`:

```php
public static function getTemplateWordsForParse()
```

## Возвращаемое значение

Метод возвращает массив служебных слов в фигурных скобках, например `['{PREFIX}']`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Метод вызван у класса, который его не реализует. В базовом классе метод всегда выбрасывает исключение |

## Примеры

**Пример.** Код выводит служебные слова генератора `DateNumberGenerator`:

```php
<?php
use Bitrix\Main\Numerator\Generator\DateNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo implode(' ', DateNumberGenerator::getTemplateWordsForParse());
```

Код выведет `{DAY} {MONTH} {YEAR}`.

## Смотрите также

- [NumberGenerator::getTemplateWordsSettings](get-template-words-settings.md)
- [Numerator::getTemplateWordsForType](../../numerator/get-template-words-for-type.md)
