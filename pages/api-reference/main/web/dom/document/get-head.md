---
title: Получить элемент HEAD Document::getHead
description: Метод Document::getHead возвращает элемент HEAD из корневого элемента HTML или null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Document::getHead` возвращает элемент `HEAD` среди прямых потомков элемента `HTML`.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Document`:

```php
public function getHead()
```

## Возвращаемое значение

Метод возвращает объект [Bitrix\Main\Web\DOM\Element](../element/index.md) или `null`, если нет элемента `HTML` или `HEAD`.

## Особенности

- Для фрагмента без `<html>` и `<head>` метод вернет `null`, потому что парсер не создает эти элементы.

## Примеры

**Пример.** Код добавляет в `HEAD` метатег:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$document->loadHTML('<html><head><title>Каталог</title></head><body><h1>Товары</h1></body></html>');

$meta = $document->createElement('meta');
$meta->setAttribute('charset', 'utf-8');
$document->getHead()->appendChild($meta);

echo $document->saveHTML($document->getHead());
```

Код выведет `<head><title>Каталог</title><meta charset="utf-8" /></head>`.

## Смотрите также

- [Document::getBody](get-body.md)
- [Document::getDocumentElement](get-document-element.md)
