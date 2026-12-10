---
title: Получить объект для XML Converter::getXmlConverter
description: Статический метод Converter::getXmlConverter возвращает объект XmlConverter, который экранирует специальные символы в значениях для вывода в XML. Объект один на запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Converter::getXmlConverter` возвращает объект `Bitrix\Main\Text\XmlConverter`. Объект экранирует символы `&`, `<`, `>` и `"` в значениях для вывода в XML.

Сигнатура метода в классе `Bitrix\Main\Text\Converter`:

```php
public static function getXmlConverter()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Text\XmlConverter`. Объект работает так:

- метод `encode` экранирует значение методом [HtmlFilter::encode](../html-filter/encode.md) с параметрами по умолчанию, одинарную кавычку не меняет,
- метод `decode` возвращает символы функцией `htmlspecialchars_decode`,
- оба метода не учитывают параметр `textType` и экранируют значение типа `html`,
- для `null` оба метода возвращают пустую строку,
- объекты оба метода возвращают без изменений.

## Особенности

Метод создает объект при первом вызове. Следующие вызовы возвращают тот же объект.

## Примеры

**Пример.** Код экранирует адрес страницы для тега `loc` карты сайта:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = Converter::getXmlConverter();

echo '<loc>' . $converter->encode('https://example.com/catalog/?unit=kg&page=2') . '</loc>';
```

Код выведет `<loc>https://example.com/catalog/?unit=kg&amp;page=2</loc>`.

## Смотрите также

- [Converter::getHtmlConverter](get-html-converter.md)
- [Converter::getEmptyConverter](get-empty-converter.md)
