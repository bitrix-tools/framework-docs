---
title: Задать родителя Node::setParentNode
description: Метод Node::setParentNode записывает узел-родителя в свойство узла и ничего не возвращает.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::setParentNode` задает узел, который считается родителем текущего.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function setParentNode(?Node $node = null)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| node | `Node`<br>`null` | Новый родитель. `null` — родителя нет |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод меняет только ссылку на родителя. Списки детей у прежнего и нового родителя не меняются: узел не появляется в детях нового родителя и не исчезает из детей прежнего.
- Поэтому связь, заданную вручную, не видят обход детей, поиск по селектору и сборка разметки. Методы [getNextSibling](get-next-sibling.md) и [getPreviousSibling](get-previous-sibling.md) ищут соседей у записанного родителя и после ручной замены вернут `null`.
- Методы вставки и удаления вызывают его сами: [appendChild](append-child.md) и [insertBefore](insert-before.md) назначают родителя, [removeChild](remove-child.md) сбрасывает в `null`.

## Примеры

**Пример.** Код задает родителя вручную, а затем сбрасывает его:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$p = $document->createElement('p');

$div->setParentNode($p);

echo 'После установки: ', $div->getParentNode()->getNodeName(), PHP_EOL;

$div->setParentNode(null);

echo 'После сброса: ', var_export($div->getParentNode(), true), PHP_EOL;
```

Код выведет:

```text
После установки: P
После сброса: NULL
```

## Смотрите также

- [Получить родителя Node::getParentNode](get-parent-node.md)
- [Удалить ребенка Node::removeChild](remove-child.md)
