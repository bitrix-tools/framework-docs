---
title: Получить тип нумератора для генератора NumberGenerator::getAvailableForType
description: Статический метод NumberGenerator::getAvailableForType возвращает тип нумератора, которому доступен генератор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `NumberGenerator::getAvailableForType` возвращает тип нумератора, которому доступен генератор. Слова генератора другого типа нумератор оставляет в номере без замены.

Сигнатура метода в классе `Bitrix\Main\Numerator\Generator\NumberGenerator`:

```php
public static function getAvailableForType()
```

## Возвращаемое значение

Метод возвращает строку с типом нумератора. Значение `DEFAULT` или константа `Numerator::NUMERATOR_DEFAULT_TYPE` делает генератор доступным нумераторам любого типа.

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `Bitrix\Main\NotImplementedException` | Метод вызван у класса, который его не реализует. В базовом классе метод всегда выбрасывает исключение |

## Примеры

**Пример.** Код выводит тип нумератора для генератора `SequentNumberGenerator`:

```php
<?php
use Bitrix\Main\Numerator\Generator\SequentNumberGenerator;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo SequentNumberGenerator::getAvailableForType();
```

Код выведет `DEFAULT`. Генератор доступен нумераторам любого типа.

## Смотрите также

- [Numerator::getTemplateWordsForType](../../numerator/get-template-words-for-type.md)
- [Нумератор](../../../../../advanced/numerator.md)
