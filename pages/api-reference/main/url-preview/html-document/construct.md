---
title: Создать документ из HTML-кода HtmlDocument::__construct
description: Конструктор HtmlDocument::__construct создает документ из HTML-кода страницы и ее адреса и обрезает код до мегабайта.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Конструктор `HtmlDocument::__construct` создает документ предпросмотра: сохраняет HTML-код страницы и ее адрес. Кодировку страницы конструктор не определяет, ее задают методом [setEncoding](set-encoding.md).

Сигнатура конструктора в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function __construct($html, Uri $uri)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| html\* | `string` | HTML-код страницы. Код длиннее константы `MAX_HTML_LENGTH` обрезается |
| uri\* | `Bitrix\Main\Web\Uri` | Адрес страницы. По нему документ переводит относительные адреса в абсолютные и проверяет хост |

## Возвращаемое значение

Метод ничего не возвращает. Документ создается с пустыми метаданными: поля `TITLE`, `DESCRIPTION`, `IMAGE`, `EMBED` и `DATE_EXPIRE` равны `null`.

## Особенности

Код обрезается функцией `substr` до `1048576` байт, а не символов. Для страницы в однобайтовой кодировке это мегабайт текста, для страницы в UTF-8 — меньше. Разрез может прийтись на середину многобайтового символа, и последний символ в документе окажется испорченным.

Обрезка считается от начала кода, поэтому теги в конце длинной страницы в документ не попадают. Поиск метаданных идет по усеченному коду, и метатеги, которые стоят в конце страницы, могут не найтись.

## Примеры

**Пример.** Код создает документ из разметки, задает кодировку и читает адрес и длину сохраненного HTML:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<html><head><title>demo_page</title></head><body>text</body></html>';
$uri = new Uri('https://example.ru/news/demo.html');

$document = new HtmlDocument($html, $uri);
$document->setEncoding('utf-8');

echo (string)$document->getUri() . PHP_EOL;
echo mb_strlen($document->getHtml()) . PHP_EOL;
```

Код выведет:

```text
https://example.ru/news/demo.html
67
```

## Смотрите также

- [getHtml](get-html.md)
- [setEncoding](set-encoding.md)
