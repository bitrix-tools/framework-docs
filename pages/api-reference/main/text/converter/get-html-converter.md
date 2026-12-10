---
title: Получить объект для HTML Converter::getHtmlConverter
description: Статический метод Converter::getHtmlConverter возвращает объект HtmlConverter, который экранирует специальные символы HTML. Объект один на запрос.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Converter::getHtmlConverter` возвращает объект [HtmlConverter](../html-converter/index.md). Объект экранирует специальные символы HTML в значениях перед выводом на страницу.

Сигнатура метода в классе `Bitrix\Main\Text\Converter`:

```php
public static function getHtmlConverter()
```

## Параметры

Метод не принимает параметров.

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Text\HtmlConverter`.

## Особенности

Метод создает объект при первом вызове. Следующие вызовы возвращают тот же объект.

## Примеры

**Пример.** Код экранирует название перед выводом в HTML:

```php
<?php
use Bitrix\Main\Text\Converter;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$converter = Converter::getHtmlConverter();

echo $converter->encode('Акт <черновик> & "копия"');
```

Код выведет `Акт &lt;черновик&gt; &amp; &quot;копия&quot;`.

## Смотрите также

- [HtmlConverter](../html-converter/index.md)
- [Converter::getXmlConverter](get-xml-converter.md)
- [Result::fetch](../../db/result/fetch.md)
