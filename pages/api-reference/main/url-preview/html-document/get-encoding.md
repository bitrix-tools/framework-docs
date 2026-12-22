---
title: Получить кодировку страницы HtmlDocument::getEncoding
description: Метод HtmlDocument::getEncoding возвращает заданную кодировку страницы, а если ее не задавали, определяет кодировку по разметке и запоминает результат.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::getEncoding` возвращает кодировку HTML-кода страницы. Если кодировку не задавали, метод определяет ее по разметке и запоминает результат.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function getEncoding()
```

## Возвращаемое значение

Строка с именем кодировки. Если кодировку не задавали и в разметке ее нет, метод возвращает пустую строку.

## Особенности

Первое обращение без заданной кодировки запускает [detectEncoding](detect-encoding.md). Найденное значение метод сохраняет в документе, поэтому повторные вызовы разметку не разбирают.

Если в разметке кодировки нет, результат остается пустым, и каждый следующий вызов ищет ее заново. Чтобы избежать повторного поиска, задайте кодировку методом [setEncoding](set-encoding.md).

## Примеры

**Пример.** Код читает кодировку документа без [setEncoding](set-encoding.md) и документа с кодировкой в разметке:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$empty = new HtmlDocument('<html><head></head></html>', new Uri('https://example.ru/news/demo.html'));
$detected = new HtmlDocument(
    '<html><head><meta charset="utf-8"></head></html>',
    new Uri('https://example.ru/news/demo.html')
);

var_export($empty->getEncoding());
echo PHP_EOL;
echo $detected->getEncoding() . PHP_EOL;
```

Код выведет:

```text
''
utf-8
```

## Смотрите также

- [setEncoding](set-encoding.md)
- [detectEncoding](detect-encoding.md)
