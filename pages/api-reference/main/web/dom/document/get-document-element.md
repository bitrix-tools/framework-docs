---
title: Получить корневой элемент HTML Document::getDocumentElement
description: Метод Document::getDocumentElement возвращает элемент HTML документа или null, если такого элемента нет.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getDocumentElement` возвращает элемент `HTML` среди прямых потомков документа.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getDocumentElement()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Element](../element/index.md) или `null`.

## Особенности

- Парсер не добавляет элемент `HTML` сам. Если в [loadHTML](load-html.md) передан фрагмент без тега `<html>`, метод вернет `null`.

## Примеры

**Пример.** Код получает корневой элемент страницы:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<html><head><title>Каталог</title></head><body><h1>Товары</h1></body></html>');

echo $document->getDocumentElement()->getNodeName();
```

Код выведет `HTML`.

## Смотрите также

- [Document::getHead](get-head.md)
- [Document::getBody](get-body.md)
