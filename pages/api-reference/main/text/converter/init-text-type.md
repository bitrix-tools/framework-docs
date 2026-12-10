---
title: Привести тип текста к константе Converter::initTextType
description: Статический метод Converter::initTextType переводит тип текста в нижний регистр и возвращает html или text. Любое другое значение метод заменяет на text.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Converter::initTextType` приводит тип текста к константе `Converter::HTML` или `Converter::TEXT`. Метод переводит значение в нижний регистр, поэтому `HTML` и `html` дают один результат. Методы `encode` и `decode` объекта [HtmlConverter](../html-converter/index.md) приводят параметр `textType` этим методом.

Сигнатура метода в классе `Bitrix\Main\Text\Converter`:

```php
public static function initTextType($textType)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| textType\* | `string` | Задает тип текста, например значение колонки `<имя>_TYPE` из строки выборки |

Тип в таблице описывает назначение аргумента. Сигнатура PHP не объявляет его.

## Возвращаемое значение

Метод возвращает строку `'html'`, если `textType` в нижнем регистре равен `html`. В остальных случаях, в том числе для пустой строки, метод возвращает `'text'`.

## Примеры

**Пример.** Код приводит к константам три значения типа текста:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

foreach (['HTML', 'markdown', ''] as $textType)
{
    echo var_export(Converter::initTextType($textType), true) . PHP_EOL;
}
```

Код выведет `'html'`, `'text'` и `'text'`.

## Смотрите также

- [Converter::encode](encode.md)
- [Converter::decode](decode.md)
