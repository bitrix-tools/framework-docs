---
title: Получить детей массивом Node::getChildNodesArray
description: Метод Node::getChildNodesArray возвращает детей узла массивом; при включенном режиме массивов результат совпадает с getChildNodes.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getChildNodesArray` возвращает детей узла массивом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getChildNodesArray()
```

## Возвращаемое значение

Массив узлов. При включенном режиме `Node::$isNodeListAsArray` метод возвращает тот же массив, что и [getChildNodes](get-child-nodes.md).

## Особенности

- Метод удобен для обхода: результат всегда массив, поэтому к нему применимы `count`, `foreach` и функции работы с массивами.
- Добавление и удаление элементов в полученном массиве не меняет узел. Сами узлы в массиве те же, что в дереве.
- На нем построены [getFirstChild](get-first-child.md), [getLastChild](get-last-child.md), [getPreviousSibling](get-previous-sibling.md), [getNextSibling](get-next-sibling.md) и [getInnerHTML](get-inner-html.md).

## Примеры

**Пример.** Код сравнивает результат с `getChildNodes` и проверяет режим списков:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\Node;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));

echo 'Детей: ', count($div->getChildNodesArray()), PHP_EOL;
echo 'То же, что getChildNodes: ',
    $div->getChildNodesArray() === $div->getChildNodes() ? 'да' : 'нет',
    PHP_EOL;
echo 'Режим массивов: ', var_export(Node::$isNodeListAsArray, true), PHP_EOL;
```

Код выведет:

```text
Детей: 1
То же, что getChildNodes: да
Режим массивов: true
```

## Смотрите также

- [Получить список детей Node::getChildNodes](get-child-nodes.md)
- [Заменить список детей Node::setChildNodesArray](set-child-nodes-array.md)
