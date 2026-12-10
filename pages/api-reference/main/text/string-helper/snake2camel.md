---
title: Перевести имя в CamelCase StringHelper::snake2camel
description: Статический метод StringHelper::snake2camel переводит имя из snake_case или SNAKE_CASE в CamelCase или camelCase.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StringHelper::snake2camel` переводит имя из стиля `snake_case` или `SNAKE_CASE` в стиль `CamelCase`. Метод переводит строку в нижний регистр, убирает знаки подчеркивания и делает заглавной первую букву каждого слова. Метод [camel2snake](camel2snake.md) выполняет обратное преобразование.

Сигнатура метода в классе `Bitrix\Main\Text\StringHelper`:

```php
public static function snake2camel($str, bool $lowCaseFirst = false)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| str\* | `string` | Задает имя в стиле `snake_case` или `SNAKE_CASE`. Сигнатура PHP не объявляет тип |
| lowCaseFirst | `bool` | Задает строчную первую букву результата, стиль `camelCase`. По умолчанию — `false`, первая буква заглавная |

## Возвращаемое значение

Метод возвращает строку `string` без знаков подчеркивания и пробелов.

## Особенности

Метод считает границей слова и пробел, а не только знак подчеркивания. Строка `unit of measure` станет `UnitOfMeasure`.

Метод делает заглавными только латинские буквы. Кириллическое слово после подчеркивания останется в нижнем регистре.

## Примеры

**Пример.** Код переводит код поля в имя в двух стилях:

```php
<?php
use Bitrix\Main\Text\StringHelper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo StringHelper::snake2camel('UNIT_OF_MEASURE') . PHP_EOL;
echo StringHelper::snake2camel('unit_of_measure', true);
```

Код выведет `UnitOfMeasure` и `unitOfMeasure`.

## Смотрите также

- [StringHelper::camel2snake](camel2snake.md)
- [Engine\Response\Converter](../../engine/response/converter/index.md)
