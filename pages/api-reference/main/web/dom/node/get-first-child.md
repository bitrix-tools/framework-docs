---
title: Получить первого ребенка Node::getFirstChild
description: Метод Node::getFirstChild возвращает первый узел из списка детей, а у узла без детей — null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getFirstChild` возвращает первого ребенка узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getFirstChild()
```

## Возвращаемое значение

Первый узел из списка детей или `null`, если детей нет.

## Особенности

- Первым ребенком бывает любой узел: элемент, текст или комментарий. Разбор разметки добавляет текстовые узлы, и тогда первый ребенок — текст.
- Чтобы найти первый элемент, а не любой узел, переберите детей и сравните тип с `Node::ELEMENT_NODE`.

## Примеры

**Пример.** Код вставляет два элемента и выводит первого ребенка блока:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));
$div->appendChild($document->createElement('p'));

echo 'Первый ребенок: ', $div->getFirstChild()->getNodeName(), PHP_EOL;
echo 'У пустого элемента: ', var_export($document->createElement('div')->getFirstChild(), true), PHP_EOL;
```

Код выведет:

```text
Первый ребенок: H2
У пустого элемента: NULL
```

## Смотрите также

- [Получить последнего ребенка Node::getLastChild](get-last-child.md)
- [Получить список детей Node::getChildNodes](get-child-nodes.md)
