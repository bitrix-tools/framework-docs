---
title: Задать код встраивания HtmlDocument::setEmbed
description: Метод HtmlDocument::setEmbed записывает HTML-код встраивания, только если хост страницы входит в список доверенных.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setEmbed` записывает HTML-код встраивания страницы. Код принимается, только если хост страницы доверенный.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setEmbed($embed)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| embed\* | `string` | HTML-код для встраивания страницы в рамку. Значение не очищается и записывается как есть |

## Возвращаемое значение

Метод ничего не возвращает. Для недоверенного хоста код не записывается, и поле `EMBED` остается пустым.

## Особенности

Доверенность хоста метод проверяет через `UrlPreview::isHostTrusted` по адресу документа. Список доверенных доменов приведен на странице [UrlPreview::isHostTrusted](../url-preview/is-host-trusted.md).

Значение не проходит очистку, которую получают заголовок и описание: HTML-мнемоники не декодируются, теги не вырезаются. Код встраивания состоит из тегов, поэтому очистка здесь была бы вредна.

Пока код встраивания не записан, метаданные доверенного хоста считаются неполными: [checkMetadata](check-metadata.md) требует заполненное поле `EMBED`.

## Примеры

**Пример.** Код задает код встраивания двум страницам: доверенной и обычной:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$trusted = new HtmlDocument('<html></html>', new Uri('https://rutube.ru/video/demo/'));
$trusted->setEmbed('<iframe src="https://rutube.ru/play/embed/demo/"></iframe>');

$regular = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$regular->setEmbed('<iframe src="https://example.ru/embed/demo/"></iframe>');

var_export($trusted->getEmdbed() !== null);
echo PHP_EOL;
var_export($regular->getEmdbed());
```

Код выведет:

```text
true
NULL
```

## Смотрите также

- [getEmdbed](get-emdbed.md)
- [checkMetadata](check-metadata.md)
