---
title: Получить общий парсер HTML Parser::getHtmlParser
description: Статический метод Parser::getHtmlParser создает один парсер HtmlParser на процесс и дальше возвращает тот же объект.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Статический метод `Parser::getHtmlParser` возвращает общий парсер HTML. Первый вызов создает объект `Bitrix\Main\Web\DOM\HtmlParser`, следующие вызовы возвращают его же.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Parser`:

```php
public static function getHtmlParser()
```

## Возвращаемое значение

Метод возвращает объект `Bitrix\Main\Web\DOM\HtmlParser`. Это один и тот же объект на весь процесс.

## Особенности

- Парсер хранится в статическом свойстве класса. Повторный вызов не создает новый объект, поэтому его состояние общее для всех документов процесса.
- Конструктор [Document](../document/index.md) при создании берет парсер этим методом.

## Примеры

**Пример.** Код сравнивает два вызова и парсер документа:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\Parser;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

var_dump(Parser::getHtmlParser() === Parser::getHtmlParser());
var_dump($document->getParser() === Parser::getHtmlParser());
```

Код выведет:

```text
bool(true)
bool(true)
```

## Смотрите также

- [Parser::setConfig](set-config.md)
- [Document::getParser](../document/get-parser.md)
