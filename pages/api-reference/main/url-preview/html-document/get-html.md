---
title: Получить HTML-код страницы HtmlDocument::getHtml
description: Метод HtmlDocument::getHtml возвращает HTML-код документа в том виде, в каком его сохранил конструктор.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getHtml` возвращает HTML-код разбираемой страницы. Парсер получает документ целиком и читает код этим методом, если штатных методов поиска метаданных не хватает.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getHtml()
```

## Возвращаемое значение

Строка с HTML-кодом. Код уже обрезан конструктором до константы `MAX_HTML_LENGTH`, то есть до 1048576 байт.

## Особенности

Метод возвращает код в исходной кодировке страницы. Приводить его к кодировке сайта документ не пытается: кодировку узнают отдельно методом [getEncoding](get-encoding.md). Текст, который документ записывает в метаданные, перекодируется в кодировку сайта.

## Примеры

**Пример.** Код создает документ и проверяет, что HTML сохранен без изменений:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<html><head><title>demo_page</title></head></html>';
$document = new HtmlDocument($html, new Uri('https://example.ru/news/demo.html'));

var_export($document->getHtml() === $html);
```

Код выведет:

```text
true
```

## Смотрите также

- [__construct](construct.md)
- [getEncoding](get-encoding.md)
