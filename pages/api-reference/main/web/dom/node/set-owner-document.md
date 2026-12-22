---
title: Задать документ узла Node::setOwnerDocument
description: Метод Node::setOwnerDocument записывает документ в узел, чтобы узел можно было вставлять в дерево этого документа и собирать разметку его парсером.
---

{% note info "" %}

**Модуль:** `main` — подключать отдельно не нужно

{% endnote %}

Метод `Node::setOwnerDocument` задает документ, которому принадлежит узел.

Сигнатура метода в классе `Bitrix\Main\Web\DOM\Node`:

```php
public function setOwnerDocument(Document $owner)
```

## Параметры

{% include [Сноска об обязательных параметрах](../../../../_includes/required.md) %}

| Параметр | Тип | Описание |
| --- | --- | --- |
| owner\* | [Document](../document/index.md) | Документ, к которому относится узел |

## Возвращаемое значение

Метод ничего не возвращает.

## Особенности

- Метод меняет документ только у самого узла. У детей и атрибутов документ остается прежним, и узел не удаляется из детей прежнего родителя.
- Вставка проверяет документ у обоих узлов: если документы разные, [appendChild](append-child.md) и [insertBefore](insert-before.md) выбрасывают `DomException` с кодом `WRONG_DOCUMENT_ERR`. После смены документа узел можно вставить в дерево другого документа. Если у него есть дети, задайте документ и им.
- Парсер разметки при сборке берется у документа узла, поэтому после смены документа разметку собирает парсер нового документа.

## Примеры

**Пример.** Код переносит элемент в другой документ и задает ему атрибут:

```php
<?php
use Bitrix\Main\Web\DOM\Document;

require $_SERVER['DOCUMENT_ROOT'] . '/bitrix/modules/main/include/prolog_before.php';

$first = new Document();
$second = new Document();
$div = $first->createElement('div');

$div->setOwnerDocument($second);

echo 'Владелец заменен: ', $div->getOwnerDocument() === $second ? 'да' : 'нет', PHP_EOL;

$div->setAttribute('id', 'order');

echo 'Атрибут после переноса: ', $div->getAttribute('id'), PHP_EOL;
```

Код выведет:

```text
Владелец заменен: да
Атрибут после переноса: order
```

## Смотрите также

- [Получить документ узла Node::getOwnerDocument](get-owner-document.md)
- [Вставить ребенка перед другим Node::insertBefore](insert-before.md)
