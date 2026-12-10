---
title: Перевести имя в snake_case StringHelper::camel2snake
description: Статический метод StringHelper::camel2snake переводит имя из CamelCase в snake_case в нижнем регистре.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `StringHelper::camel2snake` переводит имя из стиля `CamelCase` в стиль `snake_case`. Метод ставит знак подчеркивания перед заглавной латинской буквой, перед которой стоит другой символ, и переводит всю строку в нижний регистр. Метод [snake2camel](snake2camel.md) выполняет обратное преобразование.

Сигнатура метода в классе `Bitrix\Main\Text\StringHelper`:

```php
public static function camel2snake($str)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| str\* | `string` | Задает имя в стиле `CamelCase` или `camelCase` |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку `string` в нижнем регистре со знаками подчеркивания между словами.

## Особенности

Метод разделяет слова только по заглавным латинским буквам `A`–`Z`. Кириллицу метод переводит в нижний регистр без разделения, например `ЕдиницаИзмерения` станет `единицаизмерения`.

Несколько заглавных букв подряд метод разделяет через одну. Имя `HTMLParser` станет `h_tm_lparser`, а не `html_parser`. Две заглавные в конце имени метод не разделяет, например `unitID` станет `unit_id`.

## Примеры

**Пример.** Код переводит имя класса в имя с подчеркиваниями:

```php
<?php
use Bitrix\Main\Text\StringHelper;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

echo StringHelper::camel2snake('UnitOfMeasure');
```

Код выведет `unit_of_measure`.

## Смотрите также

- [StringHelper::snake2camel](snake2camel.md)
- [Engine\Response\Converter](../../engine/response/converter/index.md)
