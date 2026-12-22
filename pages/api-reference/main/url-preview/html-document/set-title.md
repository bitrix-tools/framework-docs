---
title: Задать заголовок HtmlDocument::setTitle
description: Метод HtmlDocument::setTitle записывает заголовок страницы, декодирует HTML-мнемоники, перекодирует текст в кодировку сайта и убирает теги.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setTitle` записывает заголовок страницы в метаданные документа. Пустое значение метод пропускает: прежний заголовок остается на месте.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setTitle($title)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| title\* | `string` | Заголовок страницы. Пустая строка ничего не меняет |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Значение проходит через защищенный метод `filterString`, который выполняет четыре действия по порядку:

1. декодирует HTML-мнемоники в кодировке документа, например `&quot;` превращается в кавычку;
2. перекодирует строку из кодировки документа в кодировку сайта;
3. убирает пробелы и переводы строк по краям;
4. вырезает HTML-теги.

Кодировку документа метод берет из [getEncoding](get-encoding.md). Если документ создан без [setEncoding](set-encoding.md), кодировка определяется по разметке страницы, а при неудаче остается пустой.

Метод не проверяет длину заголовка. Ограничение длины описания для внешних страниц применяет `UrlPreview`, а не документ.

## Примеры

**Пример.** Код записывает заголовок с мнемоникой и тегом, затем читает результат:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html><head><meta charset="utf-8"></head></html>', new Uri('https://example.ru/news/demo.html'));
$document->setEncoding('utf-8');
$document->setTitle('  demo_page &quot;новости&quot; <b>сегодня</b>  ');

echo $document->getTitle() . PHP_EOL;
```

Код выведет:

```text
demo_page "новости" сегодня
```

## Смотрите также

- [getTitle](get-title.md)
- [setDescription](set-description.md)
