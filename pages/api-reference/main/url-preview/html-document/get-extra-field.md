---
title: Получить дополнительное поле HtmlDocument::getExtraField
description: Метод HtmlDocument::getExtraField возвращает значение дополнительного поля метаданных или null, если поле не записано.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getExtraField` возвращает дополнительное поле метаданных, которое записал [setExtraField](set-extra-field.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getExtraField($fieldName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Имя поля. Сравнивается точно, без приведения регистра |

## Возвращаемое значение

Значение поля или `null`, если поле не записано. Поле `IMAGES` возвращается массивом адресов, поля `FAVICON` и произвольные поля — строкой или `null`.

## Особенности

Имя поля метод сравнивает как есть: `FAVICON` и `favicon` — разные поля. Так метод отличается от [getMetaContent](get-meta-content.md), который приводит имя к нижнему регистру.

## Примеры

**Пример.** Код записывает два поля с именами разного регистра и читает их:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$document->setEncoding('utf-8');

$document->setExtraField('FAVICON', '/favicon.ico');
$document->setExtraField('author', 'Редакция');

var_export($document->getExtraField('FAVICON'));
echo PHP_EOL;
echo $document->getExtraField('author') . PHP_EOL;
var_export($document->getExtraField('favicon'));
```

Код выведет:

```text
'https://example.ru/favicon.ico'
Редакция
NULL
```

## Смотрите также

- [setExtraField](set-extra-field.md)
- [getMetadata](get-metadata.md)
