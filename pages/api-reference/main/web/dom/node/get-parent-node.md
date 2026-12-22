---
title: Получить родителя Node::getParentNode
description: Метод Node::getParentNode возвращает узел-родителя, а для корневого узла и узла вне дерева — null.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::getParentNode` возвращает узел, в списке детей которого находится текущий.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function getParentNode()
```

## Возвращаемое значение

| Значение | Когда |
| --- | --- |
| Узел | Узел вставлен в другого методами [appendChild](append-child.md) или [insertBefore](insert-before.md) |
| `null` | Узел еще не вставлен или удален методом [removeChild](remove-child.md) |

## Особенности

- Связь задает вставка: методы вставки вызывают [setParentNode](set-parent-node.md) у нового ребенка.
- Родителем может быть документ: у элемента, который вернул `Document::getElementById`, родитель — объект документа или промежуточный элемент.
- Для элемента есть отдельный метод `getParentElement`, но он всегда возвращает `null`: его значение никто не заполняет. Родителя берите здесь.

## Примеры

**Пример.** Код вставляет абзац в блок и выводит родителей обоих узлов:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$p = $document->createElement('p');

$div->appendChild($p);

echo 'Родитель абзаца: ', $p->getParentNode()->getNodeName(), PHP_EOL;
echo 'Родитель блока: ', var_export($div->getParentNode(), true), PHP_EOL;
```

Код выведет:

```text
Родитель абзаца: DIV
Родитель блока: NULL
```

## Смотрите также

- [Задать родителя Node::setParentNode](set-parent-node.md)
- [Добавить ребенка Node::appendChild](append-child.md)
