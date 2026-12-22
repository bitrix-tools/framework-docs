---
title: Записать дополнительное поле HtmlDocument::setExtraField
description: Метод HtmlDocument::setExtraField записывает дополнительное поле метаданных, для FAVICON переводит адрес в абсолютный, для IMAGES отбирает до четырех адресов картинок.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setExtraField` записывает дополнительное поле метаданных. Поля `FAVICON` и `IMAGES` метод обрабатывает по-своему, остальные значения очищает как обычный текст.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setExtraField($fieldName, $fieldValue)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| fieldName\* | `string` | Имя поля. Значения `FAVICON` и `IMAGES` обрабатываются отдельно, любое другое имя записывается как текст |
| fieldValue\* | `string` \| `array` | Значение поля. Для `IMAGES` нужен массив адресов, иначе поле не записывается |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Поле `FAVICON` переводится в абсолютный адрес по адресу документа. Если адрес разобрать не удалось, в поле записывается `null`.

Поле `IMAGES` принимает массив адресов. Каждый адрес переводится в абсолютный и проверяется по длине, негодный адрес отбрасывается. Записываются первые `MAX_IMAGES`, то есть четыре, адреса, остальные не читаются.

Поле `IMAGES` не проходит проверку доступности запросом `HEAD`, в отличие от главной картинки в [setImage](set-image.md). Адреса картинок сохраняются, даже если сервер по ним не отвечает.

Остальные значения проходят через `filterString`: декодирование HTML-мнемоник, перекодировка в кодировку сайта, обрезка пробелов и вырезание тегов. Так же очищаются заголовок и описание.

## Примеры

**Пример.** Код записывает значок страницы, список картинок и произвольное поле:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$document->setEncoding('utf-8');

$document->setExtraField('FAVICON', '/favicon.ico');
$document->setExtraField('IMAGES', [
    '/upload/first.png',
    'second.png',
    '/upload/third.png',
    '/upload/fourth.png',
    '/upload/fifth.png',
]);
$document->setExtraField('AUTHOR', ' Редакция <b>сайта</b> ');

var_export($document->getExtraField('FAVICON'));
echo PHP_EOL;
var_export($document->getExtraField('IMAGES'));
echo PHP_EOL;
echo $document->getExtraField('AUTHOR') . PHP_EOL;
```

Код выведет:

```text
'https://example.ru/favicon.ico'
array (
  0 => 'https://example.ru/upload/first.png',
  1 => 'https://example.ru/news/second.png',
  2 => 'https://example.ru/upload/third.png',
  3 => 'https://example.ru/upload/fourth.png',
)
Редакция сайта
```

## Смотрите также

- [getExtraField](get-extra-field.md)
- [setImage](set-image.md)
