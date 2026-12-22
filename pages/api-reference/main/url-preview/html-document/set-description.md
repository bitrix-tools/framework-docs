---
title: Задать описание HtmlDocument::setDescription
description: Метод HtmlDocument::setDescription записывает описание страницы, декодирует HTML-мнемоники, перекодирует текст в кодировку сайта и убирает теги.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `HtmlDocument::setDescription` записывает описание страницы в метаданные документа. Пустое значение метод пропускает: прежнее описание остается на месте.

Сигнатура метода в классе `Bitrix\Main\UrlPreview\HtmlDocument`:

```php
public function setDescription($description)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| description\* | `string` | Описание страницы. Пустая строка ничего не меняет |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

Значение проходит ту же обработку, что и заголовок в [setTitle](set-title.md): декодирование HTML-мнемоник, перекодировка из кодировки документа в кодировку сайта, обрезка пробелов по краям и вырезание тегов.

Метод не ограничивает длину описания. Предельную длину в 500 символов для внешних страниц применяет `UrlPreview` уже после разбора, у самого документа описание хранится целиком.

## Примеры

**Пример.** Код записывает описание с тегом `<br>`:

```php
<?php
use Bitrix\Main\UrlPreview\HtmlDocument;
use Bitrix\Main\Web\Uri;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new HtmlDocument('<html><head><meta charset="utf-8"></head></html>', new Uri('https://example.ru/news/demo.html'));
$document->setEncoding('utf-8');
$document->setDescription("Страница проверки<br>метаданных");

echo $document->getDescription() . PHP_EOL;
```

Код выведет:

```text
Страница проверкиметаданных
```

## Смотрите также

- [getDescription](get-description.md)
- [setTitle](set-title.md)
