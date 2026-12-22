---
title: Получить парсер документа Document::getParser
description: Метод Document::getParser возвращает парсер, которым документ разбирает и собирает HTML. По умолчанию это общий HtmlParser.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getParser` возвращает парсер документа. Парсер разбирает строку в [loadHTML](load-html.md) и собирает разметку в [saveHTML](save-html.md).

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getParser()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Parser](../parser/index.md). Конструктор документа задает общий для всех документов объект `HtmlParser`.

## Особенности

- Все документы по умолчанию используют один объект `HtmlParser`. Если изменить его настройки, например свойство `storePhpCode`, изменения затронут все документы скрипта. Для отдельных настроек задайте документу свой парсер методом [setParser](set-parser.md).

## Примеры

**Пример.** Код проверяет, что два документа используют один парсер:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = new Document();
$second = new Document();

echo get_class($first->getParser()) . ' ' . var_export($first->getParser() === $second->getParser(), true);
```

Код выведет `Bitrix\Main\Web\DOM\HtmlParser true`.

## Смотрите также

- [Document::setParser](set-parser.md)
