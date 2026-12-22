---
title: Получить заголовок HtmlDocument::getTitle
description: Метод HtmlDocument::getTitle возвращает заголовок страницы, который записал парсер, или null, если заголовок не найден.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getTitle` возвращает заголовок страницы из метаданных документа. Парсеры вызывают его, чтобы не перезаписывать значение, которое нашел предыдущий парсер цепочки.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getTitle()
```

## Возвращаемое значение

Строка с заголовком или `null`, если заголовок не задан. Сеттер уже декодировал мнемоники, обрезал пробелы по краям и вырезал HTML-теги.

## Примеры

**Пример.** Код читает заголовок до и после заполнения:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));

var_export($document->getTitle());
echo PHP_EOL;

$document->setTitle('demo_page');
echo $document->getTitle() . PHP_EOL;
```

Код выведет:

```text
NULL
demo_page
```

## Смотрите также

- [setTitle](set-title.md)
- [getMetadata](get-metadata.md)
