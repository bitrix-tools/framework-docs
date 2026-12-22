---
title: Запустить парсеры метаданных ParserChain::extractMetadata
description: Метод ParserChain::extractMetadata запускает парсеры метаданных по цепочке и останавливается, когда HtmlDocument::checkMetadata вернет true.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `ParserChain::extractMetadata` заполняет метаданные документа: запускает парсеры по цепочке и останавливается, когда документ собрал обязательные поля. Метод вызывает [UrlPreview](../url-preview/index.md) после загрузки внешней страницы.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\ParserChain`:

```php
public static function extractMetadata(HtmlDocument $document)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| document\* | `Bitrix\Main\UrlPreview\HtmlDocument` | Документ с HTML-кодом и адресом страницы. Метод заполняет его метаданные |

## Возвращаемое значение

Метод ничего не возвращает. Результат читают из документа методом [HtmlDocument::getMetadata](../html-document/get-metadata.md).

## Порядок парсеров

Первым запускается парсер для хоста документа, если он зарегистрирован. В ядре такие парсеры есть для нескольких популярных сайтов, например `Bitrix\Main\UrlPreview\Parser\RuTube` для `rutube.ru`. Свой парсер для хоста регистрирует метод [registerMetadataParser](register-metadata-parser.md).

После парсера хоста запускаются общие парсеры:

1. `Bitrix\Main\UrlPreview\Parser\OpenGraph` — разметка Open Graph;
2. `Bitrix\Main\UrlPreview\Parser\SchemaOrg` — микроразметка, атрибуты `itemprop`;
3. `Bitrix\Main\UrlPreview\Parser\Oembed` — разметка OEmbed;
4. `Bitrix\Main\UrlPreview\Parser\Common` — заголовок из `meta name="title"`, а если его нет — из тега `title`, описание из `meta name="description"`, картинка из `link rel="image_src"` или единственного подходящего тега `img`. Несколько подходящих картинок попадают в дополнительное поле `IMAGES`.

## Особенности

После каждого парсера метод вызывает [HtmlDocument::checkMetadata](../html-document/check-metadata.md). Если документ собрал обязательные метаданные, перебор прекращается и следующие парсеры не запускаются.

Хост сравнивается точно со значением `Uri::getHost()`. Для страницы `https://example.ru/` парсер хоста `example.ru` запустится, для `https://www.example.ru/` — нет.

Если класс парсера не найден, метод пропускает его и идет дальше. Если класс есть, но не наследует `Bitrix\Main\UrlPreview\Parser`, парсер тоже не запускается: метод создает объект и проверяет наследование перед вызовом `handle`.

Метод не создает документ и не сохраняет метаданные. Документ готовит вызывающий код: он же задает кодировку методом [HtmlDocument::setEncoding](../html-document/set-encoding.md), иначе текст метаданных перекодируется по кодировке, найденной в разметке.

## Примеры

**Пример.** Код разбирает страницу `example.ru` своим парсером: парсер заполняет заголовок, описание и картинку, после чего цепочка останавливается:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\UrlPreview\Parser;
use Bitrix\Main\UrlPreview\ParserChain;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

class DemoParser extends Parser
{
    public function handle(HtmlDocument $document)
    {
        $document->setTitle('demo_page');
        $document->setDescription('Страница проверки метаданных');
        $document->setImage('http://127.0.0.1/demo_image.png');
    }
}

ParserChain::registerMetadataParser('example.ru', DemoParser::class);

$html = '<html><head><meta charset="utf-8"><title>заголовок из разметки</title></head></html>';
$document = new HtmlDocument($html, new Uri('https://example.ru/news/demo.html'));
$document->setEncoding('utf-8');

ParserChain::extractMetadata($document);

$metadata = $document->getMetadata();
echo $metadata['TITLE'] . PHP_EOL;
echo $metadata['DESCRIPTION'] . PHP_EOL;
echo $metadata['IMAGE'] . PHP_EOL;
var_export($document->checkMetadata());
```

Код выведет:

```text
demo_page
Страница проверки метаданных
http://127.0.0.1/demo_image.png
true
```

Заголовок из тега `title` не попал в результат: парсер хоста заполнил обязательные поля, и общий парсер `Common` не запускался.

## Смотрите также

- [registerMetadataParser](register-metadata-parser.md)
- [HtmlDocument::checkMetadata](../html-document/check-metadata.md)
- [UrlPreview::getMetadataByUrl](../url-preview/get-metadata-by-url.md)
