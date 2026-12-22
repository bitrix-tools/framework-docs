---
title: Получить описание HtmlDocument::getDescription
description: Метод HtmlDocument::getDescription возвращает описание страницы, которое записал парсер, или null, если описание не найдено.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getDescription` возвращает описание страницы из метаданных документа. Парсеры вызывают его, чтобы проверить, не заполнил ли описание предыдущий парсер.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getDescription()
```

## Возвращаемое значение

Строка с описанием или `null`, если описание не задано.

## Примеры

**Пример.** Код читает описание после заполнения документа:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$document->setDescription('Страница проверки');

echo $document->getDescription() . PHP_EOL;
```

Код выведет:

```text
Страница проверки
```

## Смотрите также

- [setDescription](set-description.md)
- [getMetadata](get-metadata.md)
