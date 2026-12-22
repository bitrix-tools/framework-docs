---
title: Получить имя тега Element::getTagName
description: Метод Element::getTagName возвращает имя тега элемента в верхнем регистре.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Element::getTagName` возвращает имя тега элемента.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Element`:

```php
public function getTagName()
```

## Возвращаемое значение

Имя тега в верхнем регистре: конструктор элемента приводит к нему переданное имя.

## Особенности

- Регистр не зависит от того, как тег записан в разметке: `div` и `DIV` дают одинаковый результат.
- Имя узла и имя тега хранятся отдельно. Метод возвращает тег, а `getNodeName` возвращает имя узла, которое можно заменить методом [Node::setNodeName](../node/set-node-name.md). Тег в разметке при этом изменится, а `getTagName` вернет прежний.
- Поиск `getElementsByTagName` у документа и селекторы вида `div` работают по имени узла, а не по тегу.

## Примеры

**Пример.** Код выводит тег двух элементов:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();

echo 'div: ', $document->createElement('div')->getTagName(), PHP_EOL;
echo 'span: ', $document->createElement('span')->getTagName(), PHP_EOL;
echo 'прописными: ', $document->createElement('DIV')->getTagName(), PHP_EOL;
```

Код выведет:

```text
div: DIV
span: SPAN
прописными: DIV
```

## Смотрите также

- [Получить имя узла Node::getNodeName](../node/get-node-name.md)
- [Element — элемент HTML](index.md)
