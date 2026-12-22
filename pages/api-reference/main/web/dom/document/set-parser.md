---
title: Задать парсер документа Document::setParser
description: Метод Document::setParser задает документу парсер для разбора и сборки HTML.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::setParser` задает документу парсер. Конструктор вызывает этот метод с общим `HtmlParser`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function setParser(Parser $parser)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| parser\* | [Bitrix\Main\Web\DOM\Parser](../parser/index.md) | Задает парсер — объект класса, унаследованного от абстрактного `Parser` |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Парсер нужен и при сборке разметки. Методы `getOuterHTML` и `getInnerHTML` узлов вызывают парсер документа-владельца.
- Задайте парсер до вызова [loadHTML](load-html.md).

## Примеры

**Пример.** Код задает документу собственный объект `HtmlParser`, чтобы не менять общий:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\HtmlParser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->setParser(new HtmlParser());

echo var_export($document->getParser() === (new Document())->getParser(), true);
```

Код выведет `false`.

## Смотрите также

- [Document::getParser](get-parser.md)
- [Document::loadHTML](load-html.md)
