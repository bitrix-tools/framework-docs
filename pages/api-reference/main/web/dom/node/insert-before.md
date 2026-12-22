---
title: Вставить ребенка перед другим Node::insertBefore
description: Метод Node::insertBefore вставляет узел перед указанным ребенком или в конец и возвращает вставленный узел.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::insertBefore` вставляет узел в список детей перед опорным узлом.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function insertBefore(Node $newChild, ?Node $refChild = null, $removeExist = true)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| newChild\* | `Node` | Узел, который вставляется |
| refChild | `Node`<br>`null` | Ребенок, перед которым встает новый узел. `null` — вставка в конец |
| removeExist | `bool` | `true` — удалить прежнее вхождение этого узла в список, `false` — оставить |

## Возвращаемое значение

Вставленный узел `newChild`.

## Особенности

- Узел другого документа вызывает `DomException` с кодом `WRONG_DOCUMENT_ERR`: документы сравнивают у нового узла и у узла, в который вставляют.
- Если опорный узел не найден среди детей, метод выбрасывает `DomException` с кодом `NOT_FOUND_ERR`. Проверка идет после проверки документа.
- При `removeExist` равном `true` узел сначала удаляется из детей этого же узла, а затем встает на новое место.
- Из детей другого родителя узел не удаляется и окажется в двух списках. Сначала вызовите [removeChild](remove-child.md) у прежнего родителя.
- У вставленного узла заполняется родитель, поэтому у него работают [getPreviousSibling](get-previous-sibling.md) и [getNextSibling](get-next-sibling.md).

## Исключения

| Исключение | Когда возникает |
| --- | --- |
| `DomException` | Узел создан в другом документе, код `WRONG_DOCUMENT_ERR` |
| `DomException` | Опорный узел не найден среди детей, код `NOT_FOUND_ERR` |

## Примеры

**Пример.** Код вставляет абзац перед заголовком, а затем элемент без опорного узла:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$document = new Document();
$div = $document->createElement('div');
$h2 = $document->createElement('h2');
$p = $document->createElement('p');
$div->appendChild($h2);

echo 'Возврат: ', $div->insertBefore($p, $h2)->getNodeName(), PHP_EOL;
echo 'Первый ребенок: ', $div->getFirstChild()->getNodeName(), PHP_EOL;

$div->insertBefore($document->createElement('span'));

echo 'Последний ребенок: ', $div->getLastChild()->getNodeName(), PHP_EOL;
```

Код выведет:

```text
Возврат: P
Первый ребенок: P
Последний ребенок: SPAN
```

## Смотрите также

- [Добавить ребенка Node::appendChild](append-child.md)
- [Удалить ребенка Node::removeChild](remove-child.md)
