---
title: Получить элемент BODY Document::getBody
description: Метод Document::getBody возвращает элемент BODY из корневого элемента HTML или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getBody` возвращает элемент `BODY` среди прямых потомков элемента `HTML`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getBody()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Element](../element/index.md) или `null`, если нет элемента `HTML` или `BODY`.

## Особенности

- Для фрагмента без `<html>` и `<body>` метод вернет `null`, потому что парсер не создает эти элементы.

## Примеры

**Пример.** Код выводит разметку внутри `BODY`:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<html><head><title>Каталог</title></head><body><h1>Товары</h1></body></html>');

echo $document->getBody()->getInnerHTML();
```

Код выведет `<h1>Товары</h1>`.

## Смотрите также

- [Document::getHead](get-head.md)
- [Document::getDocumentElement](get-document-element.md)
