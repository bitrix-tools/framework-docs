---
title: Добавить ребенка Node::appendChild
description: Метод Node::appendChild добавляет узел в конец списка детей и ничего не возвращает; узел другого документа вызывает DomException.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::appendChild` добавляет узел в конец списка детей.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function appendChild(Node $newChild)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| newChild\* | `Node` | Узел, который добавляется в конец |

## Возвращаемое значение

Метод ничего не возвращает. Добавленный узел возвращает [insertBefore](insert-before.md), через который работает `appendChild`.

## Особенности

- Метод вызывает `insertBefore` без опорного узла, поэтому документ проверяется так же: узел другого документа дает `DomException` с кодом `WRONG_DOCUMENT_ERR`.
- Если узел уже есть среди детей этого узла, он удаляется и добавляется в конец: повторный вызов не создает дубль.
- Из детей другого родителя узел не удаляется и окажется в двух списках. Сначала вызовите [removeChild](remove-child.md) у прежнего родителя.
- У добавленного узла заполняется родитель, поэтому у него работают [getPreviousSibling](get-previous-sibling.md) и [getNextSibling](get-next-sibling.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `DomException` | Узел создан в другом документе, код `WRONG_DOCUMENT_ERR` |

## Примеры

**Пример.** Код добавляет абзац, повторяет добавление и выводит связи узла:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$p = $document->createElement('p');

echo 'Возврат: ', var_export($div->appendChild($p), true), PHP_EOL;
echo 'Детей: ', count($div->getChildNodes()), PHP_EOL;
echo 'Родитель абзаца: ', $p->getParentNode()->getNodeName(), PHP_EOL;

$div->appendChild($p);

echo 'Детей после повтора: ', count($div->getChildNodes()), PHP_EOL;
```

Код выведет:

```text
Возврат: NULL
Детей: 1
Родитель абзаца: DIV
Детей после повтора: 1
```

## Смотрите также

- [Вставить ребенка перед другим Node::insertBefore](insert-before.md)
- [Удалить ребенка Node::removeChild](remove-child.md)
