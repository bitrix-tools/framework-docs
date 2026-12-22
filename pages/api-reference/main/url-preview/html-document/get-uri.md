---
title: Получить адрес страницы HtmlDocument::getUri
description: Метод HtmlDocument::getUri возвращает адрес страницы, который документ получил в конструкторе.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getUri` возвращает адрес разбираемой страницы. По нему [ParserChain::extractMetadata](../parser-chain/extract-metadata.md) выбирает парсер для хоста, а сеттеры документа переводят относительные адреса в абсолютные.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getUri()
```

## Возвращаемое значение

Объект `Bitrix\Main\Web\Uri` с адресом, который передан конструктору. Метод возвращает тот же объект, а не копию: изменения объекта видны документу.

## Примеры

**Пример.** Код читает адрес документа и выводит хост страницы:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));

echo $document->getUri()->getHost() . PHP_EOL;
```

Код выведет:

```text
example.ru
```

## Смотрите также

- [getHtml](get-html.md)
- [setExtraField](set-extra-field.md)
