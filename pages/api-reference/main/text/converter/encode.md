---
title: Закодировать значение Converter::encode
description: Абстрактный метод Converter::encode кодирует значение перед выводом. HtmlConverter экранирует специальные символы HTML, XmlConverter — для XML, EmptyConverter возвращает значение без изменений.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Абстрактный метод `Converter::encode` кодирует значение перед выводом. Как именно, задает класс-наследник. Объект получите статическим методом класса, например [getHtmlConverter](get-html-converter.md). Метод [decode](decode.md) выполняет обратное преобразование.

Сигнатура метода в классе `Bitrix\Main\Text\Converter`:

```php
abstract public function encode($text, $textType = "");
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| text\* | `string`, `null`, `object` | Задает значение для кодирования |
| textType | `string` | Задает тип текста — константу `Converter::TEXT` или `Converter::HTML`. По умолчанию — `""`, такое значение метод [initTextType](init-text-type.md) приводит к `text` |

Типы в таблице описывают назначение аргументов. Сигнатура PHP не объявляет их.

## Возвращаемое значение

Результат зависит от класса объекта.

| Класс | Результат |
| --- | --- |
| [HtmlConverter](../html-converter/index.md) | Строка, в которой метод заменил символы `&`, `<`, `>` и `"` HTML-сущностями. Одинарную кавычку метод не меняет. Значение типа `html` метод возвращает без изменений. Для `null` возвращает пустую строку. Объект возвращает без изменений |
| `XmlConverter` | Строка, в которой метод заменил символы `&`, `<`, `>` и `"` HTML-сущностями. Одинарную кавычку метод не меняет. Тип текста не учитывает. Для `null` возвращает пустую строку. Объект возвращает без изменений |
| `EmptyConverter` | Значение без изменений |

## Примеры

**Пример.** Код кодирует одно и то же значение как обычный текст и как готовый HTML:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = Converter::getHtmlConverter();
$value = '<b>Утвержден</b>';

echo $converter->encode($value) . PHP_EOL;
echo $converter->encode($value, Converter::HTML);
```

Код выведет `&lt;b&gt;Утвержден&lt;/b&gt;` и `<b>Утвержден</b>`.

## Смотрите также

- [Converter::decode](decode.md)
- [Converter::initTextType](init-text-type.md)
- [HtmlFilter::encode](../html-filter/encode.md)
