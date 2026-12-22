---
title: Задать кодировку страницы HtmlDocument::setEncoding
description: Метод HtmlDocument::setEncoding задает кодировку HTML-кода страницы и убирает пробелы и кавычки по краям значения.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setEncoding` задает кодировку HTML-кода страницы. По ней документ перекодирует текст метаданных в кодировку сайта.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setEncoding($encoding)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| encoding\* | `string` | Кодировка, например `utf-8` или `windows-1251`. Пробелы, переводы строк, нулевой байт и кавычки по краям метод убирает |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Метод убирает с обоих краев значения символы пробела, табуляции, перевода строки, возврата каретки, нулевой байт, вертикальную табуляцию, одинарную и двойную кавычку. Так значение из заголовка ответа вида `"utf-8"` превращается в `utf-8`.

Пустое значение метод принимает. Тогда кодировка остается незаданной, и [getEncoding](get-encoding.md) попробует определить ее по разметке страницы.

Проверять, что кодировка известна PHP, метод не пытается. Неверное имя дойдет до `html_entity_decode` и `Encoding::convertEncoding` при очистке текста.

## Примеры

**Пример.** Код задает кодировку в кавычках и читает ее обратно:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html></html>', new Uri('https://example.ru/news/demo.html'));
$document->setEncoding(' "utf-8" ');

echo $document->getEncoding() . PHP_EOL;
```

Код выведет:

```text
utf-8
```

## Смотрите также

- [getEncoding](get-encoding.md)
- [detectEncoding](detect-encoding.md)
