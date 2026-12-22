---
title: Получить значение тега meta HtmlDocument::getMetaContent
description: Метод HtmlDocument::getMetaContent возвращает содержимое тега meta по имени или свойству и приводит имя к нижнему регистру при сравнении.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getMetaContent` возвращает содержимое тега `meta`. Парсеры читают им заголовок и описание страницы: `og:title`, `og:description`, `description`.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getMetaContent($name)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| name\* | `string` | Значение атрибута `name` или `property`. Регистр значения не важен |

## Возвращаемое значение

Строка из атрибута `content` первого подходящего тега или `null`, если такого тега нет.

## Особенности

Метод сравнивает переданное имя с атрибутами `name` и `property`: тег подходит, если совпал любой из них. Обе стороны сравнения приводятся к нижнему регистру, поэтому `og:title` и `OG:TITLE` дают один результат.

Тег с пустым атрибутом `content` пропускается: метод ищет следующий подходящий тег. Если у всех подходящих тегов содержимое пустое, возвращается `null`.

Значение возвращается как есть, без декодирования HTML-мнемоник. Очистку выполняют сеттеры, например [setTitle](set-title.md).

## Примеры

**Пример.** Код читает заголовок из свойства Open Graph и описание по имени тега:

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

echo $document->getMetaContent('og:title') . PHP_EOL;
echo $document->getMetaContent('DESCRIPTION') . PHP_EOL;
var_export($document->getMetaContent('og:image'));
```

Код выведет:

```text
demo_page
Страница проверки
NULL
```

## Смотрите также

- [getLinkHref](get-link-href.md)
- [extractElementAttributes](extract-element-attributes.md)
- [getMetadata](get-metadata.md)
