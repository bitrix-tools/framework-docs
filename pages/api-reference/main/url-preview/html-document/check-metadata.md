---
title: Проверить обязательные метаданные HtmlDocument::checkMetadata
description: Метод HtmlDocument::checkMetadata проверяет, что заполнены заголовок, описание, картинка и при доверенном хосте код встраивания.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::checkMetadata` проверяет, что метаданные собраны полностью. По его результату [ParserChain::extractMetadata](../parser-chain/extract-metadata.md) решает, запускать ли следующий парсер цепочки.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function checkMetadata()
```

## Возвращаемое значение

`true`, если заполнены поля `TITLE`, `DESCRIPTION` и `IMAGE`. Для доверенного хоста дополнительно требуется заполненное поле `EMBED`. Если хотя бы одно из нужных полей пустое или равно `null`, метод возвращает `false`.

## Особенности

Доверенность хоста метод проверяет через `UrlPreview::isHostTrusted` по адресу документа. Список доверенных доменов описан на странице [UrlPreview::isHostTrusted](../url-preview/is-host-trusted.md).

Пустую строку и `null` метод считает незаполненным полем. Поэтому для нового документа без метаданных он возвращает `false`.

Обязательные поля не зависят от того, что нужно конкретному сценарию. Документ с заголовком и описанием, но без картинки, методом признается неполным.

## Примеры

**Пример.** Код проверяет неполный документ, затем заполняет три обязательных поля и проверяет его снова:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
var_export($document->checkMetadata());
echo PHP_EOL;

$document->setTitle('demo_page');
$document->setDescription('Страница проверки');
$document->setImage('http://127.0.0.1/demo_image.png');

var_export($document->checkMetadata());
```

Код выведет:

```text
false
true
```

## Смотрите также

- [getMetadata](get-metadata.md)
- [ParserChain::extractMetadata](../parser-chain/extract-metadata.md)
