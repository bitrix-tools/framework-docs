---
title: Заменить список детей Node::setChildNodesArray
description: Метод Node::setChildNodesArray заменяет список детей узла целиком, не проверяя документ и родителя у новых узлов.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::setChildNodesArray` заменяет список детей узла.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function setChildNodesArray($childList)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| childList\* | `array` | Новый список узлов |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Прежний список отбрасывается целиком: узлы из него остаются в памяти, но родителем их по-прежнему считают этот узел.
- Метод не проверяет документ новых узлов и не задает им родителя. Проверку и связь выполняет вставка методами [appendChild](append-child.md) и [insertBefore](insert-before.md).
- Метод применяют внутри класса при вставке и удалении. В прикладном коде дерево меняют вставкой и удалением: иначе связи родителя и документа перестают совпадать со списком.

## Примеры

**Пример.** Код заменяет список детей пустым массивом, а затем новым списком:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$div->appendChild($document->createElement('h2'));

echo 'Детей до: ', count($div->getChildNodes()), PHP_EOL;

$div->setChildNodesArray([]);

echo 'Детей после: ', count($div->getChildNodes()), PHP_EOL;

$div->setChildNodesArray([$document->createElement('p')]);

echo 'После нового списка: ', $div->getFirstChild()->getNodeName(), PHP_EOL;
```

Код выведет:

```text
Детей до: 1
Детей после: 0
После нового списка: P
```

## Смотрите также

- [Получить детей массивом Node::getChildNodesArray](get-child-nodes-array.md)
- [Добавить ребенка Node::appendChild](append-child.md)
