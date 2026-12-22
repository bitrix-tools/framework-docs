---
title: Получить последнего ребенка Node::getLastChild
description: Метод Node::getLastChild возвращает последний узел из списка детей, а у узла без детей — null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getLastChild` возвращает последнего ребенка узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getLastChild()
```

## Возвращаемое значение

Последний узел из списка детей или `null`, если детей нет.

## Особенности

- Последним ребенком бывает любой узел: после разбора разметки это часто текстовый узел между закрывающими тегами.
- Метод перебирает весь список детей через [getChildNodesArray](get-child-nodes-array.md), поэтому на длинных списках он линейный.
- Порядок детей задает вставка: [appendChild](append-child.md) добавляет в конец, [insertBefore](insert-before.md) вставляет перед указанным узлом.

## Примеры

**Пример.** Код выводит последнего ребенка блока:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));
$div->appendChild($document->createElement('p'));

echo 'Последний ребенок: ', $div->getLastChild()->getNodeName(), PHP_EOL;
echo 'У пустого элемента: ', var_export($document->createElement('div')->getLastChild(), true), PHP_EOL;
```

Код выведет:

```text
Последний ребенок: P
У пустого элемента: NULL
```

## Смотрите также

- [Получить первого ребенка Node::getFirstChild](get-first-child.md)
- [Добавить ребенка Node::appendChild](append-child.md)
