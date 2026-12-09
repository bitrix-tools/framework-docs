---
title: Получить служебные слова типа Numerator::getTemplateWordsForType
description: Статический метод Numerator::getTemplateWordsForType возвращает служебные слова генераторов, доступных нумератору заданного типа.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Numerator::getTemplateWordsForType` возвращает служебные слова генераторов, доступных нумератору заданного типа. По результату проверяют, какие слова можно использовать в шаблоне.

Сигнатура метода в классе `Bitrix\Main\Numerator\Numerator`:

```php
public static function getTemplateWordsForType($isAvailableByType = null)
```

## Параметры

| Параметр | Тип | Описание |
| --- | --- | --- |
| isAvailableByType | `string` | Задает тип нумератора. Метод вернет слова генераторов этого типа и генераторов, доступных всем типам. Значение `ALL` или константа `Numerator::NUMERATOR_ALL_GENERATORS_TYPE` выбирает слова всех генераторов. По умолчанию — `null`, метод вернет слова генераторов, доступных всем типам |

## Возвращаемое значение

Метод возвращает массив. Ключ — значение метода `getType()` класса генератора, значение — массив его служебных слов, например `['{NUMBER}']`.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Зарегистрированный генератор не реализует статические методы `getAvailableForType` или `getTemplateWordsForParse` |

## Примеры

**Пример.** Код выводит служебные слова, которые доступны нумераторам любого типа:

```php
<?php
use Bitrix\Main\Numerator\Numerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (Numerator::getTemplateWordsForType() as $words)
{
    echo implode(' ', $words) . PHP_EOL;
}
```

Без сторонних генераторов код выведет четыре строки: `{NUMBER}`, `{DAY} {MONTH} {YEAR}`, `{RANDOM}` и `{PREFIX}`.

## Смотрите также

- [Numerator::getSettingsFields](get-settings-fields.md)
- [NumberGenerator::getTemplateWordsForParse](../generator/number-generator/get-template-words-for-parse.md)
- [Нумератор](../../../../advanced/numerator.md)
