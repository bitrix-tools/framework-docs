---
title: Получить адрес из тега link HtmlDocument::getLinkHref
description: Метод HtmlDocument::getLinkHref возвращает значение атрибута href тега link с указанным значением rel, например адрес значка страницы.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getLinkHref` возвращает адрес из тега `link` с нужным значением атрибута `rel`. Им находят значок страницы и адрес канонической версии.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getLinkHref($rel)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| rel\* | `string` | Значение атрибута `rel`, например `icon` или `canonical`. Регистр значения не важен |

## Возвращаемое значение

Значение атрибута `href` первого подходящего тега или `null`, если такого тега нет.

## Особенности

Сравнение идет по всему значению атрибута, а не по отдельному слову. У тега `<link rel="shortcut icon">` значение `rel` не равно `icon`, и метод его не найдет.

Тег с пустым атрибутом `href` пропускается, поиск продолжается. Адрес возвращается в том виде, в каком стоит в разметке: относительный адрес документ не переводит в абсолютный, это делает [setExtraField](set-extra-field.md) для поля `FAVICON`.

## Примеры

**Пример.** Код читает адрес значка и адрес канонической версии страницы:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<html><head>'
    . '<link rel="icon" href="/favicon.ico">'
    . '<link rel="canonical" href="https://example.ru/news/demo.html">'
    . '</head></html>';
$document = new HtmlDocument($html, new Uri('https://example.ru/news/demo.html'));

echo $document->getLinkHref('icon') . PHP_EOL;
echo $document->getLinkHref('CANONICAL') . PHP_EOL;
var_export($document->getLinkHref('shortcut icon'));
```

Код выведет:

```text
/favicon.ico
https://example.ru/news/demo.html
NULL
```

## Смотрите также

- [getMetaContent](get-meta-content.md)
- [setExtraField](set-extra-field.md)
- [extractElementAttributes](extract-element-attributes.md)
