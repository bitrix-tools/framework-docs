---
title: DateNumberGenerator — генератор даты в номере
description: Класс Bitrix\Main\Numerator\Generator\DateNumberGenerator подставляет в шаблон нумератора текущий день, месяц и год.
---

{% note info "" %}

**Пространство имен:** `Bitrix\Main\Numerator\Generator`

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

## Когда использовать

Класс `DateNumberGenerator` — генератор слов `{DAY}`, `{MONTH}` и `{YEAR}`. Генератор подставляет в номер дату, когда нумератор выдает номер. Генератор доступен нумераторам любого типа.

Обычно с генератором работают через [Numerator](../../numerator/index.md). Нумератор создает генератор, если слово генератора есть в шаблоне. Настроек у генератора нет, поэтому в конфигурации нумератора его ключа нет.

## Служебные слова {#template-words}

| Слово | Что подставляет |
| --- | --- |
| `{DAY}` | День месяца. Генератор берет день по краткому формату даты из региональных настроек и оставляет только цифры. Для формата `DD.MM.YYYY` — две цифры, например `05` |
| `{MONTH}` | Месяц. Генератор берет месяц по краткому формату даты из региональных настроек и оставляет только цифры. Для формата `DD.MM.YYYY` — две цифры, например `03` |
| `{YEAR}` | Год из четырех цифр, например `2026` |

Генератор берет дату по часовому поясу PHP на сервере.

## Константы

| Константа | Значение | Описание |
| --- | --- | --- |
| `TEMPLATE_WORD_DAY` | `DAY` | Служебное слово дня без фигурных скобок |
| `TEMPLATE_WORD_MONTH` | `MONTH` | Служебное слово месяца без фигурных скобок |
| `TEMPLATE_WORD_YEAR` | `YEAR` | Служебное слово года без фигурных скобок |

## Наследование

Класс наследует [NumberGenerator](../number-generator/index.md). Класс не добавляет методов к базовому классу.

### Реализация методов базового класса

| Метод | Особенность реализации |
| --- | --- |
| [parseTemplate](../number-generator/parse-template.md) | Подставляет текущий день, месяц и год вместо `{DAY}`, `{MONTH}` и `{YEAR}` |
| [getTemplateWordsForParse](../number-generator/get-template-words-for-parse.md) | Возвращает `['{DAY}', '{MONTH}', '{YEAR}']` |
| [getTemplateWordsSettings](../number-generator/get-template-words-settings.md) | Возвращает подписи слов из языкового файла, например «Текущий день» |
| [getAvailableForType](../number-generator/get-available-for-type.md) | Возвращает `DEFAULT` — генератор доступен нумераторам любого типа |

### Унаследованные методы

Методы `parseTemplateForPreview` и `getType` работают как в классе [NumberGenerator](../number-generator/index.md). Предпросмотр показывает ту же дату, что и `parseTemplate`.

## Примеры

**Пример.** Код подставляет текущую дату в шаблон номера:

```php
<?php
use Bitrix\Main\Numerator\Generator\DateNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$generator = new DateNumberGenerator();

echo $generator->parseTemplate('{YEAR}{MONTH}{DAY}-{NUMBER}');
```

Для 10 декабря 2026 года код выведет `20261210-{NUMBER}`. Генератор оставляет слово `{NUMBER}` без изменений, его обработает [SequentNumberGenerator](../sequent-number-generator/index.md).

## Смотрите также

- [NumberGenerator](../number-generator/index.md)
- [Numerator](../../numerator/index.md)
- [Передать конфигурацию](../../../../../advanced/numerator.md#config)
