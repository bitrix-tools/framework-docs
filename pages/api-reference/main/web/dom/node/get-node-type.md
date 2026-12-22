---
title: Получить тип узла Node::getNodeType
description: Метод Node::getNodeType возвращает числовой тип узла — элемент, текст, комментарий, документ и другие значения из констант класса.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getNodeType` возвращает тип узла числом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getNodeType()
```

## Возвращаемое значение

Число из констант класса `Node`: `ELEMENT_NODE` для элемента, `TEXT_NODE` для текста, `COMMENT_NODE` для комментария, `DOCUMENT_NODE` для документа. Полный список констант — на странице [Node](index.md#constants).

## Особенности

- Тип задает конструктор наследника и потом не меняется.
- По типу удобно отсекать узлы при обходе детей: разбор разметки добавляет между тегами текстовые узлы, и они тоже попадают в список детей.
- Константы сравнивают напрямую, например с `Node::COMMENT_NODE`. Так поступает `Element::getTextContent`, когда пропускает комментарии.

## Примеры

**Пример.** Код выводит типы четырех видов узлов:

```php
<?php
use Bitrix\Main\Web\DOM\Document;
use Bitrix\Main\Web\DOM\Node;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$element = $document->createElement('div');
$text = $document->createTextNode('Принят');
$comment = $document->createComment('служебное');

echo 'Элемент: ', $element->getNodeType(), PHP_EOL;
echo 'Текст: ', $text->getNodeType(), PHP_EOL;
echo 'Комментарий: ', $comment->getNodeType(), PHP_EOL;
echo 'Документ: ', $document->getNodeType(), PHP_EOL;
echo 'Константа элемента: ', Node::ELEMENT_NODE, PHP_EOL;
```

Код выведет:

```text
Элемент: 1
Текст: 3
Комментарий: 8
Документ: 9
Константа элемента: 1
```

## Смотрите также

- [Получить имя узла Node::getNodeName](get-node-name.md)
- [Node — базовый узел дерева HTML](index.md)
