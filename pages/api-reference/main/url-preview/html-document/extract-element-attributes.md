---
title: Получить атрибуты тегов HtmlDocument::extractElementAttributes
description: Метод HtmlDocument::extractElementAttributes разбирает HTML регулярным выражением и возвращает список наборов атрибутов для тегов указанного вида.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::extractElementAttributes` собирает атрибуты всех тегов указанного вида. На нем построены [getMetaContent](get-meta-content.md), [getLinkHref](get-link-href.md) и [detectEncoding](detect-encoding.md), поэтому его поведение задает разбор всей разметки.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function extractElementAttributes($tagName)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| tagName\* | `string` | Имя тега без угловых скобок, например `meta` или `link`. Метод подставляет его в регулярное выражение как есть |

## Возвращаемое значение

Массив наборов атрибутов, по одному массиву на каждый найденный тег. Ключи внутри набора — имена атрибутов в нижнем регистре, значения — строки из разметки.

Если тегов такого вида нет, метод возвращает пустой массив. Если у тега не удалось прочитать ни один атрибут, его набор попадает в результат пустым.

## Особенности

Разметку метод разбирает регулярными выражениями, а не объектной моделью документа. Отсюда правила разбора:

- значение атрибута должно стоять в одинарных или двойных кавычках, атрибут без кавычек не распознается;
- имена атрибутов приводятся к нижнему регистру;
- при повторе атрибута в одном теге остается последнее значение;
- тег разбирается до первого символа `>`, поэтому символ `>` в значении атрибута обрывает тег;
- имя тега сравнивается по началу: для `a` в результат попадут и теги `article`, `abbr`;
- тег без атрибутов, например `<meta>`, захватывает разметку до следующего символа `>`, поэтому в его набор попадают атрибуты соседнего тега.

Теги `meta` документ запоминает при первом вызове [getMetaContent](get-meta-content.md) или [detectEncoding](detect-encoding.md), теги `link` — при первом вызове [getLinkHref](get-link-href.md). Прямой вызов `extractElementAttributes` разбирает разметку каждый раз.

## Примеры

**Пример.** Код разбирает теги `meta` страницы и выводит атрибуты первого из них:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$html = '<html><head>'
    . '<meta charset="utf-8">'
    . '<meta property="og:title" content="demo_page">'
    . '<meta name=description content=Без кавычек>'
    . '</head></html>';
$document = new HtmlDocument($html, new Uri('https://example.ru/news/demo.html'));

var_export($document->extractElementAttributes('meta'));
```

Код выведет:

```text
array (
  0 => 
  array (
    'charset' => 'utf-8',
  ),
  1 => 
  array (
    'property' => 'og:title',
    'content' => 'demo_page',
  ),
  2 => 
  array (
  ),
)
```

Третий тег попал в результат пустым набором: атрибуты без кавычек метод не распознает.

## Смотрите также

- [getMetaContent](get-meta-content.md)
- [getLinkHref](get-link-href.md)
- [detectEncoding](detect-encoding.md)
