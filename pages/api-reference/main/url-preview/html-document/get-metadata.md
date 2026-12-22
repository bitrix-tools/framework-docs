---
title: Получить все метаданные HtmlDocument::getMetadata
description: Метод HtmlDocument::getMetadata возвращает массив метаданных документа с заголовком, описанием, картинкой, кодом встраивания и сроком жизни.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getMetadata` возвращает все метаданные, которые собрали парсеры. Этот массив [UrlPreview](../url-preview/index.md) сохраняет в [UrlMetadataTable](../url-metadata-table/index.md).

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getMetadata()
```

## Возвращаемое значение

Массив с метаданными документа:

#|
|| Ключ | Описание ||
|| `TITLE`<br>`string` \| `null` | Заголовок страницы ||
|| `DESCRIPTION`<br>`string` \| `null` | Описание страницы ||
|| `IMAGE`<br>`string` \| `null` | Абсолютный адрес главной картинки ||
|| `EMBED`<br>`string` \| `null` | HTML-код встраивания. Заполняется только для доверенного хоста ||
|| `DATE_EXPIRE`<br>`DateTime` \| `null` | Срок жизни метаданных ||
|| `EXTRA`<br>`array` | Дополнительные поля, которые записал [setExtraField](set-extra-field.md). Ключа нет, пока ни одно поле не записано ||
|#

Документ всегда возвращает массив. Докблок метода обещает еще и `false`, но код это значение не возвращает: незаполненные поля остаются в массиве со значением `null`.

## Особенности

Метод возвращает массив по значению: правка результата не меняет документ. Значения внутри не копируются, объект `DateTime` в поле `DATE_EXPIRE` общий с документом.

Проверять полноту метаданных этим массивом не нужно, для этого есть [checkMetadata](check-metadata.md).

## Примеры

**Пример.** Код собирает метаданные из разметки методом [getMetaContent](get-meta-content.md), записывает их в документ и выводит результат:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<html><head>'
    . '<meta charset="utf-8">'
    . '<meta property="og:title" content="demo_page">'
    . '<meta name="description" content="Страница проверки">'
    . '</head></html>';
$document = new HtmlDocument($html, new Uri('https://example.ru/news/demo.html'));
$document->setEncoding('utf-8');

$document->setTitle($document->getMetaContent('og:title'));
$document->setDescription($document->getMetaContent('description'));

$metadata = $document->getMetadata();
echo $metadata['TITLE'] . PHP_EOL;
echo $metadata['DESCRIPTION'] . PHP_EOL;
var_export($metadata['IMAGE']);
```

Код выведет:

```text
demo_page
Страница проверки
NULL
```

## Смотрите также

- [checkMetadata](check-metadata.md)
- [getExtraField](get-extra-field.md)
